# Day 29 — `runtime/trace` and the execution tracer: seeing the schedule pprof can't

Day 28 ended on a problem pprof can't solve. The GC steals CPU through *mark assist* — your allocating goroutine gets conscripted into marking inside `malloc` — and that shows up as p99 latency rising with no pause to point at. A CPU profile tells you mark-assist *exists* (you'll see `runtime.gcAssistAlloc` on the flame graph) but it won't tell you *which* goroutine stalled, *for how long*, or what it was waiting on at that instant. That's because pprof is a **statistical sampler**: SIGPROF fires ~100 times/sec and records *where* the program is, not *when* things happened or *why* a goroutine wasn't running. For latency questions — "why did this request take 40ms when the work is 2ms?" — you need the execution tracer.

The tracer is a different instrument entirely. It's an **event recorder**: the runtime emits a timestamped event every time a goroutine is created, starts running, blocks, unblocks, makes a syscall, gets preempted, or hits a GC phase boundary. The output is an exact timeline of the scheduler, per-P, per-goroutine — not a sample, the real sequence. This is the closest Go has to a flight recorder, and it answers questions about *latency and scheduling* that sampling fundamentally cannot.

## Capturing a trace

Two ways. For a benchmark or a one-shot, wrap the region with `trace.Start`/`trace.Stop`:

```go
package main

import (
	"os"
	"runtime/trace"
)

func main() {
	f, err := os.Create("trace.out")
	if err != nil {
		panic(err)
	}
	defer f.Close()

	if err := trace.Start(f); err != nil {
		panic(err)
	}
	defer trace.Stop()

	doWork() // whatever you want to observe
}
```

For a running service — your Chi/Gin REST server or gRPC gateway — mount the standard pprof handlers and pull a trace over HTTP. The trace endpoint is part of `net/http/pprof`:

```go
import _ "net/http/pprof" // registers /debug/pprof/* including /trace

// then, behind your admin mux:
// go func() { log.Println(http.ListenAndServe("localhost:6060", nil)) }()
```

```bash
# capture 5 seconds of production scheduling behavior
curl -o trace.out 'http://localhost:6060/debug/pprof/trace?seconds=5'
go tool trace trace.out   # opens the web UI in your browser
```

A critical operational note that bites people: **the tracer has real overhead** — every scheduling event is written to a per-P buffer, and under high goroutine churn that's meaningful (often quoted ~10–20% throughput hit, far more than pprof's ~1–2%). Keep capture windows short (a few seconds), and never leave `/debug/pprof/trace` being scraped continuously the way you might leave a metrics endpoint. Go 1.21+ rewrote the tracer to be substantially cheaper and to support *flight recording* (a rolling in-memory buffer you snapshot on an anomaly), but the rule stands: trace in bursts, around a specific symptom.

## Reading `go tool trace`

`go tool trace` opens a local web server. The views that matter:

- **"View trace by proc"** — the big one. A horizontal timeline with one row per P (so `GOMAXPROCS` rows), goroutines drawn as colored blocks showing exactly when each ran on each P. This is where you *see* the schedule: gaps where a P sat idle, goroutines bouncing between Ps (work-stealing from Day 02), and the GC's mark workers eating into your Ps.
- **"Goroutine analysis"** — per-goroutine breakdown of where wall-clock time went: execution time vs. time blocked on **sync**, on **network**, on **syscall**, on the **scheduler** (runnable but no P free), and on **GC assist/pause**. This is the table that answers "where did my 40ms go."
- **"Scheduler latency profile"** and the **MMU (minimum mutator utilization)** curve — how much CPU your *application* (the "mutator") actually got versus the GC, as a function of time window. A sagging MMU at small windows means the GC is starving you in bursts.

The mental model from the JVM: this is `async-profiler` in wall-clock/scheduling mode plus a JFR (Java Flight Recorder) timeline, except it's built into the runtime and the scheduler events are first-class rather than reconstructed from stack samples. There is no JVM equivalent of seeing every goroutine's run/block transitions laid against the GC phases on one axis.

## What pprof literally cannot show you

Concretely, here are three production stalls the tracer pinpoints and pprof blurs:

1. **Mark-assist stalls** (the Day 28 callback). In the per-proc view, GC mark workers appear as their own blocks; when an application goroutine is doing mark-assist, you see it stop its real work and turn into marking. The Goroutine analysis attributes that time to "GC assist." pprof showed you `gcAssistAlloc` was hot in aggregate; the trace shows you *this request* lost 8ms to it at *this* moment, because it allocated heavily right when a GC cycle was running.

