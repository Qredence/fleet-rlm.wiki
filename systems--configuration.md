# Configuration

Runtime configuration is a committed TOML policy in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/config/fleet.toml` resolved once at startup into typed `Settings`. Profiles name environment variables that hold secrets; the file itself never contains a secret value. This page covers the internal model; the exhaustive field table lives in the [configuration reference](reference--configuration), and the operator view lives in [Profiles and policy](features--profiles-and-policy).

## Purpose

One process resolves exactly one restart-only policy profile. Every runtime subsystem receives the same frozen `Settings` object, so model ids, budgets, storage roots, and Daytona mounts cannot drift mid-process. Resolution is fail closed: anything inconsistent or missing stops startup.

## The policy model

The TOML document has three root tables, enforced by `load_runtime_settings()` in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/config.py`:

- `[config]`: `schema_version = 1` and `default_profile` selecting one profile.
- `[defaults.*]`, shared base values: `application`, `runtime`, `llm.root`, `llm.sub`, `rlm`, `storage`, `daytona`, and `logging`.
- `[profiles.<name>.*]`, per-profile tables deep-merged over the defaults.

Committed profiles are `local-deno`, `daytona`, `daytona-managed`, `daytona-bench`, and `daytona-bench-40`. Unknown keys at any level raise `FleetConfigurationError`; the allowed key sets are declared in `_TABLE_KEYS` and `_ROLE_KEYS`.

### Environment references

Secrets and endpoints enter only through uppercase environment variable names written in the policy, such as `api_key_env = "FLEET_DAYTONA_API_KEY"` or `base_url_env = "FLEET_DATABRICKS_AI_GATEWAY_BASE_URL"`. `_resolve_environment_value()` reads the process environment first and falls back to the repo `.env` file. The `Settings` model deliberately never consumes ambient `FLEET_*` variables directly; the deprecated `FLEET_CONFIG_PROFILE` selector is ignored, and retired variables are rejected by `create_app()`.

## Settings resolution

```mermaid
flowchart LR
    TOML[config/fleet.toml] --> Merge[deep merge defaults + profile]
    Merge --> Validate[strict key validation]
    Validate --> Resolve[resolve *_env references]
    Env[process env and .env] --> Resolve
    Resolve --> Settings[Settings BaseModel]
    Settings --> App[create_app]
```

`Settings` in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/config.py` is a Pydantic model covering the app name, LLM roles, RLM budgets (for example `rlm_max_iterations = 20`, `rlm_max_llm_calls = 50`), storage caps, Daytona snapshot and Volume, run liveness (`run_heartbeat_seconds`, `run_stale_after_seconds`), and MLflow tracing flags. Secrets use `SecretStr` so dumps never expose plaintext. Validators sanitize base URLs, validate immutable snapshot names (`-v<integer>` suffix), and require `run_stale_after_seconds` to be at least three times the heartbeat. `llm_role("root" | "sub")` returns one explicit role as `LLMRoleSettings`. Helper functions `active_profile()`, `configure_logging()`, and `redacted_policy_summary()` expose the selected profile, apply logger levels, and produce secret-free diagnostics for `fleet doctor daytona`.

## Loopback policy editing

`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/config_policy.py` owns the `ConfigPolicyService` behind the loopback-only `/api/settings` routes. It edits only non-secret TOML fields enumerated in its `PolicyField` table, using atomic rewrites and revision conflicts (`PolicyConflictError`); it never reads `.env` or the process environment, so the settings API cannot be used to recover a credential. Edits apply on the next backend restart. The TUI `/settings` and `/profiles` commands use the same surface.

## Fail-closed behavior

- Missing config file, invalid TOML, wrong `schema_version`, unknown keys, or a nonexistent `default_profile` raise `FleetConfigurationError` at load time.
- A selected profile missing required settings, or the `daytona-managed` profile missing any required environment value, fails before composition starts.
- Composition installers re-check runtime credentials (`require_daytona_settings()`, `require_deno_settings()`), so no Sandbox, interpreter lease, or LM is created on an incomplete policy.

## Key source files

| File | Responsibility |
| --- | --- |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/config/fleet.toml` | Committed policy: defaults and profiles |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/config.py` | TOML parsing, validation, `Settings`, logging, redacted summary |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/config_policy.py` | Loopback-only non-secret policy editor for the settings API |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/routes/settings.py` | HTTP surface for `ConfigPolicyService` |

## Related pages

- [Profiles and policy](features--profiles-and-policy)
- [Configuration reference](reference--configuration)
- [Composition](systems--composition)
