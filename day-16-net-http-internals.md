# Day 16 — `net/http` Internals: `http.Transport`, Connection Pooling, and the `MaxIdleConnsPerHost` Trap

You've spent fifteen days inside the runtime, the type system, and the I/O stack. Today we go inside the single most-used dependency in any Go service: the HTTP client. Not `http.Get` — the machinery underneath it. If your service at Anghami calls a payments API, a recommendations gRPC-gateway, or another internal REST service, every one of those calls flows through an `http.Transport`, and how that transport manages TCP connections determines your tail latency more than almost anything in your own code.

## The three layers: Client, Transport, connection pool

`http.Client` is a thin coordinator: it handles redirects, cookies, and timeouts. The real work happens in its `Transport` field, which implements the `RoundTripper` interface:

```go
type RoundTripper interface {
    RoundTrip(*http.Request) (*http.Response, error)
}
```

One request in, one response out. `http.Transport` is the production implementation, and it's essentially a **connection pool manager**. Internally it keeps a map of idle TCP connections keyed by `connectMethodKey` — roughly `{scheme, host:port, proxy}`. When you issue a request:

1. Transport checks the idle pool for a live connection to that host.
2. If one exists, it's reused — no DNS lookup, no TCP handshake, no TLS handshake.
3. If not, it dials a new connection (DNS → TCP → TLS), uses it, and on completion tries to return it to the idle pool.

The performance gap between step 2 and step 3 is enormous. A pooled request skips work that costs 1–3 round trips (TCP) plus 1–2 more (TLS 1.3/1.2). For a service in Beirut calling something in eu-west-1, that's the difference between ~1ms and ~150ms+ per request.

Coming from Spring Boot, this is the same role Apache HttpClient's `PoolingHttpClientConnectionManager` plays — except in Java you configure it explicitly because `RestTemplate` without one is famously slow. In Go the pooling is on by default and invisible, which is exactly why its failure modes are invisible too.

### Each connection gets two goroutines

When Transport dials a connection, it spawns a `readLoop` and a `writeLoop` goroutine that live as long as the connection does. This matters for two reasons. First, if you ever take a goroutine dump (you mounted pprof on Chi in Day 12) and see hundreds of goroutines parked in `net/http.(*persistConn).readLoop`, that's not a leak — that's your connection pool. Second, the `readLoop` is what enforces the rules about `resp.Body` we'll get to below: the connection can't be reused until the read loop knows the body is finished.

## The defaults will hurt you

Here's `http.DefaultTransport`:

```go
var DefaultTransport RoundTripper = &Transport{
    Proxy: ProxyFromEnvironment,
    DialContext: defaultTransportDialContext(&net.Dialer{
        Timeout:   30 * time.Second,
        KeepAlive: 30 * time.Second,
    }),
    ForceAttemptHTTP2:     true,
    MaxIdleConns:          100,
    IdleConnTimeout:       90 * time.Second,
    TLSHandshakeTimeout:   10 * time.Second,
    ExpectContinueTimeout: 1 * time.Second,
}
```

Note what's *missing*: `MaxIdleConnsPerHost`. When unset, it falls back to:

```go
const DefaultMaxIdleConnsPerHost = 2
```

**Two.** This is the trap in today's title, and it's worth being precise about what it does and doesn't limit:

- `MaxIdleConnsPerHost` (default **2**) — how many idle connections may be *kept* per host. It does **not** cap concurrency.
- `MaxConnsPerHost` (default **0** = unlimited) — caps total connections per host, active + idle + dialing.
- `MaxIdleConns` (default 100) — idle cap across *all* hosts.

So picture a Chi handler that fans out to one internal service, running at 50 concurrent requests. Transport happily opens 50 connections (`MaxConnsPerHost` is unlimited). All 50 requests complete around the same time, and 50 connections come back to the pool — which keeps **2** and closes **48**. The next burst of 50 requests finds 2 idle connections and dials 48 fresh ones: DNS, TCP, TLS, all over again.

The symptoms are nasty because they're indirect:

- p99 latency to the downstream is high while p50 is fine (the lucky 2 reuse, the rest handshake).
- Thousands of sockets in `TIME_WAIT` on your boxes (`ss -tan | grep TIME-WAIT | wc -l`) — closed connections linger there for ~60s, and under load you can exhaust ephemeral ports, at which point dials fail with `connect: cannot assign requested address`.
- The *downstream* service sees connection churn and elevated accept rates, so the team that owns it starts asking why you're hammering them.

In Java-land you'd hit the opposite default: `PoolingHttpClientConnectionManager`'s `defaultMaxPerRoute` of 2 *blocks* the 48 extra requests waiting for a pooled connection (capped concurrency, visible queuing). Go instead lets them all through and quietly throws away the connections afterward (invisible churn). Both defaults are wrong for service-to-service traffic; Go's is just harder to notice.

