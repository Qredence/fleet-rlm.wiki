# Daytona runtime

The `daytona/` package is the only place Daytona SDK imports live in the Fleet RLM backend. It owns Sandbox and interpreter lifecycle, the in-sandbox HTTP tool broker, Volume-backed durable filesystems, Workspace Memory, provisioning and Snapshot management, and the `fleet doctor daytona` diagnostics.

## Purpose

Daytona is the full Run Environment in Fleet RLM: every Turn executes inside a Daytona Sandbox with a workspace-scoped Volume mount, durable Attachments and Artifacts, Session Workspace files, and Workspace Memory. The package translates the async Daytona SDK into Fleet's domain contracts (leases, bindings, workspace ports, error taxonomy) so the rest of the backend never touches provider types.

The boundary is enforced mechanically: `scripts/check_codebase_tree.py` fails if a Daytona SDK import appears outside `src/fleet_rlm/daytona/`. Composition builds one process-scoped `AsyncDaytona` client in `src/fleet_rlm/composition/daytona.py` and hands it to the adapters here. Everything is native async except one explicit allowlisted sync view, built by `sync_sandbox()` in `src/fleet_rlm/daytona/interpreter.py`, which bridges `asyncio.run_coroutine_threadsafe` for DSPy's synchronous `CodeInterpreter.execute()` seam on the DSPy worker thread.

## Directory layout

| File | Responsibility |
| --- | --- |
| `src/fleet_rlm/daytona/session_manager.py` | Lease acquire/release, global admission, active-lease registry, idle stop, fencing, replace |
| `src/fleet_rlm/daytona/interpreter.py` | Per-Turn code interpreter, SUBMIT finalization, repair feedback, sync bridge |
| `src/fleet_rlm/daytona/http_broker.py` | Threaded in-sandbox HTTP server that executes host tool calls through the preview link |
| `src/fleet_rlm/daytona/provisioning.py` | Sandbox image spec, Volume mount spec, layout creation, mount verification |
| `src/fleet_rlm/daytona/platform.py` | `build_daytona_client`, `LiveDaytonaPlatform`, `LiveDaytonaVolumeClient` |
| `src/fleet_rlm/daytona/bindings.py` | `SandboxBinding` record, SQLAlchemy `BindingStore`, `InMemoryBindingStore` |
| `src/fleet_rlm/daytona/workspace_fs.py` | Async and sync Volume filesystems, paged Session Workspace reads |
| `src/fleet_rlm/daytona/workspace_gateway.py` | Ephemeral I/O Sandbox gateway for grouped Volume operations, orphan cleanup |
| `src/fleet_rlm/daytona/workspace_agent.py` | Stdlib-only in-sandbox agent script for workspace mutations |
| `src/fleet_rlm/daytona/workspace_memory.py` | `MEMORIES.md` append/tail-read store |
| `src/fleet_rlm/daytona/run_environment.py` | Daytona `RunEnvironment` provider, `LiveKernelResources`, `build_turn_preparation` |
| `src/fleet_rlm/daytona/errors.py` | Provider error classification, mapping, and message sanitization |
| `src/fleet_rlm/daytona/diagnostics.py` | `run_daytona_doctor` behind `fleet doctor daytona` |
| `src/fleet_rlm/daytona/snapshot-requirements.txt` | Exact `==` pinned packages baked into the Snapshot |

## Resource ownership

Ownership is layered so that no component deletes what it does not own:

1. `LiveKernelResources` (`src/fleet_rlm/daytona/run_environment.py`) holds the process-scoped client, platform, session manager, and model bundle. Its `adispose()` closes the session manager and the client.
2. `DaytonaSessionManager` (`src/fleet_rlm/daytona/session_manager.py`) owns Sandbox lifecycle policy per Session. Release never deletes a Sandbox; the Volume identity is preserved across replacement.
3. `InterpreterLease` owns one fresh `DaytonaCodeInterpreter` per Run. `InterpreterLease.release()` shuts the interpreter down and releases admission; the lease-owned REPL context is deleted, never the Sandbox itself.
4. Bundled Skills stay host-owned and are never copied onto the Volume. Durable operator data lives only under the workspace-scoped Volume subpath `workspaces/<workspace_id>`.

## How it fits the system

```mermaid
flowchart LR
    subgraph Turn pipeline
        P[Turn preparation] --> L[InterpreterLease]
        L --> I[DaytonaCodeInterpreter]
    end
    SM[DaytonaSessionManager] --> PL[LiveDaytonaPlatform]
    SM --> BS[BindingStore]
    I --> B[DaytonaHttpToolBroker]
    I --> WS[Workspace agent]
    PL --> SDK[AsyncDaytona client]
    B --> SDK
    WS --> SDK
```

- Turn preparation and lease acquisition: see [Turn pipeline](systems--turn-pipeline).
- The interpreter Protocol, tool wrapping, and observation contract: see [RLM runtime](systems--rlm-runtime).
- What operators see of these files: see [Workspace files and Memory](features--workspace-files-memory).
- Building and releasing the Snapshot: see [Deployment](deployment).
- System context: see [Architecture](overview--architecture) and [Glossary](overview--glossary).

## Sub-pages

| Page | Scope |
| --- | --- |
| [Sandboxes and leases](systems--daytona-runtime--sandboxes-and-leases) | Session manager, admission, bindings, platform client |
| [Interpreter and broker](systems--daytona-runtime--interpreter-and-broker) | Interpreter lifecycle, SUBMIT protocol, HTTP tool broker |
| [Volumes and workspace](systems--daytona-runtime--volumes-and-workspace) | Workspace filesystems, gateway, agent, memory, volume layout, orphan cleanup |
| [Provisioning and snapshots](systems--daytona-runtime--provisioning-and-snapshots) | Provisioner, snapshot build contract, doctor diagnostics |

## Entry points for modification

- Change Sandbox reuse, fencing, or idle policy in `DaytonaSessionManager` (`src/fleet_rlm/daytona/session_manager.py`).
- Change execution semantics (output caps, repair feedback, no-progress detection) in `DaytonaCodeInterpreter` (`src/fleet_rlm/daytona/interpreter.py`).
- Change Volume layout in `VolumePaths` (`src/fleet_rlm/files/volume_paths.py`) and the layout helpers in `src/fleet_rlm/daytona/provisioning.py`; bump the Snapshot name in `src/fleet_rlm/daytona/provisioning.py` and rebuild with `scripts/daytona_snapshot.py` when baked-in dependencies change in `src/fleet_rlm/daytona/snapshot-requirements.txt`.
- Change provider error mapping in `src/fleet_rlm/daytona/errors.py`; keep messages sanitized for API clients.

## Key source files

| File | Anchor |
| --- | --- |
| `src/fleet_rlm/daytona/__init__.py` | Public re-exports of the package |
| `src/fleet_rlm/daytona/run_environment.py` | Provider adapter wired into `DefaultTurnPreparer` |
| `src/fleet_rlm/composition/daytona.py` | One process-scoped composition install/dispose |
| `src/fleet_rlm/snapshot_contract.py` | Immutable Snapshot naming policy |
| `scripts/daytona_snapshot.py` | Snapshot create/validate CLI |
