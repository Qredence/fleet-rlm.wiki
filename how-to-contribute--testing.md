# Testing
Active contributors: Zachary BENSALEM

The test lanes, markers, and commands for fleet-rlm, plus the coverage floor, the TUI test commands, live test policy, contract tests, and where each test class lives. The authoritative in-repo reference is `docs/how-to-guides/testing-strategy.md`; this page distills it for contributors.

## Purpose

Give every change a lane sized to its blast radius, keep the canonical non-live surface green, enforce a package-wide coverage floor, and keep credentialed (live LLM, live Daytona, database) work explicit and opt-in. The primary gate is `make check`.

## How it works

`tests/` is the single test root (`testpaths = ["tests"]`), with `pythonpath = ["src"]` and pytest defaults `-q --strict-markers --timeout=30` with a thread-based timeout. Markers are declared in `pyproject.toml`: `unit`, `integration`, `contracts`, `db`, `e2e`, `benchmark`, `live_llm`, and `live_daytona`. The default fast markers exclude live and expensive lanes:

```text
not live_llm and not live_daytona and not benchmark and not db
```

The isolated pytest env strips `FLEET_DAYTONA_API_KEY`, `FLEET_OPENAI_API_KEY`, `FLEET_LLM_BASE_URL`, and `FLEET_DATABASE_URL` so a local `.env` cannot silently select provider composition. Tests run with pytest-xdist, at most two workers by default (`PYTEST_XDIST_MAX_WORKERS` override).

## Where tests live

| Suite | Path | Purpose |
| --- | --- | --- |
| Backend unit | `tests/unit/backend/` | domain, adapters, configuration, routes, runtime modules |
| Script unit | `tests/unit/scripts/` | supported helper behavior |
| LiteLLM invariant | `tests/unit/test_litellm_invariant.py` | forbids direct application LiteLLM use |
| Backend contracts | `tests/contracts/backend/` | API, persistence, packaging, composition, boundary contracts |
| End to end | `tests/e2e/` | canonical local process and request flows |
| TUI | `tools/fleet-tui/src/tests/`, `tools/fleet-tui/src/tui/tests/` | transport, projection, store, commands, rendering, lifecycle |
| Database | tests marked `db` | explicit configured database behavior |
| Live Daytona MVP | `tests/live/backend/test_fleet_rlm_daytona_mvp.py` | full FastAPI/DSPy/Daytona flow with Session Workspace durability |
| Durability | `tests/live/backend/test_attachment_artifact_durability.py` | volume persistence and committed content |

## Commands

The primary non-live gate:

```bash
make check
```

| Target | Runs |
| --- | --- |
| `make test` / `make test-fast` | backend unit + script unit + contracts + litellm invariant + e2e, fast markers |
| `make test-unit` | `tests/unit/backend` + `tests/unit/scripts` + litellm invariant, fast markers |
| `make test-contract` | `tests/contracts/backend` + `tests/e2e`, fast markers, `-n 0` |
| `make test-daytona-cov` | same canonical corpus with coverage, writes `.scratch/coverage/daytona.xml` |
| `make test-db` | `-m "db"`, `-n 0` |
| `make tui-check` | `api-check`, `stream-check`, then pnpm format/lint/typecheck/test |
| `make benchmark-oolong` | Prime Oolong smoke via `scripts/benchmarks/run_prime_oolong.py` |
| `make benchmark-native-long-context` | native whole-value URL context at 1/5/10 MiB |

Focused commands:

```bash
uv run pytest tests/unit/backend tests/unit/scripts tests/contracts/backend tests/e2e -q
uv run ruff check src/fleet_rlm tests scripts
uv run ty check src/fleet_rlm
make api-check
pnpm --dir tools/fleet-tui run test
git diff --check
```

## Coverage floor

Coverage is enforced separately over the same canonical non-live corpus via `make test-daytona-cov`. It measures `src/fleet_rlm` (`branch = true`, `source = ["src/fleet_rlm"]`) and fails below 75% (`fail_under = 75`), prints missing lines, and writes `.scratch/coverage/daytona.xml`. CircleCI runs this as one aggregate job because the split unit and e2e shards cannot enforce a package-wide threshold individually. Coverage does not replace the opt-in live durability checks.

## TUI tests

Run inside the workspace so corepack resolves the pinned pnpm version:

```bash
pnpm --dir tools/fleet-tui run format:check
pnpm --dir tools/fleet-tui run lint
pnpm --dir tools/fleet-tui run typecheck
pnpm --dir tools/fleet-tui run test
```

`make tui-check` wraps these with `api-check` and `stream-check`. The TUI suite drives the app through an injected deterministic terminal and covers strict stream state, live/durable ordering, atomic hydration, commands, Skill selection, cancellation, rendering, and scrollback.

## Contract and boundary tests

Keep boundary checks close to the production seam:

- composition inventory in `tests/unit/backend/test_live_composition.py`
- Turn execution in `tests/unit/backend/chat/test_run_execution.py`
- binding repository in `tests/unit/backend/test_sandbox_binding_repository.py`
- broker source in `tests/unit/backend/daytona/test_broker_source.py`

When changing lifecycle or provider ownership, include the claim-heartbeat, cleanup, claim-parity, live-preparation, orphan-cleanup, broker-binding, and interpreter-observation suites.

## Live test policy

Live suites are separately marked and require `FLEET_LIVE=1`:

```bash
FLEET_LIVE=1 uv run pytest tests/live/backend/test_fleet_rlm_daytona_mvp.py -q -n 0 --timeout=900
FLEET_LIVE=1 uv run pytest tests/live/backend/test_attachment_artifact_durability.py -q -n 0
```

The release verifier `scripts/live_daytona_verify.py` loads `.env` with `override=False` and records a passing receipt at the exact candidate SHA. Select the provider profile via `[config] default_profile` before running it.

## Fixture generation

`scripts/generate_stream_fixture.py` generates the TUI turn-stream fixture. Check it with `make stream-check` and regenerate with `make stream-sync`; `make tui-check` and the `quality` CI job run the check.

## Entry points for modification

- Test configuration: `pyproject.toml` (`[tool.pytest.ini_options]`, markers, coverage)
- Test targets: `Makefile`
- Suite splitting: `.circleci/test-suites.yml`
- Testing reference: `docs/how-to-guides/testing-strategy.md`

## Key source files

| File | Role |
| --- | --- |
| `pyproject.toml` | pytest markers, addopts, timeout, coverage config |
| `Makefile` | `test*`, `tui-check`, `benchmark-*` targets |
| `.circleci/config.yml` | CI workflow, unit/e2e/coverage/compat/tui jobs |
| `.circleci/test-suites.yml` | `pytest-unit` and `pytest-e2e` smart-selection suites |
| `scripts/generate_stream_fixture.py` | TUI turn-stream fixture generator |
| `docs/how-to-guides/testing-strategy.md` | full testing strategy reference |

See [Development workflow](how-to-contribute--development-workflow) for how tests fit the commit cycle and [Debugging](how-to-contribute--debugging) for common failures and how to diagnose them.
