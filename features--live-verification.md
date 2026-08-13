# Live verification
Active contributors: Zachary BENSALEM


Live verification is the credentialed gate that proves a specific commit can run the real Daytona MVP proof. It is a single bounded operator action, not a background job. A passing receipt is tied to the exact candidate SHA, and a historical pass never promotes a later SHA. The gate has three parts: the verifier script, the live test suites under `tests/live/backend/`, and the disposable `fleet doctor daytona` probe.

## Purpose

The deterministic test lane proves the runtime contract with fake models and in-memory interpreters. Live verification re-runs the same contract against real Daytona sandboxes and a real provider, and records a machine-validated receipt that names the candidate commit. Its job is to give a reviewer a trustworthy, bounded claim that this SHA, this lockfile, and this model pair produced a successful end-to-end Turn, durable artifacts, and a clean shutdown, without leaking credentials into the Sandbox or into the repository.

The default `make check` lane intentionally masks live credentials. Live execution is opt-in and must be invoked explicitly with `FLEET_LIVE=1`.

## How it works

```mermaid
flowchart TD
    OP[Operator runs FLEET_LIVE=1 live_daytona_verify.py] --> PRE[require_live_execution live_enabled=true else fail closed]
    PRE --> CAND[resolve candidate SHA + branch, tracked tree clean, not main]
    CAND --> ENV[load repo .env override=False; provider env present; approved models]
    ENV --> WT[create detached worktree at candidate SHA]
    WT --> L1[lane 1: attachment_artifact_durability B5 evidence]
    L1 --> L2[lane 2: fastapi_dspy_daytona_mvp proof]
    L2 --> REC[build receipt schema fleet.daytona-mvp-proof/v1]
    REC --> VAL[_validate_success_receipt_extended: sha, lockfile, versions, assertions]
    VAL -->|pass| OUT[atomic-write bounded receipt + remove worktree]
    VAL -->|fail| FAIL[writes bounded failure receipt, exit code 2/3/4]
```

The verifier `scripts/live_daytona_verify.py` runs each lane inside a detached `git worktree` at `git rev-parse HEAD`, so the proof always reflects the exact candidate checkout and lockfile rather than the developer's working tree. It writes the bounded JSON receipt to the path given by `--output` (for example `.scratch/release-ready-mvp/assets/daytona-mvp-proof.json`) and removes the worktree when it finishes.

Two proof lanes run in order:

1. `attachment_artifact_durability` runs `tests/live/backend/test_attachment_artifact_durability.py`, a B5 gate that stages an artifact, replaces the Sandbox, and asserts the artifact survived the replacement with an unchanged checksum.
2. `fastapi_dspy_daytona_mvp` runs `tests/live/backend/test_fleet_rlm_daytona_mvp.py::test_complete_daytona_mvp_through_fastapi`, the end-to-end proof that a Turn through FastAPI drives a fresh RLM in a Daytona Sandbox and streams back.

The live test writes evidence through the `FLEET_LIVE_EVIDENCE_PATH` environment variable into a `fleet-live-proof-receipt.json` inside the worktree. The verifier merges that with durability evidence and fingerprints into the final receipt.

The success receipt is validated field-by-field. Candidate fields (`sha`, `branch`, `tracked_tree_clean`, `versions` for python/dspy/daytona, `lockfile_sha256`) must match the current checkout exactly, so a stale or replayed receipt cannot pass. The `assertions` block must hold seven true values: `typed_submit`, `stateful_iterations`, `fresh_replacement_context`, `workspace_survived_replacement`, `history_reload_identical`, `secret_audit_passed`, and `cleanup_passed`. The `external_promotion` block records that CI and human approval are still pending; the receipt itself never promotes anything.

Failures write a smaller bounded receipt with a `failure` category from `precondition_failed`, `proof_failed`, `cleanup_failed`, `receipt_invalid`, or `interrupted`. Exit codes distinguish phases: `2` precondition, `3` proof or cleanup, `4` receipt invalid, `130` interrupted.

## Credential boundary

The verifier keeps credentials out of Sandboxes and writes only bounded local evidence. It loads the repo `.env` with `override=False`, so values already exported in the process still win. Required provider environment names come from the selected TOML profile contract and are checked by name only, never printed. The live test asserts `secret_audit_passed` as part of the proof. Only the approved Root/Sub model pair is accepted, so the receipt cannot be minted against an unintended model.

## Doctor probe

`fleet doctor daytona` runs the opt-in disposable diagnostics in `src/fleet_rlm/daytona/diagnostics.py`. It steps through settings, database compatibility, provider auth/quota, RLM readiness, a labelled `fleet-daytona-doctor` Sandbox create, workspace mount verification, interpreter execution, and cleanup. It never creates Fleet domain rows or Sandbox bindings, and its external operations sit behind an injectable dependency seam so unit tests stay credential-free. `scripts/live_daytona_tunnel_probe.py` is a separate local probe controller for synthetic tunnel routes; it is not part of the promotion receipt.

## Integration points

- `make check` and `make check-release` keep live credentials masked; live promotion is the explicit `tests/live/backend/` lane.
- The policy `runtime.live_enabled` switch (true by default) gates every credentialed command through `require_live_execution` in `src/fleet_rlm/config.py`; setting it false fails closed without constructing provider or Daytona clients.
- The receipts live under `.scratch/`, which is local-only and ignored by git.

## Entry points for modification

- Change proof lanes, exit codes, or receipt schema in `scripts/live_daytona_verify.py`.
- Add or update live scenarios in `tests/live/backend/`; keep them behind the `FLEET_LIVE=1` skip guard.
- Adjust doctor steps or their injectable dependencies in `src/fleet_rlm/daytona/diagnostics.py`.

## Key source files

| File | Role |
| --- | --- |
| `scripts/live_daytona_verify.py` | Bounded credentialed MVP proof and receipt validator. |
| `scripts/live_daytona_tunnel_probe.py` | Local loopback probe controller for tunnel routes. |
| `scripts/live_phase1_stream_verify.py` | Phase 1 native stream verification helper. |
| `scripts/live_phase2_recursive_verify.py` | Phase 2 recursive-turn verification helper. |
| `src/fleet_rlm/daytona/diagnostics.py` | `fleet doctor daytona` disposable environment probe. |
| `src/fleet_rlm/config.py` | `require_live_execution` and the `live_enabled` fail-closed switch. |
| `tests/live/backend/` | Live test suites (MVP, streams, recursion, cancel, deadline, durability, memory, GEPA). |

Live execution only applies to the exact profile and model policy you select. See [Profiles and policy](features--profiles-and-policy) for how `live_enabled` and model references are resolved, and [Turn execution](features--turn-execution) for what the proof actually drives. The cancel and deadline behavior the live suites assert is covered in [Idempotency and cancellation](features--idempotency-cancellation).
