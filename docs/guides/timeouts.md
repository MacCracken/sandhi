# Timeouts

sandhi's HTTP client has four independent timeout knobs. Attach them to a request via
`sandhi_http_options_new()` and the `_opts`-suffixed verbs.

## The four knobs

| Knob         | Bounds                                              | Default (`0`) |
| ------------ | --------------------------------------------------- | ------------- |
| `connect_ms` | `connect()` syscall (non-blocking + poll)           | blocking      |
| `read_ms`    | each `recv()` via `SO_RCVTIMEO`                     | blocking      |
| `write_ms`   | each `send()` via `SO_SNDTIMEO`                     | blocking      |
| `total_ms`   | monotonic deadline across the whole request/response | no deadline  |

All four are in milliseconds. `0` means "no limit" for that knob, and so does a
negative value (since 1.14.1: through 1.14.0 a negative `read_ms`, `write_ms` or
`connect_ms` with no `total_ms` failed every fresh request as `SANDHI_ERR_TIMEOUT`).

`connect_ms` engages a non-blocking-connect + `poll()` path when >0. When `0`, the
kernel's default `SYN` retry can take up to ~75 s on a dropped-SYN blackhole — set
`connect_ms` for any network you don't control.

`read_ms` / `write_ms` apply `SO_RCVTIMEO` / `SO_SNDTIMEO` to the socket. On fire
the underlying syscall returns `EAGAIN`; sandhi maps that to `SANDHI_ERR_TIMEOUT`.

`total_ms` is the outer ceiling. Every phase (connect, send, recv) checks the
deadline before its next syscall. Per-phase knobs clamp against it: the effective
`connect_ms` is `min(connect_ms, deadline - now)`; if the deadline has already
passed when a phase is about to start, the request returns `SANDHI_ERR_TIMEOUT`
without issuing the syscall. It bounds the DNS lookup too (not on Windows, whose
system resolver takes no timeout), and since 1.14.1 the TLS handshake as a whole and
each TLS read and write as a whole: a server that sends its handshake or a record a byte
at a time can no longer hold a request past its deadline.

## Usage

```
var opts = sandhi_http_options_new();
sandhi_http_options_connect_ms(opts, 2000);   # 2 s to establish TCP
sandhi_http_options_read_ms(opts, 5000);      # 5 s per recv
sandhi_http_options_write_ms(opts, 5000);     # 5 s per send
sandhi_http_options_total_ms(opts, 10000);    # 10 s end-to-end

var resp = sandhi_http_get_opts(url, 0, opts);
```

Setter summary (all take the opts struct + an `ms` value):

- `sandhi_http_options_connect_ms(opts, ms)`
- `sandhi_http_options_read_ms(opts, ms)`
- `sandhi_http_options_write_ms(opts, ms)`
- `sandhi_http_options_total_ms(opts, ms)`

And the `_opts` verbs that honor them:

- `sandhi_http_get_opts(url, user_headers, opts)`
- `sandhi_http_post_opts(url, user_headers, body, body_len, opts)`

For other methods (PUT / PATCH / DELETE / HEAD) today you call the base verb; if
you need `_opts` variants, open an issue — the dispatch layer
(`_sandhi_http_dispatch`) already threads `opts` through and adding a public
wrapper is three lines.

## Checking for timeout

```
var resp = sandhi_http_get_opts(url, 0, opts);
if (sandhi_http_err_kind(resp) == SANDHI_ERR_TIMEOUT) {
    # connect, recv, send, or total_ms fired.
    # status == 0, body == 0, body_len == 0.
}
```

sandhi does not tell you *which* phase tripped — the contract surface is
"TIMEOUT fired" with no further discrimination. (If you need that, enable
tracing via `sandhi_trace_enable(1)`; spans mark each phase.)

## How the knobs interact

1. On entry, if `total_ms > 0` sandhi computes `deadline_ms = clock_now_ms() + total_ms`.
2. Before `connect()`: effective connect = `min(connect_ms, deadline - now)`. If
   `deadline - now <= 0`, return `TIMEOUT` without attempting the syscall.
