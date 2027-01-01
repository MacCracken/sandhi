# A program cannot ask for TLS 1.2, and a TLS failure gives no reason — fixed (1.15.0)

**Resolved:** ✅ sandhi 1.15.0 (2027-01-01): `sandhi_tls_policy_new_min_version`, and the reason, the alert and the version of a TLS connection. See *Resolution* at the end.
**Status when filed:** 🟡 **OPEN**
**Filed:** 2026-12-31
**Reporter:** voyager (a web browser in Cyrius, begun today)
**Severity:** Medium for a browser, low for the rest: servers that speak only TLS 1.2 cannot be reached, and there is no way
around it through sandhi.
**Version checked:** sandhi 1.14.16 (`dist/sandhi.cyr` of this tree) on cyrius 6.7.24, and as folded into cyrius 6.8.7: the same.

## 1. TLS 1.2

cyrius's client offers TLS 1.3 alone. ⛔ **That is decided and not what is asked about here**: "TLS 1.3 alone stays the default and
the using program asks for 1.2 itself" (6.7.22's D6, 2026-12-18; `tls_native_set_version_range`, `lib/tls_native_conn.cyr`).
The program asks in the hook before the handshake. A program over sandhi has no such hook: sandhi installs its own, and
neither the options nor the TLS policy have a word for the version.

Measured, all with valid certificates that curl and OpenSSL accept:

| Host | It speaks | sandhi |
|---|---|---|
| letsencrypt.org, www.howsmyssl.com | 1.3 | 200 |
| tls12.browserleaks.com (P-256), sha256 / rsa2048 / ecc256 / ecc384 / mozilla-modern.badssl.com | 1.2 only | `SANDHI_ERR_TLS` |
| `openssl s_server -tls1_3` with a certificate that is trusted | 1.3 | 200 |
| `openssl s_server -tls1_2` with the same one | 1.2 only | `SANDHI_ERR_TLS` |

By itself the stdlib answers -17 there (`TLS_ERR_ALERT`: the server's refusal), and its `tls_native_connect_12` gets as far as the
certificate with the three that were tried (tls12.browserleaks.com, sha256 and ecc256.badssl.com).

**Asked:** a way for the caller to allow it, off by default, say `sandhi_tls_policy_new_min_version_a(a, TLS_VERSION_1_2)` that
combines with the others as they do with each other. Since a client offers one version only, "1.2 allowed" means: 1.3 first, and
on the refusal once more with 1.2, on a new connection.

⛔ **The second try has to be the caller's choice, and only after that alert.** Somebody on the way who breaks the first
connection must not get the weaker one for it. RFC 8446's downgrade sentinel in the ServerHello's random does not help a
client that offers 1.2 alone the second time, so the caller should also be told which version it got.

## 2. Why it failed

These four answer the same, `SANDHI_ERR_TLS` with `sandhi_http_err_message` 0:

| Local server | What was wrong |
|---|---|
| a certificate that nobody trusts | the chain (`TLS_ERR_CERT_INVALID`) |
| a trusted one, asked for by another name | the name (`TLS_ERR_CERT_HOSTNAME_MISMATCH`) |
| one that speaks 1.2 only | the version (`TLS_ERR_ALERT`) |
| (not run: no usable clock, which on a machine that just booted is likely) | `TLS_ERR_CLOCK` |

⭐ All of them are refused, as they should be. But a browser has to tell its user which it was: "this site's certificate is
for another name" and "this site is too old" are not the same advice.

**Asked:** the stdlib's code beside the kind. `tls_native_get_last_error` has it at the moment of the failure. Either as a number
(`sandhi_http_tls_error(r)`) or as text in the message slot, which is there and empty.

## Until then

voyager says one sentence for all of them, and does not reach servers with 1.2 only.

## Resolution (1.15.0)

- **TLS 1.2 by the caller's word.** `sandhi_tls_policy_new_min_version(TLS_VERSION_1_2)` is a policy like the others. TLS 1.3 comes
  first for every server. Only after the alert protocol_version or handshake_failure does sandhi connect once more, with 1.2, and
  it says so (`TLS_FALLBACK_SCSV`, RFC 7507), so that nobody on the way can force 1.2 on a server that has 1.3.
- **Why it failed.** `sandhi_http_tls_error(r)` is the stdlib's `TLS_ERR_*`, `sandhi_http_tls_alert(r)` the alert's number,
  `sandhi_http_tls_version(r)` the version that was spoken.

Run against OpenSSL's server and a Python one that speak 1.2 alone, on both backends. A server that sends the warning
unrecognized_name (112) before its first answer still ends the second try: that is the TLS layer's, in cyrius.

It reaches voyager once a cyrius release re-vendors `lib/sandhi.cyr` from the 1.15.0 `dist/sandhi.cyr`; cyrius 6.8.9 is to do that.
