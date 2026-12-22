# Sixteen stdlib gaps the 1.14.1 audit could not close from sandhi's side — routed upstream (1.14.1)

**Status:** ✅ **CLOSED at sandhi 1.14.11** (cyrius 6.8.0). All sixteen shipped in cyrius 6.7.19 – 6.7.22;
*Outcome*, below, says what sandhi did with each. Two limits are left, neither an ask here: a TLS write's
`write_ms` under `total_ms` waits on a defect in cyrius's idle timeout (roadmap, *Blocked on another
repo*), and one half of ask 4 stays untestable.
Every ask was its own issue in cyrius's `docs/development/issues/` (filed 2026-12-08, now in its
`archived/`), named under each item; ask 15 joined pravash's `chan_free` issue. All are core stdlib
(`lib/net`, `sync`, `freelist`, `vec`, `thread_local`, `tls_native_conn`, `alloc`, `hashmap`, `async`,
`thread`). Found 2026-12-07 by the 1.14.1 P(-1) audit, against cyrius **6.7.18**.
**Affects:** sandhi as vendored into stdlib (`lib/sandhi.cyr`), and so every consumer of it.
**Severity:** Low to medium. Asks 1–14 each had a sandhi-side mitigation in 1.14.1, and ask 15
one in 1.14.7. The items below are as filed.

## Outcome (sandhi 1.14.11 on cyrius 6.8.0)

| Ask | cyrius | sandhi 1.14.11 |
|---|---|---|
| 1. DNS deadline on Windows | 6.7.22 `net_resolve_ipv4_ms` | **Adopted.** `total_ms` bounds the lookup there (310 ms for a 300 ms deadline on Windows 11, 1.3 to 3 s before); without one nothing changes. |
| 2. Public scanners, IPv6 parser, scopes | 6.7.22 `net_nameserver_ipv4` / `_ipv6`, `net_hosts_ipv4`, `net_is_localhost`, `net_parse_ipv6`, `net_connect_nb6_scoped` | **Adopted.** sandhi's IPv6 parser, its IPv6 scan and the two private calls are gone; a nameserver with a zone is asked on its interface. |
| 3. Timed lock | 6.7.21 `mutex_timedlock` | **Adopted.** An exchange with a deadline waits in the conn's lock instead of polling; the admission ticket stays, as the pool's retire and spare paths read it. |
| 4. Failure injection | 6.7.21 `fl_fail_after` | **Adopted** for S5-19(b)'s row (`tests/h2.tcyr`). The table's vectors grow on `default_alloc()`, whose refusal still cannot be injected, so that half has no row. |
| 5. Atomic `thread_local_alloc` | 6.7.19 | **No change.** sandhi's once-claim stays: it publishes one slot per process, whatever the allocator does. |
| 6. TLS idle timeout, `tls_pending` | 6.7.22 | **Adopted** for client reads and the handshake (`read_ms` under `total_ms`), the server's records and handshake (`idle_ms`) and the pool's put-back. **Not for client writes:** on 6.8.0 the idle timeout ends a write whose peer is reading, because its wait for POLLOUT needs a third of the send buffer free (reported to cyrius). |
| 7. `sock_bind` allocates | 6.7.21 | **Nothing to change.** `tests/server.tcyr` holds a pooled start to 32 B of heap (it was 256). |
| 8. An arena that gives memory back | 6.7.22, in part | **Not adopted.** `arena_free` hands an arena's chunks to the next of its capacity but keeps about 57 – 96 B per arena made and freed; sandhi's idle-arena list and the daimon scratch allocator keep nothing per start or lookup. |
| 9. Timeout getters; a timeout apart from a dead socket | 6.7.21 | **Adopted.** sandhi no longer guesses a native TLS failure's kind by elapsed time, `sandhi_conn_send_all` / `_recv_all` bound an interrupted call by the socket's own timeout, and a manual h2 verb on a caller's TLS conn reads TIMEOUT. |
| 10. EINTR in native TLS and the nb connect | 6.7.19 | **Nothing to change.** The rows that pinned the old limit are corrected. |
| 11. The stored key; a walk with a context | 6.7.21 `map_get_key`, `map_iter_ctx` | **Adopted** `map_get_key`. The pool's three walks stay on `map_entries` / `map_cap`: they stop part way, resume by slot or delete as they go, which `map_iter_ctx` does not do. |
| 12. The alert behind a failed write | 6.7.22 | **Nothing to change.** A client-certificate refusal behind a reset reads TLS (a row in `tests/client.tcyr`); Windows drops the alert, so it stays CONNECT there. |
| 13. A park with a deadline | 6.7.21 `async_wait_fd_ms` | **Adopted.** `run_async` parks each connection's request read and drain, so a slow client holds its own connection (S2-06). agnos has no park and serves one at a time. |
| 14. A public `sendto` | 6.7.21 `sock_sendto` | **Adopted.** The default mDNS lookup is a one-shot query on Windows too. |
| 15. `chan_free` | 6.7.22 | **Adopted.** A pooled start keeps nothing. |
| 16. A detached macOS thread | 6.7.22 | **Nothing to change.** |

