# Day 03 — Context Propagation: The Cancellation Tree

**Area:** Production Engineering  
**Read time:** ~15 minutes

---

## The ABCs: What Is a Context and Why Does It Exist?

Before any internals — the motivation. In Java/Spring Boot you often solve two cross-cutting problems with separate mechanisms: request timeouts (thread interrupts, `@Transactional(timeout=...)`) and request-scoped data (ThreadLocal, MDC). In Go, both are solved by a single, explicit value you carry through every function call: `context.Context`.

**Problem 1 — Deadlines.** An HTTP request comes in. It calls Postgres, which calls Redis, which calls an external API. Any of those can hang. You want a single 3-second budget that covers *all* of them, not a separate timeout on each hop. Context does this.

**Problem 2 — Cancellation.** The client disconnects mid-flight. You want every downstream call — the DB query, the Redis fetch, the outbound HTTP call — to stop immediately rather than waste resources finishing work nobody will read. Context does this too.

**Problem 3 — Request-scoped values.** A trace ID set in the HTTP middleware needs to reach a logging call five layers deep without you threading it through every function signature. Context carries it.

The mechanism is simple: you create a context at the entry point of a request, pass it as the *first argument* to every function that does I/O, and those functions pass it further down. It's just a value — no globals, no magic, no thread-locals.

```go
// The three things you do with a context, in one snippet:

func handleCreateUser(w http.ResponseWriter, r *http.Request) {
    // 1. Derive a child with a deadline from the incoming request context
    ctx, cancel := context.WithTimeout(r.Context(), 3*time.Second)
    defer cancel() // always — explained below

    // 2. Pass it to every I/O call
    user, err := createUser(ctx, r.Body)
    if err != nil {
        // 3. Inspect why it failed
        if errors.Is(err, context.DeadlineExceeded) {
            http.Error(w, "timeout", http.StatusGatewayTimeout)
            return
        }
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }

    json.NewEncoder(w).Encode(user)
}

func createUser(ctx context.Context, body io.Reader) (*User, error) {
    // ctx flows into every downstream call unchanged
    if err := validateWithRedis(ctx, body); err != nil {
        return nil, err
    }
    return insertIntoPostgres(ctx, body)
}
```

Notice `ctx` is always the **first parameter** — this is a hard Go convention, not a style preference. Linters will flag it if you put it elsewhere.

### The four methods on the interface

```go
type Context interface {
    Done()      <-chan struct{}        // closed when this context is cancelled/timed out
    Err()       error                  // nil until Done is closed; then Canceled or DeadlineExceeded
    Deadline() (deadline time.Time, ok bool) // the deadline, if any was set
    Value(key any) any                 // retrieve a stored value by key
}
```

`Done()` returns a **channel** (more on channels in a future day). The key mental model: when the context is cancelled or times out, that channel gets *closed*. Closed channels are immediately readable in Go — so any goroutine blocking on `<-ctx.Done()` wakes up instantly. The `Err()` method then tells you *why*: `context.Canceled` (someone called `cancel()`) or `context.DeadlineExceeded` (time ran out).

### The constructor functions

```go
context.Background()              // root context — use at main(), test setup, server startup
context.TODO()                    // placeholder when you haven't wired ctx yet; grep-friendly

context.WithCancel(parent)        // manual cancellation: returns (ctx, cancelFunc)
context.WithTimeout(parent, d)    // auto-cancels after duration d
context.WithDeadline(parent, t)   // auto-cancels at absolute time t
context.WithValue(parent, k, v)   // attach a value; does NOT add cancellation
```

Every `With*` call takes a *parent* and returns a *child* that inherits the parent's deadline and cancellation, plus whatever new behaviour you added. This parent-child relationship is the cancellation tree — covered next.

---

## What `context.Context` Actually Is (Under the Hood)

You've seen `ctx context.Context` in every Go signature. The interface is tiny:

```go
type Context interface {
    Deadline() (deadline time.Time, ok bool)
    Done()      <-chan struct{}
    Err()       error
    Value(key any) any
}
```

