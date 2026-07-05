# Day 24 — `panic`/`recover`: Go's deliberate non-answer to checked exceptions

Coming from Spring Boot, your instinct for "something went wrong deep in a call stack" is an exception: `throw`, let it propagate, catch it somewhere up the stack, maybe wrap it, and lean on `finally` for cleanup. Go refuses to give you that. Errors are values returned explicitly; `panic`/`recover` exist but are emphatically *not* a general exception mechanism. The whole point of today is *why* they're not, what actually happens at runtime when you `panic`, and the one production pattern where reaching for `recover` is correct rather than a code smell.

## What `panic` actually does

`panic` is not "throw." It begins **stack unwinding**: the current function stops, and Go starts walking back up the goroutine's stack, running every **deferred call** along the way, in LIFO order, until either some deferred function calls `recover` or the goroutine's stack is exhausted — at which point the runtime prints the panic message plus a stack trace and the **entire process exits**. That last part is the critical contrast with Java. An uncaught exception kills a thread; an unrecovered panic kills the *whole program*, all goroutines included.

Mechanically, every goroutine has a linked list of `_defer` records and a `_panic` record gets pushed when a panic starts (see `runtime/panic.go`). Unwinding pops deferred calls off that list one at a time. This is why `defer` and `panic` are inseparable: `defer` is the *only* hook that runs during a panic, which makes it Go's `finally` — except it's attached to the function, not to a `try` block.

```go
func process() {
	defer fmt.Println("cleanup 1") // runs second during unwind
	defer fmt.Println("cleanup 2") // runs first during unwind
	panic("boom")
}
// Output:
// cleanup 2
// cleanup 1
// panic: boom  ... then the process dies
```

## `recover` only works inside a deferred function

`recover` stops the unwind and returns the value passed to `panic`. But it has one hard rule that trips up everyone: **`recover` only does anything when called directly from a deferred function.** Called anywhere else it returns `nil` and does nothing. This isn't a style guideline — it's enforced by the runtime, because `recover` is only meaningful *during* the unwind, and the unwind is precisely when deferred functions run.

```go
func safeProcess() (err error) {
	defer func() {
		if r := recover(); r != nil {
			// We caught the unwind. Convert it into a normal error value.
			err = fmt.Errorf("recovered from panic: %v", r)
		}
	}()
	return doRiskyWork() // may panic
}
```

Two subtleties worth internalizing. First, `recover()` called *not* in a deferred function — e.g. directly in `safeProcess`'s body — returns `nil`; it must be inside the `defer func(){...}()`. Second, the named return value `err` is what lets you turn a panic into a returned error: you can only mutate the function's return value from a deferred closure if the return is *named*. With an anonymous return, the recovered error has nowhere to go.

## Repanic and preserving the stack trace

Sometimes you recover, inspect, and decide this panic isn't yours to handle. You **repanic**. The gotcha: how you repanic determines whether you keep the original stack trace.

```go
defer func() {
	if r := recover(); r != nil {
		if !isMyConcern(r) {
			panic(r) // repanic — but the trace now originates HERE
		}
		// handle it
	}
}()
```

Calling `panic(r)` again technically works but the new stack trace points at your deferred function, not the original fault site — you've lost the forensic trail. This is the Go equivalent of `catch (e) { throw new RuntimeException(e); }` swallowing the original line number. If you must observe-and-rethrow, capture the stack yourself (`runtime/debug.Stack()` or `debug.PrintStack()`) *before* doing anything else, and log it. Go does not give you Java's "caused by" chaining for panics for free.

## Why panics must not cross API or goroutine boundaries

This is the design philosophy, and it has teeth.

**API boundaries.** A library that panics for ordinary failure forces every caller to wrap calls in recover — exactly the defensive `try/catch` noise Go is trying to eliminate. The convention: a package's exported functions return `error` for anything a caller could plausibly handle, and reserve `panic` for truly unrecoverable programmer errors (a nil map write, an impossible switch case, a violated invariant). `encoding/json` returns errors; it doesn't panic because your JSON was malformed. Some packages *do* panic internally across many functions and then recover at the public boundary to convert to an error — that's a legitimate idiom for deeply recursive parsers, but the panic never escapes the package.

**Goroutine boundaries — the one that causes outages.** A `recover` only catches panics on its *own* goroutine. You cannot recover a panic that happens in a goroutine you spawned:

```go
func main() {
	defer func() {
		// This will NOT catch the panic below. Different goroutine.
		if r := recover(); r != nil {
			fmt.Println("recovered:", r)
		}
	}()

	go func() {
		panic("in a goroutine") // crashes the ENTIRE process
	}()

	time.Sleep(time.Second)
}
```

The deferred recover in `main` is useless here — the panicking goroutine has its own stack, the runtime finds no recover on *that* stack, and the process dies. This is the single most common way a Go service goes down: someone launches `go doWork()` in a Kafka consumer or background job, `doWork` hits a nil dereference, and the whole pod restarts. **Every goroutine you spawn that runs untrusted-ish code needs its own recover at its top.** Contrast Spring's `@Async`: an exception in a `@Async` method is swallowed/logged by the framework's `AsyncUncaughtExceptionHandler` and your app keeps running. Go gives you no such safety net — you build it yourself.

## The production pattern: recover in middleware

