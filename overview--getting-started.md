# Getting started

Prerequisites, installation, configuration, and first-run verification for Fleet RLM.

## Prerequisites

- **Python 3.11–3.13** with [`uv`](https://docs.astral.sh/uv/) for dependency management
- **Node 22.19+** with **pnpm** (for the terminal client)
- **Daytona credentials** and an LLM provider endpoint for the selected profile
  (the shipped default profile expects a Databricks AI Gateway)
- A database: PostgreSQL for real use, or SQLite for local smoke runs

## 1. Install

```bash
git clone https://github.com/Qredence/fleet-rlm.git
cd fleet-rlm
uv sync --all-extras --dev
pnpm --dir tools/fleet-tui install --frozen-lockfile
```

The TUI has its own pnpm workspace; `uv sync` does not install it.

## 2. Configure

Pick a runtime profile in [`config/fleet.toml`](../../config/fleet.toml) (`[config] default_profile`;
shipped default is `daytona-recursive`), then export the provider and Daytona variables the policy names.
The generated profile matrix in
[`docs/reference/profile-matrix.md`](../../docs/reference/profile-matrix.md) lists the exact `FLEET_*`
and provider variable names per profile.

```bash
export FLEET_DATABASE_URL='postgresql+asyncpg://...'
export FLEET_DAYTONA_API_KEY='...'
# Provider variables named by the profile, e.g.:
export DATABRICKS_TOKEN='...'
export FLEET_DATABRICKS_AI_GATEWAY_BASE_URL='https://<gateway>/v1'

uv run python scripts/db_init.py
```

Startup never applies migrations automatically; initialize the database explicitly with
`scripts/db_init.py` before serving. Only environment variables explicitly referenced by the selected
policy supply secrets or endpoints — ambient variables are ignored.

## 3. Run

Supervised backend + terminal (recommended for local development):

```bash
uv run fleet cli
```

Backend only:

```bash
uv run fleet web
# or
uv run fleet-rlm serve-api --port 8000
```

Resume a durable session:

```bash
uv run fleet cli -- --session <session-uuid>
```

Supervised backend logs live under `.fleet_rlm/logs/`; the API listens on port 8000 by default.

## 4. Verify

Before your first turn, probe Daytona connectivity with the opt-in disposable probe:

```bash
uv run fleet doctor daytona
```

A profile mismatch fails fast: `fleet cli` requires a Daytona profile matching your credentials.
Select profiles with `/profiles` in the TUI or edit `default_profile`, then restart.

## 5. Validate changes

```bash
make check            # lint, format, typecheck, tests, api-check, tui-check, docs checks
make test             # fast pytest lane only (backend)
cd tools/fleet-tui && pnpm test   # terminal client tests
```

Credentials-bearing live proofs live under `tests/live/backend/` and require explicit
`FLEET_LIVE=1`; the default lanes mask local live credentials and use the private deterministic
composition. See [Testing](how-to-contribute--testing).

## Troubleshooting

- **`fleet cli` refuses to start** — the selected profile does not match exported credentials;
  run `uv run fleet doctor daytona` and check `default_profile`.
- **Turn errors about API keys** — the runtime resolves only variables named by the policy; re-export
  the names from the profile matrix, not generic provider variables.
- **Terminal looks broken** — check your terminal's truecolor support; the TUI requires
  `COLORTERM=truecolor` for its theme pipeline.

See [Debugging](how-to-contribute--debugging) for log locations and common failures.
