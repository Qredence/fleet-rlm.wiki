# Sandboxes and leases
Active contributors: Zachary BENSALEM

## Purpose

This page covers how Fleet RLM provisions sandboxes from the immutable snapshot, how a Run acquires an Interpreter Lease, what admission bounds that acquisition, and how released Session Sandboxes stop after idle and restart on the next acquisition. It also covers the synchronous bridge that lets DSPy's worker thread use async sandbox objects and the `fleet doctor daytona` diagnostics.

## Directory layout

```
src/fleet_rlm/daytona/provisioning.py        # DaytonaSandboxSpec, VolumeConfig, ExpectedWorkspaceMount, SandboxProvisioner
src/fleet_rlm/daytona/platform.py            # LiveDaytonaPlatform (SandboxPlatform impl), LiveDaytonaVolumeClient
src/fleet_rlm/daytona/session_manager.py     # DaytonaSessionManager, DaytonaAdmission, ActiveLeaseRegistry, InterpreterLease
src/fleet_rlm/daytona/dspy_sync_bridge.py    # allowlisted synchronous sandbox view for DSPy worker threads
src/fleet_rlm/daytona/diagnostics.py         # run_daytona_doctor steps and failure categories
src/fleet_rlm/daytona/errors.py              # ProviderRequestError, map_provider_error, classify_provider_error
```

## Key abstractions

| Type | File | One-line description |
| --- | --- | --- |
| `DaytonaSandboxSpec` | `src/fleet_rlm/daytona/provisioning.py` | Immutable image and resource contract: snapshot name, Python 3.13.13, exactly 2 CPU / 4 GiB / 8 GiB |
| `SandboxProvisioner` | `src/fleet_rlm/daytona/provisioning.py` | One policy boundary for creation, provenance, mount, and layout verification |
| `LiveDaytonaPlatform` | `src/fleet_rlm/daytona/platform.py` | `SandboxPlatform` over the SDK: get, create, delete, start, stop |
| `LiveDaytonaVolumeClient` | `src/fleet_rlm/daytona/platform.py` | `volume.get(name, create=...)` with volume-ready retries |
| `DaytonaSessionManager` | `src/fleet_rlm/daytona/session_manager.py` | Owns sandbox reuse, creation, replacement, idle stop, and lease release |
| `DaytonaAdmission` | `src/fleet_rlm/daytona/session_manager.py` | Bounded semaphore capping acquiring plus active leases at `max_active_daytona_leases` (max 8) |
| `ActiveLeaseRegistry` | `src/fleet_rlm/daytona/session_manager.py` | At most one active Interpreter Lease per Session per process |
| `InterpreterLease` | `src/fleet_rlm/daytona/session_manager.py` | Sandbox id, interpreter, volume identity, and caller-owned shutdown |
| `SandboxBinding` | `src/fleet_rlm/runtime/bindings.py` | Provider-neutral persisted row: sandbox, volume, mount, provider state |

## How it works

Admission bounds acquiring plus active Interpreter Leases, not retained Session Sandboxes. `DaytonaAdmission` is an `asyncio.BoundedSemaphore` sized by `max_active_daytona_leases` (8 in the committed policy in `config/fleet.toml`); a Turn whose deadline elapses while waiting gets `DaytonaAdmissionTimeoutError`.

`acquire()` first takes the per-Session active-lease slot, then the admission permit, then runs provider work under the Turn deadline. It resolves the Volume id, builds the expected Workspace mount, reuses a verified binding when one exists, otherwise creates a Sandbox from the snapshot, verifies the mount and run layout, persists the binding as `running`, and returns the lease. A released Session Sandbox is never deleted: `release()` shuts down the interpreter in a worker thread and schedules the explicit five-minute idle stop, which the next `acquire()` cancels and `_ensure_running()` reverses by starting the stopped Sandbox.

```mermaid
graph TD
    RUN[Run preparation] --> ACQ[DaytonaSessionManager.acquire]
    ACQ --> REG[ActiveLeaseRegistry<br/>one lease per Session]
    ACQ --> ADM[DaytonaAdmission<br/>bounded semaphore <= 8]
    ACQ --> RES[resolve volume + expected mount]
    RES --> REUSE[Reuse verified binding?]
    REUSE -->|no| CREATE[Create Sandbox from snapshot]
    REUSE -->|yes| VERIFY[verify mount + snapshot]
    CREATE --> VERIFY
    VERIFY --> RUNL[ensure run volume layout]
    RUNL --> PERSIST[persist SandboxBinding running]
    PERSIST --> LEASE[InterpreterLease returned]
    LEASE --> REL[release]
    REL --> IDLE[idle stop after 300s<br/>if no active lease]
    IDLE --> START[restart on next acquisition]
```

