# Provisioning, Snapshots, and diagnostics
Active contributors: Zachary BENSALEM

Daytona provisioning is a fixed, verified contract rather than an
environment-discovery path. Fleet creates Sandboxes from one explicitly
configured immutable Snapshot, mounts one validated Workspace subpath, and
checks provenance before a Run can execute. A Snapshot mismatch is an
unrecoverable Sandbox condition: the manager replaces compute while
preserving the Volume.

## Fixed Snapshot contract

The default Snapshot name is `fleet-rlm-python313-v5`; production settings must
provide a versioned Snapshot name and cannot use `latest` or an unversioned
name. `DaytonaSandboxSpec` fixes:

| Property | Value |
| --- | --- |
| Python | `3.13.13` |
| Base image | `python:3.13.13-slim-bookworm@sha256:f576b530293e74140ea91d262232648d5c4f45640a95ec447757701bfcacf034` |
| Resources | 2 CPU, 4 GiB memory, 8 GiB disk |
| OS user | `daytona`, UID/GID 1000 |
| Working directory | `/home/daytona` |
| System packages | `git`, `ca-certificates` |
| Exact generated-code packages | `mpmath==1.4.1`, `numpy==2.5.1`, `pandas==3.0.5`, `beautifulsoup4==4.15.0` |

The generated image sets `PYTHONUNBUFFERED=1` and
`FLEET_SNAPSHOT_DEPENDENCIES_SHA256` over the exact dependency list. The
runtime intentionally does not bake DSPy into this image; DSPy runs on the
Fleet host and uses the Daytona interpreter port.

`verify_sandbox_spec()` compares the provider-reported Snapshot name with the
configured exact value. The doctor additionally checks Python version, non-root
execution, working directory, `git`, and each pinned distribution's import
name/version (`beautifulsoup4` imports as `bs4`). Mount verification checks
Volume ID, mount path, exact Workspace subpath, and any Workspace label.

## Creation and layout sequence

```mermaid
sequenceDiagram
    participant M as SessionManager / Gateway
    participant V as Daytona Volume
    participant P as LiveDaytonaPlatform
    participant S as SandboxProvisioner
    participant F as Sandbox filesystem

    M->>V: get(name, create=true)
    V-->>M: ready Volume ID
    M->>S: expected mount + fixed spec
    S->>P: create(snapshot, labels, scoped mount)
    P-->>S: Sandbox
    S->>S: verify Snapshot + mount metadata
    S->>F: ensure mount + shared/session/run directories
    F-->>S: layout ready
    S-->>M: verified Sandbox
```

The live platform constructs `CreateSandboxFromSnapshotParams` with
`language="python"`, `os_user="daytona"`, labels, and one `VolumeMount`.
Root Run Sandboxes are non-ephemeral and may be retained for idle stop.
Workspace I/O and recursive-child Sandboxes are ephemeral. The provider
adapter also supports explicit `network_block_all`, network allow-list, and
domain allow-list controls for disposable operations.

Volume creation waits through bounded readiness retries and fails if the
provider reports `deleting`, `deleted`, or `error`. A new Sandbox is deleted
when initial layout verification fails. Provider failures are mapped to
sanitized `DaytonaAdapterError`/`ProviderRequestError` values; only explicit
not-found is considered missing.

## Composition and startup recovery

`build_daytona_composition()` creates one process-scoped `AsyncDaytona`,
provider adapters, binding repository, Session manager, mounted Workspace
gateway, Run preparation, lifecycle, and coordinator. It first checks database
compatibility, then reconciles stale settling Runs by fencing their bound
Sessions within a bounded startup budget. Readiness is published only after a
complete `RuntimeInventory` is installed.

The post-readiness orphan sweep is intentionally deferred because its ephemeral
Sandbox cold start must not delay application readiness. It scans bounded
Artifact and Session Run roots, keeps committed Artifact references, active
Run files, and completed result snapshots, and removes only stale candidates
after the grace period. Empty fresh storage does not trigger an unnecessary
provider mount.

Shutdown cancels the sweep, drains the cleanup supervisor, disposes provider
resources and mounted gateway, closes the database, and clears the sync bridge
only after Daytona SDK work is finished.

## Opt-in Daytona doctor

`uv run fleet doctor daytona` is disposable diagnostics, not normal startup.
The doctor does not create Fleet domain rows or Sandbox bindings. Its ordered
steps are:

1. validate required settings and fixed Snapshot/Volume configuration;
2. check database connectivity and Alembic compatibility;
3. authenticate and resolve the configured Volume;
4. probe the configured Root LM's pinned DSPy action contract;
5. create and verify an ephemeral scoped Sandbox;
6. execute the Snapshot/interpreter diagnostic and require
   `fleet-doctor-ok`;
7. delete the disposable Sandbox and close the provider client.

Failures are mapped to bounded categories such as `auth`, `quota`,
`network_timeout`, `provider_5xx`, `request_validation`, `mount_mismatch`,
`rlm_provider`, `interpreter`, or `cleanup`. Output messages remain safe and
do not include provider credentials, raw exceptions, or private paths. The
doctor always attempts cleanup, including when the primary check fails.

## Provenance and failure matrix

| Condition | Action | Why |
| --- | --- | --- |
| Explicit Sandbox 404 | Treat binding as missing; create/rebind | Absence is the only provider condition that permits this path |
| Stopped/paused/archived state | Start and re-fetch, then verify | Retain compute identity when it remains valid |
| Snapshot mismatch | Replace Sandbox, preserve Volume/subpath | Provider compute is not trusted provenance |
| Mount or Workspace label mismatch | Fail closed or replace unrecoverable binding | Prevent cross-Workspace access |
| Auth/network/timeout/quota/5xx | Return typed failure; do not replace | These may affect every provider resource |
| Layout conflict with a file | Fail closed | Never reinterpret an existing file as a directory |
| Volume not ready or failed | Return Volume lifecycle failure | Do not create a Sandbox on unready storage |
| Shutdown/delete exceeds bounded grace | Cancel/record cleanup failure | No untracked task may outlive composition ownership |

## Source and test map

| Concern | Full repository-root source path | Focused evidence |
| --- | --- | --- |
| Snapshot spec, image, exact dependencies, mount/layout verification | `src/fleet_rlm/daytona/provisioning.py` | `tests/unit/backend/daytona/test_sandbox_spec.py` |
| Live Daytona client, Volume readiness, provider state/error boundary | `src/fleet_rlm/daytona/platform.py` and `src/fleet_rlm/daytona/errors.py` | `tests/unit/backend/test_sandbox_lifecycle.py` |
| Runtime resource composition and startup recovery | `src/fleet_rlm/composition/daytona.py` | `tests/contracts/backend/test_daytona_import_boundary.py` |
| Disposable doctor and failure categories | `src/fleet_rlm/daytona/diagnostics.py` | `tests/unit/backend/test_daytona_diagnostics.py`, `tests/unit/scripts/test_live_daytona_verify.py` |
| Root Run environment and deferred cleanup inputs | `src/fleet_rlm/daytona/run_environment.py` and `src/fleet_rlm/daytona/workspace_gateway.py` | `tests/unit/backend/test_daytona_result_snapshot.py` |
| Private deterministic composition | `src/fleet_rlm/composition/testing.py` | `tests/contracts/backend/test_workspace_turn_flow.py` |

The fixed Snapshot and provider proof are Daytona contracts. The deterministic
private composition uses no Snapshot, no provider client, and no doctor; it
must remain explicit rather than documented as a production fallback.
