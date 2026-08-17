# Workspace memory
Active contributors: Zachary BENSALEM

## Purpose

This page covers durable cross-session Workspace Memory: the `memory/MEMORIES.md` markdown log on the mounted Workspace Volume, the v1/v3 record mechanics in `src/fleet_rlm/files/memory_models.py`, the Daytona mounted-agent store in `src/fleet_rlm/daytona/workspace_memory.py`, and the RLM-facing tools in `src/fleet_rlm/files/memory_tools.py`. Workspace Memory appends are immediate workspace-wide state and are independent of Turn Commit. The memory-promotion outbox for agent-proposed candidates is covered by [Memory candidates](features--memory-candidates).

## Directory layout

```
src/fleet_rlm/files/memory_models.py      # record formats, tolerant parser, store port, result types
src/fleet_rlm/files/memory_tools.py       # WorkspaceMemoryToolHost: dspy.Tools + lexical search
src/fleet_rlm/daytona/workspace_memory.py # DaytonaWorkspaceMemoryStore over the mounted agent
src/fleet_rlm/daytona/workspace_agent.py  # host adapter: mounted agent invocation
src/fleet_rlm/daytona/workspace_agent_runtime.py  # in-sandbox agent source (locks, fallbacks)
```

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| `WorkspaceMemoryEntry` | `src/fleet_rlm/files/memory_models.py` | One parsed record: 8-hex id, timestamp, category, learning, source, supersession, active flag. |
| `WorkspaceMemoryStore` (Protocol) | `src/fleet_rlm/files/memory_models.py` | Runtime-neutral port: read_tail, append_record, list_entries, delete_entry, edit_entry. |
| `DaytonaWorkspaceMemoryStore` | `src/fleet_rlm/daytona/workspace_memory.py` | Mounted-Volume implementation; one fsync'd rewrite per durable mutation. |
| `WorkspaceMemoryToolHost` | `src/fleet_rlm/files/memory_tools.py` | Binds one store to synchronous `dspy.Tool` objects. |
| `read_workspace_memory_injection_digest` | `src/fleet_rlm/daytona/workspace_memory.py` | ≤4 KiB query-sensitive digest composed on demand per Turn. |

## How it works

The canonical store is a human-browsable, append-mostly log `memory/MEMORIES.md` under the mounted Workspace Volume root, migrated once per process from the legacy root `MEMORIES.md` by `_ensure_migrated` in `src/fleet_rlm/daytona/workspace_memory.py`. A leading header line `# Fleet Memory v2` marks a migrated store and is exempt from record validation. Each following line is one record.

Record versions and ids. The v1 shape is `- [ISO-UTC] **Category**: learning`; v2 adds an `<!-- id:8hex -->` comment; v3 keeps the shape and adds fixed-order provenance `<!-- id:8hex source:user_explicit updated:<ts> supersedes:8hex? -->`. Source is one of `user_explicit`, `agent_candidate`, `operator_import`, or `legacy_unknown`. Every listed row is addressable by id: v3 stores a fresh id, and a v1 row derives the same deterministic id as `sha256(record-without-id)[:8]` computed over the canonical v1 text (in-sandbox duplicates of identical v1 text disambiguate with a canonical-row occurrence suffix `# legacy occurrence N`). Editing a v1/v2 row upgrades it to v3 in place while preserving the id and original timestamp. Because ids are stable content-derived or persisted values, validators check the id's shape (exactly 8 lowercase hex digits), never a content hash.

Fail-closed duplicate ids. Reads are tolerant (malformed lines are skipped with a warning count bounded at 64), but durability is strict: `list_entries` in the Daytona store re-checks every shape-valid row independently, and any duplicate id raises `WorkspaceMemoryStoreUnavailableError` before page construction or mutation, because a cursor must name one physical row and a human-edited duplicate must not be silently skipped. Supersession geometry is validated by `_annotate_supersession_graph` in `src/fleet_rlm/files/memory_models.py`; invalid geometry makes the row project as malformed.

