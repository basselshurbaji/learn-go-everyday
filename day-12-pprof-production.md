# Day 12 — `pprof` in Production

## Attaching the HTTP Profiler to a Live Chi Server, Reading CPU/Heap Profiles, and Interpreting Flame Graphs

---

### How pprof Actually Works

Before touching the HTTP endpoint, it's worth knowing what you're instrumenting.

`pprof` is a **sampling profiler**. For CPU profiles, the Go runtime installs a `SIGPROF` signal handler (on Unix) that fires at ~100 Hz (every 10ms). Each time it fires, the runtime captures the current goroutine's stack. After 30 seconds of profiling, you have ~3,000 stack samples. The profile is just a frequency count: "this call chain appeared N times." Functions that appear in more samples used more CPU.

For heap profiles, the mechanism is different: the allocator records a sample every 512KB of allocations (configurable via `runtime.MemProfileRate`). Each sample captures the current stack at the time `malloc` was called. So the heap profile tells you where memory was allocated, not necessarily what's alive.

This distinction — **allocation site vs. live objects** — will matter when you're reading profiles.

---

### Attaching pprof to a Chi Server

The standard `net/http/pprof` package registers its handlers on `http.DefaultServeMux` via `init()`. If you're using Chi (or any custom router), you need to explicitly mount them.

```go
package main

import (
    "net/http"
    "net/http/pprof"

    "github.com/go-chi/chi/v5"
)

func main() {
    r := chi.NewRouter()

    // Mount pprof on a dedicated sub-router — easier to lock down with auth middleware
    r.Mount("/debug", debugRouter())

    // Your actual API routes
    r.Get("/api/tracks/{id}", getTrackHandler)

    http.ListenAndServe(":8080", r)
}

func debugRouter() http.Handler {
    r := chi.NewRouter()

    // Optionally: add internal-only auth middleware here
    // r.Use(internalAuthMiddleware)

    r.HandleFunc("/pprof/", pprof.Index)
    r.HandleFunc("/pprof/cmdline", pprof.Cmdline)
    r.HandleFunc("/pprof/profile", pprof.Profile)   // CPU profile (30s by default)
    r.HandleFunc("/pprof/symbol", pprof.Symbol)
    r.HandleFunc("/pprof/trace", pprof.Trace)

    // The rest are runtime profiles exposed via pprof.Handler
    r.Handle("/pprof/goroutine", pprof.Handler("goroutine"))
    r.Handle("/pprof/heap", pprof.Handler("heap"))
    r.Handle("/pprof/allocs", pprof.Handler("allocs"))
    r.Handle("/pprof/block", pprof.Handler("block"))
    r.Handle("/pprof/mutex", pprof.Handler("mutex"))

    return r
}
```

**Critical: never expose `/debug/pprof` to the internet.** A CPU profile blocks a goroutine for 30 seconds and sends megabytes of stack data to whoever asked. Mount it behind an auth middleware, bind it to a separate internal port, or keep it on a unix socket. A common pattern at companies running Kubernetes is to bind the debug server to `127.0.0.1` and access it via `kubectl port-forward`.

```go
// Separate internal debug server — never touches the load balancer
go func() {
    http.ListenAndServe("127.0.0.1:6060", nil) // DefaultServeMux has pprof registered
}()

// Public API server
http.ListenAndServe(":8080", r)
```

---

### Capturing Profiles

Once the server is running:

```bash
# CPU profile — 30 seconds of sampling
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30

# Heap profile — live allocations right now
go tool pprof http://localhost:6060/debug/pprof/heap

# All allocations since process start (includes already-GC'd objects)
go tool pprof http://localhost:6060/debug/pprof/allocs

# Goroutine dump — great for diagnosing leaks
go tool pprof http://localhost:6060/debug/pprof/goroutine
```

This downloads the profile and drops you into an interactive REPL. The most useful commands:

