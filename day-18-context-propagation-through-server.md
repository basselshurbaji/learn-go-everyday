# Day 18 — `context.Context` Propagation Through the Server

Yesterday closed on an uncomfortable fact: `srv.Shutdown(ctx)` **waits** for in-flight handlers but never cancels their request `context`. A handler blocked on a 40-second Postgres query sails right through a 25-second shutdown deadline, and then Kubernetes SIGKILLs you mid-query. Today is about closing that gap — wiring the server so that the *moment* a drain begins, every in-flight handler's `ctx.Done()` fires and they can abort their Postgres calls, gRPC fan-outs, and Redis pipelines themselves.

To do that you need to understand where a request's context actually *comes from*, which means the two server hooks almost nobody configures: `BaseContext` and `ConnContext`. Then we'll do request-scoped values the right way, because the `string`-keyed version you've probably seen is a latent collision bug.

## Where does `r.Context()` come from?

By default, every request's context is `context.Background()` with a bit of plumbing layered on. The `net/http` server builds it per connection and per request, and exposes two override points:

```go
srv := &http.Server{
    Addr:    ":8080",
    Handler: router,

    // Called ONCE, when the listener is created. Returns the root
    // context that every connection (and thus every request) descends from.
    BaseContext: func(l net.Listener) context.Context { ... },

    // Called ONCE PER ACCEPTED CONNECTION. Lets you derive a per-conn
    // context (e.g. stamp the remote addr, TLS state). Must return a
    // child of the ctx it's given.
    ConnContext: func(ctx context.Context, c net.Conn) context.Context { ... },
}
```

The lineage is: `BaseContext()` → (per connection) `ConnContext()` → (per request) the server adds cancellation tied to the connection closing → `r.Context()`. Every value you stash in the base context is visible in *every* handler, for the life of the process. That's exactly the lever we need for shutdown.

Contrast with Spring Boot: there's no equivalent root you control. Each request runs on a Tomcat worker thread, and "request scope" is a `ThreadLocal`-backed bean lifecycle managed by the container. You never see the parent of a request — the framework owns it. In Go the parent is yours, explicitly, as a value you construct.

## Making handlers shutdown-aware

Here's the pattern that fixes yesterday's gotcha. We create one cancelable context, hand it to `BaseContext` so it becomes the ancestor of every request context, and cancel it the instant we begin draining.

```go
package main

import (
	"context"
	"errors"
	"log"
	"net"
	"net/http"
	"os/signal"
	"syscall"
	"time"
)

func main() {
	// Root context that lives as long as the process should serve.
	rootCtx, cancelRoot := context.WithCancel(context.Background())
	defer cancelRoot()

	router := http.NewServeMux()
	router.HandleFunc("/work", func(w http.ResponseWriter, r *http.Request) {
		// r.Context() is now a descendant of rootCtx.
		select {
		case <-time.After(30 * time.Second): // simulate slow Postgres
			w.Write([]byte("done"))
		case <-r.Context().Done():
			// Fires on EITHER client disconnect OR shutdown drain.
			http.Error(w, "aborted: "+r.Context().Err().Error(), 503)
		}
	})

	srv := &http.Server{
		Addr:    ":8080",
		Handler: router,
		// Every request descends from rootCtx.
		BaseContext: func(_ net.Listener) context.Context { return rootCtx },
	}

	// Trap SIGTERM/SIGINT.
	sigCtx, stop := signal.NotifyContext(context.Background(),
		syscall.SIGTERM, syscall.SIGINT)
	defer stop()

	go func() {
		if err := srv.ListenAndServe(); err != nil &&
			!errors.Is(err, http.ErrServerClosed) {
			log.Fatalf("serve: %v", err)
		}
	}()

	<-sigCtx.Done() // SIGTERM arrived
	log.Println("draining...")

	// 1) Signal in-flight handlers to abort by canceling the ancestor.
	cancelRoot()

	// 2) Stop accepting + wait for handlers to actually return.
	shutdownCtx, cancel := context.WithTimeout(context.Background(), 25*time.Second)
	defer cancel()
	if err := srv.Shutdown(shutdownCtx); err != nil {
		log.Printf("shutdown: %v", err)
	}
	log.Println("bye")
}
```

