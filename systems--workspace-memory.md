# Workspace memory
Active contributors: Zachary BENSALEM


## Purpose

This page covers Workspace Memory: the workspace-wide durable log at `memory/MEMORIES.md`, its record versions, idempotency, the lock plus publication-degradation model, the per-Turn digest injection, and the autonomous candidate and post-commit promotion path. Workspace Memory is separate from Session history. It is durable workspace-wide state that survives failed Runs and sandbox replacement, and it is what a Workspace remembers across Sessions. The store is runtime-neutral; the Daytona implementation lives in `src/fleet_rlm/daytona/workspace_memory.py` while the record values, tools, and candidate policy live in `src/fleet_rlm/files/`.

## Directory layout

```
src/fleet_rlm/daytona/
└── workspace_memory.py        # DaytonaWorkspaceMemoryStore over the mounted Volume

src/fleet_rlm/files/
├── memory_candidate_tools.py  # MemoryCandidateToolHost -> propose_memory
├── memory_candidates.py       # MemoryCandidateCollector + promote_memory_candidates
├── memory_models.py           # record shapes, budgets, validation, digest
├── memory_tools.py            # WorkspaceMemoryToolHost -> read/remember/list/search/edit/forget

src/fleet_rlm/chat/
└── post_commit_memory.py      # OwnedPostCommitMemoryPromotion
```

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| `DaytonaWorkspaceMemoryStore` | `src/fleet_rlm/daytona/workspace_memory.py` | Uses the mounted Volume `memory/MEMORIES.md`; owns migration, locks, and agent operations. |
| `WorkspaceMemoryEntry` | `src/fleet_rlm/files/memory_models.py` | One parsed record with a stable, addressable 8-hex id. |
| `WorkspaceMemoryStore` | `src/fleet_rlm/files/memory_models.py` | Runtime-neutral protocol: read_tail, append_record, list_entries, delete_entry, edit_entry. |
| `WorkspaceMemoryToolHost` | `src/fleet_rlm/files/memory_tools.py` | Binds read/remember/list/search/edit/forget tools. |
| `MemoryCandidateCollector` | `src/fleet_rlm/files/memory_candidates.py` | Bounded immutable candidate membership for one Run. |
| `promote_memory_candidates` | `src/fleet_rlm/files/memory_candidates.py` | Best-effort post-commit promotion to v3 agent-candidate records. |
| `MemoryCandidateToolHost` | `src/fleet_rlm/files/memory_candidate_tools.py` | Binds the optional Root-only `propose_memory` tool. |
| `OwnedPostCommitMemoryPromotion` | `src/fleet_rlm/chat/post_commit_memory.py` | Keeps a started promotion task owned until its lease closes. |

## How it works

The canonical store is `memory/MEMORIES.md` under the mounted Workspace Volume root. On first open the store migrates a legacy root `MEMORIES.md` once per process. New explicit-user appends write provenance-aware v3 records; historical v1 and v2 rows project as legacy and upgrade in place when edited, preserving their id and original timestamp. The stable id for a v3 record is `sha256(record-without-id)[:8]` computed over the canonical v1 text at creation; validators check the id shape (8 lowercase hex digits), never a content hash.

```mermaid
flowchart TD
    U[user explicit remember] --> TOOL[remember tool<br/>memory_tools.py]
    TOOL --> V3[v3 record<br/>memory_models.py]
    V3 --> APPEND[append_record<br/>DaytonaWorkspaceMemoryStore]
    APPEND --> LOCK[mounted read-modify-publish<br/>behind MEMORIES.md.lock]
    LOCK --> DEGRADE[os.replace -> O_TRUNC -> unlink-and-recreate]
    DEGRADE --> FILE[memory/MEMORIES.md]
    FILE --> DIGEST[<= 4 KiB relevant+recent digest]
    DIGEST --> CTX[session_context]
    PROPOSAL[propose_memory] --> COLL[MemoryCandidateCollector]
    COLL --> PROMO[promote_memory_candidates post-commit]
    PROMO --> FILE
```

