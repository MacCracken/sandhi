# A pool cannot be ended: closed and dropped, it leaves its routes on the freelist

**Filed:** 2026-12-24
**Reporter:** agnosai 2.9.0
**Severity:** low. Three small blocks for each route of each pool that was dropped, for the life of the process.
**Version checked:** sandhi 1.14.12 (`78bf676`) with cyrius 6.8.2, and 1.14.10 with cyrius 6.7.24: the same on both. The line numbers
are 1.14.12's.
**Wanted for:** the sandhi that cyrius 6.8.4 folds.
**Resolved:** ✅ sandhi 1.14.13 (2026-12-25): `sandhi_http_pool_free(p)`. See *Resolution* at the end.
**Status when filed:** OPEN.

## What happens

`sandhi_http_pool_close` closes a pool's idle connections and leaves the pool usable, so each route keeps its key, its list and the
list's room for its next put (1.14.1, 1.14.5). That is right for a pool that goes on. A pool made for one job is closed and dropped with
the arena it was made in, and those three are freelist blocks (`_sandhi_pool_route_key_fl`, `_sandhi_pool_route_list_new`,
`src/http/pool.cyr:255` and `:269`), so the arena does not take them with it. The sweep that would give them back (`:447`) runs from a
later put, and there is none. There is no call that ends a pool.

agnosai's load tester makes a pool for each simulated user, for one route, and drops it when the user is done. Every run leaves three
blocks a user.

## To see it

[`../repros/2026-12-24-a-closed-pool-keeps-its-routes.cyr`](../repros/2026-12-24-a-closed-pool-keeps-its-routes.cyr): 100 pools, each with one
request, closed, and its arena reset. `fl_live_count()` is 300 higher after them, and the program exits 1.

## What would do

A `sandhi_http_pool_free(p)`: close, then give each route back with `_sandhi_pool_route_free` and clear the map. Tried from outside, in a
copy of the repro, that leaves 0 blocks for the 100 jobs. Two things it should say or settle:

- the pool must be in no other thread's hands, as with any free;
- a pool with h2 routes was not tried. Their keys and conns are in the pool's allocator, so the arena should take those, but a conn's
  HPACK tables are on the freelist, which `close` empties (`src/http/h2/pool_glue.cyr`).

Taking the route's key and list from the pool's allocator again would also do for this case, but it brings back what 1.14.5 fixed: a
long-lived pool on the global heap that keeps every host it ever met.

## Until then

Nothing: agnosai closes the pool and accepts the three blocks.

## Resolution (sandhi 1.14.13)

**`sandhi_http_pool_free(p)`**, the name asked for. It closes the pool, then gives back everything the pool made: each HTTP/1.1 route's
key and list, the h2 routes and the connections their promotions built, both maps, the lock and the struct. It answers 0, for a null pool
too. In the repro, put it where the marked line has `sandhi_http_pool_close(p);`: `blocks left by 100 jobs: 0`, exit 0. As filed, with the
close, the repro still counts 300: a close keeps the routes for the pool's next put, which is right for a pool that goes on.

The two things to say or settle:

- **Threads.** The pool must be the caller's alone: no request, stream or close on it in another thread, and none after it. Nor may options
  that name it be used again, those registered for an RPC endpoint included.
- **h2 routes.** The close does empty the HPACK tables, and an arena takes the rest. But a table that had grown past 16 entries after the
  program started a thread kept its lists on the global heap, for good. Those lists are freelist blocks now, and are given back when the
  connection is retired. A pool on an allocator that frees (`fl_allocator()`, which the guide advises inside `alloc_push` scopes) gets
  every block back too. An h2 connection that a promotion built belongs to the pool that built it: end another pool that also holds it first.

Rows: `alloc/11413/pool_free_before_threads` and `alloc/11413/pool_free` in `tests/alloc.tcyr`. 100 pools of ten routes leave 0 blocks, and
20 HTTP/1.1 routes with ten h2 ones leave 0 in an allocator that counts. Guide: `docs/guides/connection-pool.md`, *Ending a pool*.

**What agnosai changes**, at the pin that carries this (cyrius 6.8.4 re-vendors `lib/sandhi.cyr`): `sandhi_http_pool_free` for the
`sandhi_http_pool_close` that ends a simulated user's pool, before the arena's reset.
