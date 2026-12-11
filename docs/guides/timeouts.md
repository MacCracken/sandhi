# Timeouts

sandhi's HTTP client has four independent timeout knobs. Attach them to a request via
`sandhi_http_options_new()` and the `_opts`-suffixed verbs.

## The four knobs

| Knob         | Bounds                                                              | Default (`0`) |
| ------------ | ------------------------------------------------------------------- | ------------- |
| `connect_ms` | `connect()` syscall (non-blocking + poll)                           | blocking      |
| `read_ms`    | each `recv()` via `SO_RCVTIMEO` (over TLS: only without `total_ms`) | blocking      |
| `write_ms`   | each `send()` via `SO_SNDTIMEO` (over TLS: only without `total_ms`) | blocking      |
| `total_ms`   | monotonic deadline across the whole request/response                | no deadline   |

All four are in milliseconds. `0` means "no limit" for that knob, and so does a
negative value (since 1.14.1: through 1.14.0 a negative `read_ms`, `write_ms` or
`connect_ms` with no `total_ms` failed every fresh request as `SANDHI_ERR_TIMEOUT`).

`connect_ms` engages a non-blocking-connect + `poll()` path when >0. When `0`, the
kernel's default `SYN` retry can take up to ~75 s on a dropped-SYN blackhole — set
`connect_ms` for any network you don't control.

`read_ms` / `write_ms` apply `SO_RCVTIMEO` / `SO_SNDTIMEO` to the socket. On fire
the underlying syscall returns `EAGAIN`; sandhi maps that to `SANDHI_ERR_TIMEOUT`. Over
TLS the TLS layer reports it as a failed read or write; sandhi reads one whose socket
failed after lasting its whole timeout as `SANDHI_ERR_TIMEOUT` too, the TLS handshake
included, whose timeout is the sooner of `read_ms` and `write_ms`. (Since 1.14.1, on
the native TLS backend, the default: through 1.14.0, and still on the deprecated libssl
backend, a handshake the server never answered fails as `SANDHI_ERR_TLS`.)