### The fix: a properly configured client per downstream

```go
package httpclient

import (
    "net"
    "net/http"
    "time"
)

func NewInternalClient() *http.Client {
    t := &http.Transport{
        DialContext: (&net.Dialer{
            Timeout:   2 * time.Second,  // TCP connect budget
            KeepAlive: 30 * time.Second,
        }).DialContext,
        ForceAttemptHTTP2:   true,
        MaxIdleConns:        200,
        MaxIdleConnsPerHost: 100,              // match your expected concurrency
        MaxConnsPerHost:     0,                // or set, to backpressure instead of churn
        IdleConnTimeout:     90 * time.Second, // < downstream's idle timeout!
        TLSHandshakeTimeout: 3 * time.Second,
    }
    return &http.Client{
        Transport: t,
        Timeout:   5 * time.Second, // whole request: dial+TLS+headers+body
    }
}
```

Three notes on this:

**Build it once, share it everywhere.** `http.Client` and `http.Transport` are safe for concurrent use and *meant* to be shared. Creating a client (or worse, a transport) per request destroys the pool entirely — every request handshakes. This is the most common version of the bug in the wild, often hidden inside a helper like `callService(url)` that constructs `&http.Client{}` locally. A fresh `&http.Client{}` shares `DefaultTransport`, which at least pools (badly, per-host-2); a fresh `&http.Transport{}` per request pools nothing and also *leaks* its idle connections and their readLoop/writeLoop goroutines.

**`IdleConnTimeout` must be shorter than the server's idle timeout.** If your side keeps a connection idle for 90s but the downstream (or an AWS NLB, idle timeout 350s, or an ALB, 60s) closes it at 60s, you'll occasionally grab a connection that's dead-but-locally-idle and eat a `server closed idle connection` error or a retry. Keep your idle timeout below every middlebox and server timeout in the path.

**`client.Timeout` vs `ctx`.** `client.Timeout` covers the entire exchange including reading the body. For per-request deadlines that propagate (Day 3), prefer `http.NewRequestWithContext` — and use `client.Timeout` as the outer safety net.

## Why `resp.Body` must always be drained *and* closed

You know the rule "always `defer resp.Body.Close()`". The actual contract is stricter, and the reason lives in the connection pool:

> A connection can only go back in the idle pool when its readLoop knows the response body has been **fully consumed and closed**.

Two distinct failure modes:

**Not closing the body** keeps the connection checked out forever. The connection never returns to the pool, Transport dials new ones for new requests, and you leak file descriptors and two goroutines per leaked connection. Eventually: `too many open files`.

**Closing without draining** is subtler. If you close a body with unread bytes, the Transport (for HTTP/1.1) usually can't reuse the connection — there's response data sitting in the kernel buffer that would corrupt the next response — so it closes the TCP connection. You don't leak, but you silently disable pooling and pay for handshakes again. This bites exactly in the path where people don't read bodies: error handling.

```go
resp, err := client.Do(req)
if err != nil {
    return err
}
defer resp.Body.Close()

if resp.StatusCode != http.StatusOK {
    // Drain the error body (bounded!) so the connection can be reused.
    io.Copy(io.Discard, io.LimitReader(resp.Body, 4<<10))
    return fmt.Errorf("recs service: unexpected status %d", resp.StatusCode)
}

var out RecsResponse
if err := json.NewDecoder(resp.Body).Decode(&out); err != nil {
    return fmt.Errorf("decode recs response: %w", err)
}
// Decode read to EOF for a single JSON value... almost. See gotcha below.
io.Copy(io.Discard, io.LimitReader(resp.Body, 1))
return nil
```

The `io.LimitReader` matters: draining an unbounded body means a misbehaving downstream can make you read gigabytes just to recycle a connection. Bound it to a few KB; if there's more, let the connection die — that's the cheaper outcome.

Note the line after `Decode`: `json.Decoder` stops at the end of the first JSON value. If the server sent a trailing newline (very common — `json.Encoder.Encode` writes one), there's a byte left in the body, and *technically* the connection may not be reusable. Modern Go is forgiving here — when you `Close()` a body that's within a small window of EOF, the Transport peeks ahead and reuses the connection anyway — but the one-byte drain makes it explicit and costs nothing.

### Today's gotcha: the retry loop that exhausts your sockets

This is a real production pattern — a retry wrapper around an HTTP call:

```go
// BUG: leaks a connection on every retried attempt.
func callWithRetry(ctx context.Context, client *http.Client, url string) (*http.Response, error) {
    var lastErr error
    for attempt := 0; attempt < 3; attempt++ {
        req, _ := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
        resp, err := client.Do(req)
        if err != nil {
            lastErr = err
            continue
        }
        if resp.StatusCode >= 500 {
            lastErr = fmt.Errorf("status %d", resp.StatusCode)
            continue // ← resp.Body never closed!
        }
        return resp, nil
    }
    return nil, lastErr
}
```

