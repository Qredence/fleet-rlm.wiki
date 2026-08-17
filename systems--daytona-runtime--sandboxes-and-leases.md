# Sandboxes and leases

Active contributors: Zachary BENSALEM

## Purpose

Fleet treats a Daytona Sandbox as owned state, never as a fire-and-forget provider request. Two seams carry that ownership: `src/fleet_rlm/daytona/session_manager.py` decides how one Session's Sandbox is reused, replaced, or stopped, and `src/fleet_rlm/daytona/sandbox_lease.py` (introduced in P20/QRE-155) makes every teardown — retained Session release, recursive-child close, temporary Volume-I/O disposal, startup recovery fencing — follow one confirmed lifecycle with a typed receipt.

## Directory layout

```
src/fleet_rlm/daytona/
├── session_manager.py   # DaytonaSessionManager, InterpreterLease, ActiveLeaseRegistry
├── sandbox_lease.py     # SandboxLease, SandboxLeasePolicy, SandboxLeaseReceipt, OwnedAcquisition
├── lifecycle.py         # classify_deletion_phase, confirm_absence
├── admission.py         # DaytonaAdmission, DaytonaAdmissionPermit
├── platform.py          # LiveDaytonaPlatform (get/create/delete/start/stop)
└── provisioning.py      # SandboxProvisioner.verify / verify_run_layout
```

## Key abstractions

| Type / function | File | Description |
|---|---|---|
| `DaytonaSessionManager` | `src/fleet_rlm/daytona/session_manager.py` | Acquire/release/replace/fence Session Sandboxes |
| `InterpreterLease` | `src/fleet_rlm/daytona/session_manager.py` | Acquired interpreter binding for one Run |
| `ActiveLeaseRegistry` | `src/fleet_rlm/daytona/session_manager.py` | At most one active lease per Session per process |
| `SandboxLease` | `src/fleet_rlm/daytona/sandbox_lease.py` | Owns one handle and its idempotent close |
| `SandboxLeasePolicy` | `src/fleet_rlm/daytona/sandbox_lease.py` | Lifecycle shape: provider action, confirmation, admission coupling |
| `SandboxLeaseReceipt` | `src/fleet_rlm/daytona/sandbox_lease.py` | Typed close outcomes (interpreter/provider/admission/quarantine) |
| `acquire_owned_lease` / `OwnedAcquisition` | `src/fleet_rlm/daytona/sandbox_lease.py` | Late-acquisition ownership: adopt provider work, never cancel it |
| `confirm_absence` | `src/fleet_rlm/daytona/lifecycle.py` | Bounded poll until the Sandbox is confirmed absent |
| `DaytonaAdmission` | `src/fleet_rlm/daytona/admission.py` | BoundedSemaphore (max 8) of idempotently releasable permits |
| `LiveDaytonaPlatform` | `src/fleet_rlm/daytona/platform.py` | SDK adapter; 404 is `None`, everything else raises typed |

## How it works

### Acquisition

`DaytonaSessionManager.acquire()` (`src/fleet_rlm/daytona/session_manager.py`):

1. Cancels any scheduled idle stop, then registers the Session→Run pair in the process-local `ActiveLeaseRegistry`.
2. Waits on a `DaytonaAdmissionPermit` against the Turn deadline (`src/fleet_rlm/daytona/admission.py`); the semaphore caps active leases at 8 and `DaytonaAdmissionTimeoutError` is the public failure.
3. Starts provider work as a shielded task. If the deadline or caller cancellation lands first, `_adopt_late_acquisition()` hands the in-flight acquisition to the cleanup supervisor: the Sandbox is still settled (released, fenced, retired), never stranded by a cancelled coroutine.
4. Reuses a verified `SandboxBinding` whose workspace mount matches (`binding_matches_expected`), replaces `SandboxUnrecoverable`/`SandboxSnapshotMismatch` Sandboxes lazily, or creates a new one via `SandboxProvisioner` with `workspaces/<workspace_id>` Volume subpath.
5. Verifies the run layout, persists the binding as `provider_state="running"`, and returns an `InterpreterLease` whose release clears both the permit and the active-lease registry entry.

### Confirmed deletion (the lease seam)

Provider deletion is asynchronous. `src/fleet_rlm/daytona/lifecycle.py` classifies raw provider state into `requested` → `deleting` → `absent` (plus terminal `failed`), and `confirm_absence()` polls a caller-owned probe until a not-found or destroyed observation closes ownership; timeouts and probe errors are returned as closed outcome values, not exceptions.

