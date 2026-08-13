# Deployment
Active contributors: Zachary BENSALEM


fleet-rlm ships as a backend-only Python package and is deployed two ways: the FastAPI Cloud workflow deploys a hosted API on every push to `main`, and a manual release workflow publishes the versioned wheel to PyPI. Both are gated by the same cloud preflight and by the CircleCI quality lanes. Live promotion to a real provider is a separate, explicit operator action that requires a receipt tied to the exact candidate SHA.

## Purpose

Deployment moves a verified commit into a runnable backend. The FastAPI Cloud path is the everyday hosting route. The PyPI path produces a distributable wheel a consumer can install and serve. The release contract is strict: the workflow only publishes a version that matches `pyproject.toml`, that passes hygiene and security gates, and whose built wheel boots and serves OpenAPI with the lifespan disabled. Because runtime state lives in the Daytona shared Volume rather than the host, a single-host append-serialization caveat constrains how many Fleet hosts may safely serve the same workspace.

## How it works

```mermaid
flowchart TD
    PUSH[push to main / workflow_dispatch] --> PRE[make cloud-preflight]
    PRE --> DEP[uv run fastapi deploy]
    DEP --> CLOUD[FastAPI Cloud app]
    MAN[manual release.yml dispatch + version] --> VER[validate version vs pyproject.toml]
    VER --> CHECK[release hygiene + security + lint + typecheck + tests]
    CHECK --> BUILD[uv build + validate_release.py wheel + twine check]
    BUILD --> TEST[TestPyPI publish + smoke test built wheel]
    TEST --> PYPI[PyPI trusted publish id-token]
    PYPI --> REL[GitHub Release + CHANGELOG notes]
    LIVE[FLEET_LIVE=1 live_daytona_verify.py] --> RECEIPT[receipt tied to exact SHA]
```

`make cloud-preflight` runs in the deploy workflow before `uv run fastapi deploy`. It checks that the `fastapi` CLI exists in the locked environment, imports the configured entrypoint `fleet_rlm.main:app`, and enumerates the routes built by `create_app()`. This catches a broken entrypoint or an empty router before anything reaches the hosted app.

The PyPI release is manual by design: `workflow_dispatch` takes a version string, normalizes a leading `v`, and fails if it does not match `project.version` in `pyproject.toml`. After preflight passes, the wheel is built, verified by `scripts/validate_release.py wheel`, checked with `twine`, published to TestPyPI, and smoke-tested before the real PyPI publish (trusted publishing over the `id-token` permission, so no API token is stored). A `create-release` job then tags the commit and generates release notes from the matching `CHANGELOG.md` section.

## Key details

- Package layout: `[tool.setuptools] package-dir = { "" = "src" }`, packages discovered under `src/` with `include = ["fleet_rlm*"]`. Two console scripts are exposed: `fleet` and `fleet-rlm`. The FastAPI entrypoint is `fleet_rlm.main:app`.
- Version and runtime pins: version `0.7.0`, Python `>=3.11,<3.14`, DSPy `>=3.3.0,<3.4`, FastAPI pinned `==0.141.1`, daytona `==0.202.0`.
- CircleCI gates: `quality` (release/docs/security checks, `api-check`, `stream-check`, `deptry`), `lint-typecheck`, `test-unit`, `test-e2e`, `daytona-coverage`, `python-compat` on 3.11 and 3.12, and `tui`. These run on every change before a merge.
- DSPy pin guard: `.github/workflows/check-dspy-pin.yml` runs daily and on lockfile changes to confirm the locked `dspy==3.3.x` is still installable from PyPI, catching a yanked release before it causes an outage.
- Live backend lane: `.github/workflows/live-benchmark.yml` is a manual `workflow_dispatch` that runs `tests/live/backend/` with `FLEET_LIVE=1` and Daytona/OpenCode secrets.
- Database migration: Alembic owns live schema evolution. Startup never applies migrations automatically; migration is an explicit operator step with `uv run alembic upgrade head`. `create_tables` is restricted to SQLite test/local helpers.
- Live promotion receipt: `FLEET_LIVE=1 uv run python scripts/live_daytona_verify.py --output .scratch/release-ready-mvp/assets/daytona-mvp-proof.json`. The receipt is bound to the exact candidate SHA. As the README states, credentialed promotion requires a passing receipt tied to the exact candidate SHA, and a historical pass never promotes a later SHA.
- Deployment contract caveat: append serialization is process-local to one Fleet host. Durable state lives in the shared Daytona Volume and survives Sandbox replacement, but appends from multiple host processes are not coordinated. A deployment that runs more than one Fleet host against the same workspace must account for this.

## Key source files

| File | Role |
| --- | --- |
| `pyproject.toml` | Package metadata, scripts, entrypoint, dependency pins, build config. |
| `.github/workflows/fastapi-cloud-deploy.yml` | Deploy to FastAPI Cloud on push to `main`. |
| `.github/workflows/release.yml` | Manual PyPI release with preflight, build, smoke test, and trusted publish. |
| `.github/workflows/check-dspy-pin.yml` | Daily check that locked dspy stays installable. |
| `.github/workflows/live-benchmark.yml` | Manual live backend test lane with `FLEET_LIVE=1`. |
| `.circleci/config.yml` | Quality, lint, typecheck, test, coverage, python-compat, and TUI jobs. |
| `Makefile` | `cloud-preflight`, `check-release`, `build-release`, `check-security`, `check-docs` targets. |
| `scripts/live_daytona_verify.py` | Credentialed MVP proof and receipt validator for live promotion. |
| `scripts/validate_release.py` | Release hygiene, metadata, and wheel validation. |

The cloud deploy flow is documented alongside the backend service in [Backend service](applications--backend-service). Live promotion and its receipt schema are covered in [Live verification](features--live-verification).