The ordering is the whole point. `cancelRoot()` *before* `Shutdown` means every handler's `r.Context().Done()` closes immediately; well-behaved handlers (and `database/sql`, gRPC clients, `go-redis` — all of which honor context) unwind their downstream calls within milliseconds. Then `Shutdown` only has to wait for that unwinding, not for the full 30-second query. You've turned a guaranteed SIGKILL into a clean 50ms drain.

If you reverse the order — `Shutdown` first, then `cancelRoot` — you're back to yesterday's behavior: `Shutdown` waits the full deadline because nothing told the handlers to stop.

One subtlety worth internalizing: `r.Context()` is *already* canceled when the client disconnects (the server watches the TCP conn). By making it also a child of `rootCtx`, you've given it a second cancellation source. A handler's `select` on `<-r.Context().Done()` now correctly handles both "user gave up" and "server is shutting down" with one code path. That unification is idiomatic Go — one channel, multiple reasons.

## `ConnContext`: per-connection metadata

`BaseContext` is process-wide; `ConnContext` runs once per accepted TCP connection, which is the right place to stamp connection-level facts that every request on that connection shares:

```go
type connKey struct{}

srv.ConnContext = func(ctx context.Context, c net.Conn) context.Context {
	return context.WithValue(ctx, connKey{}, c.RemoteAddr().String())
}
```

Why here and not in middleware? With HTTP/1.1 keep-alive and HTTP/2 multiplexing, many requests reuse one connection. Computing the remote addr once per connection instead of once per request is a small win, but the real reason is correctness for things like the *original* peer address behind a connection-level proxy. Don't overuse it — for almost everything, request-scoped middleware is the right layer.

## Request-scoped values done right (the `string` key trap)

Here is a bug I've seen ship. A middleware stashes the request ID:

```go
// DON'T
ctx = context.WithValue(ctx, "request_id", id)
// ...later, in a different package...
id, _ := ctx.Value("request_id").(string)
```

`context.WithValue` keys are compared by *equality of interface values*. Two different packages that both use the literal string `"request_id"` (or worse, `"user"`) will silently read and overwrite each other's values. There's no namespacing — the key space is global and untyped. The `go vet` tool even flags this: "should not use basic type string as key in context.WithValue."

The fix is an unexported, zero-size, package-local type. It is impossible for another package to construct your key, so collisions are structurally impossible:

```go
package reqctx

import "context"

// unexported type → no other package can name it.
type ctxKey int

const (
	requestIDKey ctxKey = iota
	userKey
)

func WithRequestID(ctx context.Context, id string) context.Context {
	return context.WithValue(ctx, requestIDKey, id)
}

// Typed accessor — callers never touch the key or do the assertion.
func RequestID(ctx context.Context) (string, bool) {
	id, ok := ctx.Value(requestIDKey).(string)
	return id, ok
}
```

`ctxKey(0)` from your package and `ctxKey(0)` from another package are *different types*, so they never compare equal even with the same underlying int. Expose only the `With*`/getter functions; keep the key private. This is the same discipline Chi's own `middleware` package uses internally (`middleware.RequestIDKey` is a typed key, and `middleware.GetReqID(ctx)` is the typed accessor).

Wiring it through Chi middleware:

```go
func RequestIDMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		id := newID()
		ctx := reqctx.WithRequestID(r.Context(), id)
		w.Header().Set("X-Request-ID", id)
		next.ServeHTTP(w, r.WithContext(ctx)) // r.WithContext returns a shallow copy
	})
}
```

Note `r.WithContext(ctx)` — `*http.Request` is immutable with respect to its context; you can't mutate `r.ctx`, you derive a new request carrying the new context and pass *that* down. Every downstream middleware and the final handler see the value. This is the Go answer to Spring's `@RequestScope` beans and PHP's per-request superglobals: instead of an ambient container or a global `$_REQUEST`, the data rides explicitly on a value that's threaded through every call. More verbose, but there's no hidden lifecycle, no thread-affinity assumption that breaks the moment your handler spawns a goroutine.