sandhi composes the stdlib's primitives and does not fork them (CLAUDE.md, *Compose, don't
reimplement*). These came up where the right fix is a stdlib verb. They are filed together
because one cyrius slot can take them; each is independent. (Five came from the audit, seven from
the review of its repairs, and two more, added 2026-12-08 during 1.14.6: the thirteenth from the
work on audit finding S2-06, the fourteenth from the mDNS one-shot query. The fifteenth and
sixteenth came from freeing a pooled server's per-start records in 1.14.7.)

## 1. A DNS lookup that takes a deadline on Windows (`lib/net.cyr`)

**Filed:** `cyrius/docs/development/issues/2026-12-08-net-resolve-ipv4-takes-no-deadline-on-windows.md` (2026-12-08).

On Windows `net_resolve_ipv4` is the system resolver (`getaddrinfo`, lib/net.cyr:1550), which takes
no timeout. sandhi checks `total_ms` before the lookup but cannot bound it, so a request's
`total_ms` does not cover DNS on Windows (audit S4-25). Linux and macOS lookups are sandhi's own
UDP exchange, bounded since 1.14.0.

**Ask:** a lookup with a deadline on Windows (`GetAddrInfoExW` with a timeout, or the stdlib's own
UDP exchange there too). sandhi then passes its deadline through.
**sandhi meanwhile:** documented on `_sandhi_client_resolve_dl_a` and
`_sandhi_resolve_ipv4_query_tmo_a`.

## 2. `net_conf_scan` / `net_is_localhost` public, and an IPv6 text parser (`lib/net.cyr`)

**Filed:** `cyrius/docs/development/issues/2026-12-08-net-conf-scan-and-is-localhost-are-private-no-ipv6-parser.md` (2026-12-08).

sandhi 1.14.1 answers `localhost`, `*.localhost` and `/etc/hosts` IPv4 entries without DNS, and
reads the first IPv4 nameserver of `/etc/resolv.conf`, by calling the stdlib's **private**
`_net_is_localhost` (lib/net.cyr:1268) and `_net_conf_scan` (lib/net.cyr:1326) rather than copying
them. A private name can change without notice. lib/net.cyr has no IPv6 text-form parser, so
sandhi carries a small one (`_sandhi_net_parse_ipv6`, src/net/resolve.cyr) for IPv6 literal URLs.

`_net_conf_scan` yields IPv4 nameservers only. So that a resolv.conf listing only IPv6
nameservers (an IPv6-only network's RDNSS, a container's IPv6 DNS) is still used, sandhi 1.14.1
carries its own scan of the same loop for `nameserver <IPv6>` (`_sandhi_resolve_nameserver6_in`,
`_sandhi_resolve_ns6_line`) and queries that nameserver over UDP/IPv6. A scoped link-local
nameserver (`fe80::1%eth0`) is refused: `_net_sa6_fill` carries no `sin6_scope_id`.

**Ask:** make the two scanners public under stable names, with an IPv6 (or both-family) mode for
the nameserver scan; add an IPv6 text parser (`net_parse_ipv6(text, out16)`); and, for link-local
nameservers, a scope-carrying `sockaddr_in6` builder with `if_nametoindex`. sandhi then drops its
parser, its IPv6 scan and the private calls.

## 3. A timed lock or trylock (`lib/sync.cyr`) — no longer needed for correctness

**Filed:** `cyrius/docs/development/issues/2026-12-08-sync-has-no-trylock-or-timed-lock.md` (2026-12-08).

An `_auto` request that shares a pooled h2 connection waits for it under `total_ms`. In the first
1.14.1 build it polled the connection's in-exchange flag and then took its mutex, so a waiter that
lost the mutex to another thread waited out that thread's whole exchange, past its own deadline.
The review of 1.14.1 closed that in sandhi (`_h2_conn_admit`, src/http/h2/dispatch.cyr): the flag
is an admission ticket taken by compare-and-swap before the mutex, so an exchange with a deadline
never waits in the mutex behind another exchange. What is left is cost: such an exchange polls the
ticket every 1 to 4 ms while the connection is busy.

**Ask:** `mutex_timedlock(m, deadline)` or `mutex_trylock(m)`; lib/sync.cyr has only `mutex_lock`.
With either, a deadline exchange blocks instead of polling.

## 4. An allocation-failure hook in `lib/freelist.cyr` and `vec` growth

**Filed:** `cyrius/docs/development/issues/2026-12-08-fl-alloc-and-vec-growth-have-no-failure-injection.md` (2026-12-08).

The HPACK decoder's dynamic-table insert now fails the field when its `fl_alloc` or vector growth
fails (audit S5-19(b)), but no test can make those fail: `fl_alloc` and default-allocator vector
growth have no failure injection, unlike `alloc_via` with `fail_after_n_allocs`. The fix has no
regression row until one exists.

**Ask:** a test hook (a fail-after counter, as `test_allocator` has) for `fl_alloc` and for `vec`
growth on the default allocator.

## 5. `thread_local_alloc` is not safe off the main thread (`lib/thread_local.cyr`)

**Filed:** `cyrius/docs/development/issues/2026-12-08-thread-local-alloc-is-not-atomic.md` (2026-12-08).

`thread_local_alloc` is a plain read-then-bump (lib/thread_local.cyr:396); its contract is to call
it on the main thread before any worker exists. sandhi claims its request-arena slot lazily, and
`run_pooled` may make the claim on a worker thread. sandhi 1.14.1 serialises its own claim (a
once-claim by CAS), but another library claiming at the same moment on another thread (sigil's
first crypto use on a running TLS worker) can be handed the same slot.

**Ask:** make `thread_local_alloc` atomic (a CAS loop on `_tlocal_next_slot`), or document a
supported way for a library to claim a slot after workers exist.

## 6. An inactivity timeout for native TLS I/O beside the deadline (`lib/tls_native_conn.cyr`)

**Filed:** `cyrius/docs/development/issues/2026-12-08-native-tls-has-no-idle-timeout-beside-the-deadline.md` (2026-12-08).

With a ctx deadline set (`tls_set_deadline`), a native record read waits for readiness until the
deadline and a write runs non-blocking until it, so `SO_RCVTIMEO` / `SO_SNDTIMEO` no longer apply.
sandhi arms the deadline with the request's `total_ms`, which is what bounds a dribbled record or a
stalled write (audit S3-04). Its per-read `read_ms` and per-write `write_ms` are inactivity timeouts,
and under a deadline there is no way to keep them: arming the deadline with `now + read_ms` instead
caps a whole record (16 KiB) or a whole `tls_write`, so a slow but live HTTPS transfer fails (the
review of 1.14.1 caught exactly that, and it was reverted before release). sandhi cannot wait for
readiness itself before `tls_read`, because the TLS layer may already hold plaintext and no accessor
says so.

**Ask:** an idle timeout on the ctx (`tls_set_idle_timeout(ctx, ms)`), re-armed whenever bytes move,
applied with the deadline in `_tn_wait`; or a `tls_pending(ctx)` accessor (held plaintext), so the
caller can wait for readiness itself. sandhi then honours `read_ms` / `write_ms` under `total_ms` too.
The same accessor would let the client pool tell a TLS conn holding plaintext past its response
(a server that sent more than it framed, in the response's last record) from a clean one. Since
sandhi 1.14.2 every buffered TLS read has room for a whole record while the buffer can still grow,
so such bytes land in sandhi's buffer and the conn is not pooled (the 1.14.1 re-review's RV-1: a
response over 16 KiB grew the buffer to exactly its length, and the stray bytes stayed in the TLS
layer and answered the next request). Only a response that ends at `max_response_bytes` still
leaves them where sandhi cannot see them.
**sandhi meanwhile:** with `total_ms` set, a client TLS read or write is bounded by the deadline only
(documented in `docs/guides/timeouts.md`). The server waits for readiness itself, up to `idle_ms`,
before the handshake and before each read of a request, and arms only `request_ms` for the TLS call:
that is sound there because its request loop never goes on with plaintext held in the TLS layer (a
read that leaves some held fills the buffer and ends the loop). What only the ask closes on the
server: a peer that stops in the middle of a record, in the middle of the handshake after its first
byte, or after a record that carries no data (a 0-length application record, a KeyUpdate) inside one
`tls_read` is bounded by `request_ms`, not `idle_ms`. On agnos, which has no poll, the server's TLS
reads are bounded by `request_ms` alone, as in 1.14.0 (plaintext there has no idle bound either).

## 7. `sock_bind` allocates its sockaddr on every call (`lib/net.cyr`)

**Filed:** `cyrius/docs/development/issues/2026-12-08-sock-bind-allocates-its-sockaddr.md` (2026-12-08).

`sock_bind` builds its address with `sockaddr_in()`, an `alloc(16)` on the global heap that is
never freed, so every bind, failed or not, keeps 16 bytes. A server restarted in a loop, or one
retrying a busy port, grows the heap by 16 bytes a try. Since the review of 1.14.1 sandhi's serve
loops keep nothing else per start (`run_opts`, `run_tls`, `run_async`), so these 16 bytes are what
is left.

**Ask:** fill the address into a stack buffer (as `_net_sa4_fill` can), so a bind allocates
nothing.

## 8. An arena that can give its memory back (`lib/alloc.cyr`)

**Filed:** `cyrius/docs/development/issues/2026-12-08-arena-free-never-returns-its-memory.md` (2026-12-08).

`arena_free` never returns an arena's chunks to the global heap. So that a serve loop gives its
arenas back when it returns, sandhi 1.14.1 keeps each idle one on a process-wide list keyed by its
capacity, for the next start to reuse (`_sandhi_server_arena_take` / `_give`,
src/server/mod.cyr). For the same reason the daimon resolver's per-lookup scratch is a small
Allocator over `fl_alloc` / `fl_free` (`_sandhi_daimon_scratch_*`, src/discovery/daimon.cyr), not a
per-lookup arena.

**Ask:** an arena backed by memory it can return (freelist- or mmap-backed), whose `arena_free`
gives it back. sandhi then drops the list and the scratch allocator.

## 9. A socket's timeouts, read back (`lib/net.cyr`)

**Filed:** `cyrius/docs/development/issues/2026-12-08-net-has-no-socket-timeout-getters.md` (2026-12-08).

lib/net.cyr can set `SO_RCVTIMEO` / `SO_SNDTIMEO` (`sock_set_recv_timeout` /
`sock_set_send_timeout`) but not read them. Two places in sandhi need the value they cannot see.
On a plaintext conn the public `sandhi_conn_send_all` / `sandhi_conn_recv_all` make a send or
receive a signal interrupted again with the socket's whole timeout (documented since 1.14.1, as
TEMP_FAILURE_RETRY does), because they cannot re-arm only what is left.
`sandhi_conn_recv_all_deadline` under a deadline does not need the value: it waits for the socket
up to the deadline before each read. And a manual h2 verb on a TLS connection the
caller built, whose socket timeout the caller set, reports that timeout as `SANDHI_ERR_CONNECT`:
the TLS layer reports an expired socket timeout as an I/O error, and sandhi can only tell a timeout
from a dead connection when it knows what was armed.