3. After connect: `SO_RCVTIMEO`/`SO_SNDTIMEO` applied to the fd per `read_ms`/`write_ms`.
4. On each `recv()` in the response loop: check deadline first; if passed,
   return `TIMEOUT`. Otherwise the socket's `SO_RCVTIMEO` is armed with the time left
   (or `read_ms`, when sooner).

Over TLS the TLS layer reads and writes whole records, so the knobs act a little
differently. With `total_ms` set, each TLS read and write (and the handshake) is
bounded as a whole by what is left of the deadline, and `read_ms` / `write_ms` do not
apply separately: a peer that stays silent is cut off at `total_ms`, not `read_ms`.
Without `total_ms`, `read_ms` / `write_ms` bound each socket read and write inside the
TLS layer, as on plaintext: a slow peer that keeps sending never trips them. (A TLS
inactivity timeout under a deadline needs a stdlib primitive; it is listed in
`docs/development/issues/2026-12-07-stdlib-asks-from-the-1-14-1-audit.md`.)

Per-hop reset: when redirect following is enabled, each redirect hop gets a **fresh
`total_ms` budget** — the deadline is recomputed per hop. If you want a hard
end-to-end bound across hops, lower `max_hops` or measure externally.

Pool interaction: when a connection is taken from the pool, the connect phase is
skipped entirely (and its timeout doesn't apply). `read_ms` / `write_ms` still
apply normally — they're set on the fd. `total_ms` still bounds the outer loop.

## Typical settings

- **Internal service with reliable network**: `connect_ms=500, read_ms=2000, total_ms=5000`.
- **External API over the internet**: `connect_ms=3000, read_ms=10000, total_ms=30000`.
- **Long-polling / slow response**: set `total_ms` high (or `0`); keep
  `connect_ms` tight so a DNS/SYN black-hole still fails fast.
- **Never-stall server-sent events stream**: use `sandhi_http_stream_opts` with
  the same option shape — `total_ms` bounds the whole stream lifetime, not per-event.
  Since 1.14.1 it bounds a stream's (and a download's) DNS lookup, connect and TLS
  handshake too, and a download's `total_ms` bounds each hop as a whole, headers and
  body.
- **RPC verbs** (`sandhi_wd_*`, `sandhi_ap_*`, `sandhi_rpc_mcp_*`) take no options and
  are unbounded by default. Register options for an endpoint with
  `sandhi_rpc_set_default_options(base_url, opts)` (1.14.1; see `tls-policy.md`).

## Idle turns on a stream (1.10.5)

`read_ms` on a stream is the longest silence it accepts. Between two upstream
events the consumer otherwise gets no control at all. A relay that must write
something to its own client while the upstream is quiet (an SSE keep-alive past a
proxy's idle timeout) sets an idle turn:

```cyrius
fn on_idle(ctx, silent_ms) {
    # write ": keep-alive\n\n" to your own client; return 0 if it has gone
    return 1;
}

var opts = sandhi_http_options_new();
sandhi_http_options_read_ms(opts, 300000);       # give up after 5 min of silence
sandhi_http_options_idle_ms(opts, 15000);        # a turn every 15 s of silence
sandhi_http_options_idle_cb(opts, &on_idle);
var r = sandhi_http_stream_opts(url, "POST", hdrs, body, body_len, &on_event, ctx, opts);
```

- `on_idle(ctx, silent_ms)` gets the same `ctx` as the event callback and the time
  since the last byte arrived. Nonzero keeps waiting; `0` stops the stream
  (`SANDHI_OK`, `sandhi_stream_stopped(r) == 1`), as a `0` from the event callback does.
- Any received byte resets the silence. Once it reaches `read_ms` the stream ends
  with `SANDHI_ERR_TIMEOUT`; `total_ms` still bounds the whole stream.
- Either option at `0` (the default) leaves the stream loop exactly as before.
- Only the streaming verbs (`sandhi_http_stream_opts`, and so `sandhi_rpc_mcp_stream`)
  honour these. The turn applies to the body; the header block is read as before.
- The wait is a readiness poll, never a shorter socket timeout, so it is safe on TLS:
  no record is ever abandoned half-read. agnos has no poll, so the turn never comes
  there.
