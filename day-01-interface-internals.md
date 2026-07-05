# Day 1 — Interface Internals: The Nil Trap & Two-Word Representation

> **Area:** Idiomatic Go Patterns (depth)
> **Assumes:** You know implicit interface satisfaction and structural typing
> **Time to read:** ~15 min | **Time to run:** ~10 min

---

## What an Interface Actually Is in Memory

You know interfaces satisfy implicitly. Here's what the runtime actually stores when you assign a value to an interface.

Every interface value is a **two-word struct**:

```
┌──────────┬──────────┐
│   type   │   data   │
│ *itab    │ *value   │
└──────────┴──────────┘
```

- **type pointer (`*itab`)** — points to a descriptor that knows the concrete type and the method dispatch table.
- **data pointer** — points to the actual value (or holds it inline if it fits in a pointer).

An interface is `nil` only when **both words are nil**. This is where the trap lives.

---

## The Nil Interface Trap

This is one of the most common real bugs in Go codebases. Read this slowly.

```go
package main

import "fmt"

type AppError struct{ msg string }

func (e *AppError) Error() string { return e.msg }

func getError(fail bool) error {
    var err *AppError // typed nil pointer — concrete type is *AppError, value is nil
    if fail {
        err = &AppError{"something broke"}
    }
    return err // ← BUG: this is never a nil interface
}

func main() {
    err := getError(false)

    if err != nil {
        fmt.Println("got an error:", err) // This prints. Always.
    } else {
        fmt.Println("no error")           // This never runs.
    }
}
```

**Output:**
```
got an error: <nil>
```

Why? When you return `err` (a `*AppError` typed nil), Go wraps it into an interface value with:
- type word = `*AppError` (non-nil)
- data word = nil

The interface itself is **not nil** because its type word is set. `err != nil` is `true`.

### The Fix

Return the untyped `nil` directly:

```go
func getError(fail bool) error {
    if fail {
        return &AppError{"something broke"}
    }
    return nil // untyped nil → both interface words are nil → truly nil
}
```

**Rule:** Never return a typed nil pointer via an interface return type. Always return the bare `nil` literal.

This exact bug appears in production Go services when people do:

```go
var dbErr *DatabaseError
if someCondition {
    dbErr = &DatabaseError{...}
}
return dbErr // returning typed nil — your caller's nil check silently fails
```

---

## Type Assertions vs Type Switches

You have an interface value and want the concrete type back. Two tools:

### Type Assertion

```go
var n Notifier = EmailNotifier{From: "noreply@anghami.com"}

// Single-return form — panics if wrong type
e := n.(EmailNotifier)

// Two-return form — safe, use this
e, ok := n.(EmailNotifier)
if ok {
    fmt.Println("email from:", e.From)
}
```

Single-return assertion is fine when you're 100% certain of the type (e.g., after a type switch). Anywhere else, use the two-return form.

### Type Switch

When you have multiple possible concrete types — common in gRPC error handling or Kafka message routing:

```go
func handleEvent(e Event) {
    switch v := e.(type) {
    case *PlayEvent:
        fmt.Printf("play: track=%s user=%s\n", v.TrackID, v.UserID)
    case *SkipEvent:
        fmt.Printf("skip: track=%s\n", v.TrackID)
    case *ErrorEvent:
        fmt.Printf("error: %v\n", v.Err)
    default:
        fmt.Printf("unknown event type: %T\n", v)
    }
}
```

The `%T` verb is your friend for debugging — it prints the concrete type of any value, including through interfaces.

---

## Interface Performance: What It Costs

Interface dispatch is not free. When you call a method through an interface, Go:
1. Dereferences the type pointer to find the method table (`itab`)
2. Looks up the method address
3. Calls through that pointer

This is one indirect function call — similar cost to a virtual dispatch in Java or a vtable lookup in C++. In a tight loop processing millions of Kafka messages, this matters.

```go
// Benchmark: direct call vs interface call
type Adder interface{ Add(a, b int) int }

type ConcreteAdder struct{}
func (ConcreteAdder) Add(a, b int) int { return a + b }

func BenchmarkDirect(b *testing.B) {
    a := ConcreteAdder{}
    for i := 0; i < b.N; i++ {
        _ = a.Add(i, i+1)
    }
}

func BenchmarkInterface(b *testing.B) {
    var a Adder = ConcreteAdder{}
    for i := 0; i < b.N; i++ {
        _ = a.Add(i, i+1)
    }
}
```

Run with `go test -bench=. -benchmem`. You'll see the interface version is slightly slower and may show allocations if the value escapes to the heap. More on escape analysis in a future lesson.

The takeaway: interfaces everywhere in your service boundaries = totally fine. Interfaces in your hot path inner loops = profile first.

---

## A Real Pattern: Wrapping gRPC Errors Through Interfaces

Coming back to your stack — this nil trap appears naturally with gRPC status errors:

```go
import "google.golang.org/grpc/status"

func callUpstream() error {
    var grpcErr *status.Status // typed nil
    // ... some grpc call that doesn't fail ...
    return grpcErr.Err() // returns a typed nil wrapped in error interface — trap!
}
```

The safe pattern when building gRPC wrappers:

```go
func callUpstream() error {
    resp, err := client.GetUser(ctx, req)
    if err != nil {
        return fmt.Errorf("upstream GetUser: %w", err)
    }
    _ = resp
    return nil // explicit untyped nil
}
```

---

## Today's Exercise

1. Write a function `func validate(input string) error` that returns a `*ValidationError` (your own type) when input is empty, and `nil` otherwise.
2. Deliberately hit the nil interface trap — return the typed nil and observe the broken `nil` check.
3. Fix it. Add a test that asserts `validate("hello") == nil`.
4. As a bonus: write a type switch that distinguishes `*ValidationError` from `*DatabaseError` and handles each differently.

---

## What's Next

**Next up — Day 02:** GMP scheduler — G/M/P model, how the runtime multiplexes goroutines onto OS threads, work stealing, and what actually happens to an M when your goroutine blocks on a syscall.
