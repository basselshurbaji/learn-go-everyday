# Day 26 — Struct memory layout: padding, the zero-size `struct{}`, and the false sharing that kills your hot counters

Yesterday's `defer` lesson was about *time* — when code runs. Today is about *space* — how the compiler arranges your struct's fields in memory, and why that arrangement quietly determines both how much RAM your service burns and how fast your concurrent counters actually go. None of this is visible in the source. A struct's fields are not packed in the order you wrote them; they're laid out according to alignment rules, and getting the order wrong inflates every instance by ~40%. At the other extreme, a struct with *no* fields occupies zero bytes and underpins two idioms you use constantly. And there's a concurrency trap hiding in here that no amount of correct locking will save you from.

## Alignment and padding: the compiler is not packing your fields

Every Go type has an *alignment* requirement: an `int64` or a pointer or a `float64` must sit at a memory address that's a multiple of 8 (on amd64/arm64); an `int32` at a multiple of 4; an `int16` at 2; a `bool`/`byte` anywhere. The compiler honors this by inserting **padding bytes** between fields, and it lays fields out in *source order* — it does **not** reorder them for you (unlike some C compilers' options, and unlike what you might expect coming from a world where you never think about this). The total struct size is then rounded up to a multiple of the largest field's alignment, so that arrays of the struct keep every element aligned.

Here's a cache-entry struct written the "natural" way — booleans next to the data they describe:

```go
type CacheEntry struct {
	Hot      bool  // offset 0   (1 byte) ... then 7 bytes padding
	ExpireAt int64 // offset 8   (8 bytes)
	Stale    bool  // offset 16  (1 byte) ... then 7 bytes padding
	Size     int64 // offset 24  (8 bytes)
	Dirty    bool  // offset 32  (1 byte) ... then 7 bytes padding to align the struct
}
// unsafe.Sizeof(CacheEntry{}) == 40
```

Three single-byte bools each force 7 bytes of padding because the `int64` after them must land on an 8-byte boundary, and the struct's total size rounds up to 40. Now group the wide fields first and pack the bools together:

```go
type CacheEntry struct {
	ExpireAt int64 // offset 0  (8 bytes)
	Size     int64 // offset 8  (8 bytes)
	Hot      bool  // offset 16 (1 byte)
	Stale    bool  // offset 17 (1 byte)
	Dirty    bool  // offset 18 (1 byte) ... 5 bytes padding to round up to 24
}
// unsafe.Sizeof(CacheEntry{}) == 24
```

Same fields, same types, identical behavior — **40 bytes down to 24, a 40% reduction**, purely from field order. The rule of thumb: **order fields from widest to narrowest** (8-byte types, then 4, then 2, then 1). That packs the small stragglers into the trailing padding instead of scattering them.

Why care? It's per-instance. A 40→24 shrink on a struct you cache a few million of in Redis-backing maps, or one you allocate per Kafka message in a high-throughput consumer, is real heap saved and real GC pressure removed — and tighter structs mean more of them per cache line, which speeds up iteration. This is invisible in PHP (arrays/objects are heap-boxed bags of pointers) and mostly invisible in the JVM (the object layout is the JVM's business and the header already dominates small objects). In Go you own the layout, so it's on you.

You don't have to eyeball offsets. `go vet`'s `fieldalignment` analyzer (from `golang.org/x/tools/go/analysis/passes/fieldalignment`) flags and even auto-fixes sub-optimal structs:

```
$ fieldalignment -fix ./...
# struct of size 40 could be 24
```

A caveat before you go reordering everything: only bother for structs that exist in large numbers or are performance-sensitive. For a config struct you allocate once, optimizing for the reader by grouping related fields wins over saving 16 bytes you'll never miss.

## The zero-size `struct{}`: zero bytes, two idioms

`struct{}` — the empty struct — has **size zero**. `unsafe.Sizeof(struct{}{})` is `0`. All zero-size values share a single address (`runtime.zerobase`), so allocating any number of them costs nothing. This powers two idioms you already use:

**The set.** Go has no `Set` type. The idiomatic one is `map[K]struct{}`, because the value carries no information — you only care about key presence — and `struct{}` stores literally nothing per entry:

```go
seen := make(map[string]struct{}, len(ids))
for _, id := range ids {
	seen[id] = struct{}{}
}
if _, ok := seen[candidate]; ok { /* present */ }
```

People often reach for `map[string]bool` instead, which works but stores a pointless byte per entry and invites the `seen[x] == false` ambiguity (absent vs. present-and-false). `map[string]struct{}` makes "membership only" explicit and uses less memory.

