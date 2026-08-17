# Volumes and workspace

Active contributors: Zachary BENSALEM

## Purpose

Fleet's durable state lives on one server-owned Daytona Volume (`rlm-volume-dspy` by default), with each Workspace confined to the subpath `workspaces/<workspace_id>` mounted at the configured mount path (default `/home/daytona/fleet`). This page covers how Runs bind that mount (`src/fleet_rlm/daytona/run_environment.py`), how host-independent file I/O uses short-lived ephemeral Sandboxes (`src/fleet_rlm/daytona/workspace_gateway.py`), how the Session Workspace port implements list/read/write/append/edit/delete (`src/fleet_rlm/daytona/workspace_fs.py`), and how Workspace Memory persists in `memory/MEMORIES.md` (`src/fleet_rlm/daytona/workspace_memory.py`).

## Directory layout

```
src/fleet_rlm/daytona/
├── run_environment.py       # Daytona Run inventory + DefaultRunPreparer wiring
├── workspace_fs.py          # AsyncDaytonaVolumeFS, AsyncDaytonaSessionWorkspaceFS, sync facades
├── workspace_gateway.py     # DaytonaWorkspaceGateway, DaytonaWorkspaceVolumeGateway, cleanup_orphan_bytes
├── workspace_memory.py      # DaytonaWorkspaceMemoryStore (memory/MEMORIES.md)
├── workspace_agent.py       # run_workspace_agent host adapter
├── workspace_agent_runtime.py  # remote mutation program (locks, fsync, replace)
├── memory_outbox_reconcile.py  # P23 outbox delivery over the gateway
└── provisioning.py          # VolumeConfig, workspace_volume_subpath, ensure_shared_volume_layout
```

## Key abstractions

| Type / function | File | Description |
|---|---|---|
| `LivePreparedCapabilities` / Run binding | `src/fleet_rlm/daytona/run_environment.py` | Composes per-Run tools, context, and memory digest on a lease |
| `DaytonaWorkspaceGateway.open_workspace()` | `src/fleet_rlm/daytona/workspace_gateway.py` | Async context manager: one verified ephemeral mounted Sandbox per operation group |
| `DaytonaWorkspaceVolumeGateway` | `src/fleet_rlm/daytona/workspace_gateway.py` | Byte-level volume adapter for artifacts/attachments |
| `cleanup_orphan_bytes` | `src/fleet_rlm/daytona/workspace_gateway.py` | Bounded orphan sweep of artifact candidates and run-scoped files |
| `AsyncDaytonaSessionWorkspaceFS` | `src/fleet_rlm/daytona/workspace_fs.py` | Async Session Workspace port (single source of truth) |
| `DaytonaSessionWorkspaceFS` | `src/fleet_rlm/daytona/workspace_fs.py` | Thin sync facade over the DSPy bridge for worker-thread tools |
| `VolumeFSCacheState` | `src/fleet_rlm/daytona/workspace_fs.py` | Generation-scoped LRU caches for content/metadata reads |
| `AsyncDaytonaVolumeFS` / `DaytonaSandboxVolumeFs` | `src/fleet_rlm/daytona/workspace_fs.py` | Byte-level write/read/list over one mounted Sandbox |
| `DaytonaWorkspaceMemoryStore` | `src/fleet_rlm/daytona/workspace_memory.py` | Strictly-serialized record store with tolerant reads |
| `read_workspace_memory_injection_digest` | `src/fleet_rlm/daytona/workspace_memory.py` | ≤4 KiB relevant+recent digest per Turn |

## How it works

```mermaid
graph TD
    RUN["Run preparation (run_environment.py)"] --> LEASE["InterpreterLease (session_manager)"]
    RUN --> MEMDIG["read_workspace_memory_injection_digest ≤ 4 KiB"]
    TOOLS["files/* workspace tools"] --> SYNCFS["DaytonaSessionWorkspaceFS (sync bridge)"]
    SYNCFS --> ASYNCFS["AsyncDaytonaSessionWorkspaceFS"]
    ASYNCFS --> AGENT["run_workspace_agent → installed remote agent"]
    AGENT --> VOL["Volume subpath workspaces/<id>"]
    API["REST /api/workspace* + /api/volume"] --> GW["DaytonaWorkspaceGateway.open_workspace"]
    GW --> EPHEM["ephemeral I/O Sandbox"]
    EPHEM --> VERIFY["provisioner verify + shared layout"]
    VERIFY --> ASYNCFS
    OUTBOX["MemoryOutboxReconciler (P23)"] -->|open_sandbox| GW
    MEMSTORE["DaytonaWorkspaceMemoryStore"] -->|memory_* ops| AGENT
```

