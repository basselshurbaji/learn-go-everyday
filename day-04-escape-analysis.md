# Day 04 — Escape Analysis: Who Decides Where Your Memory Lives

**Area:** Performance & Profiling  
**Read time:** ~15 minutes

---

## The Core Idea

In Java, every object you `new` goes to the heap — the JVM's GC owns it from birth. In Go, the compiler decides: a variable might live on the goroutine's stack (fast, zero GC cost, freed when the function returns) or on the heap (slower allocation, GC pressure). This decision is made at compile time through a process called **escape analysis**.

You don't annotate this. You don't control it directly. But you *can* read the compiler's decisions — and that knowledge changes how you write hot-path code.

---

## Reading the Escape Report

```bash
go build -gcflags='-m=2' ./...
# or for a specific file:
go build -gcflags='-m' -o /dev/null main.go
```

The flag `-m` prints one-line decisions; `-m=2` prints the full reasoning chain. Look for lines like:

```
./main.go:14:2: moved to heap: msg
./main.go:22:13: *msg escapes to heap
./main.go:31:17: inlining call to fmt.Sprintf
```

"Moved to heap" means the compiler decided this variable cannot safely live on the stack.

---

## Why Variables Escape

### 1. Pointer outlives its function

```go
func newMessage(topic string) *KafkaMessage {
    msg := KafkaMessage{Topic: topic} // allocated here
    return &msg                       // pointer returned — must heap-allocate
}
```

The local variable `msg` must survive after `newMessage` returns, so it escapes. This is correct and expected — the compiler handles it.

### 2. Interface boxing

This one bites engineers constantly:

```go
type Processor interface {
    Process(ctx context.Context) error
}

func run(p Processor) {
    p.Process(ctx)
}

msg := &KafkaMessage{...}
run(msg) // msg's concrete type is boxed into an interface — may escape to heap
```

Passing a concrete value through an interface requires the runtime to store a pointer to the value alongside the type descriptor. If the value is small enough and the call doesn't truly escape, the compiler might stack-allocate it anyway — but this is fragile and worth verifying with `-m`.

### 3. Variadic `interface{}` / `any` arguments

The most common accidental escape pattern in production:

```go
// In your Kafka consumer loop — thousands of times per second:
log.Printf("consumed message key=%s offset=%d", msg.Key, msg.Offset)
```

`log.Printf` has the signature `Printf(format string, v ...any)`. Each argument in `v` is boxed into an `interface{}`. That boxing allocates on the heap. In a hot consumer loop processing 100k messages/sec, you've just created enormous GC pressure from log lines that are often disabled in production anyway.

**The fix:**

```go
// Option 1: Use a structured logger that avoids interface{} in hot paths
// zap's sugar-free API:
logger.Info("consumed message", zap.String("key", msg.Key), zap.Int64("offset", msg.Offset))

// Option 2: Guard the log call
if logger.Level() <= zap.DebugLevel {
    logger.Debug("consumed message", zap.String("key", msg.Key))
}
```

`zap`'s strongly-typed fields (`zap.String`, `zap.Int64`) avoid interface boxing entirely. This is the primary reason zap is dramatically faster than `log` or `logrus` in benchmarks.

---

## The Gotcha: Closures and Loop Variables

```go
// Kafka consumer dispatching handlers
messages := consumeBatch(ctx) // returns []*KafkaMessage

for _, msg := range messages {
    go func() {
        process(msg) // BUG: msg is captured by reference, not value
    }()
}
```

Here `msg` is a single variable that the loop reuses. All goroutines may see the *last* value. But there's also an escape angle: `msg` is captured by the closure, which means it now escapes to the heap even if it wouldn't otherwise.

**Correct:**

```go
for _, msg := range messages {
    msg := msg // shadow the loop variable — creates a new heap-allocated copy per iteration
    go func() {
        process(msg)
    }()
}
// In Go 1.22+, loop variables are per-iteration by default — this pattern is no longer needed
// but you'll see it everywhere in pre-1.22 codebases
```

---

## Benchmarking Escape Impact

```go
package main

import "testing"

type Result struct {
    Value int
}

// Returns pointer — heap escape
func heapAlloc(n int) *Result {
    return &Result{Value: n}
}

// Returns value — may stay on stack
func stackAlloc(n int) Result {
    return Result{Value: n}
}

func BenchmarkHeap(b *testing.B) {
    for i := 0; i < b.N; i++ {
        r := heapAlloc(i)
        _ = r
    }
}

func BenchmarkStack(b *testing.B) {
    for i := 0; i < b.N; i++ {
        r := stackAlloc(i)
        _ = r
    }
}
```

Run with:
```bash
go test -bench=. -benchmem ./...
```

You'll see `BenchmarkHeap` report allocations per operation (`allocs/op`) while `BenchmarkStack` shows zero. The wall-clock difference is usually small for a single allocation, but multiply by millions of Kafka messages and it compounds into measurable GC pauses.

---

## Practical Checklist for Hot Paths

| Pattern | Escapes? | Fix |
|---|---|---|
| `return &localVar` | Yes (intentional) | Accept it — this is normal |
| `log.Printf("...", x, y)` | Yes (boxing) | Use `zap` typed fields |
| Passing concrete value to `interface{}` param | Often | Avoid in tight loops |
| Closure capturing loop var | Yes | Shadow with `v := v` (pre-1.22) |
| `fmt.Sprintf` in hot path | Yes | `strconv` or pre-allocated buffer |
| Large struct passed by value | No (copied) | Pass pointer if struct > ~128 bytes |

---

## In Your gRPC Handlers

gRPC handlers are called per-request, not in tight loops, so heap pressure matters less. But if you have streaming RPCs or middleware that runs on every message:

```go
// Middleware that logs every gRPC call — fmt.Sprintf escapes here
func loggingInterceptor(ctx context.Context, req interface{}, info *grpc.UnaryServerInfo, handler grpc.UnaryHandler) (interface{}, error) {
    // This allocates on every call:
    method := fmt.Sprintf("grpc.method=%s", info.FullMethod)
    _ = method

    // Better: use pre-computed strings or zap fields
    logger.Info("grpc call", zap.String("method", info.FullMethod))
    return handler(ctx, req)
}
```

---

## Summary

- Go allocates on the stack when it can prove a value doesn't outlive its function; otherwise it escapes to the heap.
- Use `go build -gcflags='-m'` to read the compiler's decisions — don't guess.
- The most common unintentional escape in production code is **interface boxing in log calls**.
- Closures capture variables by reference; the captured variable escapes to the heap.
- `zap` with typed fields avoids boxing and is the standard solution for high-throughput services.
- `go test -benchmem` shows allocations per operation — zero allocs in hot paths is achievable and worth pursuing.
- In Go 1.22+, loop variable capture semantics changed; the `v := v` pattern is legacy but still common.

**Next up — Day 05:** Goroutines and channels at depth — buffered vs unbuffered, directional channel types, the `select` patterns that show up in every production Go service, and how `errgroup` keeps fan-out from leaking goroutines.
