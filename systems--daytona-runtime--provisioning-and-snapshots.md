# Provisioning and snapshots
Active contributors: Zachary BENSALEM

## Purpose

This page covers how the sandbox image is created and verified, how provisioning turns policy into a validated sandbox, and how the live proof verifies the whole path with real credentials. The snapshot is an operator action, never an application-startup side effect.

## Directory layout

```
scripts/daytona_snapshot.py                # create/check subcommands for the immutable snapshot
scripts/live_daytona_verify.py             # bounded credentialed MVP proof with JSON receipt
src/fleet_rlm/daytona/provisioning.py      # DaytonaSandboxSpec, image build, volume config, layout, SandboxProvisioner
src/fleet_rlm/daytona/snapshot-requirements.txt  # exact == pins baked into system site-packages
src/fleet_rlm/daytona/platform.py          # build_daytona_client, LiveDaytonaPlatform, LiveDaytonaVolumeClient
src/fleet_rlm/daytona/diagnostics.py       # fleet doctor daytona
tests/live/backend/                        # FLEET_LIVE=1 opt-in live tests
tests/contracts/backend/test_daytona_import_boundary.py  # SDK boundary + exact module set
```

## Key abstractions

| Type | File | One-line description |
| --- | --- | --- |
| `DaytonaSandboxSpec` | `src/fleet_rlm/daytona/provisioning.py` | Immutable snapshot, Python version, base image, and exact 2/4/8 resource contract |
| `build_snapshot_image` | `src/fleet_rlm/daytona/provisioning.py` | Daytona `Image` builder: base image, apt layer, daytona user, pinned pip deps, env digest |
| `snapshot_execution_dependencies` | `src/fleet_rlm/daytona/provisioning.py` | Reads `src/fleet_rlm/daytona/snapshot-requirements.txt`; requires exact single `==` pins |
| `snapshot_dependency_sha256` | `src/fleet_rlm/daytona/provisioning.py` | Stable SHA-256 of the canonical dependency manifest |
| `SandboxProvisioner` | `src/fleet_rlm/daytona/provisioning.py` | Create, verify, and layout policy for every sandbox |
| `scripts/daytona_snapshot.py` | `scripts/daytona_snapshot.py` | `create` / `check` CLI for the immutable snapshot |
| `scripts/live_daytona_verify.py` | `scripts/live_daytona_verify.py` | Detached-worktree proof, two lanes, bounded receipt |

## The snapshot contract

The current snapshot is `fleet-rlm-python313-v5`: Python 3.13.13 from a digest-pinned `python:3.13.13-slim-bookworm` image, a `git` / `ca-certificates` layer for Daytona git operations, a non-root `daytona` user (uid/gid 1000), `/home/daytona` working directory, and 2 vCPU, 4 GiB memory, 8 GiB disk. `src/fleet_rlm/daytona/snapshot-requirements.txt` bakes `mpmath==1.4.1`, `numpy==2.5.1`, `pandas==3.0.5`, and `beautifulsoup4==4.15.0` into system site-packages, and the image environment records `FLEET_SNAPSHOT_DEPENDENCIES_SHA256` with the manifest digest. The image contains no Fleet source, provider credentials, DSPy, or uv.

## How it works

`make daytona-snapshot-create` runs `uv run python scripts/daytona_snapshot.py create --name <name>`, with the name coming from the selected profile's `daytona.snapshot` policy. The script builds the image, calls `client.snapshot.create` with `CreateSnapshotParams(name, image, Resources(cpu=2, memory=4, disk=8))`, and validates the result. Provider logs are replaced with a fixed progress line. `create` never deletes or overwrites an existing snapshot; re-running it checks the existing snapshot's name, active state, dockerfile content, and resources. `make daytona-snapshot-check` runs the same validation without creating.

```mermaid
graph TD
    OP[Operator] --> CREATE[make daytona-snapshot-create]
    CREATE --> IMG[build_snapshot_image<br/>python:3.13.13-slim-bookworm]
    IMG --> PIP[install snapshot-requirements.txt<br/>exact == pins]
    PIP --> SNAP[Daytona snapshot<br/>fleet-rlm-python313-v5]
    SNAP --> CHECK[make daytona-snapshot-check]
    CHECK --> VALID[validate name, state, image, resources]
    OP --> DOCTOR[uv run fleet doctor daytona]
    DOCTOR --> EPHEM[ephemeral sandbox]
    EPHEM --> PROBE[probe python, git, deps, mount]
    OP --> LIVE[scripts/live_daytona_verify.py]
    LIVE --> LANES[two proof lanes<br/>durability + MVP]
    LANES --> RECEIPT[bounded JSON receipt v1]
```

