# Testing

Fleet RLM runs pytest lanes with strict markers and thread timeouts for the backend, plus vitest for the TUI. Most lanes run credential-free against a deterministic private composition; live lanes require explicit `FLEET_LIVE=1` opt-in. Lane orchestration lives in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/Makefile`, and the test strategy doc is `docs/how-to-guides/testing-strategy.md`.

## Markers and lanes

Markers are declared in `pyproject.toml` under `[tool.pytest.ini_options]` with `addopts = "-q --strict-markers --timeout=30"` and thread-based timeouts:

| Marker | Meaning |
|--------|---------|
| `unit` | Fast isolated tests |
| `integration` | Cross-boundary tests |
| `contracts` | Stable behavioral invariants |
| `db` | Requires a live database |
| `e2e` | Full-stack smoke tests |
| `benchmark` | Performance/throughput benchmarks |
| `deno` | Requires the pinned Deno runtime, no provider network access |
| `live_llm` | Requires a live configured LM backend |
| `live_daytona` | Requires a live Daytona backend, explicit opt-in |

| Make lane | Command shape |
|-----------|---------------|
| `make test` / `make test-fast` | Parallel (`-n auto`, capped at `PYTEST_XDIST_MAX_WORKERS ?= 2`) over `tests/unit/backend`, `tests/unit/scripts`, `tests/contracts/backend`, `tests/unit/test_litellm_invariant.py`, `tests/e2e` with marker filter `not deno and not live_llm and not live_daytona and not benchmark and not db` |
| `make test-unit` | Same filter, unit paths only |
| `make test-contract` | `tests/contracts/backend` plus `tests/e2e`, serial (`-n 0`) |
| `make test-deno` | `-m "deno"`, serial, `--timeout=120`, over the Deno run-environment unit test and `tests/contracts/backend/test_deno_turn_flow.py` |
| `make test-daytona-cov` | Canonical suite with branch coverage, term-missing and XML report at `.scratch/coverage/daytona.xml` |
| `make test-db` | `-m "db"`, serial |

The non-live lanes run through `PYTEST_ISOLATED` (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/Makefile`), an `env` prefix that clears `FLEET_DAYTONA_API_KEY`, `FLEET_LLM_API_KEY`, `FLEET_LLM_BASE_URL`, and `FLEET_DATABASE_URL` so a configured workstation cannot leak live credentials into the default gate.

## Layout and conftest conventions

The tree has `tests/unit/backend` (about 70 files), `tests/unit/scripts`, `tests/unit/test_litellm_invariant.py`, `tests/contracts/backend` (about 28 files), `tests/e2e/test_cli_smoke.py`, and `tests/live/backend`. There is no `tests/integration` directory. `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/tests/conftest.py` owns cross-cutting behavior:

- `pytest_collection_modifyitems` derives `unit`/`integration`/`contracts`/`e2e` markers from the file path, and adds `db` to `test_db_*` files under integration suites.
- `LITELLM_LOCAL_MODEL_COST_MAP=true` is set at import so collection never fetches remote model-cost data.
- `pytest_make_parametrize_id` replaces spaces with underscores in parametrized IDs so CI tooling sees stable node IDs.
- `pytest_sessionfinish` post-processes the JUnit XML, aligning classnames and names for CircleCI Smarter Testing (`.circleci/test-suites.yml` defines the `pytest-unit` and `pytest-e2e` suites).

## Deterministic composition

Tests do not use the production lifespan composition. `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/composition/testing.py` provides `TestingLM`, `TestingInterpreter`, `DeterministicTurnPreparation`, and `create_testing_app`, which tests import directly to install a credential-free runtime inventory. Nothing in this module is installed by `create_app()` at startup.

## Live lanes

`tests/live/backend` and `scripts/live_daytona_verify.py` run only with `FLEET_LIVE=1`, loading repo `.env` via `python-dotenv` with `override=False` so process exports win. Live lanes are never part of `make check`; run them deliberately and report when they are intentionally skipped. See [Live verification](features--live-verification).

## TUI tests

The TUI carries 18 vitest files across `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/tools/fleet-tui/src/tests/` and `tools/fleet-tui/src/tui/tests/`, covering the SSE client, turn stream lifecycle, and projection/store behavior. Run `pnpm --dir tools/fleet-tui run test`; `make tui-check` bundles `api-check` plus TUI format, lint, typecheck, and test.

## Coverage policy

`pyproject.toml` sets `[tool.coverage.run] branch = true` over `src/fleet_rlm` with `fail_under = 75` in the report section; actual full-package coverage is around 82%. The coverage gate is enforced through `make test-daytona-cov`, which is part of `make check`.

## Related pages

- [Development workflow](how-to-contribute--development-workflow) — lane escalation policy
- [Patterns and conventions](how-to-contribute--patterns-and-conventions) — enforced coding rules
