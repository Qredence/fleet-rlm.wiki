# Daytona runtime
Active contributors: Zachary BENSALEM

## Purpose

The Daytona runtime subsystem is how Fleet RLM gets compute. The backend runs one fresh native `dspy.RLM` per Turn, and each of those RLMs executes inside a Daytona sandbox with a caller-owned interpreter. The subsystem owns the exclusive boundary to the daytona SDK, the one process-scoped `AsyncDaytona` client, the composition that installs the runtime into the FastAPI lifespan, the interpreter lease lifecycle, and the Workspace Volume Scope that survives sandbox replacement.

Two rules frame the whole design. First, every daytona SDK import lives inside `src/fleet_rlm/daytona/`; nothing else in the backend touches the SDK. Second, provisioning, lifecycle, filesystem, and FastAPI-facing workspace operations stay native async, and only DSPy's synchronous interpreter seam gets an explicit allowlisted async-to-sync view that blocks a single worker thread.

## Directory layout

```
src/fleet_rlm/composition/daytona.py                  # process-scoped Daytona inventory, installed by FastAPI lifespan
src/fleet_rlm/daytona/platform.py                     # AsyncDaytona client + LiveDaytonaPlatform/VolumeClient adapters
src/fleet_rlm/daytona/provisioning.py                 # sandbox spec, volume config, layout, SandboxProvisioner
src/fleet_rlm/daytona/session_manager.py              # Interpreter Lease acquire/release, admission, idle stop
src/fleet_rlm/daytona/interpreter.py                  # DaytonaCodeInterpreter, DSPy-compatible execute()
src/fleet_rlm/daytona/interpreter_output.py           # public RLMOutput deltas and step-stream closure
src/fleet_rlm/daytona/dspy_sync_bridge.py             # allowlisted synchronous view for DSPy worker threads
src/fleet_rlm/daytona/http_broker.py                  # in-sandbox HTTP broker for host-tool mediation
src/fleet_rlm/daytona/broker_source.py                # generated broker server + SUBMIT source
src/fleet_rlm/daytona/workspace_gateway.py            # ephemeral mounted I/O Sandboxes for Volume operations
src/fleet_rlm/daytona/workspace_fs.py                 # async/sync Session Workspace file adapters + cache
src/fleet_rlm/daytona/workspace_agent.py              # host adapter for the remote stdlib workspace agent
src/fleet_rlm/daytona/workspace_agent_runtime.py      # stdlib-only agent program executed in the sandbox
src/fleet_rlm/daytona/workspace_memory.py             # memory/MEMORIES.md store over the mounted Volume
src/fleet_rlm/daytona/run_environment.py              # DaytonaRuntimeResources + Run preparation adapter
src/fleet_rlm/daytona/recursive_child_runtime.py      # disposable runtimes for native recursive child RLMs
src/fleet_rlm/daytona/optimization_evaluator.py       # no-volume evaluator sandbox lifecycle
src/fleet_rlm/daytona/diagnostics.py                  # fleet doctor daytona
src/fleet_rlm/daytona/errors.py                       # sanitized provider error types
src/fleet_rlm/daytona/bindings.py                     # provider-neutral SandboxBinding re-exports
src/fleet_rlm/daytona/snapshot-requirements.txt       # exact == pins baked into the snapshot image
```

## Key abstractions

| Type | File | One-line description |
| --- | --- | --- |
| `RuntimeInventory` | `src/fleet_rlm/composition/daytona.py` | The complete route-facing runtime graph installed and detached by the FastAPI lifespan |
| `AsyncDaytona` | `src/fleet_rlm/daytona/platform.py` | The one process-scoped SDK client; platform and volume adapters wrap it |
| `DaytonaRuntimeResources` | `src/fleet_rlm/daytona/run_environment.py` | Provider-owned clients, admission, and session manager for one process |
| `DaytonaSessionManager` | `src/fleet_rlm/daytona/session_manager.py` | Acquire/release Interpreter Leases, sandbox reuse, replace, idle stop |
| `InterpreterLease` | `src/fleet_rlm/daytona/session_manager.py` | One Run's interpreter binding with caller-owned shutdown |
| `DaytonaCodeInterpreter` | `src/fleet_rlm/daytona/interpreter.py` | DSPy-compatible `execute()` with host-tool and SUBMIT mediation |
| `DaytonaWorkspaceGateway` | `src/fleet_rlm/daytona/workspace_gateway.py` | Ephemeral, Workspace-subpath-mounted I/O Sandboxes for Volume operations |
| `DaytonaWorkspaceVolumeGateway` | `src/fleet_rlm/daytona/workspace_gateway.py` | Byte adapter (attachments, artifacts) over the same I/O Sandboxes |
| `DefaultRunPreparer` | `src/fleet_rlm/daytona/run_environment.py` | Prepares each Run: environment lease, tools, memory digest, attachments |

