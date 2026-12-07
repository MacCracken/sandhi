# Idle sockets hold every pooled worker, and idle_ms does not bound the wait — fixed (1.14.0)

**Discovered:** 2026-11-05, by agnostic's 0.2.2 audit. **Severity:** High for a server reachable by
untrusted clients. **Affects:** sandhi 1.13.7, `sandhi_server_run_pooled`, `_sandhi_server_wait_request`
(`src/server/mod.cyr:698`). **Status:** ✅ **FIXED at sandhi 1.14.0.**

One connection holds one worker while it is read. As many idle TCP connections as workers delay every
other client until the request budget ends, and reconnecting then holds the server down indefinitely.
Measured with 16 workers: `/health` waited 59.6 s at the default budget, and 15.0 s with `request_ms` at
15000.

Setting `idle_ms` to 2000 changed nothing (59.7 s): `_sandhi_server_wait_request` polls for the whole
time left to `deadline_ms`, so the per-read idle limit is never reached.

**Ask:**
1. Make the wait honour `idle_ms`: `min(left, idle_ms)`.
2. A per-peer connection cap, which is what closes this.
3. `SO_SNDTIMEO` on accepted sockets, so a client that stops reading cannot hold a worker in a send.

**agnostic meanwhile** sets `request_ms` to 15 s and tells operators to put a buffering proxy in front.

## Resolution (sandhi 1.14.0)

All three asks:
1. **The wait honours `idle_ms`.** `_sandhi_server_wait_request_i` waits at most `idle_ms` at a time; a peer silent
   that long is answered 408 and its worker freed. With one worker and one idle connection, a request behind it is
   answered in under 2 s (it waited out the 60 s budget).
2. **A per-peer cap:** `sandhi_server_options_max_conns_per_peer(opts, n)` (default 0, no cap). In `run_pooled` and
   `run_pooled_tls` (and per batch in `run_async`) a connection past the cap for its IPv4 peer is refused at accept:
   503 on plaintext, closed on TLS.
3. **`SO_SNDTIMEO` on accepted sockets:** `idle_ms` is also the send timeout, so a client that stops reading cannot
   hold a worker in a blocked write; the send verbs report the failure to the handler.

Rows: `server/1140/idle_conn_frees_worker`, `send_timeout_frees_worker`, `per_peer_cap` (the first two
mutation-checked). Once a cyrius release re-vendors 1.14.0, agnostic can set `max_conns_per_peer` and relax its 15 s
`request_ms`.