```mermaid
graph TD
    TOOL[remember / edit_memory / forget tools<br/>memory_tools.py] --> STORE[DaytonaWorkspaceMemoryStore]
    STORE --> LOCK[process-local parent lock<br/>bounded idle cache]
    LOCK --> AGENT[mounted Workspace agent<br/>workspace_agent_runtime.py]
    AGENT --> FLK[advisory file lock +<br/>inode revalidation]
    FLK --> VAL[validate v1/v2/v3 record]
    VAL --> PUB[publication fallback chain]
    PUB --> R1[os.replace]
    R1 --> R2[in-place overwrite]
    R2 --> R3[unlink + recreate<br/>best-effort restore]
    R3 --> FILE[(memory/MEMORIES.md)]
    FILE --> DIGEST[≤4 KiB relevant+recent digest<br/>into session_context]
```

Mounted advisory lock and publication fallbacks. Every durable mutation runs as one mounted-agent operation (`src/fleet_rlm/daytona/workspace_agent_runtime.py` is the stdlib-only source that runs inside the sandbox). The agent takes an advisory lock on the memory file across hosts, revalidates the file by inode after locking, validates, then publishes the fsync'd rewrite by capability order: atomic `os.replace` first, then a plain overwrite when the Volume backend rejects rename (EPERM/EXDEV/EOPNOTSUPP/ENOSYS family), then unlink-recreate with best-effort restore of the previous bytes when in-place writes are rejected. The host serializes local appends with a bounded process-local per-directory lock cache (`_memory_file_parent_append_lock`, idle cache capped at 128); cross-host coordination comes only from the mounted lock. Appends from multiple host processes are not coordinated today beyond that.

Tools. `WorkspaceMemoryToolHost` (`src/fleet_rlm/files/memory_tools.py`) exposes `read_workspace_memory`, `remember` (plus the `update_workspace_memory` back-compat alias), `list_memories` (cursor-paged, up to 256 per page), `search_memories` (deterministic NFKD-casefolded lexical scoring, max 32), `edit_memory`, and `forget`. `remember` is idempotent for the same record: the derived id is content-based, so a repeated identical append resolves to the same row rather than duplicating it; an attempted distinct record reusing an existing id raises a `memory_id_collision` conflict. `edit_memory` and `forget` each perform one mounted-agent read-modify-publish operation. Private finding from the code: autonomous agent proposals are excluded by default — the `remember` tool description instructs persistence only when the user explicitly requests it, and the autonomous lane goes through Memory Candidates reviewed after commit, never direct appends.

Turn injection. Each Turn receives a digest of at most `WORKSPACE_MEMORY_INJECTION_TAIL_BYTES` (4 KiB) inside `session_context`, composed on demand per Turn by `read_workspace_memory_injection_digest`: relevant scored matches first (up to 4), then the newest active records (up to 4), deduplicated by stable id, whole records only. The digest composition is deliberately uncached; search or storage failures degrade to a recency-only tail. The configured file budget caps the store, and the read projection never lowers that configured cap.

## Integration points

- [Files and workspace](systems--files-workspace) — Volume layout and the shared Workspace agent machinery.
- [Memory candidates feature](features--memory-candidates) — the autonomous proposal lane, outbox, and post-commit promotion (P23).
- [Turn pipeline](turn-pipeline/index.md) — preparation injects the digest into `session_context`; `OwnedPostCommitMemoryPromotion` keeps post-commit promotion owned until it settles.
- [Workspace memory feature](features--workspace-memory) — the user-facing capability narrative.

## Entry points for modification

- Record shapes, id derivation, supersession rules: `src/fleet_rlm/files/memory_models.py`.
- Tool surface, search scoring, error taxonomy: `src/fleet_rlm/files/memory_tools.py`.
- Mounted store behavior, migration, digest composition: `src/fleet_rlm/daytona/workspace_memory.py`.
- Publication fallbacks, locking, in-sandbox record handling: `src/fleet_rlm/daytona/workspace_agent_runtime.py` (loaded as source text; never import it as host behavior).

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/files/memory_models.py` | v1/v2/v3 formats, id derivation, tolerant parser, supersession graph, store port. |
| `src/fleet_rlm/files/memory_tools.py` | remember/list/search/edit/forget tools and event projections. |
| `src/fleet_rlm/daytona/workspace_memory.py` | Daytona store, legacy migration, digest composition. |
| `src/fleet_rlm/daytona/workspace_agent_runtime.py` | In-sandbox agent: locks, inode revalidation, publication fallbacks. |
