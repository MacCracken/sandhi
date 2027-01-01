# 0006 — The cookie jar

**Status**: Accepted
**Date**: 2027-01-01

## Context

voyager, a web browser in Cyrius, is the first consumer that talks to cookie-bearing sites. The
proposal had waited for one since 2026-06-23, because cookies are a standard with many edges: who
may set a cookie for whom, what another site's request may carry, and a list of public suffixes
that changes often. The maintainer asked for rules as browsers have them, by a setting and by
domain, and for sensible defaults that can all be changed.

RFC 10025 took the place of RFC 6265 in December 2026. It is what browsers do.

## Decision

One module, `src/http/cookie.cyr`, and one jar that a program makes and names in a request's options.
It follows RFC 10025, and where this record says so it is stricter.

1. **sandhi carries no list of public suffixes.** The program gives a function. Without one, a cookie
   goes to the very host that set it.
2. **A host's site bounds a cookie, not the name in `Domain` alone.** RFC 10025 asks whether the name in
   `Domain` is a public suffix. Below a suffix like `*.compute.amazonaws.com` a customer's host could
   then set a cookie for all of `amazonaws.com`, which is no suffix itself. sandhi walks up from the
   host; the first suffix on the way ends it. The same bound holds again when a cookie is sent.
3. **A rule judges the host that a request goes to**, when a cookie is taken and when one is sent. It does
   not judge the domain of the cookie.
4. **The jar's memory is the freelist's**, whatever allocator a request has.
5. **The jar joins at the redirect's hop.** Each hop asks it for a line of its own and gives it the
   answer. The caller's header block is never written.
6. **client.cyr reaches the jar through three function words**, which making a jar sets.

## Consequences

- **Positive**: a program without a jar has none of its code, its requests are the same byte for byte, and
  the bundles without the module (`rpc`, `discovery`) need nothing new.
- **Positive**: no cookie of one host can be carried to another by a redirect, for a hop never takes over
  the line of the one before.
- **Positive**: a blocked host is blocked whatever `Domain` a cookie has. `ads.example.com` gets no cookie of
  `example.com`.
- **Negative**: without the program's function, sites that share a login over several names do not work, and
  one owner of many names can push other sites' cookies out of a full jar. The guide says both.
- **Negative**: a jar has to be freed. It does not end with a request's arena.
- **Neutral**: a pool knows nothing of jars. A private window needs one of its own.

Stricter than RFC 10025, each for a reason: a cookie without a name may hold no `=` in its value, for it
would arrive as a cookie of another name; an answer over http never puts a `Secure` cookie out to make
room; at most 100 `Set-Cookie` fields of one answer are read; a path that the request gives is held to
1,024 bytes like one that the server gives.

## Alternatives considered

- **A list of public suffixes in sandhi.** It has thousands of lines, is older at every release than the one that is
  in use, and every program with a client would carry it. The program knows where its list comes from.
- **Refusing `Domain` without a check.** Then a site's cookie is lost, and its login with it. Keeping it for
  the host alone is narrower than what the server asked for, and never wider.
- **Judging a cookie's domain by the rules.** Then a block on `ads.example.com` would not hold against a
  cookie for `example.com`, which goes there too.
- **The jar in the request's allocator.** An arena's reset would take the jar with it, and neither an arena nor
  the heap overwrites a credential that has ended.
- **A tree or a map of cookies.** A jar has 3,000 at most by default. Walking an array of them takes a few
  microseconds, and a server that picks names to collide gains nothing.
