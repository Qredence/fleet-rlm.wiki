# Sandboxes and leases

`DaytonaSessionManager` in `src/fleet_rlm/daytona/session_manager.py` owns Sandbox lifecycle policy for every Fleet Session: it ensures one running Sandbox with the correct Workspace Volume Scope, hands out `InterpreterLease` objects per Run, and never deletes a Sandbox on release.

## Key abstractions

| Abstraction | File | Role |
| --- | --- | --- |
| `DaytonaSessionManager` | `src/fleet_rlm/daytona/session_manager.py` | Acquire/release leases, capability-aware lifecycle, replace, fencing |
| `DaytonaAdmission` | `src/fleet_rlm/daytona/session_manager.py` | Bounded semaphore capping acquiring plus active leases at `max_active_leases` (at most 8) per process |
| `DaytonaAdmissionPermit` | `src/fleet_rlm/daytona/session_manager.py` | One idempotently releasable admission slot |
| `ActiveLeaseRegistry` | `src/fleet_rlm/daytona/session_manager.py` | Process-local guarantee of at most one active lease per Session (`ActiveLeaseConflictError` otherwise) |
| `InterpreterLease` | `src/fleet_rlm/daytona/session_manager.py` | Run-bound handle: sandbox id, volume id, mount path, fresh `DaytonaCodeInterpreter`, idempotent `release()` |
| `LeaseRequest` | `src/fleet_rlm/daytona/session_manager.py` | Frozen `(session_id, user_id, workspace_id, run_id)` input to `acquire()` |
| `SandboxBinding` | `src/fleet_rlm/daytona/bindings.py` | Durable record of sandbox id, workspace scope, volume subpath, mount path, and `provider_state` |
| `BindingStore` | `src/fleet_rlm/daytona/bindings.py` | SQLAlchemy upsert/get over `SandboxBindingRow`; validates scope fields before persisting |
| `InMemoryBindingStore` | `src/fleet_rlm/daytona/bindings.py` | Credential-free test double |
| `LiveDaytonaPlatform` | `src/fleet_rlm/daytona/platform.py` | The `SandboxPlatform` protocol over the async SDK: get/create/delete/start/stop |
| `LiveDaytonaVolumeClient` | `src/fleet_rlm/daytona/platform.py` | `volume.get(name, create=...)` with readiness polling and failed-state rejection |

## How acquisition works

```mermaid
sequenceDiagram
    participant T as Turn preparation
    participant SM as DaytonaSessionManager
    participant AD as DaytonaAdmission
    participant PL as LiveDaytonaPlatform
    participant BS as BindingStore

    T->>SM: acquire(LeaseRequest, deadline)
    SM->>SM: ActiveLeaseRegistry.acquire(session, run)
    SM->>AD: acquire(deadline)
    AD-->>SM: DaytonaAdmissionPermit
    SM->>BS: get(session_id)
    alt binding matches expected mount
        SM->>PL: get(binding.sandbox_id)
        SM->>SM: provisioner.verify + ensure running
    else missing or unrecoverable
        SM->>PL: create(..., ephemeral=False)
    end
    SM->>BS: upsert(binding, provider_state="running")
    SM-->>T: InterpreterLease
```

Key behaviors, all in `src/fleet_rlm/daytona/session_manager.py`:

- `acquire()` runs provider work inside `asyncio.shield` against the Turn deadline. On timeout or cancellation, `_adopt_late_acquisition()` lets the provider call settle through `TurnCleanupSupervisor`, then releases and quarantines the late lease so no Sandbox is orphaned.
- Binding state `fencing` blocks acquisition outright (`SandboxFenceUnconfirmed`); `quarantined` and `unrecoverable` force a fresh Sandbox. A binding is reused only when `binding_matches_expected()` confirms the workspace id, volume id, subpath, and mount path all agree.
- `DAYTONA_IDLE_STOP_SECONDS` defaults to 300 (`DEFAULT_IDLE_STOP_SECONDS`): after release, the manager stops the retained Sandbox if the Session stays idle and re-verifies the binding before recording `provider_state="stopped"`.
- `fence_session()` and `_fence_binding()` stop a Sandbox retained by a settling Run during startup recovery, persisting `fencing` then `quarantined` states with `last_verified_at` timestamps.
- `replace()` deletes an unrecoverable Sandbox and creates a new one against the same Volume id and Workspace scope; it refuses the zero UUID for `user_id` (`SandboxReplaceIdentityError`).
- Release of the lease's synchronous interpreter shutdown runs via `asyncio.to_thread`, because the interpreter's sync bridge must never run on the event loop that owns it.

## Platform client

`build_daytona_client(settings)` in `src/fleet_rlm/daytona/platform.py` constructs the process-owned `AsyncDaytona` from the selected TOML profile: API key and organization id only, with `X-Daytona-Organization-ID` also set for API-key auth because the SDK only sends it for JWT auth. `LiveDaytonaPlatform.get()` returns `None` only for explicit provider not-found; auth, network, 5xx, and timeout failures raise typed `ProviderRequestError` via `map_provider_error()` in `src/fleet_rlm/daytona/errors.py`. `normalize_state()` collapses provider states into `missing`, `running`, `stopped`, `paused`, `archived`, or `unrecoverable`.

`LiveKernelResources` in `src/fleet_rlm/daytona/run_environment.py` assembles these pieces per process: client, platform, volume client, binding store (SQL `BindingStore`, or `InMemoryBindingStore` when no `session_factory` is given), `DaytonaAdmission(max_active_leases=settings.max_active_daytona_leases)`, and the session manager itself. `build_turn_preparation()` then wires the manager into `DefaultTurnPreparer`; see [Turn pipeline](systems--turn-pipeline).

## Integration points

- Composition installs and disposes these resources once in `src/fleet_rlm/composition/daytona.py`.
- Binding rows live in the `SandboxBindingRow` table (`src/fleet_rlm/persistence/models.py`); Alembic owns the schema.
- Cleanup submission uses `TurnCleanupSupervisor` (`src/fleet_rlm/chat/turn_cleanup.py`) so late acquisitions and deletions outlive Turn cancellation.

## Entry points for modification

- Concurrency ceiling: `DaytonaAdmission` in `src/fleet_rlm/daytona/session_manager.py` and the `max_active_daytona_leases` setting.
- Reuse/binding-mismatch policy: `binding_matches_expected()` and `_acquire_provider()`.
- Idle retention: `idle_stop_seconds` constructor argument and `_stop_after_idle()`.
- Provider quirks: keep them behind the `SandboxPlatform` and `VolumeClient` protocols in `src/fleet_rlm/daytona/provisioning.py`, implemented by `src/fleet_rlm/daytona/platform.py`.

## Key source files

| File | What to read first |
| --- | --- |
| `src/fleet_rlm/daytona/session_manager.py` | `acquire()`, `_acquire_provider()`, `release()`, `replace()` |
| `src/fleet_rlm/daytona/bindings.py` | `SandboxBinding` fields and `BindingStore.upsert()` validation |
| `src/fleet_rlm/daytona/platform.py` | `build_daytona_client()`, `LiveDaytonaPlatform.stop(force=...)` |
| `src/fleet_rlm/daytona/run_environment.py` | `LiveKernelResources.__init__()` wiring |
