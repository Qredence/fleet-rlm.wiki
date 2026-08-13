# Volumes and workspace
Active contributors: Zachary BENSALEM

## Purpose

This page covers the Workspace Volume Scope: the durable volume layout Fleet owns under the mounted subpath, the ephemeral I/O Sandboxes that perform grouped volume operations, the mounted Workspace agent that executes those operations, and the durability semantics that make files survive failed Runs and sandbox replacement.

## Directory layout

```
src/fleet_rlm/daytona/workspace_gateway.py     # DaytonaWorkspaceGateway, DaytonaWorkspaceVolumeGateway, orphan cleanup
src/fleet_rlm/daytona/workspace_fs.py          # AsyncDaytonaVolumeFS, DaytonaSandboxVolumeFs, Session Workspace adapters, cache
src/fleet_rlm/daytona/workspace_agent.py       # host adapter: build code, run_workspace_agent(_async), error mapping
src/fleet_rlm/daytona/workspace_agent_runtime.py  # stdlib-only remote agent executed inside the sandbox
src/fleet_rlm/daytona/workspace_memory.py      # memory/MEMORIES.md store over the mounted Volume
src/fleet_rlm/files/volume_paths.py            # VolumePaths layout and safe path validation
src/fleet_rlm/files/volume_storage.py          # WorkspaceVolumeGateway and WorkspaceVolumeSession ports
src/fleet_rlm/api/routes/volume.py             # GET /api/volume/tree
```

## Key abstractions

| Type | File | One-line description |
| --- | --- | --- |
| `VolumePaths` | `src/fleet_rlm/files/volume_paths.py` | Validated logical layout under the mount root |
| `DaytonaWorkspaceGateway` | `src/fleet_rlm/daytona/workspace_gateway.py` | Creates one ephemeral, Workspace-subpath-mounted I/O Sandbox per operation group |
| `DaytonaWorkspaceVolumeGateway` | `src/fleet_rlm/daytona/workspace_gateway.py` | Byte adapter for attachments and artifacts over the same gateway |
| `AsyncDaytonaVolumeFS` | `src/fleet_rlm/daytona/workspace_fs.py` | Async single source of truth for mounted file operations |
| `DaytonaSandboxVolumeFs` | `src/fleet_rlm/daytona/workspace_fs.py` | Synchronous bridge for DSPy worker-thread host tools |
| `run_workspace_agent` | `src/fleet_rlm/daytona/workspace_agent.py` | Executes the packaged remote agent via `code_run` and decodes its response |
| Remote agent program | `src/fleet_rlm/daytona/workspace_agent_runtime.py` | Stdlib-only agent program: compare-and-mutate, durability fallbacks |

## The volume layout

The mount path is `/home/daytona/fleet` (from `config/fleet.toml`; validated by `validate_mount_path`, which rejects `/`, traversal, and system prefixes like `/proc` and `/etc`). Every sandbox mounts only the `workspaces/<workspace_id>` subpath of the shared Volume at that mount point; recursive children mount `recursive/<workspace_id>/<run_id>/<call_index>`. The volume name comes from policy (`volume_name`, `fleet-volume` in the committed TOML; code default `rlm-volume-dspy`).

```
/home/daytona/fleet/
  files/                                  # public independent Workspace files
  artifacts/<artifact_id>/blob            # durable Artifacts (blob + meta.json)
  attachments/<attachment_id>/blob        # durable Attachments
  projects/<slug>/                        # model-chosen durable deliverables
  sessions/<session_id>/workspace/        # Session Workspace private files
  sessions/<session_id>/runs/<run_id>/    # Run state: artifacts/, attachments/, result.json
  memory/MEMORIES.md                      # Workspace Memory log
```

## How it works

Grouped volume operations never reuse the Run's Session Sandbox. `DaytonaWorkspaceGateway.open_workspace(workspace_id, purpose=...)` acquires a per-workspace lock, provisions one ephemeral I/O Sandbox labeled with the purpose, mounts the Workspace subpath, verifies the mount, ensures the shared volume layout, and yields a file session. The finally block deletes the Sandbox with a 15-second grace. Session Workspace file tools (`write`, `append`, `delete`, `edit`, paged `read`), attachments, artifacts, and the `/api/volume/tree` route all go through this gateway.

Inside the sandbox, every operation runs as one mounted-agent `code_run`. `src/fleet_rlm/daytona/workspace_agent.py` prepends typed parameters and appends the packaged `src/fleet_rlm/daytona/workspace_agent_runtime.py` source; the agent decodes the response and maps `ok`/error payloads to typed host exceptions, including `WorkspaceConflictError` with a stable detail (`checksum_mismatch`, `not_empty`, `ambiguous`, `missing`). Compare-and-mutate happens in the same mounted operation under target locks with inode revalidation, so there is no separate host read that could reopen a cross-sandbox TOCTOU window.

