# Deployment

Fleet RLM ships as the Python package `fleet-rlm` (version `0.7.6` at the
documented commit). The supported runtime is a FastAPI backend with a
Daytona-backed composition, normally started locally on loopback. CI builds
and publishes the package; it does not provision the Daytona account or
backend host.

## Local runtime

Install the project with `uv sync --all-extras --dev`, install the terminal
client with `pnpm --dir tools/fleet-tui install --frozen-lockfile`, initialize
the database with `uv run python scripts/db_init.py`, and choose the committed
`daytona-recursive` policy in `config/fleet.toml`.

The supervised path is:

```bash
uv run fleet cli
```

It validates Node and pnpm, checks the configured Daytona runtime and database,
starts the backend, waits for `/openapi.json`, and then starts the pi-tui
client. Backend-only processes use `uv run fleet web` or
`uv run fleet-rlm serve-api`. The CLI rejects non-loopback binds unless the
operator passes `--allow-non-loopback-bind`, because the local API has no
caller authentication.

Daytona infrastructure is operator-provisioned. The immutable Snapshot
contract is `fleet-rlm-python313-v5` and the shared Volume is `fleet-volume`.
Use `make daytona-snapshot-create`, `make daytona-snapshot-check`, and
`uv run fleet doctor daytona` to create, verify, and probe that infrastructure.
The application does not create a Snapshot during startup.

## Database

Alembic owns live schema evolution. Run `uv run python scripts/db_init.py` or
`alembic upgrade head` before serving a fresh database. Application startup
checks compatibility but does not apply migrations. The policy-named
`FLEET_DATABASE_URL` reference supplies the database URL.

## Continuous integration

CircleCI runs the main quality workflow from `.circleci/config.yml`:

- release hygiene, documentation, security, dependency, API, and stream checks;
- Ruff, format, and `ty` checks;
- sharded unit/contract tests and a 75% combined coverage gate;
- Python 3.11, 3.12, and 3.13 compatibility jobs;
- the complete pi-tui format, lint, typecheck, and Vitest lane.

The `deploy_pypi` pipeline parameter is opt-in on `main`. It validates the
requested version, plans a CircleCI release, and dispatches the GitHub Actions
release workflow through `scripts/circleci_trigger_release.py`.

The manual `.github/workflows/live-benchmark.yml` workflow is the credentialed
live lane. It sets `FLEET_LIVE=1`, provides the policy-named Daytona and
Databricks values, and runs the current MVP and Attachment/Artifact canaries
serially.

## Package release

`.github/workflows/release.yml` is manually dispatched with a version input.
Its stages are:

1. validate the requested version, release hygiene, security, lint, type
   checks, and the non-packaging test suite;
2. build the wheel and source distribution with `uv build`;
3. verify wheel contents, artifact hashes, package metadata, and installed
   entry points;
4. publish to TestPyPI and run the installed-package smoke test, including
   `/openapi.json`;
5. publish the verified distributions to PyPI;
6. create the GitHub tag and release from the matching `CHANGELOG.md` section.

Published PyPI versions cannot be deleted. `.circleci/rollback.yml` records a
rollback plan, but its perform step is still a stub; recovery means publishing
a corrected replacement version.

## Key source files

| File | Role |
| --- | --- |
| `.github/workflows/release.yml` | Manual build, TestPyPI, PyPI, and GitHub Release pipeline |
| `.github/workflows/live-benchmark.yml` | Manual live Daytona canary workflow |
| `.circleci/config.yml` | Main CI and opt-in PyPI bridge |
| `scripts/circleci_trigger_release.py` | CircleCI-to-GitHub Actions release bridge |
| `scripts/validate_release.py` | Package, artifact, and release metadata validation |
| `scripts/daytona_snapshot.py` | Snapshot create/check contract |
| `Makefile` | Local install, test, package, and infrastructure targets |
| `config/fleet.toml` | Runtime policy, model references, Snapshot, and Volume values |

Related: [Daytona runtime](systems--daytona-runtime),
[configuration](reference--configuration), and [security](security).
