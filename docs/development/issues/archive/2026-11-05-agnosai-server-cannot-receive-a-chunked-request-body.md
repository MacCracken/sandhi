# The server cannot receive a chunked request body: every serve loop answers 501 — fixed (1.14.0)

**Discovered:** 2026-11-05, by agnosai (roadmap B16 re-check). **Severity:** Low.
**Affects:** sandhi 1.13.7. `sandhi_server_request_has_unsupported_te` (`src/server/mod.cyr:301`) returns 1
for any `Transfer-Encoding` header, and every server loop answers 501 before the handler runs: `run_opts`, the
async handler, the pooled worker and TLS.
**Status:** ✅ **FIXED at sandhi 1.14.0.** CHANGELOG 1.9.4 recorded decoding as "not part of this patch".

## Repro, on `run_pooled`

```cyr
include "lib/syscalls.cyr"
include "lib/alloc.cyr"
include "dist/sandhi.cyr"

fn h(ctx, cfd, buf, blen) {
    var off = sandhi_server_body_offset(buf, blen);
    var bl = blen - off;
    var sb = str_builder_new();
    str_builder_add_cstr(sb, "handler saw body bytes=");
    str_builder_add_int(sb, bl);
    var s = str_builder_build(sb);
    sandhi_server_send_response(cfd, 200, "OK", "text/plain", str_data(s), str_len(s), 0);
    return 0;
}

fn main() {
    alloc_init();
    _w_unused();
    return sandhi_server_run_pooled(INADDR_LOOPBACK(), 18931, &h, 0, sandhi_server_options_new());
}
fn _w_unused() { return 0; }
var r = main();
syscall(60, 0);
```

The probe was run by agnosai against its vendored copy, byte-identical to 1.13.7's `dist/sandhi.cyr`.

- `curl --data-binary @five-bytes` with `Content-Length` gets 200 and "handler saw body bytes=5".
- The same with `-H 'Transfer-Encoding: chunked'` gets `501 Not Implemented`, and the handler is never called.

## Ask

Decode `chunked` request bodies, under the existing `max_request` cap and request deadline. **agnosai** answers
such a client 501 today (its roadmap's *Out of scope*, and B8).

## Resolution (sandhi 1.14.0)

Both request reads, plaintext and TLS, share one framing step (`_hsv_request_step`). A request whose head declares
only `Transfer-Encoding: chunked` (no Content-Length, one Transfer-Encoding field, value `chunked` in any case) is read
to its last chunk under `max_request` and the request budget, with a chunk scan that resumes where it stopped, then
decoded in place: the body becomes the chunks' data, the Transfer-Encoding line becomes `Content-Length: <n>`, and
trailer fields are dropped. The handler sees a Content-Length request, so the repro's handler answers
`handler saw body bytes=5` on every serve loop.

Still refused: another coding (501), CL + TE (400), a malformed chunked body (400, `SANDHI_SERVER_ERR_MALFORMED`
from the reads), a body over `max_request` (413). Rows: `server/1140/chunked_request_body`,
`server/1140/chunked_request_step_piecewise`.