Every 5xx response abandons a body. Under a downstream incident — exactly when this code path runs hottest — each failing request leaks up to 2 connections (attempts 1 and 2), each holding a socket and two goroutines. Your service then dies of file-descriptor exhaustion *because* the downstream was degraded: a cascading failure you built yourself. The fix is mechanical — drain and close before `continue`:

```go
        if resp.StatusCode >= 500 {
            io.Copy(io.Discard, io.LimitReader(resp.Body, 4<<10))
            resp.Body.Close()
            lastErr = fmt.Errorf("status %d", resp.StatusCode)
            continue
        }
```

If you take one thing from today: **audit every code path where a `*http.Response` is born, including errors and retries. Each one must drain and close.**

## Seeing it live

Runnable demonstration of the per-host-2 behavior — point it at any HTTPS endpoint and watch connection reuse:

```go
package main

import (
    "crypto/tls"
    "fmt"
    "io"
    "net/http"
    "net/http/httptrace"
    "sync"
)

func main() {
    for _, perHost := range []int{2, 20} {
        t := http.DefaultTransport.(*http.Transport).Clone()
        t.MaxIdleConnsPerHost = perHost
        client := &http.Client{Transport: t}

        warm(client, 20) // burst 1: fill the pool
        reused, total := burst(client, 20)
        fmt.Printf("MaxIdleConnsPerHost=%-3d → burst 2 reused %d/%d connections\n",
            perHost, reused, total)
        t.CloseIdleConnections()
    }
}

func warm(c *http.Client, n int) { burst(c, n) }

func burst(c *http.Client, n int) (reusedCount, total int) {
    var mu sync.Mutex
    var wg sync.WaitGroup
    for i := 0; i < n; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            trace := &httptrace.ClientTrace{
                GotConn: func(info httptrace.GotConnInfo) {
                    mu.Lock()
                    if info.Reused {
                        reusedCount++
                    }
                    mu.Unlock()
                },
                TLSHandshakeStart: func() {}, // hook here to time handshakes
            }
            req, _ := http.NewRequest("GET", "https://example.com", nil)
            req = req.WithContext(httptrace.WithClientTrace(req.Context(), trace))
            resp, err := c.Do(req)
            if err != nil {
                return
            }
            io.Copy(io.Discard, resp.Body)
            resp.Body.Close()
            _ = tls.VersionTLS13
        }()
    }
    wg.Wait()
    return reusedCount, n
}
```

Typical output:

```
MaxIdleConnsPerHost=2   → burst 2 reused 2/20 connections
MaxIdleConnsPerHost=20  → burst 2 reused 20/20 connections
```

`net/http/httptrace` is also the production answer to "are we actually reusing connections?" — wire `GotConnInfo.Reused` into a Prometheus counter in your client middleware and you can alert on reuse ratio dropping.

One caveat: if the downstream speaks HTTP/2 (and `ForceAttemptHTTP2: true` negotiated it), much of this changes — HTTP/2 multiplexes many requests over a single connection, so per-host connection counts stop being the bottleneck. Your internal REST services behind ALBs are often still HTTP/1.1 to the backend, so don't assume; check `resp.Proto`.

## Summary

- `http.Transport` is a connection pool keyed by `{scheme, host, proxy}`; reusing a pooled connection skips DNS + TCP + TLS handshakes. Each live connection owns a readLoop and writeLoop goroutine.
- `MaxIdleConnsPerHost` defaults to **2** and silently discards the rest of your connections after each burst — high-concurrency callers churn handshakes and `TIME_WAIT` sockets. Set it to match expected concurrency; it caps *idle retention*, not concurrency (`MaxConnsPerHost` does that).
- Build one `http.Client` per downstream at startup and share it; per-request clients/transports destroy pooling, and per-request transports leak goroutines.
- Keep `IdleConnTimeout` below every server/load-balancer idle timeout in the path, or you'll race dead connections.
- A connection returns to the pool only if `resp.Body` is **drained to EOF and closed**. Unclosed body = leaked socket + 2 goroutines; undrained body = killed connection. Bound drains with `io.LimitReader`.
- The classic production killer: retry loops that `continue` on 5xx without closing the body — leaks accelerate precisely during downstream incidents.
- Verify reuse empirically with `httptrace.GotConnInfo.Reused`; consider exporting it as a metric.

**Next up:** Day 17 — `http.Server` internals: the four timeout knobs (`ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout`, `IdleTimeout`), why the zero values leave you open to slowloris, and graceful shutdown with `Shutdown(ctx)` that actually drains in-flight Chi requests.