- `open_workspace()` / `open_sandbox()` (in `src/fleet_rlm/daytona/workspace_gateway.py`) serialize per-Workspace access with an asyncio lock, create a purpose-labelled ephemeral Sandbox, refresh and verify its mount, lay out the shared volume directories (`ensure_shared_volume_layout`), yield the sandbox, then tear it down with a `volume_io` `SandboxLease` using a 15 s delete/confirm grace. Teardown failure is logged, never raised into the file operation.
- `_DaytonaWorkspaceFileSession` wraps the sandbox with the public entry/pagination shapes (`WorkspaceFileEntry`, `WorkspaceTextPage`) and enforces `max_file_bytes` on reads.
- The deployment contract (documented in `src/fleet_rlm/AGENTS.md`): append serialization is process-local to one Fleet host; statefulness lives in the shared Volume and survives Sandbox replacement. The remote agent additionally serializes with `fcntl.flock` plus inode revalidation inside the Sandbox, so compare-and-mutate (`expected_sha256` preconditions on write/append/delete/patch) executes in one mounted operation with no host-side TOCTOU window.

### Files tools routing

The `files/*` tools (`read_workspace_file`, `write_workspace_text`, `append_workspace_text`, `delete_workspace_path`, `edit_workspace_text`, plus the `projects/` `*_project_*` pairs) run on the *retained Run Sandbox* through the sync facade; the HTTP-facing workspace/volume routes run through the *ephemeral gateway*. Both surfaces converge on the same `AsyncDaytonaSessionWorkspaceFS` operations and the same remote agent. See [Workspace file tools](systems--files-workspace) for the tool contract.

### Workspace Memory

`DaytonaWorkspaceMemoryStore` (`src/fleet_rlm/daytona/workspace_memory.py`) uses only `memory/MEMORIES.md` under the mounted root, migrating a legacy root `MEMORIES.md` exactly once per process via the agent's `memory_migrate` operation. Read paths (`read_tail`, `list_entries`) are tolerant — malformed lines are skipped with a bounded warning count — while all mutations (`memory_append`, `memory_edit`, `memory_delete`) are strict and serialized through a process-local per-parent lock (`_memory_file_parent_append_lock`, bounded at 128 idle entries) plus the agent's mounted `fcntl` lock.

Record identity: v3 records store a fresh 8-hex id inline with optional `source:`/`updated:`/`supersedes:` markers; v1 (legacy) rows derive an id from canonical text plus occurrence ordinal (`effective_memory_id` in `src/fleet_rlm/daytona/workspace_agent_runtime.py`). Duplicate ids fail closed for list/mutate; `remember` with an identical record is idempotent. `memory_edit` upgrades a legacy row to v3 while preserving its id and original timestamp. Publish falls back in capability order inside the remote agent: atomic `os.replace` → direct recreate → non-atomic overwrite with a cleanup warning when the Volume backend rejects replacement (EPERM/EXDEV/EOPNOTSUPP/ENOSYS families). Each Turn also receives a bounded 4 KiB digest of relevant-then-recent records composed on demand by `read_workspace_memory_injection_digest`.

See [Workspace memory](systems--workspace-memory) and [Memory candidates](features--memory-candidates) for the vocabulary and promotion flow.

## Integration points

- Run preparation in `src/fleet_rlm/daytona/run_environment.py` builds the per-Run interpreter, workspace tools, memory store, digest injection, and post-commit Memory promotion (`OwnedPostCommitMemoryPromotion`); see [Turn pipeline](systems--turn-pipeline).
- Artifact and attachment byte storage uses `DaytonaWorkspaceVolumeGateway`; see [Artifacts and attachments](primitives--artifacts-and-attachments).
- The Daytona-only `/api/volume/tree` route exposes a bounded read-only logical view through the volume session.

## Entry points for modification

- Workspace root and memory location: `VolumeConfig`/`VolumePaths` (`src/fleet_rlm/daytona/provisioning.py`, `src/fleet_rlm/files/volume_paths.py`); the store asserts the canonical `memory/` location at construction.
- Cache policy for volume reads: `_CACHEABLE_PATTERNS` and `VolumeFSCacheState` in `src/fleet_rlm/daytona/workspace_fs.py`.
- I/O Sandbox teardown bounds: `_SANDBOX_DELETE_GRACE_SECONDS` in `src/fleet_rlm/daytona/workspace_gateway.py`.
- Digest composition: `WORKSPACE_MEMORY_INJECTION_TAIL_BYTES`, `_INJECTION_RELEVANT_LIMIT`, `_INJECTION_RECENT_COUNT`.

## Key source files

| File | Role |
|---|---|
| `src/fleet_rlm/daytona/run_environment.py` | Run inventory and preparation wiring |
| `src/fleet_rlm/daytona/workspace_gateway.py` | Ephemeral mounted I/O Sandbox gateway + orphan cleanup |
| `src/fleet_rlm/daytona/workspace_fs.py` | Workspace/port implementations and caches |
| `src/fleet_rlm/daytona/workspace_memory.py` | Workspace Memory store and digest |
| `src/fleet_rlm/daytona/workspace_agent.py` | Host adapter to the remote mutation agent |

Related: [Workspace agent](systems--daytona-runtime--workspace-agent) explains why mutations run inside the Sandbox at all.
