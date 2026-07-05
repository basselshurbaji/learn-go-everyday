# Day 21 — The Race Detector at Depth (`-race`)

Days 7 and 8 were about *preventing* data races — mutexes, atomics, the happens-before edges that make a write visible to another goroutine. Today is about *catching* the races you didn't prevent. `go test -race` is the single highest-leverage tool Go ships, and almost everyone treats it as a magic flag that turns red when something is wrong. It is not magic, and understanding what it actually does changes how you write tests: it is a **dynamic** analyzer that only finds races it *physically observes happening* during a run. A race on a code path your test never exercises, or two goroutines that happen not to interleave on this particular run, is invisible to it. Knowing that boundary is the difference between "the race detector passed, ship it" and "the race detector passed *on the schedule it happened to pick*."

## What a data race actually is (the precise definition)

The Go memory model defines a data race as: two goroutines access the same memory location, at least one access is a write, and the accesses are **not ordered by a happens-before relation**. All three clauses matter. Two concurrent *reads* are not a race. Two writes ordered by a channel send/receive or a mutex Lock/Unlock are not a race. A race is specifically *unsynchronized concurrent access where one side mutates*.

This is a different thing from a logic bug or a deadlock. A program can be perfectly race-free and still wrong; a program can have a data race and appear to work for years because the compiler and CPU happened not to reorder the accesses in a way that bit you. The race detector finds *exactly* the memory-model violation, not "bugs" in general. That precision is why it has essentially zero false positives — if `-race` reports a race, there is a race, full stop. (False *negatives* are a different story, covered below.)

Contrast with the JVM world you came from: Java's memory model has the same happens-before backbone, but you have no equivalent built-in dynamic detector in the standard toolchain. You reach for external tools or careful `volatile`/`synchronized` discipline and code review. Go folds a ThreadSanitizer-grade detector into `go test -race` and `go build -race`, so race-checking is a first-class part of the normal workflow rather than a specialist activity.

## How it works: ThreadSanitizer and shadow memory

`-race` compiles your program against a C++ runtime called **ThreadSanitizer** (TSan), the same engine Clang/GCC use for C and C++. The compiler instruments **every memory access** that isn't provably race-free — every load and store to a shared-capable location gets a call into the TSan runtime before it happens. That runtime maintains two things:

The first is **shadow memory**. For each (aligned) word of your application memory, TSan keeps a set of *shadow cells* recording the most recent accesses: which goroutine, what kind (read/write), and — crucially — a **vector clock** timestamp describing that goroutine's logical position in the happens-before graph at the moment of access. Shadow memory is why `-race` costs what it costs: TSan stores up to 4 shadow cells per 8 bytes of application memory, so memory use balloons (commonly 5–10×) and the per-access instrumentation slows execution **5–20×**. This is not a tool you leave on in production; it's a tool you run in CI and locally.

The second is **vector clocks**. Every synchronization event — a channel send/receive, a `Mutex.Lock`/`Unlock`, an `atomic` operation, a goroutine start, a `WaitGroup.Wait` — updates the acting goroutine's vector clock and, where the operation creates a happens-before edge, merges clocks between goroutines. When goroutine B accesses a location, TSan compares B's current vector clock against the shadow cell left by goroutine A's previous access. If the clocks show that A's access *happens-before* B's, fine. If they're **concurrent** (neither precedes the other) and at least one is a write — that's the report.

So the detector is not pattern-matching your source for "missing mutex." It's reconstructing the happens-before partial order at runtime from the synchronization primitives that actually executed, and flagging any conflicting access pair that the order leaves unordered.

## The defining limitation: it only sees what runs

Here is the mental model that matters most in practice. **TSan is purely dynamic.** It observes the goroutines that were actually scheduled, the branches that were actually taken, and the specific interleaving the scheduler happened to produce on this run. Three consequences fall out of that, and each one has bitten real services:

First, **untaken code paths are invisible.** If the racy access is behind an `if cfg.ExperimentalPath` that your test never sets, `-race` will never see it. The detector finds races in *executed* code, not in your source tree.

Second, **a race needs the conflicting accesses to actually overlap in time on this run.** TSan does not need them to overlap *simultaneously* on a wall clock — the shadow cell persists, so if A wrote at logical-time-5 and B reads at logical-time-9 with no happens-before edge between them, that's caught even if A finished before B started. But the conflicting accesses *do* both have to execute, and the goroutines both have to be alive in a window where the shadow cell survives. A race between a startup goroutine and a shutdown goroutine that your test never forces to coexist can slip through.

Third, and the one that fools people: **passing under `-race` is evidence, not proof.** Because Go's scheduler is only weakly deterministic, two runs interleave differently. A race might manifest 1 run in 50. This is why you run race tests with **stress**: `go test -race -count=100`, or under load, or with `GOMAXPROCS` cranked up so more goroutines run truly in parallel. A single green `-race` run on a concurrency-heavy path tells you "no race *this* time," not "no race."

Worth knowing the historical sharp edge: before Go 1.6 the runtime hard-capped the detector at **8192 simultaneous goroutines** and crashed past that; modern Go raised the limit dramatically, but TSan still tracks a bounded number of prior accesses per location (the handful of shadow cells), so an extremely high-fan-out race can in principle have its evidence evicted before the conflicting access arrives. In normal service code you'll never hit this, but it's the reason "dynamic, best-effort within bounded state" is the honest description.

## A runnable race, and reading the report

The canonical one-liner that bites in handlers and consumers alike — concurrent map writes:

```go
package main

import "sync"

func main() {
	counts := map[string]int{}
	var wg sync.WaitGroup
	for i := 0; i < 8; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			counts["plays"]++ // ❌ unsynchronized read-modify-write of a shared map
		}()
	}
	wg.Wait()
}
```

