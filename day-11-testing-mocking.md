# Day 11 — Unit Testing & Mocking in Go

## Table-Driven Tests, Interface Design for Testability, and gomock/mockery in Practice

---

### Why Go testing feels different from JUnit/Mockito

If you're coming from Spring Boot, your test muscle memory is: annotate a class with `@ExtendWith(MockitoExtension.class)`, slap `@Mock` on fields, call `when(...).thenReturn(...)`, assert. The framework does the wiring.

Go has no annotation magic, no reflection-driven injection at test time, and no default "test runner" that discovers suites. What you get instead is a lean `testing` package, a convention (`_test.go` files), and a standard command (`go test`). The power comes from the language itself — particularly from how interfaces work — not from a framework.

This changes the design pressure on your code. If your production code is hard to test in Go, the root cause is almost always the same: **a dependency was taken as a concrete type instead of an interface.**

---

### Table-Driven Tests: The Standard Idiom

The most idiomatic Go test pattern is the table-driven test. You define a slice of cases, loop, run each as a sub-test. Here's what it looks like against a real function — a token validator you might use in a Chi middleware:

```go
// auth.go
package auth

import "errors"

var ErrExpired = errors.New("token expired")
var ErrMalformed = errors.New("token malformed")

type Claims struct {
    UserID string
    Scopes []string
}

func ParseToken(token string, secret []byte) (*Claims, error) {
    // real impl would use jwt.Parse — simplified here
    if token == "" {
        return nil, ErrMalformed
    }
    if token == "expired" {
        return nil, ErrExpired
    }
    return &Claims{UserID: "u1", Scopes: []string{"read"}}, nil
}
```

```go
// auth_test.go
package auth

import (
    "errors"
    "testing"
)

func TestParseToken(t *testing.T) {
    secret := []byte("s3cr3t")

    cases := []struct {
        name      string
        token     string
        wantErr   error
        wantUser  string
    }{
        {
            name:     "valid token",
            token:    "valid.jwt.here",
            wantUser: "u1",
        },
        {
            name:    "empty token returns malformed",
            token:   "",
            wantErr: ErrMalformed,
        },
        {
            name:    "expired token",
            token:   "expired",
            wantErr: ErrExpired,
        },
    }

    for _, tc := range cases {
        t.Run(tc.name, func(t *testing.T) {
            claims, err := ParseToken(tc.token, secret)

            if tc.wantErr != nil {
                if !errors.Is(err, tc.wantErr) {
                    t.Fatalf("want error %v, got %v", tc.wantErr, err)
                }
                return
            }
            if err != nil {
                t.Fatalf("unexpected error: %v", err)
            }
            if claims.UserID != tc.wantUser {
                t.Errorf("want userID %q, got %q", tc.wantUser, claims.UserID)
            }
        })
    }
}
```

Key things to internalize:

- `t.Run(name, func)` creates **sub-tests** — each gets its own pass/fail, runs independently, and is visible as `TestParseToken/valid_token` in output.
- `t.Fatal` stops the current sub-test (not the whole suite). `t.Error` continues running.
- No assertion library needed. The stdlib is enough for most cases. `testify/assert` adds syntactic sugar but isn't required.

Run with: `go test -v -run TestParseToken ./auth/`

---

### Interface Design That Makes or Breaks Testability

The single most important testability decision in Go is **where you define your interface**. In Java you define interfaces in a package and implementations implement them explicitly. In Go, satisfaction is implicit and interfaces are **defined by the consumer, not the producer**.

This is the canonical pattern for a repository used in a gRPC handler:

