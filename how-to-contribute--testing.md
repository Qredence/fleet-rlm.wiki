# Testing

`Makefile` defines the full check: Ruff lint and format check, import-linter, ty, and pytest on the backend; Oxlint, TypeScript type checks, Vitest, and the production build on the frontend. Passing these checks is not evidence that a configured provider or production proxy works.

## Choose the evidence you need

| Source | What it verifies | Boundary |
| --- | --- | --- |
| `backend/tests/test_phase1_locking.py` | Settings bounds; competing root inserts, stale-run reaping, sandbox binding, file and memory persistence, and workspace-settings lifecycle. | Settings cases are offline. The `db` fixture needs a **real, migrated Postgres 18** database and skips absent, invalid, or example configuration. Use an isolated database, not deployment data; these cases write rows. |
| `backend/tests/test_phase2_engine.py` | Skills and memory gates, history, recursion, Daytona adapter lifecycle and timeout handling, and nested MLflow spans. | The default cases use dummies and fakes. Two provider checks are guarded by `FLEET_RUN_PHASE2_LIVE=1`; leave it unset (or `0`) for offline work. |
| `backend/tests/test_phase3_api.py` | Real FastAPI ASGI routes and SSE framing; auth/CORS, cancellation, HTTP `409`, persistence, and settings validation. | Uses an offline store and provider stand-ins. For the memory-consolidation case, load `.circleci/fleet_ci_pytest.py` as CI does; it stubs the Jev selector for that case. |
| `backend/tests/test_phase5_optimize.py` | Target database guard, dataset splits, holdout acceptance, and program/gate artifacts. | Offline checks use fixtures, substitutes, and local DSPy code; they do not validate hosted model quality. See [Optimization](systems--optimization). |
| `frontend/src/lib/chat-fetch.test.ts`, `frontend/src/lib/file-tree.test.ts`, `frontend/src/lib/settings-draft.test.ts` | Status handling and bounded post-stop retry, tree and size formatting, settings validation and diff-only patches. | Vitest unit tests; not a browser or end-to-end suite. |

## Run without live services

From the repo root (after installing dependencies), this selects the offline backend cases and the CI-specific Jev stub. It ignores Phase 1's database-fixture cases by selecting just its `test_settings_*` cases:

```sh
export PYTHONPATH="$PWD/.circleci${PYTHONPATH:+:$PYTHONPATH}"
(
  cd backend
  FLEET_RUN_PHASE2_LIVE=0 uv run pytest -p fleet_ci_pytest \
    tests/test_phase1_locking.py -k test_settings_
  FLEET_RUN_PHASE2_LIVE=0 uv run pytest -p fleet_ci_pytest \
    tests/test_phase2_engine.py tests/test_phase3_api.py tests/test_phase5_optimize.py
)
(cd frontend && pnpm test)
```

For database integration evidence, report the migrated, isolated Postgres 18 target (without its URL or credentials) and the Phase 1 cases that ran rather than skipped. For browser evidence, report whether you exercised deep-link reloads, auth, and [incremental SSE](api--sse-streaming) through the intended proxy. Do not equate a built-wheel import check, fake provider, or skipped case with live integration.
