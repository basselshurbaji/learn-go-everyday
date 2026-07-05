# Day 14 — `io.Reader` and `io.Writer`: The Interfaces That Run Go I/O

## What They Are

Every I/O operation in Go flows through one of two interfaces:

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}
```

That's it. No base classes, no inheritance, no `InputStream`/`OutputStream` hierarchy like Java. Any type that implements `Read` is a `Reader`. Any type that implements `Write` is a `Writer`. The Go standard library — files, network connections, HTTP bodies, Kafka message buffers, gzip streams, encryption layers — all speak through these two method signatures.

---

## `io.Reader`: Pulling Bytes Out

A `Reader` is anything you can pull bytes from. The caller provides a buffer `p`, and the implementation fills it with up to `len(p)` bytes.

```go
// Reading from a file
f, _ := os.Open("track.mp3")
defer f.Close()

buf := make([]byte, 1024)
n, err := f.Read(buf)
fmt.Printf("read %d bytes, err: %v\n", n, err)
fmt.Printf("first bytes: %x\n", buf[:n])
```

`bytes.NewReader` turns a `[]byte` into a `Reader` — useful when you have data in memory but a function expects a `Reader`:

```go
payload := []byte(`{"track_id": 42, "quality": "high"}`)
r := bytes.NewReader(payload)

// now r satisfies io.Reader — pass it anywhere
json.NewDecoder(r).Decode(&req)
```

`strings.NewReader` does the same for strings:

```go
r := strings.NewReader("hello kafka")
data, _ := io.ReadAll(r)  // reads until EOF
```

The important thing to hold onto: **`Read` returns however many bytes are available right now, up to `len(p)`.** Over a file on disk that's usually the whole buffer. Over a network connection (Kafka, gRPC, HTTP) it's whatever arrived in the last TCP segment — often much less. We'll come back to this.

---

## `io.Writer`: Pushing Bytes In

A `Writer` is anything you can push bytes into. You hand it a `[]byte` and it consumes them.

```go
// Writing to stdout
n, err := os.Stdout.Write([]byte("hello\n"))

// Writing to a file
f, _ := os.Create("output.log")
defer f.Close()
f.Write([]byte("event: user_played\n"))
```

`bytes.Buffer` implements both `Reader` and `Writer` — it's an in-memory buffer you can write into and then read back from:

```go
var buf bytes.Buffer

// write side: serialize a proto message into the buffer
data, _ := proto.Marshal(msg)
buf.Write(data)

// read side: send the buffer bytes over HTTP
http.Post(url, "application/octet-stream", &buf)
```

`io.Discard` is a `Writer` that throws everything away — useful in tests or when you need to drain a reader without caring about the data:

```go
// Drain an HTTP response body to allow connection reuse
io.Copy(io.Discard, resp.Body)
resp.Body.Close()
```

---

## The Difference, Concretely

Think of a `Reader` as a tap and a `Writer` as a drain.

A tap (`Reader`) — you hold a bucket (`[]byte`) under it and pull water out. You control when to pull and how big a bucket to use. The tap doesn't care what you do with the water.

A drain (`Writer`) — you pour water in. The drain doesn't know where the water came from. It just receives.

```go
// Reader: I pull from it
r := strings.NewReader("some data")
buf := make([]byte, 4)
r.Read(buf)  // buf is now "some"
r.Read(buf)  // buf is now " dat"
r.Read(buf)  // buf is now "a\x00\x00\x00", n=1, err=io.EOF

// Writer: I push into it
var w bytes.Buffer
w.Write([]byte("some"))   // w contains "some"
w.Write([]byte(" data"))  // w contains "some data"
```

`io.Copy` bridges the two — it drains a `Reader` into a `Writer` using a 32KB internal buffer, so you never load everything into memory:

```go
src, _ := os.Open("big-audio-file.mp3")
dst, _ := os.Create("copy.mp3")
defer src.Close()
defer dst.Close()

