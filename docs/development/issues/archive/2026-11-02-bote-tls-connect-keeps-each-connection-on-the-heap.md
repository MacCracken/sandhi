# The client keeps every TLS connection on the global heap, whatever allocator it was handed

**Filed:** 2026-11-02
**Reporter:** bote 3.6.5; also hoosh 2.9.3 (2026-11-04, see *Second reporter: hoosh*)
**Affected:** `src/http/conn.cyr`, `_sandhi_conn_finalize_with_early_data_a`, the TLS branch every client open goes through
(`sandhi_http_get_opts_a` and the rest of the `_a` client verbs)
**Version checked:** sandhi 1.13.7, the version cyrius 6.7.18 folds into `lib/sandhi.cyr`. Line numbers below are
`src/http/conn.cyr` at `6e649a3`.
**Severity:** High (memory). `alloc` never frees, so a process that makes HTTPS requests grows by about 175 KB for each one, for
as long as it runs. A server that makes a request because a client asked can be driven out of memory by that client: bote's
`web_fetch` tool did exactly that, about 6,000 calls to the gigabyte. No data exposure.
**Status:** ✅ **FIXED at sandhi 1.14.0** (see *Resolution*). Reaches bote and hoosh only when a cyrius release re-vendors `lib/sandhi.cyr` from 1.14.0's `dist/sandhi.cyr`. Until then bote 3.6.5 works around it (below); hoosh, a threaded caller, cannot.

## What is wrong

The client takes an allocator on every `_a` entry point, and its own allocations honour it. The TLS connect does not.
`src/http/conn.cyr:675`:

```cyrius
tls_ctx = tls_connect_alloc(fd, sni_host, hook_fp, hook_ctx);
```

is `tls_connect_alloc_in(0, ...)`: the native ctx, the shim, the handshake and the two record buffers all come from the global
heap. `lib/tls.cyr`'s note on `tls_connect_alloc_in` measures that at 175,208 B for TLS 1.3 against a one-certificate P-256 server
(cyrius 6.6.13), and nothing gives it back. A caller's trust store (`sandhi_tls_policy_new_trust_store_a`) is read through
`tls_ctx_load_verify_locations`, which allocates from the ctx's allocator, so it lands on the heap too.

Measured from bote 3.6.5's tree, cyrius 6.7.18, `sandhi_http_get_opts_a(arena, url, 0, opts)` with the arena rewound between calls,
after one warm-up call:

| Request | Kept on the heap, per request |
|---|---|
| `http://127.0.0.1:…/jwks.json`, 2,390 B body | 544 B |
| `https://localhost:…/jwks.json`, the same body, a private CA through `sandhi_tls_policy_new_trust_store_a` | 179,000 B |

The 544 B of the plain request are smaller and have a source of their own, at a guess the stock resolver path
(`sandhi_resolve_ipv4` is `sandhi_resolve_ipv4_a(default_alloc(), ...)`), but they are the same shape: an `_a` call that does not
keep to its allocator.

## Reproduction

Against any HTTPS server:

```cyrius
var a = arena_allocator_growable(65536);
var o = sandhi_http_options_new_a(a);
sandhi_http_get_opts_a(a, "https://example.com/", 0, o);
reset_via(a);
var before = alloc_used();
o = sandhi_http_options_new_a(a);
sandhi_http_get_opts_a(a, "https://example.com/", 0, o);
reset_via(a);
println_int(alloc_used() - before);    # about 175,000; 0 expected
```

## Proposed fix

Pass the caller's allocator: `tls_connect_alloc_in(a, fd, sni_host, hook_fp, hook_ctx)`, the allocator-aware form cyrius 6.6.13
added for this. `lib/tls.cyr` says a non-zero `a` must be an `arena_allocator` with room for one connection, because sigil's X.509
parse takes the raw arena behind it, so the client has to say what it accepts: either require an arena of at least one
connection's size on its `_a` entry points, or keep a per-connection arena of its own, created once and reset after each
connection, which bounds every caller at once. The `default_alloc()` callers then keep today's behaviour. The resolver path's
allocation is worth the same look.

## Consumer-side workaround

