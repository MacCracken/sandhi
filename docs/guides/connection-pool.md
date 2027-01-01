# Connection pool

Without a pool, every `sandhi_http_get` / `_post` / etc. pays a full TCP handshake
(and TLS handshake if HTTPS) per request. For consumers hitting the same host
repeatedly — an RPC loop, a health-check poller, a streaming API client — a small
pool with a generous idle timeout amortizes those handshakes at trivial memory cost.

## When to use it

- A consumer making >1 request to the same host/port in quick succession.
- Any JSON-RPC or RPC-over-HTTP loop (WebDriver, Appium, MCP-over-HTTP).
- Long-running processes where each extra TCP+TLS round-trip adds user-visible latency.

When *not* to use it: truly one-shot fetches, or when you need the connection
definitely-dead between requests (testing, clean state).

## Create a pool

```
var pool = sandhi_http_pool_new(max_per_host, idle_timeout_ms);
```

- `max_per_host` — cap on idle conns **per route** (a "route" is
  `host:port:tls`). Default `8` if you pass `0`.
- `idle_timeout_ms` — how long an idle conn stays pool-eligible before it's
  considered stale and closed. Default `90000` (90 s — matches Go's default) if
  you pass `0`. Tune up for chatty internal services, down for external APIs
  that aggressively drop idle peers.

## Attach to a request

```
var opts = sandhi_http_options_new();
sandhi_http_options_pool(opts, pool);

var r1 = sandhi_http_get_opts("http://api.example.com/ping", 0, opts);
var r2 = sandhi_http_get_opts("http://api.example.com/ping", 0, opts);
# r2 reuses the conn r1 put back.
```

When the pool is attached, sandhi:

1. Emits `Connection: keep-alive` semantics: no `close` token, so its `Connection`
   header lists only `TE` (since 1.14.1; before, a pooled request sent none).
2. Tries to take an idle conn for this route before opening a new one.
3. Reads the response using framing-aware recv (`Content-Length` or chunked), so
   the conn can stay alive past the response boundary.
4. Puts the conn back on 2xx/3xx **and** no server `Connection: close` header;
   otherwise closes it.

## A pool and a cookie jar

A pool knows nothing of jars ([Cookies](cookies.md)): a connection goes to whoever asks for its host. Two
jars that share a pool share its connections, by which a server can tell that they are one person. So
a private window gets a pool of its own beside its jar. TLS sessions are kept apart by themselves: two jars
never take up one session.

## Streams

Since 1.14.12 a stream (`sandhi_http_stream_opts`, and `sandhi_rpc_mcp_stream` through its
endpoint's registered options) uses the pool in its options by the same rules, so streams
and buffered requests to one host share connections. Through 1.14.11 a stream opened a
connection of its own and closed it, whatever its options said.

```
var opts = sandhi_http_options_new();
sandhi_http_options_pool(opts, pool);

var r1 = sandhi_http_stream_opts(url, "POST", hdrs, body, body_len, &on_event, ctx, opts);
var r2 = sandhi_http_stream_opts(url, "POST", hdrs, body, body_len, &on_event, ctx, opts);
# r2 runs on r1's connection: no DNS lookup, no TCP and no TLS handshake.
```

- **The conn goes back once the body has ended as its framing says:** the last chunk and its
  trailers read, or `Content-Length` met. The trailers are dropped. If their end does not
  come within 250 ms the conn is closed, and the stream's result is what it was.
- **It is closed when the stream did not end that way:** the callback (or an idle turn)
  stopped it, it was cut, timed out or failed, or its body ran to the server's close. A
  callback that answers `0` at the last event it wants costs the next request a handshake;
  let it answer `1` and the stream ends by itself.
- Streams speak HTTP/1.1. A pooled h2 connection is not used by one, and is left as it is.
- A stream with a TLS policy on an `https://` URL passes the pool by, as a buffered request
  with one does. Downloads take no pool. Since 1.15.0 a policy that says no more than that
  TLS 1.2 is allowed (`sandhi_tls_policy_new_min_version`) keeps the pool: a connection with
  TLS 1.2 waits in it too, for the requests that allow it.

## When a reused connection fails

A server may close an idle connection just as a request goes out on it. When the conn fails
before any byte of an answer, sandhi closes it and sends the request once more on a new
one, if the method is idempotent (`GET`, `HEAD`, `OPTIONS`, `TRACE`, `PUT`, `DELETE`) or none of
it had been written. A `POST` the server may have read is never sent again: it comes back as
`SANDHI_ERR_CONNECT` or `SANDHI_ERR_TLS`. Since 1.14.12 one accessor says that this is what
happened, for a response and for a stream result alike:

```
if (sandhi_http_err_reused(r) == 1) {
    # The request failed on a connection the pool handed out, and nothing of an
    # answer had come. The endpoint may be fine: a new connection is a new try.
}
```

It is `0` for an answered request, for a failure on a new connection (the second try's
included), once an answer had begun, and for a request sandhi refused itself or had no memory
for, which a new connection would not help. A `SANDHI_ERR_TIMEOUT` with nothing received on a
reused connection is `1` too: read it with the error kind, since the server may still be at
work. It answers for an `_auto` request on a pooled h2 connection as well.

## Take / evict semantics

- **LIFO take** — freshest conn for the route comes out first. Keeps recent TCP /
  kernel-buffer state hot.
- **Stale skip** — a conn whose `last_used + idle_timeout_ms < now` is closed
  on take (peer likely dropped it) and the next candidate is tried.
- **Closed skip** — a conn whose socket has something to read while no request is
  outstanding is closed on take too, and the next candidate is tried: the server
  closed it, reset it, or wrote something unasked (such as a `408` when its own idle
  timeout ran out). Over HTTPS since 1.14.1: through 1.14.0 only a plaintext conn was
  judged, so a TLS conn the server had closed while it sat idle was handed out again
  (a `POST` on it failed `SANDHI_ERR_CONNECT`, and an unasked `408` was returned as
  the next request's answer). A TLS 1.3 session ticket or key update that arrives on
  an idle conn costs one new handshake the same way, which is rare: tickets come
  before the first response, and reading it drains them.
- **FIFO eviction when full** — when a put would exceed `max_per_host`, the
  *oldest* idle conn for that route is closed to make room. Bounded memory.

## Per-route isolation

The pool keys on `host:port:tls`. So HTTPS to `api.example.com:443` and
HTTP to `api.example.com:80` are separate routes, and a conn for one never
leaks into the other. TLS-to-TLS-same-host-different-port is also its own route.

## Pool shuts the conn when

- Response had `err_kind != SANDHI_OK` (parse, protocol, timeout, etc.).
- Status is outside `200..=399` (4xx / 5xx / anomalous), or is `101 Switching Protocols`.
- Server's `Connection` field lists `close` (also as one of several tokens, e.g.
  `keep-alive, close`).
- HTTP/1.0 response without `Connection: keep-alive`, or a close-delimited body.
- Server sent bytes past the end of the response (the conn is out of step), held by the
  TLS layer ones included (since 1.14.11).
- A stream ended before its body did (see [Streams](#streams)).

Idle conns past the idle timeout are closed wherever they sit in a route's list: a
take or put on the route closes its stale ones, and once per idle timeout a put closes
every route's, including routes no request comes back to (1.14.1). HTTP/2 conns too since
1.14.11: one no request has used for the idle timeout is closed by the next `_auto` request
on its route or, once per idle timeout, on any. Through 1.14.10 an h2 conn was kept until
its server closed it and a request met that, or until the pool was closed.

In all those cases, the conn is already closed by the time the response struct
hands back to the caller — you don't have to do anything.

## Memory cost

- **The pool:** a 64-byte struct, its lock and two maps, from the pool's allocator (the `a`
  of `sandhi_http_pool_new_a`, the global heap for `sandhi_http_pool_new`). That allocator
  must outlive the pool and must not be reset while the pool is in use. Since 1.14.11 the
  maps grow there too, and an h2 connection an `_auto` promotion builds (about 1 KB) is
  there: when a fixed arena is full, a new route's connection is closed after its response
  and not pooled.
- **Per route:** its key and a list of conns, about 150-300 bytes in freelist blocks,
  given back when the once-per-idle-timeout sweep finds the route empty (since 1.14.5;
  before, they were kept for the pool's life). A close keeps them until that sweep, so a
  pool reused after `sandhi_http_pool_close` does not make them again (since 1.14.1;
  through 1.14.0 each close dropped them and the route's next put made new ones). They are
  freelist blocks whatever the pool's allocator is, so resetting the pool's arena does not
  take them: `sandhi_http_pool_free` does (see [Ending a pool](#ending-a-pool)). An HTTP/2 route that an
  `_auto` promotion used also keeps a list of the connections the promotion built for it,
  about 150 bytes from the pool's allocator, made by its first promotion (since 1.14.1).
- **Per idle conn:** a 64-byte conn record (`SANDHI_CONN_STRUCT_SIZE`; a freelist block
  for plaintext), and for TLS the conn's own connection arena (about 192 KB at its high
  water), held until the conn is closed. There is no separate idle record: a conn's put
  time is in the conn.

## `alloc_push` scopes and `alloc_reset()`

A pool made before an `alloc_push` scope may be used inside it, and after the scope is
reset (since 1.14.11: before, what the pool grew inside the scope went with it, and the next
request read the program's memory). One made inside a scope goes with the scope. An
allocator of your own that grows by itself, such as `arena_allocator_growable`, takes its
next chunk from the scope open at that moment: give the pool one large enough, or
`fl_allocator()`.

`alloc_reset()` takes a pool on the global heap with everything else. In a program that has
started a thread it takes every open or idle TLS connection too, whatever the pool's
allocator: close the pool first.

In cyrius's poison mode (`CYRIUS_POISON`, `cyrius fuzz --poison`) the same holds from cyrius
6.8.5 on: with no thread started, a TLS connection outlives the reset. The next use of one that
a reset did take, a pool's next take included, ends the program with a signal on Linux and
macOS. Through cyrius 6.8.4 that mode took them without a thread as well, a TLS server's
included when a handler called it.

## Cleanup

```
sandhi_http_pool_close(pool);
```

Closes every idle conn (fd + TLS context) and, since 1.14.1, every h2 conn the pool
holds (any `_auto` request on a pooled HTTPS route whose peer picks h2; see
`http2-manual.md`). The pool struct stays allocated and reusable — you can continue to
use it after close; it just has no conns. Since 1.14.1 the close allocates nothing
(through 1.14.0 every call kept about 300 B of global heap, 600 B once an h2 conn had
been pooled) and keeps each route: on HTTP/2 the connection an `_auto` promotion built
stays retired in its route, and the route's next promotion reuses it in place, while a
connection you stored with `sandhi_http_pool_put_h2` is let go of (the pool keeps no
reference to your memory). A conn put back by another thread while a close runs may
stay pooled.

An HTTP/2 connection stored in two pools (with `sandhi_http_pool_put_h2`, say one that
`sandhi_http_pool_take_h2` handed out) is one connection: closing either pool closes
it. Each pool keys the route with its own key, from its own allocator, so resetting one
pool's arena once that pool is done with leaves the other intact. A connection an
`_auto` promotion built stays with the route that built it: another pool or route you
store it in uses it while it is live and lets it go at its close, and only its own
route's next promotion reuses it (since 1.14.1).

`sandhi_http_pool_close_h2_conns(pool)` closes only the h2 side and keeps the 1.1 conns.
Through 1.14.0 the generic close cleared the h2 map without closing its conns, so it had
to be called first; calling it first is still harmless.

## Ending a pool

```
sandhi_http_pool_free(pool);
```

Since 1.14.13. Closes the pool as `sandhi_http_pool_close` does and gives back everything it
holds: each route, the h2 connections its promotions built, the maps, the lock and the struct.
`pool` is no pool afterwards. Call it for a pool you are done with, a pool made for one job
above all. Through 1.14.12 there was no such call, and a pool closed and dropped with its arena
left three small freelist blocks for each HTTP/1.1 route, for the life of the process.

- An arena, or the global heap, keeps the pool's own blocks until its own reset, as it keeps
  everything; the routes are given back at once. With `fl_allocator()`, or an allocator of your
  own that frees, all of it is given back at once.
- Free the pool before you reset its arena, not after.
- **Threads:** the pool must be yours alone, as with any free. No request, stream, download or
  close may be running on it in another thread, and none may start on it afterwards. The pool's
  lock does not help here: it goes too. Join the threads that use the pool first.
- **Options that name it:** a request with options that still carry the pool reads freed memory.
  That goes for the options registered for an RPC endpoint
  (`sandhi_rpc_set_default_options`) too: register others, or none, first.
- **An h2 connection shared between pools:** one an `_auto` promotion built belongs to the
  pool that built it, wherever else you stored it. Close or free the *other* pool first: if the
  building pool goes first, the other one holds freed memory. An h2 connection you made yourself
  and stored with `sandhi_http_pool_put_h2` is closed and stays yours.

## Observability

- `sandhi_http_pool_idle_count(pool)` — current number of idle conns across all routes.
- `sandhi_http_pool_max_per_host(pool)` / `sandhi_http_pool_idle_timeout_ms(pool)` —
  configured values.

## Threading

Since 1.13.0 a pool may be **shared across threads**. Each pool owns a mutex
(`lib/sync.cyr`), held only while it updates its route map and idle lists: taking a
connection, returning one, checking for an idle one, and the HTTP/2 helpers
(`sandhi_http_pool_take_h2` / `_put_h2` / `_close_h2_conns`). An HTTP/1.1 connection
is handed to exactly one caller and belongs to that thread until it is put back.
Connections are closed (an evicted one, a stale one, or all of them in
`sandhi_http_pool_close`) after the lock is released, so a slow TLS close never holds up
another thread.

**HTTP/2 works differently.** The pool keeps one HTTP/2 connection per route and hands
the *same* connection to every caller (`sandhi_http_pool_take_h2` does not remove it).
Since 1.13.3 that connection may be used by several threads at once: each h2 connection
owns a mutex, and `sandhi_h2_request_a` (which the `_auto` dispatch uses) holds it for
one request's send and its response. Requests on one h2 connection therefore run one at
a time, not in parallel: threads that need parallel h2 requests to one route give each
thread its own pool. `sandhi_http_pool_close_h2_conns` waits for a request in flight on
each connection, and a thread still holding a closed connection gets
`SANDHI_ERR_PROTOCOL` rather than writing to a reused descriptor. Since 1.13.6 an h2
connection whose exchange fails (a timeout, a protocol error, a GOAWAY) is closed by that
exchange and passed over by the next take, so later requests open a fresh one. Since
1.14.1 the retired connection stays in the pool's map and the route's next promotion
reuses its memory, and an `_auto` request waits for a shared connection only within its
`total_ms`; see `http2-manual.md` for the rest of the h2 behaviour.

One pool per thread still works everywhere and avoids any contention, if that suits the
program better.

`sandhi_http_pool_free` is the one call that must have the pool to itself: see
[Ending a pool](#ending-a-pool).