io.Copy(dst, src)  // streams src → dst without loading it all at once
```

---

## Wrapping: Layering Behavior Without Subclassing

In Java you'd chain streams via inheritance or constructor wrapping (`new GZIPInputStream(new BufferedInputStream(new FileInputStream(...)))`). In Go it's the same idea but purely structural — any type that holds a `Reader` and implements `Read` itself is a wrapping reader:

```go
// gzip.NewReader wraps any io.Reader and decompresses on the fly
f, _ := os.Open("data.gz")
gzr, _ := gzip.NewReader(f)
defer gzr.Close()
data, _ := io.ReadAll(gzr)  // reads decompressed bytes
```

The `gzip.Reader` doesn't know it's wrapping a file. It just calls `.Read()` on whatever it was given. You can swap it for a network connection, a `bytes.Reader`, or another wrapper — nothing changes:

```go
// Same gzip reader, now wrapping a Kafka message body
msgBody := bytes.NewReader(kafkaMsg.Value)
gzr, _ := gzip.NewReader(msgBody)
defer gzr.Close()
data, _ := io.ReadAll(gzr)
```

This is Go's answer to the Decorator pattern. No inheritance needed — just interface satisfaction.

---

## `io.Pipe`: Connecting a Writer to a Reader

Sometimes you have a goroutine that *produces* data via a `Writer`, and another that *consumes* it via a `Reader`. `io.Pipe` connects them directly — what's written to the `PipeWriter` comes out the `PipeReader`, with no intermediate buffer.

```go
pr, pw := io.Pipe()

// producer goroutine: writes gzip-compressed protobuf into pw
go func() {
    gz := gzip.NewWriter(pw)
    data, err := proto.Marshal(msg)
    if err != nil {
        pw.CloseWithError(err)
        return
    }
    gz.Write(data)
    pw.CloseWithError(gz.Close())  // flush gzip, then signal EOF
}()

// consumer: HTTP client reads from pr as the goroutine writes
req, _ := http.NewRequestWithContext(ctx, "POST", url, pr)
req.Header.Set("Content-Encoding", "gzip")
resp, err := http.DefaultClient.Do(req)
if err != nil {
    return err
}
resp.Body.Close()
```

The pipe is synchronous — `pw.Write` blocks until `pr.Read` drains the data. No goroutine racing ahead and building up a huge in-memory buffer. This is how you stream a Kafka message body directly into an outgoing HTTP request without loading it all at once.

**The gotcha:** if the consumer exits early (e.g. the HTTP request fails), `pr.Close()` causes subsequent `pw.Write` calls to return `io.ErrClosedPipe`. If the producer goroutine doesn't check that error, it loops forever. Always propagate errors on both ends.

---

## `Close` and Why It Matters

Many I/O types also implement `io.Closer`:

```go
type Closer interface {
    Close() error
}
```

Combined interfaces like `io.ReadCloser` (what `http.Response.Body` is) and `io.WriteCloser` (what `os.File` is) signal that closing isn't optional — it does real work.

For readers, `Close` may verify integrity. `gzip.Reader.Close` checks the gzip checksum. If you skip it, corrupted data passes silently:

```go
// BUG: no checksum validation
func decode(resp *http.Response) ([]byte, error) {
    defer resp.Body.Close()
    gzr, _ := gzip.NewReader(resp.Body)
    // forgot: defer gzr.Close()
    return io.ReadAll(gzr)
}

// Correct
func decode(resp *http.Response) ([]byte, error) {
    defer resp.Body.Close()
    gzr, _ := gzip.NewReader(resp.Body)
    defer gzr.Close()  // verifies checksum on the way out
    return io.ReadAll(gzr)
}
```

For writers, `Close` typically flushes buffered data. `gzip.Writer` holds compressed data internally until `Close` (or `Flush`) is called. Forgetting it means the last chunk of data is never written — another silent bug.

The rule: **if it has a `Close`, call it.** Even when the type doesn't own the underlying stream, it likely has its own cleanup.

---

## Summary

- `Reader` = pull bytes out (you provide the buffer). `Writer` = push bytes in (you provide the data).
- `bytes.NewReader` and `strings.NewReader` wrap in-memory data as `Reader`s. `bytes.Buffer` is both.
- `io.Copy(dst, src)` streams a `Reader` into a `Writer` without loading everything into memory.
- Wrapping: any type that holds a `Reader`/`Writer` and delegates to it is Go's version of the decorator pattern — no inheritance needed.
- `io.Pipe` synchronously connects a writing goroutine to a reading one; always handle errors on both ends or you'll leak goroutines.
- `Close` isn't optional — on readers it validates integrity (gzip checksum), on writers it flushes buffered data.
- `Read` is not guaranteed to fill your buffer — use `io.ReadFull` when you need exact byte counts, especially over network connections.

**Next up:** Day 15 — `bufio.Scanner` and `bufio.Writer`: how buffering is bolted onto any `Reader`/`Writer`, the `SplitFunc` token model, and why flushing mistakes in gRPC interceptors cause silent data loss.