But the *implementation* is a linked list of nodes — a **cancellation tree**. Every `WithCancel`, `WithTimeout`, and `WithDeadline` wraps a parent context in a new node and registers itself as a child. When a parent is cancelled, Go's runtime walks the child list and closes every `Done()` channel synchronously, depth-first.

The concrete types live in `context/context.go`:

```
background (root, never cancels)
  └─ cancelCtx         ← WithCancel
       └─ timerCtx     ← WithTimeout / WithDeadline (embeds cancelCtx + a *time.Timer)
            └─ valueCtx ← WithValue (no cancellation, just a key/value wrapper)
```

`valueCtx` is the *only* node that doesn't participate in propagation — it just delegates `Done()`, `Err()`, and `Deadline()` upward to its parent. This matters for a subtle reason you'll hit below.

---

## Propagation: What "Cancellation Flows Down" Really Means

```go
func handleRequest(w http.ResponseWriter, r *http.Request) {
    ctx, cancel := context.WithTimeout(r.Context(), 5*time.Second)
    defer cancel()

    result, err := fetchFromPostgres(ctx)
    // ...
}

func fetchFromPostgres(ctx context.Context) ([]Row, error) {
    rows, err := db.QueryContext(ctx, "SELECT ...")
    // If the HTTP client disconnects, r.Context() is cancelled.
    // That cancellation propagates into our WithTimeout child,
    // which cancels fetchFromPostgres' QueryContext — Postgres
    // driver unblocks and returns ctx.Err().
    return scanRows(rows)
}
```

The Postgres driver (`pgx` / `database/sql`) checks `ctx.Done()` in a select loop internally. When the channel closes it unblocks, rolls back any in-flight transaction, and returns `context.Canceled` or `context.DeadlineExceeded`. Same story for `grpc.Invoke`, `redis.Do`, and most Kafka consumer poll loops that accept a context.

In Spring Boot, cancellation across layers is manual — you'd check `Thread.interrupted()` or use `CompletableFuture.cancel()`. In Go it's structural: the tree topology *is* the cancellation contract.

---

## The `WithCancel` vs `WithTimeout` Choice

```go
// WithTimeout: deadline relative to NOW
ctx, cancel := context.WithTimeout(parent, 2*time.Second)
defer cancel()

// WithDeadline: absolute wall-clock time
deadline := time.Now().Add(2 * time.Second)
ctx, cancel := context.WithDeadline(parent, deadline)
defer cancel()
```

`WithTimeout` is syntactic sugar over `WithDeadline`. They both set a `*time.Timer` that calls `cancel()` when it fires. The `cancel()` func you get back does two things:
1. Removes this node from the parent's child list (prevents a memory leak).
2. Closes `Done()` and sets `Err()`.

**Always call `cancel()`, even if you think you'll hit the deadline first.** If the operation completes before the deadline, the `timerCtx` node stays registered under the parent until `cancel()` is called. In a high-throughput Chi handler or gRPC server this accumulates live nodes that hold references to goroutines — a slow leak.

---

## Gotcha: Detached Context for Background Work

This is the most common production bug with contexts.

**Scenario:** A gRPC handler receives a request, does its work, then fires off a Kafka message as an async side-effect. You pass the request context to the Kafka producer.

```go
func (s *Server) CreateOrder(ctx context.Context, req *pb.CreateOrderRequest) (*pb.CreateOrderResponse, error) {
    order, err := s.db.InsertOrder(ctx, req)
    if err != nil {
        return nil, err
    }

    // BUG: when the gRPC call returns, ctx is cancelled.
    // The Kafka publish may fail immediately with context.Canceled.
    go s.kafka.Publish(ctx, "orders.created", order)

    return &pb.CreateOrderResponse{Id: order.Id}, nil
}
```

The gRPC framework cancels the request context when the handler returns. Your goroutine races against that cancellation — and loses on every fast path.

**Fix: detach the context before handing it to background work.**

```go
// detachedCtx carries values (trace IDs, auth tokens) from the
// original context, but is NOT cancelled when the parent is.
type detachedCtx struct{ parent context.Context }

func (d detachedCtx) Deadline() (time.Time, bool)  { return time.Time{}, false }
func (d detachedCtx) Done() <-chan struct{}          { return nil }
func (d detachedCtx) Err() error                    { return nil }
func (d detachedCtx) Value(key any) any             { return d.parent.Value(key) }

func Detach(ctx context.Context) context.Context {
    return detachedCtx{ctx}
}
```

