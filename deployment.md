# Deployment

fleet-rlm ships as a backend-only Python distribution published to TestPyPI and PyPI by a gated release pipeline, with an optional FastAPI Cloud host. Deployment side assets are the immutable Daytona Snapshot and a manually migrated database. This page covers the pipeline, versioning rules, and the environment variables each profile requires.

## Release pipeline

The release workflow (`.github/workflows/release.yml`) is manual (`workflow_dispatch`) and takes a version input that must match `pyproject.toml` `[project].version` exactly (a leading `v` is stripped). The pipeline runs as a chain of jobs; TestPyPI publish and a wheel smoke test gate the PyPI publish.

```mermaid
flowchart LR
    A[preflight<br/>version check, hygiene,<br/>security, ruff, ty, tests] --> B[build<br/>uv build, wheel verify,<br/>twine check]
    B --> C[check-pypi-availability]
    B --> D[publish-testpypi]
    D --> E[smoke-test-testpypi<br/>install wheel, serve /health,<br/>check packaged UI]
    C --> D
    E --> F[publish-pypi<br/>trusted publishing]
    F --> G[create-release<br/>tag, CHANGELOG notes,<br/>observability summary]
```

Preflight runs `scripts/validate_release.py hygiene` (rejects tracked `.env`, swap, and `__pycache__` files), `scripts/validate_release.py metadata` (version parity across `pyproject.toml`, `src/fleet_rlm/__init__.py`, and `openapi.yaml`, plus a CHANGELOG heading for the version), `make check-security` (pip-audit plus bandit), ruff, `ty`, and the pytest suite with MLflow tracing disabled. Publishing uses PyPI trusted publishing (`id-token: write`); there are no long-lived PyPI tokens. `create-release` tags `v<version>`, builds notes from `CHANGELOG.md`, uploads the distributions, and emits a release summary through `scripts/deployment_observability.py`.

Locally, `make build-release` rebuilds `dist/` and runs `validate_release.py wheel` (required backend modules and bundled Skill files present, no frontend or PDF payload) plus `twine check`. `make release` runs clean, `make check`, security checks, and the release build end to end.

## FastAPI Cloud deploy

`.github/workflows/fastapi-cloud-deploy.yml` deploys on push to `main` or manually. It runs `make cloud-preflight` (imports the configured uvicorn entrypoint `fleet_rlm.main:app` and enumerates routes from `create_app()`) and then `uv run fastapi deploy` with `FASTAPI_CLOUD_TOKEN` and `FASTAPI_CLOUD_APP_ID` from GitHub secrets. Deploying to FastAPI Cloud still keeps the BYOK rule: runtime credentials come from the deployment environment, not from API payloads.

## Daytona Snapshot lifecycle

Daytona Sandboxes boot from one immutable Snapshot named with the `fleet-rlm-python313-v<int>` pattern; the current default is `fleet-rlm-python313-v4` in `[defaults.daytona] snapshot` of `config/fleet.toml`. `make daytona-snapshot-create` and `make daytona-snapshot-check` wrap `scripts/daytona_snapshot.py create|check`. A new build environment means bumping the integer suffix and updating the TOML default, never mutating an existing Snapshot. Provisioning stamps the Sandbox with `FLEET_SNAPSHOT_DEPENDENCIES_SHA256`, computed by `snapshot_dependency_sha256()` in `src/fleet_rlm/daytona/provisioning.py`, so drift between the Snapshot and the host lock is visible. See the [Daytona runtime pages](systems--daytona-runtime) for Sandbox and Volume mechanics.

## Database migration

Schema changes are manual and owned by Alembic. Run `uv run python scripts/db_init.py` to apply or validate the schema, and `alembic check` confirms no drift between models and the upgraded database. Startup never auto-migrates; `create_tables` is restricted to explicit SQLite test and offline helpers.

## Environment variables per profile

Profiles in `config/fleet.toml` name the environment variables that supply secrets and endpoints; only variables referenced by the selected profile are read.

| Variable | Used by | Purpose |
| --- | --- | --- |
| `FLEET_DATABASE_URL` | all profiles | Database URL (SQLite locally, Postgres async dialect for managed) |
| `FLEET_LLM_API_KEY` | `local-deno` | OpenAI-compatible LLM key |
| `FLEET_DAYTONA_API_KEY` | `daytona`, `daytona-managed`, bench profiles | Daytona provider key |
| `DATABRICKS_TOKEN` | `daytona`, `daytona-managed`, bench profiles | Databricks AI Gateway key and managed MLflow auth (with `DATABRICKS_HOST`) |
| `FLEET_DATABRICKS_AI_GATEWAY_BASE_URL` | `daytona`, `daytona-managed`, bench profiles | AI Gateway base endpoint |
| `FLEET_MLFLOW_EXPERIMENT_NAME`, `FLEET_MLFLOW_TRACE_CATALOG`, `FLEET_MLFLOW_TRACE_SCHEMA`, `FLEET_MLFLOW_TRACE_TABLE_PREFIX`, `FLEET_MLFLOW_TRACING_SQL_WAREHOUSE_ID` | `daytona-managed` | Lakebase catalog, schema, and warehouse for managed MLflow traces |

## Next steps

- [Security](security): BYOK boundaries and sanitization rules
- [How to monitor](how-to-monitor), logs, traces, and validation scripts
- [Configuration reference](reference--configuration), every policy knob