```go
// user/handler.go  (consumer defines the interface it needs)
package user

import (
    "context"
    userv1 "myapp/gen/proto/user/v1"
)

// UserRepo is the interface this handler needs — not what Postgres can do.
type UserRepo interface {
    GetByID(ctx context.Context, id string) (*userv1.User, error)
    Save(ctx context.Context, u *userv1.User) error
}

type Handler struct {
    repo UserRepo
}

func NewHandler(repo UserRepo) *Handler {
    return &Handler{repo: repo}
}

func (h *Handler) GetUser(ctx context.Context, req *userv1.GetUserRequest) (*userv1.GetUserResponse, error) {
    u, err := h.repo.GetByID(ctx, req.UserId)
    if err != nil {
        return nil, err
    }
    return &userv1.GetUserResponse{User: u}, nil
}
```

The production `PostgresUserRepo` struct never mentions `UserRepo` — it just happens to satisfy it. In tests, you inject whatever satisfies the interface.

**The gotcha that bites teams:** defining too-wide interfaces. If `UserRepo` includes 20 methods but `GetUser` only calls `GetByID`, your test mock must stub 20 methods even though 19 are irrelevant. Define **role interfaces** — the smallest interface a consumer actually needs. This also makes it trivial to see what a function depends on.

---

### Hand-Written Mocks vs Code Generation

**When to hand-write:** small interfaces (1–3 methods), tests you own, interfaces that rarely change. A hand-written mock is just a struct that satisfies the interface:

```go
// user/handler_test.go
package user_test

import (
    "context"
    "errors"
    "testing"

    userv1 "myapp/gen/proto/user/v1"
    "myapp/user"
)

// mockUserRepo is a hand-written test double.
type mockUserRepo struct {
    getUserFn func(ctx context.Context, id string) (*userv1.User, error)
    saveFn    func(ctx context.Context, u *userv1.User) error
}

func (m *mockUserRepo) GetByID(ctx context.Context, id string) (*userv1.User, error) {
    return m.getUserFn(ctx, id)
}

func (m *mockUserRepo) Save(ctx context.Context, u *userv1.User) error {
    return m.saveFn(ctx, u)
}

func TestGetUser_NotFound(t *testing.T) {
    repo := &mockUserRepo{
        getUserFn: func(ctx context.Context, id string) (*userv1.User, error) {
            return nil, errors.New("not found")
        },
    }

    h := user.NewHandler(repo)
    _, err := h.GetUser(context.Background(), &userv1.GetUserRequest{UserId: "u99"})
    if err == nil {
        t.Fatal("expected error, got nil")
    }
}
```

This is readable, zero-dependency, and grep-able. The downside: as interfaces grow, keeping mocks in sync is manual work.

**When to use code generation:** large interfaces (e.g., the full Kafka consumer client), shared mocks used across packages, or interfaces you don't own (third-party SDKs). Two tools dominate:

- **`mockery`** — generates from interface declarations, Go-idiomatic output, integrates with `go generate`
- **`gomock` + `mockgen`** — Google-backed, uses `EXPECT()` style (feels more Mockito-like)

---

### gomock in Practice

Install: `go install go.uber.org/mock/mockgen@latest` (uber-go/mock, the maintained fork)

Add to your interface file:

```go
//go:generate mockgen -source=handler.go -destination=mocks/mock_user_repo.go -package=mocks
```

Run `go generate ./user/...` — it produces `mocks/mock_user_repo.go`.

Usage in tests:

```go
// user/handler_gomock_test.go
package user_test

import (
    "context"
    "errors"
    "testing"

    "go.uber.org/mock/gomock"
    userv1 "myapp/gen/proto/user/v1"
    "myapp/user"
    "myapp/user/mocks"
)

func TestGetUser_gomock(t *testing.T) {
    ctrl := gomock.NewController(t)
    // ctrl.Finish() is called automatically via t.Cleanup in newer versions,
    // but explicit is fine: defer ctrl.Finish()

    repo := mocks.NewMockUserRepo(ctrl)

    // Set expectation: GetByID called once with any context and "u1"
    repo.EXPECT().
        GetByID(gomock.Any(), "u1").
        Return(&userv1.User{Id: "u1", Name: "Bassel"}, nil).
        Times(1)

    h := user.NewHandler(repo)
    resp, err := h.GetUser(context.Background(), &userv1.GetUserRequest{UserId: "u1"})
    if err != nil {
        t.Fatal(err)
    }
    if resp.User.Name != "Bassel" {
        t.Errorf("unexpected name: %s", resp.User.Name)
    }
    // gomock asserts Times(1) was satisfied when ctrl is finished
}
```

