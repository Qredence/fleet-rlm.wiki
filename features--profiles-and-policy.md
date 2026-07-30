# Profiles and policy

Runtime policy is committed in `config/fleet.toml` and selected by profile name. Profiles follow Bring Your Own Key: they name the environment variables that hold secrets and never hold secret values themselves. The API never returns provider credentials to clients.

## Profile selection

`[config] default_profile` in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/config/fleet.toml` selects one of the committed profiles:

- `local-deno`, local Deno Run Environment
- `daytona`, full Daytona Run Environment
- `daytona-managed`: Daytona with a managed (Databricks-served) model endpoint
- `daytona-bench` / `daytona-bench-40`, benchmark profiles

Selection is deliberate. The ambient `FLEET_CONFIG_PROFILE` and `FLEET_RUN_ENVIRONMENT` environment variables are ignored on purpose, so a stray shell export cannot silently swap the runtime. Each profile is flat: a name, a provider type per LLM role (`root` and `sub`), a base endpoint, and the names of environment variables for the API key and other secrets.

## Settings API

A loopback-only settings API reads and edits the non-secret parts of the TOML policy:

- `GET /api/settings` returns the current policy.
- `PATCH /api/settings` writes non-secret fields back to the TOML file. The change applies on the next backend restart, not live.

Policy handling lives in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/config_policy.py`. Because the bind is loopback-only and the local BYOK API resolves one deterministic process-local User and Workspace scope (`local_scope.py`), no Authorization header or synthetic identity header is accepted. Secrets stay in the environment; the settings API has no field that can store one.

The TUI exposes the same surface through `/settings` and `/profiles`.

## Fail-closed behavior

Configuration problems stop startup before any runtime service starts:

- A profile that references a missing environment variable, a mismatched provider type, or an inconsistent policy fails fast with an error, before Sandbox creation, interpreter leases, or database work.
- Client-facing errors are sanitized: prepare and startup failures never expose raw exception strings, stack traces, credential values, or Daytona or provider internals through the API.
- Startup never applies database migrations automatically; run `uv run python scripts/db_init.py` explicitly.

## Restart semantics

Any edit through the settings API or `/profiles` takes effect only after restarting the backend (`uv run fleet cli`, `uv run fleet deno`, or `uv run fleet-rlm serve-api`). There is no hot reload of policy.

## Related pages

- [Configuration system internals](systems--configuration)
- [Configuration reference](reference--configuration)
- [Getting started](overview--getting-started)