Then:

```go
go s.kafka.Publish(
    context.WithTimeout(Detach(ctx), 5*time.Second),
    "orders.created",
    order,
)
```

The detached context inherits values (trace IDs, user info stored via `WithValue`) but won't be cancelled when the gRPC handler returns. You still give it a fresh deadline so it can't run forever.

---

## Value Propagation: The Right and Wrong Way

`context.WithValue` is for *request-scoped* data that crosses API boundaries without changing function signatures: trace IDs, auth principals, request IDs.

```go
type ctxKey string // unexported type — prevents collisions across packages

const (
    CtxKeyTraceID ctxKey = "trace_id"
    CtxKeyUserID  ctxKey = "user_id"
)

// Middleware sets it:
func TraceMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        traceID := r.Header.Get("X-Trace-Id")
        ctx := context.WithValue(r.Context(), CtxKeyTraceID, traceID)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

// Deep in the call stack, a Postgres helper reads it:
func queryWithTrace(ctx context.Context, db *sql.DB, query string) (*sql.Rows, error) {
    traceID, _ := ctx.Value(CtxKeyTraceID).(string)
    slog.Info("query", "trace_id", traceID, "sql", query)
    return db.QueryContext(ctx, query)
}
```

**What not to do:** store mutable state, large structs, or anything that's a proper function parameter. `context.Value` lookup is a linear walk up the chain — each `valueCtx` node checks its own key and delegates up. In a deep chain with many `WithValue` calls, this is O(n). For 5–10 values it's fine; for 50 it's a smell that signals you're using context as a grab-bag.

---

## Checking Cancellation Without Blocking

In a Kafka consumer loop you can't just `return` on cancel — you need to drain gracefully.

```go
func (c *Consumer) Run(ctx context.Context) error {
    for {
        select {
        case <-ctx.Done():
            return ctx.Err()
        default:
        }

        msg, err := c.reader.FetchMessage(ctx) // also respects ctx
        if err != nil {
            if errors.Is(err, context.Canceled) || errors.Is(err, context.DeadlineExceeded) {
                return err
            }
            return fmt.Errorf("fetch: %w", err)
        }

        if err := c.process(ctx, msg); err != nil {
            return fmt.Errorf("process: %w", err)
        }

        if err := c.reader.CommitMessages(ctx, msg); err != nil {
            return fmt.Errorf("commit: %w", err)
        }
    }
}
```

The `select` with a `default` is a non-blocking check — it reads `ctx.Done()` without parking the goroutine. This lets you exit fast if the context was cancelled between messages, without waiting for the next `FetchMessage` call to surface the cancellation.

---

## Contrasting with Java

In Spring Boot you'd typically handle timeout at the `@RestController` level with `spring.mvc.async.request-timeout`, or wrap futures with `orTimeout()`. Cancellation doesn't flow through your service layers unless you explicitly plumb `Future.cancel()` everywhere — and database drivers don't usually check it. In Go, because `context.Context` is *the* first-class cancellation primitive and every standard library I/O call accepts it, cancellation propagates as a matter of course.

---

## Summary

- `context.Context` is a linked cancellation tree; `WithCancel`/`WithTimeout`/`WithDeadline` add nodes, `WithValue` adds key/value overlays.
- Always `defer cancel()` immediately after `WithTimeout`/`WithCancel` to avoid node leaks.
- **Never pass a request context to a goroutine that outlives the request** — detach it and give it a fresh deadline.
- `WithValue` keys should be unexported types to prevent cross-package collisions; look-up is O(depth), so keep chains shallow.
- Non-blocking cancellation checks (`select { case <-ctx.Done(): default: }`) are idiomatic in long-running loops.

---

**Next up — Day 04:** Escape analysis — stack vs heap allocation decisions, reading `-gcflags='-m'` output, the interface boxing gotcha hiding in your log calls, and what `go test -benchmem` is actually counting.