`SandboxLease.aclose()` runs a fixed pipeline: interpreter shutdown (off the owner loop, quarantined if it outlives `close_result_timeout_s`) → caller purge hook → provider action (`delete`/`stop`/`none`) → absence confirmation → admission permit release. The permit is always released strictly after the confirmed provider outcome or an explicit quarantine failure, and the receipt records when and why via `released_after` ∈ {`confirmed_cleanup`, `quarantine_failure`, `not_held`}. Receipts never carry raw exceptions — `_sanitize_error` keeps them typed and credential-free.

```mermaid
graph TD
    REQ["LeaseRequest"] --> REG["ActiveLeaseRegistry"]
    REG --> ADMIT["DaytonaAdmission permit"]
    ADMIT --> BIND{"SandboxBinding valid?"}
    BIND -->|yes| REUSE["_ensure_running + verify"]
    BIND -->|no/replace| CREATE["SandboxProvisioner.create"]
    REUSE --> LEASE["InterpreterLease"]
    CREATE --> LEASE
    LEASE -->|release| IDLE["idle stop after 300 s"]
    LEASE -->|retire| SL["SandboxLease.aclose"]
    SL --> ISHUT["interpreter shutdown (off-loop)"]
    ISHUT --> PURGE["purge hook"]
    PURGE --> DEL["provider delete/stop"]
    DEL --> CONF["lifecycle.confirm_absence poll"]
    CONF --> RECEIPT["SandboxLeaseReceipt + permit release"]
```

`stop(force=True)` in `src/fleet_rlm/daytona/platform.py` silently *deletes* when a stop fails. The lease policy exposes this as `stop_force`, reserved for `recovery_fence` leases; retained-session/idle stops must never force.

### Five-minute idle stop

`release()` never deletes a Session Sandbox. When `idle_stop_seconds` is set (default `DEFAULT_IDLE_STOP_SECONDS = 300.0`), release schedules an asyncio task that, after the delay, stops the Sandbox only if no active lease holder exists and the binding is still `running`, then records `provider_state="stopped"`. A subsequent acquisition cancels the pending stop via `_cancel_idle_stop()` and restarts the stopped Sandbox through `_ensure_running`.

## Integration points

- `src/fleet_rlm/chat/run_ownership.py` and the Turn pipeline acquire and release leases around each Run; see [Turn pipeline](systems--turn-pipeline).
- `src/fleet_rlm/daytona/workspace_gateway.py` creates its ephemeral I/O Sandboxes directly through `SandboxProvisioner` and tears them down with a `volume_io` `SandboxLease`.
- Startup recovery calls `DaytonaSessionManager.fence_session()` for Sandboxes retained by settling Runs; fencing rides a `recovery_fence` lease with `stop_force=True` and marks bindings `fencing` then `quarantined`.
- Recursive child RLMs close through `recursive_child` leases; see [Interpreter and broker](systems--daytona-runtime--interpreter-and-broker) and [Recursive calls](systems--rlm-runtime--recursive-calls).

## Entry points for modification

- Change capacity: `DaytonaAdmission(max_active_leases=...)` in `src/fleet_rlm/daytona/admission.py` (hard ceiling 8).
- Change the close order or confirmation budgets: `SandboxLeasePolicy` in `src/fleet_rlm/daytona/sandbox_lease.py`; defaults `confirm_timeout_s=120`, `close_result_timeout_s=60`.
- Change idle-stop behavior: `idle_stop_seconds` on `DaytonaSessionManager` (`src/fleet_rlm/daytona/session_manager.py`); a non-positive value is rejected, `None` disables the policy.
- Add a lease kind: extend `LeaseKind` and choose a matching `SandboxLeasePolicy`; receipts already classify outcomes generically.

## Key source files

| File | Role |
|---|---|
| `src/fleet_rlm/daytona/session_manager.py` | Session sandbox ownership, reuse, replace, idle stop |
| `src/fleet_rlm/daytona/sandbox_lease.py` | Confirmed close seam and receipts |
| `src/fleet_rlm/daytona/lifecycle.py` | Deletion phase model and absence probing |
| `src/fleet_rlm/daytona/admission.py` | Lease capacity permits |
| `src/fleet_rlm/daytona/platform.py` | Live SDK platform adapter |

Related: [Daytona runtime](systems--daytona-runtime) and [Provisioning and snapshots](systems--daytona-runtime--provisioning-and-snapshots).
