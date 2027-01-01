# Getting started

Smallest possible HTTP GET with sandhi.

## Build / test

```bash
cyrius deps                                               # resolve stdlib deps
cyrius build programs/smoke.cyr build/sandhi-smoke       # link proof
cyrius test tests/sandhi.tcyr                             # unit tests — run each: sandhi / h2 / alloc / rpc .tcyr
cyrius lint src/*.cyr                                     # static checks
```

`programs/smoke.cyr` is the build/link proof, not a CLI. sandhi is a library — your
consumer program includes the sandhi module chain (see the `include` block at the
top of `programs/smoke.cyr` for the full list, or mirror `[lib].modules` from
`cyrius.cyml`) and calls into it from `fn main()`.

## Simplest GET

```
include "src/error.cyr"
# ... (full include chain — see programs/smoke.cyr)
include "src/main.cyr"

fn main() {
    alloc_init();

    var resp = sandhi_http_get("http://example.com/", 0);

    if (sandhi_http_err_kind(resp) != SANDHI_OK) {
        # Transport / parse / TLS failure. No status, no body.
        return 1;
    }

    var status = sandhi_http_status(resp);
    var body = sandhi_http_body(resp);
    var blen = sandhi_http_body_len(resp);

    # ... do something with status + body
    return 0;
}

var exit_code = main();
syscall(60, exit_code);
```

`sandhi_http_get(url, user_headers)` — pass `0` for `user_headers` when you have no
custom headers. sandhi auto-emits `Host`, `User-Agent`, `Accept-Encoding: identity`,
`TE: trailers` and `Connection: close, TE` for you (`Connection: TE` on a pooled
request; the TE option is there since 1.14.1, as RFC 9110 §10.1.4 asks of a sender of
`TE`).

## Inspecting the response

Every public verb returns a `sandhi_response*`. The accessors live in
`src/http/response.cyr`:

| Accessor                    | Returns                                         |
| --------------------------- | ----------------------------------------------- |
| `sandhi_http_status(r)`     | HTTP status integer (200 / 404 / 500 / ...)     |
| `sandhi_http_body(r)`       | NUL-terminated body cstr (alloc-owned)          |
| `sandhi_http_body_len(r)`   | Body length in bytes                            |
| `sandhi_http_headers(r)`    | `sandhi_headers*` block (never 0)               |
| `sandhi_http_url(r)`        | The address the answer came from, after redirects too (1.15.0; see [redirects-and-security.md](redirects-and-security.md#where-the-answer-came-from)) |
| `sandhi_http_err_kind(r)`   | `SandhiErrorKind` — `SANDHI_OK` on success      |
| `sandhi_http_err_message(r)`| Optional context cstr, or 0                     |
| `sandhi_http_err_reused(r)` | 1 when it failed on a reused connection before any answer (1.14.12; see [connection-pool.md](connection-pool.md#when-a-reused-connection-fails)) |

Always check `sandhi_http_err_kind` first — on a transport failure (`CONNECT`,
`TLS`, `TIMEOUT`, `PARSE`, `DISCOVERY`, `PROTOCOL`) `status` will be 0 and
`body` will be 0. The error kinds are defined in `src/error.cyr`:

```
SANDHI_OK             # 0
SANDHI_ERR_PARSE      # 1 — URL or response framing malformed
SANDHI_ERR_CONNECT    # 2 — socket / TCP failure, in the TLS handshake too
SANDHI_ERR_TLS        # 3 — TLS refusal: certificate, name, alert, protocol, policy
SANDHI_ERR_TIMEOUT    # 4 — per-op deadline or total_ms fired
SANDHI_ERR_REMOTE     # 5 — reserved for server-reported errors
SANDHI_ERR_PROTOCOL   # 6 — HTTP framing / smuggling refusal
SANDHI_ERR_AUTH       # 7 — reserved
SANDHI_ERR_DISCOVERY  # 8 — DNS / service-lookup miss
SANDHI_ERR_INTERNAL   # 99
```

A TLS handshake that fails because its connection did (the server closed or reset it) is
`CONNECT`, and one that times out is `TIMEOUT`, so the
`_retry` verbs retry both. `TLS` is the TLS layer refusing, which they do not retry: a
certificate, name or policy the client will not accept, or the server's alert. A TLS 1.3
server that requires a client certificate sends its alert after the client's handshake
has completed, so the client reads it in place of the response: that read is `TLS` too,
as is any read the TLS layer refuses, while a read whose connection fails is `CONNECT`.
(Since 1.14.1, on the native TLS backend, the default. Through 1.14.0, and still on the
deprecated libssl backend, a failed handshake is `TLS` unless `total_ms` ran out, and a
refused read is `CONNECT`.)

For `TLS`, `sandhi_http_tls_error(r)` says which it was (since 1.15.0): the certificate, its
name, the server's alert, the clock. See [tls-policy.md](tls-policy.md#why-a-connection-failed-and-the-version-it-spoke).

Call `sandhi_err_kind_name(kind)` to get a printable string ("OK", "CONNECT",
"TIMEOUT", etc.).

## Reading response headers

`sandhi_http_headers(r)` returns a header block you can query directly:

```
var h = sandhi_http_headers(resp);
var ctype = sandhi_headers_get(h, "Content-Type");  # 0 if absent
if (ctype != 0) {
    # ctype is a NUL-terminated cstr; use strlen / streq / etc.
}
```

`sandhi_headers_get` is case-insensitive. For multi-valued headers (Set-Cookie),
iterate with `sandhi_headers_count` + `sandhi_headers_name_at` + `sandhi_headers_value_at`.

## A large or a packed body

A response is held in memory, up to `max_response_bytes` (256 KiB unless you set
`sandhi_http_options_max_response_bytes`). One that is larger fails as `PROTOCOL`, with a
message. To stream a body of any size to a file or a function, use
`sandhi_http_download*`.

sandhi asks for `identity`, so a server sends its bodies unpacked. To get them packed, name
the codings in your own `Accept-Encoding`, and give sandhi a function that unpacks them
(since 1.15.0). sandhi has none itself: a program that wants no gzip carries none. With
sankoch, for gzip:

```
fn unpack(ctx, coding, src, len, dst, room): i64 {
    if (streq(coding, "gzip") != 1) { return -1; }              # a coding we do not know
    var n = gzip_decompress_capped(src, len, dst, room, room);
    if (n == -SANKOCH_ERR_BUFFER_TOO_SMALL || n == -SANKOCH_ERR_OUTPUT_LIMIT) { return room + 1; }
    return n;                                                   # the bytes written, or below 0
}

sandhi_http_options_content_decoder(opts, &unpack, 0, 8388608);    # at most 8 MiB unpacked
sandhi_headers_add(headers, "Accept-Encoding", "gzip");
var r = sandhi_http_get_opts(url, headers, opts);
```

- ⚠ **`max_response_bytes` counts the bytes that came**, so for a packed body the packed
  ones: 1 MB of gzip can hold 1 GB. What a body may unpack to is the last argument above,
  and 0 there takes `max_response_bytes`. Without a function of this kind, whoever unpacks
  the body needs a limit of its own.
- The function gets the coding's name in lower case, and room for the result. It answers how
  many bytes it wrote; a number above `room` when they do not fit, and sandhi calls again
  with more; a number below 0 to refuse. `room` never goes past the limit.
- A body with two codings is unpacked twice, the last one applied first. More than five are
  refused.
- A response that is `SANDHI_OK` then has its body unpacked. Its headers are still the
  server's, `Content-Encoding` among them. One that cannot be unpacked, or unpacks to more
  than the limit, is `PROTOCOL` with a message: its status and headers are there, its body is
  not.
- A `206` stays as it came, for it is a part of the packed body. So do the events of a stream
  and the bytes of a download.

## Where to go next

- `timeouts.md` — bounding every phase with `connect_ms`/`read_ms`/`write_ms`/`total_ms`
- `connection-pool.md` — keep-alive reuse when you hit the same host repeatedly, and how a pool ends (`sandhi_http_pool_free`)
- `redirects-and-security.md` — opt-in redirect following with 0.9.0 security model
- `cookies.md` — a cookie jar: what it takes and sends, rules by domain, saving and loading
- `tls-policy.md` — pinning, mTLS, custom trust stores
- `server.md` — running an HTTP server with `sandhi_server_run`
- `http2-manual.md` — manual h2 path and `sandhi_http_request_auto` behavior

Runnable examples live in `docs/examples/`.
