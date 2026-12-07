# Six stdlib gaps the 1.14.1 audit could not close from sandhi's side — routed upstream (1.14.1)

**Status:** 🟡 **OPEN, routed upstream** (none is a sandhi defect to patch here: each needs a
stdlib primitive sandhi must not reimplement). Found 2026-12-07 by the 1.14.1 P(-1) audit, against
cyrius **6.7.18** (`lib/` resolved by `cyrius deps` from the pin).
**Affects:** sandhi as vendored into stdlib (`lib/sandhi.cyr`), and so every consumer of it.
**Severity:** Low to medium. Each has a sandhi-side mitigation in 1.14.1; what is left is named
under each item.

sandhi composes the stdlib's primitives and does not fork them (CLAUDE.md, *Compose, don't
reimplement*). These five came up where the right fix is a stdlib verb. They are filed together
because one cyrius slot can take them; each is independent. (Five came from the audit; the sixth
from the review of its repairs.)

## 1. A DNS lookup that takes a deadline on Windows (`lib/net.cyr`)

On Windows `net_resolve_ipv4` is the system resolver (`getaddrinfo`, lib/net.cyr:1550), which takes
no timeout. sandhi checks `total_ms` before the lookup but cannot bound it, so a request's
`total_ms` does not cover DNS on Windows (audit S4-25). Linux and macOS lookups are sandhi's own
UDP exchange, bounded since 1.14.0.

**Ask:** a lookup with a deadline on Windows (`GetAddrInfoExW` with a timeout, or the stdlib's own
UDP exchange there too). sandhi then passes its deadline through.
**sandhi meanwhile:** documented on `_sandhi_client_resolve_dl_a` and
`_sandhi_resolve_ipv4_query_tmo_a`.

## 2. `net_conf_scan` / `net_is_localhost` public, and an IPv6 text parser (`lib/net.cyr`)

sandhi 1.14.1 answers `localhost`, `*.localhost` and `/etc/hosts` IPv4 entries without DNS, and
reads the first IPv4 nameserver of `/etc/resolv.conf`, by calling the stdlib's **private**
`_net_is_localhost` (lib/net.cyr:1268) and `_net_conf_scan` (lib/net.cyr:1326) rather than copying
them. A private name can change without notice. lib/net.cyr has no IPv6 text-form parser, so
sandhi carries a small one (`_sandhi_net_parse_ipv6`, src/net/resolve.cyr) for IPv6 literal URLs.

**Ask:** make the two scanners public under stable names, and add an IPv6 text parser
(`net_parse_ipv6(text, out16)`); sandhi then drops its parser and the private calls.

## 3. A timed lock or trylock (`lib/sync.cyr`)

An `_auto` request that shares a pooled h2 connection waits for it under `total_ms` by polling the
connection's in-exchange flag, then takes its mutex (`_h2_conn_wait_idle`,
src/http/h2/dispatch.cyr). A waiter that sees the connection free and then loses the mutex to
another thread waits for that thread's whole exchange, past its own deadline. Closing the window
needs `mutex_timedlock(m, deadline)` or `mutex_trylock(m)`; lib/sync.cyr has only `mutex_lock`.

## 4. An allocation-failure hook in `lib/freelist.cyr` and `vec` growth

The HPACK decoder's dynamic-table insert now fails the field when its `fl_alloc` or vector growth
fails (audit S5-19(b)), but no test can make those fail: `fl_alloc` and default-allocator vector
growth have no failure injection, unlike `alloc_via` with `fail_after_n_allocs`. The fix has no
regression row until one exists.

**Ask:** a test hook (a fail-after counter, as `test_allocator` has) for `fl_alloc` and for `vec`
growth on the default allocator.

## 5. `thread_local_alloc` is not safe off the main thread (`lib/thread_local.cyr`)

`thread_local_alloc` is a plain read-then-bump (lib/thread_local.cyr:396); its contract is to call
it on the main thread before any worker exists. sandhi claims its request-arena slot lazily, and
`run_pooled` may make the claim on a worker thread. sandhi 1.14.1 serialises its own claim (a
once-claim by CAS), but another library claiming at the same moment on another thread (sigil's
first crypto use on a running TLS worker) can be handed the same slot.

**Ask:** make `thread_local_alloc` atomic (a CAS loop on `_tlocal_next_slot`), or document a
supported way for a library to claim a slot after workers exist.

## 6. An inactivity timeout for native TLS I/O beside the deadline (`lib/tls_native_conn.cyr`)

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
**sandhi meanwhile:** with `total_ms` set, a TLS read or write is bounded by the deadline only
(documented in `docs/guides/timeouts.md`).

## Optional, likely moot: replacing libssl's trust store

On the deprecated libssl backend a trust-store policy could only add its CA to the system roots,
so it never restricted trust; sandhi 1.14.1 makes such a policy fail closed there with a TLS error
(audit S6-03). A stdlib verb that replaces the store would let it work, but libssl retires at
sandhi 2.0 (roadmap, *2.0.0*), so this is listed only for completeness.

## Tracking

Roadmap: *Blocked on another repo*, "stdlib asks from the 1.14.1 audit". Each item moves to
`archive/` when its cyrius release ships and sandhi has adopted it.
