# Outbound calls keep bytes on the global heap — fixed (1.14.0)

**Discovered:** agnostic 0.1.14, filed 2026-11-05. **Severity:** Low.
**Affects:** sandhi 1.13.7, the client dispatch path. **Status:** ✅ **FIXED at sandhi 1.14.0.**

An OTLP exporter batch leaves about 480 B, and an inference call about 2.6 KB including the reply it
keeps, on the global bump. 16 B of that is the stdlib's `sockaddr_in`.

**Ask:** build everything for a call in the caller's allocator.

## Addendum, 2026-11-06, from agnosai

Attributed site by site at sandhi 1.13.7, on cyrius 6.7.18's fold, because agnosai's crew path now allocates
nothing else per call and its suite is bounded by this. One `sandhi_http_post_opts_a(a, ...)` over plain HTTP to
`127.0.0.1:<port>`, with a 1 MiB growable arena as `a` and four response headers, makes **19 allocations totalling
480 B** on the global bump, every call, after warm-up. Recorded by wrapping `alloc` in a probe, so each size below
is what it was asked for.

| Bytes | Allocations | Site |
|---|---|---|
| 328 | 24 + 128, then a name, a value and an entry per response header | `_sandhi_http_recv_framed` (`src/http/pool.cyr:532`) calls the bare `sandhi_headers_parse` |
| 120 | 88, 16, 16 | `_sandhi_client_host_header_a` (`src/http/client.cyr`): `str_builder_new()`, then `str_builder_build` |
| 32 | 16, 16 | Two blocks between the host header and the read. Not attributed. The report above puts `sockaddr_in` here, and a direct `sock_connect` does cost 16 B, but `net_connect_sa_nb` builds its address on the stack, so this needs checking |

**The first row is most of it, and it is not a fixed cost.** It grows with the response's headers, at about 40 B
each, so a gateway that sends more than these four costs more than 480 B. The parsed block is read only for the
framing (`Content-Length`, chunked, `Connection: close`) and dropped, and `sandhi_http_response_parse_a` then parses
the same bytes again in `a`. `_sandhi_http_recv_framed` has no allocator of its own to pass, so it needs `a`
threaded in, or a framing read over the raw block that keeps nothing.

**The second row** applies only to a non-default port, as the default arm already uses `alloc_via(a, ...)`. The
builder can be `str_builder_new_a(a)`, and it is a small change. Every local gateway is on this path.

agnosai bounds this at `_T_SANDHI_BYTES_PER_CALL` in `tests/orch_crew_arena.tcyr`, roadmap B39, and will tighten it
when these go.

## Resolution (sandhi 1.14.0)

An `_a` request over plain HTTP keeps nothing on the global heap, pooled or not (`alloc/1140/client_heap_flat`: 20
requests to a non-default port through a reset arena, 0 B; the same through a pool, 0 B). Row by row:
- **328 B, the framing read's header parse:** `_sandhi_http_recv_framed_a` parses into `a`.
- **120 B, the Host header's builder:** the `host:port` value is written straight into `a`.
- **32 B, the two unattributed blocks:** one was the connect's `sockaddr_in` (`sock_connect` allocates it when
  `connect_ms` is 0); every connect now goes through the stdlib's stack-built `net_connect_nb`, and the DNS lookup's
  UDP connect too. With the three fixes the measurement is 0 B.