## Provisioning policy

`SandboxProvisioner` in `src/fleet_rlm/daytona/provisioning.py` is the single policy boundary for sandbox creation. It builds the expected mount (`volume_id`, mount path, `workspaces/<workspace_id>` subpath), creates the sandbox with `CreateSandboxFromSnapshotParams` (language `python`, `os_user` `daytona`, labels, optional `network_block_all`), and verifies provenance: `verify_sandbox_spec` checks the snapshot identity and `verify_sandbox_workspace_mount` checks the scoped mount matches the lease's workspace. `verify_run_layout` also ensures the shared, session, and run volume directories exist. The doctor and the I/O gateway reuse the same provisioner, so every sandbox creation path is policy-checked.

## Live verification

`tests/live/backend/` is the opt-in live lane (explicit `FLEET_LIVE=1`, `live_daytona` markers, credential-free in default `make check`). `scripts/live_daytona_verify.py` runs the bounded proof against the current commit: it loads the repo `.env` with `override=False`, requires a live-enabled policy, rejects `main`/`master` and dirty tracked trees, checks the approved `deepseek-v4-flash` Root/Sub pair, creates a detached git worktree at HEAD, and runs two lanes with `uv run pytest`:

1. `tests/live/backend/test_attachment_artifact_durability.py` (gate B5): staged attachment readable and artifact surviving sandbox replacement.
2. `tests/live/backend/test_fleet_rlm_daytona_mvp.py::test_complete_daytona_mvp_through_fastapi`: a full Turn through FastAPI asserting typed SUBMIT, stateful iterations, fresh replacement context, workspace surviving replacement, identical history reload, secret audit, and cleanup.

The receipt (schema `fleet.daytona-mvp-proof/v1`) records candidate fingerprint, lockfile SHA-256, versions, counts, streaming, checksums, and assertions, and is written atomically. Exit codes distinguish preconditions (2), proof failure (3), invalid receipt (4), and interruption (130). `uv run fleet doctor daytona` (see `src/fleet_rlm/daytona/diagnostics.py`) is the lighter disposable probe: it creates one ephemeral sandbox and asserts Python 3.13.13, non-root execution, `/home/daytona` cwd, `git`, and every pinned dependency import.

## Upgrade and rollback

For a future upgrade, create a new immutable name such as `fleet-rlm-python313-v6`, verify it, then change only `daytona.snapshot` in the committed TOML policy. Existing Session Sandboxes with the old identity are replaced lazily while retaining their Volume id and `workspaces/<workspace_id>` scope (`replace` in `src/fleet_rlm/daytona/session_manager.py`). Rollback restores the preceding immutable snapshot. Never mutate or overwrite an existing snapshot.

## Integration points

- `config/fleet.toml` supplies `daytona.snapshot`, `daytona.api_key_env` (`FLEET_DAYTONA_API_KEY`), `volume_name`, and `volume_mount_path`; `require_daytona_settings` in `src/fleet_rlm/composition/daytona.py` fails closed if they are missing.
- `snapshot_dependency_import_names` feeds the doctor's import checks and the runtime's dependency probes.
- `tests/contracts/backend/test_daytona_import_boundary.py` pins the exact daytona module set and the SDK import boundary.

## Entry points for modification

- Change snapshot contents by editing `src/fleet_rlm/daytona/snapshot-requirements.txt` and building a new immutable snapshot name.
- Change the image contract in `build_snapshot_image` in `src/fleet_rlm/daytona/provisioning.py`.
- Change proof lanes or receipt fields in `scripts/live_daytona_verify.py`.
- Change doctor checks in `src/fleet_rlm/daytona/diagnostics.py`.

## Key source files

| File | What it owns |
| --- | --- |
| `scripts/daytona_snapshot.py` | Snapshot create/check CLI and contract validation |
| `src/fleet_rlm/daytona/provisioning.py` | Sandbox spec, image build, dependency manifest, provisioner policy |
| `src/fleet_rlm/daytona/snapshot-requirements.txt` | Pinned execution dependencies baked into the image |
| `scripts/live_daytona_verify.py` | Credentialed MVP proof, lanes, and receipt |
| `src/fleet_rlm/daytona/diagnostics.py` | `fleet doctor daytona` disposable probe |
| `tests/contracts/backend/test_daytona_import_boundary.py` | SDK boundary and exact module set |

See [Daytona runtime](systems--daytona-runtime) for the subsystem overview and [Sandboxes and leases](systems--daytona-runtime--sandboxes-and-leases) for how provisioned sandboxes become leases. The [Live verification feature](features--live-verification) page documents the broader validation lane.
