# Day 06 — Error Design: Custom Types, Sentinel Errors, and the Unwrap Protocol

Go's error model is deceptively simple on the surface — `error` is just an interface with one method. But the design decisions you make around errors compound fast in a production service: wrapping chains that span Postgres → business logic → gRPC response, type assertions that silently fail, and one nil-wrapping gotcha that breaks `errors.Is` checks in ways that are genuinely hard to debug.

This lesson goes deep on how errors actually work at the type level, when to use sentinel errors vs custom types, and how to wire the unwrap protocol correctly across the layers of a real API.

---

## The `error` Interface — What You're Actually Holding

```go
type error interface {
    Error() string
}
```

That's it. An `error` value is a two-word interface value: a pointer to the type descriptor and a pointer to the data. This has a consequence you'll hit on day one with database code — the nil-wrapping gotcha — but we'll get there.

---

## Sentinel Errors

A sentinel is a package-level `var` of type `error` whose *identity* is what matters, not its message.

```go
var ErrNotFound = errors.New("not found")
```

`errors.New` returns a `*errorString`. The key property: every call to `errors.New` produces a distinct pointer, so two sentinels with identical messages are never `==` to each other.

```go
var ErrA = errors.New("oops")
var ErrB = errors.New("oops")

fmt.Println(ErrA == ErrB) // false — different pointers
```

**When to use sentinels:** Signal a known, named condition that callers need to branch on, but where there's no additional data to carry. Classic examples from the stdlib: `io.EOF`, `sql.ErrNoRows`, `context.Canceled`, `context.DeadlineExceeded`.

In your stack, a good sentinel is something like:

```go
// in your domain/errors package
var ErrNotFound = errors.New("resource not found")
var ErrUnauthenticated = errors.New("unauthenticated")
```

**The problem with sentinels:** They carry no context. When `sql.ErrNoRows` bubbles up through five layers, you've lost which query failed and why. That's where wrapping comes in.

---

## `fmt.Errorf` and the `%w` Verb

Go 1.13 introduced `%w` for wrapping:

```go
row, err := db.QueryRowContext(ctx, query, userID)
if err != nil {
    return fmt.Errorf("getUserByID %d: %w", userID, err)
}
```

The result is an opaque `*fmt.wrapError` that implements:

```go
func (e *wrapError) Unwrap() error { return e.err }
```

This single method is the entire unwrap protocol. `errors.Is` and `errors.As` walk the chain by calling `Unwrap()` recursively until they find a match or reach nil.

```go
// errors.Is does this internally:
func Is(err, target error) bool {
    for {
        if err == target { return true }
        if x, ok := err.(interface{ Unwrap() error }); ok {
            err = x.Unwrap()
        } else {
            return false
        }
    }
}
```

So this works correctly:

```go
wrapped := fmt.Errorf("service layer: %w", sql.ErrNoRows)
fmt.Println(errors.Is(wrapped, sql.ErrNoRows)) // true
```

---

## Custom Error Types

When you need to carry structured data — an HTTP status code, a gRPC code, a Postgres constraint name — a sentinel is not enough. You want a custom type.

```go
type AppError struct {
    Code    string
    Message string
    Err     error // the wrapped cause
}

func (e *AppError) Error() string {
    if e.Err != nil {
        return fmt.Sprintf("[%s] %s: %v", e.Code, e.Message, e.Err)
    }
    return fmt.Sprintf("[%s] %s", e.Code, e.Message)
}

func (e *AppError) Unwrap() error { return e.Err }
```

You must implement `Unwrap() error` yourself — it's not automatic. Without it, `errors.Is` and `errors.As` stop walking at your type.

Usage:

```go
func getTrack(ctx context.Context, id int64) (*Track, error) {
    track, err := db.GetTrack(ctx, id)
    if errors.Is(err, sql.ErrNoRows) {
        return nil, &AppError{Code: "NOT_FOUND", Message: "track not found", Err: err}
    }
    if err != nil {
        return nil, fmt.Errorf("getTrack: %w", err)
    }
    return track, nil
}
```

Then at the gRPC handler layer:

```go
func (s *TrackService) GetTrack(ctx context.Context, req *pb.GetTrackRequest) (*pb.Track, error) {
    track, err := s.repo.GetTrack(ctx, req.Id)
    if err != nil {
        var appErr *AppError
        if errors.As(err, &appErr) && appErr.Code == "NOT_FOUND" {
            return nil, status.Error(codes.NotFound, appErr.Message)
        }
        return nil, status.Error(codes.Internal, "internal error")
    }
    return toProto(track), nil
}
```

`errors.As` walks the chain looking for an `*AppError` and populates your local variable if found. This is the idiomatic way to recover typed error data across layer boundaries.

---

## The `Unwrap() []error` Variant (Go 1.20+)

Go 1.20 added support for errors that wrap *multiple* causes — specifically for `errors.Join`:

```go
err1 := errors.New("kafka consumer failed")
err2 := errors.New("db flush failed")
combined := errors.Join(err1, err2)

fmt.Println(errors.Is(combined, err1)) // true
fmt.Println(errors.Is(combined, err2)) // true
```

`errors.Join` returns a type that implements `Unwrap() []error` instead of `Unwrap() error`. The `errors.Is` and `errors.As` implementations in Go 1.20+ handle both variants. Useful in a Kafka consumer shutdown where you're draining multiple partitions and want to collect all failures without discarding any.

---

## Wrapping Chains Across Real Boundaries

Here's what a realistic Anghami-style chain looks like, from Postgres → repo → service → gRPC:

```go
// --- repo layer ---
func (r *TrackRepo) GetByID(ctx context.Context, id int64) (*Track, error) {
    var t Track
    err := r.db.QueryRowContext(ctx, `SELECT id, title FROM tracks WHERE id = $1`, id).
        Scan(&t.ID, &t.Title)
    if errors.Is(err, sql.ErrNoRows) {
        return nil, fmt.Errorf("TrackRepo.GetByID id=%d: %w", id, ErrNotFound)
    }
    if err != nil {
        return nil, fmt.Errorf("TrackRepo.GetByID id=%d: %w", id, err)
    }
    return &t, nil
}

// --- service layer ---
func (s *TrackService) GetTrack(ctx context.Context, id int64) (*Track, error) {
    track, err := s.repo.GetByID(ctx, id)
    if err != nil {
        return nil, fmt.Errorf("TrackService.GetTrack: %w", err)
    }
    return track, nil
}

// --- gRPC handler ---
func (h *Handler) GetTrack(ctx context.Context, req *pb.GetTrackRequest) (*pb.TrackResponse, error) {
    track, err := h.svc.GetTrack(ctx, req.Id)
    if err != nil {
        if errors.Is(err, ErrNotFound) {
            return nil, status.Error(codes.NotFound, "track not found")
        }
        h.logger.Error("GetTrack failed", zap.Error(err))
        return nil, status.Error(codes.Internal, "internal server error")
    }
    return toProto(track), nil
}
```

The full error string from `err.Error()` at the gRPC handler would be:

```
TrackService.GetTrack: TrackRepo.GetByID id=42: track not found
```

That's your breadcrumb trail in logs. And `errors.Is(err, ErrNotFound)` still returns `true` despite three wrapping layers. This is the design you want: rich messages for logging, clean identity checks for branching.

---

## The Nil-Wrapping Gotcha

This is the one that bites everyone. It involves returning a typed nil pointer as an error interface.

```go
type ValidationError struct {
    Field   string
    Message string
}
func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation: %s %s", e.Field, e.Message)
}

func validate(input string) *ValidationError {
    if input == "" {
        return &ValidationError{Field: "input", Message: "required"}
    }
    return nil // typed nil
}

func process(input string) error {
    err := validate(input)
    return err // ← THE TRAP
}
```

Now watch:

```go
err := process("hello")
if err != nil {
    fmt.Println("got error:", err) // THIS PRINTS
}
```

**Wait, what?** `validate` returned `nil`, so why is `err != nil`?

Because `process` returns an `error` interface. When Go assigns `err` (a `*ValidationError` with value `nil`) to an `error` interface, it creates an interface value with:
- type word: `*ValidationError` (non-nil)
- data word: `nil`

