# Proposal: TLS ALPN protocols beyond `http/1.1` + `h2`

**Filed**: 2026-06-23 (consolidated out of the roadmap's wait-for-second-consumer list; moved from `docs/development/requests/` at 1.10.11)
**Touches**: `src/http/conn.cyr` (the ALPN wire buffers + `_sandhi_alpn_*`)
**Status**: **shipped at 1.14.4** (CHANGELOG [1.14.4]; the design below is what shipped), scheduled after 1.13 moved the h2 advertise flag into the per-call request context ([roadmap](../../roadmap.md), 2026-10-15). Its original gate was "a consumer needing an ALPN protocol beyond `http/1.1` + `h2`".

## Ask

Advertise / negotiate ALPN protocol identifiers other than the two sandhi
ships today (`http/1.1` and `h2`) — e.g. a custom application protocol over
TLS, or a future `h3`-adjacent identifier — by extending the per-process
ALPN wire buffers and the advertise toggle in `src/http/conn.cyr`.

## Why it waited (design risks to settle when building)

Both protocols an AGNOS consumer needs (`http/1.1` for the 1.1 client,
`h2` for the auto-promotion path) already ship and negotiate end-to-end.
Anything beyond them is speculative — the wire-buffer construction is
cheap, but exposing a *configurable* ALPN list is public surface that
should be shaped by a real protocol need, not invented ahead of one.

## The use it was waiting for

A consumer that must negotiate a third ALPN protocol over sandhi's TLS
client. Scope the advertise-list surface to what that protocol needs.

## Design (shipped at 1.14.4)

**Where a caller's list belongs: raw TLS connections only.** After the handshake, sandhi's
HTTP client speaks HTTP/1.1, and h2 only on the promotion's own connection. Each already
advertises exactly what it then speaks (`http/1.1`, or `h2,http/1.1`). A caller's list on an
HTTP request would let a server pick a protocol the client would then misread as HTTP, so the
HTTP paths keep their lists. A third protocol is spoken by the caller over a connection it
owns: `sandhi_conn_send` / `_recv` on a conn it opened. That is where the list goes.

- **Surface:** `sandhi_conn_open_alpn_a(a, addr, port, sni_host, protos, policy, connect_ms,
  read_ms, write_ms)` and the bare `sandhi_conn_open_alpn(...)`. Always TLS. `protos` is a
  comma-separated list in preference order, the shape `SANDHI_ALPN_DEFAULT` and
  `sandhi_alpn_encode_protos` already use. `policy` is any TLS policy (pin, trust store,
  mTLS), or 0 for default verification: a custom protocol is no reason to give up
  verification, and a private CA needs a trust store. The timeouts are those of
  `sandhi_conn_open_fully_timed` (0: none).
- **Per open, never process-wide:** the list rides the open's own request context (a new
  `ALPN_LIST` slot; `SANDHI_REQCTX_SIZE` 64 → 72) into both the ALPN hook and the policy hook.
  Nothing outlives the open: the wire bytes are built in the open's memory and the TLS layer
  copies them.
- **Checked before connecting** (ADR 0004): at least one name, every name 1-255 bytes (so no
  empty name: `a,,b` is refused, not read as `a,b`), and a wire list of at most 255 bytes, the
  native client's cap. A list that fails returns 0 with `sandhi_conn_last_open_err()` =
  `SANDHI_CONN_OPEN_TLS`, as an unusable `sni_host` does, and nothing is sent.
- **Strict:** if the TLS layer will not take the list, the handshake is aborted
  (`SANDHI_CONN_OPEN_TLS`). The HTTP lists keep tolerating that, as before, but an open that
  asked for a protocol must not go out with no ALPN at all, which a server that routes by ALPN
  reads as another protocol.
- **The answer:** `sandhi_conn_alpn_selected(conn)`, as today: the protocol the server picked
  (the native client refuses an answer it did not offer), or 0 when it picked none (RFC 7301
  lets a server ignore ALPN). The open does not fail on 0; whether no protocol is acceptable
  is the caller's call.
- **No session cache:** an ALPN open neither offers nor stores a session. The cache keys by
  host, hook and credential digest, not by protocol, so a session made for one protocol
  would be offered for another.
- **Not pooled:** sandhi pools only its own HTTP connections.
- **Tests:** live over loopback against a native server with its own list: the server's
  preference picks; no overlap picks nothing; the no-policy open offers the caller's list (the
  server records its pick before the fixture's certificate fails default verification); every
  refused list fails before a connection is made.

