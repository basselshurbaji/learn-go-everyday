# Day 30 — Benchmarking done right with `testing.B`: measuring the fix without lying to yourself

Day 29's tracer found the stall — *this* request lost 8ms to mark-assist at *this* instant. You apply a fix: a `sync.Pool` for the proto buffer, a `strings.Builder` instead of `+=`, a tighter struct. Now the question is whether the fix actually helped, and by how much. This is where most people quietly produce garbage numbers. Go's benchmark harness is excellent, but it is also a loaded gun: the compiler will happily delete the code you're measuring, the timer will happily include setup you didn't mean to count, and a 3% "improvement" in a single run is almost always noise. This lesson is about getting numbers you can actually defend in a PR review.

Coming from JMH on the JVM, the mental model is familiar — a harness that runs your code many times and reports per-op cost — but the failure modes are different. JMH fights the JIT warming up and deoptimizing mid-run; you fight a fully-AOT-compiled binary where dead-code elimination happened once, at build time, and is *permanent*. There's no warmup phase to wait out. If the compiler proved your result is unused, every iteration measures nothing.

## The shape of a benchmark, and what `b.N` actually is

```go
func BenchmarkParseEvent(b *testing.B) {
	payload := loadFixture() // setup — must NOT be timed
	b.ResetTimer()           // discard everything above from the clock
	for i := 0; i < b.N; i++ {
		_ = parseEvent(payload)
	}
}
```

`b.N` is not a number you choose. The harness calls your function repeatedly with escalating `b.N` (1, then 100, then more) until the *total* wall time crosses a threshold (~1s by default, tunable with `-benchtime`). It then reports `total_time / b.N` as ns/op. The consequence: your loop body runs an unknown number of times, so anything inside the loop that isn't the thing you're measuring pollutes the result. Run with `go test -bench=ParseEvent -benchmem`.

## Gotcha 1: the compiler eliminates your benchmark

This is the one that produces "0.25 ns/op" results that make people think their function is free. Consider benchmarking a hash of a Kafka key:

```go
func BenchmarkHashKey(b *testing.B) {
	key := []byte("user:1234:plays")
	for i := 0; i < b.N; i++ {
		fnv1a(key) // result discarded
	}
}
```

The compiler sees that `fnv1a(key)` has no observable effect — the return value is dropped, the function is pure — and if it can inline `fnv1a`, it deletes the entire call. You measure an empty loop. The fix is to make the result *escape* so the optimizer can't prove it's dead. The idiomatic pattern is a **package-level sink** plus assigning into it:

```go
var sink uint64 // package-level: the compiler can't prove nothing reads this

func BenchmarkHashKey(b *testing.B) {
	key := []byte("user:1234:plays")
	var h uint64
	for i := 0; i < b.N; i++ {
		h = fnv1a(key)
	}
	sink = h // observable side effect outside the loop
}
```

Assigning to a package-level variable forces the store to actually happen. A common refinement is `//go:noinline` on a wrapper or on the function under test, which stops inlining from exposing the deadness in the first place — but the sink is the robust part; rely on it. Sanity check: a benchmark reporting sub-nanosecond times for non-trivial work is the compiler telling you it deleted your code, not that your code is fast.

Go 1.24+ added `b.Loop()` (`for b.Loop() { ... }`) which is *designed* to defeat this — it keeps arguments and results alive across iterations without a manual sink, and only counts the timed region. If your toolchain is recent, prefer it:

```go
func BenchmarkHashKey(b *testing.B) {
	key := []byte("user:1234:plays")
	for b.Loop() {
		fnv1a(key) // b.Loop keeps this from being optimized away
	}
}
```

But know the sink pattern — you'll see it everywhere and you'll need it on older toolchains.

## Gotcha 2: `ResetTimer` / `StopTimer` and the per-iteration trap

`b.ResetTimer()` zeroes the clock — use it after any one-time setup (loading a fixture, opening a Postgres connection, marshaling a sample message). `b.StopTimer()` / `b.StartTimer()` carve setup *out of the loop*. The trap: `StopTimer`/`StartTimer` are not free — each pair costs real time and, worse, can interact badly with the harness's timing when called every iteration. If you need fresh state per iteration:

```go
func BenchmarkInsert(b *testing.B) {
	db := openDB(b)
	b.ResetTimer()
	for i := 0; i < b.N; i++ {
		b.StopTimer()
		row := freshRow(i) // per-iteration setup, not counted
		b.StartTimer()
		insert(db, row)
	}
}
```

This works, but if `freshRow` is cheap relative to `insert`, the start/stop overhead can dominate and *inflate* your ns/op. Better when possible: precompute all the rows before `ResetTimer`, then index into the slice inside the loop. Reserve `StopTimer` for setup that genuinely can't be hoisted (e.g. it must run after the previous iteration mutated shared state).