An interface is only nil when *both* words are nil. Here the type word is set, so `err != nil` is `true` even though the underlying pointer is nil. Calling `err.Error()` on it will panic.

**The fix:** Never return a concrete pointer type as error from a function that returns `error`. Return `error` directly.

```go
func validate(input string) error { // return error, not *ValidationError
    if input == "" {
        return &ValidationError{Field: "input", Message: "required"}
    }
    return nil // this is a true nil interface
}
```

Or, if the function signature must return a concrete type for other callers, be explicit at the boundary:

```go
func process(input string) error {
    err := validate(input)
    if err != nil {
        return err
    }
    return nil
}
```

This same trap appears with database drivers, custom scanner types, and any function that returns a concrete error pointer. The Go `vet` tool catches some cases of this, but not all — a linter like `staticcheck` (SA4023) is more reliable.

---

## Sentinel vs Custom Type — Decision Table

| Need | Use |
|------|-----|
| Signal a known condition, no extra data | Sentinel (`var ErrX = errors.New(...)`) |
| Carry structured context (codes, IDs, fields) | Custom struct implementing `error` + `Unwrap` |
| Wrap a cause with context message | `fmt.Errorf("context: %w", err)` |
| Combine multiple independent errors | `errors.Join(err1, err2)` |
| Check if error matches a sentinel anywhere in chain | `errors.Is(err, target)` |
| Extract a typed error from the chain | `errors.As(err, &target)` |
| Expose cause for walking | Implement `Unwrap() error` |

---

## A Note on `errors.As` Pointer Semantics

`errors.As` requires a **pointer to the target type**:

```go
var appErr *AppError
errors.As(err, &appErr) // correct: &appErr is **AppError
```

A common mistake:

```go
var appErr AppError
errors.As(err, &appErr) // wrong: &appErr is *AppError — panics or doesn't match
```

The function signature is `func As(err error, target any) bool`. Internally it uses reflection and requires `target` to be a non-nil pointer to either an `error` implementation or a type that implements `error`. Getting the pointer level wrong compiles fine but either panics or returns false silently.

---

## Postgres-Specific: Unwrapping `pgconn.PgError`

When using `pgx` or `lib/pq`, Postgres errors come back as typed structs with constraint names, error codes, and table names. You can use `errors.As` to get at them:

```go
import "github.com/jackc/pgx/v5/pgconn"

func insertTrack(ctx context.Context, db *pgxpool.Pool, t *Track) error {
    _, err := db.Exec(ctx, `INSERT INTO tracks (id, title) VALUES ($1, $2)`, t.ID, t.Title)
    if err != nil {
        var pgErr *pgconn.PgError
        if errors.As(err, &pgErr) {
            if pgErr.Code == "23505" { // unique_violation
                return fmt.Errorf("insertTrack: duplicate track id=%d: %w", t.ID, ErrConflict)
            }
        }
        return fmt.Errorf("insertTrack: %w", err)
    }
    return nil
}
```

You translate the driver-specific error into your domain sentinel (`ErrConflict`) at the repo boundary, keeping the upper layers free from pgx imports. This is the layering you want.

---

## Summary

- `error` is a two-word interface; an interface is nil only when both the type and data words are nil — this is the source of the nil-wrapping gotcha.
- Sentinels are for named conditions with no data; custom types are for structured context; `fmt.Errorf("%w")` is for adding message context while preserving chain walkability.
- Implement `Unwrap() error` on every custom error type — without it, `errors.Is` and `errors.As` stop at your type.
- `errors.Is` checks identity by walking the unwrap chain; `errors.As` extracts a typed value by walking the same chain.
- Translate driver-specific errors (Postgres constraint codes, gRPC status codes) at the boundary layer into domain sentinels or types, so upper layers stay decoupled.
- `errors.As` requires `&target` where `target` is a pointer to the concrete type — getting the pointer level wrong is a silent failure.
- Go 1.20+ `errors.Join` supports multi-cause errors via `Unwrap() []error`; useful for fan-out shutdown scenarios.

**Next up:** The `sync` package internals — `Mutex` vs `RWMutex` under load, `sync.Map` vs a mutex-guarded map, and `sync.Pool` as a GC pressure valve in hot paths like request serialization.
