# Provisioning and snapshots

Active contributors: Zachary BENSALEM

## Purpose

Fleet Daytona Sandboxes boot from an explicit immutable Snapshot rather than a provider default, under a strict resource and mount contract. `src/fleet_rlm/daytona/provisioning.py` owns the strict async provisioning seam (spec, verification, volume layout), `src/fleet_rlm/snapshot_contract.py` owns the provider-independent naming rule, `scripts/daytona_snapshot.py` owns operator-side create/check, and `src/fleet_rlm/daytona/diagnostics.py` owns the opt-in `fleet doctor daytona` probe. Provisioning a snapshot is an operator action, never an application-startup side effect.

## Directory layout

```
src/fleet_rlm/daytona/
├── provisioning.py            # DaytonaSandboxSpec, VolumeConfig, SandboxProvisioner, build_snapshot_image
├── snapshot-requirements.txt  # packages baked into the Snapshot image
├── platform.py                # LiveDaytonaPlatform.create honors the spec
├── diagnostics.py             # run_daytona_doctor steps
└── run_environment.py         # selects the spec from Settings
src/fleet_rlm/snapshot_contract.py      # validate_snapshot_name
scripts/daytona_snapshot.py              # create / check subcommands
docs/how-to-guides/daytona-snapshot.md   # operator runbook
Makefile                                 # daytona-snapshot-create / daytona-snapshot-check
```

## Key abstractions

| Type / function | File | Description |
|---|---|---|
| `DaytonaSandboxSpec` | `src/fleet_rlm/daytona/provisioning.py` | Immutable image+resource contract (2 vCPU / 4 GiB / 8 GiB) |
| `VolumeConfig` / `ExpectedWorkspaceMount` | `src/fleet_rlm/daytona/provisioning.py` | Volume identity and the expected `workspaces/<id>` subpath mount |
| `SandboxProvisioner` | `src/fleet_rlm/daytona/provisioning.py` | create/verify/verify_run_layout against the expected mount |
| `build_snapshot_image` / `snapshot_execution_dependencies` | `src/fleet_rlm/daytona/provisioning.py` | Dockerfile image builder with baked-in dependency digest |
| `validate_snapshot_name` | `src/fleet_rlm/snapshot_contract.py` | Immutable `-v<N>` naming policy (rejects `latest`/`stable`/`lts`) |
| `create_snapshot` / `main` | `scripts/daytona_snapshot.py` | Operator create/check via the async SDK |
| `run_daytona_doctor` | `src/fleet_rlm/daytona/diagnostics.py` | Seven-step disposable probe |

## How it works

### Sandbox spec and run-environment selection

`DaytonaSandboxSpec` freezes the contract: the current default is `fleet-rlm-python313-v5`, built from a digest-pinned `python:3.13.13-slim-bookworm` base image with a `git`/`ca-certificates` toolchain and a non-root `daytona` user, plus exactly 2 CPU / 4 GiB memory / 8 GiB disk — any other resource tuple raises. `__post_init__` routes the name through `validate_snapshot_name`, which requires an immutable `-v<positive integer>` suffix and rejects mutable aliases. Runtime selection comes from the selected TOML profile's `daytona.snapshot` policy (via `Settings`/`config.py`); ambient environment aliases are ignored.

```mermaid
graph TD
    TOML["config/fleet.toml profile"] --> SPEC["DaytonaSandboxSpec.from_settings"]
    OP["operator: make daytona-snapshot-create"] --> SCRIPT["scripts/daytona_snapshot.py"]
    REQ["snapshot-requirements.txt"] --> IMG["build_snapshot_image (digest-pinned Dockerfile)"]
    IMG --> SCRIPT
    SCRIPT --> SNAP["immutable provider Snapshot"]
    SPEC --> PROV["SandboxProvisioner.create(expected, labels)"]
    PROV --> MOUNT{"mount matches ExpectedWorkspaceMount?"}
    MOUNT -->|no| RETIRE["retire invalid sandbox (created only)"]
    MOUNT -->|yes| LAYOUT["ensure_shared_volume_layout"]
    DOC["fleet doctor daytona"] --> STEPS["settings → database → provider → rlm → sandbox → interpreter → cleanup"]
```

