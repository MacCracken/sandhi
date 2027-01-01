# Cookies

A **cookie jar** reads the `Set-Cookie` fields of the answers, keeps what its rules allow, and
writes the `Cookie` line of the requests that follow. It works by RFC 10025, which took the
place of RFC 6265 in December 2026. Since 1.15.0.

No request has a jar unless the program gives it one. Without one sandhi sends and keeps no
cookie, as before.

## A jar on a request

```
var jar = sandhi_cookie_jar_new();
var opts = sandhi_http_options_new();
sandhi_http_options_follow_redirects(opts, 1);
sandhi_http_options_post_redirect_get(opts, 1);      # a form's 302 means "now look here"
sandhi_http_options_cookies(opts, jar);

sandhi_http_post_opts("https://example.com/login", 0, form, form_len, opts);
var r = sandhi_http_get_opts("https://example.com/account", 0, opts);   # with the session
...
sandhi_cookie_jar_free(jar);       # overwrites every cookie
```

- It works with every verb that takes options: `_opts`, `_auto` and `_retry`, over HTTP/1.1 and
  HTTP/2, downloads and streams, and JSON-RPC through
  `sandhi_rpc_set_default_options`.
- **On every hop of a redirect** the next request gets the cookies of its own address, and what the
  redirect set is taken first. So a login that answers 302 works. Nothing of the first host goes
  to the second.
- Every answer counts, a 404 and a 401 too. One that sandhi refuses as malformed sets nothing.
- **A cookie belongs to a host, not to a port** (RFC 10025 §8.5). Every port of the host gets it, and two
  services on one machine see each other's. `http://127.0.0.1./`, an address with a dot behind it, has
  no cookies: it is a name that a nameserver is asked for.
- **Headers that hold a `Cookie` of your own go out as they are**, without the jar's. What the
  answer sets is taken all the same.
- When the line does not fit in the request's allocator, the request is `SANDHI_ERR_INTERNAL`
  and nothing is sent: without its session it would be another request.
- A jar is not in any request's memory. It outlives your arenas and `alloc_reset()`, and ends with
  `sandhi_cookie_jar_free`. Threads may share it. No request may be on it when you free it, and
  no options that name it may be used again, those of a registered RPC endpoint among them.

For a request that sandhi does not make itself, a WebSocket's handshake or
`sandhi_h2_request` by hand, ask the jar: `sandhi_cookie_jar_line_a(a, jar, method, url, opts)` is the
value of the `Cookie` header or 0, and `sandhi_cookie_jar_take(jar, url, headers, opts)` takes what
the answer sets. Write `https` for `wss` in the URL.

## What a new jar does

| | by default | to change it |
|---|---|---|
| whose cookies | those of the page's own site, once you name the page | `SANDHI_COOKIE_OPT_TAKE` |
| `Domain=example.com` | the cookie stays with the host that set it | `sandhi_cookie_jar_suffix_check` |
| no `SameSite` | counts as `Lax`; `SameSite=None` needs `Secure` | `SANDHI_COOKIE_OPT_SAME_SITE` |
| `Secure` | over https alone | `SANDHI_COOKIE_OPT_SECURE`: also over http to this machine |
| one cookie | 4,096 bytes for name and value | `SANDHI_COOKIE_OPT_MAX_BYTES` |
| how many | 50 a domain, 180 a site (with a check), 3,000 in the jar | `_PER_DOMAIN`, `_PER_SITE`, `_TOTAL` |
| one `Cookie` line | 8,190 bytes, 256 cookies | `SANDHI_COOKIE_OPT_SEND_BYTES` |
| how long | 400 days at most | `SANDHI_COOKIE_OPT_MAX_AGE`, in seconds |
| lists of domains | empty | `sandhi_cookie_jar_rule` |

`sandhi_cookie_jar_set(jar, option, n)` sets an option. It answers 0, or -1 when `n` is out of its range,
and then nothing changes.

Where there is no room, the cookie that was not used for the longest time goes, in a domain or a site
first one without `Secure`. An answer over http can never replace, hide, end or put out a `Secure`
cookie.

## `Domain`, and the check for public suffixes

With `Domain=example.com` a site asks that its cookie goes to all hosts below `example.com`. The same
field could say `Domain=co.uk`. What the public suffixes are is a list that changes often, so
sandhi does not carry one. Give the jar a function that knows:

```
# not 0 when `name` is a public suffix. `name` is in lower case and has a dot in it.
fn is_suffix(ctx, name) { return map_has(ctx, name); }

sandhi_cookie_jar_suffix_check(jar, &is_suffix, suffixes);
```

- **With the check** a cookie may be for the host's *site* and for what is below it. The site is one
  label more than the longest public suffix in the host's name: `example.co.uk` for
  `www.example.co.uk`.
