# Daytona runtime
Active contributors: Zachary BENSALEM, Zochory


## Purpose

`src/fleet_rlm/daytona/` is the only backend package that imports the Daytona
SDK. It owns provider clients, Snapshot and Volume contracts, Sandbox
provisioning, interpreter execution, the HTTP tool broker, child runtimes,
leases, and provider-safe error mapping. The live Run-environment composition
is in `src/fleet_rlm/runtime/daytona/`.

The Daytona SDK is asynchronous and loop-affine. The DSPy interpreter is
synchronous. `src/fleet_rlm/daytona/broker.py` provides the explicit bridge
between those ownership models.

## Directory layout

```text
src/fleet_rlm/daytona/
├── _cleanup.py                 # shared cleanup helper
├── _lease.py                   # RootSessionLease state and close support
├── admission.py                # bounded provider admission
├── broker.py                   # HTTP broker, SUBMIT, sync bridge
├── diagnostics.py              # fleet doctor daytona
├── errors.py                   # sanitized Daytona failures
├── interpreter.py              # CodeInterpreter and execution backends
├── interpreter_output.py       # bounded stdout projection
├── lifecycle.py                # deletion phases and absence confirmation
├── platform.py                 # SDK-backed platform and Volume client
├── provisioning.py             # Sandbox/Volume specs and layout
├── recursive_child_runtime.py  # child Sandbox leases
├── runtime.py                  # DaytonaRuntime and child environments
├── sandbox_lease.py            # confirmed Sandbox close
├── session_manager.py          # Session Sandbox acquisition and reuse
├── snapshot-requirements.txt   # exact packages baked into the Snapshot
└── workspace_agent/            # installed remote Workspace Agent

src/fleet_rlm/runtime/daytona/
├── run_environment.py          # live RunEnvironment and capability composition
└── workspace_gateway.py        # ephemeral I/O Sandbox gateways
```

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `LiveDaytonaPlatform` | `src/fleet_rlm/daytona/platform.py` | Async SDK adapter for Sandbox and Volume operations. |
| `DaytonaSandboxSpec` / `VolumeConfig` | `src/fleet_rlm/daytona/provisioning.py` | Immutable resource, Snapshot, Volume, and mount contracts. |
| `SandboxProvisioner` | `src/fleet_rlm/daytona/provisioning.py` | Creates and verifies expected Sandbox state. |
| `DaytonaSessionManager` | `src/fleet_rlm/daytona/session_manager.py` | Acquires, reuses, replaces, and releases Session Sandboxes. |
| `InterpreterLease` | `src/fleet_rlm/daytona/session_manager.py` | Per-Run provider binding and release handle. |
| `DaytonaRuntime` | `src/fleet_rlm/daytona/runtime.py` | Root Session runtime and child environment composition. |
| `DaytonaCodeInterpreter` | `src/fleet_rlm/daytona/interpreter.py` | DSPy `CodeInterpreter` adapter. |
| `DaytonaHttpToolBroker` | `src/fleet_rlm/daytona/broker.py` | Host-tool and `SUBMIT` transport through a Sandbox preview. |
| `SyncBridgeDispatcher` | `src/fleet_rlm/daytona/broker.py` | Worker-thread to composition-loop bridge. |
| `SandboxLease` | `src/fleet_rlm/daytona/sandbox_lease.py` | Confirmed teardown and typed close receipt. |
| `run_daytona_doctor()` | `src/fleet_rlm/daytona/diagnostics.py` | Disposable provider proof without Fleet domain rows. |

## How it works

```mermaid
graph TD
    App["composition/live.py"] --> Client["platform.py"]
    App --> Manager["DaytonaSessionManager"]
    Manager --> Provision["SandboxProvisioner"]
    Manager --> Lease["InterpreterLease"]
    Run["runtime/daytona/run_environment.py"] --> Manager
    Lease --> Interpreter["DaytonaCodeInterpreter"]
    Interpreter --> Broker["DaytonaHttpToolBroker"]
    Interpreter --> Bridge["SyncBridgeDispatcher"]
    Broker --> Sandbox["Daytona Sandbox"]
    Bridge --> Sandbox
    Workspace["workspace/storage.py"] --> Gateway["runtime/daytona/workspace_gateway.py"]
    Gateway --> Sandbox
    Child["rlm/recursion.py"] --> ChildRuntime["recursive_child_runtime.py"]
    ChildRuntime --> Sandbox
```

`composition/live.py` creates one provider client and the session manager.
`run_environment.py` acquires a verified Session Sandbox, constructs the
caller-owned interpreter and host capabilities, and returns the preparation
ports consumed by the Turn pipeline.

Session Sandboxes mount the policy-selected Volume subpath for one Workspace.
The retained Session runtime can be reused across Turns, while child and
volume-I/O Sandboxes use separate leases. Snapshot identity and mount shape
are verified before reuse.

Generated Python executes through `DaytonaCodeInterpreter`. On live Sandboxes,
the broker uploads and starts a stdlib-only HTTP server, polls pending host
tool calls, streams bounded stdout, and extracts the typed `SUBMIT` frame.
The sync bridge posts async SDK work to the composition loop and rejects
same-loop synchronous waits.

`SandboxLease` makes provider teardown observable and confirmed: interpreter
close, purge, provider stop/delete, absence confirmation, then admission
release. Late acquisitions and child workers remain owned until settlement.

## Integration points

- [Turn preparation](systems--turn-pipeline--preparation) consumes the live
  `RunEnvironment`.
- [Interpreter and broker](systems--daytona-runtime--interpreter-and-broker) documents generated
  code and host-tool mediation.
- [Provisioning and snapshots](systems--daytona-runtime--provisioning-and-snapshots) documents the
  immutable image and mount contract.
- [Volumes and workspace](systems--daytona-runtime--volumes-and-workspace) covers durable file state.
- [RLM recursion](systems--rlm-runtime--recursive-calls) supplies child requests.

## Entry points for modification

- Keep SDK imports in this package.
- Change provider creation in `platform.py`, contracts in `provisioning.py`,
  and lifecycle confirmation in `sandbox_lease.py`/`lifecycle.py`.
- Change sync execution or broker protocol in `broker.py` and
  `interpreter.py` together.
- Change live preparation wiring in
  `src/fleet_rlm/runtime/daytona/run_environment.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/daytona/platform.py` | Daytona SDK client adapters |
| `src/fleet_rlm/daytona/session_manager.py` | Session Sandbox ownership |
| `src/fleet_rlm/daytona/provisioning.py` | Snapshot, Volume, mount, and layout rules |
| `src/fleet_rlm/daytona/broker.py` | Host broker, `SUBMIT`, and sync bridge |
| `src/fleet_rlm/daytona/sandbox_lease.py` | Confirmed close semantics |
| `src/fleet_rlm/runtime/daytona/run_environment.py` | Turn environment composition |
