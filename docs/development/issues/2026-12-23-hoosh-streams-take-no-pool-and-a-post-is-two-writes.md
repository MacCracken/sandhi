# HTTP/1.1 round trips: streams take no pool, a POST goes out as two writes, and a failure does not say it was on a reused connection

**Filed:** 2026-12-23
**Reporter:** hoosh 2.15.5
**Severity:** performance. Nothing is wrong, and hoosh works around the second and third.
**Version checked:** measured with sandhi 1.14.10, which cyrius 6.7.24 folds into `lib/sandhi.cyr`. The source was read again at 1.14.11
(`095dae2`), and the line numbers are that commit's: all three are as they were.
**Status:** OPEN. hoosh stays on cyrius 6.7.24 for now, so a fix reaches it with its next pin, and nothing here is urgent.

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
