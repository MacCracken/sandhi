# sandhi — Roadmap

> **Open / remaining work only, by release line.** Shipped releases live in
> [`../../CHANGELOG.md`](../../CHANGELOG.md); the live snapshot in
> [`state.md`](state.md); enhancement proposals (each scheduled below) in
> [`proposals/`](proposals/README.md); bugs + consumer-coordination in
> [`issues/`](issues/README.md). When an item ships it moves out of this file
> (into the CHANGELOG), so everything here is still to-do. Last swept clean of
> completed work on **2026-12-11** at 1.14.8: `sandhi_json_get_string` decodes (the
> maintainer's decision D8), `sandhi_json_get_raw` keeps the raw token, and PUT / DELETE take
> options; both items were filed against cyrius on 2026-12-06. 1.14.7 freed a pooled start's
> records by the last of its threads to let go of them (its handoff channel waits on a stdlib
> `chan_free`, under *Blocked on another repo*). 1.14.6 made the default mDNS lookup a one-shot query from an
> ephemeral port (Windows keeps the QU query until lib/net has `sendto` there, likewise). 1.14.5 shipped six of the 1.14.1 audit's remainders (the
> maintainer's call); of the larger ones, `run_async` cooperative I/O waits on a stdlib verb,
> under *Blocked on another repo*, and took no number. 1.14.4 shipped a caller's
> own TLS ALPN list on a raw connection (`sandhi_conn_open_alpn`), the line's last proposal
> item. 1.14.3 shipped JSON
> Merge Patch (RFC 7396) and held JSON-RPC batch for a consumer ask: MCP, its motivating use,
> removed batching (the proposal has the details). 1.14.2 took the roadmap's quick items in
> one patch (the maintainer's call). 1.14.1 was the P(-1) audit and repair sweep; what it left open is the
> last 1.14.x entry and, where it needs a stdlib verb, *Blocked on another repo*. 1.14.0 opened the line with the pin to
> cyrius 6.7.18 and the eight consumer-filed defects of 2026-11-02 – 11-17. The 1.11.x,
> 1.12.x and 1.13.x lines are complete (the 1.12.x traits item was re-scoped to the
> transport seam: CHANGELOG [1.12.3]). History is in the CHANGELOG.

## Context (post-fold)

sandhi folded into Cyrius stdlib at **v5.7.0 / sandhi 1.0.0**
([ADR 0002](../adr/0002-clean-break-fold-at-cyrius-v5-7-0.md)) and is in
**post-fold maintenance**: patches land here first, `dist/sandhi.cyr` is
regenerated, and a small cyrius-side slot refreshes `lib/sandhi.cyr`. The public
surface is no longer frozen (ADR 0005's freeze applied only 0.9.2 → 1.0.0). Pin
is currently **cyrius 6.7.18** (since 1.14.0; the full trail is in `state.md`).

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

1.14.5 shipped six of the 1.14.1 audit's narrowed remainders, 1.14.6 the mDNS one and 1.14.7
the pooled servers' per-start records; 1.14.8 took the two consumer-filed items of 2026-12-06
(the JSON string contract, the RPC options residue). `run_async` cooperative I/O (S2-06) and the pooled
servers' handoff channel need stdlib verbs and are under *Blocked on another repo*: a blocked
item takes no number here and lands on whatever line is open once its verb ships. The finding
ids are the CHANGELOG [1.14.1] ones.

- **1.14.10 — The shared bind row runs on macOS** (`tests/discovery.tcyr`,
  `test_mdns_bind_shared`; provisional, may slip). The row (the QM receive socket binds
  beside a responder holding the port with SO_REUSEADDR only) is skipped on macOS because
  the 1.14.5 wildcard bind failed there beside such a holder. Since 1.14.6 the socket binds
  the group, which XNU allows beside a wildcard holder: the macOS CI job saw it bind beside
  one that shares nothing. So the row should pass there. Drop the skip once CI's arm64 job
  runs it green; a test change only (no macOS host to run it on before CI).
- **What else the 1.14.1 audit left open** (no patch yet: optional, or waiting on a stdlib
  verb, or held for a consumer ask).
  - **`programs/_policy_runtime_probe.cyr` has no libssl trust-store row** (S6-03; optional,
    moot at 2.0). The fail-closed refusal is covered offline by `tests/stream.tcyr`.
  - **A TLS handshake whose socket fails after lasting its timeout reads as a timeout**
    (`src/http/conn.cyr`, `_sandhi_conn_hs_err`; found by the 1.14.1 review, P3). With no
    `total_ms`, a native handshake that fails on its socket (`TLS_ERR_IO`) is
    `SANDHI_CONN_OPEN_TIMEOUT` / `SANDHI_ERR_TIMEOUT` once it has lasted the sooner of
    `read_ms` and `write_ms`. The TLS layer reports an expired `SO_RCVTIMEO` /
    `SO_SNDTIMEO` as `TLS_ERR_IO`, the same as a reset, so a slow handshake the peer then
    resets reads TIMEOUT, and with `write_ms` far below `read_ms` a reset or signal after
    `write_ms` does too. The no-deadline read and write check above has the same shape.
    Needs the TLS layer to report an expired socket timeout apart from a dead socket
    (stdlib ask 9).
  - **A TLS refusal behind a reset** (`src/http/conn.cyr`, `src/http/pool.cyr`; found by
    the 1.14.1 review, P3). When stdlib ask 12 lands, a TLS 1.3 client-certificate refusal
    whose server resets the connection before the request's write reads `SANDHI_ERR_TLS` too
    (today CONNECT, retried). The rest of this item shipped in 1.14.5: a failed TLS write is
    asked what failed, and the h2 promotion returns a TLS refusal at once.
  - **A manual h2 verb's timeout on a TLS connection you built reads as CONNECT**
    (`src/http/h2/conn.cyr`; found by the 1.14.1 review, P3). When the caller set the
    socket's own timeout and no `_auto` request has used the connection, sandhi does not
    know that timeout, so a TLS read or write it ends is `SANDHI_ERR_CONNECT` (1.14.0:
    PROTOCOL; plaintext: TIMEOUT). Needs a socket-timeout getter (stdlib ask 9), or a verb
    that tells sandhi the connection's timeouts (new surface: wait for a consumer ask).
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

- **1.15.0 — CONNECT / proxy tunneling** (`src/http/conn.cyr` open path +
  `src/http/client.cyr`): `CONNECT host:port` → 200 → opaque tunnel, then TLS to the
  origin over it, with SNI for the origin. Start with an explicit proxy option and
  basic `Proxy-Authorization`; environment variables and no-proxy lists only if a
  deployment needs them.
  [Proposal](proposals/2026-06-23-connect-proxy-tunneling.md).
- **Cookie jar** (new `src/http/` module + redirect-follow in `src/http/client.cyr`):
  capture `Set-Cookie`, attach matching `Cookie` per origin and path, honour
  `Domain` / `Path` / `Secure` / `Max-Age`, and thread the jar through redirects.
  Host-only cookies first: the public-suffix list and `SameSite` policy are the
  regret-magnets the proposal names, and they need a real cookie-session API to
  shape them. [Proposal](proposals/2026-06-23-cookie-jar.md).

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

- **Stdlib asks from the 1.14.1 audit** ([`issues/2026-12-07-stdlib-asks-from-the-1-14-1-audit.md`](issues/2026-12-07-stdlib-asks-from-the-1-14-1-audit.md)).
  Sixteen stdlib verbs sandhi must not reimplement: a DNS lookup with a deadline on Windows
  (`total_ms` does not bound DNS there, S4-25); `net_conf_scan` / `net_is_localhost` public,
  with an IPv6 nameserver mode, and an IPv6 text parser (sandhi calls the private scanners
  and carries its own IPv6 scan and parser meanwhile); a timed lock or trylock (the h2
  shared-conn wait then blocks instead of polling); an allocation-failure hook for
  `fl_alloc` and `vec` (gives S5-19(b) a regression row); an atomic `thread_local_alloc`; an
  inactivity timeout for native TLS I/O beside its deadline (so `read_ms` / `write_ms` also
  apply over TLS when `total_ms` is set); a `sock_bind` that allocates nothing (16 B per
  bind today); an arena that can give its memory back (sandhi keeps idle serve-loop
  arenas on a reuse list meanwhile); getters for a socket's `SO_RCVTIMEO` /
  `SO_SNDTIMEO` (so the public conn helpers and the manual h2 verbs can bound an EINTR retry
  or classify a timeout they did not arm); native TLS reads and writes, and a non-blocking
  connect, that retry a call a signal interrupts (today one fails the session, the TLS
  handshake included: an HTTPS request with `read_ms` and no `total_ms` fails CONNECT when
  the process is stopped and continued, and a connect a signal handler interrupts fails
  CONNECT); a hashmap lookup
  that returns the stored key (the h2 pool calls the private `_map_lookup` meanwhile); and a
  TLS write that fails without losing the alert the peer sent before resetting (a TLS 1.3
  client-certificate refusal then reads TLS, not CONNECT); a park with a deadline in
  `lib/async.cyr` (ask 13, below); a public `sendto` on every target (ask 14, below); a
  channel that can be freed (ask 15, below); and a detached thread on macOS that keeps nothing
  once it exits (ask 16, below). Each is filed as its own issue in cyrius's
  `docs/development/issues/` (2026-12-08; ask 15 joins pravash's `chan_free` issue of 2026-11-13),
  named under each ask in the doc. Each takes a patch on the open line once its cyrius release
  ships.
- **`run_async` cooperative per-connection I/O** (`src/server/mod.cyr`; audit S2-06, P2;
  stdlib ask 13). Each connection's budget starts at accept (1.14.1), so a batch of slow
  clients costs about one `request_ms`, not one each; but reads and writes still block inside
  the batch, so one slow client holds the loop for up to `request_ms` (a refused one for the
  1 s drain, one that does not read its response for `idle_ms`). The fix parks each
  connection's non-blocking request read, refusal writes and drain on the runtime with its own
  `idle_ms` / `request_ms` timer. lib/async at 6.7.18 has no such timer: a parked task wakes
  only when its fd fires, `async_with_timeout` retires its task and spawns a sentinel per call
  (so an inactivity timer re-armed per read grows the batch), an `async_interval` tick delays
  the batch's end by up to a period, and on Windows and agnos a task cannot park on a socket at
  all. Takes a patch on the open line once a cyrius release has a park with a deadline;
  Windows and agnos keep the blocking path until their peers can park.
- **The Windows mDNS lookup without 5353** (`src/discovery/local.cyr`; stdlib ask 14). Since
  1.14.6 the default mDNS resolver sends a one-shot query from an ephemeral port, except on
  Windows, where lib/net has no `sendto`: there it keeps the QU query from 5353, so a unicast
  datagram meant for the host's responder can reach the lookup's socket, and two lookups at
  once share the port and one can miss the other's answer. Takes a patch on the open line once
  a cyrius release has `sock_sendto` on Windows (and sandhi then drops `sys_sendto` and the
  private `_net_sa4_fill` it uses on Linux and macOS).
- **A pooled start's handoff channel, and macOS's per-worker thread leftovers**
  (`src/server/mod.cyr`; stdlib asks 15 and 16). Since 1.14.7 a pooled start frees its own
  records when the last of its threads lets go of them, but it keeps lib/thread's channel
  (no `chan_free`: 1,120 B at the default backlog of 128) and, with every start, lib/net's
  16-byte sockaddr (ask 7). On macOS each worker it starts also keeps lib/thread's control
  block after it exits, and on arm64 its pthread stack. Takes a patch on the open line once a
  cyrius release has `chan_free` (sandhi frees the channel in `_sandhi_pool_rec_release`); the
  macOS part needs no sandhi change.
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
  the same patch (as the 1.2.8 sandhi → rpc split did). The suite is 1,066
  assertions on Linux at 1.13.2.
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
- **Server-only use drags the whole client + h2 + hpack + tls `.bss`** — a
  server-only consumer still links ~400 KB of static h2/hpack/tls tables
  (`CYRIUS_DCE=1` NOPs the code but keeps the `.bss`). This is a **cyrius**
  toolchain lib-packaging / DCE-`.bss`-reclaim concern, not sandhi's: sandhi is one
  composed library, and splitting it into server-only/client-only sub-libs would be
  sandhi inventing packaging the toolchain owns. Closed won't-fix here so it doesn't
  drift back in as a sandhi slot. pramana met the same thing as cyrius's 128 KiB
  static-data advisory
  ([`issues/2026-11-17-static-data-fills-the-compilers-advisory.md`](issues/2026-11-17-static-data-fills-the-compilers-advisory.md),
  routed upstream at 1.14.0): on 6.7.18 an empty program with sandhi's stdlib leaves
  has 123,872 B of `.bss`, `lib/tls.cyr` 114,176 B of it (sigil 108,416 B), and a
  sandhi call adds 3,120 B.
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