That last point is the real-world payoff. A Spring `ThreadLocal` request value is invisible to any thread you hand work to — it silently returns null on a worker pool thread, a classic source of "works in dev, null in prod" bugs. A Go context value, by contrast, is captured by any goroutine you start *as long as you pass the context*:

```go
func handler(w http.ResponseWriter, r *http.Request) {
	ctx := r.Context()
	go func() {
		// WRONG if you used r.Context() here after handler returns —
		// it's canceled. For background work, derive a detached context:
		bg := context.WithoutCancel(ctx) // Go 1.21+: keeps values, drops cancellation
		id, _ := reqctx.RequestID(bg)
		publishKafkaAudit(bg, id)
	}()
	w.WriteHeader(202)
}
```

## The gotcha: the leaked-cancellation production bug

The nastiest context bug in a server isn't a collision — it's a **goroutine that outlives the request and keeps using the request's context**.

```go
// BUG
func handler(w http.ResponseWriter, r *http.Request) {
	go auditAsync(r.Context()) // <-- request ctx
	w.WriteHeader(202)         // handler returns immediately
}
```

The instant the handler returns and the response is written, the server may close/recycle the connection, which **cancels `r.Context()`**. Your `auditAsync` goroutine — meant to do fire-and-forget work — gets a context that's already `Done`. The Kafka publish or Postgres insert inside it fails with `context canceled`, intermittently, only under the timing where the response flushes before the goroutine's first context check. It passes every test and drops ~2% of audit events in production. The symptom (random `context canceled` on writes that "should have worked") is maddening because the code looks correct.

Two correct fixes depending on intent:

- **Fire-and-forget that should still respect shutdown:** derive from your *server* root, not the request: `ctx := context.WithoutCancel(r.Context())` (Go 1.21+) keeps the request's *values* (request ID, user) but severs the request's *cancellation*, while still being a child of `rootCtx` so a real shutdown can cancel it. Pre-1.21, manually copy the values you need into a fresh `context.Background()`.
- **Work that must finish even during shutdown:** don't tie it to any cancelable ancestor; use `context.Background()` and account for it separately in your drain (e.g. a `sync.WaitGroup` you wait on after `Shutdown`).

The mental model: a request context's *cancellation* is scoped to the request's lifetime. The moment you spawn work that should outlive the request, you must consciously decide which cancellation signal it should honor — and "the request's" is almost never the right answer.

## Summary

- Every `r.Context()` descends from `BaseContext` (process-wide, set once) → `ConnContext` (per TCP connection) → per-request cancellation tied to the connection. These hooks are *yours* to control, unlike Spring's container-owned request scope.
- To make `Shutdown` actually abort long handlers, give `BaseContext` a cancelable `rootCtx`, then on SIGTERM call `cancelRoot()` **before** `srv.Shutdown(ctx)`. Order matters: cancel first so handlers' `Done()` fires, then `Shutdown` only waits for fast unwinding instead of the full deadline.
- Because `r.Context()` is already canceled on client disconnect, making it a child of `rootCtx` gives handlers one `<-r.Context().Done()` path that covers both "client left" and "server draining."
- Request-scoped values must use an **unexported, typed key** (`type ctxKey int`), never a `string`. String keys share a global namespace and silently collide across packages; `go vet` flags them. Expose `With*`/getter funcs, keep the key private.
- `r.WithContext(ctx)` returns a shallow request copy — you thread the new context downward, you never mutate the request in place.
- Production gotcha: spawning a goroutine with `r.Context()` that outlives the handler gets a *canceled* context the moment the response flushes — intermittent `context canceled` on async writes. Use `context.WithoutCancel(r.Context())` (Go 1.21+) to keep values but drop the request's cancellation, or `context.Background()` for work that must survive shutdown.

**Next up:** Day 19 — `slog` structured logging at depth: `Handler` vs `Logger` split, attaching request-scoped attributes via `slog.With` and a context-aware handler, `slog.Group`/`LogValuer` for lazy/redacted fields, and a Chi middleware that pulls the request ID out of context into every log line without a global logger.
