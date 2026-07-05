# Day 08 — `sync/atomic` and the Go Memory Model

## The problem with "it works on my machine"

Go's memory model is not a philosophical nicety — it's a contract between your code and the compiler and CPU. Break the contract and you get data races that only reproduce under load, on different hardware, or after a compiler upgrade. Day 07 covered `sync.Mutex` and `sync.RWMutex` as the safe general-purpose tools. Today we go one layer deeper: what the compiler and CPU are actually *allowed to reorder*, and when a raw atomic operation is a precise, zero-overhead alternative to a lock.

---

## What the Go memory model actually says

The spec's core rule is **happens-before**: if event A happens-before event B, then B is guaranteed to observe A's effects. Without a happens-before edge between a write and a read on the same variable, the read is allowed to see any value — including a stale one, a partially-written one, or even a value that "hasn't been written yet" from the reader's perspective, because the CPU or compiler reordered the store.

Happens-before edges are created by:
- Channel send → channel receive (for unbuffered: receive → send completes)
- `sync.Mutex` Unlock → next Lock
- `sync.WaitGroup` Done → Wait returns
- `sync.Once` func return → Once.Do return (in any goroutine)
- **`sync/atomic` operations** — covered below

A plain variable access — reading `config.timeout` from two goroutines without synchronization — is a data race even if one goroutine only reads and the other only writes. The race detector will catch it; the compiler is allowed to cache the read in a register and never re-fetch from memory.

---

## What `sync/atomic` actually guarantees

An atomic operation in Go (and on x86/ARM) does three things:

1. **Atomicity**: the read-modify-write is indivisible — no goroutine sees a torn value.
2. **Ordering**: atomic ops are sequentially consistent with *other atomic ops on the same variable*. A `Store` happens-before any subsequent `Load` of the same address that observes the stored value.
3. **Visibility**: the runtime emits the appropriate memory barrier (MFENCE on x86, `dmb ish` on ARM64), ensuring the value written by one core is flushed to the coherence domain before any subsequent load.

What it does **not** guarantee: ordering relative to non-atomic accesses. You can use an atomic flag to guard a plain struct, but you still need to make sure all accesses to that struct go through the flag *and* that you don't introduce any non-atomic reads of it anywhere else. This is the trap.

---

## When atomic is sufficient — and when it isn't

### The single-value publish pattern (sufficient)

You have a config value that is reloaded periodically (say, from a Consul watch or an environment variable). Readers are in the hot path — every HTTP request, every Kafka message. Writers are rare. The value is a single pointer.

```go
package main

import (
	"fmt"
	"sync/atomic"
	"time"
)

type Config struct {
	RequestTimeout time.Duration
	KafkaTopic     string
	MaxRetries     int
}

// Global hot config — atomically swapped on reload.
var activeConfig atomic.Pointer[Config]

func init() {
	activeConfig.Store(&Config{
		RequestTimeout: 5 * time.Second,
		KafkaTopic:     "events.v2",
		MaxRetries:     3,
	})
}

// Called from every Chi handler — zero lock contention.
func currentConfig() *Config {
	return activeConfig.Load()
}

// Called from a background reload goroutine.
func reloadConfig(newCfg *Config) {
	activeConfig.Store(newCfg) // atomic pointer swap
}

func main() {
	// Simulate a reload while readers are running
	go func() {
		time.Sleep(100 * time.Millisecond)
		reloadConfig(&Config{
			RequestTimeout: 3 * time.Second,
			KafkaTopic:     "events.v3",
			MaxRetries:     5,
		})
		fmt.Println("config reloaded")
	}()

	for i := 0; i < 5; i++ {
		cfg := currentConfig()
		fmt.Printf("timeout=%s topic=%s\n", cfg.RequestTimeout, cfg.KafkaTopic)
		time.Sleep(50 * time.Millisecond)
	}
}
```

`atomic.Pointer[T]` was added in Go 1.19 and is the idiomatic replacement for the old `unsafe.Pointer` + `atomic.StorePointer` dance. It's generic, type-safe, and compiles to a single `LOCK XCHG` on x86.

Readers always get a consistent, fully-constructed `*Config` — because the pointer swap is atomic. They may see the old or the new config during the transition window, but they'll never see a half-written struct. The old `*Config` is garbage-collected once no goroutine holds a reference.

This is the **lock-free read path**: hundreds of concurrent HTTP handlers call `currentConfig()` with zero synchronization overhead, while the occasional reload goroutine does one atomic store.

### When atomic is NOT sufficient — the compound action trap

Atomic guarantees individual operations are indivisible. It does not make sequences of operations atomic. This is exactly the same problem as `i++` on a shared integer:

```go
// WRONG — data race even though Load and Add are individually atomic
func incrementCounterRacy(c *atomic.Int64) {
	v := c.Load()
	// Another goroutine can run here and also load the same v
	c.Store(v + 1) // both goroutines store the same result; one increment is lost
}

// CORRECT — use Add, which is a single atomic read-modify-write
func incrementCounter(c *atomic.Int64) {
	c.Add(1)
}

// CORRECT — use CompareAndSwap for conditional updates
func setIfLarger(c *atomic.Int64, newVal int64) {
	for {
		old := c.Load()
		if newVal <= old {
			return
		}
		if c.CompareAndSwap(old, newVal) {
			return
		}
		// Lost the race — retry
	}
}
```

