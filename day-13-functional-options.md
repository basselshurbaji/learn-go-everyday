# Day 13 — Functional Options

**Area:** Idiomatic Go Patterns  
**Read time:** ~15 minutes

---

## The Problem With Constructors

In Java or PHP you've probably written constructors that accumulate parameters:

```java
// Java — constructor explosion
new KafkaConsumer(brokers, groupId, timeout, maxRetries, tlsConfig, logger);
```

When requirements grow you either add more positional parameters (breaking every caller), introduce overloaded constructors (combinatorial explosion), or reach for a Builder. Spring solves this with `@ConfigurationProperties` + setters. None of these translate cleanly to Go — and for good reason.

Go has no overloading, no optional parameters, and no constructors. What it *does* have is first-class functions, and that's all you need.

---

## Functional Options: The Pattern

The core idea: define a type for a function that mutates a config struct, then accept a variadic slice of those functions.

```go
package rediscache

import (
	"crypto/tls"
	"time"
)

type Cache struct {
	addr        string
	password    string
	db          int
	dialTimeout time.Duration
	tlsConfig   *tls.Config
	maxRetries  int
	onError     func(err error)
}

// Option is the functional option type.
type Option func(*Cache)

func New(addr string, opts ...Option) *Cache {
	c := &Cache{
		addr:        addr,
		dialTimeout: 5 * time.Second, // sensible defaults
		maxRetries:  3,
	}
	for _, opt := range opts {
		opt(c)
	}
	return c
}
```

Each option is just a function that closes over the value it needs:

```go
func WithPassword(password string) Option {
	return func(c *Cache) {
		c.password = password
	}
}

func WithDB(db int) Option {
	return func(c *Cache) {
		c.db = db
	}
}

func WithDialTimeout(d time.Duration) Option {
	return func(c *Cache) {
		c.dialTimeout = d
	}
}

func WithTLS(cfg *tls.Config) Option {
	return func(c *Cache) {
		c.tlsConfig = cfg
	}
}

func WithErrorHandler(fn func(error)) Option {
	return func(c *Cache) {
		c.onError = fn
	}
}
```

Call site reads like documentation:

```go
cache := rediscache.New(
    "redis:6379",
    rediscache.WithPassword("secret"),
    rediscache.WithDB(2),
    rediscache.WithDialTimeout(2*time.Second),
)
```

---

## Why This Beats the Alternatives

**Config struct + zero values** is the naive approach:

```go
// Tempting, but broken
type Options struct {
    Password    string
    DB          int
    DialTimeout time.Duration
}
cache := New("redis:6379", Options{DB: 2})
```

The problem: zero values are ambiguous. `DialTimeout: 0` — did the caller set it to zero, or forget to set it? You can't distinguish, so you can't apply defaults safely. You end up with `DialTimeout: 5 * time.Second` as the zero value being "wrong" and needing docs saying "leave it zero for the default" — which is a lie.

**Builder pattern** works but adds a layer:

```java
// Java Builder — Go equivalent would be:
New("redis:6379").WithDB(2).WithTimeout(2*time.Second).Build()
```

This requires method receivers on a builder type, a separate `Build()` step, and if you forget `Build()`, you get a builder instead of a cache. More surface area for bugs.

Functional options sidestep all of this: options are applied *inside* the constructor, defaults are set before options run, and the returned value is already fully constructed.

---

## Adding Options Without Breaking Callers

This is the real payoff. Say your `Cache` needs a new field six months later:

```go
// New field added to Cache struct
type Cache struct {
    // ... existing fields ...
    poolSize int  // NEW
}

// New option — zero impact on existing callers
func WithPoolSize(n int) Option {
    return func(c *Cache) {
        c.poolSize = n
    }
}

// Constructor gets a new default
func New(addr string, opts ...Option) *Cache {
    c := &Cache{
        addr:        addr,
        dialTimeout: 5 * time.Second,
        maxRetries:  3,
        poolSize:    10, // NEW default
    }
    for _, opt := range opts {
        opt(c)
    }
    return c
}
```

Every existing `New("redis:6379", ...)` call compiles unchanged and gets the new default. Nobody needs to update their code. This is the key property that makes functional options the canonical Go approach for SDK-style APIs.

---

## Applying It to Your Stack

Here's the same pattern on a gRPC client wrapper — the kind you'd write at Anghami when wrapping an internal service:

