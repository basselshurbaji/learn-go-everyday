# Day 19 — `slog` Structured Logging at Depth

Day 18 ended with a context value — the request ID — riding through every middleware via a typed key. Today's question is the obvious sequel: how does that request ID end up on *every log line* a handler emits, without anyone passing a `*Logger` around or reaching for a package-global? The answer is `slog`, and the whole design hinges on a split most people gloss over: `slog.Logger` is a thin front end; `slog.Handler` is where the actual work and all the interesting extension points live.

If you've used zap or logrus, you've internalized a model where "the logger" is one object that does formatting, leveling, and output all at once. `slog` deliberately cleaves that in two, and once you see why, the request-scoped logging pattern falls out for free.

## The `Logger` / `Handler` split

A `slog.Logger` is almost nothing. It holds a single `Handler` and offers the ergonomic surface — `Info`, `Error`, `With`, `WithGroup`. When you call `logger.Info("msg", "key", val)`, the `Logger` builds a `slog.Record` (timestamp, level, message, attrs) and hands it to `handler.Handle(ctx, record)`. That's the entire contract:

```go
type Handler interface {
    Enabled(ctx context.Context, level Level) bool
    Handle(ctx context.Context, r Record) error
    WithAttrs(attrs []Attr) Handler   // returns a NEW handler with attrs bound
    WithGroup(name string) Handler     // returns a NEW handler with a group prefix
}
```

The two `With*` methods are the crux. They don't mutate — they return a *new* `Handler` carrying extra state. `slog.Logger.With(...)` is just a wrapper that calls `handler.WithAttrs(...)` and stores the resulting handler in a new `Logger`. That's the immutability that makes per-request loggers cheap and safe: deriving a child logger is one allocation, never a mutation of shared state.

Contrast with Spring Boot's SLF4J + Logback: the `Logger` you get from `LoggerFactory.getLogger(Foo.class)` is a long-lived singleton keyed by name, and per-request context goes into `MDC` — a `ThreadLocal<Map>`. That works only because Tomcat pins a request to a thread. The moment you do async work on another thread, your MDC is empty (the same `ThreadLocal` footgun we hit with request-scoped beans on Day 18). `slog`'s model has no ambient thread state at all — the request attributes live on a `Logger`/`Handler` value you thread explicitly, so they survive any goroutine you hand them to.

## Binding request-scoped attributes with `With`

The naive way to get a request ID onto every line is to pass it to every call:

```go
slog.Info("query start", "request_id", id, "table", "tracks")
slog.Info("query done",  "request_id", id, "rows", n)   // repeated forever
```

`With` collapses that. It returns a logger that *pre-binds* the attrs into the handler, so every subsequent call carries them automatically:

```go
log := slog.With("request_id", id, "user_id", uid)
log.Info("query start", "table", "tracks")   // request_id + user_id auto-included
log.Info("query done",  "rows", n)            // ditto
```

Under the hood `slog.With` calls `Handler.WithAttrs`, which the built-in `JSONHandler`/`TextHandler` implement by *pre-formatting* those attrs once and prepending the bytes to every record. So binding ten request attrs with `With` and logging 50 times does the attr formatting work once, not 500 times — `With` is a performance optimization, not just sugar.

## The real goal: request ID on every line, no global logger

Here's the pattern the whole lesson builds toward. We don't want handlers to call `slog.Info` on the package default (which knows nothing about the request), and we don't want to thread a `*slog.Logger` parameter through every function. Instead we stash a request-scoped logger *in the context* and pull it out wherever we log.

```go
package reqlog

import (
	"context"
	"log/slog"
)

type ctxKey struct{}

// Into binds a logger to the context.
func Into(ctx context.Context, l *slog.Logger) context.Context {
	return context.WithValue(ctx, ctxKey{}, l)
}

// From returns the request logger, or the default if none was set.
func From(ctx context.Context) *slog.Logger {
	if l, ok := ctx.Value(ctxKey{}).(*slog.Logger); ok {
		return l
	}
	return slog.Default()
}
```

The Chi middleware derives a per-request logger with `With` and parks it in the context — note it reads the request ID from the typed context key we built on Day 18:

```go
func Logging(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		id, _ := reqctx.RequestID(r.Context()) // Day 18's typed accessor
		l := slog.With(
			slog.String("request_id", id),
			slog.String("method", r.Method),
			slog.String("path", r.URL.Path),
		)
		ctx := reqlog.Into(r.Context(), l)
		next.ServeHTTP(w, r.WithContext(ctx))
	})
}
```

Now any handler — and anything it calls that has the context — logs with full request scope and zero parameters:

```go
func getTracks(w http.ResponseWriter, r *http.Request) {
	ctx := r.Context()
	reqlog.From(ctx).Info("fetching tracks", "album_id", albumID)
	// → {"time":..., "level":"INFO", "msg":"fetching tracks",
	//    "request_id":"abc","method":"GET","path":"/tracks","album_id":42}
}
```

### The context-aware handler alternative

There's a slicker variant that removes even the `reqlog.From` call: a custom `Handler` that pulls attrs out of `ctx` inside `Handle`. Because `Handle(ctx, record)` *receives the context*, the handler can enrich every record itself:

```go
type ctxHandler struct{ slog.Handler }

func (h ctxHandler) Handle(ctx context.Context, r slog.Record) error {
	if id, ok := reqctx.RequestID(ctx); ok {
		r.AddAttrs(slog.String("request_id", id))
	}
	return h.Handler.Handle(ctx, r)
}
```