Record versions: v1 is `- [ISO-UTC] **Category**: learning` with no id; v2 adds `<!-- id:8hex -->`; v3 adds fixed-order `source`, `updated`, and optional `supersedes` metadata. Reads are tolerant: malformed lines are skipped with a bounded warning count (max 64). Writes are strict: `validate_workspace_memory_record` and `validate_workspace_memory_content` reject anything outside the shapes plus the optional `# Fleet Memory v2` header. Duplicate ids fail closed, and `remember` is idempotent for the same record (same category, same normalized learning). An edit of a legacy row upgrades it to v3 while preserving id and timestamp. Edit and forget perform one mounted-agent read-modify-publish operation behind the `memory/MEMORIES.md.lock` advisory lock. Publication degrades atomically: `os.replace`, then `O_TRUNC` overwrite, then unlink-and-recreate with restore-on-failure. Reads return newest complete records within a fixed 256 KiB budget (`WORKSPACE_MEMORY_BYTE_BUDGET = 262_144`), and `max_upload_bytes` caps the whole file.

The tools in `src/fleet_rlm/files/memory_tools.py` are `read_workspace_memory` (latest bounded tail), `remember` and the `update_workspace_memory` back-compat alias (append), `list_memories` (chronological paged list), `search_memories` (deterministic lexical ranking), `edit_memory` (in-place learning replacement), and `forget` (remove one entry by id). `list_entries` pages at most 256 entries, and `search_memories` ranks by term overlap with a normalized lexical query.

Every Turn receives a bounded, at most 4 KiB (`WORKSPACE_MEMORY_INJECTION_TAIL_BYTES = 4096`) relevant-plus-recent digest inside `session_context`, composed on demand by `read_workspace_memory_injection_digest` in `src/fleet_rlm/daytona/workspace_memory.py`. The digest contains whole canonical records only: relevant matches first, then newest active records, deduplicated by id. It is query-sensitive and intentionally not cached.

Autonomous proposals are gated by `rlm.autonomous_memory_categories`; an empty allowlist disables them. `propose_memory` in `src/fleet_rlm/files/memory_candidate_tools.py` adds a bounded candidate to the Run-scoped `MemoryCandidateCollector`; a proposal never mutates Workspace Memory, the Volume, or persistence by itself. Twelve-hex candidate IDs are acknowledgment references, not durable memory ids; an optional `supersedes_id` targets durable eight-hex rows and is revalidated only at promotion. After a successful commit, `OwnedPostCommitMemoryPromotion` in `src/fleet_rlm/chat/post_commit_memory.py` runs `promote_memory_candidates` best-effort within a bounded post-commit deadline, promoting v3 agent-candidate records under policy while it still owns the Run lease.

## Integration points

- **Files module**: record values, tools, and candidates all live under `src/fleet_rlm/files/`; see [Files and workspace](systems--files-workspace).
- **Turn context**: the memory digest is injected into `session_context` for every Turn; see [Turn pipeline](turn-pipeline/index.md).
- **Daytona runtime**: the mounted agent operations and Volume layout come from the Daytona composition; see [Daytona runtime](daytona-runtime/index.md).
- **Lifecycle**: post-commit promotion is owned by the Run lifecycle; see [Turn pipeline](turn-pipeline/index.md).
- **Feature docs**: see [Workspace memory feature](features--workspace-memory).

## Entry points for modification

- Change record shapes, budgets, or digest logic in `src/fleet_rlm/files/memory_models.py`.
- Change tool semantics or search ranking in `src/fleet_rlm/files/memory_tools.py`.
- Change the Daytona store, migration, locks, or publication degradation in `src/fleet_rlm/daytona/workspace_memory.py`.
- Change autonomous candidate policy or promotion in `src/fleet_rlm/files/memory_candidates.py`, `src/fleet_rlm/files/memory_candidate_tools.py`, and `src/fleet_rlm/chat/post_commit_memory.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/daytona/workspace_memory.py` | `DaytonaWorkspaceMemoryStore`, migration, locks, digest composition. |
| `src/fleet_rlm/files/memory_models.py` | Record versions, validation, budgets, and digest projection. |
| `src/fleet_rlm/files/memory_tools.py` | `WorkspaceMemoryToolHost` memory tools and search. |
| `src/fleet_rlm/files/memory_candidates.py` | Candidate collection and post-commit promotion policy. |
| `src/fleet_rlm/files/memory_candidate_tools.py` | `propose_memory` tool binding. |
| `src/fleet_rlm/chat/post_commit_memory.py` | Owned post-commit promotion lifecycle. |
