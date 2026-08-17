# Deployment

Fleet-RLM ships as the PyPI package `fleet-rlm` (currently 0.7.1, per `pyproject.toml`).
Release automation runs in GitHub Actions with a CircleCI Smart Deployments bridge, and
the only runtime deployment shape is a single backend process bound to loopback, running
against operator-provisioned Daytona infrastructure and a migrated database. This page
covers the CI lanes, the release pipeline, Daytona snapshot setup, and the environment
each deployment shape needs.

## CI lanes

Two CI systems cover different gates.

### GitHub Actions (`.github/workflows/`)

- `check-dspy-pin.yml` — scheduled daily (06:00 UTC) and on PRs touching `pyproject.toml`
  or `uv.lock`. Reads the locked `dspy` version from `uv.lock`, asserts it is in the
  declared 3.3.x patch range (`dspy>=3.3.0,<3.4`), and does a dry-run `uv pip install`
  to catch a yanked release before it breaks installs.
- `live-benchmark.yml` (`name: Live Backend Tests`) — manual `workflow_dispatch` only.
  Runs `uv run pytest tests/live/backend -q` with `FLEET_LIVE=1` and secrets
  `FLEET_DAYTONA_API_KEY`, `FLEET_OPENCODE_GO_API_KEY`, plus the
  `FLEET_OPENCODE_GO_BASE_URL` repo variable. This is the only lane that gets live
  provider credentials.
- `release.yml` (`name: Release to PyPI`) — the canonical release pipeline, described below.

### CircleCI (`.circleci/`)

- `config.yml` — the main `ci` workflow: `quality` (release/docs/security checks,
  TUI install, `make api-check`, `make stream-check`, `deptry`), `lint-typecheck`,
  `test-unit` and `test-e2e` (circleci "Smarter Testing" suites declared in
  `test-suites.yml`, running `tests/unit`, `tests/contracts`, and `tests/e2e` with live
  and benchmark markers excluded), `daytona-coverage` (`make test-daytona-cov`),
  Python 3.11/3.12/3.13 compat jobs, and a Node 22 TUI job (biome, tsc, vitest).
- `config.yml` also declares an opt-in `deploy-pypi` pipeline-parameter workflow: when
  `deploy_pypi=true` and `release_version` is set on `main`, it plans a CircleCI release
  against the `pypi` environment, then calls `.circleci/deploy.yml`-style logic via
  `scripts/circleci_trigger_release.py`, which dispatches the GitHub Actions
  `release.yml` workflow with a `GITHUB_TOKEN` and waits for completion. Deploy status
  is recorded back with `circleci run release update`.
- `deploy.yml` and `rollback.yml` — Smart Deployments definitions (`type: release` jobs
  with validation enabled and `auto_rollback_on_failure` on deploy). The rollback job
  plans a rollback release but its perform step is still a TODO stub that only echoes
  the target version; there is no real PyPI rollback, because a published version cannot
  be removed, only superseded.

CircleCI never publishes to PyPI itself; it bridges into the GitHub Actions release
workflow, which holds the PyPI trusted-publisher identity.

## Release process

Local gate: `make release` (`Makefile`) runs `clean`, `check`, `check-security`
(`pip-audit` with three tracked ignores plus `bandit -lll`), and `build-release`. The
`build-release` target runs `uv build`, then
`scripts/validate_release.py wheel` (asserts the wheel contains required files such as
`fleet_rlm/main.py`, `fleet_rlm/rlm/runner.py`, and all bundled Skill resources) and
`twine check dist/*`. `make check-release` additionally runs
`validate_release.py hygiene` (no forbidden tracked files) and `metadata` (pyproject
version, `fleet_rlm.__version__`, `openapi.yaml` info version, and a CHANGELOG heading
must all agree on the release version).

The GitHub Actions `release.yml` pipeline is manual (`workflow_dispatch` with a version
input) and proceeds in stages:

1. `preflight` — normalizes the version, requires it to equal `pyproject.toml`'s
   `project.version`, re-runs release hygiene/metadata, security checks, ruff, `ty`,
   and the full pytest suite.
2. `build` — cleans `dist/`, runs `uv build`, re-validates the wheel, `twine check`,
   uploads the distributions as a build artifact (7-day retention).
3. `check-pypi-availability` + `publish-testpypi` — publishes to TestPyPI via
   `pypa/gh-action-pypi-publish` (skip-existing).
4. `smoke-test-testpypi` — installs the built wheel, imports `fleet_rlm`, boots
   `uvicorn fleet_rlm.main:app --lifespan off` on loopback, and asserts
   `/openapi.json` serves the expected title and the `POST /api/sessions/{session_id}/turns`
   path. The lifespan is disabled deliberately so the credential-free smoke test never
   constructs Daytona or provider clients.
5. `publish-pypi` — trusted-publisher publish to PyPI.
6. `create-release` — tags `vX.Y.Z`, builds release notes from the matching
   `CHANGELOG.md` section, creates the GitHub Release with the distributions attached,
   and posts a deployment observability summary through `scripts/deployment_observability.py`
   (PostHog annotation plus dashboard/healthcheck links from repo variables).

