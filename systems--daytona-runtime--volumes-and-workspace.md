# Volumes and workspace
Active contributors: Zachary BENSALEM, Zochory


## Purpose

Fleet stores Workspace state on the policy-selected Daytona Volume. Session
Sandboxes mount a Workspace-scoped subpath; host-facing volume and workspace
operations use short-lived I/O Sandboxes; Run tools use the retained Session
runtime. The provider-neutral file ports live under `src/fleet_rlm/workspace/`,
while Daytona-specific acquisition is in `src/fleet_rlm/runtime/daytona/`.

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `DaytonaWorkspaceGateway` | `src/fleet_rlm/runtime/daytona/workspace_gateway.py` | Ephemeral mounted I/O Sandbox gateway. |
| `DaytonaWorkspaceVolumeGateway` | `src/fleet_rlm/runtime/daytona/workspace_gateway.py` | Byte-level Volume adapter for Attachments and Artifacts. |
| `AsyncDaytonaSessionWorkspaceFS` | `src/fleet_rlm/workspace/storage.py` | Async Session Workspace file port. |
| `DaytonaSessionWorkspaceFS` | `src/fleet_rlm/workspace/storage.py` | Sync facade used by the interpreter bridge. |
| `AsyncDaytonaVolumeFS` | `src/fleet_rlm/workspace/storage.py` | Byte-level mounted Volume filesystem. |
| `DaytonaWorkspaceMemoryStore` | `src/fleet_rlm/workspace/memory.py` | `memory/MEMORIES.md` record store. |
| `run_workspace_agent()` | `src/fleet_rlm/daytona/workspace_agent/client.py` | Remote file/memory operation entry point. |

## How it works

```mermaid
graph TD
    Run["retained Session Sandbox"] --> Sync["DaytonaSessionWorkspaceFS"]
    Sync --> Async["AsyncDaytonaSessionWorkspaceFS"]
    Async --> Agent["Workspace Agent"]
    HTTP["workspace and volume routes"] --> Gateway["workspace_gateway.py"]
    Gateway --> IO["ephemeral I/O Sandbox"]
    IO --> Agent
    Agent --> Volume["Volume Workspace subpath"]
    Memory["DaytonaWorkspaceMemoryStore"] --> Agent
```

The committed policy uses Volume `fleet-volume` mounted at
`/home/daytona/fleet`. `provisioning.py` creates shared directories and
Workspace/Session/Run scopes. Attachment, Artifact, memory, and staging paths
are bounded by the workspace path contract.

The `files/*` host tools route through the retained Run Sandbox. REST
workspace/volume operations route through `DaytonaWorkspaceGateway`, which
creates a purpose-labelled ephemeral Sandbox, verifies the mount, runs the
operation, and closes the provider lease. Both paths use the same remote
Workspace Agent and compare-and-mutate semantics.

Workspace Memory is stored at `memory/MEMORIES.md`. Reads tolerate malformed
records with bounded diagnostics; mutations are serialized and use checksums,
inode checks, and atomic-or-capability-ordered publishing in the remote
agent. A bounded digest can enter the RLM Session context, but full Memory
content is loaded only through its authorized tool.

## Integration points

- Run environment and capabilities:
  `src/fleet_rlm/runtime/daytona/run_environment.py`.
- Remote locking and mutation:
  [Workspace Agent](systems--daytona-runtime--workspace-agent).
- Attachments and Artifacts:
  [Attachments](features--attachments) and
  [Artifacts](features--artifacts-publication).
- Memory promotion:
  [Memory candidates](features--memory-candidates).

## Entry points for modification

- Mount and directory contracts: `src/fleet_rlm/daytona/provisioning.py`.
- Gateway and I/O lease behavior:
  `src/fleet_rlm/runtime/daytona/workspace_gateway.py`.
- File ports and caches: `src/fleet_rlm/workspace/storage.py`.
- Memory records and digest: `src/fleet_rlm/workspace/memory.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/runtime/daytona/workspace_gateway.py` | Ephemeral I/O Sandbox gateway |
| `src/fleet_rlm/workspace/storage.py` | Workspace and Volume filesystem ports |
| `src/fleet_rlm/workspace/memory.py` | Memory store and injection digest |
| `src/fleet_rlm/daytona/provisioning.py` | Volume paths and mount verification |
| `src/fleet_rlm/daytona/workspace_agent/client.py` | Remote agent host adapter |
