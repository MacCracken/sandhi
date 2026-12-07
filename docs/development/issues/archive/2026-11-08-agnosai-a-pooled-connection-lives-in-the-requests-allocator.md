# A pooled connection lives in the request's allocator — fixed (1.14.0)

**Discovered:** agnosai 2.3.6, filed 2026-11-08. **Severity:** Medium for the first, Low for the rest.
**Affects:** sandhi as folded into cyrius 6.7.18, the HTTP/1.1 client pool. **Status:** ✅ **FIXED at sandhi 1.14.0**, all four.

agnosai's load tester now keeps one connection per simulated user, through `sandhi_http_options_pool`, with a
per-request arena as `a`. It works, with a workaround for the first of these three.

## 1. A connection pooled from an `_a` request is freed with the request

`_sandhi_conn_finalize_with_early_data_a` allocates the connection from the request's `a` (`alloc_via(a,
SANDHI_CONN_STRUCT_SIZE)`), ALPN data with it, and `_sandhi_pool_put` keeps only the pointer. So the documented `_a`
pattern, one arena reset after each request, leaves a dangling pointer in the pool, and the next request on that route
reads whatever was written there.

**agnosai's workaround:** a third arena per worker that holds the connection and the request that opened it. It is
reset only when the pool is empty. That rests on a request finding an idle connection opening no other, which is true
today with no redirects and an idle timeout that cannot fire, and which sandhi does not promise.

**Ask:** allocate a pooled connection from the pool's own allocator (`_sandhi_pool_alloc`), which `sandhi_http_pool_new_a`
already stores for the idle wrappers.

## 2. Each take and each put builds its route key on the global heap

`_sandhi_pool_route_key` uses `str_builder_new()`: 128 B on the global bump for every take and every put, so 256 B per
kept-alive request, never freed. Measured on a loopback server, through a warm arena: 312 B per request with no pool, 568
B with one, and it is the only per-request difference. A maximal load test (100,000 requests) keeps 25 MB more than it
did without the pool.

**Ask:** build the key on the stack, or in the pool's allocator and reset it, since it is read and dropped within the
call (`map_get` and, once per route, `map_set`).

## 3. A pooled request still resolves its host

`_sandhi_http_do_impl_a` resolves the host before it asks the pool, so a request that will reuse a connection does a
DNS round trip first, for an address it then does not use. Literal addresses are unaffected, which is why the numbers
above do not show it.

**Ask:** ask the pool first, and resolve only when a connection must be opened.

## 4. `total_ms` cannot end a read that is already blocked

`sandhi_http_options_total_ms` is documented as a deadline for the entire request, and `_sandhi_http_recv_framed` checks
it between reads. With `read_ms` left at 0 the socket has no `SO_RCVTIMEO`, so against a server that accepts and never
answers, `sandhi_conn_recv` blocks for good and the deadline is never looked at again. Measured: a 150 ms `total_ms` on
loopback, still blocked at 300 s. agnosai had four call sites relying on it, including a load tester a model can start,
and now sets `read_ms` and `write_ms` beside it, as its hoosh and OTLP clients already did.

**Ask:** when `read_ms` or `write_ms` is 0 and `total_ms` is set, arm the socket from what is left of the deadline, as
`_sandhi_http_clamp_ms` already does for the connect.

## What agnosai would do

Drop the third arena on (1), lower `_T_SANDHI_BYTES_PER_KEPT_REQUEST` in `tests/tools_builtin_load_testing.tcyr` on (2),
and nothing on (3) or (4). None of this holds an agnosai release.

## Resolution (sandhi 1.14.0)

1. **A conn owns its memory.** A TLS conn lives in a connection arena of sandhi's own and a plaintext conn's struct is
   a `lib/freelist.cyr` block; `sandhi_conn_close` gives either back. A pooled conn outlives the request that opened
   it, so the third arena can go (`alloc/1140/pooled_conn_outlives_arena`: the arena overwritten, the next request
   reuses the conn). The h2 promotion's pooled conns had the same fault and the same fix.
2. **The route key** is built in the caller's frame; a new route's map entry copies it once from the pool's
   allocator. A put no longer allocates an idle record either (the put time is on the conn). A kept-alive request
   keeps 0 B (`alloc/1140/client_heap_flat`).
3. **The pool is asked before the host is resolved.**
4. **`total_ms` arms each read and write** with what is left of it (see
   [`2026-11-11-total-ms-does-not-bound-a-blocked-first-read.md`](2026-11-11-total-ms-does-not-bound-a-blocked-first-read.md)).