**Ask:** `sock_get_recv_timeout(fd)` / `sock_get_send_timeout(fd)` (milliseconds, or -1), on every
target. sandhi then bounds those retries and classifies those timeouts. Either way, native TLS
reporting a read or write that its socket's timeout ended (-EAGAIN) apart from a dead socket
(`TLS_ERR_IO`) would let sandhi drop the elapsed-time checks it uses meanwhile on TLS reads and
handshakes, where a slow exchange the peer then resets reads as a timeout.

## 10. Native TLS I/O, and the non-blocking connect, that survive a signal (`lib/tls_native_conn.cyr`, `lib/net.cyr`)

**Filed:** `cyrius/docs/development/issues/2026-12-08-native-tls-io-and-nb-connect-fail-on-eintr.md` (2026-12-08).

With no ctx deadline, `_tn_io_read_full` and the blocking loop of `_tn_io_write_all` treat a
`read(2)` / `write(2)` that a signal interrupts (-EINTR) as a dead connection: they return
`TLS_ERR_IO`, and the ctx is failed for good. On Linux a socket call with `SO_RCVTIMEO` /
`SO_SNDTIMEO` set is never restarted after a stop/continue or a handler, so a signal during the
TLS handshake, a read or a write of an HTTPS request with `read_ms` / `write_ms` and no
`total_ms` (job control, a debugger) fails the session, and sandhi cannot survive it: by the time
the error reaches it the session has failed. Since 1.14.1 sandhi reports it as
`SANDHI_ERR_CONNECT`, which the `_retry` verbs retry: a failed handshake by the code the TLS
layer recorded on the ctx (`TLS_ERR_IO`; through 1.14.0 every failed handshake read
`SANDHI_ERR_TLS`, which they do not retry), a read or write as a failed one. A stream or a
download fails the same way, `sandhi_conn_recv_all` / `sandhi_conn_send_all` on a TLS conn return
-1, and `sandhi_conn_open_timed`'s handshake fails as `SANDHI_CONN_OPEN_CONNECT`. With a
deadline the TLS layer waits in `_tn_wait`, which already retries EINTR, so `total_ms` requests
survive. sandhi retries EINTR on plaintext since 1.14.1.

