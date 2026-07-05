# Day 23 — `iota` and "sealed" sum types: what replaces `enum` and sealed class hierarchies

You've reached for two Java tools that Go simply doesn't ship. The `enum` — a closed, named, type-safe set of constants the compiler exhaustively checks in a `switch`. And the sealed hierarchy (`sealed interface Shape permits Circle, Square`) — a closed set of *variants*, each carrying its own data, that you pattern-match over. Go gives you `iota` for the first and an idiom — the **unexported marker method** — for the second. Neither is built into the language as a first-class feature, and the gaps are exactly where the production bugs live. Today is about closing those gaps deliberately.

## `iota`: a per-`const`-block counter, not an enum

`iota` is not an enum keyword. It's a counter that resets to 0 at each `const` block and increments by one **per ConstSpec line** (not per identifier). The expression on the first line is repeated implicitly on subsequent blank lines. That's the entire mechanic — and everything surprising falls out of it.

```go
type Status int

const (
	StatusPending Status = iota // 0
	StatusActive                // 1  (repeats "Status = iota")
	StatusClosed                // 2
)
```

Compare to Java's `enum Status { PENDING, ACTIVE, CLOSED }`. The Go version is just an `int` with a name. There is **no** automatic `name()`, no `values()`, no `valueOf()`, and crucially **no exhaustiveness check** in a `switch`. The compiler will happily let you forget a case. You also get no protection against `Status(99)` — any int is a valid `Status` as far as the type system is concerned.

Three `iota` traps that bite in production:

**The zero-value trap.** The first constant is `0`, which is also the zero value of the underlying type. So a struct field `Status` that nobody set reads as `StatusPending` — indistinguishable from someone explicitly choosing pending. This is the Go analogue of a nullable enum column defaulting to a real value. Idiom: reserve 0 for "unknown/invalid" so the zero value is detectably wrong.

```go
const (
	StatusUnknown Status = iota // 0 — zero value means "nobody set this"
	StatusPending               // 1
	StatusActive                // 2
	StatusClosed                // 3
)
```

**The reordering trap.** Because the values are positional, inserting `StatusActive` between two existing entries silently renumbers everything after it. If those ints were ever persisted — a Postgres `smallint` column, a Redis value, a Protobuf field — you've just corrupted the meaning of historical data. Rule: `iota` is safe for purely in-memory, single-process values; the moment a value crosses a serialization boundary, pin the numbers explicitly and treat them as a wire contract (this is also why Protobuf enums force you to write the numbers).

**The skip-and-shift trap.** Using `_` to skip a value, or putting two constants on one line, shifts the counter in ways that aren't obvious at a glance:

```go
const (
	_  = iota             // skip 0
	KB = 1 << (10 * iota) // iota is 1 → 1024
	MB                    // iota is 2 → 1048576
	GB                    // iota is 3
)
```

Powerful, but the value depends on the *line number within the block*, so a stray edit changes a constant you weren't looking at.

For a printable name, there's no built-in — but the standard tooling answer is `stringer`. Run `go generate` with `//go:generate stringer -type=Status` and it generates a `String()` method. That gives you Java's `name()`, but it does **not** give you exhaustiveness — `stringer` only handles the values that existed when you last ran it.

## The real gap: a closed set of *variants* (sum types)

`iota` covers "one of N flat values." It does nothing for "one of N shapes, each carrying different data" — Java's sealed hierarchy, Rust's `enum` with payloads, an algebraic *sum type*. This is the shape you actually want for a Kafka topic that carries heterogeneous events on one partition key, or a gRPC `oneof`, or any "discriminated union" message.

A plain interface is *open* — anyone in any package can implement it, so you can never know the full set of variants. The idiom that makes it **closed** ("sealed") is an unexported marker method:

```go
package events

// Event is a sealed sum type: the only implementations are in THIS package,
// because isEvent() is unexported and cannot be satisfied from outside.
type Event interface {
	isEvent()
}

type SongPlayed struct {
	UserID  int64
	SongID  int64
	Seconds int
}

type PlaylistCreated struct {
	UserID int64
	Name   string
}

type SubscriptionChanged struct {
	UserID int64
	Tier   string
}

func (SongPlayed) isEvent()          {}
func (PlaylistCreated) isEvent()     {}
func (SubscriptionChanged) isEvent() {}
```

Because `isEvent()` is lowercase, no code outside package `events` can satisfy the interface. The set of variants is now genuinely closed — the compiler enforces the boundary even though it doesn't know it's modeling a sum type. This is the structural-typing escape hatch turned into a *deliberate restriction*: you're using an unexported method specifically because nobody else can implement it.

You consume it with a type switch, which is Go's pattern match. Each variant gives you a typed local with its own fields:

