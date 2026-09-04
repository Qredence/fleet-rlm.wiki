# Workspace agent
Active contributors: Zachary BENSALEM, Zochory


## Purpose

The Workspace Agent is a versioned stdlib-only program executed inside a
Daytona Sandbox for Workspace file and Memory operations. Its host adapter is
`src/fleet_rlm/daytona/workspace_agent/client.py`; protocol/source generation
is in `protocol.py`; the remote implementation is `runtime.py`.

The Agent keeps compare-and-mutate inside the mounted Sandbox. This avoids a
host-side read-modify-write gap when a retained Session Sandbox and an
ephemeral I/O Sandbox share a Workspace subpath.

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `run_workspace_agent()` / async variant | `src/fleet_rlm/daytona/workspace_agent/client.py` | Host entry points for one remote operation. |
| `WorkspaceAgentMetrics` | `src/fleet_rlm/daytona/workspace_agent/client.py` | Per-Sandbox install and request evidence. |
| `WorkspaceAgentProtocolError` | `src/fleet_rlm/daytona/workspace_agent/protocol.py` | Fail-closed handshake/protocol failure. |
| `build_installed_workspace_agent_source()` | `src/fleet_rlm/daytona/workspace_agent/protocol.py` | Versioned installed module source. |
| `build_workspace_agent_request_code()` | `src/fleet_rlm/daytona/workspace_agent/protocol.py` | Compact request shim. |
| `handle(request)` | `src/fleet_rlm/daytona/workspace_agent/runtime.py` | Remote dispatch and locked mutation implementation. |

## How it works

```mermaid
graph TD
    Host["run_workspace_agent"] --> Handshake["version/checksum handshake"]
    Handshake -->|valid| Request["compact JSON request"]
    Handshake -->|missing or stale| Install["upload installed module"]
    Install --> Handshake
    Request --> Remote["handle(request)"]
    Remote --> Lock["dir-fd + flock + inode checks"]
    Lock --> Mutate["read/write/append/patch/memory"]
    Mutate --> Publish["replace/recreate/overwrite + fsync"]
    Publish --> Response["bounded typed response"]
```

First use checks the installed protocol version, runtime checksum, supported
operations, byte bounds, and capability claims. A missing or mismatched
install is uploaded once to a non-Volume path and checked again. A failed
handshake raises `WorkspaceAgentProtocolError`; live Sandboxes do not silently
fall back to an unverified protocol.

Inside the Sandbox, `open_chain()` rejects unsafe paths and symlinks,
`fcntl.flock` serializes mutations, and inode revalidation closes replacement
races. `expected_sha256` is evaluated inside the same locked operation.
Publishing prefers `os.replace`, then uses a recreate or overwrite fallback
for provider filesystems that reject replacement, with fsync and bounded
warnings.

The remote operation vocabulary includes list/stat/read/tail/page reads,
write/append/patch/delete/unlink, Memory migration, and Memory append/edit/
delete. The host maps conflicts, missing paths, unsupported storage, and
protocol failures to closed typed errors.

## Integration points

- Workspace and Memory ports call the Agent; see
  [Volumes and workspace](systems--daytona-runtime--volumes-and-workspace).
- `MemoryOutboxReconciler` in `src/fleet_rlm/workspace/memory.py` replays
  crash-recoverable promotion intents through the same path.
- [Interpreter and broker](systems--daytona-runtime--interpreter-and-broker) explains the distinct
  generated-code broker; the Workspace Agent is a file/memory protocol.

## Entry points for modification

- Add an operation in `protocol.py`, `runtime.py`, and the supported-operation
  manifest together.
- Bump the protocol version when wire or locking semantics change.
- Change request/response bounds only with host and remote validation tests.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/daytona/workspace_agent/client.py` | Host install, handshake, metrics, and calls |
| `src/fleet_rlm/daytona/workspace_agent/protocol.py` | Source, request, response, and error contract |
| `src/fleet_rlm/daytona/workspace_agent/runtime.py` | Remote safe path and mutation implementation |
| `src/fleet_rlm/workspace/storage.py` | File-port callers |
| `src/fleet_rlm/workspace/memory.py` | Memory and outbox callers |
