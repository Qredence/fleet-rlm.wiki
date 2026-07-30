# Tooling

Fleet RLM tooling is three layers: `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/Makefile` targets for daily work, standalone scripts under `scripts/` for maintenance and release validation, and CI in `.circleci/config.yml` plus `.github/workflows/`. Everything runs through `uv run` for Python and `pnpm` for the TUI; scripts import the installed `fleet_rlm` package one way only.

## Make targets

All targets are defined in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/Makefile`.

| Group | Targets | Notes |
|-------|---------|-------|
| Setup | `install`, `install-dev`, `install-all` | `uv sync` with the matching extra set |
| Development | `dev`, `format`, `format-check`, `lint`, `typecheck` | `dev` starts `fleet web`; lint/format via ruff, typecheck via `ty` over `src/fleet_rlm` |
| Testing | `test`, `test-fast`, `test-unit`, `test-contract`, `test-deno`, `test-daytona-cov`, `test-db`, `benchmark-oolong` | Lane details in [Testing](how-to-contribute--testing); parallel lanes cap at `PYTEST_XDIST_MAX_WORKERS ?= 2` |
| Quality gates | `check`, `quality-gate`, `check-release`, `check-docs`, `check-security`, `check-deps`, `check-codebase-tree` | `make check` chains lint, format-check, typecheck, coverage, api-check, tui-check, boundary and docs checks |
| API contract | `api-sync`, `api-check` | Generate or verify the OpenAPI artifacts (see pipeline note below) |
| TUI | `tui-check` | api-check plus TUI format:check, lint, typecheck, and test |
| Build & release | `build`, `build-release`, `release`, `release-check` | `build-release` validates the wheel with `twine check`; `release` chains clean, check, security, and build |
| Cloud | `cloud-preflight` | Verifies the FastAPI entrypoint and `create_app()` route table for FastAPI Cloud |
| Daytona | `daytona-snapshot-create`, `daytona-snapshot-check` | Snapshot name overridable via `DAYTONA_SNAPSHOT_NAME` |
| Utility | `clean`, `cli`, `precommit-install`, `precommit-run` | `precommit-install` installs pre-commit and pre-push hooks once |

Alias pairs (`sync*`, `metadata-check`, `docs-check`, `security-check`, `dependency-check`, `release-artifacts`, `cli-help`) forward to the canonical targets above.

## Scripts inventory

Scripts live under `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/scripts/` and follow `scripts/AGENTS.md`: `main(argv) -> int` with argparse, invoked via `raise SystemExit(main())`, repo root resolved from `Path(__file__)`, errors on stderr, and `.env` loads with `override=False`. Credentialed entry points require `FLEET_LIVE=1`.

| Script | Purpose |
|--------|---------|
| `scripts/openapi_tools.py` | `generate` and `check` subcommands owning the OpenAPI pipeline |
| `scripts/db_init.py` | Database initialization helper |
| `scripts/live_daytona_verify.py` | Named live Daytona MVP verifier (requires `FLEET_LIVE=1`) |
| `scripts/validate_release.py` | Release `hygiene`, `metadata`, and `wheel` validation |
| `scripts/daytona_snapshot.py` | Create and check the immutable Daytona Snapshot |
| `scripts/check_codebase_tree.py` | AST import-boundary enforcement (Daytona SDK isolation, route injection) |
| `scripts/check_docs_quality.py` | Canonical doc presence and freshness |
| `scripts/check_harness_engineering.py` | Agent-harness engineering invariants |
| `scripts/check_agents_md_freshness.py` | AGENTS.md drift detection |
| `scripts/validate_mlflow_tracing.py` | MLflow tracing plumbing validation |
| `scripts/deployment_observability.py` | Deployment observability inspection |
| `scripts/codex_feedback_loop.py` | Local Codex feedback-loop reporter |
| `scripts/benchmark_daytona_lifecycle.py` | Daytona lifecycle benchmark |
| `scripts/benchmarks/run_official_oolong.py` | Official Oolong benchmark runner (`make benchmark-oolong`) |

## CI

| Workflow | File | What it runs |
|----------|------|--------------|
| CircleCI pipeline | `.circleci/config.yml` | quality and lint-typecheck jobs, `test-unit` split across 4 containers and `test-e2e` across 2 via Smarter Testing (`.circleci/test-suites.yml`), `daytona-coverage`, and `test-deno` with Deno 2.9.2 |
| Release | `.github/workflows/release.yml` | Release build and publish flow |
| DSPy pin check | `.github/workflows/check-dspy-pin.yml` | Daily installability check for the `dspy==3.3.0b1` pin |
| FastAPI Cloud deploy | `.github/workflows/fastapi-cloud-deploy.yml` | Deploy workflow (see [Deployment](deployment)) |
| Live benchmark | `.github/workflows/live-benchmark.yml` | Scheduled live benchmark run |

## api-sync pipeline

`make api-sync` runs `scripts/openapi_tools.py generate`, which regenerates both `openapi.yaml` at the repo root and `tools/fleet-tui/src/generated/openapi.ts`. Neither artifact may be hand-edited; `make api-check` verifies the checked-in artifacts match what generation would produce, and runs as part of `make check`. Any HTTP shape change must end with `make api-sync` followed by a clean `make api-check`.

## Related pages

- [Development workflow](how-to-contribute--development-workflow), how targets fit daily work
- [Testing](how-to-contribute--testing), test-lane target details
- [Deployment](deployment), deploy and preflight flow
