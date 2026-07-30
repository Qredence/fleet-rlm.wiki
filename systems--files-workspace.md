# Files and workspace

This module owns every durable byte the system manages outside the database: Attachments, the Session Workspace, Workspace Memory, and Artifact staging. All durability sits on Workspace Volume Scope, reached through path-policy and gateway seams that keep host topology out of the public contract.

## Purpose

- Manage the Attachment lifecycle: streamed upload, integrity verification, and private Run staging.
- Provide the append/update-only Session Workspace and public `files/` namespace with paged reads and checksum preconditions.
- Keep one bounded cross-session Workspace Memory log.
- Enforce safe logical volume paths for every storage operation.

## Key abstractions

| Abstraction | Role | Source |
| --- | --- | --- |
| `AttachmentLifecycleService` | Upload (chunked, size-capped, SHA-256), authorization, integrity check, and Run staging with rollback | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/lifecycle.py` |
| `AttachmentRef`, `PreparedAttachments`, `RunAttachmentSink` | Public metadata and the private sink protocol for staging bytes into a Run environment | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/models.py` |
| `FileToolHost` | Turn-bound `dspy.Tool` surface for Attachment reads and Artifact Candidate publication; reauthorizes every call | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/tools.py` |
| `WorkspaceToolHost` | Session Workspace tools: `list_workspace_files`, `stat_workspace_file`, `read_workspace_text` (max 10,000 chars per page), `write_workspace_text`, `append_workspace_text`; no delete | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/workspace_tools.py` |
| `WorkspaceFileService` / `WorkspaceAccessGateway` | Public `files/` namespace facade over mounted Workspace storage; conflicts raise `WorkspaceFileConflictError` | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/workspace_access.py` |
| `WorkspaceMemoryToolHost` + `WorkspaceMemoryStore` | `read_workspace_memory` / `update_workspace_memory`; canonical `- [timestamp] **Category**: learning` records | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/memory_tools.py`, `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/memory_models.py` |
| `VolumePaths` | Logical path layout and validation (`validate_mount_path`, `validate_path_id`); default mount `/home/daytona/fleet` | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/volume_paths.py` |
| `HostWorkspaceVolumeGateway` / `OfflineHostVolumeGateway` / `HostVolumeMirror` | Credential-free host-backed adapters for deterministic tests | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/host_volume.py` |

## How it works

Uploads stream through `AttachmentLifecycleService.upload` in fixed chunks with an early size cap, then land in volume blob storage and catalog metadata, with blob rollback on failure. When a Turn selects Attachments, `prepare_run` re-reads each blob, verifies size and SHA-256, and stages copies at Session/Run-scoped logical paths; any failure rolls back the staged writes in reverse order.

The Session Workspace is append/update-only and durable immediately, independent of Turn Commit and Sandbox replacement. Writes use atomic replace where the backend allows it, with a non-atomic overwrite fallback for volume backends that reject `os.replace`. Generated code reaches it only through `WorkspaceToolHost`, whose `WorkspaceToolError` codes (`not_found`, `conflict`, `too_large`, `unsupported_storage`, `unavailable`) keep failures safe and actionable. `read_workspace_text` and `read_workspace_memory` are budgeted (10,000 chars per page and a 256 KiB memory log tail, `WORKSPACE_MEMORY_BYTE_BUDGET` in `memory_models.py`).

```mermaid
flowchart TB
    subgraph Public
      API[HTTP routes] --> WFS[WorkspaceFileService]
    end
    subgraph Turn
      LLM[Generated code] --> WTH[WorkspaceToolHost]
      LLM --> MTH[WorkspaceMemoryToolHost]
      LLM --> FTH[FileToolHost]
    end
    WFS --> GW[WorkspaceAccessGateway]
    WTH --> FS[SessionWorkspaceFS]
    MTH --> MEM[WorkspaceMemoryStore]
    FTH --> VFS[VolumeBlobFs]
    GW --> VP[VolumePaths]
    FS --> VP
    MEM --> VP
    VFS --> VP
    VP --> VOL[(Workspace Volume Scope)]
    VOL --> DAY[Daytona: daytona/workspace_fs.py + workspace_gateway.py]
    VOL --> HOST[Tests: host_volume.py]
```

Runtime availability differs by environment: Daytona registers the full workspace, memory, and artifact surface; Deno advertises Session Workspace as unavailable and offers Attachment reads and Skills only.

## Integration points

- Public `files/` routes call `WorkspaceFileService`; see [REST endpoints](api--rest-endpoints).
- Daytona volume backends live in `daytona/workspace_fs.py` and `daytona/workspace_gateway.py`; see [Daytona runtime](daytona-runtime/index.md).
- Artifact Candidates published through `FileToolHost` are validated by `ArtifactPromotion` and committed by `TurnLifecycle.finish()`; see [Artifacts](systems--artifacts) and [Turn commit and replay](turn-pipeline/index.md).
- Operator views: [Attachments](features--attachments) and [Workspace files and memory](features--workspace-files-memory).

## Entry points for modification

- New workspace tool or verb: extend `WorkspaceToolHost.as_tools()` and the matching `SessionWorkspaceFS` implementation; never add a delete tool.
- New path shape: extend `VolumePaths`; always route tokens through `validate_path_id`.
- Memory format or budgets: change `memory_models.py`; records are validated line by line on read, so format changes affect stored history.
- New storage backend: implement `WorkspaceAccessGateway`, `WorkspaceMemoryStore`, and the volume protocols; mirror the host adapters in `host_volume.py` for tests.

## Key source files

| File | Contents |
| --- | --- |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/lifecycle.py` | `AttachmentLifecycleService` upload and staging |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/models.py` | Attachment domain values and `RunAttachmentSink` |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/tools.py` | `FileToolHost` attachment/artifact tools |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/workspace_tools.py` | `WorkspaceToolHost` session workspace tools |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/workspace_access.py` | `WorkspaceFileService`, gateway protocol, host test adapter |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/memory_models.py`, `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/memory_tools.py` | Memory record format, budgets, store protocol, tools |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/volume_paths.py` | Logical volume layout and path safety |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/host_volume.py` | Host-backed test volume adapters |

## Related pages

- [Artifacts](systems--artifacts)
- [Daytona runtime volume backends](daytona-runtime/index.md)
- [Glossary](overview--glossary)
