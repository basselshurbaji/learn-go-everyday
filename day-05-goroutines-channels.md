# Day 05 — Goroutines & Channels at Depth

**Area:** Concurrency & Runtime Internals  
**Read time:** ~15 minutes

---

## Channels: What They Are and How They Differ from Reactive Frameworks

If you've used RxJava or Reactive Swift, you have good mental footing here — but channels are deliberately simpler, and the differences matter.

In RxJava, an `Observable` is a **lazy, declarative pipeline**. You define a chain of operators (`map`, `filter`, `flatMap`) that describe how data should flow, then subscribe to start it. The framework manages threading, backpressure, and lifecycle. The abstraction is rich but the surface area is enormous — you're dealing with `Schedulers`, `Subjects`, `Flowable` vs `Observable`, and a lot of implicit magic.

A Go channel is a **typed, concurrency-safe queue**. No operators, no scheduler abstraction, no subscription model. It's a value you create, pass around, send into, and receive from — explicitly, in plain code. Concurrency is handled by goroutines you write yourself, not by the framework.

The key conceptual shifts:

| Reactive (RxJava / Rx Swift) | Go channels |
|---|---|
| Push-based: source drives delivery | Pull-based: receiver pulls when ready |
| Operators transform the stream declaratively | You write the transformation logic in plain Go |
| Backpressure is a framework concern | Backpressure is buffer size — you control it |
| Subscription = lifecycle management | Channel + goroutine = lifecycle you own |
| `Observable.just(x)` creates a stream | `ch <- x` sends a value; no wrapping needed |
| `Subject` bridges imperative → reactive | A plain `chan` is already both |

The payoff of Go's simpler model: you can read any channel-based code and reason about it with only a handful of rules. There's no operator zoo to memorise. The tradeoff: you're responsible for things RxJava did for you — closing channels, avoiding leaks, propagating cancellation.

One more difference worth naming: Reactive frameworks are built around **streams that can error and complete**. Go channels only carry values — errors and completion signals are explicit. You either send an error as part of the value type (e.g. a `Result` struct), close the channel to signal completion, or use `errgroup` to track errors from goroutines on the side. You'll see all three patterns today.

With that framing, here's how channels actually work.

---

## The Basics: Creating and Using a Channel

```go
ch := make(chan int)      // unbuffered channel of ints
ch := make(chan int, 10)  // buffered channel, capacity 10

ch <- 42      // send — blocks until a receiver is ready (unbuffered) or buffer has room
v := <-ch     // receive — blocks until a sender sends
v, ok := <-ch // ok is false if the channel is closed and drained
```

Channels are first-class values — you pass them to functions, return them, store them in structs. The zero value of a channel is `nil`; sending or receiving on a nil channel blocks forever (this is a useful property, covered below). Closing a closed channel panics.

**Unbuffered vs buffered in one sentence each:**

- **Unbuffered** (`make(chan T)`): sender and receiver must both be ready at the same moment. It's a handshake — neither side proceeds until the other shows up. Think of it like a synchronous function call across goroutines.
- **Buffered** (`make(chan T, N)`): the sender can deposit up to N values and keep going without waiting. The receiver drains at its own pace. Think of it like a queue sitting between producer and consumer.

The choice isn't about speed — it's about whether you want the two sides coupled in time or not. The deeper implications of each are what the rest of this lesson is about.

---

You know `go func()` starts a goroutine and channels pass data between them. This lesson goes deeper — into the memory guarantees channels give you, the traps in buffered vs unbuffered choices, how directional channel types make APIs self-documenting, and how `errgroup` replaced `sync.WaitGroup` for almost all fan-out work in production services.

---

## What a Goroutine Actually Costs

From Day 02 you know the GMP model. A goroutine starts at a **2 KB stack** (not 1 MB like a Java thread) that grows on demand up to 1 GB by default. Spawning a goroutine is roughly 3–4 µs; spawning a thread is 10–100x that.

This matters because in your Kafka consumer you might legitimately want one goroutine per message in a batch:

