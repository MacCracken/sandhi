# sandhi — Current State

> Refreshed every release. CLAUDE.md is preferences/process/procedures (durable); this file is **state** (volatile). Add release-hook wiring when the repo's release workflow lands.

## Version

**1.15.0** — 2027-01-01. **A cookie jar, voyager's three filings, and the pin → cyrius 6.8.8.** The 1.15.x line opens (client
egress). The bundles need cyrius 6.8.8 now (6.7.22 before). Nothing changes for a program that sets none of the new options.
- **The jar** (`src/http/cookie.cyr`, RFC 10025, [ADR 0006](../adr/0006-the-cookie-jar.md), [guide](../guides/cookies.md)): 26 public
  functions. It joins at the redirect's hop (`_sandhi_hop_send_a`, `_sandhi_hop_after_a` in `client.cyr`), in the download's two
  places and in the stream's head, through three function words that `sandhi_cookie_jar_new` sets. A TLS session is keyed by the
  jar's number, not by its line.
- **The filings:** `sandhi_http_url`; `sandhi_http_options_content_decoder` and `_post_redirect_get`; names on AGNOS by the stdlib's
  lookup; `sandhi_tls_policy_new_min_version`, `sandhi_http_tls_error` / `_alert` / `_version`, `sandhi_conn_tls_version`.
- **One redirect rule** for the three followers, `_sandhi_hop_next_a`, and one cell for a hop.
- **Struct sizes:** response 56 → 88, stream result 56 → 88, download result 32 → 88, options 96 → 152, conn 64 → 72, request
  context 80 → 128.
- **Counts:** **9,199 assertions** in thirteen suites on Linux (`answer` and `cookie` are new), the same plain and in cyrius's
  optimized build, which CI runs now; 18 fuzz harnesses (`content_coding`, `redirect` and `cookie` are new).
