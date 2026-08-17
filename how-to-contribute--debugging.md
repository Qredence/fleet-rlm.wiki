# Debugging

Operator and developer runbook for local development failures. Where errors surface, what the
safety probes check, and how to reproduce failure modes deterministically. Related observability
detail lives in [Observability](systems--observability); launch commands are documented in
[Fleet CLI](applications--fleet-cli).

## Where the logs are

`fleet cli` (supervisor in `src/fleet_rlm/cli/supervisor.py`) runs the uvicorn backend as a child
process with stdout and stderr redirected to a timestamped file under `.fleet_rlm/logs/`:

- `.fleet_rlm/logs/backend-<timestamp>.log` for each launch, with
  `.fleet_rlm/logs/latest.log` as a symlink to the current one.
- `.fleet_rlm/logs/mlflow-<timestamp>.log` (plus `mlflow-latest.log`) when the supervised local
  MLflow server is started.

The supervisor waits for `/openapi.json` to answer before starting the TUI and raises
`SupervisorError` with the log path when the backend exits early (`Fleet backend exited with status
N; see <log_path>`), so the timestamped log is always the first place to look. When you run
`fleet web` or `fleet-rlm serve-api` directly, uvicorn logs to the console instead.

The supervised backend also deliberately drops ambient `FLEET_CONFIG_PROFILE` and
`FLEET_RUN_ENVIRONMENT` from the child environment: the backend resolves the committed TOML policy
itself, so selector environment variables from your shell cannot explain a mismatch.

## The Daytona doctor

```bash
uv run fleet doctor daytona
```

`run_daytona_doctor()` in `src/fleet_rlm/daytona/diagnostics.py` runs an opt-in, disposable,
seven-step probe and always cleans up what it creates. It creates no Fleet domain rows and no
persistent Sandbox bindings. Steps run in this order, each producing a pass/fail message:

| Step | What it verifies |
| --- | --- |
| `settings` | Daytona API key, database URL, Volume and Sandbox spec from the selected profile |
| `database` | Connection and Alembic revision compatibility |
| `provider` | Daytona authentication and Volume access |
| `rlm` | Configured Root LM satisfies the pinned DSPy RLM action contract |
| `sandbox` | A disposable ephemeral Sandbox mounts the expected Workspace Volume scope |
| `interpreter` | The Sandbox interpreter runs the version/uid/dependency diagnostic (`fleet-doctor-ok`) |
| `cleanup` | The disposable Sandbox is deleted |

Failures are classified into closed categories: `settings`, `database`, `auth`, `quota`,
`network_timeout`, `provider_5xx`, `request_validation`, `mount_mismatch`, `rlm_provider`,
`interpreter`, `cleanup`, or `unknown`. Each maps to one fixed public message, so the doctor output
is safe to paste into an issue.

## Sanitized error surfaces

Client-facing surfaces never expose raw errors. `normalize_turn_failure()` in
`src/fleet_rlm/observability/failure_diagnostics.py` converts preparation failures into a
`FailureDiagnostic` with a classified `cause_type` (for example `auth`, `quota`,
`adapter_parse_error`) and a sanitized message; exception text, stack traces, provider paths, and
credentials are stripped. SSE error chunks and API error bodies carry only this closed vocabulary.

Consequence: when a Turn fails with an opaque SSE error, the real cause is in the host logs
(`.fleet_rlm/logs/latest.log` under supervision, or the uvicorn console). Do not try to infer
internals from SSE error text; also check `src/fleet_rlm/daytona/errors.py` for the classification
machinery when adding a new, safe category.

## MLflow tracing for DSPy

When the selected TOML profile enables tracing, every live Turn opens a `fleet_turn` root span
(`src/fleet_rlm/observability/turn_tracing.py`), with DSPy autolog spans beneath it. Tracing is
fail-soft: it never changes Turn outcomes, and `trace_failure_category()` writes bounded failure
categories like `unauthorized`, `cleanup_failed`, `timeout`, `cancelled` into span metadata.

Under `fleet cli`, the supervisor reuses or starts the standard loopback MLflow server at
`http://127.0.0.1:5001` when the profile's tracking URI matches; it validates the running server's
version against the pinned MLflow release and refuses to reuse an incompatible one. Open that UI
for local DSPy traces; profiles can alternatively target a Databricks tracking backend.

## Common failures

- **Profile mismatch fail-fast.** The supervisor loads the committed policy and requires it to
  match the launcher: if `[config] default_profile` selects a profile whose `run_environment` is
  not `daytona`, `fleet cli` refuses to start and tells you to change the profile. Ambient
  `FLEET_CONFIG_PROFILE` is ignored.
- **Credential and provider failures.** Missing `FLEET_DAYTONA_API_KEY` or database URL fails the
  doctor's `settings` step; auth/quota/network/5xx provider errors surface as their closed
  categories. Fix credentials in `.env`, never in committed files.
- **Database preflight.** `fleet cli` runs `ensure_database_compatible` with a 30-second budget
  before launching; a cold Lakebase scale-to-zero connect is expected to take around 10 seconds, so
  a timeout means the endpoint is unreachable, not slow.
- **Interpreter stall / no progress.** The interpreter returns bounded corrective feedback for
  recoverable mistakes; a repeated identical action with no progress yields one bounded repair, and
  a second consecutive identical repeat raises `RunNoProgressError` and terminates the Turn
  (contract in `src/fleet_rlm/AGENTS.md`).
- **Claim revocations and cleanup.** Claim/ownership transitions for interrupted Runs are owned by
  `src/fleet_rlm/chat/run_claim.py`, `run_ownership.py`, and `run_cleanup.py`; when changing
  lifecycle behavior, include the claim-heartbeat, claim-parity, and orphan-cleanup suites listed in
  `docs/how-to-guides/testing-strategy.md`.
- **Memory store unavailable.** Workspace Memory (`memory/MEMORIES.md`) append/read failures are
  bounded per Turn; the 4 KiB digest in `session_context` must never exceed its cap, so check the
  memory tools under `src/fleet_rlm/files/memory_tools.py` when memory output looks truncated.

## Reproducing failure modes in tests

You do not need credentials to reproduce most failures. Install the deterministic composition
(`src/fleet_rlm/composition/testing.py`) explicitly in a private test, then drive the failing
surface: the doctor itself accepts an injectable `DaytonaDoctorDependencies` seam so every step can
be forced to fail credential-free, and `PYTEST_ISOLATED` masking in the default lanes guarantees no
ambient secret leaks into the reproduction. See [Testing](how-to-contribute--testing) for how the lanes compose.

## Escalation

Provider account or quota issues go to Daytona. Suspected Fleet defects feed back through the local
tracker under `.scratch/` per [Contributing overview](how-to-contribute); report vulnerabilities through
`SECURITY.md`.