```go
func Handle(e events.Event) {
	switch ev := e.(type) {
	case events.SongPlayed:
		recordPlay(ev.UserID, ev.SongID, ev.Seconds)
	case events.PlaylistCreated:
		indexPlaylist(ev.UserID, ev.Name)
	case events.SubscriptionChanged:
		updateBilling(ev.UserID, ev.Tier)
	default:
		// the gap: see below
	}
}
```

Contrast with Java's sealed interface + switch pattern, where the compiler *errors* if you miss a permitted subtype. Go's type switch does not. If a teammate adds `events.SongLiked` next quarter, every `switch` that forgot to handle it compiles cleanly and silently falls into `default` (or does nothing) at runtime. That's the central gotcha of this whole pattern.

## Faking exhaustiveness without compiler support

You have three defenses, in increasing strength.

**1. A loud `default`.** Never let an unknown variant pass silently. At minimum log-and-alert, ideally `panic` in tests / non-prod so a missing case is caught before it ships:

```go
default:
	panic(fmt.Sprintf("unhandled event variant: %T", ev))
```

This converts "silent wrong behavior in prod" into "crash in CI." For a Kafka consumer specifically, prefer routing the unknown to a dead-letter topic + metric rather than panicking the consumer goroutine and stalling the partition.

**2. A compile-time completeness assertion.** You can force the compiler to remind you when a variant is added, by listing all variants in one place that won't compile if signatures drift. A common trick is a package-level block that names every variant — adding a new variant means touching this block, which is a visible diff in review:

```go
// Listing every variant in one var block makes "add a variant" a reviewable,
// single-location change. It won't auto-detect missing switch cases, but it
// centralizes the source of truth the linter (below) reads.
var _ = []events.Event{
	events.SongPlayed{},
	events.PlaylistCreated{},
	events.SubscriptionChanged{},
}
```

**3. The `exhaustive` linter.** The actual production answer. `github.com/nishanths/exhaustive` is a static-analysis pass (runs under `golangci-lint`) that flags type switches over a sealed interface — and `switch` over `iota` enums — that don't cover every case. It recovers the one thing Go's compiler won't give you. Wire it into CI and your sum types become as safe as Java's, just enforced by a linter rather than the language. Mark intentional partial switches with `//exhaustive:ignore`.

A subtle pointer-vs-value gotcha lurks here: decide whether variants satisfy the interface as values (`SongPlayed`) or pointers (`*SongPlayed`) and be consistent, because `isEvent()` with a value receiver puts `SongPlayed` in the interface's method set but a `case *events.SongPlayed:` will then never match. Pick value receivers for small immutable variants (as above) and your `case events.SongPlayed:` matches what producers construct.

## Tying it to your stack

For a Kafka payload, the wire format is still bytes — JSON or Protobuf — so the sealed interface lives on the *Go side* of decoding. You read a discriminator field off the envelope (`"type": "song_played"`), decode into the concrete variant, and return it as an `Event`. The sealed interface guarantees that the set of things `Decode` can return is closed, and the `exhaustive`-checked switch guarantees every consumer handles all of them. The `iota`/Protobuf-enum discriminator on the wire and the sealed interface in memory are two halves of the same closed set — one for serialization stability, one for type-safe dispatch.

## Summary

- **`iota` is a per-block, per-line counter, not an `enum`.** No `name()`, no `values()`, no `valueOf()`, no exhaustiveness, no protection against out-of-range ints. It's a named `int`.
- **Three `iota` traps:** the *zero-value* trap (first constant is 0 = the zero value → reserve 0 for "unknown"); the *reordering* trap (positional values silently renumber — never let raw `iota` ints cross a Postgres/Redis/Kafka serialization boundary; pin them); the *skip/shift* trap (`_` and multi-const lines move the counter by line position). Use `stringer` via `go generate` for a `String()` method.
- **Sum types = the unexported marker method.** `type Event interface { isEvent() }` with a lowercase method makes the interface *sealed* — only the defining package can add variants. Each variant is a struct carrying its own data; you match with a type switch (Go's pattern match).
- **The core gotcha: no compiler exhaustiveness.** A forgotten `case` compiles fine and falls into `default` silently at runtime — the opposite of Java's sealed-switch compile error. Adding a variant won't break existing switches.
- **Fake exhaustiveness in three layers:** a loud/panicking `default` (or dead-letter route for Kafka), a centralized variant listing that forces a reviewable diff, and — the real answer — the `exhaustive` linter in CI, which checks both sum-type switches and `iota` switches.
- **Be consistent about value vs pointer receivers** for the marker method, or your `case *T:` / `case T:` will silently never match.

**Next up:** Day 24 — Go's answer to checked exceptions and `try/finally`: `panic`/`recover` internals (the deferred-call unwind, `recover` only working in a deferred function, repanic and stack-trace preservation), why panics must not cross API/goroutine boundaries, and the recover-in-a-middleware pattern that keeps a single bad Chi handler or Kafka message from taking down the process.