**EXPECT matchers worth knowing:**

| Matcher | Meaning |
|---|---|
| `gomock.Any()` | any value |
| `gomock.Eq(v)` | equals v (default for literal args) |
| `gomock.Not(v)` | does not equal v |
| `gomock.AssignableToTypeOf(x)` | same type as x |
| `gomock.InAnyOrder(slice)` | slice elements, order-independent |

**Call verification** is the killer feature over hand-written mocks. If `GetByID` was never called but `Times(1)` was set, the test fails automatically when the controller is finished. This catches bugs where your handler silently returns early without calling the repo.

---

### mockery in Practice

`mockery` (v2) is friendlier for projects that use `go generate` heavily. Config-driven via `.mockery.yaml`:

```yaml
# .mockery.yaml
with-expecter: true
dir: "{{.InterfaceDir}}/mocks"
outpkg: mocks
filename: "mock_{{.InterfaceName}}.go"
```

```go
//go:generate mockery --name=UserRepo
```

With `with-expecter: true`, mockery generates typed `EXPECT()` chains that are compile-time checked — no stringly-typed method names:

```go
// mockery-generated usage
repo.EXPECT().GetByID(mock.Anything, "u1").Return(user, nil)
```

The advantage over gomock: the generated `EXPECT()` struct has one method per interface method, so you get autocomplete and can't typo a method name.

---

### Real Gotcha: Testing Kafka Consumers

Testing a Kafka consumer is where interface design choices bite hardest. If you take `*kafka.Reader` directly:

```go
// BAD — untestable without a real Kafka broker
type Consumer struct {
    reader *kafka.Reader  // concrete segmentio/kafka-go type
}
```

You can't swap it in tests. Instead:

```go
// Good — consumer defines what it needs from the reader
type MessageReader interface {
    ReadMessage(ctx context.Context) (kafka.Message, error)
    Close() error
}

type Consumer struct {
    reader MessageReader
}
```

Now in tests you inject a `mockMessageReader` that returns pre-baked `kafka.Message` values — no broker needed, runs in milliseconds. The `*kafka.Reader` satisfies `MessageReader` implicitly in production.

The **gotcha**: `kafka.Message` is a struct, not an interface — you can return it directly from your mock. But `kafka.Message.Value` is `[]byte`. Teams often forget to test what happens when `Value` is invalid JSON and the consumer calls `json.Unmarshal` on it. Add a case:

```go
{
    name:    "malformed JSON in message",
    payload: []byte(`{broken`),
    wantErr: true,
},
```

---

### Summary

- Table-driven tests with `t.Run` are the idiomatic Go pattern — sub-tests give you granular pass/fail without a framework.
- **Consumer-defined, role-scoped interfaces** are the foundation of testability. If you can't swap a dependency in tests, you took a concrete type.
- Hand-written mocks are fine for small interfaces; use `gomock` or `mockery` when interfaces are large or shared across packages.
- `gomock` `EXPECT()` + `Times()` gives you **call verification for free** — tests fail if expected interactions don't happen.
- `mockery` with `with-expecter: true` adds compile-time safety over gomock's string-based matching.
- For Kafka consumers: wrap the reader behind a `MessageReader` interface. Test the message-processing logic with pre-baked `kafka.Message` values, and always include a malformed-payload case.

**Next up — Day 12:** `pprof` in production: heap profiling, goroutine dumps, and how to attach a `/debug/pprof` endpoint to a Chi or gRPC server without leaking it to the public internet.