## How it works

`create_app()` in `src/fleet_rlm/app.py` installs handlers and the static Skill catalog. The FastAPI lifespan then calls `install_daytona_composition()` from `src/fleet_rlm/composition/daytona.py`, which validates settings, registers the bridge service loop, builds every runtime module, reconciles stale settling Runs from a previous process, and returns a `RuntimeInventory`. Shutdown drains pending Turn cleanup, disposes resources, and unregisters the bridge loop.

When a Turn arrives, the flow below shows how Daytona resources serve it. The `_DaytonaEnvironmentProvider` in `src/fleet_rlm/daytona/run_environment.py` acquires an `InterpreterLease`, mounts the Workspace Volume subpath, and hands the interpreter to the fresh RLM.

```mermaid
graph TD
    API[POST /api/sessions/{id}/turns] --> TC[TurnCoordinator]
    TC --> PREP[DefaultRunPreparer]
    PREP --> SM[DaytonaSessionManager.acquire<br/>admission permit cap 8]
    SM --> PLAT[LiveDaytonaPlatform]
    PLAT --> SBX[Sandbox from snapshot]
    SBX --> MOUNT[VolumeMount workspaces/&lt;id&gt;]
    SM --> LEASE[InterpreterLease]
    LEASE --> RLM[dspy.RLM per Turn]
    RLM --> EXEC[interpreter.execute]
    EXEC --> BROKER[HTTP broker in sandbox]
    BROKER --> TOOLS[Host tools + SUBMIT]
    RLM --> EVT[RuntimeEvents to SSE]
    SM --> RELEASE[release + idle stop]
```

Within one Run the interpreter calls reuse one context, so Python state persists across RLM iterations. Every later Run gets a fresh context. Replacing a Sandbox remounts the Workspace Volume but drops Python globals.

## Integration points

- `src/fleet_rlm/composition/daytona.py` is the only composition that builds a live inventory; `src/fleet_rlm/composition/testing.py` installs the credential-free private test composition instead.
- `TurnCoordinator` in `src/fleet_rlm/chat/turn_coordinator.py` owns stream orchestration and terminal ordering; it receives the RLM and preparation from the inventory.
- `RunLifecycleService` in `src/fleet_rlm/chat/run_lifecycle.py` owns the atomic Turn Commit; `RunCleanupSupervisor` in `src/fleet_rlm/chat/run_cleanup.py` owns late sandbox acquisition cleanup.
- `src/fleet_rlm/api/routes/volume.py` exposes the read-only `/api/volume/tree` path view through the workspace volume gateway.
- `scripts/check_codebase_tree.py` and `tests/contracts/backend/test_daytona_import_boundary.py` mechanically enforce the SDK import boundary.

## Entry points for modification

- To change what resources a Run gets, edit `build_daytona_composition()` and `DaytonaRuntimeResources` in `src/fleet_rlm/daytona/run_environment.py`.
- To change lease or sandbox policy, edit `src/fleet_rlm/daytona/session_manager.py`.
- To add a new daytona module, keep it under `src/fleet_rlm/daytona/` and extend `EXPECTED_DAYTONA_MODULES` in `tests/contracts/backend/test_daytona_import_boundary.py`.
- Run `make check-codebase-tree` and `make check` after touching the boundary or composition.

## Key source files

| File | What it owns |
| --- | --- |
| `src/fleet_rlm/composition/daytona.py` | Settings validation, inventory build, startup settling recovery, deferred orphan cleanup, install/dispose |
| `src/fleet_rlm/daytona/platform.py` | `AsyncDaytona` client construction, `LiveDaytonaPlatform`, `LiveDaytonaVolumeClient`, state normalization |
| `src/fleet_rlm/daytona/run_environment.py` | `DaytonaRuntimeResources`, `_DaytonaEnvironmentProvider`, `build_run_preparation` |
| `src/fleet_rlm/daytona/session_manager.py` | `DaytonaSessionManager`, `DaytonaAdmission`, `ActiveLeaseRegistry`, `InterpreterLease` |
| `src/fleet_rlm/daytona/interpreter.py` | `DaytonaCodeInterpreter`, backends, corrective feedback, no-progress stop |

See [Sandboxes and leases](systems--daytona-runtime--sandboxes-and-leases), [Interpreter and broker](systems--daytona-runtime--interpreter-and-broker), [Volumes and workspace](systems--daytona-runtime--volumes-and-workspace), and [Provisioning and snapshots](systems--daytona-runtime--provisioning-and-snapshots) for the detail. The broader [architecture](overview--architecture) page shows where this subsystem sits in the Turn flow, and the [Turn pipeline](systems--turn-pipeline) and [RLM runtime](systems--rlm-runtime) pages cover the layers that consume it.
