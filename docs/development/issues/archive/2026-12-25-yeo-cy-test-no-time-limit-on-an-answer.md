# An answer has no time limit: a slow reader holds its worker, and a `run_async` stop does not end in time — fixed (1.14.14)

**Resolved:** ✅ sandhi 1.14.14 (2026-12-26): `sandhi_server_options_answer_ms`, off by default; the guide and the stop promise say what bounds an answer. See *Resolution* at the end.
**Status when filed:** 🟡 **OPEN**. Asks for an option, off by default, and for corrections to the guide.
**Filed:** 2026-12-25
**Reporter:** yeo-cy-test (secureyeoman's Cyrius probe)
**Severity:** Medium. It takes an untrusted client and a route with a large answer. Nobody is known to have been hit.
**Version checked:** sandhi 1.14.13 (`fec4797`) on cyrius 6.8.3, and 1.14.10 on 6.7.24. Line numbers are 1.14.13's.

It follows `archive/2026-11-05-agnostic-idle-sockets-hold-the-worker-pool.md`, fixed in 1.14.0. That one covered a
client that stops reading. This one is about a client that keeps reading, slowly: it sets a receive buffer of 2,048
bytes, asks for a large answer and takes a few thousand bytes at a time. All runs were on Linux x86_64 over loopback.

## What happens

A stop of `run_async` can take far longer than the guide says. `docs/guides/server.md:296-297`: "A stop still waits for
the connections already accepted, each for its own `idle_ms` and `request_ms` at most." The comment at
`src/server/mod.cyr:2915-2916` says the same. With `idle_ms` 1 s, `request_ms` 2 s and one client reading a 2.8 MB
answer slowly, the server was still running 22 s after the stop, when the test ended. With a client that reads nothing
it ended after 1.1 s. Measured on both versions; 1.14.10's guide does not have the sentence yet. Both places go on to
say that the write of a response runs to completion, but not that nothing limits its time.

At the defaults, 128 slow connections hold the whole pool. With `run_pooled`, 128 workers, `idle_ms` 30 s,
`request_ms` 60 s and clients reading 3,000 bytes every 5 s, one more request had no answer after 65 s. With 127 such
clients it was answered at once. Measured on both versions.

`run_async` and `run_opts` need one such client (measured on both versions). `run` calls `run_opts`, and `run_tls` also
serves one connection at a time (read in the source, not run).

TLS is held too. Four TLS clients reading 3,000 bytes every 2 s, at the default `idle_ms`, held the 4 workers of a
`run_pooled_tls` for all 75 s of the test. At `idle_ms` 5 s they were cut off after about 15 s, but clients reading 3,000
bytes every 0.25 s held the workers for all 30 s of that test. Measured on 1.14.13. A TLS pool of 128 was not run.

The answer has to be larger than what the kernel takes at once. With 4 workers, `idle_ms` 1 s, `request_ms` 2 s and
clients reading 10 to 20 KB/s, one answer held its worker as follows (measured on 1.14.13, plaintext):

- Clients with `TCP_MAXSEG` 1448, the segment size of an Ethernet path (no real network was used): 32 KiB not at all,
  64 KiB 3.1 s, 128 KiB 9.2 s, 256 KiB to 1 MiB all 11 s of the test.
- Loopback's own 64 KB segments: up to 1 MiB not at all, 1.4 MB 2 to 3 s, 2 MB all 11 s of the test.

## To see it

Linux and Python 3.10 or later, in an empty directory, with `SANDHI` set to a sandhi checkout. The server listens on
127.0.0.1:39100. The first run takes about 26 s, all six about two minutes.

```sh
cp "$SANDHI/dist/sandhi-server.cyr" .
cat > cyrius.cyml <<'EOF'
[package]
name = "slow"
version = "0.1.0"
language = "cyrius"
cyrius = "6.8.3"
[deps]
stdlib = ["sync", "alloc", "tls", "net", "async", "thread", "sakshi", "atomic", "string", "freelist", "hashmap",
  "chrono", "syscalls", "result", "fmt", "str", "thread_local", "sigil", "fnptr", "io", "args"]
EOF
cat > main.cyr <<'EOF'
include "sandhi-server.cyr"
var g_body = 0;
var g_stop = 0;
fn handler(ctx, cfd, buf, len): i64 {       # GET /big: 2.8 MB; anything else: a short answer
    if (load8(buf + 5) == 98) { return sandhi_server_send_response(cfd, 200, "OK", "text/plain", g_body, 2800000, 0); }
    return sandhi_server_send_response(cfd, 200, "OK", "text/plain", "pong\n", 5, 0);
}
fn stop_after_3s(arg): i64 { sleep_ms(3000); g_stop = 1; println("stop flag set"); return 0; }
fn main(): i64 {
    alloc_init();
    args_init();
    g_body = alloc(2800000);
    memset(g_body, 120, 2800000);
    var o = sandhi_server_options_new();
    if (streq(argv(1), "default") == 0) {
        sandhi_server_options_max_conns(o, 4);
        sandhi_server_options_idle_ms(o, 1000);
        sandhi_server_options_request_ms(o, 2000);
    }
    if (streq(argv(1), "stop") == 0) { return sandhi_server_run_pooled(INADDR_LOOPBACK(), 39100, &handler, 0, o); }
    sandhi_server_options_stop_flag(o, &g_stop);
    thread_create(&stop_after_3s, 0);
    return sandhi_server_run_async(INADDR_LOOPBACK(), 39100, &handler, 0, o);
}
var r = main();
sys_exit_group(r);
EOF
cat > slow.py <<'EOF'
# python3 slow.py stop|pool|default [number of slow clients] [stall]      stall: they read nothing at all
import socket, subprocess, sys, threading, time
case, stall, stop = sys.argv[1], "stall" in sys.argv, sys.argv[1] == "stop"
clients, every, wait = {"stop": (1, 0.25, 22), "pool": (4, 0.25, 15), "default": (128, 5, 65)}[case]
clients = next((int(a) for a in sys.argv[2:] if a.isdigit()), clients)
got = [0] * clients
def get(path, timeout=None, rcvbuf=0):
    c = socket.socket()
    if rcvbuf: c.setsockopt(socket.SOL_SOCKET, socket.SO_RCVBUF, rcvbuf)
    c.settimeout(timeout)
    c.connect(("127.0.0.1", 39100))
    c.sendall(b"GET " + path + b" HTTP/1.1\r\nHost: a\r\n\r\n")
    return c
def slow(i):
    c = get(b"/big", rcvbuf=2048)
    while True:
        time.sleep(every)
        if not stall: got[i] += len(c.recv(3000))
srv = subprocess.Popen(["./srv", case], stdout=subprocess.PIPE)
time.sleep(1)
for i in range(clients): threading.Thread(target=slow, args=(i,), daemon=True).start()
srv.stdout.readline() if stop else time.sleep(1)        # the line is "stop flag set"
t = time.time()
try:
    srv.wait(wait) if stop else get(b"/", wait).recv(99)
    said = "server ended after" if stop else "another request answered after"
except (subprocess.TimeoutExpired, TimeoutError):
    said = "server still running after" if stop else "another request not answered after"
print(f"{case}, {clients} slow: {said} {time.time() - t:.1f} s (each slow client read {min(got)} to {max(got)} bytes)")
srv.kill()
EOF
cyrius build main.cyr srv
python3 slow.py stop
python3 slow.py stop stall
python3 slow.py pool
python3 slow.py pool stall
python3 slow.py default 127
python3 slow.py default                 # over a minute
```

The time counts from the stop, or from the other request, which is sent 1 s after the slow clients. On 6.8.3 (without
the build's own lines):

```
stop, 1 slow: server still running after 22.0 s (each slow client read 194649 to 194649 bytes)
stop, 1 slow: server ended after 1.1 s (each slow client read 0 to 0 bytes)
pool, 4 slow: another request not answered after 15.1 s (each slow client read 131161 to 131161 bytes)
pool, 4 slow: another request answered after 2.1 s (each slow client read 0 to 0 bytes)
default, 127 slow: another request answered after 0.0 s (each slow client read 0 to 0 bytes)
default, 128 slow: another request not answered after 65.1 s (each slow client read 26624 to 26713 bytes)
```

6.7.24 printed the same, except `26713 to 26713` in the last line; between runs the byte counts vary by up to 2 KB. For
6.7.24, `cyrius.cyml` pinned that version, and `sandhi-server.cyr` came from
`git -C "$SANDHI" show 1.14.10:dist/sandhi-server.cyr`.

## Cause

`_sandhi_server_arm_idle` (`src/server/mod.cyr:2232-2241`) sets `SO_SNDTIMEO` to `idle_ms`, which bounds one `send()`.
When it expires after some bytes have moved, the kernel returns a partial count and no error: on a plain socket with a
timeout of 1 s, `send` returned about 1.36 MB and then 8 to 9 KB at a time, each after about 1.0 s (measured).
`sock_send_all` (cyrius `lib/net.cyr:1021-1031`) then calls `send` again with a fresh timeout and has no clock of its
own. Over TLS, `mod.cyr:4948-4949` clears the deadline and the idle timeout before the handler runs.

Both are stated choices, made for streaming handlers, so the default can stay. What is missing is a way to choose
otherwise. `mod.cyr:2223-2225`: "A handler streaming to a slow but reading client is unaffected: the timeout runs only
while a write is blocked." `mod.cyr:4945-4946`: "clear it so a handler streaming a large response to a slow reader is
not cut off, and the idle timeout with it."

## Who is affected

Servers that untrusted clients can reach with no buffering proxy in front, and that give answers of the sizes above.
yeo-cy-test listens on loopback only. The others were read, not run, and the size of their answers was not checked:

- One connection at a time: bote 3.8.15 (`src/conn.cyr:177`), sit 1.13.5 (`src/serve.cyr:2391`), mneme 1.3.0
  (`src/mcp_server.cyr:371`), vidya 3.0.1 (`src/main.cyr:543`, on all interfaces). sit's
  `docs/development/state.md:269-270` expects a slow client to delay the next "by up to the 60 s request deadline".
- Pools: agnosai 2.9.1 (`src/server/serve.cyr:930`), agnostic 0.4.6 (`src/server/serve.cyr:749`).
- Loops of their own, which an option on sandhi's serve loops would not reach: daimon 2.5.6 (`src/server.cyr:314-316`,
  it relies on `SO_SNDTIMEO` for its blocking writes) and sit's TLS loop (`src/serve.cyr:2013`).

## Asked

1. An option that limits the time for an answer, off by default, for example `sandhi_server_options_answer_ms(opts, ms)`
   with 0 for none. Suggestion: apply it to each `sock_send_all` call of the send verbs. An event stream is then not cut,
   because each chunk has its own time. A prototype is below.
2. A correction of `docs/guides/server.md`. Lines 254-255 and 340 describe `idle_ms` as a read timeout; since 1.14.0 it
   is also the timeout of each `send()`. "Slowloris guard" (250) should say that neither bound limits a client that reads
   its answer slowly. `sandhi_server_options_max_conns_per_peer` (`mod.cyr:2000`, since 1.14.0) is nowhere in
   `docs/guides`.
3. The stop promise made true or reworded, in `server.md:296-297` and `mod.cyr:2915-2916`. It does not hold while an
   answer is written; while a request is read it was not tested. The limit of ask 1 would bound the stop for one large
   answer, but not for a handler that sends many pieces.

A limit ends each hold. It does not stop a client from connecting again, so a pool open to untrusted clients still needs
`max_conns_per_peer` beside it. `CLAUDE.md:200` says to wait for a second consumer before the public surface grows, and
this report is one consumer. That concerns ask 1 only.

### The prototype for ask 1

Plaintext only, with a fixed 3 s in place of the option, run on 1.14.13. In the directory from above:

```sh
sed -i 's/w = sock_send_all(/w = _hsv_send_all(/' sandhi-server.cyr
cat >> sandhi-server.cyr <<'EOF'
fn _hsv_send_all(fd, buf, len): i64 {
    var t0 = clock_now_ms();
    var off = 0;
    while (off < len) {
        if (clock_now_ms() - t0 > 3000) { return 0 - 110; }     # ETIMEDOUT
        var n = _net_os_send(fd, buf + off, len - off);
        if (n == 0 - 4) { continue; }                           # EINTR
        if (n < 0) { return n; }
        if (n == 0) { return 0 - 5; }
        off += n;
    }
    return len;
}
EOF
cyrius build main.cyr srv
python3 slow.py stop
python3 slow.py pool
```

```
stop, 1 slow: server ended after 1.1 s (each slow client read 24665 to 24665 bytes)
pool, 4 slow: another request answered after 2.1 s (each slow client read 24665 to 24665 bytes)
```

The `sed` changes ten of the 13 `sock_send_all` calls. The other three (`mod.cyr:1519`, `3187`, `3734`) send a short
fixed text. An event stream of eight chunks, one a second, arrived whole through the same prototype (measured with
another handler).

- A call can run over by up to one `idle_ms`, because the clock is read between sends.
- A handler that sends many pieces is not bounded in total, and one verb makes up to three such calls
  (`mod.cyr:1346-1350`). A handler that calls `sock_send` itself is not covered.
- The option is not built. The senders that take a `cfd` get no options, so the value needs a way to reach them.
- For TLS, only a limit on the whole answer was built and run:
  `tls_set_deadline(shim, (clock_now_ms() + 3000) * 1000000);` in place of `mod.cyr:4948-4949`, so the idle timeout stayed
  set too. It freed all four workers after 3.0 s, but it would cut an event stream. A deadline set before each `tls_write`
  (`mod.cyr:4425`) would match the plaintext form; that is not built.

## What a consumer can do meanwhile

- In a pool, set `max_conns_per_peer`. With a cap of 2 and 4 workers, a client at another address was answered at once
  and one at the same address got 503 (measured on both versions). It does not help against many addresses, and clients
  behind one NAT share it. In `run_async` one connection is enough to hold the server, so the cap does not help there.
  `run_opts` and `run_tls` ignore it (`mod.cyr:1998-1999`).
- Write a large answer in 16 KB pieces with `sandhi_server_conn_write` and check the clock between them. With a limit of
  3 s and `idle_ms` 1 s the worker was free after 3.1 s over plaintext and within 4.2 s over TLS (measured on both
  versions).

## Acceptance

- With the option at 3 s and `idle_ms` at 1 s, `slow.py stop` and `slow.py pool` report an end and an answer within 4 s.
  A slow reader holds `run_opts`, `run_tls` and a worker of `run_pooled_tls` no longer than that either.
- An event stream that runs longer than the option's value is not cut while its client reads.
- Without the option, answers are sent as today.
- The guide says what bounds the writing of an answer and what does not, and names `max_conns_per_peer`.

## Resolution (sandhi 1.14.14)

**1. The option:** `sandhi_server_options_answer_ms(opts, ms)`, 0 for none, which is the default. It bounds each write of the send verbs
and of `sandhi_server_conn_write`, in all five loops. The write fails then, `-EAGAIN` over plaintext and `TLS_ERR_TIMEOUT` over TLS, and
every later write on that connection fails at once (`-EAGAIN`, and `TLS_ERR_PROTOCOL` over TLS). The filing's program, with `sandhi_server_options_answer_ms(o, 3000)` beside its
options, on cyrius 6.8.4:

```
stop, 1 slow: server ended after 1.0 s (each slow client read 24665 to 24665 bytes)
pool, 4 slow: another request answered after 2.0 s (each slow client read 22617 to 22617 bytes)
default, 128 slow: another request answered after 2.0 s (each slow client read 0 to 0 bytes)
```

Without the option the six lines are the filing's.

- **How it reaches a sender that takes a `cfd`:** the loop leaves it in a thread-local slot for the time of the handler, with the
  connection it is for. A conn over TLS carries its own. So a handler that sends over plaintext from another thread than the one it was
  called on has no limit there.
- **Closer than the prototype:** the write is made on a non-blocking socket and waits with what is left of the time, so it does not run
  over by an `idle_ms`. With the defaults that would have been 30 s.
- **TLS:** a deadline on the session for each `tls_write`, taken away after it, so a stream that runs longer than the limit is not cut.
  The session keeps its idle timeout under a limit, because the socket's own does not apply to a write that has a deadline. Its close has
  the same time.
- A server that has a limit and finds no thread-local slot left does not start (`SANDHI_SERVER_FAIL_ALLOC`).

**2. The guide:** `docs/guides/server.md` has a section "Clients that read slowly" with both options, `max_conns_per_peer` among them, and
its lines on `idle_ms` say that it bounds a write too.

**3. The stop promise is reworded** in the guide and in `src/server/mod.cyr`, and in the comment on the stop flag, which said the same.

Not covered, as the filing says: a handler that sends many pieces is not bounded in total, one that calls `sock_send` itself not at all,
and a client that is cut can connect again.

Rows: `server/11414/answer_ms` and `answer_ms_main_thread` in `tests/server.tcyr`, and two in `tests/clock.tcyr` for a host with no readable
clock. A slow client over loopback in each of the five loops, a stop, an event stream and a large steady one that both last longer than the
limit, a client that reads nothing, one that never stops reading, a chunk, a handler that looks at no result. On agnos, where no socket is
non-blocking, the write is the bounded send of the stdlib's native TLS; no row runs there, and cyrius's fake agnos kernel shows it.
Twenty-eight planted faults each fail one or more.
