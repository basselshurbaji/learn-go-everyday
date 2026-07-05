# Day 28 — The Go garbage collector: concurrent tri-color mark-sweep, write barriers, and the pacer

Day 27 closed on a claim that deserves unpacking: a good `sync.Pool` win shows up as *fewer GC cycles*, not faster code per call. To understand why — and to reason about latency, memory ceilings, and `GOGC`/`GOMEMLIMIT` tuning at all — you have to know what the collector actually does while your handlers and Kafka consumers keep running. Today is the GC itself: a **concurrent, tri-color, mark-sweep, non-generational, non-compacting** collector. Every word in that phrase is a design decision with consequences you can feel in production.

## Why "concurrent" is the headline

Coming from the JVM you've internalized GC as *pauses* — G1, ZGC, Shenandoah all sell themselves on shrinking stop-the-world (STW) windows. Go made a different bet very early: keep the pause **tiny and roughly constant** (sub-millisecond, independent of heap size) and pay for it by doing the *marking* concurrently with your program. The collector runs as goroutines scheduled onto your Ps (Day 02), interleaved with application goroutines. There is no separate "GC thread pool" you tune; the marking work competes for the same Ps your handlers run on.

The cost moved, it didn't vanish. Instead of long pauses you get **CPU stolen from your application** during a GC cycle (target: ~25% of `GOMAXPROCS`, via dedicated + fractional mark workers) plus **mark assist**: if a goroutine allocates faster than the background markers can keep up, *that goroutine* is conscripted to do marking work proportional to its allocation, right inside its `malloc`. So GC pressure on a hot path doesn't show up as a pause — it shows up as your p99 latency quietly rising because the allocating goroutine is paying a marking tax. This is the single most important mental shift from the JVM: **in Go, GC mostly taxes throughput and tail latency, not a visible pause.**

## Tri-color marking, concretely

The heap is conceptually partitioned into three sets during a cycle:

- **White** — not yet proven reachable. At cycle end, everything still white is garbage and gets swept.
- **Grey** — proven reachable, but its outgoing pointers haven't been scanned yet. The work queue.
- **Black** — reachable, and all its referents are already grey-or-black. Done.

The cycle: roots (goroutine stacks, globals) start grey; a marker pops a grey object, marks its referents grey, and colors it black; repeat until no grey remains. Whatever is white is dead. Simple — until you remember the program is *mutating pointers while this runs*.

## The write barrier: why concurrent marking is even correct

Here is the race that would corrupt memory. Suppose object `B` is white. The collector has already blackened `A`. Then your code runs:

```go
A.next = B      // A is black, B is white
someGrey.field = nil  // drop the only other path to B
```

`A` is black, so the collector won't rescan it; the last grey pointer to `B` just got nulled. `B` stays white and gets freed — but `A` still points at it. Use-after-free. This is the **tri-color invariant violation**: a black object must never hold the only reference to a white object.

Go's fix is a **write barrier** — a small snippet the compiler injects around pointer writes *while the GC is in its mark phase* (it's off the rest of the time). Modern Go uses a **hybrid barrier** (Dijkstra-style insertion + Yuasa-style deletion, landed in Go 1.8) that shades both the old and new pointee grey on a write:

```go
// Conceptually, every `*slot = ptr` during marking becomes:
shade(*slot)   // deletion barrier: the value being overwritten
shade(ptr)     // insertion barrier: the value being written
*slot = ptr
```

The payoff of the hybrid barrier is specifically that **goroutine stacks don't need re-scanning with a STW**: once a stack is scanned and blackened it can stay black, because any pointer it later drops or installs is caught by the barrier. That's a big chunk of why Go's pauses are tiny.

Two things worth internalizing:

1. The write barrier is **not free**, but it's only active during marking. It's a branch (`if writeBarrier.enabled`) plus, when on, two `shade` calls. This is part of why pointer-heavy structures cost more than you'd guess — every pointer field write is potentially barriered. A `[]int` costs nothing here; a `[]*Thing` or a `map[string]*Thing` pays during every GC.
2. There is still a small STW, twice per cycle: **sweep termination** (enable the write barrier, ready the world) and **mark termination** (disable the barrier, flush). These are the sub-ms pauses. The long *marking* in between is concurrent.