The non-blocking connect has the same gap: `net_connect_sa_nb` (under `net_connect_nb` and
`net_connect_nb6`) leaves its result `_NET_CONN_NB_ERR` when its `poll` for the connect's
completion returns -EINTR, which it does whenever a signal handler runs during it (poll(2) is
never restarted after a handler, `SA_RESTART` or not), so sandhi fails the open as
`SANDHI_ERR_CONNECT` (retried by the `_retry` verbs) though the connect may still have been on
its way. A stop and continue does not interrupt that poll (measured on Linux: a connect stopped
and continued twice still runs to its 1.5 s `connect_ms`).

**Ask:** retry -EINTR in `_tn_io_read_full` and `_tn_io_write_all` (as `_tn_wait` and
`_tn_nb_write_all` do) instead of returning `TLS_ERR_IO`, and in `net_connect_sa_nb` poll again
for what is left of `timeout_ms` instead of failing the connect.

## 11. A hashmap lookup that returns the stored key (`lib/hashmap.cyr`)

**Filed:** `cyrius/docs/development/issues/2026-12-08-hashmap-has-no-get-key-and-entry-layout-is-private.md` (2026-12-08).

sandhi's h2 pool keys each route with a key record from the pool's own allocator, kept for the
pool's life, and a store must reuse that record, not the key the caller built (the review of
1.14.1 found a conn stored in two pools keying one pool's route with the other pool's record,
R7-H2-1). lib/hashmap.cyr's public lookups return only the value (`map_get`, `map_has`), so
sandhi calls the private `_map_lookup` (lib/hashmap.cyr:327) and reads the key at offset 0 of the
entry it returns (`_h2_pool_entry_key`, src/http/h2/pool_glue.cyr). That depends on a private
name and on the entry's layout. The pool closes (`sandhi_http_pool_close`, src/http/pool.cyr, and
its h2 walk in pool_glue.cyr) read the same layout through the public `map_entries` / `map_cap`
(key at +0, value at +8, state at +16, 24 bytes an entry), so that a close allocates nothing;
`map_keys` allocates, and `map_iter` takes no context argument.

