# Volumes and workspace

Daytona durability comes from one server-owned Volume mounted into every Sandbox at a workspace-scoped subpath. The package implements Fleet's Session Workspace, Attachment, Artifact, and Workspace Memory ports over that mount, using an in-sandbox stdlib agent for safe mutations and an ephemeral I/O Sandbox for host-side operations outside a live lease.

## Volume layout

`VolumePaths` (`src/fleet_rlm/files/volume_paths.py`) resolves every durable path under one mount point. Every Sandbox mounts the Volume at `workspaces/<workspace_id>` (validated by `require_scoped_volume_subpath()` in `src/fleet_rlm/daytona/provisioning.py`), so one Workspace never sees another's bytes.

| Path | Contents |
| --- | --- |
| `attachments/{attachment_id}/` | Durable Attachment catalog: `blob` plus `meta.json` |
| `artifacts/{artifact_id}/` | Workspace-durable committed Artifacts: `blob` plus `meta.json` |
| `MEMORIES.md` | Workspace Memory records at the Volume root |
| `files/` | Host-visible Workspace file area served to API clients |
| `sessions/{session_id}/workspace/` | Private Session Workspace, append/update-only, survives failed Runs |
| `sessions/{session_id}/runs/{run_id}/attachments/` | Run-scoped staged Attachments |
| `sessions/{session_id}/runs/{run_id}/artifacts/` | Run-scoped Artifact Candidates before promotion |
| `sessions/{session_id}/runs/{run_id}/result.json` | Private commit-gated result snapshot, not an Artifact |

Bundled Skills stay host-owned; they are never copied onto the Volume.

## Key abstractions

| Abstraction | File | Role |
| --- | --- | --- |
| `AsyncDaytonaVolumeFS` | `src/fleet_rlm/daytona/workspace_fs.py` | Native async byte I/O (`fs.upload_file`/`download_file`) for FastAPI-facing paths |
| `DaytonaSandboxVolumeFs` | `src/fleet_rlm/daytona/workspace_fs.py` | Synchronous mounted-byte view used only by DSPy host tools on the worker thread |
| `DaytonaSessionWorkspaceFS` / `AsyncDaytonaSessionWorkspaceFS` | `src/fleet_rlm/daytona/workspace_fs.py` | Session Workspace port: list, stat, paged reads with cursors, write, append |
| `DaytonaWorkspaceGateway` | `src/fleet_rlm/daytona/workspace_gateway.py` | Opens one purpose-labelled ephemeral I/O Sandbox per operation group, always deleted on exit |
| `DaytonaWorkspaceVolumeGateway` | `src/fleet_rlm/daytona/workspace_gateway.py` | Byte-level `WorkspaceVolumeGateway` adapter over the same ephemeral Sandbox |
| `cleanup_orphan_bytes` | `src/fleet_rlm/daytona/workspace_gateway.py` | Removes stale Artifact Candidates and run-scoped bytes older than a grace period, returning `OrphanCleanupReport` |
| `build_workspace_agent_code` / `run_workspace_agent` | `src/fleet_rlm/daytona/workspace_agent.py` | Generates and executes the stdlib-only in-sandbox agent for workspace mutations |
| `DaytonaWorkspaceMemoryStore` | `src/fleet_rlm/daytona/workspace_memory.py` | Append and tail-read the root `MEMORIES.md` through the agent |

## How mutations are kept safe

Mutations do not go through the generic `fs.upload_file` path. Fleet uploads one stdlib-only agent script (`build_workspace_agent_code()` in `src/fleet_rlm/daytona/workspace_agent.py`) and runs it inside the Sandbox per operation (`run_workspace_agent`, `run_workspace_agent_async`). The agent opens paths through a chain of `dir_fd` handles anchored at the Volume root, rejects symlinks, and reports structured JSON results or typed storage errors (`WorkspaceAgentStorageError`), which the host maps to `WorkspaceStorageError` or public memory errors.

Supported agent operations are `list`, `stat`, `read`, `read_page`, `tail_read`, `write`, `append`, and `memory_append`:

