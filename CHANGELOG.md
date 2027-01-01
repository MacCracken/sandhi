# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.15.0] — 2027-01-01

**A cookie jar, the three filings of voyager, and the pin to cyrius 6.8.8.** voyager is a web browser in Cyrius. A program that
sets none of the new options sends the same requests, byte for byte, and gets the same answers.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors `lib/sandhi.cyr` from this `dist/sandhi.cyr`;
cyrius 6.8.9 is to do that.

### Added

- **http: a cookie jar** (`src/http/cookie.cyr`, new; asked for by voyager). `sandhi_cookie_jar_new()` makes one and
  `sandhi_http_options_cookies(opts, jar)` gives it to a request. It works by RFC 10025, which took the place of RFC 6265 in
  December 2026.
  - **On every path:** the buffered verbs, `_auto` and `_retry`, HTTP/2, downloads, streams, and RPC through registered options.
    Each hop of a redirect gets the cookies of its own address, and what the redirect set is taken first. A `Cookie` header of the
    caller's own goes out alone. For a request that sandhi does not make: `sandhi_cookie_jar_line_a` and `sandhi_cookie_jar_take`.
  - **What a new jar does** is what browsers do, and `sandhi_cookie_jar_set` changes each line of it: cookies of the page's own site
    (`sandhi_http_options_cookie_site`, `_cookie_page_load`), a cookie without `SameSite` is `Lax`, `Secure` over https alone,
    4,096 bytes a cookie, 50 a domain, 180 a site, 3,000 in the jar, 400 days.
  - **`Domain`:** sandhi has no list of public suffixes. With the program's own function (`sandhi_cookie_jar_suffix_check`) a cookie
    may be for the host's site and what is below it, and never for what is above, which is stricter than the RFC's text. Without
    one it stays with the host that set it.
  - **Rules by domain:** allow, for the session only, or block, for a name and what is below it or for one host
    (`sandhi_cookie_jar_rule`, `_rule_remove`, `_rules_a`). `sandhi_cookie_jar_on_refused` tells the program what was refused and
    why, `sandhi_cookie_jar_judge_a` which rule holds for a request.
  - **Kept and shown:** `sandhi_cookie_jar_save_a` and `_load` make text and read it; sandhi opens no file. `_list_a`, `_remove`, and six
    readers of a cookie. The jar overwrites a cookie before it gives its memory back. Threads may share a jar.
  - **Cost:** a client without a jar is 4,104 bytes larger than before the jar, and runs 170 instructions more for a request. With
    one it is 24,800 bytes larger than without (16,608 in an optimized build). The line of 50 cookies out of 3,000 takes 5 to
    10 µs.
  - New guide *Cookies*, and ADR 0006.
- **http: `sandhi_http_url(r)`, the address that an answer came from** (filed by voyager). After a followed redirect nothing said
  where it had ended, so a page's relative links resolved against the wrong base. It is there without a redirect too, at a
  refused redirect from https to http, at a `Location` that cannot be followed or does not fit, when the hops run out, and for a
  request that failed. It holds no `#fragment`, and lives as long as the response. A download's result answers too: that
  follower had dropped the address as well. 0 for a stream, which follows nothing.
- **http: `sandhi_http_options_content_decoder(opts, fn, ctx, max_bytes)`, a function of the program's that unpacks a body**
  (filed by voyager). sandhi calls it for each coding in `Content-Encoding`, with the body, the coding's name and room for the
  result, and never lets a body unpack to more than `max_bytes`. Without it nothing changes: a packed body comes as it came. It
  is for the buffered verbs, `_auto` and `_retry` among them, not for streams and downloads. The guide *Getting started* has an
  example with sankoch, and says that `max_response_bytes` counts the packed bytes.
- **http: `sandhi_http_options_post_redirect_get(opts, 1)`: a POST that is answered with 301 or 302 goes on as a GET**, as in
  browsers and curl (filed by voyager). It goes without the body, and without the headers that were about it; those stay behind
  after a 303 too then. The default stays what it was, a POST again with its body: a program that talks to an API sees no change.
- **tls: why a TLS connection failed** (filed by voyager). `sandhi_http_tls_error(r)` is the stdlib's `TLS_ERR_*`: the certificate,
  its name, the server's alert, the clock. `sandhi_http_tls_alert(r)` is the alert's number. Every one of these was
  `SANDHI_ERR_TLS` and nothing else. A failure after the handshake has its reason too. They answer for a response, a stream's
  result and a download's.
- **tls: a server with TLS 1.2 only can be reached when the caller allows it** (filed by voyager).
  `sandhi_tls_policy_new_min_version(TLS_VERSION_1_2)` is a policy like the others and combines with them. TLS 1.3 still comes
  first for every server. Only after the alert protocol_version or handshake_failure does sandhi connect once more, with 1.2, and
  never a third time. That second connection says what it is (RFC 7507), so nobody on the way can force 1.2 on a server that has
  1.3. Alone this policy leaves a request its pool and its HTTP/2; the pool gives a connection with TLS 1.2 only to a request
  that allows it. Also for `sandhi_conn_open_with_policy` and `sandhi_conn_open_alpn`. Without the policy nothing changes.
- **tls: the version of a connection**: `sandhi_http_tls_version(r)` and `sandhi_conn_tls_version(conn)`, `0x0304` for TLS 1.3 and
  `0x0303` for 1.2; 0 over http and on the deprecated libssl backend.

### Fixed

- **dns: on AGNOS a host is found by its name** (filed by voyager). Every request to one failed there, as
  `SANDHI_ERR_DISCOVERY`: AGNOS has no datagram socket, and sandhi's query goes through one. sandhi asks the stdlib there now, as
  it does on Windows: over AGNOS's own UDP calls, and the nameserver that the kernel has from its DHCP lease, or the one in
  `/etc/resolv.conf` when it has none. `total_ms` bounds the lookup. No IPv6 address is looked up there, for AGNOS has no IPv6.
  Checked against cyrius's scripted fake kernel, not on a booted AGNOS.

### Changed

- **Struct sizes:** `SANDHI_RESP_STRUCT_SIZE` 56 → 88, `SANDHI_STREAM_RESULT_SIZE` 56 → 88, `SANDHI_DOWNLOAD_RESULT_SIZE` 32 → 88,
  `SANDHI_HTTP_OPT_STRUCT_SIZE` 96 → 152, `SANDHI_CONN_STRUCT_SIZE` 64 → 72, `SANDHI_REQCTX_SIZE` 80 → 128.
- **The bundles need cyrius 6.8.8** (6.7.22 before): they call `tls_get_last_error`, `tls_get_peer_alert` and `tls_set_fallback`.
- A response, and a download's result, keep a copy of the URL in the request's allocator. When it does not fit, the request is
  `SANDHI_ERR_INTERNAL` and nothing is sent.
- The buffered verbs, the `_auto` verbs and the download follow redirects by one rule in the source. They had a copy each.
- The cyrius pin is 6.8.8 (from 6.8.6), with sigil 3.16.4, sakshi 2.7.4 and bayan 1.11.11. The lock has 83 files.
- **Faster without a change of sandhi's own.** The benches of this repository take 3.08 billion instructions at 1.14.16 on cyrius
  6.8.6, 2.29 billion now, and 1.22 billion in an optimized build (`cyrius build --release`, x86_64). A GET over loopback on a pooled
  connection, client and server together: 58,000, 43,100 and 23,900. The times were taken beside other work on the machine, so the
  instructions are the steadier figure.

  | ns, the best of five runs | 1.14.16 | 1.15.0 | optimized |
  |---|--:|--:|--:|
  | `headers_parse/6` | 1,297 | 976 | 738 |
  | `response_parse/small` | 795 | 635 | 496 |
  | `response_parse/12hdr` | 3,021 | 2,460 | 2,006 |
  | `url_parse` | 215 | 152 | 116 |
  | `hpack_huffman_decode` | 259 | 244 | 166 |
  | `h2_encode_headers` | 1,258 | 951 | 842 |
  | `chunked_decode/2` | 612 | 510 | 512 |
  | `route_match/2params` | 54 | 46 | 42 |
  | `json_extract/depth4` | 192 | 163 | 115 |
- CI and the tests: a suite that failed can no longer exit 0. Where a server's thread outlived the main one, the process took
  the thread's 0. CI runs every suite and every fuzz harness in the optimized build too. New: the suites `answer` and `cookie`, the
  harnesses `content_coding`, `redirect` and `cookie`, and two benches of a full jar.

### Verified

- **9,199 assertions** on Linux x86_64 in thirteen suites (6,298 at 1.14.16), the same plain and optimized: sandhi 1,154, h2 1,798,
  alloc 677, rpc 500, server 437, client 720, h2_live 302, stream 626, discovery 77, clock 34, answer 1,796, cookie 1,077,
  raw include 1. All 18 fuzz harnesses plain, optimized and under poison.
- The jar against a second implementation, written in Python from the RFC's text: the same answers over 1,159,000 random rows of
  dates, `Set-Cookie` fields, `Cookie` lines, rules, limits, and saving and loading.
- Against OpenSSL's server on the deprecated libssl backend: a TLS 1.2 session is taken up again within a jar though its cookies
  change, and never by another jar. cyrius's own TLS keeps no sessions.
- Not run: a booted AGNOS, and macOS, Windows and ARM hardware before CI.

## [1.14.16] — 2026-12-29

**The pin moves to cyrius 6.8.6.** Nothing changes for a program that uses sandhi: no source line but the version's did, and
no public verb, answer or limit. The bundles still need cyrius 6.7.22 or later.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors `lib/sandhi.cyr` from this
`dist/sandhi.cyr`.

### Changed

- The cyrius pin is 6.8.6 (from 6.8.4). sigil 3.16.2, sakshi 2.7.3 and bayan 1.11.9 are what they were. Each of the five
  bundles differs in its version line, and `sandhi`, `rpc` and `discovery` in `SANDHI_VERSION` as well.

### Documentation

- **In cyrius's poison mode a TLS connection outlives an `alloc_reset()` as in a plain build, from cyrius 6.8.5 on**: while no
  thread has started. 1.14.15 and its connection pool guide said that no TLS connection outlives a reset there, which was
  true through 6.8.4. cyrius 6.8.5, which 1.14.15 was made for, changed it. Once a thread has started the reset takes them in
  every build: close TLS connections, and the pools that hold some, first.
- The roadmap says why `write_ms` still does nothing over TLS when `total_ms` is set, though cyrius 6.8.1 repaired what it
  waited for. A trial is right on Linux. Where the system does not say how much of a send queue has left, it ends an upload
  that is alive. It has to run on Windows and macOS first.

### Verification

- The eleven suites on Linux x86_64: **6,298 assertions**, and 6,299 with `CYRIUS_POISON`, where nine rows are left out by
  name in six lines. Both are 1.14.15's counts.
- With the flag, `async slow: and keep no memory` of the `server` suite failed in about one run of eleven, on cyrius 6.8.6.
  It counted freelist blocks that are used again, and in that mode a freed one waits first since cyrius 6.8.5. The heap did not
  grow in the run that was looked at. With the flag the row asks for the heap alone now; without it, for both as before.
- One TLS connection, used before and after an `alloc_reset()` whose memory the program fills again, on Linux x86_64. With no
  thread started it goes on with cyrius 6.8.6, plain and with the flag, and with 6.8.4 plain; with 6.8.4 and the flag every call
  fails. After a thread has started it is lost in all four, and with 6.8.6 and the flag its next use is SIGSEGV.
- Nothing was run on other hardware for this release.

## [1.14.15] — 2026-12-27

**sandhi works in cyrius 6.8.5's poison mode.** This is for programs that are built with `CYRIUS_POISON` (`cyrius fuzz --poison`),
have started a thread, call `alloc_reset()`, and then open a TLS connection or run a server loop again. No other program is
affected: without the flag the compiled code is the same, byte for byte, on every target. No public verb, answer or limit
changes. The pin stays cyrius 6.8.4, and the bundles still need cyrius 6.7.22 or later.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors `lib/sandhi.cyr` from this
`dist/sandhi.cyr`.

### Fixed

- **http, server: in that mode sandhi's lists of arenas no longer read memory that an `alloc_reset()` has closed.** There are two
  lists, one for TLS connections and one for the serve loops. Once a thread has started the arenas are global heap memory, so a
  reset takes them back and the lists must be forgotten. sandhi found out by reading a mark it had left in that heap, which a
  reset clears. From cyrius 6.8.5 on the poison mode closes the pages a reset leaves, so that a stale pointer faults where it
  is used, and the mark was one: the next TLS connection or serve loop ended the program with SIGSEGV. In that mode
  `lib/poison.cyr` counts the resets (since cyrius 6.7.19), and each list keeps that count now, and no address.

### Changed

- `poison_forget_all()` moves the same count. A program that calls it by hand, with the flag and a thread started, makes sandhi
  drop its idle arenas and make new ones, with the same answers.
- CI builds the `alloc` suite once with the flag and runs it. No other step runs this code: the fuzz harnesses start no thread.
  The step fails too when the suite was built without the flag.
- Nine rows that this mode makes wrong are left out there, by name: three of `alloc`, one of `h2_live` and the five page counts
  of `server`. They rest on an address that comes back, which cyrius 6.8.5 no longer gives, or on `alloc_used()` while another
  thread takes a block of an arena: the mode counts such a block and takes it off again a moment later, so one row was off
  by 16 now and then, with cyrius 6.8.4 too. A build without the flag asks every row, as before.

### Not fixed here

- **In that mode a TLS connection does not outlive an `alloc_reset()`, thread or none.** The mode gives an arena its blocks from
  the global heap, which is cyrius's own design, so the reset takes a connection that a plain build keeps. With cyrius 6.8.4
  such a connection reads as zeros; from 6.8.5 on its next use ends the program, with SIGSEGV on Linux and SIGBUS on macOS.
  Close TLS connections, and the pools that hold some, before the reset. The connection pool guide said so for a program that
  has started a thread, and now says it for this mode.
  *Corrected at 1.14.16: with no thread started this is true through cyrius 6.8.4 only. From 6.8.5 on such a connection
  outlives the reset, as in a plain build.*

### Verification

- **Red first.** With 1.14.14's source and the library of cyrius 6.8.5, with the flag, the `alloc` and `client` suites end with
  SIGSEGV (SIGBUS on macOS). The released 6.8.4 closes no page, and the new group is red there as well: four of its ten rows
  fail, and then the suite ends with SIGSEGV. Six faults planted in the repair each fail a row or end the suite.
- With the flag every suite passes on the libraries of 6.8.4 and 6.8.5: 6,299 assertions, and nine rows left out by name, in
  six lines. So do `alloc`, `client`, `server` and `stream` with 6.8.5's on macOS arm64 and Intel, Windows 11, aarch64 Linux
  (Raspberry Pi) and riscv64 Linux (Orange Pi): 2,432 · 2,432 · 2,376 · 2,461 · 2,461.
- Without the flag: 61 programs (every suite, program and fuzz harness) from the tree of 1.14.14 and from this one, before the
  version moved, for Linux on x86_64, aarch64 and riscv64, Windows, both macOS and AGNOS: 427 pairs, all identical. So the
  counts of 1.14.14 stand: **6,298 assertions** on Linux.
- Fuzz 15/15, plain and `--poison=ab`, with 6.8.4 and with 6.8.5's library. With the bundle and the flag, a program that starts
  a thread, resets and takes an arena again runs on cyrius 6.7.22, the floor.

## [1.14.14] — 2026-12-26

**Three repairs of the server, all filed by yeo-cy-test: a TLS server that cannot use its certificate or key does not
start, a 405 names the methods the path has and HEAD can be answered, and the time a client may take over its answer can be
limited.** Six new public verbs; nothing renamed or removed. The pin moves to cyrius 6.8.4. The bundles still need cyrius
6.7.22 or later.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors `lib/sandhi.cyr` from this
`dist/sandhi.cyr`.

**Visible to a consumer:**
- **⚠ `sandhi_server_run_tls` and `sandhi_server_run_pooled_tls` return 1 (`SANDHI_SERVER_FAIL_CONFIG`) for a certificate or key
  they cannot use, before the port is opened.** Such a server listened and served nobody. Pass one certificate, in DER, with
  nothing after it, and its own private key, Ed25519, ECDSA P-256 or P-384, in PEM or DER. The comment on
  `sandhi_server_options_tls` allowed a PEM certificate and a chain, which served nobody. On the deprecated libssl backend the
  key must be DER, and the pooled loop does not start.
- **A 405 from the router has an `Allow` line.**
- **A 405 or a 404 that does not fit in the request arena is a 500.** The connection was closed with no answer.
- **Nothing limits a client that reads its answer slowly unless you say so.** On a server that untrusted clients reach with no
  buffering proxy in front, set `sandhi_server_options_answer_ms` and `sandhi_server_options_max_conns_per_peer`. A TLS server
  that sets the first needs cyrius 6.8.1 or later: before it the TLS layer could end a write whose client was reading.
- **Struct sizes:** `SANDHI_SERVER_OPT_STRUCT_SIZE` 120 → 128, `SANDHI_CONN_SIZE` 40 → 48, `SANDHI_POOL_WORKER_ARG_SIZE` 80 → 88,
  `SANDHI_POOL_TLS_WORKER_ARG_SIZE` 112 → 120.

### Added

- **server: `sandhi_server_send_head(cfd, code, msg, content_type, body_len, extra_headers)`** and `sandhi_server_send_head_c` for a
  conn, each with an `_a` form: the head `sandhi_server_send_response` sends for GET, and no body. It is the answer to HEAD. A
  negative `body_len` is one that is not known, and the head then names none. The router does not run a GET route for HEAD:
  register a HEAD route.
- **server: `sandhi_server_options_answer_ms(opts, ms)`** (and `_get_answer_ms`): the longest one write of an answer may take, for the
  send verbs and `sandhi_server_conn_write`, in every loop. 0, the default, is no limit. `idle_ms` ends a write only when no byte moves
  for so long, so a client that takes a few thousand bytes now and then held `run_opts`, `run_tls` or `run_async` alone, and 128 of them
  a default pool: one more request had no answer in 65 s. Past the limit the write fails, `-EAGAIN` over plaintext and `TLS_ERR_TIMEOUT`
  over TLS. Every later one on that connection fails at once, with `-EAGAIN` again and with `TLS_ERR_PROTOCOL`: look at each result, not only
  at the last. It bounds a write and not the answer, so an event stream is not cut while its client reads.
  With 3 s and `idle_ms` 1 s the reporter's server stops 1.0 s after the flag (it had not after 22 s), and its pool answers the
  next request after 2.0 s (not in 15 s).

### Changed

- **Pin: cyrius 6.8.3 → 6.8.4** (`cyrius.lock` relocked, 83 files; `thread_chan` and `utf16` are new). The suites of 1.14.13 ran on it
  before any source change: 6,172 of 6,172. With it `sandhi_server_run_async` lets a silent client go on a host with no readable
  clock, which `tests/clock.tcyr` holds now.

### Fixed

- **server: a TLS server that cannot use its credentials does not start.** Both loops try the pair before the socket is made, in the
  arena the loop takes next, as a connection's handshake would. Beside a PEM certificate, a junk key and another certificate's
  key, two cases are refused that no session shows until a client connects: a certificate with anything after it, which the
  native stack sends as one certificate and clients refuse, and the pooled loop on libssl, which works on the process's main
  thread only.
- **server: the routers' 405 carries `Allow`** (RFC 9110 §15.5.6), in the fd and the conn router: the method of each route that matches
  the path, once, in the order they were registered.

### Docs

- `docs/guides/server.md`: *Clients that read slowly* is new, and says what bounds the writing of an answer and what does not.
  `max_conns_per_peer` was in no guide. `idle_ms` bounds a write too, since 1.14.0. A stop waits for the handler and for the write of
  its answer as well: the guide and the source promised `idle_ms` and `request_ms` for the whole of it. The forms a certificate
  and a key may have, what a 405 carries and how HEAD is answered are written down. The three filings are archived with what was built.

### Verification

- **6,298 assertions** on Linux, all passing: sandhi 1,137, h2 1,798, alloc 677, rpc 500, server 437, client 720, h2_live 293,
  stream 626, discovery 77, clock 32, raw include 1. 123 of the 126 new ones are in `tests/server.tcyr`, three in `tests/clock.tcyr`.
- Red before: the reporter's three repros were run as filed on 1.14.13 with cyrius 6.8.4 and print what the filings say. 45 faults
  planted by hand, each in one part of a repair (the start check 6, the routers and the heads 11, the limit 28): every one fails a row.
- Real hosts, cross-built with 6.8.4: macOS arm64 and Intel 6,210 each, aarch64 Linux (Raspberry Pi) and riscv64 Linux (Orange Pi
  RV2) 6,297 each, Windows 11 6,119; under wine 6,123. All passing. The rows on libssl run on x86_64 Linux where
  `~/.cyrius/dlopen-helper` is installed, and are skipped by name elsewhere, CI included.
- agnos: no suite runs there. The limit's agnos arm was run under cyrius's fake agnos kernel: a write of 100 bytes to a client that
  takes three a call ends with `-EAGAIN` under a limit of 1 s, and is whole under one of 60 s.
- `cyrius fuzz` 15/15, plain and `--poison=ab`; `programs-compile-check`, `surface-link-check` (1,415 fns), lint (CI's
  allowlist), fmt and vet clean; the smoke builds (DCE, libssl, aarch64, riscv64, agnos) pass. The raw include of `dist/sandhi.cyr`
  also builds and passes with cyrius 6.7.24.
- All five dist bundles regenerated with `cyrius distlib --all` (a second run changes nothing). `sandhi.deps` and
  `sandhi-server.deps` name the same leaves in another order.

## [1.14.13] — 2026-12-25

**Every wait ends on a host whose clock cannot be read, `sandhi_server_run_async` outlasts a process that is out of
descriptors, and a connection pool can be ended.** One new public verb, `sandhi_http_pool_free` (filed by agnosai 2.9.0);
nothing renamed or removed. The pin moves to cyrius 6.8.3. The bundles still need cyrius 6.7.22 or later.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors `lib/sandhi.cyr` from this
`dist/sandhi.cyr`.

**Visible to a consumer:**
- **A pool made for one job can be given back.** Call `sandhi_http_pool_free(p)` where you closed and dropped it. It must be
  yours alone: no other thread, no options that name it, no h2 connection shared with another pool.
- **On a host that refuses `clock_gettime`** (a seccomp filter that does not list it) a silent peer no longer holds a server's
  worker, a stream with idle turns or `sandhi_conn_recv_all_deadline` for ever, and signals no longer hold a request or a
  lookup. Each wait ends at about the time you set. A signal can end one sooner, and a signal that comes late makes it
  longer, up to twice its time. A DNS lookup that gets no answer takes half as long again for each address family: with
  `total_ms` 300 a request to a name whose nameserver is silent failed after 913 ms there, 302 ms with a clock.
- **⚠ A silent client of `sandhi_server_run_async` on such a host is let go only with cyrius 6.8.4 or later.** That server
  waits in the stdlib's `lib/async.cyr`, which is repaired there. On this release's own pin, 6.8.3, the client still holds
  its connection.
- **`sandhi_server_run_async` goes on when the process has no descriptor left** at the moment it needs one for itself.
- **Struct size:** `SANDHI_HPACK_TABLE_STRUCT_SIZE` 48 → 72.

### Added

- **http/pool: `sandhi_http_pool_free(p)`** closes a pool, as `sandhi_http_pool_close` does, and gives back everything it
  made: each HTTP/1.1 route's key and list, the h2 routes and the connections their promotions built, both maps, the lock
  and the struct. 0, for a null pool too. No call ended a pool before: a close keeps the routes for the pool's next put, so a
  pool closed and dropped with its arena left three freelist blocks a route, for the life of the process. The reporter's
  100 jobs left 300 blocks and leave none. An h2 connection you made yourself and stored is closed and stays yours.

### Changed

- **Pin: cyrius 6.8.1 → 6.8.3** (`cyrius.lock` relocked, 81 files; `overflow` and `sha1` are new). The suites of 1.14.12 ran on
  it before any source change: 6,104 of 6,104. cyrius 6.8.3 also builds sandhi for riscv64, which 6.8.1 could not.

### Fixed

- **Waits where the clock cannot be read.** `clock_now_ms()` is 0 there since cyrius 6.8.3 (it was whatever the stack held),
  so no deadline ever passed on it. Each wait now ends with the kernel's own timed wait, and one that a signal ended goes on
  for half of the time it was begun with, so signals that keep coming cannot hold it for ever: the rule cyrius's `lib/`
  follows. One helper, `_sandhi_wait_blind`.
  - **A silent peer held these for ever:** `sandhi_conn_recv_all_deadline`; the server's wait for a request (`run_opts`,
    `run_pooled` and the TLS loops, past `request_ms`); a stream with idle turns, which gave none and never timed out; a
    pooled server's wait for its workers at start.
  - **Signals held these for ever:** every plaintext read and write of the client; `sandhi_conn_recv_all` and
    `sandhi_conn_send_all` with a socket timeout; the DNS and mDNS lookups; the drain of a refused peer, plain and TLS.
  - `sandhi_http_pool_close` left the connections open that were put while the clock could still be read.
  - **Not covered, as in cyrius's `lib/`:** a peer that keeps sending something, a byte at a time, is not ended by `total_ms`
    or `request_ms` there. Nothing says how long it took.
- **server: `sandhi_server_run_async` asks again for its runtime.** It makes one, with an epoll set, each time its last
  connection has ended. Since cyrius 6.8.3 that answers 0 when the process has no descriptor left (it answered a runtime
  that could not wait), and the server stopped with `SANDHI_SERVER_FAIL_ALLOC`. It waits now, 1 ms doubling to 250, and asks
  again for as long as it takes; the stop flag is read between two tries. It stops only when its arena is what refused.
  A start without a descriptor for the first runtime still fails, `SANDHI_SERVER_FAIL_ALLOC`.
  `SANDHI_ACCEPT_GIVEUP` does not count these tries: it still ends a server whose accepts keep failing.
- **http/h2: an HPACK table that outgrew its first 16 entries kept what it left.** Before the program's first thread each
  growth left two buffers behind in the table's allocator; after it the lists moved to the global heap, for good. The old
  buffers go back now, and with threads the lists are freelist blocks, given back when the connection is retired.

### Docs

- `docs/guides/connection-pool.md` has *Ending a pool*, with what the call asks of threads, of options and of h2 connections
  that two pools hold; `server.md` says what a server without descriptors does, and `timeouts.md` what a host without a clock
  does. agnosai's filing is archived with what it can change.

### Verification

- **6,172 assertions** on Linux, all passing: sandhi 1,137, h2 1,798, alloc 677, rpc 500, server 314, client 720, h2_live
  293, stream 626, discovery 77, raw include 1, and the new `tests/clock.tcyr` 29. In that suite each row runs one wait in a child
  that has refused itself the clock; CI and the release run it on Linux, and elsewhere it is skipped by name.
- Red on 1.14.12's sources: 22 of the 29 clock rows, and 4 of the 5 new server rows. The pool rows do not compile there. 38
  mutants made by hand, of each wait, the runtime's retry, the pool's end and the table's growth: every one fails a row or
  crashes the suite. One more, a socket's timeout halved as the socket gives it back, fails its row only where the kernel's
  tick is 4 ms (the riscv64 board). One wait has no row: the mDNS query's send, which does not block.
- Real hosts, cross-built with 6.8.3: macOS arm64 and Intel 6,088 each, aarch64 Linux (Raspberry Pi) 6,172, riscv64 Linux
  (Orange Pi RV2) 6,172, Windows 11 6,012; under wine 6,016. All passing.
- With the `lib/async.cyr` prepared for cyrius 6.8.4, `run_async` answers a silent client 408 after 300 ms on a host with no
  readable clock; with 6.8.3's it had not after 4 s.
- `cyrius fuzz` 15/15, plain and `--poison=ab`; `programs-compile-check`, `surface-link-check` (1,392 fns), lint (CI's
  allowlist), fmt and vet clean; the smoke builds (DCE, libssl, aarch64, riscv64, agnos) pass.
- All five dist bundles regenerated with `cyrius distlib --all` (a second run changes nothing); the `.deps` files are the same.

## [1.14.12] — 2026-12-23

**HTTP/1.1 loses its spare round trips: streams use the pool, a POST does not wait for itself, and a failure says
when it was a reused connection's.** Filed by hoosh 2.15.5, all three asks. One new public verb,
`sandhi_http_err_reused`; nothing renamed or removed. The pin moves to cyrius 6.8.1. The bundles still need cyrius
6.7.22 or later.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors `lib/sandhi.cyr` from this
`dist/sandhi.cyr`.

Measured over a loopback that delays each direction by 20 ms (a round trip of 40 ms), 1 KB bodies, medians of nine:

| | 1.14.11 | 1.14.12 |
|---|---:|---:|
| POST or stream, new connection, plaintext | 120 ms | 80 ms |
| POST or stream, new connection, TLS 1.3 | 207 ms | 126 ms |
| POST, pooled connection, plaintext and TLS | 121 ms | 40 ms |
| stream, a pool in its options, plaintext | 120 ms | 40 ms |
| stream, a pool in its options, TLS | 207 ms | 40 ms |

**Visible to a consumer:**
- **A stream uses the pool in its options.** `sandhi_http_options_pool` was read by the buffered verbs only, so a
  program that set one on its streams will see them share its connections now, `sandhi_rpc_mcp_stream` through its
  endpoint's registered options included. A stream whose callback answers `0` closes its connection, so a callback that
  stops at the last event it wants should answer `1` there and let the stream end.
- **A stream leaves an idle HTTP/1.1 connection in the pool,** and an `_auto` request to that host uses it instead of
  trying HTTP/2, as after any pooled HTTP/1.1 request. An h2 connection already pooled is still used first.
- **A POST stream can fail on a connection the server closed while it was idle,** as a pooled buffered POST can
  (`SANDHI_ERR_CONNECT` or `SANDHI_ERR_TLS`; `sandhi_http_err_reused` is 1). It is not sent again. A GET stream is,
  once, before its callback has run.
- **Every connection the client opens has `TCP_NODELAY`,** `sandhi_conn_open*` ones too.
- **Struct sizes:** `SANDHI_RESP_STRUCT_SIZE` 48 → 56; `SANDHI_STREAM_RESULT_SIZE` 32 → 56.

### Added

- **http: `sandhi_http_err_reused(r)`** is 1 when the request failed on a connection its pool handed out and no byte of an
  answer had come; else 0, and 0 for a 0 response. It answers for a response and for a stream result, over HTTP/1.1 and
  for an `_auto` request on a pooled h2 connection. A timeout before any answer is 1 too, so read it with the error kind.
  A request sent again on a new connection that fails there is 0. So is one sandhi refused itself (a header list over the
  h2 server's limit) or had no memory for: a new connection would not help it.
- **http/stream: streams on a pool.** The request asks the server to keep the connection, an idle one is taken before the
  host is resolved, and it goes back once the body has ended as its framing says: the last chunk and its trailers read, or
  `Content-Length` met. The rules are the buffered verbs', in one place for both: a 2xx or 3xx, no `Connection: close`, no
  byte past the answer, nothing held in the TLS layer. A stream that is stopped, cut, timed out or read to the server's
  close closes its connection. The end of the trailers is waited for 250 ms at most, never past `total_ms`: the consumer
  has its events by then. An `https://` stream with a TLS policy passes the pool by. Without a pool the request's bytes
  are what they were.

### Changed

- **Pin: cyrius 6.8.0 → 6.8.1** (`cyrius.lock` relocked, 79 files; `syscalls_riscv64_linux` is new). The suites ran on it
  before any source change: 5,714 of 5,714.
  - It closes one limit of 1.14.11: `alloc_reset()` in a program that has started a thread no longer breaks the next
    `https://` request under the default trust (cyrius 6.8.1 keeps the system roots out of its reach; checked: a crash on
    6.8.0, none on 6.8.1). `write_ms` over TLS under `total_ms` still does nothing, but nothing blocks it any more:
    roadmap, 1.14.x.
- **http/conn: `TCP_NODELAY` on every HTTP/1.1 connection**, set once where it is opened, as h2 has done since 1.13.6. A
  POST is two writes, its head and its body, and Nagle's algorithm held the second until the server had acknowledged the
  first: a round trip on a new connection, and up to 40 ms more on a pooled one. Over TLS it also held the request behind
  the client's last handshake flight. A socket that refuses the option goes on without it, and agnos has none.
  - **One write for a small body was measured too, and left out.** With the option alone every case above is at its round
    trips, and adding one write changed none of them. One write alone left a new TLS connection at 207 ms and a 40 KB body
    on a pooled one at 121 ms.

### Fixed

- **http/stream: the answer to a HEAD has no body.** A stream made with `HEAD` waited for the body its answer's
  `Content-Length` spoke of, and ended `SANDHI_ERR_PROTOCOL` when the server closed or `SANDHI_ERR_TIMEOUT` when it did not.

### Docs

- `docs/guides/connection-pool.md` has *Streams* and *When a reused connection fails*; getting-started, timeouts and
  http2-manual follow. hoosh's filing is archived with what it can drop.

### Verification

- **6,104 assertions** on Linux, all passing: sandhi 1,137, h2 1,798, alloc 643, rpc 500, server 309, client 720, h2_live
  293, stream 626, discovery 77, raw include 1. Each new test was run on 1.14.11's sources and fails there. 46 mutants made by
  hand, of the put-back, the trailers' wait, the resend, the accessor and the option: 45 fail a row, and the last changes
  nothing (a response the parser refused has status 0, which already closes its connection).
- Real hosts, cross-built with 6.8.1: macOS arm64 and Intel 6,054 each, aarch64 Linux (Raspberry Pi) 6,104, Windows 11
  5,978; under wine 5,982. All passing.
- `cyrius fuzz` 15/15, plain and `--poison=ab`; `programs-compile-check`, `surface-link-check`, lint (CI's allowlist), fmt
  and vet clean; the smoke builds (DCE, libssl, aarch64) pass.
- riscv64: cyrius 6.8.1 cannot build sandhi yet, as it could not 1.14.11 (sakshi 2.7.2 has no riscv64 arm, and three
  emitters are not written). With sakshi 2.7.3 and the compiler of cyrius 6.8.2's riscv64 lane all ten suites pass on an
  Orange Pi RV2 (6,104). Two rows of `server.tcyr` send 150 KB now, not 300: the board decrypts about 200 KB a second, and
  the server drains a refused peer for 1 s.
- All five dist bundles regenerated with `cyrius distlib --all` (a second run changes nothing); the `.deps` files are the
  same.

## [1.14.11] — 2026-12-22

**The pin moves to cyrius 6.8.0, the sixteen stdlib asks close, and a review of the fold is repaired.** No public
name is added or removed. The bundles need cyrius **6.7.22** or later (`chan_free`, `tls_set_idle_timeout`,
`tls_pending`, the public resolver scanners); the pin is 6.8.0.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors `lib/sandhi.cyr` from this
`dist/sandhi.cyr`.

**Visible to a consumer:**
- **An `https://` request after `alloc_reset()`, or after the reset of an `alloc_push` scope an earlier one ran in,
  works.** It crashed, hung past `total_ms`, or wrote over the program's memory. (Two limits once a thread has started,
  see *Not fixed here*.)
- **A connection pool can be used inside `alloc_push` scopes.** Once a scope was reset, the next request crashed when
  the pool had taken its thirteenth route, or its first h2 connection, inside it.
- **`read_ms` ends a silent HTTPS server with `total_ms` set too.** Through 1.14.10 a TLS deadline was all the TLS
  layer took, so `read_ms` did nothing over HTTPS once `total_ms` was set and a silent server held the request, stream,
  download or h2 exchange until `total_ms`. **A caller with a short `read_ms` and a long `total_ms` will see
  `SANDHI_ERR_TIMEOUT` at `read_ms` over HTTPS**, as it always has over HTTP; raise `read_ms` to the longest silence you
  accept. Bytes that keep arriving, however slowly, never trip it. `write_ms` still does nothing over TLS under
  `total_ms` (see *Not fixed here*).
- **An HTTPS connection the server closed or reset is `SANDHI_ERR_CONNECT` however long the call had lasted.** Without
  `total_ms` it read `SANDHI_ERR_TIMEOUT` once `read_ms` or `write_ms` had gone by. The `_retry` verbs retry both.
- **`sandhi_server_run_async` serves its connections side by side.** One client that sent half a request held the whole
  server for up to `request_ms` (60 s by default); it holds its own connection now. `max_conns` is the
  connections served at once and `max_conns_per_peer` counts the ones in flight; both were per accepted batch. A handler
  still runs to completion on the one thread, and a stop still waits for the connections already accepted. On agnos
  connections are served one at a time.
- **A `POST` or `PATCH` on a pooled h2 connection the server closed while it sat idle is sent on another one** (it
  failed `SANDHI_ERR_CONNECT`), and the pool's idle timeout now closes h2 connections too.
- **A `HEAD` that follows a `303` stays a `HEAD`.** It became a `GET`, whose body the caller had not asked for.
- **`sandhi_url_parse` refuses every control byte and DEL**, not only CR, LF, TAB and SPACE: a request for such a URL is
  `SANDHI_ERR_PARSE`.
- **A daimon service name is percent-encoded** in `{base}/services/{name}` (ordinary names, `A-Z a-z 0-9 - . _ ~`, are
  unchanged; `.` and `..` are refused), and an answer whose `host` is not a non-empty string is a miss.
- **`sandhi_server_peer_ip` / `_peer_port` / `_peer_sockaddr` answer 0 for a socket that is not IPv4**, as documented.
- **The routers answer `500`, not `404`, when the request arena cannot hold the target.**
- **On Windows** `total_ms` bounds the DNS lookup, and the default mDNS lookup is the one-shot query of the other targets.
- **Struct sizes:** `SANDHI_H2_CONN_STRUCT_SIZE` 200 → 208; `SANDHI_HPACK_TABLE_STRUCT_SIZE` 40 → 48;
  `SANDHI_POOL_REC_SLOTS` 16 → 24.

### Changed

- **Pin: cyrius 6.7.18 → 6.8.0** (`cyrius.lock` relocked, 78 files; sigil 3.14.10, sakshi 2.7.1). The suites
  ran on it before any source change: 5,555 of 5,559 passed, and the four that did not pinned stdlib limits 6.7.19 and
  6.7.22 lifted.
- **The sixteen stdlib asks of the 1.14.1 audit are closed**: all shipped in cyrius 6.7.19 – 6.7.22. Ten are adopted
  (below), five need no change, and one, an arena that gives its memory back, is not adopted: `arena_free` keeps about
  57 – 96 B an arena where sandhi's idle list keeps nothing. Each outcome is in
  [`issues/archive/2026-12-07-stdlib-asks-from-the-1-14-1-audit.md`](docs/development/issues/archive/2026-12-07-stdlib-asks-from-the-1-14-1-audit.md).
- **net/resolve composes lib/net's public scanners** (`net_nameserver_ipv4` / `_ipv6`, `net_hosts_ipv4`,
  `net_is_localhost`, `net_parse_ipv6`; ask 2). sandhi's IPv6 parser, its IPv6 `resolv.conf` scan and its calls of two
  private stdlib names are gone. The `rpc` and `discovery` bundles no longer require `io`.
- **http/h2: a request with a deadline waits for a shared connection in its lock** (`mutex_timedlock`, ask 3) instead of
  polling, and the pool reads a route's key with `map_get_key` (ask 11) instead of a private lookup.

### Fixed

- **http, server: nothing sandhi keeps for the life of the process is memory the program can be given again** (filed by
  yantra's 1.3.3 review, 2026-12-22). The arena lists of TLS connections and serve loops, their mutexes, the ALPN list,
  the HPACK tables, the session cache's map and the RPC policy table were `alloc()` blocks held by globals, and
  `alloc_reset()` or a dropped `alloc_push` scope re-issued them. They are freelist blocks now; once a thread has
  started the arenas are global heap memory, and the lists are forgotten when a reset has run. One limit: inside
  sixteen nested scopes `alloc_push` refuses, and a new arena is still the scope's.
- **http: a pool and an HPACK table grow where they were made.** Inside an `alloc_push` scope a pool's maps grew, and its
  h2 connections, their locks and their tables were made, in the scope, whatever allocator the pool had, and the
  requests after the scope's reset read the program's memory. They come from the pool's allocator now (an h2 connection
  from the global heap when that is full), and a pool on the default allocator made outside any scope stays on the
  global heap. Found by the independent check of this release, as were the two arena-list and session-cache cases its
  rows hold.
- **http: `read_ms` bounds a TLS peer's silence under `total_ms`**, in the handshake too (`tls_set_idle_timeout`, ask 6).
  With no `total_ms` it replaces SO_RCVTIMEO there, which signals faster than `read_ms` could stretch.
- **http: a native TLS failure is named by the TLS layer, never by elapsed time** (ask 9). With no deadline sandhi
  guessed, because an expired socket timeout used to look like a dead socket.
- **http: a TLS connection still holding bytes past its response is not pooled** (`tls_pending`, ask 6). A response
  ending exactly at `max_response_bytes` left the rest of its last record in the TLS layer, and the next request on the
  connection was answered by it, `SANDHI_OK`.
- **http/h2: a pooled connection is read before a request goes out on it** (`_h2_conn_catch_up_a`). What the server left
  while it sat idle is applied (SETTINGS, PING, WINDOW_UPDATE), and one that is closed or going away takes no request.
- **http/pool: the idle timeout reaches h2 connections.** One on a route no request came back to kept its socket and its
  TLS arena until the pool was closed.
- **http/pool: a unary MCP call's event stream is watched in linear time.** Every read copied and scanned the whole body
  again and asked about every earlier event: 6.3 s of client CPU for 8,000 progress events (0.8 MB).
- **http: a `HEAD` stays one across a 303** (RFC 9110 §15.4.4), in both redirect drivers.
- **http/url: a URL with any control byte or DEL is refused.** 29 of them went out in the request line.
- **http/download: the fd sink writes again when a signal interrupts it.** A download into a pipe or socket failed
  `SANDHI_ERR_INTERNAL`.
- **http/conn: signals no longer stretch `sandhi_conn_recv_all` / `sandhi_conn_send_all`** (ask 9): an interrupted call
  is made again with what is left of the socket's timeout, not the whole of it.
- **server: `run_async` parks** each connection's request read and refusal drain with its own `idle_ms` and `request_ms`
  (`async_wait_fd_ms`, ask 13; audit S2-06). An accept that fails for want of a descriptor while connections are in
  flight is tried again after the usual back-off, which holds none of them up and does not count towards
  `SANDHI_ACCEPT_GIVEUP`: they hold what it lacks.
- **server: a pooled start frees its handoff channel** (`chan_free`, ask 15): 1,120 B a start at the default backlog.
  A start keeps nothing now.
- **server: `idle_ms` drops a peer that stops inside a TLS record or the handshake** (ask 6); it held its worker, or all
  of `run_tls`, for `request_ms`.
- **server: the last two undrained refusals drain** (`Content-Length` beside `Transfer-Encoding`, a repeated framing
  field). An HTTPS client still sending its body never read the 400.
- **server: the peer of a socket that is not AF_INET is unknown.** An AF_UNIX client's path read as an address and port.
- **server: a router whose request arena is out of room answers 500.** It matched the empty path and answered 404.
- **net/resolve: `total_ms` bounds the lookup on Windows** (`net_resolve_ipv4_ms`, ask 1): 1.3 to 3 s before, for a name
  nobody answers for on Windows 11. **A nameserver with a zone** (`fe80::1%eth0`) **is asked** on its interface; a `resolv.conf`
  listing nothing else sent every lookup to 127.0.0.1.
- **discovery/daimon: a service name is one path segment.** `db#2` looked up, and registered, `db`; `../admin` left
  `/services/`. A `host` that is an object, `true`, a number or empty is a miss.
- **discovery/local: the one-shot mDNS query on Windows** (`sock_sendto`, ask 14); it kept the QU query from 5353.

### Not fixed here

- **`write_ms` over TLS under `total_ms`** still does nothing: a peer that stops reading holds an upload until
  `total_ms`. On cyrius 6.8.0 the TLS idle timeout ends a write whose peer is reading (its wait for POLLOUT needs a third
  of the send buffer free), so writes do not have it. Reported to cyrius with a repro; roadmap, *Blocked on another repo*.
- **`alloc_reset()` in a program that has started a thread.** `lib/tls` keeps the parsed system roots in `alloc()` memory,
  so the next `https://` request under the default trust crashes after one (reported to cyrius with a repro; without
  threads sandhi keeps them out of its reach, and a trust-store policy does not use them). And it takes every TLS
  connection still open or pooled: close the pool first.
- **The daimon registry's route** (`/services/{name}` or `/v1/services/{name}`) is still the maintainer's decision.

### Docs

- The stdlib-asks doc and pramana's static-data advisory are archived. The advisory was cyrius's and is fixed: an empty
  program with sandhi's stdlib has 54,312 B of `.bss` on 6.8.0 (123,872 B on 6.7.18), a sandhi call adds 3,152 B, and
  `CYRIUS_DCE=1` drops what nothing reachable uses.
- `docs/guides/`: timeouts (the knobs over TLS, signals), connection-pool, http2-manual, redirects-and-security, server.
  The hoosh / ifran coordination doc described a public DNS fallback and an mDNS stub sandhi does not have.

### Verification

- **5,715 assertions** on Linux, all passing: sandhi 1,137, h2 1,798, alloc 643, rpc 500, server 309, client 710,
  h2_live 275, stream 265, discovery 77, raw include 1. Each fix's rows were run on the unfixed source and fail there; the
  new rows name their mutations. Real hosts, cross-built with 6.8.0: macOS arm64 and Intel 5,664 each, aarch64 Linux
  (Raspberry Pi) 5,714, Windows 11 5,588; under wine 5,592. All passing.
- The SSE watch was compared with the one it replaces over 60,000 random bodies (6.4 M reads): the same answers.
  2,100 requests to `run_async` with 8 clients stalled: all 200, no heap, freelist or descriptor growth, plain and with the
  poisoning allocators.
- `cyrius fuzz` 15/15, plain and `--poison=ab`; `programs-compile-check` (36 programs), `surface-link-check`
  (1,373 fns), lint (CI's allowlist), fmt and vet clean; the smoke builds (DCE, libssl, aarch64, Windows, agnos) pass.
- All five dist bundles regenerated with `cyrius distlib --all` (a second run changes nothing). `.deps`: `io` leaves the
  `rpc` and `discovery` profiles; the others list the same leaves in another order.

## [1.14.10] — 2026-12-14

A comment, found by cyrius 6.7.21's docs pass. ⛔ Tag only after cyrius 6.7.21 is out: the comment states
6.7.21's sizes, and 6.7.21 folds this release. Pin unchanged (cyrius 6.7.18); the code, the public API and the
bundles' Requires are unchanged.

### Changed

- **`_sandhi_server_async_arena_size`'s comment gives the task sizes per cyrius version.** It said a task is 64 bytes
  on Linux and macOS, 56 on Windows and 48 on agnos: true through cyrius 6.7.20 (every installed slot from 6.7.10 to
  6.7.20), but cyrius 6.7.21's park with a deadline grows `TASK_SIZE` to 80 on Linux, cx and macOS and 88 on Windows
  (agnos stays 48). The function reads `TASK_SIZE` and `RT_SIZE`, so the arena already follows; only the comment was
  stale. The five dist bundles carry the new version header; dist/sandhi.cyr and dist/sandhi-server.cyr also carry
  the new comment.

## [1.14.9] — 2026-12-12

Two fixes found by cyrius 6.7.19. Pin unchanged (cyrius 6.7.18); the public API and the bundles' Requires are
unchanged.

### Fixed

- **The download sink asks for at most 1 GiB per write.** `_sandhi_dl_fd_sink` handed the whole remainder of a
  received block to one `file_write`. macOS refuses a count over INT_MAX (EINVAL) and Windows' WriteFile takes a
  32-bit count, so a 2^32 request wrapped to 0 and the download failed. Each write is now `_sandhi_dl_rw_chunk(n)`, at
  most 1 GiB, as cyrius's `lib/io.cyr` does since 6.7.19 (`_io_rw_chunk`). cyrius
  `docs/development/issues/2026-12-11-fold-io-loops-pass-one-request-over-int-max.md`. Rows: `tests/client.tcyr` +4
  (4096, exactly 1 GiB, INT_MAX + 1, 2^32); 662 / 662.
- **The fuzz driver gives a real digest and a real case number where no shared page maps, and a case that exits 0
  is not a pass.** `fuzz/fz_driver.cyr` mapped its case record MAP_SHARED and, when that failed (cx, agnos), fell back
  to `alloc(16)` and still forked, so the parent read its own copy: every run printed `digest 0` (a `--poison=ab`
  differential could not differ there) and a failing case was named `case -1`. A case that called `exit(0)` ended
  the run as `<n> cases, digest 0`, exit 0 — a pass with the rest of the cases never run. The child now records into
  a file both processes hold (or the cases run in-process), the parent checks the record it reads back, and the
  record names case n only after the last case. cyrius 6.7.19's fix of its own copy, ported (cyrius
  `docs/development/issues/2026-12-11-sandhi-fz-driver-private-page-fork-and-exit-zero-digest.md`). `cyrius fuzz`:
  15 / 15 natively.


## [1.14.8] — 2026-12-11

**A JSON string comes back decoded, and PUT and DELETE take options.** No pin change (6.7.18).
Three new public verbs, six functions with their `_a` forms: `sandhi_json_get_raw(_a)`,
`sandhi_http_put_opts(_a)` and `sandhi_http_delete_opts(_a)`. Both items were filed against
cyrius on 2026-12-06, found by yantra 1.2.0 / 1.2.1: "`sandhi_json_get_string` returns the raw
JSON token" and "the RPC / WebDriver calls take no request options".

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`. Bumping a consumer's cyrius pin is not enough
until that release ships.

**Visible to a consumer:**
- **`sandhi_json_get_string(_a)` decodes** (the maintainer's decision D8, 2026-12-11). A JSON
  string comes back unescaped: `\"` `\\` `\/` `\b` `\f` `\n` `\r` `\t`, and `\u` with four hex
  digits as UTF-8, a surrogate pair as one code point. A string holding an escape JSON does not
  define, a `\u` without four hex digits, a lone surrogate or `\u0000` (a C string cannot carry
  U+0000) is refused: 0, never decoded in part. JSON `null` is 0, as an absent member is. A
  number, `true`, `false`, an object or an array still comes back as its JSON text. Through
  1.14.7 it answered the token's bytes between the quotes, so `{"value":"a\nb \"q\""}` read
  `a\nb \"q\"` with its backslashes, and `{"value":null}` read the text `null`. **A caller that
  wants the wire text uses the new `sandhi_json_get_raw(_a)`**, which answers exactly what
  `get_string` answered through 1.14.7.
- **`sandhi_json_get_int(_a)` reads `true` as 1** (D8; it read 0). `false` and `null` are 0,
  numbers as before, and a string's leading digits still read as a number (`"42"` is 42).
- **What the decode reaches inside sandhi:** a WebDriver session or element id
  (`sandhi_wd_extract_session_id`, `_element_id`), a WebDriver or JSON-RPC error message
  (`sandhi_rpc_err_message`, `sandhi_rpc_mcp_error_message`) and a daimon lookup's host come
  back decoded. A `null` W3C `value.sessionId` now falls back to the legacy top-level
  `sessionId` (it was the id `null`); a `null` WebDriver `message` falls back to the error code;
  a daimon answer whose `host` is `null` is no service (it was a host named `null`).
  `sandhi_rpc_mcp_result_raw` still answers the `result` as JSON text, a string with its quotes
  and escapes. An MCP response's `id` and a daimon `port` still read digits only, so `true`
  never passes for request 1 or port 1.
- **`sandhi_http_put_opts(_a)` / `sandhi_http_delete_opts(_a)`**: PUT and DELETE with an options
  struct (timeouts, response cap, redirects, pool, TLS policy), shaped like the GET and POST
  forms. Through 1.14.7 only the `_retry` and `_auto` forms took options for these methods.
- **Every `sandhi_wd_*` / `sandhi_ap_*` verb takes its endpoint's registered options,
  `sandhi_wd_delete_session` included**, and is now shown to: the issue's repro
  (`sandhi_wd_get_url("http://127.0.0.1:9988", "s")` against a peer that accepts and never
  answers) ends `SANDHI_ERR_TIMEOUT` at the bound registered with
  `sandhi_rpc_set_default_options`. The registry, and the receive buffer that grows from
  16 KiB instead of taking the 256 KiB cap per call, shipped in 1.14.1 and 1.14.0; this release
  closes the issue's remainder (the DELETE / PUT verbs, the per-verb rows).
- **A call with no options registered is still unbounded.** sandhi adds no default timeout: a
  WebDriver script, a page load or an MCP tool call may run for minutes, and a default would end
  a working long call. A driver that stops answering holds such a call; register `read_ms` /
  `total_ms` for the endpoint to bound it.

### Added

- **rpc/json: `sandhi_json_get_raw_a(a, body, path)` / `sandhi_json_get_raw(body, path)`**: the
  value at the dotted path as its raw token, a string's bytes between its quotes undecoded, any
  other value's JSON text (`null` is `"null"`).
- **http: `sandhi_http_put_opts_a(a, url, user_headers, body, body_len, opts)` /
  `sandhi_http_put_opts(...)` and `sandhi_http_delete_opts_a(a, url, user_headers, opts)` /
  `sandhi_http_delete_opts(...)`** (`src/http/client.cyr`). With `opts` 0 they are
  `sandhi_http_put` / `sandhi_http_delete`.

### Changed

- **rpc/json: `sandhi_json_get_string(_a)` decodes and `sandhi_json_get_int(_a)` reads `true` as
  1** (D8, above). The decoder is sandhi's own (`_sandhi_json_unescape`), not lib/str's
  `str_json_unescape_cstr`: that one lets an unknown escape stand for itself, turns a lone
  surrogate into U+FFFD and always takes the global heap, where D8 refuses the first two and
  every `_a` reader takes the caller's allocator. A refused string takes nothing from `a`. The
  module's header said a string value came back "unescaped" since 1.14.1; through 1.14.7 it did
  not.
- **rpc/mcp, discovery/daimon:** the MCP response-id match (`_sandhi_mcp_sse_response_a`,
  `_sandhi_mcp_sse_stop`) and the daimon port read through `_sandhi_json_path_int`, the
  digits-only reading `get_int` had through 1.14.7. The private `_sandhi_json_get_raw_a` (JSON
  text, a string with its quotes) is `_sandhi_json_get_text_a`, so it is not mistaken for the
  public `sandhi_json_get_raw_a`.
- **Docs:** the WebDriver dialect's header and `sandhi_rpc_set_default_options` say which verbs
  the registered options reach and that nothing bounds a call without them;
  `docs/guides/timeouts.md` lists the new `_opts` verbs and the RPC bound.
- **Roadmap:** the shared bind row on macOS, provisionally 1.14.8, is provisionally 1.14.9.
- **README:** the snapshot names 1.14.8.

### Measured

The default heap per RPC call, 23 WebDriver / Appium verbs and an MCP call against a loopback
peer, x86_64 Linux (a throwaway probe; `tests/rpc.tcyr` keeps the `_a` row):

| | 1.14.7 | 1.14.8 |
|---|---|---|
| `_a` verbs, an arena reset after each call, no options registered | 0 B | 0 B |
| the same with options registered (timeouts, a 1 MiB cap) | 0 B | 0 B |
| the same with a pool registered | 0 B | 0 B |
| `get_url_a` / `delete_session_a` timing out against a silent peer (40 calls) | 0 B | 0 B |
| a refused connect (20 calls) | 0 B | 0 B |
| `sandhi_json_build_a` (100 builds) | 0 B | 0 B |
| the default-allocator verbs, per call | 18,200 – 19,552 B | 18,200 – 19,552 B |

The issue measured ~266 KB an eval and ~808 KB a click on 1.13.7; 1.14.0's receive buffer
(16 KiB first, grown as the response needs) and 1.14.1's `_a` threading of the JSON build, the
session URL and the headers took that to the table's figures. A default-allocator verb's ~18 KB
is that first buffer and the request, on the heap the caller chose.

### Verification

- **5,555 assertions** on Linux, all passing: sandhi 1,122, h2 1,794, alloc 631, rpc 500,
  server 284, client 658, h2_live 227, stream 265, discovery 73, raw include 1. The 119 new:
  rpc 103 (`rpc/1148/*`: 89 for D8, among them the issue's two repro lines verbatim, every
  escape, the refusals, each value kind through the three readers and their `_a` forms, and the
  internal readers; 14 for the registered options: the cap on each of the 23 verbs in both
  forms, the repro's `get_url` and `delete_session` timing out, the unbounded default, and the
  global heap across every verb) and client 16 (`client/1148/put_delete_opts`). Mutations each
  fail rows: `get_string` answering the raw token (35 rows); the MCP id and daimon port read
  through `get_int` (3); `delete_opts` dispatched without its options (6, the silent-peer rows
  now failing instead of hanging); DELETE sent without the registered options (6).
- Under wine 5,454 (1,106 / 1,792 / 623 / 486 / 278 / 631 / 227 / 256 / 55), all passing. As
  aarch64 under qemu 5,554 (every suite as on Linux but the raw include), all passing, the
  client suite on two of its five runs: on the other three one or two TLS timing rows
  (`client/1145/tls_socket_failure_under_deadline`, `client/1141/tls_slow_response_read_ms`)
  failed, the host at load 15-30 on 16 cores. Those rows bound an emulated TLS exchange in a
  few hundred milliseconds; this release touches neither path, and they pass on Linux and
  under wine.
- `cyrius fuzz` 15/15, plain and `--poison=ab` (the json harness also reads every probed path
  with `sandhi_json_get_raw_a`, checks a decoded string is never longer than its token, and
  probes four escapes cut short at a string's end); `programs-compile-check` (36 programs),
  `surface-link-check`, lint (CI's allowlist), fmt and vet clean; the smoke builds (DCE, libssl,
  aarch64) pass.
- All five dist bundles regenerated with `cyrius distlib --all` (a second run changes nothing);
  `.deps` leaf sets unchanged; the tls and server bundles differ by the version only.
  `tests/sandhi_raw_include.tcyr` compiles `dist/sandhi.cyr` alone (`--no-deps`), so its
  `# Requires` block is compile-verified.

## [1.14.7] — 2026-12-08

**A pooled server's start no longer keeps its records.** No pin change (6.7.18), no new public
verb. The remainder of the 1.14.1 review's SERVER-1, roadmap 1.14.7.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`.

**Visible to a consumer:**
- **A stop and restart of `run_pooled` / `run_pooled_tls` keeps only the handoff channel**
  (and the 16-byte sockaddr lib/net keeps per bind, stdlib ask 7). Through 1.14.6 each start took
  its workers' start-up slots and arguments, its peer table (with `max_conns_per_peer`, and a
  mutex of its own) and its accept state from the global heap, which has no free: 336 B a start
  of a 4-worker pool, and 14,408 B at the defaults (128 workers, backlog 128) with a per-peer
  cap. Measured on Linux, a 16-worker pool with backlog 128 and a per-peer cap kept 4,792 B a
  start and now keeps 1,136 B: the channel's 1,120 and the sockaddr.
- **A stop still waits for no worker.** The start's records are one block that the accept thread
  and each worker hold, and whichever lets go last frees it. A worker still serving when its
  server stops keeps them until its connection ends.
- **`run_async` frees its peer table** (with `max_conns_per_peer`) when it returns.
- **Every peer table locks one mutex**, made once per process, where each had its own. A table's
  admit and release hold it for one scan of that table.

### Fixed

- **server: a pooled start's records are freed by the last of its threads**
  (`_sandhi_pool_rec_new` / `_hold` / `_release`, `_sandhi_server_pool_close`,
  `_sandhi_server_worker_quit_oom`; the 1.14.1 review's SERVER-1, P3). One lib/freelist block per
  start holds a reference count, the peer table, the start-up slots and the worker arguments.
  The accept thread holds one reference and takes another for each worker before spawning it,
  giving it back at once when the spawn fails; a worker gives its own back as it exits, whether
  at start-up on an allocation failure or when the channel closes. Every way out of the accept
  loop (a stop, a stop while saturated, a fatal accept error, no ready worker) closes the
  channel, then the listening socket, then lets go. The accept state is on the stack, as the
  inline pool's already was. The roadmap expected this to need S2-10's wait for the workers;
  a last-one-out count does not, so a stop is no slower.
- **server: a peer table is a lib/freelist block, freed with its loop**
  (`_sandhi_peer_table_new`, `_sandhi_peer_table_free`, `_sandhi_peer_mutex`): by a pooled start's
  last thread, and by `run_async` on each of its returns.

### Changed

- **Struct sizes:** `SANDHI_POOL_WORKER_ARG_SIZE` 72 → 80 (`+72 REC`),
  `SANDHI_POOL_TLS_WORKER_ARG_SIZE` 104 → 112 (`+104 REC`).
- **Roadmap:** 1.14.7 is this; 1.14.8 is the shared bind row on macOS (provisional). The handoff
  channel and macOS's detached-thread leftovers are under *Blocked on another repo*, with stdlib
  asks 15 (`chan_free`) and 16 (a detached thread on macOS that keeps nothing once it exits)
  filed in
  [`issues/2026-12-07-stdlib-asks-from-the-1-14-1-audit.md`](docs/development/issues/2026-12-07-stdlib-asks-from-the-1-14-1-audit.md).
- **README:** the snapshot names 1.14.7 (it still named 1.14.5).
- **The stdlib asks are filed in cyrius.** Each of the sixteen asks in the asks doc is now its own
  issue in cyrius's `docs/development/issues/` (fifteen filed 2026-12-08; ask 15 joins pravash's
  `chan_free` issue of 2026-11-13). All sixteen are core stdlib, none in a folded library. Through
  this release the doc said "routed upstream", but none of asks 1–14 had been filed there.

### Not fixed here

- **Blocked on another repo:** the channel each pooled start keeps (ask 15), and on macOS each
  detached worker's control block and, on arm64, its pthread stack (ask 16); `run_async`
  cooperative I/O (S2-06, ask 13); the Windows mDNS lookup without 5353 (ask 14). **Roadmap
  1.14.8:** the shared bind row on macOS. Optional, and waiting on stdlib verbs, as before: the
  libssl trust-store probe row, a 408 over TLS, a TLS handshake reset after its timeout (ask 9), a
  TLS refusal behind a reset (ask 12) and a manual h2 verb's timeout on a caller's TLS conn
  (ask 9).

### Verification

- **5,436 assertions** on Linux, all passing: sandhi 1,122, h2 1,794, alloc 631, rpc 397,
  server 284, client 642, h2_live 227, stream 265, discovery 73, raw include 1. The 14 new
  assertions (server, `server/1147/pool_records`): ten start/stop cycles each of `run_async`,
  `run_pooled` and `run_pooled_tls` (4 workers, backlog 4, a per-peer cap) keep no freelist
  block (`_fl_arena_pos` unmoved) and at most 256 B of the global heap a start beyond what
  lib/thread keeps for each of its 4 workers (on Linux nothing, so 144 B measured, was 664 B; on
  Windows a 48-byte CreateThread block, on macOS arm64 about 1 KiB, stdlib ask 16: the row's
  first macOS CI run failed a flat 256 B bound, and the bound now measures that cost first); and a `run_pooled` stopped with its only worker in a handler returns 0 within
  1 s, the worker still answers 200, and a freelist block of the records' size taken right after
  the stop is untouched by that worker's exit. Six mutations each fail a row: a release that
  does not free; a plaintext, or a TLS, worker that does not release; a release that keeps the
  peer table; `run_async` keeping its table at a stop; and no reference taken for a worker (the
  stop frees the records under it).
- Under wine 5,335 (1,106 / 1,792 / 623 / 383 / 278 / 615 / 227 / 256 / 55), and as aarch64
  under qemu 5,435, all passing.
- `cyrius fuzz` 15/15, plain and `--poison=ab`; `programs-compile-check` (36 programs),
  `surface-link-check` (1,317 fns), lint (CI's allowlist), fmt and vet clean; the smoke builds
  (DCE, libssl, aarch64, agnos) pass, as do the loopback gates that drive the pooled servers:
  the server-side TLS gate (`_server_tls_probe`, all eight checks, among them 16 concurrent
  handshakes against a pooled TLS server) and the accept-error gate.
- All five dist bundles regenerated with `cyrius distlib --all` (a second run changes nothing);
  `.deps` leaf sets unchanged; the tls, rpc and discovery bundles differ by the version only.

## [1.14.6] — 2026-12-08

**mDNS lookups no longer bind 5353 beside the host's responder.** No pin change (6.7.18), no
new public verb. The 1.14.1 review's mDNS finding, roadmap 1.14.6. The item that held 1.14.6
until now, `run_async` cooperative I/O (S2-06), took no number: lib/async has no park with a
deadline, so it moved to *Blocked on another repo* with stdlib ask 13, and lands on whatever
line is open once a cyrius release has one (the maintainer's call: a blocked item never holds a
version).

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`.

**Visible to a consumer:**
- **The default mDNS resolver sends a one-shot query from an ephemeral port** (RFC 6762
  §5.1), on one unconnected socket that reads the answer: a responder answers a query from a
  port other than 5353 by unicast to that port, repeating its ID and question (§6.7). Through
  1.14.5 its QU query bound two sockets to 5353 beside the host's responder. With
  SO_REUSEADDR the kernel could hand a unicast datagram meant for avahi-daemon or
  systemd-resolved to the lookup's socket during its 500 ms, and two lookups at once (two
  threads of one process) shared a SO_REUSEPORT group on 5353, so a unicast answer reached
  one of them and the other missed (since 1.6.12). Measured on a host whose responder is
  systemd-resolved 262: the 1.14.5 QU and QM queries both missed the host's own name, and the
  one-shot query answers it in under 1 ms.
- **Its query carries a random ID, and an answer must carry it.** A datagram under another ID
  is passed over. No entropy for the ID refuses the lookup, as the DNS lookups do.
- **A responder that answers only by multicast is heard by the QM resolver, not the default
  one.** The QU query joined the group, so it also heard a multicast answer; a one-shot query
  does not, and RFC 6762 §6.7 makes a unicast answer a MUST. Chain
  `sandhi_discovery_local_mc_resolver` after the default resolver for such a responder, as
  documented since 1.5.5.
- **The QM resolver's receive socket is bound to the group address** (Linux, macOS): only
  datagrams sent to the group reach it, never a unicast one to this host's 5353, and every
  lookup bound there still hears each multicast answer.
- **Windows is unchanged:** its lib/net has no `sendto`, so the default resolver keeps the QU
  query there, and the QM socket binds INADDR_ANY (Windows cannot bind a multicast address).
  Stdlib ask 14 asks for a public `sock_sendto` on every target.

### Fixed

- **discovery/local: the default lookup is a one-shot query** (`_sandhi_local_oneshot_at_a`,
  `_sandhi_local_oneshot_open`; found by the 1.14.1 review). The send is lib/syscalls'
  `sys_sendto`, the address filled by the stdlib's private `_net_sa4_fill` (lib/net has no
  public sendto, ask 14); a send a signal interrupts is made again within the 500 ms. The
  receive loop takes an ID (`_sandhi_local_recv_for_id_tmo`; -1 for any, as the QM path
  passes): a datagram under another ID is one of the 8 it reads. On Windows
  `_sandhi_local_query_a` keeps `_sandhi_local_query_2sock_a` with the QU bit.
- **discovery/local: the QM receive socket binds the group** (`_sandhi_local_mc_rx_open`),
  except on Windows.
- **tests/discovery: the exclusive-holder bind row holds the address the RX binds** (the
  group; INADDR_ANY on Windows). Its holder bound INADDR_ANY, which refuses the group-bound
  RX on Linux only: XNU lets a SO_REUSEADDR socket bind a specific address beside a wildcard
  holder that shares nothing, so on macOS the RX bound and `mdns/bind: a port held without
  sharing still refuses` and `and the failure is logged` failed. Found by the macOS arm64 CI
  job; a test fix only, since the group-bound RX is correct on macOS.

### Changed

- **Roadmap:** mDNS one-shot queries are 1.14.6 (this), pooled servers' per-start records
  1.14.7. `run_async` cooperative I/O moved to *Blocked on another repo*: lib/async at 6.7.18
  wakes a parked task only when its fd fires, `async_with_timeout` retires its task and
  spawns a sentinel per call (so an inactivity timer re-armed per read grows the batch), an
  `async_interval` tick delays the batch's end by up to a period, and on Windows and agnos a
  task cannot park on a socket at all. Stdlib asks 13 (a park with a deadline) and 14 (a public
  `sendto`) are filed in
  [`issues/2026-12-07-stdlib-asks-from-the-1-14-1-audit.md`](docs/development/issues/2026-12-07-stdlib-asks-from-the-1-14-1-audit.md).

### Not fixed here

- **Blocked on another repo:** `run_async` cooperative per-connection I/O (S2-06, ask 13) and
  the Windows mDNS lookup without 5353 (ask 14), each a patch on the open line once its cyrius
  release ships. **Roadmap 1.14.7:** pooled servers' per-start records. Optional, and waiting on
  stdlib verbs, as before: the libssl trust-store probe row, a 408 over TLS, a TLS handshake
  reset after its timeout (ask 9), a TLS refusal behind a reset (ask 12) and a manual h2 verb's
  timeout on a caller's TLS conn (ask 9).

### Verification

- **5,422 assertions** on Linux, all passing: sandhi 1,122, h2 1,794, alloc 631, rpc 397,
  server 270, client 642, h2_live 227, stream 265, discovery 73, raw include 1. The six new
  rows (discovery): the QM receive socket, sent a unicast answer and then a multicast one,
  reads the multicast one; a one-shot lookup against a fake responder on loopback reads the
  answer to its own ID, not one under another ID sent first, from a query whose source port is
  not 5353 and whose class carries no QU bit; two one-shot lookups at once each read their own
  answer. Each was checked by a mutation that fails it (the bind to INADDR_ANY, no ID check,
  the QU bit, a socket bound to 5353, which also fails both two-lookup rows). The matcher, heap
  and EINTR rows now read on an unconnected socket bound to 127.0.0.1, the one-shot's shape:
  a group-bound socket no longer hears the unicast they send, and the heap row would have
  passed without reading a datagram. `qu_unicast` (tests/sandhi.tcyr) runs on Windows only,
  where the QU query still is (checked under wine: it fails on a wrong expected address).
  Under wine 5,321 (1,106 / 1,792 / 623 / 383 / 264 / 615 / 227 / 256 / 55; the group-bound
  and one-shot rows skip there), and as aarch64 under qemu 5,421, all passing. The exclusive
  bind row's holder fix keeps both counts (discovery 73 on Linux, 55 under wine); a mutant
  whose holder shares the port fails both of its rows. macOS is covered by CI's arm64 job
  only.
- **Live, against systemd-resolved 262** (the host's own mDNS responder, on 5353):
  `programs/_mdns_probe.cyr` resolves the host's own name in under 1 ms; the 1.14.5 build of
  it missed (502 ms), as did the QM query on either build.
- `cyrius fuzz` 15/15, plain and `--poison=ab`; `programs-compile-check` (36 programs),
  `surface-link-check` (1,308 fns), lint (CI's allowlist), fmt and vet clean; the smoke builds
  (DCE, libssl, aarch64, agnos), the eight live gates and `_alpn_runtime_probe` pass; every
  suite builds for agnos.
- All five dist bundles regenerated with `cyrius distlib --all` (a second run changes nothing);
  `.deps` leaf sets unchanged.

## [1.14.5] — 2026-12-08

**Six remainders of the 1.14.1 audit.** No pin change (6.7.18), no new public verb. The
maintainer's call: these six ship now, and the three larger remainders (`run_async`
cooperative I/O, mDNS one-shot queries, pooled servers' per-start records) become roadmap
1.14.6-1.14.8, one per patch. The ones that wait on a stdlib verb stay where they were.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`.

**Visible to a consumer:**
- **A TLS read or write that fails under `total_ms` is named by the TLS layer, not by the
  time it took.** A deadline that passed is `SANDHI_ERR_TIMEOUT`, a socket that failed
  `SANDHI_ERR_CONNECT`, and a TLS-layer refusal `SANDHI_ERR_TLS`. A slow but live transfer
  that then failed for another reason (a reset mid-upload, a close with no close_notify) read
  TIMEOUT, so the `_retry` verbs treated a dead connection as a slow one. Applies on the
  native backend: buffered, stream, download and h2 paths.
- **A failed TLS write is asked what failed, as reads have been since 1.14.1:** a TLS-layer
  failure (OOM) is `SANDHI_ERR_TLS`, where it read CONNECT.
- **An `_auto` request whose h2 promotion the TLS layer refuses answers `SANDHI_ERR_TLS` at
  once** (native backend), instead of opening a second connection for the HTTP/1.1 path into
  the same refusal.
- **A pin no SPKI can match is refused before anything is sent:** an open or request whose
  policy pins anything but the 64 hex digits of a SHA-256 (a SHA-1, a base64 `sha256/...`, a
  typo) fails `SANDHI_CONN_OPEN_TLS` / `SANDHI_ERR_TLS` without connecting. It connected and
  handshook to a pin check that could only fail. `sandhi_tls_policy_new_pinned` still builds
  the policy (returning 0 would leave a caller who skips the check with no policy at all); to
  check a pin at startup, `sandhi_fp_normalize(pin)` must give 64 digits.
- **A unary MCP call answered with an event stream returns at its response event,** however
  long the server keeps the stream open (MCP asks a server to close it, SHOULD); it waited
  for the server to close, or for a registered `total_ms`. JSON answers, keep-alive pooling
  and redirect following are unchanged; the conn that carried a stream is closed.
- **The connection pool gives back a route it finds empty:** each HTTP/1.1 route's key and
  list are freelist blocks now, deleted by the pool's periodic sweep. A pool serving many
  distinct hosts no longer keeps about 150-300 B per host for its life.

### Fixed

- **conn, client, pool, stream, download, h2: a failed TLS read or write takes the TLS
  layer's verdict** (`_sandhi_conn_io_verdict`; found by the 1.14.1 review, unchanged since
  1.14.0). Every failed native read or write records a sticky code: under a request deadline
  the TLS layer waits on the socket itself and SO_RCVTIMEO / SO_SNDTIMEO never fire, so its
  `TLS_ERR_TIMEOUT` is the deadline and `TLS_ERR_IO` a dead socket. The elapsed check, which
  read any failure that took the whole armed timeout as TIMEOUT, stays only where the TLS layer
  cannot tell those apart: with no deadline (an expired SO_*TIMEO is `TLS_ERR_IO` too, stdlib
  ask 9), on plaintext and on libssl. Writes now return the read side's TLS sentinel for a
  refusal, mapped to `SANDHI_ERR_TLS` by every caller.
- **h2: a promotion refused by the TLS layer is the request's answer** (`_h2_promote_final`;
  native backend). DNS failures and timeouts already were (1.14.1). The deprecated libssl
  backend reports every failed handshake as TLS, resets included, so it keeps the fallback.
- **tls_policy: an unmatchable pin is refused in `_sandhi_policy_pre_open_a`** (S6-17), the one
  place every policied open goes through, by `_sandhi_fp_pin_ok` (allocates nothing).
- **pool, rpc: the buffered reader ends a 2xx event stream at the answer** (found by the
  1.14.1 review). A request whose context carries an SSE stop (`_sandhi_reqctx_sse_stop`, set
  by the unary MCP call through `_sandhi_http_dispatch_stop_a`) has a `text/event-stream` body
  watched as it arrives (`_sandhi_sse_watch`): the complete events so far are decoded (complete
  chunks only) and their data handed to the stop, here `_sandhi_mcp_sse_stop` (the request's
  id with a `result` or `error`, or a null-id error). On a yes the body is cut after the last
  complete chunk and given the terminating chunk, so the parser reads a whole message, and the
  conn is not pooled. The scratch is freelist memory, given back each read.
- **pool: emptied routes are deleted** (S3-16). The sweep that reaps stale conns once per idle
  timeout now deletes a route it leaves empty and frees its key and list; a route a request
  still uses is made again at its next put. Lists are built in freelist blocks at
  `max_per_host` (at most 16) and grow by doubling with the old room given back; a list that
  cannot grow drops the conn (closed), where `vec_push` aborted the process.

- **tests: "S1-05: whole" (`tests/server.tcyr`) reads its response until it is all in.** It took
  one `recv` for a response the server writes in two sends (its head, then its body), and on
  the macOS CI job the second, small send waited for the first's ACK (Nagle), so the row read
  the head alone: CI failed at 7c4672d, and the 1.14.3 release run failed the same step.
  `_sv_read_n_ms` reads up to the expected length or the timeout. Test-only.

### Changed

- **Struct sizes:** `SANDHI_REQCTX_SIZE` 72 → 80 (`+72 SSE_STOP`); the exchange cell 48 → 64
  (`+48 STOP`, `+56 WATCH`). The pool's route keys no longer come from the pool's allocator.
- **Internal signatures:** `_sandhi_http_exchange_a`, `_sandhi_http_exchange_keepalive_rc_a`
  and `_sandhi_http_exchange_io_a` take the request context last;
  `_sandhi_http_exchange_keepalive_a` is unchanged.

### Not fixed here

- **Roadmap 1.14.6-1.14.8**, one per patch: `run_async` cooperative per-connection I/O
  (S2-06, P2); mDNS lookups from an ephemeral port (RFC 6762 §5.1 one-shot queries) instead
  of beside the resident responder on 5353; pooled servers' per-start records (the accept loop
  waiting for its workers). Optional, and waiting on stdlib verbs, as before: the libssl
  trust-store probe row, a 408 over TLS, a TLS handshake reset after its timeout (ask 9), a TLS
  refusal behind a reset (ask 12) and a manual h2 verb's timeout on a caller's TLS conn (ask 9).

### Verification

- **5,416 assertions** on Linux, all passing: sandhi 1,122, h2 1,794, alloc 631, rpc 397,
  server 270, client 642, h2_live 227, stream 265, discovery 67, raw include 1. The 21 new
  rows: a close after a pause past `read_ms` under a deadline is CONNECT (and TIMEOUT with no
  deadline); a refused promotion makes one handshake, not two; four unmatchable pins and an
  HTTPS request refused before the listener sees a connection, a well-formed pin still tried;
  twenty rounds of fresh routes keep the map at a round's size and the heap flat; a chunked
  stream (the answer split across two chunks), a close-delimited one and a null-id error each
  answered within 1.5 s while the server holds the conn 3 s. Each was checked by a mutation
  that fails it. Under wine 5,319 (1,106 / 1,792 / 623 / 383 / 264 / 615 / 227 / 256 / 53; the
  route row skips there, having no socketpair), and as aarch64 under qemu 5,415, all passing.
- `cyrius fuzz` 15/15, plain and `--poison=ab`; `programs-compile-check` (36 programs),
  `surface-link-check` (1,304 fns), lint, fmt and vet clean; the smoke builds (DCE, libssl,
  aarch64, agnos), the eight live gates and `_alpn_runtime_probe` pass; every suite builds for
  agnos.
- All five dist bundles regenerated with `cyrius distlib --all` (a second run changes nothing);
  `.deps` leaf sets unchanged.

## [1.14.4] — 2026-12-07

**A caller's own TLS ALPN list, on a raw connection.** The 1.14.x line's last proposal item.
No pin change (6.7.18). Two new public verbs, `sandhi_conn_open_alpn_a` and
`sandhi_conn_open_alpn`.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`.

### Added

- **tls_policy: `sandhi_conn_open_alpn_a(a, addr, port, sni_host, protos, policy, connect_ms,
  read_ms, write_ms)` / `sandhi_conn_open_alpn(...)`** (`src/tls_policy/apply.cyr`): open a TLS
  connection advertising the caller's own ALPN list (RFC 7301), for a protocol the caller then
  speaks over `sandhi_conn_send` / `_recv`. `protos` is a comma-separated list in preference
  order, the shape `SANDHI_ALPN_DEFAULT` and `sandhi_alpn_encode_protos` already use; `policy`
  is any TLS policy (pin, trust store, mTLS) or 0 for default verification; the timeouts are
  those of `sandhi_conn_open_fully_timed`. `sandhi_conn_alpn_selected(conn)` is what the server
  picked, or 0 when it picked none: RFC 7301 lets a server ignore ALPN, so the open does not
  fail on that and the caller checks before speaking.
  - **Per open, never process-wide:** the list rides the open's own request context into the
    ALPN hook and the policy hook alike. Nothing outlives the open; the TLS layer copies the
    wire bytes.
  - **Checked before connecting** (ADR 0004): at least one name, each 1-255 bytes, and at most
    255 bytes on the wire (the native client's cap). `a,,b` is refused, not read as `a,b`. A
    refused list fails as `SANDHI_CONN_OPEN_TLS`, as an unusable `sni_host` does, and nothing
    is sent.
  - **Advertised strictly:** a list the TLS layer will not take aborts the handshake
    (`SANDHI_CONN_OPEN_TLS`) instead of going out with no ALPN, which a server routing by ALPN
    would read as another protocol. sandhi's HTTP lists keep tolerating that, as before.
  - **No session cache, no pool:** the open neither offers nor stores a cached TLS session (the
    cache keys by host, hook and credentials, not by protocol), and the conn is the caller's.
- **Why only raw connections:** after the handshake, sandhi's HTTP client speaks HTTP/1.1, and
  h2 only on the promotion's own connection. Each already advertises exactly that (`http/1.1`,
  or `h2,http/1.1`), and a caller's list on an HTTP request would let a server pick a protocol
  the client then misreads as HTTP. The proposal records the design; it is archived as shipped.
- **docs/guides/tls-policy.md:** "A protocol of your own over TLS (ALPN)".

### Changed

- **Struct sizes:** `SANDHI_REQCTX_SIZE` 64 → 72 (`+64 ALPN_LIST`, the caller's list).
- **conn, tls_policy:** both hook paths build their ALPN context in one helper,
  `_sandhi_alpn_hook_ctx_a`; the policy hook's context is 32 bytes (`+24`, strict). The HTTP
  lists, their hooks and what they advertise are unchanged.

### Not fixed here

- **`programs/_alpn_hook_probe.cyr` segfaults** on the native default, at 1.14.2 as here. It is
  a v5.6.40-era stdlib probe that drives libssl's `SSL_CTX_set_alpn_protos` through
  `tls_dlsym` and includes no sandhi source; not a CI gate. Roadmap 2.0.0: it goes with the
  libssl retirement.

### Verification

- **5,395 assertions** on Linux, all passing: sandhi 1,122, h2 1,794, alloc 629, rpc 389,
  server 270, client 631, h2_live 227, stream 265, discovery 67, raw include 1. The 30 new
  client rows: the list check, the wire form and the hook an open runs; and live, over loopback
  against a native server on the fixture with its own list: its preference picks among the
  caller's names, a shared name is picked, no shared name picks nothing and the open still
  completes, the open with no policy offers the caller's list (the server records its pick
  before the fixture's certificate fails default verification), and three refused lists fail
  with no connection made. Two mutations each fail their path's rows: the policy hook
  advertising sandhi's HTTP list instead of the caller's, and the plain open doing so. Under
  wine 5,299 (1,106 / 1,792 / 622 / 375 / 264 / 604 / 227 / 256 / 53; every new row runs
  there), and as aarch64 under qemu 5,394, all passing.
- `cyrius fuzz` 15/15, plain and `--poison=ab`; `programs-compile-check` (36 programs),
  `surface-link-check` (1,285 fns), lint, fmt and vet clean; the smoke builds (DCE, libssl,
  aarch64, agnos) and the eight live gates pass, and `_alpn_runtime_probe` too; every suite
  builds for agnos.
- All five dist bundles regenerated with `cyrius distlib --all` (a second run changes nothing);
  the change reaches all five (`-server` takes the `conn.cyr` half). `.deps` leaf sets
  unchanged.

## [1.14.3] — 2026-12-07

**JSON Merge Patch (RFC 7396); JSON-RPC batch held.** No pin change (6.7.18). Two new public
verbs, `sandhi_json_merge_patch_a` and `sandhi_json_merge_patch`.

JSON-RPC 2.0 batch, which the roadmap listed for 1.14.3, is held for a consumer ask (the
maintainer's call). Its motivating use was MCP tool discovery, and MCP removed JSON-RPC
batching in its 2025-06-18 revision: the current Streamable HTTP transport says the body of a
POST "MUST be a single JSON-RPC request or notification", so an MCP batch verb would send
what a current server must refuse. The reasoning is in the proposal.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`.

### Added

- **rpc: `sandhi_json_merge_patch_a(a, target, patch)` / `sandhi_json_merge_patch(target,
  patch)`**, RFC 7396 (`src/rpc/json.cyr`). Applies the merge-patch document `patch` to
  `target` (`target` 0 is no target) and returns the result as new JSON text from `a`. A patch
  that is not an object is the result; an object merges member by member, `null` removes a
  member, any other value merges recursively. Text in, text out, like the rest of the JSON
  module: both documents are walked in place, with no tree.
  - **Input is checked, not interpreted** (ADR 0004): each document must be one JSON value under
    the RFC 8259 grammar (whitespace around it allowed), nested at most 256 levels, and an
    object the merge walks member by member must not repeat a name. Otherwise, and when `a`
    runs out, the result is 0. The grammar check is iterative, so a 100,000-deep document is
    refused without recursing.
  - **Names compare as JSON strings:** escapes and UTF-8 are decoded before comparing, so
    `"a"` names member `a`, and an escaped and a raw `é` are one name. A kept member keeps
    the target's spelling.
  - **Output:** objects the merge builds are compact; values it copies keep their text. Members
    come in the target's order, then the patch's new ones. The result is at most the two
    inputs' lengths together plus 2, and is the only allocation the merge makes.
  - **Cost:** matching names is quadratic in an object's member count.
- **fuzz: `fuzz/merge_patch.fcyr`**, the fifteenth harness: seeded target / patch pairs built
  from every JSON value kind, five shared member names in several spellings, and a third of
  patch members null; a quarter mutate the target and a quarter the patch. Every result must be
  one well-formed value within the size bound, merging the patch again must change nothing, and
  an unmutated pair spelled plainly must merge to the plainly spelled result. That last check is
  what catches a merge comparing names as raw bytes: idempotence alone cannot, because the
  second pass compares the same way.

### Changed

- **docs: the merge-patch / batch proposal** records the batch hold (with the MCP changelog and
  transport wording) and the merge patch's settled design; the roadmap moves batch to the
  held-for-a-consumer-ask list and TLS ALPN lists to 1.14.4.

### Verification

- **5,365 assertions** on Linux, all passing: sandhi 1,122, h2 1,794, alloc 629, rpc 389,
  server 270, client 601, h2_live 227, stream 265, discovery 67, raw include 1. The 60 new rpc
  rows include every RFC 7396 Appendix A case and the §3 example. Each new check was confirmed
  by a mutation: no grammar check, no repeated-name check, and names compared raw each fail
  their rows (the last also fails the fuzz harness, case 29). Under wine the rpc suite runs 375,
  all passing, and as aarch64 under qemu 389 (only rpc was re-run on those two: the other
  suites' code is unchanged since 1.14.2, which brings wine to 5,269).
- `cyrius fuzz` 15/15, plain and `--poison=ab`; `programs-compile-check` (36 programs),
  `surface-link-check` (1,277 fns), lint, fmt and vet clean; the smoke builds (DCE, libssl,
  aarch64, agnos) pass.
- All five dist bundles regenerated with `cyrius distlib --all` (a second run changes nothing).
  The merge reaches the full, `-rpc` and `-discovery` bundles; `-tls` and `-server` take the
  version stamp only. `.deps` leaf sets unchanged.

## [1.14.2] — 2026-12-07

**The roadmap's quick items, in one patch (the maintainer's call):** the three things the
1.14.1 wrap-up left undone, with what the re-review found, and five of the narrowed 1.14.1
remainders that each took a few lines. No pin change (6.7.18), no new public verb. JSON-RPC
batch, which the roadmap listed here, moves to 1.14.3; the other 1.14.5 remainders stay there.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`.

**Visible to a consumer:**
- **`sandhi_discovery_register` / `_deregister` give up after 5 s** with `SANDHI_ERR_TIMEOUT`,
  as the daimon lookup has since 1.14.1. A daimon that accepted and never answered held the
  caller until it went away.
- **A URL host must be an RFC 3986 reg-name.** `sandhi_url_parse` and every request refuse a
  bare host holding `"` `<` `>` `^` `` ` `` `{` `|` `}`, a `%` not followed by two hex digits, or
  a byte past ASCII, with `SANDHI_ERR_PARSE`. Such a host went out in a `Host` value a
  conforming server answers 400 (sandhi's own since 1.14.1). Give an internationalized name in
  its `xn--` form.
- **`sandhi_server_find_header(_a)` returns the RFC 9110 §5.5 field value:** the spaces and
  tabs before and after it are trimmed, as the server's own reads take the field. It trimmed
  leading spaces and the line's CR only, so `Host:\texample.com` reached a handler with its tab.
- **Running out of memory reads `SANDHI_ERR_INTERNAL` in three more places:** a request whose
  URL does not fit in its allocator (it read `SANDHI_ERR_PARSE`, as if the URL were malformed);
  a redirect whose `Location` resolves but does not fit (the 3xx came back as it was, `SANDHI_OK`,
  or `SANDHI_ERR_REMOTE` from a download); and an h2 frame buffer that cannot grow (it read
  `SANDHI_ERR_PROTOCOL`). `sandhi_h2_conn_send_frame_a` and `_recv_frame_a` return
  `_SANDHI_H2_ERR_OOM` (-10) for a buffer they cannot allocate, where they returned -1
  (`_SANDHI_H2_ERR_TRUNCATED`), or -5 for the receive side's header struct.
- **Over TLS, a buffered response's receive buffer keeps room for one TLS record past the
  response** (up to 16 KiB more, within `max_response_bytes`), so a server that writes more than
  it framed in the response's last record no longer answers the next pooled request.

### Fixed

**What the 1.14.1 wrap-up left undone** (roadmap 1.14.2):
- **The last 1.14.1 fix round, reviewed.** An independent reviewer checked R13-TLSREAD-1
  (`_sandhi_pool_conn_dead`) against every reader of idle conns, a TLS 1.3 KeyUpdate on an idle
  conn (live: one new handshake, no error, no retry spent, the conn closed once), the libssl
  promotion's donated conn, and R13-CROSS-1's early return against the `_retry` verbs and
  `total_ms`; and the release text written after the last review against the code and the
  counts (every assertion count, struct size and the two new verbs matched). One defect, fixed
  below (RV-1), and five text errors, corrected under *Changed*.
- **pool: bytes past a response in its last TLS record no longer answer the next request**
  (RV-1, P3). A Content-Length response over 16 KiB grew the receive buffer to exactly its
  length, so its last read asked only for the bytes still owed and the TLS layer kept the rest
  of that record. The conn went back to the pool with nothing readable on its socket, which the
  1.14.1 take checks, and the next request read the stray bytes as its answer (`SANDHI_OK` with
  another response's body, or `SANDHI_ERR_PROTOCOL`). Every buffered TLS read now has room for a
  whole record while the buffer can still grow (`_sandhi_recv_grow_to`, `_sandhi_recv_must_grow`),
  so those bytes land in the buffer and the conn is closed. Over plaintext they stayed in the
  socket and the take already caught them. A response that ends at `max_response_bytes` still
  cannot see them (stdlib ask 6, updated).
- **tests: a row for a body sent after a HEAD's head on a pooled TLS conn** (R13-TLSREAD-1's
  third case), and one for RV-1, in `client/1141/tls_pooled_conn_closed_while_idle`.
- **tests: the forking suites build for agnos.** `cyrius build --agnos` refused sandhi, h2, rpc,
  server, client, h2_live and stream: their fork helpers called `sys_waitpid` with three
  arguments (agnos takes the pid alone and answers the status) and `sys_unlink` with one (agnos
  also takes the length), and client and h2_live reached `_net_setopt_int`, which agnos does not
  have. Each suite now waits and unlinks through a target-guarded helper (`_t_waitpid`,
  `_t_rm`), and all nine suites cross-build for agnos. CI does not build them for agnos.

**From the narrowed 1.14.1 remainders** (roadmap 1.14.5):
- **discovery: register and deregister are bounded** (with S7-11). Both now go through one
  exchange helper with the lookup's connect and total bound. A body object or body that could not
  be allocated is `SANDHI_ERR_INTERNAL`; the first registered `{}`, the second crashed
  (`strlen(0)`).
- **url: a bare host is checked as an RFC 3986 reg-name** (unreserved bytes, sub-delims, `%HH`).
  It refused only `@`, a backslash, `[`, `]` and control bytes.
- **server: `sandhi_server_find_header(_a)` returns the field value** (the rest of SERVER-3),
  through `_hsv_header_span`, which the request reads have used since 1.14.1.
  `fuzz/server_request.fcyr`'s reference copies the same value; the readers compared against
  it answer as before, since each skips that whitespace itself.
- **client, h2, download: a redirect whose `Location` does not fit ends the request
  `SANDHI_ERR_INTERNAL`** (the outcome S4-03 accepted). `_sandhi_resolve_location_oom` tells an
  allocation failure from a reference with no URL to follow, without allocating; the buffered,
  `_auto` and download followers use it.
- **h2: running out of memory reading or sending a frame is `_SANDHI_H2_ERR_OOM`**, which an
  exchange reports as `SANDHI_ERR_INTERNAL`: the exchange reader's scratch growing
  (`_h2_recv_frame_sc`), and `sandhi_h2_conn_send_frame_a` / `_recv_frame_a`.

**Found while doing them:**
- **client, h2, stream, download: a valid URL that does not fit in the request's allocator is
  `SANDHI_ERR_INTERNAL`, not `SANDHI_ERR_PARSE`.** `_sandhi_url_parse_err` scans the URL without
  allocating to tell which. The request-OOM row in `tests/client.tcyr` accepted PARSE; it no
  longer does.
- **tests: the discovery suite's daimon stub reads the request's body before it answers.** It
  read up to the blank line only, so the register body stayed unread, and Windows resets a
  socket closed over unread bytes. With register's new bound the body went out a little later,
  and under wine `discovery/register/remote` read CONNECT in about one run of two (1.14.1:
  none in eight; now none in ten).

### Changed

- **docs, corrected from 1.14.1** (the re-review): the [1.14.1] entry said R13-CROSS-1's early
  return matched "1.14.0", where the promotion reported no error at all; the pool's lifecycle
  comment said only a plaintext idle conn was checked; the h2 promotion's comment promised the
  donated conn "no wasted handshake", which a write on it between the put and the take now
  costs; the README's fuzz line named `fuzz/*.fcyr` only (the fourteenth harness is
  `tests/sandhi.fcyr`); and the README said the assertion total was green on macOS and Windows,
  where Windows runs fewer and no macOS count is recorded.
- **docs/guides/timeouts.md:** the `_retry` verbs retry `SANDHI_ERR_DISCOVERY`, so a DNS black
  hole costs its ~10 s on each attempt (about 30 s at the default three); `total_ms` bounds an
  attempt, not the sequence.
- **docs/guides/server.md:** `sandhi_server_find_header`'s trim.

### Not fixed here

- **The rest of the narrowed 1.14.1 findings** stay on roadmap 1.14.5, unchanged.

### Verification

- **5,305 assertions** on Linux, all passing: sandhi 1,122, h2 1,794, alloc 629, rpc 329,
  server 270, client 601, h2_live 227, stream 265, discovery 67, raw include 1. Each new row was
  checked against its mutation (named in the row's comment). Under wine (Windows PE builds)
  5,209 (1,106 / 1,792 / 622 / 315 / 264 / 574 / 227 / 256 / 53: rows that need fork, signals
  or AF_UNIX skip there), and as aarch64 under qemu 5,304, all passing.
- `cyrius fuzz` 14/14, plain and `--poison=ab`; `programs-compile-check` (36 programs),
  `surface-link-check` (1,253 fns), lint, fmt and vet clean; the smoke builds (DCE, libssl,
  aarch64, agnos) and the eight live gates pass; every suite builds with `--agnos`.
- All five dist bundles regenerated with `cyrius distlib --all` (a second run changes nothing).
  `.deps` leaf sets unchanged; `-tls` takes the version stamp only.

## [1.14.1] — 2026-12-07

**A P(-1) audit and repair sweep of the whole library, plus the four items 1.13.6 found.**
Seven auditors read the tree by area and three verifiers checked their findings: 149
findings (27 P1, 53 P2, 68 P3), about 130 once duplicates merge, all but one confirmed and
none refuted. Every P1 and P2 is fixed, or fixed as far as sandhi can take it with what is
left named below. The merged repairs were then reviewed again, round after round, each
finding reproduced and challenged by two independent verifiers: the first review found 21 more (four of them regressions the repairs had
introduced, none shipped), the second 8 more and a dozen side-notes worth fixing,
the third 10 (two P1s, both in earlier repairs), the fourth 8, the fifth 2 and four found
beside them, the sixth 2 and the seventh 3; from the fourth on, none was in the previous
round's repairs. All of them are fixed here; the fixes for the seventh review's findings
were not reviewed again. No pin change (6.7.18). Two new public verbs.
JSON-RPC batch, which the roadmap listed at 1.14.1, moves to 1.14.2.

The finding ids below (`S<area>-<n>`, and `V-*` for the verifiers' own) are the audit's;
the roadmap's 1.14.5 entry and the upstream issue refer to them.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`; bumping a consumer's cyrius pin is not enough
until that release exists.

**Visible to a consumer:**
- **A stream's event is lent.** The event a `sandhi_http_stream*` or
  `sandhi_rpc_mcp_stream` callback gets, and its name, data and id strings, are valid until
  the callback returns. Copy what you keep. In return a stream keeps nothing once it
  returns: no per-read or per-event memory lands in `a` or on the global heap.
- **A stream that gets a non-2xx response ends with `SANDHI_ERR_REMOTE`** and the status;
  its body is not parsed for events.
- **`total_ms` bounds the whole of every request:** the `_auto` h2 promotion (DNS, TLS
  handshake, preface and SETTINGS), the wait for a shared h2 connection and every h2 frame;
  the DNS lookup, connect and TLS handshake of streams and downloads; and each TLS read and
  write as a whole, so a peer that dribbles a record a byte at a time is cut off at the
  deadline. Without `total_ms`, `read_ms` and `write_ms` bound each `recv()` / `send()`,
  over TLS too; with `total_ms` set over TLS, the deadline alone bounds each TLS read and
  write, so a silent HTTPS server is noticed at `total_ms`, not `read_ms` (a stream that
  needs `read_ms` as its silence bound sets idle turns; see `docs/guides/timeouts.md`).
- **A request is never sent twice because its response did not fit.** Through 1.14.0 a
  POST the server had already answered was re-sent on a fresh connection when a fixed
  per-request arena ran out. Only a pooled connection that fails before any response byte
  is retried, and only for an idempotent method or when nothing was written.
- **One process can run several servers** (an HTTP redirect port beside `run_tls`, say):
  each keeps its own `max_request`, `request_ms`, request buffer and reject arena. Before, a
  second server could make another read a request past its buffer, or hand one
  connection's request (cookies and all) to another server's handler.
- **The server refuses malformed requests with 400** (see *Fixed*), answers
  `Expect: 100-continue`, and `sandhi_server_recv_request(_c)` returns a Content-Length
  request at exactly its length. Its buffer must hold `max + 1` bytes.
- **RPC:** the endpoint registry is thread-safe and matches equivalent spellings of an
  endpoint; a registered policy that cannot be applied fails the call
  (`SANDHI_ERR_INTERNAL`) instead of sending it unpinned. New
  `sandhi_rpc_set_default_options(base_url, opts)` gives RPC calls per-endpoint timeouts,
  a response cap or a pool; RPC calls are still unbounded unless options are registered.
- **JSON paths name direct members only,** so an MCP or WebDriver success whose result
  merely contains an `error` object is no longer reported as `SANDHI_ERR_REMOTE`; the
  `sandhi_json_add_*` builders return -1 when a member could not be added.
- **MCP requests send `Accept: application/json, text/event-stream`,** as Streamable-HTTP
  servers require (SDK servers answered 406). A unary call answered with an event stream
  returns the response event's JSON, and `sandhi_rpc_mcp_stream` answered with one
  `application/json` body hands it to the callback as one event.
- **HTTP/2:** a graceful `GOAWAY` (NO_ERROR, covering the stream) lets the exchange in
  flight finish, then retires the connection; the response caps follow the request's
  `max_response_bytes` (a header block up to 64 KiB); header blocks are decoded as each
  one ends, so a stream reset after its headers no longer puts the shared connection's
  HPACK table out of step.
- **HTTP/2 request header values go out trimmed** of leading and trailing spaces and tabs
  (RFC 9113 §8.2.1); nghttp2-based servers dropped an untrimmed `Cookie` or `Authorization`
  silently. A `TE: trailers` you set goes out as exactly `trailers`.
- **A response with malformed chunk framing is `SANDHI_ERR_PROTOCOL`** on every path, so the
  `_retry` verbs no longer send its request again.
- **A TLS handshake that fails on its connection is `SANDHI_ERR_CONNECT`** (a reset, a close, a
  signal), **or `SANDHI_ERR_TIMEOUT`** when `read_ms` / `write_ms` ran out, and the `_retry` verbs
  retry both; `SANDHI_ERR_TLS` now means the TLS layer refused the server (native backend).
  So does a read the TLS layer refuses after the handshake (a TLS 1.3 server's
  client-certificate refusal), which read CONNECT and was retried.
- **A pooled HTTPS connection the server closed while idle is not reused**, so a `POST` sent
  after the server's idle timeout no longer fails `SANDHI_ERR_CONNECT`.
- **`sandhi_http_pool_close` closes the pool's HTTP/2 connections too.** Before, their
  sockets and connection arenas (about 192 KB each) stayed open.
- **Tracing (`sandhi_trace_enable`) is safe with concurrent requests.** One thread's
  requests are traced at a time; enabling it in a multi-threaded process could crash it.
- **A negative `read_ms`, `write_ms` or `connect_ms` means "no timeout"** again. In 1.14.0
  it failed every new connection with `SANDHI_ERR_TIMEOUT`.
- **Requests list `TE` in `Connection`** (`Connection: close, TE`, or `Connection: TE` on a
  pooled request), as RFC 9110 requires of a sender of `TE`. A stub that matches the old
  request bytes exactly needs the new line.
- **The server answers 1xx / 204 / 304 without `Content-Length` or a body**, puts the
  registered reason phrase on a chunked response's status line, serves a request of exactly
  `max_request` bytes, answers 400 to a request whose final transfer coding is not `chunked`
  or whose `Host` value is not `host[:port]`, routes an absolute-form target by its path,
  writes nothing for an empty `sandhi_server_send_chunk` (only `send_chunked_end` ends a
  body), and over HTTPS bounds a silent peer at `idle_ms` while a slow but live one is bounded
  by `request_ms` (see *Fixed*).
- **`sandhi_headers_parse(_a)` returns 0** when the allocator cannot hold the whole block, and
  an IPv4 host with a leading-zero part (`010.0.0.1`) is a name, not an address.
- **`sandhi_conn_recv_all_deadline` ends at its deadline on plaintext too**, whatever
  `SO_RCVTIMEO` the socket has; under a deadline a shorter `SO_RCVTIMEO` no longer ends a
  silent wait first.
- **RPC TLS policies fail closed down the tree:** a call carries the policy of the most
  specific registration above its URL that has one, registered or set on registered options.

### Added

- **rpc: `sandhi_rpc_set_default_options(base_url, opts)`** → `SANDHI_OK` /
  `SANDHI_ERR_INTERNAL`. Registers a copy of an HTTP options struct for an endpoint, used
  by the WebDriver, Appium and MCP verbs (the MCP stream included); `opts` 0 removes it.
  Options from the most specific registration apply whole; the TLS policy is the most
  specific one among registered policies and policies set on registered options (at one
  endpoint the registered one wins), so a deeper registration without a policy keeps the
  broader pin. `sandhi_rpc_clear_all_default_tls_policy` clears registered policies and
  leaves options, with any policy set on them.
- **server: `sandhi_server_ip4_str_a(a, ip)`**: the peer address as a Str in `a`, or 0. The
  bare `sandhi_server_ip4_str` keeps its contract and now costs 32 B a call, not 280.
- **Fuzz harnesses:** `server_chunked` (the server's chunked request decoder), `framing`
  (the client's framed read), `stream_chunk` (the streaming chunked decoder), `h2_frame`
  (the h2 frame reader) and `mdns` (the mDNS answer parser); `json` gains RPC-envelope
  paths and a seeded corpus, `sse` the incremental parser. 14 harnesses in all.
- **Test suites:** `server`, `client`, `h2_live`, `stream` and `discovery`, beside `sandhi`,
  `h2`, `alloc` and `rpc`; CI runs all nine on Linux, macOS and Windows, and the release
  workflow runs them too.

### Fixed

**The four items 1.13.6 found** (roadmap 1.14.x):
- **h2: a graceful GOAWAY failed the exchange in flight** as `SANDHI_ERR_REMOTE`, even
  when its last-stream-id covered the stream. The exchange now reads on to the stream's
  end, and the connection is retired after it.
- **h2: the response caps were fixed** at 16 KB of header block and 1 MiB of body. The
  body is bounded by the request's `max_response_bytes` (256 KiB when unset), the header
  block by 64 KiB, and both buffers start small and grow.
- **session cache: an evicted entry's memory was kept.** Entries and keys are freelist
  blocks, given back at eviction and at clear.
- **fuzz: `json.fcyr` rarely reached its parser's interesting paths.** It is a seeded
  corpus now.

**P1:**
- **server (S1-01, S1-02, S1-03 and duplicates S2-01 – S2-04):** a second server raised
  the process-wide request cap, so `run_async` and the TLS loops read past their buffers
  (a heap overflow); single-flight servers shared one request buffer and reject arena
  across threads; the drain after a refusal had no wall-clock bound (a peer dribbling a
  byte every 90 ms held a worker, or all of `run_opts` / `run_async`, for about 29 h). It
  now ends after 1 s in all, and HTTPS refusals are drained too.
- **client (S3-01, S4-01):** a response that could not be allocated re-sent the request.
- **client (S3-03, V-client-01, S4-03, V-client-02):** an `_a` arena too small for the
  request build, or exhausted while following a relative redirect, crashed the stream,
  download, buffered and h2 paths. Each answers `SANDHI_ERR_INTERNAL` instead.
- **timeouts (S3-02, S5-04, S6-01; S3-04 and S4-02):** `total_ms` did not bound the TLS
  handshake, the DNS lookup or the h2 preface on the h2-promotion, stream and download
  paths, nor a TLS record dribbled a byte at a time after the handshake.
- **h2 (S5-01):** a RST_STREAM after a HEADERS block left that block never HPACK-decoded,
  so a later response (often another thread's) got another response's headers with
  `SANDHI_OK`.
- **h2 (S5-03):** a send failure on the first HEADERS frame never retired the connection,
  so a pooled one reset while idle failed every later request on its route.
- **stream (S6-02):** `sandhi_http_stream_a` added `Accept` to the caller's header block
  from the request's allocator: a use-after-free after an arena reset, and a race on a
  shared block.
- **stream (S6-04, S6-05):** a stream kept every read's and event's allocations in `a`
  for its life (a fixed arena ran out after about 1,700 small events, and the callback got
  a NULL event), and the SSE parse cost O(L²) bytes an event (about 99 MiB for a 60 KB
  event).
- **TLS policy (S6-03):** on the deprecated libssl backend a trust-store policy only added
  its CA to the system roots, so it never restricted trust. It now fails closed with a TLS
  error there (native enforces it, as since 1.6.0).
- **trace (S7-01):** the trace wrapper drove sakshi's single-threaded span stack from
  concurrent request threads.
- **rpc (S7-02):** the endpoint registry was unsynchronized: concurrent set and clear
  wrote past its 16 slots and lost registrations that had returned `SANDHI_OK`.
- **rpc (S7-03):** the `_with_headers_a` verbs wrote arena entries into the caller's
  long-lived header block, which dangled after the documented arena reset.
- **rpc (S7-08):** under allocator exhaustion the RPC verbs returned a 0 result that every
  accessor dereferenced, and the JSON builder pushed a 0 entry `sandhi_json_build_a` then
  read.

**P2:**
- **server:** a head delivered in small pieces cost O(n²) to scan (S1-04); the `_a`
  response builders sent a head without the caller's headers when an append failed
  (S1-05); `idle_ms` did not bound a silent HTTPS peer (S2-05: the server now waits for the
  peer's bytes, up to `idle_ms`, before the handshake and before each read of a request); `run_async` took one `request_ms` per slow client
  (S2-06, narrowed: the budget starts at accept); `sandhi_server_request_arena()` crashed
  on a thread with no thread-local block (S2-07); a pooled server missed its stop flag
  while the pool was saturated (S2-08).
- **client framing:** chunked completeness and the header-terminator search rescanned the
  buffer on every read (S3-05, S3-06, S4-24: quadratic CPU); 1xx interim responses were
  taken as the final one (S3-07, S4-04; 101 is returned as itself and never pooled); a
  trailer section split across reads was cut short and its rest desynced the pooled
  connection (S3-08, S4-13); a TLS read timeout read as `-1`, so h2 called it PROTOCOL
  (S3-09); the Content-Length parser had no overflow bound, so 2^64+5 read as 5 (S1-08).
- **client headers and URLs:** `Transfer-Encoding` was matched case-sensitively, so
  `Chunked` put raw framing in the body and `CHUNKED` slipped past the CL+TE refusal
  (S4-05, S6-09); HEAD / 204 / 304 with `Transfer-Encoding: chunked` failed (S4-06); a
  request missing a part that did not fit was sent anyway (S4-07); bracketed IPv6 URLs
  never connected (S4-11); redirects parsed URLs on the global heap (S4-12); the URL parser
  did not stop the host at `@`, `#` or a bad port (S4-14).
- **DNS (S4-10):** an IPv6 nameserver listed first sent every lookup to 8.8.8.8.
- **h2:** END_STREAM without END_HEADERS ended the exchange before its CONTINUATIONs
  (S5-02); frames carrying nothing were allocated without bound (S5-05: one reused buffer,
  and 1,000 such frames fail the response); the deadline did not bound frame writes, reads
  within a frame, or the wait for the shared connection (S5-06, V-client-04); error kinds
  differed from HTTP/1.1 (S5-07); requests queued on a retired connection failed unsent
  (S5-08); there was no stale-connection retry and REFUSED_STREAM was neither retried nor
  retired (S5-09, V-client-03); a retired connection's memory was never given back
  (S5-11); the encoder sent a caller's Host, Content-Length and `:`-prefixed headers
  (S5-12); a body that did not match its content-length was `SANDHI_OK` (S5-13);
  stream-id exhaustion left the connection pooled and failing (S5-14). (S5-10 had already
  been fixed by the 1.13.6 caps item above.)
- **stream and download:** complete events queued behind a full decode buffer were dropped
  (S6-06); a download wrote bytes past Content-Length to the sink (S6-07); a stream reserved
  2–3 × `max_response_bytes` a call, 33.5 MB at a 16 MiB cap (S6-10, V-client-05); an
  allocation failure after the connection opened dereferenced NULL and leaked the
  connection (S6-11).
- **discovery:** the mDNS matcher took another host's Known-Answer query as the answer
  (S7-04); it could not resolve against conformant responders (S7-05: bound beside avahi,
  QDCOUNT 0 accepted, QM sent from 5353); it parsed every datagram on the global heap, about
  63 KB for one crafted 507-byte datagram (S7-10); the `_a` RPC verbs and the daimon
  resolver kept their scratch on the global heap (S7-09); RPC verbs and the daimon resolver
  had no timeout (S7-11: the daimon lookup is bounded at 5 s and a timeout is a miss).
- **rpc:** JSON paths matched a key at any depth (S7-06); a registered policy was dropped
  when its options could not be allocated (S7-07); `sandhi_ap_new_session` nested
  `extra_caps_json` under a made-up key (S7-12); the MCP Accept header was one Streamable
  HTTP must reject (S7-17); a method was spliced into the request line unchecked (S7-18,
  S4-16: a non-token method is `SANDHI_ERR_PARSE` on every verb that takes one); endpoint
  matching was a raw byte prefix, so a differently spelled URL went out unpinned (S7-19).

**P3:**
- **server:** an invalid Content-Length was read as no body (S1-06); `ip4_str` kept 280 B
  a call (S1-07); `route_param_int` wrapped (S1-09); `get_method` / `get_path` read past
  the request line (S1-10); `url_decode` turned `%zz` into a NUL (S1-11); request syntax RFC
  9110/9112 says to refuse was accepted (S1-12: a malformed request line, bare LF, obs-fold,
  whitespace before a colon, CR or NUL in a value, HTTP/1.1 without Host, TE on HTTP/1.0,
  and a Content-Length with a sign, empty or listed); a Content-Length read returned bytes
  past the body (S1-13); `recv_request` wrote its NUL at `buf[max]` (S1-14); a seam path
  accessor crashed on OOM (S1-16); the plaintext write loop failed on EINTR (S1-17);
  `SANDHI_ROUTE_MAX_PARAMS` was mutable over fixed buffers (S1-18: captures are 16, and
  `router_add` refuses more); `send_204` sent Content-Length (S1-19); Expect: 100-continue
  was never answered (S1-20); `run_async` leaked its epoll fd and batch arena per stop
  (S2-09); pooled workers' stacks were stranded per stop (S2-10: workers are detached);
  `run_async` sized its batch tasks at 32 bytes, not the stdlib's 64 (S2-11); `run_opts`
  and `run_async` ignored `backlog` (S2-12); `idle_ms` 0 inherited a 100 ms timeout under a
  stop flag (S2-13); every accept paid a `getpeername` (S2-14); an accepted fd 0 was lost
  (S2-15); two option setters lacked the `opts == 0` guard (S2-16); the TLS loops refused
  without draining (V-server-01).
- **client and pool:** a negative `read_ms` / `write_ms` failed every request (S3-10); a
  pooled 0-RTT conn skipped the request line of later requests (S3-11, S4-09); a plaintext
  conn OOM read as `SANDHI_ERR_TLS` (S3-12); the session cache kept a key vector per
  eviction, leaked references and never shrank (S3-13, V-rest-01); `sandhi_http_pool_close`
  left the h2 connections open (S3-14); keep-alive read five bytes of one Connection header
  and pooled HTTP/1.0 responses (S3-15, S4-18); the pool never reaped idle conns below the
  top of a route (S3-16, narrowed); stale contracts in `alpn.cyr` and the pool docs (S3-18);
  a header name with whitespace passed the filter on Host, Content-Length,
  Transfer-Encoding and Connection (S4-08); the response Content-Length wrapped and read
  empty as 0 (S4-17, V-server-02); trailer fields were merged, and a trailer Location
  followed (S4-19); a server that closed without answering was PROTOCOL, never retried
  (S4-20); an error response could carry a 0 header block (S4-21); `//host` and other
  relative references were mis-resolved, and fragments sent (S4-22).
- **DNS:** one forged or empty reply failed a lookup and a lost query was never re-sent (S4-15); the
  reply's question was never compared with the query (S4-23); the resolver differed from
  the stdlib's (S4-26: no `/etc/hosts`, `localhost` went to DNS, 8.8.8.8 by default, heap
  scratch a record).
- **h2:** interim and trailer blocks were merged unfiltered, and a trailer `:status` could
  replace the status (S5-15); no HPACK size update after the peer lowered
  `SETTINGS_HEADER_TABLE_SIZE`, so nghttp2 servers rejected every later request (S5-16);
  `:authority` for an IPv6 literal was unbracketed (S5-17, V-rest-02); each DATA frame
  copied its slice and each Huffman decode reserved 8× its input (S5-18); a size update was
  accepted anywhere in a block and a failed table insert desynced the table (S5-19); the
  put_h2 failure branch re-ran a wasted promotion (S5-20); a value holding CR or LF was
  dropped silently (V-rest-03); a retired connection's tables leaked and take/put blocked
  on another thread's exchange (S3-17).
- **stream, SSE and download:** a download re-armed `total_ms` for the body and each hop
  (S6-08); malformed chunk framing was "need more bytes", so a broken body ended
  `SANDHI_OK` (S6-12); a cap below one read failed tiny events and LF-only heads were
  refused (S6-13); the SSE parser kept a BOM, dispatched data-less blocks and applied
  invalid `retry` values (S6-14); the chunk decoder moved the whole buffer per chunk
  (S6-15); a sink returning bytes written failed the download (S6-16); `max_hops` 0 meant
  10 and streams lacked the buffered client's 1xx skip, IPv6 and Content-Length (S6-19).
- **TLS policy:** the SPKI buffer was 1 KiB, too small for RSA-8192 keys, and a pin with a
  trailing newline never matched (S6-17, narrowed); `sandhi_tls_native_available()`
  flipped the process-wide backend to probe it (S6-18).
- **rpc and discovery:** MCP request ids were a non-atomic counter (S7-13); a 0 session or
  element id crashed every WebDriver verb (S7-14); fuzz gaps (S7-15); the prof phase order,
  shared prof and trace globals, and the main.cyr, discovery and daimon docs did not match
  the code (S7-16).

**Found by the review of these repairs** (21; ids `CLIENT-*`, `SERVER-*`, `H2-*`, `STREAM-*`,
`RPC-*`). The first four are regressions the first build of the timeout repair introduced; none
shipped.

- **TLS timeouts (CLIENT-1, CLIENT-2, STREAM-1, STREAM-2):** the timeout repair first armed
  `write_ms` and `read_ms` as the deadline of a whole TLS write and a whole TLS record read, so an
  HTTPS upload that took longer than `write_ms` to drain, or a response whose 16 KiB records
  arrived slower than `read_ms`, failed as `SANDHI_ERR_TIMEOUT` though the peer never stalled
  (buffered requests, streams and downloads alike). Only the request's deadline is armed there.
- **DNS (CLIENT-3):** with only IPv6 nameservers in `/etc/resolv.conf` (an IPv6-only network's
  RDNSS, a container's IPv6 DNS) the repair of S4-10 asked 127.0.0.1 (1.14.0 asked 8.8.8.8).
  Lookups now ask the first IPv6 nameserver over IPv6, for A and AAAA records. An IPv4
  nameserver, wherever it is listed, is still asked first; a scoped link-local one
  (`fe80::1%eth0`) is not used; one nameserver is asked, as before. Windows is unchanged (the
  system resolver).
- **server (SERVER-1):** `run_opts`, `run_tls` and `run_async` took their request buffer and
  arenas from the global heap before binding and never gave them back: every start kept
  `max_request` + 4 KiB (64 KiB at the default cap), a failed bind included, and 20 `run_async`
  start/stop cycles kept 168 MB. A loop takes them once it is listening and gives them back on
  every return, pooled workers included, and a restart with the same options reuses them; 20
  cycles now keep 320 B, the stdlib's 16 B per bind (stdlib ask 7).
- **server (SERVER-2):** `sandhi_server_send_response(_c)` sent `Content-Length` and the body on
  a 1xx, 204 or 304 (a 304 said `Content-Length: 0`), and `sandhi_server_send_chunked_start`
  labelled every status `OK` and sent `Transfer-Encoding` on those codes too. Neither is sent on
  a 1xx, 204 or 304 now, and the chunked start carries the code's registered reason phrase
  (`404 Not Found`; an unregistered code gets an empty one).
- **server (SERVER-3):** header values were trimmed of SP but not HTAB, so
  `Expect:<HTAB>100-continue` got no 100 Continue and `Transfer-Encoding:<HTAB>chunked` was
  answered 501. The server's own reads take the RFC 9110 §5.5 field value;
  `sandhi_server_find_header` keeps its documented value (roadmap 1.14.5).
- **h2 (H2-1):** an upload waiting for flow-control window stalled when the server sent a
  graceful `GOAWAY` (nginx rotating a connection after `keepalive_requests`, a Go or Envoy
  drain), a 1xx (100 Continue, 103 Early Hints), or started its response before the upload
  ended. The first build of the GOAWAY fix hung until `read_ms` / `total_ms` (1.14.0 failed at
  once as `SANDHI_ERR_REMOTE`), and a 1xx mid-upload hung in every release. The whole body is
  sent and the response read, for `sandhi_h2_request` and the `_auto` verbs; the lower-level
  `sandhi_h2_request_send_a` goes on past the GOAWAY only (roadmap).
- **h2 (H2-2):** `WINDOW_UPDATE` frames, repeated graceful `GOAWAY`s and DATA frames carrying
  only padding did not count toward the 1,000-frame cap on frames that carry nothing, so a
  server could keep a response open indefinitely. They count now, past the cap the request is
  `SANDHI_ERR_PROTOCOL`, and `WINDOW_UPDATE`s that return window for the body you sent do not
  count, so large uploads are unaffected.
- **h2 (H2-3):** an `_auto` request with `total_ms` waiting for a shared connection could, in a
  narrow race, wait out another request's whole exchange past its own deadline. The connection's
  in-exchange flag is an admission ticket taken by compare-and-swap before its mutex; a request
  without a deadline blocks as before (1 ms more when a deadline request got there first).
- **h2 / pool (H2-4):** a promotion during a going-away connection's last exchange orphaned the
  route's own connection, so S5-11's leak remained under concurrency. A replaced connection is
  kept beside the route and reused by its next promotion, and `sandhi_http_pool_close` /
  `_close_h2_conns` close those too and now free each h2 connection's HPACK table entries.
- **h2 (H2-5):** h2 requests dropped a caller's `content-length` and sent none. A request with a
  body, and every POST, PUT or PATCH, now sends the length of the body actually sent, as the
  HTTP/1.1 path does.
- **stream / download (STREAM-3):** when a chunked body turned malformed, the events (stream) or
  bytes (download) decoded before the bad framing arrived or not depending on how the bytes
  split across reads. They are delivered before the call ends `SANDHI_ERR_PROTOCOL`; a callback
  or sink that stops at them ends `SANDHI_OK`, stopped.
- **stream / download (STREAM-4):** a head repeating `Content-Length`, `Transfer-Encoding` or
  `Host`, or carrying `Transfer-Encoding` with `Content-Length`, was framed by its first field (a
  download could write 5 bytes of a response that also declared 100, and report OK). It ends
  `SANDHI_ERR_PROTOCOL` with nothing delivered, as the buffered client does.
- **rpc / mcp (RPC-2; S7-17's remainder):** a Streamable-HTTP server in its JSON-response mode
  answers `sandhi_rpc_mcp_stream` with one `application/json` body, which went to the SSE parser
  and was dropped: `SANDHI_OK`, no events, the result lost. The callback now gets the body as one
  event (named `message`, its data the whole body, no id, retry unset) once the body has ended,
  bounded by `max_response_bytes` (the endpoint's registered options, else 256 KiB; a longer body
  is `SANDHI_ERR_PROTOCOL`); an empty body (a 202) is no event. The general `sandhi_http_stream*`
  verbs are unchanged.
- **rpc (RPC-1):** registry matching compared unlike units, so a scheme-only catch-all such as
  `"https://"` outranked every endpoint registered as a URL and replaced a pinned endpoint's
  policy and options. A URL registration always outranks a catch-all now, and among URL
  registrations the longer path wins.
- **rpc (RPC-4):** a policy registered for a broader endpoint overrode the one carried in a more
  specific endpoint's registered options. The most specific registration wins; a policy for the
  same or a deeper endpoint still beats the options' policy, and options without one take the
  broader endpoint's.
- **mcp (RPC-3):** a unary call answered with an event stream whose error event has `"id": null`
  (JSON-RPC 2.0 §5) was `SANDHI_ERR_PROTOCOL` with the server's message lost; it is
  `SANDHI_ERR_REMOTE` with the message, as the same answer in a JSON body is. A stream with no
  response to the request is PROTOCOL and keeps the raw body and status
  (`sandhi_rpc_body`, `_body_len`, `_http_status`); running out of memory while reading the
  stream is `SANDHI_ERR_INTERNAL`.
- **discovery (RPC-5):** each daimon lookup took about 18 KB of the resolver's allocator for
  good, so a resolver built in a fixed arena stopped answering after a handful of lookups. The
  HTTP exchange and parse run in per-lookup scratch given back before the lookup returns; the
  resolver's allocator keeps only the returned service (about 48 B; S7-20).
- **json (RPC-6):** the new overflow bound read `-9223372036854775808` (i64::MIN, which
  `sandhi_json_add_int` writes) as 0. It reads as itself; values outside the i64 range still
  read 0.
- **tests:** the rpc, discovery and stream suites' stub servers waited in `accept()` for a stop
  flag that macOS and Windows never deliver there (they ignore `SO_RCVTIMEO` on accept), so the
  rpc and discovery suites hung on Windows. They wait for readiness first. The discovery
  shared-bind row skips its `SO_REUSEADDR` half on Windows, where the stdlib's `sock_reuse` is
  `SO_EXCLUSIVEADDRUSE`.

**Found by the second review** (ids `R3-*`, and the reviewers' side-notes). Fixes to
behaviour 1.14.0 shipped come first; the rest repaired regressions earlier 1.14.1 work
introduced, which never shipped.

- **http: a response head ends at its first empty line** (R3-CLIENT-1), whether that line
  is a bare LF or CRLF, in the buffered client (pooled or not), the stream and the download.
  Through 1.14.0 the buffered client took the first CRLFCRLF anywhere before any LFLF, and
  its keep-alive framing read and parser could disagree, so a server using bare-LF line ends
  (or CRLF lines closed by a bare-LF blank line) whose body held CRLFCRLF got `SANDHI_OK`
  with the start of the body cut off, or a wait for bytes never sent (PROTOCOL at close,
  TIMEOUT on a pooled conn); bare-LF lines closed by a CRLF blank line ended no head at all.
- **resolve / tls: a rooted host name resolves** (R3-CLIENT-2). `svc.ns.svc.cluster.local.`
  (the trailing dot is the DNS root) is asked as the name without the dot; through 1.14.0 no
  query was sent and the request failed `SANDHI_ERR_DISCOVERY` at once. The TLS server name
  (SNI), the certificate check and the session-cache key drop the dot too (RFC 6066 §3; before,
  `localhost.` went out as the server name); the Host header and the pool route key keep the
  URL's spelling. The mDNS resolver asks `x.local.` as `x.local` (it built `x.local..local`).
- **pool: `sandhi_http_pool_close` allocates nothing** (R3-CLIENT-3). Through 1.14.0 every call
  kept about 300 B of global heap (600 B once an h2 conn had been pooled), even for an empty
  pool, and a pool reused after a close re-made each route's key and list, and on HTTP/2 each
  route's connection, tables and lock, at its next use. Routes now keep their storage across a
  close, and the h2 connection an `_auto` promotion built stays retired in its route for the
  next promotion to reuse; a connection stored with `sandhi_http_pool_put_h2` is let go of (the
  pool keeps no reference to caller memory). A conn put back while a close runs may stay pooled.
- **http: requests list `TE` in `Connection`**, as RFC 9110 §10.1.4 requires of a sender of
  `TE`: `Connection: TE` on a kept-alive request, `Connection: close, TE` otherwise. Since
  0.9.7 requests carried `TE: trailers` (or the caller's `TE`) with a `Connection` that did not
  name it (none at all on a pooled request).
- **conn: a plaintext read or write a signal interrupts (EINTR) is made again**, within what is
  left of `read_ms` / `write_ms` and `total_ms`: the buffered client, streams, downloads, h2 and
  `sandhi_conn_recv_all(_deadline)` / `sandhi_conn_send_all`. Through 1.14.0 it failed as
  `SANDHI_ERR_CONNECT` (or -1). On Linux any signal handler interrupts a socket call that has
  `SO_RCVTIMEO` / `SO_SNDTIMEO`, which sandhi sets for every timeout.
- **headers: an obs-fold line is unfolded** into the field before it (RFC 9112 §5.2), in
  response heads, chunked trailers and `sandhi_headers_parse(_a)`; a response head that opens
  with a fold line is `SANDHI_ERR_PROTOCOL`. Through 1.14.0 a fold line was kept as a field of
  its own whose name began with a space, which the duplicate and Content-Length /
  Transfer-Encoding checks never saw (`Content-Length: 5` folded onto ` 6` was framed at 5).
- **h2: a response field value with a space or tab at either end is malformed** (RFC 9113
  §8.2.1): the request fails `SANDHI_ERR_PROTOCOL` and the conn is retired. Through 1.14.0 such
  a response was `SANDHI_OK` with the whitespace kept.
- **h2: a request whose header name could not be lowercased in the allocator went out without
  that header.** It now fails whole as `SANDHI_ERR_INTERNAL` with nothing sent, as HTTP/1.1
  does, and every other allocation failure while building an h2 request is `INTERNAL` too (it
  was PROTOCOL).
- **h2: the manual verbs run on the connection's own timeouts.** `sandhi_h2_request_a` /
  `sandhi_h2_request_send_a` on a connection an `_auto` request had used ran with the socket
  timeouts that request left (under `total_ms`, whatever its deadline had left), so they could
  time out early. They first set the socket back to the `read_ms` / `write_ms` of the request
  that promoted the connection, or to none for a connection you built.
- **server: a request of exactly `max_request` bytes is served.** Since the cap arrived in
  1.9.4 every serve loop answered it 413 (each read stopped one byte short, for the NUL); each
  request buffer is one byte longer now.
- **server: a request whose final transfer coding is not `chunked`, applied once** (`chunked,
  gzip`, `gzip`, `chunked, chunked`, an empty list) **is answered 400 and closed**, as RFC 9112
  §6.3 requires: its body cannot be framed. Since 1.9.4 it was 501. A coding the server cannot
  decode beneath a final `chunked` (`gzip, chunked`) is still 501.
- **server: over HTTPS `idle_ms` bounds a silent peer without capping a slow one**
  (R3-SERVER-1). The first build of S2-05's fix armed `now + idle_ms` as the deadline of every
  whole TLS record and of the whole handshake, so a slow upload that never paused was closed
  with no answer (1.14.0 and plaintext answered it). The server now waits for the socket, up to
  `idle_ms`, before the handshake and before each read of a request, and arms only `request_ms`
  for the TLS call: a peer silent for `idle_ms` is dropped, a slow live one is bounded by
  `request_ms` alone. The refusal drain likewise ends after 100 ms of quiet and reads each
  record within its 1 s.
- **pool / h2: a close could drop a connection stored meanwhile** (S3-14, its first fix): it
  cleared the h2 map a second time after waiting out an in-flight exchange, dropping, still
  open, a conn another thread stored meanwhile. It no longer clears the map.
- **h2: a conn that failed mid-upload after the answer began read `SANDHI_ERR_CONNECT`**
  (R3-H2-1, from H2-1's body fix), so a `_retry` verb sent the PUT again; it is
  `SANDHI_ERR_PROTOCOL` again, as 1.14.0 and the same failure after the body report.
- **stream: an SSE event whose data is exactly `max_response_bytes` long is delivered**
  (R3-STREAM-1); the data buffer counted each line's LF against the cap.
- **rpc: a policy set on registered options covers the endpoint's sub-tree.** A call carries
  the policy of the most specific registration above its URL that has one, registered or set
  on that endpoint's options (the registered one wins at one endpoint); a deeper options
  registration with no policy keeps the broader pin rather than dropping it to a catch-all or
  to none. A sub-path takes another policy only from a more specific one
  (`sandhi_tls_policy_new_default()` for the system trust store).
- **docs:** the redirects guide said stripped `Authorization` / `Cookie` /
  `Proxy-Authorization` come back when a chain returns to the original authority; they never
  have, and the guide says so.
- **CI and tests:** the security scan allows the read-only `/etc/hosts` lookup by name (it
  failed every push); the mDNS shared-bind row runs on Linux only (XNU refuses that bind); the
  request-OOM sweep samples fewer sizes on Windows, where a refused loopback connect takes
  about 2 s; every suite's fixed listener ports moved below 32768, outside Linux's ephemeral
  range, where a TIME_WAIT from the suite's own connections could make a row skip;
  `programs/_server_body_cap_probe.cyr` expects the decoded chunked body (its body check never
  fired: `strstr` returns an index) and `_dup_prevention_probe.cyr` the new `Connection` line.

**Found by the third review** (ids `R5-*`). Fixes to behaviour 1.14.0 shipped come first;
the rest repaired regressions earlier 1.14.1 work introduced, which never shipped.

- **http, stream, download, MCP: a response head the allocator could not hold whole was used
  as if whole** (R5-STREAM-1). When a fixed `_a` arena ran out partway through a head, the
  parser returned the fields before the one that did not fit (a field whose entry could not
  be stored was skipped and parsing went on), and the body was framed without the
  Transfer-Encoding, Content-Length or Content-Type after it, with `SANDHI_OK`: a download
  wrote the raw chunk framing to its sink, an SSE stream read chunk-size lines as event data,
  an MCP stream dropped its JSON answer, `sandhi_http_get_a` returned the chunk framing as its
  body. Such a head is now `SANDHI_ERR_INTERNAL` on every path (buffered, pooled, stream, MCP
  stream, download, each redirect hop). The buffered client was affected through 1.14.0; the
  stream and download since this release moved their buffers off `a`. `sandhi_headers_parse` /
  `_a` return 0 when the allocator cannot hold the whole block (they returned the fields
  parsed so far).
- **http: a Content-Length near 2^63 no longer overflows the length checks.**
  `sandhi_http_response_parse` returns the bytes present (it returned INTERNAL), and the
  buffered verbs refuse such a response at once as over `max_response_bytes`, with the
  declared length in the message (they read on until the peer closed, or until a timeout).
- **net: an IPv4 literal with a leading zero is a name.** `sandhi_net_parse_ipv4` composes the
  stdlib's strict `net_parse_ipv4`, so `010.0.0.1` is no longer dialled as 10.0.0.1 while the
  stdlib's TLS host check took it for a DNS name (and `inet_aton`-style parsers read `010` as
  octal 8: a parser differential for any consumer allowlist).
- **server: `sandhi_server_send_chunk` with a length of 0 sends nothing** (R5-SERVER-1), as does a
  negative length; only `sandhi_server_send_chunked_end` ends a chunked body. Through 1.14.0 an
  empty piece wrote `0\r\n\r\n`, the last-chunk, so a client ended the body there while every
  later call still returned 0. A handler that ended its stream with `send_chunk(cfd, p, 0)`
  must call `send_chunked_end`.
- **server: a `Host` value that is not `host[:port]` is answered 400** (R5-SERVER-2), on every
  loop, plaintext and TLS (RFC 9110 §7.2, RFC 9112 §3.2): a space, `/` or `@` in it, a control
  or non-ASCII byte, a port that is not digits, a malformed `[...]` literal. An empty Host,
  names and IPv4 addresses (with `%HH` and a trailing dot), bracketed IPv6 (a `%25` zone
  included) and IPvFuture literals, each with an optional `:port`, are served. A client sends
  an internationalized name in its `xn--` form.
- **server: the routers route an absolute-form target by its path** (R5-SERVER-3): `GET
  http://host/x HTTP/1.1`, which RFC 9112 §3.2.2 says a server MUST accept, routes as `/x`
  (`http://host` as `/`, `http://host?q=1` as `/?q=1`; the scheme in any case). It was 404. An
  authority with userinfo, or one that is not a host with an optional port, is 400.
  `sandhi_server_get_path` still returns the target as written.
- **rpc: equivalent spellings of an endpoint match** (R5-RPC-1, S7-19's remainder): a host
  with a trailing dot (`https://grid.example.com./…`, which 1.14.1 resolves and checks against
  the certificate without the dot, so it would otherwise have connected unpinned), a
  scheme-only catch-all (`"https://"`, `"http://"`) in any case (an `HTTPS://` call escaped the
  catch-all's policy and options), and an IPv6 literal written another way (`[0::1]` is
  `[::1]`); registering either spelling replaces the other. The `sandhi_rpc_set_default_options`
  docs say that a policy or pool set on the options is kept by pointer and must stay valid
  while the options are registered.
- **h2: the manual verbs over TLS report the connection's own timeout as
  `SANDHI_ERR_TIMEOUT`** (S3-09 / S5-07's remainder) on a connection an `_auto` request
  promoted, as the `_auto` path and plaintext do (1.14.0: PROTOCOL; the first restore of the
  own timeouts in this release: CONNECT).
- **conn: the low-level helpers' timeout contract is documented** (R5-CLIENT-2; see R7-CLIENT-1
  below): without a deadline `sandhi_conn_send_all` / `_recv_all` bound each send / recv by the
  socket's `SO_SNDTIMEO` / `SO_RCVTIMEO`, and on plaintext restart one a signal interrupts with
  the whole timeout (as TEMP_FAILURE_RETRY does); a deadline passed to `_recv_all_deadline` is
  never stretched.
- **http: obs-fold unfolding is linear again** (R5-CLIENT-1). The unfolding added in this
  release copied a field's whole value for every fold line (about 512 MB of heap for one
  64 KB head through `sandhi_http_get`, 4 GB for a 256 KB download or stream head); a field's
  fold lines are joined in one allocation now (that GET keeps 180 KB).
- **pool / h2: `sandhi_http_pool_close` allocates nothing from its first call on:** the spare
  list a promoted route needs is made when the promotion installs its connection.
- **server: the agnos HTTPS refusal drain ends after 100 ms of quiet**, as on the other
  targets (it waited the drain's whole second there, having no poll), and the `request_ms`
  wording over TLS is exact: closed without an HTTP answer, with a TLS close_notify when the
  budget ran out between reads.
- **tests:** a timing row bounds `write_ms` as the client's own open arms it (a TLS conn whose
  send buffer is held small, ending TIMEOUT in under 2.5 s); before it, an open-path send
  timeout armed 20 times too long passed every suite.

**Found by the fourth review** (ids `R7-*`). Fixes to behaviour 1.14.0 shipped come first;
the last repaired a regression earlier 1.14.1 work introduced, which never shipped.

- **conn: `sandhi_conn_recv_all_deadline` ends at its deadline on a plaintext connection**
  (R7-CLIENT-1, R7-CROSS-1). Since 0.7.3 the deadline was checked only before each read, and a
  read in progress ran to the socket's `SO_RCVTIMEO`: on a connection without one
  (`sandhi_conn_open`, or `sandhi_conn_open_timed` with `read_ms` 0) a silent peer held the
  call for as long as it chose, and an EOF after the deadline came back as success; with one,
  the call overran the deadline by up to that timeout. Each plaintext read now waits for the
  socket up to the deadline (no socket setting is touched), and the call ends at the deadline
  with `-EAGAIN` and the bytes read so far NUL-terminated. So under a deadline a shorter
  `SO_RCVTIMEO` no longer ends a silent wait, as over TLS: pass the sooner of the two as the
  deadline. On agnos, which has no poll, the 1.14.0 behaviour stands.
- **http: malformed chunk framing is `SANDHI_ERR_PROTOCOL` on the buffered and pooled
  client** (R7-CLIENT-2). A chunk size with no hex digit, or over 0x7FFFFFFF, read
  `SANDHI_ERR_CONNECT`, so `sandhi_http_get_retry` / `head_retry` / `put_retry` /
  `delete_retry` sent the request again (three times in all by default). The parser,
  `sandhi_http_stream` and the download already said PROTOCOL. The connection is closed, not
  pooled.
- **http: a well-formed chunked body the request's allocator cannot hold is
  `SANDHI_ERR_INTERNAL`** (R7-CLIENT-3), as the same body under Content-Length has been since
  1.9.10. It read PROTOCOL, a malformed response.
- **h2: request header values go out without leading or trailing whitespace** (R7-H2-2). They
  were sent as given (a cookie joined as `a=b; c=d; `, a token read as ` Bearer abc`), which
  RFC 9113 §8.2.1 forbids: servers built on nghttp2 (checked with libnghttp2 1.71) drop such a
  field silently, so a `Cookie` or `Authorization` never arrived, and refuse a request whose
  `TE` is ` trailers ` with RST_STREAM. A value is trimmed of leading and trailing spaces and
  tabs, as an HTTP/1.1 server reads it; whitespace inside it is kept, and a value of only
  whitespace goes out empty. A `TE: trailers` you set goes out as exactly `trailers`.
  Trimming a value with trailing whitespace copies it into the request's allocator; when that
  runs out the request fails as `SANDHI_ERR_INTERNAL` and nothing is sent.
- **docs: a read or write a signal interrupts is made again on plaintext only** (R7-CLIENT-4,
  R7-CROSS-2). The timeouts guide and the conn helpers' docs, as the third review's repairs
  left them, said such a call is made again on any connection. Over TLS without `total_ms`
  the stdlib's native TLS layer fails it instead: an HTTP request, stream or download ends
  `SANDHI_ERR_CONNECT` (which the `_retry` verbs retry), and `sandhi_conn_send_all` /
  `_recv_all` return -1 with the session over (stdlib ask 10). With `total_ms`, or a deadline
  on `sandhi_conn_recv_all_deadline`, the TLS layer waits on the socket itself and the call
  survives the signal. On Linux any signal interrupts a socket call that has a timeout, a stop
  and continue (job control, a debugger) included.
- **pool / h2: one HTTP/2 connection stored in two pools no longer breaks the first pool**
  (R7-H2-1). A store reused the key the connection had recorded, so a connection put into a
  second pool (one `sandhi_http_pool_take_h2` handed out, say) keyed the first pool's route
  with the second pool's key record: once the second pool was closed and its arena reset, the
  first pool's `take_h2` missed its live connection and its `sandhi_http_pool_close` crashed,
  and with both pools on the global heap they shared one spare list under two locks, so
  concurrent use could hang. Each pool keys a route with its own record again, as 1.14.0 did,
  and a connection an `_auto` promotion built is kept and revived only by the route, in the
  pool, that built it; another pool storing it uses it while it is live and lets it go at its
  close. A connection stored in two pools is still one connection: closing either pool closes
  it (`docs/guides/connection-pool.md`).

**Found by the fifth review** (ids `R9-*`), each in behaviour 1.14.0 shipped, with what was
found beside them:

- **http, stream, download: a TLS handshake that fails on its connection is
  `SANDHI_ERR_CONNECT` or `SANDHI_ERR_TIMEOUT`, not `SANDHI_ERR_TLS`** (R9-CLIENT-1). Every failed
  handshake read TLS, which the `_retry` verbs do not retry: a server that closed or reset the
  connection mid-handshake; a server that accepted but never answered the ClientHello, when
  `read_ms` fired with no `total_ms` (the timeouts guide promises TIMEOUT there); a signal
  during a handshake read (on Linux any signal, a stop and continue included, while
  `read_ms` / `write_ms` is set). On the native backend a failed handshake is now classified by
  the failure the TLS layer recorded: a socket failure is CONNECT, or TIMEOUT once the
  handshake has lasted the sooner of `read_ms` and `write_ms`, and both are retried; a
  certificate, name, alert, protocol or policy refusal stays TLS. `sandhi_conn_last_open_err()`
  says `SANDHI_CONN_OPEN_CONNECT` / `_TIMEOUT` the same way. A pooled `_auto` request whose
  handshake times out reports TIMEOUT at once, instead of making a second (HTTP/1.1)
  handshake and failing TLS. The deprecated libssl backend still reports TLS.
- **DNS: a lookup a signal interrupts goes on** (R9-CROSS-1). Since 1.14.0 armed the lookup's
  receive timeout, any signal on Linux (a stop and continue included) interrupts its wait for
  the reply, and an interruption ended the try: two in one lookup (or one after a lost query)
  failed a request by name with `SANDHI_ERR_DISCOVERY`. The read, and a send of the query, are
  made again within the lookup's time, which neither stretches.
- **discovery: an mDNS lookup a signal interrupts goes on** within its 500 ms window, where it
  ended as a miss (since 1.5.5 / 1.6.12), and each read waits only what is left of the window:
  a datagram that was not the answer, arriving late, let a lookup run up to 500 ms long.
- **stream: a `max_response_bytes` of the largest value streams** (a "no limit"). A cap within
  16 KiB of 2^63 overflowed the stream buffers and the SSE parser, so the first event ended the
  stream PROTOCOL; a stream's cap is held to 2^62.
- **docs:** the timeouts guide says what a signal does to each phase (the connect's wait,
  which a signal handler fails as CONNECT, is a stdlib limit; stdlib ask 10), and the getting
  started guide that `SANDHI_ERR_TLS` is a TLS-layer refusal.

**Found by the sixth review** (ids `R11-*`), both in behaviour 1.14.0 shipped:

- **http, stream, download, MCP, h2: a TLS refusal after the handshake is `SANDHI_ERR_TLS`, not
  `SANDHI_ERR_CONNECT`** (R11-TLS-1). A TLS 1.3 server that requires a client certificate
  refuses a client that sends none, or one it does not trust, after the client's handshake has
  completed, so its fatal alert (`certificate_required`, `bad_certificate`) is the client's
  first read. That read, like any read the TLS layer refused, was CONNECT on every client path,
  and the `_retry` verbs made all their attempts, each a full handshake into the same refusal.
  On the native backend a failed read is now classified by what the TLS layer recorded, as a
  failed handshake is: an alert, a record or message that breaks TLS, or the TLS layer out of
  memory is TLS, on the buffered and pooled requests, streams, downloads, MCP streams and h2
  (`_auto` and the manual verbs). A read whose connection failed (a reset, a close with no
  close_notify) stays CONNECT, or TIMEOUT once it lasted its timeout. A refusal on a reused
  pooled connection before any of the response is still sent once more on a fresh connection,
  as one the server closed is. `sandhi_conn_recv` keeps its -1, and the deprecated libssl
  backend still reports CONNECT. A refusal whose reset beats the request's write still reads
  CONNECT (stdlib ask 12).
- **docs: the timeouts guide no longer says a tight `connect_ms` makes a DNS black hole fail
  fast** (R11-LOOKUP-1). `connect_ms` bounds only the TCP connect. A name whose nameserver never
  answers costs the lookup's own 5 s per address family (A, then AAAA: about 10 s, then
  `SANDHI_ERR_DISCOVERY`) unless `total_ms` is sooner; on Windows, the system resolver's own
  timing. The guide now says so where `total_ms` bounds the lookup and in its long-polling
  advice, and the TLS policy and HTTP/2 guides say how a client-certificate refusal reads.

**Found by the seventh review** (ids `R13-*`); the fixes were not reviewed again:

- **pool: a pooled HTTPS keep-alive connection that the server closed, or wrote on, while it
  sat idle is no longer handed out again** (R13-TLSREAD-1). The take has never checked an idle
  TLS connection; 1.14.0 added the check for plaintext only. A `POST` on a connection the
  server had closed while idle (close_notify, then FIN) failed `SANDHI_ERR_CONNECT`, because
  the stale-connection re-send covers only idempotent requests or ones nothing of which was
  sent. sandhi's own TLS server closes idle connections at 30 s while the pool keeps them
  90 s, so an HTTPS `POST` to it 30-90 s after the previous request failed. Also, a `408` a
  server sent when its idle timeout ran out was returned as the next request's answer
  (`SANDHI_OK`, status 408), for a request the server never saw. The take now closes an idle
  TLS connection whose socket has something to read, as it already did a plaintext one, and
  the request goes out on a new connection. A TLS 1.3 session ticket or key update that
  arrives on an idle connection costs one new handshake.
- **h2 `_auto` / `_retry` with a pool over HTTPS: a name that does not resolve is looked up
  once, not twice** (R13-CROSS-1). When the HTTP/2 promotion's lookup failed, the request fell
  through to the HTTP/1.1 path, which asked the same nameserver again: a nameserver that never
  answers took about 20 s, not the ~10 s the timeouts guide states, and the `_retry` verbs paid
  that on every attempt. The promotion's `SANDHI_ERR_DISCOVERY` is now returned at once, as its
  `SANDHI_ERR_TIMEOUT` already was (that early return is itself new in 1.14.1: through 1.14.0
  the promotion reported no error and every failure fell through to HTTP/1.1).
- **docs:** the TLS policy and HTTP/2 guides say a TLS refusal on a read is `SANDHI_ERR_TLS` on
  the native backend only; the deprecated libssl backend still reports `SANDHI_ERR_CONNECT`
  (R13-CROSS-2).

### Changed

- **Struct sizes:** `SANDHI_REQCTX_SIZE` 56 → 64 (`+56 DEADLINE`); `SANDHI_POOL_STRUCT_SIZE`
  56 → 64 (`+56 SWEPT`); `SANDHI_H2_CONN_STRUCT_SIZE` 144 → 200 (`+144 EXCH_WRITE_MS`,
  `+152 ENC_UPDATE`, `+160 ROUTE_KEY`, `+168 MAGIC`, `+176 IN_EXCH`, and two private
  slots at +184 / +192 for the connection's own read and write timeouts);
  `SANDHI_POOL_WORKER_ARG_SIZE` 48 → 72 and `SANDHI_POOL_TLS_WORKER_ARG_SIZE` 80 → 104 (each
  server's `max_request`, `request_ms` and arena size); `run_async`'s per-connection arg
  40 → 64; the stream buffer header 24 → 40 (`SANDHI_SB_OFF_SIZE`, `_ALLOC`; it grows toward
  `SANDHI_SB_OFF_CAP`); the download hop 56 → 64 (`SANDHI_DL_HOP_DEADLINE`;
  `SANDHI_DL_HOP_CLEN` is -1 when absent). The server's request buffers are
  `max_request` + 1 bytes (the NUL after a request of exactly the cap).
- **Contracts:** `sandhi_headers_add` / `_set(_a)` return -1 for a name that is not a token;
  the `sandhi_headers_*` readers and the `sandhi_rpc_*` result accessors accept 0;
  `sandhi_json_get_int` returns 0 on overflow; `sandhi_rpc_mcp_result_raw` returns raw JSON
  (a string keeps its quotes); a WebDriver error is read only from a non-2xx response;
  `sandhi_hpack_table_add_a` returns -1 on OOM; `sandhi_session_cache_store` owns every
  session handed to it; `sandhi_conn_recv_all_deadline` ends by its deadline on either
  transport (a plaintext read waits for the socket up to it) and returns -EAGAIN when it does; the `_c` server senders and `sandhi_server_conn_write`
  return -errno (plaintext) or `TLS_ERR_*` (TLS) instead of -1; a failed plaintext conn
  record is `SANDHI_ERR_CONNECT`; `sandhi_headers_parse(_a)` unfolds an obs-fold line into
  the field before it (RFC 9112 §5.2) and leaves out a fold before the first field;
  `sandhi_conn_send_all` and `sandhi_conn_recv_all(_deadline)` retry a plaintext read or
  write a signal interrupted (EINTR); `sandhi_conn_last_open_err()` reports a native TLS
  handshake that failed on its connection as `SANDHI_CONN_OPEN_CONNECT`, or
  `SANDHI_CONN_OPEN_TIMEOUT` once it lasted its timeout (it was `SANDHI_CONN_OPEN_TLS`).
- **CI:** the five new suites run on Linux, macOS and Windows and in the release workflow;
  `CLAUDE.md`'s suite lists follow.

### Not fixed here

- **Undone at the 1.14.1 wrap-up, roadmap 1.14.2:** a review of the last fix round
  (R13-TLSREAD-1, R13-CROSS-1) and of the release text written after it; a row for a body
  sent after a HEAD's head on a pooled TLS conn; the forking test suites' agnos build.
- **Twelve stdlib verbs** sandhi must not reimplement, filed together as
  [`issues/2026-12-07-stdlib-asks-from-the-1-14-1-audit.md`](docs/development/issues/2026-12-07-stdlib-asks-from-the-1-14-1-audit.md):
  a Windows DNS lookup with a deadline (S4-25: `total_ms` does not bound DNS there);
  public `net_conf_scan` / `net_is_localhost` (with an IPv6 nameserver mode) and an IPv6 text
  parser; a timed lock (the h2 shared-connection wait then blocks instead of polling); an
  allocation-failure hook for `fl_alloc` and `vec` (a regression row for S5-19(b)); an
  atomic `thread_local_alloc`; an inactivity timeout for native TLS I/O beside its deadline
  (so `read_ms` / `write_ms` apply over TLS under `total_ms` too); a `sock_bind` that
  allocates nothing (16 B a bind); an arena that can give its memory back; getters for a
  socket's `SO_RCVTIMEO` / `SO_SNDTIMEO`; native TLS reads and writes, and a non-blocking
  connect, that retry a call a signal interrupts (today an HTTPS request with `read_ms` and
  no `total_ms` fails CONNECT when the process is stopped and continued); and a hashmap lookup that returns the stored key
  (the h2 pool reads it through the private `_map_lookup` meanwhile); and a TLS write that
  fails without losing the alert the peer sent before resetting (a TLS 1.3 client-certificate
  refusal then reads TLS).
- **The rest of the narrowed findings** are roadmap 1.14.5: `run_async` cooperative I/O
  (S2-06), emptied pool routes (S3-16), the daimon register / deregister bounds (S7-11),
  constructor-time pin validation (S6-17), a libssl trust-store probe row (S6-03), a unary
  MCP call on a stream the server keeps open, the mDNS lookup socket beside the system
  responder, `sandhi_server_find_header` returning the RFC 9110 field value (SERVER-3), the
  pooled servers' per-start records (SERVER-1), a TLS failure under a deadline that reads as
  a timeout, a TLS handshake reset after lasting its timeout that reads as one too, TLS
  refusals the client cannot read yet (behind a reset, on a write), h2 response-side memory
  exhaustion that reads as PROTOCOL, a manual h2 verb's timeout on a TLS connection the caller
  built (CONNECT), a redirect whose `Location` the
  allocator cannot resolve (left unfollowed), URL host bytes a server must refuse, and an
  optional 408 over TLS; and, held for a
  consumer ask, an SSE data-length accessor (S6-14), a send for the lower-level h2 pair that
  carries the response reader (H2-1 / H2-2 there), a per-lookup discovery allocator (S7-20)
  and a wait for a pooled server's workers after a stop (S2-10).

### Verification

- **5,238 assertions** on Linux, all passing: sandhi 1,122, h2 1,794, alloc 622, rpc 329,
  server 264, client 551, h2_live 227, stream 265, discovery 63, raw include 1 (each suite in
  its own network namespace). Under wine (Windows PE builds) 5,148 (1,106 / 1,792 / 621 / 315
  / 258 / 524 / 227 / 256 / 49: rows that need fork, signals or AF_UNIX skip there); as aarch64
  under qemu 5,237, all passing.
- `cyrius fuzz` 14/14, plain and `--poison=ab`; `programs-compile-check`, `surface-link-check`,
  lint, fmt and vet clean; the smoke builds (DCE, libssl, aarch64) and the live gates pass, with
  `lib/` re-resolved from empty (`rm -rf lib && cyrius deps`).
- All five dist bundles regenerated with `cyrius distlib --all` (a second run changes nothing).
  `.deps` leaf sets: `-discovery` and `-rpc` gain `thread`; `-server` gains `sigil` and drops
  `vec`; `-tls` drops `vec`; the full bundle's set is unchanged.

## [1.14.0] — 2026-12-07

**Pin → cyrius 6.7.18, and the eight sandhi defects consumers filed between 2026-11-02 and
2026-11-17: an HTTPS request no longer keeps its TLS connection on the global heap, a pooled
connection no longer lives in the request's arena, `total_ms` bounds a request whose server
stays silent, the buffered client no longer reserves its whole response cap, `_a` requests
keep nothing on the global heap, and the server frees workers from idle and non-reading
peers, caps connections per peer and reads chunked request bodies.** The ninth filing
(pramana's static-data advisory) is not sandhi's to fix: the static data is the stdlib's,
measured below and routed to cyrius. Opens the 1.14.x line; JSON-RPC batch, which the line
listed first, moves to 1.14.1.

Every one of these was filed by a consumer (bote, hoosh, agnostic, agnosai, ushma, selah,
pramana), and post-fold none of it reaches them until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`. Bumping a consumer's cyrius pin is not enough
until that release exists.

**Visible to a consumer:**
- **An `https://` request keeps nothing on the global heap.** Each TLS connection lives in a
  connection arena of sandhi's own (the ctx, the handshake, the record buffers, a policy's
  trust store, the ALPN copy and the conn struct), reset and reused when the connection
  closes. A process holds as many arenas as it ever had TLS connections open at once (each
  keeps its high-water chunks, about 192 KB). Through 1.13.7 about 175 KB stayed on the
  heap for every request, whatever allocator was given (bote: a gigabyte every ~6,000
  `web_fetch` calls; hoosh: ~6 GB an hour at 10 remote inferences a second).
- **A conn owns its memory, and `sandhi_conn_close` gives it back.** A plaintext conn's
  struct is a `lib/freelist.cyr` block; `a` on the `sandhi_conn_open*_a` verbs no longer
  holds the conn. A conn must not be used after it is closed.
- **A pooled conn outlives the request that opened it.** Through 1.13.7 a conn pooled by an
  `_a` request lived in that request's arena, so resetting the arena (the documented
  pattern) left the pool a dangling pointer (agnosai). The h2 promotion's pooled conns had
  the same fault.
- **`total_ms` bounds the whole request: the DNS lookup, the TLS handshake and every read
  and write, with `read_ms` / `write_ms` unset.** It was checked only between reads, so a
  server that accepted and said nothing held the request as long as it stayed silent (ushma:
  3,001 ms under a 1,000 ms `total_ms`; agnosai: still blocked at 300 s; selah: the silence
  ended as PROTOCOL, not TIMEOUT). Each read and write is now armed with what is left of the
  deadline, or `read_ms` / `write_ms` when sooner; the buffered, streaming and download
  verbs alike. A TLS read that fails having waited out its timeout is now
  `SANDHI_ERR_TIMEOUT` (it was CONNECT).
- **A DNS lookup waits at most 5 s for its reply** (glibc's default), or what is left of
  `total_ms`. Through 1.13.7 a lost reply held the request for good, deadline or not (bote).
- **The buffered client's receive buffer starts at 16 KiB and grows** to the response, up
  to `max_response_bytes`; a declared Content-Length goes straight to its size. Through
  1.13.7 all of `max_response_bytes` was reserved before the first byte: a 256 MiB cap took
  256 MiB a request (selah).
- **A response over `max_response_bytes` says so:** still `SANDHI_ERR_PROTOCOL`, now with
  the message `http: the response exceeds max_response_bytes (<max>)`, or `http: the
  response declares Content-Length <n>, over max_response_bytes (<max>)`, and a declared
  length over the cap is refused at the header block without reading the body.
- **An `_a` request over plain HTTP keeps nothing on the global heap,** pooled or not: the
  Host header for a non-default port (~120 B), the framing read's parse of the response
  headers (~40 B a header), the connect's `sockaddr_in` (16 B, and 16 B per DNS lookup), and
  with a pool the route key of each take and put (128 B each) and each put's 16-byte idle
  record (agnostic, agnosai, selah, pramana).
- **The pool:** it is asked before the host is resolved, so a reused conn costs no DNS
  round trip (agnosai); a reused conn gets this request's `read_ms` / `write_ms`; a
  plaintext conn its peer closed while idle is discarded at take; and a reused conn that
  fails before any of the response arrives is retried once on a fresh conn when the method
  is idempotent or none of the request was written. The pool's note had promised that
  fallback, and nothing did it (hoosh).
- **Server: `idle_ms` bounds the wait for a request,** answered 408 when a peer is silent
  that long. Through 1.13.7 the wait ran to the end of `request_ms` (60 s by default), so as
  many idle connections as workers held a pooled server (agnostic: `/health` waited 59.6 s
  with 16 workers).
- **Server: `idle_ms` is also each accepted socket's send timeout,** so a client that stops
  reading no longer holds a worker in a blocked write; the send verbs report the failure to
  the handler.
- **Server: chunked request bodies are read,** under `max_request` and the request budget,
  decoded in place, and handed to the handler as a request with `Content-Length` (the
  `Transfer-Encoding` line rewritten, trailers dropped). Through 1.13.7 every serve loop
  answered 501 (agnosai). Another coding is still 501; CL + TE is still 400; a malformed
  chunked body is 400 (`SANDHI_SERVER_ERR_MALFORMED`, -5, from the request reads).

### Added

- **server: `sandhi_server_options_max_conns_per_peer(opts, n)`** and its getter: the most
  connections one IPv4 peer may hold in `run_pooled` / `run_pooled_tls` (and in each batch
  of `run_async`). Past it a connection is refused at accept, 503 on plaintext, closed on
  TLS. 0, the default, is no cap. Asked by agnostic as what closes the idle-socket hold.
  `SANDHI_SERVER_OPT_STRUCT_SIZE` 112 → 120 (`+112 max_per_peer`).
- **conn: `sandhi_conn_arena_count()`**: how many connection arenas the process has made,
  the most TLS connections it has had open at once.
- **server: `SANDHI_SERVER_ERR_MALFORMED`** (-5), a request read's answer for a malformed
  chunked body; every serve loop answers it 400 and drains.

### Fixed

- **conn: the TLS connect used the global heap** (`tls_connect_alloc`) — bote 3.6.5, hoosh
  2.9.3, High. It is `tls_connect_alloc_in` over the conn's arena now. lib/tls.cyr's native
  client needs a real `arena_allocator` (sigil's X.509 parse takes the raw arena behind it),
  which a caller's allocator need not be, so the arenas are sandhi's: growable, 64 KiB first
  chunk, on a mutex-guarded free list. hoosh's three constraints hold: the arenas are per
  connection, so per thread; a cached TLS session never points into one (the native backend
  gives no session, and libssl's live in libssl's memory); and a pooled conn keeps its
  arena until it is closed. Gate: `programs/_tls_client_heap_gate.cyr` (CI) — 60 HTTPS
  requests through a reset arena, with and without a trust-store policy, keep 0 B on the
  global heap and use one arena; four threads use four. With the old call it measures
  4,784,880 B over 30 requests.
- **conn / pool: a pooled conn lived in the request's allocator** — agnosai 2.3.6.
- **pool: each take and put built its route key on the global heap** (128 B each) — agnosai,
  pramana. The lookups build it in their frame; a new route's map entry copies it from the
  pool's allocator. A put no longer allocates an idle record: a conn's put time is its
  `SANDHI_CONN_OFF_LAST_USED`.
- **client: a pooled request resolved its host first** — agnosai.
- **client: `total_ms` did not bound a blocked read** — ushma 2.0.0, selah, agnosai. Repro
  `issues/repros/2026-11-11-total-ms-does-not-bound-a-blocked-first-read.cyr` now prints
  all three rows at ~1,030 ms, `err_kind` 4, and exits 0 (3,001 / 3,000 / 1,010 ms and exit
  1 on 1.13.7).
- **client: the stale pooled-conn fallback the pool's note promised did not exist** — hoosh.
- **client: the Host header for a non-default port was built on the global heap** —
  agnostic, agnosai, selah, pramana.
- **client: the framing read parsed the response headers on the global heap** — agnostic,
  agnosai. `_sandhi_http_recv_framed` became `_sandhi_http_recv_framed_a(a, conn, x, max,
  read_ms, deadline_ms, no_body)` over an exchange record (`_SANDHI_XCHG_*`), shared by
  both exchanges.
- **conn / resolve: every connect without `connect_ms`, and every DNS lookup, kept its
  `sockaddr` on the global heap** (`sock_connect`, `sockaddr_in6`) — agnosai's two
  unattributed 16-byte blocks. Both go through the stdlib's stack-built `net_connect_nb` /
  `net_connect_nb6`, a negative timeout being poll's "no limit".
- **client: the receive buffer reserved the whole cap, and an over-cap response carried no
  message** — selah.
- **resolve: a DNS reply had no timeout** — bote (noted in its TLS filing, not filed alone).
- **server: idle connections held pooled workers; `idle_ms` did not bound the wait; a
  non-reading client held a worker in a send** — agnostic 0.2.2, High.
- **server: chunked request bodies were answered 501** — agnosai, Low. Both request reads
  share one framing step (`_hsv_request_step`), whose chunk scan resumes where it stopped,
  so a body read a byte at a time is scanned once.

### Changed

- **`SANDHI_CONN_STRUCT_SIZE` 40 → 64:** `+40 OWNER`, `+48 OWNER_CHECK` (OWNER ^ a magic,
  so a record built by hand is never taken for an owned one), `+56 LAST_USED`. A record
  built with `alloc(SANDHI_CONN_STRUCT_SIZE)` reads as owning nothing, as before.
- **pool:** the idle record (`SandhiIdleConnOff`, `SANDHI_IDLE_CONN_STRUCT_SIZE`,
  `_sandhi_pool_idle_conn_new*`) is gone; the per-route vectors hold conns.
  `sandhi_http_pool_put_h2` returns -1 when a route cannot be keyed (a host longer than any
  DNS name), and the promotion then leaves the route to HTTP/1.1.
- **server:** the pooled workers' args grow by the peer table (`SANDHI_POOL_WORKER_ARG_SIZE`
  40 → 48, `SANDHI_POOL_TLS_WORKER_ARG_SIZE` 72 → 80) and `run_async`'s per-connection
  arg by `idle_ms` (32 → 40 bytes, its arena budget `max_request + 72` a connection).
- **`_SANDHI_RESOLVE_TIMEOUT_MS`** 2000, reserved and unused, → 5000, used.
- **Pin 6.7.16 → 6.7.18.** `lib/` re-resolved from empty, **82 files**, the same set;
  sigil 3.13.13 → **3.13.15**, bayan 1.9.0 → **1.11.1**, sakshi 2.5.10 unchanged;
  `cyrius.lock` re-resolved. No source change was needed for the pin.
- **The `-tls`, `-server`, `-rpc` and `-discovery` `.deps` gain `freelist`** (conn.cyr
  frees plaintext conn blocks).

### Not fixed here

- **pramana: sandhi's static data nearly fills cyrius's 128 KiB advisory.** Measured on
  6.7.18 (`size`, x86_64): an empty program built with this project's stdlib leaves has
  123,872 B of `.bss`, and one `sandhi_http_post` call adds 3,120 B. Per module,
  `include "lib/tls.cyr"` alone brings 114,176 B (sigil 108,416 B of it) and sakshi
  11,408 B, and unreferenced static data survives DCE. sandhi owns no large static buffer
  (its fn-local arrays are on the stack), so its half of the proposal has nothing to move;
  the fix is cyrius's (DCE of unreferenced `.bss`, or sigil's per-lane scratch at first
  use, or a per-project advisory threshold). The issue stays open, routed upstream.

### Verification

- **Suites:** `sandhi` 1,113 · `h2` 1,716 · `alloc` 501 · `rpc` 63 · raw include 1 —
  3,394 assertions, all passing on Linux, and as aarch64 under qemu (same counts); under
  wine 1,097 / 1,714 / 500 / 63, all passing.
- **New rows:** `alloc/1140/*` (28: the heap-flat requests with and without a pool, the
  pooled conn surviving an overwritten arena, the growing buffer, the over-cap messages,
  `total_ms` against a silent plaintext and TLS server, the stale-conn retry) and
  `server/1140/*` (36: the idle worker, the send timeout, the per-peer cap, chunked bodies
  end to end and fed a byte at a time). Mutation-checked: the idle wait and the send
  timeout (each fails its row), the TLS connect (the gate above).
- **Fuzz:** 9/9 plain and under `--poison=ab`.
- **CI's other gates, run locally:** lint (src strict), fmt, vet, version sync, the dist
  drift check (`cyrius distlib --all` twice — idempotent), `programs-compile-check.sh`
  (36 programs), `surface-link-check.sh` (972 fns), the DCE, libssl and aarch64 smoke
  builds, and the live gates `_tls_client_heap_gate`, `_server_tls_probe`,
  `_stream_idle_gate` and `_ssrf_resolver_gate`.

## [1.13.7] — 2026-10-23

**Security patch for cyrius 6.7.18's audit: the HPACK decoder bounds a peer's
Dynamic-Table-Size-Update and an h2 response's decoded header list
(CYRIUS-2026-0044), the network-facing parsers read through bounds-checked slices, and
the header / HPACK / DNS fuzz harnesses become a seeded mutation corpus that names its
failing case.** Three further defects the harnesses and the work met are fixed: HPACK
integers wrapped negative past nine continuation bytes, a header field holding a NUL
was kept cut at the NUL, and so was an HPACK string holding one. No pin change (6.7.16), no new public verb. Eighth patch on the
1.13.x line.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr` (cyrius 6.7.18).

**Visible to a consumer:**
- **An h2 response that sends a Dynamic-Table-Size-Update above 4096** (the size sandhi's
  decoder advertises: it sends no `SETTINGS_HEADER_TABLE_SIZE`) **fails the exchange** as
  `SANDHI_ERR_PROTOCOL` and retires the connection (RFC 7541 §6.3 / §4.2: a
  COMPRESSION_ERROR). Through 1.13.6 it was applied.
- **An h2 response whose decoded header list passes 65,536 octets** (each field's name +
  value + 32, RFC 7540 §6.5.2's sizing) fails the same way, with the message `h2: the
  response header list exceeds 65536 octets`. sandhi does not advertise
  `SETTINGS_MAX_HEADER_LIST_SIZE`; the bound is local.
- **An HPACK integer past 2^32 − 1** is `_SANDHI_HPACK_ERR_INT_OVERFLOW`.
- **A header field (HTTP/1 response, stream, download, pool) whose name or value holds a
  NUL is dropped,** as one holding CR / LF already was.
- **An h2 response whose HPACK-coded field name or value holds a NUL fails the exchange**
  as `SANDHI_ERR_PROTOCOL` (RFC 9113 §8.2.1: such a field is malformed). Through 1.13.6
  the field was kept cut at the NUL.
- **A read outside a peer's buffer in the header, HPACK or DNS parsers stops the process**
  (`slice bounds violation`, exit 134) instead of answering bytes that are not the peer's.
  None is known to be reachable; the fuzz corpus below found none.
- **`SANDHI_HPACK_TABLE_STRUCT_SIZE` grows 32 → 40** (`SANDHI_HPACK_TBL_OFF_LIMIT` at +32).
- **The full, `rpc` and `discovery` bundles' `.deps` gain `slice`,** and their Requires
  blocks `include "lib/slice.cyr"`; `[deps].stdlib` lists `slice`.

### Security

- **CYRIUS-2026-0044 (P2) — the HPACK decoder accepted an unbounded
  Dynamic-Table-Size-Update, and an h2 response's decoded header list had no bound.** A
  malicious HTTP/2 server (or an on-path attacker on a hand-driven cleartext h2c conn)
  could set the client's decode table to any size (2^28 measured) and grow it across
  responses, and a 16 KiB HEADERS block of one-byte references to a 4 KiB table entry
  decoded into 16,383 headers: 135 MB kept on the default allocator by the bare `_auto`
  verbs (526 MB with the table grown).
  - **hpack:** each table records the size it was built with (`+32 limit`); the §6.3
    branch of `sandhi_hpack_decode_field_a` refuses a size above it with
    `_SANDHI_HPACK_ERR_MALFORMED`. `sandhi_hpack_table_set_max_size` stays uncapped: the
    encoder table follows the peer's `SETTINGS_HEADER_TABLE_SIZE`.
  - **h2 response:** `_h2_decode_response_headers_a` counts the decoded list and answers
    `_SANDHI_H2_ERR_HDR_LIST` at the field that crosses `_SANDHI_H2_HDR_LIST_CAP`
    (65,536); `sandhi_h2_response_recv_a` fails the exchange with the message above.
  - **Rows:** `h2/hpack/size_update` (`test_hpack_size_update_capped_at_advertised`: 2^28
    and 4097 refused on a 4096 table, 0 then 4096 applied, 8193 refused on an 8192 table,
    the primitive uncapped; 4 FAIL on 1.13.6) and `alloc`'s
    `test_h2_response_hpack_bounded` (a loopback peer fills the decode table, answers 15
    references — decoded — then 16,383 — refused, with the message — and on a second conn
    a size update to 2^28 — refused, the table left at 4096; 3 FAIL on 1.13.6).

### Fixed

- **hpack: integers wrapped negative.** `_hpack_int_decode` allowed nine continuation
  bytes, so a string length of `0x7f` + `ff ff ff ff ff ff ff ff 7f` decoded as
  −9,223,372,036,854,775,682. A value past 2^32 − 1 (`_SANDHI_HPACK_INT_MAX`; every HPACK
  integer sandhi reads is an index, a length or a table size) is now
  `_SANDHI_HPACK_ERR_INT_OVERFLOW`, checked as each byte lands, at most five continuation
  bytes. Row: `test_hpack_int_decode_bounded` (3 FAIL on 1.13.6).
- **headers: a field holding a NUL was kept cut at the NUL.** `Content-Length\0x: 5` was
  read as `Content-Length: 5`, `X-A: a\0b` as `X-A: a`, and `\0X: v` as a field with an
  empty name. The CR / LF guard reads cstrs, so it could never see a NUL; the parser now
  checks the line's raw range (`_sandhi_hdr_range_has_nul`) and drops the field (RFC 9110
  §5.5). Found by the reworked `fuzz/headers.fcyr` (case 152). Row:
  `test_headers_parse_drops_nul_fields` (5 FAIL on 1.13.6).
- **hpack: a string holding a NUL was kept cut at the NUL** — the h2 sibling of the
  headers fix above. A literal name `content-length\0x` decoded as `content-length`, and
  a Huffman-coded NUL as an empty name. HPACK answers cstrs, which cannot hold a NUL, and
  RFC 9113 §8.2.1 makes such a field malformed, so `_hpack_string_decode_a` refuses a raw
  NUL (`_SANDHI_HPACK_ERR_MALFORMED`) and `sandhi_hpack_huffman_decode_a` a decoded one
  (0, so `_SANDHI_HPACK_ERR_HUFFMAN`); the field is refused rather than dropped, since a
  dropped incremental-indexing field would leave the decode table out of step with the
  peer's encoder. Row: `test_hpack_nul_field_refused` (4 FAIL on the code before it).

### Changed

- **The network-facing parsers read through bounds-checked slices** (cyrius 6.7.18's
  decision D1): each wraps the peer's `(buf, len)` in a fn-local `[u8]` slice and reads
  `s[i]`, checked in every build.
  - **HPACK:** `_hpack_int_decode`, `_hpack_string_decode_a`, `sandhi_hpack_decode_field_a`,
    and `sandhi_hpack_huffman_decode_a` (whose output is written through a slice too).
  - **headers:** `sandhi_headers_parse_a` and `_sandhi_hdr_trim_copy_a`; names and values
    are copied by `_sandhi_hdr_copy_checked`, which reads the range's first and last byte
    through the slice before `memcpy` runs.
  - **DNS:** `_sandhi_resolve_parse_response_a` / `_aaaa_a`, `_sandhi_resolve_skip_name`,
    `_sandhi_resolve_read_label` (the label copied into its 63-byte buffer through a slice)
    and `_sandhi_resolve_find_rr_a`; every 16-bit big-endian field through the one checked
    reader `_sandhi_resolve_be16`.
  - **Rows, one per family:** `test_hpack_overread_caught` (3 probes),
    `test_headers_overread_caught` and `test_resolve_overread_caught` (2) run each reader
    in a forked child from one byte before the buffer — where the readers' own length
    checks do not look — and require exit 134. On 1.13.6 each read that byte and exited 0
    (6 FAIL). Windows has no fork; the rows skip there.
- **fuzz: `hpack`, `headers` and `dns` are a seeded mutation corpus** (20,000 / 10,000 /
  20,000 cases) driven by the new `fuzz/fz_driver.cyr`:
  - **Inputs:** valid seeds (RFC 7541 Appendix C blocks; generated header blocks; A / AAAA
    responses with CNAME chains and compression pointers) and structured edges — HPACK
    lengths at 0 / past the block / 2^31 / 2^63 − 1, size updates past 4096, indices 0 /
    2^31; header lines without a colon, obs-fold, bare CR / LF, NUL, 9,000-byte values,
    1,000 lines, repeats; DNS ANCOUNT and RDLENGTH at 0 / the end / past it / 65,535,
    labels 63 / 64 / 255, self / forward / out-of-packet pointers, a 40-pointer chain,
    CNAME chains of 9 and 10 hops — then byte-level truncation, flips, repeated and
    swapped segments.
  - **Each case** parses an exact-size copy through the `_a` entry points with a fresh
    arena (and decode table), folds every answer into a digest the harness prints, and
    checks invariants (the decode table within 4096; no success without progress; no
    empty, `:`, CR or LF field name). The DNS harness first checks that unmutated builds
    resolve exactly when their chain is within the 8-CNAME / 32-pointer budgets.
  - **A failure is named:** the cases run in one forked child that records its case in a
    shared page, so a fault, an over-read (exit 134) or a broken invariant prints
    `FAIL case <k> seed <s>`, and `FZ_CASE=<k>` replays that case alone.
  - **On the 1.13.6 source** hpack fails at case 31 (the size update past 4096) and
    headers at case 152 (the NUL field); dns passes.
- **CI runs every harness under `cyrius fuzz --poison=ab`** (a new step after the plain
  run): the poisoning allocators trap an overwrite, and an over-read that changes a
  harness's output makes the 0xA5 and 0x5A legs diverge. 9/9 pass (about 30 s).

### Verification

- **Suites:** `sandhi` 1,077 · `h2` 1,716 · `alloc` 473 · `rpc` 63 · raw include 1 —
  3,330 assertions, all passing on Linux (3,287 at 1.13.6).
- **Fuzz:** 9/9 plain and under `--poison=ab`.
- **CI's other gates, run locally:** lint (src strict), fmt, vet, the dist drift check
  (`cyrius distlib --all` twice — idempotent), `programs-compile-check.sh` (35 programs),
  `surface-link-check.sh` (925 fns).
- **The audit's repros, built against this `dist/sandhi.cyr`:** its probe
  (`hpack_tbl.cyr`) prints `ok: capped` (rc −4, the table left at 4096, no `VULN` line).
  Its end-to-end probe: mode 0's resp2 (16,383 references) fails as `SANDHI_ERR_PROTOCOL`
  with 0 headers and 1.2 MB allocated (135 MB on 1.13.6); modes 1 and 2 refuse the size
  update, and the decode table stays at 4096 with nothing added (268,435,456 and 31
  entries on 1.13.6).
- **Every new row failed on 1.13.6's code** for the reason it targets (counts above).

## [1.13.6] — 2026-10-22

**Completes the 1.13.x line: HTTP/2 flow control and spec completeness, h2 connections
that are retired and closed when an exchange fails, HTTP/2 exchanges that keep nothing on
the global heap, per-hop credential digests on redirects, a session cache that builds its
keys in place, and fuzz harnesses that draw from the LCG's high bits.** Every remaining
1.13.x roadmap item ships here, at the maintainer's request (the line's one item per patch
does not apply). No pin change (6.7.16), no new public verb. Seventh patch on the 1.13.x
line.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`.

**Visible to a consumer:**
- **A pooled HTTP/2 connection no longer stalls after about 64 KiB of responses.** Live
  against `one.one.one.one`, five `_auto` GETs of its 56,614-byte page through one pool:
  on 1.13.5 the first answered, the second stalled for its full 8 s `read_ms` and
  failed, and the next three failed at once on the stuck connection (9.1 s in all). Now
  all five arrive, in 660 ms.
- **Request bodies over 16 KB, header blocks over 8 KB, and redirects that change
  credentials now work on h2.** Through 1.13.5 the first two were refused, and a
  redirect's new host had its TLS session keyed under the old host's credentials.
- **The `_auto` path applies each request's own `read_ms`, `write_ms` and `total_ms` to
  an h2 exchange,** where it used whatever the connection's opener set. An h2 timeout
  now fails as `SANDHI_ERR_TIMEOUT` (it was `SANDHI_ERR_PROTOCOL`).
- **An h2 connection whose exchange fails is closed and leaves the pool.** That covers a
  timeout, a protocol error and a GOAWAY.
- **`SANDHI_H2_CONN_STRUCT_SIZE` grows 88 → 144:** seven new slots (`SANDHI_H2_CONN_OFF_*`
  at +88 … +136).
- **HPACK tables own their entries.** `sandhi_hpack_lookup`'s dynamic strings are valid
  until the table's next add or eviction, and `sandhi_hpack_decode_field_a` always hands
  out copies in its allocator. `sandhi_hpack_table_add_a` no longer uses its allocator.
- **Other changed answers:**
  - `sandhi_h2_conn_apply_settings_payload` refuses a `MAX_FRAME_SIZE` outside
    16,384 … 2^24−1 and an `INITIAL_WINDOW_SIZE` over 2^31−1.
  - A received frame over 16,384 octets is refused.
  - A host over 255 bytes is never cached in the session cache.
- **The `tls` profile's `.deps` drops `str`, and the full bundle's gains `freelist`.**

### Fixed

**HTTP/2 flow control** (roadmap item (b)):
- **sandhi never sent `WINDOW_UPDATE`, and ignored the peer's.** A connection stalled for
  good once its responses added up to the peer's 65,535-octet connection window, and one
  response over the stream window stalled alone.
  - **Measured live** (above), and by the new row: of three answers on one connection
    (56,000, 56,000 and 200,000 B), 1.13.5 received only the first.
  - **The fix, receiving:** DATA on any stream counts against the connection's receive
    window, and DATA on our stream against the stream's. Each is returned with
    `WINDOW_UPDATE` once 32,768 octets are outstanding. The connection's count lives in the
    connection, so it carries across exchanges.
  - **The fix, sending:** request bodies are sent as DATA frames of at most the peer's
    `MAX_FRAME_SIZE` (item (a); through 1.13.5 a body over one frame was refused), each
    within the peer's connection and stream windows. The sender waits for `WINDOW_UPDATE`
    when they are spent. Meanwhile it applies `SETTINGS`, where a new `INITIAL_WINDOW_SIZE`
    moves the stream window by the difference (§6.9.2), and answers `PING`.
  - **An early answer:** a peer that answers before the body is all sent stops the
    sender. The answer is read, and the stream is closed with `RST_STREAM` (`NO_ERROR`).
  - **The peer's `WINDOW_UPDATE` on stream 0** grows the send window in every read loop.
    A zero increment, or one past 2^31−1, fails the exchange (§6.9).
- **The `_auto` path's h2 exchange ran on its opener's timeouts.** It now applies the
  request's own `read_ms` / `write_ms`, and a `total_ms` deadline bounds every frame read.
  The row's stalled answer failed after 2,043 ms on 1.13.5 (the opener's 2,000) and after
  308 ms now (the request's 300). The manual `sandhi_h2_request_a` keeps the socket's
  timeouts.

**HTTP/2 headers and settings:**
- **(d) The request's header block had a fixed 8 KB buffer, and a larger block was
  refused.** The buffer is now sized per request, and a block longer than the peer's
  `MAX_FRAME_SIZE` goes out as HEADERS + CONTINUATION (§6.10). The roadmap named a
  caller-overridable cap; sizing per request makes a knob unnecessary, so no public verb
  was added. Row: a 40,000-octet header arrives whole, as HEADERS + 2 CONTINUATION frames.
- **(c) The peer's `SETTINGS_MAX_HEADER_LIST_SIZE` was ignored.** A larger header list is
  now refused before anything is sent (`SANDHI_ERR_PROTOCOL`, with a message), and the
  connection carries on. On 1.13.5 the row's oversized request went out.
- **The peer's `SETTINGS_HEADER_TABLE_SIZE` was applied to sandhi's decode table.** The
  setting bounds the peer's decoder, so it caps sandhi's encoder. A peer advertising 0
  (or anything small) made sandhi evict entries the peer's encoder then referenced. Row:
  on 1.13.5, an answer naming index 62 after such a SETTINGS failed to decode.
- **A HEADERS frame's padding and priority fields were decoded as header block.** They
  are stripped now (§6.2). On 1.13.5 a padded HEADERS with a priority block failed.
- **Push was on.** The preface's SETTINGS were empty, which leaves `ENABLE_PUSH` at 1, and
  a `PUSH_PROMISE`'s header block was skipped, which would have put HPACK out of step. The
  SETTINGS now carry `ENABLE_PUSH = 0`, and a `PUSH_PROMISE` fails the exchange.
- **SETTINGS values the spec makes a connection error were applied.** A `MAX_FRAME_SIZE`
  of 100 (or 0) is now refused (through 1.13.5 it was applied, and then every frame with a
  larger payload was refused), as is an `INITIAL_WINDOW_SIZE` over 2^31−1.

**HTTP/2 connection lifecycle:**
- **A failed exchange left its connection pooled mid-stream** (found at 1.13.3). An
  exchange that fails after its request reached the wire now retires the connection: it
  is marked dead and detached under its lock, and closed after the lock. A peer's
  `RST_STREAM` ends only its stream, so that connection stays. An exchange that finds its
  connection retired fails without writing.
  - On 1.13.5 the row's timed-out connection stayed in the pool with its socket open.
- **A connection dropped for GOAWAY was never closed** (found at 1.13.3).
  - **In an exchange:** the GOAWAY retires the connection there.
  - **Outside one:** `sandhi_http_pool_take_h2` closes a GOAWAY'd or retired connection
    once no exchange holds it.
  - **`sandhi_http_pool_put_h2`** closes a connection it replaces. Two threads promoting
    one route at once each put one, and the first was left open.
  - On 1.13.5 neither the GOAWAY'd connection nor the pool-flagged one was closed.
- **Each frame went out as two writes, with no `TCP_NODELAY`** (measured at 1.13.3).
  - **The fix:** a frame is now built in one buffer and sent as one write (one TLS record),
    and `sandhi_h2_conn_new_a` sets `TCP_NODELAY` on the connection's socket (AGNOS
    declines it).
  - **Measured by the rows:** on a SOCK_SEQPACKET pair, a PING arrived as 9 + 8 octets
    on 1.13.5 and as one 17-octet write now. Twenty exchanges took 1,558 ms on 1.13.5 and
    1 ms now.
- **Frame reads wrote a NUL one byte past their buffers** (found at 1.13.3).
  `sandhi_conn_recv_all` terminates at `buf[len]`, and the 9-octet header buffer and the
  payload buffer were allocated exactly. Each is one byte longer now. A canary allocator
  saw 4 overruns in two frames on 1.13.5, and 0 now.
- **A frame longer than sandhi advertises was read whole.** sandhi never raises
  `MAX_FRAME_SIZE` from 16,384, and a longer frame is now refused before its payload is
  allocated (§4.2). On 1.13.5 a 20,000-octet frame was read and allocated in full.

**HTTP/2 memory** (found at 1.13.3):
- **The connection's decode table kept pointers into the request's arena.**
  `sandhi_hpack_decode_field_a` decoded into the caller's allocator and added those
  pointers to the long-lived table, rebuilding its vecs there too. After a per-request
  arena was reset, the table pointed into reused memory, and the next answer that named a
  dynamic entry read it.
  - **Found while fixing the heap growth below,** and worse than the roadmap's encoder-side
    finding. On 1.13.5 the row's second exchange after a reset faulted (SIGSEGV).
  - **The fix:** each table keeps its own copy of every entry, one `fl_alloc` block freed
    when the entry is evicted. Entries are held oldest first, so an add appends and an
    eviction removes from the front, and neither rebuilds the vecs. A decoded field is
    always a copy in the caller's allocator.
- **Exchanges grew the global heap, arena or not.** The frame I/O, the SETTINGS / PING
  handlers and the `:authority` builder for a non-default port ran on the global heap, and
  every request field was inserted into the encoder table, rebuilding both vecs.
  - **The fix:** frame I/O and the handlers take the exchange's allocator. The request
    side never indexes: every field is a literal without indexing (§6.2.2), so the encoder
    table stays empty and holds no request pointer.
  - **Measured by the row** (the peer in its own arena):
    - ten exchanges on a reset arena: 19,568 B on 1.13.5, 0 now;
    - 120 answers that each add a fresh header to the decode table: 1,436,160 B on 1.13.5,
      0 now, and the freelist arena does not grow either.

**Elsewhere:**
- **http/client, h2/dispatch: a redirect hop's TLS session was keyed under the first
  host's credentials.** The cred digest was computed once per dispatch, and a hop to
  another authority strips the credentials.
  - **The fix:** both redirect drivers now compute each hop's digest from the headers
    that hop sends, through one helper (`_sandhi_http_hop_headers_a`).
  - **Measured on 1.13.5:** after a cross-authority 302 on loopback, both drivers left
    the digest of `Authorization: Bearer t`.
  - **A comment fix with it:** the 1.1 driver's comment said a chain returning to the
    original authority gets the credentials back. The code strips them for the rest of
    the chain (the safer reading), and the comment now says so.
- **tls_policy/session_cache: every lookup, install and store kept its key on the global
  heap** (found at 1.13.5). The key is now built in a 290-byte stack buffer and copied to
  the heap only for a new entry. Measured on 1.13.5: 16,000 B per 100 calls on each path.
  Now 0.

### Changed

- **fuzz:** the seven older harnesses (`dns`, `headers`, `hpack`, `json`, `response`,
  `sse`, `url`) draw from the LCG's high bits, as `server_request.fcyr` does. Their
  structure, sizes and assertions are unchanged.
  - **Why it mattered:** each took `% k` of the raw state, so every "random" buffer was
    a rotation of one 256-byte cycle (a 4,096-byte buffer was exactly 16 copies).
  - **What the new draws reach:** a 4,096-byte buffer now has 3,965 distinct adjacent
    pairs (256 before). The headers corpus now contains CRLF, and json reaches all 8
    structural picks (2 before).
  - **No findings:** the new corpora found nothing, and 9/9 pass.
  - **Two planted parser faults the old draws missed, now caught:** an SSE spin on a CRLF
    after a non-empty line, and a NUL inside a CRLF-terminated header line.
  - **Two small fixes:** `hpack.fcyr` now includes the trace module (every build warned
    about undefined functions), and `sse.fcyr`'s fill comment no longer names a bias
    toward `a` that the code does not have.
- **docs:** `docs/guides/http2-manual.md` replaces the 64 KiB stall caveat with how the
  h2 path now behaves and its two remaining limits. `docs/guides/connection-pool.md` says
  a failed h2 connection is closed.
- **tests:**
  - `tests/h2.tcyr`'s simple-GET row expects a literal without indexing for `:authority`
    (`0x01`; it was `0x41`).
  - The 1.13.3 struct-size row expects 144.
  - `_t_h2s_pair` gains a no-`TCP_NODELAY` form.
- **Roadmap:**
  - **The 1.13.x line is complete,** and its section is gone.
  - **Four items found during it join the end of 1.14.x:**
    - GOAWAY fails the exchange in flight even when the peer would still finish it.
    - The h2 response caps (16 KB header block, 1 MiB body) are fixed.
    - The session cache keeps a 16-byte entry and its key on the global heap for every
      eviction.
    - Three harnesses rarely reach their parsers' interesting paths: dns's random section
      never passes the transaction-ID check; json's rarely matches a key; hpack's rarely
      reaches a Huffman-coded name.

### Verification

- **New rows, 71 assertions,** in `alloc/1136/*`:
  - `session_cache_key_no_global_heap` (9): zero heap growth on hits, misses, installs
    and same-key stores; a new key outlives the caller's buffer; 256- and 255-byte hosts.
  - `redirect_hop_cred_digest` (10): the hop helper, and loopback 302 chains through both
    drivers.
  - `h2_completeness` (52), with a scriptable loopback peer. It grants a spent window back
    only after the client has stopped at it, and grants the two windows unevenly, so
    neither can stand in for the other. Its rows:
    - settings validation; HPACK decode copies; one write per frame; frame-read bounds
      (canary allocator); preface `ENABLE_PUSH`;
    - flow control both ways; CONTINUATION; the header-list limit; the decode table
      across an arena reset; the peer's `HEADER_TABLE_SIZE`;
    - padded / priority HEADERS and `PUSH_PROMISE`;
    - retirement on timeout and on GOAWAY, and the pool-flagged close;
    - latency; heap growth.
- **Before the fix:** every new row failed on 1.13.5's code for the reason it targets,
  as measured above. Two are new-design guards with no 1.13.5 failure: the HPACK decode
  copies (1.13.5 never freed an entry) and the session-key copy.
- **Mutations, 24, each caught:**
  - **Flow control:**
    - no connection `WINDOW_UPDATE`; no stream `WINDOW_UPDATE`;
    - the body sender ignoring the connection window (3 frames past it); ignoring the
      stream window (6).
  - **Headers:** no CONTINUATION split; no header-list check; the peer's
    `HEADER_TABLE_SIZE` back on the decoder; no settings validation.
  - **HPACK:** decode outputs not copied; table entries not copied.
  - **Lifecycle:**
    - no retirement; no request timeouts;
    - the take dropping without closing; GOAWAY not retired by the exchange.
  - **Frames:** no `TCP_NODELAY`; two writes per frame; an exact payload buffer; no
    read-size limit.
  - **Padding and push:** padding not stripped; `PUSH_PROMISE` ignored; `ENABLE_PUSH`
    not sent.
  - **Elsewhere:** the session key not copied; the redirect digest not recomputed; the
    `_auto` driver not wired to the hop helper.
- **The first drafts were redone before they were kept:**
  - **Window violations:** the peer granted a window the moment it was spent, with both
    windows equal, so a client ignoring either was not caught.
  - **GOAWAY:** the retirement row called the pool's take before checking the close, so
    the take's close hid a missing one. The row now waits for EOF first.
  - **Test-fixture faults:**
    - the test peer ended a request at a HEADERS frame's END_STREAM before its
      CONTINUATION frames;
    - the peer allocated on the global heap the heap row measured;
    - in before-runs, the peer's own decode table hit the very arena bug under test.
- **Live, against `one.one.one.one`** (a scratch probe, not kept): five pooled `_auto` GETs
  over native TLS and h2, as above.
- **Stability:** the alloc suite passed 6 runs of 6.
- **3,287 assertions** (1,066 / 1,691 / 466 / 63 / 1), 9/9 fuzz. `fmt` is clean, and lint's
  one warning is the long table line in `src/http/h2/huffman.cyr`.
- **Windows under wine:** all four suites pass (1,053 / 1,691 / 465 / 63). Only the
  SOCK_SEQPACKET row skips; the threaded h2 rows run.
- **aarch64 under qemu:** all four suites pass (1,066 / 1,691 / 466 / 63).
- **The full Linux gate, on 6.7.16:**
  - Builds: the `CYRIUS_DCE=1` smoke, native (1,220,368 B) and libssl (819,832 B), and the
    aarch64, Windows and AGNOS cross-builds; the Windows smoke runs under wine.
  - Live gates: all seven pass.
  - CI scripts: the whole-surface link check (922 fns: 26 new, all private, and one
    renamed; control refused) and the programs sweep (35 programs) pass. The security scans pass.
  - `cyrius deps --verify`: 82 verified.
  - dist: all five bundles regenerated and idempotent; the sidecars change as listed
    above.
- Not yet re-vendored into a cyrius release.

## [1.13.5] — 2026-10-22

**The TLS session cache is safe under concurrent opens: a mutex guards it, and the TLS open
installs a cached session under that mutex.** Through 1.13.4 every open with the cache
enabled shared one process-wide map with no lock. No pin change (6.7.16), no new public
verb. Sixth patch on the 1.13.x line.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`.

**Visible to a consumer:**
- **With `sandhi_session_cache_enable(1)`, threads may open TLS connections at once.** On
  the native backend no session is ever stored, so there only the hit and miss counters
  raced. On the deprecated libssl backend the map itself did.
- **A consumer calling `sandhi_session_cache_lookup` itself:** under threads, the pointer it
  returns stays valid only until another thread stores over or evicts that key. The verb's
  comment now says so. sandhi's own TLS open no longer calls it.
- **0-RTT (libssl only) waits on the ctx having taken the cached session.** Before, the open
  wrote early data whenever the lookup found a session, even one `tls_set_session` refused.
- **`dist/sandhi-tls.deps` and `dist/sandhi-server.deps` gain `sync`** (13 and 18 leaves).
  The other three sidecars list the same leaves in a new order.

### Fixed

- **tls_policy/session_cache: concurrent TLS opens shared the cache's map with no lock.**
  Found at 1.13.1 (roadmap 1.13.x). With the cache enabled, every TLS open looks up, stores
  and evicts in one process-wide map and bumps its counters.
  - **Measured by the new row, before the fix** (three runs; four threads):
    - **Each thread on its own 64 keys, 40 rounds:** 2 – 4 lookups missed an entry their
      own thread had just stored, 238 – 277 of 10,240 hits went uncounted, and the map held
      246 – 255 entries for 256 keys.
    - **A cap of 32 and a new key every store:** the cache ended 6,672 – 6,950 entries over
      its cap. The eviction count disagreed with the keys stored by −229 to +48, and 8 – 22
      lookups went uncounted.
    - **What that can mean on libssl,** where each entry holds a real `SSL_SESSION`: an
      entry lost without an eviction never frees its session, and one evicted twice frees
      it twice.
  - **The open also used a session it did not own.** `sandhi_session_cache_lookup` returned
    a session the cache still owned, and the open installed it only after the call returned.
    Another thread's store over that key, or an eviction, could free the session in between.
    libssl only; found by reading, not reproduced.
  - **The fix:** a `lib/sync.cyr` mutex, held for each public verb's map, entry and counter
    work.
    - **First use:** `_sandhi_session_cache_mutex` makes the mutex and publishes it by a
      CAS, so two first users cannot lock rival mutexes. Each unlock releases the mutex its
      lock returned.
    - **Keys** are built before the lock is taken. The disabled path is still one load and a
      return, with no lock.
    - **The TLS open installs the cached session under the lock**
      (`_sandhi_session_cache_install`) and gets it back only when `tls_set_session`
      succeeds. From then on the ctx holds its own reference.
    - **Unlocked by design:** the counter getters and the max-size / max-age setters, each
      one word.
- **tls_policy/session_cache: a store whose map could not grow freed nothing.** Found by
  reading while moving the store under the lock. `map_set_a`'s failure was ignored, so the
  new entry and the session the store took ownership of leaked. Both are released now.
  Reachable only through an exhausted global heap, and not tested: the store allocates from
  the global heap, which the suite cannot fail.

### Changed

- **http/conn:** the TLS open calls `_sandhi_session_cache_install` in place of
  `sandhi_session_cache_lookup` followed by `tls_set_session`.
- **Roadmap:**
  - **The session-cache item leaves 1.13.x.**
  - **One item joins the line, ahead of the fuzz-PRNG item:** every cache lookup and store
    builds its key on the global heap and never frees it. Measured: 160 B per call, so with
    the cache on each TLS open keeps about 320 B for the life of the process (since 1.3.1).

### Verification

- **New rows, 12 assertions,** in `alloc/1135/session_cache_threads`:
  - **The cache under threads:** four threads released together, with fake session pointers
    (freeing one is a no-op while libssl is not loaded, as in the older cache rows).
    - **Phase 1:** each thread stores and reads back its own 64 keys for 40 rounds. Every
      lookup must answer its thread's last store and count as a hit, and the map must end
      with one entry per key, each holding its last store. The mutex is forgotten first, so
      the threads also race to make it.
    - **Phase 2:** a cap of 32 and a new key every store. The cache must stay within its
      cap, every key stored must be either held or evicted once, and every lookup must be
      counted once.
  - **The lock from first use:** 200 rounds, each forgetting the mutex and releasing four
    threads into the lock together. Each thread counts itself inside and checks that no
    other thread is.
  - **The install:** a ctx that cannot take the session (0 here, as every native ctx) gets 0
    back. The lookup still counts as a hit, and the entry stays cached.
- **Before the fix:** the cache row failed seven assertions in each run, as measured above.
  The lock and install rows have no 1.13.4 counterpart.
- **Mutations, each caught:**
  - the lookup without the lock: 1 row (23 – 45 hits uncounted);
  - the store without the lock: 6 rows;
  - the install keeping a session its ctx refused: 1 row;
  - the mutex published by a plain store instead of the CAS: 595 – 596 overlaps in 800 first
    uses (three runs). The cache row alone missed this one in all three runs, because only
    a process's first lock can race; the lock row was added for it.
- **The first draft's unlock re-read the global mutex** instead of releasing the one it had
  locked. Under the plain-store mutation, a thread was left waiting on a mutex nobody would
  release, and the row hung. Each unlock now releases the mutex its lock returned.
- **Live, on the deprecated libssl backend** (a scratch probe, not kept): three GETs to
  `one.one.one.one` with the cache on gave one miss and then two hits, each a 200, with one
  entry cached, which on that backend is a real `SSL_SESSION`. A direct install on a fresh
  libssl ctx handed the session back, and its handshake completed.
- **Stability:** the rows passed 6 runs of 6.
- **3,216 assertions** (1,066 / 1,691 / 395 / 63 / 1), 9/9 fuzz. `fmt` is clean, and lint's
  one warning is the long table line in `src/http/h2/huffman.cyr`.
- **Windows under wine:** all four suites pass (1,053 / 1,691 / 395 / 63). The threaded rows
  run there.
- **aarch64 under qemu:** all four suites pass (1,066 / 1,691 / 395 / 63).
- **The full Linux gate, on 6.7.16:**
  - Builds: the `CYRIUS_DCE=1` smoke, native (1,220,256 B) and libssl (819,712 B), and the
    aarch64, Windows and AGNOS cross-builds; the Windows smoke runs under wine.
  - Live gates: all seven pass.
  - CI scripts: the whole-surface link check (897 fns, seven of them new and private;
    control refused) and the programs sweep (35 programs) pass. The security scans pass.
  - `cyrius deps --verify`: 82 verified.
  - dist: all five bundles regenerated and idempotent. Every profile includes the session
    cache, so the change reaches all five; the sidecars change as listed above.
- Not yet re-vendored into a cyrius release.

## [1.13.4] — 2026-10-22

**Pin → cyrius 6.7.16. The HPACK static and Huffman tables are built once, even when
threads make their first h2 request together.** Through 1.13.3 two threads' first use could
build both tables into each other, and every later h2 request in the process decoded through
the damage. No new public verb. Fifth patch on the 1.13.x line.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`. 6.7.16 vendors sandhi 1.13.3.

**Visible to a consumer:**
- **Threads may start h2 traffic at the same moment,** on one pool or on separate ones (the
  1.13.3 guide's advice for parallel h2). The two tables are process-wide, so separate pools
  did not keep threads apart from this race.
- **When the global heap is exhausted, HPACK now fails instead of faulting.**
  `sandhi_hpack_huffman_encoded_len` answers -1 if its table cannot be built, and
  `sandhi_hpack_huffman_encode` then writes nothing; `sandhi_hpack_static_size` answers 0, and
  `sandhi_hpack_lookup` fails. Through 1.13.3 either build dereferenced a null pointer.

### Fixed

- **h2/hpack, h2/huffman: two threads' first use built the process-wide tables into each
  other.** Found at 1.13.1 by reading (roadmap 1.13.x). `_hpack_static_init` and
  `_hpack_huffman_init` wrote straight into the globals and set a "built" flag last:
  - **The static table:** the build stored a new pair of vecs, then pushed 61 entries. A
    second thread's build replaced the vecs mid-fill and both threads pushed into its pair, so
    the table held entries from both, out of order.
  - **The Huffman tables:** both builds inserted into whichever root and code table were
    published last, and the first thread to finish set the flag while the other was still
    filling. A reader could then find codes of length 0 and a tree missing branches.
  - **Either way the damage lasted the life of the process:** every later h2 request, on any
    connection, encoded and decoded through it.
  - **Measured by the new row, before the fix:** four threads released together into first
    use saw a wrong table in 586 – 596 of 600 thread-rounds (three runs). Counted separately,
    the Huffman tables were wrong in 600 and the static table in 592. With two threads, 285 of
    300. The Huffman tables left published after the rounds were wrong in every run.
  - **The fix:** each table is one block, built in locals and published by one store after a
    fence (`_hpack_static_get`, `_hpack_huffman_get`), as 1.13.1 did for the ALPN lists. Two
    threads building at once each fill their own block, and one of them is never used.
    - The static table is now a flat block of 61 (name, value) pairs: 984 B, where the two
      vecs it replaces grew to 1,840.
    - The Huffman tree's root shares one block with the encode table.
- **h2/hpack, h2/huffman: an allocation failure in either build dereferenced a null
  pointer.** Found while making the builds publish once. The two vecs, the tree's root, the
  code table and every tree node were used unchecked.
  - **The fix:** both builders (`_hpack_static_build_a`, `_hpack_huffman_build_a`) answer 0
    at any failure and publish nothing, and the readers fail as listed above.
    `_hpack_string_encode` writes a raw string when the Huffman length is -1.
  - **Reachable only through an exhausted global heap:** the getters always build from
    `default_alloc()`. The builders take an allocator so the suite can fail them.

### Changed

- **Pin → cyrius 6.7.16** (from 6.7.15). `lib/` re-resolved from empty: **82 files**, the
  same set as at 6.7.15.
  - **Deps:** sigil 3.13.12 → **3.13.13**; sakshi **2.5.10** and bayan **1.9.0** unchanged.
    `cyrius.lock` re-resolved (82 rows, 18 of them with a new hash).
  - **The pin needed no source change.** Before the fix, on 6.7.16, all four suites passed,
    both DCE smoke builds linked, and lint, `fmt` and `vet` were clean.
  - **6.7.16 refolds sandhi 1.13.3.**
  - **Toolchain changes in what sandhi composes:**
    - The native TLS servers refuse more malformed ClientHellos: a 1.2 hello whose
      compression methods or extension list does not parse (`decode_error`), a 1.3 hello
      with a partial extension entry, a repeated extension, or a compression other than
      null.
    - Windows: closing a negative descriptor answers -9, and so does every descriptor call
      on an fd above 2 with a low bit set, the socket wrappers included.
    - sigil 3.13.13's run-capture verbs skip a redirect whose fd already is the target.
    - The frontend refuses more shapes (enum members and struct fields need their separator,
      `.field` on a narrow global, among others). sandhi's sources hit none of them.
  - **Inherited, not fixed:** 6.7.16 records **CYRIUS-2026-0037** (P3). The native TLS 1.3
    server checks each ClientHello key share against the supported groups by a linear scan,
    so one 16 KB hello can cost about 24 ms of CPU. sandhi's TLS server accepts through that
    server (`tls_accept_alloc_in`), so a sandhi TLS server is exposed until a cyrius release
    fixes it. 6.7.16 schedules its security audit for 6.7.17.
- **docs:** `docs/architecture/001-hpack-huffman-blob.md` names the new builders and how the
  tables are published.
- **tests:** the 1.13.3 shared-connection row's comment no longer says its lone first
  exchange keeps the threads off this race.
- **Roadmap:** the HPACK / Huffman item leaves 1.13.x. The session cache's lock is next.

### Verification

- **New rows, 10 assertions,** in `alloc/1134/hpack_tables_first_use`:
  - **First use under threads:** 150 rounds, each clearing both tables and releasing four
    threads together. Two build, one of them after a delay that varies by round, so some
    rounds build twice at once. The other two spin on the table pointers and check each table
    the moment it is published. Every thread checks all 61 static entries through the public
    verbs and a Huffman round trip of bytes 1 – 255. The row also checks a single-threaded
    reference first and the tables left published last.
  - **Fail-closed:** under every allocation-failure point from 0 to 519, each builder answers
    0 or a whole table. A whole static block holds all 61 entries. A whole Huffman block has
    every code and length matching a reference, and its tree walks every code to its symbol.
- **Before the fix:** the threaded row failed on 1.13.3's tables, as measured above. The
  fail-closed row has no 1.13.3 counterpart: the old builds took no allocator.
- **Mutations, each caught:**
  - the static table published before it is filled: 149 – 150 of 600 thread-rounds (its
    watcher, every round);
  - the Huffman tables published before they are filled: 450 of 600;
  - a failed tree insert ignored: 512 partial tables;
  - the node allocation unchecked, and the root unchecked: each faults in the fail-closed
    row.
  - Dropping the fence cannot be observed on x86; it stays for aarch64.
- **The row's first draft was too weak, and was redone before it was kept.** It released all
  four threads straight into the build. Every thread built, none read a table mid-fill, and
  the two publish mutations were caught only 8 and 1 times in 600. The watcher threads fixed
  that.
- **Stability:** the row passed 6 runs of 6.
- **3,204 assertions** (1,066 / 1,691 / 383 / 63 / 1), 9/9 fuzz. `fmt` is clean, and lint's
  one warning is the long table line in `src/http/h2/huffman.cyr` (now line 72).
- **Windows under wine:** all four suites pass (1,053 / 1,691 / 383 / 63). The threaded row
  runs there.
- **aarch64 under qemu:** all four suites pass (1,066 / 1,691 / 383 / 63). qemu runs the guest
  on the host's memory ordering, so this does not exercise aarch64's weaker one.
- **The full Linux gate, on 6.7.16:**
  - Builds: the `CYRIUS_DCE=1` smoke, native (1,216,144 B) and libssl (819,696 B), and the
    aarch64, Windows and AGNOS cross-builds; the Windows smoke runs under wine.
  - Live gates: all seven pass.
  - CI scripts: the whole-surface link check (890 fns: nine private fns replace seven;
    control refused) and the programs sweep (35 programs) pass. The security scans pass.
  - `cyrius deps --verify`: 82 verified.
  - dist: all five bundles regenerated and idempotent. The change reaches only `sandhi.cyr`
    (the profiles do not include the h2 modules). `rpc` and `discovery` take the version
    stamp and `SANDHI_VERSION`, `tls` and `server` the stamp. All five `.deps` sidecars are
    unchanged.
- Not yet re-vendored into a cyrius release.

## [1.13.3] — 2026-10-21

**One HTTP/2 connection may be used by several threads at once: each h2 connection owns
a mutex, held for one exchange.** Through 1.13.2 two threads on the same pooled h2
connection broke each other's requests, every time. No pin change (6.7.15), no new public
verb. Fourth patch on the 1.13.x line.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`.

**Visible to a consumer:**
- **A multi-threaded client may share a pool across its h2 traffic.** The pool hands every
  caller for a route the same h2 connection, and the `_auto` dispatch (with the `_retry`
  verbs, which go through it) now runs one exchange at a time on it. Requests on one h2
  connection are serialised, not parallel: a thread that needs parallel h2 requests to one
  route gives each thread its own pool. `docs/guides/connection-pool.md` no longer tells a
  threaded client to keep h2 on one thread.
- **`SANDHI_H2_CONN_STRUCT_SIZE` grows 80 → 88** (`SANDHI_H2_CONN_OFF_MUTEX` at +80). A
  struct built by hand to the old layout is used unlocked, as the pool's 1.13.0 lock does.
- **`sandhi_h2_conn_new` / `_new_a` and `sandhi_hpack_table_new_a` return 0 more often:**
  on any allocation failure, not only the first.

### Fixed

- **h2: two threads on one h2 connection interleaved their exchanges.** Found at 1.13.0
  (roadmap 1.13.x). The stream-id counter, both HPACK tables, the frame writes and the
  response reads all belong to the connection, and `sandhi_h2_response_recv_a` drops frames
  for other streams. So one thread read and discarded the other's answer, frames
  interleaved on the wire, and the counter and tables were updated from two threads.
  - **Measured by the new row, before the fix:** four threads sharing one connection each
    failed their first exchange. The peer saw 5 of 161 requests, and none of the 160
    threaded exchanges came back right.
  - **The fix:** a `lib/sync.cyr` mutex in the h2 connection struct (`_sandhi_h2_conn_lock`
    / `_unlock`). `sandhi_h2_request_a` holds it from the request's send through its
    response read, so the manual verb and every `_auto` path are covered. The roadmap's
    other shape, demultiplexing responses by stream id, would let one connection's
    requests run in parallel. It needs per-stream state the response reader does not have,
    so the lock is the first step the roadmap named.
  - **The lower-level verbs stay unlocked.** A caller composing `sandhi_h2_request_send_a`
    and `sandhi_h2_response_recv_a` on a shared connection keeps the pair on one thread;
    `docs/guides/http2-manual.md` says so.
- **h2: closing the pool's h2 connections raced the threads still using them.**
  `sandhi_http_pool_close_h2_conns` closed each socket with no regard for an exchange in
  flight, and a thread that had taken the connection earlier went on using a closed
  descriptor. Once the number was reused, that thread's next request, with whatever
  credentials its headers carried, **went to the connection that reused it**. The new row
  shows this before the fix.
  - **The fix:** each connection is detached under its own lock, so the close waits for an
    exchange in flight, and its conn slot is cleared. A later exchange on the stale pointer
    fails as `SANDHI_ERR_PROTOCOL` without writing anything. The close itself runs after
    the lock, as the pool's do.
- **h2, hpack: the constructors left partial objects on an allocation failure.**
  `sandhi_h2_conn_new_a` stored its two HPACK table pointers unchecked, and
  `sandhi_hpack_table_new_a` its two vecs. An allocation failure partway through returned a
  live conn whose first header encode or decode dereferenced a null table or vec. This is
  the roadmap standing watch's unguarded-allocation class: the struct allocation one line
  above was checked.
  - **The fix:** both constructors fail closed, as the pool's has since 1.9.13. The new
    mutex is checked the same way.
  - **The h2 promotion now checks the constructor's result.** Before, it passed it straight
    to the preface send. An allocation failure there now closes the TLS connection and
    falls back to HTTP/1.1, as a failed preface does.

### Changed

- **docs:** `docs/guides/connection-pool.md`'s Threading section describes the serialised
  h2 connection and the close. `docs/guides/http2-manual.md` gains "Sharing one h2
  connection between threads".
- **tests:** the `_t_threads_concurrent` comment in `tests/sandhi.tcyr` listed Windows and
  x86 macOS as serial thread backends. Both have real threads (`THREADS_CONCURRENT = 1`), so
  the comment now names only agnos and cx.
- **Roadmap:**
  - **The shared-h2-connection item leaves 1.13.x.**
  - **Five items found during it join the line,** ahead of the fuzz-PRNG item, which stays
    last:
    - **h2 exchanges grow the global heap, arena or not.** Measured: 42,992 B over ten
      GETs on a reset arena, about 4.3 KB an exchange. The frame I/O and the encoder's
      HPACK adds go through bare (global-heap) verbs. The encoder table also keeps
      pointers into each request's arena.
    - **Frame reads write a NUL one byte past their buffer:** `sandhi_conn_recv_all`
      terminates at `buf[len]` and the buffers are allocated exactly `len`.
    - **A failed exchange leaves its conn pooled mid-stream,** so the next exchange,
      possibly another thread's, skips that stream's frames and its HPACK decoder drifts.
      Found by reading.
    - **A conn evicted for GOAWAY is never closed.** Found by reading.
    - **Each h2 frame goes out as two writes with no `TCP_NODELAY`,** so Nagle and delayed
      ACK cost about 80 ms an exchange over loopback (measured).

### Verification

- **New rows, 17 assertions,** in `alloc/1133/h2_conn_shared_by_threads`:
  - **The shared connection:** a loopback pair, and a peer thread that decodes each
    request's HPACK block with its own table and answers on that stream with the request's
    `:path` as the body. After one lone exchange (which also builds the process-wide HPACK
    tables before threads can race them, a separate roadmap item), four threads each send
    40 GETs of their own paths on one h2 connection. Every answer must be the thread's own,
    the peer must see all 161 requests, and stream ids must reach the wire strictly
    increasing.
  - **The struct:** 88 bytes, with a mutex.
  - **Fail-closed:** under every allocation-failure point from 0 to 23, neither
    constructor returns a partial object, and both eventually build.
  - **The close:** the conn slot is cleared, and a request on the stale pointer fails as
    `SANDHI_ERR_PROTOCOL`. The row reopens a pair so the closed descriptor's number is
    reused, and checks that the new connection received nothing (skipped where the number
    is not reused).
- **Before the fix,** seven assertions failed:
  - the four threads each failed their first exchange, and the peer saw 5 of 161 requests;
  - 4 partial tables and 10 partial conns;
  - the stale request wrote into the connection that reused the descriptor.
  The struct-size row was the eighth failure. The mutex-slot assertion passed only because
  it read past the old 80-byte struct.
- **Mutations, each caught:**
  - no lock in `sandhi_h2_request_a`: 3 rows;
  - the lock released before the response read: 3 rows;
  - the close not clearing the conn slot: 2 rows, on Linux and under wine;
  - no `dec` table check: 1 row;
  - no vec check in the table constructor: 2 rows.
  Dropping the `enc` check is equivalent under the failing allocator, which then fails the
  `dec` allocation too; the check stays as a guard.
- **Stability:** the row passed 6 runs of 6, plus 3 stress runs at 8 threads × 200
  exchanges.
- **The test pair sets `TCP_NODELAY`.** Without it the 161 exchanges took about 13 s on
  Nagle and delayed ACK, and with it the whole suite runs in 1.8 s. The send path's two
  writes per frame are a roadmap item, not something this row should wait on.
- **Windows (wine) found one defect in the first draft.** Windows reuses socket handle
  values, so the close row's write-check ran there, and it read with `sys_read`. A file read
  on a Winsock handle ignores `SO_RCVTIMEO`, so it blocked forever. It reads through
  `sandhi_conn_recv` now, and the close mutation fails under wine as on Linux.
- **3,194 assertions** (1,066 / 1,691 / 373 / 63 / 1), 9/9 fuzz. `fmt` is clean, and lint's
  one warning is the pre-existing long table line in `src/http/h2/huffman.cyr`.
- **Windows under wine:** all four suites pass (1,053 / 1,691 / 373 / 63). Windows has real
  threads, so the shared-connection row runs there.
- **aarch64 under qemu:** all four suites pass (1,066 / 1,691 / 373 / 63).
- **The full Linux gate:**
  - Builds: the `CYRIUS_DCE=1` smoke, native and libssl, and the aarch64, Windows and
    AGNOS cross-builds; the Windows smoke runs under wine.
  - Live gates: all seven pass.
  - CI scripts: the whole-surface link check (888 fns, two of them new and private;
    control refused) and the programs sweep (35 programs) pass.
  - dist: all five bundles regenerated and idempotent. The change reaches only
    `sandhi.cyr` (the profiles do not include the h2 modules); the other four take the
    version stamp. All five `.deps` sidecars are unchanged.
- Not yet re-vendored into a cyrius release.

## [1.13.2] — 2026-10-21

**Pin → cyrius 6.7.15. A server's request framing no longer allocates on the global heap.**
Closes sit's 2026-10-20 filing (roadmap 1.13.x). Through 1.13.1 every request with a body
kept 16 B of the no-free global heap, for the life of the process. No public surface
change. Third patch on the 1.13.x line.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`. **sit filed it, so note: moving sit's pin to
cyrius 6.7.15 is not enough.** 6.7.15 vendors sandhi 1.13.1. The fix arrives with the first
cyrius release that vendors 1.13.2.

**Visible to a consumer:**
- **A long-running server's heap stays flat on requests with a body.** All five serve entry
  points benefit, plain and TLS.
- **`sandhi_server_content_length` allocates nothing**, so a handler can call it per
  request. `sandhi_server_find_header` still copies onto the global heap (its contract), and
  `docs/guides/server.md` now points per-request callers to `_find_header_a`.

### Fixed

- **server: the framing reads copied header values onto the global heap.** Filed by sit,
  whose `sit serve` parses `Content-Length` over its own request arena but cannot reach the
  accept loop's call. Three verbs read their value through `sandhi_server_find_header`,
  which is `find_header_a(default_alloc(), …)`, and nothing freed the copy:
  - `sandhi_server_content_length`, called by both recv loops (`_recv_request_dl`,
    `_tls_recv_request`) on every request with a body;
  - `sandhi_server_request_has_cl_te_conflict` and `_has_unsupported_te`, which every serve
    path runs on every request (`run_opts`, the async handler, the pool worker, the TLS
    serve).
  - **Measured by the new rows:** 8 B per `content_length` call, 16 B per CL+TE check
    with both headers present, 8 B per TE check. A request with a `Content-Length` body
    kept **16 B**: 8 in the recv loop and 8 for the CL+TE guard's copy. The filing
    estimated 8 B because it counted only the first.
  - **The fix:** a private `_hsv_header_span` finds the value in place (offset and length),
    and the three verbs read it through `_hsv_span_at`, which answers 0 past the end. That 0
    is the NUL the copy ended on, so an embedded NUL still ends the value, and each verb
    answers exactly what it answered over the copy. `sandhi_server_find_header_a` copies
    through the same span. The roadmap also offered an `_a` form. In place needs no new
    verb, and the loops would have nothing better to pass it.
  - **A related gap closed with it:** when the global heap was exhausted, a failed copy read
    as an absent header. The CL+TE guard then answered "no conflict" and the TE guard "no
    Transfer-Encoding", so a smuggling-shaped request could reach the handler. No
    allocation now means no such path.
  - **For sit:** `_serve_content_length` agrees with this verb byte for byte. The new fuzz
    harness checks the in-place reads against the 1.13.1 copies, so sit's differential fuzz
    keeps agreeing. Once a cyrius release vendors 1.13.2, sit can call the verb directly.
- **fuzz, tests: every fuzz harness wrote past a local table.** `var sizes[6]` is 6
  **bytes** (CLAUDE.md, Cyrius conventions), and the harnesses stored six 8-byte words into
  it. That was nine tables across all seven `fuzz/*.fcyr`, among them `hpack.fcyr`'s
  `pats` and `json.fcyr`'s `depths`, plus `tests/alloc.tcyr`'s `rem[1]`.
  - **They tested what they claimed.** Instrumented copies read every table back intact, so
    the writes landed on dead stack.
  - **The fix:** each table is sized in bytes now. A sweep of `src/`, `tests/` and
    `programs/` for a constant offset past a local array's size found no other.

### Added

- **fuzz: `fuzz/server_request.fcyr`**, a differential harness over the server's
  request-header readers. It keeps the 1.13.1 copy-based forms as `_ref_*` and requires
  `content_length`, `has_cl_te_conflict`, `has_unsupported_te` and `find_header_a` (for
  three names) to agree with them.
  - **Inputs:** framing names in mixed case and near misses; values drawn from digits, SP,
    HTAB, CR, NUL, commas and the letters of `chunked`, plus `chunked` / `CHUNKED` /
    `gzip, Chunked` / `chunke`; lines with and without CRLF. 20,000 structured requests,
    each read whole and cut at a random `blen`, plus 2,000 raw buffers and the boundaries:
    about 42,000 inputs in 0.4 s.
  - **Mutations, each caught:** dropping the span's bound (exit 10), treating an embedded
    NUL as malformed (11), dropping the CL+TE case fold (12), skipping the trailing-CR trim
    (15), and a copy one byte short for one name (15).
  - **Two first-draft holes, both fixed before it was kept.** Taking `% k` of the raw LCG
    state, as the older harnesses do, missed the NUL mutation: the low bits have short
    periods, so the draws were too correlated to produce "digits, then NUL". It draws from
    the high bits now. A lowercase-only `chunked` literal missed the case-fold mutation;
    the literal now varies.

### Changed

- **Pin → cyrius 6.7.15** (from 6.7.12). `lib/` re-resolved from empty: **82 files**
  (75 at 6.7.12). The seven new ones are a `lib/unicode/` subtree (casefold, categories,
  normalize) that bayan now includes.
  - **Deps:** bayan 1.6.0 → **1.9.0**; sigil **3.13.12** and sakshi **2.5.10** unchanged.
    `cyrius.lock` re-resolved (82 rows).
  - **The pin needed no source change.** The whole local gate passed on 6.7.15 before the
    fix landed, and `distlib --all` regenerated nothing.
  - **6.7.13 re-vendored sandhi 1.13.1**; 6.7.14 and 6.7.15 carry the same.
  - **Toolchain changes in what sandhi composes:**
    - The native TLS 1.2 client checks the ServerHello more strictly (6.7.14): it refuses
      an extension it did not offer, and an ALPN answer must name a protocol it offered.
      The 1.2 server refuses a ClientHello whose extension block overruns (6.7.15).
    - `sock_send_a` / `sock_recv_a` and `ok_via` / `err_via` are now declared `: Result`.
    - `Str_eq` / `_cat` / `_contains` / `_starts_with` / `_ends_with` now take `Str`
      arguments.
    - `lib/regression.cyr` no longer writes a predictable `/tmp` capture file
      (CYRIUS-2026-0036).
    - sandhi calls none of the retyped fns, and every live gate passes on the stricter
      handshakes.
- **docs:** `docs/guides/server.md` says which header reader copies onto the global heap
  and which reads in place. The README snapshot had stood at 1.10.8 / 6.6.18; it now gives
  the current version, pin and counts.
- **Roadmap:**
  - **The `content_length` item leaves 1.13.x.**
  - **One item joins the end of the line:** the seven older fuzz harnesses draw their
    random bytes as `s % 256` of the raw LCG state. That byte has period 256, and a new
    seed only rotates the same cycle, so every "random" buffer is a rotation of one
    256-byte sequence.

### Verification

- **New rows, 18 assertions,** in `server/framing/no_global_heap`:
  - **zero global-heap growth:** 100 calls of each of the three verbs, and one
    `_recv_request_dl` over a loopback pair reading a request with a body;
  - **parity with the copies:** a value the buffer ends on; one cut by `blen`; SP / HTAB
    padding; an empty value; an embedded NUL; an empty `Transfer-Encoding`; `chunked` in a
    mixed-case list; a TE value cut at `blen`; TE without CL.
- **Before the fix:** the four zero-growth rows failed, with 800, 1,600 and 800 B over the
  100 calls and 8 B in the recv loop. The parity rows passed on both the old and new code.
- **Mutations, each caught:**
  - restoring the copy in `content_length`: 2 rows;
  - restoring it in the CL+TE check: 1 row;
  - restoring it in the TE check: 1 row;
  - dropping the span's bound: 7 rows.
- **3,177 assertions** (1,066 / 1,691 / 356 / 63 / 1), 9/9 fuzz. `fmt` is clean, and lint's
  one warning is the pre-existing long table line in `src/http/h2/huffman.cyr`.
- **Windows under wine:** all four suites pass (1,053 / 1,691 / 356 / 63), every new row
  included.
- **aarch64 under qemu:** all four suites pass (1,066 / 1,691 / 356 / 63).
- **The full Linux gate, on 6.7.15 before the fix and again after it:**
  - Builds: the `CYRIUS_DCE=1` smoke, native (1,211,808 B) and libssl (819,728 B), and the
    aarch64, Windows and AGNOS cross-builds; the Windows smoke runs under wine.
  - Live gates: all seven pass.
  - CI scripts: the whole-surface link check (886 fns, three of them new and private;
    control refused) and the programs sweep (35 programs) pass.
  - `cyrius deps --verify`: 82 verified.
  - dist: all five bundles regenerated and idempotent. The change reaches `sandhi.cyr` and
    `sandhi-server.cyr`; the other three take only the version stamp. All five `.deps`
    sidecars are unchanged.
- Not yet re-vendored into a cyrius release.

## [1.13.1] — 2026-10-15

**The h2 ALPN offer, and the `_auto` dispatch's 0-RTT opt-in and credential digest, live
in each request's own context.** Through 1.13.0 all three were module globals set around a
call, where an open or dispatch on another thread read them. No pin change (6.7.12), no
public surface change. Second patch on the 1.13.x line.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`.

**Visible to a consumer:**
- **Concurrent `_auto` dispatches no longer share state.** That includes the `_retry` verbs,
  which send every attempt through `sandhi_http_request_auto_a`. Their 0-RTT opt-in and
  credential digest no longer leak between threads, and no HTTP/1.1 request offers h2
  because a promotion is running elsewhere.
- **Found while testing, not fixed:** a pooled HTTP/2 connection stalls after about 64 KiB
  of responses. Measured live, it is pre-existing (1.13.0 does the same), and roadmap
  1.13.x item (b) now describes it. `docs/guides/http2-manual.md` carries the caveat and
  the `read_ms` bound.

### Fixed

- **http/conn, h2/dispatch: the h2 ALPN offer was process-wide.** The h2 promotion set
  `_sandhi_alpn_advertise_h2` to 1 around its open and back to 0 after, and the
  connection finalize and `_sandhi_policy_pre_open_a` read it.
  - **An open on another thread in that window offered `h2,http/1.1`** for a caller that
    speaks only HTTP/1.1. A server that picked h2 then received an HTTP/1.1 request.
  - **A promotion's reset could land inside another promotion's open** and withdraw its
    h2 offer.
  - **The fix:** a `SANDHI_REQCTX_OFF_ALPN_H2` slot (`SANDHI_REQCTX_SIZE` 48 → 56, with
    `_sandhi_reqctx_alpn_h2` / `_set_alpn_h2`). The promotion sets it on its own context,
    and both readers read the open's context.
  - **The global stays as the `ctx == 0` fallback** for the public conn-open verbs, like
    the other request globals. `programs/_alpn_runtime_probe.cyr` drives it.
- **http/conn: the two ALPN lists were published torn.** `_sandhi_alpn_init_wire` built
  them into two globals. It published the http/1.1 list, which doubled as the "built"
  check, before it had allocated the h2 one.
  - **An h2 open racing the process's first TLS open** could pass the check and hand the
    TLS layer a null list pointer with a length of 12. Found by reading while lifting the
    flag; not reproduced (the window is the first open of the process).
  - **The fix:** both lists live in one 21-byte buffer (`_sandhi_alpn_wire_get`; the h2
    list at `_sandhi_alpn_h2h11_wire_off`). It is filled completely, fenced with
    `atomic_fence`, and published by one store. Two threads building at once each publish
    a complete buffer.
  - **An allocation failure is now a failed open:** a TLS error on the client, a failed
    pre-open under a policy, a failed handshake on the server. Before, it wrote through a
    null pointer.
- **h2/dispatch: the `_auto` dispatch shared its 0-RTT opt-in and credential digest
  through globals.** `sandhi_http_request_auto_a` set `_sandhi_allow_0rtt` and
  `_sandhi_cred_digest` for the length of the call, restored them after, and each hop's
  context copied them from there. Two `_auto` dispatches on separate threads read each
  other's values:
  - **one request could become eligible for 0-RTT** through another's opt-in;
  - **one could key its TLS session (the 1.3.3 cache key) under another's credentials;**
  - **the restores could leave a dispatch's values behind** in the globals.
  - **The fix:** the entry point builds a seed request context and passes it down.
    `_sandhi_http_auto_follow_a`, `_auto_once_a` and `_try_h2_promote_a` take a trailing
    `seed`, and `_sandhi_reqctx_new_seeded_a` gives each hop, and the promotion, a
    context carrying the seed's two values. No dispatch path writes either global now.
    The 1.10.7 note in the request-context block said only the ALPN flag was still
    shared; it missed these two.
- **h2/dispatch: the h2 promotion keyed its TLS session under no credentials.** Since
  1.10.7 its fresh context had a credential digest of 0; through 1.10.6 it read the global
  the `_auto` entry set. It now carries the dispatch's digest. Only the libssl backend
  with the session cache enabled resumes sessions, so only that setup was affected.

### Changed

- **docs:** `docs/guides/http2-manual.md` said the pooled-h2 branch was dead and that
  redirects and retry were HTTP/1.1-only. All three were stale: the promotion pools h2
  connections, `_auto` follows redirects per hop, and `_retry` goes through `_auto`. The
  section now says so, and lists the stall as its first limitation.
  `docs/guides/connection-pool.md` no longer calls h2 pools uncommon, and points to the
  stall.
- **Roadmap:** the ALPN-flag item leaves 1.13.x. Two items found during this patch join
  it:
  - **the HPACK and Huffman tables' first-use build race** (two threads building at once
    can interleave both builds into one table);
  - **the TLS session cache's unlocked map** (a race on libssl; on native only the
    counters race).
  - **Item (b), flow control,** now states the measured stall, and that the h2 path
    applies no timeout of its own.
  - **The per-hop cred-digest item** names `_sandhi_http_auto_follow_a` too.

### Verification

- **New rows, 39 assertions:**
  - **`client/reqctx_alpn_h2`** (27):
    - the slot and its `ctx == 0` fallback;
    - the policy pre-open's hook list per context, with the global set as a concurrent
      promotion did;
    - the one-buffer wire layout;
    - an end-to-end row: a real ClientHello over a loopback pair that nobody answers
      (the client's 200 ms read times out and the hello is read back from the server
      end). It offers `h2,http/1.1` only when the context says so, and `ctx == 0` still
      follows the global.
  - **`client/reqctx_seeded`** (9): the seed's 0-RTT opt-in and digest are copied, and
    its policy, hook, h2 offer and error are not; `seed == 0` reads the globals.
  - **`alloc/1131/auto_dispatch_leaves_globals`** (3): a resolver hook running
    mid-dispatch sees both globals at 0.
- **Mutations, each caught:**
  - reading the global in the finalize: 2 rows;
  - reading it in the pre-open: 2 rows;
  - the seeded helper dropping the digest: 2 rows;
  - the `_auto` entry writing the globals again: 3 rows.
- **3,159 assertions** (1,048 / 1,691 / 356 / 63 / 1), 8/8 fuzz. `fmt` is clean, and
  lint's one warning is the pre-existing long table line in `src/http/h2/huffman.cyr`.
- **Windows under wine:** all four suites pass (1,035 / 1,691 / 356 / 63). Every new row
  ran there, including the ClientHello row.
- **aarch64 under qemu:** all four suites pass (1,048 / 1,691 / 356 / 63).
- **The full Linux gate:**
  - Builds: the `CYRIUS_DCE=1` smoke, native and libssl, and the Windows, aarch64 and
    AGNOS cross-builds.
  - Live gates: all seven pass.
  - `programs/_alpn_runtime_probe.cyr` against 1.1.1.1: `http/1.1`, then `h2` with the
    global set, then `http/1.1` (the `ctx == 0` path).
  - A throwaway `_auto` probe with a pool: 200, an h2 connection pooled by the promotion,
    and the module flag still 0 after it.
  - CI scripts: the whole-surface link check (883 fns; control refused) and the programs
    sweep (35 programs) pass.
  - dist: all five bundles regenerated and idempotent. **`.deps` sidecars:** all five
    gain `atomic` (`atomic_fence`, in `src/http/conn.cyr`, which every profile includes).
- Not yet re-vendored into a cyrius release.

## [1.13.0] — 2026-10-15

**A client connection pool may be shared across threads: each pool owns a mutex.**
Through 1.12.4 two threads sharing one pool could be handed the same connection, or lose
one. No pin change (6.7.12). Opens the roadmap's 1.13.x line (client concurrency and
HTTP/2 completeness).

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`.

**Visible to a consumer:**
- **A pool is now safe to share across threads** for HTTP/1.1. Before, the route map, its
  idle lists and the idle counter were unguarded.
- **`SANDHI_POOL_STRUCT_SIZE` is 56 (was 48),** with the mutex pointer at the new
  `SANDHI_POOL_OFF_MUTEX` (48). Pools come only from `sandhi_http_pool_new{,_a}`; a
  struct built by hand to the old layout is used unlocked, as before.
- **One HTTP/2 connection is still not safe to use from two threads at once.** The pool
  hands the same h2 connection to every caller for a route (that is the multiplexing),
  and nothing yet serialises two requests on it. The pool guide says so, and it is a new
  1.13.x roadmap item (below).

### Fixed

- **http/pool: concurrent take / put corrupted the pool.** The pool's state (the
  `host:port:tls` map, each route's idle vector, `total_idle`) had no lock. Measured with
  the new row and the lock removed, on three runs of four threads × 5,000 put-then-take
  cycles:
  - 922 to 2,274 connections came out **twice**, so one socket was handed to two requests
    at once;
  - 193 to 370 were **lost**;
  - the idle count went **negative** (−471 to −1,233).
- **The fix:** each pool owns a `lib/sync.cyr` mutex, created by `sandhi_http_pool_new_a`
  (no mutex, no pool: the same fail-closed rule as its two maps).
  - **Held for the map and vector work only** in `_sandhi_pool_take`,
    `_sandhi_pool_put`, `_sandhi_pool_has_idle` and `sandhi_http_pool_close`, and in the
    HTTP/2 helpers `sandhi_http_pool_take_h2`, `_put_h2` and `_close_h2_conns`.
  - **`put` allocates under it:** its idle-conn wrapper comes from the pool's allocator,
    which may be a non-thread-safe arena.
  - **Every close runs after the lock is released:** the conn evicted at the cap, a stale
    conn found by `take`, and every conn torn down by the two close-all calls (collected
    under the lock, closed after). A TLS close sends close_notify and can block.
  - `take` pops one connection per lock hold, so closing a stale one never holds the
    lock.
  - The lock is the stdlib's: a futex on Linux, `__ulock` on macOS, SRWLOCK on Windows,
    and a no-op on agnos and cx, whose threads run serially.

### Changed

- **docs:** `docs/guides/connection-pool.md`'s Threading section said pools were
  single-threaded. It now says what the lock covers, and that an HTTP/2 connection
  shared by threads is not yet safe.
- **Roadmap:** the per-pool mutex leaves the 1.13.x line. A new item joins it: one HTTP/2
  connection used by several threads at once (`sandhi_h2_request_a` on a shared conn).
  Serialise per connection first, or demultiplex by stream id. The maintenance pointer
  moves to 1.13.x.

### Verification

- **New row `http/pool/shared_by_threads`, 6 assertions:** four threads share one pool
  and one route. Each does 5,000 put-then-take cycles with unique hand-built connections
  (no eviction, no staleness), then the pool is drained.
  - Every connection comes out exactly once.
  - Takes plus the drain equal the 20,000 puts, and the idle count ends at 0.
  - It passes on three consecutive runs. Without the lock it fails all six assertions on
    each of three runs (the numbers above).
- **3,120 assertions** (1,012 / 1,691 / 353 / 63 / 1), 8/8 fuzz. `fmt` and lint are clean.
  `tests/alloc.tcyr`'s pool OOM rows pass unchanged (the mutex comes from the global
  allocator, not the pool's).
- **Windows under wine:** all four suites pass with no failure (999 / 1,691 / 353 / 63).
  The shared-pool row ran there on SRWLOCK.
- **aarch64 under qemu:** all four suites pass with no failure (1,012 / 1,691 / 353 / 63).
  The shared-pool row ran there on the futex lock.
- **The full Linux gate:**
  - Builds: the `CYRIUS_DCE=1` smoke builds, native and libssl, and the aarch64
    cross-build.
  - Live gates: all seven pass.
  - CI scripts: the whole-surface link check (880 fns; control refused) and the programs
    sweep (35 programs) pass.
  - dist: all five bundles regenerated and idempotent. **`.deps` sidecars:** the full,
    `rpc` and `discovery` bundles gain `sync` (the three profiles that include
    `src/http/pool.cyr`); `tls` and `server` are unchanged.
- The AGNOS and Windows smoke cross-builds link.
- Not yet re-vendored into a cyrius release.

## [1.12.4] — 2026-10-15

**The client connection's transport is a trait: `sandhi_conn_send`, `_recv` and `_close`
dispatch through `SandhiClientTransport` instead of testing `kind` in each.** No
behaviour change, no public surface change, no pin change (6.7.12). Completes the
roadmap's 1.12.x line.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`.

### Changed

- **http/conn: `SandhiClientTransport`.** Its members are `send(buf, len)`,
  `recv(buf, max)` and `close()`, with two impls over the client record (the same shape
  1.12.3 gave the server):
  - **`SandhiClientPlainConn`:** `sock_send` / `sock_recv` on the raw socket (a failure
    is its negative errno), and close shuts the socket.
  - **`SandhiClientTlsConn`:** `tls_write` (its negative passes through); `tls_read`
    (any failure is -1); close shuts the session, then the socket.
  - The bodies are the old branches, moved unchanged.
- **The transport is formed from `kind` at each call, not stored.** This is where the
  client differs from the server's `SandhiConn`:
  - The client record's layout and size (`SANDHI_CONN_STRUCT_SIZE`, 40, and the
    `SANDHI_CONN_OFF_*` offsets) are public, and records are built by hand: the suites
    do it in six places (five in `sandhi.tcyr`, one in `alloc.tcyr`).
  - So `_sandhi_conn_transport(conn)` reads `kind` and returns the matching
    `dyn SandhiClientTransport`. It is the one place that chooses. The record is
    unchanged, and a hand-built one dispatches exactly like one from `sandhi_conn_open`.
  - Through 1.12.3, `send`, `recv` and `close` each tested `kind` themselves.
- **Roadmap:** the 1.12.x line is complete and its section is removed. Its last item was
  this one; the line was 1.12.0 `loop`, 1.12.1 `const`, 1.12.2 `bool`, and 1.12.3 – 1.12.4
  the transport traits. 1.13.x (client concurrency and HTTP/2 completeness) is next.

### Verification

- **First, a probe:** a fn returning a `dyn` formed from a handle chosen by `kind`, called
  both as `var t: dyn T = f(); t.m()` and as `f().m()`. It builds for native, aarch64,
  Windows (PE) and AGNOS, and returns the expected values natively, under wine, and under
  qemu (aarch64).
- **New group `client/transport`, 10 assertions:**
  - on a hand-built plaintext record over a live loopback pair: exact bytes out through
    `sandhi_conn_send`, a reply in through `sandhi_conn_recv`, and `sandhi_conn_close`
    closing the socket (the peer reads EOF);
  - the null-conn contract (-1, -1, no-op).
  - The existing rows that send and receive on hand-built records pass unchanged.
- **Mutation check:** mapping a plaintext `kind` to the TLS impl fails the send row (got
  -1). The suite then hangs on a later TLS read of a null session until the runner's
  timeout, so it fails rather than passing.
- **The TLS impl** runs end to end in `programs/_server_tls_probe.cyr` (sandhi's own client
  over TLS 1.3) and in the network gates (`_https_native_loop_gate`,
  `_https_policy_threading_gate`, `_policy_runtime_probe`, `_stream_idle_gate`).
- **3,114 assertions** (1,006 / 1,691 / 353 / 63 / 1), 8/8 fuzz. `fmt` and lint are clean.
- **Windows under wine:** all four suites pass with no failure (993 / 1,691 / 353 / 63).
- **aarch64 under qemu:** all four suites pass with no failure (1,006 / 1,691 / 353 / 63).
- **The full Linux gate:**
  - Builds: the `CYRIUS_DCE=1` smoke builds, native and libssl, and the aarch64
    cross-build.
  - Live gates: all seven pass. `_server_tls_probe` [1]–[8] drives sandhi's client over
    TLS through the new impl.
  - CI scripts: the whole-surface link check (878 fns; control refused) and the programs
    sweep (35 programs) pass.
  - dist: all five bundles regenerated and idempotent; the `.deps` sidecars are unchanged.
- The AGNOS and Windows smoke cross-builds link.
- Not yet re-vendored into a cyrius release.

## [1.12.3] — 2026-10-15

**The server's connection transport is a trait: a `SandhiConn` carries a
`dyn SandhiServerTransport`, and the conn-aware write and request read dispatch through
it instead of testing `kind`.** No behaviour change, no pin change (6.7.12). The last
1.12.x item, re-scoped (below).

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`.

**Visible to a consumer:**
- `SANDHI_CONN_SIZE` is 40 (was 24). The record's 24-byte prefix is unchanged: `kind`,
  `handle` and `fd` at `SANDHI_SRVCONN_OFF_*`, read by `sandhi_server_conn_is_tls` /
  `_fd`. The transport follows it.
- **A SandhiConn must come from `sandhi_server_conn_plain{,_a}`** (or the TLS serve loops).
  A record built by hand to the old 24-byte layout has no transport, and writing through
  it now crashes. Nothing in sandhi, its tests or its programs builds one; it was never
  documented.

### Changed

- **server: `SandhiServerTransport`, sandhi's first trait** (cyrius 6.7.0 traits, 6.7.8
  checked `dyn`). Its members are `write(buf, len)` and
  `recv_request(buf, max, deadline_ms)`, with two impls over the same record:
  - **`SandhiServerPlainConn`:** `handle` is the raw fd. `write` loops `sock_send`
    (`_sandhi_server_plain_write_all`). `recv_request` is the deadline-aware plaintext
    read (`_sandhi_server_recv_request_dl`).
  - **`SandhiServerTlsConn`:** `handle` is the `lib/tls.cyr` session. `write` is
    `tls_write`. `recv_request` is the TLS framing loop, moved unchanged into
    `_sandhi_server_tls_recv_request`. The request deadline is already on the session
    (`tls_set_deadline`), so it is not passed on.
  - **How it is wired:** `SandhiServerConnRec` is the record as a struct (the public
    prefix, then the `dyn`). Each constructor sets the transport once, from a handle to
    the same record typed as the transport. `sandhi_server_conn_write` and
    `_sandhi_server_recv_request_c_dl` call through the trait.
  - **What it buys:** the compiler checks both impls against the trait (parameter count,
    types, returns) and builds the dispatch table. Through 1.12.2 the two paths were an
    `if (kind == SANDHI_CONN_TLS)` in each function.
  - `kind` stays in the record, for `sandhi_server_conn_is_tls`.
- **Re-scoped: the 1.12.x traits item.** It named the discovery resolver chain and the
  server handler signatures as the trait seams. Both are public function-pointer
  contracts (`sandhi_resolver_new(&fn, ctx)`; `fn h(ctx, cfd, buf, blen)` called by
  `fncall4`), and a `dyn` cannot be formed from an untyped pointer. So an internal trait
  there would only wrap the same unchecked call. Asked 2026-10-15, the maintainer chose
  the transport seam instead: the server here, the client (`src/http/conn.cyr`) as 1.12.4.
  Trait-typed resolver and handler signatures stay a 2.0 item.
- **Roadmap:** the traits item becomes 1.12.4 (the client transport). The 2.0 item
  "trait-typed public signatures" says what it would mean for a consumer.

### Verification

- **First, a probe:** the exact pattern (a trait, two impls over one record layout, a
  struct with a `dyn` field, forming from a handle, calling through `rec.transport.m()`)
  builds for native, aarch64, Windows (PE) and AGNOS. It returns the expected values
  natively, under wine, and as the aarch64 binary under qemu.
- **New group `server/transport`, 15 assertions:**
  - the record's size and its public prefix, for both constructors;
  - exact bytes written through the trait on a live loopback socket;
  - a whole request read back through it.
- **Mutation check:** pointing the plaintext constructor at the TLS impl crashes the suite
  (`tls_write` reads the fd as a session), so it fails rather than passing.
- **The TLS impl** runs end to end in `programs/_server_tls_probe.cyr`: every HTTPS row
  handshakes, reads its request and writes its response through it. [1]–[8] all pass,
  including [8]'s zero heap growth over 41 requests: the 40-byte record rides the
  per-connection arena.
- **3,104 assertions** (996 / 1,691 / 353 / 63 / 1), 8/8 fuzz. `fmt` and lint are clean.
- **Windows under wine:** all four suites pass with no failure (983 / 1,691 / 353 / 63).
- **aarch64 under qemu (new):** the four suites, built with `cyrius build --aarch64` and
  run under `qemu-aarch64`, all pass with no failure (996 / 1,691 / 353 / 63). This is the
  first run of sandhi's suites as aarch64 binaries in this repo's checks. Until now CI
  only cross-built smoke for aarch64.
- **The full Linux gate:**
  - Builds: the `CYRIUS_DCE=1` smoke builds, native and libssl, and the aarch64
    cross-build.
  - Live gates: all seven pass.
  - CI scripts: the whole-surface link check (877 fns: the new TLS read, and the impl
    methods linked through their vtables; control refused) and the programs sweep (35
    programs) pass.
  - dist: all five bundles regenerated and idempotent; the `.deps` sidecars are unchanged.
- The AGNOS and Windows smoke cross-builds link.
- Not yet re-vendored into a cyrius release.

## [1.12.2] — 2026-10-15

**Private `: bool` predicates: the 36 underscore-prefixed yes/no functions return
`bool`.** No behaviour change, no public surface change, no pin change (6.7.12). The third
item of the roadmap's 1.12.x line.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`. A `bool` is an 8-byte word holding 0 or 1
and reads as that integer everywhere, so every caller (`== 1`, `!= 0`, arithmetic, an
`i64` parameter) behaves as before.

### Changed

- **36 private predicates in 14 files become `: bool`.** Each `return 0;` / `return 1;`
  in them is `return false;` / `return true;`; their other returns were already
  comparisons.
  - **What `bool` adds:** the compiler now checks every return of these functions. A
    literal `0` or `1`, a bare integer, or a tail call to a non-bool function is refused by
    name, so one of them can no longer quietly start returning a count or an error code.
  - **The set:**
    - comparisons: `_sandhi_streq_ci`, `_sandhi_hdr_ieq`, `_hsv_iceq`, `_h2_streq_ci`,
      `_sandhi_resp_streq_ci`, `_sandhi_url_sceq`, `_sandhi_rpc_bytes_eq`,
      `_sandhi_server_cstr_eq`, `_sandhi_resolve_name_eq{,_a}`;
    - `_is_` / `_has_` tests: `_sandhi_is_redirect`, `_sandhi_req_is_head`,
      `_sandhi_resp_is_chunked`, `_sandhi_fp_is_hex`, `_sandhi_url_is_https_downgrade`,
      `_sandhi_method_is_replay_safe`, `_sandhi_client_user_header_is_reserved`,
      `_sandhi_pool_has_idle`, `_sandhi_hdr_has_unsafe_byte`, `_sandhi_sse_value_has_nul`,
      `_h2_is_pseudo`, `_h2_header_is_forbidden`, `_h2_te_value_is_trailers`;
    - other yes/no answers: `_sandhi_url_safe`, `_sandhi_url_same_authority`,
      `_sandhi_rpc_url_under_base`, `_sandhi_resp_trailer_forbidden`,
      `_sandhi_retry_should_retry`, `_sandhi_sse_line_empty`, `_h2_hbuf_fits`,
      `_sandhi_check_spki{,_a}` (the SPKI pin matches), `_sandhi_server_stop_requested`,
      `_sandhi_server_accept_polls`, `_sandhi_server_pool_inline`, and
      `_sandhi_server_wait_request` (read now, or the deadline has passed).
  - **Per file:** `http/client.cyr` 7, `server/mod.cyr` 6, `h2/request.cyr` 4,
    `http/response.cyr` 3, two each in `headers.cyr`, `sse.cyr`, `url.cyr`,
    `net/resolve.cyr`, `rpc/dispatch.cyr` and `tls_policy/apply.cyr`, one each in
    `h2/response.cyr`, `pool.cyr`, `retry.cyr` and `tls_policy/fingerprint.cyr`.
  - **How they were found:** a script read every private fn in `[lib].modules` and kept
    those whose every return is `0`, `1` or a comparison and that answer both ways, plus
    the two `_a` wrappers that only tail-call one of them. A name sweep (`_is_`, `_has_`,
    `eq`, `_should_`, `_fits`, `_safe`, `_empty`, …) found no predicate the shape test had
    missed. The five it flagged are actions or constructors.
- **Kept as `i64`: `_sandhi_apply_hook`.** It returns 0 or 1, but it is a
  `tls_connect_with_ctx_hook` callback reporting a status with the opposite sense (0 = ok,
  1 = failed), under a contract `lib/tls.cyr` owns. It is not a predicate.
- **Public predicates are untouched.** `sandhi_*_is_*` / `_has_*` change kind, which is a
  2.0 item.
- **Roadmap:** the private-`bool` item leaves the 1.12.x line. Left on it: traits at the
  resolver and handler seams.

### Verification

- **3,089 assertions** (981 / 1,691 / 353 / 63 / 1), unchanged. The rows that assert
  `== 1` / `== 0` on these functions pass unchanged, which is the "a bool reads as 0 / 1"
  contract. 8/8 fuzz. Every edited file is `fmt`- and lint-clean.
- **Windows under wine:** all four suites pass with no failure (968 / 1,691 / 353 / 63).
  The AGNOS and Windows smoke cross-builds link.
- **Binary size:** the non-DCE smoke binary is the same size as at 1.12.1 (2,004,984
  bytes). `bool` changes what the compiler checks, not the code.
- **The full Linux gate:**
  - Builds: the `CYRIUS_DCE=1` smoke builds, native and libssl, and the aarch64
    cross-build.
  - Live gates: all seven pass.
  - CI scripts: the whole-surface link check (876 fns, control refused) and the programs
    sweep (35 programs) pass.
  - dist: all five bundles regenerated (same line counts) and idempotent; the `.deps`
    sidecars are unchanged.
- Not yet re-vendored into a cyrius release.

## [1.12.1] — 2026-10-15

**Private `const`: the 72 underscore-prefixed integer knobs that nothing ever writes are
`const`.** No behaviour change, no public surface change, no pin change (6.7.12). The
second item of the roadmap's 1.12.x line.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`. These names are private by convention.
Reading one still works. Writing one, or taking `&NAME`, now fails to compile; nothing in
sandhi, its tests or its programs does either.

### Changed

- **72 private integer knobs, 86 declarations in 17 files, become `const`** (more
  declarations than names because of the per-target `#ifdef` arms).
  - **What a `const` changes:** it has no storage (every use is its value, folded like an
    enum constant), and a write or `&NAME` is refused by name. A stray assignment to an
    errno or a buffer cap is now a compile error, not a silent change.
  - **The set:**
    - error and sentinel codes: the HPACK, h2 frame, chunk-size and non-blocking-connect
      returns;
    - the per-target socket and errno numbers: `_SANDHI_EAGAIN`, the full
      `_SANDHI_ERRNO_*` set with its Windows, macOS and Linux arms,
      `_SANDHI_SO_RCVTIMEO` / `_SNDTIMEO`, `_SANDHI_SIGPIPE`;
    - buffer caps and read chunks: client, stream, download, h2, resolver;
    - the DNS record types and hop bounds;
    - the mDNS port, TTL and timeouts;
    - h2 request static-table indices and default peer settings;
    - struct sizes;
    - the ALPN wire lengths.
  - **Per file:** `src/server/mod.cyr` 23, `src/http/conn.cyr` 11, `h2/request.cyr` 7,
    `net/resolve.cyr` 7, `h2/hpack.cyr` 6, `h2/frame.cyr` 5, `discovery/local.cyr` 5,
    `http/stream.cyr` 5, `http/download.cyr` 4, `h2/conn.cyr` 3, two each in
    `http/response.cyr`, `h2/response.cyr` and `rpc/dispatch.cyr`, one each in
    `http/client.cyr`, `http/sse.cyr`, `h2/huffman.cyr` and `tls_policy/apply.cyr`.
  - **How they were chosen:** a script read every top-level `var _…` in `[lib].modules`.
    It took those with a constant integer initialiser that nothing writes or
    address-takes, across `src/`, `tests/`, `programs/` and `fuzz/` (not just `src/`, so a
    test that pokes a knob keeps it a `var`). None carried a type annotation, which a
    `const` cannot take. No other file declares a global of the same name; one top-level
    name is a const or a global, never both.
- **Kept as `var`, by design:**
  - **48 that are real mutable state:** the lazy-built HPACK and Huffman tables, the
    session-cache map and counters, the prof timestamps, the trace switch, the resolver
    and TLS hooks, the per-request arena slot, the pooled loops' published caps, and the
    1.11.0 spawn-limit test seam.
  - **3 strings:** `_SANDHI_H2_PREFACE`, `_SANDHI_WD_ELEMENT_KEY` and
    `_hpack_huffman_blob`. A string `const` is its literal at every use, while these hold
    one copy. The Huffman blob in particular is one literal by design
    (architecture/001's fixup budget). They are not knobs, which this item was about.
- **Roadmap:** the private-`const` item leaves the 1.12.x line. Public consts stay a 2.0
  item (`HTTP_OK` and friends share their names with `lib/http.cyr`'s vars).

### Verification

- **First, a probe:** a `const` defined in nested `#ifdef CYRIUS_TARGET_WIN` /
  `CYRIUS_TARGET_MACOS` arms builds for native, aarch64, Windows (PE) and AGNOS, and each
  picks its own target's value (native, and Windows under wine).
- **3,089 assertions** (981 / 1,691 / 353 / 63 / 1), unchanged; 8/8 fuzz. Every edited
  file is `fmt`-clean, and lint-clean apart from the allowlisted Huffman blob line in
  `h2/huffman.cyr` (CI skips that file).
- **Windows under wine:** all four suites pass with no failure (968 / 1,691 / 353 / 63).
  That includes the rows that pin the Windows `_SANDHI_ERRNO_*` codes, now read from a
  `const` arm.
- The AGNOS and Windows smoke cross-builds link. The smoke binary is 576 bytes smaller:
  the consts take no storage.
- **The full Linux gate:**
  - Builds: the `CYRIUS_DCE=1` smoke builds, native and libssl, and the aarch64
    cross-build.
  - Live gates: all seven pass.
  - CI scripts: the whole-surface link check (876 fns, control refused) and the programs
    sweep (35 programs) pass.
  - dist: all five bundles regenerated (`var` → `const` keeps each line) and idempotent;
    the `.deps` sidecars are unchanged.
- Not yet re-vendored into a cyrius release.

## [1.12.0] — 2026-10-15

**The `loop` / `break` sweep: every `while (1 == 1)` loop in `src/` is a `loop`, and the
flag-driven loops that emulated `break` use `break`.** No behaviour change, no public
surface change, no pin change (6.7.12). Opens the roadmap's 1.12.x line (cyrius 6.7.x
language adoption).

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`. The bundles now use `loop`, which every
cyrius that vendors them supports (cyrius 6.7.5 added it).

### Changed

- **All 20 `while (1 == 1)` loops become `loop { … }`.** Twelve are in
  `src/server/mod.cyr` (the serve and accept loops, the pool workers, 1.11.1's start-up
  wait). The rest: two each in `src/http/h2/request.cyr` and `src/net/resolve.cyr`, one
  each in `headers.cyr`, `client.cyr`, `response.cyr` and `stream.cyr`. Mechanical.
  - The 1.9.7 loop that the accept-error policy's comment quotes keeps its old spelling:
    it is history.
- **18 of the 19 flag-driven loops lose their flag.** Each was read for one thing: does
  anything run after the flag is cleared, within that pass through the loop or after the
  loop? Only where nothing does is `break` exact.
  - **The flag was never set** (the loop leaves by `return`): `loop`.
    - `stream.cyr` `_sandhi_stream_decode_chunked_into`.
    - `download.cyr` `_sandhi_dl_stream_chunked_a` and `_sandhi_dl_stream_plain_a`.
    - `pool.cyr` `_sandhi_pool_chunked_complete`.
    - `pool.cyr` `_sandhi_pool_take`'s `picked`: its condition is now just
      `vec_len(v) > 0`.
  - **The flag was the last thing a pass did:** `break`.
    - The host and path scans in `url.cyr`.
    - The HPACK integer decoder in `h2/hpack.cyr`.
    - The buffered chunk decoder in `response.cyr`.
    - `sandhi_conn_recv_all_deadline` in `conn.cyr`.
    - The redirect loop of `sandhi_http_download_sink_headers_a`.
    - `pool.cyr` `_sandhi_http_recv_framed`.
    - `run_async`'s accept drain in `server/mod.cyr`. Its trailing
      `batch >= max_conns` check only set the flag again.
  - **The three chunk-size hex scans** (`stream.cyr`, `response.cyr`, `pool.cyr`):
    `break`. Each ran its size cap once more after clearing the flag. On that pass the
    size had not changed since the previous pass checked it (it starts at 0), so
    skipping that check is exact.
  - **The SSE body loop** (`stream.cyr`): `break` at each of its five exits. The two
    `going == 1` guards that sheltered the rest of the pass are gone, since nothing after
    an exit runs now.
  - **`server/mod.cyr`'s `Transfer-Encoding: chunked` matcher** keeps `matched` as its
    answer and stops at the first mismatch.
- **Kept: `h2/response.cyr`'s frame loop** (`while (stream_complete == 0 && fail_kind ==
  SANDHI_OK)`). That is a two-flag state machine, not break emulation: `fail_kind` is the
  function's result after the loop, and later steps of a pass check it. Breaking out
  would mean restructuring it, which is not this sweep.
- **Roadmap:** the 1.11.x section is removed. All four of its items shipped 1.11.0 –
  1.11.3, and 1.11.3's first real-Windows CI run passed all four suites on
  `windows-2025`. The `loop` sweep leaves the 1.12.x line, and the maintenance pointer
  moves to 1.12.x.

### Verification

- **First, a probe:** `loop`, `break` and a `return` placed after a break-less `loop` build
  cleanly for native, aarch64, Windows (PE) and AGNOS, and run correctly (native, and
  Windows under wine).
- **3,089 assertions** (981 / 1,691 / 353 / 63 / 1), unchanged. 8/8 fuzz: the URL,
  chunked-response, HPACK and SSE parsers all changed. Every edited file is `fmt`- and
  lint-clean.
- **Windows under wine:** all four suites pass with no failure (968 / 1,691 / 353 / 63).
- **The full Linux gate:**
  - Builds: the `CYRIUS_DCE=1` smoke builds, native and libssl, and the aarch64
    cross-build.
  - Live gates: all seven pass. The stream idle gate runs the converted SSE body loop over
    TLS; `_server_tls_probe` [1]–[8] runs the pooled and single-flight servers.
  - CI scripts: the whole-surface link check (876 fns, control refused) and the programs
    sweep (35 programs) pass.
  - dist: all five bundles regenerated and idempotent, and the `.deps` sidecars are
    unchanged. Every bundle shrinks a little as the flag lines go (full 16,680 lines).
- Not yet re-vendored into a cyrius release.

## [1.11.3] — 2026-10-15

**The suite is portable to Windows, and CI runs all four suites on a real Windows host.**
This was meant to ship in 1.11.2 with the two CI gates, and did not. No library change and
no pin change (6.7.12). It completes the roadmap's 1.11.x line.

### Added

- **CI: a Windows job.** Two jobs in `ci.yml`, so `release.yml` (which reuses it) gates on
  them too:
  - **`windows-build`** (ubuntu-26.04) installs the pinned cyrius, cross-builds the four
    suites with `cyrius build --win` (the toolchain's PE backend, `cycc_win`), and uploads
    the four `.exe` files.
  - **`windows`** (`windows-2025`) downloads them and runs each from the checkout root.
    Each binary exits with its failure count, so any failed assertion fails its step. The
    cyrius toolchain does not run on Windows hosts; this needs only the binaries.
  - It is sandhi's hosted counterpart to cyrius's own self-hosted Windows gate (cass),
    where the suites were last run by hand at 1.10.9.

### Fixed

- **tests: the harness rows that failed on real Windows.** At 1.10.9, cass passed
  `sandhi.tcyr` at 870 of 883 rows. The 13 failures were the harness, not the library:
  - **A `/dev/null` fd** opened with a raw Linux `syscall(2, …)`, used as the write sink
    by `test_server_conn_seam`, `test_server_dispatch_c`,
    `test_server_dispatch_c_a_is_arena_backed`, `test_router_dispatch` and
    `test_server_req_arena`. Windows has no `/dev/null`, and its sockets are not file
    handles. The new helper `_t_sock_pair` gives each of them a connected loopback TCP
    pair, closed at the end of the row. The pool's fake connection
    (`_test_pool_fake_conn`) uses an unconnected socket.
  - **`sys_read` on a socket** in the canned test server behind the client framing rows:
    now `sock_recv`.
  - **A `/tmp` path** in `test_download_fd_sink`: now `_t_sandhi_dl_sink.tmp` in the
    working directory, removed by the row (and listed in `.gitignore` in case a run is
    killed).
  - **The `VERSION` row** reads `./VERSION`, so it needs the run directory to be the
    checkout root. The CI job runs from there.
- **tests: the two "live peer" rows now run on Windows.** `oneshot_verbs_live_peer` and
  `chunked_verbs_live_peer` read the exact wire bytes over an AF_UNIX `socketpair`, which
  Windows lacks, so they skipped there. They use `_t_sock_pair` and `sock_recv` now.
  - The three closed-peer rows and the SIGPIPE row stay on `socketpair`. They depend on a
    write to a closed AF_UNIX peer failing at once, which TCP does not promise on the
    first write, so they still skip on Windows.

### Changed

- **CLAUDE.md:** the Closeout Pass names the macOS and Windows CI jobs, and how to
  reproduce the Windows run with wine.
- **Roadmap:** the Windows item leaves the 1.11.x line, which is then complete. The line
  stays open for what the first real-Windows CI run reports.

### Verification

- **Linux, the full gate:**
  - **3,089 assertions** (981 / 1,691 / 353 / 63 / 1), 8/8 fuzz. lint, fmt (the edited
    suite included) and vet are clean.
  - **Builds:** the `CYRIUS_DCE=1` smoke builds, native and libssl, and the aarch64
    cross-build.
  - **CI scripts:** the whole-surface link check passes (876 fns, control refused).
  - **Live gates:** all seven pass.
  - **dist:** all five bundles regenerated (version stamp only); the `.deps` sidecars are
    unchanged.
- **Windows under wine** (the four suites built with `cyrius build --win`, run from the
  checkout root), all with no failure: `sandhi` 968 of 968, `h2` 1,691, `alloc` 353, `rpc`
  63. Through 1.11.2 the `sandhi` suite there was 959 of 962. Wine passed cass's 13 rows
  even before these changes (it maps `/tmp` and serves `sys_read` on sockets), so it
  cannot show those fixes.
- **Not yet run on real Windows.** The first real-Windows run is the new CI job's first
  run, on the next push.
- **The workflows:**
  - `actionlint` 1.7.12 is clean apart from one finding: its built-in label list predates
    `ubuntu-26.04` (GA per `actions/runner-images`). With that label declared, it reports
    nothing.
  - The `windows-build` steps (deps, the four PE builds) were run locally.

## [1.11.2] — 2026-10-15

**CI: two new gates (every program builds; every sandhi function links), and the
workflows move to ubuntu-26.04, macos-26 and the current major of each action.** No library
change and no pin change (6.7.12). The third item of the roadmap's 1.11.x line.

### Added

- **CI: `scripts/programs-compile-check.sh`, a compile-only sweep over
  `programs/*.cyr`.** CI built smoke and the seven live gates; the other 27 programs (the
  probes, the dynlib experiments, the 7-arg repro) were built only by hand. At 1.10.0 nine
  of them had not compiled since `src/obs/prof.cyr` landed at 1.2.5.
  - **What fails it:** a program that does not build, or one that builds with an
    "undefined function" warning (an include list that no longer covers what the program
    reaches). Other warnings are printed without failing, so an unrelated toolchain
    warning does not block every change.
  - **Measured:** all 35 programs build with no warning at all, in about two minutes.
  - **Mutation check:** dropping `dns-probe.cyr`'s `include "src/obs/prof.cyr"` (the 1.10.0
    rot) fails it.
- **CI: `scripts/surface-link-check.sh`, the whole-surface link check.** `smoke.cyr`
  references one sandhi fn, so its link proves little: DCE drops whatever smoke does not
  reach, and a fn that calls an undefined stub fails the link only when something reaches
  it. The script promotes the one-off 1.10.0 probe to a gate:
  - It takes `&fn` of every top-level `fn` in `[lib].modules` (876 today, public and
    private), in chunks of 100, and links the probe under `CYRIUS_DCE=1`. All 876 link.
  - **Negative control:** the same probe plus a call to a function that does not exist
    must be refused as a reachable undefined function, or the check proved nothing. It is.
  - **Mutation check:** a private fn calling an undefined stub, which nothing reaches,
    still lets smoke build. The check fails on it, naming the stub.
  - It refuses to run if a `fn` is ever defined inside an `#if` / `#ifdef` / `#ifndef`
    block (none is today), rather than reference a fn this target may not compile.
  - `CYRIUS_DCE_VERBOSE` cannot stand in for that scan: it lists only the fns DCE removed,
    and every fn reachable from an address-taken one (a pooled worker, the ALPN hook) counts
    as live. Found by the first draft, whose sanity check refused to pass with 647 of 876
    listed.
  - Both run in the Linux build job, before the suites, and locally from the repo root.
    Generated files go in `build/`, which is gitignored.

### Changed

- **CI runners:** the build, security and docs jobs and both release jobs move from
  `ubuntu-latest` (24.04) to **`ubuntu-26.04`**, GA on the hosted runners; `ubuntu-latest`
  itself moves there in November 2026.
- **CI: the macOS job moves from `macos-14` to `macos-26` (arm64).** Not part of the ask:
  `macos-14` is marked deprecated on the hosted runners
  ([runner-images#13518](https://github.com/actions/runner-images/issues/13518)), so the job
  would have stopped running. `macos-26` is the current arm64 image (`macos-latest`).
- **Actions, to the current major of each** (checked against each repo's latest release on
  2026-10-15; every major tag resolves):

  | Action | Was | Now |
  |---|---|---|
  | `actions/checkout` | v4 | **v7** (7.0.1) |
  | `actions/upload-artifact` | v4 | **v7** (7.0.2) |
  | `actions/download-artifact` | v4 | **v8** (8.0.2) |
  | `softprops/action-gh-release` | v2 | **v3** (3.0.3) |

  - All four now run on Node 24, which the hosted runners have.
  - None of their breaking changes touches these workflows. `download-artifact` v5
    changed the path of a single artifact downloaded *by ID*; `release.yml` downloads by
    name. Its v8 fails on a hash mismatch, which is the desired behaviour. `checkout` v7
    refuses fork PRs under `pull_request_target` / `workflow_run`, triggers these
    workflows do not use.
- **CI: "Verify ELF magic" uses `od` (coreutils) instead of `xxd`.** The ubuntu-26.04
  image does not list `xxd` (vim-common) among its packages. The new check passes on the
  smoke binary and fails on a non-ELF file.
- **CLAUDE.md:** the two scripts join the Quick Start and the Closeout Pass.
- **Roadmap:** both CI items leave the 1.11.x line. Left on it: the portable Windows
  harness rows and a Windows CI leg.

### Verification

- Both scripts pass locally, and each fails on its mutation (above).
- **The rest of the gate**, unchanged:
  - **3,089 assertions** (981 / 1,691 / 353 / 63 / 1), 8/8 fuzz; lint, fmt and vet clean.
  - **Builds:** the `CYRIUS_DCE=1` smoke builds, native and libssl, and the aarch64
    cross-build.
  - **Live gates:** all seven pass.
  - **dist:** all five bundles regenerated (version stamp only); the `.deps` sidecars are
    unchanged.
- **The workflows** parse as YAML. Every `uses:` major tag exists upstream. The new runner
  labels are listed as GA in `actions/runner-images`. The workflows themselves have not
  run on GitHub yet: they run on the next push.

## [1.11.1] — 2026-10-15

**A pooled server waits for its workers to report ready before it accepts. A pool whose
worker threads start but then all exit (out of memory) now fails to start instead of
hanging.** No pin change (6.7.12). The second item of the roadmap's 1.11.x line.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`.

**Behaviour changes a consumer can see:**
- `sandhi_server_run_pooled` / `_run_pooled_tls` return `1` with
  `SANDHI_SERVER_FAIL_ALLOC` when worker threads start but none can allocate its buffers.
  Through 1.11.0 they accepted connections and then hung.
- A pooled server's start now waits until every worker has reported, up to
  `SANDHI_SERVER_POOL_START_MS` (5 s). What it waits for is a thread start and a few
  allocations per worker.
- The degraded-pool WARN counts *ready* workers, and its text changes from 1.11.0's
  `some worker threads did not start` to `worker pool degraded, not every worker
  started` (with `started=<ready>/<max_conns>`). It now also covers workers that started
  and exited. 1.11.0 has not been re-vendored, so no consumer has seen the old text.

### Fixed

- **server: workers that started and then exited still counted as started.** 1.11.0
  counted `thread_create` successes. A worker that cannot allocate its request buffer,
  reject arena or request arena exits at start-up (and logs a WARN since 1.11.0), so a
  pool whose workers all exited that way accepted into a channel nothing read and parked
  in `chan_send`, the hang 1.11.0 fixed for failed spawns.
  - **The handshake:** each worker gets its own 8-byte start-up slot, pending until the
    worker stores READY (its allocations done) or FAILED (it is about to exit). The
    accept thread marks FAILED itself for a spawn that failed.
    - It then waits, polling every 1 ms, until no slot is pending or
      `SANDHI_SERVER_POOL_START_MS` passes. A worker still pending at the bound counts as
      not ready: if it starts later it serves, or finds the channel closed and exits.
    - Each slot has a single writer, and an aligned 8-byte store is single-copy atomic on
      every target, so this takes no lock and no `lib/atomic.cyr` (the stop flag's
      reasoning).
  - **The decision**, on ready workers rather than spawns:
    - none ready: the start fails with `THREAD` if no thread could be created, `ALLOC` if
      threads started but none could allocate;
    - fewer than `max_conns`: it serves and logs the degraded WARN;
    - all ready: no change.
  - **Ordering:** a worker that exits logs its WARN before it reports FAILED, so the
    warning is written before a failed start returns. A first draft reported first; the
    suite's mutation run showed the warning could then land after the caller had moved
    on.
  - **Rows** (`server/pool_startup`, +9 assertions):
    - **`test_server_pool_workers_exit_fails`** sets a 4 GiB `max_request`. That is past
      the stdlib's 2 GiB `ALLOC_MAX` on every target, so each worker's buffer
      allocation fails for real; no test seam is involved.
    - Both pooled loops return 1 and record ALLOC with errno 0. Each worker logs its
      exit (2 + 2), no degraded warning is logged, and the listen sockets are closed.
    - The 1.11.0 rows (no thread; 1 of 3; 2 of 4) pass unchanged on the new path.
  - **Mutation check:** counting spawns instead of ready reports (1.11.0's behaviour)
    fails six rows, and the loops return 0 from their pre-set stop flag instead of
    hanging.
  - **Windows:** the suite built for Windows passes under wine, 959 of 962. The 3
    failures are the known `test_server_conn_seam` `/dev/null` harness rows. Not yet run
    on cass.

### Changed

- **server: the pooled worker arguments grow by the start-up slot:** 32 → 40 bytes
  (plaintext), 64 → 72 (TLS). They are private and allocated per start.
- **docs:** `docs/guides/server.md` describes the start-up wait and which step a failed
  start records.
- **Roadmap:** the start-up handshake leaves the 1.11.x line. Next on it: the portable
  Windows harness rows and a Windows CI leg.

### Verification

- **3,089 assertions** (981 / 1,691 / 353 / 63 / 1) on Linux, green on three
  consecutive runs; 8/8 fuzz. lint, fmt and vet are clean.
- **Builds:** the `CYRIUS_DCE=1` smoke builds, native and libssl. The aarch64, AGNOS and
  Windows (PE) cross-builds link. The Windows suite was run under wine (see Fixed).
- **Live gates:** all seven pass. `_server_tls_probe` [1]–[8] starts the TLS pool through
  the handshake on four real workers, with no warning logged.
- **dist:** all five bundles regenerated, and `cyrius distlib --check` is idempotent. The
  `.deps` sidecars are unchanged. `server` and the full bundle carry the change; `tls`,
  `rpc` and `discovery` take only the version stamp.
- Not yet re-vendored into a cyrius release.

## [1.11.0] — 2026-10-15

**The pooled servers check that their worker threads started. A pool that starts none
fails, and one that starts only some serves on those and logs a degraded-performance
warning.** No pin change (6.7.12). The first item of the roadmap's 1.11.x line.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`.

**Behaviour changes a consumer can see:**
- `sandhi_server_run_pooled` / `_run_pooled_tls` return `1` with the new step
  `SANDHI_SERVER_FAIL_THREAD` when no worker thread starts. Through 1.10.11 they
  accepted connections and then hung.
- **sandhi now writes to the log in two cases.** Through 1.10.11 the server module wrote
  nothing outside the opt-in trace spans. Both new messages are WARNs through sakshi, so
  they go wherever the program points sakshi (stderr by default; WARN is on at the
  default INFO level):
  - `sandhi server: worker pool degraded, some worker threads did not start
    started=<n>/<max_conns>`, once, when a pooled loop starts fewer workers than asked;
  - `sandhi server: a pooled worker exited at start-up (allocation failed); the pool is
    short`, once per worker that exits that way.
- `dist/sandhi-server.deps` gains `sakshi` and `fmt`: the server profile now logs through
  sakshi and formats the count with `fmt_int_buf`. The full bundle already needed both.

### Fixed

- **server: the pooled loops ignored `thread_create`'s result.** `thread_create` answers
  0 when the stack mapping or the clone is refused (a pids limit such as a container's
  `pids.max`, or memory). A short pool served with less parallelism than `max_conns`
  asked for, and nothing said so. A pool with no worker accepted connections into a
  handoff channel nothing read, then parked in `chan_send` with `backlog` connections
  accepted and never answered.
  - **The policy** (decided 2026-10-15): a pool that starts no worker fails its start,
    with the handoff channel and listen socket closed. A pool that starts some workers
    keeps serving on them and logs the degraded warning above. It does not fail: fewer
    workers is slower, not broken.
  - **New step `SANDHI_SERVER_FAIL_THREAD` (7)** for `sandhi_server_last_failure`, with
    errno 0 because `thread_create` reports none. It is a distinct step rather than
    ALLOC because an operator fixes a thread limit differently from an allocation
    failure.
  - **Workers that exit at start-up log it too.** A pooled worker (plaintext or TLS) that
    cannot allocate its request buffer or arenas exits, as before, and now logs a WARN
    first. The accept thread still counts such a worker as started, so a pool whose
    workers *all* exit that way can still park; that case is on the roadmap's 1.11.x
    line (a start-up handshake).
  - **The test seam:** the workers are spawned through `_sandhi_server_spawn_worker`,
    which `thread_create`s unless the private `_sandhi_server_spawn_limit` (−1 outside
    the suite) has run out. That is how the suite makes a spawn fail.
  - **Rows** (new group `server/pool_startup`, 14 assertions):
    - no worker: both pooled loops return 1, record THREAD with errno 0, and close their
      listen socket;
    - one worker of three: the plaintext pool answers a real request with 200 and logs
      exactly one WARN carrying `started=1/3`, captured through a sakshi emit hook;
    - two of four: the TLS pool starts and logs `started=2/4`.
  - **Mutation checks:** dropping the no-worker check fails four rows (the loops return 0
    from their pre-set stop flag instead of hanging). Dropping the warning fails five.
  - **Windows:** the suite built for Windows passes under wine, 951 of 954. The 3
    failures are the known `test_server_conn_seam` `/dev/null` harness rows. Not yet run
    on cass.

### Changed

- **docs:** `docs/guides/server.md` documents the degraded-pool warning and the THREAD
  step.
- **Roadmap:** the shipped item leaves the 1.11.x line, and one is added: workers that
  start and then exit (the start-up handshake above). Maintenance now lands as patches
  on the open line, 1.11.x.

### Verification

- **3,080 assertions** (972 / 1,691 / 353 / 63 / 1) on Linux, 8/8 fuzz. lint, fmt and vet
  are clean.
- **Builds:** the `CYRIUS_DCE=1` smoke builds, native and libssl. The aarch64, AGNOS and
  Windows (PE) cross-builds link. The Windows suite was run under wine (see Fixed).
- **Live gates:** all seven pass. `_server_tls_probe` [1]–[8] runs the TLS pool on four
  real workers, with no degraded warning.
- **dist:** all five bundles regenerated, and `cyrius distlib --check` is idempotent.
  `server` and the full bundle carry the change; `tls`, `rpc` and `discovery` take only
  the version stamp. Of the sidecars only `-server` changed (above).
- Not yet re-vendored into a cyrius release.

## [1.10.11] — 2026-10-15

**Windows accept errors are classified, so a Windows serve loop whose listener is gone fails
at once instead of backing off for about 48 s. In the docs, `proposals/` replaces
`requests/`, and the roadmap is organized by release line (1.11.x to 2.0.x).** No pin change
(6.7.12).

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`.

**Behaviour changes a consumer can see** (Windows only in practice):
- A serve loop whose listener has been closed or invalidated fails at once, recorded as
  ACCEPT through `sandhi_server_last_failure`. Through 1.10.10 it backed off for about 48 s
  before the give-up bound ended it.
- A connection that is reset or aborted before it is accepted is retried at once instead
  of backed off.

### Fixed

- **server: Windows accept errors fell through to the backoff path.** `lib/net.cyr` folds
  only WSAEWOULDBLOCK onto EAGAIN, so every other accept failure reaches
  `_sandhi_accept_action` as a raw Winsock code. The `_SANDHI_ERRNO_*` set had a macOS arm
  and a Linux arm, and Windows took the Linux numbers. So WSAENOTSOCK, WSAEBADF, WSAEINVAL
  and WSAEOPNOTSUPP backed off instead of failing, and WSAEINTR and WSAECONNABORTED backed
  off instead of retrying. Bounded (the give-up), never a spin. Found at 1.10.10 while
  writing the `server/last_failure` ACCEPT row, which skipped Windows until now.
  - **The fix:** a Windows arm for the errno set. WSAEINTR (10004), WSAECONNABORTED (10053)
    and WSAECONNRESET (10054) retry. WSAEBADF (10009), WSAEINVAL (10022), WSAENOTSOCK
    (10038) and WSAEOPNOTSUPP (10045) are fatal. WSAEMFILE and WSAENOBUFS keep backing off,
    as EMFILE and ENOBUFS do. Winsock has no EPROTO, so its slot holds -1, which no errno
    matches.
  - **New `_SANDHI_ERRNO_ECONNRESET`, retried, on every target** (104 Linux, 54 macOS). It
    is how Winsock reports a peer that reset before accept, which Linux and macOS report as
    ECONNABORTED; their accept does not return it, so nothing changes there in practice.
  - **Rows:**
    - New `test_accept_action_target_codes` pins each target's literal codes. The existing
      rows classify through the vars, so a wrong number in a var passed them.
    - The live ACCEPT row now runs on Windows. Before closing the loop's listener, its
      handler checks with `sys_getsockname` that the predicted handle is bound to the row's
      port and is not the accepted connection. Windows hands out handles, not lowest-free
      fds, so a wrong prediction now fails the row instead of closing something else.
    - It asserts that the recorded errno classifies FATAL on every target, and that it is
      EBADF on Linux and macOS.
  - **Verified under wine**, not yet on real Windows (cass). The suite built with
    `cyrius build --win tests/sandhi.tcyr` passes 938 of 941 under wine; the 3 failures are
    the known `test_server_conn_seam` `/dev/null` harness rows. With the Windows arm deleted,
    11 rows fail, including the live ACCEPT row: the closed listener backed off until the
    row's stop flag returned 0.

### Changed

- **docs: one `proposals/` folder.** `docs/proposals/` and `docs/development/requests/` are
  merged into `docs/development/proposals/`.
  - The four open requests are now proposals, each scheduled on a roadmap line: CONNECT
    proxy, cookie jar, JSON merge patch + JSON-RPC batch, and ALPN extensions.
  - The two shipped proposals (the allocator migration and the fixup-table cap) moved from
    `proposals/done/` to `proposals/archive/`.
  - Links follow in ADR 0003, architecture/001, the `tests/h2.tcyr` and `tests/sandhi.tcyr`
    headers, and CLAUDE.md's docs index.
- **docs: the roadmap is organized by release line.**
  - **1.11.x:** server hardening and Windows parity.
  - **1.12.x:** cyrius 6.7.x language adoption.
  - **1.13.x:** client concurrency and HTTP/2 completeness.
  - **1.14.x and 1.15.x:** the four proposals.
  - **1.16.x:** performance, measured first.
  - **2.0.0:** the breaking major: libssl retirement, public `bool` and `const`. It is
    coordinated with cyrius first, since a breaking sandhi reaches consumers as a breaking
    stdlib re-vendor.
  - Shipped work is removed (the Windows accept item) and the empty sit-adoption batch is
    dropped.
  - "Traits after `dyn`" is no longer blocked: cyrius 6.7.8 shipped checked `dyn`.
  - The four proposals had been held for a consumer ask; on 2026-10-15 the maintainer
    scheduled them. Each is to be built to the narrowest shape its known use needs.

### Verification

- **3,066 assertions** (958 / 1,691 / 353 / 63 / 1) on Linux, 8/8 fuzz. lint, fmt and vet
  are clean.
- **Builds:** the `CYRIUS_DCE=1` smoke builds, native and libssl. The aarch64, AGNOS and
  Windows (PE) cross-builds link. The Windows suite was run under wine (see Fixed).
- **Live gates:** all seven pass, including `_server_tls_probe` [1]–[8] and the EMFILE
  accept gate.
- **dist:** all five bundles regenerated, and `cyrius distlib --check` is idempotent. The
  `.deps` sidecars are unchanged. `server` and the full bundle carry the change; `tls`, `rpc`
  and `discovery` take only the version stamp.
- Not yet re-vendored into a cyrius release.

## [1.10.10] — 2026-10-15

**Pin → cyrius 6.7.12. A serve entry point that fails now says why, and a failed bind or
listen no longer leaks the listen socket.** Closes bote 3.4.0's filing
([`issues/archive/2026-10-15-bote-server-run-failures-return-bare-1.md`](docs/development/issues/archive/2026-10-15-bote-server-run-failures-return-bare-1.md)).

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`. **bote filed it, so note: moving bote's pin to
cyrius 6.7.12 is not enough.** 6.7.12 vendors sandhi 1.10.9. The fix arrives with the first
cyrius release that vendors 1.10.10.

**Behaviour changes a consumer can see:**
- `sandhi_server_run_opts` (and so `sandhi_server_run`) and `sandhi_server_run_async` close
  their listen socket when bind or listen fails. Each failed start leaked one fd.
- New `sandhi_server_last_failure(opts, out_step, out_errno)`. The options struct grows
  96 → 112 bytes. The 0 / 1 return contract is unchanged.

### Fixed

- **server: `run_opts` and `run_async` leaked the listen socket on a failed bind or
  listen.** Reported by bote 3.4.0 with a probe. Against a held port, the next fd moved 4 → 9
  over five failed `run_opts` starts and 9 → 14 over five `run_async` ones. `run_pooled`,
  `run_tls` and `run_pooled_tls` already closed it. A supervisor retrying once a second would
  leak 3,600 fds an hour and end in EMFILE everywhere else in the process.
  - **The fix:** both `sock_close(sfd)` before returning. The issue's probe, rebuilt against
    1.10.10, reads 4 → 4 for both and reports BIND / 98.
  - **The row:** `server/last_failure` checks the next fd across three failed starts of
    each of the five entry points, on Linux and macOS (Windows hands out socket handles, not
    the lowest free fd). Dropping either close fails it: 5 → 8 for `run_opts`, 4 → 7 for
    `run_async`.
- **server: the pooled loops left spawned workers parked when a worker argument failed to
  allocate.** `run_pooled` and `run_pooled_tls` returned 1 with the handoff channel still
  open, so the workers already started waited on it for good. They close the channel first
  now, as every other exit from those loops does. Found while reading the issue's sites; no
  consumer report and no row (it needs an allocation to fail partway through the spawn).

### Added

- **server: `sandhi_server_last_failure(opts, out_step, out_errno)`: why a serve entry
  point returned 1.** It returns the step and stores the step and errno through two optional
  8-byte slots. Through 1.10.9 every failure was a bare `1`. The errno from `tcp_socket`,
  `sock_bind` or `sock_listen` sat in a local and was thrown away, so bote could only log
  "socket, bind, listen or accept failed (is the port in use?)".
  - **Steps** (enum `SandhiServerFailStep`): `SANDHI_SERVER_FAIL_NONE`, `_CONFIG` (a TLS
    entry point without certificate and key), `_ALLOC`, `_SOCKET`, `_BIND`, `_LISTEN`,
    `_ACCEPT` (a fatal accept, or the give-up bound). CONFIG and ALLOC carry errno 0.
  - Every `return 1` in the five entry points and the two inline pool paths records one.
    Each entry point resets the record to NONE when it starts, so a loop stopped by its flag
    returns 0 and reads NONE.
  - The errno is the target's own, as `lib/net.cyr` reports it: EADDRINUSE is 98 on Linux, 48
    on macOS and 10048 (WSAEADDRINUSE) on Windows.
  - **Per server handle, not per thread.** The issue proposed a per-thread record and
    allowed a per-handle one. Per-thread storage needs a thread-local block on the calling
    thread, and on Linux the main thread may have none. sigil installs one only under a
    once-guard (3.13.6), and a second installer is how sigil's first-use race happened. So
    the record lives in the options struct the caller passes, and a caller that wants it
    gives each server its own. `sandhi_server_run` passes `opts = 0` and records nothing:
    bote moves to `sandhi_server_run_opts` with a `sandhi_server_options_new()` per
    transport to read it.
  - **Rows** (`server/last_failure`, 50 assertions; the struct-growth row gains two more):
    - the record API on a new struct, a null struct and the recorder;
    - CONFIG from both TLS entry points, including over a stale record;
    - BIND with the errno of a direct bind set up the same way, from all five entry points
      against a held port (the oracle keeps the row free of per-target errno tables);
    - the reset to NONE on the next start;
    - ACCEPT with EBADF, when a handler closes the loop's own listener. This one is Linux
      and macOS only; see the roadmap's new Server section.
  - **Mutation check:** recording nothing at `run_opts`'s fatal accept fails the ACCEPT row.

### Declined

- **A sakshi line at the failing step** (the issue's optional item 3). It would make sandhi
  write to stderr where it writes nothing today, and bote already logs the failure. bote
  needed only the step and errno, which `sandhi_server_last_failure` gives it.

### Changed

- **Pin → cyrius 6.7.12.** `lib/` re-resolved from empty: **75 files**. 74 → 75 because
  bayan 1.6.0 now includes `math`. sigil 3.13.10 → **3.13.12**, sakshi 2.5.7 → **2.5.10**,
  bayan 1.5.12 → **1.6.0**. `cyrius.lock` re-resolved (75 rows, `cyrius deps --verify`
  clean). The pin needed no source change.
  - 6.7.6 through 6.7.12 record nothing for sandhi to adopt.
  - cyrius 6.7.6 re-vendored sandhi 1.10.9.
  - cyrius 6.7.11's sakshi 2.5.10 shrank sakshi's static data, which ended the
    large-static-data advisory that every `include "lib/sandhi.cyr"` printed. No sandhi change.
- **docs:** `docs/guides/server.md` shows how to read `sandhi_server_last_failure`.
- **Roadmap:** a new Server section holds two items found during this work:
  - On Windows, accept errors reach `_sandhi_accept_action` as raw Winsock codes, so
    WSAENOTSOCK and its kin back off for about 48 s instead of failing at once.
  - The pooled loops ignore `thread_create`'s result.

### Verification

- **3,055 assertions** (947 / 1,691 / 353 / 63 / 1), 8/8 fuzz. lint, fmt and vet are clean.
- **Builds:** the `CYRIUS_DCE=1` smoke builds, native and libssl. The aarch64, AGNOS and
  Windows (PE) cross-builds link.
- **dist:** all five bundles regenerated, and `cyrius distlib --check` is idempotent. The
  `.deps` sidecars are unchanged. `server` and the full bundle carry the change; `tls`, `rpc`
  and `discovery` take only the version stamp.
- Not yet re-vendored into a cyrius release.

## [1.10.9] — 2026-10-08

**Pin → cyrius 6.7.5. The pooled servers run on worker threads on macOS and Windows, a stop
flag stops a serving loop on Windows, and `run_async`'s stop-enabled idle wait wakes for a
connection.** Also closes the cyrius 6.6.16 adoption list. Part of the W2 stdlib wave.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`.

**Behaviour changes a consumer can see:**
- On macOS (arm64 and x86_64) and Windows, `sandhi_server_run_pooled` and
  `sandhi_server_run_pooled_tls` serve on `max_conns` worker threads. Through 1.10.8 they
  served each connection on the accept thread there, so one slow client held up every other
  one. agnos keeps the inline path.
- On Windows, a server with a stop flag now stops. The blocking loops (`run_opts`,
  `run_pooled`, `run_tls`, `run_pooled_tls`) never left `accept` to re-read the flag.
- `sandhi_server_run_async` with a stop flag accepts a connection that arrives while it is
  idle at once. It used to sleep out the rest of a 100 ms interval first.

### Fixed

- **server: a stop flag never stopped a blocking serve loop on Windows.** Found by this
  release's first run of the suites on real Windows (cass). Winsock's `accept`, like XNU's,
  ignores the listener's `SO_RCVTIMEO`, which is how the stop flag gets re-read on Linux. So a
  stop-enabled loop parked in `accept` until the next client arrived. On cass five rows hung
  until killed at 30 s: `stop_wakes_blocked_accept`, `accept_surfaces_when_idle`,
  `armed_accept_never_parks`, `request_budget_answers_408` and `pool_serves_in_parallel`. It
  is the Windows twin of the macOS defect 1.10.4 fixed.
  - **The fix:** `_sandhi_server_accept_polls()` names the two targets. On both, a stop-armed
    listener is made non-blocking, and `_sandhi_server_accept` waits for it with the stdlib's
    `fd_wait_ready` for `SANDHI_SERVER_STOP_POLL_MS`. That is WSAPoll on Windows, and on macOS
    the same BSD poll the raw `syscall(7)` made. A timeout reads as EAGAIN, which the
    accept-error policy retries.
  - **Proof:** all five rows pass on cass, and the suites and `_server_tls_probe` [1]–[8] pass
    unchanged on Linux, ecb and ach.
  - **`test_server_armed_accept_hands_out_blocking_fd`** gains a Windows arm. Windows cannot
    read a socket's blocking mode back, so the row checks that an empty read waits out a
    300 ms timeout. On cass a non-blocking accepted socket fails it.

### Changed

- **server: the pooled loops key on `CHAN_BLOCKING`.** `_sandhi_server_pool_inline` tested
  `CYRIUS_TARGET_LINUX && THREADS_CONCURRENT`, because through cyrius 6.6.15 only Linux had a
  channel whose `chan_recv` parks. The stdlib exports that capability as `CHAN_BLOCKING`, set
  on arm64 macOS and Windows since 6.6.16 and on x86_64 macOS since 6.6.19.
  - New row `server/pool_parallel`: connection A sends half a request and holds, then
    connection B sends a whole one. A real pool answers B in under 1 s; the inline path answers
    only after A's 1.5 s budget runs out.
  - With the inline path forced, the row fails on Linux, ecb and ach. With the pool it passes
    on Linux, ecb, ach and cass.
  - `test_server_request_budget_answers_408` passes with the pool path on the same four hosts.
- **server: `run_async`'s stop-enabled idle wait is `async_await_readable_ms`, not a
  sleep.** Since cyrius 6.6.19 every target has the bounded wait: WSAPoll on Windows, BSD poll
  on macOS and the readiness stash on agnos. The stale 1.9.9 comment goes.
  - New row `server/async_idle_wake`: with the interval raised to 2 s, a connection made
    300 ms into the idle wait is answered in under 1 s.
  - With the sleep restored it takes about 1.7 s, and the row fails.
- **server: `_sandhi_server_conn_blocking` is gone.** Since cyrius 6.6.16 `sock_accept`
  returns a blocking socket on macOS and Windows, whatever the listener's mode. On a failed
  reset it closes the socket and returns the error to the accept policy. The
  `armed_accept_hands_out_blocking_fd` row stays, as the contract check on the stdlib.
- **server: the duplicate `var SANDHI_CONN_PLAIN` / `SANDHI_CONN_TLS` is gone.** It repeated
  `src/http/conn.cyr`'s `SandhiConnKind` enum (same values), shadowed it, and would make a
  later `const` of either name a hard error.
- **Comments only:**
  - The SIGPIPE guard's comments state cyrius 6.6.16's premise: a socket write cannot raise
    SIGPIPE. The guard stays, for a handler that writes to a pipe.
  - The ALPN read's comment names the 40-byte tls ctx and the typed `tls_get_alpn_selected`
    read. It described a 24-byte ctx and the pre-.82 raw `SSL*` read.
- **Server TLS gate: probe [8] requires zero heap growth.** It allowed 128 B/request for the
  stdlib's per-accept PEM key decode, which cyrius 6.6.16 made once per process. The
  measurement is now exactly 0, so the old bound would have hidden any regression under 128 B.
  A 48 B/request leak injected into the routed handler fails it (1,920 B over 41 requests).
  `docs/guides/server.md` drops its "use a DER key" advice: PEM and DER both serve at 0 B per
  request.
- **CI: the libssl smoke link proof gates again.** On cyrius 6.7.5 the
  `-D CYRIUS_TLS_LIBSSL` build links, with and without `CYRIUS_DCE`, and runs. From cyrius 6.3.5
  through sandhi 1.10.8 it refused (15 reachable-undefined fns at 6.6.15), so the step ran
  `continue-on-error`. It still retires with the backend at 2.0.
- **cyrius pin 6.6.18 → 6.7.5** (`cyrius.cyml`). `cyrius.lock` was re-resolved by `cyrius deps`
  (74 rows, `deps --verify` clean). `dist/` regenerated byte-identical under the new pin before
  any source change.
- **cyrius security ids renumbered** per cyrius's 2026-10-08 ledger
  (`docs/audit/2026-10-08-security-ledger.md` there). CVE-57 → CYRIUS-2026-0014, CVE-54 →
  CYRIUS-2026-0012, CVE-18 → CYRIUS-2026-0003 and CVE-74 → CYRIUS-2026-0025. CVE-19 was
  withdrawn and is now "the entropy-fallback hardening item". This covers comments, this
  CHANGELOG, `state.md` and a CI step name. curl's CVE-2025-0167 references are unchanged.
- **docs:**
  - **Issues archived:** the libssl DCE issue, the macOS serial-channel and per-accept PEM
    decode issues (both fixed in cyrius 6.6.16), and the 6.6.16 adoption file. The adoption
    file now records each item's disposition. Its offer of an end-to-end libssl resumption
    test is declined, because the libssl backend retires at 2.0.
  - **Roadmap:** the pin line now reads 6.7.5, and the adopted "Recorded by cyrius 6.6.19"
    notes are gone. Batch A is corrected. A new "cyrius 6.7.x language adoption" section
    places the later items: a `loop` sweep, private `const`, bool predicates at 2.0, traits
    after `dyn`, and the Windows suite gap.
- All five dist bundles regenerated. The `.deps` sidecars are unchanged.

### Tests

- **3,003 assertions** (895 / 1,691 / 353 / 63 / 1; sandhi +6). `cyrius fuzz` 8/8. Lint,
  fmt and vet are clean.
- **Live gates:** `_server_tls_probe` [1]–[8] passes on Linux, ecb and ach.
- **Cross-OS:**
  - **ecb (arm64 macOS) and ach (x86_64 macOS):** the four suites pass, using the 6.7.5
    release tarballs in a throwaway `CYRIUS_HOME`.
  - **cass (Windows), the first run there:** the `h2`, `alloc` and `rpc` suites pass.
    `sandhi.tcyr` passes 870 of 883. The 13 failures come from the test harness, not the
    library: a raw `/dev/null` open, a `/tmp` path, the VERSION path, and a canned server
    that reads its socket with `sys_read`. They are placed on the roadmap.

## [1.10.8] — 2026-10-06

**Pin → cyrius 6.6.18; `dist/` regenerated by the 6.6.18 distlib.** No `src/` change beyond
the generated version string.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`.

### Changed

- **cyrius pin 6.6.15 → 6.6.18** (`cyrius.cyml`; `cyrius.lock` re-resolved by `cyrius deps`).
- **`dist/` regenerated with `cyrius distlib --all`.** Under 6.6.18 a `.deps` sidecar names
  exactly the stdlib leaves the compile-verify fixpoint proves the bundle needs; sandhi's
  `[deps] stdlib` (test-only leaves included) no longer reaches it.
  - **`dist/sandhi.deps`, 28 → 18 leaves.**
    - Before: `syscalls alloc fmt io fs str string vec args hashmap process thread fnptr async
      atomic chrono tagged assert regression mmap dynlib fdlopen net http tls ws sakshi sigil`.
    - After: `net tls thread sakshi string chrono alloc vec str hashmap syscalls result sigil
      io fnptr fmt thread_local async`.
    - Dropped: `fs`, `args`, `process`, `atomic`, `tagged`, `assert`, `regression`, `mmap`,
      `dynlib`, `fdlopen`, `http`, `ws`. Newly named: `result`, `thread_local`, which the
      bundle calls but sandhi's `[deps] stdlib` never declared.
  - Profiles: `-tls` 10 → 11, `-server` 13 → 14 (drops `http`; adds `result`,
    `thread_local`), `-rpc` 14 → 15 and `-discovery` 14 → 15 (each adds `result`).
  - **A consumer that relied on sandhi's sidecar to vendor one of the dropped leaves** (for
    example `assert`, or `http` / `ws`) must now declare it in its own `[deps] stdlib`.
- **Every bundle carries a compile-verified `# Requires` block** — one
  `include "lib/<leaf>.cyr"` per sidecar leaf — so `include "dist/sandhi.cyr"` alone
  compiles; so does each profile bundle. A `cyrius deps` consumer is unaffected: include-once
  is keyed on the same paths the auto-prepend uses.

### Tests

- **New `tests/sandhi_raw_include.tcyr`** includes only `lib/assert.cyr` and
  `dist/sandhi.cyr` and asserts on `sandhi_json_build`. CI builds it with `cyrius build
  --no-deps`, because `cyrius test` would prepend `[deps] stdlib` and mask a missing block.
  - Wired into both the Linux and the macOS jobs.
  - Against the 1.10.7 bundle it fails to compile (undefined `AF_INET6`,
    `TLS_BACKEND_*`, `THREADS_CONCURRENT`, …).
- **2,997 assertions green** on the 6.6.18 pin (889 / 1,691 / 353 / 63 / 1); `cyrius fuzz`
  8/8.

## [1.10.7] — 2026-10-04

**The P1 follow-ups the 1.9.12 sweep left, all closed: a fail-open in concurrent TLS policy
enforcement, the TLS session cache crossing policies, the client's framing defects, the
server's missing whole-request deadline, and HTTPS routing growing the heap.** No pin change
(cyrius 6.6.15).

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`.

**Behaviour changes a consumer can see:**
- A server now answers a request that takes longer than 60 s from accept with `408`
  (`sandhi_server_options_request_ms`; 0 restores the old behaviour).
- A buffered response that ends before its declared body is `SANDHI_ERR_PROTOCOL` where it was
  `SANDHI_OK`.
- HEAD, 204 and 304 responses on a keep-alive connection return at once instead of waiting.

### Security

- **tls_policy: concurrent requests ran under each other's TLS policy (fail-open, P1).**
  `_sandhi_policy_pre_open_a` armed the policy hook in two process-wide globals, the
  connection finalize read them during the handshake, and `_sandhi_policy_post_open_a`
  cleared them. 1.6.9 made the buffered client safe for concurrent requests on separate
  threads but left this pair, on the reasoning that no consumer drives the policied path
  concurrently. That reasoning missed the other side: an **unpolicied** request on another
  thread read whatever hook was armed. Measured on loopback (a pooled sandhi TLS server on a
  self-signed fixture, one trust-store thread and three no-policy threads, 60 requests each):
  - no-policy requests accepted the certificate their own default verification rejects in
    **162–167 of 180** runs;
  - a policied request could also run under another thread's trust store or client
    certificate, or lose its own (so a publicly-trusted certificate would have passed a
    private-CA policy);
  - only the SPKI pin check was immune, because it reads its own policy argument.

  The fix:
  - The hook now lives in the per-call request context (`SANDHI_REQCTX_OFF_HOOK_FP` /
    `_HOOK_CTX`), which is 32 → 48 bytes.
  - Every internal open takes a zeroed context of its own (`_sandhi_reqctx_new_a`): the
    buffered dispatch, the SSE stream, the binary download, the h2 auto dispatch and promote
    open, and `sandhi_conn_open_with_policy`.
  - The module globals remain only as the `ctx == 0` fallback of the public conn verbs.
  - `sandhi_conn_open_with_policy` still reports through `sandhi_conn_last_open_err()`.
  - The stream and download opens now carry their own credential digest instead of the
    last one any dispatch left in a global.

  Proof:
  - New check [6] in `programs/_server_tls_probe.cyr` reproduces the measurement: 0 of 90
    wrong accepts, 30 of 30 trust-store requests. With the hook moved back into the globals it
    reports 85 of 90.
  - New row `tls_policy/reqctx_hook` (14 assertions) fails 3 rows under the same mutation.
- **tls_policy: a policied open no longer uses the TLS session cache.** The cache key is
  (host, hook function, credential digest). Every policy shares one hook function, so a
  session made under one policy was offered to the next request to the same host.
  - **Where it bites:** on the deprecated libssl backend, with the cache enabled
    (`sandhi_session_cache_enable(1)`; it is off by default), against a TLS 1.2 server that
    resumes.
  - **Effects, measured against `openssl s_server`:**
    - a request whose trust store should reject the server got `200 [Reused]`;
    - a second mTLS client certificate was reported as the first one's identity;
    - a request with no client certificate was authenticated as the earlier one.
  - **Native:** never resumes, so it was not affected.
  - **The fix:** the connection finalize skips the cache lookup and store whenever a policy
    hook is armed, as policied connections already skip the pool and 0-RTT.
  - **Proof:** new check [7] asserts a policied open with the cache on makes no lookup and
    no store. The 1.10.6 code makes one lookup.
- **server: a whole-request budget (Slowloris).** `idle_ms` bounds each read, so a peer
  sending one byte just inside every read timeout held a serve loop or a pooled worker for
  as long as it liked. The stop flag and the accept-error policy do not cover a connection
  that is progressing.
  - **The option:** new `sandhi_server_options_request_ms(opts, ms)` (default **60000**; 0
    disables), the time from accept to a complete request, the TLS handshake included.
  - **Plaintext loops:** wait for each read with `fd_wait_ready` against the deadline and
    answer `408 Request Timeout` (new sentinel `SANDHI_SERVER_ERR_TIMEOUT`, -4).
  - **TLS loops:** set the deadline on the session with `tls_set_deadline` between
    `tls_accept_alloc_in` and `tls_accept_complete`. It bounds the handshake and every
    request read, and is cleared before the handler writes. A timed-out TLS session has
    failed and is closed without a response.
  - **Unchanged:** the public `sandhi_server_recv_request{,_c}` keep their unbounded
    behaviour.
  - **agnos:** has no poll, so only the TLS half applies there.
  - **Proof:**
    - new rows `server/request_budget` (16 assertions): a silent peer, a peer dribbling a
      byte every 100 ms under a 1 s read timeout, and a pooled server answering 408 end to end;
    - new check [5] in `programs/_server_tls_probe.cyr`: a client dribbling a TLS record one
      byte every 300 ms is dropped at about 1.8 s under a 1.5 s budget, and is never dropped
      with the budget disabled.
    - Mutations: an ignored deadline fails 7 rows; a worker calling the unbounded reader fails 3.

### Fixed

- **http: a response shorter than its Content-Length was `SANDHI_OK`.**
  `_sandhi_http_recv_framed` parsed the framing, then returned the byte count on EOF. The
  response parser's clamp, which cannot tell a short body from a HEAD or 304 response,
  then reported `Content-Length: 100` with 3 body bytes as status 200 with a 3-byte body.
  - EOF before a declared Content-Length or chunked body ends is now
    `_SANDHI_RECV_TRUNCATED`, which both buffered exchanges report as
    `SANDHI_ERR_PROTOCOL`, as the download path has since 1.9.12.
  - The public `sandhi_http_response_parse` still clamps: it parses bytes it is handed and
    cannot know the request method.
- **http: `Connection: close` bodies were cut at their first NUL byte.**
  `_sandhi_http_recv_framed` signalled "must close" by returning `0 - 2` in place of the byte
  count, and both exchanges then re-measured the buffer with `strlen()`. Every binary body on
  a response carrying `Connection: close` was truncated at its first zero byte; that is the
  common case for sandhi's non-pooled requests, which send `Connection: close` themselves.
  Measured 2 of 5 bytes. The flag now goes out through a cell, and the count is kept.
- **http: HEAD, 204 and 304 responses waited for a body that never comes.**
  - **Before:** they completed only when the server closed. On a keep-alive server, the read
    deadline turned a good response into TIMEOUT. Measured 1,500 ms per HEAD against a
    server holding the connection.
  - **Now:** the exchanges tell the framing reader when the request was HEAD
    (`_sandhi_req_is_head`), and HEAD, 204 and 304 complete at the end of the header block
    (RFC 7230 §3.3.3). Measured 1 ms.
  - **Why it ships with the truncation fix:** with truncation detection and without this
    rule, every HEAD would be a false PROTOCOL.
  - **Proof:** new rows `client/framing_live` (20 assertions) against a canned loopback peer.
    The three mutations fail 1, 3 and 5 rows.
- **server: HTTPS routing grew the global heap on every request, and `req_arena` was ignored
  on TLS.**
  - **What was wrong:**
    - `sandhi_router_dispatch_c` took its method / path accessors and its 404/405 writes from
      the no-free global bump;
    - `sandhi_server_router_handler_c` never looked for the per-request arena;
    - `_sandhi_server_pool_tls_worker` never created one, although `run_pooled_tls` has
      resolved the option since 1.9.7.
    - Measured with the documented handler shape: **472 B per request**.
  - **The fix:**
    - new `sandhi_router_dispatch_c_a` (the mirror of `sandhi_router_dispatch_a`);
    - the conn handlers (`_c`, and the plaintext `_cp` adapter) route through
      `sandhi_server_request_arena()`;
    - the pooled TLS worker creates, publishes and rewinds the arena exactly as the
      plaintext worker does.
  - **Result:** 120 B per request remain, all of it the stdlib decoding the PEM server key on
    every accept. That is filed cyrius-side as
    `docs/development/issues/2026-10-04-cyrius-tls-server-pem-key-decoded-per-accept.md`; a
    DER key measures 0.
  - **Proof:**
    - new check [8] in `programs/_server_tls_probe.cyr` asserts the TLS handler sees the arena
      and growth stays within 128 B/request. Without the worker arena it reports 0 and
      471 B/request.
    - New row `server/tls/dispatch_c_arena`: 100 routed and 404 dispatches on an arena grow
      the global heap by 0. With the bare accessors it grows 3,200 B.

- **server: `run_pooled` / `run_pooled_tls` served nothing on macOS.** Found by this
  release's first macOS CI run: `test_server_request_budget_answers_408` was the first
  macOS row that needs a pooled server to answer, and it failed. Reproduced on ecb (arm64,
  cyrius 6.6.15): a complete request to a pooled server went unanswered until the client's
  3 s timeout, whether the server ran in a thread or a forked child, with or without a stop
  flag. The handler was never reached.
  - **Cause (stdlib):** arm64 macOS `thread_create` starts real pthreads, but
    `lib/thread_macos.cyr` keeps the serial channel. Its `chan_recv` answers 0 when empty
    instead of blocking. Every worker read that 0 as "channel closed" and exited at start-up;
    the accept loop kept accepting into a channel nobody read. x86 macOS, Windows and agnos
    (serial threads, serial channel) end the same way.
  - **Fix:** `_sandhi_server_pool_inline()` is 1 on every target but Linux with
    `THREADS_CONCURRENT == 1`, and there the pooled entry points serve each accepted
    connection on the accept thread. The per-connection bodies are extracted
    (`_sandhi_server_pool_serve`, `_sandhi_server_pool_tls_serve`) so the worker loops and the
    inline loops share them. Correct but unparallelised, as the stdlib's own serial backends
    are.
  - **Filed** cyrius-side as
    `docs/development/issues/2026-10-04-cyrius-macos-chan-serial-under-real-threads.md`.
  - **Proof on ecb:**
    - all four suites pass;
    - forcing the old channel handoff reproduces exactly the three CI failures;
    - `programs/_server_tls_probe.cyr` passes [1]–[8] on macOS for the first time.
  - Rows whose peer must run while the test waits (canned server, stream writer, dribbler,
    pooled server) skip when `THREADS_CONCURRENT == 0`. On a serial backend the peer runs
    inside `thread_create` and would finish, or block, before the test starts.

### Changed

- **CI: the TLS gates had been skipping.** `.gitignore`'s `*.pem` rule matched the gates'
  self-signed 127.0.0.1 fixtures (`programs/_tls_fixtures/key.pem`, `cert.pem`). Only
  `cert.der` was ever committed, so in CI these gates hit their "fixtures missing → SKIP"
  branch and never ran:
  - `programs/_server_tls_probe.cyr` (since 1.6.8, including the concurrent-handshake gate);
  - `programs/_stream_idle_gate.cyr` (1.10.5).

  A narrow exception now tracks them; they must be added to the repository for CI to run the
  checks.
- docs:
  - `guides/server.md`: the Slowloris section covers both bounds; the Options section lists
    every option (it described two and called `max_conns` unused) and recommends a DER key.
  - The roadmap drops the "P1 follow-ups from the 1.9.12 sweep" section. It records what the
    investigations found but did not fix:
    - the h2 ALPN-advertise global, still shared (protocol choice only);
    - two libssl-only session-cache quirks (moot at 2.0);
    - an unverified native TLS 1.2 / Ed25519 interop failure.
- All five dist bundles regenerated; the `.deps` sidecars are unchanged.

### Verified

- **2,996 assertions** (889 / 1,691 / 353 / 63; sandhi +51), stable across repeated runs.
- 8/8 fuzz; lint clean; fmt clean.
- `CYRIUS_DCE=1` smoke; aarch64, AGNOS and Windows (PE) builds link.
- Every gate passes, online:
  - `_server_tls_probe` [1]–[8];
  - stream idle, pooled server, accept back-off, SSRF resolver;
  - the live TLS-policy runtime, HTTPS loop, policy-threading and authenticated-download gates.
- macOS arm64 (ecb): the four suites and `_server_tls_probe` [1]–[8] pass.

## [1.10.6] — 2026-10-04

**A client that disconnects no longer kills a sandhi server on macOS; the one-shot response
verbs report their write results.** These are the two server items 1.10.5 left on the roadmap. No pin
change (cyrius 6.6.15).

Post-fold, neither fix reaches a consumer until a cyrius release re-vendors `lib/sandhi.cyr`
from this `dist/sandhi.cyr`.

### Security

- **server: the SIGPIPE guard now covers macOS.** `_sandhi_server_ignore_sigpipe`, which every
  serve loop calls at startup, was sandhi's own raw `rt_sigaction` and a no-op off Linux. On
  macOS a write to a client that had disconnected mid-response raised SIGPIPE and terminated the
  server: the unauthenticated remote DoS 1.6.6 closed on Linux. It now composes the stdlib's
  `signal_ignore` (cyrius 6.4.51): `rt_sigaction` on Linux, BSD `sigaction` on macOS, and a no-op
  on Windows, agnos and cx, which have no SIGPIPE. The raw syscall and its 32-byte struct are
  gone. This also completes 1.10.5's chunked fix on macOS, where a streaming handler could not
  see `-EPIPE` because the signal killed the process first. New row
  `server/sigpipe_guard_closed_peer` puts SIGPIPE back to its default in a forked child, installs
  the guard and writes to a closed peer. The child must survive and see the error, and the
  parent reports a child killed by the signal as a failure instead of the suite dying. Mutation:
  a no-op helper kills the child with signal 13 on Linux. On macOS the proof is the same row on
  CI's `macos-14` job, which fails on the 1.10.5 helper. It was not run on ecb or ach: neither has
  cyrius 6.6.13+ installed, and this change does not install toolchains on them.

### Fixed

- **server: the one-shot response verbs discarded their write results.**
  `sandhi_server_send_status{,_a}`, `sandhi_server_send_response{,_a}` and
  `sandhi_server_send_204{,_a}` returned 0 whatever `sock_send` did, so a short write left a
  response shorter than its own `Content-Length` and nobody was told. This is the defect 1.10.5 fixed for the
  chunked verbs. Each now writes through `sock_send_all` and returns 0, or its negative result:
  `-errno`, or `-1` for an out-of-memory head as before. `send_response` sends no body after a failed
  head. Callers that ignore the result are unaffected; none inside sandhi checks it. New rows
  `server/oneshot_send_results` cover a live peer (0 each, exact wire bytes) and a closed peer
  (negative each, mutation-proven). `tests/alloc.tcyr`'s arena round-trip sent to fd -1 and asserted 0
  because "our impl ignores" the write. It now asserts the reported `EBADF`, distinct from the OOM
  `-1`.

### Changed

- docs: `guides/server.md` documents the one-shot verbs' results and drops the macOS SIGPIPE
  caveat. The roadmap's *Unblocked* section is empty, since both items shipped. Its one-shot entry
  also said each `sock_send` boxed a 16-byte `Result` on the global allocator, which has not been
  true since cyrius 6.6.0 made `Result` a register pair. The archived chunked-verbs issue records
  both follow-ups as done.
- All five dist bundles regenerated. The server change reaches `sandhi.cyr` and `-server`; the
  other three profiles take only the version stamp. The `.deps` sidecars are unchanged.

### Verified

- **2,945 assertions** (838 / 1,691 / 353 / 63; sandhi +9, alloc +1). 8/8 fuzz. Lint clean
  across `src/`; fmt clean; `CYRIUS_DCE=1` smoke; aarch64, AGNOS and Windows (PE) cross-builds
  link. The loopback gates pass: server TLS, pooled server, accept back-off, the SSRF resolver
  and stream idle.

## [1.10.5] — 2026-10-04

**A stream consumer gets a turn while the upstream is silent (hoosh); the chunked stream path
no longer loses an event split across two reads; the chunked-response server verbs report
their write results (agnostic); pin to cyrius 6.6.15.** Toolchain `6.6.11` → `6.6.15`.

Post-fold, none of this reaches a consumer until a cyrius release re-vendors
`lib/sandhi.cyr` from this `dist/sandhi.cyr`. hoosh, agnosai, bote and agnostic filed or
are affected by these fixes, and there is no sandhi pin for them to bump.

### Added

- **http: idle turns on a stream** (issue `2026-09-25-http-stream-no-idle-hook`, hoosh).
  `sandhi_http_options_idle_ms(opts, ms)` and `sandhi_http_options_idle_cb(opts, fp)`, plus
  `sandhi_http_options_get_idle_ms` / `_get_idle_cb`. With both set, `sandhi_http_stream_opts`
  (and so `sandhi_rpc_mcp_stream`) calls `fp(ctx, silent_ms)` each time another `idle_ms` of
  silence passes. `ctx` is the event callback's and `silent_ms` is the time since the last byte
  arrived. Nonzero keeps waiting; `0` stops the stream as a `0` from the event callback does
  (`SANDHI_OK`, `stopped = 1`). Any received byte resets the silence. `read_ms` keeps its
  meaning, the longest silence accepted, and ends the stream with `SANDHI_ERR_TIMEOUT`;
  `total_ms` still bounds the whole stream. Either option at 0 (the default) is the old loop.
  The options struct grows 80 → 96 bytes. hoosh uses it to write `: keep-alive` to its own
  client on remote (TLS) streams, which a proxy's idle timeout otherwise cuts while a reasoning
  model thinks.
  - **The mechanism is a readiness wait, not the filing's shorter SO_RCVTIMEO.** Native TLS
    reports an expired SO_RCVTIMEO as `TLS_ERR_IO` and fails the ctx for good (6.6.13's read
    error table), and a record read cut off mid-record cannot resume, so a timed-out read can
    never be retried on TLS. The body loop instead waits for the socket to become readable with
    `fd_wait_ready` (cyrius 6.6.13: poll, or WSAPoll on Windows) for at most `idle_ms` before
    each read. Nothing is consumed at either layer while it waits, so no read is cut short and
    the libssl bridge is never asked to retry. The loop reads 16384 bytes, a whole maximum-size
    record, so the TLS layer never holds plaintext out of the socket's view. agnos has no poll
    (`fd_wait_ready` answers -38) and reads exactly as before.
  - New gate **`programs/_stream_idle_gate.cyr`** (wired into CI). It forks a pooled sandhi TLS
    server on the Ed25519 fixtures, which sends one event, stays silent and sends a second, and
    streams it with sandhi's own client. Times are in units of `argv(1)` ms: 100 in CI (~11 s), and run once at
    `1000`, the issue's literal figures. Idle 15 s, read 300 s, 40 s silence: turns at 15015 ms
    and 30015 ms, both events over the same TLS ctx, `SANDHI_OK`. Read 20 s: `SANDHI_ERR_TIMEOUT`
    after one turn. Idle 0: no turn, both events. The libssl build of the gate does not link at
    this pin (the open cyrius DCE issue, now 15 symbols).

### Fixed

- **http: the chunked stream path lost an SSE event whose bytes arrived in two reads.**
  `_sandhi_stream_body_loop_a` decoded each pass into a fresh buffer. `sandhi_sse_parse`
  correctly leaves an unterminated event unconsumed (the 1.9.15 fix), but the loop then threw
  those bytes away before the rest arrived. On a `Transfer-Encoding: chunked` stream an event
  split by a read boundary was silently dropped: 0 events, `SANDHI_OK`. That is the symptom
  hoosh measured before 1.9.15 (a tool call's `content_block_start` vanishing), and it was still
  present on chunked streams. Each pass also reserved another `max_response_bytes` (256 KiB by
  default) from an allocator that never frees. The loop now keeps one decode buffer for the
  life of the stream; an event that fills it can never complete and is `SANDHI_ERR_PROTOCOL`, as
  a full body buffer already is on the plain path. `_sandhi_stream_decode_chunked_into` never
  writes past its output buffer's room and leaves the rest for the next pass; it used to drop it
  silently. The download path resets that buffer every pass, so it is unaffected. Found while
  implementing the idle turn.
- **server: the chunked-response verbs discarded every send result** (issue
  `2026-10-03-chunked-response-verbs-discard-send-result`, agnostic; agnosai and bote affected).
  `sandhi_server_send_chunked_start{,_a}`, `sandhi_server_send_chunk` and
  `sandhi_server_send_chunked_end` returned 0 whatever `sock_send` returned. A streaming handler
  could not tell its client had gone (agnosai's crew stream held its loop, subscription and
  connection until the crew finished), and a short write left a length line promising bytes that
  never arrived. Each now writes through `sock_send_all` and returns 0, or its negative result
  (`-EPIPE` for a peer that has gone; `-1` for an out-of-memory head, as before).
  `sandhi_server_send_chunk` stops at the first failed write. Callers that ignore the result are
  unaffected. On macOS the serve loops still do not ignore SIGPIPE, so a write to a closed client
  kills the process before the handler sees `-EPIPE`. The stdlib `signal_ignore` that closes
  this has landed, and the switch is on the roadmap (*Unblocked*).

### Changed

- **Pin 6.6.11 → 6.6.15.** `lib/` re-resolved from empty (`rm -rf lib && cyrius deps`): 73 files
  (`tls_hostid` new), `cyrius.lock` re-locked; sigil 3.13.9, sakshi 2.5.6, bayan 1.5.11. All
  five dist bundles regenerated (`cyrius distlib --all`). The `.deps` sidecars are unchanged. The
  stream change reaches `sandhi.cyr` and `-rpc`; the options change reaches `sandhi.cyr`, `-rpc`
  and `-discovery`; the server change reaches `sandhi.cyr` and `-server`; `-tls` takes only the
  version stamp.
- **`cyrius.cyml` is configuration only.** Its comment prose (project history, module-ordering
  notes, dependency rationale) is removed; that material lives in this CHANGELOG, `state.md` and
  `docs/architecture/`.
- docs: `guides/server.md` "Chunked / streaming" checks each result and stops on a negative one;
  `guides/timeouts.md` documents the idle turn. Both issues archived. The roadmap's *macOS server
  SIGPIPE guard* moves to *Unblocked*, and the one-shot send verbs (`send_response` / `_status` /
  `_204`, which also discard their send results) get an entry there.

### Verified

- **2,935 assertions** (829 / 1,691 / 352 / 63; sandhi +42). Mutation-proven: restoring the
  per-pass decode buffer fails the split-event rows, removing the idle wait fails 10 idle rows,
  dropping the decoder's room cap fails its 4 rows, and restoring the discarded send results fails
  the 3 closed-peer rows. The closed-peer test ignores SIGPIPE through stdlib `signal_ignore`, so
  it also runs on the macOS CI job.
- 8/8 fuzz; lint 0 warnings across `src/`; fmt clean; `CYRIUS_DCE=1` smoke; aarch64, AGNOS and
  Windows (PE) cross-builds link; the dist bundles are idempotent (`cyrius distlib --check`).

## [1.10.4] — 2026-09-30

**Windows never reads a plantable `C:\etc\resolv.conf` (CYRIUS-2026-0014); a stop-enabled
server wakes on macOS; the suites run on macOS in CI; pin to the released cyrius 6.6.11.**
Toolchain `6.6.10` → `6.6.11`. Reported by cyrius 6.6.12 bite 15 (SA11, SA6); re-vendored
into cyrius 6.6.12 as `lib/sandhi.cyr`.

### Security

- **On Windows both resolvers read a drive-relative, plantable resolver file
  (CYRIUS-2026-0014).** `_sandhi_resolve_read_resolv_conf_a` opened `"/etc/resolv.conf"` on
  every target, and both lookups fell back to 8.8.8.8 without one. On Windows a rooted path is
  drive-relative, so that is `C:\etc\resolv.conf`, and any authenticated user may create
  folders at the root of the system drive. A local user could therefore choose the
  nameserver every other user's sandhi lookups went to, `sandhi_http_get` included. Since
  cyrius 6.6.11 gave PE working Winsock UDP, a PE program reached this path end to end. It is
  the class CYRIUS-2026-0012 closed in the stdlib's own `net_resolve_ipv4` at 6.6.11. Now, on
  `CYRIUS_TARGET_WIN`:
  - the A lookup is `net_resolve_ipv4(host)`, i.e. getaddrinfo, which reads the real
    `%SystemRoot%\System32\drivers\etc\hosts` and the adapters' DNS servers;
  - the AAAA lookup answers 0, so the client stays on v4 (the only family PE can dial);
  - the reader returns -1 without opening anything, and 8.8.8.8 is never used.
  The consumer resolve hook (1.9.14) still runs first. Measured on real Windows (cass) with a
  planted `nameserver 127.0.9.7`: 1.10.3 read the planted server, and its lookups of the
  machine's own name and of `localhost` failed against it. 1.10.4 ignores the file, and both
  names resolve through the system resolver. The behaviour is tested in cyrius by
  `tests/tcyr/crossos/sandhi_pe_resolver_no_etc_path.tcyr`, which runs on cass at the cyrius
  release gate. wine cannot show the plant, because it maps a rooted path to the unix root.

### Fixed

- **A stop-enabled server parked in `accept` never woke on macOS.** The four blocking serve
  loops re-read their stop flag because the listen fd carries
  `SANDHI_SERVER_STOP_POLL_MS` of `SO_RCVTIMEO`. XNU's `accept(2)` ignores `SO_RCVTIMEO`, so
  on macOS an idle stop-enabled server slept until a connection arrived and never saw the
  flag. `test_server_stop_wakes_blocked_accept` hung on ecb (arm64) until the runner killed it
  after 300 s, on the first macOS run of the suite ever. The loops now accept through
  `_sandhi_server_accept`. With a flag configured on macOS, it polls the listener for the same
  interval and reports a timeout as `Err(_SANDHI_EAGAIN)`, which is the error the Linux path
  gets and which the accept policy retries. Without a flag, and on every other target, it is
  plain `sock_accept`. New row `test_server_accept_surfaces_when_idle` (4 assertions) needs no
  thread race to fail: with the macOS arm removed it hangs on both ecb and ach (measured,
  killed at 60 s). The threaded test passed on ach (Intel) pre-fix only by luck.
- **The accept that follows that poll could still park on macOS.** poll reporting the
  listener readable does not mean a connection is still queued when `accept` runs: a peer
  that resets in between is dropped from a BSD accept queue, and a blocking accept then
  sleeps until the next client arrives without re-reading the flag. With a flag configured,
  `_sandhi_server_arm_stop_poll` now also makes the listen fd `O_NONBLOCK` on macOS, so that
  accept returns `EAGAIN` (RETRY). A BSD `accept(2)` gives the new socket the listener's
  `O_NONBLOCK`, and every connection handler reads a blocking fd bounded by `SO_RCVTIMEO`, so
  `_sandhi_server_accept` puts the accepted fd back in blocking mode before returning it (a
  failure drops the connection as `ECONNABORTED`, RETRY). Found in cyrius 6.6.12's review of
  bite 15. Two new rows, mutation-proven on ecb and ach:
  `test_server_armed_accept_never_parks` accepts an armed idle listener directly (what the
  race reduces to) and hangs without the `O_NONBLOCK`; `test_server_armed_accept_hands_out_blocking_fd`
  fails its `O_NONBLOCK` row without the clear.

### Changed

- The v6 connect paths still decline on Windows, and their comment is corrected. It claimed
  the PE peer had no socket surface; v4 works through `lib/net.cyr`'s Winsock arms since
  cyrius 6.6.11. v6 needs a public AF_INET6 socket in cyrius `lib/net.cyr`, which is a feature
  rather than a sandhi fix.
- **Pin 6.6.10 → 6.6.11** (the latest released cyrius). `lib/` re-resolved from empty (`rm -rf
  lib && cyrius deps`: 72 files, `cyrius.lock` re-locked). All five dist bundles regenerated
  (`cyrius distlib --all`); the `.deps` sidecars are unchanged. The resolver change reaches
  `sandhi.cyr`, `-rpc` and `-discovery`; the server change reaches `sandhi.cyr` and `-server`;
  `-tls` takes the conn.cyr comment and the version stamp.

### Added

- **CI: `Test (macOS arm64)`**, a `macos-14` job. It installs the pinned cyrius with the
  canonical installer and runs the four suites (`sandhi`, `h2`, `alloc`, `rpc`). Through
  1.10.3 they ran on Linux only. There is no hosted Intel job: GitHub retired `macos-13`, and
  cyrius gates Intel macOS on a self-hosted machine because hosted Intel jobs sat queued. At
  this release the four files were run on ecb (arm64) and ach (Intel) with the 6.6.11 release
  tarballs, and both are green. `release.yml` reuses `ci.yml`, so the job also gates a
  release.
- **CI: `Windows never reads POSIX resolver config (CYRIUS-2026-0014)`**, a structural row in the
  security job. Every `"/etc/..."` literal and every 8.8.8.8 fallback in `src/` must sit
  inside an `#ifndef CYRIUS_TARGET_WIN` region. Against 1.10.3's `resolve.cyr` it names all
  three sites.

## [1.10.3] — 2026-09-29

**The DNS TXID fails closed when getrandom fails (cyrius's entropy-fallback hardening item),
and the pin to the released cyrius 6.6.10.** Toolchain `6.6.9` → `6.6.10`. Reported by cyrius 6.6.11 bite 14; re-vendored
into cyrius 6.6.11 as `lib/sandhi.cyr`.

### Security

- **A failed getrandom fell back to a clock-derived DNS TXID.** When `sys_getrandom` returned
  fewer than 2 bytes, `_sandhi_resolve_random_u16` returned `(clock_now_ns() ^ (ns >> 16)) &
  0xFFFF` and both resolvers sent the query with it. A TXID an off-path attacker can estimate
  from the query time re-opens the Kaminsky cache-poisoning window the TXID exists to close.
  cyrius's entropy-fallback hardening fix (2026-06-11) changed this to fail closed, but only
  in cyrius's vendored `lib/sandhi.cyr`; the next re-vendor from this repo brought the clock fallback back, and it
  has shipped in every sandhi release and every cyrius fold since. The fix is now here, at the
  source: the helper returns -1 on a short or failed read, and `sandhi_resolve_ipv4[_a]`
  returns -1 / `sandhi_resolve_ipv6[_a]` returns 0 **before** reading `/etc/resolv.conf`,
  allocating or opening a socket. On every supported target getrandom yields real entropy, so
  this arm runs only on a genuine CSPRNG failure — where refusing the lookup is the right
  answer. No public signature changes.

### Changed

- The TXID mapping is split into `_sandhi_resolve_txid_from(n, buf)` and the two lookups into
  `_sandhi_resolve_ipv4_query_a` / `_sandhi_resolve_ipv6_query_a(a, host, txid)`, so the
  failure arm is testable without forcing the kernel CSPRNG to fail. The public `_impl_a`
  entry points keep their signatures and delegate.
- **Pin 6.6.9 → 6.6.10** (the latest released cyrius). `lib/` re-resolved from empty (`rm -rf
  lib && cyrius deps`: 72 files). All five dist bundles regenerated (`cyrius distlib --all`;
  a second pass is byte-identical, `--check` clean); the `.deps` sidecars are unchanged. The
  resolver change reaches `sandhi.cyr`, `-rpc` and `-discovery`; `-tls` and `-server` take
  only the version stamp.

### Added

- `test_alloc_batch5_resolve_txid_fail_closed` (10 assertions): the TXID mapping refuses 0-,
  1- and -errno-byte reads, and both query paths refuse a missing TXID with an arena that
  stays at 0 bytes. Each of the three guards was mutation-checked (put the clock fallback
  back, or drop either caller guard): the test fails every time. **2,883 assertions** (777 /
  1,691 / 352 / 63), `cyrius fuzz` 8/8.

## [1.10.2] — 2026-09-28

**A stale agnos comment, and the pin to the released cyrius 6.6.9.** Toolchain `6.6.6` → `6.6.9`.
No behaviour change. Reported by cyrius 6.6.10 bite 13 (its stale-agnos-notes sweep); NOT
re-vendored into cyrius this release.

### Changed

- **`src/server/mod.cyr`'s agnos note on the listen fd was false.** It said inbound TCP was "agnos
  Phase B — `sock_listen` already returns Err above, so this fn bails before the cooperative accept
  loop". cyrius has wired `sock_bind` / `sock_listen` / `sock_accept` to agnos's #56/#57 since
  v6.2.22, so an agnos listener is real; the comment now says why no fcntl is needed there
  (sock_accept#57 is itself non-blocking). Comment only — the five dist bundles change by that
  comment and the version string.
- **Pin 6.6.6 → 6.6.9** (the latest released cyrius). `lib/` re-resolved from empty (`rm -rf lib &&
  cyrius deps`: 72 files). 6.6.9's `cyrius distlib` writes leaner `.deps` sidecars — the leaves
  reached only through sigil's own graph (`sigil`'s `sys` / `random` / `fdlopen` / `dynlib`,
  `process`, `fnptr`) are no longer listed per profile, and `sandhi-tls.deps` gains `syscalls`;
  `cyrius distlib --all` is idempotent (a second pass is byte-identical) and `--check` is clean.
  All four suites green on the new pin (`cyrius test`: 4 passed, 0 failed), `cyrius fuzz` 8/8.

## [1.10.1] — 2026-09-27

**Per-target errnos and a Windows v6 decline.** Toolchain unchanged (`6.6.6`). Found while cyrius
6.6.7 folded sigil 3.13.3 and yukti 2.3.13, which stopped two other folded libs from supplying
names sandhi had been borrowing. Required for the cyrius 6.6.7 fold.

### Fixed

- **A read or write deadline on macOS was reported as a broken connection.** `_SANDHI_EAGAIN`
  was the Linux value `11`, but `sock_recv` / `sock_send` / `sock_accept` return the kernel's own
  errno, and Darwin's EAGAIN is **35** (its 11 is EDEADLK). So on ecb and ach a 300 ms read timeout
  made `sandhi_conn_recv` return -35 and `sandhi_conn_recv_all` -1: a CONNECT-class failure
  instead of `SANDHI_ERR_TIMEOUT`, and an idle stop-enabled listener backed off until it gave up.
  Linux x86_64, aarch64 and pi were correct. `_SANDHI_EAGAIN` is now 35 under
  `CYRIUS_TARGET_MACOS` and 11 elsewhere, under a private name on purpose: an enum `EAGAIN` is one
  program-wide global under "last definition wins", which is how sigil ≤ 3.13.2's `EAGAIN = 11`
  had been masking this on macOS.
- **The accept classifier's errno table was Linux-only.** Four values differ on Darwin: with the
  Linux numbers a macOS ECONNABORTED (53) or EPROTO (100) backed off instead of retrying, and
  ENOTSOCK (38) / EOPNOTSUPP (102) backed off ~48 s instead of failing at once. The
  `_SANDHI_ERRNO_*` table now carries the Darwin values under `CYRIUS_TARGET_MACOS` (checked
  against the host's errno on ecb).
- **sandhi no longer compiles only by borrowing yukti's socket numbers on Windows.** The two IPv6
  open paths issued raw `syscall(SYS_SOCKET/SYS_CONNECT, …)`; on PE those names existed only
  because yukti ≤ 2.3.12 leaked them into every program that included it. They now call
  `sys_socket` / `sys_connect`, and under `CYRIUS_TARGET_WIN` the v6 path declines cleanly (as it
  already did on AGNOS) so the client falls back to IPv4. The Windows stdlib peer has no BSD
  socket fd surface to route them to.

### Added

- `test_conn_read_timeout_is_eagain` — a loopback listener that never sends, a 300 ms read
  timeout, and an assertion that the error is the platform's EAGAIN and classifies as a timeout.
- `test_accept_idle_errno_is_retry` — an idle accept is RETRY, not back-off.

## [1.10.0] — 2026-09-23

**Toolchain `6.6.2` → `6.6.6`, deps re-resolved to the 6.6.6 snapshot, and an issues sweep.**
No library behaviour change and no public-surface change: the only `src/` edit is one stale
comment. **2,866 assertions** (770 sandhi / 1,691 h2 / 342 alloc / 63 rpc, unchanged), 8/8
fuzz, all six CI live gates green, all five dist bundles regenerated and idempotent, aarch64
and AGNOS cross-builds clean. Proving the bump found four places where verification had
quietly stopped covering what it claimed. All four are fixed below.

⚠ **Nothing here reaches consumers by itself.** Post-fold there is no sandhi pin; a consumer
gets sandhi when a cyrius release re-vendors `lib/sandhi.cyr` from `dist/sandhi.cyr`. The
6.6.3–6.6.6 snapshots vendor 1.9.17, and 1.10.0 changes no behaviour, so a consumer on any of
them already runs this code.

### Changed

- **Toolchain `6.6.2` → `6.6.6`.** `lib/` re-resolved from empty (`rm -rf lib && cyrius
  deps`): **104 → 70 files**, all 70 byte-identical to the 6.6.6 snapshot. The 34 that went
  were not in the pin's resolved set, and neither `cyrius deps` nor `lib sync` removes such
  files (the recurrence CLAUDE.md closeout step 8 exists for). Vendored, all from the toolchain
  snapshot: **sigil 3.12.16 → 3.12.18**, **sakshi 2.5.1 → 2.5.2**, **bayan 1.5.5 → 1.5.6**.
- **Build diagnostics, measured A/B.** Same source, each toolchain on a clean `lib/`:
  - New on every build: `warning: undefined function 'sys_uname'`. sigil 3.12.18's
    `agnosys_uname` now calls stdlib `sys_uname` (`lib/sys.cyr`, which sigil's bundle does not
    pull) instead of raw syscall 63. It joins the long-standing `random_bytes` line and is the
    same class. See *Verified* below.
  - New on every build: `array local over the per-fn frame budget gets STATIC storage` at
    `lib/sigil.cyr:25118`. This is a new 6.6.x diagnostic on sigil's 256 KiB crypto-bank
    buffer, which is static by design (per-thread banks index into it). It is sigil's code.
  - `tests/h2.tcyr`'s unreachable undefined references: **8 → 21**. The source is the same:
    the unit includes `h2/dispatch.cyr` but not `client.cyr`, and 6.6.6 reports the whole set.
    It is not a defect; it is recorded as a roadmap background watch.
  - DCE smoke: 1,070,296 B, with the include-list fix below.
- **`dist/*.deps`: `sys` added to all five sidecars.** This is distlib's compile-verified
  leaf recovery picking up sigil's new call, as it picked up `random` for `random_bytes`.
  sandhi does **not** hand-declare `sys` / `random` in its own `[deps]`: that would re-add
  sigil's transitive deps, which the 1.8.0 streamline retired.
- **h2: the `src/http/h2/conn.cyr` header comment** said the module "does NOT yet originate
  requests (Bite 5b) or interpret response stream lifecycle (Bite 5c)". Both shipped in 0.8.0
  as `h2/request.cyr` / `h2/response.cyr`. The comment now says so, and the layering recap
  names those modules instead of a `sandhi_h2_stream` that never existed. It is the only `src/`
  change, and the one finding the fixed lint glob surfaced.

### Verified — no sandhi function can reach either undefined stub

The prepped 6.6.6 roadmap note flagged `random_bytes` as worth confirming no live path
reaches. `programs/smoke.cyr` references a single sandhi fn, so its clean link proves little
about the rest of the surface. A generated probe taking `&fn` of **all 842 functions** in
`[lib].modules` (public and private) links under `CYRIUS_DCE=1`, and `CYRIUS_DCE_VERBOSE`
lists `secureboot_sign_module`, `agnosys_uname` and `_sigil_random_fill` as dead.

The negative controls fail as they must. The same probe plus `&secureboot_sign_module`, or
plus `&_sigil_random_fill`, is refused with `refusing to emit binary with 1 reachable
undefined function(s)`. The linker check is live, and nothing sandhi exposes reaches either
stub. A CI gate built from this probe is a provisional roadmap item.

The same note had recorded "identical diagnostics on 6.6.2 and 6.6.6". That was measured
against the stale 104-file `lib/`, whose sigil predates `sys_uname`, which is a concrete
instance of why the clean re-resolve comes first.

### Fixed — CI never linted, format-checked or buffer-scanned `src/http/h2/`

`ci.yml` iterated `src/*.cyr src/**/*.cyr` under GitHub's default `bash -e`. Without
`globstar`, `**` is just `*`, so the glob stopped one directory down. The **8 files in
`src/http/h2/`** were skipped by three steps:

- the lint step (its `huffman.cyr` allowlist arm was unreachable);
- the fmt step;
- the security step's large-stack-buffer scan.

All three now `shopt -s globstar` and glob `src/**/*.cyr`. Run locally the way Actions runs
them:

- lint: 42 files (7 in h2) plus the allowlisted one, 0 warnings, 0 untracked deferrals once
  the `conn.cyr` comment was fixed;
- fmt: clean;
- buffer scan: 43 files, 0 hits.

The README's lint command had the same glob and now uses `$(find src -name '*.cyr')`.

### Fixed — the smoke link proof skipped two modules

`programs/smoke.cyr` says to keep its include list in sync with `cyrius.cyml [lib].modules`.
It was missing `src/http/retry.cyr` and `src/http/download.cyr`, so CI's link proof never
parsed either. Both are now included at their manifest positions, and the list diffs clean
against `[lib].modules`.

### Fixed — nine probes had not compiled since 1.2.5

CI builds only smoke and the six live gates. Nine probes had include lists that predate
`src/obs/prof.cyr` (1.2.5) and failed with `undefined variable
'SANDHI_PROF_PHASE_URL_PARSE_END'`: `dns-probe`, `tls-probe`, `bootstrap-probe`,
`cpu-features-probe`, and the five `dynlib-*` probes. `tls-probe` was Result-migrated at 1.9.16
without ever compiling. Each include block now follows the canonical `[lib].modules` order.
All **34** programs build, and `tls-probe`, `bootstrap-probe` and `cpu-features-probe` run to
completion.

This also closes the prepped 6.6.5 roadmap item, which had called `dns-probe` "nothing to
change" without it building. `cyrius run programs/dns-probe.cyr one.one.one.one` now resolves
`1.1.1.1`, so the host reaches the probe (≤ 6.6.4 dropped it). `http-probe
https://example.com/` does a real TLS GET (200).

### Fixed — `version-bump.sh` wrote new sections at the bottom of this file

The script inserts `## [X.Y.Z]` after `## [Unreleased]`, and that heading sat on the file's
**last** line, below 0.1.0. That is how 1.9.17 landed at the bottom. `## [Unreleased]` now sits
at the top, where Keep a Changelog puts it, and this release's header was the first to land in
the right place.

### Verified on 6.6.6

- Steps, in order: `cyrius deps` (first), then build (plain and `CYRIUS_DCE=1`), all four
  suites, lint (all 43 files), `fmt --check` (src + programs + tests), `vet`, `fuzz` (8/8),
  `distlib --all` twice (second pass byte-identical) plus `distlib --check`, `--aarch64` (a
  valid aarch64 ELF), and `--agnos`.
- All six CI live gates are green online:
  - policy-runtime;
  - native HTTPS repeated-request (6/6);
  - high-level policy threading;
  - server TLS (including 16/16 concurrent handshakes);
  - SSRF resolver hook;
  - accept-EMFILE (0 ms on-CPU).
- The three `regression_network_probe` gates were also run offline (`unshare -rn`). Each skips
  cleanly with exit 0 in under 5 ms. 6.6.6 changed `lib/regression.cyr` under them
  (exec-verb deadlines), but `regression_network_probe` is a TCP probe, not an exec verb, and
  behaves as before.
- The deprecated `-D CYRIUS_TLS_LIBSSL` build still refuses with 14 reachable-undefined fns.
  That step is non-gating and retires at 2.0.

### Docs — issues folder swept

- **Nothing was closeable.** All five open docs were re-verified against current evidence:
  - daimon 2.4.2 still serves only `/v1/*` (no `/services/`);
  - ifran 2.2.1 and ark 1.4.2 still use no sandhi verb;
  - vidya 2.8.5 still uses only the server surface;
  - the libssl issue is unchanged on 6.6.6: 14 reachable-undefined fns, and `cyrius build
    --allow-undef` is still rejected as an unknown option.
- **The handoffs were repaired for the post-fold world.**
  - The four coordination docs still told consumers to pin `[deps.sandhi]` and `include
    "dist/sandhi.cyr"`. They now say `include "lib/sandhi.cyr"` with `"sandhi"` in `[deps]
    stdlib`.
  - The ark / vidya caveats told consumers to wait for streaming or a configurable buffer.
    They now name `sandhi_http_options_max_response_bytes` and `sandhi_http_download`, both
    shipped.
  - The hoosh/ifran SSE caveat now says shipped, not deferred.
  - The daimon doc's pre-fold "land before the surface freezes" rationale is replaced, and it
    offers `/v1/services/{name}` as a way through the namespace mismatch.
  - Every verb in every migration example was checked against the current surface; all exist.
- **Index.**
  - Two archived 1.7.0 docs were never in the index and are now listed:
    `2026-06-28-h2-promote-v6-conn-open-arity` and
    `2026-06-28-pooled-tls-misleading-concurrency-comment`.
  - The "consumer still carries the bug until a re-vendor" caveats are resolved. cyrius 6.5.6
    folded sandhi 1.9.9, which carries the 1.9.8 accept-spin fix. cyrius 6.5.37 folded 1.9.15,
    which carries the 1.9.12 P1s, bote's 1.9.14 resolver hook and the 1.9.15 SSE fix.
- **Roadmap swept.**
  - Removed: the two prepped pin-bump sections (every item is resolved above) and the SSE
    boundary item that shipped in 1.9.15.
  - Refreshed: stale pin, libssl-count and consumer facts.
  - Recorded: three background watches (programs compile rot, the whole-surface proof,
    partial test include lists) and one not-sandhi's-slot entry (sigil's
    `sys_uname`/`random_bytes`).
- CLAUDE.md closeout step 8 and the README snapshot now carry the 6.6.6 numbers.

## [1.9.17] - 2026-09-12

### Changed

- **Toolchain `6.6.0` → `6.6.2`.** No source change: this repo was already on the
  value form, so the flip cost it nothing. Re-verified on every surface it ships —
  build, tests, and any bench/fuzz/distlib target, including every
  `[lib.<profile>]` bundle.

## [1.9.16] — 2026-09-06

**Migrated to the cyrius 6.6.0 `Result`/`Option`/`Either` value form.** Pin **6.5.35 → 6.6.0**
(a hard API break). **2,866 assertions** (unchanged), 8/8 fuzz, all five dist bundles
regenerated. No sandhi API changed: every migrated site is internal, and the public surface
(`sandhi_conn_send`, `sandhi_server_recv_request`, the serve loops, the resolver) keeps its
existing plain-`i64` contract.

### Changed — a payload variant is now a register pair, so every receive binds both halves

cyrius 6.6.0 declares `enum Result<T, E>: stack`. `Ok(v)` / `Err(e)` return the tag in `rax`
and the payload in `rdx` and allocate **zero** bytes; there is no heap box, so there is no
`tag at +0 / payload at +8` layout. `payload()` and `tagged_new()` are deleted outright —
`rdx` never reaches a parameter, so no function can take a Result in one argument and read its
payload. The compiler now refuses a single-variable bind, an assignment, and a `store64` of a
Result, each as a named error at its own line.

56 declarations migrated — 34 in `src/`, 10 in `programs/`, 12 in `tests/` — and 51 `payload()`
call sites removed:

```
var fd_r = udp_socket();               var fd_tag, fd = udp_socket();
if (is_err_result(fd_r) == 1) { … }  → if (is_err_result(fd_tag) == 1) { … }
var fd = payload(fd_r);                (the payload IS the bound variable)
```

- `src/net/resolve.cyr` — both DNS impls (`_sandhi_resolve_ipv4_impl_a` / `_ipv6_impl_a`):
  socket / connect / send / recv.
- `src/http/conn.cyr` — both `_sandhi_conn_open_fully_timed_*` paths, plus `sandhi_conn_send`
  and `sandhi_conn_recv`, whose negative-errno returns (`0 - payload(r)`) become `0 - r`.
- `src/server/mod.cyr` — all five serve loops (`run_opts` / `run_async` / `run_pooled` /
  `run_tls` / `run_pooled_tls`), `sandhi_server_recv_request`, `_sandhi_server_drain_refused`,
  `_sandhi_server_plain_write_all`.
- `src/discovery/local.cyr` — the two-socket mDNS query and its RX open.

`is_err_result(sock_bind(...))` and friends are left as-is and are **still correct**: a single
argument receives `rax`, which is the tag. Verified directly against 6.6.0 rather than assumed.

### Fixed — the refusal and 404/405 paths now cost the global bump *nothing*

Four heap-accounting assertions in `tests/sandhi.tcyr` asserted the boxed Result's 16 bytes:
`600 * 16` for the reject-arena loop, and `used + 16` for the 404, the 405 and the null-router
404. Those 16 bytes were the one charge on those paths sandhi did not control — `sock_send`
boxing its `Result` on the no-free global bump, filed upstream as
`2026-07-28-sock-send-result-allocates-per-call.md`. **6.6.0 is the fix**, so the assertions
were rewritten to `0`. That is a *stricter* check than the one it replaces, not a weaker one:
the arena discipline 1.9.6/1.9.7 introduced is now provably the whole story, and any future
edit that reintroduces a bump allocation on these paths still fails the test.

### Fixed — `alloc/134/evict_oldest_at_max` was passing on an accident of hash order

The LRU test stored three sessions back-to-back and asserted the first was evicted. All three
land in the same millisecond, so their `last_used_ms` tie, and
`_sandhi_session_cache_evict_oldest` breaks the tie with a strict `<` over `map_keys()` order —
i.e. it evicts whichever key the hashmap enumerates first. That was stable only because the
stdlib hash was an unseeded published constant. cyrius **v6.5.39** gave every process a random
hash seed (`lib/hashseed.cyr`, the hash-flooding fix), so enumeration order now varies run to
run, and this test began failing intermittently the moment the pin crossed 6.5.39 — surfacing
here as a ~40 % flake rate. The sibling test `lookup_touch_promotes_lru` already ticks the
clock between steps for exactly this reason; `evict_oldest_at_max` simply omitted it. Added
the same tick, so LRU-by-timestamp is tested against timestamps that actually differ. 8/8
consecutive runs clean. No assertion changed and none was removed; production code untouched.

### Housekeeping

- `dist/*.deps` sidecars re-derived: **`tagged` dropped** from the `server` / `rpc` /
  `discovery` profiles — with `payload()` / `tagged_new()` gone, those slices no longer reach
  `lib/tagged.cyr` at all. `dynlib` and `random` added by distlib's compile-verified
  leaf-recovery pass.
- The 1.9.7-history comment in `src/server/mod.cyr` quotes the old, now-illegal loop shape
  verbatim. Left verbatim: it is a citation of what the code *was*, not live code.

## [1.9.15] — 2026-08-27

**SSE: a read boundary could silently DROP a whole event.** No pin change (cyrius 6.5.35).
**2,866 assertions** (was 2,851), 8/8 fuzz. One-line behaviour change in
`sandhi_sse_parse_a`; no signature changes.

### Fixed — `remaining_out` consumed bytes belonging to an event that had not been dispatched

`sandhi_sse_parse_a` is called repeatedly by the streaming read loop
(`_sandhi_stream_feed_sse_a`) on a growing buffer, and `remaining_out` tells that caller how
many bytes it may **drop**. The field context that accumulates an event's `event:` / `data:` /
`id:` / `retry:` lines is created **per call** and discarded on return.

The parser advanced `consumed` past **every complete line**, including lines belonging to an
event still being built. So when a read boundary fell after a field line but before the blank
line that ends the event, the caller dropped those bytes — and the next call began after them
with a fresh, empty context, reached the blank line, found no fields, and dispatched **nothing**.
The event was lost with no error, no short read, and nothing the caller could detect.

```
read 1:  event: content_block_start\n
         data: {"index":1,"id":"toolu_…","name":"list_dir"}\n     ← consumed, context discarded
read 2:  \n                                                       ← fresh context: no fields
         event: content_block_delta\n
         data: {"partial_json":"{\"path\":"}\n
         \n                                                       ← this one dispatches fine
```

A field line arriving **with** its terminator but **without** its event's blank line is exactly
what a TCP read boundary produces, several times a minute on a busy stream — so this was
intermittent and depended only on where the packet split fell.

**Found downstream, twice over, before it was understood here.** An Anthropic tool-call stream
proxied through hoosh lost the `content_block_start` frame carrying a tool call's `id` and
`name` while its `input_json_delta` fragments survived, so the consumer received **arguments
belonging to a call with no name**. thoth then echoed that call back into the conversation, where
the provider rejects a `tool_use` block with an empty id and name — and every subsequent request
in that conversation returned an empty completion. One dropped SSE frame bricked an entire agent
session, and the symptom surfaced many rounds later, nowhere near the cause. The same loss also
cut a tool call's `arguments` mid-JSON when the frame it took was an `input_json_delta`.

A line is now consumed only when it left **no pending event state**. That keeps comment-only
keep-alive traffic draining (a comment sets no fields, so it is consumed on sight and the
caller's buffer cannot grow without bound) while a line that belongs to an open event stays put
until its event is dispatched.

### Tests

Four new assertions plus an end-to-end one, all of which fail on 1.9.14:

- `test_sse_partial_event_terminated_lines` — `consumed` stops at the event terminator, not past
  an open event's lines.
- `test_sse_resume_after_boundary` — an unterminated event yields no event and consumes
  **nothing**, then lands intact once its blank line arrives.
- `test_sse_stream_loop_no_event_lost` — drives the parser the way the streaming loop does
  (append chunk → parse → drop `remaining_out` → repeat) over an Anthropic-shaped tool-call
  stream split at the worst place, and asserts all three events arrive, in order, with their
  data intact.
- `test_sse_comment_keepalive_drains` — the fix must not turn a heartbeat into unbounded buffer
  growth.

### Consumers

Every sandhi consumer that reads Server-Sent Events is affected, because the loss is in the
shared parser rather than in any caller: **hoosh** (provider streaming), **thoth** (both its own
gateway stream and, transitively, what hoosh forwards), and anything else using
`sandhi_http_stream`. No consumer code changes are required — re-vendoring the bundle is the
whole fix.

## [1.9.14] — 2026-08-23

**Client resolve hook — closes bote's hostname SSRF guard.** No pin change
(cyrius 6.5.35). **2,851 assertions** (was 2,840), 8/8 fuzz, nine live gates
green. Purely additive: no existing signature changes and no behaviour change
for anyone who does not install a hook.

### Added — `sandhi_client_set_resolver`: a consumer can vet the address, and refuse it

Filed by **bote 3.3.7**, whose `web_fetch` ships as an MCP tool. bote has a
tested IPv4/IPv6 SSRF classifier (113 assertions) but could only apply it to
URLs whose host is an **IP literal**. For a hostname there was nowhere to stand:
`sandhi_http_get` takes a URL and resolves internally through
`_sandhi_client_resolve_a`, which is private, has no parameter and no hook.

The only shape available to a consumer was resolve-then-fetch:

```
addr = sandhi_resolve_ipv4(host);   # consumer resolves, then classifies
...                                 # SSRF check runs here
sandhi_http_get(url, hdrs);         # sandhi resolves AGAIN, independently
```

⛔ That is **not a fix — it is a DNS-rebinding vulnerability with extra steps.**
Two independent resolutions with an attacker-controlled interval between them:
the name answers a public address for the consumer's check and
`169.254.169.254` for sandhi's connect. The guard reads as protective while
providing nothing, and bote was right to refuse to ship it.

Three new verbs:

| Verb | |
|---|---|
| `sandhi_client_set_resolver(lookup_fn, ctx)` | install the hook |
| `sandhi_client_clear_resolver()` | remove it |
| `sandhi_client_resolver_installed()` | 1 when armed — so a consumer whose posture depends on the hook can assert it at startup rather than discover at request time that its guard was never wired |

`lookup_fn(ctx, host, family) -> i64`, with `family` one of
`SANDHI_RESOLVE_V4` / `SANDHI_RESOLVE_V6`. Return the packed IPv4 address (the
shape `sandhi_resolve_ipv4` answers) or a pointer to 16 address bytes for v6 —
or **0 to refuse**. Refusing is the load-bearing half; it is what lets a policy
veto. A refusal surfaces as `SANDHI_ERR_DISCOVERY`, which is accurate — no
address was obtained — and needs no new error kind.

**Why the hook rather than a pre-resolved `sandhi_http_get_at(url, hdrs, addr)`.**
bote proposed either. The hook was chosen because it makes the caveat bote
flagged as *"easy to miss and would silently defeat the whole fix"* impossible
rather than merely handled:

- **It fires per redirect hop, by construction.** `_sandhi_http_follow_a`
  re-enters `_sandhi_http_do_impl_a` for every hop and each hop resolves again,
  so hop 2 is vetted exactly like hop 1. A pre-resolved entry point would have
  had to *disable* redirect-following to stay honest, because the address the
  caller vetted is only valid for the first hop's host — otherwise a public
  hostname that 302s to `169.254.169.254` walks straight through a guard that
  only ever saw hop 1.
- **It has no bypass.** All four client paths — buffered, auto/h2, streaming,
  download — funnel through the same two private resolve functions (verified:
  `sandhi_resolve_ipv4_a` / `_ipv6_a` have no other callers in `src/`). An
  address parameter would only guard the call sites that remembered to pass it.
- **It covers IP literals too.** Deliberately placed *ahead* of the
  `sandhi_net_parse_ipv4` fast path, so `http://169.254.169.254/` cannot slip
  past a policy that only sees names. A hook wanting stock literal behaviour
  returns `sandhi_net_parse_ipv4(host)`.

`Host:` and TLS SNI are untouched — both still derive from the **URL**, never
from the address, so virtual hosts and SNI keep working. That was bote's
explicit warning and it needed no special handling: the hook replaces only the
name→address step.

**Process-wide and config-shaped** — install once at startup, before dispatch.
Deliberate: a per-request hook is a security control with a hole in it, since
every path that forgot to pass it would be unguarded. It is not intended to be
swapped per request and is not synchronised for that.

### Verified

`programs/_ssrf_resolver_gate.cyr`, wired into CI. The unit tests cover install,
refusal, the literal case, and "the hook's address is the one actually dialled"
(pointing a non-resolvable name at loopback and asserting `CONNECT` rather than
`DISCOVERY` — which only holds if the hook's answer was used). None of them can
reach the redirect property, so the gate forks a real server that 302s across
hosts:

| | |
|---|---|
| **[1]** | hook fires for **both** `first.invalid` and `second.invalid`; request completes 200 |
| **[2]** | hook approves hop 1 and **refuses hop 2** → request stops, `err=DISCOVERY`, redirect not followed |

Pure loopback, no DNS — every hostname is fictional and only the hook maps it
anywhere. Mutation-verified: removing the v4 hook makes `[1]` report
`hook saw first=0 second=0` and the gate exits 3.

### Note — comment placement

The first cut of this feature hung a 55-line design essay off the `enum`
declaration. `cyrius distlib` scans a declaration's attached comment when
deriving the `.deps` sidecars, so the bare word `assert` in one sentence added
`assert` as a leaf requirement to `dist/sandhi-tls.deps` and
`dist/sandhi-server.deps` — two slices that use no such thing. Reverting that
one word removed it, both directions.

Declarations now carry a short factual line; the contract sits on
`sandhi_client_set_resolver`, and the rationale sits here. All five sidecars were
checked for other comment-only leaves — there are none. Recorded as a convention
in CLAUDE.md.

### Notes on the caveats bote raised

- **First-A-record only** — `_sandhi_resolve_parse_response_a` still returns on
  the first `A` hit, so a multi-homed name where only some addresses are
  internal would be partly unguarded by sandhi's own resolver. **With a hook
  installed this stops being sandhi's problem**: the consumer resolves, so it
  sees and vets every address it wants to. Unchanged for hook-less callers, and
  left as-is rather than quietly widened.
- **IPv6** — covered. The hook carries a family tag and both
  `_sandhi_client_resolve_a` and `_sandhi_client_resolve_v6_a` consult it. A
  hook that refuses v4 is still asked about v6 before the request is abandoned.
- **Redirects** — covered and gated, see above.

## [1.9.13] — 2026-08-23

**Optimization sweep + the repair queue 1.9.12 left behind.** No pin change
(stays cyrius 6.5.35). **2,840 assertions** (was 1,308 — the h2 suite gained a
1,499-assertion property sweep), 8/8 fuzz, all eight live gates green.

Two halves. First, the six findings whose adversarial verifiers were killed
mid-sweep at 1.9.12 — re-verified by hand and **five were real, four P1**.
Second, an optimization pass that could finally be run on evidence, because the
benchmark harness turned out to have been broken.

### Fixed — P1: a third copy of the missing chunk-size cap, and this one segfaults

`_sandhi_pool_chunked_complete` (`src/http/pool.cyr`) accumulated `size = size *
16 + digit` with no bound. A wrapped-negative `size` walks straight through the
`off + size + 2 > blen` guard — a hugely negative sum is not greater than `blen`
— and `off = off + size + 2` then puts the read cursor at an attacker-chosen
64-bit offset that the next `load8(buf + off)` dereferences. **Measured: the
test suite exits 139 (SIGSEGV) without the cap and 0 with it.** This is on the
**default client path**: `_sandhi_http_recv_framed` calls it to decide when a
chunked response is complete.

The buffered `_sandhi_resp_chunk_size` has had `_SANDHI_RESP_CHUNK_MAX` since
0.9.0 P0 #3. 1.9.12 added it to the streaming `_sandhi_chunk_parse_size`. **This
third copy was missed by that same sweep** — worth stating plainly, because the
1.9.12 notes implied the class was closed.

> **Correction to the 1.9.13 planning note in the roadmap.** That note described
> this as answering `1 = "complete"` after an out-of-bounds read. That came from
> a probe with `body_start = 48` against a 47-byte header block, so the walker
> began mid-token and parsed `0000000000000000` — a legitimate terminal
> zero-chunk. With the offset correct the real behaviour is a **segfault**. The
> regression test now derives the body offset instead of hardcoding it, which is
> what caught the error.

### Fixed — P1: the h2 header encoder wrote past a fixed 8 KiB buffer

`sandhi_h2_request_encode_headers_a` carried the comment *"encoder lacks overflow
checking — caller's responsibility"* — and its only caller allocates **exactly**
`_SANDHI_H2_REQ_HBUF_CAP` (8192) and then loops over every user header without
checking `off`. The contract was unmet by sandhi's own caller.

Measured with a canary past the cap: **2,597 bytes clobbered** by a single 12 KiB
header, **6,196 bytes** by 40 medium headers that only overflow in aggregate.
Request headers are caller-supplied rather than remote, but they routinely carry
attacker-influenced content — a long cookie, a URL-derived value, a token from
upstream — and the redirect-follow path re-emits them.

Each emit is now preceded by a conservative reservation (`strlen(name) +
strlen(value) + 16`, since HPACK literal output never exceeds the raw octets plus
its length prefixes) and the block is refused with `_SANDHI_H2_ERR_MALFORMED`
rather than overflowed. The bound lives in the encoder, not on callers, because
the constant the buffer is sized from lives in that module.

### Fixed — P1: the HPACK dynamic table could be installed half-rebuilt

`sandhi_hpack_table_add_a` rebuilds both vectors and ignored **every**
`vec_push_a` return. `vec_new_a` preallocates cap 16, so a small table never
allocates during a rebuild; past 15 entries the loop crosses a growth boundary,
and an allocator that cannot fund it makes the push drop its value. The short
vectors were installed anyway with `CUR_SIZE` incremented as though the add had
succeeded.

Measured, 20-entry table rebuilt through a 304-byte arena: the table **silently
lost 4 entries (20 → 16) while CUR_SIZE went to 788 against an actual 603**, and
a reader then hit `vec: index out of bounds`. The peer's encoder still believes
the dropped entries are present, so its later indexed references resolve to the
wrong entry or past the end.

> **Correction.** The 1.9.13 planning note claimed the two vectors could end up
> **different lengths**, pairing one header's name with another's value. That is
> **wrong** — they are built in lockstep with same-size back-to-back
> allocations, so an allocator that fails one fails the other. Verified by
> sweeping every arena size in 32..2048: no size produces differing lengths. The
> real corruption is that both are truncated together while the size counter is
> not. The regression test asserts the invariant that actually holds.

### Fixed — P1: `sandhi_http_pool_new_a` returned a pool with null maps

Both `map_new_a` results were stored unchecked while the struct allocation one
line above was guarded — the same asymmetry 1.9.12 fixed in the TLS-policy
constructors and the response parser. The result was a live pool handle whose map
slot held 0, dereferenced by the first take or put. Fails closed now.

### Fixed — response builders dereferenced an OOM'd string builder

`str_data(str_builder_build_a(a, sb))` at six sites in `src/server/mod.cyr`.
`str_builder_new_a` **is** guarded at each of them (a comment there records
closing that gap); this was the remaining half. It sits on the refusal path —
400/413/501 — which is precisely the arena-pressure path 1.9.6 built the reject
arena for, so "only under OOM" is not reassuring. P2.

> The original filing said these builders "drop every str_builder OOM return",
> which overstated it. Only the `build_a` half was unchecked.

### Fixed — h2 PING echoed 8 bytes regardless of the declared frame length

RFC 7540 §6.7: a PING frame carries exactly 8 octets and any other length is a
`FRAME_SIZE_ERROR` connection error. sandhi echoed a hardcoded 8, so a short PING
read past the payload buffer the frame reader sized from the peer's declared
length, and an oversized one was silently accepted. Small read, but it is one a
remote peer chooses the size of. P3.

### Fixed — the benchmark harness never compiled

`tests/sandhi.bcyr` called `bench(name, fp, n)`, which is not in the stdlib bench
API (`bench_new` / `bench_run` / `bench_report_all`). `cyrius bench` therefore
failed at the **compile** step, and had evidently been failing for a long time.

**This is the direct reason roadmap Batch B — "profile-justified optimization
picks" — never had the prof evidence its own gate requires: there was no working
harness to produce any.** The suite now covers the per-request work that scales
with response size or header count: header parse, response framing at 2 and 12
headers, URL parse, HPACK Huffman decode, h2 header encode, chunked decode, route
match, JSON dotted-path extract. Live network and TLS are excluded — they are
dominated by the peer and would drown the signal.

### Changed — optimization, gated on that evidence

The harness immediately said the hot path is header handling, not any of the
three parked Batch B candidates. Three changes, all behaviour-preserving:

**Header parsing takes ownership instead of copying.** `sandhi_headers_parse_a`
allocated a name and a value out of `a`, then handed both to
`sandhi_headers_add_a`, which **defensively copied both again** and threw the
first pair away — into a bump/arena allocator that never reclaims it. The public
adder must copy, because its arguments are caller-owned and may be stack memory
or a literal; the wire parser has no such problem. Five allocations and four
copies per header where three and two suffice. Validation is unchanged — the
CRLF/NUL injection guard from 0.9.1 P1 #2 still runs on both strings, because it
is the guard and not the copy that makes the add safe.

**`sandhi_headers_smuggle_dup` walks the list once, not three times.** It called
`_sandhi_hdr_count_ci` three times, each a full walk with a case-insensitive
compare per entry, each counting to completion after the answer was known. Now
one walk, three counters, an early return, and a first-byte discriminator — a
name whose first byte is not h/c/t cannot be any of the three, which is most
real headers. It is on the framing path, so every response paid it.

**One Content-Length lookup in framing, not two.** `_sandhi_resp_frame_a` scanned
for it to set `has_clen` and scanned again to read the value.

Measured before and after on the same machine, same run:

| benchmark | before | after | |
|---|---|---|---|
| `headers_parse/6` | 2.436 µs | 1.753 µs | **−28.0%** |
| `response_parse/small` | 1.960 µs | 1.448 µs | **−26.1%** |
| `response_parse/12hdr` | 6.950 µs | 4.890 µs | **−29.6%** |
| `chunked_decode/2` | 1.378 µs | 1.205 µs | **−12.6%** |

The allocation saving is the part that does not show up here: two fewer
allocations per header, permanently, on an allocator that never frees. For a
long-lived server that is resident memory, not just time.

None of the three parked Batch B candidates was touched — the evidence did not
justify them. `hpack_huffman_decode` measures 535 ns and `route_match` 183 ns;
neither is where the time goes.

### Also

- `vec_push_a`'s return is now checked when appending a header entry. It answers
  -1 when it cannot grow, which was ignored: the entry was built, dropped, and
  the caller told the header had been added. Same shape as the HPACK bug above.

## [1.9.12] — 2026-08-23

**P-1 audit / hardening / security sweep.** Full-codebase pass with the heaviest
scrutiny on everything added since the last full sweep (the 1.4.12 closeout):
the server thread-pool + routing + server-TLS surface, `download.cyr`, the h2
auto-dispatch path, and the TLS-policy plumbing. Eight defects fixed, seven of
them P1. Every fix is mutation-verified — reverting the guard makes its test
fail (or SIGSEGV) — and the two security ones are demonstrated live.

No pin change (stays cyrius 6.5.35). **1,308 assertions** (was 1,255; sandhi
683 → 736), 8/8 fuzz harnesses, all live gates green.

### Fixed — P1: a wrong certificate pin was ignored by the entire `_auto` and `_retry` surface

**The most serious finding in this sweep, and it is demonstrated, not argued.**
Against a real host, with a deliberately WRONG SPKI pin attached to the options,
`sandhi_http_get_auto` returned **HTTP 200**. The connection completed against a
certificate that did not match the pin, and the caller was told nothing was
wrong.

`_sandhi_http_auto_once_a` read every other field off `opts` and passed
`ctx = 0` to `_sandhi_http_do_a`. On the `ctx == 0` branch,
`_sandhi_reqctx_tls_policy` falls back to the module global
`_sandhi_tls_policy_pending` — which is declared at `conn.cyr:123`, read at
`conn.cyr:327`, and **never assigned anywhere in the tree**. So `has_policy` in
`_sandhi_http_do_impl_a` was unconditionally 0 on this path:
`_sandhi_policy_pre_open_a` never ran (no trust-store or mTLS load, and no
fail-closed check) and `_sandhi_policy_post_open_a` never ran (no post-handshake
SPKI check). The request also stayed pool- and 0-RTT-eligible, both of which
1.4.6 deliberately forbids for a policy-bound connection.

This is the 1.4.6 P1 exactly — fixed then only on the buffered dispatch path. It
reaches every `_auto` verb **and every `_retry` verb**, because
`_sandhi_http_retry_a` routes each attempt through `sandhi_http_request_auto_a`.

`_sandhi_http_auto_once_a` now builds a real `SANDHI_REQCTX_SIZE` context
carrying the policy, and a policied HTTPS request skips the h2 fast path
entirely — both halves of it bypass enforcement, since a pooled h2 conn was
established under whatever policy created it and `_sandhi_http_try_h2_promote_a`
opens a fresh TLS connection with no policy bracket at all and then caches it.
The 0-RTT and cred-digest slots are seeded from the globals the caller already
save/restores, so those keep their exact prior per-dispatch semantics.

**Why it survived four years of gates**: `programs/_https_policy_threading_gate.cyr`
drove `sandhi_http_get_opts` and nothing else. It now carries `[D]` and `[E]`,
which run the same wrong-pin / correct-pin pair through `sandhi_http_get_auto`.
Verified both ways — pre-fix `[D]` reports `status = 200`; post-fix it fails
closed with `err=TLS`.

### Fixed — P1: a TLS policy could claim enforcement it was not performing

`_sandhi_tls_policy_dup_a` answers 0 both on OOM **and when handed a NULL
argument**, and all three enforcement constructors stored that result unchecked
(the struct allocation two lines above was guarded; this one was not). The
result was a live handle whose FLAGS said PINNED / MTLS / CUSTOM_TRUST while the
corresponding slot held 0 — and every enforcement branch keys off the **slot**,
never the flag. `_sandhi_policy_pre_open_a` computed `needs_pin = 0` and took its
"nothing to enforce" early return; `_sandhi_policy_post_open_a` skipped
`_sandhi_check_spki_a` entirely. The handshake completed on default CA
verification while the caller believed it was pinned — the silent downgrade
[ADR 0004](docs/adr/0004-security-first-refusal-model.md) P0 #5 exists to forbid.

Measured, all four shapes returning a live handle with an empty slot:

| Constructor | Trigger |
|---|---|
| `sandhi_tls_policy_new_pinned(0)` | NULL argument — **no memory pressure required** |
| `sandhi_tls_policy_new_trust_store(0)` | NULL argument |
| `sandhi_tls_policy_new_mtls(cert, 0)` | half a pair — armed the ctx with a certificate and **no matching private key** |
| `sandhi_tls_policy_new_pinned_a(tight, hex)` | 48-byte struct fits, 65-byte hex dup does not |

The trust-store case is the worst: a caller restricting trust to a private CA
fell back to the **full system trust store**, so any publicly-trusted
certificate for the hostname was accepted.

Two-layer fix. The constructors fail closed — no handle rather than a lying one
(matching `sandhi_tls_policy_new_default_a`, whose 0-on-OOM contract
`tests/alloc.tcyr` already asserts). And `_sandhi_policy_pre_open_a` now refuses
any policy whose flags and slots disagree, which makes the class impossible
rather than merely absent: a hand-built struct, a policy that outlived its
arena, or a future constructor bug all land there.

### Fixed — P1: the DNS label encoder wrote the hostname before checking its bound

`_sandhi_resolve_encode_labels` checked `wi > 255` only **after** storing every
byte. Both callers hand it a 512-byte heap block and it starts at `out + 12`, so
a long hostname walked straight off the end. Measured with a canary: a
2 KiB single-label host clobbered **1,549 bytes past the allocation, furthest
write at +2060**. The function then correctly returned -1 — after the damage.

Remotely reachable. With `sandhi_http_options_follow` set, a redirect
`Location:` supplies the hostname, and `_sandhi_url_safe` rejects only
CR/LF/TAB/SPACE — every byte of a long label passes it. Nothing upstream caps
host length. The per-label `llen > 63` guard does not help: a single long label
never hits it until the end, and 600 short labels each pass it individually.

The bound now runs before each store. Contract unchanged (total ≤ 255), valid
names take exactly the same path. The regression test canaries the region past
the contract for both shapes; reverting either guard clobbers 769 bytes.

### Fixed — P1: server Content-Length overflowed to negative and framed a body-less request as complete

`n = n * 10 + d` had no bound, so a 20-digit `Content-Length` overflowed i64 and
**wrapped negative** while `seen_digit` and the trailing-whitespace check still
passed. Both server recv loops then computed `need_body = bo + clen`, which went
negative, making `have >= need_body` true on the very first pass: a headers-only
request was framed as **COMPLETE** and dispatched, and a handler calling
`sandhi_server_content_length` to size the body got a negative length.

Answering `0` would not have been safe either — `0` means "no body", so the
promised bytes would sit unread in the socket for a keep-alive connection to
parse as the **next request**. The parser now answers `0 - 1` for
"well-formed digits, too large to represent", distinct from the `0` that means
"absent or malformed", and both recv loops map it onto
`SANDHI_SERVER_ERR_TOO_LARGE` → 413, drain, close.

### Fixed — P1: a chunk size of 2³² was read as the terminal zero-chunk

`_sandhi_chunk_parse_size` (the streaming decoder, shared by `stream.cyr` and
`download.cyr`) had no cap on its hex accumulator — the buffered sibling
`_sandhi_resp_chunk_size` has had `_SANDHI_RESP_CHUNK_MAX` since the 0.9.0 P0 #3
sweep, and this copy never got it. Worse than an ordinary overflow, because the
return packs the size into the **low 32 bits** of `size | (i << 32)`: a chunk
size of `100000000` — nine hex digits, exactly 2³², entirely legal on the wire —
truncated to 0, which `_sandhi_stream_decode_chunked_into` reads as the terminal
zero-chunk. **The body ended early, the rest went unread, and the caller was
handed `SANDHI_OK`.**

Now capped and refused. The sentinel is `0 - 2`, deliberately distinct from this
function's existing `0 - 1` ("need more bytes") — returning -1 would have made
the decoder buffer forever instead of refusing. The decoder propagates it and
both consumers answer `SANDHI_ERR_PROTOCOL`.

### Fixed — P1: a truncated download reported success

`_sandhi_dl_stream_plain_a` has the declared `clen` in scope and already uses it
as the loop's completion test, but its EOF branch returned `SANDHI_OK`
unconditionally. A server that declared `Content-Length: 10485760` and sent 2 MiB
before FIN produced a **truncated file on disk while the caller was told the
download succeeded** — the one outcome a download API must never report. The
chunked sibling loop has always answered PROTOCOL for its equivalent
"closed before the terminal 0-chunk" case; the plain loop was the asymmetric one.

EOF with an unsatisfied `Content-Length` is now `SANDHI_ERR_PROTOCOL`. `clen == 0`
still means close-delimited and keeps clean-EOF semantics. Covered by a real
loopback socket test — the peer writes 5 bytes against a declared 100 and closes
— plus a control proving close-delimited bodies still succeed.

### Fixed — P1: an OOM'd header vector crashed the parser, and a NULL result crashed the caller

Two halves of the defect class 1.9.10 opened, one layer above it and one below.

**Above:** `sandhi_headers_parse_a` correctly answers 0 when the arena cannot fit
the header vector, and `sandhi_http_response_parse_a` passed it straight into
`_sandhi_resp_frame_a`, whose first act is `_sandhi_resp_is_chunked(headers)` =
`vec_len(0)`. **SIGSEGV inside the parser** — the caller never receives a value
to check. `src/http/h2/response.cyr` has carried exactly this guard since 1.2.8,
with a comment naming the same crash; the three HTTP/1.1 paths
(`response.cyr`, `stream.cyr`, `download.cyr`) never got it.

**Below:** all three result constructors (`_sandhi_resp_new_a`,
`_sandhi_stream_result_a`, `_sandhi_dl_result_a`) return 0 when the allocator
cannot fit the struct — and `_sandhi_resp_err_a` is built on the first of them,
so even the **refusal path** returns 0 under the arena exhaustion it exists to
report. 46 construction sites can hand a caller that 0, and all 14 public
accessors dereferenced it unguarded. `sandhi_http_err_kind(0)` is
`load64(0 + 32)`: **the one check every consumer is told to make first was itself
the crash**, with no value they could have tested to avoid it.

A null result now reads as INTERNAL with no status, body or headers — the same
shape a successfully-allocated OOM response carries, so
`if (sandhi_http_err_kind(r) != SANDHI_OK) { bail }` works for both and no caller
learns a new rule. This matches the TLS-policy accessors, which have been
null-guarded all along.

### Fixed — h2 response bodies of exactly 1 MiB were not NUL-terminated

`sandhi_http_body(r)` is documented as NUL-terminated, and both HTTP/1.1
producers honour it by allocating `len + 1`. The h2 path allocated exactly
`_SANDHI_H2_BODY_CAP`, and its accumulator admits `body_len == cap` (the guard is
strictly-greater), so at exactly 1 MiB the terminator was correctly skipped —
writing it would have been an out-of-bounds store — and a non-terminated buffer
was handed to a caller told it was terminated. Allocating `cap + 1` removes the
special case; the store is now unconditional. P2, fixed here because it is one
byte.

### Method

Eight parallel audit dimensions over `src/`, each finding then put to two
independent adversarial verifiers prompted to **refute** it. 44 candidates → 18
unanimously confirmed, 6 split, 20 rejected. The verification earned its keep:
it killed a plausible-looking "short Content-Length is silently clamped" finding
by demonstrating that **HEAD and 304 responses hit that identical clamp and are
indistinguishable at that line**, because `_sandhi_resp_frame_a` receives no
request method — refusing there would break every HEAD request. That one is
recorded in the roadmap rather than patched blind.

Note for anyone re-running this: 20 verifier agents died on a spend limit
mid-run, and the harness scored a finding as "survived" only when every vote
returned — so those landed in the refuted bucket with no reasoning behind them.
They are **unverified, not cleared**, and are listed in the roadmap as such.

### Known — audited, not fixed here

Recorded in [`roadmap.md`](docs/development/roadmap.md) §P1-followups rather than
patched, each with why: the short-`Content-Length` clamp (fix cannot live at that
symbol — see above), the `Connection: close` `strlen()` re-measure that truncates
a body containing a NUL (needs `_sandhi_http_recv_framed` to carry its byte
count), the missing total-request deadline (Slowloris), SSE events split across
a recv boundary, and the nine findings whose verifiers died.

## [1.9.11] — 2026-08-22

### Changed — toolchain pinned to cyrius 6.5.35 (was 6.5.20)

Pure maintenance: no sandhi behaviour changes, no public-surface change. All four
suites green on the new pin (**1,255 assertions**: sandhi 683, alloc 342, h2 167,
rpc 63), all 8 fuzz harnesses green, `cyrius lint` clean over `src/`, `cyrius vet`
clean, smoke links and runs. Three things in the toolchain reach the tree, and one
housekeeping item rides along.

**1. `cyrius fmt` now indents continuation lines.** A wrapped expression is indented
`+2` from the line that opened it, where 6.5.20 left it flush:

```
             if ((c1 == 108 || c1 == 76) && (c2 == 111 || c2 == 79)
-            && (c3 == 99 || c3 == 67) && (c4 == 97 || c4 == 65)
+              && (c3 == 99 || c3 == 67) && (c4 == 97 || c4 == 65)
```

CI's Format-check step gates on `cyrius fmt --check`, so this is not optional — 24
files drifted the moment the pin moved (16 under `src/`, 5 under `programs/`, 3
under `tests/`) and are reformatted here. **Whitespace only**: `git diff -w` over
`src/ programs/ tests/` reports nothing but the version-string bump. The same
reflow flows into all five dist bundles, which is why they show ~333 changed lines
for what is, semantically, a version stamp.

**2. `cyrius distlib` emits a `.deps` sidecar per profile.** Alongside the
long-standing `dist/sandhi.deps` (28 stdlib leaves) there are now four more, listing
what each 1.8.0 breakout slice actually needs in scope:

| Sidecar | stdlib leaves |
|---|---|
| `dist/sandhi.deps` | 28 |
| `dist/sandhi-tls.deps` | 12 |
| `dist/sandhi-server.deps` | 16 |
| `dist/sandhi-rpc.deps` | 18 |
| `dist/sandhi-discovery.deps` | 18 |

These are generated artifacts a consumer's `cyrius deps` reads, so they are tracked
and drift exactly like the bundles do. **CI's drift check was rewritten to cover the
whole `dist/` tree** rather than five hand-listed `.cyr` paths — a newly-emitted
sidecar is *untracked*, and `git diff` of named paths cannot see an untracked file
at all, so the check now also fails on `git status --porcelain dist/` being
non-empty. That gap is the reason this is called out rather than just committed.

**3. `cyrius distlib --all` exists** (base + every `[lib.<profile>]` in one
invocation), as does `--check` (verify without writing; it checks all five and
cleans up its temporaries). Both workflows and CLAUDE.md now use `--all`. The
five-invocation loop still works and is kept in the docs as the explicit form.

**4. Stale `lib/` shadows removed** — `ganita`, `mabda`, `niyama`, `patra`,
**`sandhi`**, `sankoch`, `simd`, `vani`, `yantra`, `yukti`. `cyrius lib sync`
refreshes only the declared `[deps].stdlib` subset, so a bundle sitting in `lib/`
that nothing declares is never updated and silently shadows the pin's newer copy.
All ten were byte-different from the 6.5.35 snapshot and none is reachable from any
real `include` (every textual hit is a comment). Third occurrence — four cleared at
1.9.2, two at 1.9.9, ten here — and **sandhi shadowed itself again**, a 1.9.9 copy
sitting under a 1.9.10 tree.

The recurrence has a one-command answer that the docs did not previously give:
`rm -rf lib && cyrius deps`, which is exactly what CI does (it starts from an empty
`lib/`) and yields the pin's set with no shadows — **67 files at 6.5.35**, every one
byte-identical to `~/.cyrius/versions/6.5.35/lib/`. Verified that a clean resolve
reproduces this release bit for bit: same 2,355,680-byte DCE'd smoke, same 1,255
assertions, byte-identical dist bundles. Worth knowing that **`cyrius lib sync` and
`cyrius deps` do not resolve the same set** — `lib sync` takes the declared
`[deps].stdlib` subset (60 files, including `hashmap_fast` / `ws_server`) while
`deps` also walks sigil's transitive graph (`bayan`, `ct`, `keccak`, `freelist`,
plus `result` / `slice` / `sync*`). `deps` is authoritative because it is CI's.
`lib/` is gitignored, so none of this is a shipped change.

**Size, as a free side effect.** Same sources, same `lib/`, only the compiler
changed:

| DCE'd `programs/smoke.cyr` | 6.5.20 | 6.5.35 |
|---|---|---|
| binary | 12,130,160 B | 2,355,680 B (**−80.6%**) |
| reported large-static-data | 10,790,128 B | 798,896 B |

6.5.35 also stopped emitting the `lib/bayan.cyr` *"assigning non-pointer to typed
pointer"* warnings that 6.5.20 produced on every build.

### Fixed — release workflow could ship stale profile bundles and untested code

Two gaps in `.github/workflows/release.yml`, both pre-dating this release and both
found while wiring `--all` through:

- It ran bare `cyrius distlib`, which regenerates **only** `dist/sandhi.cyr`. A tag
  could therefore publish four stale profile bundles even though CI's drift check
  had passed on the same commit. Now `cyrius distlib --all`, and all five bundles
  plus their `.deps` sidecars ship as release artifacts and enter `SHA256SUMS` —
  which is what CLAUDE.md has described as the artifact set since 1.8.0.
- It ran only `tests/sandhi.tcyr` and `tests/h2.tcyr`. `alloc` (1.1.0) and `rpc`
  (1.2.8) were carved out and wired into CI but never added here, so a release could
  go out with either red. All four now run, matching CI and the closeout gate.

### Verified

All five CI live gates pass on the new pin, including the ones that need real
network and real TLS 1.3:

| Gate | Result |
|---|---|
| `_policy_runtime_probe` (TLS policy, live) | ALL GATES PASS — default round-trip, wrong-pin fail-closed, bogus-CA refused, loadable-wrong-CA verify-fail |
| `_https_native_loop_gate` (repeated-request P1) | 6/6 survived, no crash |
| `_https_policy_threading_gate` (1.4.6) | ALL GATES PASS — wrong pin fails closed, correct pin 200s |
| `_server_tls_probe` (server-side TLS, 1.6.8) | 8/8 trusted 200+body, untrusted rejected, 8/8 under a pinned worker, **16/16 concurrent handshakes** |
| `_server_accept_emfile_probe` (1.9.8) | 0 ms on-CPU across a 1000 ms EMFILE window (budget 250 ms) |

aarch64 cross-build produces a valid aarch64 ELF (2,871,552 B). Security scan and
docs job clean.

### Known — not introduced here, not sandhi's to fix

- `warning: undefined function 'random_bytes'` on every build. `lib/sigil.cyr` calls
  stdlib `random_bytes` but its distlib bundle does not `include "lib/random.cyr"`,
  and `random` is not a leaf any consumer declares. The call site is unreachable in
  sandhi's link (6.3.x's linker refuses *reachable*-undefined fns and this one
  passes), so it is a warning and nothing more. Present identically on 6.5.20 —
  the pin bump neither caused nor cured it. An upstream sigil-packaging gap; sandhi
  composes stdlib and does not patch a vendored bundle. Already on record as
  always-tolerated in
  [`issues/2026-06-29-cyrius-libssl-dce-reachable-undef-6.3.x.md`](docs/development/issues/archive/2026-06-29-cyrius-libssl-dce-reachable-undef-6.3.x.md).
- `src/http/h2/huffman.cyr:73` exceeds the 120-char line limit. That is the 2,570-char
  HPACK Appendix B table as a single literal, deliberate per architecture/001 and
  explicitly allowlisted in CI's lint step.
- The **deprecated libssl** link proof fails with **14** reachable-undefined functions
  (sigil's transitive crypto surface: `u256_*`, `base64_encode`, `bayan_json_get`,
  `_keccak_*`, `shake256`, `fl_alloc`/`_free`, `ct_eq_bytes*`, `ct_select`,
  `thread_local_*`, `random_bytes`). **Not a regression** — a clean resolve on 6.5.20
  reports the same 14, checked specifically for this release. The step is
  `continue-on-error` in CI and retires with the backend at 2.0; the native no-flag
  build links clean and is what all five live gates run against. Logged in
  [`issues/2026-06-29-cyrius-libssl-dce-reachable-undef-6.3.x.md`](docs/development/issues/archive/2026-06-29-cyrius-libssl-dce-reachable-undef-6.3.x.md),
  whose earlier counts (4, then 1) were snapshots of their own dates.

## [1.9.10] — 2026-08-12

### Fixed — P1: response framing reported `SANDHI_OK` with a NULL body pointer

**Reported by agnosai**, which hit it as a null dereference inside a JSON parser
two calls away, with nothing pointing back here.

`_sandhi_resp_body_copy_a` answers **0** when the allocator cannot fit
`len + 1`. Both branches of `_sandhi_resp_frame_a` assigned that result straight
into `body_ptr` and returned `SANDHI_OK` carrying the **real** `body_len`. A
caller doing exactly the right thing —

```
if (sandhi_http_err_kind(r) != SANDHI_OK) { ...bail... }
var n = sandhi_http_body_len(r);          # positive
parse(sandhi_http_body(r), n);            # ...address 0
```

— read from address 0. The guard the function already applies to `outp_cell` /
`outl_cell` a few lines above, and that `_sandhi_http_exchange_a` applies to
`rbuf`, was simply missing at this one site. Framing now returns
`SANDHI_ERR_INTERNAL`, matching those.

⚠ **This is reachable on ordinary arena-backed exchanges, not just under memory
pressure**, because `_sandhi_http_exchange_a` allocates `rbuf` **eagerly at the
full `max_response_bytes` cap** before a single byte arrives. A consumer that
sizes an arena at 5 MiB for a 4 MiB cap leaves ~1 MiB for this copy, so **every
response body over roughly 1 MiB** took the null path. agnosai's reporting sites
were a 4 MiB cap in a 5 MiB arena and a 10 MiB cap in a 12 MiB arena.

⚠ The chunked branch is covered by the same check: `_sandhi_resp_decode_chunked_a`
can leave `outp_cell` holding 0 for the same reason. A zero-length body is
unaffected — the copy still allocates its NUL byte and returns non-zero, so
`body_ptr == 0` means OOM and nothing else.

Regression test `test_response_body_oom_is_not_ok` (`tests/sandhi.tcyr`) drives a
real 8,000-byte body through a 4 KiB arena and asserts the error, then re-parses
the same bytes through a 64 KiB arena to prove framing still succeeds when it
fits. Mutation-verified: removing the guard fails it.

### Changed

- **Toolchain pinned to cyrius 6.5.20** (was 6.5.5). Full three-step; all four
  suites green (**1,250 assertions**: sandhi 683, alloc 342, h2 167, rpc 63).

## [1.9.9] — 2026-08-03

### Added — server: a serve loop can be asked to stop

**Reported by agnosai**, which reached this porting `main.rs`'s
`with_graceful_shutdown` and found there was nothing to build it on. The
consumer wrote [ADR 012](https://github.com/MacCracken/agnosai) recording that
it ships **no** graceful shutdown, because no amount of signal handling reaches
the problem: **once a `sandhi_server_run*` loop is listening, nothing can make
it return.** The loop reads no flag, its only exit is a fatal accept, and the
listen fd is a loop-local `var` that is never published — so there is no fd to
close out of band and no flag to set. A consumer could catch SIGTERM perfectly
and still sit in `accept` forever.

`sandhi_server_options_stop_flag(opts, ptr)` is the fix. `ptr` addresses one
caller-owned 8-byte slot; **any non-zero value means stop**. The loop re-reads
it between accepts and, when set, tears down and returns **0**.

**The return value is the contract.** Every serve loop returns **1** for every
failure and previously never returned any other way, so **0 now means, and only
means, "you asked me to stop, and I did."** A caller maps the two straight onto
a clean exit and a fatal one.

**Wired at all five loops**, each keeping the teardown order its fatal path
already uses — for the two pooled loops that means closing the handoff channel
*before* the listen fd, so workers' `chan_recv` returns 0 and they exit instead
of parking on a channel nobody will feed:

| Function | How it surfaces to re-read the flag |
|---|---|
| `sandhi_server_run` / `_run_opts` | SO_RCVTIMEO on the listen fd |
| `sandhi_server_run_pooled` | SO_RCVTIMEO on the listen fd |
| `sandhi_server_run_tls` | SO_RCVTIMEO on the listen fd |
| `sandhi_server_run_pooled_tls` | SO_RCVTIMEO on the listen fd |
| `sandhi_server_run_async` | already non-blocking; its idle wait polls instead |

**Blocking `accept` is the whole difficulty, and SO_RCVTIMEO is why this works
without new primitives.** A flag alone would only be read after the *next*
connection arrived, which on an idle server is never. Arming the listen fd with
`SANDHI_SERVER_STOP_POLL_MS` (100 ms) makes `accept` surface periodically with
EAGAIN — and EAGAIN was **already** classified `SANDHI_ACCEPT_RETRY`, which
`_sandhi_accept_step` handles *before* touching the failure counters. So polling
cannot walk an idle listener toward the 1.9.8 give-up bound. That pre-existing
classification is now load-bearing rather than incidental, and says so in place.

`run_async` needed different treatment: its listen fd is already non-blocking,
but it parks in `async_await_readable`, which calls `sys_epoll_wait` with a
hardcoded `-1` (`lib/async.cyr:823`) and has no timeout variant. Rather than
fork a timeout-capable copy into sandhi — CLAUDE.md's *compose, don't
reimplement* makes a missing stdlib primitive a cyrius patch, not a sandhi
feature — the idle wait becomes a bounded sleep **when and only when** a flag is
configured. The stdlib gap is filed upstream instead.

**Opt-in, and inert until opted into.** Default is 0. With no flag the listen fd
keeps its blocking-accept behaviour and every loop is bit-for-bit what it was in
1.9.8 — no timeout, no wakeups, no behaviour change for any existing consumer.
With a flag, an idle server costs ~10 wakeups/sec (one `accept` returning EAGAIN
and one flag load; no syscall storm, no allocation) and bounds shutdown at
~100 ms.

**A plain `store64` from another thread or a signal handler is sufficient.** The
serve loop only ever reads the flag, and an aligned 8-byte store is
single-copy-atomic on every target sandhi builds for — so there is nothing to
tear and no ordering to establish. This deliberately does **not** pull
`lib/atomic.cyr` into sandhi's dependency set for one flag.

In-flight requests are **not** drained: the loop stops accepting, and pooled
workers already holding a connection finish it because the channel closes rather
than the worker being killed. A caller wanting a hard bound on that tail sets
`idle_ms`.

`SandhiServerOptOff` grows 80 → 88 bytes (`SANDHI_SERVER_OPT_OFF_STOP_FLAG` at
+80). ABI-safe: `sandhi_server_options_new` / `_new_a` are the only
constructors, the size is not documented to callers, and every field is read by
fixed offset — the struct-growth test asserts all seven pre-existing fields
still round-trip.

**16 assertions, both halves mutation-verified.** `test_server_stop_returns_zero`
pre-sets the flag so the stop is deterministic — no thread, no sleep, no race —
and `test_server_stop_wakes_blocked_accept` covers the case that one cannot
reach: a server *already blocked in `accept`* on an idle listener, stopped by
another thread. Flipping the stop branch's `return 0` to `return 1` fails an
assertion; disabling the SO_RCVTIMEO arming makes the live test **hang**, which
is precisely the bug this release fixes.

### Changed

- **Cyrius pin `6.5.3` → `6.5.5`**, with `cyrius lib sync`. All 93 declared
  stdlib modules now match the 6.5.5 snapshot exactly.
- **Removed two stale vendored libs: `lib/mabda.cyr` and `lib/regex.cyr`.**
  Neither is declared in `[deps].stdlib` and neither is used — the only `mabda`
  hit in the tree is a comment, and the only `regex`-shaped symbol is
  `_sandhi_local_mc_rx_open`, a multicast *receive* helper. Because they were
  undeclared, `cyrius lib sync` never refreshed them and never removed them, so
  they sat at 6.5.3-era content and shadowed the pinned snapshot — the compiler
  said so on every build (`./lib/ shadows version-pinned … 2 bundled lib(s)
  differ`). **A green `lib sync` is not proof the tree matches the pin**; it
  syncs the declared subset and is silent about everything else.

## [1.9.8] — 2026-07-30

### Fixed — server: the accept loop spun a core forever on any persistent accept error

Every serve loop in `src/server/mod.cyr` was shaped like this, on a **blocking** listen socket:

```
while (1 == 1) { var cr = sock_accept(sfd); if (is_err_result(cr) == 0) { … } }
```

No else branch. On any persistent accept error — EMFILE, ENFILE, EBADF, EINVAL, ENOTSOCK —
that re-issues `accept(2)` immediately, forever: **100% of one core, no backoff, no bound, no
diagnostic**. Under EMFILE it is worse than a plain spin, because the pending connection is
never dequeued: the same connection is re-raced at full speed and the peer is never served.

Measured, before and after, with the new gate below: **1000 ms of CPU burned in a 1000 ms
EMFILE window → 0 ms.**

**Reported by bote**, whose http / streamable / ws / bridge transports are each a one-line
delegation to `sandhi_server_run`, so all four inherited the defect. bote 3.2.1 fixed its own
hand-rolled copy of this loop first (`_unix_accept_action` in its `src/transport_unix.cyr`);
this is the same policy generalised across sandhi's five accept sites.

**Fixed at all five:**

| Function | Loop |
|----------|------|
| `sandhi_server_run_opts` | blocking (also covers `sandhi_server_run`) |
| `sandhi_server_run_pooled` | blocking accept thread → handoff channel |
| `sandhi_server_run_tls` | blocking, per-connection handshake |
| `sandhi_server_run_pooled_tls` | blocking accept thread → handoff channel |
| `sandhi_server_run_async` | non-blocking cooperative drain |

The async loop is the subtle one. It *did* have an else branch, but it folded every errno into
"queue drained". That is right for EAGAIN and wrong for everything else: under EMFILE the
pending connection stays queued, so the listen fd stays readable, so `async_await_readable`
returns instantly and the outer loop spins at 100% CPU exactly like the blocking loops — just
one indirection further out.

**The policy** (`_sandhi_accept_action`, a pure fn of errno):

- **Transient → retry immediately**: EINTR, ECONNABORTED, EPROTO, EAGAIN. EAGAIN must never be
  slowed — it is the steady state of the async drain *and* of every loop on AGNOS, where
  `sock_accept` is non-blocking by construction.
- **Resource pressure → capped exponential backoff**: EMFILE, ENFILE, ENOBUFS, ENOMEM. 1 ms
  doubling to 250 ms, reset on any successful accept.
- **Structurally dead listener → return to the caller**: EBADF, EINVAL, ENOTSOCK, EOPNOTSUPP.
- **Unknown errnos back off rather than being treated as fatal**, so a misclassification can
  never take a working server down. This also covers AGNOS, where `sock_accept` reports both of
  its error cases as a bare `Err(1)`.

A consecutive-failure bound (200 backoffs, ~48 s once the delay reaches its cap) ends the loop
with `return 1` rather than sleeping forever on a listener that is never coming back. Both
pooled loops close the handoff channel *before* the listen socket on the way out, so workers'
`chan_recv` returns 0 and they exit instead of parking on a channel nobody will feed again.

**Behaviour change:** these loops previously never returned once listening. They now return 1
on a structurally dead listener, and on 200 consecutive resource failures. That is the point —
the alternative is an unbounded spin — but a caller that treats `sandhi_server_run*` as
`noreturn` should now check the return value.

`_sandhi_accept_step` deliberately does **not** sleep; it returns the delay and the caller
sleeps. That is what makes the give-up bound unit-testable in microseconds instead of the ~48 s
the real schedule takes.

**Added:**
- `programs/_server_accept_emfile_probe.cyr` — reproduces the defect end-to-end and is wired
  into CI. Forks a server whose `accept(2)` is guaranteed EMFILE (clamped `RLIMIT_NOFILE`,
  every descriptor but one consumed), parks a connection in its backlog, and measures the
  child's on-CPU nanoseconds over 1 s via `/proc/<pid>/schedstat`. Budget 250 ms — a 4x margin
  against the pre-fix 1000 ms, so a loaded runner cannot flip it. Skips cleanly on non-x86_64
  or a kernel without `CONFIG_SCHEDSTATS`. The unit tests cover the classifier and the state
  machine as pure functions; they cannot cover the loop wiring, which is the half that actually
  burned the core.
- 49 assertions in `tests/sandhi.tcyr` (`server/accept_policy/*`) — classification of every
  errno in each class, the backoff schedule including the 250 ms clamp, streak accounting
  (RETRY neither consumes nor resets the streak), the give-up boundary at exactly 200/201, the
  null-state fail-closed path, and that `sleep_ms` genuinely blocks. 613 → 662 assertions.

Full write-up: [`docs/development/issues/2026-07-30-accept-loop-unguarded-spin.md`](docs/development/issues/archive/2026-07-30-accept-loop-unguarded-spin.md).

**Downstream note.** A fix landing here does not reach consumers — they include stdlib's
vendored `lib/sandhi.cyr`, so bote's four transports stay affected until a cyrius release
re-vendors it from `dist/sandhi.cyr`. This was filed *by* a consumer; bumping a sandhi pin is
not enough.

**Not fixed here:** `lib/net.cyr`'s `sock_accept` issues a bare `SYS_ACCEPT = 43` with no arch
guard — the x86_64 number, correct on aarch64 only via the cyrius backend's ESYSXLAT renumber
chain (43 is `statfs` there). That is a cyrius-repo change, filed as
`cyrius/docs/development/issues/2026-07-30-net-cyr-x86-only-socket-syscall-numbers.md`.

### Fixed — tests: `tests/alloc.tcyr` did not compile against the pinned toolchain

`test_alloc_121bc_follow_err_resp_arena` called `_sandhi_http_follow_a` with 13 arguments. The
function gained a 14th — the 1.6.9 per-call request context `ctx` — and this one call site was
never updated; cyrius 6.5.x turned call-site arity from a warning into a hard error, so the
whole suite failed to compile (`'_sandhi_http_follow_a' expects 14 arguments, got 13`).

Passes `0`, the documented "no per-call context" value: the `_sandhi_reqctx_*` helpers fall
back to the module globals when `ctx == 0` (`src/http/conn.cyr`), which is also how the
`_sandhi_http_follow` back-compat wrapper spells it. Test-only — no `src/` change, so the dist
bundles are untouched.

This was **not** toolchain drift. The 13-argument form is rejected by the pinned 6.5.0 compiler
too, so the suite had been failing at the repo's own pin; the locally-installed 6.5.3 wrapper
only surfaced it.

## [1.9.7] — 2026-07-29

### Fixed — the routing path allocated per request on the no-free global bump

1.9.6 closed the *refusal* half of per-request allocation: every 400/413/501 a worker emits
before the handler runs now draws from a per-worker reject arena. It did not touch the other
half. From `fncall4(fp, ...)` onward — the user handler, and the
`sandhi_server_get_method` / `_get_path` / `_path_only` accessors that
`sandhi_router_dispatch` calls on **every** request — allocation still went to the global
bump, which never frees. For a long-running server that is growth proportional to requests
served, on the success path rather than the attack path. The module's own note has pointed at
this since routing landed: *"arena adoption … is the answer; that is the module-wide
arena-per-request adoption roadmap item"*.

**Added:**
- `sandhi_server_options_req_arena(opts, n)` / `_get_req_arena` — bytes of per-request arena
  each pooled worker gets. **Default 0 (disabled).**
- `sandhi_server_request_arena()` — the calling worker's arena, or 0 outside a pooled worker.
  Valid only for one handler invocation; the worker rewinds it before the next request.
- `sandhi_router_dispatch_a(a, ...)` and `sandhi_server_router_handler_a(a, ...)` —
  allocator-threaded. The non-`_a` forms are unchanged wrappers.

`sandhi_server_router_handler` now picks the arena up automatically when one is configured, so
a consumer already routing through it gets bounded per-request allocation by setting one option
and changing no code. Both pooled entry points (`run_pooled`, `run_pooled_tls`) publish the cap
and claim the thread-local slot before spawning any worker, matching how `_hsv_req_max` is
already published.

**Opt-in on purpose.** An arena changes *where* allocations land, and a handler that returns
pointers into it expecting global-bump lifetime would break. Setting the option is the caller
asserting their handler does not outlive the request; leaving it unset is bit-for-bit the
pre-1.9.7 behaviour.

**Known residual, not sandhi's to fix.** With the arena enabled, a 404/405 response still grows
the global bump by **exactly 16 bytes** — the `Result` that `lib/net.cyr`'s `sock_send` returns.
That is filed upstream as cyrius
`docs/development/issues/2026-07-28-sock-send-result-allocates-per-call.md` and re-confirmed
present on 6.5.0 while making this change. `tests/sandhi.tcyr::test_server_req_arena` asserts
that exact bound rather than zero, so if the stdlib fix lands the test will say so.

### Changed

- Toolchain pin moved to cyrius **6.5.0**.


## [1.9.6] — 2026-07-28

### Fixed — refusing a request grew RSS without bound; "send garbage" was a memory-exhaustion vector

Every refusal a serve loop emits — 400 on smuggling headers, and since 1.9.4 also 400 on a
truncated request, 413 on an oversized one, 501 on an unsupported transfer coding — is built
**before** the user handler is ever reached. A consumer's own arena discipline therefore
cannot cover it, and all of them used the bare `sandhi_server_send_status` /
`_send_status_c` wrappers, which draw from the **no-free global bump**.

That made malformed traffic a way to grow RSS without bound, at roughly **176 B per refused
request**, on a path an unauthenticated peer controls completely. 1.9.4 made it worse rather
than better: it fixed the silent-truncation bug by *adding three more* bare-wrapper refusal
paths, taking the pool worker from 2 to 5.

Each serve loop now owns a **reject arena**, rewound per request:

| Loop | Arena |
|---|---|
| `run_opts`, `run_tls` | one process-wide arena — both are single-flight on one thread, same discipline as the `_hsv_req_buf` they already share |
| `run_pooled` | **per worker**, worker-local, so no cross-worker reset race |
| `run_async` | the process arena, rewound at handler entry — safe because `lib/async.cyr` is run-to-completion with no preemption, the same invariant the per-handler recv buffer already relies on. Deliberately **not** the per-batch arena, whose per-conn budget (`arg 32 + buf + task 32`) is sized exactly and has no slack for a response |
| `run_pooled_tls`, `run_tls` handlers | `_sandhi_server_tls_serve_one` now builds through the arena it was **already being handed** and previously ignored for responses |

Rewind happens at the *top* of each iteration, so a request always starts with the full
budget regardless of how the previous one exited. `SANDHI_SERVER_REJECT_ARENA_CAP` is 4 KiB,
allocated once per worker — cost is 4 KiB × workers, not per request.

**Measured, and asserted in-tree.** New `test_server_reject_arena_is_flat` runs 600 refusal
responses and asserts the global-bump delta is **exactly** `600 × 16` — the 16 B being
`sock_send`'s `Result`, and nothing else. The response text no longer touches the bump at
all. The test pins the exact figure rather than "small" on purpose: if a future edit reverts
one of these calls to a bare wrapper, the number moves and the test fails.

**Known residual, upstream not ours.** That remaining 16 B is `sock_send` allocating its
`Result` on the global bump — verified at exactly 16 B/call against cyrius 6.4.86 with a
standalone probe. It applies to **every** send, successful responses included, and to every
`sock_send` consumer in the ecosystem, so it cannot be fixed from sandhi. Filed upstream.

**Still open (not this release):** `sandhi_router_dispatch`'s own 404/405 responses and
`sandhi_server_router_handler_cp`'s 500 still use bare wrappers. Closing those means a new
`sandhi_router_dispatch_a(a, ...)` public entry point, which is an API addition rather than
a patch.

### Changed

- `[package].cyrius` pin: 6.4.85 → **6.4.86** (the cut that folds sandhi 1.9.5).

## [1.9.5] — 2026-07-28

### Changed

- `[package].cyrius` pin: 6.4.83 → **6.4.85**, the v6.4.x closeout cut. Cut so the 1.9.4 request-cap
  work folds into the stdlib against a current toolchain rather than a two-release-old one.

Nothing in `src/` moved. Re-verified on 6.4.85: 593 asserts green, `fmt --check` clean across
`src/**`, `programs/*.cyr` and `tests/*.tcyr`, `cyrius vet` clean, both live server gates PASS
(`_server_body_cap_probe` 6/6, `_server_pool_probe` 6/6), all five dist bundles regenerated.

Of note for a future cut: 6.4.84 added **`chan_try_send`** (`0` enqueued / `-1` closed / `-2` full,
uniform across all three backends). sandhi's pooled servers hand accepted fds to workers over a
bounded `chan_send`, which blocks when the handoff channel is full — today that is the intended
backpressure, so nothing changes here. But it is now expressible to shed instead of block, which is
worth revisiting if a load-shedding accept policy is ever wanted.

## [1.9.4] — 2026-07-28

### Fixed — the server accepted requests it could not hold, and dispatched them anyway

`sandhi_server_recv_request` had exactly one failure value (`-1`, socket error) and
reported everything else as "here are N bytes". Three distinct situations produced
an N that was **not a whole request**, and every serve loop dispatched all three:

1. **Over the 64 KiB buffer.** The read loop is `while (have < max)`. Falling out
   the bottom meant the peer had more to send — but the fn returned `have` all the
   same, indistinguishable from a body that genuinely ended there. The handler got
   a truncated body sitting next to a `Content-Length` header claiming the full
   size. `HTTP_PAYLOAD_TOO_LARGE = 413` had been declared in this module since
   0.9.x with **zero references**; nothing ever sent it.
2. **Peer hung up mid-request.** Same `return have`, so a half-written body — or a
   header block that never terminated — reached the handler as if complete.
3. **`Transfer-Encoding: chunked` with no `Content-Length`.** This slipped past both
   existing smuggling guards (`has_cl_te_conflict` returns 0 the moment
   Content-Length is absent; `has_dup_smuggling_header` only fires on a *repeated*
   header). `content_length` then returned 0, `need_body` collapsed to the header
   terminator, and the recv returned the instant the headers landed. The handler ran
   with an **empty body** while the chunked bytes sat unread in the socket — not a
   truncated body, a silently discarded one.

Each now has a distinct outcome, so a serve loop can answer instead of guess:

| Situation | Return | Response |
|---|---|---|
| socket error | `SANDHI_SERVER_ERR_RECV` (−1, unchanged) | — |
| exceeds the cap | `SANDHI_SERVER_ERR_TOO_LARGE` (−2) | **413** Payload Too Large |
| peer hung up mid-request | `SANDHI_SERVER_ERR_INCOMPLETE` (−3) | **400** Bad Request |
| unsupported transfer coding | (dispatch-time guard) | **501** Not Implemented |

A `> 0` return is now a *guarantee* that the buffer holds a whole request. Wired
into all five serve loops — `run_opts`, `run_async`, `run_pooled`, `run_tls`,
`run_pooled_tls` — plus the TLS twin `sandhi_server_recv_request_c`, which had the
same three fall-throughs.

Refusals now **drain briefly before closing** (`_sandhi_server_drain_refused`,
100 ms / 1 MiB budget). `close(2)` with unread bytes still queued makes the kernel
send RST rather than FIN, and an RST can discard the 413 we just wrote before the
client reads it — the same reason nginx has `lingering_close`. Past either bound we
give up and let the reset happen. Not applied on the TLS path, which does not own
the fd; see the note in `_sandhi_server_tls_serve_one`.

Inbound chunked **decoding** is not part of this patch — 501 is the honest answer
until it exists (RFC 9112 §7.1). The chunked helpers in this module remain
response-side only.

### Added — `sandhi_server_options_max_request`, so the cap is policy instead of a constant

```
sandhi_server_options_max_request(opts, 10485760);   // 10 MiB
sandhi_server_options_max_conns(opts, 8);            // budget: cap × workers
```

`HSV_REQ_BUF_SIZE` (64 KiB) stays the default, so a consumer that never calls this
is byte-identical to 1.9.3. The options struct grew 64 → 72 bytes; `options_new`
seeds the field, and `get_max_request` reads anything below
`SANDHI_SERVER_MIN_MAX_REQUEST` (4096) as "unset" → the default, so a hand-zeroed
struct cannot turn every request into a 413.

**This is a memory knob.** The pooled loops allocate one buffer per *worker* and
the cooperative loop one per *in-flight conn*, so the footprint is
`max_request × max_conns`: 10 MiB against the default 128 workers is 1.28 GiB.
Raise the cap and lower the worker count together.

### Changed

- `[package].cyrius` pin: 6.4.76 → 6.4.83.
- **Consumer note.** Un-updated callers that only test `n > 0` do not break — they
  now close the connection without answering, where before they dispatched a
  corrupt request. Callers matching `n == -1` exactly should widen to `n < 0`.

### Tests

- +21 asserts in `tests/sandhi.tcyr` (572 → 593): cap accessors and floor
  behaviour, the 64 → 72 byte struct growth preserving every prior field, the
  TE-only case slipping past both old guards, and the sentinels staying distinct.
- New `programs/_server_body_cap_probe.cyr` — live loopback gate asserting the
  status **on the wire** across two pooled servers: under-cap 200 with the body
  intact, over-cap 413, TE-only 501, CL+TE 400 (regression), oversized *header*
  block 413, and the same 8 KiB request answered 200 by a server with the default
  cap — proving the status comes from configured policy, not a fixed ceiling.
- `programs/_server_pool_probe.cyr` re-run green (no regression in routing,
  pooling, or slow-client isolation).

## [1.9.3] — 2026-07-24

### Fixed — the streaming download API could not send request headers, making it useless for authenticated fetches

`sandhi_http_download_sink_a` hardcoded `var h = 0;` — the request-header handle was
never a parameter. So the **one API that does not buffer the whole body into memory**
could not send `Authorization: Bearer …`, and therefore could not fetch a private
registry blob: precisely the case it exists for. Every authenticated streaming
download 401'd.

The plumbing underneath was already right — `_sandhi_dl_open_drain_a` has always taken
a `headers` argument and forwarded it into `_sandhi_client_build_request_a`. Only the
public entry points withheld it. The fix threads the handle through:

```
sandhi_http_download_sink_headers_a(a, url, cb, ctx, headers, opts)
sandhi_http_download_sink_headers  (url, cb, ctx, headers, opts)
sandhi_http_download_headers_a     (a, url, fd, headers, opts)
sandhi_http_download_headers       (url, fd, headers, opts)
```

**Purely additive** — the four pre-1.9.3 signatures remain as wrappers passing
`headers = 0`, so no consumer has to change to upgrade.

The cross-authority redirect strip (`_sandhi_strip_sensitive_headers_a`, which drops
Authorization/Cookie when a redirect crosses authorities) was already correct; it
simply never had anything to strip. It is now load-bearing, and covered by a test —
this matters for registries, which 307 blob fetches to a pre-signed CDN URL where the
bearer token must *not* follow.

Verified end-to-end against Docker Hub: token → manifest → **streamed blob to an fd
across the CDN redirect**, and the downloaded bytes' SHA-256 matches the registry
digest exactly. The A/B is unambiguous — same URL, **200 with the token, 401 without**.
`programs/_download_probe.cyr` gains that as a gate, including the unauthenticated
contrast run so it cannot pass vacuously if the registry ever stops requiring auth.

Filed by **stiva**, whose roadmap §B registry client had to ship on the buffered path
because of this.

### Fixed — an over-cap response was reported as a connection failure

`_sandhi_http_recv_framed` returned the same `0 - 1` for two unrelated conditions:
"the response outgrew the caller's `max_response_bytes`" and "the socket read failed".
The buffered client mapped `< 0` to `SANDHI_ERR_CONNECT`, so a response that was merely
**too big** was reported as a **dropped connection** — sending callers to debug the
network layer for what is a configuration limit. With the default cap at 256 KiB, any
larger body hit this.

The cap case now returns its own sentinel (`_SANDHI_RECV_CAP_EXCEEDED`, distinct from
both the generic read error and the `0 - 2` must-close/complete-response sentinel), and
both client paths map it to **`SANDHI_ERR_PROTOCOL`** — the response is unusable as
framed, but the connection was fine. On the keep-alive path the connection is closed
rather than returned to the pool, since a partly-drained response leaves the socket off
a message boundary.

Note this is a **diagnosis** fix, not a behavior change: an over-cap response was and
remains a hard error, not a truncation. Callers that need a bigger body should raise
`max_response_bytes` or — now that it works — use the streaming download API.

### Added — tests

11 new assertions (sandhi suite 561 → 572): headers reaching the built request bytes,
the header-less wrappers inventing nothing, the cross-authority Authorization strip,
and the cap sentinel's distinctness from the other two. Unit tests stay network-free per
project convention; the live checks are the `programs/_download_probe.cyr` gate above.

## [1.9.2] — 2026-07-24

### Fixed — the DNS resolver could not follow CNAMEs, so CNAME-led hosts did not resolve at all

`_sandhi_resolve_parse_response_a` (and its AAAA twin) accepted an answer record only when its
**owner name equalled the question name**. That check is the anti-answer-substitution guard and
is correct as far as it goes — but it also rejected the ordinary case where the answer arrives
as a CNAME chain:

```
Q:  auth.docker.io           A
A1: auth.docker.io    CNAME  <cdn-name>
A2: <cdn-name>        A      172.64.144.78     <- owner != question, so this was skipped
```

Every A record in such a response was discarded, the parser returned `-1`, and the caller
surfaced `SANDHI_ERR_DISCOVERY` — indistinguishable from "no such host". The old comment framed
this as "CNAME support is post-v1 unless a consumer needs it", but the effect was not a missing
optimization: **the affected hosts were simply unreachable.** Measured on the real resolver
before/after, same binary otherwise:

| Host | before | after |
|---|---|---|
| `auth.docker.io` (Docker Hub token endpoint) | FAIL | 172.64.144.78 |
| `public.ecr.aws` | FAIL | 99.83.145.10 |
| `mcr.microsoft.com` | FAIL | 150.171.69.10 |
| `registry-1.docker.io` · `ghcr.io` · `quay.io` | ok | ok |

Note the shape of the Docker Hub failure: the *registry* host resolved fine while its **auth
realm** did not, so a pull authenticated against Hub failed at the token step with a discovery
error — the confusing half-working case.

Both parsers now walk the chain, per RFC 1034 §3.6.2: start at the question name, accept an
A/AAAA owned by the name currently being followed, and when only a CNAME owned by it is present,
advance to that CNAME's target and rescan. A shared `_sandhi_resolve_find_rr_a` does one
answer-section pass per hop.

**The security property is unchanged.** A record is accepted only if its owner is the name
currently being followed, and that name only ever advances along CNAMEs whose owner we matched
ourselves — a crafted packet still cannot substitute an answer for an unrelated host. Two things
were added on top: the chain is bounded by `_SANDHI_RESOLVE_MAX_CNAME_HOPS` (8) so a hostile
cycle (`a CNAME b`, `b CNAME a`) terminates instead of spinning, and RDATA is now bounds-checked
against the packet length for *every* record type (the old code bounded only the fixed 4/16-byte
A/AAAA payloads, so a truncated RR of another type could advance the cursor past the buffer).

A direct answer still wins over a CNAME when a response carries both, even if the CNAME is
listed first.

**6 new tests** over hand-built wire packets — chain followed (A and AAAA), direct answer
preferred, unrelated-owner A still rejected, and a cyclic chain terminating. The resolver's
existing coverage tested TXID mismatch and a direct A record, so the CNAME path had none.

### Changed — cyrius pin `6.4.70 → 6.4.76`

Maintenance bump to the current toolchain; the pin had trailed by six patches and every build
warned about the drift. No source change was required. Re-vendored `lib/` (`cyrius lib sync`).

Also cleaned four **undeclared** bundles out of `lib/` — `niyama` 1.0.5, `vani` 1.1.1,
`yantra` 1.0.0, and `sandhi` 1.9.0 (a stale copy of *this library*, shadowing itself). None
appears in `[deps].stdlib`, so `cyrius lib sync` never refreshed them, and each was **older than
the version in the pinned snapshot it was shadowing** — `./lib/` takes precedence, so the build
was silently compiling against stale vendored code. `lib/` is gitignored precisely because it is
meant to be reproducible from the manifest; it now is. The shadow warning is gone.

**Verified under the new pin**: 1133 assertions across the four suites, `CYRIUS_DCE=1` build OK,
all 7 fuzz harnesses green, plus the live A/B resolution check above.

### Fixed — peer API used a hardcoded syscall number and **fabricated addresses** off x86-Linux

`sandhi_server_peer_sockaddr` called the hardcoded **x86_64-Linux** number 52. cyrius's stdlib
uses **per-arch** syscall numbers, and an untranslated number does not error — it invokes a
*different* syscall. On **aarch64, 52 is `fchmod(fd, mode)`, and it SUCCEEDS**: the function
returned 1 ("got it") with the sockaddr buffer **never written**, so `sandhi_server_peer_ip`
handed back **uninitialized stack**. A rate limiter keyed on that is not a rate limiter — and
it failed *quietly*. macOS-arm64 was affected the same way. This file's own comment claimed the
number was "translated by the Mach-O backends the same way net.cyr's socket band is" — it was
**not**; `getpeername` was missing from every translation table until cyrius 6.4.64.

Now calls the stdlib's per-arch **`sys_getpeername`** wrapper (requires **cyrius >= 6.4.64**;
pin bumped to 6.4.70, `./lib/` re-vendored): x86-Linux 52 · aarch64-Linux 205 · macOS via the
EMACHO xlat → BSD 31 · Windows fail-closed `-ENOSYS` (the existing `r < 0` guard already turns
that into "unknown", so the documented contract is unchanged) · AGNOS unchanged (early-return
`0`, no BSD getpeername there).

**Defence-in-depth:** `sandhi_server_peer_ip` / `sandhi_server_peer_port` now **zero** their
16-byte sockaddr buffer before the call, so a future unrouted target degrades to `0.0.0.0`
("unknown") instead of leaking stack contents — this contains the *class*, not just this
instance.

Consumer: `yeo-cy-test` per-IP rate limiting on an Argon2id `/api/login` (~244 ms/attempt, a
request-amplification lever without throttling). Resolves cyrius
`issues/2026-07-14-sandhi-peer-api-use-stdlib-getpeername.md`.

## [1.9.0] — 2026-07-14

**Peer address for server handlers + cyrius pin `6.4.49 → 6.4.63`.** A handler could reach
the transport (`sandhi_server_conn_fd`) but had no way to learn *who* it was talking to, so
anything keyed on the client — per-IP rate limiting, lockout/backoff on repeated auth
failures, access logs with a source address — was impossible to build on sandhi. **Filed by
yeo-cy-test** (SecureYeoman's Cyrius port): its `/api/login` runs Argon2id at ~244 ms of CPU
per attempt, which is a request-amplification lever without per-IP throttling — the consumer
could cap *concurrency* but not attribute attempts to a source.

**New API** (`src/server/mod.cyr`, in the `[lib.server]` profile): `sandhi_server_peer_ip(fd)`
/ `sandhi_server_peer_port(fd)` for a raw fd, `sandhi_server_conn_peer_ip(conn)` /
`sandhi_server_conn_peer_port(conn)` over the SandhiConn seam (works for **both** the
plaintext and TLS transports — both carry the raw fd), the primitive
`sandhi_server_peer_sockaddr(fd, out16)` (caller-owned buffer → allocates nothing,
thread-safe), and `sandhi_server_ip4_str(ip)` for dotted-quad logs / rate-limit keys. IPv4
is packed in net.cyr's existing `addr` convention (127.0.0.1 → `0x0100007F`, the same form
`sock_connect` takes and `sandhi_net_parse_ipv4` returns), assembled byte-wise so it does
not depend on host endianness.

**Implemented over `getpeername(2)` on the fd the conn already holds** rather than by
capturing the address at accept. The kernel *does* fill the peer sockaddr at `accept(2)` —
the stdlib's `sock_accept` (`lib/net.cyr`) passes a buffer and then discards it — but `lib/`
is the vendored stdlib and not sandhi's to change; `getpeername` needs no accept-path
surgery, is identical across both seams, and stays correct if a conn is ever adopted from
elsewhere. Cost is one cheap syscall per call (callers needing it per-request should hoist
it out of hot loops). Linux x86_64 syscall number, translated by the Mach-O backends the
same way net.cyr's socket band is. **AGNOS reports "unknown" (0)** — its socket model is
conn-id based with no BSD `getpeername` — and the contract is explicit: **0 means unknown;
callers must fail open or fall back, never treat it as a real peer.**

**Verified**: **1126 assertions green** (sandhi 540 → **554** / h2 167 / alloc 342 / rpc 63).
The peer test is a *real* loopback TCP connection with the client bound to a **known** port,
so the reported peer port is checked against a value we chose — asserting "non-zero" would
have passed on a garbage read. It also asserts the client's peer is the *listener's* port,
which is what distinguishes a correct `getpeername` from a `getsockname` mix-up, and that
bad fd / null conn report 0 rather than a fabricated address. Both sockets set
`SO_REUSEADDR`: without it a `TIME_WAIT` from the previous run fails the bind and the test
**silently degrades to a skip** — caught here only because the assertion count dropped 9 → 1
(554 → 546). Runs twice back-to-back at full count. Five dist bundles regenerated at v1.9.0;
smoke build + run OK.

**Pin `6.4.49 → 6.4.63`** (latest; folds sigil 3.12.0 / the version-aware lib-freshness
check). `lib/` re-synced to the 6.4.63 snapshot; no source change was required by the jump —
the 1112-assertion baseline was green on 6.4.63 *before* this feature landed.

## [1.8.2] — 2026-07-11

**Fuzz-harness suite for the untrusted-input parsers + a gating `cyrius fuzz` CI
step.** The cyrius 6.4.49 toolchain (pinned since 1.8.0) ships a `cyrius fuzz`
runner for `fuzz/*.fcyr` harnesses — and sandhi, whose entire job is parsing bytes
off the network, had none. This adds a first round of hand-authored adversarial
harnesses over the seven highest-value parsers and wires `cyrius fuzz` into CI so a
crash / hang / OOB-fault reds the build. No `src/` change; no pin change (stays
6.4.49). **All seven green — no defect surfaced** (the parsers are robust to this
corpus); the deliverable is the regression guard + the infrastructure.

### Added — `fuzz/` (7 harnesses, run by `cyrius fuzz`)

- **`url.fcyr`** — `sandhi_url_parse`: scheme/host/port split, CR-LF-NUL injection
  (0.7.1 hardening), port overflow, 64 KB random.
- **`headers.fcyr`** — `sandhi_headers_parse`: missing colons, lone CR/LF, 400-header
  count pressure, 9 KB values, structured + raw random.
- **`response.fcyr`** — `sandhi_http_response_parse`: **the chunked decoder**
  (`_sandhi_chunk_parse_size`, home of the 1.6.5 split-CRLF spin bug) via adversarial
  chunk sizing / extensions / >64-bit-hex overflow / short data / missing terminator,
  plus Content-Length (huge / negative / non-numeric / duplicate) and close-delimited.
- **`dns.fcyr`** — `_sandhi_resolve_parse_response` (+ AAAA): name-compression
  **pointer self-loops / ping-pong / OOB pointers** (the 32-hop-guard surface),
  RDLENGTH overflow, huge ANCOUNT, truncation.
- **`hpack.fcyr`** — `sandhi_hpack_decode_field`: illegal index 0, **multi-byte
  integer (varint) continuation bombs**, huge Huffman-literal lengths, truncated
  literals, malformed streams (with a no-forward-progress break).
- **`sse.fcyr`** — `sandhi_sse_parse`: multiline data, colon-less lines, bare CR,
  non-numeric `retry`, embedded NUL, huge fields, biased + raw random.
- **`json.fcyr`** — `_sandhi_json_path_range` / `sandhi_json_get_string`: deep
  nesting (recursion / stack-overflow probe to 20 k), unbalanced braces, huge
  strings, truncation, biased + raw random paths.

### CI

- **`.github/workflows/ci.yml`** — a gating **Fuzz harnesses** step runs `cyrius
  fuzz` after the four unit suites. Deterministic (fixed PRNG seeds, no network /
  no time), so it can't flake; a crash / hang / OOB-fault in any parser reds CI.

## [1.8.1] — 2026-07-11

**Concurrent server-TLS unblocked — `sandhi_server_run_pooled_tls` is now safe
above one worker (`max_conns > 1`).** A follow-on to 1.8.0's cyrius `6.4.49` pin
(no further pin change): that toolchain folds a fixed **sigil 3.11.1**, so the
multi-worker HTTPS pool's long-standing concurrency limit is lifted. The only
`src/` change is a guidance comment — **1112 assertions green** (sandhi 540 / h2
167 / alloc 342 / rpc 63, unchanged); native + `CYRIUS_DCE=1` smoke OK; lint 0/0
across `src/`; the `_server_tls_probe.cyr` `[1]`–`[4]` gate green (`[4]` **16/16**
over repeated runs).

### Changed — concurrent server-TLS now safe (`max_conns > 1`)

- The 1.8.0 cyrius `6.4.49` pin folds **sigil 3.11.1**, whose crypto primitives
  auto-assign a **private crypto-scratch lane per thread** in `cbank()` (since
  sigil 3.9.7). This fixes the **2026-06-28 concurrent-TLS-handshake
  process-global scratch race** that made `sandhi_server_run_pooled_tls` unsafe
  above one worker (SIGSEGV / ECONNRESET on two simultaneous handshakes). **No
  sandhi source change was needed for the crash** — the lane is assigned
  automatically on first crypto use, so each worker thread gets its own.
- **`src/server/mod.cyr`** — the `sandhi_server_run_pooled_tls` header's
  `max_conns = 1` directive is **relaxed**: `max_conns > 1` is now supported for
  HTTPS (this is the only `src/` change, a guidance comment).
- **`programs/_server_tls_probe.cyr`** — `[4]` (16 genuinely-simultaneous
  handshakes against a 4-worker pool) **promoted from a non-gating watch to a
  gate**: it was **0/16** through 1.7.0 / cyrius 6.3.5 and is now **16/16**
  (stable over repeated runs), so a shortfall now reds CI. Closes the roadmap
  "wait-for-upstream (sigil)" item.

### Stdlib

- Post-fold maintenance unchanged: `dist/sandhi.cyr` + the four profile bundles
  regenerated at 1.8.1; the cyrius-side slot refreshes `lib/sandhi.cyr` from it.

## [1.8.0] — 2026-07-11

**Toolchain refresh + dependency streamline + profile breakout bundles.** A
maintenance-and-packaging release: bumps the cyrius pin and the crypto/tracing
deps to their latest tags, drops the now-redundant hand-declared transitive deps
that cyrius 6.4.x resolves automatically, and formalizes profile-scoped `distlib`
bundles so a consumer of one slice can pull a fraction of the full library. No
source-logic change — **1112 assertions green** (sandhi 540 / h2 167 / alloc 342
/ rpc 63, unchanged); native + `CYRIUS_DCE=1` smoke OK; lint 0/0 across `src/`.

### Changed — toolchain + dependencies

- **Cyrius language pin `6.4.33` → `6.4.49`** (latest). Native + DCE link proofs
  and all four suites pass clean on the new pin; only the always-tolerated
  `sys_chdir` / `random_bytes` unreachable-undefs remain on the native path.
- **`sigil` `3.11.0` → `3.11.1`, `sakshi` `2.4.3` → `2.4.5`** — both the latest
  tags, resolved automatically from the 6.4.49 toolchain snapshot (no explicit
  pin needed; a clean `rm -rf lib cyrius.lock && cyrius deps` picks them up).
- **Streamlined `[deps] stdlib`** — dropped the five hand-declared sigil
  transitive deps (`bayan`, `freelist`, `ct`, `keccak`, `thread_local`). cyrius
  6.4.x resolves a dependency's own transitive graph, so a clean re-resolve pulls
  all five into `lib/` on sigil's behalf and the `CYRIUS_DCE=1` link stays green.
  The historical single-pass ordering workaround ("bayan must precede sigil") is
  gone with them; `base64` for `src/rpc/appium.cyr` still resolves through bayan's
  compat alias, now transitively rather than via an explicit entry.
- **`cyrius.lock` no longer generated** — with sigil/sakshi vendored from the
  toolchain snapshot rather than pinned git deps, no `[deps.NAME]` git entries
  remain to lock (the lockfile was always untracked; nothing to commit).

### Added — profile breakout bundles (`dist/sandhi-<profile>.cyr`)

- **Four `[lib.<profile>]` sections** in `cyrius.cyml` drive
  `cyrius distlib <profile>`, each emitting a subset bundle so a consumer of one
  slice pulls a few thousand lines instead of the full ~14k-line
  `dist/sandhi.cyr`. Each module list is a strict subset of `[lib].modules` in
  the same single-pass order, so regenerating reproduces the previously
  hand-generated 1.7.x bundles **byte-for-byte** (modulo the version stamp).

  | Profile | `dist/` output | Lines | Slice |
  |---------|----------------|-------|-------|
  | `tls` | `sandhi-tls.cyr` | ~2.1k | TLS policy (pin / mTLS / trust-store / ALPN) |
  | `server` | `sandhi-server.cyr` | ~3.2k | HTTP/HTTPS server |
  | `rpc` | `sandhi-rpc.cyr` | ~8.2k | JSON-RPC dialects over the HTTP client |
  | `discovery` | `sandhi-discovery.cyr` | ~7.0k | service discovery (mDNS / daimon / chain) |

  Additive packaging only — no source moved and the full `dist/sandhi.cyr` is
  unchanged in scope.

### Stdlib

- Post-fold maintenance unchanged: `dist/sandhi.cyr` regenerated at 1.8.0 and the
  cyrius-side slot refreshes `lib/sandhi.cyr` from it. The profile bundles are
  sandhi-repo artifacts for direct consumers; they don't alter the fold.

## [1.7.3] — 2026-07-09

**Cyrius language pin `6.4.32` → `6.4.33`.** Completes the 1.7.2 pin refresh: 1.7.x's
native-TLS large-response fix depends on the partial-record `READ_HOLD` hold buffer,
which shipped in cyrius **6.4.33** (not the 6.4.32 that 1.7.2 pinned) — so a consumer
building against pristine 6.4.32 stdlib would still hit the original bug. Validated:
`cyrius deps` + the native `CYRIUS_DCE=1 cyrius build programs/smoke.cyr` link proof
pass clean against 6.4.33, and the `READ_HOLD` offsets are present in the resolved TLS
stdlib. No source or dist behavior change beyond the version string.

## [1.7.2] — 2026-07-09

**Cyrius language pin refreshed `6.3.5` → `6.4.32`.** A maintenance bump keeping
sandhi's toolchain pin current with the shipping cyrius release (the pin had
trailed by a full minor). Validated: `cyrius deps` + the native `CYRIUS_DCE=1
cyrius build programs/smoke.cyr` link proof pass clean against 6.4.32 — only the
always-tolerated `sys_chdir` / `random_bytes` unreachable-undefs remain on the
native path; the deprecated `-D CYRIUS_TLS_LIBSSL` backend's reachable-undef
warnings are unchanged and non-gating (cyrius issue
`2026-06-29-cyrius-libssl-dce-reachable-undef-6.3.x`, retires at sandhi 2.0). No
source or dist behavior change beyond the version string — the 1.7.1 native-TLS
record-layer fix ships unchanged.

## [1.7.1] — 2026-07-09

**Native-backend HTTPS large responses now work (root cause + efficiency
companion to a cyrius stdlib TLS fix).** Fetching any real-world HTTPS URL over
the **sovereign native TLS backend** failed for responses whose body arrived in a
full 16 KB TLS record (i.e. essentially every non-trivial page); small responses
(e.g. `example.com`) slipped through, so the failure looked host-specific but was
purely **response-size**-dependent. Root-caused to the stdlib native TLS record
layer (see below); consumers on the libssl backend were unaffected, which is why
the bote/daimon web tools masked it behind a libssl fallback.

### Changed — `src/http/pool.cyr`

- **`_sandhi_http_recv_framed` reads in whole-TLS-record steps** (`step` 4096 →
  16384). This is an **efficiency** change, not a correctness one: the native
  `tls_read` now delivers partial records and holds any remainder (like libssl
  always has), so a sub-record `ask` is correct — but a record-sized `ask` lets
  each `tls_read` return a whole record in one call instead of several
  hold-buffer slices, cutting recv/decrypt round-trips on large responses. (The
  prior 4096 step is what first *exposed* the stdlib bug: a full record could not
  be delivered into a 4 KB ask.)

### Requires — cyrius stdlib TLS fix (folds into the toolchain)

The load-bearing fix is in the **stdlib native TLS module** (`lib/tls_native_*`),
which sandhi vendors from the toolchain — it is **not** sandhi-owned source, so it
ships via a cyrius toolchain release, not this crate. Two defects, both fixed:

- **Off-by-one in the record-decrypt output buffer** (`tls_native_read` /
  `tls_native_record_open`). A maximum-size TLS 1.3 record decrypts to an inner
  plaintext of `content(2^14) + inner-content-type byte` = **16385** bytes, but
  the decrypt scratch + `out_max` were sized at `TLS_RECORD_MAX_PLAINTEXT`
  (16384). Any peer sending a full record tripped `TLS_ERR_BUFFER_FULL`,
  discarding the decrypted record **after** its AEAD sequence had advanced —
  wedging the connection. Fixed by sizing the decrypt buffer to
  `TLS_RECORD_MAX_CIPHERTEXT` (16640) and re-asserting the RFC 8446 §5.4 content
  limit with an explicit `record_overflow` guard.
- **`tls_native_read` now delivers partial records.** It buffered "whole record
  or `TLS_ERR_BUFFER_FULL`", so a caller reading in sub-record chunks (an h2
  9-byte frame header, the tail of a bounded response buffer, any small ask)
  still wedged and silently lost the decrypted record. It now delivers up to
  `maxlen` and **holds the remainder** in the ctx, honoring its documented "up to
  maxlen" contract for every caller and chunk size.

Verified end-to-end on the native backend against real hosts (anthropic.com,
secureyeoman.ai, robertmaccracken.com, cyriusb.com — 200 with byte-lengths
identical to libssl) and via sub-record reads down to a 9-byte ask. Two
independent adversarial reviews (the first caught an incomplete first cut).

## [1.7.0] — 2026-06-29

**Two yeo-cy-test (SecureYeoman → Cyrius) consumer-filed bugs + cyrius pin
`6.2.37 → 6.3.5`.** Both surfaced adopting `sandhi_server_run_pooled_tls` + the h2
client against folded sandhi in cyrius 6.3.x. The pin bump is a parity move (the
fixes are pure sandhi-side composition; no new cyrius primitive), but 6.3.x's
linker now **refuses to emit a binary with reachable-undefined functions** (was a
NOP'd warning), which surfaced an incomplete include list in `tests/alloc.tcyr`.

### Fixed — `src/http/h2/dispatch.cyr`

- **h2-promote IPv6 conn-open arity.** The h2-promotion IPv6 branch called the
  9-arg `_sandhi_conn_open_v6_fully_timed_a` with only 8 args — it missed the
  trailing per-call request `ctx` added in the 1.6.9 thread-safety change (the
  IPv4 sibling and `client.cyr`'s IPv6 call were updated; this branch was missed).
  Result: a build warning for every consumer (`expects 9 arguments, got 8` out of
  the folded `dist/sandhi.cyr`) and, on the IPv6 + h2-promote client path, the 9th
  slot read as a garbage `ctx`. h2-promote threads no request context, so it now
  passes `0` (the ctx==0 fallback — identical to what the IPv4 sibling's public
  `sandhi_conn_open_fully_timed_a` defaults to). Closes
  `docs/development/issues/2026-06-28-h2-promote-v6-conn-open-arity.md`.

### Fixed — `src/server/mod.cyr` (doc-correctness) + `programs/_server_tls_probe.cyr`

- **Misleading `sandhi_server_run_pooled_tls` concurrency comment.** The header
  claimed concurrent TLS handshakes were "validated by the live gate" and that
  "the only shared mutable state is the CAS-locked allocator" — both false. The
  gate's [1]-[3] checks are *sequential* handshakes plus a *plaintext* isolation
  socket, so genuinely-simultaneous handshakes were never exercised; and the TLS
  handshake drives sigil, whose crypto primitives use process-global scratch — so
  two parallel handshakes race → ECONNRESET/SIGSEGV. The comment invited consumers
  to set `max_conns > 1` for HTTPS and inherit a crash. Corrected to state
  concurrent TLS handshakes are **not yet safe**, recommend `max_conns = 1` for the
  TLS pool, and cross-reference the upstream sigil issue
  (`2026-06-28-concurrent-tls-handshake-global-scratch-race`). The plaintext pool
  `sandhi_server_run_pooled` is unaffected (no sigil scratch on its path). Root
  crash is sigil's; this is the doc/gate-correctness half. Closes
  `docs/development/issues/2026-06-28-pooled-tls-misleading-concurrency-comment.md`.
- **Gate now exercises concurrent handshakes (`[4]`, non-gating watch).**
  `_server_tls_probe.cyr` gained a `[4]` check that forks pairs of clients
  handshaking at the same instant — the multi-worker pool's core promise. Because
  the underlying race is an unfixed upstream sigil defect, `[4]` reports a
  **KNOWN-LIMITATION** and does **not** fail CI (a shortfall is expected today;
  live run: 0/16 survived, confirming the crash). When sigil is fixed all pairs
  survive and the watch should be promoted to gating (instructions in the `[4]`
  block). `[3]` relabelled "accept-loop isolation" since its silent socket is
  plaintext, not a concurrent TLS handshake.

### Fixed — `tests/alloc.tcyr`

- **Complete the include list for cyrius 6.3.x's stricter linker.** 6.3.x refuses
  to emit with reachable-undefined functions; the subset suite included the h2
  dispatch path but not `src/tls_policy/apply.cyr` (policy pre/post-open helpers)
  or `src/tls_policy/alpn.cyr` (`sandhi_conn_alpn_is_h2`) it references. Added both
  (mirrors `tests/sandhi.tcyr`); no assertion change (342 still green).

### Toolchain

- **cyrius pin `6.2.37 → 6.3.5`.** Parity bump to latest; clean deps re-resolve
  (`rm -rf lib cyrius.lock && cyrius deps`), all four suites green (1112
  assertions: sandhi 540 / h2 167 / alloc 342 / rpc 63), native DCE build OK,
  lint 0/0.
- **Deprecated libssl smoke build is now non-gating in CI.** 6.3.x's
  reachable-undefined linker error fails the `-D CYRIUS_TLS_LIBSSL` link-proof:
  the libssl config leaves 4 of sigil's transitive crypto symbols
  (`thread_local_init/set/get`, `ct_select`) reachable-but-unlinked — a cyrius-side
  DCE artifact of the libssl `#ifdef`, NOT a sandhi/sigil source defect (the native
  build links them all and is the real link proof). The CI step is now
  `continue-on-error`; filed cyrius-side
  (`issues/2026-06-29-cyrius-libssl-dce-reachable-undef-6.3.x.md`), and the step
  drops entirely at the 2.0 libssl retirement. No source/FFI workaround.

## [1.6.13] — 2026-06-24

**Client connections silently lost their socket fd (server/client `SandhiConnOff`
symbol collision).** `src/server/mod.cyr` defined an `enum SandhiConnOff` whose
members reused the exact names of the client conn struct's enum in
`src/http/conn.cyr` — but with different offsets (`SANDHI_CONN_OFF_FD = 16` server
vs `8` client). Under cyrius single-pass "last definition wins", every client TU
resolved `SANDHI_CONN_OFF_FD` to `16`, colliding with the client's own
`SANDHI_CONN_OFF_TLS_CTX = 16`: `_sandhi_conn_finalize_*` wrote the real fd at
offset 16, then immediately wrote `tls_ctx` (0) to the same slot, zeroing the fd.
Result: every client request (`sandhi_http_post` / `sandhi_http_stream`) went to
**fd 0** instead of the socket — connect succeeded, but the gateway received
nothing (and in an interactive tty the raw request echoed to the screen). Fix:
namespace the server struct's offsets to `SANDHI_SRVCONN_OFF_*` (enum renamed
`SandhiServerConnOff`) so the names no longer collide; the kind values
(`SANDHI_CONN_PLAIN`/`_TLS`, identical in both) stay shared. **`src/server/mod.cyr`
only; pin stays 6.2.37.** See `docs/development/issues/2026-06-24-server-conn-off-fd-collision.md`.

## [1.6.12] — 2026-06-23

**Default mDNS resolver now actually receives (QU two-socket fix).** The default
unicast-response (QU) `.local` resolver `sock_connect`ed to the mDNS group then
`sock_recv`ed on the *same* socket — so Linux's connect()-source-filter dropped
every reply (the answer arrives from the responder's own unicast IP, not the
group: the 1.5.4 bug, never fixed on the QU path). A second latent bug compounded
it: the query used a random TXID, but mDNS responses carry ID=0 (RFC 6762 §18.1),
so even a received reply would have been rejected on ID mismatch. The 1.5.5 QM
fix didn't transfer trivially — a QU reply is unicast to the *querier's source
port*, not the group — so this needed a tailored two-socket setup. **`src/discovery/local.cyr`
only; pin stays 6.2.37.**

### Fixed — `src/discovery/local.cyr`

- **Two-socket QU receive.** Factored a shared `_sandhi_local_query_2sock_a(a,
  name, qclass_hi, tx_port)` helper (the module was reordered so the RX/recv
  helpers precede the default resolver). RX is **unconnected**, bound to 5353 +
  `SO_REUSEPORT` + group-joined — it sees the answer from any source. TX is
  connected to the group (send-only). For QU it binds the TX to **5353** so the
  responder's unicast reply lands on the RX's port; the connect()-filter on the TX
  rejects that reply (source ≠ group), so it falls to the unconnected RX. The
  group-join also catches a multicast answer. Query **ID = 0** now. The opt-in QM
  resolver (1.5.5) now shares this helper (`qclass_hi=0x00, tx_port=0` — ephemeral
  TX; byte-identical behaviour, verified by its existing loopback gate).
- **`sandhi_discovery_local_available()` is AGNOS-aware** (returns 0 on AGNOS).
  The default resolver now joins the multicast group, so it shares the QM
  resolver's AGNOS limitation (the net multicast helpers return −1 there → a clean
  miss); Linux/macOS unchanged (1). No verb signature change.

### Verified

- **1112 assertions green** (sandhi 540 / h2 167 / alloc 342 / rpc 63; sandhi 539
  → 540: the new `discovery/local/qu_unicast` loopback gate — an unconnected RX
  bound to a port receives a **unicast** datagram even with a connected TX
  coexisting on the same port via `SO_REUSEPORT`, the dispatch crux; a regression
  to a single connect()ed socket drops the reply and fails it). The QM loopback
  gate + the discovery smoke still pass (no regression from the refactor). Smoke +
  `CYRIUS_DCE=1` builds OK; `cyrius lint src/discovery/local.cyr` 0/0;
  `dist/sandhi.cyr` regenerated at v1.6.12. **Live-LAN note**: validation is via
  the loopback dispatch gate (the same standard 1.5.5 used) + the structural
  argument — this environment had no mDNS responder reachable (avahi-daemon not
  running). Closes the Batch C QU-mDNS item.

## [1.6.11] — 2026-06-23

**Native custom-trust-store enforcement proven by VERIFY-fail, not just
load-fail.** The 1.6.0 live gate proved native enforces a custom trust store by
*refusing* a bogus one — but via a **load failure** (`[4]` passes
`/nonexistent/ca.pem`, so the open aborts pre-handshake when the file can't
load). That left the actual question unproven: does native *verify the server
chain against the custom anchor*, or could the system trust leak through? This
adds the stronger proof. **Test-only — no `src/` change, no public surface
change, no new fixture.**

### Added — `programs/_policy_runtime_probe.cyr`

- **Gate `[5]` — loadable-but-wrong CA → handshake verify-fail.** Sets the custom
  trust store to `programs/_tls_fixtures/cert.pem` — a real, parseable Ed25519
  cert (already the `_server_tls_probe` client trust anchor, so proven-loadable)
  that signs the *local* fixture, **not** one.one.one.one. So the store loads
  cleanly, and — verified live on cyrius 6.2.37 — the custom store **replaces**
  the system trust, so the public CA that actually signs one.one.one.one is no
  longer trusted and the chain verification rejects: the open is refused with
  `err=TLS`. Opening here would mean native loaded the custom anchor but never
  verified against it (system store leaked through, or verify skipped) — a
  security regression `[4]`'s load-fail case cannot catch. New exit code `6`
  (loadable wrong-CA opened → security). Closes the Batch C native-trust-store
  verify-fail wiring-proof item.

### Verified

- The gate runs green live against **1.1.1.1 / one.one.one.one:443** on cyrius
  6.2.37 (`[2]` default round-trip, `[3]` wrong-pin fail-closed, `[4]`
  bogus-CA load-refuse, **`[5]` loadable-wrong-CA verify-fail** — ALL GATES PASS,
  exit 0); skip-cleanly offline. **1111 unit assertions unchanged** (this is a
  standalone live-gate program, not part of the `.tcyr` suites). The
  replace-vs-append semantics the roadmap flagged are now empirically settled:
  **replace** (a custom anchor that doesn't sign the server fails the handshake).
  Pin stays **6.2.37**.

## [1.6.10] — 2026-06-23

**Server-TLS handshake rides the `lib/tls.cyr` contract (flat RSS).** 1.6.8's
server-TLS handshake bootstrap (`_sandhi_server_tls_handshake`) reached past the
backend-agnostic contract into the native server primitives
(`tls_native_new_server` / `_set_alpn` / `_server_load_creds` / `_accept`),
because `lib/tls.cyr` exposed `tls_connect*` but no symmetric server handshake —
and the native server ctx was bump-allocated with no per-connection free, so a
long-running TLS server's RSS grew per accepted connection. Both were filed
cyrius-side; **both prerequisites landed at cyrius 6.2.37** (already the 1.6.9
pin), so this patch adopts them. No new pin, no public surface change — a pure
internal refactor of `src/server/mod.cyr`.

### Changed — `src/server/mod.cyr`

- **Handshake migrated onto `tls_accept_alloc_in` + `tls_accept_complete`** (the
  symmetric mirror of the client `tls_connect_alloc` / `_complete`). The bootstrap
  (`_sandhi_server_tls_handshake_a`) now packs the borrowed DER cert/key into the
  4-slot creds struct and drives the handshake through the contract — **no
  native-server symbol is reached anymore**. ALPN (`http/1.1`) rides the **same**
  backend-agnostic `_sandhi_alpn_hook` + `_sandhi_alpn_h11_wire` the client uses
  (`tls_set_alpn` dispatches the backend), so the server- and client-side ALPN
  paths are now one mechanism. Closes the filed
  `2026-06-18-lib-tls-cyr-no-server-handshake-wrapper`.
- **Flat RSS via a per-connection arena.** `tls_accept_alloc_in(a, …)` backs the
  native server ctx + the whole per-handshake/record footprint + the shim (and the
  `SandhiConn`) from a caller arena. Both serve loops (`sandhi_server_run_tls`
  single-flight + each `sandhi_server_run_pooled_tls` worker) now allocate **one**
  `arena_allocator(SANDHI_SERVER_TLS_ARENA_CAP)` (128 KiB — the contract's
  worst-single-handshake guidance; sandhi serves plain server TLS 1.3, no mTLS) and
  `reset_via` it per connection. Per-connection RSS growth is gone; a pooled server
  is `workers × 128 KiB` fixed for its TLS arenas. Closes the filed
  `2026-06-18-tls-native-server-ctx-not-arena-aware`.

### Verified

- **1111 assertions unchanged** (539 / 167 / 342 / 63 — this is a behavior-
  preserving refactor of a live-socket path the unit suite doesn't exercise; no
  new unit assertion was warranted). The proof is the existing CI live gate
  `programs/_server_tls_probe.cyr`, re-run green against the migrated path: a
  pooled TLS server over real **TLS 1.3** with Ed25519 fixtures — trusted burst
  **8/8 → 200+body** (ALPN negotiated through the reused hook), untrusted
  default-policy client **rejected** (cert verify not bypassed), worker-pinned
  isolation 8/8, all across `reset_via`'d connections. Smoke + `CYRIUS_DCE=1`
  builds OK; `cyrius lint src/server/mod.cyr` 0/0; `dist/sandhi.cyr` regenerated at
  v1.6.10. Pin stays **6.2.37**.

## [1.6.9] — 2026-06-23

**Client dispatch is thread-safe under concurrent workers (thoth bite).** The
buffered HTTP client stashed four pieces of per-request state in **module
globals** — set on entry to a dispatch, read deep in the connect path: the
0-RTT opt-in (`_sandhi_allow_0rtt`), the credential digest for the session-cache
key (`_sandhi_cred_digest`), the pending TLS policy (`_sandhi_tls_policy_pending`),
and the open-error classification (`_sandhi_conn_last_err`). The save→write→call→restore
idiom is correct for the single-threaded redirect recursion it was built for, but
two dispatches on separate OS threads race the shared word — surfaced by **thoth**
(the agentic-coding TUI) designing N concurrent `sandhi_http_post_a` workers over
`lib/thread.cyr`. The dangerous one is the credential digest: worker A could do its
TLS session lookup/store under worker B's digest, cross-wiring resumption state
between differently-credentialed requests. cyrius pin `6.2.22 → 6.2.37` (parity
bump to latest; the fix is pure sandhi-side composition — no new primitive).

### Fixed — per-call request context (`src/http/conn.cyr`, `src/http/client.cyr`, `src/tls_policy/apply.cyr`)

- **Lifted the four globals into a per-call context** threaded through the
  buffered dispatch path. `_sandhi_http_dispatch_a` arena-allocates a small
  32-byte context (`SANDHI_REQCTX_*`), fills the 0-RTT opt-in / cred-digest /
  TLS policy, and threads a pointer through `_sandhi_http_do_a` →
  `_sandhi_http_follow_a` → `_sandhi_http_do_impl_a` → the conn-open functions →
  `_sandhi_conn_finalize_with_early_data_a` (+ the policy `_sandhi_policy_pre_open_a`
  / `_post_open_a` helpers). The connect path now classifies its open error into
  that context and `do_impl` reads it back from there, instead of the shared
  `_sandhi_conn_last_err`. With distinct per-request arenas + fresh connections,
  concurrent `sandhi_http_*_a` workers are now structurally safe.
- **`_sandhi_reqctx_*` accessors** (`conn.cyr`) encapsulate the lift: each takes a
  `ctx` and falls back to the module global when `ctx == 0`, so **every
  single-threaded caller is byte-identical**. The public conn-open verb
  `sandhi_conn_open_fully_timed_a` becomes a `ctx=0` wrapper over a new internal
  `_sandhi_conn_open_fully_timed_ctx_a`; `sandhi_conn_last_open_err()` and the
  streaming / download / h2-auto / `sandhi_conn_open_with_policy` paths keep
  reading/writing the globals exactly as before. **No public surface change** —
  no new public verb, no API break.
- **Correctness bonus (single-threaded too):** routing the TLS-policy SPKI-mismatch
  error through the context fixed a latent misclassification — on the ctx path a
  pinned-cert mismatch in `_sandhi_policy_post_open_a` would otherwise have been
  reported as `CONNECT` instead of `TLS`.

### Scope / known limits

- The fix covers the **buffered dispatch path** (`sandhi_http_get`/`_post`/… and
  their `_a` variants) — thoth's exact workload. The **h2-auto path**
  (`sandhi_http_request_auto_a`) and the **policy hook-override** globals
  (`_sandhi_tls_hook_override*` / `_sandhi_alpn_advertise_h2`) are only armed on
  the h2-auto / policied-HTTPS paths, which no consumer drives concurrently;
  those remain single-threaded (a documented follow-on, not thoth's path). The
  client connection-**pool** is still single-threaded (pre-existing
  wait-for-consumer roadmap item).

### Verified

- **1111 assertions green** (sandhi 539 / h2 167 / alloc 342 / rpc 63; sandhi
  525 → 539: the new `_sandhi_reqctx_*` mechanism — ctx==0 global fallback +
  per-call isolation, proving a context's open-error / cred-digest don't leak
  into a sibling context or the module global). Smoke + `CYRIUS_DCE=1` builds OK;
  `cyrius lint src/*.cyr` 0/0; `dist/sandhi.cyr` regenerated at v1.6.9. Clean deps
  re-resolve on the new pin (`rm -rf lib cyrius.lock && cyrius deps`); all four
  suites green on 6.2.37 both before and after the change.

## [1.6.8] — 2026-06-18

**Server-side TLS — sandhi can now SERVE HTTPS.** Closes the headline
yeo-cy-test bite ("sandhi has NO server-side TLS"): before 1.6.8 the serve
loops took only `{idle_ms, max_conns}` and every send path wrote plaintext via
`sock_send`, so the SecureYeoman probe had to bypass the serve loops entirely
and hand-roll an `accept → tls_native_accept → read → dispatch → write → close`
loop. SecureYeoman's entire auth stack (OIDC/PKCE, WebAuthn, tokens, secrets)
is meaningless over plaintext, so this is the highest-value server capability
that was missing. It ships on the **native** TLS stack (the default + future;
the libssl backend retires at 2.0 and never had a server side). cyrius pin
`6.2.19 → 6.2.22` (parity bump to latest; the feature is pure composition — no
new cyrius primitive required).

**Architecture (No-FFI intact).** All TLS I/O rides the backend-agnostic
`lib/tls.cyr` contract — `tls_write` / `tls_read` / `tls_close` on the standard
24-byte ctx shim `[inner_ctx, 0, fd]`. The one piece that contract does not yet
expose is a *server handshake* (it has `tls_connect*` but no symmetric
`tls_accept`), so the handshake bootstrap composes the native server primitives
(`tls_native_new_server` / `_set_alpn` / `_server_load_creds` / `_accept`) and
wraps the result in that shim. No FFI, no dlopen — pure native composition. A
`lib/tls.cyr` `tls_accept` wrapper (symmetric to the client `tls_connect_alloc`
/ `_complete` that already landed cyrius-side) is filed as a cyrius-side
follow-up; when it lands, this one bootstrap migrates onto it (exactly as
1.6.1/1.6.2 migrated `conn.cyr`'s raw socket syscalls onto `net.cyr` helpers).

### Added — server-side TLS (`src/server/mod.cyr`)

- **TLS server options.** `sandhi_server_options_tls(opts, cert, cert_len, key,
  key_len)` enables HTTPS by storing the server cert chain (leaf-first; **DER**
  for the native leaf parser) + private key (PEM or DER; **Ed25519 / ECDSA
  P-256 / P-384** — RSA is unsupported by the native server stack). Buffers are
  borrowed (must outlive the server). `sandhi_server_options_get_tls`.
- **Transport seam — `SandhiConn`.** A tiny tagged handle (`{kind, handle,
  fd}`) so one handler set serves both transports: `sandhi_server_conn_plain[_a]`
  (wrap a raw fd), `sandhi_server_conn_is_tls`, `sandhi_server_conn_fd`, and the
  seam `sandhi_server_conn_write(conn, buf, len)` (plaintext → looped `sock_send`;
  TLS → `tls_write`). `sandhi_server_recv_request_c` reads a full request over
  either transport.
- **Conn-aware response framing.** `sandhi_server_send_response_c[_a]` /
  `sandhi_server_send_status_c[_a]` — the fd-based `send_*` stay byte-identical
  for the plaintext path; these write through the seam so they work over TLS.
- **Conn-aware routing** (shares the SAME router table as the 1.6.7 fd path).
  `sandhi_router_dispatch_c` + `sandhi_server_router_handler_c` (for the `_tls`
  loops, which deliver a `SandhiConn`) + `sandhi_server_router_handler_cp` (a
  plaintext adapter that wraps the cfd in a plain conn) — so ONE conn-based
  route-handler set (`fn(app_ctx, conn, buf, blen, params)`, writing via
  `send_*_c`) serves both the plaintext loops and the TLS loops.
- **HTTPS serve loops.** `sandhi_server_run_tls` (single-flight, mirrors
  `run_opts`) and `sandhi_server_run_pooled_tls` (fixed worker-thread pool — TLS
  handshakes are CPU-heavy, so the pool is what makes HTTPS scale across cores).
  Each does its own per-connection handshake; same SIGPIPE / SO_RCVTIMEO /
  smuggling-reject guards as the plaintext loops. Handler shape `fn(ctx, conn,
  buf, blen)`.
- **`+18` public verbs.**

### Fixed — pooled handoff-channel depth (`src/server/mod.cyr`)

- **Accept backlog decoupled from worker count** (yeo-cy-test 🔵). New
  `sandhi_server_options_backlog` (default 128) sizes BOTH the kernel `listen`
  backlog AND the pooled handoff channel, instead of `run_pooled` sizing the
  channel to `max_conns` (the worker count). A burst beyond the worker count now
  queues up to `backlog` accepted connections instead of shedding to the kernel
  backlog immediately. Applied to `run_pooled` and `run_pooled_tls`.

### Known limitations (filed, not blocking)

- **Native server ctx is not arena-aware** — `tls_native_new_server` + the
  per-handshake buffers are bump-allocated with no per-connection free, so RSS
  grows per accepted TLS connection until an arena-aware native server ctx lands
  upstream (cyrius-side; roadmap). Correctness of serving is unaffected — the
  same property the proven probe shipped with.
- **h2 over TLS not served** — NOT an ALPN gap (native server-side ALPN
  selection landed at cyrius 6.2.22, so sandhi's `http/1.1` offer is genuinely
  negotiated). sandhi has no HTTP/2 *server* (its h2 is client-side only) and
  offers only `http/1.1`; an h2-over-TLS server is a separate, larger sandhi
  feature, not a cyrius prerequisite.
- **macOS server SIGPIPE guard** still open (ground-first: needs a macOS box +
  the stdlib `signal_ignore` helper) — unchanged from 1.6.6.

### Verified

- **1097 assertions green** (sandhi 525 / h2 167 / alloc 342 / rpc 63; sandhi
  503 → 525: TLS options + backlog decouple, conn-seam accessors + conn-aware
  send, conn-aware dispatch/handler 200/404/405) on the 6.2.22 pin.
- New live gate **`programs/_server_tls_probe.cyr`** (wired into CI): forks a
  pooled TLS server (Ed25519 fixtures) and drives it with sandhi's OWN client
  over real **TLS 1.3** handshakes — a trust-store-anchored burst 200s with the
  routed body, a default-policy client is **rejected** (cert verify not
  bypassed), and real requests still serve while a worker is pinned (pool
  isolation). Deterministic across repeated runs. DCE build OK; lint 0/0; cyrfmt
  clean; `dist/sandhi.cyr` regenerated at v1.6.8 (13828 lines).

## [1.6.7] — 2026-06-17

**The server side a real service needs: route table + thread-pool serve mode.**
Driven by **SecureYeoman** (via the yeo-cy-test → Cyrius port probe) — its
axum/Tokio backend needs path-param routing + real multi-core parallelism, so
both ship now rather than waiting for a second asker (same direct-consumer
trigger as the 1.6.4 takumi download). The two pair into "the server side a real
service needs"; both lifted from the probe's reference
(`secureyeoman/yeo-cy-test/src/httpd.cyr`) into sandhi's idiom. cyrius pin
unchanged (**6.2.19**) — pure composition of stdlib `thread` / `chan_*` /
`fnptr` + the existing server accessors; no new primitive.

### Added — server routing (`src/server/mod.cyr`)

- **Method+path route table with `:name` params.** `sandhi_server_route_match`
  (segment-by-segment match, exact literals + `:name` capture, equal-segment-count
  so `/api/notes` ≠ `/api/notes/:id`) into a caller-owned param buffer
  (`sandhi_route_params_init` on a per-request stack buffer — pool-safe, no alloc,
  no leak); `sandhi_route_param_count` / `_param_int` (non-negative decimal or `-1`
  for absent/empty/non-numeric → clean 400) / `_param_a` / `_param`. Plus a thin
  route table — `sandhi_router_new[_a]` / `sandhi_router_add` /
  `sandhi_router_dispatch` (first pattern+method match wins → `fncall5(fp, ctx,
  cfd, buf, blen, params)`; pattern-match-but-no-method → 405; none → 404) — and a
  ready-made `sandhi_server_router_handler` that plugs a router into ANY serve
  loop (`run` / `run_async` / `run_pooled`) via the standard `fn(ctx, cfd, buf,
  blen)` handler shape.

### Added — thread-pool server (`src/server/mod.cyr`)

- **`sandhi_server_run_pooled(addr, port, handler_fp, ctx, opts)`** — a fixed pool
  of `max_conns` worker threads (here `max_conns` is the **worker count**, not a
  per-drain cap as in `run_async`). The accept loop feeds accepted fds to a
  bounded channel; workers pull and serve one connection each, so a
  blocking/CPU-bound handler ties up only its own worker — true multi-core
  parallelism the single-flight `run` and cooperative `run_async` can't give. Same
  handler signature as `run` / `run_async` (so existing handlers and
  `sandhi_server_router_handler` drop straight in), same SIGPIPE guard (1.6.6) +
  per-connection SO_RCVTIMEO slow-peer bound + CL.TE / dup-header smuggling
  rejects. Per-worker recv buffer (no interleave); composes the thread-safe global
  `alloc`.

### Added — tests + live gate

- `tests/sandhi.tcyr` **475 → 503** (+28): `route_match` (exact / single + multi
  `:name` capture / both-direction segment-count mismatch / literal mismatch /
  non-absolute / empty `:name`), param accessors (`_param_int` numeric +
  non-numeric→-1 + oob→-1, `_param` string + oob→""), router table (add + cap-full
  → 0), and `router_dispatch` (matched route fires with `:id` captured, wrong
  method → 405 not-invoked, unknown path → 404 not-invoked, query stripped before
  match). Suite totals **1047 → 1075**.
- `programs/_server_pool_probe.cyr` — live gate that forks a **pooled + routed**
  server (4 workers, `GET /notes/:id`) and asserts end to end over loopback: route
  + `:id` capture (200), query stripped (200), unknown path (404), wrong method
  (405), an 8-request rapid burst, and **slow-client isolation** (a silent client
  pins one worker; the other workers still serve 8/8 — the whole point of the pool
  over the single-flight loop). New CI step.

### Notes

- **Server-only-drags-the-whole-client-surface** (the probe's third 🔵) is
  **closed as won't-fix on the sandhi side — it's a cyrius issue, not a sandhi
  one**: the ~400 KB of static h2/hpack/tls `.bss` a server-only consumer links is
  the toolchain's bundled-libs packaging + DCE-keeps-`.bss` behavior. No
  sandhi-side change fixes it (splitting sandhi into sub-libs would be sandhi
  inventing packaging the toolchain owns). Filed against cyrius; closed in our
  roadmap.
- New public verbs ship permanently into stdlib's `lib/sandhi.cyr` at the next
  re-fold; these 12 are earned by a concrete consumer (SecureYeoman) per the
  small-but-earned-surface discipline.

## [1.6.6] — 2026-06-17

**SIGPIPE DoS fix from the yeo-cy-test (SecureYeoman → Cyrius) server-adoption
probe.** cyrius pin **6.2.18 → 6.2.19**. yeo-cy-test ported its hand-rolled
`httpd.cyr` onto `sandhi_server_*` and, in doing so, surfaced one HIGH-severity
security bug plus a couple of doc rough edges. This release fixes them.

### Security — server (`src/server/mod.cyr`)

- 🔴 **HIGH: the HTTP server no longer dies of SIGPIPE when a client disconnects
  mid-response.** `net.cyr`'s `sock_send` is a bare `sys_write` with no
  `MSG_NOSIGNAL`, so a peer that sent a request line then closed (or dropped
  during the response write) raised SIGPIPE — whose **default disposition
  terminates the process**. A trivial unauthenticated remote DoS against any
  sandhi server (verified by the probe: signal 13). Both serve loops
  (`sandhi_server_run` / `_run_opts` and `sandhi_server_run_async`) now install
  `SIG_IGN` for SIGPIPE once at startup via `_sandhi_server_ignore_sigpipe()`; a
  send to a dead peer now fails with EPIPE on the `sock_send` (whose return both
  loops already ignore) instead of killing the process. Server-side and
  security-relevant (ADR 0004) — shipped without waiting for a second asker.
  - **Why a raw syscall here** (the one place the server path reaches past a
    stdlib helper): `sock_send` can't pass `MSG_NOSIGNAL` (no flags arg; forking
    the primitive is forbidden) and stdlib exposes no signal-disposition helper
    (no `signal_ignore`; SIGPIPE isn't even in the `Signal` enum). The proper
    long-term home — a stdlib `signal_ignore` / `sock_send` `MSG_NOSIGNAL` — is
    filed as a roadmap deferral; this migrates onto it when it lands, exactly as
    1.6.1/1.6.2 migrated `conn.cyr`'s raw socket syscalls onto `net.cyr` helpers.
  - **Portability**: `rt_sigaction(SIGPIPE, SIG_IGN)` on Linux (x86_64 syscall
    13 / aarch64 134; one 32-byte `{sa_handler=SIG_IGN, 0, 0, 0}` struct is
    correct for both ABIs since every field past `sa_handler` is zero). macOS /
    Windows: a documented no-op (the macOS ESYSXLAT whitelist doesn't cover
    `sigaction`, so a raw call would mis-dispatch) — see the new roadmap entry.
    AGNOS: moot (no signals; `sock_listen` Errs before the loop).

### Docs

- **`sandhi_server_run_async` stale leak comment corrected.** The function header
  still claimed it "leaks ~32 B/connection" via `lib/async.cyr` task structs,
  contradicting the inline 1.5.3 note + the `async_new_in(arena)` code that
  eliminated it. Rewrote the header to match: zero residual leak, RSS flat.
- **README gains a "Requires (companion stdlib modules)" note.** Cyrius libs are
  opt-in, so a consumer adding `sandhi` hits undefined `tls_*` / `async_*` /
  `random_*` / `fdlopen_*` / `dynlib_*` with no hint the fix is an extra dep;
  and `bayan` (not `json`) is the JSON module (both define `json_v_*`, so opting
  into both collides). The note lists the companion modules and the bayan-not-json
  rule. Pure documentation.

### Toolchain

- Cyrius pin **6.2.18 → 6.2.19**. Pure parity bump (no new primitive needed for
  this release — the SIGPIPE fix is a sandhi-side syscall); clean deps re-resolve
  (`rm -rf lib cyrius.lock && cyrius deps`), all four `.tcyr` suites green on the
  new pin.

### Tests

- `tests/sandhi.tcyr` **473 → 475** (+2): `_sandhi_server_ignore_sigpipe()`
  returns 0 (rt_sigaction success — proves the per-arch syscall number + struct
  layout are valid) and is idempotent. Suite totals **1045 → 1047**.

### Deferred (named roadmap entries — no silent scope-outs)

- **macOS server SIGPIPE guard** — the fix is Linux-only today; macOS needs the
  BSD `sigaction` ABI / `SO_NOSIGPIPE` and a macOS box to verify. Filed.
- **Stdlib `signal_ignore` / `sock_send` `MSG_NOSIGNAL`** — the proper home for
  the SIGPIPE guard; sandhi's raw syscall migrates onto it when it lands. Filed.

## [1.6.5] — 2026-06-17

**Live-network download gate + two bugs it caught.** Closes the 1.6.4 loose end:
a `programs/_download_probe.cyr` CI gate that proves a real **redirected binary
download round-trips to disk** end-to-end (the 1.6.4 coverage was unit-level only).
The gate immediately earned its keep by surfacing two defects the unit tests
couldn't — the value of an end-to-end probe over synthetic fixtures.

### Fixed — http/download (`src/http/download.cyr`)

- **Download no longer inherits the buffered client's 256 KiB size cap.** The
  download path read `opts.max_response_bytes` (default
  `SANDHI_HTTP_DEFAULT_MAX_BYTES` = 262144) and treated it as a hard ceiling —
  so a default-options download of anything larger than 256 KiB aborted with a
  spurious `SANDHI_ERR_PROTOCOL`, **defeating the feature's entire purpose** (a
  10.4 MB tarball died at ~256 KiB). `max_response_bytes` bounds an *in-memory*
  body buffer in the buffered client; a streaming download has no such buffer, so
  the field is now **deliberately ignored** on this path (documented in the module
  header). Consumers bound a download via the sink (return `<0`) or
  `opts.total_ms`; the timeout matrix + redirect cap + TLS policy are still
  honored. *(Found by the new gate: the 10.4 MB git-tag tarball now streams to
  disk in full — `bytes == Content-Length`, verified by read-back.)*

### Fixed — http/stream (`src/http/stream.cyr`)

- **Chunked decoder: re-sync on a split inter-chunk CRLF.** When a chunk's
  trailing `\r\n` arrived split across a buffer refill, the leftover byte(s)
  lingered at the head of the next size line; `_sandhi_chunk_parse_size` then
  found no hex digit and spun returning `-1` ("need more") forever while the
  buffer grew until it overflowed (a spurious `PROTOCOL` error on large **chunked**
  bodies). The size parser now skips a leading `CRLF`/`LF` and folds it into the
  consumed offset. Latent bug shared by the SSE streaming path (`sandhi_http_stream*`),
  not just download — large chunked bodies are simply the first traffic to cross
  enough recv boundaries to hit it. (codeload serves the gate's tarball with
  `Content-Length`, so the gate hit the cap bug above; this one is covered by new
  unit tests that fail pre-fix.)

### Added

- `programs/_download_probe.cyr` — live gate: follows the github→codeload
  redirect, streams the binary body to a temp fd via `sandhi_http_download`
  (redirect-follow on), then re-reads the file and asserts `on-disk bytes ==
  reported bytes` at `status == 200`. Skip-cleanly offline (CONNECT / DISCOVERY /
  TIMEOUT → SKIP). Default target is GitHub's canonical demo-repo archive; pass a
  URL as `argv(1)` to point it at a larger artifact. Mirrors
  `_https_native_loop_gate.cyr`. New CI step.

### Tests

- `tests/sandhi.tcyr` **467 → 473** (+6): the split-inter-chunk-CRLF decoder fix —
  `_sandhi_chunk_parse_size` on a leading-CRLF buffer, and a two-append decode
  round-trip with the CRLF split across the boundary (both fail pre-fix, verified
  by temporary revert). Suite totals **1039 → 1045**. The 256 KiB-cap fix is
  covered by the live gate (it needs a real large response).

### Docs

- README refreshed to the current snapshot (1.6.5 / cyrius 6.2.18 / 1045
  assertions; download module added to the map; takumi listed as the download
  consumer) — snapshot only, per the README-is-not-a-fix-diary discipline.
- `docs/examples/01`–`04` had stale include preambles (pre-1.4.6 `tls_policy`
  ordering, missing `version_str` / `obs/prof` / `session_cache`) that no longer
  compiled — their "Build:/Run:" instructions were broken. Regenerated all four
  include blocks from the canonical `cyrius.cyml` module order; **all now build**.
  Added `docs/examples/05-download.cyr` (download-to-fd, verified end-to-end).

## [1.6.4] — 2026-06-17

**Binary streaming download — `sandhi_http_download` / `_download_sink`.** cyrius
pin **6.2.11 → 6.2.18**. First consumer: **takumi** source download (takumi
`docs/adr/0006-source-download.md`). Promotes the parked *Streaming GET to an fd /
body-sink* roadmap item (was held under wait-for-second-consumer; a direct
consumer ask is the trigger).

The buffered client (`sandhi_http_get_opts`) allocates the whole response body up
front — so takumi capped source tarballs at 128 MiB in-memory to avoid exhausting
the bump allocator. The only incremental path, `sandhi_http_stream*`, force-feeds
every decoded chunk through the **SSE** parser, so it can carry only
`text/event-stream` — not a binary artifact. takumi needed a *third* shape:
stream a binary body to disk without ever holding it in memory.

### Added — http/download (`src/http/download.cyr`, new module)

- **`sandhi_http_download_sink(url, cb, ctx, opts)`** (+ `_a` arena variant) — the
  primitive: streams the response body to a caller byte-sink
  `cb(ctx, buf, len) -> int` (return `1` continue, `0` clean early-stop, `<0`
  abort-with-error). The body is **never fully buffered** — decoded bytes are
  flushed to the sink each pass and the fixed-size work buffers reset, so resident
  memory is bounded regardless of artifact size (the 128 MiB cap lifts).
- **`sandhi_http_download(url, fd, opts)`** (+ `_a` variant) — convenience wrapper
  that writes straight to an open fd via an internal partial-write-looping sink.
  takumi's call is `sandhi_http_download(url, tarball_fd, opts)`.
- **Result struct** (`SANDHI_DOWNLOAD_RESULT_SIZE`, 32 B) + accessors
  `sandhi_download_status` / `_bytes` / `_err` / `_stopped`.
- **Reuses, does not fork:** the header drain + chunked decoder + buffer helpers
  from `stream.cyr`, and the security-aware redirect-follow helpers from
  `client.cyr` (https→http downgrade refused → `SANDHI_ERR_TLS`;
  Authorization / Cookie / Proxy-Authorization stripped across authorities).
  Honors the same timeout matrix + TLS-policy fields as the buffered client.
- **Download-appropriate framing:** only a **2xx** final response streams to the
  sink; any other final status (a 4xx, or an unfollowable 3xx) returns its code
  with `err_kind = REMOTE` and writes **nothing** — a download never splatters an
  error page into the destination. Chunked bodies decode incrementally; plain
  bodies honor `Content-Length` as an early stop (so a keep-alive server that
  ignores `Connection: close` can't hang) and otherwise read to EOF.

### Changed — toolchain

- cyrius pin **6.2.11 → 6.2.18** (clean deps re-resolve). No new cyrius primitive
  needed — the download path is pure composition of the existing conn / stream /
  client / tls-policy surface. All four `.tcyr` suites green on the new pin before
  the feature landed.

### Tests

- `tests/sandhi.tcyr` **451 → 467** (+16): download-result accessors; the fd-write
  sink round-tripped through a real temp file + its write-error signal; and the
  redirect-target resolver across 302-follows / 200-terminal / follow-disabled /
  hops-exhausted / no-Location / https→http-downgrade-sentinel cases. (The shared
  chunked decoder + redirect-follow security semantics already carry dedicated
  coverage in the stream + client suites.) Suite totals **1023 → 1039**.

## [1.6.3] — 2026-06-15

**WebDriver / Appium / MCP RPC can now carry a TLS policy — endpoint-keyed
default policy registry.** cyrius pin **6.2.10 → 6.2.11**. Closes
[`2026-06-15-yantra-sandhi-wd-rpc-no-tls-policy.md`](docs/development/issues/archive/2026-06-15-yantra-sandhi-wd-rpc-no-tls-policy.md)
(filed by yantra M8). sandhi exposed a rich TLS-policy API attachable to an HTTP
request via `sandhi_http_options_tls_policy`, but the RPC convenience verbs
(`sandhi_wd_*` / `sandhi_ap_*` / `sandhi_rpc_mcp_*`) took only a `base_url` and
built their request internally with no options — so a consumer driving a *remote*
WebDriver grid / Appium cloud over HTTPS could pin only the session-create POST it
issued itself; every subsequent per-action call fell back to default trust. A
half-pinned session is not a pinned session.

Resolution is **option (2)** from the issue — a single place to set the policy per
endpoint, so consumers can't accidentally leave one verb unpinned, with **no new
`_opts` verb per dialect call** (which would have ballooned the public surface
against the small-surface discipline).

### Added — rpc/dispatch (`src/rpc/dispatch.cyr`)

- **Endpoint-keyed default TLS policy registry** (+4 public verbs):
  - `sandhi_rpc_set_default_tls_policy(base_url, policy)` — register / replace the
    default policy for an endpoint (policy `0` clears). Returns `SANDHI_OK`, or
    `SANDHI_ERR_INTERNAL` on OOM / table-full (cap 16 endpoints).
  - `sandhi_rpc_clear_default_tls_policy(base_url)` — remove one (exact key).
  - `sandhi_rpc_get_default_tls_policy(base_url)` — exact-match inspect getter.
  - `sandhi_rpc_clear_all_default_tls_policy()` — drop all (test / teardown).
- Per-call resolution is **longest-prefix match** with a path boundary (so
  `host:444` does not falsely match `host:4444/…`). Every RPC call whose URL falls
  under a registered `base_url` opens through the policy — pin / mTLS / trust-store
  enforced, conn **not** pooled — identical semantics to
  `sandhi_http_options_tls_policy`. Plain-HTTP URLs are resolved scheme-agnostically
  but the HTTP layer ignores a policy on non-TLS, so the localhost-`127.0.0.1`
  backends stay unaffected.
- `_sandhi_rpc_http_send` reworked into `_sandhi_rpc_http_send_a(a, …)` — resolves
  the endpoint policy and threads it through `_sandhi_http_dispatch_a` via an
  options struct (the per-method `sandhi_http_*` verbs are thin wrappers over that
  dispatch, so all methods get the opts path uniformly). With no policy resolved,
  `opts == 0` → byte-identical to the pre-1.6.3 bare `sandhi_http_*` calls.
- Registry storage is a lazily-allocated fixed-capacity table in `default_alloc()`
  (policies + dup'd base-URL keys outlive any per-request arena — mirrors the
  session-cache's allocator choice).

### Changed — rpc/mcp (`src/rpc/mcp.cyr`)

- `sandhi_rpc_mcp_stream_a` carries the resolved endpoint policy onto the long-lived
  SSE channel too (via `sandhi_http_stream_opts_a`), so a pinned MCP endpoint stays
  pinned for its notification stream, not just its unary calls.

### Tests

- `tests/rpc.tcyr` **42 → 63** (+21): registry set/get/replace, longest-prefix
  resolution, the host-boundary false-match guard, scheme-agnostic resolution,
  clear / clear-all / nested-survives-sibling-clear, and the 16-endpoint cap +
  replace-at-cap path. Suite total **1002 → 1023**.

### Toolchain

- Cyrius pin **6.2.10 → 6.2.11** (clean deps re-resolve). No new cyrius primitive
  required — the fix composes the existing `sandhi_http_options_tls_policy` /
  `_sandhi_http_dispatch_a` / `sandhi_http_stream_opts_a` surface.

## [1.6.2] — 2026-06-15

**macOS transport port completed — IPv6 + server listen socket (compose cyrius
6.2.10's v6-on-Darwin primitives).** cyrius pin **6.2.9 → 6.2.10**. 1.6.1 ported
the IPv4 connect + per-op timeout to Darwin; this closes the v6 + server-listen
follow-on. cyrius 6.2.10 shipped the `lib/net.cyr` v6-on-Darwin surface sandhi
filed for ([`archive/2026-06-15-cyrius-net-v6-darwin.md`](docs/development/issues/archive/2026-06-15-cyrius-net-v6-darwin.md)),
so sandhi composes it and **deletes its hand-rolled duplicates + every Linux-only
raw socket constant** (ADR 0001). No Linux-only socket constant remains anywhere
in sandhi. Fully closes
[`archive/2026-06-06-macos-nonblocking-connect.md`](docs/development/issues/archive/2026-06-06-macos-nonblocking-connect.md).

### Fixed — http/conn (`src/http/conn.cyr`)

- **IPv6 open paths now compose stdlib's Darwin-correct `sockaddr_in6` +
  `net_connect_sa_nb`** (cyrius 6.2.10) and create the socket with the per-target
  `AF_INET6` (Linux 10 / Darwin 30) instead of a hardcoded `10`. Previously the v6
  socket domain, the `sockaddr_in6` (Linux `AF_INET6=10`, no BSD `sin6_len` byte),
  and the nb-connect dance were all Linux-only → v6 was broken on macOS (masked by
  v4 fallback). `net_connect_sa_nb`'s `_NET_CONN_NB_*` sentinels alias sandhi's
  `_SANDHI_CONN_NB_*` one-for-one.

### Fixed — server (`src/server/mod.cyr`)

- **The accept-loop listen socket now composes stdlib `sock_set_nonblocking`**
  (cyrius 6.2.10) instead of a hardcoded Linux `O_NONBLOCK=0x800` fcntl (Darwin's
  is `0x0004`). The helper is itself an agnos no-op, so the prior
  `#ifndef CYRIUS_TARGET_AGNOS` guard is gone.

### Removed — http/conn

- **Deleted the hand-rolled v6 shims** `_sandhi_conn_sockaddr_in6[_a]` /
  `_sandhi_conn_connect_sa_nb[_a]` (superseded by the stdlib primitives) and **all
  eight Linux-only raw socket constants** (`_SANDHI_O_NONBLOCK`,
  `_SANDHI_EINPROGRESS`, `_SANDHI_SO_ERROR`, `_SANDHI_SYS_POLL`,
  `_SANDHI_SYS_GETSOCKOPT`, `_SANDHI_F_GETFL`, `_SANDHI_F_SETFL`,
  `_SANDHI_POLLOUT`) — no consumer hand-rolls the dance anymore. `src/http/conn.cyr`
  905 → 804 lines.

### Tests

- No assertion-count change (**1002**: 451 + 167 + 342 + 42). The v6 / listen
  paths aren't unit-tested without a live network; the four `.tcyr` suites stay
  green on the 6.2.10 pin. macОS+aarch64+agnos cross-builds OK; lint 0/0;
  `fmt --check` clean.

### Stdlib / cross-repo

- cyrius pin **6.2.9 → 6.2.10** (clean deps re-resolve). 6.2.10 shipped the
  v6-on-Darwin `lib/net.cyr` surface (per-target `AF_INET6`, `sockaddr_in6`,
  `net_connect_sa_nb`, `net_connect_nb6`, `sock_set_nonblocking`/`_clear`) from
  sandhi's upstream filing. `dist/sandhi.cyr` regenerated at v1.6.2.

## [1.6.1] — 2026-06-15

**macOS non-blocking-connect fix — compose the Darwin-correct stdlib transport
primitives.** cyrius pin **6.2.8 → 6.2.9**. The IPv4 non-blocking-connect path
and the per-operation socket timeout in `src/http/conn.cyr` hardcoded **Linux**
socket constants (`O_NONBLOCK=0x800`, `EINPROGRESS=115`, `SO_RCVTIMEO=20`/
`SO_SNDTIMEO=21`, 64-bit `tv_usec`), so any `sandhi_http_*` call with
`connect_ms > 0` failed with a spurious `SANDHI_ERR_CONNECT` on aarch64 macOS —
even against a listening localhost server (yantra's iOS Appium `POST /session`
repro). The fix re-points both helpers at the stdlib primitives that already
carry the platform-branched Darwin values + agnos fallback, retiring sandhi's
duplicate of the machinery (ADR 0001 — compose, don't reimplement). Linux + AGNOS
behaviour unchanged. Closes the IPv4 + per-op-timeout halves of
[`docs/issues/archive/2026-06-06-macos-nonblocking-connect.md`](docs/development/issues/archive/2026-06-06-macos-nonblocking-connect.md)
(fully resolved at 1.6.2; archived).

### Fixed — http/conn (`src/http/conn.cyr`)

- **`_sandhi_conn_connect_nb_a` now delegates to stdlib `net_connect_nb`** instead
  of running its own fcntl/poll/getsockopt dance against Linux-only flag/opt
  values. stdlib carries the Darwin-branched `_NET_O_NONBLOCK` / `_NET_EINPROGRESS`
  / `SockOpt` (verified on arm64 macOS) and the agnos blocking-connect fallback.
  The stdlib sentinels (`_NET_CONN_NB_OK`/`_TIMEOUT`/`_ERR` = 0/-2/-1) match
  sandhi's `_SANDHI_CONN_NB_*` one-for-one, so the open path's failure
  classification is unchanged.
- **`_sandhi_conn_set_timeout_ms_a` now delegates to stdlib
  `sock_set_recv_timeout` / `sock_set_send_timeout`** (chosen by the `opt`
  selector). stdlib owns the per-target `SO_*TIMEO` opt value (Linux 20/21 vs
  Darwin `0x1006`/`0x1005`) and the Darwin `struct timeval` `tv_usec`-is-32-bit
  quirk a 64-bit write would have overrun. The helper is now arena-independent
  (`a` retained only for caller-signature stability).

### Changed — http/conn

- The sandhi-local `_SANDHI_O_NONBLOCK` / `_SANDHI_EINPROGRESS` / `_SANDHI_SO_ERROR`
  / poll/getsockopt constants now have just two direct consumers — the internal
  IPv6 sockaddr nb-connect (`_sandhi_conn_connect_sa_nb_a`) and the server
  accept-loop listen socket — both still Linux-only. Comment block updated to flag
  that those two sites are **not** Darwin-ported (the SYSXLAT backend translates
  the syscall numbers but not these flag/opt values); filed as a roadmap follow-on
  ("IPv6 nb-connect + server listen socket not Darwin-ported").

### Tests

- `tests/alloc.tcyr` `test_alloc_batch5_conn_timeout_arena` — the assertion that
  pinned the old "timeval allocated into arena `a`" + arena-OOM→-1 behaviour was
  repurposed to assert the helper is now **arena-independent** (composes the
  stdlib setters, never touches `a`). Net −1 assertion (alloc suite 343 → 342;
  **1002 total**: 451 + 167 + 342 + 42). All four suites green.

### Stdlib / cross-repo

- cyrius pin **6.2.8 → 6.2.9** (clean deps re-resolve). `dist/sandhi.cyr`
  regenerated at v1.6.1.

## [1.6.0] — 2026-06-15

**Batch A1 — native TLS-policy enforcement (the last libssl coupling for policy
enforcement).** cyrius pin **6.2.7 → 6.2.8**, which shipped the typed,
backend-aware pre-handshake trust-store + mTLS config verbs that sandhi's
`src/tls_policy/apply.cyr` was the named consumer for. Native now **enforces**
custom trust stores + mTLS — it failed closed on native from 1.4.7, because the
enforcing path was libssl-`SSL_CTX_*`-only. +2 assertions (1003 total).

### Changed — tls_policy (`src/tls_policy/apply.cyr`)

- **`_sandhi_apply_hook` migrated off `tls_dlsym("SSL_CTX_*")`** onto the typed,
  backend-aware stdlib verbs `tls_ctx_load_verify_locations` /
  `tls_ctx_use_certificate_file` / `tls_ctx_use_private_key_file` (cyrius 6.2.8).
  Under native they route to the `tls_native` trust-store + client-auth
  machinery; under libssl, to the core `SSL_CTX_*` symbols. The hook now gets the
  native ctx under native (vs `SSL_CTX*` under libssl) and the typed verbs
  dispatch internally — sandhi's surface is unchanged across the swap (No-FFI;
  ADR 0001).
- **`sandhi_tls_policy_enforcement_available()` is now backend-aware-true:**
  returns `tls_available()` — trust/mTLS enforce on **both** backends. The 1.4.7
  "0 on native → fail-closed" is retired. Native enforcement is real:
  `_tls_native_alloc` defaults verify-peer + system CA, and `tls_native_connect`
  is fail-closed (verifies chain-to-root + hostname before `TLS_OK`).
- `sandhi_tls_policy_pin_available()` unchanged — SPKI pinning was already
  backend-agnostic + live on native (1.4.2 / 1.4.7); still libssl-excluded
  pending the cyrius libssl-SPKI fix (orthogonal — native covers pinning).

### Removed — tls_policy

- The `_sandhi_apply_load_verify_fp` / `_use_cert_fp` / `_use_key_fp` fn-pointer
  cache + the `_sandhi_apply_resolve_fns` lazy-resolve step — the typed verbs
  resolve the backend internally, so the `tls_dlsym` cache is dead.

### Tests

- `tests/sandhi.tcyr` `test_tls_enforcement_flag` — +2 deterministic assertions:
  on the native backend, `enforcement_available()` == 1 (the A1 flip) and
  `pin_available()` == 1. Guarded for the deprecated libssl-only build. (1003
  total: 451 + 167 + 343 + 42.)
- `programs/_policy_runtime_probe.cyr` — gate `[4]` hardened from a warn-tolerant
  note to a **hard native trust-store enforcement assertion**: a bogus custom
  trust store MUST be refused with err=TLS (exit 5 if it opens — a silently
  ignored custom CA is a security regression). Verified live: `backend=1
  pin_available=1 trust_mtls_available=1`; `[2]` default round-trip, `[3]`
  wrong-pin fail-closed, `[4]` bogus-trust refused → `ALL GATES PASS`.

### Stdlib / cross-repo

- Closes the sandhi side of the long-running native-TLS filing
  (`docs/issues/2026-05-22-cyrius-native-tls-in-6.0.x.md`, Batch A1): the last
  libssl coupling for **policy enforcement** is gone. Native is now functionally
  complete for TLS policy (pinning + trust-store + mTLS); the deprecated
  `-D CYRIUS_TLS_LIBSSL` opt-out is a pure legacy escape hatch with no remaining
  functional gap. This unblocks the libssl **retirement** scheduled for sandhi
  **2.0** (dropping `sandhi_tls_use_libssl()` + the build flag — a breaking
  change; see the roadmap).

### Known follow-up

- The live gate proves the custom trust store is **enforced** (a bogus CA is
  refused, not silently ignored) and the default system-CA path round-trips. A
  *loadable-but-wrong* CA verify-fail proof (swap the trust anchor to a CA that
  doesn't sign the server → handshake rejects) needs a CA PEM fixture + the
  cyrius CA-bundle replace-vs-append semantics; flagged as a live check (see
  roadmap). Chain-verify correctness itself is cyrius's tested responsibility
  (the CYRIUS-2026-0003 fail-closed `tls_native_connect`).

## [1.5.5] — 2026-06-15

**Batch A3 — opt-in multicast (QM) mDNS resolver, done right (two-socket split +
a live loopback test).** No cyrius pin change (stays 6.2.7). This redoes the 1.5.4
A3 attempt that was reverted for a connect()-source-filter blocker — this time the
receive path is **verified live**, not assumed. **+3 public verbs**; +9 test
assertions (1001 total, was 992).

### Added — multicast (QM) resolver (`src/discovery/local.cyr`)

For mDNS responders that ignore the QU bit and multicast their answer to
224.0.0.251:5353, sandhi joins the group and listens. The 1.5.4 attempt used one
`connect()`ed socket for both send and receive — but Linux's connect()
source-filter then drops every answer (responders send from their own unicast IP,
not the group). **Fix: a two-socket split** that composes the cyrius 6.2.7
primitives without needing the `sock_sendto`/`sock_recvfrom` this filing had
requested:

- **RX socket** — UNCONNECTED, `SO_REUSEPORT` + bound to 5353 + `net_join_multicast`.
  `sock_recv` (`sys_read`) on an unconnected bound socket delivers the next
  datagram from **any** source, so it sees the multicast answer.
- **TX socket** — connected to the group, used only to send the plain-IN ID=0
  query (`sys_write` needs a connected socket).
- Recv-loop matches by answer-name (the shared parser, `expected_id=0`), bounded
  by an `SO_RCVTIMEO` deadline + a hard attempt cap; drops membership + closes
  both sockets on every exit path.

- **+3 public verbs**: `sandhi_discovery_local_mc_resolver_a` /
  `sandhi_discovery_local_mc_resolver` / `sandhi_discovery_local_mc_available`.
  **Opt-in** — the unicast QU resolver stays the default fast path, unchanged
  (the builder was refactored to `_sandhi_local_build_query_cls(…, qclass_hi)`
  with QU as the back-compat wrapper). On **AGNOS** the net multicast helpers
  return -1, so `_sandhi_local_mc_rx_open` fails → the resolver degrades to a clean
  miss (`sandhi_discovery_local_mc_available()` → 0).
- **The rx_open + recv-loop are factored as `_sandhi_local_mc_rx_open(group, port,
  iface)` + `_sandhi_local_mc_recv_match(a, fd, expected_id)`** so the live test
  drives the exact resolver receive code.

### Tested — a control-calibrated LIVE loopback multicast gate (the missing 1.5.4 test)

`tests/sandhi.tcyr` `discovery/local/mc_qm` is a **hard regression gate**, not just
a positive probe (per the review of the first cut). It opens two unconnected join
sockets over the loopback interface on an isolated admin-scoped group
(239.255.0.99): a plain **control** socket (proves the env delivers loopback
multicast at all) and the resolver's **real** `_sandhi_local_mc_rx_open`. A
loopback-IF sender multicasts a synthetic A-record answer to each port; then — **if
the control receives, the resolver's rx MUST receive too, else the test fails
RED** (a connect()-on-rx regression filters the rx answer while the control still
gets it). It skips cleanly only where the control also fails (no loopback multicast
in the env). **Verified both directions**: green + firing live on the dev box, and
goes red under a negative control that re-injects the 1.5.4 connect()-on-rx bug.
Plus wire-level checks (QM plain-IN QCLASS + ID=0, QU builder unchanged).

### Resolved

The mDNS-multicast filing
[`docs/issues/archive/2026-06-15-cyrius-mdns-multicast-primitives.md`](docs/development/issues/archive/2026-06-15-cyrius-mdns-multicast-primitives.md)
is resolved + archived: 6.2.7 shipped the join/option primitives; the connected-
socket insufficiency is worked around sandhi-side with the two-socket split
(filing option 2), so the requested upstream `sock_sendto`/`sock_recvfrom` are
no longer needed for A3. *(The pre-existing **QU** resolver still uses one
connected socket — its receive correctness against real responders is unverified;
flagged for a live-network check, tracked in the filing.)*

### Verified

1001 assertions green (449 + 167 + 343 + 42); `_server_async_smoke` 16/16;
`cyrius lint` 0/0; `cyrius fmt --check` clean; aarch64 + agnos builds green
(agnos resolver degrades to QU); `dist/sandhi.cyr` regenerated at v1.5.5.

## [1.5.4] — 2026-06-15

**cyrius pin `6.2.6` → `6.2.7` — the AGNOS build cascade is resolved (cyrius
shipped the fix from sandhi's filing).** No public-surface change; no sandhi
source change (the cascade cleared by the pin + a clean deps re-resolve). A1
(native `SSL_CTX_*`) re-verified **still open** on 6.2.7. **Batch A3 (mDNS
multicast) NOT shipped** — 6.2.7 landed the join/option primitives, but an
adversarial review found them *insufficient* for a working resolver, so the
adoption was reverted (details below). 992 assertions green (unchanged).

### Changed — cyrius pin → 6.2.7 (clean deps re-resolve)

Bumped the pin and **clean-resolved deps** (`rm -rf lib cyrius.lock && cyrius
deps`) so the vendored stdlib snapshot actually tracks 6.2.7 — plain `cyrius
deps` is a no-op against an existing lockfile, which is how the `./lib` snapshot
silently goes stale after a toolchain bump (see the agnos cascade note below).

### Fixed — AGNOS full-build cascade resolved (no sandhi code change)

`cyrius build --agnos programs/smoke.cyr` now **succeeds**, producing a valid
`ELF 64-bit … x86-64` agnos binary (1.4 MB) — the cascade documented at 1.5.3 is
cleared entirely by the 6.2.7 pin + clean re-resolve:

- **`thread.cyr`** — the agnos clone-dispatch fix (already in the 6.2.6 toolchain)
  now lands in the vendored `./lib` via the clean re-resolve (it was only ever a
  stale-snapshot artifact, never an upstream defect).
- **`async.cyr`** — 6.2.7 routes the epoll runtime to a serial/blocking agnos
  peer (`#ifdef CYRIUS_TARGET_AGNOS`), exactly as `thread.cyr → thread_agnos.cyr`,
  resolving the raw `SYS_EPOLL_CREATE1` gap (cyrius cites
  `2026-06-15-cyrius-thread-agnos-clone-dispatch.md` §2 in the source). With
  thread + async cleared, the full sandhi bundle compiles for agnos.

This is the **compile** cascade; agnos runtime behavior (server serial-peer
semantics, native TLS) is a separate concern verified consumer-side (sit). The
agnos transport issue (C1 socket 1.5.1 + C2 entropy 1.5.2 + this cascade) and the
cascade filing are archived.

### Reverted — Batch A3 mDNS multicast adoption (primitives landed, but insufficient)

cyrius 6.2.7 shipped the IPv4 multicast primitives sandhi filed at 1.5.3
(`net_join_multicast` / `net_drop_multicast` / `net_set_multicast_ttl` / `_loop`
/ `_if` / `sock_reuseport` + per-target constants + `ip_mreq` — the source cites
sandhi's filing). A QM (multicast) resolver was written to compose them, then
**reverted after an adversarial review found a blocker**: `lib/net.cyr`'s
`sock_send` / `sock_recv` require a *connected* socket, so the resolver had to
`sock_connect` to the group — and on Linux **`connect()` on a UDP socket installs
a source-address filter**, so the socket drops every mDNS answer (responders send
from their own unicast IP, not the group). The join/`SO_REUSEPORT`/TTL primitives
are real but inert with a connected receive socket. A working QM resolver also
needs unconnected `sock_sendto` / `sock_recvfrom` in `net.cyr` (not present), or a
two-socket send/recv split — plus a loopback live-multicast test. The mDNS filing
[`docs/issues/2026-06-15-cyrius-mdns-multicast-primitives.md`](docs/development/issues/archive/2026-06-15-cyrius-mdns-multicast-primitives.md)
is un-archived and corrected with the full requirement; Batch A3 stays open. (The
review also noted the pre-existing **QU** resolver has the same connect()-filter
shape — its "works against most responders" claim is unverified and needs a live
check.) Net: **no public-surface change, no `local.cyr` change** in 1.5.4.

### Still open — A1 native `SSL_CTX_*` (re-verified on 6.2.7)

`lib/tls.cyr` still exposes only `tls_set_verify` (mode/callback) — no native
trust-store / client-cert / client-key wrappers. sandhi's native trust/mTLS
enforcement stays fail-closed (1.4.7); `2026-05-22-cyrius-native-tls-in-6.0.x.md`
remains open.

### Verified

992 assertions green (440 + 167 + 343 + 42, unchanged — the A3 tests were reverted
with the code); `_server_async_smoke` 16/16; `cyrius lint` 0/0; `cyrius fmt
--check` clean; aarch64 cross-build green; **`cyrius build --agnos` green (valid
agnos ELF)**; `dist/sandhi.cyr` regenerated at v1.5.4.

## [1.5.3] — 2026-06-15

**1.5.x Batch A2 — async-server arena-aware runtime (residual leak eliminated).**
No cyrius pin change (stays 6.2.6). No public-surface change. Plus two doc
corrections from a verification pass that re-checked the "still upstream-blocked"
claims against the actually-installed cyrius 6.2.6.

### Fixed — `sandhi_server_run_async` no longer leaks the runtime + task structs

The 1.4.9 epoll-cooperative server bounded its per-connection recv buffers + arg
structs in a reset-per-batch arena, but created the async runtime with
`async_new()` — so the runtime struct (40 B) and every `async_spawn` task struct
(32 B/conn) came from the no-free global bump. Because `async_run` closes the
runtime's epfd (single-use), the batched accept loop recreates the runtime each
batch, leaking ~32 B/conn + 40 B/batch forever (a quality gate for long-running
high-traffic servers; bounded-lifetime use was unaffected).

**This was tracked as "gated on cyrius shipping `async_new_in(allocator)`" — but
that primitive had already LANDED upstream in cyrius v6.1.22** (verified at
`lib/async.cyr:47`; the claim was stale, same pattern as the aarch64 fix and the
agnos `sys_getrandom` surface). So this is pure sandhi-side adoption, not new
upstream work: `sandhi_server_run_async` now creates the runtime with
`async_new_in(arena)` at both the initial and per-batch-recreate sites, so the rt
+ tasks come from the existing reset-per-batch arena and `reset_via(arena)`
reclaims them along with the buffers/args → **zero residual leak, RSS flat over a
sustained request stream**. The arena was already sized for this (the per-conn
`+64` covers arg 32 B + task 32 B; the `+4096` slack covers the rt). No new dep
(`async` already declared); no API change.

- `programs/_server_async_smoke.cyr` strengthened from 2 to **16** sequential
  requests — each is its own batch, so the run cycles
  `async_run → reset_via → async_new_in(arena)` 16 times, robustly exercising the
  arena-backed recreate path (16/16 pass, with the silent-client DoS regression
  still held). An RSS-sampling probe was deliberately NOT added: the leak is
  sub-page-per-batch (~296 B), so a runtime RSS assertion would need thousands of
  iterations to signal and would be flaky; the fix is leak-free by construction
  (arena-backed + `reset_via` reclaims; arena pre-sized) and the 16-cycle smoke
  guards the recreate path.

### Docs — corrections from the upstream-claims verification pass

- **A2 reclassified**: `lib/async.cyr` `async_new_in(allocator)` is no longer an
  open cross-repo dependency — it landed at cyrius v6.1.22 and is adopted here.
  The roadmap / state.md cross-repo-deps entries are updated; the upstream
  cyrius filing `2026-06-09-async-runtime-no-free-task-leak.md` is satisfied.
- **AGNOS full-build blocker re-characterized — twice, ending accurate.** The
  `cyrius build --agnos` failure was first attributed to a "`lib/mmap.cyr`
  `CLONE_VM` stub"; an adversarial verification pass then proved **both that and
  an interim "unfixed upstream `thread.cyr` defect" framing wrong**. The true
  picture: (1) the `mmap.cyr:184` error is a single-pass include-offset artifact —
  the token is `thread.cyr:199`; (2) `thread.cyr`'s AGNOS dispatch is **already
  fixed in the cyrius 6.2.6 toolchain** (it routes agnos to a `thread_agnos.cyr`
  peer) — the failure is sandhi's **stale vendored `./lib` snapshot** (a pre-fix
  `thread.cyr`, no `thread_agnos.cyr`); and (3) refreshing `thread.cyr` clears
  `CLONE_VM` and exposes the **next** gap (`lib/async.cyr`'s raw
  `SYS_EPOLL_CREATE1`, which agnos doesn't define — it has `SYS_EPOLL_CREATE` +
  the portable `sys_epoll_create` wrapper). So the agnos full-build is a
  **cascade** — part **sandhi-side** (refresh the vendored stdlib snapshot) and
  part **upstream** (real stdlib agnos-compile gaps), needing a systematic
  agnos-completeness pass rather than a point fix. The corrected, honest filing is
  [`2026-06-15-cyrius-thread-agnos-clone-dispatch.md`](docs/development/issues/archive/2026-06-15-cyrius-thread-agnos-clone-dispatch.md);
  the agnos issue + roadmap + state.md are corrected to match. The x86_64
  authoritative build is byte-identical across the `thread.cyr` refresh, so none
  of this touches sandhi's release artifacts.
- **A3 (mDNS multicast) now has a proper upstream filing.** The verification
  pass confirmed cyrius `lib/net.cyr` still ships no IPv4 multicast primitives
  (no `IP_ADD_MEMBERSHIP` / `IP_MULTICAST_TTL` / `_LOOP` / `_IF` / `SO_REUSEPORT`,
  no `ip_mreq` struct, no join helper — only generic `sys_setsockopt`), and that
  it was the one Batch-A item tracked only as an inline roadmap bullet. Filed a
  paste-ready cyrius-side coordination doc with the exact constants / struct /
  preferred `net_join_multicast` helper sandhi needs for QM-mode + RFC 6763
  browsing (the QU-bit unicast resolver ships today and needs none of it):
  [`2026-06-15-cyrius-mdns-multicast-primitives.md`](docs/development/issues/archive/2026-06-15-cyrius-mdns-multicast-primitives.md).
  Closes the last untracked upstream item in sandhi's Batch A.

### Verified

- 992 assertions green (440 + 167 + 343 + 42); `_server_async_smoke` 16/16 PASS
  (silent-client regression held); lint 0/0; `cyrius fmt --check` clean; aarch64
  cross-build green; `dist/sandhi.cyr` regenerated at v1.5.3.

## [1.5.2] — 2026-06-15

**1.5.x Batch C2 — AGNOS DNS-entropy gap (sit-adoption-driven follow-up to C1).**
Closes the runtime half of the AGNOS adoption work surfaced in
[`2026-06-14-agnos-socket-backend-gap.md`](docs/development/issues/archive/2026-06-14-agnos-socket-backend-gap.md).
No cyrius pin change (stays 6.2.6). No public-surface change.

### Fixed — DNS TXID entropy portable across targets (`src/net/resolve.cyr`)

`_sandhi_resolve_random_u16` (the per-query DNS transaction-ID source that closes
the Kaminsky cache-poisoning window) seeded its 2 random bytes by opening
`/dev/urandom` via **bare Linux syscall numbers** (`open`=2 / `read`=0 /
`close`=3). Those are integer literals so they *compiled* on AGNOS (which is why
C1 didn't catch this), but at runtime the numbers mean different syscalls on the
agnos ABI and agnos has no `/dev/urandom` — so the TXID would fall through to the
weak clock-based fallback (or worse) on agnos, leaving DNS spoofable.

Replaced the hand-rolled `/dev/urandom` open/read/close with the stdlib
`sys_getrandom(buf, len, 0)` syscall-selector primitive (`syscalls` dep, already
declared — no new dependency). It is portable across **every** sandhi target via
the per-target selector — Linux `getrandom(2)`, **AGNOS #45** (kernel CSPRNG,
landed agnos 1.45.0), and the macOS / Windows peers (macOS routes through
`syscalls_linux_common.cyr` on both arches) — needs no filesystem access (works
under chroot / landlock / early boot), and is a strict upgrade over the old path
on Linux too. The portable clock-nanos fallback is unchanged. This is the
canonical "compose the stdlib primitive, don't hand-roll" move (CLAUDE.md), so it
needed **no `#ifdef`** — one portable call replaces the Linux-only block.

### Verified

- **AGNOS**: `sys_getrandom` resolves clean on `cyrius build --agnos` (standalone
  probe mirroring sandhi's exact call shape; `#45` links, no undefined symbol).
- **Linux runtime**: two successive `_sandhi_resolve_random_u16`-shape reads
  return valid in-range, distinct u16s (real CSPRNG, not the fallback).
- **All targets covered**: `sys_getrandom` is defined for Linux x86_64/aarch64,
  macOS x86_64/arm64, AGNOS, and Windows in the vendored syscall selector — the
  build emits no `undefined function 'sys_getrandom'`.
- 992 assertions green (440 + 167 + 343 + 42); lint 0/0; `cyrius fmt --check`
  clean; aarch64 cross-build green; `dist/sandhi.cyr` regenerated at v1.5.2.

### Status of AGNOS adoption (issue follow-ups)

With C1 (1.5.1, socket-syscall compile) + C2 (this release, DNS entropy), the
**sandhi-side** AGNOS transport work is complete. A full `cyrius build --agnos`
of a consumer still needs two items outside sandhi's scope, both tracked: the
upstream `lib/mmap.cyr` `CLONE_VM` agnos stub, and native `SSL_CTX_*` for the
bundle's `fdlopen`/`tls_dlsym` TLS-policy path (Batch A1). Separately, the ad-hoc
`programs/dns-probe.cyr` has a pre-existing stale include list (references
`SANDHI_PROF_PHASE_*` without including `obs/prof.cyr`) — not a C2 regression and
not in the gated test suite; noted for a future cleanup.

## [1.5.1] — 2026-06-15

**1.5.x Batch C1 — AGNOS socket-backend gap (sit-adoption-driven).** Closes the
compile half of [`2026-06-14-agnos-socket-backend-gap.md`](docs/development/issues/archive/2026-06-14-agnos-socket-backend-gap.md):
sandhi's transport layer no longer references raw Linux socket syscalls that the
AGNOS target leaves undefined, so a consumer (sit) that includes the bundle can
compile for `--agnos`. No cyrius pin change (stays 6.2.6, the pin 1.5.0 landed —
the prerequisite for this work).

### Fixed — agnos transport seam (`src/http/conn.cyr`, `src/server/mod.cyr`)

The HTTP client's timeout-bounded non-blocking connect and the async server's
non-blocking listen fd dropped to raw Linux syscalls (`SYS_FCNTL` / `SYS_SOCKET`
/ `SYS_CONNECT` / `SYS_SETSOCKOPT` + `SOL_SOCKET`) whose enum constants are
undefined on AGNOS, so `cyrius build --agnos` of any sandhi consumer failed to
**compile** (`undefined variable 'SYS_FCNTL'`). Every such site is now wrapped in
`#ifndef CYRIUS_TARGET_AGNOS` with an agnos counterpart under
`#ifdef CYRIUS_TARGET_AGNOS` (the stdlib `chrono`/`net` precedent). Per-primitive:

- **Bounded nb-connect** (`_sandhi_conn_connect_nb_a`) → agnos collapses to a
  blocking `sock_connect` (already portable via `lib/net.cyr`); `timeout_ms` is
  advisory there, identical to the existing `connect_ms == 0` path.
- **Per-op SO_RCVTIMEO/SO_SNDTIMEO** (`_sandhi_conn_set_timeout_ms_a`) → no-op on
  agnos (no `setsockopt` timeout analog; agnos `sock_recv` is
  poll-against-deadline at the caller, like the `dig`/`yo` backend).
- **IPv6 raw path** (`_sandhi_conn_connect_sa_nb_a`,
  `_sandhi_conn_open_v6_fully_timed_a` + its early-data twin) → AGNOS is
  IPv4-only today; the agnos branch fails closed (`SANDHI_CONN_OPEN_CONNECT`) so
  the client falls back to v4 without referencing a v6 socket API. Revisit when
  agnos gains `AF_INET6`.
- **Server listen-fd `O_NONBLOCK`** (`src/server/mod.cyr`) → fcntl compiled out
  on agnos; `sock_listen` already returns `Err` there (inbound TCP is agnos
  Phase B), so the async server bails before the cooperative accept loop.

**Linux/macOS unaffected — proven byte-identical**: the pre-change and
post-change `programs/smoke.cyr` binaries are `cmp`-identical (the `#ifndef`
blocks compile to the same code; the directives emit none). 992 assertions green
(440 + 167 + 343 + 42), lint 0/0, aarch64 cross-build still green,
`dist/sandhi.cyr` regenerated at v1.5.1. The agnos strip + the negative control
(unguarded `SYS_FCNTL` reproduces `undefined variable 'SYS_FCNTL'` on `--agnos`,
guarded compiles clean) were verified with a standalone probe.

### Known follow-ups (tracked, not silently scoped out)

The C1 fix closes the **socket-syscall compile** gap. A full `cyrius build
--agnos` of a sandhi consumer additionally needs, none of which are C1's scope:

- **DNS TXID entropy** (`src/net/resolve.cyr`) — random TXID still opens
  `/dev/urandom` via bare Linux syscall numbers (open=2/read=0/close=3). These
  are integer literals so they **compile** on agnos (not a blocker), but they're
  a latent runtime gap — agnos sources entropy via a syscall, not `/dev/urandom`.
  Tracked as roadmap C2 (wait for the agnos entropy-syscall surface to firm up).
- **Upstream stdlib agnos stubs** — sandhi's from-source build still trips a
  `lib/mmap.cyr` `CLONE_VM` agnos gap (same Linux-stub class as the cyrius-6.2.6
  chrono fix); cyrius-side.
- **Native `SSL_CTX_*` on agnos** (Batch A1) — the bundle's `fdlopen`/`tls_dlsym`
  TLS-policy path must retire onto native equivalents for agnos (where there is
  no libssl). Already tracked as the A1 cross-repo dependency.

## [1.5.0] — 2026-06-14

**cyrius pin `6.2.1` → `6.2.6`; the aarch64 `bayan` cross-build defect is fixed
upstream — aarch64 is a gating artifact again.** Opens the **1.5.x arc** as a
toolchain + cross-repo-issue cleanup pass (the resolved-defect backlog is
archived and the remaining open items are batched into the arc; see
`docs/development/roadmap.md`).

### Fixed

- **aarch64 cross-build resolved (cyrius 6.2.6).** The `cycc_aarch64`
  `error: unexpected enum` abort while assembling stdlib `bayan` (filed
  2026-06-12, reproduced on every toolchain 6.0.21–6.2.1) no longer occurs on
  6.2.6: `CYRIUS_DCE=1 cyrius build --aarch64 programs/smoke.cyr
  build/sandhi-smoke-aarch64` produces a valid `ELF 64-bit … ARM aarch64`
  binary. Zero sandhi-side change — the fix is purely in the upstream
  `cycc_aarch64` dependency-assembly path, as the filing predicted. Issue
  archived (`docs/issues/archive/2026-06-12-cyrius-aarch64-bayan-enum-parse.md`);
  [architecture/005](docs/architecture/005-aarch64-bayan-cross-build.md) updated
  to record the resolution.

### Changed

- **cyrius pin → 6.2.6.** Mechanical bump from 6.2.1; no source change. Full
  `.tcyr` suite green (440 + 167 + 343 + 42 = 992), `cyrius lint` 0 warnings /
  0 deferrals, `dist/sandhi.cyr` regenerated via `cyrius distlib`.
- **CI/release: aarch64 cross-build restored to a gating step.** With the
  upstream defect resolved, the "Cross-build aarch64" steps in `ci.yml` /
  `release.yml` drop the 1.4.11 best-effort warn-and-skip-on-failure tolerance
  and once again fail the job if the build fails (the "skip cleanly when
  `cycc_aarch64` is absent from the toolchain" guard is retained). The release
  ships the aarch64 convenience binary alongside the authoritative x86_64
  binary + source tarball + `dist/sandhi.cyr` again.

### Docs — issue backlog cleanup

- Archived five resolved issues to `docs/issues/archive/`: the aarch64
  cross-build defect (resolved here) plus the four sandhi-side defects closed
  across the 1.4.x arc — HTTP close-path drains-until-EOF (1.4.1), repeated
  HTTPS-request SIGSEGV (1.4.5), high-level client TLS-policy threading (1.4.6),
  and low-level TLS-policy-enforcement live SIGSEGV (1.4.7). `docs/issues/README.md`
  moved their rows from the active tables to the Archived table.
- Updated the two cross-repo coordination docs whose **sandhi side** is now
  delivered: `2026-05-10-daimon-server-max-conns.md` (sandhi-side enforcement
  shipped at 1.4.9 via `sandhi_server_run_async`; daimon-side collapse now
  unblocked) and `2026-05-22-cyrius-native-tls-in-6.0.x.md` (native transport
  operational + default since 1.4.5 / cyrius 6.1.21 — the sit-adoption gate is
  cleared; the residual pre-handshake `SSL_CTX_*` native enforcement stays
  tracked as a cross-repo dependency in the roadmap).

## [1.4.11] — 2026-06-12

**cyrius pin `6.1.21` → `6.2.1` (ecosystem-wide stdlib pin sweep).** Building
against the 6.2.1 snapshot surfaced two stdlib modules that no longer exist:
both were carved into **bayan** at cyrius 6.1.25.

### Changed

- **cyrius pin → 6.2.1.**
- **`[deps]`: dropped `json`, replaced `bigint` + `base64` with `bayan`.**
  - `json` was dead weight — sandhi rolls its own JSON-RPC codec in
    `src/rpc/json.cyr` (all `sandhi_json_*`-namespaced, no collision with the
    stdlib module it never called).
  - `bigint` + `base64` are sigil's transitive crypto deps (u256_* arithmetic
    for the SPKI-pin digest path, base64). Both now live in `bayan`, which
    re-exports the legacy `u256_*` / `base64_*` names via its compat aliases.
    `bayan` is ordered before `sigil` so those symbols resolve first.
- Verified green on 6.2.1: `cyrius deps` resolves cleanly, full `.tcyr` suite
  42/42, bench 4/4, `dist/sandhi.cyr` regenerated via `cyrius distlib`.

### Fixed

- **CI/release: aarch64 cross-build no longer gates the release.** The 6.2.1
  pin pulled stdlib `bayan` into `[deps]` (sigil's transitive dep), and
  `cycc_aarch64` aborts at parse time assembling it — `error: unexpected enum`.
  Reproducible with zero sandhi code (`deps = [syscalls, alloc, bayan]` + a
  three-line `main`); the x86_64 build of the identical source is clean, and
  every installed toolchain 6.0.21–6.2.1 reproduces it. This is an upstream
  `cycc_aarch64` dep-assembly/parser defect — sandhi can't patch stdlib or the
  compiler (No-FFI / compose-don't-reimplement). The "Cross-build aarch64
  (best-effort)" steps in `ci.yml` / `release.yml` now warn and skip the
  aarch64 artifact on failure instead of failing the job; the Archive step
  already guards on file presence, so the release ships its authoritative
  x86_64 binary + source tarball + `dist/sandhi.cyr` unaffected. Filed upstream
  at `docs/issues/2026-06-12-cyrius-aarch64-bayan-enum-parse.md`; documented in
  [architecture/005](docs/architecture/005-aarch64-bayan-cross-build.md) and
  tracked as a cross-repo dependency in `docs/development/roadmap.md`.

## [1.4.10] — 2026-06-09

**Closeout audit (P-1 / security / code-audit pass) — closes the 1.4.x arc.**
Full-codebase sweep over everything post-fold, with the heaviest scrutiny on the
least-audited 1.4.6–1.4.9 surfaces (TLS-policy threading, backend-aware
enforcement, the epoll server). Findings fixed in-slot; no cyrius pin change
(stays 6.1.21).

### Fixed — P1: async server hang on a silent client (DoS)

`_sandhi_server_async_handler` (1.4.9) called `async_await_readable(cfd)` before
recv, but `lib/async.cyr`'s await is an `epoll_wait(..., -1)` with an **infinite
timeout** — a client that connected and sent nothing blocked the entire
cooperative loop forever (and every other connection in the batch). Fix: the
handler no longer awaits — it recvs directly under the per-connection
`SO_RCVTIMEO` (the runtime is run-to-completion, so the await bought no
concurrency anyway). `sandhi_server_run_async` now also **floors `idle_ms` > 0**
(default 30 s) and always sets the recv timeout, since a cooperative loop must
bound every recv (a 0/blocking idle_ms is safe single-flight but not here).
Regression added to `programs/_server_async_smoke.cyr`: a silent connection is
held open while the real requests must still complete (the harness `timeout`
catches the pre-fix hang).

### Fixed — P2: unguarded allocations (null-after-alloc → SIGSEGV-on-OOM)

- `src/server/mod.cyr` — `async_new()` result now null-checked at both
  construction sites (matches the established "null-check every alloc" pattern;
  a null runtime into `async_spawn`/`async_run` would SIGSEGV on OOM).
- `src/http/stream.cyr` — `body_sb` (`_sandhi_sb_new_a`) and `chunk_state`
  (`_sandhi_chunk_state_new_a`) in the SSE/chunked read loop were used without a
  guard while their siblings (`header_sb`/`scratch`, `total_events_cell`/
  `stop_cell`) were checked; both now return `SANDHI_ERR_INTERNAL` on OOM. On the
  read path the 1.4.6 policy threading now drives into — a gap the 1.2.6–1.2.8
  OOM-guard audits missed.

### Audited — confirmed sound (no change)

- **1.4.7 native-fail-closed property HOLDS.** Inventoried every `tls_dlsym`
  callsite (3, all `SSL_CTX_*` in `apply.cyr`) and proved the only armer of
  `_sandhi_apply_hook` (`_sandhi_policy_pre_open_a`, via all of
  `sandhi_conn_open_with_policy_a` / `_sandhi_http_do_impl_a` /
  `sandhi_http_stream_opts_a`) gates on `enforcement_available()` — which is 0 on
  native via the active-backend check — before arming. Native never feeds a native
  ctx to a libssl `SSL_CTX_*` fn. The key-without-cert edge is safe (no
  constructor yields `mtls_key` without `mtls_cert`).
- **Public surface (1.4.5–1.4.9)**: all eight new verbs
  (`sandhi_tls_use_*` / `_backend` / `_native_available`, `_pin_available`,
  `http_options_tls_policy` / `_get_tls_policy`, `server_run_async`) have
  docstrings + test/probe coverage.

### Docs — docstrings + tidy

Added docstrings to two standalone verbs that lacked them
(`sandhi_hpack_encode_literal_indexed_name`, `sandhi_discovery_chain_as_resolver`).
Bare default-alloc wrappers intentionally rely on their `_a` twin's docstring
(codebase-wide convention) — not treated as gaps.

### Verified

- 992 assertions green (440 + 167 + 343 + 42; unchanged).
- `programs/_server_async_smoke.cyr` (with the silent-client regression): 2/2,
  PASS in ~1.4 s; `_policy_runtime_probe.cyr` ALL GATES PASS.
- Native (no-flag) + libssl (`-D CYRIUS_TLS_LIBSSL`) smoke link; `cyrius lint`
  0 warnings / 0 deferrals; `cyrfmt --check` clean; `dist/sandhi.cyr` at v1.4.10.

**Closes the 1.4.x arc.** The next release shapes against sit adoption (1.5.x).

## [1.4.9] — 2026-06-09

**Epoll-cooperative server (`max_conns` enforced) + cyrius pin 6.1.20 → 6.1.21
(TLS flag flip completed).** The server's `max_conns` option, a no-op since
0.7.2, is now enforced via a new concurrent accept loop (worker shape **decided:
epoll-cooperative**, `lib/async.cyr`); and the 1.4.8 native-as-no-flag-default
convention is now real, since cyrius 6.1.21 inverted its `lib/tls.cyr` default.

### Added — `sandhi_server_run_async(addr, port, handler_fp, ctx, opts)` (+1 verb, `src/server/mod.cyr`)

- Batched cooperative accept loop over the stdlib `lib/async.cyr` runtime:
  drain the accept queue non-blocking up to `max_conns` (default 128) per cycle,
  spawn a handler task per connection, run the batch to completion via
  `async_run`, reset the per-batch arena, repeat; block on the listen fd
  (`async_await_readable`) when the queue is empty. `max_conns` is the per-drain
  concurrency cap — the enforcement daimon asked for.
- The handler signature matches the sync path
  (`fn handler(ctx, cfd, req_buf, req_len)`) and runs **single-threaded /
  cooperative** — no thread-safety requirement (the rejected thread-pool shape
  would have needed it), but it must not block indefinitely (per-connection
  `idle_ms` / SO_RCVTIMEO bounds slow peers, as on the sync path). Smuggling
  rejection (CL+TE / dup Host/CL/TE → 400) is applied per connection, mirroring
  the sync loop.
- **Per-handler recv buffers** (the no-interleave invariant a concurrent server
  must own — the sync path's process-global `_hsv_req_buf` is unsafe under
  concurrency): each handler's buffer + arg struct come from a single
  `max_conns`-sized arena, reset each batch, so the large allocations don't
  accumulate. New `deps`: `async` + `atomic`.

### Unchanged — sync path

`sandhi_server_run` / `sandhi_server_run_opts` stay single-flight; the async loop
is strictly opt-in. daimon can now collapse its hand-rolled `serve_async` (accept
loop + per-call buffer + smuggling-check duplication) onto `sandhi_server_run_async`.

### Filed — cyrius-side `lib/async.cyr` leak (cross-repo)

`cyrius/docs/development/issues/2026-06-09-async-runtime-no-free-task-leak.md` —
`async.cyr` allocates its runtime + task structs from the global bump allocator
(no `free`) and `async_run` closes the runtime's epfd, forcing a per-batch
recreate, so each drained batch leaks ~32 B/connection there. sandhi bounds its
own buffers via the arena; eliminating the residual leak needs an arena-aware
async runtime (`async_new_in(allocator)`) upstream. Same leak daimon's
`serve_async` already has. Tracked as a roadmap cross-repo dependency.

### Changed — cyrius pin 6.1.20 → 6.1.21; TLS flag flip completed

cyrius 6.1.21 inverted its `lib/tls.cyr` backend default (the change filed at
1.4.8): **native is now the no-flag default**, `-D CYRIUS_TLS_LIBSSL` opts out to
the deprecated libssl-only build, and legacy `-D CYRIUS_TLS_NATIVE` is a no-op
alias. 6.1.21 also re-folded sandhi 1.4.5→1.4.8 into `lib/sandhi.cyr`. So the
1.4.8 interim is removed:

- `ci.yml` + `release.yml`: dropped `-D CYRIUS_TLS_NATIVE` from the native smoke
  link-proof + the three native live gates (native is the no-flag default now);
  the libssl link-proof builds with `-D CYRIUS_TLS_LIBSSL`. The interim flag
  banner is gone.
- Verified on 6.1.21: no-flag build → native (`tls_get_backend()` = native,
  smoke 1.38 MB); `-D CYRIUS_TLS_LIBSSL` → libssl (0.57 MB); legacy
  `-D CYRIUS_TLS_NATIVE` → native (no-op alias).
- The "Inverted-default TLS build" roadmap cross-repo dependency is resolved.
  CLAUDE.md / `docs/architecture/004` updated to drop the "depends on upstream /
  until it lands" caveat.

### Verified

- `programs/_server_async_smoke.cyr` (forked: child serves, parent drives two
  sequential localhost requests across batch-drain → arena-reset → next-batch):
  2/2 → 200, PASS.
- 992 assertions green (440 + 167 + 343 + 42; unchanged — the async server is a
  live/forked smoke gate, not a backend-agnostic unit suite).
- Native + libssl smoke link; `cyrius lint` 0 warnings / 0 deferrals;
  `cyrfmt --check` clean; `dist/sandhi.cyr` regenerated at v1.4.9.

## [1.4.8] — 2026-06-09

**TLS backend flag-polarity flip (target convention) + interim green CI.**
Documentation/build-convention change; no functional source change (cyrius pin
stays **6.1.20**).

### Changed — TLS backend flag polarity flipped to native-as-no-flag-default

The repo's **target convention** is now: native is the no-flag default and
`-D CYRIUS_TLS_LIBSSL` is the explicit opt-in for the deprecated libssl bridge —
the inverse of the 1.4.5–1.4.7 `-D CYRIUS_TLS_NATIVE` opt-in. Applied across the
docs + gate programs: `CLAUDE.md` Quick Start + TLS note, `docs/architecture/004`,
the four `programs/*.cyr` gate comments + the probe skip message, and the
`src/tls_policy/mod.cyr` backend-selection header.

### Interim — CI/release keep `-D CYRIUS_TLS_NATIVE` until the cyrius flip lands

The target convention needs an **upstream cyrius change** that is NOT in the
pinned toolchain (6.1.20) or cyrius HEAD — `lib/tls.cyr` is still
`#ifdef CYRIUS_TLS_NATIVE` (native opt-IN; a no-flag build resolves to libssl,
verified directly). So `ci.yml` + `release.yml` **keep `-D CYRIUS_TLS_NATIVE`**
on the native smoke link-proof + the three native live gates
(`_policy_runtime_probe`, `_https_native_loop_gate`, `_https_policy_threading_gate`),
with an interim banner pointing at the filed cyrius issue; the libssl link-proof
builds with no flag (the real 6.1.20 default). This keeps CI **green and actually
exercising native** (native smoke 1.37 MB with the native stack linked vs 562 KB
libssl; all three native gates PASS) instead of the no-flag builds silently
falling back to libssl. When cyrius ships the inverted default and the pin moves
to it, drop `-D CYRIUS_TLS_NATIVE` from the native steps + add
`-D CYRIUS_TLS_LIBSSL` to the libssl step, and remove the banner.

### Filed — cyrius-side inverted-default (completes the flip)

`cyrius/docs/development/issues/2026-06-09-invert-tls-backend-default-native-no-flag.md`
— the exact `lib/tls.cyr` change (invert `#ifdef CYRIUS_TLS_NATIVE` →
`#ifndef CYRIUS_TLS_LIBSSL`: native compiled-in + default, `-D CYRIUS_TLS_LIBSSL`
opts out), keeping `-D CYRIUS_TLS_NATIVE` as a no-op alias for the transition,
plus the binary-size trade-off + acceptance criteria. Tracked as a roadmap
cross-repo dependency ("Inverted-default TLS build").

### Verified

- Native smoke (`-D CYRIUS_TLS_NATIVE`, DCE) links the native stack (1.37 MB);
  libssl smoke (no flag) builds (562 KB).
- All three native live gates PASS for real on the native build (not skip).
- 992 assertions green; `cyrius lint` 0 warnings / 0 deferrals; `cyrfmt --check`
  clean; `dist/sandhi.cyr` regenerated at v1.4.8.

## [1.4.7] — 2026-06-09

**Backend-aware TLS-policy enforcement — eliminates the live-network
SIGSEGV.** Fixes `docs/issues/2026-06-09-tls-policy-enforcement-live-segfault.md`:
the low-level policy openers crashed on a reachable network. No cyrius pin
change (sandhi-side fix; stays on 6.1.20).

### Fixed — TLS-policy enforcement SIGSEGV on a live network (both backends)

Two distinct faults, both now fail closed instead of crashing:
- **native + trust-store / mTLS** — `_sandhi_apply_hook` fed the *native*
  TLS ctx to libssl `SSL_CTX_load_verify_locations` / `_use_certificate_file`
  / `_use_PrivateKey_file` (resolved via `tls_dlsym`), which faults — those
  fns only apply to a libssl `SSL_CTX`.
- **libssl + SPKI pin** — a single libssl pinned open SIGSEGV'd in cyrius's
  libssl `tls_get_peer_spki_der` extraction (a **cyrius regression** on the
  deprecated backend — it worked at 1.3.0; localized: `[L-trust]` with a
  hooked handshake refuses cleanly, only `[L-pin]` faults, in the
  post-handshake SPKI read).

### Changed — `sandhi_tls_policy_enforcement_available()` is backend-aware (+1 verb)

- `sandhi_tls_policy_enforcement_available()` (trust-store / mTLS) now
  returns 0 on the **native** backend — there's no libssl `SSL_CTX` to
  configure, so a trust/mTLS policy **fails closed** (`SANDHI_ERR_TLS`)
  instead of faulting. (Available again once cyrius ships native
  `SSL_CTX_*` equivalents — cross-repo dep.)
- **New** `sandhi_tls_policy_pin_available()` — SPKI pinning is
  backend-agnostic (`tls_get_peer_spki_der`, 1.4.2), so it's available on
  native even with **no libssl present** (this is what lets high-level
  pinning work on a native-only box; the 1.4.6 gate previously skipped
  there). Excludes the libssl backend pending the cyrius SPKI fix, so
  libssl pinning fails closed rather than crashing.
- `_sandhi_policy_pre_open_a` (`src/tls_policy/apply.cyr`) now gates the
  two enforcement modes separately — trust/mTLS on `enforcement_available()`,
  pinning on `pin_available()` — and fails closed BEFORE arming the hook, so
  the faulting paths are never reached. Flows through the low-level
  `sandhi_conn_open_with_policy` and the 1.4.6 high-level threading alike.

### Changed — live gates

- `programs/_policy_runtime_probe.cyr` reworked + built native
  (`-D CYRIUS_TLS_NATIVE`, CI updated): per-backend availability report +
  default-policy / wrong-pin-fail-closed / trust-store-refused, all crash-free
  on the native default. (Switching backends mid-process after a native
  handshake destabilizes the deprecated libssl stack — not a real consumer
  scenario, noted in the probe + issue — so it tests native only; libssl
  crash-safety verified during development.)
- `programs/_https_policy_threading_gate.cyr` now gates on `pin_available()`
  instead of the libssl-coupled `enforcement_available()`, so it runs for
  real on native (incl. native-without-libssl) rather than skipping.

### Still tracked (cyrius-side, cross-repo)

The SIGSEGV is gone, but full enforcement parity needs cyrius: (a) native
`SSL_CTX_*` equivalents in `lib/tls_native.cyr` to make native trust-store /
mTLS *enforce* (not just fail closed); (b) fix the libssl
`tls_get_peer_spki_der` regression so libssl pinning works again. Both folded
into the roadmap "native TLS-policy enforcement" gate for libssl retirement.

### Verified

- 992 assertions green (440 + 167 + 343 + 42; unchanged — backend-agnostic
  unit suites; enforcement-availability is covered by the live gates, not
  unit-tested since it touches `tls_dlsym`).
- `programs/_policy_runtime_probe.cyr` (native, live): backend=native,
  pin_available=1, trust_mtls_available=0; default PASS, wrong-pin
  fail-closed (err=TLS), trust-store refused — no crash.
- `programs/_https_policy_threading_gate.cyr` (native, live): ALL GATES PASS.
- Isolation repro (dev): all four (backend × {pin, trust}) refuse cleanly,
  exit 0 — was SIGSEGV on libssl-pin and native-trust before.
- `cyrius lint` 0 warnings / 0 deferrals; `cyrfmt --check` clean.
- `dist/sandhi.cyr` regenerated at v1.4.7.

## [1.4.6] — 2026-06-09

**High-level client TLS-policy threading + cyrius pin 6.1.19 → 6.1.20.**
Closes the hoosh v2.2.0 P1: a TLS policy (cert pinning / mTLS /
trust-store) can now be attached to `sandhi_http_options` and is enforced
through the high-level `sandhi_http_*` request path — including
`sandhi_http_stream` — instead of only the low-level
`sandhi_conn_open_with_policy`. Wiring only; no new crypto.

### Added — `sandhi_http_options_tls_policy` (+2 verbs, `src/http/client.cyr`)

- `sandhi_http_options_tls_policy(opts, policy)` — attach a policy built
  via `sandhi_tls_policy_new_pinned` / `_new_mtls` / `_new_trust_store` /
  `_combine`. Default 0 = today's behavior (no enforcement).
- `sandhi_http_options_get_tls_policy(opts)` — getter (0 for null opts).
- Options struct grew 72 → 80 bytes (new slot at offset 72).

### Changed — HTTPS request path honors the attached policy

- `_sandhi_http_do_impl_a` (`src/http/client.cyr`) and
  `sandhi_http_stream_opts_a` (`src/http/stream.cyr`): when `opts` carries
  a policy and the scheme is HTTPS, the open is bracketed by
  `_sandhi_policy_pre_open_a` / `_sandhi_policy_post_open_a`
  (`src/tls_policy/apply.cyr`) — arm the `_sandhi_tls_hook_override` for
  trust-store / mTLS layering, then run the post-handshake SPKI pin check.
  The existing v4/v6 timed opener is reused, so connect/read/write
  deadlines + IPv6 are threaded for free.
- **Fail-closed**: if the policy demands enforcement and
  `sandhi_tls_policy_enforcement_available()` is 0, the request returns
  `SANDHI_ERR_TLS` rather than opening unpinned (matches ADR 0004).
- **Pool + 0-RTT bypass**: a policy-bound HTTPS request skips the
  connection pool (a pooled conn was opened under whatever policy created
  it; policy conns are single-use) and skips 0-RTT.
- Threaded via a module-level `_sandhi_tls_policy_pending` flag in the
  dispatch entry-points (save+restore, mirroring the 0-RTT / cred-digest
  flags); the streaming path reads the policy straight off `opts`. The
  policy applies to every hop of a redirect-follow within a dispatch (a
  pinned host that 30x's cross-authority fails closed on the next hop's
  SPKI — the safe default; per-hop re-pin waits for a consumer ask).

### Changed — module order (`cyrius.cyml` + program/test includes)

- `tls_policy/policy.cyr` + `fingerprint.cyr` + `apply.cyr` moved ahead of
  `http/client.cyr` / `http/stream.cyr` so the high-level paths call the
  policy pre/post-open helpers directly under cyrius's single-pass model.
  The trio depends only on `conn.cyr` (ALPN wire + hook-override globals)
  + stdlib + sigil, so it rides high in the order. 25 program/test include
  blocks reordered to match; no behavioral change for any module.

### Added — live gate `programs/_https_policy_threading_gate.cyr`

Native-built (`-D CYRIUS_TLS_NATIVE`). Three gates vs one.one.one.one:
no-policy GET succeeds (unset path unchanged); WRONG-pin GET fails closed
with `err=TLS`; a pin captured live from the peer SPKI succeeds (proves
pinning accepts a matching cert, not just "always reject"). Skip-cleanly
offline. Wired into CI. The SPKI path is backend-agnostic since 1.4.2, so
this gate is live-safe on native.

### Changed — cyrius pin 6.1.19 → 6.1.20

Mechanical bump (zero runtime source change). cyrius 6.1.20 folds sandhi
1.4.5 into `lib/sandhi.cyr` (the consumer-side companion to 6.1.19's TLS
fixes) and lands a macho-arm `*at()`/stat Darwin syscall port — **not
sandhi-facing** (arm64-macOS backend only; x86 / aarch64-Linux
byte-identical). Silences the toolchain-drift warning against the local
6.1.20 cycc.

### Filed — pre-existing TLS-policy enforcement live SIGSEGV (not 1.4.6)

`docs/issues/2026-06-09-tls-policy-enforcement-live-segfault.md`: the
**low-level** `sandhi_conn_open_with_policy` faults on a LIVE network in
the still-libssl-coupled enforcement (libssl SPKI read on the libssl
backend; trust-store `SSL_CTX_*` config on the native backend). Pre-exists
1.4.6 (reproduces on pristine `main`); `programs/_policy_runtime_probe.cyr`
skip-cleans offline so CI stays green. Tied to the tracked "native
TLS-policy enforcement" gate for full libssl retirement. The 1.4.6
high-level gate deliberately exercises only the backend-agnostic SPKI
path, which is live-safe. **Caveat (same root):** because
`sandhi_tls_policy_enforcement_available()` gates on libssl symbol
resolution (not backend-aware), the high-level pinning path fails closed —
and the new gate skip-cleans — on a native build where **libssl is not
present** (minimal CI runners); it works wherever libssl is installed
(local dev, most distros). Making SPKI-pin availability backend-aware is
part of the filed P2.

### Verified

- 992 assertions green (440 sandhi + 167 h2 + 343 alloc + 42 rpc; +13 over
  1.4.5's 979 — new `alloc/146/` groups: tls_policy roundtrip, pending-flag
  default, options-layout-intact).
- `programs/_https_policy_threading_gate.cyr` (native, live): ALL GATES
  PASS — no-policy 200, wrong-pin fail-closed TLS, correct-pin 200.
- `cyrius build -D CYRIUS_TLS_NATIVE programs/smoke.cyr` green.
- `cyrius lint` 0 warnings / 0 untracked deferrals; `cyrfmt --check` clean.
- `dist/sandhi.cyr` regenerated at v1.4.6.

## [1.4.5] — 2026-06-09

**Native TLS by default + P1 repeated-request SIGSEGV fixed + cyrius
pin 6.0.87 → 6.1.19.** Root-caused the hoosh-reported 4th-request HTTPS
crash to an upstream cyrius allocator/fdlopen bug, switched sandhi's default
TLS backend to the native stack, and re-pinned to cyrius 6.1.19 which lands
the two upstream root fixes — verified end-to-end.

### Fixed — P1: HTTPS repeated-request SIGSEGV (root cause = upstream; fixed 6.1.19)

`sandhi_http_get`/`_post` to one HTTPS host SIGSEGV'd on the ~4th
sequential call (reported by hoosh v2.2.0;
`docs/issues/2026-06-09-https-repeated-request-segfault.md`). Traced to
**cyrius `lib/alloc.cyr`'s `brk(2)` bump heap colliding with glibc
malloc's brk arena** (pulled in by `lib/fdlopen.cyr` loading libssl) —
two brk managers, one program break; the collision lands when cyrius's
heap first grows past its initial 1 MB (request #4, given the high-level
client leaks ~256 KB/request into `default_alloc()`). **Not a sandhi
conn-lifecycle bug** — reproduces with zero sandhi code, and switching
the per-iter leak from `brk` `alloc()` to `mmap` eliminates it (the
smoking gun). Filed two upstream cyrius issues, **both fixed in cyrius
6.1.19**:
- `2026-06-09-brk-bump-heap-vs-fdlopen-libssl-malloc.md` — cyrius moved the
  Linux heap off raw `brk(2)` onto an **anonymous-`mmap` chunk-bump
  allocator**; no more brk-vs-glibc contention.
- `2026-06-09-native-tls-handshake-gap-public-servers.md` — cyrius fixed
  cert-chain / intermediate ordering so the native stack handshakes
  Cloudflare-fronted hosts (example.com), not just 1.1.1.1.

Verified at 6.1.19: **native** `sandhi_http_get` ×6 to example.com → 6/6
status 200, no crash (was handshake-fail at 6.1.18); **libssl opt-in** ×6 to
example.com → 6/6 status 200, EXIT 0 (was SIGSEGV/139 on the 4th).

### Changed — native TLS is the default backend; libssl is a deprecated opt-in

sandhi now defaults to the native TLS stack (`lib/tls_native.cyr`), which
loads no libssl/glibc and so has no brk contention — verified crash-free
(6/6 sequential native `sandhi_http_get` to one HTTPS host). The native
stack is the build default **only when compiled with `-D CYRIUS_TLS_NATIVE`**
(no manifest-level define exists); sandhi's build, CI, and Quick Start
pass it, and **consumers must too** to get the native default. See
`docs/architecture/004-native-tls-default.md`.

### Added — TLS backend-selection surface (+4 verbs, `src/tls_policy/mod.cyr`)

- `sandhi_tls_use_native()` — switch to native (returns -1 if not compiled in).
- `sandhi_tls_use_libssl()` — opt out to the deprecated libssl bridge
  (safe on repeated requests as of the 6.1.19 alloc fix; still deprecated).
- `sandhi_tls_backend()` — active backend (0 = libssl, 1 = native).
- `sandhi_tls_native_available()` — 1 if the native stack was compiled in.

### Fixed — unconditional `tls_get_session` session-ref leak (libssl path)

`_sandhi_conn_finalize_with_early_data_a` (`src/http/conn.cyr`) captured a
refcount-bumped `SSL_SESSION` on **every** TLS connection, even with the
session cache off (the default) — where `_store` is a no-op that never
frees it, leaking one session ref per connection on the libssl backend.
Gated the capture on `sandhi_session_cache_enabled()`.

### Added — P1 regression gate

`programs/_https_native_loop_gate.cyr` — N≥4 sequential native
`sandhi_http_get` to one HTTPS host must complete crash-free
(skip-cleanly when offline). Wired into CI; targets 1.1.1.1 (a host the
native stack handshakes today). CI also gains a libssl-path link proof so
the opt-in keeps building.

### Verified

- 979 assertions green (440 sandhi + 167 h2 + 330 alloc + 42 rpc;
  unchanged — backend-agnostic unit suites).
- Native HTTPS loop gate: backend=native, 6/6 requests OK, no crash (vs
  1.1.1.1). libssl path still builds.
- `cyrius build -D CYRIUS_TLS_NATIVE programs/smoke.cyr` green; libssl
  smoke build green.

### Notes

The two upstream cyrius P1 fixes landed in 6.1.19 (re-pinned here). Full
libssl *retirement* now has one remaining blocker: wiring TLS policy
enforcement (pinning / mTLS / trust-store in `apply.cyr`, still
`tls_dlsym`/libssl-coupled) for the native backend. Plain HTTPS is native
today; policy-bearing connections still imply libssl.

## [1.4.4] — 2026-06-07

**Closeout housekeeping batch: roadmap slot realignment +
`_sandhi_conn_connect_nb` factoring decision.** Two small closeout-arc
items; the only code change is a doc comment. No public-API or behavioral
change. (The sigil transitive-deps fix landed in 1.4.3, documented there.)

### Changed — `_sandhi_conn_connect_nb` factoring decision (option b)

Resolved the parked factoring slot. sandhi's `_sandhi_conn_connect_nb`
(nb-connect + `poll(POLLOUT)` + `SO_ERROR` readback) shares its shape
with cyrius `regression_network_probe`. Decision: **(b) parallel
evolution** — do not extract a shared `net_connect_nb` primitive.
Connect runs once per conn-open (not per request), so a shared primitive
would not measure. Documented at the callsite (`src/http/conn.cyr`) and
here; no code change, no cyrius dependency.

### Changed — roadmap slot-number realignment

The 1.4.x closeout-arc subsections still labeled the pending `max_conns`
/ `connect_nb` slots "1.4.1" / "1.4.2", but those version numbers shipped
other work (1.4.1 close-path framing fix; 1.4.2 ALPN/SPKI native-TLS
rewire; 1.4.3 buried-deferral sweep + pin + sigil deps). Renumbered to
the real sequence: `connect_nb` resolved here at 1.4.4; `max_conns`
enforcement → 1.4.5 (still gated on the worker-shape design pick).
Updated the shipped log + the "Why this roadmap exists" slot mapping.

Also refreshed `docs/development/state.md`'s live-state sections, which
had drifted to pre-fold / 1.4.0-era values: Toolchain pin → 6.0.87;
Fold-status → folded / post-fold maintenance; Source module
statuses/counts (dropped stale "scaffold"/"stubbed" on done modules —
`error`, `apply`, `local`); Tests → 979 across four suites;
Dependencies → actual `[deps]` (incl. the 1.4.3 `ct`/`keccak`/
`thread_local` crypto deps); Next → 1.4.5 as the unambiguous next-up.

### Verified

- 979 assertions green (440 sandhi + 167 h2 + 330 alloc + 42 rpc;
  unchanged — no behavioral change).
- `cyrius lint` 0 warnings, 0 untracked deferrals; `cyrfmt --check` clean.
- `cyrius build programs/smoke.cyr` green; `dist/sandhi.cyr` regenerated
  at v1.4.4.

## [1.4.3] — 2026-06-07

**Buried-deferral gate sweep (drains the 1.4.x closeout queue's P2
lead) + cyrius pin 6.0.82 → 6.0.87 + sigil transitive-deps fix.**
Bundled closeout housekeeping — the deferral drain is comment-only, the
pin bump is source-free, and the sigil fix is a `[deps]` / build-include
change (mirrors 1.3.4's annotation-pass + pin-bump bundling).

### Changed — buried-deferral gate drained + flipped to fail-mode

The CI cyrlint **buried-deferral gate** flags `src/` comments carrying
deferral vocabulary (`for now` / `out of scope` / `follow-up` /
`not yet` / `deferred` / `NOT_IMPLEMENTED`) that aren't cross-referenced
to a CHANGELOG / issue / roadmap entry. It ran in report mode (sub-`warn`,
so it never gated a ship). This slot drains every untracked deferral and
flips the gate to fail-mode.

- **12 sites drained.** The roadmap's enumerated list of 8 was an
  undercount — it missed 4 in `src/http/h2/`; the gate reports the full 12.
  Resolution per site:
  - **Real deferred work → tracked in roadmap** (per the
    no-silent-scope-outs rule), comment reworded to reference it:
    - `src/discovery/daimon.cyr` — resolver-ctx +8 reserved slot
      (auth token / timeouts).
    - `src/http/client.cyr` — per-hop cred-digest recompute on
      cross-authority redirect-follow (also CHANGELOG [1.3.3]).
    - `src/http/pool.cyr:31` — per-pool mutex / thread-safety.
    - four `src/http/h2/` items grouped under a new **h2
      spec-completeness** roadmap bullet: peer-SETTINGS `ENABLE_PUSH` /
      `MAX_HEADER_LIST_SIZE` enforcement (`conn.cyr`); HEADERS-frame
      buffer-cap override + request-body DATA-frame fragmentation
      (`request.cyr`); flow-control window manager (`response.cyr`).
    All land in the **Wait-for-second-consumer-ask** bucket — none is
    committed work; each unblocks on a consumer whose traffic exercises it.
  - **Incidental / permanent-by-design → reworded** to drop the trigger
    phrase: `src/discovery/local.cyr` (RFC 6763 DNS-SD is a distinct
    feature class, not a deferral); `src/http/pool.cyr:380` +
    `src/http/stream.cyr:116` (sentinel-value comments);
    `src/http/response.cyr:313` (historical narration of work that
    shipped at 1.1.1).
  - **False-positive on a constant name → `#skip-lint`**:
    `src/server/mod.cyr` `HTTP_NOT_IMPLEMENTED = 501` is the standard
    RFC 7231 §6.6.2 status constant, not a deferral.
- **Gate flipped to fail-mode** — `.github/workflows/ci.yml`'s lint step
  now fails on any `deferral line N: untracked` cyrlint output (previously
  only `warn` lines gated). Future untracked deferrals are caught at PR time.

### Changed — cyrius pin 6.0.82 → 6.0.87

Mechanical bump; zero sandhi source change. 6.0.83–6.0.87 are a TLS /
Windows / AGNOS-env band; the sandhi-relevant pieces are **full TLS
ciphersuite enablement** + **macOS native-TLS fixes** (directly relevant
since 1.4.2 put sandhi's transport on the sovereign native-TLS backend).
The Windows-pillar + AGNOS getenv/envp work is not sandhi-facing. Pin
floor 6.0.82 → 6.0.87 (latest 6.0.x; tested green).

### Fixed — sigil transitive deps (`sha256` linkage)

`src/tls_policy/apply.cyr`'s SPKI-pin digest calls sigil's one-shot
`sha256`, but sigil does not declare its own transitive deps
(`ct` / `keccak` / `thread_local`). With only `sigil` in `[deps] stdlib`,
`cyrius deps` left `sha256` unresolved — the symbol dropped from the link
(a `ud2` fixup that SIGILLs if the SPKI digest path executes). Fixed
sandhi-side, native-clean (no FFI): added `ct` / `keccak` /
`thread_local` to `[deps] stdlib`, and included the crypto chain
explicitly in `programs/_policy_runtime_probe.cyr` (the live-gate target)
so `sha256` links there. Verified `sha256` links and hashes correctly
(`SHA-256("ABC")` → `b5d4…`). This is sigil's packaging gap surfaced from
the consumer side; the fix is declaring the deps, never re-adding libssl
FFI (ADR 0001 / CLAUDE.md "No FFI"). The live SPKI gate's remaining fault
is in the **deprecated libssl backend**'s cert-extraction path (inside
libcrypto) — that backend is retiring for native TLS and is out of
sandhi's scope.

### Verified

- **Buried-deferral sweep**: 0 untracked deferrals across `src/` (was 12).
- **sigil `sha256`**: links + hashes correctly (`SHA-256("ABC")` → `b5d4…`).
- **979 assertions green** against the 6.0.87 snapshot (440 sandhi + 167
  h2 + 330 alloc + 42 rpc; unchanged — comment / pin / deps-list only).
- `cyrius lint` 0 warnings (modulo the `huffman.cyr` allowlist);
  `cyrfmt --check` clean across `src/` + `programs/` + `tests/`.
- `cyrius build programs/smoke.cyr` green; ELF OK.
- `dist/sandhi.cyr` regenerated via `cyrius distlib` at v1.4.3.

## [1.4.2] — 2026-06-06

### Changed

- **Dropped the ALPN-read + SPKI-pin libssl bindings** — moved onto cyrius 6.0.82's typed,
  backend-agnostic stdlib verbs `tls_get_alpn_selected` / `tls_get_peer_spki_der`. sandhi no
  longer reads the raw libssl `SSL*` (`load64(tls_ctx+8)`) or `tls_dlsym`-resolves
  `SSL_get0_alpn_selected` / `SSL_get1_peer_certificate` / `X509_get_pubkey` / `i2d_PUBKEY`
  for these post-handshake reads — they live in `lib/tls.cyr` now and work on either the
  libssl or the native TLS backend. Closes the cyrius native-TLS Mini-arc E consumer rewire:
  with this, sandhi runs over the sovereign native TLS transport (`tls_set_backend`) with no
  ALPN/SPKI libssl coupling. `_sandhi_alpn_read_selected` → `tls_get_alpn_selected`;
  `_sandhi_check_spki` → `tls_get_peer_spki_der` + SHA-256. Pinned cyrius 6.0.55 → 6.0.82.
  (The remaining `tls_dlsym` sites are pre-handshake `SSL_CTX_*` mTLS / trust-store config —
  a separate rewire when typed wrappers ship for those.) Tests: h2 167, sandhi 440 — green.

## [1.4.1] — 2026-06-03

**HTTP/1.1 `Connection: close` read path now frames by Content-Length /
chunked instead of draining until EOF + cyrius pin 6.0.1 → 6.0.55.** Fixes a
hang/timeout against servers that send a complete, Content-Length-framed
response with `Connection: close` but do not promptly close the socket —
notably **chromedriver** and **Chromium's DevTools** HTTP endpoint (filed
`docs/issues/2026-06-03-http-close-path-drains-until-eof.md`, surfaced by
yantra's M2 WebDriver work). `_sandhi_http_exchange_a` (the non-keep-alive
path, `src/http/client.cyr`) called `sandhi_conn_recv_all_deadline`, which
reads until EOF / max / deadline and never consults the framing headers; the
peer's complete CL-framed response sat buffered while the read blocked to the
deadline and returned `SANDHI_ERR_TIMEOUT`. Fix swaps in
`_sandhi_http_recv_framed` — the **same** incremental, header-framed reader the
keep-alive path (`_sandhi_http_exchange_keepalive_a`) has used since 0.8.0 — and
mirrors its `0 - 2` must-close-sentinel handling (the close path closes the conn
right after, so the sentinel just means "full response received"). EOF-delimited
HTTP/1.0 responses (no CL, no chunked) still work — `_sandhi_http_recv_framed`
returns the bytes read at EOF. No public API change; read-path behavior only.
**Verified**: live GET to chromedriver `/status` now returns `err_kind=0
status=200` (was `err_kind=4` TIMEOUT); a normal Content-Length+close server
still returns 200 (no regression). **979 assertions green** (440 sandhi + 167
h2 + 330 alloc + 42 rpc; unchanged — the fix reuses already-tested framing).
`cyrius lint` 0 warnings; `cyrfmt --check` clean. Pin floor 6.0.1 → 6.0.55
(latest 6.0.x; tested green). `dist/sandhi.cyr` regenerated at v1.4.1.

## [1.4.0] — 2026-05-22

**Session-cache TTL + max-size eviction (lead of 1.4.x
closeout arc).** Also closes two silent-prereq bugs carried
since 1.3.1 that prevented the cache from working in any
realistic environment.

### Added — TTL + max-size eviction

The 1.3.1 entry-struct slot documented as reserved for
`last_used_ms` is now wired up. Cache no longer grows
unbounded; entries age out + LRU-evict when at the size cap.

- **New public verbs** (+5):
  - `sandhi_session_cache_set_max_size(n)` — default 256.
    Clamps to 1 on `n < 1`.
  - `sandhi_session_cache_max_size()` — query current.
  - `sandhi_session_cache_set_max_age_ms(ms)` — default
    86_400_000 (24h). Clamps to 1 on `ms < 1`. TLS
    session-ticket lifetime is typically a few hours; 24h
    is the safe upper bound for "the server hasn't rotated
    keys this long ago."
  - `sandhi_session_cache_max_age_ms()` — query current.
  - `sandhi_session_cache_evict_count()` /
    `_age_evict_count()` — observability counters
    (eviction-on-insert and age-on-lookup respectively).
- **`sandhi_session_cache_clear()`** — drop every cached
  entry (releases SSL_SESSION* via `tls_session_free`, frees
  entry structs). Useful on logout / context-rotation /
  shutdown. Counters are NOT reset — call `_reset_stats()`
  for that.
- **Entry struct** — internal 16-byte struct
  `[session_ptr: i64, last_used_ms: i64]` allocated in
  `default_alloc()`. Same lifetime as the cached session
  (process-wide singleton); freed via `free_via` on eviction.
- **Eviction-on-insert** — when a NEW key arrives and
  `map_size() >= max_size`, `_sandhi_session_cache_evict_oldest()`
  walks all entries, finds the one with the smallest
  `last_used_ms`, and evicts it (releases the session,
  deletes the map key, frees the entry, bumps
  `evict_count`).
- **Age-check-on-lookup** — on a key-hit, if
  `now - last_used_ms > max_age_ms`, the entry is evicted
  (releases the session, deletes the key, frees the entry,
  bumps `age_evict_count` and `miss_count`) and lookup
  returns 0. Otherwise, `last_used_ms` is touched to `now`
  — which gives LRU semantics for the eviction walk.
- **Replace-in-place** when the key already exists — the
  prior entry struct is reused (just updates `session_ptr`
  + `last_used_ms`), so a re-store doesn't count against
  the eviction counter.

### Fixed — silent `hashmap_*` → `map_*` naming (1.3.1)

`src/tls_policy/session_cache.cyr` called `hashmap_new_a` /
`hashmap_get` / `hashmap_set_a` / `hashmap_len` — none of
which are stdlib symbols (stdlib exports `map_*` and
`map_u64_*`). cyrius warned `undefined function` and NOPed
the call sites, so every lookup returned 0 and every store
was silently a no-op. The cache was non-functional in
production since 1.3.1; the 1.3.1 / 1.3.3 round-trip tests
passed only because they skip-cleaned when
`sandhi_session_cache_enable(1) != 1` (which it always was,
since `map_new_a` NOPed → map=0 → enable refused). Fixed by
renaming every call site to `map_*` in this slot — same
patch that wires the eviction logic. Smoke build no longer
emits the `undefined function 'hashmap_*'` warnings.

### Fixed — `_sandhi_session_cache_key_a` strlen on 1-byte stack buffer (1.3.1)

The 1.3.1 key builder did `var ch[1]; store8(&ch, hex_char);
str_builder_add_cstr_a(..., &ch)`. The `_add_cstr_a` path
calls `strlen(cstr)` which reads until a null terminator —
past the 1-byte stack buffer, into whatever garbage the
stack happened to hold next. Same-content key builds could
yield different hashes depending on stack state. Surfaced
the moment the `map_*` rename above made map operations
real: the 1.4.0 replace-in-place test got 1 eviction
instead of 0 because the second store built a different
key from the first. Fixed by switching the per-hex-digit
append to `str_builder_add_byte(sb, hex_char)`.

### Changed — `enable()` contract relaxed

Pre-1.4.0: `sandhi_session_cache_enable(1)` returned 0 if
`tls_supports_session_resumption() == 0` (libssl didn't
have the four resumption symbols). Conflated two concerns
(sandhi-side flag vs. TLS-layer capability) and made every
gated test in alloc.tcyr skip-clean in CI environments
where libssl didn't fully resolve.

Post-1.4.0: `enable(on)` always succeeds (modulo init OOM)
— the cache initializes regardless of TLS capability, since
the cache itself is just a hashmap with no TLS dependency.
Production callers who want to short-circuit when the TLS
layer can't actually use cached sessions should call the
new **`sandhi_session_cache_supported()`** getter, which
returns `tls_supports_session_resumption()`.

The practical impact for production: in capability-missing
environments, `tls_get_session(ctx)` returns 0 and the
existing `if (sni_host == 0 || session == 0) { return 0; }`
guard on `store()` bails out — the cache stays empty in
production, same as before. The coverage win is that
tests (which use fake session pointers) now exercise the
cache logic for real instead of skip-cleaning.

Sandhi is the only consumer of these verbs (per the module
header), so the contract relax has no external migration
cost. The 1.3.1 / 1.3.3 round-trip tests' `if (rc != 1) {
skip; }` blocks are removed; they now `assert_eq(rc, 1)`.

### Tests

- **`tests/alloc.tcyr alloc/134/`** — 8 new test groups:
  - `defaults` — 256 / 86_400_000 / 0 / 0 unconditional.
  - `set_max_size_roundtrip` — set, get, clamp on `n<1`.
  - `set_max_age_ms_roundtrip` — set, get, clamp on `ms<1`.
  - `evict_counters_default_zero` — `_evict_count` /
    `_age_evict_count` start at 0; `_reset_stats()` clears.
  - `evict_oldest_at_max` — max=2, store 3 → oldest evicted,
    `evict_count == 1`.
  - `lookup_touch_promotes_lru` — max=2, store A, B, lookup A
    (touches), store C → B (now oldest) evicted, not A.
    Uses `while (clock_now_ms() <= t) { }` busy-waits to
    force monotonic clock progression between operations.
  - `replace_in_place_no_evict` — max=1, store A, store A
    again → size 1, `evict_count == 0` (no LRU charge for
    replace).
  - `age_evict_on_lookup` — `max_age = 1ms`, store, busy-wait
    5ms past, lookup → miss, `age_evict_count == 1`,
    `miss_count == 1`.
- **`tests/alloc.tcyr alloc/131/` + `alloc/133/`** — updated
  to remove the `if (rc != 1) { skip; }` blocks; the round-
  trip + cache-isolates tests now run unconditionally
  against the cache (was always skip-clean in CI before).
- Total: 938 → **979 assertions green** (+41: 8 new alloc/134
  groups carrying 22 asserts; +9 from gated tests now running
  for real; +10 from updated 131/133 tests asserting the new
  enable() contract; alloc total 289 → 330).
- All four suites unchanged structurally: 440 sandhi + 167
  h2 + 330 alloc + 42 rpc.
- `cyrius lint` 0 warnings on `src/tls_policy/session_cache.cyr`;
  `cyrfmt --check` clean. Smoke build no longer emits the
  long-standing `hashmap_*` undefined warnings.

### Why these three landed together

The three fixes are causally linked. The TTL + eviction
work needs a functioning hashmap underneath (fix 1). Once
the map works, key-build determinism matters (fix 2). And
once key builds are deterministic, tests can stop
skip-cleaning to actually exercise the logic (fix 3). Each
fix individually couldn't ship until all three landed —
each one's correctness depends on the others. Bundled per
the cyrius v5.10.0 "items sharing the same cascade" rule.

## [1.3.5] — 2026-05-22

**Cyrius pin 5.11.4 → 6.0.1 + binary-rename adaptation.**
Mechanical bump; no runtime / codegen change in sandhi sources.

Cyrius v6.0.0 (2026-05-19) renamed the two compiler binaries:
`cc5` → `cycc` (Cyrius Computer Compiler) and `cyrc` → `cybs`
(Cyrius Bootstrap). Back-compat symlinks `cc5 → cycc` and
`cc5_aarch64 → cycc_aarch64` ship in `~/.cyrius/versions/<v>/bin/`
through v6.0.x and drop at v6.1.0; `cbt/core.cyr`'s
compiler-lookup fallback handles the same direction for the
runtime. So sandhi's `cyrius build` / `cyrius test` / `cyrius
lint` / `cyrius distlib` invocations are unaffected — they go
through the `cyrius` CLI wrapper either way.

Cyrius v6.0.1 (same day) is a hotfix for two stdlib-resolution
path bugs surfaced by the v6.0.0 cycle-open (`_init_cyrius_lib`
+ `_check_cyml_pin_drift` skip-prefix off-by-one missing the
extra char in `"cycc "` vs `"cc5 "`, plus a `cmd_deps`
mkdir-before-find regression that broke `cyrius deps` for
downstream repos with both `src/main.cyr` and a non-empty
`stdlib = [...]` pin). Neither bug affected sandhi at the
intervening 5.11.4 → 6.0.0 hop, but pinning 6.0.1 is the
right floor going forward.

### Changed

- **`cyrius.cyml`** `[package].cyrius` pin: `5.11.4` → `6.0.1`.
- **`.github/workflows/ci.yml`** + **`release.yml`** —
  cross-arch aarch64 step prefers `$HOME/.cyrius/bin/cycc_aarch64`,
  falls back to `cc5_aarch64` during the v6.0.x back-compat
  window (so v5.x snapshot installs still on PATH keep
  working). Warning text updated to name `cycc_aarch64`.
- **`CLAUDE.md`** hard-constraints — "Do not bypass `cyrius
  build` with raw `cc5` invocations" → `cycc`. Same intent
  (don't reach past the build CLI); new binary name.

### Verified

- `cyrius build programs/smoke.cyr build/sandhi-smoke`: green.
- `dist/sandhi.cyr` regenerated via `cyrius distlib` at v1.3.5.
- Test counts unchanged (no source change): 938 assertions
  green (440 sandhi + 167 h2 + 289 alloc + 42 rpc).
- `cyrius lint` / `cyrfmt --check`: clean.

## [1.3.4] — 2026-05-11

**Stdlib annotation pass + cyrius pin 5.10.34 → 5.11.4.**

Every public fn across the 703-fn `src/` tree (http/, http/h2/,
tls_policy/, net/, obs/, etc.) carries a `: i64` return-type
annotation. Mechanical sed pass; 15 multi-line fn signatures
hand-fixed (`_sandhi_http_do_a` family + `_sandhi_conn_open_*`
family + `sandhi_h2_request_*` family). Parse-only, zero
runtime / codegen change.

`dist/sandhi.cyr` regenerated via `cyrius distlib` at v1.3.4
(11598 lines). Ready for next cyrius-side fold-in slot.

### Verified

- `cyrius build programs/smoke.cyr build/sandhi-smoke`: green.
- Dead-code report unchanged.

## [1.3.3] — 2026-05-10

**Cred-strip-aware session-cache keying.** The 1.3.1 session
cache was keyed on `(sni_host, hook_fp_hex)` — sufficient for
default-policy and policy-bound paths, but didn't distinguish
auth contexts. If a consumer rotated `Authorization` /
`Cookie` / `Proxy-Authorization` headers across requests to the
same authority + same hook, the cache reused the same TLS
session across both auth contexts. Not a security regression
at the TLS layer (the server still authenticates per-request
using the new HTTP-envelope headers), but a layering concern:
the 0.9.0 cred-strip rules deliberately invalidate cached state
on auth-context change at the redirect layer, and the session
cache should mirror that for symmetry.

### Added

- **`src/http/client.cyr`** — two new internal helpers:
  - `_sandhi_fnv1a_mix(h, s)` — running FNV-1a 64-bit byte-mixer.
    Same offset basis / prime as stdlib `hash_str` (see
    `lib/hashmap.cyr`). Lets the cred digest chain multiple
    header values into one accumulator without losing entropy
    across them.
  - `_sandhi_compute_cred_digest(headers)` — folds the values
    of `Authorization` / `Cookie` / `Proxy-Authorization`
    (case-insensitive lookup via `sandhi_headers_get`) into a
    64-bit digest. Per-header marker prefix (`A:` / `C:` /
    `P:`) before each value prevents same-value collisions
    across header names. Returns 0 when no cred-bearing
    headers are present — preserves the pre-1.3.3 cache-key
    shape for the common service-to-service path.
- **`src/http/conn.cyr`** — module-level `_sandhi_cred_digest`
  flag (mirrors the `_sandhi_alpn_advertise_h2` and
  `_sandhi_allow_0rtt` precedents). Set by dispatch entry-points
  for the duration of the request; read by the staged-connect
  finalize when computing the session-cache key.

### Changed

- **`src/tls_policy/session_cache.cyr`** — three signatures
  gained the `cred_digest` arg. Internal verb (sandhi is its
  own only consumer of these verbs; 1.3.1 added them, so
  signature evolution this soon stays inside sandhi):
  - `_sandhi_session_cache_key_a(a, sni_host, hook_fp, cred_digest)`
    renders the digest as a second 16-hex-digit suffix:
    `<sni>|<hook_fp_hex>|<cred_digest_hex>`.
  - `sandhi_session_cache_lookup(sni_host, hook_fp, cred_digest)`.
  - `sandhi_session_cache_store(sni_host, hook_fp, cred_digest, session)`.
- **`src/http/conn.cyr:_sandhi_conn_finalize_with_early_data_a`**
  — the lookup / store calls inside the staged-connect TLS
  branch now pass `_sandhi_cred_digest` as the third key
  component. When the dispatch hasn't set the flag (e.g.
  pool-take of an already-resumed h2 conn whose finalize ran
  earlier), the flag stays at 0 and key shape collapses to
  the 1.3.1 default-digest path.
- **`src/http/client.cyr:_sandhi_http_dispatch_a`** and
  **`src/http/h2/dispatch.cyr:sandhi_http_request_auto_a`** —
  both save+restore `_sandhi_cred_digest` around their
  internal dispatch (mirror of the 1.3.2 0-RTT-flag pattern).
  `_sandhi_compute_cred_digest(headers)` runs once at dispatch
  entry; the conn finalize reads the latched value.

### Notes

- **Default-zero-digest preserves the common path.** Sandhi
  consumers that don't rotate cred-bearing headers (the AGNOS
  service-to-service majority) see no behavior change. Cache
  hit-rate, key shape, and storage cost are identical to 1.3.2
  for that case.
- **Auth rotation now invalidates cache reuse.** When a
  consumer flips Authorization (e.g. token refresh), the
  digest changes → cache miss → fresh handshake. The old
  entry stays in cache until 1.3.4's TTL evicts it (still
  provisional).
- **Redirect-layer cred-strip integration is partial.** The
  0.9.0 cred-strip rules drop sensitive headers on
  cross-authority redirects (`_sandhi_strip_sensitive_headers_a`).
  The dispatch-level `_sandhi_compute_cred_digest` runs once
  per top-level dispatch, so a redirect from authority A to
  authority B uses the **original** digest for the B-authority
  handshake. Consumers don't typically combine cred-bearing
  headers with cross-authority redirects today (cross-origin
  cred handling is a request-level concern, not a TLS-layer
  one), so this is flagged in the dispatch comment but not
  remediated here. If a consumer ever needs per-hop digest
  rotation, the natural slot is to fold the recompute into
  `_sandhi_http_follow_a`'s hop loop alongside the existing
  cred-strip step.
- **Carry-over scope-out**: 1.3.4 (session-cache TTL +
  max-size eviction) stays provisional in the roadmap.

### Tests

- **`tests/alloc.tcyr alloc/133/`** — 7 new groups:
  - `cred_digest_empty` — null + empty headers → digest 0.
  - `cred_digest_non_cred_headers` — Accept / User-Agent /
    X-Custom don't perturb the digest.
  - `cred_digest_authorization` — different values → different
    digests; same value → same digest.
  - `cred_digest_cookie_and_proxy` — Cookie + Proxy-Authorization
    each yield non-zero digests; per-header marker prefix
    prevents same-value collisions across header names.
  - `cred_digest_case_insensitive_header_name` — lowercase /
    uppercase / mixed-case header names yield the same digest
    (mirrors `sandhi_headers_get` semantics).
  - `cache_isolates_by_cred_digest` — same `(host, hook_fp)`
    under different `cred_digest` → distinct cache slots;
    digest 0 → 3rd distinct slot. Skip-clean when libssl
    can't resume.
  - `cred_digest_flag_default` — module-level flag defaults to 0.
- **`tests/alloc.tcyr alloc/131/`** — pre-existing 4 groups
  updated to use the new 3/4-arg signatures (pass 0 for
  `cred_digest`). No assertions changed; coverage of the
  1.3.1 host/hook_fp dimensions stays identical.
- Total: 924 → 938 passing (+14 new assertions in 1.3.3
  groups; sandhi.tcyr / h2 / rpc unchanged).

## [1.3.2] — 2026-05-10

**TLS 1.3 0-RTT (early data), opt-in.** Composes the cyrius
v5.10.21 0-RTT primitives + v5.10.27 staged-connect + v5.10.34
status accessors into safe client-side 0-RTT with
rejection-detection retry. Default OFF — caller opts in per
request, and sandhi gates internally on replay-safe method +
libssl capability + session-cache hit + cached-session
`max_early_data` budget. Closes the 1.3.1 follow-up the
0-RTT-status filing was blocking on.

### Toolchain

- **cyrius pin** bumped 5.10.31 → 5.10.34. v5.10.34 closed
  the 0-RTT-status gap filed in
  `docs/issues/archive/2026-05-10-stdlib-tls-early-data-status.md`:
  added `tls_get_early_data_status(ctx)` and
  `tls_session_get_max_early_data(session)`, both with safe
  defaults (NOT_SENT / 0) when libssl lacks the underlying
  `SSL_get_early_data_status` / `SSL_SESSION_get_max_early_data`
  symbols. Without these accessors, sandhi can't tell whether
  the server processed early data — and silent failure to
  detect rejection would resend nothing on a stream where the
  request was discarded.

### Added

- **Public surface** — 2 verbs + 1 status accessor:
  - `sandhi_http_options_allow_0rtt(opts, on)` — per-request
    opt-in. Default 0 (off).
  - `sandhi_http_options_get_allow_0rtt(opts)` — query.
    Null-opts guard returns 0 (matches the rest of the
    getter family).
  - `sandhi_conn_0rtt_status(conn)` — exposes the
    `TLS_EARLY_DATA_*` value latched at handshake completion.
    `0` = NOT_SENT, `1` = REJECTED, `2` = ACCEPTED.
- **`src/http/client.cyr:_sandhi_method_is_replay_safe(method)`**
  — RFC-8446-§8 replay safety classifier. GET / HEAD /
  OPTIONS only; everything else silently refuses 0-RTT even
  when the caller opts in. Case-sensitive (per RFC 7230 §3.1.1).

### Changed

- **`src/http/conn.cyr`** — staged-connect finalize gained
  early-data parameters:
  - `_sandhi_conn_finalize_a` becomes a back-compat wrapper
    forwarding `early_data = 0, early_data_len = 0` to the
    new `_sandhi_conn_finalize_with_early_data_a`. Pre-1.3.2
    callers (h2 ALPN promotion, plain-TLS path without 0-RTT)
    see no behavior change.
  - After `tls_set_session(ctx, cached)`, the new finalize
    checks `tls_session_get_max_early_data(cached) >= early_data_len`
    and calls `tls_write_early_data(ctx, ed, ed_len)` when
    the cached session advertises the budget. Otherwise
    early-data is silently dropped and the request goes
    through the normal stream — same shape as a NOT_SENT
    outcome.
  - After `tls_connect_complete`, the finalize captures
    `tls_get_early_data_status(ctx)` into the new conn-struct
    slot `SANDHI_CONN_OFF_0RTT_STATUS`. Conn struct grew
    from 32 to 40 bytes (one extra `i64` slot).
- **`src/http/client.cyr:_sandhi_http_do_impl_a`** — request
  bytes now built BEFORE conn-open so the request can be
  passed in as `early_data`. The request build only depends
  on URL / headers / body / keep-alive, none of which change
  across conn-open paths, so this is a pure refactor for
  every non-0-RTT exchange.
- **`src/http/client.cyr:_sandhi_http_exchange_a`** and
  **`_sandhi_http_exchange_keepalive_a`** — both gained a
  status check at entry:
  - ACCEPTED (2): skip the request send (already sent as
    early data; server processed it), go straight to recv.
  - REJECTED (1): send the request normally via `tls_write`
    — handshake is complete, the early data the server
    discarded never reached the request handler, so this is
    a clean retry on the established stream.
  - NOT_SENT (0): existing path (covers all plaintext, all
    non-resumed TLS, and the disabled-0-RTT majority).
- **`src/http/client.cyr:_sandhi_http_dispatch_a`** and
  **`src/http/h2/dispatch.cyr:sandhi_http_request_auto_a`** —
  read `sandhi_http_options_get_allow_0rtt(opts)` and set
  the module-level `_sandhi_allow_0rtt` flag for the
  duration of the dispatch. Mirrors the existing
  `_sandhi_alpn_advertise_h2` pattern (set transiently,
  restored after) — keeps the per-call state out of every
  fn signature in the call tree. h2 auto-path doesn't
  enable 0-RTT for h2 today; the CONNECTION preface vs.
  early-data ordering still needs a milestone of its own.
- **cyrius.cyml** — pin bumped 5.10.31 → 5.10.34.

### Notes

- **Default-off is load-bearing.** Replay attacks on 0-RTT
  are real (RFC 8446 §8 spells out the threat model). Even
  with the method-safety filter, idempotent-on-the-wire ≠
  idempotent-in-effect (a GET that increments a counter is
  GET-shaped but not safe to replay). Default-off + per-request
  opt-in keeps the choice with the caller.
- **Three filters must all pass.** Caller opts in (`allow_0rtt = 1`)
  AND method is replay-safe (GET/HEAD/OPTIONS) AND
  `tls_supports_early_data()` returns 1 AND the session cache
  is enabled AND there's a cached session for this route AND
  the cached session's `max_early_data >= req_len`. Any
  failure silently falls back to the normal stream — no
  surprises, no error surfacing for a perf feature.
- **Carry-over scope-outs** still tracked for 1.3.3 / 1.3.4
  (cred-strip-aware cache keying / TTL + max-size eviction)
  per the roadmap.

### Tests

- **`tests/alloc.tcyr alloc/132/`** — 4 new groups:
  - `options_allow_0rtt_roundtrip` — setter/getter, default,
    null-opts guard.
  - `method_is_replay_safe` — full GET/HEAD/OPTIONS/POST/PUT/
    PATCH/DELETE coverage + case-sensitivity check.
  - `allow_0rtt_flag_default` — module-level flag defaults
    to 0.
  - `conn_0rtt_status_accessor` — accessor reads the
    correct offset for all three status values.
  - Total: 257 → 275 passing (18 new assertions).
- **`tests/sandhi.tcyr`** — 440 passing, unchanged (the
  0-RTT path adds no new public verbs to the main surface
  beyond the opts setter/getter exercised in alloc.tcyr).

## [1.3.1] — 2026-05-10

**TLS 1.3 / 1.2 client-side session-resumption cache.** First
release where sandhi composes the cyrius v5.10.21 session
primitives + v5.10.27 staged-connect API into actual
session reuse. Closes the 1.3.0 follow-up the staged-connect
filing was blocking on.

### Toolchain

- **cyrius pin** bumped 5.10.21 → 5.10.31. v5.10.27 (2026-05-09)
  shipped the staged-connect API (Option A from
  `docs/issues/archive/2026-05-09-stdlib-tls-staged-connect.md`):
  `tls_connect_alloc(sock, host, hook_fp, hook_ctx)` +
  `tls_connect_complete(ctx)`. v5.10.31 is current cyrius head;
  the typed-simd ABI work in v5.10.28–.31 is unrelated to
  sandhi but ships in the resync.
- The 5.10.27 → 5.10.31 stdlib resync brings typed return-type
  annotations across `lib/*` (no semantic change for sandhi —
  bare versions still work; typed annotations are forward-
  facing).

### Added

- **`src/tls_policy/session_cache.cyr`** (~190 lines) — process-
  wide singleton cache for `SSL_SESSION*` keyed by
  `(sni_host, hook_fp_hex)`. The hook pointer in the key
  prevents cross-policy contamination (default-ALPN hook
  vs. policy hook = different SSL_CTX config = incompatible
  session). Cache uses `default_alloc()` (sessions outlive
  any per-request arena, same shape as pool's `_hsv_req_buf`
  / HPACK static).
- **Public surface** — 7 verbs:
  - `sandhi_session_cache_enable(on)` — opt-in toggle.
    Returns 1 when libssl supports session resumption,
    0 otherwise (capability-gated; bails on first call
    if `tls_supports_session_resumption()` is 0).
  - `sandhi_session_cache_enabled()` — query current state.
  - `sandhi_session_cache_lookup(sni_host, hook_fp)` —
    returns cached session or 0; bumps hit/miss stats.
  - `sandhi_session_cache_store(sni_host, hook_fp, session)`
    — store; replaces prior entry (frees via
    `tls_session_free` if any).
  - `sandhi_session_cache_size()` — entry count.
  - `sandhi_session_cache_hit_count()` /
    `sandhi_session_cache_miss_count()` — observability.
  - `sandhi_session_cache_reset_stats()` — counter reset.

### Changed

- **`src/http/conn.cyr:_sandhi_conn_finalize_a`** — TLS path
  switched from one-shot `tls_connect_with_ctx_hook` to
  staged-connect:
  ```
  ctx = tls_connect_alloc(fd, sni, hook_fp, hook_ctx);
  cached = sandhi_session_cache_lookup(sni, hook_fp);
  if (cached != 0) { tls_set_session(ctx, cached); }
  if (tls_connect_complete(ctx) != 1) { close + return 0; }
  fresh = tls_get_session(ctx);  # refcount-bumped
  if (fresh != 0) { sandhi_session_cache_store(sni, hook_fp, fresh); }
  ```
  When the cache is disabled (default), lookup returns 0
  and store is a no-op — adds one global-load + early-
  return per call. **Zero overhead for callers who don't
  opt in.**
- **`cyrius.cyml [lib].modules`** — `src/tls_policy/session_cache.cyr`
  inserted between `src/http/url.cyr` and `src/http/conn.cyr`
  so single-pass compilation sees the cache fns at conn.cyr
  parse time.
- **25 program/test files** updated to add
  `include "src/tls_policy/session_cache.cyr"` before
  `include "src/http/conn.cyr"` (forward-ref under
  single-pass compilation).

### Tracked for follow-up slots

The cache lands functional but with two known limitations
that ride into pinned 1.3.x slots — see `roadmap.md` for
detail. Both are provisional and may shift order based on
consumer asks:

- **1.3.3 — cred-strip-aware session-cache keying** —
  cache key currently uses `(sni_host, hook_fp_hex)` only.
  Auth-bearing-header digest extension lands here.
- **1.3.4 — session-cache TTL + max-size eviction** —
  cache grows unbounded today; `last_used_ms` slot is
  reserved on the entry struct for the eviction logic.
- **1.3.2 — TLS 1.3 0-RTT** — composes the same
  primitives on top of an installed session. Stays the
  next-up TLS-arc slot since 0-RTT is the obvious value
  pair to session resumption.

### Verified

- 4 new test groups (7 assertions) under `alloc/131/`:
  `session_cache_default_off`,
  `session_cache_enable_capability_gated`,
  `session_cache_store_lookup_roundtrip`,
  `session_cache_disabled_noops`.
- 257/257 `tests/alloc.tcyr` (250 pre-existing + 7 new).
- 440/440 sandhi, 167/167 h2, 42/42 rpc — no regression.
- **Live-network gate**: `programs/_policy_runtime_probe.cyr`
  ALL GATES PASS against 1.1.1.1:443 (default policy
  round-trip / wrong-pin fail-closed / non-existent
  trust-store) — confirms the staged-connect rewrite
  preserves existing behavior.
- **906 assertions green** total (+7 over 1.3.0's 899).
- `cyrius lint` 0 warnings on `src/tls_policy/session_cache.cyr`,
  `src/http/conn.cyr`. `cyrfmt --check` clean.

### Pinned next

- **1.3.2** — TLS 1.3 0-RTT (opt-in via
  `sandhi_http_options_allow_0rtt`). Composes
  `tls_ctx_set_max_early_data` / `tls_write_early_data`
  / `tls_read_early_data` on top of an installed
  session. Replay-safe methods only per RFC 8446 §8.
- **1.3.3** — cred-strip-aware session-cache keying
  (provisional, may slip). Adds an auth-bearing-header
  digest to the cache key so requests with different
  auth contexts don't share a session.
- **1.3.4** — session-cache TTL + max-size eviction
  (provisional, may slip). Bounded cache size +
  age-based eviction; uses the `last_used_ms` slot
  reserved on the entry at 1.3.1.

## [1.3.0] — 2026-05-09

**Opens the 1.3.x TLS arc** — live-network TLS-policy gate
+ typed-wrapper migration onto cyrius v5.10.13's
`tls_set_alpn`. Pairs the two: both are sandhi-side
responses to the same `lib/tls.cyr` cascade.

### Toolchain

- **cyrius pin** bumped 5.10.0 → 5.10.21. Picks up
  v5.10.13 typed wrappers (`tls_set_alpn` /
  `tls_set_verify`) + v5.10.20 P(-1) hardening sweep +
  **v5.10.21 TLS surface completion** (full session-
  resumption + 0-RTT primitive set; the unblockers for
  1.3.1 / 1.3.2 — see "what 1.3.0 doesn't use yet"
  below). Plus cyrius v5.9.42 testing-stdlib carve-out
  (`regression_network_probe`).
- **`regression`** added to `[deps] stdlib`. Powers
  the live-gate skip-cleanly cascade.

### Typed-wrapper migration

Sandhi previously called `tls_dlsym("SSL_CTX_set_alpn_protos")
+ fncall3` directly, binding to the libssl symbol name +
ABI. Cyrius v5.10.13 added `tls_set_alpn(handle, protos,
len)` typed wrapper; v1.3.0 swaps two sites:

- **`src/http/conn.cyr`** `_sandhi_alpn_hook` →
  `tls_set_alpn` direct. Retired
  `_sandhi_alpn_set_fp` cache.
- **`src/tls_policy/apply.cyr`** `_sandhi_apply_hook`
  → same swap. Retired `_sandhi_apply_set_alpn_fp`.
  `sandhi_tls_policy_enforcement_available()` gate
  now uses `tls_available()` for the ALPN bit
  instead of the retired fp cache.

`SSL_get0_alpn_selected` and the 7 other libssl
symbols sandhi reaches stay on `tls_dlsym` — no typed
wrappers exist for them yet (per `lib/tls.cyr`'s
soft-deprecation note: typed wrappers are the
preferred surface, dlsym is escape-hatch). The
`lib/tls.cyr` hook-surface contract audit on cyrius's
v5.10.31 slot will likely surface more typed-wrapper
candidates.

### Live-network TLS-policy gate

Upgraded `programs/_policy_runtime_probe.cyr` into a
CI-grade gate. Mirrors cyrius `_tls_live_gate`
skip-cleanly cascade:

1. `tls_available()` — skip cleanly if missing.
2. `regression_network_probe(1.1.1.1, 443, 3000)` —
   skip cleanly if unreachable in 3s.
3. `sandhi_tls_policy_enforcement_available()` —
   FAIL exit 1 if libssl present but sandhi-side
   resolve gap.

Live gates against 1.1.1.1:443 / one.one.one.one SNI:

- `[2]` **default policy** must succeed end-to-end
  (exit 2 on regression).
- `[3]` **wrong SPKI pin** must fail-closed with
  `err_kind == SANDHI_CONN_OPEN_TLS` (exit 3 on
  fail-open / security regression; exit 4 on wrong
  err classification).
- `[4]` **non-existent trust_store path** — soft
  warning (some libssl builds keep system-CA
  defaults loaded; documented as environment quirk).

**mTLS intentionally NOT exercised** — needs a
self-signed-server fixture; pinned for a future slot.

Locally: ALL GATES PASS against 1.1.1.1:443.

### CI integration

`.github/workflows/ci.yml` gains a "Live-network
TLS-policy gate" step. Builds + runs the probe;
exits 0 on PASS or clean SKIP, non-zero on real
regression. CI runners with no network skip-cleanly.

### Verified

- Live gate exits 0 with ALL GATES PASS locally.
- 440/440 `tests/sandhi.tcyr`, 167/167 `tests/h2.tcyr`,
  250/250 `tests/alloc.tcyr`, 42/42 `tests/rpc.tcyr` —
  no regression. **Total: 899 assertions green** (no
  delta from 1.2.8 — 1.3.0's deliverable is the live
  gate, not unit tests).
- `cyrius lint` 0 warnings on touched files;
  `cyrfmt --check` clean.

### What 1.3.0 doesn't use yet (and why 1.3.1 / 1.3.2 are still blocked)

The 5.10.21 pin pulls in cyrius's full TLS surface-completion
landing — **12 new typed wrappers / capability probes** that
1.3.1 (session resumption) and 1.3.2 (TLS 1.3 0-RTT) compose:

- Session resumption: `tls_get_session(ctx)`,
  `tls_set_session(ctx, session)`, `tls_session_free(session)`.
- Session-cache callbacks: `tls_ctx_set_session_new_cb` /
  `_remove_cb` / `_get_cb` / `_cache_mode`.
- Early data: `tls_ctx_set_max_early_data` / `tls_write_early_data`
  / `tls_read_early_data`.
- Capability probes: `tls_supports_early_data()` /
  `tls_supports_session_resumption()`.

1.3.0 itself doesn't compose any of these — its deliverable is
the live-network gate over the existing surface.

**1.3.1 / 1.3.2 surfaced an additional cyrius-side gap during
slot scoping**: `tls_set_session(ctx, session)` is documented
as "install a previously-cached session before tls_connect to
attempt resumption", but cyrius's `tls_connect_with_ctx_hook`
runs `SSL_CTX_new → hook → SSL_new → SSL_set_fd → SSL_ctrl(SNI)
→ SSL_connect` in one shot. The hook fires on `SSL_CTX*`
(pre-`SSL_new`); `tls_set_session` accesses the SSL handle from
`ctx+8`, which only exists post-handshake. **There's no timing
window between `SSL_new` and `SSL_connect`** for sandhi to
inject the cached session for client-side resumption.

The cyrius-side fix is either a staged-connect API
(`tls_connect_alloc` + `tls_connect_complete`) or a post-`SSL_new`
hook variant. Filed as
[`docs/issues/archive/2026-05-09-stdlib-tls-staged-connect.md`](docs/development/issues/archive/2026-05-09-stdlib-tls-staged-connect.md).
Sandhi 1.3.1 / 1.3.2 wait on cyrius landing it.

### Pinned next

- **WAIT** for cyrius staged-connect API
  (`docs/issues/archive/2026-05-09-stdlib-tls-staged-connect.md`).
  Sandhi 1.3.1 / 1.3.2 are blocked at the call-sequence layer
  even though all primitive fns exist.
- **1.3.1** when unblocked — compose `tls_get_session` /
  `tls_set_session` + the cache-callback set into a
  sandhi-side cache keyed by `(host, port, alpn)`. Respect
  0.9.0 cred-strip rules.
- **1.3.2** when 1.3.1 lands — TLS 1.3 0-RTT (opt-in via
  `sandhi_http_options_allow_0rtt`). Replay-safe methods only
  per RFC 8446 §8.

The `lib/tls.cyr` hook-surface contract audit (cyrius v5.10.31)
is independent of these and rides separately.

## [1.2.8] — 2026-05-08

**1.1.0-era OOM-guard audit + tests/sandhi.tcyr cap relief.**
Bundled slot per cyrius v5.10.0's "items sharing the same
cascade" rule — both are test-infrastructure / hardening
work. Final sandhi-side release before holding for cyrius-
side TLS hooks (1.3.1 / 1.3.2 unblockers).

### 1.1.0-era OOM-guard audit (extending 1.2.6 / 1.2.7)

1.2.6 closed OOM-SIGSEGV gaps in 1.2.0–1.2.4 additions;
1.2.7 closed the same shape on the server send path. This
slot extends the audit to the ~150 `_a` variants added at
1.1.0. Most leaf-level `_a`s already null-check (their
`alloc/batch1/`–`batch6/` tests cover the OOM contract).
**Three real findings**:

1. **`src/http/h2/response.cyr:239`** — SIGSEGV-on-OOM.
   `var headers = sandhi_headers_new_a(a)` returned 0,
   passed unguarded to `_h2_decode_response_headers_a`,
   which calls `sandhi_headers_add_a(a, h=null, ...)` →
   `vec_push_a(a, h=null, ...)` → SIGSEGV. **Fixed**:
   null-check, return `_sandhi_resp_err_a(a, SANDHI_ERR_INTERNAL)`.

2. **`src/http/sse.cyr:300`** — SIGSEGV-on-OOM.
   `var events = vec_new_a(a)` not guarded; subsequent
   `vec_push_a(a, events=null, ev)` at line 320 →
   SIGSEGV. **Fixed**: null-check, return 0.

3. **`src/http/client.cyr:689`** (`_sandhi_resolve_location_a`)
   — partial-arena leak. Used `str_builder_new()` (default
   alloc) for intermediate URL scratch; the final cstr
   was dup'd into `a` correctly, but the scratch builder
   leaked into the global allocator. Not a SIGSEGV, but
   a 1.1.0 arena-correctness violation. **Fixed**:
   threaded `str_builder_new_a` + `_a` variants; OOM
   null-guard added.

Other 1.1.0 paths surveyed and confirmed safe: 5
`sandhi_url_parse_a` callsites all null-check; 2
`vec_new_a` callsites in `src/http/h2/hpack.cyr` guard
at `+2`; `sandhi_headers_parse_a` guards at `+1`. **The
audit is now complete across every `_a` verb in the
codebase** — 1.1.0, 1.2.0–1.2.4, 1.2.7 server.

### tests/sandhi.tcyr cap relief

`tests/sandhi.tcyr` was at the per-program-fixup-table
cap (architecture/001). Carved the RPC test cluster out
into new `tests/rpc.tcyr`:

- 17 fns moved verbatim: 10 `test_json_*`, 3
  `test_dispatch_err_*`, 4 `test_webdriver_*`, 3
  `test_mcp_*`. Plus 20 corresponding `test_group(...)`
  calls.
- New `tests/rpc.tcyr` mirrors `tests/sandhi.tcyr`'s
  include block.
- Total assertions unchanged: 482 sandhi.tcyr split
  into 440 sandhi + 42 rpc.

### CI plumbing rides along

`.github/workflows/ci.yml` now runs `tests/alloc.tcyr`
(added at 1.1.0, never wired into CI) AND the new
`tests/rpc.tcyr`. Pre-1.2.8 CI only ran `sandhi.tcyr` +
`h2.tcyr`; the alloc suite (143 → 250 assertions across
1.1.0–1.2.8) was never CI-verified. Pre-existing gap
closed.

### Verified

- `tests/alloc.tcyr` gains 4 new test groups (7
  assertions) under `alloc/128/`:
  `h2_response_headers_alloc_oom`, `sse_parse_oom`,
  `resolve_location_arena`, `resolve_location_oom`.
- 250/250 alloc, 440/440 sandhi (post-split), 42/42 rpc
  (new), 167/167 h2 — no regression.
- **Total: 899 assertions green** (+7 over 1.2.7's 892).
- `cyrius lint` 0 warnings; `cyrfmt --check` clean.

### Pinned next

The OOM-guard audit story is now complete across the
entire codebase. The 1.2.x optimization arc that opened
at 1.2.0 closes here. **Holding for cyrius-side TLS
hooks** (1.3.1 session resumption, 1.3.2 0-RTT) before
the next sandhi-side slot. 1.3.0 (live-network TLS-
policy gate) is unblocked but pinned by user direction.

## [1.2.7] — 2026-05-08

**Batch G — server `_a` paint + OOM guards.** Closes the same
SIGSEGV-on-OOM gap that 1.2.6 found in the RPC dialect verbs,
this time on the server send-path. Four `_send_*` verbs in
`src/server/mod.cyr` were using `str_builder_new()`
(default_alloc) without null-check before the next
`str_builder_add_cstr_a` — same exact pattern as the dialect
verbs from 1.2.6. Painted `_a` variants on top + landed the
guards in the same patch, per the 1.2.6 process note ("future
`_a` verb additions should land with their OOM regression
test").

### Added (4 new public `_a` verbs)

- `sandhi_server_send_status_a(a, cfd, code, msg)`
- `sandhi_server_send_response_a(a, cfd, code, msg, content_type, body, body_len, extra_headers)`
- `sandhi_server_send_204_a(a, cfd, extra_headers)`
- `sandhi_server_send_chunked_start_a(a, cfd, code, content_type, extra_headers)`

All four thread `a` through `str_builder_new_a` /
`_add_cstr_a` / `_add_int_a` / `_build_a`. Bare versions
become back-compat wrappers passing `default_alloc()`.

### Return shape

The bare versions historically returned 0 (success only —
sock_send errors silently dropped, separate quality issue not
in scope). The `_a` variants return:
- **0** on success (str_builder built + sock_send invoked).
- **-1** on OOM (str_builder_new_a returned 0; sock_send not
  called). Matches the lib/str.cyr `_sb_grow_a` `0 - 1`
  convention.

Bare versions return whatever the `_a` returns — under
`default_alloc()` that's always 0 in practice. Arena callers
get the OOM signal.

### NOT paired (intentionally)

- **`sandhi_server_send_chunk`** / **`_send_chunked_end`**:
  use stack-local `var hexbuf[32]` for the chunk-length
  encoding; no allocation. No `_a` needed.
- **`sandhi_server_recv_request`**: reads into a caller-
  supplied buffer; no allocation. No `_a` needed.
- **`sandhi_server_run`** / **`_run_opts`**: server lifecycle,
  not per-request. The one alloc (`_hsv_req_buf` lazy
  singleton) is intentionally pinned to `default_alloc()`
  (process-wide singleton, outlives any per-request arena).
- **`sandhi_server_options_*`** getters / setters: pure
  load64/store64. No allocation.
- **Status accessors** (`sandhi_server_body_offset`,
  `_content_length`, `_request_has_dup_smuggling_header`,
  `_request_has_cl_te_conflict`): pure search/parse, return
  int. No allocation.

### Verified

- `tests/alloc.tcyr` gains 5 new test groups (7 assertions)
  under `alloc/127g/`: `send_status_oom`,
  `send_response_oom`, `send_204_oom`,
  `send_chunked_start_oom`, `send_status_arena_roundtrip`.
- Each OOM test drives `fail_after_n_allocs(0)` through
  the `_a` and asserts -1 return. Without the guards,
  these would have SIGSEGV'd identical to the rpc dialect
  cases 1.2.6 fixed.
- 243/243 alloc tests pass (236 pre-existing + 7 new).
- 482/482 `tests/sandhi.tcyr`, 167/167 `tests/h2.tcyr` —
  no regression. **Total: 892 assertions green** (+7 over
  1.2.6's 885).
- `cyrius lint` 0 warnings on `src/server/mod.cyr`.
  `cyrfmt --check` clean.

### Pinned next

The OOM-guard audit story is now complete for every `_a`
verb shipped post-1.1.0 (1.2.0–1.2.7). The 1.1.0 era
additions remain unaudited; could open as a future slot
if a leaf-level gap surfaces.

- **1.2.8+** — open. Wait for cyrius-side TLS hooks
  (1.3.1/1.3.2 unblockers), or pick another sandhi-side
  item if one surfaces.
- **1.3.0** — live-network TLS-policy gate. **Awaiting**
  cyrius-side hook extensions.

## [1.2.6] — 2026-05-08

**OOM-guard audit on 1.2.0–1.2.4 `_a` additions.** Bug-class
fix slot. During 1.2.0 dev the OOM regression test for
`_sandhi_client_build_request_va` caught a SIGSEGV: when
`str_builder_new_a` returned 0, the next `str_builder_add_cstr_a`
dereferenced null. The fix at the time was a single guard. This
slot walks every `_a` variant added across 1.2.0–1.2.4 looking
for the same pattern and closes the systemic gaps.

### Findings — two patterns, ~14 sites

**Pattern A — recv-buffer alloc in HTTP exchange** (2 sites
in `src/http/client.cyr`):
- `_sandhi_http_exchange_a`: `var rbuf = alloc_via(a, cap+1)`
  followed by `sandhi_conn_recv_all_deadline(conn, rbuf=0, ...)`
  → SIGSEGV on rbuf dereference inside the recv loop.
- `_sandhi_http_exchange_keepalive_a`: same shape, with the
  added quirk that the request + body have already been sent
  by the time we OOM, so the conn must be closed (don't pool-
  put a mid-response conn).

Fix: null-check after `alloc_via`, close the conn, return
`_sandhi_resp_err_a(a, SANDHI_ERR_INTERNAL)`.

**Pattern B — `sandhi_json_obj_new_a` + `_add_*_a` chain in
RPC dialect verbs** (~12 sites across `src/rpc/{webdriver,
appium,mcp}.cyr`):
- `var body_obj = sandhi_json_obj_new_a(a)` returns 0 on OOM.
- Subsequent `sandhi_json_add_string_a(a, body_obj=0, ...)`
  calls `vec_push_a(a, v=0, ...)` which does `load64(v + 8)`
  unguarded → SIGSEGV.
- Stdlib `vec_push_a` doesn't null-check `v` (matches its
  contract: caller's responsibility).

Fix at every call site: null-check after `sandhi_json_obj_new_a`,
return `_sandhi_rpc_resp_new_a(a, 0, 0, 0, SANDHI_ERR_INTERNAL, 0)`.

Same shape applied to:
- `_sandhi_wd_build_path_a` and `_sandhi_wd_build_element_suffix_a`
  helpers — null-check after `str_builder_new_a`, return 0.
- `sandhi_wd_navigate_to_a`, `_find_element_a`,
  `_element_attribute_a`, `_element_send_keys_a`,
  `_execute_script_a`.
- `sandhi_ap_new_session_a` (3 nested obj_new_a — 3 guards),
  `_set_context_a`, `_install_app_a`, `_remove_app_a`,
  `_activate_app_a`, `_terminate_app_a`, `_mobile_exec_a`
  (which has both an obj_new_a and a str_builder_new_a path).
- `_sandhi_mcp_build_request_a` (returns 0 cleanly, propagated
  through callers via `sandhi_rpc_call_a`'s existing null-body
  handling).
- `sandhi_rpc_mcp_stream_a` (guards both build_request and
  headers_new; returns `_sandhi_stream_result_a(a, 0, 0,
  SANDHI_ERR_INTERNAL, 0)`).

### Verified

- `tests/alloc.tcyr` gains 9 new test groups (10 assertions)
  under `alloc/126/`: `exchange_path_arena`,
  `wd_navigate_to_oom`, `wd_find_element_oom`,
  `wd_element_attribute_oom`, `wd_build_helper_oom`,
  `ap_set_context_oom`, `ap_new_session_oom`,
  `mcp_build_request_oom`, `mcp_stream_oom`.
- Each OOM test drives a `fail_after_n_allocs(0)` allocator
  through the public verb. Without the guards, at least 7
  of these would have SIGSEGV'd (Pattern B sites). With the
  guards, every path returns gracefully — either an
  err-resp with `SANDHI_ERR_INTERNAL` or 0 if the err-resp
  alloc itself OOMs (double-OOM).
- 236/236 alloc tests pass (226 pre-existing + 10 new).
- 482/482 `tests/sandhi.tcyr`, 167/167 `tests/h2.tcyr` —
  no regression. **Total: 885 assertions green** (+10 over
  1.2.5's 875).
- `cyrius lint` 0 warnings on touched files. `cyrfmt --check`
  clean.

### Pinned next

The OOM-class audit is closed for 1.2.0–1.2.4. Future `_a`
verb additions should land with their OOM regression test
in the same patch.

- **1.2.7+** — profile-justified optimizations once
  real-workload prof data lands (1.2.5 captures available).
- **1.3.0** — live-network TLS-policy gate. **Awaiting**
  cyrius-side hook extensions for 1.3.1 / 1.3.2.

## [1.2.5] — 2026-05-08

**Profile instrumentation — opens the next optimization arc.**
1.2.0–1.2.4 closed the hot-path allocator review with
speculation-driven candidates that mostly didn't pan out
on close inspection (HPACK Huffman tie-break is a no-op
when huff_len == raw_len; `_sandhi_resp_new` is already a
single 48-byte alloc; pool LRU waits for second consumer).
This slot adds the measurement tooling so future
optimization picks land with profile data, not guesses.
Mirrors cyrius v5.10.0's `_prof_*_end` capture pattern,
adapted for runtime (sandhi is called many times per
process; captures reset per request).

### Added

- **obs/prof** — new module `src/obs/prof.cyr` (~140
  lines). Default-off; enable via `sandhi_prof_enable(1)`.
- **Phase enum** (5 captured boundaries):
  `SANDHI_PROF_PHASE_REQUEST_START` (0),
  `_URL_PARSE_END` (1), `_DNS_END` (2),
  `_CONN_OPEN_END` (3), `_REQ_BUILD_END` (4),
  `_EXCHANGE_END` (5).
- **Public surface** (8 verbs): `sandhi_prof_enable`,
  `sandhi_prof_enabled`, `sandhi_prof_reset`,
  `sandhi_prof_capture`, `sandhi_prof_record_recv`,
  `sandhi_prof_get`, `sandhi_prof_recv_cap`,
  `sandhi_prof_recv_used`. Plus the
  `SANDHI_PROF_PHASE_*` enum constants.

### Wired into

- `_sandhi_http_do_impl_a` (`src/http/client.cyr`) —
  reset at entry; capture at each phase boundary.
  Captures fire on both success and error-path early
  returns where the exit point is informative.
- `_sandhi_http_exchange_a` and
  `_sandhi_http_exchange_keepalive_a` —
  `sandhi_prof_record_recv(cap, nread)` after the recv
  loop closes.

### Cost

- Disabled (default): one global-load + early-return per
  capture point; one branch per phase boundary. Zero
  allocations, zero syscalls.
- Enabled: one `clock_now_ns()` per capture (single
  `syscall(228, 4, &ts)` ≈ 100 ns on x86_64); five
  captures per request = ~500 ns/request overhead.
  Negligible against any real network round-trip.

### Verified

- `tests/alloc.tcyr` gains 5 new test groups (14
  assertions) under `alloc/125/`:
  `prof_disabled_default`, `prof_capture_monotonic`,
  `prof_reset_clears`, `prof_recv_buf`,
  `prof_real_request_arena`.
- 226/226 alloc tests pass (212 pre-existing + 14 new).
- 482/482 `tests/sandhi.tcyr`, 167/167 `tests/h2.tcyr` —
  no regression. **Total: 875 assertions green** (+14
  over 1.2.4's 861).
- `cyrius lint` 0 warnings; `cyrfmt --check` clean.
- 14 program/test files updated to include
  `src/obs/prof.cyr` after `src/obs/trace.cyr`.
- `cyrius.cyml` `[lib].modules` registers
  `src/obs/prof.cyr` immediately after
  `src/obs/trace.cyr` so consumers including
  `lib/sandhi.cyr` post-fold get the prof surface
  for free.

### Why now

After 1.2.0–1.2.4 realized the 1.1.0 migration intent,
the natural next move was profile-driven optimization.
But every profile-justified candidate I'd seeded into
the roadmap turned out to be either a no-op or a
wait-for-consumer-ask. Rather than ship more speculation,
this slot installs the measurement so the next
optimization picks are concrete: when 1.2.6+ proposes a
hot-path change, the CHANGELOG will show before/after
numbers from these captures, not "profile-grade"
hand-waving.

### Pinned next

- **1.2.6+** — profile-justified optimizations once
  real-workload data lands (consumer code enables prof
  captures and reports). No pre-committed picks.
- **1.3.0** — live-network TLS-policy gate. Pure CI
  infra; no cyrius dep. **Awaiting** cyrius-side hook
  extensions for 1.3.1 (session resumption) and 1.3.2
  (TLS 1.3 0-RTT) — to be filed against `lib/tls.cyr`.

## [1.2.4] — 2026-05-08

**Batch F — RPC dialect `_a` (closes the optimization arc).**
Final batch of the hot-path allocator review opened at 1.2.0.
Paint-on-top wrappers atop `sandhi_rpc_call_a` (paired since
1.1.0). The MCP / WebDriver / Appium dialects now thread the
allocator end-to-end through URL construction, JSON envelope
build, and the RPC dispatch.

### Added (30 new public `_a` verbs)

- **rpc/mcp** (5): `sandhi_rpc_mcp_call_a`,
  `sandhi_rpc_mcp_call_with_headers_a`,
  `sandhi_rpc_mcp_result_raw_a`,
  `sandhi_rpc_mcp_error_message_a`,
  `sandhi_rpc_mcp_stream_a`. Plus internal helper
  `_sandhi_mcp_build_request_a` threading every
  `sandhi_json_*_a` call. Note: `sandhi_rpc_mcp_error_code`
  is intentionally not paired — it returns an int via
  `sandhi_json_get_int` (no allocation).
- **rpc/webdriver** (14): `sandhi_wd_new_session_a`,
  `sandhi_wd_extract_session_id_a`,
  `sandhi_wd_delete_session_a`, `sandhi_wd_navigate_to_a`,
  `sandhi_wd_get_url_a`, `sandhi_wd_get_title_a`,
  `sandhi_wd_find_element_a`,
  `sandhi_wd_extract_element_id_a`,
  `sandhi_wd_element_click_a`, `sandhi_wd_element_text_a`,
  `sandhi_wd_element_attribute_a`,
  `sandhi_wd_element_send_keys_a`, `sandhi_wd_status_a`,
  `sandhi_wd_execute_script_a`. Plus internal helpers
  `_sandhi_wd_build_path_a` and
  `_sandhi_wd_build_element_suffix_a`.
- **rpc/appium** (11): `sandhi_ap_new_session_a`,
  `sandhi_ap_get_contexts_a`, `sandhi_ap_set_context_a`,
  `sandhi_ap_current_context_a`, `sandhi_ap_install_app_a`,
  `sandhi_ap_remove_app_a`, `sandhi_ap_activate_app_a`,
  `sandhi_ap_terminate_app_a`, `sandhi_ap_mobile_exec_a`,
  `sandhi_ap_source_a`, `sandhi_ap_screenshot_a`.

All bare versions stay as back-compat wrappers passing
`default_alloc()`. Public-surface change: **+30 `_a` verbs**.

### Optimization arc summary (1.2.0 → 1.2.4)

The hot-path allocator review opened at 1.2.0 closes here.
Cumulative public-surface changes across the arc:

- **1.2.0 Batch A** — internal foundation; +0 public verbs
  (internal `_a`s only). Audit findings + buggy
  `_sandhi_client_build_request_a` fixed.
- **1.2.1 Batches B+C** — internal cascade closure
  (redirect / auto / retry / sensitive-headers); +1 public
  verb (`sandhi_http_request_auto_a`).
- **1.2.2 Batch D** — top-level public verbs;
  +6 (`sandhi_http_get_a` / `_post_a` / `_put_a` /
  `_patch_a` / `_delete_a` / `_head_a`).
- **1.2.3 Batch E** — opts / retry / auto user-facing;
  +12 (2 `_opts` + 4 `_retry` + 6 `_auto`).
- **1.2.4 Batch F** — RPC dialects; +30 (5 mcp + 14
  webdriver + 11 appium).

**Total post-1.1.0 public `_a` surface: +49 verbs** —
every public alloc-touching path now has an `_a`
counterpart letting consumers pass an arena allocator
end-to-end. The 1.1.0 migration intent is fully
realized.

### Verified

- `tests/alloc.tcyr` gains 4 new test groups (10
  assertions) under `alloc/124f/`:
  `mcp_build_request_arena`,
  `mcp_build_request_with_params_arena`,
  `wd_build_helpers_arena`, `wd_join_arena`. The dialect
  verbs themselves don't have a clean "garbage URL → arena
  err-resp" path (their `sandhi_rpc_call` invocation goes
  through `_sandhi_http_dispatch` whose error path predates
  the arena-aware shape), so coverage focuses on the JSON
  envelope build and URL helpers.
- `tests/alloc.tcyr` includes extended: pulled in
  `src/rpc/appium.cyr` and `src/rpc/mcp.cyr` so the test
  program reaches the new `_a` variants.
- 212/212 alloc tests pass (202 pre-existing + 10 new).
- 482/482 `tests/sandhi.tcyr`, 167/167 `tests/h2.tcyr` —
  no regression. **Total: 861 assertions green** (+10
  over 1.2.3's 851).
- `cyrius lint` — 0 warnings on `src/rpc/mcp.cyr`,
  `src/rpc/webdriver.cyr`, `src/rpc/appium.cyr`.
  `cyrfmt --check` clean on touched files.

### Pinned next

The **hot-path allocator review arc is now closed**.
Further allocator work moves into the "Optimization-grade,
profile first" bucket of the roadmap — wait for profile
evidence on a real workload before evangelizing
arena-per-request adoption to AGNOS consumers.

The next active arc is **1.3.x — TLS arc** (live-network
TLS-policy gate, session-resumption cache, TLS 1.3 0-RTT)
per the post-fold roadmap.

## [1.2.3] — 2026-05-08

**Batch E — opts / retry / auto user-facing `_a`.**
Paint-on-top wrappers atop the dispatch / retry / auto paths
threaded by 1.2.0–1.2.2.

### Added (12 new public `_a` verbs)

- **http**: `_opts` family (2 verbs) — `sandhi_http_get_opts_a`,
  `sandhi_http_post_opts_a`. Thin wrappers calling
  `_sandhi_http_dispatch_a(a, ...)`.
- **http**: `_retry` family (4 verbs) — `sandhi_http_get_retry_a`,
  `sandhi_http_head_retry_a`, `sandhi_http_put_retry_a`,
  `sandhi_http_delete_retry_a`. Thin wrappers calling
  `_sandhi_http_retry_a(a, ...)`.
- **http/h2**: `_auto` family (6 verbs) —
  `sandhi_http_get_auto_a`, `sandhi_http_head_auto_a`,
  `sandhi_http_post_auto_a`, `sandhi_http_put_auto_a`,
  `sandhi_http_patch_auto_a`, `sandhi_http_delete_auto_a`.
  Thin wrappers calling `sandhi_http_request_auto_a(a, ...)`.
  Note: `sandhi_http_request_auto_a` itself shipped at 1.2.1
  as part of Batch C; the per-method paint lands here.

All bare versions stay as back-compat wrappers passing
`default_alloc()`. Public-surface change: **+12 `_a` verbs**.
Combined with Batch D (1.2.2 — 6 verbs), the total post-1.1.0
public `_a` surface for the HTTP request path is now **18 new
public verbs**, all consumer-callable end-to-end with arena
allocators.

### Verified

- `tests/alloc.tcyr` gains 4 new test groups (14
  assertions) under `alloc/123e/`: `opts_arena`,
  `retry_arena`, `auto_body_less_arena`,
  `auto_body_bearing_arena`. Each drives an unparseable
  URL so the err-resp path threads `a` end-to-end.
- 202/202 alloc tests pass (188 pre-existing + 14 new).
- 482/482 `tests/sandhi.tcyr`, 167/167 `tests/h2.tcyr` —
  no regression. **Total: 851 assertions green** (+14
  over 1.2.2's 837).
- `cyrius lint` — 0 warnings on `src/http/client.cyr`,
  `src/http/retry.cyr`, `src/http/h2/dispatch.cyr`.
  `cyrfmt --check` clean on touched files.

### Pinned next

- **1.2.4 — Batch F**: RPC dialect entries
  (`sandhi_rpc_mcp_call_a`, `sandhi_rpc_call_a` +
  webdriver / appium / mcp-stream verbs). Closes the
  hot-path allocator review arc.

## [1.2.2] — 2026-05-08

**Batch D — top-level public verbs `_a`.** First release with
consumer-visible end-to-end arena adoption. Internal cascade
has been fully `_a`-threaded since 1.2.1; this slot just
paints the public-verb wrappers on top.

### Added

- **http**: new `_a` variants for the six top-level public
  verbs:
  - `sandhi_http_get_a(a, url, user_headers)`
  - `sandhi_http_post_a(a, url, user_headers, body, body_len)`
  - `sandhi_http_put_a(a, url, user_headers, body, body_len)`
  - `sandhi_http_patch_a(a, url, user_headers, body, body_len)`
  - `sandhi_http_delete_a(a, url, user_headers)`
  - `sandhi_http_head_a(a, url, user_headers)`

  Each is a thin wrapper calling `_sandhi_http_dispatch_a(a, ...)`.
  The bare versions become back-compat wrappers passing
  `default_alloc()`. **Net public-surface change: +6 `_a`
  verbs.** Mirrors the `sandhi_http_stream` /
  `sandhi_http_stream_a` pairing that shipped at 1.1.0 and
  the `sandhi_h2_request` / `sandhi_h2_request_a` pairing
  shipped alongside it.

### Consumer adoption pattern

A caller can now use a per-request arena end-to-end:

```cyr
var arena = arena_allocator(8192);
var headers = sandhi_headers_new_a(arena);
sandhi_headers_set_a(arena, headers, "Authorization", "Bearer ...");
var resp = sandhi_http_get_a(arena, "https://api.example.com/v1", headers);
# inspect resp here — body, headers, status all live in `arena`
reset_via(arena);
# arena is empty; reuse for the next request
```

This is the contract the 1.1.0 `_a` migration was scaffolded
for; 1.2.0–1.2.1 closed the orchestration-layer leaks; 1.2.2
exposes it through the public surface.

### Verified

- `tests/alloc.tcyr` gains 5 new test groups (13
  assertions) under `alloc/122d/`: `get_arena`,
  `post_arena`, `delete_head_arena`, `put_patch_arena`,
  `get_arena_round_trip` (multiple calls across
  `reset_via`).
- 188/188 alloc tests pass (175 pre-existing + 13 new).
- 482/482 `tests/sandhi.tcyr`, 167/167 `tests/h2.tcyr` —
  no regression. **Total: 837 assertions green** (+13
  over 1.2.1's 824).
- `cyrius lint src/http/client.cyr` — 0 warnings.
  `cyrfmt --check` clean on touched files.

### Pinned next

- **1.2.3 — Batch E**: `_opts` / `_retry` / `_auto`
  user-facing variants (`sandhi_http_get_opts_a` etc.,
  `sandhi_http_get_retry_a`, `sandhi_http_get_auto_a`,
  per-method).
- **1.2.4 — Batch F**: RPC dialect entries
  (`sandhi_rpc_mcp_call_a` and friends).

## [1.2.1] — 2026-05-08

**Batches B + C bundled — redirect-following + auto-dispatch
+ retry threading.** Closes the 1.2.0 partial-arena leaks on
`follow=1` and the auto-dispatch / retry call paths. Batch B
(`_sandhi_http_follow_a`) and Batch C (`_sandhi_http_auto_*_a`
family + `_sandhi_http_retry_a`) bundled into one slot per
the cyrius v5.10.0 "items sharing the same cascade" rule —
retry calls auto, so they're a single cascade rather than
two independent slots.

### Changed

- **http**: new `_sandhi_http_follow_a` — redirect chain
  driver with `a` threaded through every hop. Each
  `_sandhi_http_do_a` call lands in the caller's arena;
  cross-authority cred-strip uses `_sandhi_strip_sensitive_headers_a`;
  Location resolution uses `_sandhi_resolve_location_a`.
  Closes the 1.2.0 TODO at `_sandhi_http_dispatch_a`'s
  follow=1 branch (the bare `_sandhi_http_follow` call is
  replaced by `_sandhi_http_follow_a(a, ...)`).
- **http**: new `_sandhi_strip_sensitive_headers_a` —
  cross-authority redirect cred-strip now allocates the
  filtered headers block from `a`. Bare version stays as
  back-compat. OOM on the fresh-block alloc returns 0
  cleanly (matches the 1.1.0 graceful-OOM pattern).
- **http/h2**: new `_sandhi_http_try_h2_promote_a` —
  ALPN-promotion path threads `a` through DNS resolve
  + non-blocking connect + ALPN handshake. The h2 conn
  stored in the pool keeps using `sandhi_h2_conn_new`'s
  internal allocator (h2 conn outlives any per-request
  arena, so it's intentionally pool-scoped).
- **http/h2**: new `_sandhi_http_auto_once_a` — h2 take /
  ALPN promote / 1.1 fallback all uniformly threaded:
  pool h2-take routes through `sandhi_h2_request_a(a, ...)`,
  ALPN promote via `_try_h2_promote_a`, and the 1.1 fall-
  through via `_sandhi_http_do_a(a, ...)`.
- **http/h2**: new `_sandhi_http_auto_follow_a` and
  `sandhi_http_request_auto_a` — auto-dispatch redirect
  chain + top-level dispatcher with per-hop `a` threading.
- **http**: new `_sandhi_http_retry_a` in
  `src/http/retry.cyr` — retry-with-backoff loop now
  routes each attempt through `sandhi_http_request_auto_a(a, ...)`,
  inheriting the h2 pool selection that 0.9.5 wired up
  while threading the caller's allocator through the
  full retry loop. Note: each attempt's response struct
  lives in `a`; arena callers who reuse the arena across
  attempts overwrite the previous response's bytes —
  retry callers typically only inspect the last response,
  which the back-compat shape already returns.
- All bare versions (`_follow`, `_auto_once`, `_auto_follow`,
  `request_auto`, `_retry`, `_try_h2_promote`,
  `_strip_sensitive_headers`) preserved as back-compat
  wrappers calling the `_a` variant with `default_alloc()`.
  Public surface unchanged in this slot.

### Verified

- `tests/alloc.tcyr` gains 6 new test groups (20
  assertions) under `alloc/121bc/`:
  1. `strip_sensitive_arena` — `_a` filters
     Authorization / Cookie / Proxy-Authorization, leaves
     non-reserved headers, arena round-trip + reset.
  2. `strip_sensitive_oom` — `fail_after_n_allocs(0)`
     returns 0 from the fresh-block alloc gracefully.
  3. `follow_err_resp_arena` — `_follow_a` against an
     unparseable URL exercises the per-hop `_do_a` path
     and surfaces the err-resp through the arena.
  4. `auto_once_err_resp_arena` — `_auto_once_a`
     no-pool path falls through to `_do_a` correctly.
  5. `request_auto_arena` — top-level `request_auto_a`
     routes the no-redirect case end-to-end into the
     arena; reset reclaims.
  6. `retry_non_retryable_arena` — `_retry_a` returns
     after one attempt on PARSE (non-retryable per
     `_sandhi_retry_should_retry`); arena threads through.
- `tests/alloc.tcyr` includes extended: pulled in
  `src/http/h2/request.cyr`, `_/response.cyr`,
  `_/pool_glue.cyr`, `_/dispatch.cyr` so the test
  program can reach the new `_a` variants in the
  auto-dispatch path.
- 175/175 alloc tests pass (155 pre-existing + 20 new).
- 482/482 `tests/sandhi.tcyr`, 167/167 `tests/h2.tcyr` —
  no regression. **Total: 824 assertions green** (+20
  over 1.2.0's 804).
- `cyrius lint` 0 warnings on `src/http/client.cyr`,
  `src/http/h2/dispatch.cyr`, `src/http/retry.cyr`.
  `cyrfmt --check` clean on touched files.

### Pinned next

- **1.2.2 — Batch D**: top-level public verbs
  (`sandhi_http_get_a` / `_post_a` / `_put_a` /
  `_patch_a` / `_delete_a` / `_head_a`). First slot where
  consumer-visible end-to-end arena adoption ships
  (post-Batch-B+C, the internal cascade is fully `_a`-
  threaded; Batch D just paints the public-verb wrappers
  on top).
- **1.2.3 — Batch E**: `_opts` / `_retry` / `_auto`
  user-facing variants.
- **1.2.4 — Batch F**: RPC dialect entries
  (`sandhi_rpc_mcp_call` and friends).

## [1.2.0] — 2026-05-08

**Hot-path allocator review — Batch A: request-orchestrator
foundation + audit findings.** Opens the 1.2.x optimization
arc. Sandhi-side companion to cyrius v5.10.x's optimization
theme; ONE-thing-per-slot principle applied — each subsequent
batch lands in its own slot.

### Audit findings

The 1.1.0 leaf-level migration was clean — automated scan of
all 78 `_a` paired fns across `src/http/` + `src/rpc/` found
**zero** cases of an `_a` variant calling a bare paired
helper (i.e. no `_a` fn silently dropped its allocator into
`default_alloc()` via a paired but bare-form call).

**The real leak**: the request-orchestration layer above the
leaves was never `_a`-converted. `sandhi_http_get` / `_post`
/ `_put` / `_patch` / `_delete` / `_head` (and their
`_opts` / `_retry` / `_auto` variants) had no `_a`
counterparts, and the internal orchestrators (`_do` /
`_do_impl` / `_dispatch` / `_follow` / `_retry` /
`_try_h2_promote` / `_auto_once` / `_auto_follow`) all ran
on `default_alloc()` regardless. A consumer using the 1.1.0
`_a` leaves to build an arena-bound headers block had no way
to *use* that arena across the request: `sandhi_http_get`
dropped right back to the global allocator at the entry
point. Reference shapes that DID get the migration end-to-end:
`sandhi_http_stream` / `sandhi_h2_request` (see `_a`
counterparts).

**Quantified gap** (this CHANGELOG is the audit's permanent
record):
- Internal orchestrators needing `_a`: 7 fns
  (`_sandhi_http_do`, `_do_impl`, `_dispatch`, `_follow`,
  `_retry`, `_try_h2_promote`, `_auto_once`/`_auto_follow`).
- Public top-level verbs needing `_a`: ~26
  (HTTP GET-family + opts / retry / auto + RPC dialect entries).
- Accessors deliberately not paired (no alloc): ~30
  (`sandhi_http_status`, `_body`, `_headers`, etc. — pure
  load64/store64 on response/options/pool structs).
- Singletons that MUST stay on `default_alloc`: 4 (ALPN
  literals, HPACK static, HPACK Huffman tree, server
  `_hsv_req_buf` — all process-wide, outlive any per-
  request arena).

### Changed (Batch A — internal orchestrator foundation)

- **http**: `_sandhi_client_build_request_a` was buggy —
  accepted `a` and silently dropped it, calling the bare
  `_v` impl (which used `default_alloc()` throughout).
  Renamed the real impl to `_sandhi_client_build_request_va`
  (variadic with allocator) and fixed all four entry points
  (`_a` / bare / `_v` / `_va`) to thread `a` correctly via
  `str_builder_new_a` / `_add_cstr_a` / `_add_int_a` /
  `_build_a`. Added an OOM guard after `str_builder_new_a`
  so allocator-failure returns 0 cleanly instead of
  segfaulting on the next add (the stdlib `str_builder`
  ops don't null-check `sb`).
- **http**: new `_sandhi_http_exchange_a` and
  `_sandhi_http_exchange_keepalive_a`. Recv buffer alloc
  now goes through `alloc_via(a, cap+1)`; response parse
  uses `sandhi_http_response_parse_a(a, ...)`; every
  error-path resp construction uses `_sandhi_resp_err_a(a,
  ...)`. Pool put-back path keeps using the pool's own
  allocator (`_sandhi_pool_alloc(p)`) — pool entries
  outlive any per-request arena, so this is intentional,
  not a leak.
- **http**: new `_sandhi_http_do_a` (trace wrapper) and
  `_sandhi_http_do_impl_a` (request hot path). `_do_impl_a`
  threads `a` through every per-request alloc: URL parse,
  v4/v6 DNS resolve, conn-open (v4 + v6 paths), full-path
  build, host-header build, request-builder, and the
  exchange recv buffer.
- **http**: new `_sandhi_http_dispatch_a` — opts-aware
  entry. Routes the no-redirect path through `_do_a`
  (allocator threaded end-to-end). The redirect-follow
  path still routes through bare `_sandhi_http_follow` —
  `_follow_a` is Batch B (1.2.1). For `follow=1` callers,
  the per-request arena is bypassed across redirect hops
  for now; documented as a partial-arena leak that closes
  at 1.2.1.
- All bare orchestrator versions (`_do` / `_do_impl` /
  `_dispatch` / `_exchange` / `_exchange_keepalive`)
  preserved as back-compat wrappers calling the `_a`
  variant with `default_alloc()`. Public surface unchanged
  in this slot.

### Verified

- `tests/alloc.tcyr` gains 4 new test groups (12
  assertions) under `alloc/120a/`:
  1. `build_request_arena` — arena round-trip + reset
     reclaims everything.
  2. `build_request_va_keepalive` — keep_alive=1 omits
     `Connection: close` correctly through the threaded
     allocator.
  3. `dispatch_err_resp_arena` — `_sandhi_http_dispatch_a`
     against an unparseable URL allocates the err-resp
     in the arena; `reset_via` reclaims cleanly.
  4. `build_request_oom` — `fail_after_n_allocs(0)`
     returns 0 from the builder gracefully (this caught
     the missing OOM guard during development).
- 155/155 alloc tests pass (143 pre-existing + 12 new).
- 482/482 `tests/sandhi.tcyr`, 167/167 `tests/h2.tcyr` —
  no regression. **Total: 804 assertions green** (+12
  over 1.1.2's 792).
- `cyrius lint src/http/client.cyr` — 0 warnings.
  `cyrfmt --check` clean on touched files.

### Roadmap cleanup (rides along)

- 1.2.0 / 1.3.x split per the slot-shape decision:
  optimization arc (1.2.x) and TLS arc (1.3.x) are
  separate efforts that don't share a cascade and
  shouldn't bundle.
- `tls_connect` native-transport prep audit dropped from
  sandhi's roadmap — that's a cyrius-side issue against
  `lib/tls.cyr`, not sandhi's slot. Filed on cyrius's
  Held / pinned bug arc as
  *"`lib/tls.cyr` hook-surface contract audit"*.
- ADR 0001 + CLAUDE.md updated: the *"transitions to
  native TLS when v5.9.x ships"* framing was wrong (cyrius
  v5.9.x → v5.10.x is an optimization arc, not a transport
  swap; lib/tls.cyr stays libssl.so.3-bridged
  indefinitely per the 2026-04-24 pure-Cyrius-TLS removal).

### Pinned next

- **1.2.1 — Batch B**: `_sandhi_http_follow_a` +
  `_sandhi_http_retry_a`. Closes the partial-arena leak
  on `follow=1` and `_retry` callers.
- **1.2.2 — Batch C**: `_sandhi_http_auto_*_a` family.
- **1.2.3 — Batch D**: top-level public verbs
  (`sandhi_http_get_a` etc.) — first slot where
  consumer-visible end-to-end arena adoption ships.
- **1.2.4+ — Batch E / F**: `_opts` / `_retry` / `_auto`
  user-facing variants; RPC dialect entries.

## [1.1.2] — 2026-05-08

**Request-builder dup-prevention.** Closes the second 0.9.9
audit deferral. No public-surface change — the filter is
internal to `_sandhi_client_build_request_v` and applies to
every call site (`sandhi_http_get` / `_post` / `_put` / etc.,
plus the retry + auto + h2 paths that compose on top).

### Changed

- **http**: `_sandhi_client_build_request_v` in
  `src/http/client.cyr` now filters caller-supplied
  `Host` / `Content-Length` / `Transfer-Encoding` /
  `Connection` out of `user_headers` before serialization.
  Each of those is auto-injected by the builder above (Host
  from the URL, Content-Length from `body_len`, Connection
  from `keep_alive`); a caller's second copy would emit
  alongside the auto-injected version and create a dup-
  header smuggling vector on the wire (CL.CL / TE.CL /
  dup-Host / Connection-override).
- New static helper `_sandhi_client_user_header_is_reserved`
  defined just above the builder. Uses
  `_sandhi_resp_streq_ci` (response.cyr is bundled before
  client.cyr); client.cyr's own `_sandhi_streq_ci` sits
  later in the file and isn't reachable from the builder
  under single-pass compilation. Reuses the existing CI
  helper rather than adding a third copy.
- **Symmetry with the server-side detector**:
  `sandhi_headers_smuggle_dup` (0.9.1) flags the same four
  names as request-side dups in headers parsed off the
  wire. The 1.1.2 builder-side filter is the matching
  client-side guard at request-build time — closes the
  loop at both ends.

### Verified

- New `programs/_dup_prevention_probe.cyr` covers six
  scenarios across 21 assertions:
  1. Caller Host filtered, auto Host wins, non-reserved
     X-Trace passes through (4 asserts).
  2. Caller Content-Length filtered on POST; auto value
     from `body_len` wins (3 asserts).
  3. Caller Transfer-Encoding filtered (CL.TE smuggling
     vector blocked at build time; 2 asserts).
  4. Caller Connection filtered; auto `Connection: close`
     wins (3 asserts).
  5. Case-insensitive matcher: lowercase / UPPER-CASE /
     mixed-case caller names all dropped (4 asserts).
  6. Non-reserved names (Authorization, Accept, X-Custom)
     pass through unchanged — regression guard against the
     filter accidentally suppressing benign headers
     (3 asserts).
- 21/21 PASS in the probe.
- **792 assertions green** (482 sandhi + 167 h2 + 143
  alloc; no regression). Filter has no unit test in
  `tests/sandhi.tcyr` — coverage stays in the probe per
  the per-program fixup cap (architecture/001).
- `cyrius lint` 0 warnings on `src/http/client.cyr` and
  `programs/_dup_prevention_probe.cyr`. `cyrfmt --check`
  clean.

## [1.1.1] — 2026-05-08

**`Proxy-Authenticate` trailer-forbidden + cyrius 5.10.0 pin.**
First post-fold patch from the 1.1.x small-fixes lane. Single
audit deferral landing — no public-surface change.

### Changed

- **http**: `_sandhi_resp_trailer_forbidden` in
  `src/http/response.cyr` adds `Proxy-Authenticate` to the
  forbidden-name list, rounding out the proxy-auth pair after
  the 0.9.9 audit landed `Proxy-Authorization` /
  `Connection` / `Cookie`. RFC 7230 §4.1.2 trailer-filter
  parity for the proxy-auth challenge; consumers' auth
  machinery typically ignores trailer-side challenges, but
  filtering closes the symmetric position in the
  forbidden-name lists across client and server paths and
  prevents a malicious server from injecting an unexpected
  `Proxy-Authenticate` post-body via the trailer block.
  Originally deferred from the 0.9.9 audit on per-program-
  fixup-cap grounds (architecture/001); the cap re-baselined
  post-fold once consumers stopped re-concatenating sandhi's
  `src/`, so the addition lands cleanly here.
- **Toolchain pin** bumped 5.8.36 → 5.10.0 (`cyrius.cyml
  [package]`). v5.10.0 ships compile-time profile
  instrumentation only (`api-surface: unchanged`,
  byte-identical self-host); mechanical bump. The v5.9.x
  stdlib accumulation lands here too via `cyrius deps`
  resync: `lib/args.cyr`, `lib/fnptr.cyr`, `lib/fs.cyr`,
  `lib/hashmap.cyr`, `lib/sigil.cyr`, `lib/str.cyr` (~540
  net lines added, mostly `_a`-variant fill-in symmetric
  to the 1.1.0 migration). 792 assertions still green
  across the resync — no sandhi behavior change.

### Verified

- `programs/_trailers_probe.cyr` extended: section [4]
  asserts the full forbidden-list coverage end-to-end —
  `Content-Length` (0.9.4), `Authorization` (0.9.4),
  `Connection` (0.9.9), `Cookie` (0.9.9),
  `Proxy-Authorization` (0.9.9), and the new
  `Proxy-Authenticate` (1.1.1). 11 PASS / 11 total. The
  0.9.9 audit additions (Connection / Cookie /
  Proxy-Authorization) were never asserted in the probe;
  this fills that gap symmetrically.
- **792 assertions green** (482 sandhi + 167 h2 + 143
  alloc; no regression). Forbidden-list helper has no unit
  test in `tests/sandhi.tcyr` — coverage stays in the
  probe per the per-program fixup cap.

## [1.1.0] — 2026-05-03

**Allocator-as-first-arg migration.** Threads the cyrius v5.8.33
`Allocator` vtable through every alloc-touching public + internal
fn in `src/`. Adds `_a` variants that take the Allocator as the
first parameter (Zig-style); back-compat wrappers preserve the
existing API by passing `default_alloc()`. The headline win is the
**per-request-arena pattern** for HTTP servers: a handler can
`arena_allocator(N)` at the top of a request, build the parsed URL,
header block, RPC call, response struct, and body all into the
same arena, then `reset_via(a)` between requests — zero leakage,
deterministic memory ceiling, failing-allocator coverage of every
path. Closes the deferral noted in cyrius v5.8.36's stdlib pass 2.

**Toolchain pin** bumped 5.6.41 → 5.8.36 (`cyrius.cyml [package]`).
`lib/alloc.cyr` resynced and now ships the v5.8.33 `Allocator`
vtable + 3 default impls (`bump`/`arena`/`test`) + dispatch helpers
(`alloc_via`/`realloc_via`/`free_via`/`reset_via`) +
`default_alloc()` lazy-init singleton; `lib/assert.cyr` ships
`fail_after_n_allocs(n)` for OOM-handling test coverage.

**792 assertions green** (482 sandhi + 167 h2 + 143 alloc; +143
over 1.0.0's 649). The new alloc-coverage suite lives in
`tests/alloc.tcyr` (separate program — sandhi.tcyr is at the
per-program fixup-table cap per architecture/001).

### Migration shape

The proposal at `docs/proposals/2026-05-03-allocator-migration.md`
specifies the contract: every alloc-touching public fn gains an
`_a` variant taking the Allocator as the first arg; internal
helpers thread the allocator through; back-compat wrappers preserve
the pre-migration API by passing `default_alloc()`. OOM propagates
as a 0 return rather than aborting. Doc comments lead every new
public fn (cyrdoc gate).

Process-wide singletons MUST keep using `default_alloc()` regardless
of which `_a` variant called them, because they outlive any per-
request arena: the ALPN wire literals (`_sandhi_alpn_h11_wire` /
`_sandhi_alpn_h2h11_wire` in `src/http/conn.cyr`), the HPACK static
table (`_hpack_static_init` in `src/http/h2/hpack.cyr`), the HPACK
Huffman decode tree (`_hpack_huffman_init` in
`src/http/h2/huffman.cyr`), and the server-side per-process request
buffer (`_hsv_req_buf` in `src/server/mod.cyr`). An arena reset in
one request would corrupt these for every other in-flight request.

For resolver-fn-pointer callbacks whose `(ctx, name)` shape can't
take an extra Allocator argument, the allocator is stored on the
ctx struct: daimon's ctx grew from 16 → 24 bytes
(`src/discovery/daimon.cyr`); local mDNS gained an 8-byte ctx
(`src/discovery/local.cyr`).

For the connection pool, the Allocator handle lives on the pool
struct (slot +40) so put/take operations route allocator-aware
churn through the same arena the pool was built from. The pool
struct grew from 40 → 48 bytes (`src/http/pool.cyr`).

### Batches

Migration landed in 6 commit-sized bites, bottom-up (leaves first,
aggregators last).

**Batch 1 — leaves** (6 files, 17 alloc sites):
`src/http/url.cyr`, `src/http/headers.cyr`,
`src/discovery/service.cyr`, `src/discovery/daimon.cyr`,
`src/http/pool.cyr`, `src/http/h2/frame.cyr`. Pool struct +
daimon ctx grew. `headers_add_a` returns `0 - 2` on OOM (distinct
from the existing `0 - 1` byte-rejection). +33 assertions.

**Batch 2 — TLS + h2 leaves** (5 files, 24 alloc sites):
`src/tls_policy/fingerprint.cyr`, `src/tls_policy/policy.cyr`,
`src/tls_policy/apply.cyr`, `src/http/h2/huffman.cyr`,
`src/http/h2/hpack.cyr`. SPKI check (DER buffer + digest + hex
encode + constant-time compare) all flow through `a`. HPACK static
table + Huffman tree pinned to default_alloc as singletons. +24
assertions.

**Batch 3 — discovery + rpc** (4 files, 14 alloc sites):
`src/discovery/local.cyr`, `src/rpc/dispatch.cyr`,
`src/rpc/webdriver.cyr`, `src/rpc/json.cyr`. The full JSON
builder + dotted-path extractor + RPC call/wrap surface gained
`_a` variants. +23 assertions.

**Batch 4 — HTTP response/request foundation** (3 files, 15
alloc sites): `src/http/response.cyr`, `src/http/h2/response.cyr`,
`src/http/h2/request.cyr`. THE central `_sandhi_resp_new` is now
allocator-aware — every HTTP response (1.1 OR h2, success OR error,
plain OR chunked) flows through one Allocator. The h2 recv path
(16 KB hblock + 1 MB body + 16-byte result cell per frame) is now
arena-resettable. Heaviest semantic win of the migration. +18
assertions.

**Batch 5 — connection layer** (3 files, 37 alloc sites — largest
by count): `src/http/conn.cyr`, `src/http/h2/conn.cyr`,
`src/net/resolve.cyr`. ALPN-selected cstr inherits conn lifetime;
h2 conn struct + enc/dec hpack tables + per-frame send/recv all
allocator-aware; DNS resolver's `_name_eq` (8 transient cells +
2 64-byte label bufs — heaviest alloc site in the resolver) +
v4/v6 query buffers all flow through `a`. The `var a` loop
counter in `_resolve_parse_response_a*` was renamed to `a_idx` to
dodge the Allocator-parameter shadow. +19 assertions.

**Batch 6 — client + streaming + server** (6 files, 34 alloc
sites): `src/http/client.cyr`, `src/http/stream.cyr`,
`src/http/sse.cyr`, `src/http/retry.cyr`,
`src/http/h2/dispatch.cyr`, `src/server/mod.cyr`. The full SSE
parser surface (events vec, ctx struct, per-event dups + structs)
flows through `a` — re-entrant streams that nest SSE callbacks
within callbacks each get their own ctx in their own allocator.
Streaming buffers (`_sandhi_sb_new` allocates `cap+1` bytes per
buffer) arena-resettable. Server-side request-parsing helpers
(`get_method`/`get_path`/`find_header`/`url_decode`/`get_param`/
`path_segment`) all gained `_a` variants — handlers can wire one
arena through the entire request-handling chain. +26 assertions.

### Fold-into-stdlib note

The `_a` variants are ADR 0005 freeze deviations: ~150 new public
verbs land in this release. ADR 0005's freeze applied "between
0.9.2 and the v5.7.0 fold (1.0.0)" — post-fold maintenance patches
were always going to land as 1.0.x / 1.x.x stdlib patches. This
release is the first such patch. The cyrius-side update
(refreshing `cyrius/lib/sandhi.cyr` from this repo's regenerated
`dist/sandhi.cyr`) is its own small cyrius slot — probably
v5.8.37 or whichever cyrius version is current at sandhi 1.1.0
ship.

### Stdlib

- Toolchain pin 5.6.41 → 5.8.36. Brings in v5.8.33-v5.8.36 stdlib
  changes: `Allocator` vtable, `fail_after_n_allocs` test harness,
  `vec_new_a` / `vec_push_a` / `map_new_a` / `map_set_a` /
  `map_grow_a`, `str_from_a` / `str_new_a` / `str_clone_a` /
  `str_from_int_a`, `default_alloc()` lazy-init.
- `lib/str.cyr` `str_builder_*` lacks `_a` variants in the pinned
  stdlib — sandhi's `_a` paths still use the global bump for
  builder scratch and dup the final cstr into `a` so the returned
  cstr matches arena lifetime (e.g.,
  `_sandhi_client_host_header_a`, `_sandhi_wd_session_url_a`,
  `sandhi_json_build_a`). When a future cyrius release adds
  `str_builder_new_a` etc., these dups can drop in a follow-up.

## [1.0.0] — 2026-04-25

**Fold-ready release.** Final sandhi-side tag before the cyrius
v5.7.0 release vendors this repo's `dist/sandhi.cyr` as stdlib's
`lib/sandhi.cyr`. After the fold, sandhi enters maintenance mode —
patches land via the Cyrius release cycle, not this repo.

**649 assertions green** (482 sandhi + 167 h2). Public surface =
278 `sandhi_*` verbs.

The 0.9.x sequence (0.9.3 → 0.9.10, 8 hardening releases between
the 0.9.2 freeze and 1.0.0) was internal wire-up + audit pass —
TLS runtime enablement, h2 redirect-following + retry-through-auto,
ALPN auto-promotion, `TE: trailers` on both protocols, HPACK
Huffman encode, internal P1 self-audit, pool stale-skip hardening.
ADR 0005 surface freeze respected throughout (with one documented
exception: see "Public surface" below).

### http/server — transitional aliases dropped

Per the 0.9.2 plan: 19 `http_*` tail-call wrappers in
`src/server/mod.cyr` were retained through the 0.9.x window to
give downstream consumers an upgrade path from the M1 lift-and-
shift originals. They retire at 1.0.0 so they don't ship as
permanent stdlib API at v5.7.0 fold.

Migration path for any remaining consumers: rename references
from `http_*` to `sandhi_server_*`. The mapping is one-to-one
(every `http_X` was a tail-call to `sandhi_server_X` already).
`tests/sandhi.tcyr` and `programs/smoke.cyr` updated in this
release; downstream repos that still use the old names need the
same mechanical rename before bumping to a v5.7.0-compatible tag.

### Public surface — confirmed against 0.9.2 freeze

Diffed `fn sandhi_*` declarations between the 0.9.2 release commit
and 1.0.0 to verify the freeze:

- **Removed (35)**: per-module `*_version` accessors
  (`sandhi_alpn_version`, `sandhi_ap_version`, ...,
  `sandhi_wd_version`). Retired in 0.9.3's versioning refactor —
  the only version accessor any consumer ever called was
  `sandhi_version()`, and the 35 module-level ones existed only
  because the early scaffolding generator emitted them per-module.
  Removal was logged in the 0.9.3 changelog with full notice.
- **Added (2)**: `sandhi_hpack_huffman_encode` and
  `sandhi_hpack_huffman_encoded_len`, landed in 0.9.8 as the
  encoder counterpart of the public decoder
  (`sandhi_hpack_huffman_decode`, public since 0.8.0 Bite 2b).
  Strictly an ADR 0005 deviation; the rationale was that having
  a public decoder and a private encoder would have been worse
  asymmetry than the freeze deviation. Both are HPACK internals
  consumers don't typically call directly — `_hpack_string_encode`
  is the actual integration point.

Net: **278 `sandhi_*` verbs** at fold time. This is the permanent
stdlib API.

### Documentation

- `README.md` — Status section updated for 1.0.0; quick-start and
  module map unchanged.
- `CLAUDE.md` — fold-target line updated from "before v5.6.x
  closeout" (the original plan, superseded by ADR 0002) to "v5.7.0
  clean-break fold."
- `docs/development/state.md` — 1.0.0 entry framing the fold;
  Next-list closes with "Post-1.0.0: maintenance mode."
- `docs/development/roadmap.md` — already cleaned up post-0.9.9 to
  be forward-looking; shipped log carries the 0.x sequence.
- ADRs — no edits; ADRs 0001–0005 all still accurate and load-bearing.

### `dist/sandhi.cyr`

Regenerated via `cyrius distlib` from the 1.0.0 source tree. This
bundle is what the cyrius v5.7.0 release vendors as
`lib/sandhi.cyr` — byte-identity of the two at the fold commit is
one of the v5.7.0 acceptance criteria.

### Acceptance criteria (checked at the v5.7.0 release gate, not in this repo)

- Consumer repos (yantra, hoosh, ifran, daimon, mela, vidya,
  sit-remote, ark-remote) build against 5.7.0 stdlib without
  `[deps.sandhi]` pins.
- `dist/sandhi.cyr` is byte-identical to `lib/sandhi.cyr` at the
  fold commit.
- No `include "lib/http_server.cyr"` survives anywhere in AGNOS.

Post-fold patches happen on the cyrius-side via the regular
release cycle. The two 0.9.9-deferred items (trailer
`Proxy-Authenticate`, request-builder dup-prevention for
caller-supplied `Host` / `Content-Length` / `Transfer-Encoding` /
`Connection`) land as 1.0.x stdlib patches once the per-program
fixup cap re-baselines after fold.

## [0.9.10] — 2026-04-25

**Pool stale-skip hardening.** Closes the only "audited and noted,
optimization-grade only" finding from the 0.9.9 audit. Promoting
the fix into a hardening release because deterministic h2 selection
across long client uptimes is the threshold for "worth the patch
before fold." ADR 0005 surface freeze respected (no public-surface
change).

**649 assertions green** (482 sandhi + 167 h2; same coverage as
0.9.9, no regression).

### http/pool

- `src/http/pool.cyr::_sandhi_pool_has_idle` — non-consuming peek
  now walks the per-route 1.1 vec and returns 1 only if at least
  one entry is within `idle_timeout_ms` (default 90 s) of
  `clock_now_ms()`. Previously it returned 1 whenever the vec
  had any entry, regardless of staleness.

### Why this matters

`_sandhi_pool_has_idle` is the gate the 0.9.6 ALPN auto-promoter
uses to decide whether to attempt h2 promotion or just take the
existing 1.1 conn. The 0.9.6 contract was *"if the route has 1.1
conns, the previous request already learned the server speaks
1.1; don't re-ALPN."* That's correct — except when "has 1.1 conns"
in the bookkeeping doesn't match "has *usable* 1.1 conns" because
the entries are all stale.

Concretely: a process that talked to `https://api.example.com/`
once, then sat idle for >90 s, then made a second request — under
the old peek logic, the second request would skip ALPN promotion
entirely, fall through to `_sandhi_http_do` (which correctly
discards the stale conn and opens a fresh 1.1 one), and never
attempt h2 negotiation. The fresh 1.1 conn lands in the pool, so
the third request (still <90 s after the second) sees a *non-
stale* idle entry and again skips promotion. The route is locked
to 1.1 forever from one bad timing.

After this fix, the second request's peek correctly reports "no
non-stale idle conns" → ALPN promotion fires → if the server
speaks h2, we get h2 from this point on, just as if the original
request had hit a server-supports-h2 path.

### Implementation notes

- Walk is non-destructive — `_sandhi_pool_take` already does
  stale-skip on its take path, so reaping happens naturally
  on next take. No need to mutate the vec inside the peek.
- Cost: one `clock_now_ms()` per peek + a vec walk bounded by
  `max_per_host` (default 8). Negligible vs the saved TLS
  handshake on h2 promotion.
- The peek is only called from
  `_sandhi_http_auto_once` in `src/http/h2/dispatch.cyr` —
  no other callers, no API surface change.

## [0.9.9] — 2026-04-25

**Internal P1 self-audit.** Final security pass before the v5.7.0
fold makes the public surface permanent. Audited every code path
added since the 0.9.0/0.9.1 P0/P1 sweeps. ADR 0005 freeze respected
(no new public verbs). One fix landed; two findings deferred to the
1.0.x stdlib-patch window for fixup-cap reasons (architecture/001);
the rest of the audit surface is sound.

**649 assertions green** (482 sandhi + 167 h2; no regression — same
coverage as 0.9.8).

### Fix — chunked trailer forbidden list

`src/http/response.cyr::_sandhi_resp_trailer_forbidden` gains three
names: `Connection`, `Cookie`, `Proxy-Authorization`.

- `Connection` is connection-management metadata per RFC 7230 §6.1
  and MUST NOT appear in trailers. Without filtering, a malicious
  server could inject `Connection: close` in the trailer block
  after the body has been consumed; the response parser would
  surface it via `sandhi_http_headers(r)`, and the keep-alive /
  pool put-back logic that consults the response's Connection
  value would mis-classify a perfectly reusable conn as "must
  close." Real-world exploit: a spec-deviating CDN could induce
  TLS-handshake churn on every keep-alive batch.
- `Cookie` and `Proxy-Authorization` are auth-bearing request
  headers; they're now treated symmetrically with `Authorization`
  and `Set-Cookie` (which were already on the list). Closes the
  trailer-side equivalent of the 0.9.0 redirect cred-strip
  filter (`_sandhi_strip_sensitive_headers`), which strips the
  same three on cross-authority hops.

### Audited and sound

- **ALPN advertise-toggle restoration** — `_sandhi_alpn_advertise_h2`
  is reset to 0 on every exit path of `_sandhi_http_try_h2_promote`
  including the connect-failure case. Single-threaded model means
  the toggle can never persist across a request boundary.
- **Huffman encoder bit-handling** — traced multi-byte cases
  (3+3+3-bit codes filling and emitting across 8-bit boundaries)
  plus padding (1..7 unemitted bits with EOS-prefix all-1s pad).
  Bit accumulator stays within i64 (max 30-bit code + ≤7 leftover
  = 37 bits). Encoder produces byte-exact RFC 7541 C.4.1 reference
  output (verified by `test_hpack_huffman_encode_www_example`).
- **h2 forbidden-headers filter** — `_h2_header_is_forbidden`
  matches RFC 7540 §8.1.2.2 exactly: connection / keep-alive /
  proxy-connection / transfer-encoding / upgrade dropped; te
  conditionally allowed iff value is "trailers" (the one spec
  exception, validated whitespace-tolerantly).
- **Redirect cred-strip filter** — `_sandhi_strip_sensitive_headers`
  drops Authorization / Cookie / Proxy-Authorization on cross-
  authority hops. Matches the auth-header set RFC 7235 + 6265
  define; the pair is now also reflected in the trailer filter
  above.

### Audited, optimization-grade only

- `_sandhi_pool_has_idle` (shipped 0.9.6) doesn't skip stale
  (>idle_timeout_ms-old) conns when deciding whether to attempt
  ALPN promotion. If a route's only idle 1.1 conns are stale,
  promotion is skipped and `_sandhi_http_do` opens a fresh conn
  via the 1.1 path — missing the h2-promotion opportunity until
  the stale conns are reaped. Not a security issue; deferred as
  a 1.0.x optimization patch if a consumer measures the hit.

### Deferred to 1.0.x stdlib-patch window

The per-program fixup cap (architecture/001) makes the
following two finishing strokes unfit for 0.9.9 — they would push
`tests/sandhi.tcyr` over the 32768 limit.

1. **Trailer filter `Proxy-Authenticate`** — would round out the
   proxy-auth pair by analogy with the new `Proxy-Authorization`
   entry. Lower priority than the three landed names: it's a
   response challenge to the client, not an injectable
   credential vector. Single name = single string-literal fixup
   away from landing.
2. **Request-builder dup-prevention** — caller-supplied `Host` /
   `Content-Length` / `Transfer-Encoding` / `Connection` in
   `user_headers` currently emit alongside the auto-injected
   versions, creating dup-header smuggling vectors. The
   server-side counterpart (`sandhi_headers_smuggle_dup`)
   landed at 0.9.1; the client-side filter applies the same
   idea to the build path. Implementation was prototyped as a
   hand-rolled byte compare in `_sandhi_client_name_is_reserved`
   to avoid string-literal pressure, but the per-character bit
   ops (~50 of them across four name checks) tipped the cap.
   Caller currently owns the contract — the builder accepts
   the user's headers as given.

Both deferrals are tracked for the post-fold patch sequence; once
sandhi is folded into stdlib at v5.7.0, the per-program cap
re-baselines (`tests/sandhi.tcyr` no longer concatenates all of
src/), and the headroom returns.

## [0.9.8] — 2026-04-25

**HPACK Huffman encode.** Wire-size optimization for outgoing h2
header blocks — text-heavy headers (cookies, JSON Authorization
tokens, ASCII paths) now ship 25-30% smaller. Deferred from 0.8.x
on the "wait for bandwidth-pressure evidence" rule; landing now as
part of the pre-fold completeness pass since fold timing precludes
landing it later as a 1.0.x patch. ADR 0005 surface freeze
respected (no new public verbs; the new encoder symbols are HPACK
internals consumers never touch directly).

**649 assertions green** (482 sandhi + 167 h2 — +14 from the new
encoder reference test). Two existing literal-encode tests had
their wire-byte counts updated from raw to Huffman.

### http/h2/huffman

- `src/http/h2/huffman.cyr` — encode landed alongside the existing
  decode (Bite 2b of 0.8.0). Init now also builds a parallel
  `_hpack_huffman_codes` lookup table — 257 × 16-byte entries
  indexed by symbol, populated from the same hex blob the decode
  tree reads. New helpers `_hpack_huffman_code_of` /
  `_hpack_huffman_bits_of` for symbol → (code, bit-length).
- New `sandhi_hpack_huffman_encoded_len(s)` — walks `s`, sums
  each byte's bit-length from the table, returns `(bits + 7) >> 3`.
  Used by the size-vs-raw choice in `_hpack_string_encode`.
- New `sandhi_hpack_huffman_encode(out, off, s)` — packs codes
  MSB-first into a bit accumulator, drains 8-bit chunks to
  `out`, pads the final partial byte with EOS-prefix 1-bits per
  RFC 7541 §5.2 so the existing decoder's padding check accepts
  the output. Accumulator is i64 (max code 30 bits + ≤7 leftover
  → 37 bits, well within bounds).

### http/h2/hpack

- `src/http/h2/hpack.cyr::_hpack_string_encode` — probes
  `sandhi_hpack_huffman_encoded_len(s)` first, picks Huffman
  (H=1 in the length prefix) when strictly shorter than raw.
  Tie → raw, since the savings are zero and raw is simpler. The
  decoder side already supported H=1 (Bite 2b), so the wire is
  fully roundtrip-correct without any other change.

### Verification

- New `test_hpack_huffman_encode_www_example` (h2.tcyr) asserts
  byte-exact output against the RFC 7541 C.4.1 reference vector:
  `"www.example.com"` → `f1 e3 c2 e5 f2 3a 6b a0 ab 90 f4 ff`
  (12 bytes, vs. 15 raw). All 12 bytes match plus the
  `sandhi_hpack_huffman_encoded_len` probe.
- `test_hpack_encode_decode_literal_inline` updated: `("x-foo",
  "bar")` now ships in 10 bytes (Huffman 4 + raw 3) instead of
  the previous 11 (raw 5 + raw 3). Roundtrip-decode still asserts
  the original strings come back unchanged.
- `test_hpack_encode_decode_no_index` updated: `("x-no", "ok")`
  now ships in 8 bytes (Huffman 3 + raw 2) instead of 9 (raw 4 +
  raw 2). Same roundtrip property.

## [0.9.7] — 2026-04-25

**`TE: trailers` request signaling.** Outgoing-side counterpart to
the response-trailer parser that landed at 0.9.4. ADR 0005 surface
freeze respected (no new public verbs). RFC 7230 §4.4 says servers
SHOULD NOT generate trailer fields unless the request includes a
TE header field indicating "trailers" is acceptable; this release
sends that signal by default on both the 1.1 and h2 paths.

**635 assertions green** (482 sandhi + 153 h2; no regression).
Five existing 1.1 builder-test expected strings updated to reflect
the new TE line in the wire bytes.

### http (1.1)

- `src/http/client.cyr` — `_sandhi_client_build_request_v`
  auto-injects `TE: trailers\r\n` after `Accept-Encoding:
  identity\r\n` and before user headers. Override-preserving:
  `sandhi_headers_has(user_headers, "TE") == 1` skips the auto-
  inject and lets the caller's value through unchanged. Same
  shape as the existing User-Agent / Accept-Encoding defaults
  (0.7.1).

### http/h2

- `src/http/h2/request.cyr` — `_h2_header_is_forbidden(name)` →
  `_h2_header_is_forbidden(name, value)`. The `te` header is now
  conditionally allowed: `te: trailers` (whitespace-tolerant,
  case-insensitive) passes the filter; any other TE value
  (`te: gzip`, `te: deflate;q=0.5`, etc.) is dropped per RFC 7540
  §8.1.2.2 — the spec says a request with TE != "trailers" is
  malformed; we drop instead of erroring so the request still
  ships.
- `sandhi_h2_request_encode_headers` — auto-emits `te: trailers`
  after the four pseudo-headers and before user headers, when
  the caller didn't set TE. Mirrors the 1.1 builder's behavior;
  same `sandhi_headers_has`-based override gate.
- New `_h2_te_value_is_trailers(value)` — strict matcher used by
  the forbidden filter for the te-conditional rule. Skips
  leading whitespace, requires the literal "trailers" (ci),
  allows trailing whitespace.

### Verification

- 1.1 wire bytes: five existing tests in `tests/sandhi.tcyr`
  (`test_client_build_request_get` / `_post` / `_post_empty_body`
  / `_user_headers` / `_override_ua_and_ae`) now assert the
  presence of `TE: trailers\r\n` in the expected output. Default
  injection + correct ordering (after AE, before user headers,
  before Connection-close) verified.
- 1.1 override + h2 paths: standalone
  `programs/_te_trailers_probe.cyr` covers the four cases the
  test suite has no fixup-table room for (per architecture/001):
  caller TE suppresses 1.1 default; h2 drops `te: gzip`; h2
  auto-emits `te: trailers` by default; h2 lets caller-set
  `te: trailers` flow through. All four PASS.

## [0.9.6] — 2026-04-25

**ALPN-driven HTTP/2 auto-promotion.** First release where live h2
fires end-to-end via the auto-dispatcher with no consumer code
change. ADR 0005 surface freeze respected (no new public verbs).

The auto-dispatcher (`sandhi_http_request_auto`, shipped 0.8.1) was
the natural home for h2 selection but until now only used h2 if the
caller had pre-cached an h2 conn in the pool. ALPN's runtime wire-up
landed at 0.9.3, redirect-and-retry routing through the auto path
landed at 0.9.5 — this release closes the loop by having the auto
path itself open conns advertising both protocols and promote based
on what the server picks.

**635 assertions green** (482 sandhi + 153 h2; no regression).

### http/h2

- `src/http/h2/dispatch.cyr` — new `_sandhi_http_try_h2_promote`.
  Triggered from `_sandhi_http_auto_once` only when:
  - URL is HTTPS (ALPN is TLS-only)
  - A pool is attached (`opts.pool != 0`)
  - The pool's h2 slot for this route is empty
  - The pool's 1.1 slot for this route is also empty (peeked
    non-consumingly via the new `_sandhi_pool_has_idle`)
  Resolves the host (v4 then v6 fallback), flips
  `_sandhi_alpn_advertise_h2 = 1` for the open call only, calls
  `sandhi_conn_open_fully_timed` (or the v6 variant) with the
  caller's `connect_ms` / `read_ms` / `write_ms`, restores the
  flag. After handshake:
  - `sandhi_conn_alpn_is_h2 == 1` → `sandhi_h2_conn_new` +
    `sandhi_h2_conn_send_preface_and_settings` +
    `sandhi_h2_conn_recv_peer_settings`. On success, the h2 conn
    is cached via `sandhi_http_pool_put_h2` and returned; caller
    dispatches via `sandhi_h2_request`. Handshake failure closes
    the conn and falls through.
  - http/1.1 (or no ALPN) → the bare TLS conn is donated to the
    pool's 1.1 slot via `_sandhi_pool_put`. The immediately-
    following `_sandhi_http_do` takes it via `_sandhi_pool_take`,
    so the handshake is not wasted.
- `_sandhi_http_auto_once` — h2-promote check inserted between
  the existing pool-take and the 1.1 fallback. Behavior unchanged
  for non-TLS routes, no-pool requests, and routes where the pool
  already has h2 or 1.1 conns.

### http/pool

- `src/http/pool.cyr` — new `_sandhi_pool_has_idle(pool, host,
  port, tls)`. Non-consuming peek into the per-route 1.1 vec —
  returns 1 if at least one idle conn is stored. Used by the
  auto-promoter to skip ALPN promotion when the route has known
  1.1 conns. Without this gate, a server that picks http/1.1
  during ALPN would cause every subsequent request to open a
  fresh TLS conn instead of reusing the idle one (the old conns
  would only get reaped via the 90 s stale-eviction path).

### Operational notes

- ALPN promotion happens at most once per route per process when
  the server picks http/1.1 — the `_sandhi_pool_has_idle` gate
  short-circuits the second attempt. When the server picks h2,
  promotion happens once; subsequent requests take the cached
  h2 conn directly via `sandhi_http_pool_take_h2`.
- No-pool requests skip the promotion path entirely. h2's
  preface + SETTINGS + ACK roundtrips don't pay back on a single
  request — without a pool to cache the conn for the next
  request, advertising h2 is strictly slower than 1.1.
- Promotion is best-effort. DNS / connect / TLS handshake
  failures during promotion return 0 from
  `_sandhi_http_try_h2_promote`; the auto path then falls
  through to `_sandhi_http_do`, which re-attempts the open and
  surfaces the appropriate error kind to the caller.

## [0.9.5] — 2026-04-25

**HTTP/2 redirect-following + retry-through-auto.** Two internal
wire-up commits, ADR 0005 surface freeze respected (no new public
verbs). The auto-dispatcher (`sandhi_http_request_auto`, shipped
0.8.1) gains redirect-following on the h2 path and re-evaluates h2
selection per hop; the retry wrappers gain h2 selection by routing
through the same auto-dispatcher.

**635 assertions green** (482 sandhi + 153 h2; no regression
against 0.9.4).

### http/h2

- `src/http/h2/dispatch.cyr` — redirect-following hoisted to the
  auto layer. New `_sandhi_http_auto_once` is the per-hop
  dispatcher: takes h2 from the pool when available, otherwise
  calls `_sandhi_http_do` directly (1.1 single-shot — bypassing
  `_sandhi_http_dispatch`'s built-in follow loop so the auto
  follower owns the chain). New `_sandhi_http_auto_follow` mirrors
  `_sandhi_http_follow`'s security semantics (https→http refusal
  with err=TLS surfaced, Authorization / Cookie /
  Proxy-Authorization stripped on cross-authority hops, 303
  rewrites to GET and drops body) and bounds via `opts.max_hops`.
  Each hop re-enters `_sandhi_http_auto_once`, so a redirect from
  authority A (no h2 in pool) to authority B (h2 in pool) takes
  the h2 path for hop 2. `sandhi_http_request_auto` now branches
  on `opts.follow`: 1 → follower, 0 → single hop.
- Side effect: under 0.9.4 and prior, `sandhi_http_request_auto`
  with `opts.follow=1` worked only when the pool didn't have an h2
  conn (h2 wins → silent drop of the redirect; 1.1 wins → follow
  inside `_sandhi_http_dispatch`). Now both branches follow.

### http/retry

- `src/http/retry.cyr` — `_sandhi_http_retry` calls
  `sandhi_http_request_auto` instead of `_sandhi_http_dispatch`.
  `sandhi_http_get_retry` / `_head_retry` / `_put_retry` /
  `_delete_retry` now inherit h2 selection: when the attached
  pool has an h2 conn for the route, retries use h2; otherwise
  they fall back to 1.1. Pre-0.9.5 retries were 1.1-only
  regardless of pool state. Backoff + jitter behavior unchanged.

### Verification

The redirect helpers used by the new code (`_sandhi_is_redirect`,
`_sandhi_resolve_location`, `_sandhi_url_same_authority`,
`_sandhi_url_is_https_downgrade`, `_sandhi_strip_sensitive_headers`)
are already covered by the 0.9.0 P0 redirect tests in
`tests/sandhi.tcyr` (lines 548–880). End-to-end h2 redirect
verification follows the precedent set when 0.8.1 shipped
`sandhi_http_request_auto` itself — gated on a consumer
integration ask, since synthetic h2 round-trip plumbing isn't in
the test infra today.

## [0.9.4] — 2026-04-25

**Versioning refactor + chunked response trailers.** No new public
verbs (ADR 0005 freeze respected); existing accessors gain new data,
nothing changes shape.

**635 assertions green** (482 sandhi + 153 h2). Trailer-parser
verification lives in `programs/_trailers_probe.cyr` rather than
the test suite — `tests/sandhi.tcyr` is at the per-program fixup
cap (architecture/001).

### Versioning — single source of truth via auto-generated file

Mirrors the cyrius repo's own pattern (`cyrius/src/version_str.cyr`
+ `cyrius/scripts/version-bump.sh`). Before this release, the
version literal was duplicated: once in `VERSION`, once in
`src/main.cyr` as `var SANDHI_VERSION = "..."`. A shell-level CI
check was the only thing keeping them in sync.

- **`scripts/version-bump.sh`** — new. Reads VERSION; regenerates
  `src/version_str.cyr` (which contains exactly one line:
  `var SANDHI_VERSION = "X.Y.Z"`); inserts a CHANGELOG section
  header on a real bump. Same-version invocation is the documented
  "regenerate without bumping" path used by CI for drift detection.
- **`src/version_str.cyr`** — new, auto-generated, committed. The
  ONLY place `SANDHI_VERSION` is declared. Registered first in
  `cyrius.cyml [lib].modules` so every later module sees it.
- **`src/main.cyr`** — `var SANDHI_VERSION = ...` removed.
  `sandhi_version()` still delegates to `SANDHI_VERSION` (defined
  upstream in the build order).
- **CI / release** — `Verify version sync` step now re-runs
  `scripts/version-bump.sh "$(cat VERSION)"` and `git diff --quiet
  src/version_str.cyr` instead of grep+sed-ing the literal out of
  source. Same drift detection, less brittle parsing.
- All probe programs and test files updated to `include
  "src/version_str.cyr"` ahead of `src/error.cyr` so they pick up
  the var.

Bump flow now: `sh scripts/version-bump.sh 0.9.5` → regen dist
(`cyrius distlib`) → fill in CHANGELOG entries → commit.

### http
- `src/http/response.cyr` — chunked-body decoder parses RFC 7230
  §4.1.2 trailers after the terminal 0-chunk and merges allowed
  fields into the response headers (visible via the existing
  `sandhi_http_headers(r)` accessor — no new public verb). The
  RFC's forbidden-trailer list is filtered: `Transfer-Encoding`,
  `Content-Length`, `Host`, `Authorization`, `Set-Cookie`,
  `Cache-Control`, `Expect`, `Max-Forwards`, `Pragma`, `Range`,
  `TE`, `Trailer` — those are smuggling vectors. Allowed trailers
  (`Server-Timing`, custom `X-*` etc.) appear in headers naturally.
- Stale "no consumer asks" framing removed from
  `src/http/pool.cyr` and `src/http/h2/request.cyr`.

### Verification
- `programs/_trailers_probe.cyr` — confirms allowed trailers
  surface in headers, forbidden trailers are filtered, plain
  chunked (no trailer block) still works. All five scenarios PASS.

## [0.9.3] — 2026-04-25

**Stub-elimination pass** — every runtime stub in `src/` shipped in
prior 0.x releases has been replaced with a working implementation.
Internal wire-up only; no new public verbs (ADR 0005 freeze
respected). Existing accessors stop returning 0 and start returning
real values.

**634 assertions still green** (481 sandhi + 153 h2). Three existing
tests (`test_p0_tls_policy_fail_closed`, `test_tls_enforcement_flag`,
`test_discovery_local_stub_always_misses`) were rewritten to reflect
the wired-up state — they had baked in the stub contracts they were
guarding.

### Toolchain pin
- `cyrius.cyml [package].cyrius` 5.6.30 → 5.6.41 across the day.
  Fix sequence: 5.6.39 cleared `libssl-pthread-deadlock`, 5.6.40
  shipped the SSL_CTX hook (`tls_connect_with_ctx_hook` + `tls_dlsym`),
  5.6.41 fixed a SysV-ABI calling-convention regression that broke
  `tls_connect` when invoked from a 7-param Cyrius frame. All three
  issue docs now live in `docs/issues/archive/`.

### http
- `src/http/conn.cyr` — ALPN runtime wired. HTTPS connections call
  stdlib's `tls_connect_with_ctx_hook` with a hook that runs
  `SSL_CTX_set_alpn_protos`; post-handshake, `SSL_get0_alpn_selected`
  copies the negotiated protocol into a new `SANDHI_CONN_OFF_ALPN_DATA`
  slot on the conn struct (struct grows 24 → 32 bytes). Default
  advertise is `http/1.1` only — matches what the 1.1 client path
  can speak. A module-level `_sandhi_alpn_advertise_h2` toggle lets
  a future h2 auto-dispatcher claim h2 capability without a public
  API change. Hook-override pair (`_sandhi_tls_hook_override` /
  `_sandhi_tls_hook_override_ctx`) lets `tls_policy/apply.cyr` swap
  in a richer policy-aware hook for the same open path.

### tls_policy
- `src/tls_policy/alpn.cyr` — `sandhi_conn_alpn_selected` and
  `sandhi_conn_alpn_is_h2` now read the new conn-struct slot.
  Previously `return 0` stubs.
- `src/tls_policy/apply.cyr` — `sandhi_tls_policy_enforcement_available`
  resolves nine libssl/libcrypto symbols via `tls_dlsym`
  (`SSL_CTX_set_alpn_protos`, `SSL_CTX_load_verify_locations`,
  `SSL_CTX_use_certificate_file`, `SSL_CTX_use_PrivateKey_file`,
  `SSL_get(1)_peer_certificate`, `X509_get_pubkey`, `i2d_PUBKEY`,
  `X509_free`, `EVP_PKEY_free`) and returns 1 when all load. The
  policy-aware hook layers trust-store override + mTLS cert/key load
  on top of ALPN advertise; post-handshake SPKI pinning extracts the
  peer SPKI DER, hashes via stdlib `sigil`'s SHA-256, and compares
  via `sandhi_fp_eq` (constant-time). Mismatch closes the conn and
  fails the open with err=TLS (ADR 0004).

### discovery
- `src/discovery/local.cyr` — mDNS resolver implemented (RFC 6762).
  Builds an A-record query for `<name>.local` with the QU bit set
  (so responders unicast back, no IP_ADD_MEMBERSHIP needed), sends
  to 224.0.0.251:5353, recvs with SO_RCVTIMEO=500 ms, parses via the
  unicast resolver's `_sandhi_resolve_parse_response`. Returns a
  `sandhi_service` on hit, 0 on miss. `sandhi_discovery_local_available()`
  flipped from 0 to 1.

### http
- `src/http/conn.cyr` — IPv6 connect path added.
  `_sandhi_conn_open_v6_fully_timed(addr16, port, ...)` opens a
  `socket(AF_INET6) + connect(sockaddr_in6)` via raw syscalls,
  reuses the existing TLS/ALPN/policy plumbing through a new
  `_sandhi_conn_finalize` helper shared with the v4 path.
  `_sandhi_conn_connect_sa_nb` factors the non-blocking
  connect+poll dance so v4 and v6 share the connect_ms logic.
- `src/http/client.cyr` — `_sandhi_http_do_impl` now falls back to
  v6 when `_sandhi_client_resolve` misses on v4. v6-only hosts are
  reachable through `sandhi_http_get` without any consumer change
  (ADR 0005 freeze means no new public open verb — internal helper
  only).

### Verification (programs/_*.cyr — disposable probes, not in suite)
- `_alpn_runtime_probe.cyr` — advertise toggle round-trips:
  default → `http/1.1`; flip-flag → `h2`. Real wire negotiation.
- `_policy_runtime_probe.cyr` — enforcement_available=1, default
  policy opens, wrong-pin closes with err=TLS, bad-trust-store
  closes with err=TLS.
- `_mdns_probe.cyr` — sends real multicast UDP to 224.0.0.251:5353,
  recv-timeout fires cleanly when no responder is present (~500 ms);
  qname builder preserves `.local` suffix correctly (case-insensitive).
- `_v6_probe.cyr` — `_sandhi_conn_open_v6_fully_timed` connects to
  a Python listener bound on `::1`, full HTTP request/response
  roundtrip via `socket(AF_INET6)` + `connect(sockaddr_in6)`.
- `_https_oneshot.cyr` (canonical) — `sandhi_http_get("https://example.com/")`
  returns 200 / 528 bytes through the full sandhi stack.

### Stdlib deps
- Added `sigil` already in 0.7.x; this release exercises `sha256` for
  SPKI hashing.

## [0.9.2] — 2026-04-24

**Pre-fold closeout** — last sandhi-side release before the v5.7.0
fold lands sandhi into Cyrius stdlib as `lib/sandhi.cyr`. Three
focused changes: server-symbol rename for prefix consistency,
first formal `dist/sandhi.cyr` bundle generated, surface-freeze
policy documented in CLAUDE.md.

**634 total assertions** (481 sandhi + 153 h2; +2 server-rename
regression).

### Server symbol rename
`src/server/mod.cyr` — every public function renamed from `http_*`
to `sandhi_server_*` for consistency with the rest of the sandhi
public surface. The original names came from the M1 (v0.2.0) lift-
and-shift of stdlib `lib/http_server.cyr`; that prefix was a
historical artifact.

Affected functions (all 21 public + 2 helpers):

- `http_get_method` → `sandhi_server_get_method`
- `http_get_path` → `sandhi_server_get_path`
- `http_body_offset` → `sandhi_server_body_offset`
- `http_find_header` → `sandhi_server_find_header`
- `http_content_length` → `sandhi_server_content_length`
- `http_request_has_dup_smuggling_header` → `sandhi_server_*` (matching)
- `http_request_has_cl_te_conflict` → `sandhi_server_*`
- `http_path_only` → `sandhi_server_path_only`
- `http_url_decode` → `sandhi_server_url_decode`
- `http_get_param` → `sandhi_server_get_param`
- `http_path_segment` → `sandhi_server_path_segment`
- `http_send_status` → `sandhi_server_send_status`
- `http_send_response` → `sandhi_server_send_response`
- `http_send_204` → `sandhi_server_send_204`
- `http_send_chunked_start` → `sandhi_server_send_chunked_start`
- `http_send_chunk` → `sandhi_server_send_chunk`
- `http_send_chunked_end` → `sandhi_server_send_chunked_end`
- `http_recv_request` → `sandhi_server_recv_request`
- `http_server_run` → `sandhi_server_run`
- `http_server_run_opts` → `sandhi_server_run_opts`
- `_http_count_header_occurrences` → `_sandhi_server_count_header_occurrences`

**Transitional `http_*` aliases retained** through 0.9.x — every
old name is preserved as a thin wrapper that tail-calls the new
name. Existing consumers (smoke program, tests, downstream crates)
keep working unchanged. The aliases retire at 1.0.0 — the v5.7.0
fold ships `lib/sandhi.cyr` with `sandhi_server_*` only, and
consumers update their `include` line in the same release.

`sandhi_server_version()` bumped from 0.2.0 (M1 landing) to 0.9.2
(this rename's first usable form).

### `dist/sandhi.cyr` first formal bundle
`cyrius distlib` produces the standalone bundle:
- 8564 lines, 335 KB
- Concatenates every module in `cyrius.cyml [lib].modules` in
  build-order
- Header marks the `# Version: 0.9.2` and `# Generated by: cyrius
  distlib` so consumers can probe what they're including
- Stdlib references stay unresolved in the bundle (expected —
  consumer supplies stdlib via their own `[deps] stdlib` list)

This is what stdlib will vendor at v5.7.0 to produce the new
`lib/sandhi.cyr`. From here through 1.0.0, every release
regenerates the bundle so consumer-pinned bundles always reflect
the latest fixes.

### Surface freeze policy
CLAUDE.md gains a new hard-constraint line:

> Public surface frozen at 0.9.2. No new public verbs land between
> 0.9.2 and the v5.7.0 fold (1.0.0). The fold ships sandhi into
> stdlib's `lib/sandhi.cyr` permanently — every name in the public
> surface at fold-time becomes a permanent stdlib API. Bug fixes
> and internal refactors are fine; new verbs are not. If a
> consumer asks for something post-0.9.2, it lands as a 1.0.x
> stdlib patch after fold, not as 0.9.x.

This is the operational discipline that makes the clean-break
fold (per ADR 0002) safe. Anything that ships at 1.0.0 lives in
stdlib forever.

### Tests
- New `server/rename_canonical` test in `sandhi.tcyr` exercising
  the new `sandhi_server_*` names directly. The existing 25+
  tests using `http_*` names continue to pass through the alias
  layer, providing implicit regression coverage of the alias
  wrappers.

### Notes
- No new code paths or behavior changes — pure rename + alias +
  bundling + policy. Every existing test passes; only the version
  string in `test_sandhi_identity` updated to match the bumped
  `sandhi_server_version()`.
- 1.0.0 = fold event @ Cyrius v5.7.0. External gate, checked at
  the Cyrius release. From here, sandhi enters maintenance mode;
  follow-on patches ship via the Cyrius release cycle.

## [0.9.1] — 2026-04-24

**Phase 2 security sweep** — P1 hardening / defense-in-depth from
the 0.7.0 audit. **632 total assertions green** (479 sandhi + 153
h2; +17 over 0.9.0's 615). All hardening; no behavior change to
well-formed callers.

### Hardening

#### URL port overflow guard
`src/http/url.cyr` — explicit 5-digit cap on the port-parse loop.
The existing post-multiply `port > 65535` check already aborted
before the i64 multiply could wrap (port grows at most 5 digits
before exceeding 65535), but the digit-count guard is more
defensive and rejects pathological inputs (`http://h:0000000000080/`)
that any other parser might handle differently.

#### Header CRLF / NUL validation
`src/http/headers.cyr` — `sandhi_headers_add` and `_set` now
reject CR / LF in name or value. New `_sandhi_hdr_has_unsafe_byte`
helper. Without this, `sandhi_headers_set(h, "X", "v\r\nInjected:
yes")` could smuggle a new header onto the wire when the entry
serializes. Returns `0 - 1` on rejection.

#### Content-Length strict parse
`src/http/response.cyr::_sandhi_resp_parse_clen` and
`src/server/mod.cyr::http_content_length` — pure decimal digits
only (with optional leading/trailing whitespace) per RFC 7230
§3.3.2. Previously `"10, 20"` parsed as 1020 — different from
any sane parser, the CL.CL leg of the smuggling triad. Returns
`0 - 1` (response side) / `0` (server side) on malformed values;
`_sandhi_resp_frame` propagates the response error as
`SANDHI_ERR_PROTOCOL`.

#### SPKI constant-time compare
`src/tls_policy/fingerprint.cyr::sandhi_fp_eq` — replaced
`streq`'s short-circuit with a length-aware constant-time XOR
accumulator. Cert-pinning is auth-adjacent; defensive compares
should always be constant-time, full stop.

#### SSE id-with-NUL ignored
`src/http/sse.cyr` — new `_sandhi_sse_value_has_nul` helper
scans the raw value bytes (cstr operations don't see embedded
NULs) and the `id` field handler skips assignment per WHATWG
EventSource spec. An `id: a\x00b` field used to store the
attacker-controlled prefix that strlen consumers would truncate
to "a", causing reconnect-with-Last-Event-ID drift.

#### Header duplicate detection
`src/http/headers.cyr` — new `sandhi_headers_smuggle_dup`
counts `Host` / `Content-Length` / `Transfer-Encoding`
occurrences via the existing `_sandhi_hdr_ieq` case-insensitive
match. `_sandhi_resp_frame` rejects the response if any of
those three appear more than once. Server side (in `mod.cyr`)
gets parallel `_http_count_header_occurrences` +
`http_request_has_dup_smuggling_header`; the accept loop
replies 400 before user-handler dispatch. Closes CL.CL /
Host.Host / TE.TE smuggling vectors per RFC 7230 §3.3.2 + §5.4.

#### SSE re-entrance fix (the biggest of the P1s)
`src/http/sse.cyr` — parser state moved off module-scope
globals (`_sandhi_sse_cur_*`) into a 40-byte ctx struct
allocated per `sandhi_sse_parse` call. New
`_sandhi_sse_ctx_new` / `_reset` / accessors via offset
constants. `_sandhi_sse_apply_line` now takes a ctx parameter.
The previous module-scope vars made the parser non-reentrant —
a callback fired during stream dispatch that itself parsed SSE
(e.g., chained MCP-over-SSE) would clobber the outer parse's
state. With per-call ctx, nested calls are independent.

### Considered and verified — no fix needed

#### JSON escape state
The 0.7.0 audit's P2 #21 flagged `_sandhi_json_skip_object`'s
`prev_backslash` tracking as broken on `\\\"`. After tracing the
state machine through `\\\\` (escaped-backslash + escaped-quote)
+ `\\\"` (escaped-backslash + escaped-quote) + `\\` (escaped-
backslash) + `\\\\\\\\` (4 escaped-backslashes) + the closing-
quote disambiguation case, the existing logic handles every
combination correctly. Documented the trace in this CHANGELOG
entry rather than refactor for no behavior change.

### Tests added (8 in `tests/sandhi.tcyr`)

`p1/url_port_valid`, `p1/url_port_overflow`,
`p1/header_crlf_rejected`, `p1/clen_strict_comma`,
`p1/clen_strict_plus`, `p1/spki_compare`, `p1/header_dup`,
`p1/sse_reentrant`. Each exercises the precise bug class the fix
addresses.

### Notes

- `sandhi_headers_version()` bumped to 0.9.1 to mark the new
  smuggle-dup accessor.
- Server-side SSE id-NUL test deferred — synthetic byte buffer
  with embedded NUL needs an alloc-pattern that didn't fit one
  test cleanly; behavior verified by reading code + helper test
  for `_sandhi_sse_value_has_nul`.
- 0.9.2 picks up the closeout: server `http_*` →
  `sandhi_server_*` rename, surface freeze, first
  `dist/sandhi.cyr` via `cyrius distlib`, consumer pin uplift
  coordination. 1.0.0 = fold event @ Cyrius v5.7.0.

## [0.9.0] — 2026-04-24

**Phase 1 security sweep** — five P0 fixes from the 0.7.0 external
audit. Every fix has a focused regression test. **615 total
assertions green** (462 sandhi + 153 h2; +16 over 0.8.1's 599).

Minor-version bump rather than patch because two of the fixes
change observable behavior:

- Redirects across origins **now strip** `Authorization` /
  `Cookie` / `Proxy-Authorization` (curl CVE-2025-0167 / 14524
  cluster). Existing callers that relied on credentials following
  cross-origin redirects need to re-architect (per-domain auth or
  refuse-and-re-issue).
- Pinned / mTLS / custom-trust-store policies **now fail-closed**
  when enforcement isn't actually wired (which it isn't yet —
  libssl + stdlib hook blockers). Previously the silent downgrade
  to default verify gave a false sense the pinned policy was
  enforced. Use `sandhi_tls_policy_new_default()` for the previous
  best-effort behavior; that has no enforcement requirements.

The other three fixes are protocol-correctness — visible only to
malformed peers (servers + smuggling-relayed traffic). Behavior
changes only relative to the previously-too-lenient parser.

### P0 #1 — Chunked decoder hardening

`src/http/response.cyr`. `_sandhi_resp_chunk_size` returns a
`_SANDHI_RESP_CHUNK_BAD = -1` sentinel when no hex digit is present
(previously fell through with `size=0` and got treated as the
terminal chunk — silent body truncation). `_sandhi_resp_decode_chunked`
tracks `saw_terminal`; missing terminal 0-chunk → `SANDHI_ERR_PROTOCOL`.

### P0 #2 — CL + TE coexistence rejected

`src/http/response.cyr::_sandhi_resp_frame` returns `SANDHI_ERR_PROTOCOL`
when both `Content-Length` and `Transfer-Encoding: chunked` are
present. New `src/server/mod.cyr::http_request_has_cl_te_conflict`
detects the same on requests; the accept loop replies 400 before
the user handler runs. Closes the classic CL.TE / TE.CL request /
response smuggling vector per RFC 7230 §3.3.3.

### P0 #3 — Chunk-size overflow guard

`_sandhi_resp_chunk_size` rejects sizes > `_SANDHI_RESP_CHUNK_MAX
= 0x7FFFFFFF` (i31). Previously a 17-hex-char chunk-size could
overflow the signed-64-bit accumulator into a negative value that
bypassed the `off + size > blen` bounds check.

### P0 #4 — Redirect credential strip + downgrade refusal

`src/http/client.cyr::_sandhi_http_follow`. Three new helpers:
`_sandhi_url_same_authority` (scheme + host + port match),
`_sandhi_url_is_https_downgrade` (https→http detection),
`_sandhi_strip_sensitive_headers` (drops Authorization / Cookie /
Proxy-Authorization). Plus `_sandhi_streq_ci` for case-insensitive
header-name match.

On each redirect hop:
- HTTPS→HTTP downgrade refused — return the redirect response with
  `err_kind = SANDHI_ERR_TLS`, don't follow.
- Cross-authority hop strips sensitive headers from the request on
  the next hop. Per-hop semantics — bouncing back to the original
  authority restores full headers.

Private-IP / link-local SSRF guard stays opt-in for a future
option. This fix focuses on always-on credential / scheme protection.

### P0 #5 — TLS-policy fail-closed

`src/tls_policy/apply.cyr::sandhi_conn_open_with_policy`. When the
supplied policy demands enforcement (any of `pinned_hash` /
`mtls_cert` / `trust_store` set) AND
`sandhi_tls_policy_enforcement_available() == 0`, refuse the
connection — return 0 with `_sandhi_conn_last_err =
SANDHI_CONN_OPEN_TLS`. Previous silent downgrade is gone.

### Tests added (9 in `tests/sandhi.tcyr`)

`p0/chunked_complete`, `p0/chunked_no_terminal`, `p0/chunked_no_digit`,
`p0/cl_te_rejected`, `p0/chunk_overflow`, `p0/redirect_authority`,
`p0/redirect_downgrade`, `p0/redirect_strip`, `p0/tls_fail_closed`.
Each exercises the precise bug class the fix addresses.

### Notes

- Server-side P0 #2 reuses the existing `http_send_status(cfd, 400,
  ...)` helper; no new server response surface.
- The 400 dispatch happens before the user-handler call so smuggled
  requests can't slip past via custom routing logic.
- 0.9.1 picks up the P1 sweep (~7 items: SSE re-entrance, header
  dup-detect, SPKI constant-time, CL strict parse, URL port
  overflow, JSON escape state, header CRLF validation). 0.9.2 is
  closeout (server rename + surface freeze + first
  `dist/sandhi.cyr`). 1.0.0 = fold event at Cyrius v5.7.0.

## [0.8.1] — 2026-04-24

Auto-selection wiring + upstream-ask filed for the ALPN advertise
side. Strictly additive — no existing call-site behavior changes.

### Added
- **http/h2/dispatch**: `sandhi_http_request_auto(method, url,
  user_headers, body, body_len, opts)` — checks the attached pool
  for an h2 conn matching the URL's route; if found, dispatches via
  `sandhi_h2_request`; otherwise falls through to the existing
  `_sandhi_http_dispatch` (HTTP/1.1 path with all its features —
  redirects, retry, timeouts, etc.).
- **http/h2/dispatch**: convenience verbs `sandhi_http_get_auto` /
  `_head_auto` / `_post_auto` / `_put_auto` / `_patch_auto` /
  `_delete_auto`. Same signature shape as the 1.1 verbs; just
  routes through the auto-selecting dispatch.

### Limitations carried (still gated on stdlib + libssl)
- The h2 dispatch path **does not** support redirect-following or
  retry-with-backoff today. Both stay 1.1-only because no consumer
  has reported needing them on h2 yet, and they require state
  machine tweaks. Auto-selection naturally falls through to 1.1
  when redirects or retries are needed via the existing `*_opts`
  path.
- Live ALPN negotiation still doesn't fire — sandhi cannot set the
  advertise list because stdlib `tls.cyr` hides the SSL_CTX. Filed
  as `docs/issues/2026-04-24-stdlib-tls-alpn-hook.md` proposing a
  function-pointer hook variant of `tls_connect`. When the hook
  lands + libssl-pthread-deadlock clears, `sandhi_http_request_auto`
  starts auto-negotiating without consumer code change.

### Changed
- `src/main.cyr`: `sandhi_version()` → `0.8.1`.
- `src/http/h2/dispatch.cyr`: `sandhi_h2_dispatch_version()` → `0.8.1`.
- 4 expected-wire-bytes UA strings in `tests/sandhi.tcyr` bumped
  `0.8.0` → `0.8.1`.

### Notes
- No new tests in this patch. The auto-dispatch verb is a 3-line
  orchestration over pool h2 take + `sandhi_h2_request` (both
  tested in Bite 6 / 5b-c respectively) + `_sandhi_http_dispatch`
  (covered by existing sandhi.tcyr tests). Adding a dedicated
  integration test would require pulling `client.cyr` into
  `h2.tcyr`, which risks tripping the per-program fixup cap.
- 599 total assertions remain green (no regression).
- Huffman encode (currently raw-only — RFC 7541 permits this; spec
  requires servers to accept) stays deferred. Encode is wire-size
  optimization; no consumer asks for it yet.

## [0.8.0] — 2026-04-24

HTTP/2 + connection pool. Eight commit-sized "bites" landed in this
release: pool + 1.1 keep-alive (Bite 1), HPACK + Huffman decode
(Bites 2 + 2b), h2 frames (Bite 3), ALPN surface (Bite 4), h2
connection lifecycle split into request send + response decode
(Bites 5a/5b/5c), pool h2 glue (Bite 6), and the public h2 dispatch
verb (Bite 7).

**599 total test assertions** across two files (446 sandhi + 153 h2)
— up from 0.7.3's 411. The h2 protocol stack is functionally
complete (HEADERS/DATA/SETTINGS/PING/GOAWAY/RST_STREAM/CONTINUATION,
HPACK encode + decode including Huffman, full RFC 7541 Appendix
C.3.1 + C.4.1 round-trips verified).

#### Two known limitations called out

1. **Live h2 talk is blocked on libssl-pthread-deadlock**
   (`docs/issues/2026-04-24-libssl-pthread-deadlock.md`). Until that
   clears, the `sandhi_http_get` etc. public verbs continue to use
   the HTTP/1.1 path. Consumers that want h2 today open the conn
   themselves and call `sandhi_h2_request(h2c, method, url, ...)`
   directly — full lifecycle covered, just no auto-negotiation.
2. **ALPN runtime is stubbed** (`src/tls_policy/alpn.cyr` —
   `sandhi_conn_alpn_selected` always returns 0). The wire-format
   encoder is fully tested; the OpenSSL hookup
   (`SSL_CTX_set_alpn_protos` + `SSL_get0_alpn_selected`) is ~30
   lines and lands when the libssl blocker is gone. Bite 7's
   `sandhi_http_get` auto-selection wiring lands at that same
   moment, in a 0.8.1 patch.

#### What's actually new since 0.7.3

##### Connection pool + HTTP/1.1 keep-alive (Bite 1, 769 lines)
- New `src/http/pool.cyr`. Pool struct keyed by `host:port:tls` →
  vec of `idle_conn{conn, last_used_ms}`. LIFO take with stale-
  skip; FIFO eviction at `max_per_host`. Default 8 conns/route,
  90 s idle timeout (matches Go).
- New `_sandhi_http_recv_framed` parses Content-Length / chunked
  incrementally so the socket survives the request.
- `sandhi_http_options_pool(opts, pool)` — opt-in attachment.
  Caller flow unchanged; `Connection: close` is replaced with
  HTTP/1.1 default keep-alive when a pool is attached.
- Per-hop pool reuse for redirects.

##### HPACK (Bite 2, ~530 lines)
- Static table — RFC 7541 Appendix A, all 61 entries (split into
  4 helper-fn chunks to dodge Cyrius's per-fn fixup cap).
- Dynamic table with size-based tail eviction; oversized entries
  empty the table per §4.4.
- Integer encoder/decoder (§5.1, configurable prefix bits).
- String encoder/decoder (§5.2 — encode always raw; decode handles
  raw or Huffman-via-Bite-2b).
- All 5 header-field representations (§6.1–§6.3).

##### HPACK Huffman decode (Bite 2b, ~150 lines + 2570-char data blob)
- Full RFC 7541 Appendix B 257-entry code table embedded as a
  single hex blob (one fixup) and parsed at first use into a
  binary decode tree.
- Padding-rule enforcement per §5.2 (≤7 bits, all-1s, no EOS in
  payload).
- RFC C.4.1 `www.example.com` round-trips correctly.

##### HTTP/2 frame layer (Bite 3, ~280 lines)
- 32-byte frame-header struct + encode/decode honoring §4.1
  (length cap 2^24-1, stream-id reserved-bit stripped).
- Per-frame payload codecs for SETTINGS (§6.5), PING (§6.7),
  WINDOW_UPDATE (§6.9), RST_STREAM (§6.4), GOAWAY (§6.8).
- All 14 error codes (§7), all 6 SETTINGS parameters (§6.5.2),
  flag constants for END_STREAM / ACK / END_HEADERS / PADDED /
  PRIORITY.

##### ALPN surface (Bite 4, ~75 lines)
- Wire-format encoder for ProtocolNameList (RFC 7301 §3.1).
- Default `h2,http/1.1` advertise list.
- `sandhi_conn_alpn_selected` / `_is_h2` accessors (stubbed pending
  libssl).

##### h2 connection lifecycle (Bites 5a/5b/5c, ~590 lines combined)
- 5a: 80-byte conn struct (HPACK enc/dec tables, peer settings,
  stream-id counter, GOAWAY flag); frame send/recv plumbing;
  preface + SETTINGS handshake.
- 5b: HEADERS encoding via HPACK (4 pseudo-headers in spec order +
  user headers, lowercased and forbidden-list filtered per
  §8.1.2.2); HEADERS+optional-DATA frame send.
- 5c: frame loop dispatching by type and stream-id, response decode
  (HEADERS+CONTINUATION reassembly + HPACK decode, DATA accumulation
  with PADDED handling, RST_STREAM/GOAWAY surface as REMOTE error),
  returns `sandhi_response` shape.

##### Pool h2 glue (Bite 6, ~60 lines)
- New `src/http/h2/pool_glue.cyr` adds `sandhi_http_pool_take_h2` /
  `_put_h2` / `_close_h2_conns`. h2 conns are shared per route (one
  conn, many streams) — take is non-exclusive. GOAWAY conns are
  evicted on next take.

##### Public h2 dispatch verb (Bite 7, ~70 lines)
- New `src/http/h2/dispatch.cyr`'s `sandhi_h2_request(h2c, method,
  url, headers, body, body_len)` runs one full request/response
  cycle on a caller-supplied h2 conn. Returns the same
  `sandhi_response` shape as the HTTP/1.1 path.

#### Test infrastructure (Bite 2.5)

- Split `tests/sandhi.tcyr` (existing 446 assertions) and added
  `tests/h2.tcyr` (153 h2-specific assertions). The Cyrius compiler
  caps the per-program fixup table at 32768 — single-file tests
  hit the cap once HPACK landed. CI runs both.
- Filed `docs/proposals/2026-04-24-cyrius-fixup-table-cap.md` for
  the upstream-investigation question.
- Fixed `.github/workflows/ci.yml` (referenced a nonexistent
  `src/test.cyr`; CI never actually tested anything until this fix).

#### Notes / follow-ups

- The libssl-pthread-deadlock + ALPN stubs together mean the
  `sandhi_http_get` public verbs continue to use 1.1 even when h2
  is fully ready in protocol code. This is the right state to ship
  — no consumer is currently surprised by it because no consumer
  is making live HTTPS calls anyway.
- 0.8.1 will land auto-selection wiring + Huffman encode (currently
  raw-only — RFC 7541 permits this; servers must accept).
- Performance work (e.g., stream-multiplex flow-control tracking,
  HPACK encode-side static table optimization beyond pseudo-headers)
  is post-fold and only when a consumer reports a real bottleneck.

## [0.7.3] — 2026-04-24

Closes the two timeout knobs deferred from 0.7.2: `connect_ms` (non-
blocking connect + poll) and `total_ms` (monotonic-deadline threading
through every I/O phase). With both shipped, sandhi's HTTP client has
the full timeout surface — connect, read, write, and end-to-end — that
production consumers expect from a curl/reqwest-class library.

411 assertions green (+16 on the 0.7.2 baseline of 395), including
two live-network tests that fire connect against a TEST-NET-1
(192.0.2.0/24, RFC 5737) blackhole and verify the timeout returns
within budget.

### Added
- **http/conn**: `_sandhi_conn_connect_nb(fd, addr, port, timeout_ms)`
  — non-blocking connect via `O_NONBLOCK` + `connect()` (expects
  `EINPROGRESS`) + `poll(POLLOUT, timeout_ms)` + `getsockopt(SO_ERROR)`
  to distinguish connected from refused/unreachable. Restores
  blocking mode on every exit path. Local syscall constants
  `_SANDHI_SYS_POLL=7`, `_SANDHI_SYS_GETSOCKOPT=55`, `_SANDHI_F_GETFL=3`,
  `_SANDHI_F_SETFL=4`, `_SANDHI_O_NONBLOCK=2048`, `_SANDHI_EINPROGRESS=115`,
  `_SANDHI_SO_ERROR=4`, `_SANDHI_POLLOUT=4` (Linux x86_64; matches
  the existing `SYS_SETSOCKOPT=54` in stdlib `net.cyr` — aarch64
  needs a cross-cutting pass when it becomes a goal).
- **http/conn**: `sandhi_conn_open_fully_timed(addr, port, use_tls,
  sni, connect_ms, read_ms, write_ms)` — supersedes
  `sandhi_conn_open_timed` (now a 0-connect-ms wrapper). Uses
  `_sandhi_conn_connect_nb` when `connect_ms > 0`.
- **http/conn**: module-level `_sandhi_conn_last_err` + accessor
  `sandhi_conn_last_open_err()` — classifies the last open failure as
  `SANDHI_CONN_OPEN_OK` / `_CONNECT` / `_TIMEOUT` / `_TLS`. Single-
  threaded only; revisit if multi-threaded client model ever lands.
- **http/conn**: `sandhi_conn_recv_all_deadline(conn, buf, max,
  deadline_ms)` variant for `total_ms` enforcement. Loop-checks
  `clock_now_ms() >= deadline_ms` before each next-recv. SO_RCVTIMEO
  still bounds individual recv calls; the deadline is the outer
  ceiling. `sandhi_conn_recv_all` is now a `deadline_ms=0` wrapper.
- **http/client**: `sandhi_http_options_connect_ms(opts, ms)` /
  `sandhi_http_options_total_ms(opts, ms)` setters + matching
  getters. Options struct 40→56 bytes.
- **http/client**: `_sandhi_http_clamp_ms(raw_ms, deadline_ms)`
  helper — returns `raw_ms` if no deadline, the lesser of `raw_ms`
  and `(deadline - now)` if both, or `-1` sentinel if the deadline
  has elapsed. Used at every phase boundary in `_sandhi_http_do_impl`
  to bound the next operation against `total_ms`.

### Changed
- **http/client `_sandhi_http_do_impl`** computes `deadline_ms` at
  entry from `total_ms`, threads it to `_sandhi_http_exchange`, and
  uses `_sandhi_http_clamp_ms` to bound `connect_ms`. On
  `_sandhi_conn_open_fully_timed` failure, reads
  `sandhi_conn_last_open_err()` to map to `SANDHI_ERR_TIMEOUT` /
  `_TLS` / `_CONNECT` precisely (was: collapsed everything to
  CONNECT or TLS based on `use_tls`).
- **http/client `_sandhi_http_follow`** + `_sandhi_http_dispatch`
  thread the new `connect_ms` / `total_ms` through. Per-hop semantics
  for redirect chains: each hop gets its own `total_ms` budget — the
  total across all hops is bounded by `max_hops × total_ms`. If a
  consumer needs end-to-end-across-redirects, lower max_hops or
  shorten per-hop total_ms accordingly.
- **http/client `_sandhi_http_exchange`** gains a `deadline_ms` param;
  checks it at entry and uses the new
  `sandhi_conn_recv_all_deadline` for the body read.
- **http/stream `sandhi_http_stream_opts`** computes the same
  deadline + clamp + open-with-classification flow as the client.
  Body-loop checks `deadline_ms` before each next-recv — long-lived
  SSE streams now honor `total_ms` as an overall lifetime ceiling
  rather than a per-event timeout.
- **http/client / conn / stream**: `*_version()` strings → 0.7.3.
- **src/main.cyr**: `sandhi_version()` → 0.7.3.
- **tests**: bumped 4 expected-wire-bytes UA strings 0.7.2 → 0.7.3.

### Tests
- New: options coverage for `connect_ms` / `total_ms` defaults +
  mutators (4 new assertions in defaults + 2 in mutators).
- New: `_sandhi_http_clamp_ms` unit coverage — no-deadline / future-
  deadline / elapsed (~6 assertions across 3 cases).
- New: live-network connect_ms blackhole test against TEST-NET-1
  192.0.2.1:80 with 200 ms timeout, asserts `SANDHI_ERR_TIMEOUT`
  raised within a 5 s budget.
- New: live-network total_ms blackhole — same target, no connect_ms,
  total_ms=300 ms; verifies the deadline clamp closes the connect
  phase even when connect_ms isn't set explicitly.

### Notes
- Per-hop total_ms semantics are documented in the redirect-follower
  comment. End-to-end-across-redirects could be added later as a
  separate option (`overall_ms`) if a consumer asks; the shape is
  one extra field + threading the deadline across hops instead of
  recomputing.
- The non-blocking connect helper restores the fd to blocking mode
  before returning so subsequent recv/send don't get EAGAIN'd
  unexpectedly. SO_RCVTIMEO/SO_SNDTIMEO still apply post-connect.
- `_sandhi_conn_last_err` is module-level state. Today's callers
  (single-threaded HTTP client + stream) read it immediately after
  the open call returns 0, so there's no race window. A
  multi-threaded client would need this lifted to a per-call ctx;
  flagged for the 0.8.0 connection-pool work where multiple opens
  may interleave.

## [0.7.2] — 2026-04-24

Reliability + observability patch. Per-phase timeouts, retry wrappers
for idempotent methods, DNS hardening (TXID randomization + answer-
name verification + compression-pointer loop-guard), AAAA resolver
primitive, opt-in sakshi tracing, server-side idle-timeout. All
composed on stdlib (`syscalls` / `net` / `sakshi` / `chrono`); no
new external dependencies, no FFI, no stdlib patches required.

Pulled in four P1 security items while we were in `net/resolve.cyr`
(TXID randomness, answer-name match, compression-loop guard, source-
port leveraged implicitly via kernel ephemeral-port assignment). These
were on the 0.9.x P1 list; landing them together with the reliability
work is cheaper than a second read of the same file.

395 assertions green (+61 on the 0.7.1 baseline of 334).

### Added
- **http/client**: `sandhi_http_options_read_ms(opts, ms)` /
  `sandhi_http_options_write_ms(opts, ms)` setters + matching getters.
  Wired via direct `SYS_SETSOCKOPT` (`SO_RCVTIMEO=20` / `SO_SNDTIMEO=21`
  defined locally; stdlib `net.cyr` exposes the syscall + `SOL_SOCKET`
  but not the per-direction constants). Options struct 24→40 bytes.
  `SANDHI_ERR_TIMEOUT` (defined but never raised through 0.7.1) now
  fires when the SO_*TIMEO kernel deadline elapses.
- **http/conn**: `sandhi_conn_open_timed(addr, port, use_tls, sni,
  read_ms, write_ms)` variant. `sandhi_conn_open(...)` remains as a
  0-timeout wrapper. `sandhi_conn_send` / `_recv` / `_send_all` /
  `_recv_all` now return `0 - _SANDHI_EAGAIN` (= -11) on kernel
  timeout, letting callers distinguish timeout from other errors.
- **http/retry** (new `src/http/retry.cyr`): `sandhi_retry_new()` +
  `sandhi_retry_max_attempts(r, n)` / `_initial_backoff_ms(r, ms)` /
  `_max_backoff_ms(r, ms)`. Public verbs `sandhi_http_get_retry` /
  `_head_retry` / `_put_retry` / `_delete_retry` for idempotent
  methods only — POST/PATCH retry stays explicit. Retries on
  `CONNECT` / `TIMEOUT` / `DISCOVERY` / 5xx; not on 4xx / `PARSE` /
  `TLS` / `PROTOCOL`. Exponential backoff (2×) capped at max. Defaults:
  3 attempts, initial 50 ms, max 2000 ms. Sleeps via `sleep_ms` from
  stdlib `chrono`.
- **net/resolve**: `sandhi_resolve_ipv6(host)` — AAAA resolver
  returning a 16-byte net-byte-order buffer (or 0 on failure). Shares
  the hardened parse path (TXID echo + answer-name match). Client-side
  v6 connect integration deferred (no consumer has asked) — callers
  that need v6 dialing today use `sandhi_resolve_ipv6` + a future
  `sandhi_conn_open_v6_timed(...)` verb when it lands.
- **net/resolve hardening**: random 16-bit TXID per query via
  `/dev/urandom` (closes the Kaminsky cache-poisoning window). New
  `_sandhi_resolve_name_eq(buf, blen, off_a, off_b)` follows wire-
  format names with compression pointers, case-insensitive per RFC
  1035 §2.3.3, capped at 32 hops per name (`_SANDHI_RESOLVE_MAX_PTR_HOPS`).
  `_sandhi_resolve_parse_response` now verifies TXID echo + answer
  name matches question name — RRs for other hosts are scanned past,
  not trusted. Response qdcount forced to 1 (we only ever send 1
  question; anything else is malformed). All checks in one patch
  rather than spread across 0.9.x; the review finding is closed.
- **obs/trace** (new `src/obs/trace.cyr`): thin opt-in wrapper around
  stdlib sakshi's span API. `sandhi_trace_enable(on)` gates emission
  (default off — silent). `sandhi_trace_begin(name)` / `_end()` wrap
  the three boundary calls: `_sandhi_http_do` emits `sandhi.http`,
  `sandhi_resolve_ipv4` / `_ipv6` emit `sandhi.dns.v4` / `.v6`,
  `sandhi_rpc_call` / `_with_headers` emit `sandhi.rpc`. Nesting
  depth works as expected — the HTTP span appears inside the RPC span
  naturally. Attribute support deferred until sakshi grows span-attrs.
- **server**: `sandhi_server_options_new()` + `_idle_ms(opts, ms)` /
  `_max_conns(opts, n)` + getters. New `http_server_run_opts(addr,
  port, handler_fp, ctx, opts)` applies `SO_RCVTIMEO` to each accepted
  connection (slowloris guard; default 30 000 ms matches Go
  `net/http.Server.IdleTimeout`). `http_server_run(...)` remains as a
  0-opts wrapper. `max_conns` accepted but **not enforced** in 0.7.2 —
  server is single-thread accept/serve; concurrent model lands with
  0.8.0's thread-pool or epoll work.

### Changed
- **http/client** redirect follower + dispatch thread `read_ms` /
  `write_ms` through. `_sandhi_http_do`, `_sandhi_http_exchange`,
  and `_sandhi_http_follow` grew the two new parameters.
- **http/stream**: opts-aware variant honors `read_ms` / `write_ms`
  on the streaming connection. Read-loop + body-loop now map
  `0 - _SANDHI_EAGAIN` to `SANDHI_ERR_TIMEOUT` (was `SANDHI_ERR_CONNECT`
  collapse).
- **net/resolve**: `_sandhi_resolve_parse_response(buf, blen, expected_id)`
  signature changed — third parameter required. Callers inside the
  module + the synthetic-parse test updated.
- **src/main.cyr**: `sandhi_version()` → `0.7.2`.
- **cyrius.cyml `[lib].modules`**: added `src/obs/trace.cyr` (right
  after `error.cyr` — earliest, so all downstream modules can call
  into it) and `src/http/retry.cyr` (after `client.cyr`, before
  `sse.cyr`).

### Deferred from 0.7.2 at planning time
- **connect_ms** option + non-blocking connect path — requires either
  local syscall-number constants for `SYS_POLL` / `SYS_GETSOCKOPT`
  or a stdlib ask. Scheduled for 0.7.3.
- **total_ms** option — needs monotonic-deadline threading through
  every I/O phase. 0.7.3 alongside connect_ms.
- **Happy Eyeballs (RFC 6555)** — parallel v4+v6 connect race. Post-v1.
- **Connection pool / keep-alive** — shifted to 0.8.0 alongside HTTP/2
  since h2 multiplexing changes the pool checkout shape. Roadmap
  0.7.2 entry updated with rationale.
- **Client-side IPv6 connect path** (`sandhi_conn_open_v6_timed`) —
  resolver shipped; connect verb awaits a consumer ask.
- **Server concurrent connections** (`max_conns` enforcement) — 0.8.0.

### Notes
- No live-network tests added for timeout / retry — both require a
  blackhole fixture. Unit tests cover options getters/setters,
  retry-should-retry decision logic, and the EAGAIN-on-socket code
  path via synthetic response structs.
- sakshi is always-compiled-in (it's a stdlib dep anyway); the trace
  layer just gates emission. Zero runtime cost when disabled — every
  `sandhi_trace_begin`/`_end` short-circuits on the `_sandhi_trace_enabled`
  check before touching sakshi.
- DNS hardening bumps parse cost marginally (extra name-walk per
  answer RR). For typical 1-answer responses the overhead is <1 μs;
  CNAME-chain responses scale linearly with chain length but those
  are rare in the A-record path.

## [0.7.1] — 2026-04-24

Quick-wins patch. No behavior change for existing callers; new default
request headers + new response / options fields. Motivated by the 0.7.0
external security + gaps review (`docs/development/review-2026-04-24.md`
planning context captured in `roadmap.md` 0.7.1 entry).

### Added
- **http/client**: default `User-Agent: sandhi/<version>` and
  `Accept-Encoding: identity` request headers. Both are only emitted
  when the caller hasn't set their own — preserves override semantics.
  Explicit `identity` guards against servers that would otherwise
  return `Content-Encoding: gzip` sandhi cannot decode.
- **http/client**: `sandhi_http_options_max_response_bytes(opts, n)` +
  `sandhi_http_options_bytes(opts)`. Caps the buffered client's scratch
  buffer (previously a hard-coded 256 KB that silently truncated larger
  responses). Default unchanged at 262144.
- **http/stream**: `sandhi_http_stream_opts(url, method, headers, body,
  body_len, cb, ctx, opts)` — opts-aware variant honoring
  `max_response_bytes` for the header drain, body accumulator, and
  chunked-decode output buffer. `sandhi_http_stream(...)` unchanged —
  now a wrapper delegating with opts=0.
- **http/response**: `err_message` slot (cstr, +40 offset; struct size
  48) + `sandhi_http_err_message(r)` accessor + `_sandhi_resp_err_msg`
  private constructor. Reserved for the 0.8.x security pass — today's
  parser still populates only `err_kind`. ABI-breaking now so the
  security pass doesn't break it later.

### Changed
- **src/main.cyr** docstring corrected. Previously claimed the client
  shipped keepalive + conn pooling (0.7.2 roadmap items) and that the
  server module added routing + middleware (deferred). Now accurate.
- **src/main.cyr** `sandhi_version()` → `0.7.1`; per-submodule
  `*_version()` pointers aligned.

### Fixed
- **CI workflow**: `.github/workflows/ci.yml` gained an `on:
  workflow_call:` trigger. The 0.7.0 tag release failed because
  `release.yml` called `ci.yml` as a reusable workflow but `ci.yml`
  declared only `push` / `pull_request` triggers. Fix ships in 0.7.1
  for future release-tag workflows; the 0.7.0 release stands without
  a build-artifact upload.

### Notes
- The `User-Agent` string embeds `sandhi_version()` dynamically so it
  stays current across future patch bumps with no extra churn.
- No test regressions — all 333 existing assertions remain valid.
- New security-review surface findings are scoped to later releases
  (0.8.x P0 sweep, 0.9.x P1 + closeout) per `roadmap.md`.

## [0.7.0] — 2026-04-24

M3.5 close — SSE streaming + incremental chunked decode. Also carries the deps-stdlib audit + toolchain bump that unstuck the HTTPS investigation. 333 assertions green (+42 for sse + stream).

### Added
- **http/sse** (`src/http/sse.cyr`): WHATWG SSE/EventSource parser. Event struct `{name, data, id, retry_ms}` + `sandhi_sse_parse(buf, blen, remaining_out) -> vec<event>`. Handles multi-line `data:` concatenation (lines joined with `\n`), comment skipping (`: keepalive`), CRLF / LF / CR line endings, default event name `"message"`, proper field reset between events, empty-data-field dispatch.
- **http/stream** (`src/http/stream.cyr`): streaming HTTP dispatcher. `sandhi_http_stream(url, method, headers, body, body_len, cb, ctx)` sends the request, drains response headers, then feeds body bytes through an incremental chunked decoder (state-machine, not the buffer-the-whole-thing decoder in response.cyr) and into the SSE parser. Callback fires once per event; returning 0 stops the stream cleanly. Returns a stream-result struct `{http_status, events_dispatched, err_kind, stopped_by_cb}`.
- **rpc/mcp**: `sandhi_rpc_mcp_stream(endpoint, method, params, cb, ctx)` — JSON-RPC envelope build + SSE response streaming. Useful for MCP servers that stream tools/progress or resources/change notifications.

### Fixed
- **`cyrius.cyml [deps.stdlib]`** — added `mmap`, `dynlib`, `fdlopen`, `bigint`, `freelist`. These were transitive requirements of `tls` / `sigil` that sandhi's main manifest never listed, so `cyrius build` (non-strict default) patched undef-fn call-sites with a placeholder disp32 that silently looped back into `_cyrius_init` at runtime. All sandhi builds since scaffold had this latent issue — surfaced only when M2 HTTPS exercised `tls_connect`. Root-cause postmortem at `docs/issues/archive/2026-04-24-fdlopen-getaddrinfo-blocked.md` (closed at cyrius v5.6.29-1; cyrius shipped a `ud2` fixup so future missing-includes SIGILL instead of looping).

### Changed
- **Toolchain pin** — `cyrius.cyml [package].cyrius` bumped from `5.6.22` to `5.6.30` (via 5.6.29-1). Gains: the `_tls_init` bootstrap sequence (`dynlib_bootstrap_cpu_features/tls/stack_end` before `dynlib_open`) + the undef-fn `ud2` safety net (5.6.29-1) + stale-comment cleanup in `fdlopen.cyr` (5.6.30, doc-only). Residual HTTPS blocker is now at the libssl layer, not the cyrius layer — tracked in `docs/issues/2026-04-24-libssl-pthread-deadlock.md`.
- **cyrius.cyml `[lib].modules`**: http/sse + http/stream added in order (sse first — stream composes on top).
- **Source-comment retro** — `src/http/response.cyr` + `src/http/client.cyr` notes about "Cyrius 5.6.22 stack-slot aliasing" re-framed: the symptom was almost certainly the same undef-fn silent-stomp as the HTTPS loop. Kept the small-function shape because it reads better; dropped the "compiler quirk" framing.
- **src/main.cyr**: `sandhi_version()` → 0.7.0.

### Notes
- SSE works over plain HTTP (verified via unit tests against synthetic byte streams for parser correctness + chunked-decode roundtrip). Live HTTPS SSE waits on the libssl-pthread-deadlock blocker — same block as every other HTTPS path.
- No automatic reconnect on SSE disconnect per the spec's `retry:` field — callers handle it by re-calling `sandhi_http_stream`. Can add an opt-in reconnect wrapper when a consumer asks.
- The `_sandhi_sse_cur_*` dispatcher state lives at module scope because Cyrius has no closures and threading it through the loop via out-params gets unreadable. Parser is single-threaded by design — SSE consumers should drive from one thread.

## [0.6.0] — 2026-04-24

M5 close. TLS-policy surface — SPKI cert pinning, mTLS client certs, custom trust store, policy composition. Surface fully shipped + unit-tested; runtime enforcement stubbed pending the stdlib TLS-init fix. 291 assertions green (+41 for tls_policy).

### Added
- **tls_policy/policy** (`src/tls_policy/policy.cyr`): policy struct `{flags, pinned_spki_hex, mtls_cert, mtls_key, trust_store_path}` + constructors (`new_default` / `new_pinned` / `new_mtls` / `new_trust_store`) + `combine` (additive, right-wins on field conflict, null-safe). Flags are a bitmask (`PINNED | MTLS | CUSTOM_TRUST`) so composition just ORs them together.
- **tls_policy/fingerprint** (`src/tls_policy/fingerprint.cyr`): SPKI hash format helpers. `sandhi_fp_normalize` (strip `:`/space/tab + lowercase), `sandhi_fp_eq` (null-safe case + delimiter-insensitive compare), `sandhi_fp_byte_length` (returns 32 for SHA-256, 20 for SHA-1), `sandhi_fp_encode_bytes` (raw → hex). Accepts all the common SPKI string shapes callers will plausibly hand us.
- **tls_policy/apply** (`src/tls_policy/apply.cyr`): `sandhi_conn_open_with_policy(addr, port, use_tls, sni_host, policy)` — public surface ready, enforcement stubbed. Delegates to `sandhi_conn_open` today while reading policy fields so the call-site shape is stable. `sandhi_tls_policy_enforcement_available() == 0` signals stub state; callers requiring hard enforcement can refuse to run.

### Changed
- **tls_policy/mod.cyr**: scaffold → real dialect-index with a complete usage example and the "enforcement pending" pointer to the issues doc.
- **cyrius.cyml `[lib].modules`**: tls_policy modules moved after http/client so `apply.cyr` can reference `sandhi_conn_open`. Composition order now foundation → http/net → tls_policy → rpc → discovery → server → main.
- **src/main.cyr**: `sandhi_version()` → 0.6.0.

### Deferred with explicit path forward
- **Live enforcement** — the TODO list in `apply.cyr` enumerates exactly the OpenSSL calls needed (`SSL_CTX_load_verify_locations`, `SSL_CTX_use_certificate_file`, `SSL_CTX_use_PrivateKey_file`, `SSL_get_peer_certificate`, `X509_get_pubkey`, `i2d_PUBKEY`). When stdlib TLS-init stabilizes (issue doc `docs/issues/archive/2026-04-24-fdlopen-getaddrinfo-blocked.md` — closed post-release at v5.6.29-1; follow-on blocker now tracked at `docs/issues/2026-04-24-libssl-pthread-deadlock.md`), wiring these is a ~50-line follow-up with no API shape change.
- **SPKI extraction from peer certificate** — same gate. `sandhi_fp_encode_bytes` already handles the output-side formatting, so the fill-in is: resolve the two additional OpenSSL symbols, call them, hash with `sha256_hex`, compare via `sandhi_fp_eq`.

## [0.5.0] — 2026-04-24

M4 close. Service discovery — daimon-backed resolver, chain-resolver with fallthrough, mDNS interface stub, register/deregister. 250 assertions green (+35 for discovery).

### Added
- **discovery/service** (`src/discovery/service.cyr`): service struct `{name, host, port, ipv4}` + resolver struct `{lookup_fn, ctx}` + `sandhi_resolver_lookup(r, name)` dispatcher. The type vocabulary every resolver shares.
- **discovery/chain** (`src/discovery/chain.cyr`): `sandhi_discovery_chain_new` / `_add` / `_count` / `_resolve` / `_as_resolver`. Iterates resolvers in insertion order, returns first non-null hit. Supports nesting a chain as a resolver inside another chain.
- **discovery/daimon** (`src/discovery/daimon.cyr`): HTTP-backed resolver against daimon's registry. Contract documented inline (`GET /services/{name}` → `{"host","port","address"?}`). Missing daimon = miss = chain fallthrough; no crash on outage.
- **discovery/local** (`src/discovery/local.cyr`): **mDNS interface only** — resolver struct constructs cleanly and integrates with the chain, but lookup always misses today. Reason documented: stdlib `net.cyr` doesn't expose the multicast-UDP socket primitives (`IP_ADD_MEMBERSHIP`, `IP_MULTICAST_TTL`) needed for the 224.0.0.251:5353 query path. `sandhi_discovery_local_available() == 0` signals the stub state. Real impl lands when `net.cyr` gains multicast helpers or a consumer asks.
- **discovery/register** (`src/discovery/register.cyr`): `sandhi_discovery_register(base, name, host, port)` + `_deregister(base, name)`. Daimon-backed publish/withdraw; mDNS publishing deferred with the local resolver.

### Changed
- **discovery/mod.cyr**: scaffold → real dialect-index comment with typical consumer usage + `sandhi_discovery_version() → "0.5.0"`.
- **cyrius.cyml `[lib].modules`**: discovery submodules added in dependency order (service → chain → daimon → local → register → mod).
- **src/main.cyr**: `sandhi_version()` → 0.5.0.

### Deferred (documented in code + roadmap)
- **mDNS lookup**. Stub resolver shipped today; real impl blocked on multicast primitives in stdlib `net.cyr`.
- **mDNS publishing** (continuous responder loop). Not in scope until multicast + thread-lifecycle story firms up.

## [0.4.0] — 2026-04-24

M3 close. JSON-RPC dialect layer — WebDriver, Appium, MCP-over-HTTP. 215 assertions green.

### Added
- **rpc/json** (`src/rpc/json.cyr`): nested JSON builder + dotted-path extractor. `sandhi_json_obj_new` / `add_string` / `add_int` / `add_bool` / `add_null` / `add_object` / `add_raw` / `escape` / `build`; `sandhi_json_get_string` / `get_int` / `has_path` with `value.sessionId`-style dotted paths. stdlib json.cyr is flat-only, so sandhi owns this surface for RPC use.
- **rpc/dispatch** (`src/rpc/dispatch.cyr`): JSON-over-HTTP transport with dialect-aware error envelope extraction. `sandhi_rpc_call(url, http_method, body_json, dialect)` returns a unified rpc-response (http_status + body + err_kind + err_message). Dialects: `GENERIC`, `WEBDRIVER` (W3C `value.error`/`value.message`), `JSONRPC` (`error.code`/`error.message`).
- **rpc/webdriver** (`src/rpc/webdriver.cyr`): W3C WebDriver dialect. Session lifecycle (`new_session` / `delete_session`), navigation (`navigate_to` / `get_url` / `get_title`), element interaction (`find_element` / `element_click` / `element_text` / `element_attribute` / `element_send_keys`), JS execution (`execute_script`), status probe (`status`). W3C element-reference key (`element-6066-11e4-a52e-4f735466cecf`) + pre-W3C `ELEMENT` fallback in `sandhi_wd_extract_element_id`.
- **rpc/appium** (`src/rpc/appium.cyr`): Appium extensions on top of WebDriver — `new_session` with `appium:automationName` capability, `set_context` / `get_contexts` / `current_context`, app lifecycle (`install_app` / `remove_app` / `activate_app` / `terminate_app`), `mobile_exec` / `source` / `screenshot`.
- **rpc/mcp** (`src/rpc/mcp.cyr`): MCP-over-HTTP transport. JSON-RPC 2.0 envelope build with monotonic per-process request IDs. **Transport only** per ADR 0001 — tool discovery / prompt schemas / sampling semantics stay in bote + t-ron.

### Changed
- **rpc/mod.cyr**: scaffold replaced with a real dialect-index comment + `sandhi_rpc_version() → "0.4.0"`.
- **cyrius.cyml `[lib].modules`**: new ordering routes `rpc/json` → `rpc/dispatch` → each dialect → `rpc/mod`.
- **src/main.cyr**: `sandhi_version()` → 0.4.0.

### Deferred
- **SSE / streaming response** for long-lived RPC calls. Roadmap M3 listed this but chunked framing is already handled in `src/http/response.cyr`; SSE-as-iterator is a callback/async shape that no current consumer needs. Lands as M3.5 when a consumer asks.

## [0.3.0] — 2026-04-24

M2 close. Full HTTP client surface — POST/PUT/DELETE/PATCH/HEAD/GET over HTTP and HTTPS, custom headers, chunked decoding, opt-in redirect following, native DNS resolver. 173 assertions green; live HTTP round-trip to `example.com` verified end-to-end via `programs/http-probe.cyr`.

### Added
- **http/headers** (`src/http/headers.cyr`): real key-value store — `sandhi_headers_new` / `set` / `add` / `get` / `remove` / `has` / `count` / `name_at` / `value_at` / `serialize` / `parse`. Case-insensitive lookup, multi-value support (Set-Cookie etc.), wire-format CRLF serialization.
- **http/url** (`src/http/url.cyr`): URL parser for `http://` and `https://` — returns 40-byte struct with scheme, host, port, path, query. CRLF-injection hardening from the stdlib http.cyr pattern. Default ports inferred (80 / 443).
- **http/conn** (`src/http/conn.cyr`): tagged `{kind, fd, tls_ctx}` connection abstraction. `sandhi_conn_open` wraps plain TCP via net.cyr or TLS via tls.cyr; unified `_send` / `_send_all` / `_recv` / `_recv_all` / `_close`.
- **http/response** (`src/http/response.cyr`): response parser handling Content-Length, Transfer-Encoding: chunked, and connection-close framings. Response struct `{status, body_ptr, body_len, headers, err_kind}`.
- **http/client** (`src/http/client.cyr`): `sandhi_http_get` / `post` / `put` / `delete` / `patch` / `head`. Request builder with HTTP/1.1 request line, Host header, auto Content-Length for body-bearing methods, `Connection: close`. Opt-in redirect following via `sandhi_http_options_new` + `_opts` variants (RFC 7231 §6.4 method rewrite: 303 → GET, 301/302/307/308 preserve). Absolute + relative Location resolution.
- **net/resolve** (`src/net/resolve.cyr`): native UDP DNS resolver. RFC 1035 query build + response parse, `/etc/resolv.conf` nameserver discovery with 8.8.8.8 fallback, A-records only, Linux-first. Includes `sandhi_net_parse_ipv4` for numeric literals. Written because `fdlopen_getaddrinfo` is blocked at 5.6.22 (tracked in `docs/issues/archive/2026-04-24-fdlopen-getaddrinfo-blocked.md`).
- **programs/dns-probe.cyr** + **programs/http-probe.cyr**: ad-hoc live-probe tools (not part of test suite; require network).

### Changed
- **programs/smoke.cyr**: include list expanded for the new http/* + net/* modules.
- **cyrius.cyml `[lib].modules`**: new order enforces the dependency chain (headers → url → conn → response → resolve → client).
- **src/main.cyr**: `sandhi_version()` bumped to 0.3.0.

### Known issues
- **HTTPS runtime via `lib/tls.cyr` is unstable.** Compilation is clean and `tls_policy` surface is intact, but live HTTPS round-trips trigger a re-entrant-execution symptom (`programs/http-probe.cyr https://...` prints "GET ..." hundreds of times before being killed). Candidate cause: `_tls_init` calls `dynlib_open` without the `dynlib_bootstrap_*` sequence that `lib/dynlib.cyr` documents as required for libc-dependent sidecars. Logged in `docs/issues/archive/2026-04-24-fdlopen-getaddrinfo-blocked.md` (P8 entry). Plain HTTP works end-to-end against hostname and IP-literal URLs.
- **Stack-slot aliasing on crowded frames.** Cyrius 5.6.22 silently zeroes a caller's local after a function call if the caller has ~15+ locals. Worked around by keeping individual sandhi functions below that threshold (see `src/http/response.cyr` comment). Logged in the same issue file.

## [0.2.0] — 2026-04-24

### Added
- **server**: lift-and-shift of `lib/http_server.cyr` into `src/server/mod.cyr`. Status codes, request parsing (`http_get_method` / `http_get_path` / `http_find_header` / `http_content_length`), path + query helpers (`http_path_only` / `http_url_decode` / `http_get_param` / `http_path_segment`), response builders (`http_send_status` / `http_send_response` / `http_send_204`), chunked / SSE (`http_send_chunked_start` / `http_send_chunk` / `http_send_chunked_end`), request reader (`http_recv_request`), and accept-loop (`http_server_run`) — all moved verbatim from the interim stdlib file. No behavior change.
- **tests**: pure-helper unit tests exercising the migrated server symbols (url decoding, path segmentation, query param extraction, request parsing) — 28 assertions green.
- **smoke**: `programs/smoke.cyr` now exercises `http_url_decode` so the linker actually pulls the migrated code in.

### Changed
- **cyrius.cyml**: `http_server` removed from `[deps.stdlib]`; sandhi is now self-sufficient for the HTTP server surface. Stdlib-side stays unchanged through the 5.6.x window and is resolved in one event at Cyrius v5.7.0 per [ADR 0002](docs/adr/0002-clean-break-fold-at-cyrius-v5-7-0.md) — `lib/http_server.cyr` is deleted and `lib/sandhi.cyr` is added as a clean-break fold. 5.6.YY releases carry a deprecation warning on include.

### Decisions
- **[ADR 0002](docs/adr/0002-clean-break-fold-at-cyrius-v5-7-0.md) — Clean-break fold at Cyrius v5.7.0.** Supersedes the alias-window migration plan from ADR 0001 / roadmap M1 / M6. One event at v5.7.0 instead of a two-copy window; 5.6.YY deprecation warning as the notice period.

## [0.1.0]

### Added
- Initial project scaffold
