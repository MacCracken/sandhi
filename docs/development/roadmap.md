# sandhi — Roadmap

> **Open / remaining work only, by release line.** Shipped releases live in
> [`../../CHANGELOG.md`](../../CHANGELOG.md); the live snapshot in
> [`state.md`](state.md); enhancement proposals (each scheduled below) in
> [`proposals/`](proposals/README.md); bugs + consumer-coordination in
> [`issues/`](issues/README.md). When an item ships it moves out of this file
> (into the CHANGELOG), so everything here is still to-do. Last swept clean of
> completed work on **2026-12-29** at 1.14.16: the pin to cyrius 6.8.6. 1.14.15 brought the poison mode of cyrius 6.8.5. 1.14.14 took yeo-cy-test's
> three filings on the server (a TLS start with credentials it cannot use, the 405's `Allow` and HEAD,
> `sandhi_server_options_answer_ms`) and the pin to cyrius 6.8.4. 1.14.13 brought `sandhi_http_pool_free`, filed by agnosai, the waits
> on a host whose clock cannot be read, and `run_async` without a descriptor. 1.14.12 put streams on the pool, with `TCP_NODELAY` and `sandhi_http_err_reused`, filed by
> hoosh. At 1.14.11 the pin moved to cyrius 6.8.0 and the
> sixteen stdlib asks of the 1.14.1 audit closed, `run_async` cooperative I/O (S2-06) among
> what they unblocked, with the client and server defects a review of the fold found and
> the repairs of each. 1.14.10 and 1.14.9 took what cyrius 6.7.19 and 6.7.21 found; 1.14.8 the JSON
> string contract and the PUT / DELETE options; 1.14.7 freed a pooled start's records;
> 1.14.6 made the default mDNS lookup a one-shot query; 1.14.5 shipped six of the 1.14.1
> audit's remainders; 1.14.4 a caller's own TLS ALPN list; 1.14.3 JSON Merge Patch
> (RFC 7396), holding JSON-RPC batch for a consumer ask; 1.14.2 the roadmap's quick items;
> 1.14.1 was the P(-1) audit and repair sweep; 1.14.0 opened the line. The 1.11.x,
> 1.12.x and 1.13.x lines are complete (the 1.12.x traits item was re-scoped to the
> transport seam: CHANGELOG [1.12.3]). History is in the CHANGELOG.

## Context (post-fold)

