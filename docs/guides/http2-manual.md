# HTTP/2 — manual path

HTTP/2 auto-selection is **live** — most consumers get h2 automatically. The
manual path documented here is for fine-grained control.

## When to use the manual path

ALPN-driven h2 auto-selection is wired (since 0.9.6): on a pooled TLS route,
`sandhi_http_request_auto` opens advertising `h2,http/1.1`, and when the peer
negotiates h2 — `sandhi_conn_alpn_is_h2(conn)` returns the real negotiated
protocol off the conn struct — it runs the preface/SETTINGS exchange and caches
an h2 connection in the pool; otherwise it uses HTTP/1.1. So you normally don't
touch the manual path at all.

Reach for it when you've established an h2-speaking connection some other way (an
h2c upgrade, a test harness with pre-negotiated ALPN, a local h2 proxy) and want
to drive frames / HPACK directly. The h2 stack is fully exercised in
`tests/h2.tcyr` (frames, HPACK, preface/SETTINGS, request/response) and fires
end-to-end over live TLS via the auto path.

## Manual h2 path

If you have another way to establish an h2-speaking connection (an h2c
upgrade, a test harness with pre-negotiated ALPN, a local h2 proxy), you can
drive it end-to-end:

```
# 1. Open an underlying sandhi_conn (TCP or TLS-with-ALPN-h2).
var conn = sandhi_conn_open(addr, port, use_tls, sni_host);

# 2. Wrap it in an h2 conn (sets up HPACK tables, stream-id counter).
var h2c = sandhi_h2_conn_new(conn);

# 3. Exchange preface + SETTINGS (RFC 7540 §3.5 + §6.5).
sandhi_h2_conn_send_preface_and_settings(h2c);
sandhi_h2_conn_recv_peer_settings(h2c);

# 4. Send requests through the request verb.
var resp = sandhi_h2_request(h2c, "GET", "http://host/path", 0, 0, 0);
# resp has the same accessors as the 1.1 client:
# sandhi_http_status, _body, _body_len, _headers, _err_kind.
```

You can fire many requests over the same `h2c` — stream-ids are allocated
automatically (odd, monotonically increasing per RFC 7540 §5.1.1).

## Auto-selection — `sandhi_http_request_auto`

Added in 0.8.1. Takes the same args as `_sandhi_http_dispatch`:

```
var resp = sandhi_http_request_auto(method, url, headers, body, body_len, opts);
```

Behavior:

- If the attached pool has an h2 conn for this route → dispatch through
  `sandhi_h2_request`.
- Otherwise → fall back to `_sandhi_http_dispatch` (normal HTTP/1.1 with
  pool + redirect + timeout honoring).

With no h2 conn pooled for the route, a pooled HTTPS request first tries the ALPN
promotion described above, and caches the h2 conn when the peer picks h2. Redirects
are followed per hop on either protocol, and the `_retry` verbs send every attempt
through `sandhi_http_request_auto`.

An idle HTTP/1.1 connection of the route stops the promotion: the request uses it instead.
Since 1.14.12 a stream on the pool leaves one there, as the plain pooled verbs always have. A
program that streams and wants h2 for its `_auto` requests to the same host gives the
streams a pool of their own. An h2 connection already in the pool is still used first.

Convenience verbs: `sandhi_http_get_auto`, `_head_auto`, `_post_auto`, `_put_auto`,
`_patch_auto`, `_delete_auto` — all mirror the 1.1 signatures.

## Sharing one h2 connection between threads

`sandhi_h2_request` / `_request_a` lock the h2 connection for one request's send and
its response read (since 1.13.3), so threads may share one connection: their requests
run one after another. A caller that composes the lower-level verbs itself
(`sandhi_h2_request_send_a`, then `sandhi_h2_response_recv_a`) on a shared connection
must keep the pair together on one thread: the response reader drops frames for other
streams, so a second thread's send between them loses one of the two answers.

## How the h2 path behaves

Since 1.13.6:

- **Flow control.** Response data is returned to the peer with `WINDOW_UPDATE` (for the
  connection and the stream) once half the default window is outstanding, so a pooled
  conn no longer stalls after 64 KiB of responses. Request bodies go out as DATA frames
  of at most the peer's `MAX_FRAME_SIZE`, within its connection and stream windows; the
  sender waits for the peer's `WINDOW_UPDATE` when they are spent. While it waits, the
  response's frames are read as they come (since 1.14.1): a 1xx, a final response that
  starts streaming before the body ends, or a graceful `GOAWAY` that covers the stream
  lets the body go on. Once the answer is complete before the body is all sent, the
  sender stops and closes the stream with `RST_STREAM` (`NO_ERROR`). The lower-level
  `sandhi_h2_request_send_a` goes on past a graceful `GOAWAY` only. A response that keeps
  a stream open with frames carrying nothing (`PING`, `WINDOW_UPDATE`, repeated graceful
  `GOAWAY`s, DATA with only padding) fails `SANDHI_ERR_PROTOCOL` after 1,000 of them;
  `WINDOW_UPDATE`s that return window for the body you sent do not count.
