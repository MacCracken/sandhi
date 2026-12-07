# `total_ms` doesn't bound a request whose server accepts and then stays silent; only `read_ms` does — fixed (1.14.0)

**Status:** ✅ **FIXED at sandhi 1.14.0.** Verified 2026-11-11 against sandhi 1.13.7 (the cyrius 6.7.18 bundle) on x86_64, x86_64 PE
(wine) and aarch64 (qemu). The repro exits 1.
**Placement:** unpinned.
**Discovered:** 2026-11-11, by ushma's Rust → Cyrius port (M0 probe 7, `ushma/docs/development/port-parity.md` §3).
**Reporter:** ushma 2.0.0 port (`ushma/docs/development/ushma-port-plan.md` §8; ushma ADR 0002 row 7)
**Severity:** Medium. A client that sets only the overall deadline (the natural port of reqwest's `timeout(30 s)`)
hangs for as long as the server stays silent. That is unbounded against a server that accepts and never answers.
**Affects:** sandhi 1.13.7: `sandhi_http_*_opts` with `total_ms` set and `read_ms` unset; `idle_ms` doesn't help.

## Summary

Against a server that accepts, waits 3 s, then answers 200:

| Options | Result |
|---|---|
| `total_ms` 1000 | 200 after 3,001 ms |
| `total_ms` + `idle_ms` 1000 | 200 after 3,000 ms |
| `total_ms` + `read_ms` 1000 | `err_kind` 4 (timeout) after 1,010 ms |

The same happens on all three targets. The documented `total_ms` is a ceiling on the whole request, so the first two
rows should time out at about 1 s.

## Reproduction

`../repros/2026-11-11-total-ms-does-not-bound-a-blocked-first-read.cyr`. Its header has a one-line Python server that
accepts, sleeps 3 s and answers. The repro makes the three requests above and exits 1 while either of the first two
runs past 1.5 s.

## Root cause

`_sandhi_http_do_impl_a` turns `total_ms` into a monotonic `deadline_ms`, and clamps the connect timeout to it
(`_sandhi_http_clamp_ms`). The receive side checks the deadline only **between** `recv` calls
(`sandhi_conn_recv_all_deadline`: "each iteration of the read loop checks the deadline before the next recv"). The
receive itself is bounded only by `SO_RCVTIMEO`, which is armed from `read_ms`. With `read_ms` unset, the first `recv`
blocks until the server sends or closes, and the deadline is never consulted.

## Proposed fix

Treat the receive the way connect is already treated. Before each `recv` (or once per exchange, if setting the
socket option per call costs too much), arm `SO_RCVTIMEO` with `min(read_ms, deadline − now)`, using
`_sandhi_http_clamp_ms`. A `recv` that times out under the deadline then reports `err_kind` 4, as the `read_ms` row
does. The same applies to `SO_SNDTIMEO` and the request write.

## Consumer-side workaround

Set `read_ms` as well as `total_ms`. ushma's daimon client sets both to 30 s (its ADR 0002 row 7).

## Seen again: selah (2026-11-14, cyrius 6.7.18, sandhi 1.13.7, x86_64)

selah's Rust → Cyrius port hit this at its M0 probe e (`selah/docs/development/selah-port-plan.md` §2 step 4e). It adds
one case to the table above: a server that accepts, reads the request, and **never answers**. It closes after 3 s.

| Options | Result |
|---|---|
| `total_ms` 300 | `err_kind` 6 (**protocol**) after 3,000 ms |
| `total_ms` + `read_ms` 300 | `err_kind` 4 (timeout) after 301 ms |

So besides overrunning the deadline, the first row reports the wrong kind. The EOF that finally ends the blocked
`recv` comes before any header, which reads as a protocol error. A caller then can't tell an overrun deadline from a
malformed response. The proposed fix covers this as well: a `recv` timed out under the clamped `SO_RCVTIMEO` reports
`err_kind` 4. selah's workaround is ushma's: set `read_ms` and `write_ms` together with `total_ms`.

## Resolution (sandhi 1.14.0)

The proposed fix, on every path: before each read and write under a deadline the socket's timeout is armed with
`min(read_ms, deadline − now)` (`_sandhi_conn_recv_dl`, `_sandhi_conn_send_all_dl`), for the buffered, streaming and
download verbs; the TLS handshake gets the deadline's remainder as its read and write timeout, and the DNS lookup is
bounded too. A TLS read that fails having waited out its timeout is `SANDHI_ERR_TIMEOUT` (a TLS read reports any
failure as -1, which was CONNECT).

The repro, built against 1.14.0's `dist/sandhi.cyr`, with its Python server:

```
total_ms 1000: 1035 ms, status 0, err_kind 4
total_ms + idle_ms 1000: 1024 ms, status 0, err_kind 4
total_ms + read_ms 1000: 1024 ms, status 0, err_kind 4
```

and exits 0. selah's case (the server reads and never answers) takes the same path: TIMEOUT at the deadline instead
of PROTOCOL at the close. Row: `alloc/1140/total_ms_bounds_silence` (plaintext, pooled, and a TLS handshake no one
answers).