```go
for _, msg := range batch {
    msg := msg // capture — pre-Go 1.22 required, safe habit either way
    go handleMessage(ctx, msg)
}
```

But raw `go func()` with no lifecycle management is almost always wrong in production. You'll see why shortly.

---

## Unbuffered Channels: Synchronisation Points

An unbuffered channel (`make(chan T)`) has zero capacity. A send blocks until a receiver is ready, and a receive blocks until a sender sends. Both sides rendezvous at that point — this is a **happens-before** guarantee baked into the memory model.

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    done := make(chan struct{}) // idiomatic signal channel: zero-size struct

    go func() {
        time.Sleep(50 * time.Millisecond)
        fmt.Println("worker done")
        done <- struct{}{} // blocks until main receives
    }()

    <-done // blocks until goroutine sends
    fmt.Println("main exiting")
}
```

The Go memory model guarantees: **a send on a channel happens-before the corresponding receive completes.** So anything written in the goroutine before `done <- struct{}{}` is visible to main after `<-done`. No mutex needed here.

---

## Buffered Channels: Decoupling, Not Just Speed

A buffered channel (`make(chan T, N)`) has capacity N. Sends don't block until the buffer is full; receives don't block until it's empty. This decouples producer and consumer pace — but it shifts the guarantee slightly:

> **The Nth send** happens-before **the (N-K)th receive** completes (where K is the buffer size).

In practice: buffered channels are useful when you want to bound concurrency without tight coupling. A common pattern in Kafka consumers — limit how many messages you process in parallel:

```go
func processBatch(ctx context.Context, msgs []kafka.Message) error {
    sem := make(chan struct{}, 10) // max 10 concurrent handlers

    for _, msg := range msgs {
        msg := msg
        sem <- struct{}{} // acquire slot — blocks if 10 already running
        go func() {
            defer func() { <-sem }() // release slot when done
            handleMessage(ctx, msg)
        }()
    }

    // drain: wait for all in-flight to finish
    for i := 0; i < cap(sem); i++ {
        sem <- struct{}{}
    }
    return nil
}
```

This is a **semaphore pattern** — the buffered channel is acting as a token pool, not a data pipe. You'll see this regularly.

---

## Directional Channel Types

Channels can be typed as send-only or receive-only. This makes function signatures self-documenting and prevents misuse at compile time:

```go
func producer(out chan<- int) {   // can only send
    for i := 0; i < 5; i++ {
        out <- i
    }
    close(out)
}

func consumer(in <-chan int) {    // can only receive
    for v := range in {           // range on channel stops when channel is closed
        fmt.Println(v)
    }
}

func main() {
    ch := make(chan int, 5)       // bidirectional — can be passed as either direction
    go producer(ch)
    consumer(ch)
}
```

`range` over a channel is one of Go's most idiomatic patterns — it receives until the channel is closed and drained. Forgetting to `close` causes the consumer to block forever.

**In your gRPC stack:** server-side streaming handlers are essentially producers — you can model them with a `chan<- *pb.Response` to make the data flow direction explicit in internal APIs.

---

## select: The Goroutine's Switch Statement

`select` waits on multiple channel operations simultaneously, choosing whichever is ready. If multiple are ready, it picks one at random (not in order).

```go
func fanIn(ctx context.Context, a, b <-chan string) <-chan string {
    out := make(chan string)
    go func() {
        defer close(out)
        for {
            select {
            case v, ok := <-a:
                if !ok { a = nil } // nil channel blocks forever — disables this case
                else { out <- v }
            case v, ok := <-b:
                if !ok { b = nil }
                else { out <- v }
            case <-ctx.Done():
                return
            }
            if a == nil && b == nil {
                return
            }
        }
    }()
    return out
}
```

The **nil channel trick** is important: assigning a closed channel to `nil` permanently disables that `select` case without restructuring your loop. You'll use this when merging streams of gRPC responses or Kafka partitions.

A `select` with a `default` case is **non-blocking** — it fires immediately if no channel is ready:

```go
select {
case msg := <-ch:
    process(msg)
default:
    // nothing ready right now — continue doing other work
}
```

---

## Gotcha: Goroutine Leak from Abandoned Channels

This is one of the most common production bugs in Go services:

```go
func fetchUser(id string) <-chan *User {
    ch := make(chan *User) // unbuffered
    go func() {
        user := db.GetUser(id) // takes 2s
        ch <- user             // blocks if nobody is receiving
    }()
    return ch
}

