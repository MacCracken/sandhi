# TLS policy

sandhi's TLS policy layer carries declarative intent — "pin to this SPKI", "present
this client cert", "use this custom CA bundle" — that the connection layer applies
at handshake time. Policies are additive: combine `_pinned()` + `_mtls()` without
a combinatorial mess of constructors.

## When to use a policy

- **Pinning** — the server's certificate may rotate, but its public key hash is
  stable across rotations (or pinned to a specific CA). Defends against
  mis-issuance by rogue or coerced CAs.
- **mTLS** — server demands a client certificate (internal service-to-service
  auth with cert-based identity).
- **Custom trust store** — air-gapped environment, private CA, or just
  "ignore the system store and use this bundle".
- **TLS 1.2** — you have to reach servers that speak nothing newer. Without a policy sandhi
  speaks TLS 1.3 alone.

If none of those apply, you don't need a policy — plain `sandhi_conn_open` /
`sandhi_http_get` uses the system trust store with peer verification enabled.

## Constructors

```
# Default: system trust store, peer verify on.
var p_def = sandhi_tls_policy_new_default();

# Pin to an SPKI hash (SHA-256 hex of Subject Public Key Info).
var p_pin = sandhi_tls_policy_new_pinned(
    "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855");

# mTLS with a PEM cert + key.
var p_mtls = sandhi_tls_policy_new_mtls("/etc/sandhi/client.pem",
                                          "/etc/sandhi/client.key");

# Custom CA bundle.
var p_trust = sandhi_tls_policy_new_trust_store("/etc/sandhi/ca-bundle.pem");

# TLS 1.2 allowed, for a server without 1.3 (since 1.15.0).
var p_old = sandhi_tls_policy_new_min_version(TLS_VERSION_1_2);
```

SPKI hash format: the SHA-256 digest of the Subject Public Key Info as 64 hex digits,
with optional `:` / space / tab / CR / LF delimiters, case-insensitive (CR and LF since
1.14.1, so a pin read from a file with its line end matches). A pin of any other length
(a SHA-1 one, base64) never matches, so such a policy fails every open, closed.
All of these compare equal via `sandhi_fp_eq`:

```
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
E3B0C44298FC1C149AFBF4C8996FB92427AE41E4649B934CA495991B7852B855
e3:b0:c4:42:98:fc:1c:14:9a:fb:f4:c8:99:6f:b9:24:27:ae:41:e4:64:9b:93:4c:a4:95:99:1b:78:52:b8:55
```

## Composition

```
var pin = sandhi_tls_policy_new_pinned(spki_hex);
var mtls = sandhi_tls_policy_new_mtls(cert, key);
var combined = sandhi_tls_policy_combine(pin, mtls);
# combined carries PINNED | MTLS flags; pin SPKI + mtls cert/key both populated.
```

Right-hand fields win on conflict; flags OR together. `combine(a, 0)` returns `a`;
`combine(0, b)` returns `b`.

## Applying to a connection

```
var conn = sandhi_conn_open_with_policy(addr, port, use_tls, sni_host, policy);
if (conn == 0) {
    var oe = sandhi_conn_last_open_err();
    # Classify: SANDHI_CONN_OPEN_CONNECT / _TIMEOUT / _TLS.
}
```

`use_tls = 0` ignores the policy (plain TCP). `use_tls = 1` honors the policy if
it demands enforcement.

Under TLS 1.3 a server that refuses the client certificate does so after the client's
handshake: `sandhi_conn_open_with_policy` succeeds, and the refusal is the first read
(`sandhi_conn_recv` returns -1). The HTTP verbs, streams and downloads report it as
`SANDHI_ERR_TLS` (since 1.14.1, on the native TLS backend, the default; it was
`SANDHI_ERR_CONNECT`, as it still is on the deprecated libssl backend, which the `_retry`
verbs retry).

### A protocol of your own over TLS (ALPN)

To speak your own protocol over a TLS connection to a server that negotiates it by ALPN
(RFC 7301), open with your list of protocol names, in preference order (since 1.14.4):