The same trap applies to `atomic.Pointer`: if you need to read the pointer, inspect the struct, and conditionally swap a *new* struct built from the old one, you need a CAS loop — or a mutex if the logic is complex enough that a CAS loop becomes unreadable.

---

## The gotcha: using atomic for one field but not others

This is a real production bug pattern:

```go
type Server struct {
	mu       sync.Mutex
	draining atomic.Bool // set to true during graceful shutdown
	queue    []Request   // protected by mu
}

func (s *Server) Drain() {
	s.draining.Store(true)
	// Now drain the queue...
	s.mu.Lock()
	defer s.mu.Unlock()
	// process remaining items
}

func (s *Server) Enqueue(r Request) {
	if s.draining.Load() { // fast path — no lock needed
		return
	}
	s.mu.Lock()
	defer s.mu.Unlock()
	// RACE: draining could become true right here, after the Load but before Lock
	// We might still enqueue a request after drain starts
	if s.draining.Load() { // re-check under lock
		s.mu.Unlock()
		return
	}
	s.queue = append(s.queue, r)
}
```

The first `draining.Load()` is a fast-path optimization: avoid acquiring the mutex when clearly shutting down. But because setting `draining` and acquiring the mutex in `Drain()` are two separate steps with no combined atomicity, a request can slip through after drain starts. The fix is either: always check `draining` under the mutex, or make `Drain()` hold the mutex when it sets `draining`. The atomic flag is fine for the *optimization* (avoid a lock on the common path) as long as you re-check under the lock when it matters.

---

## Atomic vs RWMutex: the real performance comparison

```go
package main

import (
	"sync"
	"sync/atomic"
	"testing"
)

var (
	mu      sync.RWMutex
	muVal   *Config
	atomVal atomic.Pointer[Config]
)

var cfg = &Config{RequestTimeout: 5e9}

func BenchmarkRWMutexRead(b *testing.B) {
	muVal = cfg
	b.RunParallel(func(pb *testing.PB) {
		for pb.Next() {
			mu.RLock()
			_ = muVal
			mu.RUnlock()
		}
	})
}

func BenchmarkAtomicRead(b *testing.B) {
	atomVal.Store(cfg)
	b.RunParallel(func(pb *testing.PB) {
		for pb.Next() {
			_ = atomVal.Load()
		}
	})
}
```

On a modern multi-core machine, `atomic.Load` is typically **5–10× faster** than `RWMutex.RLock/RUnlock` under high read concurrency — not because RWMutex is slow in isolation, but because its internal state is itself an atomic counter that saturates the cache line under contention. For a config pointer loaded on every request, this difference compounds.

---

## Practical pattern: hot config in a Chi middleware

```go
package middleware

import (
	"net/http"
	"sync/atomic"
	"time"
)

type RateLimitConfig struct {
	RequestsPerSecond int
	BurstSize         int
}

var rateLimitCfg atomic.Pointer[RateLimitConfig]

func init() {
	rateLimitCfg.Store(&RateLimitConfig{RequestsPerSecond: 100, BurstSize: 20})
}

// RateLimit is a Chi middleware. It reads config atomically — no lock on hot path.
func RateLimit(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		cfg := rateLimitCfg.Load() // atomic read, ~1ns
		_ = cfg.RequestsPerSecond  // use to configure limiter
		next.ServeHTTP(w, r)
	})
}

// UpdateRateLimitConfig is called from your config watcher goroutine.
func UpdateRateLimitConfig(rps, burst int) {
	rateLimitCfg.Store(&RateLimitConfig{
		RequestsPerSecond: rps,
		BurstSize:         burst,
	})
}

// Simulate a background watcher (Consul, file watch, etc.)
func StartConfigWatcher() {
	go func() {
		ticker := time.NewTicker(30 * time.Second)
		for range ticker.C {
			// fetch new config from wherever
			UpdateRateLimitConfig(200, 40)
		}
	}()
}
```

Every request goes through the middleware — thousands per second. The config pointer is loaded atomically with no lock. The watcher goroutine swaps the pointer at most once per 30 seconds. Old config objects are freed by the GC once all in-flight requests complete.

---

## Summary

- The Go memory model requires explicit **happens-before** edges to guarantee visibility of writes across goroutines. Plain variables with no synchronization are a data race, even if "only one goroutine writes."
- `sync/atomic` operations provide atomicity (no torn reads), sequential consistency among atomic ops on the same variable, and the appropriate memory barriers for cross-core visibility.
- `atomic.Pointer[T]` (Go 1.19+) is the type-safe way to publish a pointer atomically — the canonical pattern for a hot config value that is read on every request and written rarely.
- Atomics are sufficient for **single-variable publish**: one goroutine stores, many goroutines load. They are **not sufficient** for compound actions (read-modify-write sequences involving multiple variables or conditionals) — use a CAS loop or a mutex.
- The subtle trap: mixing atomic and non-atomic accesses on related state creates races that atomics don't prevent. Re-check under a lock when the consequence of a race matters.
- Under high read concurrency, `atomic.Load` outperforms `RWMutex.RLock/RUnlock` by 5–10× because RWMutex's internal state is itself a contended cache line.

**Next up:** Generics at depth — type parameters, constraints, type inference, and why `~T` in a constraint is not the same as `T`.