## `b.ReportAllocs()` — the number that doesn't lie

Wall-clock ns/op is noisy and machine-dependent. **Allocations per op are deterministic** — same code, same input, same allocs every time, on any machine. For your Anghami hot paths (per-message Kafka decode, per-request gRPC handler), `B/op` and `allocs/op` are often the more actionable numbers than ns/op, and they're exactly what the Day 27 `sync.Pool` and Day 28 GC lessons were about: fewer allocs = less work for the collector = lower GC-CPU fraction.

```go
func BenchmarkDecode(b *testing.B) {
	b.ReportAllocs() // or pass -benchmem globally
	buf := sampleProto()
	b.ResetTimer()
	for i := 0; i < b.N; i++ {
		var msg PlayEvent
		_ = proto.Unmarshal(buf, &msg)
	}
}
```

If your pooling change drops `allocs/op` from 14 to 2, that's a real, reproducible win even if ns/op looks flat — because the payoff (per Day 28) is fewer GC cycles under production load, which a single-threaded benchmark won't surface.

## `b.RunParallel` — measuring under contention

A `sync.Mutex` or `sync.Map` looks great single-threaded and falls apart under real concurrency. `RunParallel` spins up `GOMAXPROCS` goroutines all hammering the body, which is how you'd actually catch the `RWMutex` write-stall or false-sharing from Day 26.

```go
func BenchmarkCacheGet(b *testing.B) {
	c := newCache()
	c.Set("k", "v")
	b.RunParallel(func(pb *testing.PB) {
		for pb.Next() { // pb.Next replaces the b.N loop, per-goroutine
			_, _ = c.Get("k")
		}
	})
}
```

`pb.Next()` doles out the shared `b.N` budget across goroutines — you do *not* write `for i := 0; i < b.N` here. Tune the goroutine count with `b.SetParallelism(n)` (multiplier on GOMAXPROCS) or the `-cpu` flag. This is the only honest way to benchmark anything with a lock or atomic in it.

## Gotcha 3: a single run tells you nothing — use `benchstat`

The most common mistake isn't in the code, it's in the interpretation. One run reports 145 ns/op, your change reports 141 ns/op, you claim a 3% win. That difference is almost certainly noise — CPU frequency scaling, the OS scheduler, cache state, a background process. **Never compare two single runs.** The discipline:

```sh
# run each benchmark 10 times, save raw samples
go test -bench=Decode -benchmem -count=10 > old.txt
# ... apply your change ...
go test -bench=Decode -benchmem -count=10 > new.txt

go install golang.org/x/perf/cmd/benchstat@latest
benchstat old.txt new.txt
```

`benchstat` runs a statistical test across the samples and prints the delta *with a confidence indicator*. If it prints `~` (or "p=0.21 (n=10)"), the change is statistically indistinguishable from noise — you have not proven anything. Only a reported percentage with a low p-value is a real result. This is the JMH "don't trust one number" lesson, enforced by a tool. Pin the machine while measuring: close other apps, disable turbo/frequency scaling if you can, and never benchmark on a laptop on battery or a shared CI runner if you care about ns/op (allocs/op survives all of this fine).

A subtler trap: the compiler and your fixture can collude to make a benchmark unrepresentative. If `loadFixture()` always returns the same 12-byte key, branch predictors and caches are perfectly warm in a way production never is. Vary inputs where input-dependence matters, and be honest that a microbenchmark measures a function in isolation — the Day 29 tracer and Day 28 `gctrace` remain the arbiters of whether the fix helped the *system*, not just the function.

## Summary

- `b.N` is harness-controlled; it scales until total time crosses `-benchtime`. Everything inside the loop is measured `b.N` times — keep setup out.
- **Dead-code elimination is the silent killer.** A pure call with a discarded result gets deleted at compile time; sub-ns/op is the tell. Fix with a package-level `sink` (and/or `//go:noinline`), or use `b.Loop()` on Go 1.24+.
- `b.ResetTimer()` discards one-time setup from the clock. `b.StopTimer`/`StartTimer` carve per-iteration setup out but cost real time — prefer precomputing inputs before the loop.
- `b.ReportAllocs()` / `-benchmem` give **deterministic, machine-independent** `B/op` and `allocs/op` — usually more actionable than ns/op for GC-pressure work, and the direct readout for `sync.Pool` wins.
- `b.RunParallel` + `pb.Next()` is the only honest way to benchmark locks/atomics under contention; don't write a `b.N` loop inside it.
- **One run is not a measurement.** Use `-count=10` + `benchstat`; a `~` / high p-value means "no proven difference." Pin the machine for ns/op; allocs/op is robust to a noisy environment.