**Ask:** `map_get_key(m, key)`: the key the map stores for `key`, or 0 (Rust's
`HashMap::get_key_value` gives the same); and either the entry layout documented as part of
`map_entries`' contract, or a walk that passes a context (`map_iter_ctx(m, fp, ctx)`). sandhi
then drops the private call and the layout reads.

## 12. A peer's alert lost behind a failed write (`lib/tls_native_conn.cyr`)

**Filed:** `cyrius/docs/development/issues/2026-12-08-native-tls-loses-the-peer-alert-behind-a-failed-write.md` (2026-12-08).

A TLS 1.3 server that refuses the client's certificate sends its fatal alert
(`certificate_required` or `bad_certificate`) after the client's handshake has completed, and
closes. When it closes with the client's bytes still unread, its kernel resets the connection, and
the client's next `tls_write` (the request) fails `TLS_ERR_IO` and fails the ctx. Every later
`tls_read` then answers `TLS_ERR_IO`, and the alert is never read, although it arrived before the
reset and is still in the socket's receive queue (Linux keeps queued data readable after a reset).
The client reports a socket failure for what was the server's refusal: sandhi, which since 1.14.1
classifies a failed read by the code the ctx recorded (an alert reads `SANDHI_ERR_TLS`), can only
say `SANDHI_ERR_CONNECT` here, which the `_retry` verbs retry. Measured on loopback, cyrius 6.7.18:
`tls_write` -12, then `tls_read` -12, in 5 of 5 tries.