2. **Scheduler latency** — a goroutine becomes runnable (its channel send/Redis reply/Kafka message arrived) but every P is busy, so it sits in the run queue. The trace shows the gap between "unblocked" and "started running." pprof can't see this at all: a goroutine that's runnable-but-not-running isn't executing any code, so SIGPROF never samples it. If your p99 is inflated and CPU isn't saturated, scheduler latency under bursty load is a prime suspect.

3. **Syscall blocking** — a goroutine blocked in a blocking syscall (an un-pooled DNS lookup, a `os.File` read on a slow disk, a cgo call) hands its P off to another M (Day 02). The trace shows the goroutine sitting in "syscall" and the P being picked up by something else. pprof, sampling on-CPU time, undercounts blocked-in-syscall time entirely.

## The gotcha: a trace is useless for measuring latency, and it lies about *absolute* numbers under load

Two traps, one theme — **the act of tracing distorts what you're measuring.**

First, **never use a traced binary to quote latency numbers.** The 10–20% overhead inflates every duration. A handler that takes 5ms untraced might read 6ms traced; the *shape* (which goroutine waited on what) is faithful, but the absolute milliseconds are not. Use the trace to find *what* stalled, then confirm magnitude with a normal benchmark or your metrics. This is the exact mirror of the Day 21 race-detector gotcha: instrumentation changes timing, so the instrumented run is for diagnosis, not measurement.

Second, and subtler — **trace regions you add yourself can mislead if you put them in the wrong goroutine.** `trace.WithRegion` and `trace.NewTask` let you annotate logical operations (e.g., one Kafka message's full processing) so they show up as named spans in the UI:

```go
import (
	"context"
	"runtime/trace"
)

func (c *Consumer) process(ctx context.Context, msg *Message) error {
	// A task spans goroutines and shows end-to-end latency in "User-defined tasks"
	ctx, task := trace.NewTask(ctx, "kafka.process")
	defer task.End()

	// A region is for synchronous work within ONE goroutine
	trace.WithRegion(ctx, "decode-proto", func() {
		decode(msg)
	})
	trace.WithRegion(ctx, "postgres-upsert", func() {
		c.repo.Upsert(ctx, msg) // blocks on the DB — shows as a fat region
	})
	return nil
}
```

The gotcha: a **region** measures wall-clock on the goroutine that opened it. If inside `postgres-upsert` you spawn a goroutine and don't wait for it, the region closes immediately and the real work is invisible under that label — it'll show up unattributed elsewhere. Regions are for *synchronous* spans in *one* goroutine; for work that fans across goroutines, use a **task** (which is explicitly cross-goroutine via the context) and let the per-proc timeline show you the spawned goroutines. Mixing the two up produces a trace that looks clean while hiding the stall you went looking for.

## Summary

- The execution tracer is an **event recorder**, not a sampler: it logs every goroutine create/start/block/unblock/syscall/preempt and every GC phase with exact timestamps. It answers *when* and *why-waiting*, which pprof's statistical sampling structurally cannot.
- Capture via `trace.Start`/`trace.Stop` for one-shots, or `curl /debug/pprof/trace?seconds=N` for a live service; open with `go tool trace`.
- The key views: **per-proc timeline** (see the schedule and GC workers), **goroutine analysis** (where wall-clock time went — exec vs sync/network/syscall/scheduler/GC blocking), and the **MMU curve** (how much CPU the GC left you).
- It uniquely reveals **mark-assist stalls** (Day 28's invisible latency), **scheduler latency** (runnable-but-no-P, which pprof can never sample), and **syscall blocking** (undercounted by on-CPU sampling).
- Overhead is real (~10–20%) — trace in short bursts around a symptom, never continuously.
- **Gotcha:** a traced binary inflates absolute durations — use traces to find *what* stalled, not to quote latency. And `trace.WithRegion` measures only the opening goroutine; use `trace.NewTask` (context-propagated) for work that fans across goroutines, or the stall hides under a clean-looking label.

**Next up — Day 30:** Benchmarking done right with `testing.B` — `b.ResetTimer`/`b.StopTimer` traps, `b.ReportAllocs`, the compiler-eliminates-your-benchmark dead-code gotcha (the `//go:noinline` + package-level sink fix), `b.RunParallel` with `RunParallel`/`PB`, and using `benchstat` to tell a real regression from noise.
