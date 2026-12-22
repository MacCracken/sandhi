# sandhi's static data alone nearly fills cyrius's 128 KiB static-data advisory, so a consumer with any tables crosses it — routed upstream (1.14.0)

**Status:** ✅ **CLOSED at sandhi 1.14.11** (cyrius 6.8.0): the stdlib's share more than halved, and cyrius 6.7.21 drops static data no reachable code uses under `CYRIUS_DCE=1`; see *Measured at 1.14.11*. Filed against sandhi as folded into cyrius 6.7.18's stdlib (`lib/sandhi.cyr`), measured 2026-11-17.
**Filed:** 2026-11-17, by **pramana** (Rust → Cyrius port, M7 part b: the AI client, `pramana/src/ai_sandhi.cyr`,
whose `[lib.ai]` profile a consumer builds with `include "lib/sandhi.cyr"`).
**Affects:** every consumer whose own static data (tables, `.bss` buffers) is over about 3.9 KB.
**Severity:** Low to medium. The build succeeds, but the compiler prints
`warning: large static data (N bytes) — consider alloc() for buffers >4KB`, and projects that gate on a
warning-free `cyrius test` (pramana does) can't test a sandhi call beside their own code in one binary.

## The numbers

`size` on three x86_64 ELF builds, each with the project's stdlib leaves:

| Binary | `.bss` |
|---|---|
| one `sandhi_http_post` call and nothing else | 127,168 bytes |
| pramana's library alone (its correctly rounded primitives' tables, the special functions', the pools) | 97,728 bytes |
| both | 215,392 bytes, and the advisory fires |

The advisory fires above 131,072 bytes, so sandhi alone leaves 3,904 bytes for its consumer. A consumer of pramana's
`[lib.ai]` bundle can't be warning-free, and nor can any consumer that carries a few KB of tables.

## Proposed

Either of:
- **sandhi:** allocate its large static buffers (the TLS record buffers and tables, the connection pools) at first use
  through `alloc_via`, so a binary that links sandhi carries them only when it opens a connection;
- **cyrius:** let a project raise the advisory's threshold, or exempt one included file from it, in `cyrius.cyml`.

## What pramana does meanwhile

pramana tests sandhi's transport in a binary of its own, `tests/ai_sandhi.tcyr` (sandhi, the error codes and the
transport, 127 KB), and the rest of its AI client over a recorded-response transport in `tests/ai.tcyr`, without
sandhi. Its ledger lists this request under "Also filed, with no stand-in" (`pramana/docs/development/
pramana-port-plan.md` §10).

## Measured at 1.14.0 (cyrius 6.7.18, x86_64, `size`)

| Binary | `.bss` |
|---|---|
| an empty program, built with sandhi's `[deps].stdlib` | 123,872 B |
| one `sandhi_http_post` call through `dist/sandhi.cyr` | 126,992 B (sandhi's share: 3,120 B) |
| `--no-deps`, `syscalls` + `alloc` + `lib/tls.cyr` | 114,176 B (`lib/sigil.cyr` alone: 108,416 B) |
| `--no-deps`, `syscalls` + `alloc` + `lib/sakshi.cyr` | 11,408 B |
| `--no-deps`, `syscalls` + `alloc` | 2,336 B |

The static data is the stdlib's, mostly what `lib/tls.cyr` brings with sigil, and the compiler keeps unreferenced
static data under DCE. sandhi owns no large static buffer: its own globals come to about 3 KB and its fn-local arrays
are on the stack. So the first proposal has nothing to move in sandhi. The fix is cyrius's: reclaim unreferenced
`.bss` under DCE, have sigil allocate its scratch at first use (its one large top-level array is `_p1305_state`,
10,752 B; the rest of its 108 KB was not attributed here), or let a project raise the advisory's threshold, as the
second proposal asks. Needs a cyrius-side filing; sandhi's roadmap records it under *Not sandhi's slot*.

## Measured at 1.14.11 (cyrius 6.8.0, x86_64, `size`)

| Binary | `.bss` | with `CYRIUS_DCE=1` |
|---|---|---|
| an empty program, built with sandhi's `[deps].stdlib` | 54,312 B (it was 123,872 B) | 6,248 B |
| one `sandhi_http_post` call through `dist/sandhi.cyr` | 57,464 B (it was 126,992 B) | 40,552 B |

sandhi's own share is 3,152 B, and a consumer has about 73 KB of static data of its own before the
131,072 B advisory; neither build prints it. What was cyrius's to fix is fixed there: the stdlib carries
less, and since 6.7.21 dead-code elimination drops the static data nothing reachable uses. sandhi still
owns no large static buffer. pramana's combined binary was not rebuilt here: most of one would now be its
own 97,728 B of tables, less whatever `CYRIUS_DCE=1` finds unused.