## Integration points

- `SqlAlchemySandboxBindingStore` in `src/fleet_rlm/persistence/repositories/` persists bindings; `binding_matches_expected` in `src/fleet_rlm/daytona/session_manager.py` rejects bindings that no longer match the workspace scope.
- `_DaytonaEnvironmentProvider` in `src/fleet_rlm/daytona/run_environment.py` is the only caller of `session_manager.acquire`; it maps admission and lease timeouts to `RunPreparationUnavailableError` and `RunPreparationTimeoutError`.
- `src/fleet_rlm/daytona/recursive_child_runtime.py` uses the same `SandboxPlatform`, `DaytonaAdmission`, and volume identity to give each child RLM a fresh Sandbox lease under `recursive/<workspace>/<run>/<call_index>`.
- `RunCleanupSupervisor` in `src/fleet_rlm/chat/run_cleanup.py` runs late acquisitions that outlive a Turn deadline; `_adopt_late_acquisition` quarantines the Sandbox after the lease settles.
- Startup recovery in `src/fleet_rlm/composition/daytona.py` calls `fence_session` to stop Sandboxes retained by settling Runs before readiness.

## The synchronous bridge

DSPy's interpreter port is synchronous, but the composition owns async `AsyncSandbox` objects on the uvicorn loop. `src/fleet_rlm/daytona/dspy_sync_bridge.py` is the explicit transport: `_DSPySyncSandboxView` exposes `code_interpreter`, `process`, `fs`, and `get_preview_link`, and every call posts the SDK coroutine to the registered bridge service loop with `asyncio.run_coroutine_threadsafe` and blocks on the result. Only the DSPy worker thread sees this view. A fail-fast guard rejects calls from the owning loop itself, and `tombstone_sync_sandbox` makes late calls fail typed-fast after lease release. Details live on the [Interpreter and broker](systems--daytona-runtime--interpreter-and-broker) page.

## Diagnostics

`run_daytona_doctor()` in `src/fleet_rlm/daytona/diagnostics.py` runs the opt-in `uv run fleet doctor daytona` probe. It is disposable: it never creates Fleet domain rows or bindings, and external work sits behind the injectable `DaytonaDoctorDependencies` seam so unit tests stay credential-free. The production dependencies build the client, resolve the Volume, probe the Root LM, create one ephemeral Sandbox with `purpose=fleet-daytona-doctor` labels, verify the mount and snapshot, execute a diagnostic that asserts Python 3.13.13, non-root user, `/home/daytona` cwd, `git`, and every pinned dependency import, then delete the Sandbox. Failures map to bounded categories: `settings`, `database`, `auth`, `quota`, `network_timeout`, `provider_5xx`, `request_validation`, `mount_mismatch`, `rlm_provider`, `interpreter`, `cleanup`, `unknown`.

## Entry points for modification

- Change admission bounds in `config/fleet.toml` (`max_active_daytona_leases`) or `DaytonaAdmission` in `src/fleet_rlm/daytona/session_manager.py`.
- Change the idle stop window via `DEFAULT_IDLE_STOP_SECONDS` (300.0) or `idle_stop_seconds` in `src/fleet_rlm/daytona/run_environment.py`.
- Change sandbox resource or snapshot policy in `DaytonaSandboxSpec` in `src/fleet_rlm/daytona/provisioning.py`.
- Extend doctor checks in `src/fleet_rlm/daytona/diagnostics.py`.

## Key source files

| File | What it owns |
| --- | --- |
| `src/fleet_rlm/daytona/provisioning.py` | Sandbox spec, volume config, mount validation, layout, `SandboxProvisioner` |
| `src/fleet_rlm/daytona/session_manager.py` | Admission, active-lease registry, acquire/release, reuse, replace, idle stop |
| `src/fleet_rlm/daytona/dspy_sync_bridge.py` | Sync sandbox view, bridge service loop, tombstoning |
| `src/fleet_rlm/daytona/diagnostics.py` | Doctor steps, failure categories, production dependencies |
| `src/fleet_rlm/daytona/errors.py` | Provider error classification and sanitization |

See [Daytona runtime](systems--daytona-runtime) for the subsystem overview and [Live verification](features--live-verification) for the credentialed proof that exercises these lifecycle paths.