bote 3.6.5, `src/fetch.cyr`, `bote_fetch_in_child`: the request is made in a forked child, which writes what the caller needs to
a pipe and exits, taking the TLS allocations with it; the parent reads the reply onto its request arena and keeps nothing (both
rows above measure 0 B this way). The parent also stops waiting at a deadline of its own and kills the child, which bounds the
DNS lookup the client gives no deadline. It costs a fork per request, about 145 µs for the fork, the pipe and the reap, and it
is not open to a threaded caller, so bote's threaded dispatch (its 3.7.x) needs this fixed here first.

## Severity rationale

High because the growth is unbounded and a remote party can drive it wherever a server fetches on a client's behalf, and because
nothing on the caller's side can bound it without leaving the process. It would be Critical if a default-configured AGNOS server
fetched on every request; none known does.

## Related

- The DNS lookup has no deadline: `_SANDHI_RESOLVE_TIMEOUT_MS` is reserved and unused, and the request deadline starts after the
  resolve, so a lost reply holds the caller. bote's workaround covers both; not yet filed on its own.
- cyrius `docs/development/issues/2026-11-02-bote-ws-server-handshake-keeps-client-headers-on-heap.md`, the same shape in
  `lib/ws_server.cyr`.

## Second reporter: hoosh 2.9.3

**Added 2026-11-04 from hoosh 2.9.3** (cyrius 6.7.18, the same folded sandhi 1.13.7). Line numbers are the same as
above.

### Why it is worse for hoosh

hoosh, the AGNOS inference gateway, forwards nearly every request a client makes for a remote model to an HTTPS
provider (Anthropic, OpenAI, Gemini, …). It does so on a pool of 7 worker threads, and opens one new TLS connection
per request: it does not pool yet (below). So this defect meets the bar the *Severity rationale* above sets for
Critical, "a default-configured AGNOS server fetched on every request". hoosh is that server. At ~180 KB per remote
inference, it grows by a gigabyte every ~5,700 uncached requests, about 6 GB an hour at 10 remote inferences a
second. The re-rating is the maintainer's call.

bote's workaround is not open to hoosh. Its request path is threaded, so it cannot fork a child per request, and
its streaming path writes SSE to the client while it reads the upstream.

### What hoosh measured

