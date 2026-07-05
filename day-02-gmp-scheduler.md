# Day 02 — The GMP Scheduler: How Go Runs Your Goroutines

**Focus area:** Concurrency & Runtime Internals

---

## What the GMP Model Actually Is

When you write `go handle(ctx, req)`, you're not spawning a thread. You're creating a **goroutine** — a user-space task managed entirely by the Go runtime. The runtime decides when it runs, on which OS thread, and when it yields. Understanding this changes how you reason about blocking, performance, and subtle bugs.

The runtime has three actors:

- **G (Goroutine):** The unit of work. Starts with a ~2KB stack that grows dynamically. Cheap to create — thousands are routine.
- **M (Machine/OS Thread):** A real OS thread. Calls into the kernel, does actual CPU work. Created and managed by the runtime, not you.
- **P (Processor):** The scheduler's work queue + context. You have `GOMAXPROCS` of them (defaults to CPU count). An M must hold a P to run Goroutines.

The relationship: **M needs a P to run Gs. A P holds a local run queue of Gs.**

```
P0 (local queue: G3, G4)       P1 (local queue: G7)
    |                               |
    M0 (running G1)             M1 (running G5)
```

When M0 finishes G1, it grabs the next G from P0's local queue. When P0's queue empties, M0 **steals** half of P1's queue — this is **work stealing**, and it's why goroutines don't pile up on one core while another sits idle.

---

## What Happens When a Goroutine Blocks

This is where GMP earns its keep — and where Java's model looks expensive by comparison.

**In Java/Spring Boot:** a blocking call (JDBC query, HTTP client) parks the OS thread. Under Tomcat's default config, you have ~200 threads. 200 slow Postgres queries = thread starvation. You add connection pools, thread pools, async reactive wrappers, and complexity explodes.

**In Go:** the runtime distinguishes two kinds of blocking.

### 1. Network / file I/O → non-blocking via netpoller

```go
// Your gRPC handler calls a Postgres query:
rows, err := db.QueryContext(ctx, "SELECT id FROM tracks WHERE id = $1", trackID)
```

Internally, `database/sql` uses `net.Conn` backed by a non-blocking socket. When the query is waiting for the network response, the goroutine **parks** — it's removed from the run queue and the M picks up another G. The OS thread is *never* blocked. When the socket becomes readable, the **netpoller** (epoll/kqueue under the hood) wakes the goroutine and re-queues it.

### 2. Syscalls that *do* block the OS thread

Some syscalls can't be made non-blocking: `cgo`, `os.File` disk reads (on most systems), certain `sync.Mutex` contention paths. When an M makes one of these, the runtime **detaches the P** from M and hands it to another M (or creates a new M). This is called a **"handoff."**

```
Before syscall:   M0 holds P0, running G5
During syscall:   M0 blocks in kernel — P0 detached → M1 picks up P0 → continues running other Gs
After syscall:    M0 returns, tries to steal a P; if none available, G5 goes on global run queue, M0 sleeps
```

This is why Go can handle tens of thousands of concurrent Kafka consumers without choking — each consumer goroutine is parked, not burning a thread.

---

## The Real Gotcha: Tight CPU Loops Don't Yield

Goroutines are **cooperatively preempted** at safe points: function calls, channel ops, certain runtime checks. But Go 1.14+ added **asynchronous preemption** via signals (SIGURG) to handle this better. Still, you can starve the scheduler:

```go
// BAD: infinite tight loop in a goroutine — starves other goroutines on same P
func processMessages(msgs []kafka.Message) {
    for {
        for _, m := range msgs {
            process(m)  // pure CPU, no function calls with scheduler checks
        }
    }
}
```

In practice this is rare but bites in:
- CPU-bound goroutines with inlined hot loops (inlining removes call sites = fewer preemption points)
- Old Go versions (< 1.14) where preemption was purely cooperative

**Fix:** call `runtime.Gosched()` to voluntarily yield, or restructure the loop to include I/O or channel operations, which are natural yield points.

```go
import "runtime"

for {
    for _, m := range msgs {
        process(m)
    }
    runtime.Gosched() // yield to scheduler, let other goroutines run
}
```

---

## Observing the Scheduler

```go
// Run with: GODEBUG=schedtrace=1000 go run main.go
// Prints scheduler state every 1000ms:
// SCHED 1000ms: gomaxprocs=8 idleprocs=6 threads=10 spinningthreads=1 idlethreads=3 runqueue=0 [0 0 0 0 0 0 0 2]
//                                                                                                  ^ per-P local queue lengths
```

The `[0 0 0 0 0 0 0 2]` shows P7 has 2 goroutines queued. If you see one P's number consistently high while others are 0, work stealing should balance it — if it doesn't, your goroutines may be pinned with `runtime.LockOSThread()`.

---

## Runnable Example: Watching Work Stealing

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
	"time"
)

func main() {
	runtime.GOMAXPROCS(2) // only 2 Ps, so stealing is visible

	var wg sync.WaitGroup
	results := make(chan int, 100)

	// Spawn 20 goroutines doing fake CPU work
	for i := 0; i < 20; i++ {
		wg.Add(1)
		i := i
		go func() {
			defer wg.Done()
			sum := 0
			for j := 0; j < 1_000_000; j++ {
				sum += j
			}
			results <- sum + i
		}()
	}

	go func() {
		wg.Wait()
		close(results)
	}()

	total := 0
	for r := range results {
		total += r
	}
	fmt.Println("Total:", total)

	// Run with: GODEBUG=schedtrace=500 go run main.go
	// You'll see Ps stealing from each other as the queues drain unevenly
	_ = time.Now()
}
```

---

## Summary

- Go's runtime multiplexes goroutines onto OS threads via three actors: **G** (goroutine), **M** (OS thread), **P** (scheduler context + run queue)
- Network/file I/O blocks the *goroutine*, not the thread — the netpoller wakes it when the socket is ready, so one M can keep many Gs in flight
- Raw syscalls (cgo, disk I/O) *do* block the M — the runtime detaches the P and hands it to another M so other goroutines aren't stalled
- Work stealing keeps Ps busy: when a P's local queue empties, it steals half of another P's queue
- Tight CPU loops without function calls can starve the scheduler — call `runtime.Gosched()` or restructure to include natural yield points
- `GODEBUG=schedtrace=1000` gives a live view of queue depths, spinning threads, and idle Ps

---

**Next up — Day 03:** Context propagation — the cancellation tree, `WithTimeout`/`WithDeadline`, context leaks, and how to pass context correctly through Kafka consumers and gRPC handlers.
