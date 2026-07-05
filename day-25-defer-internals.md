# Day 25 — `defer` internals beyond cleanup: when it's free, when it allocates, and when it leaks your Postgres pool

You already use `defer` for the obvious thing: `defer rows.Close()`, `defer mu.Unlock()`, `defer span.End()`. Yesterday we leaned on it as Go's `finally` during a panic unwind. Today is about the part nobody tells you: `defer` is not one mechanism. Since Go 1.14 the compiler has *three* strategies for implementing it, the one it picks decides whether `defer` costs zero nanoseconds or allocates on the heap, and the wrong pattern in a `for` loop will silently exhaust your connection pool in production. This is where the "cleanup keyword" turns into a performance and correctness topic.

## The three implementations

When you write `defer f()`, the compiler chooses one of three strategies, in order of preference:

**1. Open-coded defers (the fast path, Go 1.14+).** If a function has at most 8 defers and none of them is inside a loop, the compiler doesn't build any runtime data structure at all. It inlines the deferred call directly at every return point and uses a single-byte bitmask on the stack to track which defers are "armed." The deferred call becomes roughly as cheap as if you'd written the cleanup by hand at each `return`. Benchmark a `defer mu.Unlock()` in a normal handler and you'll see ~0–1 ns of overhead — it's effectively free. This is the case the vast majority of your Chi handlers and gRPC methods hit.

**2. Stack-allocated defers.** When open-coding isn't possible (more than 8 defers, or the defer is conditional in a way the compiler can't fully open-code), Go allocates a `_defer` record on the *stack* and links it into the goroutine's defer chain. Cheap-ish, no heap, no GC pressure — but there's a function call into the runtime (`deferprocStack`) and a walk of the chain at return.

**3. Heap-allocated defers (the slow path).** This is the one that bites. **If a `defer` appears inside a loop, the compiler cannot open-code it** — it can't know at compile time how many defer records will exist, so it falls back to `runtime.deferproc`, which **heap-allocates a `_defer` record on every iteration** and pushes it onto the chain. Now you have an allocation per loop iteration plus GC pressure, and — worse — *none of those deferred calls runs until the enclosing function returns.*

You can see exactly which path you got:

```go
//go:noinline
func handler() {
	mu.Lock()
	defer mu.Unlock()
	// ...
}
```

```
$ go build -gcflags='-d=defer' .
# open-coded defer  → fast path, no allocation
# stack-allocated defer  → middle path
# heap-allocated defer  → SLOW path, allocates
```

The Java contrast is sharp: a `try/finally` block in the JVM is a bytecode construct (exception table entries) with effectively zero allocation regardless of where it sits — including inside a loop. Go's `defer` is a *runtime value* with a lifetime, and that's precisely why looping over it has a cost the JVM never imposes on `finally`.

## Argument evaluation timing — the classic that still trips people

`defer` evaluates the **arguments to the deferred call immediately**, at the point the `defer` statement executes, but runs the *call* later. The function value and its args are snapshotted now; the invocation happens at return.

```go
func trace(start time.Time) {
	defer log.Printf("took %s", time.Since(start)) // WRONG: time.Since runs NOW, logs ~0s
	doWork()
}

func traceFixed(start time.Time) {
	defer func() { log.Printf("took %s", time.Since(start)) }() // RIGHT: closure defers the eval
	doWork()
}
```

In the first version `time.Since(start)` is evaluated when the `defer` line runs — before `doWork` — so it always logs near-zero. Wrapping it in a closure defers the *evaluation* too. Coming from PHP/Java where you don't have this construct at all, the mental model to install is: **`defer expr(args)` freezes `args` immediately; only the call is postponed.** If you need late evaluation, defer a closure.

## The loop-variable capture trap (and why Go 1.22 only half-fixed it)

Closures in deferred calls capture variables *by reference*. Pre-Go 1.22, a single loop variable was reused across iterations, so deferred closures all saw the final value:

```go
for _, id := range ids {
	defer func() { fmt.Println(id) }() // pre-1.22: prints the LAST id N times
}
```

Go 1.22 changed loop semantics so each iteration gets a fresh `id`, fixing this specific case. But two things still bite. First, if your service hasn't bumped its `go.mod` go directive to 1.22+, you still have the old per-loop-scope behavior — the language version is tied to the directive, not the toolchain. Second, even with 1.22, **the defers still don't run until the function returns** — see below. The capture bug got quieter; the lifetime bug did not move.