- **Without it** a cookie goes to the very host that set it, whatever its `Domain` says. Many sites
  that share a login over several names need the check.
- Taking the check away later, or loading a saved file into a jar without one, makes no cookie wider.
- A program that reads a list with wildcards and exceptions settles them in its function.
- ⚠ **Without the check nothing groups hosts.** Somebody who owns a domain can fill the jar from
  sixty of its names, and the longest unused cookies of other sites go. The limit of 180 a site
  is the answer to that, and it needs the check.

## The page's site, for a browser

A cookie is another site's when a picture, a script or a frame from elsewhere sets it. sandhi does not
know what the page is, so say it with the request:

```
sandhi_http_options_cookie_site(opts, page_url);      # the URL in the address bar; not copied
```

| the request | of the page's site, or no page named | another site's, part of the page | another site's, and it loads a page |
|---|---|---|---|
| cookies are taken | all | none | all |
| sent: `SameSite=None` | yes | only with `SANDHI_COOKIES_ALL` or an allow rule | yes |
| sent: `Lax`, or none given | yes | no | with GET, HEAD, OPTIONS and TRACE |
| sent: `Strict` | yes | no | no |

- `sandhi_http_options_cookie_page_load(opts, 1)` says that the request loads a page. Name the page with
  the link then, and no page when the user typed the address.
- `""` is a page of no site: everything is another site's. A frame inside a foreign page is such a
  case.
- http and https are two sites when you give a URL. A bare host (`"example.com"`) leaves the scheme
  out of it.
- Without a check for public suffixes only the page's own host, and names below it, are its site.
- Each hop of a redirect is judged by its own address and its own method.

A program that talks to one API names no page, and keeps what its server sets.

## Rules

```
sandhi_cookie_jar_rule(jar, SANDHI_COOKIE_BLOCK, "ads.example.com");         # it and what is below it
sandhi_cookie_jar_rule(jar, SANDHI_COOKIE_ALLOW, "=login.example.com");      # that host alone
sandhi_cookie_jar_rule(jar, SANDHI_COOKIE_SESSION_ONLY, "shop.example");     # kept, never saved
```

- The rule with the longest name that fits the host counts, then the jar's setting. So "take none, but
  allow example.com" and "take all, but block ads.example.com" both work.
- For one name a block counts before a session rule, and that before an allow.
- **The host of the request is judged, both ways.** A blocked host gets no cookie of its parent, and
  cannot set one for it.
- An allow also lets another site's cookies in. It does not lift `SameSite`, which is the server's word.
- A rule holds from the next request or answer on. It takes nothing out of the jar:
  `sandhi_cookie_jar_remove(jar, "example.com")` does, in the same two spellings, and with 0 for all.
- `sandhi_cookie_jar_rule_remove` takes a rule away, `sandhi_cookie_jar_rules_a` lists them, for the
  program's settings.

What was refused, and why:

```
fn refused(ctx, why, host, name, name_len) { ... }        # why: SANDHI_COOKIE_WHY_*
sandhi_cookie_jar_on_refused(jar, &refused, 0);

var rule[8];
var verdict = sandhi_cookie_jar_judge_a(a, jar, url, opts, &rule);      # the verdict, and the rule's text
```

Your function gets the name and never the value. It may use the jar.

## Saving

```
var text = sandhi_cookie_jar_save_a(a, jar);          # a cstr
var n = sandhi_cookie_jar_load(jar, text, len);       # how many, or -1 when it is no saved jar
```

sandhi opens no file. **Whoever can read the text can use the sessions in it.** Give the file to its owner
alone (mode 0600), write it beside the old one and rename it.

- Cookies without an end are not in it: they are for the session. Nor are those that a rule blocks or
  holds to the session, nor the rules and the options.
- A line that is damaged is left out. So is a last line without its end: a file that was cut short never
  gives half a credential.

`sandhi_cookie_jar_list_a(a, jar)` is a vec of copies, for a window that shows them:
`sandhi_cookie_name`, `_value`, `_domain`, `_path`, `_expires`, `_flags`. `SANDHI_COOKIE_F_HTTP_ONLY` in the flags
means that a browser must not hand the cookie to a script.

## Cookies in memory

The jar overwrites a cookie before it gives its memory back: when it is replaced, ended, put out or
removed, and when the jar is freed. What it hands out is yours: a line in the request's allocator and in
the request itself, as an `Authorization` header is, the list, and the saved text. A program that wants
those gone gives its requests an arena and overwrites it.

## A private window

Give it a jar of its own **and a connection pool of its own**. Two jars never share a TLS session, but a
pool hands a connection to whoever asks for its host.

## A clock that is not set

A jar needs the time to end a cookie. Where the clock reads less than 2027-01-01, as on a board without a
battery before it is set, the time counts as not known. Cookies are then kept for the session, but for
those that are over by any clock, and the ends in a loaded file stay as they are.
