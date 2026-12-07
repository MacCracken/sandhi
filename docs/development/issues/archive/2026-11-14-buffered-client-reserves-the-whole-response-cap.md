# The buffered client reserves the whole `max_response_bytes` before reading, and an over-cap response is PROTOCOL like a malformed one — fixed (1.14.0)

**Status:** ✅ **FIXED at sandhi 1.14.0.** Filed against sandhi 1.13.7 as folded into cyrius 6.7.18's stdlib (`lib/sandhi.cyr`), read and measured
2026-11-14.
**Filed:** 2026-11-14, by **selah** (Rust → Cyrius port, M5: the daimon capture client, whose answers may be up to
256 MiB; `selah/src/http.cyr`).
**Affects:** `sandhi_http_get_opts(_a)`, `sandhi_http_post_opts(_a)` and the other buffered verbs.
**Severity:** Medium. A caller that needs a large cap for a rare large answer pays for the cap on every request, and
cannot tell a too-large answer from a broken one.

## 1. The cap is allocated up front

`_sandhi_http_exchange_a` allocates its receive buffer as `alloc_via(a, cap + 1)`, with `cap` the
`max_response_bytes` option, before the first byte arrives. With the default allocator (the bump heap) that memory
is never returned, so a client with a 256 MiB cap gives up 256 MiB of address space per request, and the pages
the response touches stay resident. selah avoids it by passing a scratch allocator whose large blocks are fresh
mappings, freed after the call (`selah/src/scratch.cyr`). Measured with it: one GET with a 256 MiB cap leaves 736
bytes on the bump heap (below).

**Proposed:** start the buffer small (64 KiB, or the declared Content-Length when it is under the cap) and grow it
by doubling up to the cap as data arrives, through `realloc_via(a, …)`.

## 2. Over the cap is reported as PROTOCOL

`_sandhi_http_recv_framed` returns `_SANDHI_RECV_CAP_EXCEEDED` when the response outgrows the buffer, and the
exchange maps it to `SANDHI_ERR_PROTOCOL`, the kind a malformed response or a truncated body (`_SANDHI_RECV_TRUNCATED`)
also gets. The response struct's error message is not set. A caller cannot say "the answer was too large (N bytes,
limit M)", which is what selah's Rust original reported, so selah's message names all three causes.

**Proposed:** a distinct kind (or an error message on the response) for "over the cap", with the declared
Content-Length when there was one. Checking a declared Content-Length against the cap before reading the body would
also refuse an oversized answer without receiving it.

## 3. A few default-allocator allocations on the `_a` path

With every user allocation going through a scratch allocator, one GET still leaves about 700 bytes on the bump heap
(the Host header's builder is documented as "on the global bump"; the measurement includes a little of selah's test
server). Small, but it is per request, in a long-running client. Threading `a` through those builders would make the
`_a` path leave nothing behind.

## Reproduction

selah's test of it (from the selah root): build a unit that includes `tests/selah_src.cyr` and `tests/mock_http.cyr`,
then

```cyrius
var m0 = _mock_serve(200, "{\"a\":1}");
var resp: SlHttpResponse = SlHttpResponse { 0, 0, 0 };
var w0 = alloc_used();
var t1, v1 = _sl_http_call("GET", _mock_url(m0), 0, 0, 0, 5000, 268435456, "x", "x", &resp, 0);
var w1 = alloc_used();   # w1 - w0 = 736 with selah's scratch allocator
```

Calling `sandhi_http_get_opts` with `max_response_bytes` 268435456 and the default allocator instead shows the 256 MiB
reservation in `alloc_used()`.

## Resolution (sandhi 1.14.0)

1. **The buffer starts at 16 KiB** and grows by doubling through `realloc_via(a, …)`, or straight to a declared total,
   up to `max_response_bytes`. A 64 MiB cap fits a 1 MiB arena, and the default allocator keeps a small response's
   worth (`alloc/1140/response_buffer_grows`).
2. **An over-cap response says so.** The kind stays `SANDHI_ERR_PROTOCOL` (a new kind is a 2.0 change), and
   `sandhi_http_err_message` carries `http: the response declares Content-Length <n>, over max_response_bytes (<m>)`,
   or `http: the response exceeds max_response_bytes (<m>)` without a declared length. A declared length over the
   cap is refused at the header block, before its body is read (`alloc/1140/over_cap_message`).
3. **The `_a` path keeps nothing on the global heap** (the Host header, the framing parse, the connect's address).
