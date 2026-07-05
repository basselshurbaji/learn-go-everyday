# Day 09 — Generics at Depth: Type Parameters, Constraints, and the `~T` Trap

**Area:** Idiomatic Go Patterns

---

## Why Generics Feel Different from Java's

In Java, generics are erased at compile time — `List<String>` becomes `List` at runtime, and the JVM has no idea what `T` was. That erasure causes the classic `List<String>` vs `List<Integer>` footguns and forces you into `? extends T` / `? super T` wildcard gymnastics.

Go took a different path. Generics in Go are *monomorphized*: the compiler generates a concrete function (or reuses a shape-compatible one) for each distinct instantiation. No erasure, no reflection tricks needed to recover the type at runtime, no boxing of primitives. The mental model is closer to C++ templates than to Java generics — but with hard constraint checking at the definition site, not the call site.

---

## Type Parameters: The Basics You Already Know, Faster

```go
// A typed Set backed by a map — useful for deduplication in Kafka consumers.
type Set[T comparable] struct {
    m map[T]struct{}
}

func NewSet[T comparable]() *Set[T] {
    return &Set[T]{m: make(map[T]struct{})}
}

func (s *Set[T]) Add(v T) { s.m[v] = struct{}{} }
func (s *Set[T]) Has(v T) bool { _, ok := s.m[v]; return ok }
func (s *Set[T]) Len() int { return len(s.m) }
```