## The pacer: GOGC, and when does a cycle even start?

The collector doesn't run on a timer; it runs when the heap has grown enough. That "enough" is `GOGC` (default 100):

> Start the next GC when the live heap has grown by **GOGC%** over the live heap size measured at the end of the previous cycle.

So with `GOGC=100` and 200 MB live after the last sweep, the next cycle targets a heap of ~400 MB. `GOGC=200` → trigger at 600 MB: **fewer, later GCs, more RAM, less CPU spent collecting.** `GOGC=50` → collect twice as often, less RAM, more CPU. This is the classic space/time dial, and it's why pooling shows up as *fewer cycles*: fewer allocations → the heap grows toward the trigger more slowly → GC fires less often. The per-call cost barely moves; the *frequency* drops.

The **pacer** is the control loop that decides not just *when* but *how aggressively* to mark, aiming to finish marking right as the heap reaches the target — not too early (wasted CPU) nor too late (heap overshoots, mark assist kicks in hard). When you see mark-assist-heavy profiles, the pacer is telling you allocation outran marking.

### GOMEMLIMIT — the Go 1.19 knob that prevents OOM-kills

`GOGC` is purely *relative*, which has a nasty failure mode: if your live heap legitimately grows, the trigger grows with it, and a pod with a fixed memory limit gets OOM-killed before GC decides to run. `GOMEMLIMIT` (Go 1.19+) sets a **soft absolute ceiling** on total Go memory. As the heap approaches it, the pacer runs GC more and more aggressively regardless of `GOGC`, trying to stay under the limit.

The production-standard combo for a containerized service:

```go
import "runtime/debug"

func init() {
    // Leave ~10% headroom below the cgroup limit for non-heap (stacks, runtime).
    // e.g. container limit 1 GiB:
    debug.SetGCPercent(100)              // or env GOGC=100
    debug.SetMemoryLimit(900 << 20)      // or env GOMEMLIMIT=900MiB
}
```

**The gotcha that bites people:** `GOMEMLIMIT` is a *soft* limit. If your live set genuinely exceeds it (a real leak, or an unbounded in-memory cache), the runtime will **not** free what's reachable — it'll instead run GC *continuously*, burning nearly 100% CPU in a "GC death spiral" trying to hit a target it can't reach. So the pod doesn't OOM-kill cleanly; it goes into a CPU-bound thrash and your latency falls off a cliff while memory sits pinned at the limit. The mitigation is to keep `GOGC` set (don't rely on `GOMEMLIMIT` alone) so the normal pacing still applies away from the ceiling, and to alarm on `runtime` GC-CPU-fraction, not just RSS.

## Non-generational, non-compacting — and what that costs you

The JVM's collectors are **generational** (most objects die young, so scavenge a small nursery cheaply) and **compacting** (move survivors together, bump-pointer allocation, no fragmentation). Go is **neither**. There's no nursery; every GC marks the whole reachable heap. There's no moving; objects keep their addresses for life (which is *why* `unsafe.Pointer` and cgo can hold raw addresses — a compacting GC couldn't allow that). Allocation goes through size-classed free lists (`mcache`/`mcentral`/`mheap`), not a bump pointer.

The consequences chain directly back to earlier lessons:

- No cheap nursery means high-churn short-lived allocations are *not* free the way they are on a TLAB — that's exactly why `sync.Pool` (Day 27) is a real win in Go and usually a pessimization on the JVM.
- Reducing allocations (escape analysis, Day 04) reduces heap growth, which reduces GC *frequency*, which is the lever that actually matters.
- Pointer-light layouts (Day 26) mark faster and barrier less: the GC must scan every pointer in every live object, so a `[]Entry` of value structs is dramatically cheaper to mark than `[]*Entry`.

## Reading what the GC is doing in production

`GODEBUG=gctrace=1` prints one line per cycle to stderr — invaluable and zero-dependency:

```
gc 47 @8.201s 2%: 0.031+4.2+0.018 ms clock, 0.50+1.1/4.0/0.21+0.29 ms cpu, 92->94->47 MB, 95 MB goal, 8 P
```

The pieces that matter most:

- `2%` — cumulative fraction of CPU spent in GC since start. **This is your headline health number.** Single digits is healthy; creeping toward 20–30% means you're allocation-bound (or `GOMEMLIMIT` is too tight).
- `0.031+4.2+0.018 ms clock` — STW-sweep-term + concurrent-mark + STW-mark-term. Note the two STW numbers are sub-ms; the 4.2 ms is concurrent (overlaps your app), *not* a pause.
- `92->94->47 MB, 95 MB goal` — heap **at trigger** → **at mark-termination** → **live after sweep**, and the pacer's goal. That last number (47) is the "live heap" the next trigger is computed from; `95 ≈ 47 × (1 + GOGC/100)` with the default.

For attribution rather than monitoring, the **heap profile** (`/debug/pprof/heap`, Day 12) shows *what* is on the heap (`inuse_space`) and *what's churning* (`alloc_space`); chase the `alloc_space` top entries to cut GC frequency. A 1 ms p50 that becomes a 40 ms p99 *only under load* is the classic signature of mark assist — confirm it in the `gctrace` CPU fraction and the assist time in an execution trace.

## Why a sync.Pool win shows up as fewer GC cycles, not faster calls

Now the Day 27 claim is provable. A pooled `Get()` is roughly the same cost as a small `malloc` — sometimes barely cheaper per call. What pooling changes is the **allocation rate**: recycled objects don't grow the heap, so the heap creeps toward the `GOGC` trigger more slowly, so cycles fire less often, so the cumulative GC-CPU fraction in `gctrace` drops and the mark-assist tax on your hot goroutines goes away. The microbenchmark of a single `Get` might show a wash; the *service* shows lower p99 and a smaller `2%`→`0.7%` GC fraction. You're not optimizing the call — you're starving the collector of work.

## Summary

- Go's GC is a **concurrent tri-color mark-sweep**: marking runs interleaved with your goroutines on your Ps, so cost appears as **stolen CPU + mark-assist latency tax**, not long pauses. Only two **sub-millisecond STW** windows remain per cycle (sweep termination, mark termination).
- White/grey/black sets track reachability; the **tri-color invariant** (no black→white-only pointer) is preserved by a **hybrid write barrier** (Dijkstra insertion + Yuasa deletion, Go 1.8+) injected around pointer writes *only during marking*. The barrier is why stacks don't need STW rescans — and why pointer-heavy structures cost more every cycle.
- The **pacer** triggers a cycle when the live heap grows by `GOGC`% (default 100) over the last cycle's live size, and modulates marking aggressiveness to finish right at the target. Higher `GOGC` = fewer GCs + more RAM; lower = the reverse.
- **`GOMEMLIMIT`** (Go 1.19+) is a *soft absolute* memory ceiling that overrides `GOGC` pacing as you approach it — essential for containers. **Gotcha:** if the live set truly exceeds it, the runtime won't free reachable memory; it spins in a **GC death spiral** at ~100% CPU instead of OOM-killing. Keep `GOGC` set alongside it and alarm on GC-CPU-fraction.
- Go is **non-generational and non-compacting**: no cheap nursery, no bump-pointer allocation, stable object addresses. This is *why* `sync.Pool` helps in Go (vs hurting on the JVM) and why cutting allocations matters — it lowers GC **frequency**.
- Observe with `GODEBUG=gctrace=1`: watch the cumulative **GC-CPU %** as your health number, read the `trigger->mark-term->live MB, goal` heap line, and remember the middle clock number is concurrent, not a pause. Attribute with the `alloc_space` heap profile.
- A `sync.Pool` win manifests as **fewer cycles and a lower GC-CPU fraction**, not a faster per-call benchmark — you're reducing the collector's workload, not speeding up the allocation.

**Next up:** Day 29 — `runtime/trace` and the execution tracer: capturing a trace, reading the goroutine/proc timelines, and pinpointing mark-assist stalls, scheduler latency, and syscall blocking that pprof's sampling can't show.