hoosh 2.9.3 moved its own request allocations into a per-thread arena. It calls `sandhi_http_post_opts_a` and
`sandhi_http_stream_opts_a` with an `arena_allocator_growable`, reset at the start of the thread's next call. That
removed the large part:
- the up-front `max_response_bytes + 1` receive buffer (8 MiB at hoosh's cap);
- the HTTP-level allocations;
- in all, ~2.2 MB resident per buffered request and ~6.4 MB per stream.

What is left per request is this defect.

| Measurement (cyrius 6.7.18, unique prompts, so no response-cache hits) | Kept per request |
|---|---|
| Gateway, buffered chat, requests 61–201, local HTTPS upstream trusted via `tls_pinned_certs` (`sandhi_tls_policy_new_trust_store`) | ~190 KB RSS |
| Gateway, streamed chat, requests 31–91, same upstream | ~170 KB RSS |
| Standalone probe, `sandhi_http_get_opts_a` with a rewound growable arena, `http://127.0.0.1` | 856 B |
| Same probe, `https://raw.githubusercontent.com/…/VERSION`, system trust store | 178,768 B |

The gateway's address space stays flat now; only this residue grows.

### What the fix needs to allow, seen from hoosh

1. **The second option in *Proposed fix* has to be per thread.** That option is a per-connection arena owned by
   sandhi, created once and reset after each connection. One shared arena would race between hoosh's workers.
   - The first option, requiring the caller's arena, works for hoosh only if a growable arena is accepted. hoosh's
     per-thread arenas are `arena_allocator_growable`, because the receive buffer sets their size.
   - `lib/tls.cyr`'s note on `tls_connect_alloc_in` asks for an `arena_allocator`, because sigil's X.509 parse takes
     the raw arena behind it. Either say what growable arenas need, or keep sandhi's own fixed-size per-thread arena
     for the TLS part.
2. **The TLS session cache must not keep pointers into a reset arena.** `_sandhi_session_cache_install`, and
   wherever sessions are stored after a handshake, hold sessions beyond the connection. Once the connection lives in
   a resettable arena, a cached session has to be copied into the cache's own allocator.
3. **Pooled connections must not live in the request arena.** hoosh measured `sandhi_http_options_pool` against a
   2xx HTTPS endpoint at a ~6 ms RTT: a median 40.0 ms fresh against 6.7 ms reused, −33 ms per request. hoosh wants
   to adopt pooling later. A pooled connection outlives the request, so the pool would need to own its connections'
   allocations, even when the request that opened one passed an arena.

### Related, found while measuring the pool (not filed separately)

`src/http/client.cyr:410` says "Failure on a pooled conn falls back to opening a fresh one — peer may have closed
since put-back". But `_sandhi_http_exchange_keepalive_a` (`:641`) closes the connection and returns
`SANDHI_ERR_CONNECT` / `SANDHI_ERR_TIMEOUT` to the caller on a failed send or read; nothing reopens. So a pooling
caller sees a stale socket as a failed request, and hoosh's retry layer would re-send the POST. Either the comment
or the code should change. Separately, the pool keeps a connection only after a 2xx/3xx response
(`client.cyr:716`), so a 4xx (for example an unauthenticated probe's 401) always closes it. That is reasonable,
and worth stating where pooling is documented.

## Resolution (sandhi 1.14.0)

Each TLS connection the client opens now lives in a **connection arena of sandhi's own**: the TLS connect is
`tls_connect_alloc_in` over a growable `arena_allocator` (64 KiB chunks), and the conn struct, the ALPN hook ctx, the
ALPN copy and a policy's trust store live in it too. `sandhi_conn_close` resets the arena and puts it back on a
mutex-guarded free list, so a process holds as many as it ever had TLS connections open at once
(`sandhi_conn_arena_count()`). Of the two shapes *Proposed fix* offered, this is the second: the caller's allocator
need not be an `arena_allocator`, which lib/tls.cyr's native client requires.

hoosh's three constraints:
1. **Per thread.** The arenas are per connection, never shared, and a growable caller arena is no longer involved.
2. **The session cache never points into a connection arena.** The native backend gives no session
   (`tls_get_session` answers 0, and it never resumes); libssl's sessions live in libssl's own memory.
3. **A pooled conn owns its arena** until it is closed, whatever allocator the request that opened it had.

Measured by `programs/_tls_client_heap_gate.cyr` (a CI gate since 1.14.0; a pooled TLS server on loopback, the
Ed25519 fixtures): 30 `sandhi_http_get_opts_a` calls through a reset arena under a trust-store policy keep **0 B** on
the global heap (4,784,880 B with `tls_connect_alloc`), 30 on the default trust path 0 B (3,251,520 B), all through one
arena; four threads at once use four.

The rest of this doc:
- **The 544 B of the plain request** were the Host header for a non-default port, the framing read's parse of the
  response headers and the connect's `sockaddr_in`; all three are gone (`alloc/1140/client_heap_flat`: 0 B a request).
- **The DNS lookup now has a deadline**: it waits at most 5 s for its reply, or what is left of `total_ms`, which now
  starts before the lookup.
- **hoosh's pool finding**: the code now does what the note said. A plaintext conn its peer closed while idle is
  dropped at take, and a reused conn that fails before any of its response arrives is retried once on a fresh conn
  when the method is idempotent or none of the request was written, so a POST that went out is not sent twice. The
  2xx/3xx put-back rule is stated on `sandhi_http_options_pool`.

## Log

- 2026-11-02 — filed from bote 3.6.5.
- 2026-11-04 — hoosh 2.9.3 added as a second reporter. hoosh is a threaded gateway that opens a TLS connection per
  remote inference, so it meets the Critical bar above and has no workaround. Measurements and three constraints
  on the fix (per-thread arena, session cache, pooled connections) are in *Second reporter: hoosh*.
- 2026-12-07 — fixed at sandhi 1.14.0 (*Resolution*); archived.