Wrap your base handler once at startup (`slog.New(ctxHandler{base})`), and then plain `slog.InfoContext(ctx, "msg")` — note the `Context` suffix — gets the request ID injected automatically. The catch, and the reason I still prefer the `With` approach for most code: this only works if every call site uses the `…Context` variants (`InfoContext`, `ErrorContext`), because the non-context methods pass `context.Background()` and your handler finds nothing. It's an easy invariant to break six months later.

## `slog.Group` and `LogValuer` — structure and lazy/redacted fields

`slog.Group` nests attrs under a key, which keeps JSON output tidy and queryable:

```go
slog.Info("kafka publish",
	slog.Group("msg",
		slog.String("topic", "play-events"),
		slog.Int("partition", p),
		slog.Int64("offset", off),
	),
)
// → "msg":{"topic":"play-events","partition":3,"offset":91823}
```

`LogValuer` is the one to really understand, for two reasons: lazy evaluation and redaction. A type that implements `LogValue() slog.Value` controls exactly what it contributes to a log, and that method runs **only if the record is actually emitted** — i.e. only after `Enabled` passes the level filter:

```go
type User struct {
	ID    int
	Email string
	Token string
}

func (u User) LogValue() slog.Value {
	return slog.GroupValue(
		slog.Int("id", u.ID),
		slog.String("email", redactEmail(u.Email)), // b****@anghami.com
		// Token deliberately omitted — never logged.
	)
}

log.Info("auth ok", "user", u) // safe: no token, email masked, even at any level
```

Two payoffs at once. First, redaction is *centralized on the type* — you can't accidentally leak the token at one of 40 call sites, because the type itself decides what's loggable. Second, laziness: if `LogValue` is expensive (say it serializes a big struct), it isn't called at all when the line is below the active level. Compare to the eager idiom `log.Debug("state", "dump", expensiveString())` — `expensiveString()` runs regardless, because Go evaluates arguments before the call. `LogValuer` is how you get zap's lazy-field behavior without the typed-field ceremony.

## The gotcha: `WithGroup` swallows everything after it

This one ships to production and quietly breaks log queries. `WithGroup` opens a group that applies to **all subsequently added attrs**, including attrs added by a *later* `With`. People reach for `WithGroup` expecting it to scope just the next call, and instead it namespaces everything downstream.

```go
base := slog.With("service", "catalog")          // top level
log  := base.WithGroup("req").With("id", "abc")   // "id" is now INSIDE "req"

log.Info("hit", "table", "tracks")
// → {"service":"catalog", "req":{"id":"abc", "table":"tracks"}}
//    ^ note: "table" got pulled into "req" too!
```

If a downstream dashboard filters on `table` at the top level, it finds nothing — the field silently moved to `req.table`. The bug is invisible in code review because each call looks reasonable in isolation; only the *cumulative* grouping is wrong. The mental model fix: `WithGroup` is a one-way prefix that nests **everything after it for the life of that logger**, not a scoped block you can close. If you want a group to wrap only specific attrs, build them with `slog.Group(...)` as a single attr instead — that nests exactly those fields and nothing else.

A related, subtler trap: the order of `With` vs `WithGroup` matters and is *not* commutative. `base.With("id", x).WithGroup("g")` puts `id` at top level; `base.WithGroup("g").With("id", x)` buries it in `g`. Two lines that look like they say the same thing produce different JSON shapes — and different query behavior in your log aggregator.

## Summary

- `slog` splits the front end (`Logger`: `Info`/`Error`/`With`) from the engine (`Handler`: `Enabled`/`Handle`/`WithAttrs`/`WithGroup`). All extensibility lives in the `Handler`; the `Logger` just builds a `Record` and forwards it.
- `With`/`WithAttrs` are immutable — they return a *new* handler/logger with attrs pre-formatted once. Binding request attrs with `With` does the formatting work a single time, not per call. This is the opposite of Spring's mutable `MDC` `ThreadLocal`, which is invisible to any thread/goroutine you hand work to.
- The idiomatic request-scoped pattern: middleware derives `slog.With(request_id, …)`, stashes the logger in the context (typed key, Day 18 style), and handlers call `reqlog.From(ctx).Info(...)` — full request scope, no global logger, no `*Logger` parameter threading.
- Alternative: a context-aware `Handler` that reads attrs from `ctx` inside `Handle`, used via `slog.InfoContext(ctx, …)`. Cleaner call sites, but it silently does nothing if someone uses the non-`Context` method.
- `slog.Group` nests fields for tidy, queryable JSON. `LogValuer.LogValue()` centralizes redaction on the type (can't leak a token from 40 call sites) and runs *lazily* — only when the line passes the level filter, unlike eagerly evaluated arguments.
- Gotcha: `WithGroup` namespaces **everything added after it**, including later `With` attrs and per-call attrs — fields silently move under the group prefix and break top-level dashboard queries. It's a one-way prefix, not a scoped block; use `slog.Group(...)` as a single attr to wrap only specific fields. `With`/`WithGroup` ordering is not commutative.

**Next up:** Day 20 — graceful Kafka consumer shutdown at depth: the rebalance-vs-drain race, committing offsets exactly once on SIGTERM, `sarama`/`franz-go` consumer-group session lifecycle, and why a naive `for msg := range claims()` loop loses in-flight messages when the partition is revoked mid-batch.
