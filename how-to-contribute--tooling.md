# Tooling
Active contributors: Zachary BENSALEM

The command surface for fleet-rlm: `uv`, `ruff`, `ty`, `pytest`, `alembic`, `pre-commit`, the `Makefile`, CI, generated artifacts, the scripts inventory, and the benchmark/optimize lanes. Setup and run instructions are in [Getting started](overview--getting-started); the test matrix is in [Testing](how-to-contribute--testing).

## Purpose

Give contributors one coherent set of tools and commands so validation is reproducible. Everything runs through `uv` (no bare `python3`), style is enforced by Ruff, typing by `ty`, tests by pytest, schema by Alembic, hooks by pre-commit, orchestration by the Makefile, and CI mirrors the local gates.

## How it works

The `Makefile` is the orchestration layer. Its primary gate is `make check`: lint + format-check + typecheck + `test-daytona-cov` + `api-check` + `tui-check` + `check-codebase-tree` + `check-docs`. Security, release, and build are separate explicitly run lanes.

## Core tools

| Tool | Role | Typical command |
| --- | --- | --- |
| `uv` | env and dependency management | `uv sync --all-extras --dev` |
| `ruff` | lint + format, line-length 120 | `make lint`, `make format-check` |
| `ty` | type checking of `src/fleet_rlm` | `make typecheck` |
| `pytest` | test runner with markers | `make test`, `make test-contract` |
| `alembic` | live schema migrations | `uv run alembic upgrade head` |
| `pre-commit` | pre-commit and pre-push hooks | `make precommit-install` |
| `deptry` | dependency checks | `make check-deps` |

## Makefile targets

| Group | Targets |
| --- | --- |
| Setup | `install`, `install-dev`, `install-all`, `sync*` |
| Development | `dev`, `format`, `format-check`, `lint`, `typecheck` |
| Testing | `test`, `test-unit`, `test-contract`, `test-daytona-cov`, `test-db`, `tui-check`, `benchmark-*` |
| Quality | `check`, `check-docs`, `check-security`, `check-deps`, `check-codebase-tree`, `api-check`, `api-sync`, `stream-check`, `stream-sync` |
| Build & release | `build`, `build-release`, `release`, `release-check` |
| Cloud | `cloud-preflight` |
| Utility | `daytona-snapshot-create`, `daytona-snapshot-check`, `profile-matrix`, `clean`, `precommit-install`, `precommit-run`, `cli` |

## Generated artifacts

Do not hand-edit `openapi.yaml` or `tools/fleet-tui/src/generated/openapi.ts`. Regenerate and verify:

```bash
make api-sync      # regenerate OpenAPI + TUI HTTP types + chunk validation
make api-check     # verify they are current
make stream-sync   # regenerate the TUI turn-stream fixture
make stream-check  # verify it is current
```

`make api-sync` runs `scripts/openapi_tools.py` and `scripts/generate_tui_chunk_validation.py`. The `stream-*` targets use `scripts/generate_stream_fixture.py`.

## CI

`.circleci/config.yml` mirrors the non-live surface: the `ci` workflow runs `quality` (release, docs, security, dependency, `api-check`, `stream-check`), `lint-typecheck`, `test-unit`, `test-e2e`, `daytona-coverage`, lightweight `python-compat-311`/`python-compat-312` jobs, and the `tui` job. `.circleci/test-suites.yml` drives smart test selection through `circleci run testsuite "pytest-unit"` and `"pytest-e2e"`.

GitHub Actions in `.github/workflows/` cover release and publishing:

| Workflow | Purpose |
| --- | --- |
| `.github/workflows/release.yml` | PyPI release |
| `.github/workflows/fastapi-cloud-deploy.yml` | FastAPI Cloud deploy |
| `.github/workflows/check-dspy-pin.yml` | verify the DSPy 3.3.x pin |
| `.github/workflows/live-benchmark.yml` | live benchmark runs |

## Scripts inventory (selected)

| Script | Role |
| --- | --- |
| `scripts/openapi_tools.py` | OpenAPI + generated TUI type check/generate |
| `scripts/generate_tui_chunk_validation.py` | TUI chunk validation generation |
| `scripts/generate_stream_fixture.py` | TUI turn-stream fixture |
| `scripts/generate_profile_matrix.py` | TOML-derived provider/profile matrix |
| `scripts/check_codebase_tree.py` | AST import-boundary enforcement |
| `scripts/validate_release.py` | release hygiene/metadata/wheel validation |
| `scripts/check_agents_md_freshness.py` | AGENTS.md freshness |
| `scripts/live_daytona_verify.py` | release-oriented Daytona verifier |
| `scripts/daytona_snapshot.py` | immutable Daytona Snapshot contract |
| `scripts/db_init.py` | explicit SQLite/db initializer |
| `scripts/validate_mlflow_tracing.py` | fail-soft MLflow tracing validation |

## Benchmark and optimize lanes

- `scripts/benchmarks/` holds eval and benchmark runners: `run_prime_oolong.py`, `run_native_long_context.py`, `run_rlm_latency.py`, `run_routing_eval.py`, `corpus_chain.py`, and shared judge/scorer definitions in `judges.py` and `scorers.py`. Entry points are `make benchmark-oolong` and `make benchmark-native-long-context`.
- `scripts/optimize/` is the offline signature-optimization lane (GEPA, with its own `scripts/optimize/AGENTS.md`). It uses the gepa override pinned in `pyproject.toml` (`[tool.uv] override-dependencies`).
- `scripts/benchmark_daytona_lifecycle.py` runs the per-Turn lifecycle benchmark with warmups and measured cycles against the configured snapshot.

## Entry points for modification

- Tool configuration: `pyproject.toml` (ruff, ty, pytest, coverage, deptry, uv overrides)
- Orchestration: `Makefile`
- CI: `.circleci/config.yml`, `.circleci/test-suites.yml`, `.github/workflows/`
- Scripts: `scripts/` (see `scripts/AGENTS.md`)

## Key source files

| File | Role |
| --- | --- |
| `pyproject.toml` | project metadata, dependencies, tool config, coverage |
| `Makefile` | orchestration and validation targets |
| `.pre-commit-config.yaml` | hook definitions |
| `.circleci/config.yml` | CI workflow and jobs |
| `.circleci/test-suites.yml` | smart test-selection suites |
| `.github/workflows/release.yml` | PyPI release workflow |
| `scripts/optimize/AGENTS.md` | offline optimization lane rules |

See [Development workflow](how-to-contribute--development-workflow) for how these tools fit the commit cycle and [How to contribute](how-to-contribute) for the definition of done.
