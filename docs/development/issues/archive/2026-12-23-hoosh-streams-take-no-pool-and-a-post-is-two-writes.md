# HTTP/1.1 round trips: streams take no pool, a POST goes out as two writes, and a failure does not say it was on a reused connection

**Filed:** 2026-12-23
**Reporter:** hoosh 2.15.5
**Severity:** performance. Nothing is wrong, and hoosh works around the second and third.
**Version checked:** measured with sandhi 1.14.10, which cyrius 6.7.24 folds into `lib/sandhi.cyr`. The source was read again at 1.14.11
(`095dae2`), and the line numbers are that commit's: all three are as they were.
**Resolved:** ✅ sandhi 1.14.12 (2026-12-23), all three asks. See *Resolution* at the end.
**Status when filed:** OPEN. hoosh stays on cyrius 6.7.24 for now, so a fix reaches it with its next pin, and nothing here is urgent.

Measured with hoosh's `scripts/distance.py`: a TLS 1.3 server 40 ms away (there and back), and the time a request takes on top of the server's own.

| | round trips | ms |
|---|---:|---:|
| as it is, any request on a new connection | 4.3 | 175 |
| with `TCP_NODELAY` set from outside | 3 | 143 |
| and on a pooled connection | 1 | 41 |

## 1. The stream verbs on a pool

`sandhi_http_options_pool` is honoured by the buffered verbs only. `_sandhi_stream_opts_mode_a` (`src/http/stream.cyr`) opens a connection for each
stream and closes it at the end. For a chat gateway most requests are streams, and each pays two round trips and a handshake.

**Asked:** a stream takes a connection from the pool in its options, and gives it back when its framing is complete (chunked, or a length that was met), under
the conditions a buffered answer has (`_sandhi_http_exchange_keepalive_rc_a`: no `Connection: close`, 2xx or 3xx, nothing held in the TLS layer). A
stream that the consumer stops, or that is cut, closes its connection as now.

## 2. The head and the body in one write, or `TCP_NODELAY`

An HTTP/1.1 POST is two writes: `src/http/client.cyr:855` and `:860`, `src/http/stream.cyr:722` and `:732`. Nagle's algorithm holds the second back until
the first is acknowledged. On a new connection that is one round trip. On a pooled one it can be up to 40 ms more, for the peer's delayed
acknowledgement: at a distance of 80 ms a pooled POST took 201 ms where 82 is possible, and at 6 ms it was no faster than one on a new
connection. h2 has set `TCP_NODELAY` since 1.13.6 for the same reason.

hoosh sets the option itself, from its TLS read transport, when it sees a connection's first record.

**Asked:** the option on HTTP/1.1 connections too, or one write for a small body.

## 3. Whether a failed request was on a reused connection

A POST that fails on a pooled connection is rightly not sent again: `SANDHI_ERR_CONNECT` or `SANDHI_ERR_TLS` comes back. The caller cannot tell that from
the same failure on a new connection, where trying again means something else. hoosh asks the private `_sandhi_pool_has_idle` before the request and
looks at the time it took.

**Asked:** one accessor on the response that says "this was a reused connection, and nothing of an answer had come". `_sandhi_http_exchange_keepalive_rc_a`
knows both where it makes the error.

## Resolution (sandhi 1.14.12)

All three asks shipped. Measured over a loopback with 20 ms of delay each way (netem, a round trip of 40 ms), 1 KB bodies,
medians of nine, three runs that agree to 2 ms:

| | 1.14.11 | 1.14.12 |
|---|---:|---:|
| POST or stream, new connection, plaintext | 120 ms | 80 ms |
| POST or stream, new connection, TLS 1.3 | 207 ms | 126 ms |
| POST, pooled connection, plaintext and TLS | 121 ms | 40 ms |
| stream, a pool in its options, plaintext | 120 ms | 40 ms |
| stream, a pool in its options, TLS | 207 ms | 40 ms |

1. **The stream verbs on a pool: shipped.** With `sandhi_http_options_pool` a stream takes an idle connection and gives it
   back when its framing is complete, under the buffered verbs' own rule (one function decides for both). The trailers of a
   chunked body are read first. A stream the consumer stops, or that is cut or times out, closes its connection. A callback
   that answers `0` at its last event stops the stream, so its connection is closed: answer `1` there to keep it.
2. **`TCP_NODELAY`: shipped, on every connection the client opens.** One write for a small body was measured beside it and
   left out. The option alone takes every case to its round trips. One write alone left a new TLS connection at 207 ms (the
   request waited for the handshake's last flight to be acknowledged) and a 40 KB body on a pooled one at 121 ms.
3. **The accessor: `sandhi_http_err_reused(r)`.** 1 when the request failed on a reused connection and no byte of an answer
   had come, for a response, a stream result and an `_auto` request on h2; else 0. A timeout there is 1 too: the error kind
   tells it apart.

**What hoosh can drop** at the pin that carries this (cyrius 6.8.2 re-vendors `lib/sandhi.cyr`): setting `TCP_NODELAY` from
its TLS read transport, and the `_sandhi_pool_has_idle` call and the clock around a request. What it adds: the pool in its
streams' options.