Run it with `go run -race .` and TSan prints the shape every Go engineer should be able to read on sight:

```
==================
WARNING: DATA RACE
Write at 0x00c0000b4000 by goroutine 9:
  main.main.func1()
      /app/main.go:12 +0x44

Previous write at 0x00c0000b4000 by goroutine 8:
  main.main.func1()
      /app/main.go:12 +0x44

Goroutine 9 (running) created at:
  main.main()
      /app/main.go:10 +0x...
==================
```

Three blocks, always: the **current** conflicting access with its goroutine stack, the **previous** access TSan had recorded in the shadow cell, and the **creation** stacks of the goroutines involved. The creation stack is the part people skip and it's often the most useful — it tells you *where the goroutine was spawned*, which is usually the real bug site (a handler that launches a goroutine closing over request-scoped state). Note that plain `map` concurrent access also has a *separate* dedicated runtime check (`fatal error: concurrent map writes`) that fires even without `-race` — but it's probabilistic and crashes the process; `-race` catches it deterministically when observed and keeps running.

## Anchoring to your stack: instrumenting integration tests

The payoff is wiring `-race` into the tests that exercise real concurrency, because that's where the scheduler produces interleavings your unit tests never will. A Kafka consumer test that spins up multiple `ConsumeClaim` goroutines writing into a shared metrics struct, or a Chi handler test that fires concurrent requests sharing a cache, is exactly the surface where `-race` earns its keep:

```go
func TestHandlerConcurrentCache(t *testing.T) {
	h := newHandler() // holds a shared *cache the handler reads/writes per request
	srv := httptest.NewServer(h)
	defer srv.Close()

	var wg sync.WaitGroup
	for i := 0; i < 50; i++ { // force genuine overlap, not one-at-a-time
		wg.Add(1)
		go func() {
			defer wg.Done()
			resp, err := http.Get(srv.URL + "/play/track-42")
			if err != nil {
				t.Error(err)
				return
			}
			io.Copy(io.Discard, resp.Body)
			resp.Body.Close()
		}()
	}
	wg.Wait()
}
```

Run it with `go test -race -run TestHandlerConcurrentCache -count=50 ./...`. The two non-obvious requirements: you must launch **enough concurrent clients to actually overlap inside the handler** (a sequential test exercises the same code but never creates the conflicting interleaving, so `-race` stays green on racy code), and you should **`-count` it** so a 1-in-N race has many chances to surface. In CI, make `-race` the default mode for the concurrency-sensitive packages rather than a separate opt-in job people forget to look at — the ~10× slowdown is acceptable on the packages that need it, and you scope it to those rather than the whole tree if total CI time bites. Set `GORACE="halt_on_error=1"` when you want the first race to fail the run immediately, or leave it off (the default) to collect every distinct race in one pass.

## The gotcha: `-race` changes binary identity and timing

A real production-adjacent trap: a `-race` build is a **different binary** with different timing characteristics, and that difference can *hide* the very Heisenbug you're chasing. The instrumentation inserts a runtime call before every memory access, which dramatically changes scheduling timing — so a race that reproduces reliably in your *uninstrumented* production binary (because of a tight, fast loop) can become *much rarer* under `-race` because every access now takes longer and the goroutines no longer line up the same way. The detector's logic doesn't depend on wall-clock overlap (it uses vector clocks), so this won't cause it to *miss* a race it observes — but it absolutely changes *which interleavings get observed*, so a race that's frequent in prod can need far more `-count` iterations to surface under `-race`. The corollary trap is the opposite direction: never benchmark or load-test a `-race` binary and conclude anything about production latency — you're measuring TSan, not your code. And never ship one: besides the 5–20× slowdown and memory blowup, the TSan runtime is not a supported production configuration. `-race` is a CI-and-local tool; the binary you deploy is the plain one.

## Summary

- A **data race** is precisely: concurrent access to one location, ≥1 write, *no happens-before edge between them*. `-race` detects exactly this memory-model violation — not logic bugs, not deadlocks — which is why it has near-zero false positives. If it reports a race, there is one.
- It works via **ThreadSanitizer**: the compiler instruments every shared memory access; TSan keeps **shadow memory** (recent accesses + **vector-clock** timestamps per location) and updates vector clocks on every sync event (channel, mutex, atomic, goroutine start/wait). A race is a conflicting access pair whose vector clocks are concurrent.
- It is **dynamic and best-effort**: it only catches races in code that actually *runs*, with goroutines that actually *coexist*, on the *interleaving the scheduler picked this run*. Passing is evidence, not proof — stress with `-count=N` and high `GOMAXPROCS`.
- Cost is real: **5–20× slower, ~5–10× memory** (4 shadow cells per 8 bytes). A CI/local tool, never a production binary.
- Read reports as three blocks: current access, previous access, and **goroutine creation stacks** — the creation stack usually points at the real bug (a handler spawning a goroutine over shared state).
- Anchor it to concurrency-heavy integration tests (concurrent Chi handlers, multi-partition Kafka consumers) and **launch enough overlapping goroutines** that the conflicting interleaving actually occurs — a sequential test leaves racy code green.
- Gotcha: `-race` instrumentation changes scheduling timing, so it can make a prod-frequent race *rarer* under test (more `-count` needed) and makes the binary useless for latency measurement. Detection correctness is unaffected (vector clocks, not wall clock), but *which* interleavings you observe is.

**Next up:** Day 22 — `pprof` block and mutex profiling at depth: how `runtime.SetBlockProfileRate` and `SetMutexProfileFraction` sample contention, reading `contention`/`delay` columns, why both default to *off*, and finding the lock that's silently serializing your Kafka consumer pool.
