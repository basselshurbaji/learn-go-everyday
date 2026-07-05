# Day 20 — Graceful Kafka Consumer Shutdown at Depth

Day 17 taught the server side of shutdown: `Shutdown(ctx)` drains in-flight HTTP requests and `BaseContext` cancellation aborts downstream work. A Kafka consumer is the mirror image and a much nastier problem, because the thing you're racing isn't *your* shutdown — it's the **group coordinator** yanking partitions out from under you the instant it notices you're leaving. Today is about the rebalance-vs-drain race: why a naive `for msg := range claims()` loop silently *reprocesses* (or, worse, *loses the offset commit for*) in-flight messages on SIGTERM, and how the consumer-group session lifecycle in `sarama`/`franz-go` forces a specific shutdown shape on you.

## Why this is harder than HTTP shutdown

With HTTP, *you* own the listener. When you stop accepting, no new requests arrive and you drain what's in flight on your own schedule. Kafka inverts ownership. Partitions are *leased* to you by the group coordinator for the duration of a **session**. The moment you signal "I'm leaving" — or even just stop calling the poll loop fast enough — the coordinator triggers a **rebalance**, revokes your partitions, and reassigns them to a surviving member. That revocation is not cooperative-on-your-terms; if you don't react inside the session timeout, the broker fences you off entirely and your final offset commit is *rejected*.

So the failure mode is specific: a message you've already processed (wrote to Postgres, produced a downstream event) but whose offset you hadn't yet committed gets reassigned to another consumer, which processes it **again**. At-least-once becomes accidental-twice. The whole game is committing the offset for every fully-processed message *before* you lose the right to commit it.

## The sarama consumer-group lifecycle

`sarama`'s API encodes the lifecycle in three callbacks on a `ConsumerGroupHandler`. Understanding *when each fires relative to a rebalance* is the entire lesson:

```go
type ConsumerGroupHandler interface {
    Setup(ConsumerGroupSession) error                       // session opened: partitions assigned
    Cleanup(ConsumerGroupSession) error                     // session ending: about to lose partitions
    ConsumeClaim(ConsumerGroupSession, ConsumerGroupClaim) error // per-partition message loop
}
```

You drive it with a `for` loop around `Consume`, because **every rebalance ends the current session and returns from `Consume`** — you have to call it again to join the next session:

```go
func runConsumer(ctx context.Context, group sarama.ConsumerGroup, h sarama.ConsumerGroupHandler) error {
    for {
        // Consume returns on every rebalance; ctx cancellation is the exit signal.
        if err := group.Consume(ctx, []string{"play-events"}, h); err != nil {
            return err
        }
        if ctx.Err() != nil { // our shutdown, not a rebalance
            return ctx.Err()
        }
    }
}
```

If you've written a Spring Boot `@KafkaListener`, the container hides all of this — `ConcurrentMessageListenerContainer.stop()` does the drain-and-commit dance for you, and `AckMode` decides commit timing. In Go you *are* the container. There is no framework holding the offset for you; the cost of that control is that the race is yours to lose.

## The gotcha: `ConsumeClaim`'s range loop loses in-flight messages

Here is the loop almost everyone writes first, and it's broken:

```go
func (h *handler) ConsumeClaim(sess sarama.ConsumerGroupSession, claim sarama.ConsumerGroupClaim) error {
    for msg := range claim.Messages() {        // ❌ the trap
        if err := h.process(msg); err != nil {  // write to Postgres, etc.
            continue
        }
        sess.MarkMessage(msg, "")               // stages offset for the next auto-commit
    }
    return nil
}
```

Two distinct bugs hide here.

First, **`MarkMessage` does not commit** — it stages the offset in memory for sarama's background auto-committer (default every 1s) or for the commit that `Cleanup` *would* do. If a SIGTERM-triggered rebalance fires in the sub-second window after `process()` succeeded but before the marked offset is flushed, the new owner reprocesses that message. The fix is to flush explicitly at the drain boundary.

Second, and subtler: **when the partition is revoked mid-batch, sarama closes `claim.Messages()`**, so the `range` exits cleanly — but any message you'd pulled into a local batch buffer and not yet processed is simply *gone from your side*; it stays uncommitted and the new owner picks it up. That's actually the *correct* outcome for unprocessed messages — the danger is only the already-processed-but-uncommitted ones. The mental model to internalize: **`range claim.Messages()` exiting is not your shutdown — it's a partition revocation, and it can happen at any time, including mid-batch.** Treat the channel closing as "I am losing this partition *now*."