```mermaid
graph TD
    TOOL[Workspace / file / memory tools] --> GW[DaytonaWorkspaceGateway.open_workspace]
    GW --> IO[ephemeral I/O Sandbox<br/>ephemeral=True]
    IO --> MOUNT[mount workspaces/&lt;workspace_id&gt;<br/>at /home/daytona/fleet]
    MOUNT --> AGENT[workspace_agent_runtime via code_run]
    AGENT --> OP[one compare-and-mutate operation<br/>target locks + inode check]
    OP --> DUR[durable rewrite: replace to O_TRUNC to recreate]
    TOOL --> VOL[DaytonaWorkspaceVolumeGateway]
    VOL --> IO
    API[/api/volume/tree] --> VOL
    API --> TREE[bounded read-only path view]
```

## Durability semantics

Mutations degrade in capability order: atomic `os.replace` first, then `O_TRUNC` overwrite, then unlink-and-recreate; a failed recreate restores the previous bytes. Backends that reject atomic `os.replace` fall back to the non-atomic overwrite, keeping new content when only the file `fsync` fails. Each rewrite fsyncs the file and the parent directory. Workspace Memory appends are serialized process-locally under a bounded idle lock cache and are immediate workspace-wide state; append serialization is process-local to one Fleet host, so appends from multiple host processes are not coordinated today.

Session Workspace files under `sessions/{session_id}/workspace/` are immediate private state that survive failed Runs and Sandbox replacement independently of Turn Commit. `Artifact` publication is commit-gated: only `RunLifecycle.finish()` promotes Artifact Candidates to UUID-unique durable paths. The private `result.json` derivative is retained per successful Run and is not an Artifact or API resource.

## Orphan cleanup

`cleanup_orphan_bytes` in `src/fleet_rlm/daytona/workspace_gateway.py` scans the artifacts and sessions roots (depth 2 and 6) after a one-hour grace and removes only uncommitted artifact-candidate blobs (`artifacts/<uuid>/blob`) and run-scoped files, retaining committed, completed, and active ones. `run_deferred_orphan_cleanup` in `src/fleet_rlm/composition/daytona.py` runs it as a background task after readiness with a 60-second timeout; a fresh Volume with no durable candidates skips provisioning an I/O Sandbox entirely.

## The volume tree route

`GET /api/volume/tree` in `src/fleet_rlm/api/routes/volume.py` returns a bounded read-only logical path view with `root`, `max_depth` (1-32, default 8), and `max_files` (1-10 000, default 2 000) query bounds. It lists files through the gateway and projects the root directories `artifacts`, `attachments`, `files`, `projects`, `sessions` by default. Invalid input returns `volume_tree_invalid` (400) and gateway failure returns `volume_unavailable` (503). It is a path view, not a general-purpose filesystem browser.

## Integration points

- `src/fleet_rlm/composition/daytona.py` constructs both gateways and wires the attachment lifecycle, artifact reader, and workspace file service to them.
- `src/fleet_rlm/daytona/run_environment.py` builds the Run sink (`_DaytonaRunSink`) and the file, project, URL, and memory tool hosts over `DaytonaSandboxVolumeFs`.
- `src/fleet_rlm/files/workspace_tools.py` exposes the workspace Tools (`write_workspace_text`, `append_workspace_text`, `read_workspace_text`, `delete_workspace_path`, `edit_workspace_text`) and project pairs over these adapters.
- `src/fleet_rlm/daytona/workspace_memory.py` implements the memory Tools over the same mounted-agent machinery.

## Entry points for modification

- Change the layout in `src/fleet_rlm/files/volume_paths.py` and the layout verification in `src/fleet_rlm/daytona/provisioning.py`.
- Change I/O Sandbox policy (ephemeral, labels, delete grace) in `src/fleet_rlm/daytona/workspace_gateway.py`.
- Change mutation fallbacks in `src/fleet_rlm/daytona/workspace_agent_runtime.py`.
- Change the tree route bounds in `src/fleet_rlm/api/routes/volume.py`.

## Key source files

| File | What it owns |
| --- | --- |
| `src/fleet_rlm/files/volume_paths.py` | Layout, path validation, `VolumePaths` |
| `src/fleet_rlm/daytona/workspace_gateway.py` | I/O Sandbox lifecycle, byte gateway, orphan cleanup |
| `src/fleet_rlm/daytona/workspace_fs.py` | File adapters, cache, session workspace projections |
| `src/fleet_rlm/daytona/workspace_agent.py` | Remote agent invocation and error mapping |
| `src/fleet_rlm/daytona/workspace_agent_runtime.py` | Remote mutation semantics and durability fallbacks |
| `src/fleet_rlm/api/routes/volume.py` | `/api/volume/tree` |

See [Daytona runtime](systems--daytona-runtime) for the subsystem overview, [Sandboxes and leases](systems--daytona-runtime--sandboxes-and-leases) for how sandboxes mount this scope, and the [Workspace files feature](features--workspace-files) and [Workspace memory feature](features--workspace-memory) pages for the user-facing capabilities.
