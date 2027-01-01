# Proposal: cookie jar

**Filed**: 2026-06-23 (consolidated out of the roadmap's wait-for-second-consumer list; moved from `docs/development/requests/` at 1.10.11)
**Touches**: `src/http/` (new module) + redirect-follow in `src/http/client.cyr`
**Status**: ✅ shipped at **1.15.0** (2027-01-01): `src/http/cookie.cyr`. [ADR 0006](../../../adr/0006-the-cookie-jar.md) has the decisions, the [guide](../../../guides/cookies.md) what a program does with it. It follows RFC 10025, which took the place of RFC 6265 in December 2026. `Domain` cookies: with the program's own check for public suffixes, else a cookie stays with the host that set it. What the program is told of a refused cookie is the reason and the name; the rule that did it is `sandhi_cookie_jar_judge_a`'s answer. Beside the list below: 180 cookies a site, 400 days at most.

## Ask

A client-side cookie store (RFC 6265): capture `Set-Cookie` from responses,
attach matching `Cookie` headers on subsequent requests to the same
origin/path, honour `Domain` / `Path` / `Secure` / `HttpOnly` / `Max-Age` /
`SameSite`, and thread the jar through redirect-follow.

## Rules: which cookies are taken (the maintainer, 2026-12-31)

"sandhi should have some white / black listing abilities so that cookies can be restricted by settings or domain like
traditional browsers". Part of 1.15.0. The shape below is a draft, settled in the design before code.

- **A setting for the whole jar**: take every cookie, take none, or take none from another site than the page's (a
  third-party cookie). sandhi does not know what the page is, so the caller names its site with the request; without a name
  no request counts as third-party, and the guide says so.
- **Rules by domain**: allow, block, or allow for this session (never written out). A rule for `example.com` holds for its
  subdomains too, or for that host alone when it is written so.
- **Which rule wins**: a rule before the jar's setting, the more specific domain before the wider one, and block before allow
  for the same domain. So "take none, but allow `example.com`" and "take all, but block `ads.example.com`" both work.
- **Both directions**: a blocked cookie is not stored, and one that is already in the jar is not sent. A rule that is added
  later takes effect with the next request; removing what is stored is a call of its own, for one domain or for all.
- **On every hop**: a redirect is judged by the host that it goes to, in the buffered client and in the download.
- **What the caller can ask**: whether a cookie was refused and by which rule, and the list of the rules, so that a browser can
  show and save its settings. sandhi reads and writes no settings file.

### What a new jar does until it is told otherwise

"We might want to give some sensible default though, obviously that [can] be changed" (the maintainer, 2026-12-31). Each line
is an option of the jar.

- **No client has a jar unless the program makes one**: a request without one sends and keeps no cookie, as today.
- **Cookies of the page's own site are taken, those of another site are refused**, once the caller names the site. A client
  that names none, such as a service that talks to one API, keeps what its server sets.
- **A cookie without `SameSite` counts as `Lax`**, and `SameSite=None` needs `Secure`, as in today's browsers.
- **`Secure` cookies go over https alone**, and an http answer cannot set or replace one.
- **A `Domain` cookie stays with the host that set it**, unless the program gave a check for public suffixes.
- **Limits**: 4,096 bytes for a cookie, 50 for a domain, 3,000 in the jar; the oldest unused one goes first.
- **No rule lists are filled in**: which domains are blocked is the program's or its user's choice.

## Why it waited (design risks to settle when building)

No AGNOS consumer talks to a cookie-bearing API — AGNOS service-to-service
traffic is token/header-authenticated, not cookie-session. RFC 6265 is a
well-known **regret-magnet** (eTLD+1 public-suffix handling, `SameSite`
evolution, jar-scoping edge cases); building it without a real consumer
shape invites a surface that's wrong for whoever eventually needs it.

## The use it was waiting for

A consumer that must drive a cookie-session web API. Scope the jar to that
consumer's actual cookie semantics rather than a full RFC 6265
implementation up front.
