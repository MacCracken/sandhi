# An arena POST still puts the `Host` header (and the pool's route key) on the default heap — fixed (1.14.0)

**Status:** ✅ **FIXED at sandhi 1.14.0.** Filed as a bug: verified on sandhi 1.13.7 (`6e649a3`), cyrius 6.7.18 (x86_64), 2026-11-17.
**Discovered:** 2026-11-17, by pramana's 2.0.1 bug audit of its AI client transport (`pramana/src/ai_sandhi.cyr`).
**Reporter:** pramana 2.0.1 (`pramana/docs/development/pramana-port-plan.md` §10, requests filed with no stand-in).
**Severity:** **Low–Medium.** Every exchange to a URL with an explicit, non-default port leaks about 424 bytes on the
consumer's bump heap, which only `alloc_reset` can reclaim. A long-running client (pramana's `StatQuery` talks to hoosh
at `http://127.0.0.1:8088`) grows without bound.

## Summary

`sandhi_http_post_a(a, …)` is documented to allocate the response, the body and the parsed headers in `a` (the
1.x "per-request arena" path), and pramana 2.0.1 now runs every exchange in an arena of its own for that reason. Two
helpers on that path ignore `a`:

- `_sandhi_client_host_header_a(a, url)` (`src/http/client.cyr:104`) builds `host:port` with `str_builder_new()`, so
  for any port other than the scheme's default the builder and its buffer go on the default heap; only the copy is
  made in `a`.
- `_sandhi_pool_route_key(host, port, tls)` (`src/http/pool.cyr:199`) builds its key the same way, for a pooled
  connection.

## Measured

pramana's `tests/ai_sandhi.tcyr` posts to a one-shot loopback server on an ephemeral port, through an arena:

| | bump heap per exchange |
|---|---|
| `sandhi_http_post` (default allocator), before pramana 2.0.1 | more than 256 KiB (the 262,145-byte receive buffer and the rest) |
| `sandhi_http_post_a` over an arena, pramana 2.0.1 | 488 bytes, 64 of them the test's own URL: about 424 from sandhi |

A refused call (a malformed URL) leaves 0 bytes.

## Fix

Build both strings through `a`: a `str_builder` over the allocator, or the digits written straight into an
`alloc_via(a, …)` buffer (the host's length, a colon, at most 5 digits, and for the route key `:0`/`:1`, plus the NUL).

## Consumers

- **pramana 2.0.1** (`src/ai_sandhi.cyr`): its transport has no way around it; once this is fixed, its loopback test's
  heap bound goes from 488 bytes an exchange to the test's own 64.

## Resolution (sandhi 1.14.0)

Both: the `host:port` Host header is written straight into `a`, and the pool's route key is built in the caller's
frame (a new route's map entry copies it once, from the pool's allocator). With the framing parse and the connect's
address also off the global heap, an `_a` exchange keeps 0 B there (`alloc/1140/client_heap_flat`), so pramana's
bound can come down to its test's own 64 B once a cyrius release re-vendors 1.14.0.
