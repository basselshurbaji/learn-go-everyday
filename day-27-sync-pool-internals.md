# Day 27 — `sync.Pool` internals: per-P caches, the victim that survives one GC, and the reset-or-leak trap

Day 07 introduced `sync.Pool` in one breath as a "GC pressure valve," and Day 26 ended on the note that the runtime cache-line-pads its own per-P structures. Today we crack `sync.Pool` open. It is not a generic object pool, not a connection pool, and not a cache — it is a very specific, GC-coupled, per-P data structure whose entire design exists to recycle short-lived allocations on a hot path without paying for a lock. Understanding *why* it's shaped the way it is tells you exactly when it helps and when it silently corrupts your data.

## The shape: a per-P cache, not a shared bag

A `Pool` is not one shared collection behind a mutex. Internally it holds a *per-P* array of `poolLocal` structures — one slot per logical processor `P` (recall the GMP model from Day 02). Each `poolLocal` has two parts:

```
poolLocal:
  private  any          // exactly one object, owned solely by this P
  shared   poolChain     // a lock-free deque of objects this P produced
```

`Get` and `Put` start by *pinning* the goroutine to its current P (`runtime_procPin`, which disables preemption for the duration). Pinned, the goroutine is the only one that can touch its P's `private` slot, so `private` needs **no atomics and no locking at all** — it's the fast path. `Put` stashes into `private` if empty; `Get` grabs from `private` first.

When `private` is taken, the code falls back to `shared`, which is a `poolChain` — a lock-free doubly-linked list of ring buffers (`poolDequeue`). The owning P pushes and pops at the *head* (single-producer, cheap). *Other* Ps, when their own caches are empty, **steal** from the *tail* of your `shared` queue. This is the same work-stealing philosophy as the scheduler: each P works mostly on its own data, and only reaches across to a neighbor when starved. The result is that under normal load almost every `Get`/`Put` is a contention-free, P-local operation.

```go
var bufPool = sync.Pool{
    New: func() any { return new(bytes.Buffer) }, // called only when all caches are empty
}

func handle(w http.ResponseWriter, r *http.Request) {
    buf := bufPool.Get().(*bytes.Buffer)
    buf.Reset()             // <-- critical, see the gotcha
    defer bufPool.Put(buf)

    buf.WriteString("response for ")
    buf.WriteString(r.URL.Path)
    w.Write(buf.Bytes())
}
```

## The victim cache: surviving exactly one GC

Here is the part that distinguishes `sync.Pool` from anything you'd build yourself. **The pool is emptied by the garbage collector.** At the *start* of every GC, the runtime runs a registered hook (`poolCleanup`). Without mitigation that would mean: GC fires, pool goes empty, and the instant your hot path resumes it allocates a fresh object for *every* `Get` — an allocation storm precisely when the GC is already busy. The classic sawtooth-of-doom.

The fix is a **victim cache**. `poolCleanup` doesn't just discard the primary cache — it *moves* the primary into a `victim` slot, and discards whatever was in `victim` before:

```
GC cycle N:    primary -> victim,   old victim -> GC'd
```

So an object survives **exactly one** GC cycle in the victim before being collected. `Get`'s lookup order is therefore: my `private` → my `shared` → steal from other Ps' `shared` → **victim cache** → `New()`. The victim layer smooths the cliff: objects allocated just before a GC are still reachable right after it, so the post-GC burst is served from the victim instead of from fresh allocations. The flip side — and a real consequence — is that **a pooled object is not kept alive indefinitely**; idle pool contents are released within two GC cycles. `sync.Pool` is a *recycler of currently-churning* allocations, never a place to "keep N objects warm" the way a JDBC connection pool keeps connections. If your access pattern is bursty with long quiet gaps, the pool will be empty by the time the next burst arrives.

## Two gotchas that bite in production

**1. `Get` can return `nil`.** If you don't set `New`, an empty pool returns `nil` — `Get()` is "give me a recycled one *if you have it*," not "give me one." Always either set `New` or nil-check. With `New` set, the `.(*T)` assertion is safe because `New` controls the type.