// Caller:
ctx, cancel := context.WithTimeout(ctx, 500*time.Millisecond)
defer cancel()

select {
case user := <-fetchUser("u-42"):
    // use user
case <-ctx.Done():
    return nil, ctx.Err() // ← we returned, but the goroutine is STILL blocked on ch <- user
}
```

The goroutine spawned inside `fetchUser` is now stuck trying to send on a channel that nobody will ever receive from. It leaks — permanently, until the process exits. In a service handling thousands of requests per second, leaked goroutines accumulate and eventually exhaust memory.

**Fix:** pass the context in and make the goroutine respect cancellation:

```go
func fetchUser(ctx context.Context, id string) <-chan *User {
    ch := make(chan *User, 1) // buffer of 1 — send never blocks even if caller left
    go func() {
        user := db.GetUser(id)
        select {
        case ch <- user:
        case <-ctx.Done(): // caller is gone — discard result, let goroutine exit
        }
    }()
    return ch
}
```

The buffer of 1 is another common fix: even if the caller has moved on, the goroutine can always complete its send and exit cleanly.

---

## errgroup: The Right Way to Fan Out

`sync.WaitGroup` is fine for fire-and-forget, but in service code you always care about errors from goroutines. `errgroup` (from `golang.org/x/sync/errgroup`) handles that:

```go
import "golang.org/x/sync/errgroup"

func enrichTrack(ctx context.Context, trackID string) (*EnrichedTrack, error) {
    g, ctx := errgroup.WithContext(ctx) // ctx cancels if any goroutine errors

    var track   *Track
    var lyrics  *Lyrics
    var credits *Credits

    g.Go(func() error {
        var err error
        track, err = trackRepo.Get(ctx, trackID)
        return err
    })
    g.Go(func() error {
        var err error
        lyrics, err = lyricsService.Get(ctx, trackID)
        return err
    })
    g.Go(func() error {
        var err error
        credits, err = creditsService.Get(ctx, trackID)
        return err
    })

    if err := g.Wait(); err != nil {
        return nil, fmt.Errorf("enrichTrack: %w", err)
    }
    return &EnrichedTrack{Track: track, Lyrics: lyrics, Credits: credits}, nil
}
```

Key behaviours of `errgroup`:
- `g.Wait()` blocks until all goroutines return.
- If any goroutine returns a non-nil error, `g.Wait()` returns that error (the first one; others are discarded).
- The `ctx` from `errgroup.WithContext` is cancelled when the first error fires — in-flight goroutines should check it and exit early.
- There's no goroutine leak: all goroutines must return before `Wait` unblocks.

For bounded concurrency with `errgroup`, use `SetLimit`:

```go
g.SetLimit(10) // at most 10 goroutines running at once
```

This replaces the semaphore pattern from earlier with something cleaner and error-aware.

---

## Summary

- Unbuffered channels are synchronisation points — the memory model guarantees visibility across them without mutexes.
- Buffered channels decouple pace; the semaphore pattern uses them to bound concurrency.
- Directional channel types (`chan<-`, `<-chan`) make API intent explicit and prevent misuse at compile time.
- `range` over a channel runs until the channel is closed — always `close` the sending end when done.
- In `select`, nil channels block forever — assign a closed channel to `nil` to disable a case cleanly.
- **Goroutine leaks** happen when a goroutine blocks on a send/receive that nobody will ever complete — a buffer of 1 or a `ctx.Done()` case is the fix.
- `errgroup` is the idiomatic replacement for raw `WaitGroup` whenever fan-out goroutines can fail.

---

**Next up — Day 06:** Error design — custom error types vs sentinel errors, the unwrap protocol internals, wrapping chains across Postgres and gRPC boundaries, and the nil-wrapping gotcha that silently breaks error checks.