`total_ms` is the outer ceiling. Every phase (connect, send, recv) checks the
deadline before its next syscall. Per-phase knobs clamp against it: the effective
`connect_ms` is `min(connect_ms, deadline - now)`; if the deadline has already
passed when a phase is about to start, the request returns `SANDHI_ERR_TIMEOUT`
without issuing the syscall. It bounds the DNS lookup too (not on Windows, whose
system resolver takes no timeout), and since 1.14.1 the TLS handshake as a whole and
each TLS read and write as a whole: a server that sends its handshake or a record a byte
at a time can no longer hold a request past its deadline. It is the only knob that
bounds the lookup (`connect_ms` starts after it). Without it, or when it is longer, the
lookup's own bound applies: 5 s per address family, the A lookup and then the AAAA one,
so a name whose nameserver never answers fails `SANDHI_ERR_DISCOVERY` after about 10 s
(Linux and macOS; on Windows the system resolver's own timing applies). The `_retry` verbs
retry `SANDHI_ERR_DISCOVERY`, and each attempt pays that bound again: about 30 s at the
default three attempts, plus the backoff between them. `total_ms` bounds each attempt, not
the sequence.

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
- `sandhi_http_put_opts(url, user_headers, body, body_len, opts)` (1.14.8)
- `sandhi_http_delete_opts(url, user_headers, opts)` (1.14.8)

Each has an `_a` form taking an allocator first. For PATCH and HEAD you call the
base verb, or `sandhi_http_request_auto(method, url, user_headers, body, body_len,
opts)`, which takes options for any method.

## Checking for timeout

```
var resp = sandhi_http_get_opts(url, 0, opts);
if (sandhi_http_err_kind(resp) == SANDHI_ERR_TIMEOUT) {
    # connect, recv, send (the TLS handshake's included), or total_ms fired.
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
TLS layer, the handshake's included, as on plaintext: a slow peer that keeps sending
never trips them. (A TLS inactivity timeout under a deadline needs a stdlib primitive;
it is listed in `docs/development/issues/2026-12-07-stdlib-asks-from-the-1-14-1-audit.md`.)

Signals: a read or write that a signal interrupts (`EINTR`: on Linux any signal, a stop
and continue of the process included, while the socket has a receive or send timeout;
otherwise a handler installed without `SA_RESTART`) is made again on plaintext, within
what is left of its timeout, and so is the DNS lookup's query or read of its reply,
within what is left of the lookup's time. The connect is not: the stdlib's non-blocking
connect (`net_connect_nb`) takes a wait that a signal handler interrupts (with
`SA_RESTART` or without) for a failed connect, and the request, stream or download ends
`SANDHI_ERR_CONNECT`, which the `_retry` verbs retry. A stop and continue does not
interrupt that wait. Over TLS the connection's own reads and writes are not made again
(an `https://` request's DNS lookup is, as above). Without `total_ms` the TLS layer
reports an interrupted read or write as a failed one, and the TLS session is over: a
signal during the handshake, a read or a write ends the request, stream or download
`SANDHI_ERR_CONNECT`, which the `_retry` verbs retry (`SANDHI_ERR_TIMEOUT` when the
interrupted handshake, read or write had already lasted its timeout, as above; through
1.14.0, and still on the deprecated libssl backend, an interrupted handshake ends
`SANDHI_ERR_TLS`, which they do not retry). Both the connect's and the TLS layer's are
stdlib limits, listed in the same issue. With `total_ms` set the TLS layer waits on the
socket itself before each read and write, the handshake's included, and a signal does
not interrupt them.

The low-level conn helpers (`sandhi_conn_send_all`, `sandhi_conn_recv_all`,
`sandhi_conn_recv_all_deadline`) take no options: the socket's `SO_SNDTIMEO` / `SO_RCVTIMEO`
(set by `sandhi_conn_open_timed`) bounds each send / recv, not the whole call. On a
plaintext conn a send or recv a signal interrupts is made again with the whole timeout (as
TEMP_FAILURE_RETRY does). On a TLS conn it is not: the helper returns -1 and the TLS
session is over, unless the read is under a deadline. A TLS handshake that
`sandhi_conn_open_timed` makes fails the same way: the open returns 0, and on the native
backend `sandhi_conn_last_open_err()` says `SANDHI_CONN_OPEN_CONNECT`, or
`SANDHI_CONN_OPEN_TIMEOUT` when the handshake had already lasted the sooner of its two
timeouts (through 1.14.0, and on libssl, `SANDHI_CONN_OPEN_TLS`). Pass a deadline to
`sandhi_conn_recv_all_deadline` for a whole-call bound on either transport: each read
waits for the socket itself, up to the deadline, so a silent peer ends the drain at the
deadline with `-EAGAIN`, whether or not the socket has `SO_RCVTIMEO`. (Since 1.14.1:
before, a plaintext read in progress ran to `SO_RCVTIMEO`, and with none until the peer
sent or closed.) Under a deadline `SO_RCVTIMEO` never ends a wait sooner, so pass the
sooner of the two as the deadline. Signals never stretch it, and a TLS read under it
survives one. agnos has no poll; there a plaintext read is still bounded by `SO_RCVTIMEO`
alone.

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
  `connect_ms` tight so a SYN black hole still fails fast. `connect_ms` does not reach
  the DNS lookup: a DNS black hole is bounded by the lookup's own 5 s per address family
  (about 10 s), or by `total_ms` when that is sooner (on Windows by the system resolver
  alone, as above).
- **Never-stall server-sent events stream**: use `sandhi_http_stream_opts` with
  the same option shape — `total_ms` bounds the whole stream lifetime, not per-event.
  Since 1.14.1 it bounds a stream's (and a download's) DNS lookup, connect and TLS
  handshake too, and a download's `total_ms` bounds each hop as a whole, headers and
  body.
- **RPC verbs** (`sandhi_wd_*`, `sandhi_ap_*`, `sandhi_rpc_mcp_*`) take no options and
  are unbounded by default: nothing sandhi adds ends a call to a driver that stops
  answering. Register options for an endpoint with
  `sandhi_rpc_set_default_options(base_url, opts)` (1.14.1; see `tls-policy.md`): every
  verb under it, `sandhi_wd_delete_session` included, then carries their timeouts,
  response cap and pool (shown per verb since 1.14.8).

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
  with `SANDHI_ERR_TIMEOUT`; `total_ms` still bounds the whole stream. This holds over
  TLS with `total_ms` set too, because the turn waits on the socket itself. Without idle
  turns, an HTTPS stream with `total_ms` set notices a silent server only at `total_ms`
  (see *How the knobs interact*), so an HTTPS stream that needs `read_ms` as its silence
  bound under a lifetime `total_ms` sets idle turns.
- Either option at `0` (the default) leaves the stream loop exactly as before.
- Only the streaming verbs (`sandhi_http_stream_opts`, and so `sandhi_rpc_mcp_stream`)
  honour these. The turn applies to the body; the header block is read as before.
- The wait is a readiness poll, never a shorter socket timeout, so it is safe on TLS:
  no record is ever abandoned half-read. agnos has no poll, so the turn never comes
  there.
