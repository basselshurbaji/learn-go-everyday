# Day 15 — `bufio.Scanner` and `bufio.Writer`: Buffering, Tokens, and the Flush Trap

**Area:** Production Engineering

---

## Why Buffering Exists

Every `os.File`, `net.Conn`, or gRPC stream implements `io.Reader`/`io.Writer` directly. Each `Read`/`Write` call is a syscall. Syscalls are cheap but not free — on Linux, crossing the kernel boundary costs ~100–300 ns. If you're writing one byte at a time (or reading one line at a time from a Kafka message body), you're burning syscall budget needlessly.

`bufio` bolts a userspace buffer in front of any `io.Reader` or `io.Writer`. Reads and writes accumulate in memory; the underlying syscall only fires when the buffer is full (or explicitly flushed). Same data, far fewer syscalls.

```go
// Without bufio: every Fprintf is a write syscall on the conn
fmt.Fprintf(conn, "line 1\n")
fmt.Fprintf(conn, "line 2\n")

// With bufio.Writer: both lines land in the 4096-byte buffer;
// one syscall fires when you Flush() or the buffer fills
bw := bufio.NewWriter(conn)
fmt.Fprintf(bw, "line 1\n")
fmt.Fprintf(bw, "line 2\n")
bw.Flush() // <-- without this, data never leaves the process
```

The buffer size defaults to **4096 bytes**. Use `bufio.NewWriterSize(w, n)` to tune it; larger buffers reduce syscalls further but cost heap memory.

---

## `bufio.Writer` — The Flush Trap

`bufio.Writer` wraps any `io.Writer`. Its contract is simple: **data written to it is not guaranteed to reach the underlying writer until `Flush()` is called.**

This is where production bugs live.

### The gRPC interceptor scenario

Imagine a server-side unary interceptor that logs the response body for audit purposes:

```go
func AuditInterceptor(
    ctx context.Context,
    req any,
    info *grpc.UnaryServerInfo,
    handler grpc.UnaryHandler,
) (any, error) {
    // Wrap a log writer in bufio for "efficiency"
    bw := bufio.NewWriter(auditLog)

    resp, err := handler(ctx, req)
    if err != nil {
        return nil, err
    }

    // Marshal response and write to audit log
    b, _ := proto.Marshal(resp.(proto.Message))
    bw.Write(b)

    return resp, nil
    // BUG: Flush() never called — b sits in the buffer forever
}
```

The interceptor returns successfully. The caller gets its response. The audit log has nothing. No error, no panic — just silent data loss. The buffer is GC'd with the data still in it.

**Fix:** always defer a flush, and check its error:

```go
bw := bufio.NewWriter(auditLog)
defer func() {
    if ferr := bw.Flush(); ferr != nil {
        log.Error("audit flush failed", zap.Error(ferr))
    }
}()
```

### Flush errors are real

`Flush()` can fail — network timeouts, disk full, closed pipes. If you `defer bw.Flush()` without capturing the error, you silently swallow write failures. The deferred flush pattern above (with named return or closure) is the correct idiom.

---

## `bufio.Scanner` — The Token Model

`bufio.Scanner` is the idiomatic way to read structured text line by line (or word by word, or any custom delimiter). It wraps any `io.Reader` and exposes a simple scan loop:

```go
scanner := bufio.NewScanner(r)
for scanner.Scan() {
    line := scanner.Text() // current token as string
    // scanner.Bytes() gives []byte — zero-alloc, but slice is reused each iteration
}
if err := scanner.Err(); err != nil {
    // real error — io.EOF is consumed internally and never surfaces here
    log.Fatal(err)
}
```

The key insight: **`scanner.Scan()` returns `false` on both EOF and error.** You must check `scanner.Err()` after the loop — if it's `nil`, you hit clean EOF; if it's non-nil, something went wrong mid-stream.

### The `SplitFunc` model

The scanning behavior is controlled by a `bufio.SplitFunc`:

```go
type SplitFunc func(data []byte, atEOF bool) (advance int, token []byte, err error)
```

`advance` tells the scanner how many bytes to consume from `data`. `token` is the extracted token (or `nil` to request more data). The built-in split functions are:

| Function | Splits on |
|---|---|
| `bufio.ScanLines` | `\n` (default) |
| `bufio.ScanWords` | whitespace |
| `bufio.ScanBytes` | one byte at a time |
| `bufio.ScanRunes` | one UTF-8 rune at a time |

You can plug in your own. Suppose you're consuming a Kafka message where records are delimited by a null byte:

```go
func scanNullDelimited(data []byte, atEOF bool) (int, []byte, error) {
    if atEOF && len(data) == 0 {
        return 0, nil, nil // no more data
    }
    if i := bytes.IndexByte(data, 0x00); i >= 0 {
        return i + 1, data[:i], nil // return bytes before null, consume null
    }
    if atEOF {
        return len(data), data, nil // final token with no trailing delimiter
    }
    return 0, nil, nil // request more data
}

scanner := bufio.NewScanner(kafkaMessageBody)
scanner.Split(scanNullDelimited)
for scanner.Scan() {
    processRecord(scanner.Bytes())
}
```

### The 64 KB gotcha

`bufio.Scanner` has a default maximum token size of **65536 bytes** (`bufio.MaxScanTokenSize`). If a single line (or token) exceeds this, `Scan()` returns `false` and `scanner.Err()` returns `bufio.ErrTooLong`.

This bites in production when scanning structured log files, large Protobuf text output, or any stream where individual records can be large:

```go
scanner := bufio.NewScanner(bigFile)
// Grow the buffer: initial size 64KB, max 10MB
buf := make([]byte, 64*1024)
scanner.Buffer(buf, 10*1024*1024)
```

Call `scanner.Buffer(buf, max)` **before** the first `Scan()` call. Calling it mid-loop has no effect.

---

## `Bytes()` vs `Text()` — The Reuse Trap

`scanner.Bytes()` returns a slice into the scanner's internal buffer. It's zero-allocation but **the slice is invalid after the next `Scan()` call**:

```go
var records [][]byte
for scanner.Scan() {
    records = append(records, scanner.Bytes()) // BUG: all entries alias the same memory
}
// All records now contain the last scanned token

// Fix: copy the bytes
for scanner.Scan() {
    b := make([]byte, len(scanner.Bytes()))
    copy(b, scanner.Bytes())
    records = append(records, b)
}
```

`scanner.Text()` allocates a new string each call — safe to store, but costs an allocation. For hot paths (e.g., a Kafka consumer scanning thousands of records), use `scanner.Bytes()` + `copy`, or process in-place without storing.

---

## Putting It Together: Buffered gRPC Response Writer

A pattern that combines both: a gRPC server streaming handler that buffers outbound Protobuf frames to reduce write syscalls, with guaranteed flushing:

```go
func (s *Server) StreamLogs(req *pb.LogRequest, stream pb.LogService_StreamLogsServer) error {
    // Wrap the stream's send in a bufio.Writer via an adapter
    pr, pw := io.Pipe()
    bw := bufio.NewWriterSize(pw, 32*1024)

    go func() {
        defer pw.Close()
        scanner := bufio.NewScanner(s.logSource)
        buf := make([]byte, 64*1024)
        scanner.Buffer(buf, 1024*1024) // allow up to 1MB log lines
        for scanner.Scan() {
            bw.Write(scanner.Bytes())
            bw.WriteByte('\n')
            if bw.Buffered() > 16*1024 {
                bw.Flush() // send when buffer is half full — controls latency vs throughput
            }
        }
        bw.Flush() // final flush
    }()

    // Read from pipe and send as gRPC stream frames
    frameBuf := make([]byte, 4096)
    for {
        n, err := pr.Read(frameBuf)
        if n > 0 {
            if sendErr := stream.Send(&pb.LogChunk{Data: frameBuf[:n]}); sendErr != nil {
                return sendErr
            }
        }
        if err == io.EOF {
            return nil
        }
        if err != nil {
            return err
        }
    }
}
```

---

## Summary

- `bufio.Writer` accumulates writes in a userspace buffer; data reaches the underlying writer **only on `Flush()`** or buffer full. Forgetting `Flush()` = silent data loss.
- Always `defer bw.Flush()` and capture its error — `Flush()` can fail.
- `bufio.Scanner` uses a `SplitFunc` to tokenize any `io.Reader`. Default split is `ScanLines`.
- Default max token size is **64 KB** — call `scanner.Buffer(buf, max)` before first `Scan()` for large records.
- `scanner.Bytes()` slices into internal memory reused each iteration — copy before storing.
- `scanner.Err()` is the only way to distinguish clean EOF from a real error; check it after every scan loop.

---

**Next up — Day 16:** `net/http` internals at depth: how `http.Transport` manages connection pooling, why `resp.Body` must always be drained and closed, and the `MaxIdleConnsPerHost` trap that silently throttles your downstream calls.
