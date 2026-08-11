# Sandboxes, admission, and Interpreter Leases
Active contributors: Zachary BENSALEM

`DaytonaSessionManager` is the lifecycle seam between a Run and provider
compute. It coordinates process-local capacity, one active Interpreter Lease
per Session, durable Sandbox bindings, exact Workspace mounts, replacement,
and idle stop. It does not own Turn Commit; the Turn coordinator owns stream
settlement and cleanup ordering.

## Admission and Session exclusivity

`DaytonaAdmission` is a bounded semaphore. The configured process limit is
positive and capped at eight. Acquisition uses the Turn's absolute deadline,
so capacity exhaustion becomes a bounded `DaytonaAdmissionTimeoutError` and
does not consume a slot. `DaytonaAdmissionPermit.release()` is idempotent,
which is important when cancellation, timeout adoption, and normal cleanup
converge.

Admission is not the same as Session serialization. The process-wide
`ActiveLeaseRegistry` separately allows at most one active Interpreter Lease
for a Session. A second Run for the same Session fails with an
`ActiveLeaseConflictError` while unrelated Sessions may use the remaining
capacity.

```mermaid
sequenceDiagram
    participant C as Turn preparation
    participant R as ActiveLeaseRegistry
    participant A as DaytonaAdmission
    participant M as SessionManager
    participant P as Daytona provider

    C->>R: claim (session_id, run_id)
    R-->>C: one Session holder or conflict
    C->>A: acquire before deadline
    A-->>C: idempotent permit
    C->>M: resolve Volume + binding
    M->>P: get/start/create and verify Sandbox
    P-->>M: running, scoped Sandbox
    M-->>C: InterpreterLease
    C->>C: execute Run
    C->>M: release
    M->>P: shutdown interpreter; schedule idle stop
    M-->>R: release Session holder
    M-->>A: release permit
```

If provider work is still in flight when the caller deadline or cancellation
fires, the manager adopts the acquisition task. Cleanup waits for the provider
operation, releases the permit and Session claim, shuts down any interpreter,
and quarantines the late Sandbox. This prevents a timed-out caller from
leaving a live provider resource outside the ownership graph.

## Binding and reuse policy

The persisted `SandboxBinding` records:

- Session, Workspace, Volume, and Sandbox identities;
- the exact `workspaces/<workspace_id>` Volume subpath;
- the configured mount path;
- provider state (`running`, `stopped`, `fencing`, `quarantined`, or
  `unrecoverable`);
- the last verification timestamp.

Reuse is allowed only when the binding matches the expected Volume identity,
Workspace, subpath, and mount path. The provider object must also pass
`SandboxProvisioner.verify()`, which checks the exact Snapshot and mount
metadata. A stopped, paused, or archived Sandbox is started and re-fetched.
Explicit not-found means the binding cannot be reused; provider auth, network,
timeout, quota, and 5xx errors are not treated as absence.

An existing `fencing` binding is fail-closed. Startup recovery fences settling
Sessions by persisting `fencing`, awaiting a bounded forced stop, and then
persisting `quarantined`. A Run cannot acquire a Sandbox while the old provider
state is uncertain.

## Replacement preserves storage

Replacement is for an unrecoverable Sandbox or Snapshot/mount mismatch. The
manager:

1. requires a real non-zero Workspace and User identity;
2. deletes the old Sandbox when an identity is available;
3. retains the existing Volume ID;
4. recreates a Sandbox from the fixed Snapshot with the same
   `workspaces/<workspace_id>` subpath;
5. verifies provenance and mount metadata;
6. upserts a new `running` binding.

The replacement is compute replacement, not Workspace replacement. Files,
Attachments, Artifacts, Projects, Memory, and private Run derivatives stay on
the Volume. The new Run still receives a fresh interpreter and a new
Interpreter Lease.

```mermaid
flowchart LR
    B["binding"] --> V{"scope + snapshot valid?"}
    V -->|yes, running| R["reuse Sandbox"]
    V -->|yes, stopped/paused| S["start then verify"]
    V -->|no or missing| Q["quarantine old binding"]
    Q --> N["create replacement"]
    N --> M["same Volume ID + workspace subpath"]
    M --> L["persist running binding + fresh lease"]
```

## Release and idle stop

`InterpreterLease.release()` is idempotent and shuts down the caller-owned
`DaytonaCodeInterpreter` before releasing the process permit and Session
registry entry. `DaytonaSessionManager.release()` performs the synchronous
shutdown off the event loop, then schedules the retained root Sandbox for
the default five-minute idle stop. A new acquire cancels that task. The task
checks the active registry and binding again before stopping, then records
`stopped`; it never stops a Sandbox that has been claimed again.

Composition shutdown cancels idle tasks, drains cleanup jobs, deletes tracked
Sandboxes best-effort, and closes the single process-scoped Daytona client.
The [provisioning page](systems--daytona-runtime--provisioning-and-snapshots) describes startup
recovery and deferred orphan cleanup.

## Recursive child runtimes

Native recursive calls do not borrow the root lease. The child factory takes
the same bounded admission, creates an ephemeral Sandbox, and mounts
`recursive/<workspace_id>/<run_id>/<positive-call-index>`. Authorization is
checked before creation and again before returning the child lease. Close
shuts down the child interpreter, purges regular files under the mount,
deletes the child Sandbox, and releases admission with a bounded cleanup wait.
Child failure or cancellation cannot silently retain a child provider resource.

## Source and test map

| Abstraction | Full repository-root source path | Contract tests |
| --- | --- | --- |
| Admission, active Session registry, lease ownership, replacement, idle stop | `src/fleet_rlm/daytona/session_manager.py` | `tests/unit/backend/test_daytona_admission.py`, `tests/unit/backend/test_workspace_volume_isolation.py` |
| Provider states and create/start/stop/delete adapters | `src/fleet_rlm/daytona/platform.py` | `tests/unit/backend/test_sandbox_lifecycle.py` |
| Mount/spec/layout verification | `src/fleet_rlm/daytona/provisioning.py` | `tests/unit/backend/daytona/test_sandbox_spec.py` |
| Recursive child leases | `src/fleet_rlm/daytona/recursive_child_runtime.py` | `tests/live/backend/test_phase2_daytona_recursive.py` |
| Provider-neutral persisted binding model | `src/fleet_rlm/runtime/bindings.py` | `tests/unit/backend/test_sandbox_binding_repository.py` |

The deterministic private composition has no provider Sandbox, admission
semaphore, binding lifecycle, or replacement path. It supplies explicit test
doubles instead; do not document that composition as a degraded Daytona mode.