`comparable` is a built-in constraint — it allows any type that supports `==` and `!=`. The compiler rejects instantiations like `Set[[]byte]` (slices aren't comparable) at compile time, not at runtime. That's the deal: constraints are enforced at the definition site.

---

## Constraints: Interfaces, Now With Type Sets

Before generics, interfaces described *behavior* (method sets). With generics, interfaces also describe *type sets* — the set of types that satisfy the constraint.

```go
// "Ordered" is a type set: any type whose underlying type is one of these.
type Ordered interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64 |
        ~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64 |
        ~float32 | ~float64 | ~string
}

func Min[T Ordered](a, b T) T {
    if a < b {
        return a
    }
    return b
}
```

Notice `~int` not `int`. This is the crux of today's lesson.

---

## The `~T` vs `T` Distinction — and Why It Bites in Production

`int` in a constraint means *exactly the type `int`*. `~int` means *any type whose **underlying type** is `int`*.

```go
type UserID int
type Score int

// Without ~: only bare `int` satisfies
type ExactInt interface{ int }

// With ~: UserID, Score, and int all satisfy
type AnyInt interface{ ~int }

func doubleExact[T ExactInt](v T) T { return v * 2 }
func doubleAny[T AnyInt](v T) T    { return v * 2 }

func main() {
    var id UserID = 42
    // doubleExact(id)  // COMPILE ERROR: UserID does not implement ExactInt
    fmt.Println(doubleAny(id)) // Works: underlying type of UserID is int
}
```

In your codebase, you almost certainly have domain types like `type TrackID int64` or `type UserID int64`. If you write a generic helper — say, a cache key formatter — using `int64` in the constraint instead of `~int64`, every domain type is silently excluded. The code compiles, but you end up writing separate non-generic functions or casting everywhere.

**Rule of thumb:** In constraints meant to accept a family of numeric or string-based domain types, always use `~T`. Use bare `T` only when you explicitly want to exclude named types (rare in application code).

---

## Type Inference: When You Don't Have to Write `[T]`

Go infers type arguments from function arguments — not from return types.

```go
// Inferred from args — idiomatic
min := Min(3, 5)           // T inferred as int
min2 := Min(3.0, 5.0)     // T inferred as float64

// NOT inferred from return context
var result float64 = Min(3, 5)  // still int — inference uses args, not assignment
```

A common pattern in middleware or repository layers is a generic result-mapper:

```go
func Map[In, Out any](slice []In, fn func(In) Out) []Out {
    out := make([]Out, len(slice))
    for i, v := range slice {
        out[i] = fn(v)
    }
    return out
}

// In a gRPC handler — no type params needed, both inferred from args
trackIDs := Map(rows, func(r pgRow) int64 { return r.TrackID })
```

Inference breaks down when there's *no* function argument that pins the type — for example, when the type parameter only appears in the return type:

```go
func Zero[T any]() T { var z T; return z }

// Must be explicit — Go can't infer T from nothing
z := Zero[int]()
```

---

## Constraints With Methods + Types: The Power Combo

Constraints can require both a type set *and* method signatures:

```go
type Cacheable interface {
    ~string | ~int | ~int64
    CacheKey() string
}
```

But there's a subtle gotcha: a constraint with a non-empty type set **cannot be used as a regular interface value**. This compiles:

```go
var _ Ordered = 3          // COMPILE ERROR: Ordered has type elements
```

You can only use `Ordered` as a type constraint, not as a runtime value. If you need both generics *and* runtime polymorphism, you often need two separate constructs — a constraint for compile-time instantiation and a plain interface for dynamic dispatch.

---

## Practical: A Generic Cache Wrapper for Redis

```go
package cache

import (
    "context"
    "encoding/json"
    "fmt"
    "time"

    "github.com/redis/go-redis/v9"
)

// Cacheable requires a JSON-serializable type with a cache key.
type Cacheable[T any] struct {
    client *redis.Client
    ttl    time.Duration
}

func New[T any](client *redis.Client, ttl time.Duration) *Cacheable[T] {
    return &Cacheable[T]{client: client, ttl: ttl}
}

func (c *Cacheable[T]) Get(ctx context.Context, key string) (T, bool, error) {
    var zero T
    data, err := c.client.Get(ctx, key).Bytes()
    if err == redis.Nil {
        return zero, false, nil
    }
    if err != nil {
        return zero, false, fmt.Errorf("cache get %s: %w", key, err)
    }
    var v T
    if err := json.Unmarshal(data, &v); err != nil {
        return zero, false, fmt.Errorf("cache unmarshal %s: %w", key, err)
    }
    return v, true, nil
}

func (c *Cacheable[T]) Set(ctx context.Context, key string, v T) error {
    data, err := json.Marshal(v)
    if err != nil {
        return fmt.Errorf("cache marshal %s: %w", key, err)
    }
    return c.client.Set(ctx, key, data, c.ttl).Err()
}
```

Usage in a gRPC handler:

```go
trackCache := cache.New[TrackResponse](redisClient, 5*time.Minute)

if track, ok, err := trackCache.Get(ctx, fmt.Sprintf("track:%d", id)); ok {
    return track, nil
}
```

No `interface{}`, no type assertions, no `reflect` — the compiler guarantees type safety end-to-end.

---

## The Real Gotcha: Instantiating a Generic Type Doesn't Copy Constraints

```go
type Ring[T any] struct {
    items []T
    head  int
}

func (r *Ring[T]) Push(v T)    { /* ... */ }
func (r *Ring[T]) Pop() (T, bool) { /* ... */ }

// This compiles — but you can now store anything, including non-comparable types.
// If you later try to deduplicate, you'll have to add a second type parameter
// or use a separate helper. Plan your constraints at definition time.
var r Ring[[]byte]  // fine — but you can't use []byte in a map or == comparison
```

If you define a generic container with `any`, you lose the ability to add comparison-based methods later without introducing a second type parameter or a constraint at the struct level. The fix: be explicit about constraints *when you define the type*, not when you use it.

---

## Summary

- Go generics are monomorphized (concrete types generated), not erased like Java's
- `T` in a constraint means *exactly* that type; `~T` means any type with `T` as its underlying type — prefer `~T` for domain-typed numeric/string families
- Type inference works from function *arguments*, not return types or assignment context
- Constraints with type elements (non-empty type sets) cannot be used as regular interface values at runtime
- Plan constraints at the type/function *definition* — retrofitting them later forces API changes

---

**Next up:** Reflection at depth — when `reflect` is unavoidable (codec registration, DI containers), how `reflect.Type` and `reflect.Value` work under the hood, and the performance cliff that makes it a last resort.
