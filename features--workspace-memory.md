# Workspace memory
Active contributors: Zachary BENSALEM

## Purpose

Workspace Memory is a durable, human-browsable log of learnings that survive Sessions and Sandbox
replacement: user preferences, workflow conventions, project facts. It lives in one file,
`memory/MEMORIES.md`, under the Workspace Volume root (a legacy root `MEMORIES.md` migrates there
on first open, never losing content). It is deliberately separate from Session History: history is
the committed conversation between user and assistant, while memory is an explicit, addressable
record that the user asked to keep (or policy allowed an agent to promote). Memory writes are
immediate and independent of Turn Commit, so a cancelled Turn never silently drops a recorded
learning.

## How it works

The canonical store is a markdown log. Each record is one line of the form
`- [ISO-UTC] **Category** <!-- id:8hex source:... updated:... [supersedes:...] -->: learning`,
with three accepted shapes defined in `src/fleet_rlm/files/memory_models.py`:

- v1 rows have no metadata comment. They derive a stable id from their canonical text (plus an
  occurrence suffix for exact duplicates, so repeated legacy rows stay separately pageable).
- v2 rows persist just `id`.
- v3 rows add provenance: `source` (`user_explicit`, `agent_candidate`, `operator_import`, or
  `legacy_unknown`), `updated`, and optional `supersedes`. Every new `remember` write is v3 with a
  fresh id; editing a legacy row upgrades it to v3 while preserving id and original timestamp.
  A supersession edge must target one existing active record and cannot self-reference; a
  superseded row stays in the log but leaves the active view.

`WorkspaceMemoryToolHost` in `src/fleet_rlm/files/memory_tools.py` exposes the user-facing tool
surface: `read_workspace_memory` (bounded tail read), `remember` and its back-compat alias
`update_workspace_memory`, `list_memories` (chronological pages, limit up to 256, cursor is a
memory id), `search_memories` (deterministic lexical ranking over the active view, capped at 32
results with a 256-byte query bound), `edit_memory` (replace one learning in place), and `forget`
(remove exactly one row by id). Several guarantees are load-bearing:

- `remember` is idempotent for the same record: the mounted agent matches on exact
  (timestamp, category, learning) and returns the existing id instead of appending a duplicate.
- Duplicate persisted ids anywhere in the file fail closed; the store refuses to page or mutate
  over ambiguous identity rather than picking an arbitrary row.
- Edit and forget perform one mounted-agent read/validate/compose/publish operation behind a
  zero-byte `memory/MEMORIES.md.lock` advisory lock, so concurrent turns (and independent Fleet
  processes sharing the Volume) serialize on the file, not on a host-local mutex.
- Reads are tolerant: malformed lines (humans edit this file) are skipped with a warning count
  bounded at 64; writes are strict and validate the exact record shape before any publish
  (`validate_workspace_memory_record`).

On top of the tools, every Turn receives an automatic digest:
`read_workspace_memory_injection_digest` in `src/fleet_rlm/daytona/workspace_memory.py` composes
up to 4 KiB (`WORKSPACE_MEMORY_INJECTION_TAIL_BYTES`) of whole canonical records into the Turn's
`session_context` as the `workspace_memory tail`. It takes up to four lexically relevant matches
against the request text first, then the newest active records, deduplicated by id, degrading to a
recency-only tail when search is unavailable. Relevant and recent learnings are therefore in
context without a tool call; the digest never lowers the configured cap and never includes
malformed lines.

All durable mutations run through the mounted Workspace Agent (`memory_append`, `memory_edit`,
`memory_delete`, `memory_migrate` operations in
`src/fleet_rlm/daytona/workspace_agent_runtime.py`) with the same capability-ordered publication
fallbacks as workspace files: atomic `os.replace`, direct `O_TRUNC` overwrite, then
unlink-and-recreate with best-effort restoration of prior bytes on failure.

```mermaid
graph TD
  RLM[dspy.RLM] -->|remember / edit_memory / forget / search| H[WorkspaceMemoryToolHost]
  PREP[Turn preparation] -->|injection digest 4 KiB| CTX[session_context]
  H --> S[DaytonaWorkspaceMemoryStore]
  CTX -.->|same store| S
  S -->|memory_append / memory_edit / memory_delete| WA[workspace agent + MEMORIES.md.lock]
  WA --> F[(memory/MEMORIES.md)]
```

## Integration points

- Supersession feeds search and the digest: `search_memories` and the injection digest operate on
  the active view, so a newer record can hide its superseded target without deleting history;
  forgetting the superseder reactivates the old record.
- Memory tool event views project only bounded metadata (ids, categories, byte counts); learning
  text never appears in tool telemetry.
- Autonomous agent-written memories do not use `remember`; they travel the candidate pipeline
  described in [Memory candidates](features--memory-candidates).
- The `/api/volume/tree` route can expose the `memory/` path read-only for browsing.

## Key source files

| File | Role |
|---|---|
| `src/fleet_rlm/files/memory_models.py` | Record shapes v1/v2/v3, validation, parsing, digest, store protocol |
| `src/fleet_rlm/files/memory_tools.py` | Tool host: read, remember, list, search, edit, forget, event views |
| `src/fleet_rlm/daytona/workspace_memory.py` | Daytona store, per-Turn injection digest, legacy migration |
| `src/fleet_rlm/daytona/workspace_agent_runtime.py` | In-Sandbox memory operations with lock and inode fencing |

See [Workspace memory](systems--workspace-memory) for the systems-level store design, and
[Workspace files](features--workspace-files) for the shared mounted-agent machinery.
