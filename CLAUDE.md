# sandhi — Claude Code Instructions

> **Core rule**: this file is **preferences, process, and procedures** —
> durable rules that change rarely. Volatile state (current version,
> module line counts, fold-into-stdlib status, active consumers, in-flight
> milestones) lives in [`docs/development/state.md`](docs/development/state.md).
> Do not inline state here.

## Project Identity

**sandhi** (Sanskrit सन्धि — *junction, connection, joining*) — service-boundary layer for AGNOS. Named 2026-04-24 (formerly the "services" / "service mesh" placeholder in both agnosticos and cyrius roadmaps).

- **Type**: Library
- **License**: GPL-3.0-only
- **Language**: Cyrius (toolchain pinned in `cyrius.cyml [package].cyrius`)
- **Version**: `VERSION` at the project root is the source of truth
- **Genesis repo**: [agnosticos](https://github.com/MacCracken/agnosticos)
- **Standards**: [First-Party Standards](https://github.com/MacCracken/agnosticos/blob/main/docs/development/applications/first-party-standards.md) · [First-Party Documentation](https://github.com/MacCracken/agnosticos/blob/main/docs/development/applications/first-party-documentation.md)

## Goal

Be the one place AGNOS consumers go for service-to-service communication — HTTP client + JSON-RPC + WebSocket + TLS policy + service discovery — composed cleanly on top of the thin stdlib primitives.

Stdlib carries the primitives; sandhi carries the patterns. Same relationship sakshi has to tracing, mabda to GPU, sankoch to compression. Scaffolded as a sibling crate; **folded into stdlib at the v5.7.0 clean-break fold (sandhi 1.0.0)** per [ADR 0002](docs/adr/0002-clean-break-fold-at-cyrius-v5-7-0.md). Now in **post-fold maintenance** — patches land here first, all five dist bundles regenerate, and a small cyrius slot refreshes `lib/sandhi.cyr` from `dist/sandhi.cyr`.

## Current State

> Volatile state — module line counts, fold-into-stdlib status, in-flight
> consumer pins (yantra / sit-remote / ark-remote / daimon), migration
> status of `lib/http_server.cyr` — lives in
> [`docs/development/state.md`](docs/development/state.md).

This file (`CLAUDE.md`) is durable rules.

## Scaffolding

Project was scaffolded with `cyrius init sandhi` on 2026-04-24. **Do not manually create project structure** — use the tools. If the tools are missing something, fix the tools.

## Quick Start

```bash
cyrius deps                                                # resolve stdlib deps
cyrius build programs/smoke.cyr build/sandhi-smoke        # build (link proof, native TLS — no flag)
cyrius test tests/sandhi.tcyr                              # unit tests — run each suite: sandhi / h2 / alloc / rpc / server / client / h2_live / stream / discovery .tcyr (backend-agnostic; no -D)
cyrius lint src/*.cyr                                      # static checks
CYRIUS_DCE=1 cyrius build programs/smoke.cyr build/sandhi-smoke  # release-parity build
cyrius build -D CYRIUS_TLS_LIBSSL programs/smoke.cyr build/sandhi-smoke-libssl  # deprecated libssl opt-in
cyrius fuzz                                                # fuzz harnesses (fuzz/*.fcyr) — gating in CI
bash scripts/programs-compile-check.sh                     # every programs/*.cyr builds (CI gate)
bash scripts/surface-link-check.sh                         # every src fn links under DCE (CI gate)

# Regenerate the dist bundles — ALL FIVE, every release. Bare `cyrius distlib`
# does only dist/sandhi.cyr; `--all` (cyrius 6.5.x+) does base + every profile.
cyrius distlib --all
cyrius lib sync                                            # refresh ./lib from the pin
```

> **TLS backend (native is the no-flag default since cyrius 6.1.21 / sandhi 1.4.9):**
> sandhi defaults to the **native** TLS backend with **no flag** — native is
> compiled in by default and `-D CYRIUS_TLS_LIBSSL` is the explicit opt-out to the
> deprecated libssl fdlopen bridge (`sandhi_tls_use_libssl()`). Legacy
> `-D CYRIUS_TLS_NATIVE` is a no-op alias. This is the inverse of the 1.4.5–1.4.8
> convention (`-D CYRIUS_TLS_NATIVE` was required to *get* native; cyrius ≤ 6.1.20
> was still `#ifdef CYRIUS_TLS_NATIVE`, so a no-flag build then resolved to libssl).
> See [architecture/004](docs/architecture/004-native-tls-default.md).

## Architecture

Module responsibilities (file list in `state.md`):

- **`src/main.cyr`** — public API / library root. Top-level verbs + version. No top-level `main()` (library, not binary).
- **`src/error.cyr`** — unified error kinds across submodules (SANDHI_ERR_PARSE, CONNECT, TLS, TIMEOUT, REMOTE, PROTOCOL, AUTH, DISCOVERY, INTERNAL).
- **`src/http/client.cyr`** — full HTTP client. Absorbs the cyrius-roadmap `lib/http.cyr depth` item.
- **`src/http/headers.cyr`** — header management.
- **`src/rpc/mod.cyr`** — JSON-RPC dialects (WebDriver, Appium, MCP). Absorbs the RPC-grade side of the `lib/json.cyr depth` item.
- **`src/discovery/mod.cyr`** — service discovery (mDNS, daimon-registered, chained fallback). The genuinely new surface.
- **`src/tls_policy/mod.cyr`** — cert pinning, mTLS, trust store + TLS backend selection (`sandhi_tls_use_native` / `_use_libssl` / `_backend` / `_native_available`). Wraps stdlib `lib/tls.cyr`. sandhi defaults to the **native** backend with no flag (polarity inverted past 1.4.7); `-D CYRIUS_TLS_LIBSSL` is the deprecated opt-in. Transport details live in stdlib; sandhi's hook-surface contract is unchanged across the swap. See [architecture/004](docs/architecture/004-native-tls-default.md).
- **`src/server/mod.cyr`** — canonical home of the HTTP server surface (lifted from `lib/http_server.cyr` at M1). Stdlib deletes its copy at Cyrius v5.7.0 per [ADR 0002](docs/adr/0002-clean-break-fold-at-cyrius-v5-7-0.md); until then, stdlib 5.6.YY emits a deprecation warning on include.

## Key Constraints

- **Compose, don't reimplement.** Stdlib primitives (`http.cyr`, `ws.cyr`, `tls.cyr`, `json.cyr`, `net.cyr`) already exist; sandhi wraps them with policy + dialect + pooling + discovery layers. Do not fork the primitives into sandhi — if a primitive needs work, that's a stdlib patch, not a sandhi feature.
- **`lib/http_server.cyr` migration is lift-and-shift first, enhance second.** The verbatim lift into `src/server/mod.cyr` landed at M1 (v0.2.0). Routing / middleware layer on top in later milestones. No stdlib-side alias — stdlib deletes its copy in the v5.7.0 clean-break fold per [ADR 0002](docs/adr/0002-clean-break-fold-at-cyrius-v5-7-0.md). No architectural rework mid-migration.
- **No FFI.** Sandhi imports stdlib `lib/tls.cyr` (and other stdlib net primitives) and never opens its own dlopen / fdlopen path. Whether stdlib's `tls.cyr` is fdlopen-libssl-backed or native is a stdlib implementation detail; sandhi's surface is unchanged across any swap. Sandhi only *selects* the backend (1.4.5 defaults to native via `tls_set_backend`); it never reaches past the stdlib `tls_*` contract. Auditing the hook surface for transport assumptions is a cyrius-side issue against `lib/tls.cyr`, not a sandhi slot.
- **Dialect code stays in `src/rpc/`.** When a consumer (yantra, daimon, etc.) needs a new JSON-RPC dialect, the dialect wrapper lives here, not in the consumer. One dialect = one small file. Keeps the public surface of consumer crates clean.
- **Discovery is pluggable, not load-bearing on any single backend.** `sandhi_discover_chain` lets consumers fall back gracefully; no resolver is a hard dependency.
- **Fold-into-stdlib is the explicit target.** Keep the public surface small enough to fold cleanly. If sandhi grows wildly, it's a sign to push work into sibling crates rather than let sandhi balloon.

## Development Process

### Work Loop

1. Pick the next item from `docs/development/roadmap.md`
2. Implement the submodule; keep changes scoped to one submodule per patch (single-focus-per-patch)
3. `cyrius build` → `cyrius test` → link check
4. Update `CHANGELOG.md` and `docs/development/state.md` if milestone boundary crossed
5. Version bump only at milestone close

### Fold-into-stdlib (completed at 1.0.0 / Cyrius v5.7.0)

The fold shipped — a **clean break, no alias window** (ADR 0002): cyrius deleted
`lib/http_server.cyr` and added `lib/sandhi.cyr` (vendored from `dist/sandhi.cyr`)
in the same release; consumers `include "lib/sandhi.cyr"` and dropped their
`[deps.sandhi]` pins. Post-fold, the ongoing process is just: regenerate
**all five dist bundles** (see below) each release, and a small cyrius-side slot
refreshes `lib/sandhi.cyr` from `dist/sandhi.cyr`. (Kept here as the procedure,
not pending work.)

> **A fix landing here does NOT reach consumers.** Consumers include stdlib's
> vendored `lib/sandhi.cyr`, so a patch is invisible to them until a cyrius
> release re-vendors it from `dist/sandhi.cyr`. When a fix is filed *by* a
> consumer, say so explicitly in the CHANGELOG / `state.md` entry so nobody
> assumes bumping their pin is enough.

### Regenerating the dist bundles — **all five, every release**

Bare `cyrius distlib` regenerates **only** `dist/sandhi.cyr`. Since 1.8.0 there
are four additional `[lib.<profile>]` breakout bundles. **`--all` (cyrius 6.5.x+)
does base + every profile in one invocation** — use it; the per-profile form
below is the explicit equivalent, and the only form on toolchains before 6.5.x:

```bash
cyrius distlib --all          # base + tls + server + rpc + discovery (preferred)
cyrius distlib --check        # verify all five without writing

# explicit equivalent (pre-6.5.x toolchains):
cyrius distlib                # dist/sandhi.cyr           (full)
cyrius distlib tls            # dist/sandhi-tls.cyr
cyrius distlib server         # dist/sandhi-server.cyr
cyrius distlib rpc            # dist/sandhi-rpc.cyr
cyrius distlib discovery      # dist/sandhi-discovery.cyr
```

**Each bundle now carries a `.deps` sidecar** (cyrius 6.5.x+): `dist/sandhi.deps`
plus `dist/sandhi-<profile>.deps`, listing the stdlib leaves that slice needs in
scope. They are tracked generated artifacts and drift exactly like the bundles —
CI's drift check covers the whole `dist/` tree, including a `git status
--porcelain dist/` gate, because a newly-emitted sidecar is *untracked* and a
`git diff` of named paths cannot see it.

Verify by re-running and confirming `git diff dist/` is empty and `git status
--porcelain dist/` is silent — generation is idempotent, so a second pass must be
a no-op. Expect **uneven diffs**: a change only reaches the profiles whose
`[lib.<profile>].modules` include the touched file (the 1.9.2 resolver fix moved
`rpc` + `discovery` by ~200 lines each while `tls` + `server` took only the
version stamp). A profile diff of exactly the version line means the change
genuinely isn't in that subset — not that regeneration failed.

### Closeout Pass (before minor/major bump)

1. Full test suite — every `.tcyr` green (`sandhi` / `h2` / `alloc` / `rpc` / `server` /
   `client` / `h2_live` / `stream` / `discovery`), on Linux
   and on CI's macOS and Windows jobs (Windows runs the suites built with
   `cyrius build --win`; `wine build/win/<suite>-tests.exe` reproduces it locally)
2. `cyrius lint src/*.cyr` — no unaddressed findings
3. `cyrius fuzz` — all harnesses green; `scripts/programs-compile-check.sh` and
   `scripts/surface-link-check.sh` pass (CI runs both)
4. All consumer pins up to date with the new tag
5. **All five** dist bundles re-generated cleanly (see above) — not just
   `dist/sandhi.cyr`; regenerating one is the easy miss, and CI catches it
6. Version quad (`VERSION`, `src/version_str.cyr`, `cyrius.cyml` pin,
   CHANGELOG header) in sync — `scripts/version-bump.sh` handles the first two
7. `state.md` current — fold status, consumer pins, module line counts
8. Build clean of **drift and shadow warnings** — a `./lib/` bundle that is not
   in `[deps].stdlib` is never refreshed by `cyrius lib sync` and silently
   shadows the pinned snapshot's newer copy. **This recurs**: four such
   leftovers were removed at 1.9.2, two at 1.9.9, ten at 1.9.11 — sandhi
   shadowing *itself* every time — and at 1.10.0 `lib/` held 104 files where the
   pin resolves 70. **The fix is one command, and it is what CI
   actually does** (CI starts from an empty `lib/`):

   ```bash
   rm -rf lib && cyrius deps    # 70 files at the 6.6.6 pin, zero shadows
   ```

   `lib/` is gitignored and reproducible from the manifest, so this is free.
   Prefer it over `cyrius lib sync` after a pin bump: **the two resolve
   different sets** — `lib sync` vendors the declared `[deps].stdlib` subset
   (61 files at 6.6.6; adds `hashmap_fast`, `ws_server`) while `deps` also walks
   sigil's transitive graph (`bayan`, `ct`, `keccak`, `freelist`, + `boxed`,
   `hashseed`, `result`, `slice`, `sync*`). `deps` is the authoritative set
   because it is the one CI resolves; a `lib/` built any other way can pass
   locally and differ in CI

## Key Principles

- **Compose stdlib primitives; don't fork them.** The network primitives in stdlib are the single source of truth for their layer; sandhi sits above them.
- **Pluggable discovery, opinionated policy.** Discovery is chain-based (multiple backends, fallback-ordered); TLS and auth policy are opinionated defaults with explicit override paths.
- **Small public surface.** Fold-into-stdlib wants this, and the v5.7.0 clean-break fold ([ADR 0002](docs/adr/0002-clean-break-fold-at-cyrius-v5-7-0.md)) freezes the surface at fold time. Every new verb earns its spot; speculative surface is doubly discouraged since it ships permanently with stdlib.
- **One dialect per file.** RPC dialects (WebDriver, Appium, MCP) each live in `src/rpc/<dialect>.cyr`. When a consumer needs a new one, add a file, don't grow an existing one.
- **Reference don't mimic.** sandhi isn't "Cyrius's gRPC" or "Cyrius's nghttp2." It's the service-boundary layer AGNOS needs, shaped by AGNOS consumers. Incumbent shapes inform, don't dictate.

## Rules (Hard Constraints)

- **Read the genesis repo's CLAUDE.md first** — [agnosticos/CLAUDE.md](https://github.com/MacCracken/agnosticos/blob/main/CLAUDE.md)
- **Do not commit or push** — the user handles all git operations
- **NEVER use `gh` CLI** — use `curl` to the GitHub API if needed
- Do not reimplement stdlib primitives. If a primitive needs depth, that's a stdlib patch, not sandhi scope.
- Do not add C deps / FFI. Native Cyrius only.
- Do not grow the public surface speculatively — wait for a second consumer asking for the same thing before generalizing.
- Do not inline volatile state in this file — `docs/development/state.md` is the home for that.
- Do not bypass `cyrius build` with raw `cycc` invocations.
- **Public surface — freeze lapsed post-fold.** The 0.9.2 → 1.0.0 surface freeze (ADR 0005) ended at the v5.7.0 fold; the surface is **no longer frozen**. Post-fold, new public verbs land as ordinary patches (e.g. 1.4.6/1.4.7/1.4.9 TLS-policy + server verbs, 1.5.5 mDNS multicast resolver). Keep the surface **small and earned** — every new verb ships permanently into stdlib's `lib/sandhi.cyr`, so wait for a real consumer ask before generalizing, and prefer a sibling crate over ballooning sandhi (the small-surface discipline, not a hard freeze).

## Cyrius Conventions

- `var buf[N]` is N **bytes**, not N elements
- `&&` / `||` short-circuit; mixed requires parens
- No closures — named functions
- No negative literals — `(0 - N)`, not `-N`
- Test exit pattern: `syscall(60, assert_summary())`
- **Keep prose out of declarations.** A comment block attached to an `enum` or a
  top-level `var` is part of that declaration to the tooling, and `cyrius distlib`
  scans its identifiers when deriving the `.deps` sidecars — the bare word
  `assert` in a sentence added `assert` as a leaf requirement to two profile
  bundles (1.9.14, caught and reverted). Declarations get a short factual line.
  Contracts go on the function that implements them; design rationale goes in the
  CHANGELOG or `docs/architecture/`, not welded to a symbol.

## CI / Release

- **Toolchain pin** — `cyrius.cyml [package].cyrius` is the only authority. **Never** create a `.cyrius-toolchain` file.
- **Release artifacts** — source tarball, **all five** dist bundles (`dist/sandhi.cyr` +
  `-tls` / `-server` / `-rpc` / `-discovery`, via `cyrius distlib --all` — see
  [Regenerating the dist bundles](#regenerating-the-dist-bundles--all-five-every-release)),
  their five `.deps` sidecars, SHA256SUMS.
- **State sync** — release post-hook bumps `docs/development/state.md`.
- **Fold-into-stdlib** retires this repo's releases at some point. Track the retirement in `state.md` when it happens.

## Docs

- [`docs/adr/`](docs/adr/) — architecture decision records. *Why did we choose X over Y?* Start with ADR 0001: the naming + compose-don't-reimplement thesis.
- [`docs/architecture/`](docs/architecture/) — non-obvious constraints and quirks
- [`docs/guides/`](docs/guides/) — task-oriented how-tos
- [`docs/examples/`](docs/examples/) — runnable examples
- [`docs/development/roadmap.md`](docs/development/roadmap.md) — open / remaining post-fold work, organized by release line (shipped history lives in `CHANGELOG.md`)
- [`docs/development/state.md`](docs/development/state.md) — live state snapshot
- [`docs/development/issues/`](docs/development/issues/README.md) — bugs + cross-repo consumer/producer coordination docs; resolved ones move to `issues/archive/`
- [`docs/development/proposals/`](docs/development/proposals/README.md) — enhancement proposals that aren't bugs; each names the roadmap release it is scheduled for, and completed ones move to `proposals/archive/`
- [`CHANGELOG.md`](CHANGELOG.md) — source of truth for all changes

New quirks and constraints land in `docs/architecture/` as numbered items (`NNN-kebab-case.md`). New decisions land in `docs/adr/` using [`template.md`](docs/adr/template.md). New bugs/coordination land in `docs/development/issues/`; new enhancement proposals land in `docs/development/proposals/` (both `YYYY-MM-DD-kebab-case.md`, append-only; a proposal moves to `proposals/archive/` when it ships). **Never renumber the `adr/` or `architecture/` series.**

## CHANGELOG Format

Follow [Keep a Changelog](https://keepachangelog.com/). Submodule-scoped changes get their submodule name in the entry (e.g., *"http: add POST method support"*). Fold-into-stdlib status gets its own **Stdlib** subsection when it happens.
