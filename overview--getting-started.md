# Getting started

## Prerequisites

- Python 3.11–3.13 and [`uv`](https://docs.astral.sh/uv/) for the backend
- Node 22.19+ and pnpm for the terminal client
- Deno on `PATH` for the `deno` Run Environment
- A Daytona API key, a Databricks token, and a Databricks AI Gateway URL for the `daytona` Run Environment

## Install

```bash
uv sync --all-extras --dev
```

## Select a profile

Runtime policy is committed in `config/fleet.toml`. `[config] default_profile` selects the profile; the committed profiles are `local-deno`, `daytona`, `daytona-managed`, and the benchmark profiles `daytona-bench` / `daytona-bench-40`. Ambient `FLEET_CONFIG_PROFILE` and `FLEET_RUN_ENVIRONMENT` environment variables are ignored on purpose.

Profiles reference secrets by environment-variable name only. Export the values before starting:

```bash
# Deno profile
export FLEET_DATABASE_URL='sqlite+aiosqlite:///./.fleet_rlm/local.sqlite3'
export FLEET_LLM_API_KEY='...'

# Daytona profile (additionally)
export FLEET_DAYTONA_API_KEY='...'
export DATABRICKS_TOKEN='...'
export FLEET_DATABRICKS_AI_GATEWAY_BASE_URL='https://<workspace>/ai-gateway/openai/v1'
```

The TUI `/profiles` command edits the same TOML setting and takes effect after a restart.

## Run

```bash
uv run fleet cli   # supervised Daytona backend + pi-tui
uv run fleet deno  # supervised Deno backend + pi-tui
uv run fleet web   # backend only
uv run fleet-rlm serve-api --port 8000  # backend only, explicit
```

`fleet cli` and `fleet deno` wait for backend readiness, write backend logs under `.fleet_rlm/logs/`, and stop the backend when pi-tui exits. Forward terminal arguments after `--`, for example `uv run fleet deno -- --session <uuid>`.

A Daytona profile additionally needs a migrated database and the immutable Snapshot:

```bash
make daytona-snapshot-check
uv run python scripts/db_init.py
```

Startup never applies migrations automatically. `uv run fleet doctor daytona` runs an opt-in disposable probe of the provider, database, mount, and interpreter before you diagnose a Turn.

## Validate

```bash
make check        # full gate: lint, format, typecheck, tests, api check, TUI check
make test-deno    # Deno-marked contract lane
make api-sync     # regenerate openapi.yaml and TUI HTTP types after route changes
```

Live credentialed promotion uses `tests/live/backend/` with explicit `FLEET_LIVE=1`; see [Testing](how-to-contribute--testing).

## Next steps

- [Architecture](overview--architecture), how a Turn flows through the system
- [Terminal client](applications--fleet-tui), slash commands and the operator timeline
- [Configuration](reference--configuration), every policy knob in `config/fleet.toml`
