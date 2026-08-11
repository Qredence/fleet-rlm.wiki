# Volumes, mounts, and Workspace state
Active contributors: Zachary BENSALEM

Daytona compute is disposable; the Workspace Volume is durable. Fleet mounts
only a validated Workspace subpath into a Sandbox and addresses bytes through
logical paths below the configured mount root. The default mount is
`/home/daytona/fleet`. A mount is never the whole provider Volume and a
Sandbox filesystem is never the product Workspace.

## Volume identity and layout

`VolumeConfig` owns the server-selected Volume name and validated mount path.
`get_or_create_volume_id()` resolves the provider identity, while
`VolumePaths` derives all logical roots:

```text
/home/daytona/fleet/
├── attachments/<attachment-uuid>/{blob,meta.json}
├── artifacts/<artifact-uuid>/{blob,meta.json}
├── files/                         # independent Workspace files
├── projects/<safe-slug>/          # durable model-named deliverables
├── memory/MEMORIES.md             # canonical Workspace Memory
└── sessions/<session-uuid>/
    ├── workspace/                 # immediate Session Workspace
    └── runs/<run-uuid>/
        ├── attachments/           # staged inputs
        ├── artifacts/             # private Run outputs
        └── result.json             # private typed-result derivative
```

Provisioning creates shared roots, Session roots, and Run roots with mode
`700`. Existing path conflicts with files fail closed. Root and child runtime
mounts are scoped as:

- root: `workspaces/<workspace_uuid>`;
- recursive child: `recursive/<workspace_uuid>/<run_uuid>/<positive_call_index>`.

Only non-zero UUID ownership is accepted. `require_scoped_volume_subpath()`
requires exactly one `workspaces/<uuid>` component; recursive paths have their
own canonical validator. Volume names and mount paths reject separators,
traversal, NUL, system directories, filesystem root, and malformed slashes.

## Two gateway shapes

`DaytonaWorkspaceGateway` creates one purpose-labelled ephemeral I/O Sandbox
for a bounded operation group. It resolves the Volume, mounts exactly one
Workspace subpath, refreshes and verifies the Sandbox, ensures shared layout,
and deletes the I/O Sandbox in `finally` with a 15-second cancellation grace.
An `async with open_workspace(...)` block therefore batches byte or Workspace
operations against one mounted scope; independent calls create independent
I/O Sandboxes. A per-Workspace lock prevents concurrent gateway operations
from racing provider setup.

`DaytonaWorkspaceVolumeGateway` is the byte adapter used by Attachment,
Artifact, result-snapshot, and orphan-cleanup services. Its
`_DaytonaWorkspaceVolumeSession` rejects every logical path outside the
validated mount before provider I/O. The public `/api/volume/tree` route uses
the same gateway for a bounded read-only listing: paths and timestamps only,
never contents, provider paths, or mutation.

```mermaid
sequenceDiagram
    participant S as FastAPI/service
    participant G as WorkspaceVolumeGateway
    participant IO as ephemeral I/O Sandbox
    participant V as Workspace Volume

    S->>G: open_workspace(workspace_id)
    G->>V: resolve Volume ID
    G->>IO: create + mount workspaces/<uuid>
    G->>IO: verify Snapshot, labels, mount, layout
    S->>IO: grouped read/write/list
    IO->>V: durable bytes
    S-->>G: context exit
    G->>IO: bounded delete
```

## Session Workspace resource lifecycle

Session Workspace lives at `sessions/{session_id}/workspace/`. It is immediate
private state, not Session History, an Artifact, or a Turn Commit side effect.
Writes and appends survive failed/cancelled Runs, interpreter shutdown, and
Sandbox replacement. The Daytona Run preparation binds this root into
Workspace host Tools, alongside a separate `projects/` root for deliverables.

The supported operations are list, stat, paged text read, bounded write,
append, delete, and one-unique-occurrence text edit. Deletes remove a regular
file or an empty directory only; they never recurse, follow symlinks, or
operate on FIFOs and other non-regular nodes. Edits and deletes can carry an
optional expected SHA-256. The provider-side Workspace Agent compares and
mutates inside one mounted operation, using locks and inode revalidation;
there is no host read followed by a second-Sandbox write TOCTOU window.

