# HTTP server

sandhi ships a minimal HTTP/1.1 server: bind + accept + parse the request + call
your handler + close the connection. Single-threaded, one request per connection
(no keep-alive on the server side yet).

## Naming

Canonical symbols are `sandhi_server_*` as of 0.9.2. The earlier `http_*` names
from the lift-and-shift (M1, `lib/http_server.cyr`) still exist as thin
deprecation wrappers and **retire at 1.0.0** (the v5.7.0 fold). New code uses
`sandhi_server_*` exclusively; existing consumers do a search-and-replace before
1.0.0.

## Minimal accept loop

```
fn my_handler(ctx, cfd, req_buf, req_len) {
    sandhi_server_send_response(cfd, 200, "OK",
        "text/plain", "hello\n", 6, 0);
    return 0;
}

fn main() {
    alloc_init();
    sandhi_server_run(INADDR_LOOPBACK(), 8080, &my_handler, 0);
    # never returns on success — loops accepting forever
    return 0;
}
```

- `addr` — network-byte-order IPv4. `INADDR_ANY()` for `0.0.0.0`,
  `INADDR_LOOPBACK()` for `127.0.0.1`. (Both are stdlib net.cyr verbs.)
- `port` — listen port.
- `handler_fp` — function pointer; signature `fn h(ctx, cfd, req_buf, req_len) → 0`.
- `ctx` — opaque pointer passed through to your handler each call.

Return value: `1` if the server cannot start (or its accept fails fatally);
otherwise loops forever. With a stop flag set, `0` means it stopped.

To learn *why* it returned `1`, start it through `sandhi_server_run_opts` (or any
other entry point) with an options struct of its own, and read the record the loop
leaves there (since 1.10.10):

```
var opts = sandhi_server_options_new();
if (sandhi_server_run_opts(INADDR_LOOPBACK(), 8080, &my_handler, 0, opts) == 1) {
    var err[8];
    var step = sandhi_server_last_failure(opts, 0, &err);
    # step: SANDHI_SERVER_FAIL_CONFIG (a TLS loop with no certificate or key, or
    #       with ones it cannot use) / _ALLOC / _SOCKET / _BIND / _LISTEN / _ACCEPT
    #       / _THREAD (a pooled loop could start no worker thread)
    # load64(&err): the errno, e.g. EADDRINUSE (98 on Linux) when the port is held
}
```

The record lives in the options struct, so give each server its own.
`sandhi_server_run` passes no options and records nothing.

`sandhi_server_run_async` makes a new runtime, which needs one descriptor, each time its last
connection has ended. A server that is serving does not end when the process has none left for it:
it asks again, after 1 ms at first and at most every 250 ms, for as long as it takes, and goes on
serving when it gets one; the stop flag is read between two tries (since 1.14.13). From a server
that was serving, `_ALLOC` means that its arena was out of room. The start is not repeated: without
a descriptor for its first runtime `sandhi_server_run_async` returns `1` with `_ALLOC` and errno 0.
An *accept* that keeps failing for want of a descriptor still ends a server after about 48 s
(`_ACCEPT`), as before.

## Handler signature

```
fn handler(ctx, cfd, req_buf, req_len) {
    # ctx:     caller-supplied opaque pointer (your state)
    # cfd:     accepted client fd — write responses here
    # req_buf: buffer containing the full request (headers + body)
    # req_len: number of valid bytes in req_buf
    return 0;
}
```

The server closes `cfd` after your handler returns. Don't close it yourself.

## Parsing the request

```
var method = sandhi_server_get_method(req_buf, req_len);   # "GET" / "POST" / etc.
var path   = sandhi_server_get_path(req_buf, req_len);     # "/foo?x=1"
var host   = sandhi_server_find_header(req_buf, req_len, "Host");
var clen   = sandhi_server_content_length(req_buf, req_len);
```

`sandhi_server_find_header` is case-insensitive and returns the field value as a
cstr, without the spaces and tabs around it (RFC 9110 §5.5; or 0 if absent). It copies the value onto the global
heap, which nothing frees, so a long-running server's handler passes its request
arena to `sandhi_server_find_header_a(a, req_buf, req_len, name)` instead.
`sandhi_server_content_length` reads the value in place and allocates nothing.

### Reading the request body