The legitimate, idiomatic use of `recover` in a service is a **boundary guard**: a single recover at the edge of each request or message so that one bad handler can't take down the process. For a Chi (or Gin/Echo) REST API, this is middleware. Chi even ships `middleware.Recoverer`, but writing your own shows the shape:

```go
func Recoverer(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		defer func() {
			if rec := recover(); rec != nil {
				// http.ErrAbortHandler is the runtime's signal to drop the
				// connection silently — don't swallow it, let it propagate.
				if rec == http.ErrAbortHandler {
					panic(rec)
				}
				stack := debug.Stack()
				slog.ErrorContext(r.Context(), "panic recovered in handler",
					"err", rec, "stack", string(stack), "path", r.URL.Path)
				w.WriteHeader(http.StatusInternalServerError)
			}
		}()
		next.ServeHTTP(w, r)
	})
}
```

Because middleware wraps the handler on the *same* goroutine that serves the request, this recover actually catches handler panics. (`net/http`'s own per-connection serve loop also has a recover, so a panicking handler won't kill the server even without your middleware — but the stdlib one closes the connection abruptly and logs tersely; your middleware gives you structured logging, a clean 500, and a metric.)

The Kafka consumer analogue is the same idea, but mind the goroutine rule: the recover must be on whichever goroutine runs `process(msg)`. Wrap the per-message call so one poison message becomes a logged error and (ideally) a dead-letter publish, not a dead consumer:

```go
func safeProcess(ctx context.Context, msg *kafka.Message) (err error) {
	defer func() {
		if rec := recover(); rec != nil {
			err = fmt.Errorf("panic processing offset %d: %v", msg.Offset, rec)
			slog.ErrorContext(ctx, "consumer panic", "err", rec,
				"stack", string(debug.Stack()), "offset", msg.Offset)
		}
	}()
	return process(ctx, msg)
}
```

Now a malformed event is isolated to one message: you log it, route it to a dead-letter topic, commit past it, and keep consuming — instead of crash-looping the consumer and stalling the whole partition.

## The gotcha: a deferred recover that hides a corrupted invariant

Here's the subtle, genuinely dangerous one. `recover` catches *every* panic in scope, including ones that signal your program's internal state is now corrupt — a panic mid-way through mutating a shared cache, a half-applied transaction, a `sync.Mutex` left locked because the panic skipped the `Unlock`. A blanket recover-and-continue in middleware turns "the process should die and restart clean" into "the process limps on with poisoned state and serves wrong data to the next request."

```go
var cache = map[string]int{}
var mu sync.Mutex

func update(k string, v int) {
	mu.Lock()
	defer mu.Unlock() // GOOD: defer runs during unwind, so the lock IS released
	cache[k] = compute(v) // if compute panics, defer still unlocks — safe
}
```

The `defer mu.Unlock()` above is correct precisely *because* deferred calls run during a panic — the lock is released even as the stack unwinds. The danger is the version someone writes under deadline pressure: `mu.Lock(); cache[k] = compute(v); mu.Unlock()` with no defer. If `compute` panics, `Unlock` never runs, the middleware recovers, the request returns 500, and **every subsequent request that touches `update` deadlocks forever** on a mutex that will never be released. The recover didn't fix anything — it hid a permanently broken process behind cheerful 500s. Rule of thumb: a top-level recover is a *crash-containment* tool, not a *correctness* tool. Pair it with `defer`-based cleanup for every lock, transaction, and resource, and consider whether some panics (corrupted global invariants) genuinely *should* take the process down so an orchestrator restarts it clean.

## Summary

- **`panic` triggers stack unwinding, not a throw.** It runs every deferred call up the goroutine's stack (LIFO); if none recovers, the runtime prints a trace and **the whole process exits** — unlike a Java exception, which only kills a thread.
- **`defer` is Go's `finally`** — it's the only thing that runs during an unwind, attached to the function rather than a `try` block. This is why locks/transactions cleaned up with `defer` survive a panic.
- **`recover` only works when called directly inside a deferred function**, and can only convert a panic into a returned error if the function's return value is **named**.
- **Repanic with `panic(r)` loses the original stack trace** — capture `debug.Stack()` before rethrowing if you need the forensic trail; Go has no automatic "caused by" chaining.
- **Panics must not cross API or goroutine boundaries.** Exported APIs return `error`; reserve panic for unrecoverable programmer bugs. A `recover` only catches panics on **its own goroutine** — an unrecovered panic in a spawned goroutine (Kafka worker, background job) kills the entire process. Every goroutine needs its own top-level recover.
- **The idiomatic use is a boundary guard:** recover in REST middleware (per request) and around per-message Kafka processing, with structured logging + a 500 / dead-letter route, so one bad handler or poison message can't down the service.
- **The gotcha:** a blanket recover can hide corrupted invariants (a skipped `Unlock`, a half-applied transaction). Always pair recover with `defer`-based resource cleanup, and remember recover is crash-containment, not correctness — some panics *should* restart the process clean.

**Next up:** Day 25 — `defer` internals beyond cleanup: the open-coded vs heap-allocated defer optimization (Go 1.14+), why a `defer` in a hot loop allocates and how to spot it, the loop-variable + defer capture trap, `defer` argument evaluation timing, and the `defer`-in-a-`for`-loop file/rows leak that exhausts Postgres connections in production.