```go
package catalogclient

import (
	"context"
	"time"

	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"
)

type Client struct {
	target      string
	timeout     time.Duration
	dialOptions []grpc.DialOption
	interceptors []grpc.UnaryClientInterceptor
}

type Option func(*Client)

func WithTimeout(d time.Duration) Option {
	return func(c *Client) { c.timeout = d }
}

func WithUnaryInterceptor(i grpc.UnaryClientInterceptor) Option {
	return func(c *Client) {
		c.interceptors = append(c.interceptors, i)
	}
}

func WithInsecure() Option {
	return func(c *Client) {
		c.dialOptions = append(c.dialOptions, grpc.WithTransportCredentials(insecure.NewCredentials()))
	}
}

func New(target string, opts ...Option) (*Client, error) {
	c := &Client{
		target:  target,
		timeout: 10 * time.Second,
	}
	for _, opt := range opts {
		opt(c)
	}

	dialOpts := append(c.dialOptions,
		grpc.WithChainUnaryInterceptor(c.interceptors...),
	)

	conn, err := grpc.Dial(c.target, dialOpts...)
	if err != nil {
		return nil, err
	}
	_ = conn // store on Client in real code
	return c, nil
}
```

Callers in your service's `main.go` or integration layer:

```go
client, err := catalogclient.New(
    "catalog-service:50051",
    catalogclient.WithInsecure(),
    catalogclient.WithTimeout(5*time.Second),
    catalogclient.WithUnaryInterceptor(tracingInterceptor),
    catalogclient.WithUnaryInterceptor(metricsInterceptor),
)
```

Notice `WithUnaryInterceptor` is called twice — functional options naturally support multi-valued fields by appending, something positional parameters can't express at all.

---

## The Real Gotcha: Validating Options

The pattern has a subtle gap — options run silently, and invalid combinations aren't caught until runtime (or never).

**Gotcha: conflicting options applied in order, last wins silently**

```go
cache := rediscache.New(
    "redis:6379",
    rediscache.WithDB(1),
    rediscache.WithDB(2), // silently overwrites — no warning
)
// c.db == 2, caller may not realize they passed conflicting opts
```

This is usually fine, but for security-sensitive fields (TLS config, auth) you may want to detect it. The fix is to validate *after* applying options, not during:

```go
func New(addr string, opts ...Option) (*Cache, error) {
	c := &Cache{
		addr:        addr,
		dialTimeout: 5 * time.Second,
		maxRetries:  3,
	}
	for _, opt := range opts {
		opt(c)
	}
	// Validate post-application
	if c.dialTimeout <= 0 {
		return nil, fmt.Errorf("rediscache: dial timeout must be positive, got %v", c.dialTimeout)
	}
	if c.maxRetries < 0 {
		return nil, fmt.Errorf("rediscache: maxRetries must be >= 0")
	}
	return c, nil
}
```

Note the signature change to `(*Cache, error)` — this is idiomatic for constructors that can fail. Don't swallow errors in `New`; make the caller handle them at startup rather than at first use.

**Second gotcha: options that capture mutable state**

```go
// BUG: opts slice is shared
opts := []rediscache.Option{rediscache.WithDB(1)}
cacheA := rediscache.New("redis-a:6379", opts...)
opts = append(opts, rediscache.WithDB(2)) // this does NOT affect cacheA
cacheB := rediscache.New("redis-b:6379", opts...)
```

This one is actually fine because `append` on the caller side doesn't mutate the interior of the option functions themselves. But watch out for options that close over *pointers*:

```go
tlsCfg := &tls.Config{InsecureSkipVerify: false}
opt := rediscache.WithTLS(tlsCfg)

// Later, someone mutates tlsCfg...
tlsCfg.InsecureSkipVerify = true  // BUG: affects already-applied option

cache := rediscache.New("redis:6379", opt)
// cache.tlsConfig.InsecureSkipVerify == true — surprise
```

If your option wraps a pointer, clone it inside the option function:

```go
func WithTLS(cfg *tls.Config) Option {
	return func(c *Cache) {
		clone := cfg.Clone() // tls.Config has a Clone() method
		c.tlsConfig = clone
	}
}
```

---

## Summary

- Functional options = a `type Option func(*YourStruct)` variadic parameter on your constructor
- Defaults go in the constructor *before* options run — zero values stay zero-value-safe
- Adding new options is non-breaking: existing callers compile and get the new default automatically
- Beats config structs (ambiguous zero values), builder pattern (extra indirection + forgot-to-call-Build bugs), and positional parameters (breaks callers on signature change)
- Validate *after* applying all options, not inside each option function
- Clone pointer values inside option functions to avoid shared-mutable-state bugs
- The variadic signature `opts ...Option` means zero options is valid — no need for a "default" constructor overload

---

**Next up — Day 14:** `io.Reader` and `io.Writer` at depth: how the interface composition model enables zero-copy streaming in Kafka consumers and gRPC handlers, and why wrapping readers/writers is Go's alternative to decorator classes.