```
var body_off = sandhi_server_body_offset(req_buf, req_len);  # or -1 if no \r\n\r\n
if (body_off >= 0) {
    var clen = sandhi_server_content_length(req_buf, req_len);
    # Body bytes live at req_buf + body_off, clen bytes long.
}
```

`sandhi_server_recv_request` (used internally) reads until `Content-Length` is
satisfied or the peer closes, so by the time your handler runs, the body is
already buffered in `req_buf`. Since 1.14.1 it returns a `Content-Length` request at
exactly its length (bytes past the body, a pipelined request, are not part of it),
answers `Expect: 100-continue` with `HTTP/1.1 100 Continue` before the body arrives
(or with 413 at once when the declared length is over `max_request`), and needs a
buffer of `max + 1` bytes. If you call it yourself, size the buffer that way.

## URL helpers

```
var path_only = sandhi_server_path_only(path);         # "/foo?x=1" → "/foo"
var decoded   = sandhi_server_url_decode("hi%20there"); # "hi there"
var x         = sandhi_server_get_param(path, "x");    # query ?x=... value, decoded
var seg0      = sandhi_server_path_segment(path, 0);   # "/a/b/c" → "a"
```

`sandhi_server_get_param` does percent-decode for you; don't call `url_decode` on
its result. Since 1.14.1 both keep a `%` that is not followed by two hex digits, and
`%00`, as written: neither ever produces a NUL.

## Responses