- **Headers.** The request side never indexes (every field is a literal without
  indexing), so the conn's encoder table stays empty. A header block longer than the
  peer's `MAX_FRAME_SIZE` goes out as HEADERS + CONTINUATION; there is no fixed cap. A
  header list larger than the peer's `SETTINGS_MAX_HEADER_LIST_SIZE` is refused before
  anything is sent (`SANDHI_ERR_PROTOCOL`, with a message), and the conn carries on.
  Header names you set go out lowercased. Since 1.14.1 a header value goes out without
  its leading and trailing spaces and tabs, which RFC 9113 §8.2.1 forbids on h2 (over
  HTTP/1.1 the server strips them), so a value of only whitespace goes out empty, and a
  `TE: trailers` you set goes out as exactly `trailers`, whatever its case (a `TE` with
  any other value is left out). Through 1.14.0 such values went out as given, and
  nghttp2-based servers dropped the field (a `Cookie` or `Authorization` never arrived)
  or refused the request.
  Since 1.14.1 a request with a body, and every POST, PUT or PATCH, carries
  `content-length` with the length actually sent (a caller's is replaced); memory running
  out while the request is built is `SANDHI_ERR_INTERNAL` with nothing sent (a header
  whose name could not be lowercased used to be left out); and a response field whose
  value starts or ends with a space or tab is malformed (RFC 9113 §8.2.1): the request
  fails `SANDHI_ERR_PROTOCOL` and the conn is retired.
- **Timeouts.** The `_auto` path applies the request's own `read_ms`, `write_ms` and
  `total_ms` to its exchange; a timeout fails as `SANDHI_ERR_TIMEOUT`. Since 1.14.1
  `total_ms` covers the whole `_auto` request on h2: the promotion (DNS, TLS handshake,
  preface and SETTINGS), the wait for a shared conn, and every frame read and write, over
  TLS too. The manual verbs (`sandhi_h2_request_a`, `sandhi_h2_request_send_a`) run on
  the conn's own timeouts: a conn you built keeps whatever its socket has, and once an
  `_auto` request has used a conn, the manual verb first sets its socket back to the
  `read_ms` / `write_ms` of the request that promoted it, or to none for a conn you built
  (since 1.14.1; before, it ran with whatever timeouts the `_auto` request left). When one
  of these timeouts fires, the manual verb fails as `SANDHI_ERR_TIMEOUT`, over TLS too
  (since 1.14.1; through 1.14.0 an h2 timeout over TLS failed as `SANDHI_ERR_PROTOCOL`),
  and so does a timeout you set yourself on the socket of a TLS conn you built (since
  1.14.11, on the native TLS backend; it was `SANDHI_ERR_CONNECT`).
  `sandhi_h2_request_send_a` leaves the conn's own timeouts in force for the
  `sandhi_h2_response_recv_a` after it and for the frame-level verbs, until the conn's next
  `sandhi_h2_request_a` or `_auto` request.
- **Failure retires the conn.** An exchange that fails after its request reached the
  wire (a timeout, a protocol error, a failed write, a refused stream) marks the conn dead
  and closes it; the pool's next take passes it over. A peer's `RST_STREAM` ends only that
  stream, and the conn stays. Since 1.14.1 `_auto` sends a request again, on another conn
  or HTTP/1.1, when it never reached the wire, when the server says it did not process it
  (a GOAWAY below its stream, `REFUSED_STREAM`), when the conn's stream ids ran out, or
  when it is idempotent and its pooled conn was closed, or refused by the server's TLS
  layer, before any of its answer arrived. Since 1.14.11 `_auto` first reads what the
  server sent on a pooled conn while it sat idle: a `WINDOW_UPDATE`, `PING` or `SETTINGS`
  is applied, and a conn the server closed or sent GOAWAY on is passed over, whatever the
  method (through 1.14.10 a `POST` or `PATCH` with a body failed `SANDHI_ERR_CONNECT` on
  one). A read the TLS layer refuses (the
  server's alert) fails as `SANDHI_ERR_TLS` (since 1.14.1, on the native TLS backend, the
  default; it failed as `SANDHI_ERR_CONNECT`, as it still does on the deprecated libssl
  backend).
- **GOAWAY.** A graceful GOAWAY (`NO_ERROR`) whose last-stream-id covers the stream in
  flight lets it finish; the conn is retired after it (1.14.1). Any other GOAWAY fails the
  exchange.
- **Response size.** The header block grows as it arrives, up to 64 KiB; the body grows up
  to the request's `max_response_bytes` on the `_auto` path (256 KiB when unset) and to
  1 MiB on the manual verb. Past either it fails as `SANDHI_ERR_PROTOCOL` with a message
  (1.14.1; through 1.14.0 both were fixed, at 16 KB and 1 MiB).
- **Interim responses and trailers.** 1xx responses (such as 103 Early Hints) are
  discarded; trailers are merged after the same filtering as on HTTP/1.1, and cannot
  change the status (1.14.1).
- **Push is off.** The preface's SETTINGS carry `ENABLE_PUSH = 0`, and a `PUSH_PROMISE`
  fails the exchange.

## When to choose the h2 path

For 0.9.2 — almost never. The 1.1 path with a connection pool covers every
consumer workflow and works today. Keep the h2 path in mind for:

- Future multiplexed RPC (MCP, bote / t-ron) where many parallel requests over
  one conn matters.
- A local test harness where you want to exercise h2-specific behavior.

When the TLS blockers clear, `sandhi_http_request_auto` becomes the default and
the manual path recedes to "for when you want fine-grained control."