- `write_text(..., overwrite=True)` replaces via `os.replace` when the backend allows it; Volume backends that reject atomic rename fall back to non-atomic overwrite, keeping new content when only the file `fsync` fails (`src/fleet_rlm/daytona/workspace_fs.py`, `_atomic_run`).
- Session Workspace is deliberately append/update-only: list, stat, paged read, write, and append exist; there is no delete Tool.
- Text reads are paged with opaque cursors: `_encode_text_cursor()` binds the cursor to path and byte size, and staleness is detected on decode. Listing cursors wrap the last name.
- `DaytonaSessionWorkspaceFS` and its async twin enforce `max_file_bytes` and expose `last_warnings` for bounded advisory metadata.

## Ephemeral I/O gateway

Host-side code that needs Volume access without a live lease goes through `DaytonaWorkspaceGateway.open_sandbox()` in `src/fleet_rlm/daytona/workspace_gateway.py`. It serializes per-Workspace access with an `asyncio.Lock`, creates one ephemeral Sandbox labelled with `fleet-package`, `purpose`, and `workspace_id`, verifies mount and snapshot provenance, ensures the shared layout directories, yields the Sandbox, and deletes it via `asyncio.shield` in `finally` so cancellation cannot leak it. `open_workspace()` wraps this into the public `WorkspaceFileSession` port with sha256 precondition checks (`WorkspaceFileConflictError`) on optimistic writes.

`cleanup_orphan_bytes()` reuses the gateway to sweep the Volume: it lists the artifacts root and sessions tree (bounded by `max_files`, default 1024), retains anything referenced by committed storage refs or active/completed Runs, skips anything newer than the one-hour default grace period, and deletes only unrecognized run-scoped or candidate blobs. Counts come back as scanned, removed, retained, and skipped-fresh.

## Workspace Memory

`DaytonaWorkspaceMemoryStore` in `src/fleet_rlm/daytona/workspace_memory.py` uses exactly one file, `MEMORIES.md` at the Volume root, enforced at construction. Records are validated by `src/fleet_rlm/files/memory_models.py`: each append is a UTC-timestamped `- [YYYY-MM-DDTHH:MM:SSZ] **category**: learning` line capped at `WORKSPACE_MEMORY_MAX_RECORD_BYTES` (4,096). Reads are tail-only with a hard aggregate budget of `WORKSPACE_MEMORY_BYTE_BUDGET` (262,144 bytes) and return typed `truncated`, `bytes_returned`, and `total_bytes` metadata. Concurrent appends are serialized by a bounded LRU of process-local locks keyed on the memory file's parent directory.

The operator-facing description of these ports lives in [Workspace files and Memory](features--workspace-files-memory).

## Integration points

- Host tools exposed to the RLM loop (`read_workspace_text` and friends) wrap these ports and are defined in `src/fleet_rlm/files/workspace_tools.py`; they ride the sync filesystem view inside [the interpreter and broker](systems--daytona-runtime--interpreter-and-broker).
- Artifact Candidate promotion and `result.json` writes happen during `TurnLifecycle.finish()`; see [Turn pipeline](systems--turn-pipeline).
- Mount and layout verification is owned by the provisioner; see [Provisioning and snapshots](systems--daytona-runtime--provisioning-and-snapshots).

## Entry points for modification

- Layout changes: `src/fleet_rlm/files/volume_paths.py` plus the `ensure_*_layout` helpers in `src/fleet_rlm/daytona/provisioning.py`.
- Cursor or size semantics: `src/fleet_rlm/daytona/workspace_fs.py` and `src/fleet_rlm/files/workspace_models.py`.
- Agent safety rules (fd-chain open, symlink rejection, operation set): `build_workspace_agent_code()` in `src/fleet_rlm/daytona/workspace_agent.py`.
- Memory budgets: `WORKSPACE_MEMORY_BYTE_BUDGET` and `WORKSPACE_MEMORY_MAX_RECORD_BYTES` in `src/fleet_rlm/files/memory_models.py`; these are host constants, not `FLEET_*` settings.

## Key source files

| File | What to read first |
| --- | --- |
| `src/fleet_rlm/daytona/workspace_fs.py` | `DaytonaSessionWorkspaceFS`, cursor helpers, `_atomic_run` |
| `src/fleet_rlm/daytona/workspace_gateway.py` | `open_sandbox()`, `cleanup_orphan_bytes()` |
| `src/fleet_rlm/daytona/workspace_agent.py` | `build_workspace_agent_code()` operation dispatch |
| `src/fleet_rlm/daytona/workspace_memory.py` | `DaytonaWorkspaceMemoryStore.read_tail()` / `append_record()` |