**2. The reset-or-leak trap — the one that corrupts data.** A pooled object comes back **with its previous contents intact**. `sync.Pool` does nothing to clear it. Forget to reset and you serve stale bytes from a previous request. This is acute with the Protobuf-in-a-Kafka-consumer pattern, where pooling decoded messages is a common allocation win:

```go
var msgPool = sync.Pool{New: func() any { return new(pb.Event) }}

func process(raw []byte) error {
    msg := msgPool.Get().(*pb.Event)
    proto.Reset(msg)              // <-- MUST reset; Unmarshal MERGES into existing state
    defer msgPool.Put(msg)

    if err := proto.Unmarshal(raw, msg); err != nil {
        return err
    }
    // ... use msg ...
    return nil
}
```

`proto.Unmarshal` *merges* into the target rather than overwriting it: repeated fields get **appended to**, and fields absent from the wire keep their old values. Skip `proto.Reset` and message N's repeated fields accrete onto message N+1 — a silent, intermittent data-corruption bug that only shows under pool reuse (so it passes every low-traffic test and surfaces in production). The mirror image is just as dangerous: never `Put` an object back while you still hold a slice or pointer aliasing into it (e.g. a `[]byte` returned from `buf.Bytes()` after the buffer was returned to the pool) — the next `Get` can hand that same backing array to another goroutine and you get a data race plus garbled output.

**Bonus footgun — store pointers, not values.** `Put(x)` takes an `any`. Putting a non-pointer (`Put(buf)` where `buf` is a `bytes.Buffer` value, or `Put([1024]byte{})`) forces the value to be boxed into the interface, which **allocates** — defeating the entire purpose. Always pool `*T`. `staticcheck` flags this as `SA6002`.

## Why this is alien coming from the JVM

Coming from Spring/Java, deliberate object pooling feels retro — and on the JVM it usually *is*, because escape analysis plus bump-pointer TLAB allocation plus a generational collector make young-object churn nearly free, so pooling often *hurts* (it promotes objects to old gen and adds indirection). Go's GC is **non-generational** and non-compacting; there's no cheap young generation to lean on, so recycling genuinely large or genuinely high-frequency allocations is a real win — but only for the narrow case `sync.Pool` targets: many identical, short-lived, immediately-discarded objects on a hot path. It is GC-aware (the victim cache), P-local (work-stealing, lock-free fast path), and ephemeral by design. Use it for per-request buffers, per-message decode targets, and `[]byte` scratch space — not as a cache, not for anything whose lifetime you need to control, and never without resetting on the way in.

## Summary

- A `Pool` is a **per-P** structure: each P has a `private` slot (single object, no locking because the goroutine is pinned to its P) and a `shared` lock-free deque. `Get`/`Put` are contention-free on the fast path; other Ps **work-steal** from the tail of your `shared` queue when starved.
- **The GC empties the pool.** A `poolCleanup` hook at the start of each GC moves the primary cache to a **victim** slot and discards the old victim, so an object survives **exactly one** GC cycle. This smooths the post-GC allocation cliff but means pooled objects are *not* kept warm — within two GCs an idle pool is empty.
- `Get` lookup order: `private` → own `shared` → steal from other Ps → victim → `New()`.
- **`Get` returns `nil`** if `New` is unset and the pool is empty — set `New` or nil-check.
- **Reset on the way in.** Pooled objects retain their old contents; `proto.Unmarshal` *merges*, so a missing `proto.Reset` makes repeated fields from one Kafka message bleed into the next — silent corruption that only appears under reuse. Never `Put` an object you still alias.
- **Pool pointers, not values** — putting a non-pointer boxes it into `any` and allocates, defeating the point (`staticcheck SA6002`).
- Unlike the JVM (where pooling young objects usually hurts thanks to escape analysis + TLAB + generational GC), Go's non-generational GC makes `sync.Pool` a real win — but only for high-frequency, short-lived, identical objects on a hot path.

**Next up:** Day 28 — the Go garbage collector itself: the concurrent tri-color mark-sweep, write barriers, `GOGC`/`GOMEMLIMIT` and the pacer, and why a `sync.Pool` win shows up as fewer GC cycles, not faster ones.