### Snapshot create/check (operator lane)

`scripts/daytona_snapshot.py` runs only on operator invocation. It accepts no credentials as arguments: the `FLEET_DAYTONA_API_KEY` setting is resolved by Settings after argparse. `create` never overwrites: if the name already exists, `_validate_snapshot` checks public name, state, resource contract, and the exact Dockerfile bytes from `build_snapshot_image`; only a missing Snapshot triggers `client.snapshot.create`. `check` performs the same validation on demand. The Makefile wraps it as `make daytona-snapshot-create` and `make daytona-snapshot-check`, parameterized by `DAYTONA_SNAPSHOT_NAME ?= fleet-rlm-python313-v5`.

The image bakes exactly the packages in `src/fleet_rlm/daytona/snapshot-requirements.txt` (currently `mpmath==1.4.1`, `numpy==2.5.1`, `pandas==3.0.5`, `beautifulsoup4==4.15.0`) into system site-packages and records the manifest digest in the image contract. The Snapshot contains no Fleet source, no DSPy, no uv, and no provider credentials. Rolling upgrade means creating `fleet-rlm-...-v6`, changing only the TOML policy, and letting `DaytonaSessionManager.replace()` retire old-identity Session Sandboxes lazily while preserving Volume identity and Workspace scope.

### Diagnostics

`run_daytona_doctor` (`src/fleet_rlm/daytona/diagnostics.py`) is the opt-in disposable probe behind `fleet doctor daytona`. It runs in order: settings → database → provider → rlm → sandbox → interpreter → cleanup. External work sits behind the `DaytonaDoctorDependencies` protocol so unit tests stay credential-free; production deps build their own client through `src/fleet_rlm/daytona/platform.py`. The probe creates a `doctor`-labelled ephemeral Sandbox, verifies the Snapshot identity, mount, non-root execution, working directory, Python version, and import of every declared dependency — without user-site repair — then proves cleanup. Each step returns a `DaytonaDoctorStep` with a closed failure category (`auth`, `quota`, `network_timeout`, `mount_mismatch`, ...); the doctor never creates Fleet domain rows or Sandbox bindings.

## Integration points

- `src/fleet_rlm/daytona/run_environment.py` constructs `LiveDaytonaPlatform`/`LiveDaytonaVolumeClient` and the session manager from the same Settings; see [Daytona runtime](systems--daytona-runtime).
- Snapshot/identity mismatch on reuse surfaces as `SandboxSnapshotMismatch` and follows the lazy replace path; see [Sandboxes and leases](systems--daytona-runtime--sandboxes-and-leases).
- Live proof suites reuse the doctor's dependency seam; see [Live Daytona proofs](features--live-verification).

## Entry points for modification

- Bump the Snapshot: edit `DAYTONA_SNAPSHOT_NAME`/TOML `daytona.snapshot`, update `src/fleet_rlm/daytona/snapshot-requirements.txt` if dependencies change, run create then check.
- Change the image layers: `build_snapshot_image` in `src/fleet_rlm/daytona/provisioning.py`; resource values are intentionally frozen in `DaytonaSandboxSpec.__post_init__`.
- Add a doctor step: extend `DoctorStepName`/`DoctorFailureCategory` and the default dependencies in `src/fleet_rlm/daytona/diagnostics.py`.

## Key source files

| File | Role |
|---|---|
| `src/fleet_rlm/daytona/provisioning.py` | Spec, provisioner, image contract, volume layout |
| `src/fleet_rlm/snapshot_contract.py` | Provider-independent immutable naming rule |
| `src/fleet_rlm/daytona/snapshot-requirements.txt` | Baked-in generated-code packages |
| `scripts/daytona_snapshot.py` | Operator create/check command |
| `src/fleet_rlm/daytona/diagnostics.py` | Doctor probe |
| `Makefile` (`daytona-snapshot-create`/`daytona-snapshot-check`) | Operator entry |