## Daytona infrastructure

Fleet does not deploy the sandbox fleet; the operator provisions it per Daytona account.
Runtime sandboxes are created from one immutable snapshot contract, named
`fleet-rlm-python313-v5` by default (`Makefile` `DAYTONA_SNAPSHOT_NAME`):

```bash
make daytona-snapshot-create   # scripts/daytona_snapshot.py create
make daytona-snapshot-check    # scripts/daytona_snapshot.py check
```

The create target builds (or validates) the snapshot; the check target verifies the
contract before it is used. Details of what the snapshot bakes in live in
[Provisioning and snapshots](systems--daytona-runtime--provisioning-and-snapshots).
`fleet doctor daytona` is the opt-in disposable probe that verifies credentials, mounts,
and sandbox creation without touching production state.

## Database initialization

Alembic owns the live schema; `create_tables` is restricted to SQLite test/offline
helpers. Before booting a backend against a fresh database, the schema must exist via
`alembic upgrade head` (configuration in `alembic.ini`, migrations under `migrations/`),
and drift is checked with `alembic check` against an upgraded empty database. The
database URL comes from the policy-named environment variable
(`FLEET_DATABASE_URL` under the stock profiles in `config/fleet.toml`).

## Environment variables by deployment shape

All secrets are named by the selected TOML profile; nothing ambient is read. The values
below follow `config/fleet.toml`.

| Shape | Required variables | Optional |
|-------|--------------------|----------|
| Backend (daytona profiles) | `FLEET_DAYTONA_API_KEY`, `FLEET_DATABASE_URL`, LLM `api_key_env` + `base_url_env` pairs per profile (e.g. `DATABRICKS_TOKEN`, `FLEET_DATABRICKS_AI_GATEWAY_BASE_URL`) | MLflow tracing: `DATABRICKS_TOKEN`/`DATABRICKS_HOST`, `FLEET_MLFLOW_EXPERIMENT_NAME`, `FLEET_MLFLOW_TRACE_CATALOG`/`SCHEMA`/`TABLE_PREFIX`, `FLEET_MLFLOW_TRACING_SQL_WAREHOUSE_ID`; PostHog: `POSTHOG_PROJECT_TOKEN` |
| Benchmarks (`daytona-bench`) | Same Daytona + LLM pairs as backend | `runtime.live_enabled` policy gate must be true |
| Live proofs (CI `live-benchmark.yml`, `tests/live/backend/`) | `FLEET_LIVE=1`, `FLEET_DAYTONA_API_KEY`, benchmark LLM key/base URL | Repo `.env` loaded via python-dotenv with `override=False`, so process exports win |

## Other deployment surfaces

- `databricks.yml` at the repo root is a minimal Declarative Automation Bundle
  (`bundle: fleet-rlm`, one `dev` target pointing at a GCP Databricks workspace). It
  exists for the Databricks tooling around MLflow tracing and notebook-style scripts;
  it does not deploy the backend.
- There is no hosted deploy of the app itself. An earlier FastAPI Cloud deploy workflow
  (with an `asgi.py` entrypoint) was added in April 2026 and removed on 2026-08-15
  (PR #441) when the project settled on the BYOK local model; see
  [Lore](lore). Deploying Fleet beyond loopback today means putting
  operator-owned auth in front of it, per the model in
  [BYOK](features--byok).
- The CLI supervisor (`fleet cli`) runs the same backend locally on port 8000 with
  supervisord-style logs under `.fleet_rlm/logs/`; see also
  [Tooling](how-to-contribute--tooling) for the day-to-day command surface.

## Key source files

| Path | Role |
|------|------|
| `.github/workflows/release.yml` | PyPI release pipeline (preflight → build → TestPyPI smoke → PyPI → GitHub Release) |
| `.github/workflows/check-dspy-pin.yml` | Daily guard that locked `dspy` stays published on PyPI |
| `.github/workflows/live-benchmark.yml` | Manual live-credential backend test lane |
| `.circleci/config.yml` | Main CI workflow plus opt-in PyPI deploy bridge |
| `.circleci/deploy.yml`, `.circleci/rollback.yml` | Smart Deployments plan/validate/rollback definitions |
| `scripts/validate_release.py` | Release hygiene, metadata drift, and wheel-content validation |
| `scripts/circleci_trigger_release.py` | Dispatches GitHub Actions release from CircleCI and waits |
| `scripts/daytona_snapshot.py` | Snapshot create/check contract behind the Makefile targets |
| `Makefile` | `release`, `build-release`, `check-security`, `daytona-snapshot-*` targets |

## Related pages

- [Security](security)
- [BYOK](features--byok)
- [Provisioning and snapshots](systems--daytona-runtime--provisioning-and-snapshots)
- [Tooling](how-to-contribute--tooling)
- [Lore](lore)
