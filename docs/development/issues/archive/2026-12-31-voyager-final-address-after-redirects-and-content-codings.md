# A followed redirect does not say where it ended, and no call undoes a `Content-Encoding` — fixed (1.15.0)

**Resolved:** ✅ sandhi 1.15.0 (2027-01-01): `sandhi_http_url`, `sandhi_http_options_content_decoder` and `sandhi_http_options_post_redirect_get`. See *Resolution* at the end.
**Status when filed:** 🟡 **OPEN**
**Filed:** 2026-12-31
**Reporter:** voyager (a web browser in Cyrius, begun today)
**Severity:** Low. voyager does both itself, and nobody is blocked. Any caller that reads a document rather than an API
meets the first one.
**Version checked:** sandhi 1.14.16 (`dist/sandhi.cyr` of this tree, run on cyrius 6.7.24), and 1.14.10 as folded into
6.7.24: the same on both. Line numbers are those of 1.14.16.

## What happens (measured)

A server on 127.0.0.1 that answers `/old` with 301 to `/new/page.html`, `/gz` with a gzip body when the request accepts
one, and `/form` with 302 to `/thanks`:

| Call | Answer |
|---|---|
| GET `/old`, `follow_redirects` on | 200, the body of `/new/page.html`. Nothing in the response says that this is its address |
| GET `/gz` with `Accept-Encoding: gzip` in the caller's headers | 200, 37 bytes that begin `31 139`: the gzip member as it came |
| GET `/gz`, no header from the caller | 200, 480 bytes: sandhi sends `Accept-Encoding: identity`, so it is right, and 13 times as large |
| POST `/form` with `a=1`, `follow_redirects` on | `POST /thanks` with `a=1` again |

## 1. The address of the answer

`_sandhi_http_follow_a` (`src/http/client.cyr:1633`) has it in `u` when it returns, and drops it. `SandhiRespOff` has no
field for it. A page's relative links, its pictures and its style sheets are relative to the address it was served from
(RFC 3986 5.1.3), so a caller that lets sandhi follow resolves every one of them against the wrong base.

**Asked:** a field in the response and an accessor, say `sandhi_http_url(r)`: the address of the request that this
response answers, also when no redirect was followed, and in the two answers that end a chain early (the https → http
refusal, and a `Location` that does not fit). It has to live as long as the response, so in the same allocator.

**Until then** voyager leaves `follow_redirects` off and follows by itself, and so has to repeat the rules that sandhi
already has: the downgrade, the headers that must not cross to another host, 303.

## 2. A body with a content coding

A caller that asks for gzip gets it, still compressed, with `sandhi_http_body_len` the compressed length. That is
documented (`client.cyr:273-280`, "gzip we can't decode"), and for JSON between services it does no harm. Of ten public
sites that voyager asked today, nine sent gzip.

This one is a question of what sandhi wants to be, so no shape is asked for, only a decision:

- **It stays the caller's.** Then a line in the guide would help, that `max_response_bytes` counts the compressed bytes and
  the caller needs a limit of its own for the rest (sankoch's `*_capped` calls have one).
- **A hook in the options**, as the resolver has: sandhi hands the body and the coding to it. No dependency on sankoch.
- **sandhi decodes**, with sankoch's profile. Then every consumer links an inflate, which is why it is the last here.

## 3. A question: POST after 301 and 302

sandhi keeps the method and the body, as its header comment says (`client.cyr:1019-1020`), and RFC 9110 15.4.2 / 15.4.3
allow either. Browsers, curl and Rust's reqwest send GET. A form that is answered with 302, which is how most of the web
answers one, is sent twice by sandhi. rasayan's port met the same difference in October. Is it meant to stay? If so, an
option for the other reading would do.

## Also of interest to voyager

`proposals/2026-06-23-cookie-jar.md`: a browser needs one. It would be its first consumer.

## Reproduce

`srv.py`, any Python 3:

```python
import http.server, gzip
class H(http.server.BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"
    def log_message(self, *a): pass
    def out(self, code, body, hd=()):
        self.send_response(code)
        for k, v in hd: self.send_header(k, v)
        self.send_header("Content-Length", str(len(body))); self.end_headers(); self.wfile.write(body)
    def answer(self, body=b""):
        if self.path == "/old": return self.out(301, b"", [("Location", "/new/page.html")])
        if self.path == "/gz":
            t = b"<p>hello</p>" * 40
            if "gzip" in self.headers.get("Accept-Encoding", ""): return self.out(200, gzip.compress(t), [("Content-Encoding", "gzip")])
            return self.out(200, t)
        if self.path == "/form": return self.out(302, b"", [("Location", "/thanks")])
        self.out(200, (self.command + " " + self.path + " body=" + body.decode()).encode())
    def do_GET(self): self.answer()
    def do_POST(self): self.answer(self.rfile.read(int(self.headers.get("Content-Length", 0))))
http.server.ThreadingHTTPServer(("127.0.0.1", 18941), H).serve_forever()
```

The client, with `sandhi` in `[deps] stdlib` or a `path` to this tree:

```
fn put(s): i64 { return file_write(1, s, strlen(s)); }
fn show(what, r): i64 {
    put(what); put(": status "); print_num(sandhi_http_status(r));
    put(", "); print_num(sandhi_http_body_len(r)); put(" bytes: ");
    file_write(1, sandhi_http_body(r), sandhi_http_body_len(r));
    return put("\n");
}
fn main() {
    alloc_init();
    var o = sandhi_http_options_new();
    sandhi_http_options_follow_redirects(o, 1);
    show("GET /old", sandhi_http_get_opts("http://127.0.0.1:18941/old", 0, o));
    var h = sandhi_headers_new();
    sandhi_headers_add(h, "Accept-Encoding", "gzip");
    show("GET /gz", sandhi_http_get_opts("http://127.0.0.1:18941/gz", h, o));
    show("POST /form", sandhi_http_post_opts("http://127.0.0.1:18941/form", 0, "a=1", 3, o));
    return 0;
}
var r = main();
sys_exit_group(r);
```

## Resolution (1.15.0)

- **The address.** `sandhi_http_url(r)`, for a response and for a download's result, after a redirect and without one.
- **A packed body.** The program gives a function, `sandhi_http_options_content_decoder(opts, fn, ctx, max_bytes)`, and sandhi
  calls it for each coding with a limit for the result. Without one a packed body comes as it came. sandhi has no coding of
  its own, so a program without that function does not grow.
- **A POST after 301 and 302** stays a POST, which is what an API that has moved needs. With
  `sandhi_http_options_post_redirect_get(opts, 1)` it goes on as a GET, as in browsers and curl.

The program of this filing, run verbatim against its server, prints the same lines as above, so no default changed. With the
three calls it has the final address, the 480 bytes that sankoch unpacked, and `GET /thanks`.

It reaches voyager once a cyrius release re-vendors `lib/sandhi.cyr` from the 1.15.0 `dist/sandhi.cyr`; cyrius 6.8.9 is to do that.
