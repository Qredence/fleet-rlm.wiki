# Deployment and release

Fleet is a backend-only ASGI application. The deployment entrypoint is
`fleet_rlm.main:app`; `make cloud-preflight` validates the FastAPI CLI,
imports the app, and enumerates routes without constructing a live provider.

## FastAPI Cloud

The repository workflow
`.github/workflows/fastapi-cloud-deploy.yml`
checks out `main`, runs `make cloud-preflight`, and invokes `uv run fastapi
deploy`. The workflow supplies `FASTAPI_CLOUD_TOKEN` and
`FASTAPI_CLOUD_APP_ID` as GitHub secrets. Do not copy those values into policy,
logs, or client requests.

Production runtime policy is the committed
`config/fleet.toml` plus the
selected environment values. Startup does not apply migrations; initialize an
explicit database with `uv run python scripts/db_init.py` or Alembic before
serving durable traffic. Use a shared `FLEET_DATABASE_URL` where the selected
profile requires it.

## Release workflow

The manually dispatched
`.github/workflows/release.yml`
requires a version matching `pyproject.toml`. It runs hygiene, metadata,
security, lint, type, and tests; builds distributions; validates wheel contents
and `twine`; smoke-tests the TestPyPI artifact; then publishes to TestPyPI and
PyPI before creating a GitHub release from `CHANGELOG.md`. The local equivalent
is:

```bash
make check-release
make check-security
make build-release
```

The release workflow may publish deployment observability annotations through
`deployment_observability.py`; those URLs and keys are repository/environment
configuration, not application credentials.

## Live evidence

The manually dispatched live workflow runs `tests/live/backend/` with explicit
provider secrets. Treat live receipts as evidence for the exact candidate SHA,
not as proof for a later deployment. The default CI workflow remains
credential-free and should pass before release or deployment.