**Ask:** when a record write fails with `TLS_ERR_IO` on a CONNECTED ctx, read the records already
queued on the socket without waiting before failing the ctx; when one opens to an alert, fail the
ctx with `TLS_ERR_ALERT` instead, so a later `tls_read` reports it, as a read that met the alert
would. (A stack whose reset discards the receive queue loses the alert either way.)

## 13. A park with a deadline (`lib/async.cyr`)

**Filed:** `cyrius/docs/development/issues/2026-12-08-async-has-no-park-with-a-deadline.md` (2026-12-08).

`async_wait_fd(rt, fd)` and `async_wait_writable(rt, fd)` park the running task until `fd` is ready,
with no deadline: when no task is ready the epoll reactor waits on its set without limit
(`epoll_wait(..., -1)`), and the kqueue one with a null timeout. A task parked on a socket whose
peer goes quiet is never woken. What the runtime offers around that does not give one task a
timer that moves:
- `async_with_timeout(rt, handle, ms)` bounds a task from outside, but retires it at the deadline,
  and each call spawns a sentinel task and its context from the runtime's allocator. An inactivity
  timer, re-armed whenever bytes arrive, costs a call per re-arm, so a peer that trickles bytes
  adds tasks to a runtime that frees nothing before `async_run` returns.
- `async_interval` can tick the reactor, but its task ends only on a tick after its token is set,
  so a runtime holding one finishes up to a period late; retiring it instead leaves its timerfd
  open (Linux).
- On Windows (IOCP) and agnos `async_wait_fd` is a no-op, so a task cannot park on a socket there
  at all.

sandhi's `sandhi_server_run_async` (audit S2-06) therefore reads and writes with blocking calls
inside a batch: since 1.14.1 each connection's budget starts at accept, so a batch of slow clients
costs about one `request_ms`, not one each, but one slow client still holds the loop for up to
`request_ms` (a refused one for the 1 s drain, one that does not read its response for `idle_ms`).

**Ask:** a park that takes a deadline, `async_wait_fd_ms(rt, fd, ms)` and
`async_wait_writable_ms(rt, fd, ms)` (or a deadline on the running task that the next park
honours), on the epoll and kqueue reactors: the reactor waits no longer than the soonest parked
deadline and wakes that task at it, deregistering its fd, and the woken task can tell which fired
(a return code, or `async_timed_out(rt)`). On Windows, the same bound on an overlapped receive and
send; agnos can keep blocking. sandhi then parks each connection's request read, its refusals and
their drain, with the connection's own `idle_ms` and `request_ms`, so one slow client holds only
its own connection.

## 14. A public `sendto`, on Windows too (`lib/net.cyr`)

**Filed:** `cyrius/docs/development/issues/2026-12-08-net-has-no-public-sendto.md` (2026-12-08).

