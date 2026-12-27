# The router's 405 carries no Allow, and no call answers HEAD with GET's Content-Length — fixed (1.14.14)

**Resolved:** ✅ sandhi 1.14.14 (2026-12-26): `Allow` on the 405, and `sandhi_server_send_head` / `_c` for a HEAD route. See *Resolution* at the end.
**Status when filed:** 🟡 **OPEN**. The first part needs no decision; the second does (see *Asked*).
**Filed:** 2026-12-25
**Reporter:** yeo-cy-test (secureyeoman's Cyrius probe)
**Severity:** Low. Nobody is blocked.
**Version checked:** sandhi 1.14.13 at `fec4797` on cyrius 6.8.3, and 1.14.10 on 6.7.24: the same on both. Line
numbers are those of 1.14.13.

## What happens (measured)

1. A path that exists, asked with a method it has no route for, gets a 405 without `Allow`. RFC 9110
   15.5.6: "The origin server MUST generate an Allow header field in a 405 response".
2. HEAD on a path with a GET route gets that 405. RFC 9110 9.1: "All general-purpose servers MUST support the methods
   GET and HEAD."
3. A route can be registered for `"HEAD"` and is dispatched, but no public sender builds GET's head with GET's
   `Content-Length` and leaves out the body. The senders send the body too (forbidden by 9.3.2), or
   `Content-Length: 0` (forbidden by 8.6 when GET's length is another), or no length (allowed by 8.6).

Paste this into an empty directory, with your sandhi checkout in the first line:

```sh
SANDHI=/path/to/sandhi
cat > cyrius.cyml <<EOF
[package]
name = "repro"
cyrius = "6.8.3"
[deps]
stdlib = ["string", "fmt", "alloc", "io", "syscalls", "args", "str", "net", "tls"]
[deps.sandhi]
path = "$SANDHI"
modules = ["dist/sandhi-server.cyr"]
EOF
cat > srv.cyr <<'EOF'
# /ping has a GET route only. The others are HEAD routes, one for each thing a handler can send.
fn h_get(c, fd, b, n, p): i64 { return sandhi_server_send_response(fd, 200, "OK", "text/plain", "pong\n", 5, 0); }
fn h_empty(c, fd, b, n, p): i64 { return sandhi_server_send_response(fd, 200, "OK", "text/plain", "", 0, 0); }
fn h_nolen(c, fd, b, n, p): i64 { return sandhi_server_send_chunked_start(fd, 200, "text/plain", 0); }
fn h_raw(c, fd, b, n, p): i64 {
    var head = "HTTP/1.1 200 OK\r\nContent-Type: text/plain\r\nContent-Length: 5\r\nConnection: close\r\n\r\n";
    return sock_send_all(fd, head, strlen(head));
}
fn main() {
    alloc_init();
    var r = sandhi_router_new(0);
    sandhi_router_add(r, "GET",  "/ping",  &h_get);
    sandhi_router_add(r, "HEAD", "/same",  &h_get);
    sandhi_router_add(r, "HEAD", "/empty", &h_empty);
    sandhi_router_add(r, "HEAD", "/nolen", &h_nolen);
    sandhi_router_add(r, "HEAD", "/raw",   &h_raw);
    return sandhi_server_run(INADDR_LOOPBACK(), 39210, &sandhi_server_router_handler, r);
}
var r = main();
sys_exit_group(r);
EOF
cat > try.sh <<'EOF'
./srv & pid=$!
sleep 1
ask() {   # -X HEAD, not -I: curl then prints a body if one comes
  echo "$1 $2: $(curl -s -i -X $1 --max-time 5 http://127.0.0.1:39210$2 | tr -d '\r' | tr '\n' '|')"
}
ask POST /ping
for p in ping same empty nolen raw; do ask HEAD /$p; done
kill $pid
EOF
cyrius build srv.cyr srv
sh try.sh
```

Output on 6.8.3 with 1.14.13, after the build's own lines, with `|` for a line end:

```
POST /ping: HTTP/1.1 405 Method Not Allowed|Content-Length: 0|Connection: close||
HEAD /ping: HTTP/1.1 405 Method Not Allowed|Content-Length: 0|Connection: close||
HEAD /same: HTTP/1.1 200 OK|Content-Type: text/plain|Content-Length: 5|Connection: close||pong|
HEAD /empty: HTTP/1.1 200 OK|Content-Type: text/plain|Content-Length: 0|Connection: close||
HEAD /nolen: HTTP/1.1 200 OK|Content-Type: text/plain|Transfer-Encoding: chunked|Connection: close||
HEAD /raw: HTTP/1.1 200 OK|Content-Type: text/plain|Content-Length: 5|Connection: close||
```

On 6.7.24 with a checkout of 1.14.10, and `cyrius = "6.7.24"`, the output is the same. The pooled, the pooled TLS and
the async loop answer POST, HEAD and OPTIONS on a GET route with the same 405, on both versions.

## Cause

- The dispatchers compare the method exactly, `src/server/mod.cyr:3745` (fd) and `:4819` (conn). HEAD never tries GET.
- The 405 leaves through the status senders (`:3753`, `:4826`). Their head builder `_hsv_status_head_a` (`:1145`)
  takes no extra headers, so `Allow` has no way in.
- `_hsv_response_head_a` (`:1121`) builds the head a HEAD answer needs, but it is private, and its callers
  `sandhi_server_send_response_a` (`:1215`) and `sandhi_server_send_response_c_a` (`:4757`) send the body when the
  length is above 0.

`docs/guides/server.md:225-226` and the comment at `src/server/mod.cyr:3678-3679` describe the 405. Neither says that
leaving out `Allow` or HEAD was a decision.

## Who is affected

The router's only user outside sandhi, in the local checkouts we searched, is yeo-cy-test, and it is not blocked. Two
servers with their own routing do these things themselves (read in the source, not run). agnosai 2.9.1 writes the HEAD
head by hand, so that a load balancer's `HEAD /health` gets a 200 (`src/server/serve.cyr:677-728`), and adds `Allow` to
its 405s (`src/server/router.cyr:207-226`), as bote 3.8.15 does (`src/auth.cyr:246-266`). A change in sandhi's router
would not reach either of them.

## Asked

**1. `Allow` on the router's 405**, with the methods of every route that matches the path, in both dispatchers.

Suggestion: a helper that walks the table again, and the 405 sent through the response sender with that line as
`extra_headers`. Built in a copy of 1.14.13 for the conn dispatcher only, about 27 lines, and run on 6.8.3: a POST to a
GET route got `Allow: GET, HEAD` (the copy also had the fallback below; without it the line must say `GET`), and a
`Content-Type` the 405 does not have today. For a path with its own HEAD route the line was `GET, HEAD, HEAD`, so a
repeated name has to be dropped. The fd dispatcher was not built, and sandhi's own tests were not run with it.

**2. A way to answer HEAD**, one of these. We prefer the first.

*a. A public head-only sender*, for fd and conn: `_hsv_response_head_a` with GET's length, and nothing after it. HEAD
routes are then registered by hand. It could also replace agnosai's hand-written head, which would make a second
consumer (`CLAUDE.md:200`), though agnosai has not asked. Not built.

*b. A fallback*: HEAD on a path without a HEAD route runs the GET route, and only the head is sent. It helps users of
the router only. Built for conn handlers, about 45 lines, as a transport that passes the head on and drops the rest:
on 6.8.3 `HEAD /ping` gave 200, `Content-Length: 5` and no body, over plaintext and TLS. It was not built for fd
handlers, which write to the socket themselves, so there is no transport to put it in.

**Warning for b: a write after the head must fail.** The first prototype dropped those bytes and reported success. A
handler that streams until a write fails, as the guide tells it to (`docs/guides/server.md:206-208`), then never ends.
Measured on 6.8.3 with one pooled worker and a GET route that sends an event every 100 ms: after one `curl -I` the
handler was still running and the next request had no answer in 15 s. That is worse than the 405. In a second copy a
write after the head answers `-EPIPE`: the handler ended and the next request got its 200 at once. The price, also
measured: `sandhi_server_send_response_c` then answers -32 for a HEAD whose GET has a body, so a handler that logs
failed sends logs each one.

## What a consumer can do meanwhile

- HEAD: register a HEAD route and write the head by hand (`/raw` above; on a conn, with `sandhi_server_conn_write`).
  An fd route can also send it without a length (`/nolen`); there is no conn form of that call.
- `Allow`: register the path for each other method and send a 405 with `Allow` in `extra_headers` (run on 6.8.3 for
  POST).

## Acceptance

- `POST /ping` above gets `Allow: GET` (`GET, HEAD` with b), and so does `HEAD /ping` unless b is taken. A path with
  several routes names each method once. Both dispatchers have a test row.
- With a: a HEAD route can send GET's `Content-Length` and no body, on an fd and on a conn.
- With b: HEAD on a GET route gives 200, GET's `Content-Length` and no body; a path's own HEAD route still wins; a
  test row shows that a handler which streams until a write fails ends after a HEAD.
- The guide says what a 405 carries and how HEAD is answered.

## Resolution (sandhi 1.14.14)

**1. `Allow`, in both dispatchers.** The 405 names the method of every route that matches the path, each once, in the order they were
registered. Nothing else of the answer changed: it goes out through the status head, so it has no `Content-Type`. `try.sh` prints for
the first two lines:

```
POST /ping: HTTP/1.1 405 Method Not Allowed|Content-Length: 0|Allow: GET|Connection: close||
HEAD /ping: HTTP/1.1 405 Method Not Allowed|Content-Length: 0|Allow: GET|Connection: close||
```

**2. The first way, a public sender of the head alone:** `sandhi_server_send_head` for an fd and `sandhi_server_send_head_c` for a conn,
each with an `_a` form. It is `sandhi_server_send_response`'s head with GET's length and nothing after it. A negative length means
that it is not known, and the head names none (RFC 9110 §8.6 allows that; a GET that streams has no length). HEAD routes are
registered by the application. The router does not run a GET route for HEAD.

A 405 or a 404 that does not fit in the request arena is answered 500, as a path that does not fit has been since 1.14.11. The
connection was closed with no answer before.

Rows: `server/11414/allow_and_head` in `tests/server.tcyr`, 27 of them, over both dispatchers and over TLS, with eleven planted faults
that each fail one or more. `docs/guides/server.md` says what a 405 carries and how HEAD is answered.