## The correct shutdown shape

Wire SIGTERM to cancel the context that drives `Consume`, and do the final offset flush at the `Setup`/`Cleanup` boundary so it runs *while you still hold the session*:

```go
func main() {
    ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGTERM, syscall.SIGINT)
    defer stop()

    cfg := sarama.NewConfig()
    cfg.Version = sarama.V3_6_0_0
    cfg.Consumer.Offsets.AutoCommit.Enable = false // we commit deliberately, not on a timer
    cfg.Consumer.Group.Rebalance.Timeout = 60 * time.Second // time the coordinator gives us to drain

    group, _ := sarama.NewConsumerGroup([]string{"broker:9092"}, "play-svc", cfg)
    h := &handler{}

    go func() { _ = runConsumer(ctx, group, h) }()

    <-ctx.Done()                 // SIGTERM received
    if err := group.Close(); err != nil { // leaves the group gracefully, triggers Cleanup
        log.Printf("group close: %v", err)
    }
}

func (h *handler) ConsumeClaim(sess sarama.ConsumerGroupSession, claim sarama.ConsumerGroupClaim) error {
    for {
        select {
        case msg, ok := <-claim.Messages():
            if !ok {
                return nil // partition revoked OR session ending — stop cleanly
            }
            if err := h.process(sess.Context(), msg); err != nil {
                return err
            }
            sess.MarkMessage(msg, "")
        case <-sess.Context().Done():
            return nil // session context cancels on rebalance/shutdown — bail promptly
        }
    }
}

func (h *handler) Cleanup(sess sarama.ConsumerGroupSession) error {
    sess.Commit() // flush marked offsets WHILE we still own the partitions
    return nil
}
```

The key moves: auto-commit **off** so commit timing is explicit; `Cleanup` calls `sess.Commit()` synchronously *before* the session releases the partitions (this is your last chance — after `Cleanup` returns, a commit is fenced); and `ConsumeClaim` watches `sess.Context().Done()` so a slow `process()` can't blow past the rebalance timeout and get the whole member fenced. `group.Close()` (not just cancelling `ctx`) is what makes the leave *graceful* — it sends a `LeaveGroup` request so the coordinator rebalances immediately instead of waiting out the session timeout, and it runs `Cleanup` for every assigned partition.

## Sizing it against Kubernetes

This only works if the OS gives you time. `terminationGracePeriodSeconds` (default 30s) must exceed your worst-case `process()` plus `Rebalance.Timeout`, or the kubelet SIGKILLs you mid-`Cleanup` and you lose the final commit anyway — the exact bug you were trying to prevent. If a single message can take 10s to process and your rebalance timeout is 60s, a 30s grace period is a latent data-duplication incident waiting for your next deploy.

`frang-go` models the same race with a different surface: you call `cl.PollFetches(ctx)` in a loop and register an `OnPartitionsRevoked` callback where you commit. Same lifecycle, same rule — **commit in the revoke hook, while you still own the partition.** The library changes; the coordinator's contract doesn't.

## Summary

- A Kafka consumer doesn't own its partitions — the **group coordinator leases** them per *session* and can revoke them at any time via rebalance. Shutdown is a race against that revocation, not a calm self-paced drain like HTTP.
- The danger is the **already-processed-but-uncommitted** message: lose the right to commit and the new owner reprocesses it, turning at-least-once into accidental-twice.
- `MarkMessage` only **stages** an offset; it is not a commit. With auto-commit off, you must `sess.Commit()` explicitly — and the correct place is `Cleanup`, which runs *while you still hold the partitions*.
- `range claim.Messages()` exiting means **"partition revoked now,"** not "my shutdown." Select on `sess.Context().Done()` so slow processing can't exceed the rebalance timeout and get the member fenced.
- Use `group.Close()` (sends `LeaveGroup`) for a graceful, immediate rebalance rather than cancelling context and waiting out the session timeout.
- Size `terminationGracePeriodSeconds` > worst-case `process()` + `Rebalance.Timeout`, or Kubernetes SIGKILL re-creates the very duplication bug you fixed.

**Next up:** Day 21 — the race detector at depth (`-race`): how the ThreadSanitizer-based happens-before engine actually detects data races, why it only catches races it *observes at runtime*, the shadow-memory cost, and instrumenting Kafka/HTTP integration tests to catch concurrent map writes before prod.