```
var conn = sandhi_conn_open_alpn(addr, port, sni_host, "acme/2,acme/1", policy,
                                 connect_ms, read_ms, write_ms);
if (conn != 0) {
    var proto = sandhi_conn_alpn_selected(conn);   # "acme/2", "acme/1", or 0
    # 0: the server picked none (it may ignore ALPN). Decide before speaking.
}
```

`policy` is any policy above, or 0 for default verification; the timeouts are those of
`sandhi_conn_open_fully_timed` (0: none). The list must hold at least one name, each
1-255 bytes, and fit 255 bytes on the wire (`a,,b` is refused, not read as `a,b`). A list
outside that, or one the TLS layer will not take, fails the open as
`SANDHI_CONN_OPEN_TLS`, and the first kind fails before anything is sent. The conn is
yours: it is not pooled, and it neither offers nor stores a cached TLS session. sandhi's
HTTP verbs keep their own lists (`http/1.1`, and `h2,http/1.1` on the h2 promotion), since
each advertises only what the client then speaks.

## Applying to a high-level HTTP request

Attach the policy to an options struct; the request opens through it (HTTPS only —
a policy on a plain-HTTP URL is ignored). Policy-bound connections are single-use
(not pooled), but for a policy that says nothing beside the TLS version.

```
var opts = sandhi_http_options_new();
sandhi_http_options_tls_policy(opts, pinned_policy);
var r = sandhi_http_get_opts(url, 0, opts);
```

## A server with TLS 1.2 only

sandhi offers TLS 1.3 alone, and a server without it refuses the handshake: `SANDHI_ERR_TLS`,
with `sandhi_http_tls_error(r)` -17 and the alert 70 or 40. To reach such servers, say so
(since 1.15.0):

```
sandhi_http_options_tls_policy(opts, sandhi_tls_policy_new_min_version(TLS_VERSION_1_2));
var r = sandhi_http_get_opts(url, 0, opts);
if (sandhi_http_tls_version(r) == TLS_VERSION_1_2) { }       # an old server: tell the user
```

- **TLS 1.3 comes first, for every server.** Only after the alert protocol_version (70) or
  handshake_failure (40) does sandhi connect once more, with TLS 1.2. No cut connection, no
  timeout and no other alert brings that on, and there is no third try.
- **It cannot be used to force the older version on a server that has the newer.** Anyone on the
  way can write such an alert. So the second connection says that it is one (RFC 7507), and a
  server that has TLS 1.3 refuses it, with the alert 86 or `TLS_ERR_VERSION`. Then something broke
  the first try. Do not go on with TLS 1.2 by another road. (`TLS_ERR_VERSION` is also what a
  server older than TLS 1.2 ends in.)
- It combines with a pin, a trust store and a client certificate, which hold on both tries.
  `sandhi_tls_policy_new_min_version(TLS_VERSION_1_3)` at the right of `_combine` takes the word
  back.
- Alone it leaves the request its pool and its HTTP/2. The pool keeps a connection with TLS 1.2
  apart, and gives it only to a request that allows it. Such a connection carries HTTP/1.1.
- To such a server every new connection is two, so a pool is worth more than usual.
- The deprecated libssl backend negotiates both versions by itself: the word changes nothing
  there, and a policy that asks for 1.3 alone fails closed.

## Why a connection failed, and the version it spoke

`SANDHI_ERR_TLS` says that the TLS layer refused. Three calls say more (since 1.15.0). They
answer for a response, a stream's result and a download's result:

- `sandhi_http_tls_error(r)` is the `TLS_ERR_*` of `lib/tls.cyr` that ended the connection.
- `sandhi_http_tls_alert(r)` is the number of the alert that the server sent, when it was one.
- `sandhi_http_tls_version(r)` is `0x0304` for TLS 1.3 and `0x0303` for 1.2, and is there for an
  answer too. `sandhi_conn_tls_version(conn)` is the same for a connection that you opened.

