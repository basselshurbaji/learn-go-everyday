# Day 07 — The `sync` Package Internals: Mutexes, `sync.Map`, and `sync.Pool`

The `sync` package is deceptively simple on the surface — a handful of types, straightforward API. But the decisions you make here show up directly in throughput, latency tail, and GC pause times under load. This lesson goes past the docs into the internals: what `RWMutex` actually costs, when `sync.Map` is a trap, and how `sync.Pool` prevents GC from hammering your gRPC or Kafka hot paths.

---

## `Mutex` vs `RWMutex` — the real cost model

`sync.Mutex` is a fair mutex backed by a futex on Linux. When contended, goroutines spin briefly (active spinning, ~4 iterations checking `runtime_canSpin`) before parking on the runtime's internal semaphore. The semaphore queue is FIFO to prevent starvation — but Go 1.9+ introduced **starvation mode**: if a goroutine waits more than 1ms, the mutex enters starvation mode and hands ownership directly to the head of the queue, bypassing newly-arriving goroutines entirely.

**What this means in practice:** under high contention, `Mutex` adds latency spikes at the tail, not the mean. A goroutine handling a Kafka consumer message might park for hundreds of microseconds behind a burst of REST request goroutines. If you're tracking p99 latency, this is where it shows up.

`RWMutex` solves the read-heavy case: multiple readers can hold the lock simultaneously; a writer blocks until all readers release. But the internals are more expensive than you'd expect:

```go
// sync/rwmutex.go (simplified)
type RWMutex struct {
    w           Mutex  // held if there are pending writers
    writerSem   uint32 // semaphore for writers to wait for completing readers
    readerSem   uint32 // semaphore for readers to wait for completing writers
    readerCount atomic.Int32 // number of pending readers
    readerWait  atomic.Int32 // number of departing readers when writer arrived
}
```

Every `RLock()` does an atomic increment of `readerCount`. Every `RUnlock()` does an atomic decrement. Atomics are cheap — but not free. Under **write contention**, a writer sets `readerCount` to a large negative sentinel (`-rwmutexMaxReaders`). Now every `RLock()` sees the sentinel, parks, and gets queued on `readerSem`. This means a single writer can stall every reader goroutine across your entire service simultaneously.

### The gotcha: `RWMutex` is slower than `Mutex` for write-heavy workloads

```go
// Benchmark: write-heavy cache update
// Mutex:   ~85 ns/op under 8-goroutine contention
// RWMutex: ~140 ns/op (atomic overhead + writer/reader semaphore dance)
```

Rule of thumb: use `RWMutex` only when reads outnumber writes by at least **5:1**. A Redis-style local cache that's written on every cache miss (which in a cold-start scenario is frequent) is *not* a good fit.

**Production gotcha — upgrading a read lock:** There is no upgrade operation in Go. This pattern deadlocks:

```go
mu.RLock()
val := cache[key]
if val == nil {
    mu.RUnlock()
    mu.Lock()         // another goroutine may have already written between these two lines
    cache[key] = compute()
    mu.Unlock()
    return cache[key] // fine, but you've done redundant compute
}
mu.RUnlock()
return val
```

The window between `RUnlock` and `Lock` means two goroutines can both compute and write. For a cache this is often tolerable (idempotent compute), but for a sequence number generator or a deduplication table, it's a bug.

---

## `sync.Map` — when it helps, when it's a trap

`sync.Map` is not a general-purpose replacement for a mutex-guarded map. It's tuned for two specific access patterns:
1. **Write-once, read-many** — entries are written at startup or rarely, then read at high frequency.
2. **Disjoint key sets per goroutine** — each goroutine mostly reads and writes its own keys.

The internal structure has two maps: a `read` map (an `atomic.Pointer` to an immutable snapshot) and a `dirty` map (guarded by a `Mutex`). `Load` on a key that exists in `read` is entirely lock-free — one atomic pointer load, one map lookup. That's fast.

```go
type Map struct {
    mu     Mutex
    read   atomic.Pointer[readOnly] // lock-free reads against this
    dirty  map[any]*entry           // guarded by mu
    misses int
}
```

But every `Store` that introduces a **new key** takes the mutex, promotes the `dirty` map to `read`, and rebuilds `dirty`. After `misses` exceeds the dirty map length, a full promotion occurs. If you have high write cardinality (e.g., per-request keys), every store triggers lock contention and map copying — you've built a worse-performing mutex-guarded map with more allocations.

### Concrete comparison for a Kafka consumer's per-partition offset tracker:

```go
// Pattern A: sync.Map — looks clean, performs poorly for high-write cardinality
var offsets sync.Map

func commitOffset(partition int32, offset int64) {
    offsets.Store(partition, offset)
}

func getOffset(partition int32) (int64, bool) {
    v, ok := offsets.Load(partition)
    if !ok {
        return 0, false
    }
    return v.(int64), true
}

// Pattern B: mutex-guarded map — more verbose, predictable and faster here
type OffsetTracker struct {
    mu      sync.RWMutex
    offsets map[int32]int64
}

func (t *OffsetTracker) Commit(partition int32, offset int64) {
    t.mu.Lock()
    t.offsets[partition] = offset
    t.mu.Unlock()
}

func (t *OffsetTracker) Get(partition int32) (int64, bool) {
    t.mu.RLock()
    v, ok := t.offsets[partition]
    t.mu.RUnlock()
    return v, ok
}
```