lib/net.cyr sends only on a connected socket (`sock_send`), and a socket connected to the mDNS
group drops the answer, which comes from the responder's own address. sandhi 1.14.6's default mDNS
lookup is an RFC 6762 §5.1 one-shot query: one unconnected socket on an ephemeral port sends to
224.0.0.251:5353 and reads the unicast answer. On Linux and macOS it sends with lib/syscalls'
`sys_sendto` and fills the address with the private `_net_sa4_fill`. On Windows `sys_sendto`
declines (-ENOSYS; ws2_32's `sendto` is not routed), so the Windows lookup keeps the QU query of
1.6.12-1.14.5: two sockets bound to 5353 beside the host's responder, where a unicast datagram
meant for the responder can be delivered to the lookup's socket, and two lookups at once share a
port and one can miss the other's answer.

**Ask:** `sock_sendto(fd, buf, len, addr, port)` (IPv4; an IPv6 twin if convenient), returning
the bytes sent or a negative errno, on every target, Windows through ws2_32's `sendto`. sandhi
then sends the one-shot query through it everywhere, drops the private call, and retires the
Windows QU path.

## 15. A channel that can be freed (`lib/thread.cyr`)

**Filed:** `cyrius/docs/development/issues/2026-11-13-thread-handle-tls-and-channels-never-freed.md` (pravash's, from 2026-11-13; sandhi added as a second consumer 2026-12-08).

`chan_new` takes a channel's header (56 B), its ring and wait block (`cap * 8 + 32` B) and, on
Linux and macOS, its mutex (8 B) from the global heap, and nothing gives them back: lib/thread has
no `chan_free`, and a closed channel cannot be opened again. sandhi's pooled servers
(`run_pooled`, `run_pooled_tls`) hand accepted connections to their workers over one channel sized
by `backlog`, and close it at stop so the workers exit, so each start keeps it: 1,120 B at the
default backlog of 128 (Linux). Since 1.14.7 everything else a pooled start takes is freed when its
last thread lets go of it; the channel, and lib/net's 16-byte sockaddr (ask 7), are what a start
keeps.

**Ask:** `chan_free(ch)`, for a closed channel no thread will touch again, giving back its header,
ring, wait block and mutex (which would then come from memory with a free, such as
lib/freelist). sandhi then frees the channel in `_sandhi_pool_rec_release`
(src/server/mod.cyr), which runs when the start's last thread has let go of it.

## 16. A detached thread that keeps nothing on macOS (`lib/thread_macos.cyr`)

**Filed:** `cyrius/docs/development/issues/2026-12-08-macos-detached-thread-keeps-its-control-block-and-stack.md` (2026-12-08).

On Linux `thread_create_detached` (6.5.8) keeps nothing once its thread exits: the TLS block is
carved from the thread's stack mapping, which the thread unmaps. On macOS it is `thread_create`
with the handle dropped, so each detached thread keeps its control block on the global heap
(48 B on x86_64; on arm64 40 B and a 1 KiB thread-local slot block), and on arm64 the pthread is
created joinable and never joined, so libpthread keeps its stack until the process exits
(lib/thread_macos.cyr says so: binding `_pthread_detach` is not done yet). sandhi's pooled
servers start their workers detached (since 1.14.1), so on macOS arm64 each start of a pool
keeps, for every worker, about 1 KiB of heap and that worker's pthread stack after it exits.
Windows keeps less, the same way: `thread_create` takes a 48-byte CreateThread parameter block
from the heap (lib/thread_win.cyr) for every thread, detached or joined, and never frees it.

**Ask:** a `thread_create_detached` on macOS that leaves nothing once its thread exits, as on
Linux: on arm64 the pthread detached (`pthread_detach`, or a detached attribute), and on both
arches the control block and slot block released with the thread. sandhi needs no change: its
workers already start detached.

## Optional, likely moot: replacing libssl's trust store

On the deprecated libssl backend a trust-store policy could only add its CA to the system roots,
so it never restricted trust; sandhi 1.14.1 makes such a policy fail closed there with a TLS error
(audit S6-03). A stdlib verb that replaces the store would let it work, but libssl retires at
sandhi 2.0 (roadmap, *2.0.0*), so this is listed only for completeness.

## Tracking

Roadmap: *Blocked on another repo*, "stdlib asks from the 1.14.1 audit". Upstream: the cyrius issue
named under each item (filed 2026-12-08), which cyrius's agent triages and places. Each item moves
to `archive/` when its cyrius release ships and sandhi has adopted it.
