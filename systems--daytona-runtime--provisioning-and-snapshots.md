# Provisioning and snapshots

`SandboxProvisioner` in `src/fleet_rlm/daytona/provisioning.py` is the one strict async boundary for Sandbox creation, provenance verification, Volume mounts, and directory layout. Snapshots are immutable named images built from a pinned dependency contract, and `fleet doctor daytona` runs a disposable end-to-end credential probe.

## Key abstractions

| Abstraction | File | Role |
| --- | --- | --- |
| `DaytonaSandboxSpec` | `src/fleet_rlm/daytona/provisioning.py` | Frozen image contract: snapshot name, Python 3.13.13 base image, fixed 2 CPU / 4 GiB memory / 8 GiB disk |
| `VolumeConfig` | `src/fleet_rlm/daytona/provisioning.py` | Server-owned Volume name (default `rlm-volume-dspy`) and mount path, with path-character validation |
| `ExpectedWorkspaceMount` | `src/fleet_rlm/daytona/provisioning.py` | The exact `(volume_id, subpath, mount_path, workspace_id)` a Sandbox must have |
| `SandboxProvisioner` | `src/fleet_rlm/daytona/provisioning.py` | `create()`, `verify()` (mount + snapshot), `verify_run_layout()` |
| `sandbox_spec_from_settings` / `volume_config_from_settings` | `src/fleet_rlm/daytona/provisioning.py` | Build specs from the resolved TOML profile; `FLEET_DAYTONA_SNAPSHOT` is required |
| `validate_snapshot_name` | `src/fleet_rlm/snapshot_contract.py` | Provider-independent naming policy: immutable, lowercase, must end in `-v<positive integer>` |

## Snapshot contract

Snapshot names are immutable by policy: `validate_snapshot_name()` in `src/fleet_rlm/snapshot_contract.py` requires the name to match `^[a-z0-9][a-z0-9-]*-v[1-9][0-9]*$` and rejects mutable aliases (`latest`, `stable`, `lts`). The current default is `fleet-rlm-python313-v4` (`DEFAULT_SNAPSHOT_NAME` in `src/fleet_rlm/daytona/provisioning.py`), and every spec is pinned to the same digest-addressed `python:3.13.13-slim-bookworm` base image and fixed resource envelope; construction raises if CPU, memory, or disk deviate from 2/4/8.

`build_snapshot_image()` composes the image declaratively:

- creates the `daytona` user (uid/gid 1000) and home directory,
- installs the packages in `src/fleet_rlm/daytona/snapshot-requirements.txt` exactly — every line must be a single `==` pin,
- bakes `FLEET_SNAPSHOT_DEPENDENCIES_SHA256` into the environment, the sha256 of the canonical dependency list (`snapshot_dependency_sha256()`), so a running Sandbox can be checked against the code that expected it,
- runs as `USER daytona` out of `/home/daytona`.

Changes to `snapshot-requirements.txt` require a new `-v<int>` name and a rebuild. `scripts/daytona_snapshot.py` is the create/inspect CLI: it creates the snapshot via the SDK and validates an existing snapshot's generated Dockerfile against `build_snapshot_image(spec).dockerfile()`. Release flow is covered in [Deployment](deployment).

## Provisioning flow

```mermaid
flowchart TD
    C[create expected mount] --> V[require_scoped_volume_subpath]
    V --> P[platform.create with VolumeMount]
    P --> Q[verify: workspace label + mounts match expected]
    Q --> S[verify: sandbox.snapshot == spec.snapshot]
    S --> L[ensure_volume_layout]
    L --> D[shared + session + run directories exist]
```

