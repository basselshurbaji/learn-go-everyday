# Day 17 — `http.Server` Internals: The Four Timeout Knobs, Slowloris, and Graceful Shutdown

Yesterday we went inside the HTTP *client* — the connection pool, the per-host-2 trap, the body-drain contract. Today we flip to the *server*. Specifically: the four timeout fields on `http.Server`, why every one of them defaults to **zero** (= no limit), what an attacker or a flaky mobile client does with that, and how `Shutdown(ctx)` actually drains in-flight requests on a Chi router during a deploy.

If your Anghami REST service runs `http.ListenAndServe(addr, router)` — or even `r.Run()` under the hood of a framework — you are running with all four timeouts disabled. That's a production liability, not a default.

## The request lifecycle, and where each timeout bites

A single HTTP/1.1 request on the server side moves through phases, and each timeout fences off a different phase:

```
  client connects
        │
        ├─ sends request line + headers ──────► [ReadHeaderTimeout]
        │
        ├─ sends body (POST/PUT) ──────────────► [ReadTimeout covers headers+body]
        │
   your handler runs
        │
        └─ you write response ─────────────────► [WriteTimeout]

  connection idle, kept alive between requests ► [IdleTimeout]
```

Here's the server with all four set — this is what you should be shipping:

```go
srv := &http.Server{
    Addr:    ":8080",
    Handler: router, // your Chi mux

    ReadHeaderTimeout: 5 * time.Second,  // time to receive request headers
    ReadTimeout:       15 * time.Second, // time to receive headers + full body
    WriteTimeout:      20 * time.Second, // time to write the whole response
    IdleTimeout:       90 * time.Second, // keep-alive idle between requests
}
log.Fatal(srv.ListenAndServe())
```

The semantics are precise and easy to get wrong:

- **`ReadHeaderTimeout`** — measured from when the connection is accepted until the request headers are fully read. This is the one that stops slowloris (below). Cheapest insurance you can buy.
- **`ReadTimeout`** — covers reading headers *and* the body. It starts when the connection is accepted, so it's a hard cap on "how long may a client take to finish sending its entire request." If you set `ReadTimeout` but not `ReadHeaderTimeout`, the header phase is bounded by `ReadTimeout` too.
- **`WriteTimeout`** — for HTTP/1.1 it starts when the request headers are *read* (not when your handler starts writing), so it effectively bounds *handler time + response write time* combined. That subtlety bites people: a slow handler eats into the write budget.
- **`IdleTimeout`** — how long a keep-alive connection may sit idle between requests before the server closes it. If unset, it falls back to `ReadTimeout`, and if that's also unset, the connection can idle forever — your FD count climbs with every client that disconnects ungracefully.

Coming from Spring Boot, these map roughly onto Tomcat's `connectionTimeout`, `maxKeepAliveRequests`, and `keepAliveTimeout` — but Spring Boot's embedded Tomcat ships with a *sane* `connectionTimeout` of 20s out of the box. Go ships with **nothing**. The Go authors made a deliberate choice not to guess your workload, and the cost of that choice is that an unconfigured Go server is trivially DoS-able in a way an unconfigured Spring Boot server is not.

## Why the zero defaults are a slowloris invitation

`http.Server`'s zero value for every timeout means "wait forever." Slowloris weaponizes exactly that. The attack:

1. Open a TCP connection to your server.
2. Send a valid request line and *one* header.
3. Every 10 seconds, send *one more byte* of headers — never the terminating `\r\n\r\n`.
4. Repeat across thousands of connections.

With `ReadHeaderTimeout` unset, each of those connections parks a goroutine blocked in header-reading **indefinitely**. Go's one-goroutine-per-connection model — usually a strength — is the vulnerability here: 10,000 slowloris connections = 10,000 parked goroutines, each holding a socket and a read buffer. You don't crash from CPU; you die from FD exhaustion and memory, and legitimate clients can't get accepted. No request ever completes, so no handler-level rate limiter or middleware ever runs. The defense lives *below* your handler, in the server config:

