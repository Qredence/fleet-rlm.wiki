# Sandboxes and leases
Active contributors: Zachary BENSALEM, Zochory


## Purpose

`DaytonaSessionManager` owns Session Sandbox reuse and replacement.
`SandboxLease` owns confirmed provider teardown. Admission, late-acquisition
retention, deletion confirmation, and typed close receipts keep provider
resources owned until they actually settle.

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `DaytonaSessionManager` | `src/fleet_rlm/daytona/session_manager.py` | Session-scoped Sandbox acquisition, reuse, replacement, and release. |
| `InterpreterLease` | `src/fleet_rlm/daytona/session_manager.py` | Run binding to a retained Session Sandbox. |
| `ActiveLeaseRegistry` | `src/fleet_rlm/daytona/session_manager.py` | Prevents conflicting active leases for one Session. |
| `DaytonaAdmission` / `DaytonaAdmissionPermit` | `src/fleet_rlm/daytona/admission.py` | Bounded process-local provider capacity. |
| `SandboxLease` | `src/fleet_rlm/daytona/sandbox_lease.py` | Confirmed close pipeline and receipt. |
| `confirm_absence()` | `src/fleet_rlm/daytona/lifecycle.py` | Polls until provider deletion is observed. |
| `ChildRuntimeLease` | `src/fleet_rlm/daytona/recursive_child_runtime.py` | Disposable child interpreter ownership. |

## How it works

`DaytonaSessionManager.acquire()` registers the Session/Run pair, waits for
admission, and starts provider work under the Turn deadline. It reuses a
verified binding, lazily replaces an unusable or Snapshot-mismatched Sandbox,
or provisions a new one. Late provider work is retained by the cleanup
boundary instead of cancelled into an orphan.

The retained Session Sandbox is stopped after the configured idle interval,
not deleted after every Turn. A later acquisition restarts and re-verifies it.
Child RLMs and ephemeral workspace I/O use separate leases and Volume scopes.

`SandboxLease.aclose()` closes the interpreter, runs the purge hook, applies
the provider stop/delete action, confirms absence when deletion is expected,
and releases admission. The typed `SandboxLeaseReceipt` reports component
outcomes without raw provider exceptions. Timeouts quarantine ownership rather
than pretending cleanup completed.

```mermaid
graph TD
    Request["Session lease request"] --> Registry["ActiveLeaseRegistry"]
    Registry --> Admission["DaytonaAdmission"]
    Admission --> Manager["DaytonaSessionManager"]
    Manager --> Reuse{"verified binding?"}
    Reuse -->|yes| Binding["InterpreterLease"]
    Reuse -->|no| Provision["SandboxProvisioner"]
    Provision --> Binding
    Binding -->|idle release| Stop["delayed stop"]
    Binding -->|retire/child/I/O| Lease["SandboxLease"]
    Lease --> Close["close + purge + provider action"]
    Close --> Confirm["confirm_absence"]
    Confirm --> Receipt["typed receipt"]
```

## Integration points

- Turn preparation acquires and releases the Run binding; see
  [Turn pipeline](systems--turn-pipeline).
- Snapshot identity and mount verification are in
  [Provisioning](systems--daytona-runtime--provisioning-and-snapshots).
- Child lease cleanup is in
  [Recursive calls](systems--rlm-runtime--recursive-calls).
- Workspace I/O Sandboxes use
  `src/fleet_rlm/runtime/daytona/workspace_gateway.py`.

## Entry points for modification

- Session reuse and idle stop: `session_manager.py`.
- Close ordering and confirmation budgets: `sandbox_lease.py` and
  `lifecycle.py`.
- Capacity: `admission.py`.
- Child late-acquisition cleanup: `recursive_child_runtime.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/daytona/session_manager.py` | Session Sandbox and InterpreterLease ownership |
| `src/fleet_rlm/daytona/sandbox_lease.py` | Confirmed close and receipts |
| `src/fleet_rlm/daytona/lifecycle.py` | Deletion phases and absence confirmation |
| `src/fleet_rlm/daytona/admission.py` | Provider capacity |
| `src/fleet_rlm/daytona/recursive_child_runtime.py` | Child runtime leases |
