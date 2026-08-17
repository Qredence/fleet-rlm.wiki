# Daytona runtime

Active contributors: Zachary BENSALEM

## Purpose

`src/fleet_rlm/daytona/` is the only package in the backend allowed to import the Daytona SDK. Everything Fleet does with Daytona — creating Sandboxes, mounting the Workspace Volume, running generated code, mediating host tools, mutating workspace files, storing Workspace Memory, probing provider health — crosses this boundary. Other packages speak to abstract ports (`SandboxPlatform`, `VolumeClient`, interpreter contracts); only this package translates those ports into SDK calls.

The package also owns the architectural rule that keeps the async SDK usable from DSPy's synchronous interpreter port: the composition owns exactly one process-scoped `AsyncDaytona` client on the uvicorn loop, and only the DSPy worker thread sees an explicit, injectable sync view of async sandbox objects.

## Directory layout

```
src/fleet_rlm/daytona/
├── __init__.py                  # side-effect free; import adapters from owning modules
├── admission.py                 # bounded concurrent lease capacity (permits)
├── broker_source.py             # pure Python-source generation for the in-sandbox broker
├── diagnostics.py               # `fleet doctor daytona` probe
├── dspy_sync_bridge.py          # sync view over async sandbox objects
├── errors.py                    # sanitized provider error mapping
├── http_broker.py               # broker transport: poll/fulfill host tools
├── interpreter.py               # DaytonaCodeInterpreter for dspy.RLM
├── interpreter_output.py        # public stdout/output stream projection
├── lifecycle.py                 # confirmed deletion lifecycle (absence probing)
├── memory_outbox_reconcile.py   # P23 crash-recoverable Memory promotion delivery
├── optimization_evaluator.py    # GEPA lanes' sandbox-evaluator adapter
├── platform.py                  # LiveDaytonaPlatform / LiveDaytonaVolumeClient
├── provisioning.py              # Sandbox/Volume spec, mount verification, image contract
├── recursive_child_runtime.py   # child-RLM sandbox runtime factory
├── run_environment.py           # Daytona Run-environment inventory + Run preparer wiring
├── sandbox_lease.py             # typed lease seam for confirmed teardown (P20)
├── session_manager.py           # DaytonaSessionManager: Session sandbox ownership
├── snapshot-requirements.txt    # baked-in generated-code packages
├── workspace_agent.py           # host adapter + P22 versioned install/handshake
├── workspace_agent_runtime.py   # stdlib-only remote agent program source
├── workspace_fs.py              # Session Workspace filesystem port implementation
├── workspace_gateway.py         # ephemeral mounted I/O Sandbox gateway
└── workspace_memory.py          # memory/MEMORIES.md store over the agent
```

## Key abstractions

| Type / function | File | Description |
|---|---|---|
| `DaytonaSessionManager` | `src/fleet_rlm/daytona/session_manager.py` | Owns per-Session Sandbox reuse, replacement, idle-stop, and release |
| `SandboxLease` / `SandboxLeaseReceipt` | `src/fleet_rlm/daytona/sandbox_lease.py` | One handle's confirmed, idempotent close with typed outcomes |
| `DaytonaAdmission` | `src/fleet_rlm/daytona/admission.py` | Process-local bound (max 8) on active Interpreter Leases |
| `confirm_absence` | `src/fleet_rlm/daytona/lifecycle.py` | Polls the provider until a Sandbox is confirmed absent |
| `SyncBridgeDispatcher` | `src/fleet_rlm/daytona/dspy_sync_bridge.py` | Composition-owned routing of worker-thread SDK coroutines |
| `DaytonaCodeInterpreter` | `src/fleet_rlm/daytona/interpreter.py` | Caller-owned interpreter; bounded output, corrective feedback |
| `DaytonaHttpToolBroker` | `src/fleet_rlm/daytona/http_broker.py` | HTTP-in-sandbox host-tool / SUBMIT mediation |
| `DaytonaWorkspaceGateway` | `src/fleet_rlm/daytona/workspace_gateway.py` | One ephemeral mounted I/O Sandbox per operation group |
| `AsyncDaytonaSessionWorkspaceFS` | `src/fleet_rlm/daytona/workspace_fs.py` | Session Workspace file port over the mounted agent |
| `DaytonaWorkspaceMemoryStore` | `src/fleet_rlm/daytona/workspace_memory.py` | `memory/MEMORIES.md` record store |
| `run_workspace_agent` | `src/fleet_rlm/daytona/workspace_agent.py` | Host adapter to the installed remote agent |
| `LiveDaytonaPlatform` | `src/fleet_rlm/daytona/platform.py` | `SandboxPlatform` over the async SDK client |
| `SandboxProvisioner` | `src/fleet_rlm/daytona/provisioning.py` | Create/verify Sandboxes against the expected mount |

