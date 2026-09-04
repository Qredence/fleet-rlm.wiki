# Provisioning and snapshots
Active contributors: Zachary BENSALEM, Zochory


## Purpose

`src/fleet_rlm/daytona/provisioning.py` owns the immutable Daytona Snapshot,
Volume, mount, and directory-layout contract. `scripts/daytona_snapshot.py`
creates or checks the provider Snapshot as an explicit operator action.
Application startup validates the contract but does not create a Snapshot.

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `DaytonaSandboxSpec` | `src/fleet_rlm/daytona/provisioning.py` | Snapshot and fixed 2 CPU / 4 GiB / 8 GiB resource contract. |
| `VolumeConfig` | `src/fleet_rlm/daytona/provisioning.py` | Server-owned Volume name and mount path. |
| `ExpectedWorkspaceMount` | `src/fleet_rlm/daytona/provisioning.py` | Workspace-scoped Volume identity and mount expectation. |
| `SandboxProvisioner` | `src/fleet_rlm/daytona/provisioning.py` | Create, verify, and lay out Sandboxes. |
| `build_snapshot_image()` | `src/fleet_rlm/daytona/provisioning.py` | Daytona image definition with exact generated-code packages. |
| `validate_snapshot_name()` | `src/fleet_rlm/snapshot_contract.py` | Immutable `-v<number>` name rule. |
| `run_daytona_doctor()` | `src/fleet_rlm/daytona/diagnostics.py` | Ordered disposable provider probe. |

## Current contract

The committed policy selects:

- Snapshot `fleet-rlm-python313-v5`;
- Volume `fleet-volume`;
- mount path `/home/daytona/fleet`;
- Python `3.13.13`;
- fixed resources of 2 CPU, 4 GiB memory, and 8 GiB disk.

`DaytonaSandboxSpec` requires a versioned Snapshot name and rejects mutable
aliases such as `latest`. `VolumeConfig` validates the mount path. Each
Session mount is scoped below the Workspace path, and recursive children use
the canonical `recursive/<workspace>/<run>/<call-index>` Volume scope.

The Snapshot requirements file currently pins the generated-code packages:
`mpmath==1.4.1`, `numpy==2.5.1`, `pandas==3.0.5`, and
`beautifulsoup4==4.15.0`. The image also installs `git` and
`ca-certificates`, runs as the non-root `daytona` user, uses
`/home/daytona`, and records a dependency manifest digest.

## How it works

```mermaid
graph TD
    Policy["config/fleet.toml"] --> Spec["DaytonaSandboxSpec"]
    Operator["scripts/daytona_snapshot.py"] --> Image["build_snapshot_image"]
    Req["snapshot-requirements.txt"] --> Image
    Image --> Snapshot["immutable Snapshot"]
    Spec --> Provision["SandboxProvisioner"]
    Provision --> Verify["snapshot + mount verification"]
    Verify --> Layout["shared and Session directories"]
```

`make daytona-snapshot-create` creates only a missing Snapshot. If the named
Snapshot exists, the script validates its public name, state, resources, and
image contract rather than overwriting it. `make daytona-snapshot-check`
performs the same validation without creation.

`SandboxProvisioner` creates a Sandbox with the selected Volume subpath,
verifies the Snapshot identity and mount, and lays out shared, Session, Run,
Attachment, Artifact, and Memory directories. A mismatch is rejected or sent
through the Session manager's lazy replacement path.

`fleet doctor daytona` runs the settings, database, provider, RLM, Sandbox,
interpreter, and cleanup checks against a disposable labelled Sandbox. It
returns closed failure categories and creates no Fleet domain rows.

## Integration points

- `src/fleet_rlm/runtime/daytona/run_environment.py` resolves the selected
  settings and acquires the provider runtime.
- [Sandboxes and leases](systems--daytona-runtime--sandboxes-and-leases) handles reuse and teardown.
- [Deployment](deployment) documents operator and CI boundaries.

## Entry points for modification

- Bump the Snapshot by publishing a new version and changing only the policy
  after its create/check lane passes.
- Change image dependencies in `snapshot-requirements.txt` and regenerate the
  image contract.
- Change mount or directory rules in `provisioning.py` and the provider
  binding checks together.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/daytona/provisioning.py` | Snapshot, Volume, mount, and layout contract |
| `src/fleet_rlm/snapshot_contract.py` | Versioned Snapshot naming |
| `src/fleet_rlm/daytona/snapshot-requirements.txt` | Baked-in package pins |
| `scripts/daytona_snapshot.py` | Operator create/check commands |
| `src/fleet_rlm/daytona/diagnostics.py` | Doctor probe |