```go
srv := &http.Server{
    Addr:              ":8080",
    Handler:           router,
    ReadHeaderTimeout: 5 * time.Second, // ← slowloris dies here
}
```

Now the slow-header connection is force-closed after 5s, the goroutine is released, and the socket is reclaimed. This single field is the highest-leverage line in today's lesson.

One real gotcha while we're here: if you wrap your listener or use `srv.Serve(ln)` with a custom listener, the timeouts still apply — they're enforced on the `net.Conn`, not the listener. But if you hijack the connection (WebSockets via `http.Hijacker`, or gRPC-over-the-same-port tricks), you take ownership of deadlines yourself and the server's timeouts no longer apply to that connection. Long-lived streaming endpoints are exactly where a global `WriteTimeout` will silently sever your stream mid-flight — which is the next gotcha.

### The gotcha: `WriteTimeout` kills your streaming and long-poll endpoints

Set `WriteTimeout: 20s` globally and then add a Server-Sent Events endpoint, a long-poll, or a large file download, and you'll get bug reports that the connection dies after exactly 20 seconds. Because `WriteTimeout` (HTTP/1.1) is measured from when headers were read, a 20s SSE stream hits the wall regardless of how much data is flowing. The timeout isn't "idle on the write" — it's an absolute deadline on the whole response.

The wrong fix is to raise `WriteTimeout` globally to something huge, which re-exposes every *other* endpoint to slow-write attacks. The right fix is to keep a tight global timeout and *clear the deadline per-connection* on the streaming route using the `http.ResponseController` (Go 1.20+):

```go
func streamHandler(w http.ResponseWriter, r *http.Request) {
    rc := http.NewResponseController(w)
    // Clear the write deadline for this connection only.
    if err := rc.SetWriteDeadline(time.Time{}); err != nil {
        http.Error(w, "streaming unsupported", http.StatusInternalServerError)
        return
    }
    flusher := w // ResponseController also exposes Flush()
    _ = flusher
    for ev := range events(r.Context()) {
        fmt.Fprintf(w, "data: %s\n\n", ev)
        rc.Flush() // push bytes to the client now
    }
}
```

Before Go 1.20 the only escape was the `*http.Server` having no `WriteTimeout` plus per-handler `time.AfterFunc` hacks. `ResponseController` made this clean: tight defaults everywhere, explicit opt-out on the few routes that need it. This is the pattern to reach for the moment someone adds streaming to a service that already has sane timeouts.

## Graceful shutdown that actually drains in-flight Chi requests

The other half of `http.Server` you must own is *stopping* it. `srv.Close()` rips every connection away immediately — in-flight requests get a truncated response or a reset, Kafka offsets you were about to commit don't, a Postgres transaction mid-flight is abandoned. During a rolling deploy at Anghami, that's a burst of 5xx every release. `Shutdown(ctx)` is the civilized alternative:

1. It stops accepting new connections (closes listeners).
2. It closes idle keep-alive connections immediately.
3. It **waits** for in-flight requests to finish — up to the deadline on `ctx`.
4. It returns `nil` if everything drained, or `ctx.Err()` if the deadline hit first (some requests still running).

The canonical wiring, signal-aware:

```go
func main() {
    srv := &http.Server{
        Addr:              ":8080",
        Handler:           router,
        ReadHeaderTimeout: 5 * time.Second,
        ReadTimeout:       15 * time.Second,
        WriteTimeout:      20 * time.Second,
        IdleTimeout:       90 * time.Second,
    }

    // Run the server in the background.
    serverErr := make(chan error, 1)
    go func() {
        if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
            serverErr <- err
        }
    }()
    log.Println("listening on :8080")

    // Block until SIGINT/SIGTERM (what Kubernetes sends on pod termination).
    ctx, stop := signal.NotifyContext(context.Background(),
        syscall.SIGINT, syscall.SIGTERM)
    defer stop()

    select {
    case err := <-serverErr:
        log.Fatalf("server failed: %v", err)
    case <-ctx.Done():
        log.Println("shutdown signal received")
    }

    // Give in-flight requests a bounded window to finish.
    shutdownCtx, cancel := context.WithTimeout(context.Background(), 25*time.Second)
    defer cancel()

    if err := srv.Shutdown(shutdownCtx); err != nil {
        log.Printf("graceful shutdown timed out, forcing close: %v", err)
        srv.Close() // last resort: kill whatever's left
    }
    log.Println("server stopped cleanly")
}
```

Three production subtleties that bite real services:

**`ListenAndServe` returns `http.ErrServerClosed` on a clean shutdown — that is not an error.** If your `log.Fatal(srv.ListenAndServe())` treats it as one, your graceful shutdown logs a scary fatal and exits non-zero every single deploy. Always filter `http.ErrServerClosed` out, as above.

**The shutdown deadline must fit inside Kubernetes' `terminationGracePeriodSeconds`** (default 30s). K8s sends SIGTERM, waits the grace period, then SIGKILLs. If your `Shutdown` ctx is 25s, you leave 5s of headroom. If you set it to 60s, K8s kills you at 30s and you get the abrupt termination you were trying to avoid.

**`Shutdown` does *not* cancel the request `context` of in-flight handlers.** This surprises people. A handler stuck in a slow Postgres query won't be interrupted by `Shutdown` — `Shutdown` just *waits* for it. If you want in-flight requests to actively abort when shutdown starts, you must register a `BaseContext`/`RegisterOnShutdown` hook or cancel a context your handlers derive from. For most services, waiting (option above) is correct; for ones with long handlers, combine the two so a 25s shutdown also signals handlers to wrap up.

A Chi-specific note: because Chi's router is just an `http.Handler`, none of this is Chi-aware — `Shutdown` drains at the `http.Server` layer, beneath the router, so all your middleware and routes are covered uniformly. Any `defer`s in your middleware (recoverer, request logging, metrics) run normally as each in-flight request completes during the drain. That's the clean part: graceful shutdown is a property of the server, not something each handler opts into.

## Summary

- `http.Server`'s four timeouts all default to **zero = no limit**. An unconfigured Go server waits forever at every phase of the request, which is a real DoS liability — unlike Spring Boot's Tomcat, Go guesses nothing for you.
- `ReadHeaderTimeout` is the single highest-leverage field: it kills slowloris (slow-drip header attacks) before any handler or middleware runs. `ReadTimeout` bounds headers+body; `WriteTimeout` (HTTP/1.1) is measured from header-read, so it bounds handler+write time together; `IdleTimeout` caps keep-alive idle time and falls back to `ReadTimeout` if unset.
- A global `WriteTimeout` silently severs SSE/long-poll/large-download endpoints at the deadline. Keep tight global timeouts and clear the deadline per-connection with `http.NewResponseController(w).SetWriteDeadline(time.Time{})` (Go 1.20+).
- `Shutdown(ctx)` stops accepting, closes idle connections, and **waits** for in-flight requests up to the ctx deadline; `Close()` is the abrupt fallback. `ListenAndServe` returns `http.ErrServerClosed` on clean shutdown — filter it, don't fatal on it.
- Size the shutdown deadline *inside* `terminationGracePeriodSeconds` (default 30s) so K8s doesn't SIGKILL mid-drain. Remember `Shutdown` does not cancel handlers' request contexts — it only waits for them.

**Next up:** Day 18 — `context.Context` propagation through the server: `BaseContext` and `ConnContext` hooks, deriving a shutdown-aware context so in-flight handlers actively abort during a drain, and the request-scoped value pattern done right (typed keys, no `string` collisions) across Chi middleware.
