# Learn Go Everyday

A deep-dive Go lesson generated every day by Claude — one focused, ~15-minute read per day, each exploring a single concept thoroughly rather than skimming the surface.

## Motivation

I'm a backend/mobile engineer with a background in iOS, Laravel/PHP, and Spring Boot/Java, and I wanted to learn Go with real depth rather than just enough to be productive. So I set up a scheduled task with Claude to write me one dense lesson every day: no "what is a goroutine" intros, just the mechanics, the runtime behavior, and the gotchas that actually bite in production. This repo is the collected output.

## How this works

Each lesson is produced by a daily scheduled task I configured in Claude, working from a brief I wrote: my background, my stack, and the format I wanted (depth over breadth, real production gotchas, contrasts with the languages I already know). Claude picks the next topic, writes the lesson, and I keep the ones worth keeping here. The direction and curation are mine; the drafting is Claude's.

The brief shapes every lesson:

- **Depth over breadth** — one concept, explored properly.
- **Contrast with Java / PHP / Spring Boot** wherever it illuminates something Go-specific (dispatch, memory model, GC, error handling).
- **Real gotchas** — each lesson calls out at least one thing that causes actual bugs.
- **Runnable snippets** where they help.

The examples lean on a typical backend stack (HTTP APIs, gRPC, Kafka, Postgres, Redis), reflecting the kinds of services I work on — but the concepts are general.

## Lessons by topic

### Idiomatic Go patterns
- [Day 01 — Interface internals: the nil trap & two-word representation](day-01-interface-internals.md)
- [Day 06 — Error design: sentinels, custom types, and wrapping](day-06-error-design.md)
- [Day 09 — Generics at depth](day-09-generics.md)
- [Day 10 — Reflection at depth](day-10-reflection.md)
- [Day 13 — Functional options](day-13-functional-options.md)
- [Day 14 — `io.Reader` / `io.Writer` at depth](day-14-io-reader-writer.md)
- [Day 25 — `defer` internals beyond cleanup](day-25-defer-internals.md)

### Concurrency & runtime internals
- [Day 02 — The GMP scheduler](day-02-gmp-scheduler.md)
- [Day 05 — Goroutines & channels at depth](day-05-goroutines-channels.md)
- [Day 07 — The `sync` package internals](day-07-sync-package.md)
- [Day 08 — `sync/atomic` & the Go memory model](day-08-sync-atomic-memory-model.md)
- [Day 21 — The race detector](day-21-race-detector.md)

### Production engineering
- [Day 03 — Context propagation](day-03-context-propagation.md)
- [Day 11 — Unit testing & mocking](day-11-testing-mocking.md)
- [Day 15 — `bufio.Scanner` & `bufio.Writer`](day-15-bufio-scanner-writer.md)
- [Day 16 — `net/http` internals](day-16-net-http-internals.md)
- [Day 17 — `http.Server` timeouts & graceful shutdown](day-17-http-server-timeouts-graceful-shutdown.md)
- [Day 18 — Context propagation through the server](day-18-context-propagation-through-server.md)
- [Day 19 — `slog` structured logging](day-19-slog-structured-logging.md)
- [Day 20 — Graceful Kafka consumer shutdown](day-20-graceful-kafka-consumer-shutdown.md)

### Performance & profiling
- [Day 04 — Escape analysis](day-04-escape-analysis.md)
- [Day 12 — pprof in production](day-12-pprof-production.md)
- [Day 26 — Struct memory layout](day-26-struct-memory-layout.md)
- [Day 27 — `sync.Pool` internals](day-27-sync-pool-internals.md)
- [Day 28 — The Go garbage collector](day-28-garbage-collector.md)
- [Day 29 — `runtime/trace` & the execution tracer](day-29-execution-tracer.md)
- [Day 30 — Benchmarking with `testing.B`](day-30-benchmarking-testing-b.md)

### Paradigm & language design
- [Day 22 — Composition over inheritance & struct embedding](day-22-composition-embedding-no-virtual-dispatch.md)
- [Day 23 — `iota` & sealed sum types](day-23-iota-sealed-sum-types.md)
- [Day 24 — `panic` / `recover` internals](day-24-panic-recover.md)

## Format

Each lesson is a single Markdown file named `day-XX-topic-slug.md`, ends with a **Summary** of key takeaways, and previews the next day's topic. It's an ongoing project — more days get added over time.