For a Kafka consumer with a fixed number of partitions (say 32), the `OffsetTracker` pattern wins: the key set is small and stable, writes happen on every message, and `RWMutex` handles the read/write ratio well. `sync.Map` shines when you have a large registry of handlers or routes registered at boot and read millions of times per second.

---

## `sync.Pool` — GC pressure valve in hot paths

Every gRPC request, every Kafka message, and every REST handler creates short-lived objects — serialization buffers, `proto.Message` scratch space, `[]byte` slices for encoding. These objects are allocated, used for microseconds, and then collected. Under load, this drives up allocation rate and GC frequency, and GC pauses stall your goroutines.

`sync.Pool` is the solution. It maintains a per-P (per-processor) pool of objects. On `Get`, it checks the local P's pool first — no locking needed. On `Put`, the object goes back to the local P's pool. Objects survive across GC cycles as a "victim cache" (introduced in Go 1.13), giving them one extra GC cycle before being collected, smoothing out the allocation spike pattern.

```go
var bufPool = sync.Pool{
    New: func() any {
        // Pre-allocate a 4KB buffer — typical for a small protobuf message
        b := make([]byte, 0, 4096)
        return &b
    },
}

// In your gRPC handler:
func (s *server) GetTrack(ctx context.Context, req *pb.TrackRequest) (*pb.TrackResponse, error) {
    bufPtr := bufPool.Get().(*[]byte)
    buf := (*bufPtr)[:0] // reset length, keep capacity

    defer func() {
        *bufPtr = buf
        bufPool.Put(bufPtr)
    }()

    // Use buf for intermediate serialization work
    buf = appendTrackData(buf, req.TrackId)
    // ... build response from buf
    return buildResponse(buf), nil
}
```

**Gotcha: `sync.Pool` objects are not zeroed on return.** Whatever was in the buffer when you `Put` it is still there when the next goroutine calls `Get`. Always reset state before use:

```go
// WRONG — leaks data between requests
buf := *bufPool.Get().(*[]byte)
// buf may contain previous request's data

// RIGHT
bufPtr := bufPool.Get().(*[]byte)
buf := (*bufPtr)[:0] // slice to zero length, reuse backing array
```

This is a real data-leak class of bug in production — one request's serialized payload can appear in another request's buffer if you skip the reset. In a music streaming API context, that could mean one user's track metadata appearing in another user's response.

**Gotcha: Don't store pointers to Pool objects.** If a goroutine holds a reference to the object after `Put`, and another goroutine gets the same object from `Get` and mutates it, you have a data race. The pool is not a cache — it's a reuse mechanism for short-lived scratch space.

```go
// Don't do this:
func process(msg *kafka.Message) {
    bufPtr := bufPool.Get().(*[]byte)
    go func() {
        // This goroutine outlives the put below — data race!
        processAsync(*bufPtr)
    }()
    bufPool.Put(bufPtr) // returned too early
}
```

### Sizing tip for `sync.Pool`

Don't `Put` oversized buffers back — they'll crowd out normal-sized ones and inflate memory. Cap returns:

```go
defer func() {
    if cap(buf) > 64*1024 { // don't pool buffers that grew past 64KB
        return
    }
    *bufPtr = buf
    bufPool.Put(bufPtr)
}()
```

---

## Quick decision tree

| Scenario | Tool |
|---|---|
| Single writer, single reader, simple critical section | `sync.Mutex` |
| Many readers, rare writers (>5:1 ratio) | `sync.RWMutex` |
| Write-once registry, read millions/sec | `sync.Map` |
| High-write-cardinality shared state | `sync.RWMutex` + plain map |
| Hot-path scratch allocations (buffers, proto scratch) | `sync.Pool` |

---

## Summary

- `Mutex` is fair and starvation-resistant; watch for tail latency under burst contention, not mean latency.
- `RWMutex` pays per-atomic on every `RLock`/`RUnlock`; it's slower than `Mutex` for write-heavy workloads despite the name implying otherwise.
- There is no lock upgrade — the `RLock → Lock` pattern has a race window; design around it.
- `sync.Map` is a write-once, read-many structure; high write cardinality makes it slower than a plain mutex-guarded map.
- `sync.Pool` is per-P, lock-free on the hot path, and survives one GC cycle via the victim cache — always reset pooled objects before use, and don't hold references after `Put`.

**Next up:** `sync/atomic` and the memory model — happens-before guarantees, when an atomic load/store is sufficient (and when it isn't), and how to use `atomic.Pointer` to build a lock-free read path for a hot config value.