- `volume_mount_spec()` assembles `{volume_id, mount_path, subpath}`; `get_or_create_volume_id()` resolves the Volume id by name, creating it if needed.
- `verify_sandbox_workspace_mount()` tolerates provider shape drift: it reads `volumes` or `mounts`, falls back to flat sandbox attributes, and matches on volume id, mount path, and subpath. A workspace label that disagrees with the lease fails as `WorkspaceMountMismatch`.
- `verify_sandbox_spec()` rejects Sandboxes on the wrong Snapshot as `SandboxSnapshotMismatch`; the session manager treats both mismatches as `SandboxUnrecoverable`-class and replaces the Sandbox while keeping the Volume identity (see [Sandboxes and leases](systems--daytona-runtime--sandboxes-and-leases)).
- Layout helpers (`ensure_shared_volume_layout`, `ensure_volume_layout`) require the mount point to exist but create the directory tree themselves with mode `700`, detecting conflicts where a file sits on a directory path (`VolumeLayoutConflict`).

## Error mapping and sanitization

All provider exceptions funnel through `src/fleet_rlm/daytona/errors.py`. `map_provider_error()` wraps SDK exceptions into `DaytonaAdapterError` (explicit not-found) or `ProviderRequestError` (everything else), preserving `cause_type` and HTTP status. `classify_provider_error()` buckets failures into `auth`, `quota`, `network`, `timeout`, `provider_5xx`, `request_validation`, `mount_mismatch`, `interpreter`, or `unknown`; only network, timeout, and provider-5xx classes count as `is_safe_pre_creation_retry()`. `sanitize_provider_message()` strips API keys, bearer tokens, and private absolute paths with regex redaction, which is why broker, interpreter, and lease errors are safe to surface in closed public Turn messages.

## Doctor diagnostics

`run_daytona_doctor()` in `src/fleet_rlm/daytona/diagnostics.py` backs `fleet doctor daytona`. It is opt-in and disposable: it never creates Fleet domain rows or Sandbox bindings, and every external call sits behind the injectable `DaytonaDoctorDependencies` protocol so unit tests stay credential-free. The production implementation reuses the canonical adapters (`build_daytona_client`, `LiveDaytonaPlatform`, `LiveDaytonaVolumeClient`).

Steps run in fixed order and produce one `DaytonaDoctorStep` each: `settings`, `database`, `provider` (resolve the Volume), `rlm` (LLM readiness), `sandbox` (create one ephemeral labelled Sandbox), `interpreter` (execute code inside it), and `cleanup` (always-attempted deletion of the disposable Sandbox). Results return as `DaytonaDoctorResult` with a single `failure_category` derived from `classify_provider_error()`, so CLI output stays user-displayable without leaking credentials.

Live credentialed proof beyond the doctor lives in `tests/live/backend/` and requires explicit `FLEET_LIVE=1`.

## Integration points

- Composition pins the spec from settings once per process in `src/fleet_rlm/composition/daytona.py`.
- Ephemeral I/O Sandboxes from the gateway go through the same provisioner; see [Volumes and workspace](systems--daytona-runtime--volumes-and-workspace).
- Naming validation applies wherever a snapshot name enters the system, including doctor and session-manager paths.

## Entry points for modification

- Image contents or resources: `DaytonaSandboxSpec`, `build_snapshot_image()`, and `snapshot-requirements.txt`, then bump the `-v<int>` suffix and rebuild with `scripts/daytona_snapshot.py`.
- Mount identity rules: `require_scoped_volume_subpath()` and `verify_sandbox_workspace_mount()`.
- Retry and classification policy: `classify_provider_error()` and `is_safe_pre_creation_retry()` in `src/fleet_rlm/daytona/errors.py`.
- Doctor steps: add a `DoctorStepName` and dependency method in `src/fleet_rlm/daytona/diagnostics.py`, keeping external work behind the protocol.

## Key source files

| File | What to read first |
| --- | --- |
| `src/fleet_rlm/daytona/provisioning.py` | `SandboxProvisioner.verify_run_layout()`, layout helpers |
| `src/fleet_rlm/snapshot_contract.py` | `validate_snapshot_name()` |
| `scripts/daytona_snapshot.py` | Create/validate CLI flow |
| `src/fleet_rlm/daytona/errors.py` | `map_provider_error()`, `sanitize_provider_message()` |
| `src/fleet_rlm/daytona/diagnostics.py` | `run_daytona_doctor()` step sequence |