## The production gotcha: `defer rows.Close()` in a loop drains your Postgres pool

This is the one that causes real incidents. Picture a handler that processes a batch of IDs, querying Postgres for each:

```go
func processBatch(ctx context.Context, db *sql.DB, ids []int) error {
	for _, id := range ids {
		rows, err := db.QueryContext(ctx, "SELECT ... WHERE id = $1", id)
		if err != nil {
			return err
		}
		defer rows.Close() // BUG: every rows.Close() is deferred to function return
		for rows.Next() {
			// scan...
		}
	}
	return nil // only HERE do all the Close() calls finally fire
}
```

Every `defer rows.Close()` is pushed onto the chain and **none of them runs until `processBatch` returns.** With `database/sql`, an open `*sql.Rows` holds a connection out of the pool until it's closed. So for a batch of 500 IDs you hold up to 500 connections simultaneously — instantly blowing past `SetMaxOpenConns` (default unlimited locally, but capped in prod) or your Postgres `max_connections`. Symptoms: latency spikes, `pq: sorry, too many clients already`, and the whole service stalls waiting on `db.Conn`. And note the *second* cost: each of those defers heap-allocated a `_defer` record (slow path), so you're also generating garbage proportional to batch size.

The fix is to scope the resource so it closes each iteration. The cleanest pattern is to pull the body into its own function so `defer` fires per call:

```go
func processBatch(ctx context.Context, db *sql.DB, ids []int) error {
	for _, id := range ids {
		if err := processOne(ctx, db, id); err != nil {
			return err
		}
	}
	return nil
}

func processOne(ctx context.Context, db *sql.DB, id int) error {
	rows, err := db.QueryContext(ctx, "SELECT ... WHERE id = $1", id)
	if err != nil {
		return err
	}
	defer rows.Close() // fires when processOne returns — i.e. each iteration. Also open-coded → free.
	for rows.Next() {
		// scan...
	}
	return rows.Err()
}
```

Extracting `processOne` fixes *both* problems at once: each `rows.Close()` now runs at the end of its own iteration (connection returned promptly), and because the `defer` is no longer in a loop the compiler open-codes it, so the allocation disappears too. The same pattern applies to `os.File` handles, gRPC client streams, `redis` pipeline closers, and tracing spans — any `defer X.Close()` or `defer cleanup()` inside a `for` loop is a smell. Either extract a function, or call `rows.Close()` explicitly at the end of the iteration instead of deferring it.

A useful production habit: set `db.SetMaxOpenConns` to a sane bound *and* watch `db.Stats().InUse`. The defer-in-loop leak shows up as `InUse` climbing in lockstep with batch size and never releasing until the request finishes — a very recognizable sawtooth once you know to look for it.

## Summary

- **`defer` has three implementations.** Open-coded (Go 1.14+, ≤8 defers, not in a loop) is effectively free — no allocation, inlined at returns. Stack-allocated is the middle path. Heap-allocated is the slow path the compiler is *forced* into when a `defer` sits inside a loop.
- **A `defer` inside a `for` loop never open-codes** — it heap-allocates a `_defer` record every iteration (GC pressure) *and* postpones every call until the enclosing function returns. Verify with `go build -gcflags='-d=defer'`.
- **Arguments to a deferred call are evaluated immediately**, at the `defer` statement; only the call is postponed. `defer log.Printf("%s", time.Since(start))` measures nothing — wrap it in a closure to defer the evaluation too.
- **Loop-variable capture in deferred closures** printed the last value pre-Go 1.22; fixed by per-iteration loop variables, but only if your `go.mod` directive is 1.22+. The lifetime problem (defers still run at function return) is unchanged.
- **The production killer:** `defer rows.Close()` inside a loop holds one pooled connection per iteration until the function returns, exhausting `SetMaxOpenConns` / Postgres `max_connections` → `too many clients already`. Fix by extracting the loop body into its own function so each `defer` fires per iteration — which also restores the free open-coded path. Same rule for files, gRPC streams, Redis closers, and spans.
- **Unlike JVM `try/finally`** (a zero-cost bytecode construct anywhere, including loops), Go's `defer` is a runtime value with a lifetime — which is exactly why its placement relative to loops matters.

**Next up:** Day 26 — struct memory layout: field alignment and padding (why reordering fields can shrink a struct by 40%), the zero-size `struct{}` and why `map[string]struct{}` is the idiomatic set, and cache-line false sharing that silently destroys the throughput of hot concurrent counters.