Every response verb returns `0` once all of its bytes are written, and a negative
value otherwise: `-errno` from the write (`-EPIPE` when the client has gone), or
`-1` if building the response ran out of memory (since 1.14.1 nothing is written then:
a head that cannot be built whole is not sent without its extra headers or its blank
line), and the `_c` verbs return `-errno` on plaintext or a `TLS_ERR_*` on TLS. A write that ran out
of time is `-EAGAIN`, or `TLS_ERR_TIMEOUT`: see [Clients that read slowly](#clients-that-read-slowly). Writes
go through `sock_send_all`, or its like under `answer_ms`,
so a short write is completed rather than leaving a response shorter than its own
`Content-Length`. For a one-shot response there is usually nothing left to do on
failure but return; for a stream, see [Chunked / streaming](#chunked--streaming).
(Since 1.10.6; the chunked verbs since 1.10.5. Before that they always returned 0.)

### Simple status-only

```
sandhi_server_send_status(cfd, 404, "Not Found");
sandhi_server_send_status(cfd, 500, "Internal Server Error");
```

Minimal response with `Content-Length: 0` and `Connection: close`. Use for 4xx /
5xx that don't carry a body. A 1xx, 204 or 304 goes out without `Content-Length`
(RFC 9110 §8.6; since 1.14.1, as does `sandhi_server_send_204`).

### Full response with body

```
sandhi_server_send_response(cfd,
    200, "OK",
    "application/json",
    body, body_len,
    0);  # extra_headers: 0 or a cstr of CRLF-terminated "Name: Value\r\n" lines
```

`extra_headers` is a pre-baked cstr if you have custom headers:

```
var extra = "X-My-Header: foo\r\nCache-Control: no-store\r\n";
sandhi_server_send_response(cfd, 200, "OK", "application/json", b, bl, extra);
```

A 1xx, 204 or 304 goes out without `Content-Length` and without the body, whatever
`body_len` says (RFC 9110 §8.6; since 1.14.1, for `sandhi_server_send_response` and
`sandhi_server_send_response_c`). `Content-Type` is still sent when you pass one: on a
304 it can describe the representation a cache is updating.

### The head alone (HEAD)

```
sandhi_server_send_head(cfd, 200, "OK", "application/json", body_len, 0);
```

The answer to a HEAD request: the head `sandhi_server_send_response` sends for GET, and no body (since
1.14.14). `body_len` is the length GET's body has. Pass a negative one when you do not know it, for a GET
that streams, say: the head then carries no `Content-Length`, which RFC 9110 §8.6 allows. On a conn it is
`sandhi_server_send_head_c`; both have an `_a` form that takes the allocator first.

### 204 No Content

```
sandhi_server_send_204(cfd, 0);        # minimal 204
sandhi_server_send_204(cfd, my_extra); # 204 with extra headers
```

### Chunked / streaming

For SSE, large bodies, or any long-running response:

```
if (sandhi_server_send_chunked_start(cfd, 200, "text/event-stream", 0) < 0) { return 0; }
if (sandhi_server_send_chunk(cfd, "data: hello\n\n", 13) < 0) { return 0; }
if (sandhi_server_send_chunk(cfd, "data: world\n\n", 13) < 0) { return 0; }
sandhi_server_send_chunked_end(cfd);
```

Each `send_chunk` emits `<hex-len>\r\n<data>\r\n` on the wire.
`send_chunked_end` emits the terminal `0\r\n\r\n`, and only it ends the body: since
1.14.1 a `send_chunk` with a length of 0 (an empty piece, say an upstream read that
returned nothing) sends nothing and returns `0`, as does a negative length. Through
1.14.0 a length of 0 wrote `0\r\n\r\n`, so the client ended the body there and every
later chunk fell outside the response; a negative length broke the framing. A stream
you ended with `send_chunk(cfd, p, 0)` is no longer ended: call `send_chunked_end`.

The status line carries the code's registered reason phrase (`404 Not Found`; a code
with none gets an empty phrase, which RFC 9112 allows). Through 1.14.0 every status
read `OK`. A 1xx, 204 or 304 gets no `Transfer-Encoding`, because its head is the whole
response: send no chunks and no terminal chunk after it (since 1.14.1).

All three return `0` once every byte is written, and a negative value otherwise
(see [Responses](#responses)). Check the result and stop streaming on a negative one. A
loop that feeds a stream from a subscription or a long job is otherwise held open,
with its connection, until its own source ends. Writes go through `sock_send_all`, or its like
under `answer_ms`, so a short write is completed rather than breaking the chunk framing (since 1.10.5;
before that all three always returned 0).

Every serve loop ignores SIGPIPE (Linux and macOS; Windows and agnos have no
SIGPIPE), so a write to a client that has gone returns `-EPIPE` instead of
terminating the server. macOS has been covered since 1.10.6.

## Routing

```
var router = sandhi_router_new(app_ctx);
sandhi_router_add(router, "GET", "/notes/:id", &get_note);  # fn(app_ctx, cfd, buf, blen, params)
sandhi_server_run_opts(addr, port, &sandhi_server_router_handler, router, opts);
```

A route handler reads its `:name` segments with `sandhi_route_param_int(params, 0)` or
`sandhi_route_param_a(a, params, 0)`. A path no route matches is answered `404`. One that
routes match, but none for the request's method, is answered `405` with those routes'
methods in `Allow`, each once (since 1.14.14; it had no `Allow`, which RFC 9110 §15.5.6
requires). The TLS loops take `&sandhi_server_router_handler_c`
(route handlers then write with the `_c` senders), and `&sandhi_server_router_handler_cp`
runs those same handlers on the plaintext loops.

HEAD is a method like any other: a path with a GET route alone answers it `405`. To answer it, add a
HEAD route whose handler sends the head alone:

```
sandhi_router_add(router, "GET", "/notes", &get_notes);
sandhi_router_add(router, "HEAD", "/notes", &head_notes);   # calls sandhi_server_send_head
```

Since 1.14.1 a request target in absolute-form (`GET http://host/x HTTP/1.1`, which RFC
9112 §3.2.2 has every server accept) is routed by its path and query, as `/x` is;
`http://host` and `http://host?q=1` route as `/` and `/?q=1`. Through 1.14.0 it matched
no route and was answered `404`. One whose authority carries userinfo
(`http://user@host/x`, RFC 9110 §4.2.4) or is not a host with an optional port (an
empty host, RFC 9110 §4.2.1, or `http://a:b/x`) is answered `400`.
`sandhi_server_get_path` still returns the target as written. Routing it is safe behind
a front end: a conforming proxy forwards a request to an origin in origin-form (RFC 9112
§3.2.1), so absolute-form reaches the router only from a client talking to it directly,
or through a front end that passes targets on unchanged, whose path rules must then read
the target's path, as the router does.

## Status constants

The server exports the common codes: `HTTP_OK`, `HTTP_NO_CONTENT`,
`HTTP_MOVED_PERMANENTLY`, `HTTP_FOUND`, `HTTP_NOT_MODIFIED`,
`HTTP_BAD_REQUEST`, `HTTP_UNAUTHORIZED`, `HTTP_FORBIDDEN`, `HTTP_NOT_FOUND`,
`HTTP_METHOD_NOT_ALLOWED`, `HTTP_REQUEST_TIMEOUT`, `HTTP_PAYLOAD_TOO_LARGE`,
`HTTP_INTERNAL`, `HTTP_NOT_IMPLEMENTED`, `HTTP_SERVICE_UNAVAILABLE`.

## Slowloris guard

Two bounds on a client that sends its request slowly, both on by default. Neither limits one that
reads its answer slowly: for that see [Clients that read slowly](#clients-that-read-slowly).

- **With no byte moving — `idle_ms`** (default 30 s, Go's `net/http.Server.IdleTimeout`):
  `SO_RCVTIMEO` on each accepted connection, and since 1.14.0 `SO_SNDTIMEO` too. A peer that
  stops sending is dropped, and so is one that stops reading its answer.
- **Whole request — `request_ms`** (default 60 s, since 1.10.7): from accept to a
  complete request, the TLS handshake included. A peer that keeps sending one byte
  just inside every read timeout never trips `idle_ms`, and through 1.10.6 it held
  a serve loop or a pooled worker indefinitely. Past the budget a plaintext request
  is answered `408 Request Timeout` and closed; a TLS connection is closed without
  an answer. If the budget ran out while the server was waiting for more of the
  request after the handshake, the session is still sound and the close sends a TLS
  `close_notify`; if it ran out before the handshake was done or inside a TLS read
  (in the middle of a record, say), the session has failed and nothing more is sent.
  `0` disables it.

```
var opts = sandhi_server_options_new();
sandhi_server_options_idle_ms(opts, 10000);     # 10 s with no byte moving
sandhi_server_options_request_ms(opts, 30000);  # 30 s for the whole request
sandhi_server_run_opts(addr, port, handler_fp, ctx, opts);
```

A legitimate client has to deliver its whole request inside `request_ms`, so a
server that raises `max_request` for large uploads over slow links should raise
`request_ms` with it. On agnos, which has no poll, only the TLS half of the budget
applies.

Since 1.14.1:

- **Over TLS, with a request budget set, `idle_ms` bounds a silent peer, as over plaintext:**
  the server waits at most `idle_ms` for the handshake's first byte, and before each read of
  the request for its next bytes. Before, a silent HTTPS peer held a pooled worker for all
  of `request_ms`. A peer that keeps sending, however slowly, is bounded by `request_ms`
  alone. Since 1.14.11 one that stops in the middle of a TLS record or of the handshake is
  dropped after `idle_ms` too (through 1.14.10 it held the worker for `request_ms`), and so
  is a silent one on agnos, which has no poll.
- **A refusal's drain is bounded.** After a 413, 400 or 501 the server reads and discards
  what the client is still sending, so the client can read the answer. That drain now
  ends after 1 s in total (and 1 MiB); a peer dribbling a byte every 90 ms held it for
  hours. HTTPS refusals are drained too.
- **`run_async` starts each connection's budget at accept,** and since 1.14.11 a slow
  client holds its own connection only: up to `max_conns` connections are read, and
  drained when refused, side by side, each under its own `idle_ms` and `request_ms`.
  Through 1.14.10 one client that sent half a request held the server for up to
  `request_ms`. When the process is out of descriptors the loop goes on with the connections
  it has and tries the accept again, up to 250 ms later. A handler, and the write of its
  response, still run to completion on the one thread, and every other connection waits for
  them. (On agnos, where a task cannot wait on a socket, connections are served one at a time.)
- **What a stop waits for.** `run_async` returns once the connections it has accepted are done, `run_opts`
  and `run_tls` once the one they serve is; a pooled loop returns at once, and its workers finish
  theirs. The reading of each one's request ends after its own `idle_ms` and `request_ms` at most. Its
  handler is not bounded, and the write of its answer only as [Clients that read
  slowly](#clients-that-read-slowly) says: without `answer_ms` a client that keeps reading holds it
  for as long as it reads. (Through 1.14.13 this guide promised `idle_ms` and `request_ms` for the
  whole of it.)
- **Each server keeps its own settings.** One process may run several servers (an HTTP
  redirect port beside `run_tls`, say): `max_request`, `request_ms`, the request-arena
  size and the request buffers are each server's own. Through 1.14.0 they were process
  globals, so a server started later could make another read past its buffer.

## Clients that read slowly

`idle_ms` ends a write only when no byte moves for that long, and `request_ms` ends with the
request. A client that takes a few thousand bytes now and then passes both, and holds what serves
it until its answer is out. One such client holds `run`, `run_opts`, `run_tls` or `run_async`; as many
as there are workers hold a pool. It takes an answer larger than what the kernel buffers. Measured by
yeo-cy-test: with the segment size of an Ethernet path 64 KiB held a worker for 3 s, and 256 KiB for as
long as the test ran; with loopback's own segments it took 1.4 MB and 2 MB.

Two options are for a server that such clients can reach with no buffering proxy in front. Both are
off by default:

```
sandhi_server_options_answer_ms(opts, 20000);          # 20 s for each write of an answer
sandhi_server_options_max_conns_per_peer(opts, 8);     # 8 connections for one address
```

- **`answer_ms`** (since 1.14.14) is the longest one write of an answer may take. Then the send verb
  returns a negative value (`-EAGAIN` on plaintext, `TLS_ERR_TIMEOUT` on TLS). Every later write on that
  connection fails at once, with `-EAGAIN` again on plaintext and `TLS_ERR_PROTOCOL` on TLS: to know that it
  was the time, look at each result and not only at the last. Your handler returns, and the connection is
  closed. Choose it so that an honest client on the slowest link you serve can take your largest piece:
  at 100 KB/s a body of 2 MB needs 20 s.
  - It bounds a write, not the answer. An event stream that runs for hours is not cut as long as its
    client takes each piece in time, and a handler that sends many pieces is not bounded in total.
  - A verb makes up to three writes: a head and a body, or a chunk's length line, data and line end.
  - It holds for the send verbs and for `sandhi_server_conn_write`. A handler that calls `sock_send`
    itself is not covered, and over plaintext neither is one that sends from another thread than the
    one it was called on.
  - While such a write runs over plaintext its socket does not block, for any thread: a second thread
    that waits in `sock_recv` to see its client go gets `EAGAIN` before its timeout. That is no
    disconnect: wait with `fd_wait_ready`, or read again.
  - Over TLS each write sets the session's deadline and clears it after, so one that the handler set
    itself with `tls_set_deadline` is gone after its next write.
- **`max_conns_per_peer`** (since 1.14.0) is how many connections one IPv4 address may hold in the
  pooled loops and in `run_async`. One more is answered `503` over plaintext and closed over TLS. `answer_ms`
  ends each hold, but the client can connect again, so a pool that is open to anyone needs this one
  beside it. Clients behind one NAT or proxy share the number, and it does not help against many
  addresses.

## Built-in smuggling defenses

Before calling your handler, the accept loop refuses requests that carry any of:

- Both `Content-Length` AND `Transfer-Encoding: chunked` (CL.TE smuggling, RFC
  7230 §3.3.3).
- Duplicate `Host` / `Content-Length` / `Transfer-Encoding` headers (CL.CL /
  Host.Host / TE.TE smuggling, RFC 7230 §3.3.2 / §5.4).
- Since 1.14.1, a head RFC 9112 refuses: a malformed request line (blank lines before it
  included), a bare-LF line ending, an obs-fold line, whitespace before a header's colon,
  a CR or NUL in a header value, HTTP/1.1 without `Host`, `Transfer-Encoding` on
  HTTP/1.0, and a `Content-Length` that is not one run of digits (a sign, an empty value,
  or a list such as `5, 5`).
- Since 1.14.1, a `Host` value that is not `host[:port]` (RFC 9110 §7.2, RFC 9112 §3.2):
  a space, `/` or `@` inside it (`a b/c@d`, `user@evil.example`), a control or non-ASCII
  byte (an internationalized name goes as its `xn--` form), a port that is not digits
  (`a:b`), an unclosed or malformed `[...]` literal. Accepted: an empty value, a name or
  IPv4 address (letters, digits, `-._~!$&'()*+,;=`, `%HH`, a trailing dot), an IPv6
  literal in brackets (`[::1]`, with a `%25` zone, or an IPvFuture such as `[v1.x]`), each
  optionally followed by `:` and digits (an empty port included).
- Since 1.14.1, a `Transfer-Encoding` whose final coding is not `chunked`, applied once
  (`chunked, gzip`, `gzip`, `chunked, chunked`): the body cannot be framed (RFC 9112
  §6.3). Through 1.14.0 it was answered `501`.

On any of these, the server replies `400 Bad Request` directly and your handler
never runs. No consumer code needed. A request body framed by `chunked` but in a
coding the server cannot decode beneath it (`gzip, chunked`) is answered
`501 Not Implemented`; a `chunked` body alone is decoded for you (since 1.14.0).

## Options

`sandhi_server_options_new()` gives every field its default; the `_run_opts` /
`_run_async` / `_run_pooled` / `_run_tls` / `_run_pooled_tls` loops take the struct.

- `sandhi_server_options_idle_ms(opts, ms)` — how long a read, and since 1.14.0 a write, waits with
  no byte moving (default 30000).
- `sandhi_server_options_request_ms(opts, ms)` — whole-request budget from accept
  (default 60000; 0 disables). 1.10.7.
- `sandhi_server_options_answer_ms(opts, ms)` — the longest one write of an answer may take
  (default 0: no limit). 1.14.14. See [Clients that read slowly](#clients-that-read-slowly).
- `sandhi_server_options_max_conns_per_peer(opts, n)` — connections one address may hold in
  `_run_pooled`, `_run_pooled_tls` and `_run_async` (default 0: no limit). 1.14.0.
- `sandhi_server_options_max_request(opts, n)` — largest request buffered, headers
  plus body (default 64 KiB; larger is answered 413, and since 1.14.1 a request of
  exactly `n` bytes is served: it was answered 413 too). A memory knob: one buffer per
  pooled worker or in-flight async connection. Since 1.14.1 a loop takes its buffers
  and arenas only once it is listening and gives them back when it returns, so a start
  that fails to bind keeps nothing and a restart with the same options reuses them.
- `sandhi_server_options_max_conns(opts, n)` — worker threads for `_run_pooled` /
  `_run_pooled_tls`, connections served at once by `_run_async` (default 128; more wait
  in the listen backlog). The workers are
  real threads on Linux, macOS and Windows (macOS and Windows since 1.10.9). On
  agnos, whose stdlib channel cannot hand a connection to another thread, the
  pooled loops serve each connection on the accept thread instead.
  Before it accepts, a pooled server waits (up to 5 s) for each worker to report
  that it is ready. If some workers are not (the system refused the thread, or the
  worker could not allocate its buffers and exited), the server still starts and
  serves on the ready ones, and logs one sakshi WARN:
  `sandhi server: worker pool degraded, not every worker started started=1/3`.
  A worker that exits for lack of memory logs its own WARN as well. If no worker
  is ready, the call returns `1`: `SANDHI_SERVER_FAIL_THREAD` when no thread could
  be created (since 1.11.0), `SANDHI_SERVER_FAIL_ALLOC` when threads started but
  none could allocate its buffers (since 1.11.1). The WARN goes wherever your
  program points sakshi (stderr by default, at the default INFO level).
- `sandhi_server_options_backlog(opts, n)` — listen backlog and pooled handoff depth
  (default 128). `_run_opts` and `_run_async` honour it since 1.14.1 (they listened
  with 16).
- `sandhi_server_options_req_arena(opts, n)` — a per-request arena of `n` bytes for
  each pooled worker, plaintext and (since 1.10.7) TLS, rewound before every
  request. The router handlers use it automatically; your own handler reaches it
  through `sandhi_server_request_arena()` and the `_a` helpers. Default 0 (off).
- `sandhi_server_options_tls(opts, cert, cert_len, key, key_len)` — server
  credentials for the `_tls` loops.
  - **The certificate is one certificate in DER**, `cert_len` bytes with nothing after it. A
    PEM file is not taken: make it DER first (`openssl x509 -in cert.pem -outform DER -out
    cert.der`). Neither is a chain: only the server's own certificate is ever sent, so a client
    must already have any intermediate certificate it needs.
  - **The key is that certificate's private key**, Ed25519, ECDSA P-256 or ECDSA P-384, in PEM or
    DER. RSA is not supported. On the deprecated libssl backend it must be DER.
  - **A server that cannot use them does not start** (since 1.14.14): the call returns `1` with
    `SANDHI_SERVER_FAIL_CONFIG`, before the port is opened. Through 1.14.13 it listened, dropped
    every client and said nothing. `sandhi_server_run_pooled_tls` never starts on libssl, which
    works on the process's main thread only. Not looked at: the certificate's dates and names.
  - PEM or DER keys both serve at 0 B per request: since cyrius 6.6.16 the stdlib decodes a PEM
    key once per process (on cyrius ≤ 6.6.15 it decoded it on every accept and kept ~120 B of it
    on the global heap each time).
- `sandhi_server_options_stop_flag(opts, &flag)` — a word the loops re-read; non-zero
  stops the server.

