# Proposal: JSON Merge Patch (RFC 7396) / JSON-RPC 2.0 batch

**Filed**: 2026-06-23 (consolidated out of the roadmap's wait-for-second-consumer list; moved from `docs/development/requests/` at 1.10.11)
**Touches**: `src/rpc/json.cyr` (merge patch) / `src/rpc/dispatch.cyr` + `src/rpc/mcp.cyr` (batch)
**Status**: **merge patch shipped at 1.14.3** (the design below is what shipped; CHANGELOG [1.14.3]). **Batch held for a consumer ask** since 2026-12-07: MCP, its motivating use, removed batching (below). Both were scheduled for 1.14.x on 2026-10-15 ([roadmap](../roadmap.md#114x--proposals-rpc-and-tls-surface)); the original gate was "a consumer needing RFC 7396 or JSON-RPC 2.0 batch".

## Ask

Two related but distinct RPC-surface additions:

- **JSON Merge Patch (RFC 7396)** — apply a merge-patch document to a JSON
  value (recursive object merge, `null` deletes a member) in `src/rpc/json.cyr`.
- **JSON-RPC 2.0 batch** — send an array of request objects in one HTTP POST
  and demultiplex the array of responses by `id`, in the dispatch + MCP layers.

## Why it waited (design risks to settle when building)

Neither has a consumer today. **Batch is the likelier ask** — MCP
tool-discovery does many small calls and would benefit from batching their
round-trips — but until a consumer actually feels that latency the batch
demux error-handling (partial failures, notification-vs-request mixing,
ordering) is unconstrained design.

## The use it was waiting for

A consumer hitting MCP tool-discovery latency (→ batch first) or one whose
API speaks RFC 7396 (→ merge patch). Promote the specific half that's asked
for; they don't need to land together.

## Batch: held (2026-12-07)

MCP added JSON-RPC batching in its 2025-03-26 revision and removed it in 2025-06-18
("Remove support for JSON-RPC batching", PR #416); no later revision restores it, and the
2026-07-28 Streamable HTTP transport says the body of a POST "MUST be a single JSON-RPC
request or notification". A batch MCP verb would send what a current-spec server must
refuse, so the use this half was waiting for no longer exists. A generic JSON-RPC 2.0
batch in `src/rpc/dispatch.cyr` has no AGNOS consumer either, and every new verb ships
permanently in stdlib's `lib/sandhi.cyr`. The maintainer held it (2026-12-07): it returns
to a line when a consumer speaking plain JSON-RPC 2.0 asks for it, and its open design
questions (partial failure, notifications mixed with requests, ordering) are settled then.

## Merge patch: design (shipped at 1.14.3)

sandhi's JSON layer is text in, text out: the builder writes JSON text and the readers walk
it in place, with no document tree. The merge follows suit.

- **Surface:** `sandhi_json_merge_patch_a(a, target, patch)` and the bare
  `sandhi_json_merge_patch(target, patch)`. Both documents are JSON text; `target` 0 is an
  absent target (the RFC's "Target[Name]" for a member the target lacks). The result is new
  JSON text from `a`, or 0.
- **Algorithm:** RFC 7396 §2, as written. A patch that is not an object is the result; an
  object patch merges into the target (an empty object when the target is not one): a
  member whose patch value is `null` is removed, any other is merged recursively.
- **Input is checked, not interpreted** (ADR 0004): both documents must each be one
  well-formed JSON value (RFC 8259 grammar, surrounding whitespace allowed), nested at most
  256 levels, or the result is 0. An object the merge walks member by member (the patch's
  objects, and the target's objects they meet) must not repeat a member name, or the result
  is 0: RFC 8259 leaves a repeated name's meaning open. Subtrees copied whole are checked for
  grammar only.
- **Names compare as JSON strings:** `"\u0061"` and `"a"` are one name (escapes and UTF-8
  decoded to code points before comparing). The readers' path lookup compares raw bytes;
  the merge does not, since a patch addresses members by name.
- **Output:** the objects the merge builds are compact (no whitespace); values it copies
  keep their text. Member order: the target's members, then the patch's new ones, each in
  document order. The result is at most `strlen(target) + strlen(patch) + 2` bytes.
- **Failure is 0** for malformed input, a repeated name, nesting past 256, or `a` running
  out; no error kind (the JSON verbs return pointers). A caller that must tell them apart
  can check its inputs first.
- **Cost:** matching names is quadratic in the member count of each object the merge walks
  (fine for RPC-sized documents); copied subtrees are linear.
- **Fuzz:** `fuzz/merge_patch.fcyr`, seeded documents and their mutations: no fault, every
  result one well-formed value within the size bound, and applying a patch twice changes
  nothing (RFC 7396 merge patch is idempotent).

