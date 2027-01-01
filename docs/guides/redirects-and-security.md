# Redirects and security

sandhi does not follow HTTP redirects by default. Opt in when you want to; sandhi's
follower is bounded, security-aware, and refuses protocol downgrades.

## Opt in

```
var opts = sandhi_http_options_new();
sandhi_http_options_follow_redirects(opts, 1);
sandhi_http_options_max_hops(opts, 5);  # default; override if needed

var resp = sandhi_http_get_opts(url, 0, opts);
```

By default, `max_hops = 5`. The follower honors 301, 302, 303, 307, 308.

On exceeding `max_hops`, sandhi returns the last redirect response unchanged —
the caller sees a 3xx with a `Location` header. On a hop with no `Location`
header, sandhi also stops and returns that response.

## Where the answer came from

`sandhi_http_url(r)` is the address of the request that the response answers (since
1.15.0). After a followed redirect that is the last target, and a document's relative
links, pictures and style sheets resolve against it.

```
var r = sandhi_http_get_opts("http://example.com/old", 0, opts);   # 301 to /new/page.html
var base = sandhi_http_url(r);                  # "http://example.com/new/page.html"
```

- It is there without a redirect too, and then it is the URL that you gave. It is a copy,
  in the response's allocator: it lives as long as the response does.
- It holds no `#fragment`. One is never sent, so keep your own.
- Where a chain ends early it is the address of the 3xx that you get: at a refused
  downgrade, at a `Location` that cannot be followed or does not fit in memory, and when the
  hops run out. Where a request fails it is the address that was tried last.
- The same call answers for a download's result (`sandhi_http_download*`), for the `_auto`
  and `_retry` verbs, and for an answer over HTTP/2. It is 0 for a stream, which follows
  nothing.

## The method of the next request

`303 See Other` rewrites the method to `GET` and drops the body on the next hop; a
`HEAD` stays a `HEAD` (since 1.14.11: through 1.14.10 it became a `GET`, whose body the
caller had not asked for). This matches RFC 9110 §15.4.4. `301 / 302 / 307 / 308`
preserve method and body.

**A POST after 301 and 302.** RFC 9110 allows two readings, and sandhi has both (since
1.15.0):

| | After 301 or 302 a POST is | For |
|---|---|---|
| the default | a POST again, with its body | an API that has moved: the call arrives |
| `sandhi_http_options_post_redirect_get(opts, 1)` | a GET without the body | a web form, whose 302 means "done, now look here": browsers and curl do it so |

The GET also goes without the headers that were about the body: every `Content-*`, `Digest`,
`Repr-Digest`, `Last-Modified`, `Expect` and `Trailer`. With the option on they stay behind
after a 303 too; without it a 303's GET still has them, as it always had. Other methods, and
307 and 308, are the same with and without the option.

## 0.9.0 security model

Two defenses apply per-hop:

### https → http downgrade: refused

If the current URL is HTTPS and the `Location` points to HTTP, sandhi **refuses to
follow**. The function returns the redirect response with `err_kind` set to
`SANDHI_ERR_TLS`, so the caller sees the refusal rather than transparently leaking
credentials in plaintext to an attacker-controlled `Location:`.

```
if (sandhi_http_err_kind(resp) == SANDHI_ERR_TLS
 && sandhi_http_status(resp) >= 300 && sandhi_http_status(resp) < 400) {
    # The server redirected us from https to http; we refused.
}
```

This is informed by the curl CVE-2025-0167 / 14524 cluster lessons. Rationale:
any secret your code sent to an HTTPS origin was bound to that origin; handing it
to an HTTP follower defeats the transport guarantee.

### Cross-authority sensitive-header strip

When a redirect crosses authorities (different scheme, host, or port), sandhi
strips three headers from the follow-up request:

- `Authorization`
- `Cookie`
- `Proxy-Authorization`

A caller's secret was bound to the origin it was presented to; the redirect
target may be hostile. Each hop is compared with the hop before it, and once
the headers are stripped they stay stripped for the rest of the chain: a later
hop that comes back to the original authority does **not** get them back (the
safe reading of the spirit of RFC 7235 §2.2, which does not mandate either). A
caller that needs them on such a hop follows that redirect itself (see below).

"Same authority" = same scheme + same host + same port. `http://a.com/` →
`http://a.com:8080/` is cross-authority (different port).

The streaming download (`sandhi_http_download*`) follows redirects under the
same two rules.

### With a cookie jar

A jar in the options (`sandhi_http_options_cookies`, since 1.15.0) is no header of yours, and nothing
of it is stripped or carried on. Each hop asks it for the cookies of its own address, and gives it
what the answer sets before the next hop is made. So a login that answers 302 works, and a cookie
of one host never goes to another. A `Cookie` of your own in the headers keeps the jar's out until
it is stripped; from there on the jar's go. See [Cookies](cookies.md).

## When NOT to use redirect following

Auth flows where the `302` is expected to honor the `Authorization` header won't
work through sandhi's follower — the header gets stripped on the cross-authority
hop, and the downstream service will see an unauthenticated request.

In those cases, either:

- Re-architect to handle the redirect explicitly: disable following, inspect the
  `Location` yourself, decide whether to re-auth for the new origin, then issue
  the second request with appropriate credentials.
- Keep the auth flow within a single authority (same host+port) so the
  strip-on-cross-authority rule doesn't fire.

Never work around this by forking the follower with the strip disabled —
silently forwarding secrets across origins is a real-world vulnerability.

## Interaction with timeouts

Each hop gets a **fresh `total_ms` budget**. A 5-hop chain with
`total_ms = 10000` can consume up to ~50 s of wall time if every hop takes the
full 10 s. To bound the end-to-end time, lower `max_hops` or enforce a wrapping
deadline in your caller.

Per-op knobs (`connect_ms`, `read_ms`, `write_ms`) apply to each hop
independently — each fresh TCP/TLS handshake re-honors `connect_ms`.

## Interaction with the pool

Pool + follow_redirects work together. Each hop takes/puts against the pool
per-route, so redirects between the same authority reuse conns cleanly.
Redirects across authorities open fresh conns (different route key).