```
(pprof) top10             # top 10 functions by samples
(pprof) top10 -cum        # top 10 by cumulative (includes callees) — usually more useful
(pprof) list getTrack     # annotated source for functions matching "getTrack"
(pprof) web               # open a flame graph in the browser (requires graphviz)
(pprof) png > out.png     # render call graph to file
```

For modern Go (1.21+), the web UI is significantly better:

```bash
go tool pprof -http=:9090 http://localhost:6060/debug/pprof/profile?seconds=30
```

This opens a full web UI with flame graphs, source annotation, and filtering — much better than the CLI for real investigation.

---

### Reading a Flame Graph

The flame graph is the fastest way to see where time is going. The axes are counterintuitive until you understand them:

- **X-axis**: sample frequency — wider = more samples = more time. The left/right position is **alphabetical**, not temporal.
- **Y-axis**: call stack depth — bottom is the oldest frame (e.g., `main`), top is the newest (the hot leaf).

```
┌─────────────────────────────────────────────────────────────────────┐
│  main.main                                                          │ ← entry
│  ┌──────────────────────────────────┐  ┌──────────────────────────┐│
│  │  (*Server).ServeHTTP             │  │  runtime.gcBgMarkWorker  ││ ← GC overhead
│  │  ┌──────────────────┐ ┌─────────┤  └──────────────────────────┘│
│  │  │ getTrackHandler  │ │ other   │                               │
│  │  │ ┌─────────────┐  │ │        │                               │
│  │  │ │ json.Marshal│  │ │        │                               │ ← hot leaf
│  │  └─┴─────────────┴──┘ └────────┘                               │
└─────────────────────────────────────────────────────────────────────┘
```

**Wide plateaus are the hot spots.** A wide `json.Marshal` block means your handlers are spending significant time on serialization. A wide `runtime.mallocgc` means heavy allocation pressure. A wide `gcBgMarkWorker` means GC is eating CPU — which is usually a symptom of allocations elsewhere.

**Flat vs. cumulative** in `top`:
- `flat`: time spent *in* this function, not its callees. A function with high flat is a leaf doing real work.
- `cum`: time spent in this function *and everything it calls*. A handler's `cum` includes Postgres query time, JSON marshaling, everything.

---

### Heap Profile Deep Dive

The heap profile has four views, and confusing them wastes diagnostic time:

| View | Command | What it shows |
|------|---------|---------------|
| `inuse_space` | `go tool pprof -inuse_space` | Bytes allocated but not yet GC'd right now |
| `inuse_objects` | `-inuse_objects` | Object count allocated but not GC'd |
| `alloc_space` | `-alloc_space` | Total bytes ever allocated (default for `allocs` profile) |
| `alloc_objects` | `-alloc_objects` | Total objects ever allocated |

For a **memory leak**, start with `inuse_space` — you want to know what's alive and growing. For **GC pressure** (latency spikes, high CPU), use `alloc_space` — you want to know what's being allocated rapidly, even if it's collected quickly.

Real example: a Kafka consumer that was unmarshaling Protobuf inside a tight loop:

```go
// Before — allocates a new Track on every message
func (c *Consumer) handleMessage(msg kafka.Message) error {
    var track pb.Track
    if err := proto.Unmarshal(msg.Value, &track); err != nil {
        return err
    }
    return c.store.Save(&track)
}
```

```
(pprof) top5 -alloc_space
Showing top 5 nodes out of 43
      flat  flat%   sum%        cum   cum%
   850.2MB 42.51% 42.51%   850.2MB 42.51%  google.golang.org/protobuf/proto.Unmarshal
   310.4MB 15.52% 58.03%   310.4MB 15.52%  encoding/json.Marshal
   ...
```

`proto.Unmarshal` allocating 850MB total is a red flag. The fix is pooling the message struct:

```go
var trackPool = sync.Pool{
    New: func() any { return new(pb.Track) },
}

func (c *Consumer) handleMessage(msg kafka.Message) error {
    track := trackPool.Get().(*pb.Track)
    defer func() {
        proto.Reset(track) // zero the fields before returning to pool
        trackPool.Put(track)
    }()

    if err := proto.Unmarshal(msg.Value, track); err != nil {
        return err
    }
    return c.store.Save(track)
}
```

`proto.Reset` is critical — without it, old field values leak into the next consumer's message.

---

### Gotcha: The `allocs` vs `heap` Profile Confusion

The most common mistake: grabbing the `heap` profile and wondering why you don't see your allocating function.

`/debug/pprof/heap` is a **snapshot of live objects** (inuse). If your allocation is short-lived — allocate, use, discard — it may have been GC'd by the time you take the snapshot. You'll see low numbers and think nothing's wrong.

Use `/debug/pprof/allocs` instead. It records **every allocation** since process start, regardless of whether it was collected. This is where allocation hot-spots show up.

```bash
# WRONG for allocation hot-spots:
go tool pprof http://localhost:6060/debug/pprof/heap

# RIGHT for allocation hot-spots:
go tool pprof -alloc_space http://localhost:6060/debug/pprof/allocs
```

---

### Gotcha: Block and Mutex Profiles Are Off by Default

Block profiling (time goroutines spend blocked on channel operations or sync primitives) and mutex profiling require explicit opt-in at startup:

```go
func init() {
    // Block profiling: sample every blocking event (1 = sample all, higher = sample fraction)
    runtime.SetBlockProfileRate(1)

    // Mutex profiling: 1 = sample all mutex contention events
    runtime.SetMutexProfileFraction(1)
}
```

Setting rate to 1 (sample everything) has non-trivial overhead in high-throughput services. Use a fraction (e.g., 10 or 100) in production, or enable only during an active investigation.

If you're debugging a gRPC handler that seems slow but the CPU profile is flat, the block profile often reveals the real culprit — goroutines blocked on a database pool, a Redis `GET`, or an internal channel.

---

### A Realistic Profiling Session

Scenario: your track recommendation endpoint p99 crept up 40ms over two weeks. CPU profile shows:

```
(pprof) top10 -cum
      flat  flat%   sum%        cum   cum%
     0.01s   0.1%   0.1%      4.20s 42.0%  main.getRecommendationsHandler
     0.01s   0.1%   0.2%      3.10s 31.0%  encoding/json.Marshal
     0.40s   4.0%   4.2%      0.40s  4.0%  runtime.mallocgc
     ...
```

`json.Marshal` at 31% cumulative with `mallocgc` underneath it is a classic pattern. `encoding/json` uses reflection and allocates heavily. Solutions: switch to `github.com/bytedance/sonic` (drop-in replacement, 3-5x faster), use `jsoniter`, or for protobuf-backed APIs, respond directly with `proto.Marshal` and set `Content-Type: application/x-protobuf`.

---

### Summary

- pprof is a **sampling profiler** — CPU at ~100 Hz via SIGPROF, heap via allocator sampling every 512KB.
- Mount pprof handlers explicitly on Chi; never expose to the internet — use an internal port or auth middleware.
- Use `-http=:9090` for the web UI with flame graphs rather than the CLI for real investigations.
- Flame graph x-axis = sample frequency (not time order); wide = hot.
- **`/allocs` profile** is what you want for allocation hot-spots; **`/heap`** is for live memory / leak detection.
- `inuse_space` shows current live allocations; `alloc_space` shows total allocations over time.
- Block and mutex profiles are off by default — enable with `SetBlockProfileRate` and `SetMutexProfileFraction`.
- Pooling with `sync.Pool` + `proto.Reset` (for Protobuf) eliminates allocation pressure in high-throughput consumers.

**Next up — Day 13:** Functional options — Go's canonical pattern for optional configuration, why it beats constructors and builder structs, and how to design APIs that won't break callers when you add new options.
