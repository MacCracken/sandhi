# A TLS server starts with a certificate or key it cannot use, and says nothing — fixed (1.14.14)

**Resolved:** ✅ sandhi 1.14.14 (2026-12-26): the call returns 1 with CONFIG before the port is opened. See *Resolution* at the end.
**Status when filed:** 🟡 **OPEN**. Which repair to take is the owner's choice (see *Asked*).
**Filed:** 2026-12-25
**Reporter:** yeo-cy-test (secureyeoman's Cyrius probe)
**Severity:** Low. A configuration mistake that only the clients see. Nothing is served with the bad credentials.
**Version checked:** sandhi 1.14.13 at `fec4797` on cyrius 6.8.3, and 1.14.10 on 6.7.24: the same on both. Line
numbers are those of 1.14.13 and 6.8.3.

## What happens (measured)

Give `sandhi_server_run_tls` or `sandhi_server_run_pooled_tls` a certificate or key that the TLS layer cannot use. The
server listens and keeps running, drops every handshake and prints nothing. The operator sees a running server; clients
see a reset connection. Paste this into an empty directory, with your sandhi checkout in the first line:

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
# usage: srv <port> <certificate file> <key file> [pooled]
fn handler(ctx, conn, buf, blen): i64 { sandhi_server_send_status_c(conn, 200, "OK"); return 0; }
fn main() {
    alloc_init(); args_init();
    var cn = 0; var kn = 0;
    var cert = file_read_whole(argv(2), &cn); var key = file_read_whole(argv(3), &kn);
    print("load_creds ", 11);     # this program asks the TLS layer; the loops below do not
    print_num(tls_native_server_load_creds(tls_native_new_server(cert, cn, key, kn))); println("");
    var o = sandhi_server_options_new(); sandhi_server_options_tls(o, cert, cn, key, kn);
    var rc = 0;
    if (argc() > 4) { rc = sandhi_server_run_pooled_tls(INADDR_LOOPBACK(), atoi(argv(1)), &handler, 0, o); }
    else { rc = sandhi_server_run_tls(INADDR_LOOPBACK(), atoi(argv(1)), &handler, 0, o); }
    print("returned ", 9); print_num(rc); print(", step ", 7); print_num(sandhi_server_last_failure(o, 0, 0)); println("");
    return rc;
}
var r = main();
sys_exit_group(r);
EOF
cat > try.sh <<'EOF'
try() {
  ./srv 39200 "$@" > out.txt 2>&1 & pid=$!
  sleep 1
  curl -s -o /dev/null --max-time 5 --cacert cert.pem https://localhost:39200/; code=$?
  if kill $pid 2>/dev/null; then state=running; else state=ended; fi
  wait $pid 2>/dev/null
  echo "$*: curl exit $code, server $state, it printed: $(cat out.txt)"
}
for a in "cert.der key.pem" "cert.pem key.pem" "cert.der junk.pem" "cert.der rsa.pem" \
  "cert.pem key.pem pooled" "cert.der junk.pem pooled"; do try $a; done
EOF
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -days 30 -subj /CN=localhost \
  -addext subjectAltName=DNS:localhost -keyout key.pem -out cert.pem 2>/dev/null
openssl x509 -in cert.pem -outform DER -out cert.der
openssl genrsa -out rsa.pem 2048 2>/dev/null
echo 'not a key' > junk.pem
cyrius build srv.cyr srv
sh try.sh
```

Output on 6.8.3 with 1.14.13, after the build's own lines (35 is curl's code for a failed handshake):

```
cert.der key.pem: curl exit 0, server running, it printed: load_creds 0
cert.pem key.pem: curl exit 35, server running, it printed: load_creds -6
cert.der junk.pem: curl exit 35, server running, it printed: load_creds -21
cert.der rsa.pem: curl exit 35, server running, it printed: load_creds -21
cert.pem key.pem pooled: curl exit 35, server running, it printed: load_creds -6
cert.der junk.pem pooled: curl exit 35, server running, it printed: load_creds -21
```

On 6.7.24 with a checkout of 1.14.10, and `cyrius = "6.7.24"`, the six lines are the same.

## Cause

- Before listening, both loops check only for null pointers (`src/server/mod.cyr:5025` and `:5274`).
- The credentials are first read in each connection's handshake. When they are refused, `tls_accept_alloc_in` answers 0,
  and `src/server/mod.cyr:4917` (`if (shim == 0) { return 0; }`) drops that without a log line or a failure record.
- The refusal could be known earlier. `tls_native_server_load_creds` returns -21 (`TLS_ERR_KEY_UNSUPPORTED`) or -6
  (`TLS_ERR_CERT_INVALID`), and its comment (cyrius `lib/tls_native_hs13.cyr:1814-1815`) says it is public so that a
  caller can fail "before accepting a connection, or once before it listens".

Two comments wrongly allow a PEM certificate: `src/server/mod.cyr:1695` ("leaf-first PEM or DER") and `:2014-2015`
("PEM or DER; the native stack auto-detects"). It gives -6, as above; only the key may be PEM.
`docs/guides/server.md:372-376` names the forms of the key and not that of the certificate.

## Who is affected

Nobody we know of today. In the local checkouts we searched, the callers of the two loops are yeo-cy-test, one agnosai
test, and sandhi's own programs and tests. yeo-cy-test turns its certificate into DER and checks the pair itself before
it starts. A consumer that trusts the comments and passes a PEM certificate gets the silent server.

## Asked

1. A TLS server that cannot use its credentials says so. We suggest A or B. Both were built in copies of 1.14.13 and
   run on 6.8.3, with the program above and with two of sandhi's test files.
2. The two comments and the guide say that the certificate is DER.

| | A: check before listening | B: log line at the refusal |
|---|---|---|
| the five refused cases above | returns 1, step 1 (`CONFIG`), port not opened | starts, one WARN per connection |
| DER certificate with its key | serves | serves, logs nothing |
| `tests/sandhi.tcyr`, 1137 rows | 10 fail | all pass |
| `tests/server.tcyr`, 314 rows | 6 fail | all pass |

**A**, after the null check in both loops:

```
    var pre: i64[4];
    pre[0] = cert; pre[1] = cert_len; pre[2] = key; pre[3] = key_len;
    if (tls_accept_alloc(0 - 1, &pre, 0, 0) == 0) {
        return _sandhi_server_set_failure(opts, SANDHI_SERVER_FAIL_CONFIG, 0);
    }
```

It is not ready to merge. The 16 rows start TLS loops with junk credentials on purpose (`tests/sandhi.tcyr:2028`,
`:2219`, `:2324`, `:2364`; `tests/server.tcyr:1875`, `:2074`). 13 of them expect another failure or a clean stop, and 3
limit what a start may keep on the global heap; the check keeps 816 to 1256 bytes per call, up to 2520 on the first.
So A needs changed tests and an arena (`tls_accept_alloc_in`); that form was not built.

**B**, for the `if` at `src/server/mod.cyr:4917`:

```
    if (shim == 0) {
        sakshi_warn("sandhi: the TLS certificate or key cannot be used, or memory is out", 67);
        return 0;
    }
```

The server still starts and serves nobody. Clients can fill the log, one line per refused connection; a line once per
server was not built. The message names memory because a full arena also makes `shim` 0 (read in the source, not run).

Neither was run on the libssl backend. Not asked here: cyrius takes a key for PEM only when its first byte is a dash,
so text before the `BEGIN` line gets the key refused; that is a separate matter in cyrius.

## What a consumer can do meanwhile

Make the certificate DER, as in the commands above. Before starting the loop, call `tls_native_server_load_creds` as
`srv.cyr` does, and stop when the answer is not `TLS_OK` (0). This is for the native backend, the default.

## Acceptance

- With A: the five refused cases end with `returned 1, step 1`, the port is never opened, and the first case still
  serves. A start keeps no more of the global heap than today.
- With B: the five refused cases log that the certificate or key cannot be used. The first case logs nothing.
- Both loops have test rows for a PEM certificate and a junk key. No comment or guide text allows a PEM certificate.

## Resolution (sandhi 1.14.14)

A, in an arena, in both loops and on both backends: `_sandhi_server_tls_start_check` runs before the socket is made. It makes a
session from the certificate and key as each connection does and ends it. The five refused cases print `returned 1, step 1` and
curl gets no connection (exit 7); the first case serves. A refused start keeps nothing: 42 of them left the global heap and the
freelist as they were.

Two cases the filing does not name are refused as well, because such a server serves nobody either (both measured on 1.14.13):

- A certificate with anything after it, a second one or a line end. The native stack sends the whole buffer as one certificate, and
  curl refuses it. The option's comment allowed a chain; it does not any more.
- `sandhi_server_run_pooled_tls` on the libssl backend, with any certificate. libssl works on the process's main thread only, and
  a worker makes each handshake.

The rows that started TLS loops with junk credentials use the fixtures' pair now: 13 of them failed with the check, and the three
that bound the heap pass with it as they were. New rows: `server/11414/tls_start` in `tests/server.tcyr`, 22 of them, for both loops,
with six planted faults that each fail one or more. The comments and `docs/guides/server.md` say what the certificate and the key
must be. The start does not log: the return value and `sandhi_server_last_failure` say it (sigil logs a WARN of its own for a key that
is not the certificate's).

The two libssl rows need `~/.cyrius/dlopen-helper`; where it is missing they skip by name.