Workspace writes are UTF-8 and bounded by policy. Reads use cursors for
large files. If a Volume backend rejects atomic `os.replace`, the agent uses a
non-atomic overwrite fallback and retains the new content when only final
file `fsync` fails; unrelated replacement failures fail closed. Mutations
never target Attachment or Artifact roots.

## Workspace memory

Daytona-only Workspace Memory is the canonical
`memory/MEMORIES.md` log. On first access, a legacy root `MEMORIES.md` is
migrated into `memory/` by the mounted agent without losing content. Reads are
tolerant with bounded warnings; writes are strict, process-locally serialized
by a sidecar lock, and publish one fsync-backed rewrite. V2/v3 identities and
provenance prevent ambiguous targeting; duplicate IDs fail closed. `remember`
is idempotent for the same record, while edit and forget perform one
read-modify-publish operation.

Turn preparation may inject at most a 4 KiB digest containing relevant matches
followed by newest active records. Full Memory remains behind host-mediated
Tools. Memory is immediate Workspace state and survives Turn failure or
Sandbox replacement. Multi-process append serialization is not coordinated;
the deployment contract currently assumes one Fleet host writer.

## Safety model

`validate_mount_path`, UUID/project-slug validators, and
`resolve_under_root` handle logical path construction. The generated
`workspace_agent.py` then opens directory chains without symlink following,
locks the target or sidecar, checks regular-file identity, and performs the
operation inside the mounted Sandbox. This two-layer design protects both
against malformed model/tool input and against provider-side path races.

The sync and async filesystem adapters share a cache generation. Reads can
reuse bounded content/list metadata only when the path is cacheable; every
mutation invalidates the generation so an in-flight stale read cannot repopulate
the cache. Provider 404 is interpreted as absence only at the adapter boundary.

## Attachments, Artifacts, and snapshots

Attachments are staged into a Run-scoped directory and Artifact Candidates are
written privately before `RunLifecycle.finish()` promotes them. A successful
Daytona Run may write one private `result.json` under its Run root; it is
commit-gated, is not an Artifact, and is not replay source. Failed or stale
Run bytes are eligible for the deferred orphan sweep after the grace period,
while committed Artifact references, active Runs, and completed snapshots are
retained.

## Source and test map

| Abstraction | Full repository-root source path | Focused evidence |
| --- | --- | --- |
| Logical Volume layout and mount validators | `src/fleet_rlm/files/volume_paths.py` and `src/fleet_rlm/daytona/provisioning.py` | `tests/unit/backend/test_volume_paths.py` |
| Ephemeral mounted gateway and orphan cleanup | `src/fleet_rlm/daytona/workspace_gateway.py` | `tests/unit/backend/daytona/test_workspace_gateway.py`, `tests/unit/backend/daytona/test_workspace_volume_call_counts.py` |
| Async and sync byte/filesystem adapters | `src/fleet_rlm/daytona/workspace_fs.py` | `tests/unit/backend/files/test_workspace_fs.py`, `tests/unit/backend/daytona/test_workspace_fs_cache.py` |
| Mounted-agent path safety and atomic mutation | `src/fleet_rlm/daytona/workspace_agent.py` | `tests/unit/backend/daytona/test_workspace_agent_delete_patch.py` |
| Workspace Memory lifecycle | `src/fleet_rlm/daytona/workspace_memory.py` | `tests/unit/backend/daytona/test_workspace_memory.py`, `tests/unit/backend/daytona/test_workspace_memory_concurrency.py` |
| Run-bound sinks and capability registration | `src/fleet_rlm/daytona/run_environment.py` | `tests/contracts/backend/test_workspace_turn_flow.py` |

The deterministic private composition uses a host filesystem mirror and
in-memory run sink from
`src/fleet_rlm/composition/testing.py`.
It is deliberately credential-free and does not claim to prove Daytona mount
isolation or provider durability.