**The signal channel.** `chan struct{}` is the canonical "an event happened, no payload" channel — exactly what `context.Context.Done()` returns, and what you reach for to signal shutdown to a Kafka consumer or fan-out workers:

```go
done := make(chan struct{})
go func() {
	<-done // blocks until close
	consumer.Close()
}()
// elsewhere:
close(done) // broadcast: every receiver unblocks, zero bytes moved
```

`close(done)` is the broadcast trick — every goroutine blocked on `<-done` wakes at once, and no value is ever allocated or copied.

## The real gotcha: false sharing destroys your hot concurrent counters

Here's the one that causes baffling production performance bugs. CPUs don't move memory in bytes — they move **cache lines**, 64 bytes at a time. The cache-coherency protocol (MESI) tracks ownership *per line*. When one core writes to a line, every other core that has that line cached must invalidate its copy. That's fine when cores touch different lines. But if two independent variables happen to sit in the *same* 64-byte line, a write to one invalidates the other for every other core — even though logically nothing is shared. This is **false sharing**, and it silently throttles correctly-written, lock-free code.

The classic victim is a struct of per-shard atomic counters in a hot path — say, per-partition metrics in a Kafka consumer or per-endpoint request counters behind a Chi router:

```go
type Stats struct {
	Processed atomic.Uint64 // offset 0
	Errors    atomic.Uint64 // offset 8 — SAME cache line as Processed
}
```

`Processed` and `Errors` are 8 bytes apart, comfortably inside one 64-byte line. If goroutine A hammers `s.Processed.Add(1)` on core 0 while goroutine B hammers `s.Errors.Add(1)` on core 1, the two cores ping-pong ownership of that single line on *every increment*. Each `Add` stalls waiting for the line to bounce across the interconnect. Throughput can collapse by an order of magnitude versus the same two counters spaced apart — and there's no race, no contention you can see in a mutex profile, nothing wrong with the code. It just runs mysteriously slowly under concurrency.

The fix is to pad each hot counter onto its own cache line:

```go
import "golang.org/x/sys/cpu"

type Stats struct {
	Processed atomic.Uint64
	_         cpu.CacheLinePad // pads out to a full cache line
	Errors    atomic.Uint64
	_         cpu.CacheLinePad
}
```

`cpu.CacheLinePad` is a zero-named `[N]byte` sized to the platform's cache line (64 on most, 128 on some arm64). Now `Processed` and `Errors` live on separate lines, the cores stop fighting, and throughput recovers. This is the same reason `sync.Pool` and the runtime's own per-P structures are cache-line padded internally. Reach for it only on genuinely hot, independently-written fields — padding every struct wastes memory and hurts the *common* case where you *want* fields packed together.

One subtle layout footnote that connects the two halves of today: a **zero-size field as the *last* field of a struct gets padded anyway.** If `struct{}` is trailing, the compiler adds a byte of padding so that taking its address doesn't produce a pointer pointing *past* the allocation (which would risk the GC mis-associating it with the next object). So `struct{ x int64; _ struct{} }` is 16 bytes, not 8 — zero-size doesn't mean free when it's at the tail.

## Summary

- **Fields are laid out in source order with padding inserted for alignment** (8-byte types on 8-byte boundaries, etc.); total size rounds up to the widest field's alignment. The compiler does **not** reorder fields for you.
- **Order fields widest-to-narrowest** to pack small fields into trailing padding. The `CacheEntry` example goes from 40 bytes to 24 — a 40% shrink — with no behavioral change. Use `go vet`'s `fieldalignment -fix` to find and fix these automatically.
- **`struct{}` is zero bytes.** `map[K]struct{}` is the idiomatic set (no wasted value byte, no absent-vs-false ambiguity), and `chan struct{}` is the canonical payload-free signal channel — `close(ch)` broadcasts to all receivers.
- **False sharing:** independent variables sharing one 64-byte cache line force cores to invalidate each other's caches on every write, collapsing the throughput of hot atomic counters with no visible contention. Pad hot, independently-written fields with `cpu.CacheLinePad`.
- **Gotcha:** a trailing zero-size field is padded by one byte so its address can't point past the struct — zero-size isn't free at the tail.
- Layout is invisible in PHP and mostly the JVM's business; in Go you own it, so both memory footprint and concurrent throughput are yours to win or lose.

**Next up:** Day 27 — `sync.Pool` internals: the per-P private/shared cache structure, the victim cache that survives one GC, why `Get` can return `nil`, and the reset-or-leak gotcha when pooling Protobuf messages in a Kafka consumer.