| `tls_error` | `tls_alert` | What to tell a user |
|---|---|---|
| `TLS_ERR_CERT_INVALID` (-6) | 0 | nobody trusted has signed this site's certificate, or its dates are over |
| `TLS_ERR_CERT_HOSTNAME_MISMATCH` (-7) | 0 | the certificate is for another name |
| `TLS_ERR_ALERT` (-17) | 70 or 40 | the site speaks no TLS that we do: it may be too old ([above](#a-server-with-tls-12-only)) |
| `TLS_ERR_ALERT` (-17) | 86 | the site has TLS 1.3 and refused a second try with 1.2: something on the way broke the first |
| `TLS_ERR_ALERT` (-17) | 116 | the site wants a client certificate |
| `TLS_ERR_CLOCK` (-24) | 0 | this machine has no usable clock, so no certificate's dates can be judged |
| 0 | 0 | sandhi refused it: a redirect from https to http, a pin that does not match, a policy that cannot be enforced |

- A connection that was cut, or that ran out of time, is `SANDHI_ERR_CONNECT` or
  `SANDHI_ERR_TIMEOUT`, and both calls are 0.
- ⚠ An alert that comes before the handshake is over can be written by anyone on the way. It is
  good for a message, and proves nothing.
- On the deprecated libssl backend the version is 0, and a clock that cannot be read is `-6`.

## Applying to RPC (WebDriver / Appium / MCP)

The RPC convenience verbs (`sandhi_wd_*`, `sandhi_ap_*`, `sandhi_rpc_mcp_*`) take
only a `base_url` — they have no per-call options argument. To pin a *remote*
grid / cloud endpoint, register a **default policy keyed by the endpoint base URL**
once; every subsequent RPC call whose URL falls under that base inherits it
(longest-prefix match, path-boundary-aware). This guarantees no per-action call is
left unpinned. Since 1.14.1 the registry is thread-safe, and equivalent spellings of an
endpoint match: scheme and host case, a rooted host's trailing dot (`grid.example.` is
`grid.example`, the name DNS and the certificate check use), an IPv6 literal written another
way (`[0::1]` is `[::1]`, the address the client dials; an IPv4 part with a leading zero,
`10.0.0.05`, is a name to the client, not an address), an explicit default port (`:443` / `:80`), and a base path that ends at `/`, `?`, `#` or the
end of the URL. A scheme-only catch-all (`"https://"`, `"http://"`) matches the scheme in
any case.

```
# Register once (e.g. after verifying a sigil-signed pin descriptor).
sandhi_rpc_set_default_tls_policy("https://grid.example/wd/hub", pinned_policy);

# Every per-action call now opens through `pinned_policy`:
var sess = sandhi_wd_new_session("https://grid.example/wd/hub", caps_json);
var sid  = sandhi_wd_extract_session_id(sess);
sandhi_wd_navigate_to("https://grid.example/wd/hub", sid, "https://target.example");
sandhi_wd_find_element("https://grid.example/wd/hub", sid, "css selector", "#go");
# … all pinned, including sandhi_rpc_mcp_stream's SSE channel.

sandhi_rpc_clear_default_tls_policy("https://grid.example/wd/hub");  # when done
```

Same enforcement semantics as a request-attached policy: pin / mTLS / trust-store
enforced, conn not pooled, fail-closed if enforcement is unavailable. Plain-HTTP
endpoints (e.g. `http://127.0.0.1:4444` local drivers) are unaffected — the HTTP
layer ignores a policy when there is no TLS to enforce. Registry getters:
`sandhi_rpc_get_default_tls_policy(base_url)` (exact match) and
`sandhi_rpc_clear_all_default_tls_policy()` (it clears registered policies and leaves
registered options, with any policy set on them). Up to 16 distinct endpoints; `set`
returns `SANDHI_ERR_INTERNAL` when full. An RPC call whose registered policy cannot be
applied fails with `SANDHI_ERR_INTERNAL` rather than going out unpinned (1.14.1).

The same registry carries per-endpoint HTTP options since 1.14.1:
`sandhi_rpc_set_default_options(base_url, opts)` keeps a copy of `opts` (read/total
timeouts, a response-size cap, a pool, a stream idle turn) for every RPC call under
`base_url`, the MCP stream included; `opts = 0` removes it. RPC calls are unbounded by
default, so register options to bound them. Options registered for a more specific
endpoint replace a broader endpoint's options whole for the URLs under it.

The copy is of the options struct only, so `opts` itself may be freed or reused once
registered. A TLS policy or a pool set on it is kept by pointer: like a policy registered
with `sandhi_rpc_set_default_tls_policy`, it must stay valid (not freed, its arena not
reset) until the endpoint's options are removed or replaced, and until no RPC call that
may have picked it up is still running: a call takes the pointers when it starts and uses
them to its end (an MCP stream for as long as it runs), so removing the registration does
not reach a call already in flight.

A policy can also be set on registered options (`sandhi_http_options_tls_policy`).
Either way, **a policy fails closed down the tree**: a pin names the origin's identity,
which every path under the endpoint shares, so an RPC call carries the policy of the most
specific endpoint above it that has one, registered or set on that endpoint's options. At
one endpoint the registered policy wins over the one on its options. A more specific
registration replaces a policy only with a policy of its own, never with none:

```
sandhi_rpc_set_default_tls_policy("https://", org_trust);         # catch-all
var hub = sandhi_http_options_new();
sandhi_http_options_tls_policy(hub, grid_pin);
sandhi_http_options_total_ms(hub, 5000);
sandhi_rpc_set_default_options("https://grid.example/wd/hub", hub);
var slow = sandhi_http_options_new();
sandhi_http_options_total_ms(slow, 60000);                        # no policy
sandhi_rpc_set_default_options("https://grid.example/wd/hub/session/1/execute", slow);

# .../wd/hub/session/1/execute/sync   grid_pin, total_ms 60000
# .../wd/hub/session/1/url            grid_pin, total_ms 5000
# https://other.example/...           org_trust, no options
```

To give a sub-path another policy, register one for it or set one on its options
(`sandhi_tls_policy_new_default()` for the system trust store).

## Fail-closed semantics

When a policy demands enforcement the active TLS backend can't deliver, sandhi
**refuses** the connection rather than silently downgrading to a policy-unaware
one. `sandhi_tls_policy_enforcement_available()` is **backend-aware**:

- **SPKI pinning** (`_new_pinned()`) is enforced on the **native** default backend
  (`sandhi_tls_policy_pin_available()` → 1); on the deprecated libssl backend it is
  unavailable and fails closed.
- **Trust-store / mTLS** (`_new_trust_store()` / `_new_mtls()`) are enforced on
  **native** since 1.6.0 (cyrius 6.2.8). On the deprecated libssl backend mTLS is
  enforced, and since 1.14.1 a trust-store policy **fails closed**: libssl could only
  add the policy's CA to the system roots, so trust was never restricted there.

When a policy's enforcement is unavailable on the active backend,
`sandhi_conn_open_with_policy()` returns `0`. Check the classification:

```
var conn = sandhi_conn_open_with_policy(addr, port, 1, sni_host, pinned_policy);
if (conn == 0) {
    if (sandhi_conn_last_open_err() == SANDHI_CONN_OPEN_TLS) {
        # Policy enforcement unavailable; we refused rather than silent-downgrade.
    }
}
```

sandhi never silently downgrades an enforcing policy to a policy-unaware
connection. If you want best-effort default TLS with no enforcement requirement,
pass `sandhi_tls_policy_new_default()` explicitly.

## Default policy

For plain HTTPS (no pinning, no mTLS, no custom CA), the default policy goes
through stdlib `tls_connect` untouched and works on the native default backend.

## Constant-time fingerprint compare

`sandhi_fp_eq(a, b)` is constant-time: it normalizes both fingerprints and walks
the full length with XOR into an accumulator, no early-exit. Cert-pinning is
auth-adjacent — a timing side-channel can brute-force one byte at a time when
the per-attempt cost is sub-millisecond. For SHA-256 pins the search space is
large enough that timing doesn't matter in absolute terms, but defensive
compares should always be constant-time on principle.

## Encoding helpers

- `sandhi_fp_normalize(hex)` — strip delimiters, lowercase, reject non-hex bytes.
- `sandhi_fp_byte_length(hex)` — 32 for SHA-256, 20 for SHA-1, 0 on malformed. Only a
  SHA-256 pin can match: sandhi compares against the SPKI's SHA-256 digest.
- `sandhi_fp_encode_bytes(bytes, nbytes)` — raw digest → lowercase hex.
- `sandhi_fp_eq(a, b)` — constant-time equality.

SPKI bytes are read from the peer cert via stdlib `tls_get_peer_spki_der`
(backend-agnostic since 1.4.2), so SPKI pinning is enforced on the native
default backend.