## How it works

One Turn touches the package top to bottom: the composition builds the platform and manager once; a Run acquisition claims a lease; the interpreter executes generated code through the broker; workspace tools route through the gateway and the installed agent; release schedules an idle stop rather than deleting the Sandbox.

```mermaid
graph TD
    APP["create_app / composition"] -->|one AsyncDaytona client| PLAT["platform.py LiveDaytonaPlatform"]
    APP --> MGR["session_manager.py DaytonaSessionManager"]
    MGR --> ADM["admission.py permit"]
    MGR --> PROV["provisioning.py SandboxProvisioner"]
    MGR --> LEASE["sandbox_lease.py SandboxLease"]
    RUN["rlm/runner.py dspy.RLM"] --> INTP["interpreter.py DaytonaCodeInterpreter"]
    INTP -->|worker thread| BRIDGE["dspy_sync_bridge.py sync view"]
    INTP --> BROKER["http_broker.py + broker_source.py"]
    BROKER -->|preview URL poll/fulfill| SBX["Daytona Sandbox"]
    FILES["files/* workspace + memory tools"] --> AGENT["workspace_agent.py installed agent"]
    AGENT --> SBX
    GW["workspace_gateway.py ephemeral I/O Sandbox"] --> AGENT
    MGR -->|release| IDLE["300 s idle stop policy"]
    LEASE --> LIFE["lifecycle.py confirm_absence"]
    LIFE --> SBX
```

The sync/async bridge rule: Daytona SDK objects are loop-affine to the composition loop. `src/fleet_rlm/daytona/dspy_sync_bridge.py` posts SDK coroutines from the DSPy worker thread to the registered composition loop via `asyncio.run_coroutine_threadsafe` and blocks until they settle; a registered loop calling the bridge directly fails fast (`InterpreterThreadError`) so the circular wait cannot form. Per-composition `SyncBridgeDispatcher` instances keep overlapping app/test inventories from clobbering each other (P20).

The one process-scoped `AsyncDaytona` is built in `src/fleet_rlm/daytona/platform.py` `build_daytona_client()` from TOML-profile settings, with explicit `api_url` so ambient SDK endpoint discovery cannot bypass policy.

## Integration points

- Turn execution: `src/fleet_rlm/rlm/runner.py` receives the prepared interpreter from `src/fleet_rlm/daytona/run_environment.py`; see [Turn pipeline](systems--turn-pipeline) and [Interpreter contract](systems--rlm-runtime--interpreter-contract).
- Host tools: workspace and memory tools from `src/fleet_rlm/files/` execute against the mounted agent; see [Workspace file tools](systems--files-workspace) and [Workspace memory](systems--workspace-memory).
- Child RLMs: `src/fleet_rlm/daytona/recursive_child_runtime.py` builds per-child runtimes with fresh Sandbox leases; see [Recursive calls](systems--rlm-runtime--recursive-calls).
- Diagnostics: `fleet doctor daytona` drives `src/fleet_rlm/daytona/diagnostics.py`; see [Live Daytona proofs](features--live-verification).

## Entry points for modification

- New provider operation: extend the `SandboxPlatform` protocol in `src/fleet_rlm/daytona/provisioning.py` and implement it in `src/fleet_rlm/daytona/platform.py`; never import the SDK elsewhere.
- Lifecycle semantics (purge order, provider action, confirmation budgets): `src/fleet_rlm/daytona/sandbox_lease.py` `SandboxLeasePolicy`.
- Interpreter behavior (output caps, no-progress repairs): `src/fleet_rlm/daytona/interpreter.py` and its constants.
- Remote operation set: `src/fleet_rlm/daytona/workspace_agent.py` protocol constants plus `src/fleet_rlm/daytona/workspace_agent_runtime.py`; bump `WORKSPACE_AGENT_PROTOCOL_VERSION` together.

## Key source files

| File | Role |
|---|---|
| `src/fleet_rlm/daytona/session_manager.py` | Session sandbox lifecycle authority |
| `src/fleet_rlm/daytona/sandbox_lease.py` | Confirmed teardown seam |
| `src/fleet_rlm/daytona/dspy_sync_bridge.py` | Sync/async transport bridge |
| `src/fleet_rlm/daytona/interpreter.py` | DSPy-facing code interpreter |
| `src/fleet_rlm/daytona/http_broker.py` | Host-tool broker transport |
| `src/fleet_rlm/daytona/workspace_gateway.py` | Ephemeral I/O Sandbox gateway |
| `src/fleet_rlm/daytona/workspace_agent.py` | Workspace Agent host adapter (P22) |
| `src/fleet_rlm/daytona/run_environment.py` | Run-environment inventory and preparation wiring |