- **Not run:** a booted AGNOS (its lookup ran on cyrius's fake kernel), and macOS, Windows and ARM hardware before CI.
- **dist:** all five bundles regenerated; each `.deps` changed.
- **Next on the line:** CONNECT.
- Not yet re-vendored into a cyrius release; 6.8.9 is to take it.

**1.14.16** — 2026-12-29. **Pin → cyrius 6.8.6.** No source line changed but the version's, no new public verb. The bundles
still need cyrius 6.7.22 or later.
- **Documents:** in the poison mode a TLS connection opened with no thread started outlives an `alloc_reset()` from cyrius
  6.8.5 on (the guide and 1.14.15's entry said the opposite). `write_ms` over TLS under `total_ms` was built and not taken:
  right on Linux, wrong under wine, not run on Windows or macOS (roadmap, 1.14.x).
- **Counts:** **6,298 assertions** on Linux, as at 1.14.15; 6,299 with `CYRIUS_POISON`, and nine rows left out by name.
- **dist:** all five bundles regenerated.
- **Next on the line:** nothing numbered; maintenance and consumer asks.
- Not yet re-vendored into a cyrius release.

**1.14.15** — 2026-12-27. **sandhi works in cyrius 6.8.5's poison mode** (`CYRIUS_POISON`, `cyrius fuzz --poison`). No pin
change (6.8.4), no new public verb; a build without the flag is the same, byte for byte. The bundles still need cyrius 6.7.22
or later.
- **What changed:** that mode closes the pages an `alloc_reset()` leaves. `_sandhi_kept_forget`, by which the two lists of
  arenas learn of a reset once a thread has started, read a mark in them: SIGSEGV at the next TLS connection or serve loop.
  Under the flag each list's cell holds `lib/poison.cyr`'s count of the resets (`_poison_gen`), + 1. CI runs the `alloc` suite
  once in that mode.
- **What reads memory a reset took back:** no other list or table of sandhi's own. The ALPN list, the HPACK tables, the session
  cache, the RPC table and the mutexes are freelist blocks; a pool's memory is its allocator's.
- **TLS connections, open or idle in a pool, are the program's to close before a reset** (`docs/guides/connection-pool.md`). Once
  a thread has started they are heap memory, whatever the pool's allocator, and their next use reads them, the pool's next take
  too. In the poison mode this holds without a thread as well, but only through cyrius 6.8.4: that mode gave an arena its
  blocks from the global heap (corrected at 1.14.16).
- **Counts:** **6,298 assertions** on Linux, as at 1.14.14; 6,299 with the flag, and nine rows left out by name, in six lines.
- **dist:** all five bundles regenerated.
- Re-vendored by cyrius 6.8.5.

**1.14.14** — 2026-12-26. **Three repairs of the server, filed by yeo-cy-test: a TLS server that cannot use its
certificate or key does not start; a 405 has `Allow` and HEAD a sender; a limit on the time a client may take
over its answer.** Pin → cyrius 6.8.4. Six new public verbs. The bundles still need cyrius 6.7.22 or later.
- **What changed:** `run_tls` and `run_pooled_tls` try the pair before the socket is made
  (`_sandhi_server_tls_start_check`) and return 1 with `SANDHI_SERVER_FAIL_CONFIG`; both routers' 405 names the
  path's methods, and a 405 or 404 the request arena cannot hold is 500; `sandhi_server_send_head{,_a,_c,_c_a}`;
  `sandhi_server_options_answer_ms` (and its getter), off by default, bounds each write of an answer in every loop.
- **⚠ For consumers:** a TLS server with a PEM certificate, a chain, or another certificate's key returns 1 now; it
  served nobody before. Without `answer_ms` a client that reads slowly still holds its worker.
- **Struct:** `SANDHI_SERVER_OPT_STRUCT_SIZE` 120 → 128, `SANDHI_CONN_SIZE` 40 → 48, `SANDHI_POOL_WORKER_ARG_SIZE` 80 → 88,
  `SANDHI_POOL_TLS_WORKER_ARG_SIZE` 112 → 120.
- **Counts:** **6,298 assertions** on Linux (server 437, clock 32); 6,210 on macOS arm64 and Intel, 6,297 on aarch64
  Linux and on riscv64 Linux, 6,119 on Windows 11, 6,123 under wine.
- **dist:** all five bundles regenerated.
- **Next on the line:** nothing numbered; maintenance and consumer asks.
- Not yet re-vendored into a cyrius release.

**1.14.13** — 2026-12-25. **Every wait ends on a host whose clock cannot be read; `run_async` outlasts a
process with no descriptors; a pool can be ended.** Pin → cyrius 6.8.3. One new public verb,
`sandhi_http_pool_free` (agnosai). The bundles still need cyrius 6.7.22 or later.
- **What changed:** where `clock_now_ms()` is 0 a wait ends with the kernel's own timed wait, and one a
  signal ended goes on for half its time (`_sandhi_wait_blind`); `run_async` asks for
  its next runtime again, 1 to 250 ms apart, until there is a descriptor, a stop, or an arena that
  refused; `sandhi_http_pool_free` closes a pool and gives back all it made; an HPACK table's lists go
  back when it is retired.
- **⚠ For consumers:** a silent client of `run_async` on a host with no readable clock is let go only with
  cyrius 6.8.4's `lib/async.cyr`, not with this pin.
- **Struct:** `SANDHI_HPACK_TABLE_STRUCT_SIZE` 48 → 72.
- **Counts:** **6,172 assertions** on Linux (alloc 677, server 314, the new `clock` 29); 6,088 on macOS
  arm64 and Intel, 6,172 on aarch64 Linux and on riscv64 Linux (the first pin that builds sandhi
  there), 6,012 on Windows 11, 6,016 under wine.
- **dist:** all five bundles regenerated.
- **Next on the line:** nothing numbered; maintenance and consumer asks.
- Re-vendored by cyrius 6.8.4.

**1.14.12** — 2026-12-23. **HTTP/1.1 round trips (filed by hoosh): streams on the pool, `TCP_NODELAY`,
and whether a failure was a reused connection's.** Pin → cyrius 6.8.1. One new public verb,
`sandhi_http_err_reused`. The bundles still need cyrius 6.7.22 or later.
- **What changed:** a stream takes its connection from the pool in its options and gives it back once
  its body has ended as its framing says, trailers read, by the buffered verbs' own two rules
  (`_sandhi_pool_settle`, `_sandhi_pool_resend_ok`); every connection the client opens has
  `TCP_NODELAY`; a response, a stream result and an `_auto` answer on h2 say when they failed on a
  reused connection before any byte came; a stream's HEAD has no body.
- **Measured** (20 ms of delay each way): a new POST 120 → 80 ms, over TLS 207 → 126; a pooled one
  121 → 40; a stream on a pool 120 → 40, over TLS 207 → 40.
- **Struct:** `SANDHI_RESP_STRUCT_SIZE` 48 → 56; `SANDHI_STREAM_RESULT_SIZE` 32 → 56.
- **Upstream:** cyrius 6.8.1 fixed both things reported at 1.14.11. The system roots survive
  `alloc_reset()` now, with nothing to do here; `write_ms` over TLS under `total_ms` can be adopted
  (roadmap, 1.14.x).
- **Counts:** **6,104 assertions** on Linux (client 720, h2_live 293, stream 626); 6,054 on macOS
  arm64 and Intel, 6,104 on aarch64 Linux, 5,978 on Windows 11, 5,982 under wine; 15/15 fuzz plain and
  `--poison=ab`.
- **dist:** all five bundles regenerated.
- **Next on the line:** nothing numbered; maintenance and consumer asks.
- Re-vendored by cyrius 6.8.2.

**1.14.11** — 2026-12-22. **Pin → cyrius 6.8.0; the sixteen stdlib asks close; a review of the fold
is repaired.** No public name added or removed. The bundles need cyrius 6.7.22 or later.
- **What changed:** `read_ms` bounds an HTTPS peer's silence under `total_ms`; a native TLS failure is
  named by the TLS layer, not by elapsed time; `run_async` parks each connection, so a slow client
  holds only its own (S2-06); a pooled h2 conn closed while idle takes no request, and the pool's
  idle timeout reaches h2 conns; a TLS conn holding bytes past its response is not pooled; an MCP
  call's event stream is watched in linear time; HEAD stays HEAD across a 303; a pooled start frees
  its channel; what sandhi keeps for the life of the process survives `alloc_reset()` and a dropped
  `alloc_push` scope (yantra's filing), and a pool may be used inside scopes; the smaller client, server, resolver and daimon repairs are
  in the CHANGELOG.
- **Struct:** `SANDHI_H2_CONN_STRUCT_SIZE` 200 → 208; `SANDHI_HPACK_TABLE_STRUCT_SIZE` 40 → 48;
  `SANDHI_POOL_REC_SLOTS` 16 → 24; an async slot (`_SANDHI_ASYNC_ARG_SIZE`) 64 → 152.
- **Upstream:** all sixteen asks shipped (6.7.19 – 6.7.22): ten adopted, five need no change, one not
  adopted. New: a TLS write's idle timeout ends a write whose peer is reading (reported to cyrius
  2026-12-22), so `write_ms` still does nothing over TLS under `total_ms`; and `lib/tls`'s system
  roots do not survive `alloc_reset()` once a thread has started (likewise reported).
- **Counts:** **5,715 assertions** on Linux (server 309, client 710, h2_live 275, sandhi 1,137, h2
  1,798, alloc 643, discovery 77); 5,664 on macOS arm64 and Intel, 5,714 on aarch64 Linux, 5,588 on
  Windows 11, 5,592 under wine;
  15/15 fuzz plain and `--poison=ab`.
- **dist:** all five bundles regenerated; `io` leaves the `rpc` and `discovery` `.deps`.
- **Next on the line:** nothing numbered; maintenance and consumer asks.
- Re-vendored by cyrius 6.8.1.

**1.14.10** — 2026-12-14. **The async server's task-size comment, per cyrius version.** No pin
change (6.7.18), no new public verb; the code, the public API and the bundles' Requires are
unchanged.
- **What changed:** `_sandhi_server_async_arena_size`'s comment said a task is 64 bytes on Linux
  and macOS, 56 on Windows and 48 on agnos — true through cyrius 6.7.20; cyrius 6.7.21's park with
  a deadline grows `TASK_SIZE` to 80 on Linux, cx and macOS and 88 on Windows (agnos stays 48).
  The function reads `TASK_SIZE` and `RT_SIZE`, so the arena already follows; only the comment was
  stale. Found by cyrius 6.7.21's docs pass.
- ⛔ **Tag only after cyrius 6.7.21 is out:** the comment states 6.7.21's sizes, and 6.7.21 folds
  this release.
- **Next on the line:** 1.14.11 the shared bind row on macOS (provisional; a test change).
- **Counts:** unchanged from 1.14.9 — **5,559 assertions** on Linux; 15/15 fuzz.
- **dist:** all five bundles regenerated (the version header; the comment in sandhi.cyr and
  sandhi-server.cyr); `.deps` leaf sets unchanged.
- Re-vendored by cyrius 6.7.21.

**1.14.9** — 2026-12-12. **Two fixes found by cyrius 6.7.19.** No pin change (6.7.18), no new
public verb.
- **What changed:** the download sink asks for at most 1 GiB per write (`_sandhi_dl_rw_chunk`, as
  cyrius's `lib/io.cyr` does since 6.7.19): macOS refuses a count over INT_MAX and Windows'
  WriteFile takes a 32-bit count, so a 2^32 request wrapped to 0 and the download failed. The fuzz
  driver records each case in a file both processes hold where no shared page maps (cx, agnos),
  so the digest and a failing case's number are real, and a case that exits 0 is no longer a pass
  (cyrius 6.7.19's fix of its own copy, ported).
- **Filed in cyrius:** both items (2026-12-11).
- **Next on the line:** 1.14.10 the shared bind row on macOS (provisional; a test change).
- **Counts:** **5,559 assertions** on Linux (client 662, +4: 4096 bytes, exactly 1 GiB,
  INT_MAX + 1 and 2^32); 15/15 fuzz natively.
- **dist:** all five bundles regenerated; `.deps` leaf sets unchanged.
- Re-vendored by cyrius 6.7.20.

**1.14.8** — 2026-12-11. **A JSON string comes back decoded, and PUT and DELETE take options.**
No pin change (6.7.18). New public verbs: `sandhi_json_get_raw(_a)`, `sandhi_http_put_opts(_a)`,
`sandhi_http_delete_opts(_a)`.
- **What changed:** `sandhi_json_get_string(_a)` decodes a JSON string (escapes, `\u` and
  surrogate pairs as UTF-8), answers 0 for `null` and refuses an invalid escape (0); other
  values keep their JSON text (the maintainer's decision D8, 2026-12-11). `sandhi_json_get_int`
  reads `true` as 1. The old raw token is `sandhi_json_get_raw`. PUT and DELETE take options;
  every `sandhi_wd_*` / `sandhi_ap_*` verb, `sandhi_wd_delete_session` included, is shown to take
  its endpoint's registered options (the issue's repro ends TIMEOUT at the bound). Nothing
  bounds a call that has none (no new default).
- **Filed by a consumer, in cyrius:** both items (yantra, 2026-12-06). They reach consumers only
  when a cyrius release re-vendors `lib/sandhi.cyr`.
- **Measured:** the `_a` RPC verbs keep 0 B of the global heap a call through a reset arena, with
  and without registered options, a pool, a timeout or a refused connect (1.14.7 and 1.14.8 alike;
  the issue's 1.13.7 figures were ~266 KB an eval, ~808 KB a click).
- **Next on the line:** 1.14.9 the shared bind row on macOS (provisional; a test change).
- **Counts:** **5,555 assertions** on Linux (rpc 500, client 658); 5,454 under wine, 5,554 as
  aarch64 under qemu (client's TLS timing rows flaky there under host load: 2 of 5 runs clean);
  15/15 fuzz plain and `--poison=ab`.
- **dist:** all five bundles regenerated (idempotent); `.deps` leaf sets unchanged.
- Not yet re-vendored into a cyrius release.

**1.14.7** — 2026-12-08. **A pooled server's start no longer keeps its records.** No pin change
(6.7.18), no new public verb.
- **What changed:** a pooled start's start-up slots, worker arguments and peer table are one
  lib/freelist block, freed by the last of its threads to let go of it, so a stop still waits for
  no worker; the accept state is on the stack; peer tables lock one shared mutex and are freed
  with their loop, `run_async`'s too. A 16-worker, backlog-128 pool with a per-peer cap keeps
  1,136 B a start (the channel and lib/net's sockaddr), down from 4,792 B.
- **Struct:** `SANDHI_POOL_WORKER_ARG_SIZE` 72 → 80, `SANDHI_POOL_TLS_WORKER_ARG_SIZE`
  104 → 112.
- **Blocked:** freeing the channel needs `chan_free` (stdlib ask 15); on macOS a detached worker
  keeps lib/thread's control block, and on arm64 its pthread stack (ask 16). All sixteen stdlib asks
  are filed as cyrius issues (2026-12-08; through then none of 1–14 had been).
- **Next on the line:** 1.14.8 the shared bind row on macOS (provisional; a test change).
- **Counts:** **5,436 assertions** on Linux (server 284); 5,335 under wine, 5,435 as aarch64 under
  qemu; 15/15 fuzz plain and `--poison=ab`.
- **dist:** all five bundles regenerated (idempotent); `.deps` leaf sets unchanged.
- Not yet re-vendored into a cyrius release.

**1.14.6** — 2026-12-08. **mDNS lookups no longer bind 5353 beside the host's responder.** No
pin change (6.7.18), no new public verb.
- **What changed:** the default mDNS resolver sends an RFC 6762 §5.1 one-shot query from an
  ephemeral port (random ID, matched) and reads the legacy unicast answer on its own socket,
  instead of a QU query from two sockets bound to 5353 beside avahi / systemd-resolved; the
  QM resolver's receive socket binds the group address. Windows keeps the QU query (no
  `sendto` in its lib/net: stdlib ask 14). Measured against systemd-resolved 262 on the same
  host: the 1.14.5 queries missed the host's own name; the one-shot one answers it.
- **Roadmap:** `run_async` cooperative I/O (S2-06) took no number: it needs a park with a
  deadline (stdlib ask 13) and is under *Blocked on another repo*. A blocked item never holds
  a version (the maintainer's call).
- **Next on the line:** 1.14.7 pooled servers' per-start records, 1.14.8 the shared bind row
  on macOS (provisional; a test change, skipped there since the 1.14.5 wildcard bind).
- **Counts:** **5,422 assertions** on Linux (discovery 73); 5,321 under wine, 5,421 as
  aarch64 under qemu; 15/15 fuzz plain and `--poison=ab`.
- **dist:** all five bundles regenerated (idempotent); `.deps` leaf sets unchanged.
- Not yet re-vendored into a cyrius release.

**1.14.5** — 2026-12-08. **Six remainders of the 1.14.1 audit.** No pin change (6.7.18), no
new public verb.
- **What changed:** a failed TLS read or write under `total_ms` takes the TLS layer's verdict
  (TIMEOUT / CONNECT / TLS), not the elapsed time; a failed TLS write is asked what failed; an
  `_auto` promotion refused by TLS answers TLS at once (native); a pin no SPKI can match is
  refused before connecting; a unary MCP call returns at its response event however long the
  server keeps the stream open (the buffered reader watches a 2xx event stream for it); the
  pool deletes routes its sweep finds empty (keys and lists are freelist blocks).
- **Struct:** `SANDHI_REQCTX_SIZE` 72 → 80 (`+72 SSE_STOP`); the exchange cell 48 → 64.
- **Next on the line:** 1.14.6 `run_async` cooperative I/O, 1.14.7 mDNS one-shot queries,
  1.14.8 pooled servers' per-start records (the maintainer's call: one per patch).
- **Counts:** **5,416 assertions** on Linux (alloc 631, rpc 397, client 642); 5,319 under
  wine, 5,415 as aarch64 under qemu; 15/15 fuzz plain and `--poison=ab`.
- **dist:** all five bundles regenerated (idempotent); `.deps` leaf sets unchanged.
- Not yet re-vendored into a cyrius release.

**1.14.4** — 2026-12-07. **A caller's own TLS ALPN list, on a raw connection.** The 1.14.x
line's last proposal item. No pin change (6.7.18).
- **New public verbs:** `sandhi_conn_open_alpn_a`, `sandhi_conn_open_alpn`
  (`src/tls_policy/apply.cyr`): a TLS open advertising the caller's comma-separated list, with
  any TLS policy (or 0) and the fully-timed timeouts; the pick is
  `sandhi_conn_alpn_selected(conn)` (0: none, which the open does not fail on). The list is
  checked before connecting (each name 1-255 bytes, 255 on the wire) and advertised strictly;
  no session cache, no pool. sandhi's HTTP verbs keep their own lists.
- **Struct:** `SANDHI_REQCTX_SIZE` 64 → 72 (`+64 ALPN_LIST`).
- **Not fixed here:** `programs/_alpn_hook_probe.cyr`, a stdlib-only libssl probe, segfaults on
  the native default (as at 1.14.2); it goes with the libssl retirement (roadmap 2.0.0).
- **Counts:** **5,395 assertions** on Linux (client 631, +30); 5,299 under wine, 5,394 as
  aarch64 under qemu; 15/15 fuzz plain and `--poison=ab`.
- **dist:** all five bundles regenerated (idempotent); `.deps` leaf sets unchanged.
- Not yet re-vendored into a cyrius release.

**1.14.3** — 2026-12-07. **JSON Merge Patch (RFC 7396); JSON-RPC batch held.** No pin change
(6.7.18).
- **New public verbs:** `sandhi_json_merge_patch_a`, `sandhi_json_merge_patch`
  (`src/rpc/json.cyr`): text in, text out; both documents checked against the RFC 8259
  grammar (nesting at most 256, no repeated name in a walked object) or refused with 0; names
  compared decoded; result at most the inputs' lengths together plus 2.
- **Held:** JSON-RPC 2.0 batch, for a consumer ask (the maintainer's call): MCP removed
  batching in 2025-06-18 and its current transport takes a single request per POST.
- **Counts:** **5,365 assertions** on Linux (rpc 389, +60); **15/15 fuzz** plain and
  `--poison=ab` (new `fuzz/merge_patch.fcyr`). rpc under wine 375, as aarch64 389.
- **dist:** all five bundles regenerated (idempotent); the merge reaches the full, `-rpc` and
  `-discovery` bundles; `.deps` leaf sets unchanged.
- Not yet re-vendored into a cyrius release.

**1.14.2** — 2026-12-07. **The roadmap's quick items in one patch** (the maintainer's call).
No pin change (6.7.18), no new public verb. JSON-RPC batch moves to 1.14.3.
- **What changed:** the three items the 1.14.1 wrap-up left undone: an independent review of
  its last fix round and release text (one defect, RV-1: bytes a server put after a large
  response in its last TLS record answered the next pooled request; fixed, and five text
  errors corrected), a row for a body sent after a HEAD on a pooled TLS conn, and the forking
  suites' agnos build. Five narrowed 1.14.1 remainders: daimon register / deregister bounded at
  5 s; URL hosts checked as RFC 3986 reg-names; `sandhi_server_find_header` returns the RFC
  9110 field value; a redirect whose `Location` does not fit, and (found here) a URL that does
  not fit, are INTERNAL; h2 frame buffers that cannot grow are INTERNAL.
- **Not fixed here:** the other 1.14.5 remainders, unchanged.
- **Counts:** **5,305 assertions** on Linux (1,122 / 1,794 / 629 / 329 / 270 / 601 / 227 /
  265 / 67 / 1: sandhi, h2, alloc, rpc, server, client, h2_live, stream, discovery, raw
  include); 5,209 under wine, 5,304 as aarch64 under qemu; 14/14 fuzz plain and
  `--poison=ab`. Every suite also builds for
  agnos (CI does not build them there).
- **dist:** all five bundles regenerated (idempotent); `.deps` leaf sets unchanged.
- Not yet re-vendored into a cyrius release; consumers have none of it until one is.

**1.14.1** — 2026-12-07. **A P(-1) audit and repair sweep of the whole library**, plus the four
items 1.13.6 found. No pin change (6.7.18). JSON-RPC batch moves to 1.14.2.
- **What changed:** seven area auditors and three verifiers: 149 findings (27 P1, 53 P2,
  68 P3); every P1 and P2 fixed, or as far as sandhi can take it. The repairs were reviewed
  again in seven rounds, each finding reproduced and challenged by two independent verifiers
  (21, 8, 10, 8, 2, 2 and 3 more), all fixed; the last round's fixes were not reviewed again.
  Headlines: `total_ms` bounds every request phase (the `_auto` promotion, the shared h2
  wait, DNS, connect, the TLS handshake, each TLS read and write); no request is sent twice
  because its response did not fit; several servers per process; the server refuses malformed
  requests with 400 (Host, transfer codings, absolute-form routed); the RPC registry is
  thread-safe, matches equivalent endpoint spellings and fails closed; a TLS handshake or read
  that fails on its socket is CONNECT / TIMEOUT and a TLS refusal is TLS (native); pooled
  HTTPS conns closed while idle are not reused; DNS and mDNS survive signals.
- **New public verbs:** `sandhi_rpc_set_default_options`, `sandhi_server_ip4_str_a`.
- **Struct sizes:** `SANDHI_REQCTX_SIZE` 56 → 64, `SANDHI_POOL_STRUCT_SIZE` 56 → 64,
  `SANDHI_H2_CONN_STRUCT_SIZE` 144 → 200, `SANDHI_POOL_WORKER_ARG_SIZE` 48 → 72,
  `SANDHI_POOL_TLS_WORKER_ARG_SIZE` 80 → 104 (full list in the CHANGELOG).
- **Not fixed here:** twelve stdlib asks
  ([`issues/2026-12-07-stdlib-asks-from-the-1-14-1-audit.md`](issues/2026-12-07-stdlib-asks-from-the-1-14-1-audit.md));
  the narrowed remainders are roadmap 1.14.5.
- **Counts:** **5,238 assertions** on Linux (1,122 / 1,794 / 622 / 329 / 264 / 551 / 227 /
  265 / 63 / 1: sandhi, h2, alloc, rpc, server, client, h2_live, stream, discovery, raw
  include); 5,148 under wine, 5,237 as aarch64 under qemu; 14/14 fuzz plain and
  `--poison=ab`. Five new suites (server, client, h2_live, stream, discovery) and five new
  fuzz harnesses.
- **dist:** all five bundles regenerated (idempotent). `.deps` leaf sets: `-discovery` and
  `-rpc` gain `thread`; `-server` gains `sigil` and drops `vec`; `-tls` drops `vec`; the
  full bundle's set is unchanged.
- Not yet re-vendored into a cyrius release; consumers have none of it until one is.

**1.14.0** — 2026-12-07. **Pin → cyrius 6.7.18, and the eight sandhi defects consumers
filed 2026-11-02 – 11-17.** Opens the 1.14.x line (JSON-RPC batch moves to 1.14.1).
- **What changed:**
  - **TLS connections live in connection arenas of sandhi's own** (`tls_connect_alloc_in`),
    reset and reused at close; plaintext conns are freelist blocks. A conn owns its memory
    and a pooled one outlives the request that opened it. `SANDHI_CONN_STRUCT_SIZE` 40 → 64.
  - **`total_ms` bounds the DNS lookup, the TLS handshake and every read and write**
    (buffered, stream, download); a DNS reply waits at most 5 s.
  - **The buffered receive buffer grows** from 16 KiB to `max_response_bytes`; an over-cap
    response carries a message, and a declared Content-Length over the cap is refused at
    the header block.
  - **`_a` requests keep nothing on the global heap** (Host header, framing parse,
    `sockaddr`, the pool's route keys and idle records).
  - **Pool:** asked before DNS; a reused conn gets the request's timeouts; a closed
    plaintext conn is discarded at take; a reused conn that fails before its response is
    retried once (idempotent method, or nothing written).
  - **Server:** `idle_ms` bounds the request wait (408) and is the send timeout; new
    `sandhi_server_options_max_conns_per_peer` (pooled, pooled TLS, async; 503 / close);
    chunked request bodies decoded in place to Content-Length (`SANDHI_SERVER_ERR_MALFORMED`
    -5 → 400). `SANDHI_SERVER_OPT_STRUCT_SIZE` 112 → 120.
- **Why it mattered:** ~175 KB kept per HTTPS request (bote, hoosh); a dangling pooled conn
  after an arena reset (agnosai); a silent server held a `total_ms` request without limit
  (ushma, selah, agnosai); 256 MiB reserved per request at a 256 MiB cap (selah); 120–568 B
  kept per `_a` request (agnostic, agnosai, pramana); idle sockets held every pooled worker
  for 60 s (agnostic); chunked request bodies answered 501 (agnosai).
- **Not fixed here (routed upstream):** pramana's static-data advisory. The `.bss` is the
  stdlib's (`lib/tls.cyr` 114 KB, sigil 108 KB of it; sakshi 11 KB); sandhi adds 3 KB.
- **Pin:** `lib/` re-resolved from empty, **82 files**, the same set; sigil 3.13.13 →
  **3.13.15**, bayan 1.9.0 → **1.11.1**, sakshi 2.5.10 unchanged. No source change needed.
- **Counts:** **3,394 assertions** (1,113 / 1,716 / 501 / 63 / 1), 9/9 fuzz plain and under
  `--poison=ab`; all four suites also pass under wine (1,097 / 1,714 / 500 / 63) and as
  aarch64 under qemu. New CI gate `programs/_tls_client_heap_gate.cyr`. The `-tls`,
  `-server`, `-rpc` and `-discovery` `.deps` gain `freelist`.
- Not yet re-vendored into a cyrius release; every fix here was consumer-filed, so the
  consumers have none of it until one is.

**1.13.7** — 2026-10-23. **Security patch for cyrius 6.7.18's audit.** No pin change
(6.7.16), no new public verb.
- **CYRIUS-2026-0044 (P2):** the HPACK decoder refuses a Dynamic-Table-Size-Update above
  the 4096 it advertises, and an h2 response's decoded header list is bounded at 65,536
  octets (a 16 KiB block decoded into 135 MB on 1.13.6).
- **Also fixed:** HPACK integers past 2^32 − 1 overflow instead of wrapping negative; a
  header field holding a NUL is dropped instead of kept cut at the NUL; an HPACK string
  holding one is refused (RFC 9113 §8.2.1), so the h2 exchange fails.
- **Bounds-checked reads:** the header, HPACK and DNS parsers read a peer's bytes through
  fn-local `[u8]` slices (cyrius 6.7.18's D1); `slice` joins `[deps].stdlib` and three
  bundles' `.deps`.
- **Fuzz:** `hpack` / `headers` / `dns` are seeded mutation corpora (`fuzz/fz_driver.cyr`)
  that print a digest and name a failing case; CI runs every harness under
  `cyrius fuzz --poison=ab`.
- **Struct:** `SANDHI_HPACK_TABLE_STRUCT_SIZE` 32 → 40.
- **Counts:** **3,330 assertions** (1,077 / 1,716 / 473 / 63 / 1), 9/9 fuzz plain and
  under `--poison=ab`.
- Re-vendored at cyrius 6.7.18.

**1.13.6** — 2026-10-22. **Completes the 1.13.x line.** Every remaining item, at the
maintainer's request. No pin change (6.7.16), no new public verb.
- **What changed:**
  - **h2 flow control:** `WINDOW_UPDATE` both ways; fragmented, window-bounded request
    bodies.
  - **h2 headers and settings:** CONTINUATION for large header blocks; the peer's
    `MAX_HEADER_LIST_SIZE` enforced and `HEADER_TABLE_SIZE` applied to the encoder; padded
    / priority HEADERS stripped; push off; SETTINGS validated.
  - **h2 lifecycle:** a failed exchange retires and closes its conn, and the pool closes
    GOAWAY'd and replaced conns. Frames go out as one write with `TCP_NODELAY`. Frame reads
    stay in their buffers and refuse over-long frames.
  - **h2 timeouts:** the request's own on the `_auto` path.
  - **HPACK:** tables own their entries (freelist blocks), and the request side never
    indexes.
  - **Elsewhere:** redirect hops recompute their credential digest; the session cache
    builds keys in place; the fuzz harnesses draw from the LCG's high bits.
- **Why it mattered:**
  - Live, a pooled h2 conn served one 56 KB page and then stalled (9.1 s, four failures
    in five); now five in 660 ms.
  - The conn's decode table pointed into a reset arena (SIGSEGV on the next exchange).
  - Exchanges grew the global heap (19,568 B per ten; 1,436,160 B over 120 with response
    indexing); now 0.
  - Each exchange took about 78 ms on Nagle; now under 1.
- **Struct:** `SANDHI_H2_CONN_STRUCT_SIZE` 88 → 144.
- **Found, not fixed (four, at the end of roadmap 1.14.x):** graceful GOAWAY; the fixed h2
  response caps; the session cache's per-eviction memory; three fuzz harnesses' depth.
- **Counts:** **3,287 assertions** (1,066 / 1,691 / 466 / 63 / 1), 9/9 fuzz; all four suites
  also pass under wine and as aarch64 under qemu. The full `.deps` gains `freelist`; `-tls`
  drops `str`.
- Re-vendored at cyrius 6.7.17.

**1.13.5** — 2026-10-22. **The TLS session cache is safe under concurrent opens.** Sixth
patch on 1.13.x. No pin change (6.7.16), no new public verb.
- **What changed:** a `lib/sync.cyr` mutex, made on first use and published by a CAS
  (`_sandhi_session_cache_mutex`), held for each public verb's map, entry and counter work.
  The TLS open installs a cached session under it (`_sandhi_session_cache_install`, in place
  of `sandhi_session_cache_lookup` + `tls_set_session`), so no other thread can free the
  session before the ctx holds it. A store whose map cannot grow releases its entry and
  session.
- **Why it mattered:** four threads on the unlocked cache lost entries and hit counts, and a
  cache capped at 32 ended about 6,700 entries over its cap. On libssl that can mean a
  session freed twice or never.
- **Found, not fixed (roadmap 1.13.x, one new item):** every cache lookup and store keeps its
  160 B key on the global heap, about 320 B per TLS open with the cache on.
- **Counts:** **3,216 assertions** (1,066 / 1,691 / 395 / 63 / 1), 9/9 fuzz; all four suites
  also pass under wine and as aarch64 under qemu. `-tls` and `-server` `.deps` gain `sync`.
- Not yet re-vendored into a cyrius release.

**1.13.4** — 2026-10-22. **Pin → cyrius 6.7.16; the HPACK static and Huffman tables are
built once, even when threads make their first h2 request together.** Fifth patch on 1.13.x.
No new public verb.
- **What changed:** each table is one block, built in locals and published by one store
  after a fence (`_hpack_static_get`, `_hpack_huffman_get`), as 1.13.1 did for the ALPN
  lists. The static table is a flat 61-pair block. Both builders fail closed, so an exhausted
  global heap now fails an HPACK call (`sandhi_hpack_huffman_encoded_len` answers -1) instead
  of faulting.
- **Why it mattered:** four threads released together into first use saw a wrong table in
  586 – 596 of 600 thread-rounds, and the corrupt tables stayed for the life of the process,
  under every later h2 request on any connection. Separate pools did not help: the tables are
  process-wide.
- **Pin:** `lib/` re-resolved from empty, **82 files**, the same set; sigil 3.13.12 →
  **3.13.13**, sakshi 2.5.10 and bayan 1.9.0 unchanged. No source change was needed. 6.7.16
  refolds sandhi 1.13.3, and records CYRIUS-2026-0037 (P3) in the native TLS 1.3 server that
  sandhi's TLS server accepts through.
- **Counts:** **3,204 assertions** (1,066 / 1,691 / 383 / 63 / 1), 9/9 fuzz; all four suites
  also pass under wine (the new threaded row included) and as aarch64 under qemu.
- Not yet re-vendored into a cyrius release.

**1.13.3** — 2026-10-21. **One HTTP/2 connection may be used by several threads at once.**
Fourth patch on 1.13.x. No pin change (6.7.15), no new public verb.
- **What changed:** each h2 connection owns a `lib/sync.cyr` mutex
  (`SANDHI_H2_CONN_STRUCT_SIZE` 80 → 88), held by `sandhi_h2_request_a` from the send through
  the response read. `sandhi_http_pool_close_h2_conns` detaches each conn under its lock and
  clears its conn slot. The h2 and HPACK-table constructors fail closed.
- **Why it mattered:** four threads sharing a pooled h2 connection each failed their first
  exchange. After a close, a thread still holding the conn wrote its next request into
  whatever connection reused the descriptor (shown on Linux and Windows).
- **Found, not fixed (roadmap 1.13.x, five new items):**
  - h2 exchanges grow the global heap, about 4.3 KB each, arena or not;
  - frame reads write a NUL one byte past their buffer;
  - a failed exchange leaves its conn pooled mid-stream;
  - a conn evicted for GOAWAY is never closed;
  - each frame is two writes with no `TCP_NODELAY` (about 80 ms an exchange over loopback).
- **Counts:** **3,194 assertions** (1,066 / 1,691 / 373 / 63 / 1), 9/9 fuzz; all four suites
  also pass under wine (the shared-conn row included: Windows threads are real) and as
  aarch64 under qemu.
- Not yet re-vendored into a cyrius release.

**1.13.2** — 2026-10-21. **Pin → cyrius 6.7.15; a server's request framing no longer
allocates on the global heap.** Closes sit's 2026-10-20 filing. Third patch on 1.13.x. No
public surface change.
- **What changed:** `sandhi_server_content_length`, `_request_has_cl_te_conflict` and
  `_request_has_unsupported_te` read the header value in place (`_hsv_header_span` /
  `_hsv_span_at`) and allocate nothing. `find_header_a` copies through the same span.
- **Why it mattered:** through 1.13.1 every request with a body kept 16 B of the no-free
  global heap in every serve loop (8 B in the recv loop, 8 B in the CL+TE guard). An
  exhausted heap also made the guards read a header as absent.
- **Also:** a new differential fuzz harness, `fuzz/server_request.fcyr`, checks the reads
  against the 1.13.1 copies. All seven older harnesses (and one `tests/alloc.tcyr` row)
  wrote past an elements-sized local table; the tables are sized in bytes now.
- **Found, not fixed (roadmap 1.13.x, the line's last item):** the older harnesses' random
  bytes are rotations of one 256-byte LCG cycle.
- **Deps:** `lib/` re-resolved from empty, **82 files** (a `lib/unicode/` subtree of 7 new,
  via bayan 1.9.0); sigil 3.13.12 and sakshi 2.5.10 unchanged. 6.7.13 re-vendored sandhi
  1.13.1.
- **Counts:** **3,177 assertions** (1,066 / 1,691 / 356 / 63 / 1), 9/9 fuzz; all four suites
  also pass under wine (1,053 on Windows) and as aarch64 under qemu.
- Not yet re-vendored into a cyrius release. sit gets the fix only from the cyrius release
  that vendors 1.13.2, not from moving its pin to 6.7.15.

**1.13.1** — 2026-10-15. **The h2 ALPN offer, and the `_auto` dispatch's 0-RTT opt-in and
credential digest, live in each request's own context.** Second patch on 1.13.x. No pin
change (6.7.12), no public surface change.
- **What changed:** a `SANDHI_REQCTX_OFF_ALPN_H2` slot (`SANDHI_REQCTX_SIZE` 48 → 56) that
  the h2 promotion sets on its own context; `sandhi_http_request_auto_a` builds a seed
  context that every hop's context and the promotion's copy
  (`_sandhi_reqctx_new_seeded_a`). No dispatch path writes those three module globals
  now; they remain the `ctx == 0` fallback. The two ALPN lists are one buffer published
  by one fenced store (`_sandhi_alpn_wire_get`).
- **Why it mattered:** an open on another thread during a promotion offered h2 from an
  HTTP/1.1-only caller; two `_auto` dispatches read each other's 0-RTT opt-in and
  credential digest; an h2 open racing the first TLS open could get a null ALPN list.
  The promotion had also keyed its TLS session under no credentials since 1.10.7.
- **Found, not fixed (roadmap 1.13.x):** a pooled h2 conn stalls after about 64 KiB of
  responses (no `WINDOW_UPDATE`, no h2-side timeout; measured live), the HPACK / Huffman
  first-use build race, and the session cache's unlocked map.
- **Counts:** **3,159 assertions** (1,048 / 1,691 / 356 / 63 / 1); all four suites also
  pass under wine and as aarch64 under qemu. All five `.deps` sidecars gain `atomic`.
- Not yet re-vendored into a cyrius release.

**1.13.0** — 2026-10-15. **A client connection pool may be shared across threads.** Opens
the 1.13.x line. No pin change (6.7.12).
- **What changed:** each pool owns a `lib/sync.cyr` mutex (`SANDHI_POOL_STRUCT_SIZE`
  48 → 56), held for the map and vector work in take / put / has-idle / close and the h2
  helpers. Every connection close runs after it is released.
- **Why it mattered:** without it, four threads sharing a pool handed the same
  connection out twice (922 – 2,274 times in 20,000), lost some, and drove the idle
  count negative.
- **Still open (new 1.13.x item):** one HTTP/2 connection used by two threads at once is
  not serialised.
- **Counts:** **3,120 assertions** (1,012 / 1,691 / 353 / 63 / 1); all four suites
  also pass under wine and as aarch64 under qemu. The full, `rpc` and `discovery`
  `.deps` sidecars gain `sync`.
- Not yet re-vendored into a cyrius release.

**1.12.4** — 2026-10-15. **The client connection's transport is a trait**
(`SandhiClientTransport`); completes the 1.12.x line. No behaviour change, no pin change
(6.7.12).
- **What changed:** `sandhi_conn_send` / `_recv` / `_close` dispatch through it.
  `_sandhi_conn_transport(conn)` forms the transport from `kind` at each call, so the
  public 40-byte record and hand-built records (the suites build six) work unchanged.
  The server's `SandhiConn`, by contrast, stores its transport (1.12.3).
- **Counts:** **3,114 assertions** (1,006 / 1,691 / 353 / 63 / 1); new group
  `client/transport`. All four suites also pass under wine and as aarch64 under qemu.
- Not yet re-vendored into a cyrius release.

**1.12.3** — 2026-10-15. **The server's connection transport is a trait** (sandhi's first:
`SandhiServerTransport`). No behaviour change, no pin change (6.7.12).
- **What changed:** plain and TLS each implement `write` / `recv_request` over the
  `SandhiConn` record. The record carries a `dyn` after its unchanged 24-byte public
  prefix (`SANDHI_CONN_SIZE` 24 → 40), and the conn-aware write and request read call
  through it.
- **Re-scoped:** the 1.12.x traits item named the resolver and handler seams, which are
  public fn-pointer contracts. At the maintainer's choice it moved to the transport seam;
  the client side is 1.12.4.
- **Counts:** **3,104 assertions** (996 / 1,691 / 353 / 63 / 1); new group
  `server/transport`. All four suites also pass under wine (Windows) and, for the first
  time, as aarch64 binaries under qemu.
- Not yet re-vendored into a cyrius release.

**1.12.2** — 2026-10-15. **Private `: bool` predicates.** No behaviour change, no pin
change (6.7.12). The third item of the 1.12.x line.
- **What changed:** 36 private yes/no functions in 14 files return `bool`: the comparisons
  (`_streq_ci`, `_ieq`, `_eq` …), the `_is_` / `_has_` tests, and the other yes/no answers
  (the URL / SPKI / retry checks, the server's stop / poll / inline / wait tests). The
  compiler now checks each of their returns.
- **Kept `i64`:** `_sandhi_apply_hook`, a TLS hook returning a status (0 = ok).
- **Counts:** **3,089 assertions**, unchanged; 8/8 fuzz. Windows under wine: all four
  suites with no failure.
- Not yet re-vendored into a cyrius release.

**1.12.1** — 2026-10-15. **Private `const`.** No behaviour change, no pin change (6.7.12).
The second item of the 1.12.x line.
- **What changed:** 72 underscore-prefixed integer knobs that nothing writes or
  address-takes are `const` (86 declarations in 17 files, counting the per-target arms).
  They cover error and sentinel codes, the per-target errno and socket numbers, buffer
  caps, DNS and mDNS constants, h2 indices and struct sizes.
- **Kept as `var`:** 48 that are real mutable state, and 3 strings (one copy each,
  including the Huffman blob, which is a single literal by design).
- **Counts:** **3,089 assertions**, unchanged; 8/8 fuzz. Windows under wine: all four
  suites with no failure.
- Not yet re-vendored into a cyrius release.

**1.12.0** — 2026-10-15. **The `loop` / `break` sweep.** No behaviour change, no pin
change (6.7.12). Opens the 1.12.x line (cyrius 6.7.x language adoption).
- **`loop`:** all 20 `while (1 == 1)` loops in `src/` become `loop`.
- **`break`:** 18 of 19 flag-driven loops lose their flag (`break`, or `loop` where the
  flag was never set). In each, nothing ran after the flag was cleared, so `break` is exact.
- **Kept:** `h2/response.cyr`'s two-flag frame loop, a state machine whose `fail_kind` is the
  result.
- **Roadmap:** the 1.11.x section is removed. That line closed with 1.11.3's real-Windows
  CI run, which passed all four suites on `windows-2025`.
- **Counts:** **3,089 assertions**, unchanged; 8/8 fuzz. Windows under wine: all four suites
  with no failure.
- Not yet re-vendored into a cyrius release.

**1.11.3** — 2026-10-15. **The suite is portable to Windows, and CI runs the four suites on
`windows-2025`.** The Windows half of 1.11.2's intended scope. No library change, no pin
change (6.7.12).
- **Harness:** the rows cass failed at 1.10.9 now use portable calls. The `/dev/null` sinks
  become a loopback TCP pair (`_t_sock_pair`), `sys_read` on a socket becomes `sock_recv`,
  and the `/tmp` path becomes a working-directory file the row removes. The two live-peer
  rows move off AF_UNIX `socketpair`, so they run on Windows too.
- **CI:** `windows-build` (ubuntu-26.04) cross-builds the suites with `cyrius build --win`;
  `windows` (`windows-2025`) runs them natively.
- **Counts:** Linux unchanged (**3,089**). Under wine all four suites pass with no failure:
  `sandhi` 968, `h2` 1,691, `alloc` 353, `rpc` 63.
- **Real Windows:** the job's first run (the 1.11.3 push) passed all four suites on
  `windows-2025`.

**1.11.2** — 2026-10-15. **CI: two new gates, and current runners and actions.** No library
change, no pin change (6.7.12). The third item of the 1.11.x line.
- **`scripts/programs-compile-check.sh`:** every `programs/*.cyr` must build with no
  undefined-function warning (35 today, about two minutes). It catches the 1.10.0-style rot.
- **`scripts/surface-link-check.sh`:** `&fn` of every fn in `[lib].modules` (876) links under
  `CYRIUS_DCE=1`, and a negative control (a call to a nonexistent fn) must be refused.
- **Runners and actions:** `ubuntu-26.04` replaces `ubuntu-latest`. `macos-26` replaces
  the deprecated `macos-14`. The actions move to `checkout` v7, `upload-artifact` v7,
  `download-artifact` v8 and `action-gh-release` v3. The ELF-magic step uses `od`, not
  `xxd`.
- **Not yet run on GitHub:** the workflows run on the next push. Counts unchanged:
  **3,089 assertions**.

**1.11.1** — 2026-10-15. **The pooled servers wait for their workers to report ready.** No
pin change (6.7.12). The second item of the 1.11.x line.
- **The gap 1.11.0 left:** it counted `thread_create` successes, so a pool whose workers
  started and then all exited for lack of memory still accepted into a channel nothing
  read and hung. Each worker now stores READY or FAILED in its own 8-byte start-up slot,
  and the accept thread waits (bounded by `SANDHI_SERVER_POOL_START_MS`, 5 s) for every
  report before deciding: none ready fails with THREAD (no thread created) or ALLOC
  (threads started, none could allocate); fewer than `max_conns` logs the degraded WARN,
  now worded `not every worker started`.
- **Counts:** **3,089 assertions** (981 / 1,691 / 353 / 63 / 1), 8/8 fuzz. Windows build
  under wine: 959 of 962 (the 3 known harness rows).
- Not yet re-vendored into a cyrius release.

**1.11.0** — 2026-10-15. **The pooled servers check that their worker threads started.** No
pin change (6.7.12). The first item of the 1.11.x line.
- **No worker:** `run_pooled` / `run_pooled_tls` return 1 with the new step
  `SANDHI_SERVER_FAIL_THREAD`; through 1.10.11 they accepted connections and then hung.
- **Some workers:** the pool serves on them and logs one sakshi WARN
  (`worker pool degraded … started=n/max`), the policy decided 2026-10-15. A worker that
  exits at start-up for lack of memory logs a WARN too. These are the first log lines the
  server module writes outside the opt-in trace spans.
- **Bundles:** `dist/sandhi-server.deps` gains `sakshi` and `fmt` (14 → 16 leaves).
- **Counts:** **3,080 assertions** (972 / 1,691 / 353 / 63 / 1), 8/8 fuzz; new group
  `server/pool_startup`. Windows build under wine: 951 of 954 (the 3 known harness rows).
- Not yet re-vendored into a cyrius release.

**1.10.11** — 2026-10-15. **Windows accept errors are classified; `proposals/` replaces
`requests/`; the roadmap is organized by release line.** No pin change (6.7.12).
- **Server:** `lib/net.cyr` folds only WSAEWOULDBLOCK onto EAGAIN, so Windows accept errors
  reached the classifier as raw Winsock codes and took the Linux numbers: a closed listener
  (WSAENOTSOCK) backed off for about 48 s instead of failing at once. A Windows arm for the
  `_SANDHI_ERRNO_*` set fixes it, plus `_SANDHI_ERRNO_ECONNRESET` (retried) on every target.
  The `server/last_failure` ACCEPT row now runs on Windows, after a `sys_getsockname` check
  that the predicted handle is the loop's listener.
- **Verified under wine, not yet on cass:** the Windows test build passes 938 of 941 (the 3
  failures are the known `/dev/null` harness rows); with the arm deleted, 11 rows fail.
- **Docs:** `docs/proposals/` and `docs/development/requests/` merged into
  `docs/development/proposals/` (shipped ones in `archive/`). The roadmap runs 1.11.x – 2.0.x,
  with the four proposals scheduled at 1.14.x and 1.15.x.
- **Counts:** **3,066 assertions** (958 / 1,691 / 353 / 63 / 1), 8/8 fuzz.
- Not yet re-vendored into a cyrius release.

**1.10.10** — 2026-10-15. **Pin → cyrius 6.7.12; bote's 2026-10-15 server filing closed.**
`sandhi_server_run_opts` and `_run_async` left the listen socket open on a failed bind or
listen, one fd per failed start (bote's probe: next fd 4 → 9 over five starts). Both close it
now. New `sandhi_server_last_failure(opts, out_step, out_errno)` says why an entry point
returned 1: a `SANDHI_SERVER_FAIL_*` step plus the errno. It is recorded per server handle,
in the options struct (96 → 112 bytes), because the Linux main thread may have no
thread-local block. The pooled loops also close their channel when a worker argument fails to
allocate. The issue's optional sakshi line was declined.
- **Deps:** `lib/` re-resolved from empty, **75 files** (`math` new, via bayan 1.6.0); sigil
  **3.13.12**, sakshi **2.5.10**, bayan **1.6.0**.
- **Counts:** **3,055 assertions** (947 / 1,691 / 353 / 63 / 1), 8/8 fuzz; new group
  `server/last_failure`.
- **Roadmap:** a new Server section holds the Windows accept-errno gap and the unchecked
  `thread_create` in the pooled loops.
- Not yet re-vendored into a cyrius release. bote gets the fix only from the cyrius release
  that vendors 1.10.10, not from moving its pin to 6.7.12.

**1.10.9** — 2026-10-08. **Pin → cyrius 6.7.5 (W2 stdlib wave).** The pooled servers key on
the stdlib's `CHAN_BLOCKING`, so macOS (both arches) and Windows run them on worker threads
(new row `server/pool_parallel`). `run_async`'s stop-enabled idle wait is
`async_await_readable_ms`, so a connection arriving while idle is accepted at once
(`server/async_idle_wake`). The first run of the suites on real Windows (cass) found that a
stop flag never stopped a blocking serve loop there, because Winsock's `accept` ignores
`SO_RCVTIMEO`, as XNU's does. The armed listener is now polled on Windows as on macOS.
- **Cleanups:** `_sandhi_server_conn_blocking` and the duplicate `SANDHI_CONN_PLAIN/TLS`
  vars are gone, and the SIGPIPE and ALPN-ctx comments are current.
- **Gates:** `_server_tls_probe` [8] requires 0 B, and the libssl smoke CI step gates again.
- **Docs:** cyrius security ids are renumbered, and the 6.6.16 adoption file plus three
  issues are archived.
- **Counts:** **3,003 assertions** (895 / 1,691 / 353 / 63 / 1), 8/8 fuzz.
- **Verified on:** Linux, ecb and ach run all four suites and the TLS probe. On cass the h2,
  alloc and rpc suites pass and `sandhi.tcyr` passes 870 of 883; the 13 failures are
  harness-only and are on the roadmap.
- Re-vendored into cyrius 6.7.6.

**1.10.8** — 2026-10-06. **Pin → cyrius 6.6.18; `dist/` regenerated by its distlib.** No
source change. Every sidecar now names exactly the stdlib leaves the compile-verify proves the
bundle needs: `dist/sandhi.deps` 28 → 18 (drops `fs`, `args`, `process`, `atomic`, `tagged`,
`assert`, `regression`, `mmap`, `dynlib`, `fdlopen`, `http`, `ws`; gains `result`,
`thread_local`). Every bundle carries a compile-verified `# Requires` block, so
`include "dist/sandhi.cyr"` alone compiles — gated by the new
`tests/sandhi_raw_include.tcyr` (CI builds it `--no-deps`; the 1.10.7 bundle fails it). Re-vendored into cyrius 6.6.19.

**1.10.7** — 2026-10-04. **The P1 follow-ups from the 1.9.12 sweep, all closed.** No pin
change (6.6.15).
- **TLS policy (fail-open, P1).** The policy hook was a process-wide global, so a no-policy
  request on another thread ran under it and accepted a certificate its own verification
  rejects: 162–167 of 180 measured. It now lives in the per-call request context, and every
  internal open takes a context of its own.
- **Session cache.** Policied opens no longer use the TLS session cache, which let libssl +
  TLS 1.2 resumption skip a trust store or reuse a client identity.
- **Client framing.** A body shorter than its Content-Length is PROTOCOL, no longer OK. A
  `Connection: close` body keeps its NUL bytes (it was cut at the first one). HEAD, 204 and
  304 complete at the header block (they waited for the server to close).
- **Server.** New whole-request budget, `sandhi_server_options_request_ms` (default 60 s; 408).
  The pooled TLS server honours `req_arena`: HTTPS routing grew the heap 472 B/request.
- **macOS.** The pooled servers serve again: the stdlib's macOS channel is serial while arm64
  threads are real, so every worker exited at start-up. They now serve inline on any target
  without a real blocking channel (filed cyrius-side). Verified on ecb, where the suites and
  the TLS gate pass.
- **Verification.** **2,996 assertions** (889 / 1,691 / 353 / 63). `programs/_server_tls_probe.cyr`
  gains [5]–[8]. Every live gate passes online.
- **Fixtures.** The TLS fixtures were gitignored, so CI's TLS gates have been skipping; they
  are tracked from now. Re-vendored into cyrius 6.6.16.

**1.10.6** — 2026-10-04. **The SIGPIPE guard covers macOS; the one-shot response verbs report
their write results.** These are the two server items 1.10.5 left on the roadmap.
`_sandhi_server_ignore_sigpipe` now composes the stdlib's `signal_ignore` (BSD `sigaction` on
macOS) instead of a Linux-only raw `rt_sigaction`, so a client that disconnects no longer kills
a macOS server. `send_status` / `send_response` / `send_204` write through `sock_send_all` and
return 0 or the negative write result, as the chunked verbs have since 1.10.5. No pin change
(6.6.15). **2,945 assertions** (838 / 1,691 / 353 / 63), 8/8 fuzz. The new guard row runs in a
forked child, so a guard that fails is reported rather than killing the suite. Its macOS run is
CI's `macos-14` job: ecb and ach have no cyrius ≥ 6.6.13. All five dist bundles regenerated,
`.deps` unchanged. Reached consumers with 1.10.7's fold (cyrius 6.6.16).

**1.10.5** — 2026-10-04. **Two filed issues closed, and a lost-event defect found on the way;
pin 6.6.11 → 6.6.15.** `sandhi_http_stream` gains an idle turn for consumers relaying a quiet
upstream (`sandhi_http_options_idle_ms` / `_idle_cb`, hoosh), done as a readiness wait because
a shorter SO_RCVTIMEO permanently fails a native TLS ctx. The chunked stream path lost an SSE
event whose bytes arrived in two reads, and reserved a fresh 256 KiB buffer per read; both are
fixed. The chunked-response server verbs return their write results (`-EPIPE` once the client
has gone; agnostic / agnosai / bote). **2,935 assertions** (829 / 1,691 / 352 / 63), 8/8 fuzz,
new gate `programs/_stream_idle_gate.cyr` over real TLS (CI at a 100 ms unit, and once at the
issue's literal 15 s / 40 s figures), all five dist bundles regenerated, `.deps` unchanged,
aarch64 / AGNOS / Windows cross-builds clean. `cyrius.cyml` stripped to configuration (its
comment prose removed). `lib/` re-resolved from empty: **73** files (`tls_hostid` new); sigil
**3.13.9**, sakshi **2.5.6**, bayan **1.5.11**. Reached consumers with 1.10.7's fold (cyrius 6.6.16).

**1.10.4** — 2026-09-30. **Windows never reads a plantable `C:\etc\resolv.conf`
(CYRIUS-2026-0014); a stop-enabled server wakes on macOS; the suites run on macOS; pin
6.6.10 → 6.6.11.** On Windows the A lookup is now `net_resolve_ipv4` (getaddrinfo) and the AAAA lookup
answers 0. XNU's accept ignores `SO_RCVTIMEO`, so the serve loops poll a non-blocking listener there.
There is a new `macos-14` CI job, and the four suites were run once on ecb and ach.
**2,893 assertions** (787 / 1,691 / 352 / 63), all five dist bundles regenerated. Re-vendored
into cyrius 6.6.12.

**1.10.3** — 2026-09-29. **The DNS TXID fails closed when getrandom fails (cyrius's
entropy-fallback hardening item), pin 6.6.9 → 6.6.10.** The clock-ns TXID fallback in
`src/net/resolve.cyr` had been fixed only in cyrius's fold and came back at the next re-vendor; it is now fixed
here and re-vendored into cyrius 6.6.11. **2,883 assertions** (777 / 1,691 / 352 / 63),
8/8 fuzz, all five dist bundles regenerated and idempotent.

_(1.10.1 — 2026-09-27 — per-target EAGAIN + accept errnos, Windows v6 decline; 1.10.2 —
2026-09-28 — a stale agnos comment, pin 6.6.6 → 6.6.9. Detail in CHANGELOG.)_

**1.10.0** — 2026-09-23. **Toolchain 6.6.2 → 6.6.6, deps re-resolved to the 6.6.6
snapshot, issues sweep.** No library behaviour change and no public-surface change — the
only `src/` edit is a stale comment in `src/http/h2/conn.cyr`. **2,866 assertions**
(770 / 1,691 / 342 / 63), 8/8 fuzz, all six CI live gates green online, the three
network-probe gates skip cleanly offline, all five dist bundles regenerated and idempotent,
aarch64 + AGNOS cross-builds clean.

- **Deps** — `rm -rf lib && cyrius deps`: `lib/` **104 → 70** files, byte-identical to the
  snapshot. sigil 3.12.16 → **3.12.18**, sakshi 2.5.1 → **2.5.2**, bayan 1.5.5 → **1.5.6**.
- **sigil 3.12.18 calls stdlib `sys_uname`** (a new unreachable-undefined warning beside
  `random_bytes`; every `.deps` sidecar gains `sys`). **Proven unreachable from all 842
  sandhi fns** by a whole-surface DCE probe whose negative controls are refused.
- **Four verification gaps closed**: CI's lint / fmt / big-buffer globs never reached
  `src/http/h2/` (no `globstar`); smoke's link proof skipped `retry.cyr` + `download.cyr`;
  nine probes had not compiled since 1.2.5; and `version-bump.sh` wrote new CHANGELOG
  sections below 0.1.0 because `## [Unreleased]` sat on the last line.
- **Issues** — all five open docs re-verified, none closeable; the four consumer handoffs
  repaired for the post-fold world; two unindexed 1.7.0 archive docs indexed; the
  "until a re-vendor lands" caveats resolved (cyrius 6.5.6 / 6.5.37 carried those fixes).

_(1.9.16 — 2026-09-06 — migrated to cyrius 6.6.0's `Result`/`Option`/`Either` value form,
pin 6.5.35 → 6.6.0; 1.9.17 — 2026-09-12 — pin 6.6.0 → 6.6.2. Neither got an entry here;
detail in CHANGELOG.)_

**1.9.15** — 2026-08-27. **SSE: a read boundary could silently DROP a whole
event.** No pin change (cyrius 6.5.35). **2,866 assertions**, 8/8 fuzz. A
one-line behaviour change in `sandhi_sse_parse_a`; no signature changes.

`sandhi_sse_parse_a` is called repeatedly by the streaming read loop on a
growing buffer, and `remaining_out` tells that caller how many bytes it may
**drop**. The field context that accumulates an event's lines is created **per
call** and discarded on return — yet `consumed` advanced past every complete
line, including lines belonging to an event still being built. When a read
boundary fell after a field line but before the blank line ending the event, the
caller dropped those bytes and the next call began after them with an empty
context: it reached the blank line, found no fields, and dispatched **nothing**.
The event vanished with no error and nothing the caller could detect.

A field line arriving **with** its terminator but **without** its blank line is
exactly what a TCP read boundary produces, several times a minute on a busy
stream — so the loss was intermittent and depended only on where the split fell.

⭐ **Found downstream, twice over, before it was understood here.** An Anthropic
tool-call stream proxied through **hoosh** lost the `content_block_start` frame
carrying a tool call's `id` and `name` while its `input_json_delta` fragments
survived, so the consumer received **arguments belonging to a call with no
name**. **thoth** echoed that call into its conversation, where the provider
rejects a `tool_use` with an empty id and name — and every later request in that
conversation returned an empty completion. One dropped SSE frame bricked an
entire agent session, and the symptom surfaced many rounds after the cause. The
same loss also cut a call's `arguments` mid-JSON when the frame it took was an
`input_json_delta`.

A line is now consumed only when it left **no pending event state**, which keeps
comment-only keep-alive traffic draining (a comment sets no fields, so it is
consumed on sight and the caller's buffer cannot grow without bound) while a line
belonging to an open event stays put until its event is dispatched.

Six new assertions, all of which fail on 1.9.14 — including
`test_sse_stream_loop_no_event_lost`, which drives the parser the way the
streaming loop does (append chunk → parse → drop `remaining_out` → repeat) over
an Anthropic-shaped stream split at the worst place.

⚠ **Consumers do not get this by bumping a pin** — post-fold there is none. It
arrives when a cyrius release re-vendors `lib/sandhi.cyr` from `dist/sandhi.cyr`.
Every SSE-reading consumer is affected, because the loss is in the shared parser
rather than in any caller: **hoosh** (provider streaming), **thoth** (its own
gateway stream and, transitively, what hoosh forwards).

**1.9.14** — 2026-08-23. **Client resolve hook — closes bote's hostname SSRF
guard.** No pin change (cyrius 6.5.35). **2,851 assertions**, 8/8 fuzz, **nine**
live gates green. Purely additive: no existing signature changes, no behaviour
change without a hook installed.

Filed by **bote 3.3.7**, whose `web_fetch` ships as an MCP tool. bote has a
tested SSRF classifier but could only apply it to IP-literal URLs — for a
hostname the only available shape was **resolve-then-fetch**, two independent
resolutions with an attacker-controlled gap between them. That is a
DNS-rebinding hole wearing a guard's clothes, and bote was right to refuse to
ship it.

`sandhi_client_set_resolver(lookup_fn, ctx)` + `_clear_resolver` +
`_resolver_installed`. `lookup_fn(ctx, host, family) -> addr`, **0 to refuse** —
refusing is the load-bearing half. A refusal surfaces as `SANDHI_ERR_DISCOVERY`.

bote offered two shapes; sandhi took the **hook** rather than a pre-resolved
`sandhi_http_get_at`, because the hook makes the caveat bote flagged as *"easy to
miss and would silently defeat the whole fix"* impossible rather than merely
handled:

- **Per redirect hop, by construction** — `_sandhi_http_follow_a` re-enters the
  dispatch path and each hop resolves again. A pre-resolved entry point would
  have had to *disable* redirect-following to stay honest, since the vetted
  address is only valid for hop 1's host.
- **No bypass** — all four client paths (buffered, auto/h2, streaming, download)
  funnel through the same two private resolve functions; an address parameter
  would guard only the call sites that remembered to pass it.
- **Covers IP literals** — placed ahead of the `sandhi_net_parse_ipv4` fast
  path, so `http://169.254.169.254/` cannot slip past a name-only policy.

`Host:` / SNI were never at risk — both still derive from the URL. Process-wide
and config-shaped (install once at startup); a per-request hook would be a
security control with a hole in it.

Gated by `programs/_ssrf_resolver_gate.cyr` (CI), which forks a real server that
302s across hosts: the hook must vet **both** hops, and refusing hop 2 must stop
the request. Mutation-verified — removing the v4 hook makes the gate report
`hook saw first=0 second=0` and exit 3.

⚠ **bote does not get this by bumping a pin** — post-fold there is none. It
arrives when a cyrius release re-vendors `lib/sandhi.cyr` from `dist/sandhi.cyr`.

**1.9.13** — 2026-08-23. **Optimization sweep + the repair queue 1.9.12 left
behind.** No pin change (cyrius 6.5.35). **2,840 assertions**, 8/8 fuzz, all
eight live gates green.

Six repairs, four P1 — the findings whose adversarial verifiers were killed
mid-sweep at 1.9.12, re-verified by hand. Headline: a **third copy** of the
chunk-size cap, in `_sandhi_pool_chunked_complete` on the default client path,
where a wrapped-negative size walks past the bounds guard and puts the read
cursor at an attacker-chosen 64-bit offset — **the suite exits 139 without the
cap**. Also the h2 header encoder writing past a fixed 8 KiB buffer (2,597 bytes
clobbered by one oversized header, 6,196 by many medium ones), the HPACK table
installing a truncated rebuild with inflated accounting (20 entries → 16,
CUR_SIZE 788 vs an actual 603), `sandhi_http_pool_new_a` returning a pool with
null maps, six unchecked `str_builder_build_a` derefs on the server refusal path,
and h2 PING length validation.

**Two of the queue's own descriptions were wrong and were corrected in flight**
(both recorded in the CHANGELOG, not quietly amended): the pool item was
described from a probe with an off-by-one `body_start`, and the HPACK item
claimed a name/value misalignment that cannot occur. Both errors surfaced only
when the regression tests were written properly. A finding described from a probe
is worth exactly what the probe is worth.

**The benchmark harness never compiled.** `tests/sandhi.bcyr` called
`bench(name, fp, n)`, which is not in the stdlib API — so `cyrius bench` failed
at the compile step, and *that* is why roadmap Batch B never had the prof
evidence its own gate demands. With a working harness the evidence pointed at
header handling, not at any of the three parked Batch B candidates (Huffman
decode measures 535 ns, route match 183 ns — not where the time goes). Three
behaviour-preserving changes followed: the wire parser takes ownership of the
name/value it just allocated instead of letting the public adder copy both again,
`sandhi_headers_smuggle_dup` walks the list once rather than three times, and
framing does one Content-Length lookup rather than two.

| benchmark | before | after | |
|---|---|---|---|
| `headers_parse/6` | 2.436 µs | 1.753 µs | **−28.0%** |
| `response_parse/small` | 1.960 µs | 1.448 µs | **−26.1%** |
| `response_parse/12hdr` | 6.950 µs | 4.890 µs | **−29.6%** |
| `chunked_decode/2` | 1.378 µs | 1.205 µs | **−12.6%** |

Plus two fewer allocations per header, permanently, on an allocator that never
frees — resident memory for a long-lived server, not just time.

**1.9.12** — 2026-08-23. **P-1 audit / hardening / security sweep.** Full-codebase
pass weighted toward everything added since the last full sweep (1.4.12): the
server thread-pool + routing + server-TLS surface, `download.cyr`, the h2
auto-dispatch path, and the TLS-policy plumbing. **Eight defects fixed, seven
P1.** No pin change (stays cyrius 6.5.35). **1,308 assertions** (was 1,255;
sandhi 683 → 736), 8/8 fuzz, all live gates green. Every fix mutation-verified;
the two security fixes demonstrated live.

**The headline is demonstrated, not argued**: against a real host, with a
deliberately WRONG SPKI pin on the options, `sandhi_http_get_auto` returned
**HTTP 200**. `_sandhi_http_auto_once_a` passed `ctx = 0`, and the `ctx == 0`
fallback reads `_sandhi_tls_policy_pending` — a global that is declared, read,
and **never assigned anywhere in the tree**. So the whole `_auto` surface *and
every `_retry` verb* (retry routes through auto) silently dropped pinning, mTLS
and trust-store overrides. The 1.4.6 P1, fixed then only on the buffered path.
The gate that should have caught it drove `sandhi_http_get_opts` and nothing
else; it now carries `[D]`/`[E]` for the auto path, verified failing pre-fix.

The other seven:

| Defect | Shape |
|---|---|
| TLS policy could claim enforcement it wasn't doing | `_sandhi_tls_policy_dup_a` answers 0 on OOM **and for a NULL argument**; stored unchecked → FLAGS say PINNED, slot is 0, and every enforcement branch keys off the slot. Trust-store variant silently reverted a private-CA client to the **system** trust store |
| DNS label encoder heap overflow | bound checked *after* every store; a 2 KiB host clobbered **1,549 bytes past a 512-byte allocation**. Remotely reachable via a redirect `Location:` |
| Server `Content-Length` overflow | 20 digits wrapped negative → `need_body` negative → a headers-only request framed **COMPLETE** and dispatched |
| Chunk size 2³² read as the terminal chunk | streaming parser had no cap and packs size into the low 32 bits → body ends early, caller gets `SANDHI_OK` |
| Truncated download reported success | EOF branch returned OK ignoring the `clen` already in scope → **truncated file on disk, reported as a successful download** |
| OOM'd header vector crashed the parser | `sandhi_headers_parse_a`'s 0 fed into `vec_len(0)`; h2 has had this guard since 1.2.8, the three HTTP/1.1 paths never got it |
| A NULL result crashed the caller's first check | all 3 result constructors return 0 on OOM (including the **refusal** path), all 14 public accessors dereferenced it — `sandhi_http_err_kind(0)` *was* the crash |

**Method**: eight parallel audit dimensions, every finding put to two independent
adversarial verifiers prompted to refute. 44 candidates → 18 unanimous, 6 split,
20 rejected. Verification paid for itself by killing a plausible
"short Content-Length is silently clamped" finding — HEAD and 304 responses hit
that identical clamp and are indistinguishable at that line, so the obvious
refusal would break every HEAD request. Recorded in the roadmap rather than
patched.

⚠ **20 verifier agents died on a spend limit mid-run**, and the harness scored a
finding "survived" only when every vote returned — so those landed in the refuted
bucket with no reasoning behind them. **Re-verified by hand on 2026-08-23**: of
the nine, three were duplicates of defects 1.9.12 already fixed, and of the
remaining six **five are real and four are P1**. They are now the
[1.9.13 repair queue](roadmap.md) in priority order, headed by a **third copy of
the missing chunk-size cap** in `_sandhi_pool_chunked_complete` — demonstrated to
answer "this response is complete" after an out-of-bounds read, on the default
client path. 1.9.12 fixed two of the three chunk-size parsers and missed that one.

**1.9.11** — 2026-08-22. **Toolchain pinned to cyrius 6.5.35** (was 6.5.20). Pure
maintenance — no sandhi behaviour change, no public-surface change. All four suites
green (**1,255 assertions**: sandhi 683 / h2 167 / alloc 342 / rpc 63), 8/8 fuzz
harnesses, lint 0/0 across `src/`, `cyrius vet` clean, smoke links and runs, all
five dist bundles regenerated and idempotent on a second pass.

Three toolchain changes reach the tree:

1. **`cyrius fmt` indents continuation lines** (`+2` from the line that opened the
   expression; 6.5.20 left them flush). CI gates on `fmt --check`, so this is not
   optional — **24 files** reformatted (16 `src/`, 5 `programs/`, 3 `tests/`).
   Whitespace only: `git diff -w` over those trees shows nothing but the version
   string. The same reflow is what moves ~333 lines across the five dist bundles.
2. **`distlib` emits a `.deps` sidecar per profile** — `dist/sandhi-tls.deps` (12
   stdlib leaves), `-server` (16), `-rpc` (18), `-discovery` (18), joining the
   long-standing `dist/sandhi.deps` (28). New tracked artifacts. **CI's drift check
   was rewritten** to cover the whole `dist/` tree plus a `git status --porcelain
   dist/` gate: a newly-emitted sidecar is *untracked*, and `git diff` of five
   hand-listed paths cannot see an untracked file at all.
3. **`cyrius distlib --all`** (base + every `[lib.<profile>]`) and **`--check`**
   (verify without writing) exist. Both workflows and CLAUDE.md now use `--all`;
   the five-invocation loop is kept in the docs as the explicit pre-6.5.x form.

**Ten stale `lib/` shadows removed** — `ganita`, `mabda`, `niyama`, `patra`,
**`sandhi`**, `sankoch`, `simd`, `vani`, `yantra`, `yukti`. `cyrius lib sync`
refreshes only the declared `[deps].stdlib` subset, so an undeclared bundle sitting
in `lib/` is never updated and silently shadows the pin's newer copy. All ten were
byte-different from the 6.5.35 snapshot; none is reachable from a real `include`.
**Third occurrence** (four at 1.9.2, two at 1.9.9, ten here) and **sandhi shadowed
itself again** — a 1.9.9 copy under a 1.9.10 tree. CLAUDE.md's closeout item 8 now
carries the explicit post-bump diff recipe rather than a one-line caution.

**Release workflow fixed** — two pre-existing gaps found while wiring `--all`: it
ran bare `cyrius distlib` (base bundle only), so a tag could publish four stale
profile bundles even with CI's drift check green on the same commit; and it ran only
`sandhi` + `h2`, never `alloc` (1.1.0) or `rpc` (1.2.8). Both closed — all five
bundles + their `.deps` sidecars now ship as release artifacts and enter
`SHA256SUMS`, and all four suites run.

**Size, free with the compiler.** Same sources, same `lib/`, only `cycc` changed:
the DCE'd `programs/smoke.cyr` went **12,130,160 → 2,355,680 bytes (−80.6%)** and
reported large-static-data **10,790,128 → 798,896 bytes**. 6.5.35 also stopped
emitting the `lib/bayan.cyr` "assigning non-pointer to typed pointer" warnings.

**Known, unchanged by the bump**: `warning: undefined function 'random_bytes'` on
every build — `lib/sigil.cyr` calls stdlib `random_bytes` but its bundle does not
`include "lib/random.cyr"`. Unreachable in sandhi's link (6.3.x's linker refuses
*reachable*-undefined fns and this passes), identical on 6.5.20, and an upstream
sigil-packaging matter, not sandhi's to patch.

_(1.9.10 — 2026-08-12 — **P1 filed by agnosai: response framing reported `SANDHI_OK`
with a NULL body pointer.** `_sandhi_resp_body_copy_a` answers 0 on OOM; both branches
of `_sandhi_resp_frame_a` assigned that into `body_ptr` and still returned OK carrying
the real `body_len`, so a caller checking `err_kind` first read address 0. Reachable on
ordinary arena-backed exchanges, not just under pressure — `_sandhi_http_exchange_a`
allocates `rbuf` eagerly at the full `max_response_bytes` cap, so every body over
roughly 1 MiB took the null path on agnosai's 4 MiB-cap-in-5 MiB-arena sites. Framing
now returns `SANDHI_ERR_INTERNAL`. Cyrius pin `6.5.5 → 6.5.20`. Full detail in
CHANGELOG [1.9.10].)_

<details>
<summary>1.9.9 — 2026-08-03 (previous entry, retained)</summary>

**1.9.9** — 2026-08-03. **A serve loop can now be asked to stop.** Filed by
**agnosai**, which hit this porting `main.rs`'s `with_graceful_shutdown`: once a
`sandhi_server_run*` loop was listening, **nothing could make it return** — the
loop read no flag, its only exit was a fatal accept, and the listen fd was a
loop-local `var` never published, so there was no fd to close out of band
either. The consumer shipped an ADR recording that it has *no* graceful
shutdown, because no amount of signal handling reaches a thread parked in
`accept`.

`sandhi_server_options_stop_flag(opts, ptr)` addresses one caller-owned 8-byte
slot; **any non-zero value stops**. The loop re-reads it between accepts, tears
down in the order its fatal path already uses, and returns **0** — and that
value is the contract, since every loop returns **1** for every failure and
previously never returned any other way. Wired at **all five** loops.

**SO_RCVTIMEO on the listen fd is what makes it work**: a flag alone would only
be read after the next connection arrived, which on an idle server is never.
The resulting EAGAIN was **already** classified `SANDHI_ACCEPT_RETRY`, which
`_sandhi_accept_step` handles *before* touching the failure counters, so polling
cannot walk an idle listener toward 1.9.8's give-up bound — that classification
is now load-bearing rather than incidental. `run_async` is the exception: its fd
is already non-blocking but it parks in `async_await_readable`, which hardcodes
a `-1` epoll timeout and has no variant, so its idle wait becomes a bounded
sleep **only** when a flag is configured; the stdlib gap is filed upstream
rather than forked into sandhi.

**Opt-in and inert until opted into** — default 0, and with no flag every loop
is bit-for-bit 1.9.8. With a flag an idle server costs ~10 wakeups/sec and
bounds shutdown at ~100 ms. In-flight requests are **not** drained. Options
struct grows 80 → 88 B; ABI-safe (single constructor, fixed offsets, all seven
prior fields asserted intact).

**Verified**: **1250 assertions** (sandhi 662 → **678** / h2 167 / alloc 342 /
rpc 63), lint clean, all five dist bundles regenerated and idempotent. Both
halves mutation-verified — flipping the stop branch's `return 0` to `return 1`
fails an assertion, and disabling the SO_RCVTIMEO arming makes the live
blocked-accept test **hang**, which is exactly the bug being fixed. Pin
`6.5.3 → 6.5.5`; **two stale undeclared vendored libs removed** (`lib/mabda.cyr`,
`lib/regex.cyr`) that `lib sync` never refreshed and never removed, and that
shadowed the pinned snapshot on every build.

</details>

> **1.9.4 – 1.9.8 have no entry in this section.** They shipped (body cap + 413,
> reject arena, per-request handler arena, the accept-error policy) and their
> detail is in `CHANGELOG.md`; this file simply was not refreshed for them.
> Recorded rather than back-filled, so the gap is not mistaken for those
> releases having been skipped.

<details>
<summary>1.9.3 — 2026-07-24 (previous entry, retained)</summary>

**1.9.3** — 2026-07-24. **The streaming download API can send request headers; over-cap
responses are no longer misreported as connection failures.** Two defects, both **filed by
stiva** (roadmap §B registry client), both blocking authenticated OCI pulls.
(1) `sandhi_http_download_sink_a` hardcoded `var h = 0;`, so the one API that does *not*
buffer the whole body could not attach `Authorization: Bearer …` — every authenticated
streaming fetch 401'd, i.e. the API was unusable for the exact case it exists for. The
per-hop plumbing was always correct (`_sandhi_dl_open_drain_a` has taken and forwarded
`headers` since 1.6.4); only the four public entries withheld it. Fixed by threading the
handle through new `_headers` variants; the pre-1.9.3 signatures stay as `headers = 0`
wrappers, so the change is **purely additive**. The cross-authority redirect strip was
already correct but had nothing to strip — now load-bearing and tested, which matters
because registries 307 blob fetches to a pre-signed CDN where the token must not follow.
(2) `_sandhi_http_recv_framed` returned `0 - 1` for BOTH "response outgrew
`max_response_bytes`" and "socket read failed", so the client mapped a merely-too-big
response to `SANDHI_ERR_CONNECT` — a config limit reported as a network fault, on a
256 KiB default cap. The cap case now has its own sentinel and maps to
`SANDHI_ERR_PROTOCOL`; the keep-alive path closes rather than pools the connection, since
a partly-drained response is off a message boundary. **Verified**: **1144 assertions**
(sandhi 561 → **572** / h2 167 / alloc 342 / rpc 63); live end-to-end against Docker Hub —
token → manifest → blob streamed to an fd across the CDN redirect, **SHA-256 of the
downloaded bytes matches the registry digest**, and the A/B is **200 with the token, 401
without**. `programs/_download_probe.cyr` gains that as a gate *with* an unauthenticated
contrast run so it cannot pass vacuously. Pin unchanged at `6.4.76`.

</details>

_(**1.9.2** — 2026-07-24. **DNS resolver follows CNAME chains.** The A/AAAA parsers accepted an
answer record only when its owner name equalled the question name — the anti-answer-substitution
guard, correct as far as it goes, but it also discarded every CNAME-led answer. The effect was not
a missing optimization: the affected hosts **did not resolve at all**, returning
`SANDHI_ERR_DISCOVERY`, i.e. indistinguishable from "no such host". **Filed by stiva**, whose
roadmap §B registry client found `registry-1.docker.io` resolving while **`auth.docker.io` — the
Hub token endpoint — did not**, so an authenticated Hub pull died at the token step. Measured
before/after on the real resolver, same binary otherwise: `auth.docker.io`, `public.ecr.aws`,
`mcr.microsoft.com` all **FAIL → resolved**; `registry-1.docker.io` / `ghcr.io` / `quay.io`
unchanged. Both parsers now walk the chain per RFC 1034 §3.6.2 via a shared
`_sandhi_resolve_find_rr_a` (one answer-section pass per hop): accept an A/AAAA owned by the name
currently being followed, else advance along a CNAME owned by it. **The security property is
unchanged** — a record is accepted only if its owner is a name we are already following, and that
name only advances along CNAMEs we matched ourselves. Added: an 8-hop chain bound so a hostile
cycle terminates, and RDATA bounds-checking for *every* RR type (the old code bounded only the
fixed 4/16-byte A/AAAA payloads, so a truncated RR of another type could walk the cursor past the
buffer). **Verified**: **1133 assertions** (sandhi 555 → **561** / h2 167 / alloc 342 / rpc 63) —
6 new tests over hand-built wire packets covering chain-followed (A + AAAA), direct-answer-wins,
unrelated-owner-still-rejected, and cycle-terminates; the resolver previously had zero CNAME
coverage. Live A/B against the six real hosts above. `CYRIUS_DCE=1` build OK; all 7 fuzz
harnesses green. **Cyrius pin `6.4.70 → 6.4.76`** (maintenance; the pin had trailed six patches
and every build warned) — no source change needed, `lib/` re-vendored. Also removed four
**undeclared** bundles from `lib/` (`niyama` 1.0.5, `vani` 1.1.1, `yantra` 1.0.0, and `sandhi`
1.9.0 — a stale copy of *this library* shadowing itself): none is in `[deps].stdlib`, so
`lib sync` never refreshed them, and each was **older than the snapshot copy it shadowed**,
meaning the build was compiling against stale vendored code. `lib/` is gitignored to be
reproducible from the manifest; it now is, and the shadow warning is gone.

> **Consumer note:** post-fold, consumers include stdlib's vendored `lib/sandhi.cyr`, not this
> repo. stiva (and every other consumer) gets this fix only once a cyrius release refreshes
> `lib/sandhi.cyr` from `dist/sandhi.cyr` — the cyrius-side slot in the post-fold procedure.
> Until then a consumer pinned to 6.4.76 still has the pre-fix resolver.)_

_(1.9.1 — 2026-07-22 — peer API used a hardcoded x86_64 syscall number, fabricating addresses off
x86-Linux (on aarch64 number 52 is `fchmod`, which *succeeds* and leaves the sockaddr unwritten).
Now uses the per-arch `sys_getpeername`; cyrius pin `6.4.63 → 6.4.70`. Full detail in
CHANGELOG [1.9.1].)_

_(1.9.0 — 2026-07-14. **Peer address for server handlers + cyrius pin `6.4.49 → 6.4.63`.** Handlers could reach the transport (`sandhi_server_conn_fd`) but not learn *who* connected, so per-IP rate limiting / auth-failure backoff / source-address logs were unbuildable on sandhi. **Filed by yeo-cy-test**: its `/api/login` runs Argon2id (~244 ms CPU/attempt) — a request-amplification lever it could only cap by *concurrency*, not attribute to a source. New: `sandhi_server_peer_ip/peer_port(fd)`, `sandhi_server_conn_peer_ip/conn_peer_port(conn)` (both transports — plaintext + TLS carry the raw fd), `sandhi_server_peer_sockaddr(fd, out16)` (caller-owned buffer → no alloc, thread-safe), `sandhi_server_ip4_str(ip)`. IPv4 packed in net.cyr's `addr` convention (127.0.0.1 → `0x0100007F`; matches `sandhi_net_parse_ipv4`), assembled byte-wise (endianness-independent). Implemented via **`getpeername(2)`** on the fd the conn already holds — the kernel fills the peer at `accept(2)` but the stdlib's `sock_accept` discards it, and `lib/` is vendored stdlib, not sandhi's to change; `getpeername` also needs no accept-path surgery and works identically across both seams. **AGNOS → 0 ("unknown"); the contract says callers must fail open, never treat 0 as a peer.** **Verified**: **1126 assertions** (sandhi 540 → **554** / h2 167 / alloc 342 / rpc 63) — a real loopback TCP connection with the client bound to a **known** port (so the peer port is checked against a chosen value, not merely "non-zero"), plus a client-side check that its peer is the *listener* (catches a getsockname mix-up) and bad-fd/null-conn → 0. `SO_REUSEADDR` on both sockets: without it a TIME_WAIT from the prior run fails the bind and the test **silently skips** — caught only because the assertion count dropped 9 → 1. Five dist bundles at v1.9.0; smoke + run OK. Pin jump verified green (1112 baseline) *before* the feature landed.)_

_(**1.8.2** — 2026-07-11. **Fuzz-harness suite for the untrusted-input parsers + a gating `cyrius fuzz` CI step.** cyrius 6.4.49 (pinned since 1.8.0) ships a `cyrius fuzz` runner for `fuzz/*.fcyr`; sandhi — whose whole job is parsing network bytes — had none. Added a first round of hand-authored adversarial harnesses over the **seven** highest-value parsers (`url` / `headers` / `response`+chunked / `dns` / `hpack` / `sse` / `json`) and wired `cyrius fuzz` into CI (gating; deterministic PRNG seeds, no network/time → no flake). Each bombards its parser with malformed / oversized / boundary / embedded-CR-LF-NUL input and asserts crash-freedom; standouts hit the **chunked decoder** (the 1.6.5 split-CRLF bug site, via `sandhi_http_response_parse`), **DNS name-compression pointer loops** (self / ping-pong / OOB), and **HPACK varint-continuation bombs**. No `src/` change; no pin change (stays 6.4.49). **Verified**: **all 7 harnesses green (7 passed / 0 failed) — no defect surfaced** (parsers robust to this corpus; the win is the regression guard + infrastructure); 1112 unit assertions unchanged; native + `CYRIUS_DCE=1` smoke OK; lint 0/0; five dist bundles regenerated at v1.8.2.)_

_(1.8.1 — 2026-07-11 — **Concurrent server-TLS unblocked (`max_conns > 1`).** A follow-on to 1.8.0's cyrius `6.4.49` pin (no further pin change): that toolchain folds a fixed **sigil 3.11.1**, whose **per-thread crypto-scratch banking** (auto-assigned in `cbank()` since 3.9.7) **fixes the 2026-06-28 concurrent-handshake scratch race** that made `sandhi_server_run_pooled_tls` unsafe above one worker. Verified (`_server_tls_probe.cyr` `[4]`: **16/16** simultaneous handshakes against a 4-worker pool survive, was 0/16 through 1.7.0 / cyrius 6.3.5), so `[4]` is **promoted to a gate** and the `max_conns = 1` guidance is **relaxed**. No sandhi code change was needed for the crash — sigil's lane is automatic; the only `src/` edit is the guidance comment. Closed the roadmap "wait-for-upstream (sigil)" item. Full detail in CHANGELOG [1.8.1].)_

_(1.8.0 — 2026-07-11 — **Toolchain refresh + dependency streamline + profile breakout bundles.** Cyrius pin `6.4.33 → 6.4.49` (latest); `sigil 3.11.0 → 3.11.1` + `sakshi 2.4.3 → 2.4.5`, both resolved automatically from the 6.4.49 toolchain snapshot. **Dep streamline**: dropped the five hand-declared sigil transitive deps (`bayan` / `freelist` / `ct` / `keccak` / `thread_local`) — cyrius 6.4.x resolves a dependency's own transitive graph, so a clean re-resolve pulls all five into `lib/` on sigil's behalf and the `CYRIUS_DCE=1` link stays green (the "bayan must precede sigil" ordering workaround retired with them). `cyrius.lock` no longer generated (sigil/sakshi vendor from the toolchain snapshot). **Breakout bundles**: four new `[lib.<profile>]` sections drive `cyrius distlib <profile>`, emitting subset `dist/sandhi-{tls,server,rpc,discovery}.cyr` so a slice consumer pulls a fraction of the full ~14k-line `dist/sandhi.cyr`; each is a strict subset of `[lib].modules` and regenerates the previously hand-generated 1.7.x bundles byte-for-byte. 1112 assertions green, native + DCE OK, lint 0/0. Full detail in CHANGELOG [1.8.0].)_

_(1.7.3 — 2026-07-09 — cyrius pin `6.4.32 → 6.4.33`: completes the 1.7.2 refresh — the 1.7.x native-TLS large-response fix depends on the partial-record `READ_HOLD` hold buffer that shipped in 6.4.33 (not the 6.4.32 that 1.7.2 pinned). Version-string only. Full detail in CHANGELOG [1.7.3].)_

_(1.7.2 — 2026-07-09 — cyrius pin `6.3.5 → 6.4.32`: maintenance bump keeping the toolchain current (the pin had trailed a full minor). Version-string only; the 1.7.1 native-TLS record-layer fix ships unchanged. Full detail in CHANGELOG [1.7.2].)_

_(1.7.1 — 2026-07-09 — native-backend HTTPS large responses now work: root-caused to the stdlib native-TLS record layer (off-by-one in the 16385-byte decrypt buffer + a partial-record hold), fixed toolchain-side; sandhi's `src/http/pool.cyr` `_sandhi_http_recv_framed` reads in whole-TLS-record 16 KiB steps as the efficiency companion. Full detail in CHANGELOG [1.7.1].)_

_(1.7.0 — 2026-06-29 — two yeo-cy-test consumer-filed bugs + cyrius pin `6.2.37 → 6.3.5` — both surfaced adopting `sandhi_server_run_pooled_tls` + the h2 client against folded sandhi in cyrius 6.3.x. **(1) h2-promote IPv6 conn-open arity** (`src/http/h2/dispatch.cyr`): the IPv6 h2-promotion branch called the 9-arg `_sandhi_conn_open_v6_fully_timed_a` with 8 args — it missed the trailing per-call `ctx` added at 1.6.9 (the IPv4 sibling + `client.cyr`'s IPv6 call were updated; this branch was missed) → a build warning out of the folded `dist/sandhi.cyr` for every consumer + a latent garbage-`ctx` on the IPv6 h2-promote path. h2-promote threads no request context, so it now passes `0` (the ctx==0 fallback, identical to the IPv4 sibling's public-wrapper default). **(2) Misleading pooled-TLS concurrency comment** (`src/server/mod.cyr:1742+`): the `sandhi_server_run_pooled_tls` header claimed concurrent TLS handshakes were "validated by the live gate" and "the only shared mutable state is the CAS-locked allocator" — **both false**. The TLS handshake drives sigil, whose crypto primitives use **process-global scratch**, so two parallel handshakes race → ECONNRESET/SIGSEGV; and the gate's [1]-[3] checks are *sequential* handshakes + a *plaintext* isolation socket, so simultaneous handshakes were never exercised. The comment invited `max_conns > 1` for HTTPS → a crash. Corrected: concurrent TLS handshakes are **not yet safe**, recommend `max_conns = 1` for the TLS pool, cross-ref the upstream sigil issue (`2026-06-28-concurrent-tls-handshake-global-scratch-race`); the plaintext `sandhi_server_run_pooled` is unaffected. Root crash is sigil's (filed cyrius-side); this is the doc/gate-correctness half. `programs/_server_tls_probe.cyr` gained a **`[4]` non-gating watch** that forks pairs of clients handshaking at the same instant — it reports a KNOWN-LIMITATION and does NOT red CI (live: **0/16 survived**, confirming the crash), and should be promoted to gating once sigil lands; `[3]` relabelled "accept-loop isolation" (its silent socket is plaintext). **Pin bump fallout**: cyrius 6.3.x's linker now **refuses reachable-undefined functions** (was a NOP'd warning), which surfaced an incomplete include list in `tests/alloc.tcyr` — it pulled in the h2 dispatch path but not `src/tls_policy/apply.cyr` (policy pre/post-open) or `alpn.cyr` (`sandhi_conn_alpn_is_h2`); both added (mirrors `sandhi.tcyr`), no assertion change. **Verified**: **1112 assertions green** (sandhi 540 / h2 167 / alloc 342 / rpc 63 — unchanged); the `_server_tls_probe` [1]-[3] gate green + [4] watch reports the known limitation; smoke + `CYRIUS_DCE=1` OK; lint 0/0 across `src/`; `dist/sandhi.cyr` regenerated at v1.7.0 (13973 lines) with the 9-arg fix. Closes both `docs/development/issues/2026-06-28-*` docs (archived). Pure sandhi-side composition; no new cyrius primitive.)_

_(1.6.12 — 2026-06-23 — **Default mDNS resolver now actually receives (QU two-socket fix).** The default unicast-response (QU) `.local` resolver `sock_connect`ed to the mDNS group then `sock_recv`ed on the *same* socket — so Linux's connect()-source-filter dropped every reply (the answer comes from the responder's own unicast IP, not the group: the 1.5.4 bug, never fixed on the QU path). A second latent bug compounded it: it used a random TXID, but mDNS responses carry ID=0 (RFC 6762 §18.1), so even a received reply would be rejected on ID mismatch. The 1.5.5 QM fix didn't transfer trivially — a QU reply is unicast to the *querier's source port*, not the group. **Fix** (`src/discovery/local.cyr` only, pin stays 6.2.37): factored a shared `_sandhi_local_query_2sock_a(a, name, qclass_hi, tx_port)` (module reordered so the RX/recv helpers precede the default resolver). RX is **unconnected**, bound 5353 + `SO_REUSEPORT` + group-joined (sees the answer from any source); TX is connected to the group, send-only. For QU the TX binds **5353** so the unicast reply lands on RX's port (the connect()-filter on the TX rejects it — source ≠ group — so it falls to the unconnected RX); the group-join also catches a multicast answer; ID=0 now. The opt-in QM resolver (1.5.5) now shares the helper (`0x00, 0` — ephemeral TX; byte-identical, its loopback gate still green). `sandhi_discovery_local_available()` is now AGNOS-aware (0 there — the default joins the group now; no verb signature change). **Verified**: **1112 assertions green** (sandhi 540 / h2 167 / alloc 342 / rpc 63; sandhi 539 → 540: the new `discovery/local/qu_unicast` loopback gate — an unconnected RX receives a **unicast** datagram even with a connected TX coexisting on the same port via `SO_REUSEPORT`, the dispatch crux a single connect()ed socket would fail); QM gate + discovery smoke unchanged; smoke + `CYRIUS_DCE=1` OK; `cyrius lint src/discovery/local.cyr` 0/0; `dist/sandhi.cyr` at v1.6.12. **Live-LAN note**: validated via the loopback dispatch gate (the 1.5.5 standard) + the structural argument — no mDNS responder was reachable here (avahi not running). Closes the Batch C QU-mDNS item.)_

_(1.6.11 — 2026-06-23 — **Native custom-trust-store enforcement proven by VERIFY-fail.** New gate `[5]` in `programs/_policy_runtime_probe.cyr` sets the custom trust store to a loadable-but-wrong CA (`programs/_tls_fixtures/cert.pem` — a real Ed25519 cert that signs the local fixture, NOT one.one.one.one). Verified live on 6.2.37: the custom store **replaces** the system trust, so the public CA that signs one.one.one.one is no longer trusted → the chain verification rejects → open refused with `err=TLS` — a handshake **verify-fail**, the stronger sibling of `[4]`'s load-fail (which only proves a missing file aborts the open). Settled the replace-vs-append question. Test-only — no `src/` or public-surface change, no new fixture (reused the proven-loadable cert.pem); new exit code `6`. 1111 unit assertions unchanged. ALL GATES PASS live.)_

_(1.6.10 — 2026-06-23 — **Server-TLS handshake rides the lib/tls.cyr contract (flat RSS).** Migrated the server handshake bootstrap (`_sandhi_server_tls_handshake_a`) onto cyrius 6.2.37's `tls_accept_alloc_in` / `tls_accept_complete` (the server mirror of the client `tls_connect_alloc`/`_complete`) — **no native-server symbol reached anymore**; ALPN rides the reused client `_sandhi_alpn_hook` + `_sandhi_alpn_h11_wire` (`tls_set_alpn` dispatches the backend). Both serve loops take a per-connection `arena_allocator(SANDHI_SERVER_TLS_ARENA_CAP=128 KiB)` reset_via'd per connection → **flat RSS** (the 1.6.8 per-conn growth is gone; a pooled server is `workers × 128 KiB` fixed). Closed BOTH filed cyrius-side server-TLS prereqs in one move (the missing `tls_accept` wrapper + the non-arena-aware server ctx). Pure internal refactor of `src/server/mod.cyr` — no pin change, no public surface change. 1111 unchanged + the `_server_tls_probe.cyr` live gate re-run green over real TLS 1.3 (8/8 trusted 200+body, untrusted rejected, pool isolation).)_

_(1.6.9 — 2026-06-23 — **Client dispatch thread-safe under concurrent workers (thoth bite).** Lifted the four buffered-client dispatch globals (0-RTT opt-in / cred-digest for the session-cache key / pending TLS policy / open-error classification) — each a single process-wide word the save→write→call→restore idiom raced across OS threads — into an arena-allocated **per-call request context** (`SANDHI_REQCTX_*` + `_sandhi_reqctx_*`) threaded through dispatch → do/follow → do_impl → conn-open → finalize (+ the policy pre/post-open helpers). The dangerous race was the cred-digest: worker A could do its TLS session lookup/store under worker B's credentials, cross-wiring resumption between differently-credentialed requests. `ctx==0` falls back to the globals so **every single-threaded caller is byte-identical** (`sandhi_conn_open_fully_timed_a` → ctx=0 wrapper over the new internal `_ctx` variant; the streaming/download/h2-auto/`open_with_policy` paths untouched) — **no public surface change**. Surfaced by **thoth** (parallel `sandhi_http_post_a` workers over `lib/thread.cyr`). cyrius pin `6.2.22 → 6.2.37`. **1097 → 1111 assertions** (the new reqctx mechanism: ctx==0 fallback + per-call isolation). Also fixed a latent SPKI-mismatch misclassification (CONNECT → TLS) on the ctx path.)_

_(1.6.8 — 2026-06-18 — **Server-side TLS — sandhi can now SERVE HTTPS (SecureYeoman-driven).** Closes the headline yeo-cy-test bite ("sandhi has NO server-side TLS"). Ships on the **native** stack (libssl-server never existed, retires at 2.0); cyrius pin `6.2.19 → 6.2.22` (parity, pure composition). **No-FFI intact** — all TLS I/O rides the backend-agnostic `tls_write`/`_read`/`_close` shim; only the *server handshake* composes the native primitives (`tls_native_new_server`/`_set_alpn`/`_server_load_creds`/`_accept`), since `lib/tls.cyr` has no `tls_accept` yet (filed cyrius-side). **+18 public verbs**: `sandhi_server_options_tls`/`_get_tls` (DER leaf + PEM/DER Ed25519/ECDSA key), transport seam `SandhiConn`, conn-aware send + routing (sharing the 1.6.7 router table), serve loops `sandhi_server_run_tls` + `_run_pooled_tls`, plus the handoff-depth fix `sandhi_server_options_backlog`/`_get_backlog`. 1097 assertions green + the CI live gate `programs/_server_tls_probe.cyr` (real TLS 1.3, cert verify enforced, pool isolation). Known limits: native server ctx not arena-aware (per-conn RSS growth, filed cyrius-side); h2 over TLS not served (sandhi has no h2 *server*); macOS server SIGPIPE guard still open.)_

_(1.6.7 — 2026-06-17 — **Server routing + thread-pool serve mode (SecureYeoman-driven).** The yeo-cy-test → Cyrius port needs path-param routing + real multi-core parallelism for its axum/Tokio backend, so both ship now (direct-consumer trigger, like the 1.6.4 takumi download). Both lifted from the probe's reference into sandhi's idiom; pure composition of stdlib `thread`/`chan_*`/`fnptr` — no new cyrius primitive, pin stayed 6.2.19. **(1) Routing**: `sandhi_server_route_match` + `sandhi_route_param_int`/`_param[_a]`/`_param_count`/`_params_init` + thin route table `sandhi_router_new[_a]`/`_add`/`_dispatch` + `sandhi_server_router_handler`. **(2) Pool**: `sandhi_server_run_pooled` — fixed `max_conns`-sized worker-thread pool. The probe's server-only-drags-the-whole-client-surface 🔵 closed won't-fix (a cyrius packaging issue). +12 public verbs. 1075 assertions green + the live gate `programs/_server_pool_probe.cyr`.)_

_(1.6.6 — 2026-06-17 — **SIGPIPE server DoS fix (yeo-cy-test probe) + cyrius pin `6.2.18 → 6.2.19`.** yeo-cy-test (the SecureYeoman → Cyrius server-adoption probe) ported its hand-rolled `httpd.cyr` onto `sandhi_server_*` and surfaced one 🔴 HIGH security bug: `net.cyr`'s `sock_send` is a flagsless `sys_write` (no `MSG_NOSIGNAL`), so a peer that disconnects mid-response raises SIGPIPE — whose **default disposition terminates the process** — a trivial unauthenticated remote DoS against any sandhi server (verified: signal 13). Both serve loops (`sandhi_server_run`/`_run_opts` + `sandhi_server_run_async`) now install `SIG_IGN` for SIGPIPE once at startup via `_sandhi_server_ignore_sigpipe()` (raw `rt_sigaction`: x86_64 syscall 13 / aarch64 134, one 32-byte `{sa_handler=SIG_IGN,0,0,0}` struct valid for both ABIs); a send to a dead peer now fails EPIPE on the `sock_send` (both loops already ignore its return) instead of killing the process. **Linux only** — macOS is a documented no-op (ESYSXLAT doesn't cover `sigaction`; follow-on filed) and the proper long-term home is a stdlib `signal_ignore`/`MSG_NOSIGNAL` (filed — sandhi's raw syscall migrates onto it when it lands, like the 1.6.1/1.6.2 `conn.cyr` socket-syscall migrations). Also fixed the two doc rough edges the probe flagged: the stale `sandhi_server_run_async` "~32 B/conn leak" header comment (1.5.3 already eliminated it — `async_new_in(arena)`), and a new README "Requires (companion stdlib modules)" note (`tls`/`async`/`random`/`fdlopen`/`dynlib` + the `bayan`-not-`json` rule). **No new public verbs.** **Verified**: **1047 assertions green** (475 + 167 + 342 + 63; sandhi 473 → 475: `_sandhi_server_ignore_sigpipe()` returns 0 [rt_sigaction success — per-arch number + struct valid] + idempotent); DCE build OK; lint 0/0; `cyrfmt` clean; `dist/sandhi.cyr` regenerated at v1.6.6 (12967 lines). Clean deps re-resolve on the new pin (`rm -rf lib cyrius.lock && cyrius deps`); all four suites green on 6.2.19.)_

_(1.6.5 — 2026-06-17 — **Live-network download gate + the two bugs it caught.** Closes the 1.6.4 loose end with `programs/_download_probe.cyr` — a CI gate proving a real **redirected binary download round-trips to disk** end-to-end (follows github→codeload, streams to a temp fd via `sandhi_http_download`, re-reads the file, asserts `on-disk bytes == reported bytes` at status 200; skip-cleanly offline; argv(1) overrides the target). It immediately surfaced two defects unit fixtures couldn't: **(1)** the download path inherited the buffered client's 256 KiB `max_response_bytes` default and enforced it as a hard ceiling, so a default-options download >256 KiB aborted with a spurious `PROTOCOL` — **defeating the feature's purpose** (a 10.4 MB tarball died at ~256 KiB). `max_response_bytes` bounds an in-memory buffer the streaming path doesn't have, so it's now **deliberately ignored** on download (consumers bound via the sink `<0` or `total_ms`); the 10.4 MB tarball now streams in full (`bytes == Content-Length`, verified by read-back). **(2)** A latent **chunked-decoder** bug in `src/http/stream.cyr` (shared with the SSE path): a chunk's trailing CRLF split across a recv boundary left the size parser spinning on `-1` until the buffer overflowed; `_sandhi_chunk_parse_size` now skips a leading CRLF and folds it into the consumed offset. **No new public verbs.** **Verified**: **1045 assertions green** (473 + 167 + 342 + 63; sandhi 467 → 473: the split-CRLF decoder fix — parse-leading-CRLF + a split-across-append decode round-trip, both fail pre-fix per temporary revert); the live gate passes against both a 258 B and a 10.4 MB redirected artifact; DCE build OK; lint 0/0; `cyrfmt` clean; `dist/sandhi.cyr` regenerated at v1.6.5.)_

_(1.6.4 — 2026-06-17 — binary streaming download — new module `src/http/download.cyr`; cyrius pin `6.2.11 → 6.2.18`. First consumer: takumi source download — promotes the parked *Streaming GET to an fd / body-sink* roadmap item (a direct consumer ask is the trigger). The third streaming shape alongside buffered-GET and SSE-stream: stream a binary body to a caller byte-sink (`sandhi_http_download_sink`) or straight to an fd (`sandhi_http_download`) **without ever fully buffering** — decoded bytes flush per pass + fixed-size work buffers reset, so resident memory is bounded regardless of size (the 128 MiB cap lifts). Composes `stream.cyr`'s chunked decoder + `client.cyr`'s security-aware redirect-follow; only a 2xx streams, non-2xx returns its code with `err_kind=REMOTE`. +8 public verbs; no new cyrius primitive. Full detail in CHANGELOG [1.6.4].)_

_(1.6.3 — 2026-06-15 — WebDriver/Appium/MCP RPC can now carry a TLS policy — endpoint-keyed default policy registry; cyrius pin `6.2.10 → 6.2.11`. +4 public verbs (`sandhi_rpc_set_default_tls_policy` / `_clear` / `_get` / `_clear_all`) at the shared dispatch layer (`src/rpc/dispatch.cyr`); per-call longest-prefix match with a path boundary opens every matching RPC call through the policy (same pin/mTLS/trust-store semantics as `sandhi_http_options_tls_policy`); `sandhi_rpc_mcp_stream_a` carries it onto the SSE channel too. Pure composition, no new cyrius primitive. Closes the yantra-M8 wd-rpc-no-tls-policy issue. Full detail in CHANGELOG [1.6.3].)_

_(1.6.2 — 2026-06-15 — macOS transport port completed (IPv6 + server listen socket); cyrius pin `6.2.9 → 6.2.10`. cyrius 6.2.10 shipped the `lib/net.cyr` v6-on-Darwin surface sandhi filed for (per-target `AF_INET6`, Darwin-branched `sockaddr_in6`, `net_connect_sa_nb` / `net_connect_nb6`, `sock_set_nonblocking`/`_clear`); sandhi composed them — IPv6 open paths in `src/http/conn.cyr` + the server listen socket in `src/server/mod.cyr` — and **deleted its hand-rolled `_sandhi_conn_sockaddr_in6[_a]` / `_connect_sa_nb[_a]` shims + all eight Linux-only raw socket constants** (`conn.cyr` 905 → 804). No Linux-only socket constant remains in sandhi. Fully closed [`archive/2026-06-06-macos-nonblocking-connect.md`](issues/archive/2026-06-06-macos-nonblocking-connect.md) + upstream [`archive/2026-06-15-cyrius-net-v6-darwin.md`](issues/archive/2026-06-15-cyrius-net-v6-darwin.md). Full detail in CHANGELOG [1.6.2].)_

_(1.6.1 — 2026-06-15 — macOS non-blocking-connect fix (IPv4 half); cyrius pin `6.2.8 → 6.2.9`. The v4 nb-connect (`_sandhi_conn_connect_nb_a`) + per-op timeout (`_sandhi_conn_set_timeout_ms_a`) hardcoded Linux socket constants → spurious `SANDHI_ERR_CONNECT` on aarch64 macOS for `connect_ms > 0`. Fixed by composing stdlib `net_connect_nb` / `sock_set_*_timeout`. The v6/server follow-on landed at 1.6.2. Full detail in CHANGELOG [1.6.1].)_

_(1.6.0 — 2026-06-15 — Batch A1: native TLS-policy enforcement (the last libssl coupling for policy enforcement); cyrius pin `6.2.7 → 6.2.8`. 6.2.8 shipped the typed, backend-aware pre-handshake trust-store + mTLS config verbs (`tls_ctx_load_verify_locations` / `_use_certificate_file` / `_use_private_key_file`) — `_sandhi_apply_hook` migrated off `tls_dlsym("SSL_CTX_*")` onto them; native now ENFORCES custom trust stores + mTLS (`enforcement_available()` backend-aware-true). Native is functionally complete for TLS policy → the 2.0 libssl retirement is unblocked. Full detail in CHANGELOG [1.6.0].)_

_(1.5.5 — 2026-06-15 — Batch A3: opt-in multicast (QM) mDNS resolver via a two-socket split (unconnected RX + connected TX), verified live by a control-calibrated loopback gate. +3 public verbs (1001 assertions). Full detail in CHANGELOG [1.5.5].)_

_(1.5.4 — 2026-06-15 — cyrius pin `6.2.6 → 6.2.7`; AGNOS build cascade RESOLVED (`cyrius build --agnos` produces a valid agnos ELF — `thread.cyr` via the clean deps re-resolve + `async.cyr` serial agnos peer). A 1.5.4 A3 mDNS attempt was reverted for a connect()-source-filter bug (redone correctly at 1.5.5). Full detail in CHANGELOG [1.5.4].)_

_(1.5.3 — 2026-06-15 — Batch A2: async-server arena-aware runtime. `sandhi_server_run_async` adopted `async_new_in(arena)` (the `async_new_in` primitive had already landed at cyrius v6.1.22) → residual ~32 B/conn leak eliminated; + `async_spawn`-return guard. Full detail in CHANGELOG [1.5.3].)_

_(1.5.2 — 2026-06-15 — Batch C2: AGNOS DNS-entropy gap. Swapped the DNS TXID seed from hand-rolled `/dev/urandom` bare-syscall-numbers to the portable stdlib `sys_getrandom` selector primitive. Full detail in CHANGELOG [1.5.2].)_

_(1.5.1 — 2026-06-15 — Batch C1: AGNOS socket-backend gap. Wrapped sandhi's raw socket syscalls (`src/http/conn.cyr`, `src/server/mod.cyr`) in `#ifndef CYRIUS_TARGET_AGNOS` so `cyrius build --agnos` compiles; Linux/macOS proven byte-identical. Full detail in CHANGELOG [1.5.1].)_

_(1.5.0 — 2026-06-14 — opened the 1.5.x arc: cyrius pin `6.2.1 → 6.2.6` + the aarch64 `bayan` cross-build defect fixed upstream + resolved-issue backlog archived. Full detail in CHANGELOG [1.5.0].)_

_Current release only — this file is the live snapshot. Full per-release
history (1.5.5 ← … ← 0.1.0): [`../../CHANGELOG.md`](../../CHANGELOG.md).
Remaining work: [`roadmap.md`](roadmap.md)._

## Toolchain

- **Cyrius pin**: `6.8.8` (`cyrius.cyml [package].cyrius`; 6.7.12 at 1.10.10–1.13.1, 6.7.15 at 1.13.2–1.13.3, 6.7.16 at 1.13.4–1.13.7, 6.7.18 at 1.14.0–1.14.10, 6.8.0 at 1.14.11, 6.8.1 at 1.14.12, 6.8.3 at 1.14.13, 6.8.4 at 1.14.14–1.14.15, 6.8.6 at 1.14.16, 6.8.8 since 1.15.0). Bump trail: … → 6.2.8 (1.6.0, ships the typed native trust-store + mTLS ctx verbs that close Batch A1) → 6.2.9 (1.6.1, macOS nb-connect fix composes Darwin-correct `net_connect_nb` / `sock_set_*_timeout`; parity bump) → 6.2.10 (1.6.2, `lib/net.cyr` v6-on-Darwin surface — finishes the macOS transport port) → 6.2.11 (1.6.3, RPC endpoint-keyed TLS-policy registry; parity bump) → 6.2.18 (1.6.4, binary streaming download path; "latest cyrius" bump) → 6.2.19 (1.6.6, SIGPIPE server-DoS fix is a pure sandhi-side `rt_sigaction`; parity bump) → 6.2.22 (1.6.8, **server-side TLS** — pure native composition of the existing `tls_native_*` server primitives + the backend-agnostic `tls_write`/`_read`/`_close` contract; **no new cyrius primitive required**; parity bump to latest, clean deps re-resolve, all four suites green on the new pin before the feature landed) → 6.2.37 (1.6.9, client dispatch thread-safety — a per-call request context replaces the four module-global dispatch flags [0-RTT / cred-digest / TLS policy / open-error] so concurrent `sandhi_http_*_a` workers don't race the shared word; pure sandhi-side composition, no new primitive, parity bump to latest) → **stays 6.2.37** (1.6.10, consumes that pin's server-TLS primitives — the server handshake migrates onto `tls_accept_alloc_in` / `_complete` + a flat-RSS per-connection arena; pure sandhi-side refactor, no pin change) → stays 6.2.37 (1.6.11/1.6.12/1.6.13, all pure sandhi-side) → **6.3.5** (1.7.0, parity bump to latest alongside two yeo-cy-test consumer-filed fixes [h2 IPv6 arity + the misleading pooled-TLS comment]; 6.3.x's linker now **refuses reachable-undefined fns**, which surfaced an incomplete `tests/alloc.tcyr` include list — fixed by adding `apply.cyr` + `alpn.cyr`) → 6.4.32 (1.7.2, maintenance pin refresh — the pin had trailed a full minor) → 6.4.33 (1.7.3, the native-TLS large-response `READ_HOLD` partial-record fix landed here) → **6.4.49** (1.8.0, latest; alongside the dependency streamline [cyrius 6.4.x auto-resolves sigil's transitive deps, so the five hand-declared `bayan` / `freelist` / `ct` / `keccak` / `thread_local` entries were dropped and `cyrius.lock` is no longer generated] + the profile breakout bundles) → stays 6.4.49 (1.8.1 concurrent server-TLS unblock — sigil's per-thread crypto-scratch banking fixed the handshake race, `[4]` gated, `max_conns > 1`; 1.8.2 fuzz-harness suite + `cyrius fuzz` CI gate; both pure sandhi-side, no pin change). The former headline gap (`lib/tls.cyr` had no `tls_accept` server-handshake wrapper, only `tls_connect*`) **closed at 6.2.37** — which also shipped the arena-aware server ctx (`tls_native_new_server_in`) — and **sandhi adopted both at 1.6.10** (the server handshake migrated onto `tls_accept_alloc_in`/`_complete` with a per-connection arena → flat RSS); server-side ALPN selection landed earlier at 6.2.22. No cyrius-side server-TLS gap remains. Trail since 1.8.x: 6.4.49 → **6.4.63** (1.9.0, peer-address API) → **6.4.70** (1.9.1, per-arch `sys_getpeername`) → **6.4.76** (1.9.2, maintenance; the pin had trailed six patches) → **6.5.0** (1.9.7, per-request handler arena) → **6.5.3** → **6.5.5** (1.9.9, stop-flag serve loops) → **6.5.20** (1.9.10, NULL-body framing P1) → **6.5.35** (1.9.11, maintenance parity — `fmt` continuation-line indent, `distlib --all` + per-profile `.deps` sidecars, DCE'd smoke 12.13 MB → 2.36 MB) → **6.6.0** (1.9.16, migrated to cyrius's `Result`/`Option`/`Either` value form — a hard toolchain API break; no sandhi API changed) → **6.6.2** (1.9.17, parity) → **6.6.6** (1.10.0, parity + deps re-resolved: sigil 3.12.18 / sakshi 2.5.2 / bayan 1.5.6; sigil's new `sys_uname` call is proven unreachable from every sandhi fn) → 6.6.9 (1.10.2) → 6.6.10 (1.10.3) → 6.6.11 (1.10.4) → **6.6.15** (1.10.5, deps re-resolved from an empty `lib/`: sigil 3.13.9 / sakshi 2.5.6 / bayan 1.5.11, `tls_hostid` new; 6.6.13's `fd_wait_ready` is what the stream idle turn composes) → 6.6.18 (1.10.8, compile-verified sidecars) → **6.7.5** (1.10.9, the W2 wave: `CHAN_BLOCKING` for the pool, `async_await_readable_ms` for the idle wait; `lib/` re-resolved from empty, **74 files**: sigil 3.13.10 / sakshi 2.5.7 / bayan 1.5.12) → **6.7.12** (1.10.10, parity alongside bote's server-failure fix; `lib/` re-resolved from empty, **75 files**, `math` new via bayan 1.6.0: sigil 3.13.12 / sakshi 2.5.10 / bayan 1.6.0) → **6.7.15** (1.13.2, parity alongside sit's server-framing fix; `lib/` re-resolved from empty, **82 files**, a `lib/unicode/` subtree of 7 new via bayan 1.9.0: sigil 3.13.12 / sakshi 2.5.10 / bayan 1.9.0) → **6.7.16** (1.13.4, parity alongside the HPACK / Huffman first-use fix; `lib/` re-resolved from empty, **82 files**, the same set: sigil 3.13.13 / sakshi 2.5.10 / bayan 1.9.0) → **6.7.18** (1.14.0, alongside the eight consumer-filed fixes; `lib/` re-resolved from empty, **82 files**, the same set: sigil 3.13.15 / sakshi 2.5.10 / bayan 1.11.1). **Note**: a pin bump refreshes the vendored stdlib via `cyrius lib sync` — plain `cyrius deps` is a no-op when everything already resolves, so `./lib` silently goes stale otherwise (this caused the 1.5.3 `thread.cyr` red herring). `cyrius.lock` is generated by `cyrius deps` and tracked again (see Dependencies). **After a bump, re-resolve `lib/` from empty** — `rm -rf lib && cyrius deps` — which is what CI does and yields exactly the pin's set (**79 files at 6.8.1**, 78 at 6.8.0, 82 at 6.7.18, 6.7.16 and 6.7.15, zero shadows; 75 at 6.7.12, 74 at 6.7.5, 73 at 6.6.15, 70 at 6.6.6, 67 at 6.5.35). `cyrius lib sync` is NOT equivalent: it vendors only the declared `[deps].stdlib` subset (61 files at 6.6.6, adding `hashmap_fast` / `ws_server`) while `cyrius deps` also walks sigil's transitive graph (`bayan`, `ct`, `keccak`, `freelist`, plus `boxed` / `hashseed` / `result` / `slice` / `sync*`) — so a `lib/` built by `lib sync` alone differs from CI's. An accumulated `lib/` grows **undeclared shadows** that neither command removes and that silently override the pin (four deleted at 1.9.2, two at 1.9.9, ten at 1.9.11 — sandhi shadowing *itself* every time — and at 1.10.0 `lib/` held 104 files where the pin resolves 70).
- **aarch64 cross-build — RESOLVED (1.5.0 / cyrius 6.2.6, gating again)**: the `cycc_aarch64` `unexpected enum` abort assembling stdlib `bayan` (a 1.4.11–1.4.x best-effort known-issue; an upstream dep-assembly defect reproduced on every toolchain 6.0.21–6.2.1) is fixed in 6.2.6. The `--aarch64` build produces a valid aarch64 ELF with zero sandhi change, so the CI/release step is **gating** again (best-effort warn-skip removed; only-tolerated skip is the toolchain lacking `cycc_aarch64`). [architecture/005](../architecture/005-aarch64-bayan-cross-build.md); [archived issue](issues/archive/2026-06-12-cyrius-aarch64-bayan-enum-parse.md).
- **TLS backend**: **native by default — no flag** as of cyrius 6.1.21 / sandhi 1.4.9. `-D CYRIUS_TLS_LIBSSL` opts out to the deprecated libssl-only build (`sandhi_tls_use_libssl()`); legacy `-D CYRIUS_TLS_NATIVE` is a no-op alias. (1.4.5–1.4.8 used the inverse `-D CYRIUS_TLS_NATIVE` opt-in.) As of **1.6.0 / cyrius 6.2.8** native is **functionally complete for TLS policy** — pinning + trust-store + mTLS all enforce on native (Batch A1); the libssl opt-out is a pure legacy escape hatch slated for removal at the 2.0 break. See [architecture/004](../architecture/004-native-tls-default.md).

## Fold-into-stdlib status

**Folded.** Shipped at sandhi **1.0.0** / Cyrius **v5.7.0** (2026-04-25) per [ADR 0002](../adr/0002-clean-break-fold-at-cyrius-v5-7-0.md) — clean-break, no stdlib-side alias window. Cyrius stdlib vendors `dist/sandhi.cyr` as `lib/sandhi.cyr`; consumers `include "lib/sandhi.cyr"` and drop their `[deps.sandhi]` pins.

Now in **post-fold maintenance**: patches land here first, `dist/sandhi.cyr` is regenerated each release, and a small cyrius-side slot refreshes `lib/sandhi.cyr` from it. The public surface is no longer frozen (ADR 0005's freeze applied only between 0.9.2 and 1.0.0).

## Source

All milestone surfaces are live: M1 server (incl. server-side TLS, 1.6.8), M2 HTTP client + DNS, M3 RPC dialects, M3.5 SSE / streaming, M4 discovery, M5 TLS policy. **31,095 lines across 44 modules** at 1.15.0 (28,381 across 43 at 1.14.15 – 1.14.16, 28,363 at 1.14.14, 27,918 at 1.14.13, 27,686 at 1.14.12, 27,445 at 1.14.11, 26,309 at 1.14.5, 25,905 at 1.14.4, 25,756 at 1.14.3, 25,308 at 1.14.2, 25,168 at 1.14.1, 18,529 at 1.14.0) (per-module counts refreshed at 1.10.0, plus the modules 1.10.5–1.10.7 and 1.14.0 touched; every `[lib].modules` entry has a row) (~484 public `sandhi_*` — **1.6.8 added (+18)** for server-side TLS + the handoff-depth fix: `sandhi_server_options_tls` / `_get_tls` / `sandhi_server_options_backlog` / `_get_backlog`, transport seam `sandhi_server_conn_plain[_a]` / `_is_tls` / `_fd` / `sandhi_server_conn_write` / `sandhi_server_recv_request_c`, conn-aware send `sandhi_server_send_response_c[_a]` / `_send_status_c[_a]`, conn-aware routing `sandhi_router_dispatch_c` / `sandhi_server_router_handler_c` / `_cp`, and serve loops `sandhi_server_run_tls` / `sandhi_server_run_pooled_tls`; 1.6.7 added `sandhi_server_route_match` / `sandhi_route_params_init` / `_param_count` / `_param_int` / `_param_a` / `_param` / `sandhi_router_new_a` / `_new` / `_add` / `_dispatch` / `sandhi_server_router_handler` / `sandhi_server_run_pooled` (+12) for the routing layer + thread-pool serve mode — 1.4.6 added `sandhi_http_options_tls_policy` / `_get_tls_policy`; 1.4.7 added `sandhi_tls_policy_pin_available`; 1.4.9 added `sandhi_server_run_async`; 1.5.5 added `sandhi_discovery_local_mc_resolver` / `_mc_resolver_a` / `_mc_available` (+3) for the opt-in QM mDNS resolver; 1.6.3 added `sandhi_rpc_set_default_tls_policy` / `_clear_default_tls_policy` / `_get_default_tls_policy` / `_clear_all_default_tls_policy` (+4) for the endpoint-keyed RPC TLS-policy registry; 1.6.4 added `sandhi_http_download_sink[_a]` / `sandhi_http_download[_a]` / `sandhi_download_status` / `_bytes` / `_err` / `_stopped` (+8) for the binary streaming download path). **Per-module line counts are approximate** — refreshed at major refactors; per-release detail lives in CHANGELOG.

| Module | Lines | Status |
|--------|-------|--------|
| `src/main.cyr` | 98 | public API declarations — docstring refreshed at 0.7.1; version bumped 0.7.2 |
| `src/version_str.cyr` | 13 | auto-generated from `VERSION` by `scripts/version-bump.sh` — the single source of truth for `SANDHI_VERSION` at runtime. Never edited by hand; CI's drift check re-runs the script and fails on any diff |
| `src/http/retry.cyr` | 192 | **0.7.2 new** — retry-with-backoff wrappers for idempotent methods (GET/HEAD/PUT/DELETE). Exponential 2× capped at max_backoff_ms. 0.9.3: AWS-style full-jitter sleep replaces fixed-exponential (thundering-herd guard). 0.9.5: `_sandhi_http_retry` routes through `sandhi_http_request_auto` so retries inherit h2 selection when the pool has an h2 conn for the route. 1.2.1: `_a` variant `_sandhi_http_retry_a` threads allocator through every attempt via `sandhi_http_request_auto_a`. |
| `src/http/h2/dispatch.cyr` | 866 | **0.8.1 new** — `sandhi_http_request_auto` (per-method `_get_auto` / `_head_auto` / `_post_auto` / `_put_auto` / `_patch_auto` / `_delete_auto`). Pool h2-take → 1.1 single-shot fallback. 0.9.5: redirect-following hoisted to this layer — new `_sandhi_http_auto_once` (per-hop dispatch) + `_sandhi_http_auto_follow` (mirrors 1.1 follow's security semantics; each hop re-evaluates h2 selection). 0.9.6: ALPN-driven h2 auto-promotion — `_sandhi_http_try_h2_promote` opens advertising `h2,http/1.1`, runs preface + SETTINGS on h2-pick and caches via `sandhi_http_pool_put_h2`, donates conn to 1.1 pool slot on http/1.1-pick. First release where live h2 fires end-to-end via the auto path. 1.2.1: `_a` variants for the entire family (`_try_h2_promote_a`, `_auto_once_a`, `_auto_follow_a`, `sandhi_http_request_auto_a`) thread allocator through h2 take / promote / 1.1 fallback uniformly. 1.3.2: `sandhi_http_request_auto_a` save+restores the module-level `_sandhi_allow_0rtt` flag from `sandhi_http_options_get_allow_0rtt(opts)` for the duration of the dispatch — the 1.1 fallback's `_do_impl_a` eligibility check reads the flag. h2 path doesn't enable 0-RTT yet (CONNECTION preface vs. early-data ordering pinned for a later milestone). 1.3.3: same save+restore shape extended to `_sandhi_cred_digest` from `_sandhi_compute_cred_digest(user_headers)`, so the conn-finalize sees the right cred-digest for the cache-key isolation. **1.10.7**: the promote open and the auto dispatch take their own request contexts. **1.13.1**: `sandhi_http_request_auto_a` no longer save/restores the 0-RTT and cred-digest globals; it builds a seed context that `_auto_follow_a` / `_auto_once_a` / `_try_h2_promote_a` take as a trailing `seed`, and the promotion's open sets its context's ALPN_H2 slot instead of the module flag. **1.13.3**: `sandhi_h2_request_a` holds the conn's lock from the send through the response read; the promotion checks `sandhi_h2_conn_new`'s result. **1.13.6**: `_sandhi_h2_exchange_a` retires a conn whose exchange failed after its request was sent, applies the `_auto` request's own timeouts (`_h2_exchange_arm`), and closes an early-answered stream with `RST_STREAM`. **1.14.0**: the promotion leaves a route it cannot key to HTTP/1.1. |
| `src/http/h2/huffman.cyr` | 337 | **0.8.x** — RFC 7541 Huffman decode tree + encode table, built from the Appendix B blob. Line 72 is that 2,570-char table as a **single literal** (one fixup, [architecture/001](../architecture/001-hpack-huffman-blob.md)) and is allowlisted in CI's lint step **1.13.4**: the tree's root and the encode table are one block, built by `_hpack_huffman_build_a` (fails closed) and published once by `_hpack_huffman_get`. |
| `src/http/h2/hpack.cyr` | 873 | **0.8.x** — HPACK header compression: static table, dynamic table with eviction, integer + string primitives **1.13.3**: `sandhi_hpack_table_new_a` fails closed when either vec does not land. **1.13.4**: the static table is a flat 61-pair block, built by `_hpack_static_build_a` and published once by `_hpack_static_get`. **1.13.6**: the dynamic table owns its entries (`fl_alloc` blocks, oldest first, freed on eviction); decoded fields are copies in the caller's allocator (`_hpack_own_a`); `_hpack_encode_literal_no_index_name`. **1.14.13**: the lists grow from the table's allocator, or in freelist blocks once a thread has started, and go back when it is emptied (struct 48 → 72). |
| `src/http/h2/frame.cyr` | 310 | **0.8.x** — HTTP/2 frame wire format (RFC 7540 §6): header parse/serialize, SETTINGS, WINDOW_UPDATE, GOAWAY, RST_STREAM **1.13.6**: `_SANDHI_H2_ERR_TIMEOUT` / `_HDR_LIST` / `_FLOW`. |
| `src/http/h2/conn.cyr` | 831 | **0.8.x** — per-call reentrant h2 connection lifecycle: preface, settings exchange, stream-id allocation, flow-control accounting **1.13.3**: a `lib/sync.cyr` mutex at +80 (`SANDHI_H2_CONN_STRUCT_SIZE` 80 → 88) with `_sandhi_h2_conn_lock` / `_unlock`; the constructor fails closed on the tables and the mutex. **1.13.6**: struct 88 → 144 (header-list limit, send window, receive count, dead flag, pending frame, exchange timeouts); one write per frame; `TCP_NODELAY`; reads one byte longer and refuse frames over 16,384; SETTINGS validated, `HEADER_TABLE_SIZE` to the encoder; preface `ENABLE_PUSH = 0`; `_sandhi_h2_conn_retire`. |
| `src/http/h2/request.cyr` | 780 | **0.8.x** — h2 request encode (`:method` / `:scheme` / `:authority` / `:path` pseudo-headers, forbidden-header drop) **1.13.6**: never indexes; header block sized per request, CONTINUATION past the peer's frame size; the peer's header-list limit; DATA fragmented within the peer's windows (`_h2_send_body_a`, `_h2_await_window_a`). |
| `src/http/h2/response.cyr` | 839 | **0.8.x** — h2 response decode: status extraction, header-block decode, pseudo-header strip **1.13.6**: `WINDOW_UPDATE` for the connection and stream; the peer's window grants; padded / priority HEADERS; `PUSH_PROMISE` refused; frame I/O on the exchange's allocator; timeouts as `SANDHI_ERR_TIMEOUT`. |
| `src/http/h2/pool_glue.cyr` | 488 | **0.8.x** — h2-aware pool take/put: route isolation and GOAWAY eviction **1.13.3**: `close_h2_conns` detaches each conn under its lock and clears its conn slot before closing the socket. **1.13.6**: `take_h2` closes a retired or GOAWAY'd conn it drops, and `put_h2` one it replaces. **1.14.0**: `take_h2` builds its key in its frame; `put_h2` copies it from the pool's allocator and answers -1 when it cannot. **1.14.13**: `_h2_pool_free`, the h2 half of a pool's end. |
| `src/obs/trace.cyr` | 113 | **0.7.2 new** — opt-in sakshi-span wrapper. Default off; `sandhi_trace_enable(1)` turns on emission. Boundary spans: `sandhi.http` / `sandhi.dns.v4` / `sandhi.dns.v6` / `sandhi.rpc`. |
| `src/obs/prof.cyr` | 153 | **1.2.5 new** — per-request per-phase timing instrumentation + recv-buffer cap/used tracking. Default off; runtime toggle via `sandhi_prof_enable(1)`. 5 phase boundaries (URL_PARSE_END / DNS_END / CONN_OPEN_END / REQ_BUILD_END / EXCHANGE_END) captured inside `_sandhi_http_do_impl_a`. 8 public verbs + `SANDHI_PROF_PHASE_*` enum. ~500 ns/request when enabled; zero overhead disabled. |
| `src/error.cyr` | 33 | unified error kinds (PARSE / CONNECT / TLS / TIMEOUT / REMOTE / PROTOCOL / AUTH / DISCOVERY / INTERNAL) |
| `src/http/headers.cyr` | 629 | **M2 done** — key-value store, case-insensitive lookup, wire-format serialize + parse |
| `src/http/url.cyr` | 343 | **M2 done** — http/https parser with CRLF hardening |
| `src/http/conn.cyr` | 2103 | **M2 done** — tagged plain/TLS connection abstraction. 0.7.2: `sandhi_conn_open_timed` + SO_RCVTIMEO/SO_SNDTIMEO helpers; EAGAIN surfaced as `0 - _SANDHI_EAGAIN`. 0.7.3: non-blocking connect via `_sandhi_conn_connect_nb` (O_NONBLOCK + poll + SO_ERROR); `sandhi_conn_open_fully_timed`; `sandhi_conn_recv_all_deadline`; module-level `_sandhi_conn_last_err` for failure classification. 1.3.0 Batch: switched `_sandhi_alpn_hook` to v5.10.13's typed `tls_set_alpn` wrapper. 1.3.1: `_sandhi_conn_finalize_a` switched from one-shot `tls_connect_with_ctx_hook` to staged-connect (`tls_connect_alloc` → optional `tls_set_session` → `tls_connect_complete` → capture via `tls_get_session`). 1.3.2: staged-connect finalize gained early-data parameters — `_sandhi_conn_finalize_a` becomes a back-compat wrapper forwarding to `_sandhi_conn_finalize_with_early_data_a` which checks `tls_session_get_max_early_data(cached) >= req_len`, writes via `tls_write_early_data`, captures `tls_get_early_data_status` into new conn-struct slot `SANDHI_CONN_OFF_0RTT_STATUS` (struct grew 32 → 40 bytes). New v4/v6 conn-open variants `_sandhi_conn_open_fully_timed_with_early_data_a` / `_v6_fully_timed_with_early_data_a`. Module-level `_sandhi_allow_0rtt` flag added next to `_sandhi_alpn_advertise_h2`. Public `sandhi_conn_0rtt_status(c)` accessor exposes the latched TLS_EARLY_DATA_* value. 1.3.3: module-level `_sandhi_cred_digest` flag added; finalize reads it for the session-cache key — same flag-pattern precedent as `_sandhi_allow_0rtt` and `_sandhi_alpn_advertise_h2`. **1.5.1**: AGNOS transport seam — every raw socket-syscall site (`SYS_FCNTL`/`SYS_SOCKET`/`SYS_CONNECT`/`SYS_SETSOCKOPT`/`SOL_SOCKET`) wrapped in `#ifndef CYRIUS_TARGET_AGNOS` with an `#ifdef` agnos counterpart (nb-connect → blocking `sock_connect`; SO_*TIMEO → no-op; IPv4-only v6 → fail-closed). Linux/macOS byte-identical. **1.6.1**: macOS port — the IPv4 nb-connect (`_sandhi_conn_connect_nb_a`) now delegates to stdlib `net_connect_nb` and the per-op timeout (`_sandhi_conn_set_timeout_ms_a`) to stdlib `sock_set_recv_timeout`/`sock_set_send_timeout`, retiring sandhi's Linux-hardcoded fcntl/poll/getsockopt dance + hand-built `struct timeval` (both helpers' AGNOS `#ifdef`s drop — stdlib carries the agnos fallback). **1.6.2**: macOS v6 port completed — the IPv6 open paths create the socket with the per-target `AF_INET6` and compose stdlib `sockaddr_in6` + `net_connect_sa_nb` (cyrius 6.2.10); sandhi's hand-rolled `_sandhi_conn_sockaddr_in6[_a]` / `_sandhi_conn_connect_sa_nb[_a]` shims **and all 8 Linux-only raw socket constants** are deleted. No Linux-only socket constant remains in the module. **1.6.9**: the four dispatch globals (`_sandhi_allow_0rtt` / `_sandhi_cred_digest` / `_sandhi_tls_policy_pending` / `_sandhi_conn_last_err`) are now the **ctx==0 fallback** — a per-call request context (`SANDHI_REQCTX_*` offset enum + `_sandhi_reqctx_*` accessors) threads the values through the open/finalize chain so concurrent `sandhi_http_*_a` workers don't race a shared word (thoth thread-safety bite); `sandhi_conn_open_fully_timed_a` is now a ctx=0 wrapper over the new internal `_sandhi_conn_open_fully_timed_ctx_a`, and finalize + the v4/v6 (+ early-data) opens take a trailing `ctx`. No public surface change. **1.10.7**: the TLS policy hook moved from two module globals into the per-call request context (`SANDHI_REQCTX_OFF_HOOK_FP` / `_HOOK_CTX`, `_sandhi_reqctx_new_a`); a policy-armed open skips the session cache. **1.12.4**: `SandhiClientTransport` (plain / TLS impls of send / recv / close over the record, formed from `kind` by `_sandhi_conn_transport` at each call; record layout unchanged). **1.13.1**: the request context gains `SANDHI_REQCTX_OFF_ALPN_H2` (size 56; `_sandhi_reqctx_alpn_h2` / `_set_alpn_h2`, ctx==0 → `_sandhi_alpn_advertise_h2`) and `_sandhi_reqctx_new_seeded_a`; the ALPN lists are one fenced-publish buffer (`_sandhi_alpn_wire_get`, replacing `_sandhi_alpn_init_wire` + the two list globals). **1.13.5**: the TLS open installs a cached session through `_sandhi_session_cache_install`. **1.14.0**: connection memory: a TLS conn in a recycled connection arena (`tls_connect_alloc_in`), a plaintext one a freelist block, both given back by `sandhi_conn_close`; struct 40 → 64 (owner, owner check, last used); `sandhi_conn_arena_count`; every connect through the stack-built `net_connect_nb` / `_nb6` (`_sandhi_conn_connect_any`). **1.14.12**: `TCP_NODELAY` on every connection the client opens. **1.14.13**: `_sandhi_wait_blind`, a wait's rule where the clock cannot be read. |
| `src/http/response.cyr` | 1146 | **M2 done** — Content-Length + chunked + close-delimited body framing. 0.7.1: `err_message` slot added (struct 40→48). **1.14.12**: `sandhi_http_err_reused` (struct 48 → 56). |
| `src/net/resolve.cyr` | 1024 | **M2 done** — native UDP DNS (RFC 1035). 0.7.2: random TXID; `_sandhi_resolve_name_eq` with compression-pointer following + 32-hop guard; answer-name match against question in the A + AAAA parsers; new `sandhi_resolve_ipv6` + `_sandhi_resolve_build_query_aaaa` + `_sandhi_resolve_parse_response_aaaa`; trace-wrap on both public verbs. Four P1 security items pulled forward from 0.9.x. **1.5.2** (Batch C2): TXID entropy switched from hand-rolled `/dev/urandom` (bare Linux syscall numbers — broke on AGNOS) to the portable stdlib `sys_getrandom` selector primitive (Linux/macOS/Windows/AGNOS #45); no `#ifdef`, no new dep. **1.14.0**: a lookup waits at most 5 s for its reply (`_SANDHI_RESOLVE_TIMEOUT_MS`), or what is left of a deadline (`_sandhi_resolve_*_tmo_a`); the UDP connect is stack-built. |
| `src/http/client.cyr` | 2126 | **M2 done** — POST/PUT/DELETE/PATCH/HEAD/GET, redirect following, options struct. 0.7.1: default UA + `Accept-Encoding: identity`; options gained `max_response_bytes`. 0.7.2: options gained `read_ms` / `write_ms`; `SANDHI_ERR_TIMEOUT` now raised; trace-wrap around `_sandhi_http_do`. 0.7.3: options gained `connect_ms` / `total_ms` (struct 40→56); `_sandhi_http_clamp_ms` deadline helper; per-hop budget for redirects. 1.1.2: `_sandhi_client_user_header_is_reserved` filter on `_sandhi_client_build_request_v` — caller-supplied `Host` / `Content-Length` / `Transfer-Encoding` / `Connection` dropped from user_headers (symmetric to `sandhi_headers_smuggle_dup` server-side at 0.9.1). 1.2.0 Batch A: `_a` variants for `_sandhi_http_do` / `_do_impl` / `_dispatch` / `_exchange` / `_exchange_keepalive` + fixed buggy `_sandhi_client_build_request_a` (was dropping `a`); proper `_sandhi_client_build_request_va` variadic threads `a` through `str_builder_*_a`; OOM guard after `str_builder_new_a`. Bare versions stay as back-compat wrappers passing `default_alloc()`. 1.2.1 Batches B+C: `_sandhi_http_follow_a` + `_sandhi_strip_sensitive_headers_a` thread `a` through every redirect hop and the cross-authority cred-strip; `_sandhi_http_dispatch_a`'s 1.2.0 follow-path TODO is now resolved. Internal-cascade orchestrators are fully `_a`-threaded. 1.2.2 Batch D: public-verb `_a` family — `sandhi_http_get_a` / `_post_a` / `_put_a` / `_patch_a` / `_delete_a` / `_head_a` thin wrappers calling `_sandhi_http_dispatch_a`. First consumer-visible end-to-end arena adoption. 1.2.3 Batch E: `_opts` family — `sandhi_http_get_opts_a` / `_post_opts_a`. 1.3.2: TLS 1.3 0-RTT plumbing — added `sandhi_http_options_allow_0rtt(opts, on)` / `_get_allow_0rtt(opts)` (options struct grew 64 → 72 bytes for the new slot), `_sandhi_method_is_replay_safe(method)` classifier (GET/HEAD/OPTIONS, case-sensitive). `_sandhi_http_do_impl_a` restructured to build request bytes BEFORE conn-open so they can be passed as early-data; calls new conn-open `_with_early_data_a` variants on the 0-RTT path. Both exchange paths (`_exchange_a` / `_exchange_keepalive_a`) gained a `sandhi_conn_0rtt_status(conn)` check at entry — ACCEPTED skips request-send, REJECTED/NOT_SENT go through normal send. `_sandhi_http_dispatch_a` save+restores `_sandhi_allow_0rtt` from `sandhi_http_options_get_allow_0rtt(opts)`. 1.3.3: new `_sandhi_fnv1a_mix(h, s)` running-byte-mixer + `_sandhi_compute_cred_digest(headers)` (FNV-1a over Authorization / Cookie / Proxy-Authorization values with per-header marker prefix; returns 0 when no cred-bearing headers). `_sandhi_http_dispatch_a` save+restores `_sandhi_cred_digest = _sandhi_compute_cred_digest(headers)` for the duration of the dispatch — propagates into `_sandhi_conn_finalize_with_early_data_a`'s cache-key calls so different auth contexts don't share a cached session. **1.6.9**: `_sandhi_http_dispatch_a` replaces the global save/restore of allow_0rtt / cred_digest / tls_policy with an **arena-allocated per-call request context** (`SANDHI_REQCTX_*`); `_sandhi_http_do_a` / `_follow_a` / `_do_impl_a` thread the `ctx` pointer down through conn-open + finalize + the policy pre/post-open helpers so concurrent dispatches on separate OS threads are race-free (thoth bite). **1.10.5**: options struct 80 → 96 bytes for the stream idle turn (`sandhi_http_options_idle_ms` / `_idle_cb` + getters). **1.10.7**: the exchanges keep the real byte count on the must-close path (no `strlen()`), map a truncated body to PROTOCOL, and tell the framing reader about HEAD. **1.13.6**: `_sandhi_http_hop_headers_a`: both redirect drivers recompute each hop's credential digest. **1.14.0**: `_sandhi_http_do_impl_a` asks the pool before DNS, starts `total_ms` before it, and retries a stale pooled conn once; `_sandhi_http_open_a`; one exchange core (`_sandhi_http_exchange_io_a`) with deadline-armed writes (`_sandhi_conn_send_all_dl`); the over-cap message; the Host header written into `a`. **1.14.12**: the keep-alive exchange takes its two rules from the pool. |
| `src/http/pool.cyr` | 1656 | **0.8.x** — per-route connection pool. Backs HTTP/1.1 keep-alive and HTTP/2 stream multiplex from one struct ([ADR 0003](../adr/)); opt-in via `sandhi_http_options_pool`. **1.7.1** reads in whole-TLS-record 16 KiB steps (`_sandhi_http_recv_framed`) **1.10.7**: `_sandhi_http_recv_framed` takes `no_body` + `close_cell`; HEAD / 204 / 304 complete at the header block; EOF before a declared body ends is `_SANDHI_RECV_TRUNCATED`. **1.13.0**: a per-pool `lib/sync.cyr` mutex (`SANDHI_POOL_OFF_MUTEX`, struct 56 B) around take / put / has-idle / close and the h2 glue; closes run after release. **1.14.0**: route keys built in the caller's frame; the vectors hold conns (no idle record); a closed plaintext conn is discarded at take; `_sandhi_http_recv_framed_a` grows its buffer from 16 KiB, parses the framing into `a`, refuses a declared length over the cap and arms each read from the deadline (`_sandhi_conn_recv_dl`). **1.14.12**: the put-back and the resend rule, for the buffered verbs and the streams (`_sandhi_pool_settle`, `_sandhi_pool_resend_ok`). **1.14.13**: `sandhi_http_pool_free`. |
| `src/http/sse.cyr` | 671 | **M3.5 done** — WHATWG SSE event parser |
| `src/http/stream.cyr` | 1335 | **M3.5 done** — streaming HTTP + incremental chunked decoder + callback-per-event dispatch. 0.7.1: `sandhi_http_stream_opts` honors `max_response_bytes`. 0.7.2: also honors `read_ms`/`write_ms`; EAGAIN→TIMEOUT in read+body loops. 0.7.3: connect_ms + total_ms threaded via `sandhi_conn_open_fully_timed` + per-recv deadline check in body loop. **1.6.5**: `_sandhi_chunk_parse_size` skips a leading CRLF/LF (folded into the consumed offset) so a chunk's trailing CRLF arriving **split across a recv boundary** re-syncs instead of spinning on `-1` until the buffer overflows — a latent bug shared with this SSE path, surfaced while hardening the download path against large chunked bodies (new split-CRLF unit tests fail pre-fix). **1.10.5**: idle turn (`_sandhi_stream_idle_wait`, a `fd_wait_ready` readiness wait before each body read, never a shorter SO_RCVTIMEO); the chunked path keeps ONE decode buffer for the stream (it lost an event split across two reads and reserved `cap` bytes per read); the chunked decoder never writes past its output's room. **1.10.7**: opens with its own request context. **1.14.0**: every read and write bounded by the deadline (`_sandhi_conn_recv_dl`, `_sandhi_conn_send_all_dl`). **1.14.12**: streams on the pool in their options (`_sandhi_stream_leg_a`, `_sandhi_strm_reusable`, `_sandhi_strm_trailers`); a HEAD has no body; result struct 32 → 56. |
| `src/http/download.cyr` | 560 | **1.6.4 new** — binary streaming download to an fd or byte-sink. The non-SSE counterpart to `stream.cyr`: streams the response body to `cb(ctx, buf, len)` (or an fd) without ever fully buffering it — flushes decoded bytes per pass + resets fixed-size work buffers, so resident memory is bounded regardless of artifact size. Composes `stream.cyr`'s header drain + chunked decoder + buffer helpers and `client.cyr`'s redirect-follow (https→http downgrade refused; cred-strip across authorities). Only a 2xx final streams; non-2xx returns its code with `err_kind=REMOTE`, no body written. First consumer: takumi source download. **1.6.5**: deliberately **ignores `opts.max_response_bytes`** — that field bounds an in-memory buffer the streaming path doesn't have, and inheriting the buffered client's 256 KiB default was capping downloads at 256 KiB (consumers bound via the sink `<0` or `total_ms`). Live gate `programs/_download_probe.cyr` proves a 10.4 MB redirected tarball round-trips to disk. **1.10.7**: opens with its own request context. **1.14.0**: every read and the request write bounded by the deadline. |
| `src/http/cookie.cyr` | 1860 | **1.15.0 new** — the cookie jar (RFC 10025): the readers of `Set-Cookie` and its date, hosts and sites, the jar and its room, rules, sending, taking, list, saving and loading, a request's three options ([ADR 0006](../adr/0006-the-cookie-jar.md)). |
| `src/rpc/json.cyr` | 1181 | **M3 done** — nested JSON build + dotted-path extract |
| `src/rpc/dispatch.cyr` | 874 | **M3 done** — JSON-over-HTTP + dialect-aware error envelopes. 0.7.2: trace-wrap on `sandhi_rpc_call` / `_with_headers`. **1.6.3**: endpoint-keyed default TLS-policy registry (`sandhi_rpc_set_default_tls_policy` / `_clear` / `_get` / `_clear_all`; lazily-alloc'd fixed-cap table in `default_alloc`, cap 16) — `_sandhi_rpc_http_send` reworked into `_sandhi_rpc_http_send_a` that longest-prefix-resolves the policy for the URL and threads it through `_sandhi_http_dispatch_a` via an opts struct (opts==0 → byte-identical to the pre-1.6.3 bare `sandhi_http_*` path). Closes the yantra-M8 wd-rpc-no-tls-policy issue. |
| `src/rpc/webdriver.cyr` | 363 | **M3 done** — W3C WebDriver surface (sessions, navigation, elements, exec). 1.2.4 Batch F: 14 public `_a` verbs + 2 internal helper `_a` variants threading allocator through URL build, JSON envelope, and `sandhi_rpc_call_a`. |
| `src/rpc/appium.cyr` | 225 | **M3 done** — Appium extensions (contexts, app lifecycle, mobile exec). 1.2.4 Batch F: 11 public `_a` verbs threading allocator through URL build, JSON envelope, and `sandhi_rpc_call_a`. |
| `src/rpc/mcp.cyr` | 339 | **M3 done** — MCP-over-HTTP transport (JSON-RPC 2.0 envelope). 1.2.4 Batch F: 5 public `_a` verbs (`call`, `call_with_headers`, `result_raw`, `error_message`, `stream`) + internal `_sandhi_mcp_build_request_a`. `sandhi_rpc_mcp_error_code` intentionally NOT paired (no allocation). **1.6.3**: `sandhi_rpc_mcp_stream_a` carries the endpoint-keyed default TLS policy onto the long-lived SSE channel via `sandhi_http_stream_opts_a` (was bare `sandhi_http_stream_a`). |
| `src/rpc/mod.cyr` | 14 | dialect-index module |
| `src/discovery/service.cyr` | 90 | **M4 done** — service + resolver type vocabulary |
| `src/discovery/chain.cyr` | 61 | **M4 done** — fallback sequence of resolvers |
| `src/discovery/daimon.cyr` | 297 | **M4 done** — HTTP-backed resolver against daimon registry |
| `src/discovery/local.cyr` | 672 | **M4** — mDNS link-local resolver; unicast (QU-bit) query shipped (0.9.3). **1.5.5**: opt-in multicast (QM) resolver `sandhi_discovery_local_mc_resolver[_a]` + `_mc_available` over cyrius 6.2.7's `net_join_multicast` primitives — **two-socket split** (unconnected RX + connected TX) to dodge the connect()-source-filter that sank the 1.5.4 attempt; verified live (loopback receive test); QU stays default; agnos degrades to QU. **1.6.12**: the default QU path's connect()-source-filter bug is FIXED — it now shares the two-socket helper `_sandhi_local_query_2sock_a` (unconnected group-joined RX + TX bound to 5353 so the responder's unicast reply lands on RX's port; group-join also catches a multicast answer; ID=0 — old random TXID never matched mDNS's ID=0). Module reordered so the RX/recv helpers precede the resolvers. `sandhi_discovery_local_available()` now AGNOS-aware (0 there — joins the group now). Validated by the new `discovery/local/qu_unicast` loopback dispatch gate (unconnected RX receives a unicast datagram with a connected TX coexisting via SO_REUSEPORT). |
| `src/discovery/register.cyr` | 69 | **M4 done** — publish/withdraw via daimon |
| `src/discovery/mod.cyr` | 21 | dialect-index module |
| `src/tls_policy/policy.cyr` | 311 | **M5 done** — policy struct + constructors + combine |
| `src/tls_policy/fingerprint.cyr` | 179 | **M5 done** — SPKI hex normalize / compare / encode helpers |
| `src/tls_policy/apply.cyr` | 406 | **M5 done** — TLS policy enforcement (default / pinned / mTLS / trust-store); 0.9.3 enforcement, 1.3.0 typed ALPN wrapper, 1.4.2 ALPN-read + SPKI-pin onto typed backend-agnostic `tls.cyr` verbs (`tls_get_alpn_selected` / `tls_get_peer_spki_der`). SPKI digest uses sigil `sha256` (deps declared 1.4.3). **1.6.0 (Batch A1)**: trust-store + mTLS migrated off `tls_dlsym("SSL_CTX_*")` onto the typed backend-aware verbs `tls_ctx_load_verify_locations` / `_use_certificate_file` / `_use_private_key_file` (cyrius 6.2.8) — native now **enforces** them (was fail-closed since 1.4.7); `enforcement_available()` is backend-aware-true; the `_sandhi_apply_*_fp` dlsym cache + `_sandhi_apply_resolve_fns` removed. **1.10.7**: pre/post-open arm the hook in the caller's context; `sandhi_conn_open_with_policy` uses a context of its own. **1.13.1**: the hook's ALPN list follows the open's context (`_sandhi_reqctx_alpn_h2`). |
| `src/tls_policy/alpn.cyr` | 87 | **1.3.0** — ALPN advertise list + `sandhi_conn_alpn_is_h2`; the typed wire builder both the client and the server handshake share |
| `src/tls_policy/session_cache.cyr` | 570 | **1.3.1 new** — process-wide singleton cache for `SSL_SESSION*` keyed by `(sni_host, hook_fp_hex)`. Composes cyrius v5.10.21's `tls_get_session` / `tls_set_session` / `tls_session_free` + capability probe + v5.10.27's staged-connect API. Default-OFF; opt-in via `sandhi_session_cache_enable(1)`. Cache uses `default_alloc()` — sessions outlive any per-request arena. 1.3.3: cache key extended to `(sni_host, hook_fp_hex, cred_digest)`; default `cred_digest=0` preserves the 1.3.1 / 1.3.2 cache-key shape. **1.4.0**: TTL + max-size eviction (`set_max_size` / `set_max_age_ms` defaults 256 / 24h); entry struct `[session, last_used_ms]` (16 B, default_alloc); eviction-on-insert (oldest `last_used_ms`); age-check-on-lookup; touch-on-hit for LRU semantics; `sandhi_session_cache_clear()` to drop all entries; `_evict_count` / `_age_evict_count` counters; `_supported()` capability getter (separated from `enable()`); **`enable()` contract relaxed** (always succeeds modulo OOM — cache initializes regardless of TLS capability). Also fixes the silent 1.3.1 `hashmap_*` (now `map_*`) naming bug + the `_key_a` 1-byte-stack-buffer `strlen` read-past (now uses `str_builder_add_byte`). Bundled three causally-linked fixes per cyrius v5.10.0 "shared cascade" rule. **1.13.5**: a `lib/sync.cyr` mutex (`_sandhi_session_cache_mutex`, CAS-published) guards the map, entries and counters; `_sandhi_session_cache_install` installs a session under it; the verbs' bodies are `_lookup_locked` / `_store_locked` / `_clear_locked`. **1.13.6**: keys rendered into a stack buffer (`_sandhi_session_cache_key_into`), copied to the heap only for a new entry. |
| `src/tls_policy/mod.cyr` | 89 | dialect-index module |
| `src/server/mod.cyr` | 5868 | **M1 done** — verbatim lift from `lib/http_server.cyr`. 0.7.2: `sandhi_server_options_*` struct + `_run_opts`; per-connection SO_RCVTIMEO (slowloris guard; 30 s default). 1.2.7 Batch G: 4 server `_send_*` `_a` paint pairs + OOM guards. **1.4.9**: `max_conns` now enforced via the new epoll-cooperative `sandhi_server_run_async` (`lib/async.cyr`; batched accept, per-handler arena buffers); sync `_run`/`_run_opts` unchanged. **1.4.10**: async DoS fix (dropped the infinite `async_await_readable`; floored `idle_ms` > 0) + `async_new()` null-checks. **1.5.1**: listen-fd `O_NONBLOCK` fcntl wrapped in `#ifndef CYRIUS_TARGET_AGNOS` (AGNOS transport seam). **1.6.2**: listen-fd non-blocking now composes stdlib `sock_set_nonblocking` (cyrius 6.2.10; Darwin-correct flag value + agnos no-op) — the raw `O_NONBLOCK` fcntl + the `#ifndef` guard are gone. **1.6.6**: SIGPIPE server-DoS fix (yeo-cy-test probe) — both serve loops install `SIG_IGN(SIGPIPE)` at startup via `_sandhi_server_ignore_sigpipe()` (raw `rt_sigaction`, Linux x86_64 13 / aarch64 134; the one place the server path reaches past a stdlib helper, since `sock_send` is `MSG_NOSIGNAL`-less and stdlib has no `signal_ignore`). macOS/win no-op (ESYSXLAT lacks `sigaction`), agnos moot. Also corrected the stale `sandhi_server_run_async` "~32 B/conn leak" header (1.5.3 already fixed it). **1.6.7**: routing layer (`sandhi_server_route_match` + `:name` param capture into a caller-owned stack buffer; thin route table `sandhi_router_new`/`_add`/`_dispatch` + `sandhi_server_router_handler`) + **thread-pool serve mode** `sandhi_server_run_pooled` (fixed `max_conns`-sized worker pool fed by a bounded `chan_*`; true multi-core parallelism; same handler shape + SIGPIPE/SO_RCVTIMEO/smuggling guards). Both SecureYeoman-driven, lifted from the yeo-cy-test reference; pure stdlib composition (`thread`/`chan_*`/`fnptr`). Module 882 → 1312 lines. **1.6.8**: **server-side TLS** — options `_tls`/`_get_tls` + `_backlog`/`_get_backlog`; transport seam `SandhiConn` (`conn_plain`/`_is_tls`/`_fd`/`conn_write`/`recv_request_c`); conn-aware send (`send_response_c`/`send_status_c`) + routing (`router_dispatch_c`/`router_handler_c`/`_cp`); serve loops `run_tls` + `run_pooled_tls`. All TLS I/O on the backend-agnostic `tls_write`/`_read`/`_close` contract via the 24-byte shim `[nctx,0,fd]`; only the handshake bootstrap (`_sandhi_server_tls_handshake`) composes the native server primitives (`tls_native_new_server`/`_set_alpn`/`_server_load_creds`/`_accept`). Handoff-depth fix: `run_pooled`/`run_pooled_tls` size the listen backlog + handoff channel by `backlog` (decoupled from worker count). Module 1312 → 1812 lines. **1.6.10**: server-TLS handshake migrated onto cyrius 6.2.37's backend-agnostic `tls_accept_alloc_in` + `tls_accept_complete` — **no native-server symbol reached anymore** (`_sandhi_server_tls_handshake_a`); ALPN rides the reused client `_sandhi_alpn_hook` + `_sandhi_alpn_h11_wire` (`tls_set_alpn` dispatches the backend). Both serve loops take a per-connection `arena_allocator(SANDHI_SERVER_TLS_ARENA_CAP)` (128 KiB) and `reset_via` it per connection → **flat RSS** (the 1.6.8 per-conn growth is gone). Closes both filed cyrius-side server-TLS prereqs. Module 1812 → 1842 lines. **1.10.5**: the chunked-response verbs write through `sock_send_all` and return 0 or the negative write result (`-EPIPE` for a client that has gone). **1.10.6**: the SIGPIPE guard composes stdlib `signal_ignore` (covers macOS; the raw Linux `rt_sigaction` is gone), and `send_status` / `send_response` / `send_204` return their write results too. **1.10.7**: whole-request budget `request_ms` (poll-bounded reads, `tls_set_deadline` on TLS, 408); `sandhi_router_dispatch_c_a`; the pooled TLS worker creates and publishes the per-request arena. The pooled loops serve inline where the stdlib channel cannot hand off across threads (`_sandhi_server_pool_inline`; macOS, Windows, agnos). **1.10.10**: `sandhi_server_last_failure` + the `SANDHI_SERVER_FAIL_*` record in the options struct (96 → 112 B); `run_opts` / `run_async` close the listen socket on a failed bind or listen. **1.10.11**: a Windows arm for the accept-error classifier's errno set, and `_SANDHI_ERRNO_ECONNRESET` (retried) on every target. **1.11.0**: the pooled loops count the workers `thread_create` started (via `_sandhi_server_spawn_worker`): none fails the start with `SANDHI_SERVER_FAIL_THREAD`, fewer than `max_conns` logs a sakshi WARN; a worker exiting at start-up for lack of memory logs one too. **1.11.1**: the start-up handshake: each worker reports READY / FAILED in its own slot and the accept thread waits for every report (`_sandhi_server_pool_await_start`, bounded by `SANDHI_SERVER_POOL_START_MS`), so the decision counts ready workers; none ready from threads that started is ALLOC. **1.12.0**: its `while (1 == 1)` loops are `loop`, and `run_async`'s accept drain and the TE matcher use `break`. **1.12.1**: its 23 never-written private knobs (the `_SANDHI_ERRNO_*` arms, `_SANDHI_SIGPIPE`, `_HSV_CL_MAX`, …) are `const`. **1.12.2**: its six private predicates (`_hsv_iceq`, `_sandhi_server_cstr_eq`, `_stop_requested`, `_accept_polls`, `_pool_inline`, `_wait_request`) return `bool`. **1.12.3**: `SandhiServerTransport` (plain / TLS impls over the `SandhiConn` record, which carries a `dyn` after its public prefix; `SANDHI_CONN_SIZE` 40); the TLS request loop is `_sandhi_server_tls_recv_request`. **1.13.1**: the handshake takes its http/1.1 ALPN list from `_sandhi_alpn_wire_get` and fails on its OOM. **1.13.2**: `content_length`, `has_cl_te_conflict` and `has_unsupported_te` read the header value in place (`_hsv_header_span` / `_hsv_span_at` / `_hsv_has_header`) and allocate nothing; `find_header_a` copies through the same span. **1.14.0**: `idle_ms` bounds the request wait and is the send timeout (`_sandhi_server_arm_idle`); `sandhi_server_options_max_conns_per_peer` (peer table, options struct 112 → 120); chunked request bodies (`_hsv_request_step`, `_hsv_chunked_scan`, `_hsv_dechunk_request`; `SANDHI_SERVER_ERR_MALFORMED`). **1.14.7**: a pooled start's slots, worker arguments and peer table are one lib/freelist block freed by its last thread (`_sandhi_pool_rec_*`); peer tables lock one shared mutex and are freed with their loop. **1.14.13**: `run_async` asks again for its next runtime (`_sandhi_async_next_rt`). **1.14.14**: a TLS start tries its credentials (`_sandhi_server_tls_start_check`); `Allow` on the 405 (`_hsv_405_head_a`); `sandhi_server_send_head{,_a,_c,_c_a}`; `sandhi_server_options_answer_ms` (`_sandhi_server_send_all`, `_sandhi_send_within`, a thread-local record for the fd senders, `answer_ms` in a TLS SandhiConn; options struct 120 → 128, SandhiConn 40 → 48). |

Build outputs:
- `build/sandhi-smoke` — link-proof smoke program.
- `scripts/programs-compile-check.sh` (1.11.2, **CI gate**) — builds every `programs/*.cyr`
  into `build/programs/`; fails on a failed build or an undefined-function warning.
- `scripts/surface-link-check.sh` (1.11.2, **CI gate**) — links `&fn` of every fn in
  `[lib].modules` under `CYRIUS_DCE=1` (in `build/surface/`), with a negative control.
- `build/dns-probe` — ad-hoc live DNS check (not part of test suite; `cyrius run programs/dns-probe.cyr <host>`).
- `build/http-probe` — ad-hoc live HTTP/HTTPS round-trip (`cyrius run programs/http-probe.cyr <url>`).
- `build/_policy_runtime_probe` — live-network TLS-policy gate (CI step).
- `build/_server_pool_probe` — live gate (1.6.7): forks a pooled+routed server and asserts routing (`:id` capture / 404 / 405), a rapid burst, and slow-client isolation over loopback (no network).
- `build/_server_tls_probe` — live gate (1.6.8, **wired into CI**): forks a pooled **TLS** server (Ed25519 fixtures in `programs/_tls_fixtures/`) and drives it with sandhi's own client over real TLS 1.3 — `[1]` trust-store-anchored *sequential* burst 200+body, `[2]` default-policy client **rejected** (verify not bypassed), `[3]` accept-loop isolation (a *plaintext* silent socket pins a worker; others still serve). **1.7.0** added `[4]` (forks pairs of clients handshaking simultaneously against the 4-worker pool); **1.8.1** promotes it to **gating** — the 6.4.49 pin's sigil 3.11.1 auto-banks a per-thread crypto-scratch lane (since 3.9.7), fixing the 2026-06-28 scratch race, so `[4]`'s 16 simultaneous handshakes now all survive (was 0/16 through 1.7.0) and a shortfall reds CI. Pure loopback, skip-cleanly if TLS unavailable / fixtures missing.
- `build/_stream_idle_gate` — live gate (1.10.5, **wired into CI**): forks a pooled TLS server that streams one SSE event, stays silent, then sends a second; asserts the idle turns, the `read_ms` bound and the idle-off path over real TLS 1.3. Times in units of `argv(1)` ms (100 in CI; `1000` runs the issue's literal 15 s / 40 s figures).

`dist/sandhi.cyr` regenerated via **`cyrius distlib --all`** each release (**31,238 lines at v1.15.0**; 28,520 at v1.14.15 – v1.14.16, 28,502 at v1.14.14, 28,057 at v1.14.13, 26,447 at v1.14.5, 26,043 at v1.14.4, 25,894 at v1.14.3, 25,446 at v1.14.2, 18,654 at v1.14.0, 17,804 at v1.13.7); CI gates that it stays in sync with `src/`. Profile bundles at v1.15.0: `tls` 3,783 / `server` 8,575 / `rpc` 15,997 / `discovery` 13,380; at v1.14.15 – v1.14.16: `tls` 3,526 / `server` 8,400 / `rpc` 15,118 / `discovery` 12,532 lines (v1.14.5: 3,248 / 7,289 / 14,340 / 11,797; v1.14.0: 2,654 / 5,768 / 9,699 / 8,324). Since cyrius 6.5.x each bundle also emits a tracked **`.deps` sidecar** (at v1.14.0, under compile-verified sidecars: `dist/sandhi.deps` 22 stdlib leaves; `-tls` 13 / `-server` 19 / `-rpc` 19 / `-discovery` 19 (1.14.0: `-tls`, `-server`, `-rpc` and `-discovery` gained `freelist`, for the plaintext conn blocks; 1.13.7: the full, `rpc` and `discovery` bundles gained `slice`, for the parsers' bounds-checked reads; 1.13.6: the full bundle gained `freelist`, for the HPACK tables' entries, and `-tls` dropped `str` with the session cache's string builder; 1.13.5: `-tls` and `-server` gained `sync`, for the session cache's mutex; 1.13.1: all five gained `atomic`, for the ALPN lists' fenced publish; 1.13.0: full / `rpc` / `discovery` gained `sync`). `-server` gained `sakshi` and `fmt` at 1.11.0 (the degraded-pool warning); the rest are unchanged since 1.10.8, and were 28 / 10 / 13 / 14 / 14 at 1.10.7), and since 6.6.18 every bundle opens with a compile-verified `# Requires` include block so it is raw-includable, and CI's drift check covers the whole `dist/` tree plus `git status --porcelain dist/` so a newly-emitted untracked sidecar cannot slip through. **1.8.0** adds four **profile bundles** — `dist/sandhi-{tls,server,rpc,discovery}.cyr` via `cyrius distlib <profile>` against the new `[lib.<profile>]` sections — subset libraries (~2.1k / ~3.2k / ~8.2k / ~7.0k lines) for slice-specific consumers, regenerated each release alongside the full bundle.

## Tests

**9,199 assertions green** across thirteen suites at 1.15.0 on Linux (CI runs all thirteen, plain and optimized; 6,298 across eleven at 1.14.14 – 1.14.16, 6,172 at 1.14.13, 6,104 across ten at 1.14.12, 5,715 at 1.14.11, 5,559 at 1.14.9 – 1.14.10, 5,555 at 1.14.8, 5,436 at 1.14.7, 5,416 at 1.14.5, 5,395 at 1.14.4, 5,365 at 1.14.3, 5,305 at 1.14.2, 5,238 at 1.14.1, 3,394 across five at 1.14.0, 3,330 at 1.13.7). The 1.15.0 counts: sandhi 1,154, h2 1,798, alloc 677, rpc 500, server 437, client 720, h2_live 302, stream 626, discovery 77, clock 34, answer 1,796, cookie 1,077, raw include 1 (under wine 9,021). With `CYRIUS_POISON`: alloc 684, server 432, h2_live 301 and cookie 1,072 (its five rows on overwritten memory are left out there, for that mode fills the memory itself), the others as without it. The 1.14.14 – 1.14.16 counts: sandhi 1,137, h2 1,798, alloc 677, rpc 500, server 437, client 720, h2_live 293, stream 626, discovery 77, clock 32, raw include 1 (under wine 6,123). With `CYRIUS_POISON` (1.14.15 – 1.14.16): alloc 684, server 432 and h2_live 292, with nine rows left out by name, in six lines; the others as without it. The 1.14.13 counts: sandhi 1,137, h2 1,798, alloc 677, rpc 500, server 314, client 720, h2_live 293, stream 626, discovery 77, clock 29, raw include 1 (under wine 6,016). The 1.14.12 counts: sandhi 1,137, h2 1,798, alloc 643, rpc 500, server 309, client 720, h2_live 293, stream 626, discovery 77, raw include 1 (under wine 5,982). The 1.14.9 – 1.14.10 counts: sandhi 1,122, h2 1,794, alloc 631, rpc 500, server 284, client 662, h2_live 227, stream 265, discovery 73, raw include 1. The 1.14.8 counts: sandhi 1,122, h2 1,794, alloc 631, rpc 500, server 284, client 658, h2_live 227, stream 265, discovery 73, raw include 1 (under wine 5,454). The 1.14.5 counts: sandhi 1,122, h2 1,794, alloc 631, rpc 397, server 270, client 642, h2_live 227, stream 265, discovery 67, raw include 1. The 1.14.1 suites: `tests/server.tcyr` **264**, `tests/client.tcyr` **551**, `tests/h2_live.tcyr` **227**, `tests/stream.tcyr` **265**, `tests/discovery.tcyr` **63** (under wine 258 / 524 / 227 / 256 / 49). Per-suite history of the older five:

- `tests/sandhi.tcyr` — **1,122** at 1.14.1; **1,113** on Linux (+36 at 1.14.0, `server/1140/*`: the idle worker, the send timeout, the per-peer cap, chunked request bodies end to end and a byte at a time; +11 at 1.13.7: the headers and DNS over-read rows, the NUL-field row; 1,048 at 1.13.1; +18 in `server/framing/no_global_heap`). On Windows (CI's `windows` job since 1.11.3; measured under wine) **1,097**, all passing; as aarch64 under qemu (since 1.12.3) **1,113**, all passing. On Windows the fd-leak checks and the AF_UNIX closed-peer rows skip, and the Windows errno rows run. Coverage: headers / URL / response / client + redirect security (cred-strip cross-authority, https→http refusal, 303→GET) / DNS / discovery (incl. the 1.5.5 mDNS QM wire checks + a loopback live receive round-trip) / TLS policy + fingerprint (incl. the 1.6.0 native trust/mTLS enforcement-available + pin-available flips) / SSE / streaming (incl. the 1.6.5 split-inter-chunk-CRLF decoder fix — leading-CRLF parse + split-across-append round-trip, both fail pre-fix) / **download** (1.6.4: result accessors, fd-sink temp-file round-trip + write-error signal, redirect-target resolver across 302/200/follow-off/hops-exhausted/no-Location/downgrade-sentinel) / **server SIGPIPE guard** (1.6.6: `_sandhi_server_ignore_sigpipe()` returns 0 + idempotent) / **server routing** (1.6.7: `route_match` exact/`:name`-capture/segment-count/non-absolute, `_param_int` numeric+non-numeric→-1+oob, router add/cap-full, `router_dispatch` 200/404/405 + query-strip — 28 assertions) / **server TLS** (1.6.8: options `_tls`/`_get_tls` + `_backlog` decouple/floor, `SandhiConn` plain accessors + `conn_write`/`send_*_c` over a /dev/null conn, conn-aware `dispatch_c`/`router_handler_c` 200/404/405 — 22 assertions) / **client dispatch thread-safety** (1.6.9: the `_sandhi_reqctx_*` per-call request context — ctx==0 module-global fallback + per-call isolation, proving a context's open-error / cred-digest don't leak into a sibling context or the module global — 14 assertions) / **mDNS QU receive** (1.6.12: the `discovery/local/qu_unicast` loopback dispatch gate — an unconnected RX receives a unicast reply with a connected TX coexisting on the same port via `SO_REUSEPORT` — 1 assertion).
- `tests/h2.tcyr` — **1,794** at 1.14.1; **1,716** (+25 at 1.13.7: the size-update cap, the integer bound, the HPACK over-read row, the HPACK NUL row) — HPACK static + Huffman (RFC 7541 C.4.1) / frame wire format / conn lifecycle / request-encode + roundtrip / response-decode / pool routing.
- `tests/alloc.tcyr` — **622** at 1.14.1; **501** (+28 at 1.14.0, `alloc/1140/*`: heap-flat `_a` requests with and without a pool, a pooled conn surviving an overwritten arena, the growing receive buffer, the over-cap messages, `total_ms` against a silent plaintext and TLS server, the stale pooled-conn retry; on Windows 500; +7 at 1.13.7, `test_h2_response_hpack_bounded`; +71 at 1.13.6, `alloc/1136/*`: the session key, the redirect digest, and 52 in `h2_completeness` over a scriptable loopback peer; on Windows 465, the SOCK_SEQPACKET row skipping; +12 at 1.13.5, `alloc/1135/session_cache_threads`, threaded on Linux, Windows and aarch64; +10 at 1.13.4, `alloc/1134/hpack_tables_first_use`, threaded on Linux, Windows and aarch64; +17 at 1.13.3, `alloc/1133/h2_conn_shared_by_threads`, which runs on Linux, Windows and aarch64; +3 at 1.13.1, `alloc/1131/auto_dispatch_leaves_globals`) — per-request-arena round-trips + reset + OOM (`fail_after_n_allocs`) for every `_a` verb; session-cache eviction (1.4.0). (1.6.1: the conn-timeout test now asserts `_sandhi_conn_set_timeout_ms_a` is arena-independent — it composes the stdlib `sock_set_*_timeout` setters — rather than the retired arena-allocates-timeval behaviour; net −1 vs 343.)
- `tests/cookie.tcyr` — **1,077** (new at 1.15.0) — the cookie jar: dates, fields, hosts and sites, every reason for a refusal, each limit at, under and over it, rules, `SameSite` against the page's site, the clock, memory and threads; then a scripted server for every verb, redirects over two hosts, streams, RPC, and the key of a TLS session. In the poison mode it also counts the blocks that a freed jar leaves.
- `tests/answer.tcyr` — **1,796** (new at 1.15.0) — what an answer tells beside its status and body: its address, a coding undone by the program's function, a POST after a redirect, why TLS failed, TLS 1.2 on the second try.
- `tests/clock.tcyr` — **34** (+2 at 1.15.0: the reason of a TLS failure without a clock, and the cookie jar's) — **32** at 1.14.16 (new at 1.14.13, 29; +3 at 1.14.14: a server's answer under `answer_ms`, and `run_async`; Linux only; skipped by name on macOS and Windows, and under qemu-user, which has no seccomp) — each wait of sandhi's own, in a child that has refused itself `clock_gettime`, with a silent peer and under a signal every 20 ms; the public paths through `run_opts`, `run_pooled`, `run_async` and a stream with idle turns; a pool's close.
- `tests/sandhi_raw_include.tcyr` — **1** (1.10.8) — `include "dist/sandhi.cyr"` plus the assert framework and nothing else; CI builds it with `--no-deps` so the `[deps] stdlib` auto-prepend cannot mask a missing requires block.
- `tests/rpc.tcyr` — **389** at 1.14.3 (+60 `rpc/1143/merge_patch_*`: every RFC 7396 Appendix A case, names, refusals, allocation), **329** at 1.14.1 (**63** at 1.14.0) — JSON builder/extractor, RPC dispatch err-envelope, WebDriver URL helpers, MCP envelope, **+ the 1.6.3 endpoint-keyed TLS-policy registry** (set/get/replace, longest-prefix + host-boundary guard, scheme-agnostic resolve, clear/clear-all/nested-survives-sibling-clear, 16-endpoint cap + replace-at-cap).

Beyond unit tests: `programs/_policy_runtime_probe.cyr` is a live-network TLS-policy gate (CI step; skip-cleanly offline) — default round-trip, wrong-pin fail-closed, bogus-CA load-refuse, and (**1.6.11**) loadable-wrong-CA handshake **verify-fail** (gate `[5]`: proves native verifies the server chain against a custom anchor — the custom store replaces the system trust, so a CA that doesn't sign the server fails the handshake with err=TLS). **1.4.5** adds `programs/_https_native_loop_gate.cyr` — the P1 regression gate (N≥4 sequential native `sandhi_http_get` must not crash; built `-D CYRIUS_TLS_NATIVE`; targets 1.1.1.1; skip-cleanly offline) + `programs/_backend_probe.cyr` (backend-selection smoke). **1.6.5** adds `programs/_download_probe.cyr` — a live gate that follows the github→codeload redirect, streams the binary body to a temp fd via `sandhi_http_download`, then re-reads the file and asserts `on-disk bytes == reported bytes` at status 200 (skip-cleanly offline; `argv(1)` overrides the target — validated against a 258 B and a 10.4 MB artifact). **1.6.8** adds `programs/_server_tls_probe.cyr` — the **server-side TLS live gate, wired into CI**: forks a pooled TLS server (Ed25519 fixtures in `programs/_tls_fixtures/`) and drives it with sandhi's own client over real TLS 1.3 (trusted *sequential* burst 200+body, untrusted default-policy rejected, plaintext-socket accept-loop isolation); **1.7.0** added the `[4]` concurrent-handshake watch; **1.8.1** promotes `[4]` to **gating** (sigil 3.11.1's per-thread crypto-scratch banking fixed the race — 16/16 simultaneous handshakes survive against a 4-worker pool on the 6.4.49 pin, was 0/16). Pure loopback, skip-cleanly if TLS unavailable / fixtures missing. Per-program fixup-cap pressure (architecture/001) keeps some coverage in standalone `programs/_*_probe.cyr`.

Fuzzing (**1.8.2**, `cyrius fuzz`, **gating in CI**; since **1.13.7** also `cyrius fuzz --poison=ab`): **18/18 green at 1.15.0** (`content_coding`, `redirect`, `cookie` new; also in the optimized build), 15/15 at 1.14.5 (since 1.14.3; 14/14 at 1.14.1 – 1.14.2, 9/9 at 1.14.0), plain and A/B; 1.14.3 added `fuzz/merge_patch.fcyr`. Since 1.13.7 `hpack` / `headers` / `dns` are seeded mutation corpora (20,000 / 10,000 / 20,000 cases, `fuzz/fz_driver.cyr`) that print a digest of every answer and name a failing case and seed (`FZ_CASE=<k>` replays it); on the 1.13.6 source they caught the size update past 4096 and the NUL header field. (Since 1.13.6 every harness draws from the LCG's high bits) — the 8 `fuzz/*.fcyr` harnesses (the differential `server_request` new at 1.13.2) plus `tests/sandhi.fcyr`; hand-authored adversarial harnesses over the untrusted-input parsers (`url` / `headers` / `response`+chunked-decoder / `dns` A+AAAA / `hpack` / `sse` / `json`), each asserting crash/hang/OOB-freedom on malformed / oversized / boundary / embedded-CR-LF-NUL corpora (deterministic PRNG seeds — no network/time). Standouts: the chunked decoder (1.6.5 split-CRLF site) via `sandhi_http_response_parse`, DNS name-compression pointer loops, HPACK varint-continuation bombs, JSON deep-nesting recursion. All 7 green; no defect surfaced (regression guard). First round; expand per the roadmap's standing watches.

Backend-agnostic note: the four `.tcyr` suites are unit tests (parsing / headers / wire format) and don't hit live handshakes, so they run on the default backend without `-D` (counts unchanged 1.4.4 → 1.4.5).

## Dependencies

Declared in `cyrius.cyml` (all Cyrius stdlib):

- **Core**: `syscalls`, `alloc`, `fmt`, `io`, `fs`, `str`, `string`, `vec`, `args`, `hashmap`, `process`, `thread`, `fnptr`, `async`, `atomic`, `chrono`, `tagged`, `assert`
- **Network primitives** (the layer sandhi composes): `net`, `http`, `tls`, `ws`. `http_server` dropped at M1 (content lives in `src/server/mod.cyr`); stdlib `json` dropped at the 1.4.11 6.2.1 pin (sandhi uses its own `src/rpc/json.cyr`).
- **TLS / libssl-bridge transitive** (explicit): `mmap`, `dynlib`, `fdlopen`
- **Crypto** — `sigil` (**3.16.4**, from the 6.8.8 snapshot) only. **1.8.0 streamline**: sigil's transitive deps — `bayan` (the 6.1.25 carve-out replacing standalone `bigint` + `base64`; re-exports `u256_*` / `base64_*` via compat aliases), `freelist`, and the crypto trio `ct` / `keccak` / `thread_local` (sigil's `sha256` constant-time / Keccak-SHAKE / TLS-thread-local-NI deps) — are resolved AUTOMATICALLY by cyrius 6.4.x's transitive dep graph and **no longer hand-declared**. Verified: a clean `rm -rf lib cyrius.lock && cyrius deps` pulls all five into `lib/` on sigil's behalf, and the `CYRIUS_DCE=1` link stays green. The pre-1.8.0 "bayan must precede sigil" single-pass ordering workaround retired with them.
- **Infrastructure**: `sakshi` (tracing, **2.7.4**), `regression` (live-network test probe, 1.3.0)

No external git deps — pure stdlib composition. Since **1.8.0**, `sigil` + `sakshi` vendor from the toolchain snapshot rather than pinned git deps (**3.16.4** / **2.7.4** at the 6.8.8 pin; bayan **1.11.11** arrives transitively, and brings `math` and the `lib/unicode/` tables). `cyrius.lock` is generated by `cyrius deps` and tracked (83 files at 6.8.8). `src/rpc/appium.cyr`'s `base64_*` resolves through bayan's compat aliases, now pulled in transitively rather than via an explicit `[deps]` entry.

## Consumers

Measured **2026-09-23** — distinct `sandhi_*` verbs in each consumer's `src/`. Post-fold,
consumers reach sandhi through stdlib's `lib/sandhi.cyr`; there is no sandhi pin to bump, so
a fix reaches them only when a cyrius release re-vendors it. The 2026-04-24 "aspirational"
list this replaced predated every adoption below.

**Adopted:**

| Consumer | Version | Verbs | Surface used |
|----------|---------|-------|--------------|
| agnosai | 2.0.9 | 50 | client + server |
| yantra | 1.0.5 | 39 | WebDriver / Appium RPC, TLS-policy registry, client |
| daimon | 2.4.2 | 25 | MCP client (`sandhi_rpc_mcp_*`) |
| hoosh | 2.6.10 | 23 | client, SSE streaming, server |
| thoth | 0.52.3 | 22 | client, SSE streaming |
| bote | 3.3.13 | 21 | server (all transports), client |
| sit | 1.6.2 | 13 | server (`sit serve`) |
| mela | 1.0.3 | 8 | client (`_auto`), headers |
| vidya | 2.8.5 | 8 | server |

**Open coordination** (sandhi's side shipped; each is consumer-scheduled — see
[`issues/`](issues/README.md)): **ifran** (client, hoosh-shaped), **ark** (registry ops),
**vidya** (external fetch), and **daimon** as the registry **producer** that
`src/discovery/daimon.cyr` calls (its `/services/` routes do not exist yet).

**Not consumers** (deliberately):
- daimon's core agent orchestration (daimon owns that)
- MCP protocol semantics — bote / t-ron own them; `sandhi::rpc::mcp` is transport only
  (t-ron uses no sandhi verb)
- sigil (sandhi uses sigil for cert fingerprints; does not reimplement crypto)

## Migration status

- `lib/http_server.cyr` — **sandhi-side lift-and-shift complete** (v0.2.0). Canonical implementation now at `src/server/mod.cyr`; sandhi's own build pulls the module directly and no longer depends on stdlib `http_server`.
- **No stdlib-side alias** (per [ADR 0002](../adr/0002-clean-break-fold-at-cyrius-v5-7-0.md)) — done. At the v5.7.0 fold cyrius deleted `lib/http_server.cyr` and added `lib/sandhi.cyr` (vendored from `dist/sandhi.cyr`) in the same release. Cyrius-agent-side change; sandhi repo unaffected.

## Next

**1.15.x is open** at 1.15.0: the cookie jar, voyager's three filings and the pin to 6.8.8. **Next:** CONNECT, the line's other
proposal. No sandhi defect is open. `write_ms` over TLS under `total_ms` waits for a run on Windows and macOS (roadmap, 1.14.x).

**1.14.x closed** at 1.14.16 (the pin to 6.8.6; 1.14.15 cyrius 6.8.5's poison mode; 1.14.14 three server repairs filed by yeo-cy-test: the TLS start, `Allow` and HEAD,
`answer_ms`; 1.14.13 the waits on a host with no readable clock, `run_async` without a
descriptor, `sandhi_http_pool_free`; 1.14.12 HTTP/1.1 round trips, filed by hoosh: streams on the pool, `TCP_NODELAY`,
`sandhi_http_err_reused`; 1.14.11 the pin to 6.8.0, the stdlib asks and the fold review's repairs;
1.14.10 the async server's task-size comment, per cyrius version; 1.14.9
the download sink's 1 GiB writes and the fuzz driver's real digest; 1.14.8
`sandhi_json_get_string` decodes, D8; PUT / DELETE with options;
1.14.7 a pooled start's records freed by its last thread; 1.14.6 mDNS
one-shot queries; 1.14.5 six of the 1.14.1 audit's remainders; 1.14.4 a caller's own
TLS ALPN list, the line's last proposal item;
1.14.3 JSON Merge Patch, with JSON-RPC batch held for a consumer ask since MCP removed
batching; 1.14.2 the roadmap's quick items; 1.14.1 the P(-1) audit and repair sweep; 1.14.0
the pin to 6.7.18 and the eight consumer-filed defects of 2026-11-02 – 11-17).
Since 1.10.11 the roadmap is organized by release line ([`roadmap.md`](roadmap.md)):
- **1.13.x** client concurrency and HTTP/2 completeness — complete at 1.13.6 (1.13.7 the
  security patch for cyrius 6.7.18's audit, CYRIUS-2026-0044).
- **1.14.x** (complete at 1.14.16) **/ 1.15.x** the four proposals ([`proposals/`](proposals/README.md)).
- **1.16.x** performance, measured first.
- **2.0.0** the breaking major (libssl retirement, public `bool` / `const`), coordinated
  with cyrius's re-vendor first.

Maintenance (pin bumps, consumer-filed fixes) ships as patches on the open line, 1.15.x.

Batch history (shipped; the batch layout was retired at 1.10.11, when the roadmap moved to
release lines):

- **Batch A — cross-repo-gated repairs**, all shipped:
  - **A1 native TLS-policy enforcement — ✅ 1.6.0** (cyrius 6.2.8 shipped the typed native
    trust-store + mTLS ctx verbs `tls_ctx_load_verify_locations` /
    `_use_certificate_file` / `_use_private_key_file`). `apply.cyr` migrated off
    `tls_dlsym("SSL_CTX_*")`; native enforces trust-store + mTLS. This unblocked the libssl
    retirement, now on the roadmap's 2.0.0 line.
  - **A2 async server arena-aware repair — ✅ 1.5.3** (`async_new_in`, cyrius v6.1.22).
  - **A3 mDNS multicast — ✅ 1.5.5.** The opt-in QM resolver via a two-socket split
    (unconnected RX dodges the connect()-source-filter that sank the 1.5.4 attempt);
    verified live.
- **Batch B — profile-justified optimization picks:** never shipped; now the roadmap's
  1.16.x performance line.
- **Batch C — sit-adoption reshape:** **C1 AGNOS socket-backend gap ✅ 1.5.1** and **C2
  AGNOS DNS-entropy ✅ 1.5.2** completed the sandhi-side AGNOS transport surface; the
  `--agnos` build cascade resolved at 1.5.4 / cyrius 6.2.7. No item was open when the batch
  was retired; sit friction now takes the next patch on the open line.
- **Background watches:** now the roadmap's "Standing watches".
