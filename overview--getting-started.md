# Getting started

Fleet RLM needs Python 3.11, 3.12, or 3.13, `uv`, Node 22.19 or newer, and `pnpm` for the terminal client. The shipped runtime is Daytona-backed and uses an OpenAI-compatible Chat Completions endpoint. See [configuration](reference--configuration) before starting the service.

## Install

```bash
git clone https://github.com/Qredence/fleet-rlm.git
cd fleet-rlm
uv sync --all-extras --dev
pnpm --dir tools/fleet-tui install --frozen-lockfile
```

The Python package pins `dspy==3.3.1` and `daytona==0.207.0` in `pyproject.toml`. `src/fleet_rlm/rlm/_dspy_compat.py` fails closed if the installed DSPy version is not the certified release.

## Configure a local run

Choose `default_profile` in `config/fleet.toml`. The committed profile is `daytona-recursive`. Set the environment values named by that profile:

```bash
export FLEET_DATABASE_URL='postgresql+asyncpg://...'
export FLEET_DAYTONA_API_KEY='...'
export DATABRICKS_TOKEN='...'
export FLEET_LLM_BASE_URL='https://<workspace-host>/ai-gateway/mlflow/v1'
```

The file declares names, not secret values. `src/fleet_rlm/config/loader.py` reads only the environment references in the selected policy. A custom OpenAI-compatible provider requires a local profile that changes the Root/Sub model, API-key environment name, and base URL environment name.

Initialize the database explicitly:

```bash
uv run python scripts/db_init.py
```

Startup does not run migrations automatically. Alembic owns the live schema; see [data models](reference--data-models).

## Start Fleet

The supervised command starts the backend and pi-tui:

```bash
uv run fleet cli
```

To run only the backend:

```bash
uv run fleet web
# or
uv run fleet-rlm serve-api --port 8000
```

The default bind is loopback. `src/fleet_rlm/cli/main.py` requires `--allow-non-loopback-bind` before exposing the unauthenticated local API to a network interface.

Check Daytona before a first Turn:

```bash
uv run fleet doctor daytona
```

The doctor uses a labelled disposable Sandbox and emits sanitized diagnostic categories. It does not create Fleet domain rows.

## Resume a Session

The TUI prints a durable Session UUID after creating one. Resume it with:

```bash
uv run fleet cli -- --session <session-uuid>
```

The standalone client can target an already running backend:

```bash
pnpm --dir tools/fleet-tui start -- --api-url http://127.0.0.1:8000
```

## Validate changes

The main non-live quality gate is:

```bash
make check
```

Focused commands are listed in `Makefile` and include `make api-check`, `make tui-check`, `make check-codebase-tree`, and `make check-dependency-boundaries`. Credentialed Daytona and database tests are explicit operator actions; they are not implied by the normal local gate. Read [testing](how-to-contribute--testing) for the test lanes.

## Common setup failures

| Symptom | Check |
| --- | --- |
| Missing provider or Daytona settings | Confirm the selected profile and its referenced environment names |
| Database readiness failure | Run `uv run python scripts/db_init.py`, then inspect `/health/ready` |
| Profile mismatch in the TUI | Use `/profiles`, save the desired profile, and restart Fleet |
| Unsupported DSPy version | Re-run `uv sync --all-extras --dev` and inspect the lockfile |
| Unsafe bind error | Keep the default loopback bind or explicitly pass `--allow-non-loopback-bind` |