sandhi folded into Cyrius stdlib at **v5.7.0 / sandhi 1.0.0**
([ADR 0002](../adr/0002-clean-break-fold-at-cyrius-v5-7-0.md)) and is in
**post-fold maintenance**: patches land here first, `dist/sandhi.cyr` is
regenerated, and a small cyrius-side slot refreshes `lib/sandhi.cyr`. The public
surface is no longer frozen (ADR 0005's freeze applied only 0.9.2 → 1.0.0). Pin
is currently **cyrius 6.8.6** (since 1.14.16; the full trail is in `state.md`).

**How the lines work.**
- Each line is a minor release (1.11.0, 1.12.0, …) followed by its patches; items
  within a line ship in the order listed, one item per patch (single focus per
  patch). The lines run in order; a line opens when the previous one has shipped.
- **Maintenance lands on the open line.** Pin bumps and consumer-filed fixes ship
  as patches on whichever line is open (1.14.x, opened at 1.14.0; 1.13.x closed at
  1.13.6) and do not wait for a line of their own.
- A consumer-filed defect or real-workload friction (sit, bote, …) takes the next
  patch on whatever line is open; it does not wait for its "own" line.
- Every new public verb still ships permanently into stdlib's `lib/sandhi.cyr`, so
  each proposal is built to the narrowest shape that serves a known AGNOS use
  (CLAUDE.md, small and earned surface), not the full incumbent feature set.
- Per the no-silent-scope-outs rule, every deferral is a named entry here or in
  [`proposals/`](proposals/README.md), not a buried mention.

## 1.14.x — Proposals: RPC and TLS surface

No numbered item is open on this line. What is left is optional, waits on another repo, or
is held for a consumer ask. The finding ids are the CHANGELOG [1.14.1] ones.

- **`write_ms` over TLS when `total_ms` is set** (`src/http/client.cyr`, `_sandhi_conn_send_dl`; the
  write half of stdlib ask 6; no patch yet). Reads have the TLS layer's idle timeout beside the
  deadline since 1.14.11. Writes do not: through cyrius 6.8.0 it ended a write whose peer was reading
  steadily, because its wait for POLLOUT needs about a third of the send buffer free on Linux (220 ms
  at 4 MB/s). So a peer that stops reading an HTTPS upload holds it until `total_ms`. cyrius 6.8.1 repaired
  that: at the bound it asks the system how much of the send queue has left, and ends the write only when
  nothing did. **Built on 2026-12-29 and not adopted**: `write_ms` as the write's idle timeout beside the
  deadline, about ten lines.
  - On Linux it is right. A peer that stops reading ends the upload at `write_ms`, the slow but live upload
    of the row `client/1141/tls_upload_write_ms` goes on, and the client suite passes with both.
  - Where the system does not answer, the TLS layer takes a live upload for a silent one. wine does not
    answer: two rows of the client suite, uploads that went through before, end as TIMEOUT there. Windows
    itself has the query (`SIO_TCP_INFO`), as macOS has (`SO_NWRITE`); sandhi's change has run on neither.
  - **To adopt it:** see the client suite pass with it on Windows and macOS hardware, then decide what a
    system without an answer gets: the deadline alone, as today, needs a way to ask the TLS layer whether
    it knows. It raises the bundles' floor from 6.7.22 to 6.8.1.
- **What the 1.14.1 audit left open** (no patch yet).
  - **`programs/_policy_runtime_probe.cyr` has no libssl trust-store row** (S6-03; optional,
    moot at 2.0). The fail-closed refusal is covered offline by `tests/stream.tcyr`.
  - **A 408 over TLS when the server's idle wait times out** (`src/server/mod.cyr`; parity,
    optional). Since 1.14.1 the readiness wait before a TLS read leaves the session sound,
    so the server could answer 408 as it does over plaintext; today it closes with a TLS
    close_notify and no HTTP answer, as documented.
  - **New surface, held for a consumer ask** (CLAUDE.md: small and earned surface; listed so
    they are not lost): JSON-RPC 2.0 batch (`src/rpc/dispatch.cyr`; held at 1.14.3: MCP removed
    batching in its 2025-06-18 revision, and no AGNOS consumer speaks plain JSON-RPC 2.0 batch;
    partial failure, notifications mixed with requests and ordering are settled when one asks,
    [proposal](proposals/2026-06-23-json-merge-patch-and-rpc-batch.md));
    `sandhi_sse_event_data_len` for SSE data holding a NUL (S6-14; the
    data is a NUL-terminated string, cut at a NUL, and so is the one event an MCP stream
    makes of an `application/json` answer since 1.14.1); a send for the lower-level h2 pair
    that carries the response reader (`sandhi_h2_request_send_a` +
    `sandhi_h2_response_recv_a` still stop a request body at a 1xx or at a final response
    that streams before the body ends, and count the WINDOW_UPDATEs that return the body's
    window toward the 1,000-frame cap, because no reader state crosses the two calls;
    `sandhi_h2_request_a` and the `_auto` verbs are fixed in 1.14.1); a per-lookup
    allocator for discovery, `sandhi_resolver_lookup_a` /
    `sandhi_discovery_chain_resolve_a` (S7-20; the `_a` resolvers keep each lookup's
    results in the resolver's allocator); and a way for a pooled server's caller to wait
    for its in-flight workers after a stop (S2-10).


## 1.15.x — Proposals: client egress

**The line opens with the cookie jar** (the maintainer, 2026-12-31: "we can actually flip to 1.15 line and take care of
the cookie jar task"). 1.15.0 is to pin cyrius 6.8.8, once that is out, and cyrius 6.8.9 is to vendor it. CONNECT, which was
1.15.0, follows it. What 1.14.x still lists above stays open and holds nothing up.

- **1.15.0 — the cookie jar, and voyager's filing.** voyager, a web browser in Cyrius, is the jar's first consumer.
  - **Cookie jar** (new `src/http/` module + redirect-follow in `src/http/client.cyr`, and `src/http/download.cyr`, which
    follows by itself): capture `Set-Cookie`, attach matching `Cookie` per origin and path, honour `Domain` / `Path` /
    `Secure` / `HttpOnly` / `Max-Age` / `Expires`, and thread the jar through redirects. Rules say which cookies are taken, as
    in a browser: a setting for the whole jar, and allow and block lists by domain (the maintainer, 2026-12-31).
    [Proposal](proposals/2026-06-23-cookie-jar.md). To settle first: `Domain` cookies. Without a public-suffix list a site
    can set one for all of `co.uk`; host-only cookies alone leave out what many sites set.
  - **The address of the answer** after redirects, for the buffered client and for a download; and two questions, a body with
    a `Content-Encoding`, and a POST after 301 / 302.
    [Issue](issues/2026-12-31-voyager-final-address-after-redirects-and-content-codings.md).
  - **A host is found by its name on AGNOS.** cyrius's `net_resolve_ipv4_ms` learns to ask there (its issue
    `2026-12-31-net-resolve-ipv4-asks-no-nameserver-on-agnos.md`), and sandhi's lookup calls it on AGNOS as it does on
    Windows. [Issue](issues/2026-12-31-voyager-no-host-is-found-by-name-on-agnos.md).
  - **TLS 1.2 when the caller allows it, and why a TLS connection failed.** Off by default: 1.3 first, and only on the
    server's refusal of the version a second connection with 1.2; the caller is told which version it got. ⚠ The filing says
    that RFC 8446's downgrade marker does not help on the second try. It does: a server that speaks 1.3 has to set it
    whenever it answers with 1.2 (§4.1.3), so a client that has just been refused 1.3 ends the connection when it sees the
    marker, and sends `TLS_FALLBACK_SCSV` (RFC 7507). cyrius's 1.2 client skips the check today, rightly for a client that asked
    for 1.2 alone, and needs a way to be told that this is a second try. [Issue](issues/2026-12-31-voyager-tls-1-2-cannot-be-asked-for-and-a-tls-failure-gives-no-reason.md).
- **CONNECT / proxy tunneling** (`src/http/conn.cyr` open path +
  `src/http/client.cyr`): `CONNECT host:port` → 200 → opaque tunnel, then TLS to the
  origin over it, with SNI for the origin. Start with an explicit proxy option and
  basic `Proxy-Authorization`; environment variables and no-proxy lists only if a
  deployment needs them.
  [Proposal](proposals/2026-06-23-connect-proxy-tunneling.md).

## 1.16.x — Performance (measure first)

The 1.2.5 prof captures (`sandhi_prof_*`) are the method. The line opens by
capturing prof data on a representative workload (sit, bote or hoosh traffic),
and ships only what the profile warrants, each in its own patch:

- **B1 — HPACK Huffman tie-break for short tokens.** The encoder picks Huffman
  only when *strictly* shorter; a tie-breaker favouring Huffman keeps the dynamic
  table more compact for short cookies / opaque tokens.
- **B2 — `_sandhi_resp_new` allocation collapse.** Fuse the separate header
  storage / body buffer / Str-header allocations into one with internal offset
  slicing, if the call shape measures hot.
- **B3 — connection-pool LRU eviction.** The pool evicts on idle-timeout only; add
  an LRU policy behind an option flag (the default keeps current semantics).
- **Arena-per-request adoption guidance for consumers.** The 1.1.0 `_a`-variant
  surface and the 1.2.0 hot-path review let consumers pass per-request arenas end
  to end; write it up in `docs/guides/` with the profile numbers that justify it.

## 2.0.0 — the breaking major

Everything that changes a public verb, flag, signature or kind. Post-fold this is
also a **breaking stdlib change**: cyrius vendors `dist/sandhi.cyr` as
`lib/sandhi.cyr`, so consumers break when cyrius re-vendors 2.0, not when they
move a sandhi pin.

- **Coordinate the re-vendor with cyrius first.** An ADR here for the 2.0 surface
  and a cyrius-side issue for the vendoring release (deprecation notes, the
  consumer sweep), filed before 2.0.0 is cut.
- **Retire the libssl opt-out.** Native enforces pinning, trust store and mTLS
  (since 1.6.0), so the deprecated backend has no functional role. Drop
  `sandhi_tls_use_libssl()`, the `-D CYRIUS_TLS_LIBSSL` build flag, and the libssl
  branches in `src/tls_policy/*` and `src/http/conn.cyr`.
  - **`programs/_alpn_hook_probe.cyr` goes with it.** A v5.6.40-era probe that drives
    libssl's `SSL_CTX_set_alpn_protos` through `tls_dlsym`; it includes no sandhi source and
    segfaults on the native default (seen at 1.14.4, the same at 1.14.2). Not a CI gate;
    `programs-compile-check` only builds it. `_alpn_runtime_probe.cyr` covers ALPN through
    sandhi's own hooks.
  - **The libssl smoke CI step goes with it.** It was `continue-on-error` from
    cyrius 6.3.5 through sandhi 1.10.8 and gates again since 1.10.9
    ([`issues/archive/2026-06-29-cyrius-libssl-dce-reachable-undef-6.3.x.md`](issues/archive/2026-06-29-cyrius-libssl-dce-reachable-undef-6.3.x.md)).
  - **Two libssl-only quirks drop with the backend, unfixed.** The TLS 1.3 session
    captured before the NewSessionTicket arrives (the 1.10.7 session-cache
    investigation; the libssl resumption test offered by cyrius at 6.6.16 was
    declined at 1.10.9), and the `tls_get_peer_spki_der` SIGSEGV that keeps libssl
    out of `pin_available()`
    ([`issues/archive/2026-05-22-cyrius-native-tls-in-6.0.x.md`](issues/archive/2026-05-22-cyrius-native-tls-in-6.0.x.md)).
- **Public `: bool` predicates.** The public `sandhi_*_is_*` / `_has_*` predicates
  change kind.
- **Public `const`.** `HTTP_OK` / `HTTP_NOT_FOUND` and the other status names share
  their names with `lib/http.cyr`'s vars, and a `const` beside a same-name `var` is
  a hard error, so this needs a cyrius-side plan (likely in the same coordination
  issue).
- **Trait-typed public signatures** for the discovery resolver (`sandhi_resolver_new`
  takes a fn pointer + ctx today) and the server handlers (`fn h(ctx, cfd, buf, blen)`):
  a consumer would declare a struct and an `impl`, and get checked dispatch in return.
  1.12.3 found no internal trait seam there (CHANGELOG [1.12.3]); the transports got
  their traits instead (1.12.3 server, 1.12.4 client).

## 2.0.x — after the major

- **Consumer migration support.** Patch whatever the first consumers hit moving to
  2.0 through the cyrius re-vendor, and update the handoff docs in
  [`issues/`](issues/README.md) to the 2.0 surface.

## Blocked on another repo (no line until it moves)

- **Daimon resolver context: auth token + timeouts** (`src/discovery/daimon.cyr`).
  The resolver ctx reserves a +8 slot (held 0) for an auth token / per-request
  timeouts, but daimon's registry contract defines no auth surface, and its
  `/services/` routes do not exist yet
  ([`issues/2026-04-24-daimon-registry-endpoints.md`](issues/2026-04-24-daimon-registry-endpoints.md)).
  Takes a patch on the open line once daimon publishes the contract.
- **Consumer coordination docs** ([`issues/`](issues/README.md)): ifran (hoosh's
  half adopted), ark, vidya (fetch), daimon (registry producer). sandhi's side is
  shipped; each opens when its consumer schedules adoption.

## Standing watches (process, not releases)

- **The unguarded-accumulator / unguarded-allocation class is not exhausted.**
  1.9.10, 1.9.12 and 1.9.13 each fixed instances of *"an allocation result or an
  accumulator was stored without its guard"*, and 1.9.13 found a **third** copy of a
  bound two earlier sweeps had each fixed once. Assume a fourth: grep every
  `size = size * ` / `n = n * ` accumulator fed from the wire, and every
  `store64(..., <alloc-returning-call>(...))` that skips its zero check. Write the
  regression test before believing a finding (both 1.9.13 descriptions that came from
  probes were wrong; see that CHANGELOG entry).
- **Test-unit include lists are partial by design.** `tests/h2.tcyr` includes
  `h2/dispatch.cyr` but not `client.cyr`, so it compiles with unreachable undefined
  refs (22 at 1.14.1); `sandhi.tcyr`, `rpc.tcyr` and `server.tcyr` carry one each. Not a
  defect (the refusing linker proves them unreachable), but the noise can hide a
  new warning. Complete the lists only if it does, watching the per-program fixup
  cap (architecture/001).
- **`tests/sandhi.tcyr` cap-drift.** If a patch pushes `sandhi.tcyr` against the
  per-program fixup cap (architecture/001), carve out another `tests/<name>.tcyr` in
  the same patch (as the 1.2.8 sandhi → rpc split did). The suite is 1,137
  assertions on Linux at 1.14.11.
- **Fuzz-corpus expansion.** Add harnesses as new parse surfaces land; each
  proposal above that parses wire input (`Set-Cookie`, the CONNECT response; batch
  responses if batch returns) brings its own `fuzz/*.fcyr`. The server's request-header
  readers got theirs at 1.13.2 (`fuzz/server_request.fcyr`); 1.14.1 added the server's
  chunked decoder, the client's framed read, the streaming chunked decoder, the h2 frame
  reader and the mDNS answer parser, and RPC envelope paths in `json.fcyr`; 1.14.3 merge
  patch (`fuzz/merge_patch.fcyr`).
  Another candidate: Huffman decoding on its own.
- **Native client vs `openssl s_server -tls1_2` on the Ed25519 fixture —
  unverified.** The 1.10.7 session-cache investigation saw the native client fail
  that handshake (`-3`) with the cache off. Not reproduced or root-caused; it may be
  a native TLS 1.2 + Ed25519 interop gap (cyrius-side) or a probe artifact.
  Reproduce ground-first before filing anything upstream.

## Not sandhi's slot (filed so the framing doesn't drift back in)

- **`tls_connect` native-transport prep audit** — the hook surface
  (`tls_connect`, `tls_connect_with_ctx_hook`, ALPN / SNI / SPKI extraction) is
  owned by stdlib `lib/tls.cyr`. Auditing it for fdlopen-leaning assumptions is a
  cyrius-side issue, not a sandhi slot — sandhi composes the contract; cyrius
  keeps it byte-identical across any transport swap (ADR 0001).
- **Server-only use links the client's, h2's and hpack's code and static data** — a
  **cyrius** lib-packaging concern, not sandhi's: sandhi is one composed library, and
  splitting it would be sandhi inventing packaging the toolchain owns (the `-server` profile
  bundle is the narrower include). `CYRIUS_DCE=1` drops the static data no reachable code
  uses since cyrius 6.7.21: an empty program with sandhi's stdlib has 6,248 B of `.bss`
  (54,312 B without, 123,872 B on 6.7.18), one with a `sandhi_http_post` call 40,552 B.
- **SIMD / hot-path micro-optimization** — Cyrius has no SIMD intrinsics, and
  byte-at-a-time is adequate at the SSE / HTTP / HPACK rates observed so far. A
  cyrius feature first, if ever.

## Won't ship without strong cause

- **OCSP stapling / CT log check / HSTS preload** — operational footguns (HPKP
  retirement lessons). Pin + custom trust store covers AGNOS's actual threat
  model.
- **gRPC-Web / GraphQL-over-HTTP** — explicit non-goals.

## Non-goals (durable; preserved from pre-fold)

- **Reimplement network primitives** — those stay in stdlib.
- **Ship its own config parser** — stdlib `cyml.cyr` / `toml.cyr` handle that.
- **Own MCP message semantics** — bote + t-ron own protocol; `sandhi::rpc::mcp`
  is transport only.
- **Be a generic "service framework"** — keep the surface small and specific to
  what AGNOS consumers actually need; if something more general is called for,
  it's the caller's to own.
- **Ship circuit breakers / bulkheads / rate-limiting middleware speculatively**
  — add only when a second consumer needs the same pattern.

---

See [ADR 0001](../adr/0001-sandhi-is-a-composer-not-a-reimplementer.md) (naming +
compose-don't-reimplement thesis), [ADR 0002](../adr/0002-clean-break-fold-at-cyrius-v5-7-0.md)
(the shipped fold), and [ADR 0005](../adr/0005-public-surface-freeze-at-0-9-2.md)
(surface freeze, lifted post-1.0.0). Shipped history:
[CHANGELOG](../../CHANGELOG.md). Live snapshot: [state.md](state.md). Enhancement
proposals: [proposals/](proposals/README.md). Bugs + coordination:
[issues/](issues/README.md).
