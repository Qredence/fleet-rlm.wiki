# Live verification
Active contributors: Zachary BENSALEM, Zochory


## Purpose

Most of Fleet RLM's test suite never touches a credential: `make check` masks local live `FLEET_*` values and installs a deterministic private composition. The live verification lanes are the deliberate opposite: opt-in, credentialed proofs that a real FastAPI + DSPy + Daytona stack behaves end to end against the selected TOML policy. They exist so release candidates carry evidence, not just green CI. The lane inventory lives in `docs/how-to-guides/testing-strategy.md`; the policy that feeds them is described in [Profiles and policy](features--profiles-and-policy).

## How it works

### Credential-free by default, gated when live

The non-live gate runs unit, contract, e2e, db, TUI, and generated-artifact checks with provider credentials masked. Anything live requires both sides of a switch:

1. The selected profile's `runtime.live_enabled` in `config/fleet.toml` (true by default; setting it `false` fails closed without constructing provider or Daytona clients, enforced through `require_live_execution` in `src/fleet_rlm/config/loader.py`).
2. An explicit operator gesture: `FLEET_LIVE=1` for the pytest lanes, or running one of the verifier scripts directly.

All live lanes load the repo `.env` via `python-dotenv` with `override=False`, so values already exported in the process environment win over file contents.

### The lanes

| Lane | Entry point | What it certifies |
| --- | --- | --- |
| Daytona MVP proof | `scripts/live_daytona_verify.py` → `tests/live/backend/test_fleet_rlm_daytona_mvp.py` | Complete real FastAPI/DSPy/Daytona flow, including Session Workspace durability across Sandbox replacement |
| Phase 1 stream canary | `scripts/live_phase1_stream_verify.py` → `tests/live/backend/test_phase1_daytona_stream.py` | Live SSE streaming behavior through FastAPI |
| Phase 2 recursive canary | `scripts/live_phase2_recursive_verify.py` → `tests/live/backend/test_phase2_daytona_recursive.py` | Bounded recursive child RLM execution on real sandboxes |
| Tunnel probe | `scripts/live_daytona_verify.py` | Synthetic probe controller behind two temporary Cloudflare tunnels; loopback-only, token never exposed to a sandbox |
| Supporting live suites | `tests/live/backend/` (attachment/artifact durability, cancel, deadline cleanup, deletion lifecycle, recursive batch, memory semantics, workspace memory shared volume, URL cache, GEPA policy) | Targeted live guarantees |

### What the MVP proof certifies

`scripts/live_daytona_verify.py` is the release-oriented verifier. It:

- Derives the required credential names from the selected profile's `ProfileEnvironmentContract` (see `docs/reference/profile-matrix.md`), and checks exactly those, never a hard-coded provider credential. `FLEET_DATABASE_URL` is replaced by a temporary SQLite URL for the proof.
- Pins the committed DeepSeek v4 Flash Root and Sub models (with or without the `-0731` suffix and an optional `openai/` prefix).
- Runs the MVP test at the exact candidate git SHA, then writes a receipt (`fleet.daytona-mvp-proof/v1`) recording models, resources, counts, streaming, checksums, assertions, lanes, and cleanup results.
- Verifies provider cleanup and secret isolation. A historical receipt does not prove a later tip; promotion requires a same-SHA receipt plus same-SHA CI, local release checks, and human attestation.

The narrow canaries follow the same shape: typed receipt schemas (`fleet.phase1-daytona-stream/v1`, `fleet.phase2-daytona-recursive/v1`), closed failure categories (`precondition_failed`, `proof_failed`, `cleanup_failed`, `receipt_invalid`, `interrupted`), and evidence paths passed through `FLEET_PHASE1_STREAM_EVIDENCE_PATH` / `FLEET_PHASE2_RECURSIVE_EVIDENCE_PATH`.

Example invocations from `docs/how-to-guides/testing-strategy.md`:

```bash
uv run python scripts/live_daytona_verify.py \
  --output .scratch/release-ready-mvp/assets/daytona-mvp-proof.json
FLEET_LIVE=1 uv run pytest tests/live/backend/test_fleet_rlm_daytona_mvp.py -q -n 0 --timeout=900
FLEET_LIVE=1 uv run pytest tests/live/backend/test_attachment_artifact_durability.py -q -n 0
```

```mermaid
graph LR
    env[".env via python-dotenv (override=False)"] --> verify["scripts/live_daytona_verify.py"]
    toml["config/fleet.toml selected profile"] --> verify
    verify --> contract["ProfileEnvironmentContract: required env names"]
    verify --> pytest["tests/live/backend/test_fleet_rlm_daytona_mvp.py"]
    pytest --> stack["real FastAPI + DSPy + Daytona"]
    stack --> receipt["fleet.daytona-mvp-proof/v1 receipt at candidate SHA"]
    receipt --> promote["same-SHA CI + release checks + human attestation"]
```

## Integration points

- Policy: the profile matrix lists each profile's provider and managed-policy environment names; the selected profile must be set via `[config] default_profile` before running the gate.
- Observability: trace or no trace per profile affects what the proof's streaming assertions observe; see [MLflow tracing](features--mlflow-tracing).
- CI: `.github/workflows/live-benchmark.yml` and CircleCI hold the scheduled/opt-in live jobs; receipts live under `.scratch/` and are never committed.

## Key source files

| File | Role |
| --- | --- |
| `scripts/live_daytona_verify.py` | Release-oriented MVP verifier and receipt validator |
| `scripts/live_phase1_stream_verify.py` | Phase 1 SSE stream canary runner |
| `scripts/live_phase2_recursive_verify.py` | Phase 2 recursive-child canary runner |
| `scripts/live_daytona_verify.py` | Loopback synthetic probe behind temporary Cloudflare tunnels |
| `tests/live/backend/test_fleet_rlm_daytona_mvp.py` | The complete live flow under test |
| `docs/how-to-guides/testing-strategy.md` | Lane inventory and invocation contract |
