# Workspace memory
Active contributors: Zachary BENSALEM


Workspace memory is the operator-facing durable record an RLM keeps across Turns and sandbox replacements. It is not Session History and it is not an Artifact; it is a workspace-wide plain-text log the model can read, search, edit, and forget through host tools.

## Purpose

A fresh native `dspy.RLM` runs for each Turn and has no memory of prior Turns. Workspace memory gives that fresh agent a cross-session store it can consult when prior learnings matter. The store survives failed Runs and Daytona sandbox replacement because it lives in the mounted Workspace Volume, not in the Run lifecycle. Operators use it for stable preferences, workflows, and project facts; the model writes it through the same host tools operators do.

The canonical store is one file, `memory/MEMORIES.md`, under the mounted Workspace Volume root. A legacy root `MEMORIES.md` is migrated into `memory/` on first open, once per process, never losing content.

## How it works

Workspace memory is a line-oriented log. Each line after an optional `# Fleet Memory v2` header is one record in a canonical v1, v2, or v3 shape. Provenance-aware v3 records carry fixed `id`, `source`, and `updated` metadata plus optional `supersedes`; normal explicit-user writes produce v3. Legacy v1/v2 rows stay human-editable and project as `legacy_unknown`. Every listed entry has one addressable id: v3 stores a fresh id and v1 derives one from its canonical text plus occurrence, so a cursor always names one physical row.

```mermaid
flowchart TD
    RLM[dspy.RLM] -->|read_workspace_memory| MEM[(memory/MEMORIES.md)]
    RLM -->|remember| MEM
    RLM -->|list_memories| MEM
    RLM -->|search_memories| MEM
    RLM -->|edit_memory| MEM
    RLM -->|forget| MEM
    MEM -->|tail_read / paged read| STORE[DaytonaWorkspaceMemoryStore]
    STORE -->|mounted-agent lock + fsync rewrite| AGENT[Workspace agent<br/>memory_append / memory_edit / memory_delete]
    STORE -->|<= 4 KiB relevant + recent| DIGEST[Turn session_context digest]
    DIGEST --> RLM
```

Key semantics:

- **Remember is durable and idempotent.** An append is one fsync'd mounted-agent operation. Repeating the same record is idempotent, and duplicate persisted ids fail closed rather than being silently skipped.
- **Edit and forget are one read-modify-publish operation.** Both run behind `memory/MEMORIES.md.lock` advisory locking. `edit_memory` preserves the id and timestamp and upgrades a legacy row to v3; `forget` removes exactly one row by id.
- **Publication degrades gracefully.** Atomic `os.replace` is preferred, then `O_TRUNC` overwrite, then unlink-and-recreate, restoring on failure so content is never silently destroyed.
- **Reads are tolerant, writes are strict.** Malformed lines are skipped with a bounded warning count; writes validate the whole shape and reject anything else.
- **Every Turn gets a bounded digest.** Turn preparation injects up to 4 KiB of relevant plus recent active records into `session_context`. The composition is query-sensitive: `search_memories` matches first, then newest active records, deduplicated by id.
- **The active-memory view hides superseded targets without deleting them.** `search_memories` and the digest use the active view; forgetting a superseder reactivates what it replaced.

Capacity bounds: `WORKSPACE_MEMORY_BYTE_BUDGET` is 256 KiB for reads, one record is capped at 4 KiB, and `max_upload_bytes` caps the whole file. Read/write and edit/forget appends are serialized process-locally; appends from multiple Fleet host processes are not coordinated.

## Integration points

- Tools are bound per Turn by `WorkspaceMemoryToolHost.as_tools()` in `src/fleet_rlm/files/memory_tools.py` and exposed through the runtime execution spec alongside the fixed core tool set.
- Turn preparation builds the bounded digest in the session-context path used by every Signature, so memory context is always available to the model.
- The Daytona store goes through the mounted Workspace agent in `src/fleet_rlm/daytona/workspace_agent.py`; the runtime-neutral port is `WorkspaceMemoryStore` in `src/fleet_rlm/files/memory_models.py`.
- Tool events project bounded allowlisted metadata (ids, counts, byte sizes) for the SSE stream, never full record bodies.
- Memory Candidate promotion writes new records through this same store as `agent_candidate` source rows; see [Memory candidates](features--memory-candidates).

## Entry points for modification

- Change the store operations, migration, or publication fallback in `src/fleet_rlm/daytona/workspace_memory.py`.
- Add or change a Tool, its description, or its event view in `src/fleet_rlm/files/memory_tools.py`.
- Change record shapes, validation, or budget constants in `src/fleet_rlm/files/memory_models.py`.
- Change how the Turn digest is composed in `src/fleet_rlm/daytona/workspace_memory.py` and where it is injected into `session_context`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/daytona/workspace_memory.py` | Daytona mounted-store implementation, migration, digest, read/write/edit/delete. |
| `src/fleet_rlm/files/memory_tools.py` | DSPy host Tools and their event views. |
| `src/fleet_rlm/files/memory_models.py` | Record models, validation, budgets, and the runtime-neutral `WorkspaceMemoryStore` port. |
| `src/fleet_rlm/daytona/workspace_agent.py` | Mounted Workspace agent operations the store delegates to. |
| `src/fleet_rlm/chat/session_context.py` | Session metadata manifest passed to the RLM. |

Related: [Memory candidates](features--memory-candidates), [Workspace files](features--workspace-files), [Turn execution](features--turn-execution), and the [Workspace memory system](systems--workspace-memory).
