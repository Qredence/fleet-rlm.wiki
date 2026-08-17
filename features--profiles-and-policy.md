# Profiles and policy

Active contributors: Zachary BENSALEM

## Purpose

Fleet RLM has no flags, no ambient `FLEET_*` selectors, and no environment guessing. One file, `config/fleet.toml`, is the entire runtime policy: it names a default profile, and the selected profile decides which Daytona environment runs, which models back the Root and Sub LM roles, what RLM budgets apply, and whether MLflow tracing and PostHog analytics are on. This page explains how that policy drives every run; the implementation detail lives in [Configuration](systems--configuration).

## How it works

`config/fleet.toml` has two layers:

- `[defaults.*]` carries shared policy: application name, `runtime` switches (`live_enabled`, `turn_timeout_seconds`, lease caps, heartbeat/stale timeouts), the shared `llm` gateway service name, `rlm` execution budgets, storage caps, Daytona snapshot/volume names, logging level, and the default `mlflow` and `posthog` blocks.
- `[profiles.<name>.*]` overrides per profile: `runtime.environment`, the `llm.root` and `llm.sub` model roles, and optional `mlflow`, `posthog`, and `rlm` blocks.

`[config] default_profile` selects the active profile at startup (`"daytona-recursive"` in the shipped file). `src/fleet_rlm/config.py` resolves this through `load_runtime_settings()` into a strict Pydantic `Settings` model: unknown keys are forbidden, and the loader never scans ambient environment variables or `.env` for field names, so a stale `DATABASE_URL` cannot override policy.

Secrets flow one way: only environment variable names written into the file supply secrets or endpoints. Each LLM role names `api_key_env` and `base_url_env` (all profiles point at `DATABRICKS_TOKEN` and `FLEET_DATABRICKS_AI_GATEWAY_BASE_URL`), `[defaults.daytona] api_key_env` names `FLEET_DAYTONA_API_KEY`, and `[defaults.storage] database_url_env` names `FLEET_DATABASE_URL`. Ambient `FLEET_CONFIG_PROFILE` and `FLEET_RUN_ENVIRONMENT` are ignored.

### What the knobs mean

- `llm.root` / `llm.sub`: the two DSPy LM roles. `model` (DeepSeek v4 Flash variants today), `max_tokens`, `temperature`, `reasoning_effort`, `cache` (disabled on streaming/bench profiles: repeated action prompts on retries would cache-hit and yield zero stream deltas), `num_retries`.
- `rlm`: `max_iters` / `max_llm_calls` (DSPy-native per-Turn budgets), `max_output_chars` / `max_execution_output_chars` (bounded public text), `execution_timeout_s`, the `recursion_*` family for bounded child RLMs, `autonomous_memory_categories`, and `verbose`.
- `mlflow`: `tracing_enabled`, `tracking_uri`, `experiment_name`, `expose_trace_id`, `async_logging`, `trace_sampling_ratio` (pinned by policy so an ambient `MLFLOW_TRACE_SAMPLING_RATIO` cannot change trace volume), `trace_content_max_chars`.
- `posthog`: project analytics gate via `enabled`, `project_token_env`, and EU host.

### Shipped profiles

| Profile | Role | Distinctive policy |
| --- | --- | --- |
| `daytona` | Standard live profile | 16000 max tokens, local MLflow at `http://127.0.0.1:5001` |
| `daytona-recursive` | Shipped default | Same as `daytona` plus `rlm.recursion_enabled = true` |
| `daytona-managed` | Databricks-managed Lakebase/MLflow | `tracking_uri = "databricks"`, experiment/Unity Catalog names via `FLEET_MLFLOW_*` env vars, 8000 max tokens |
| `daytona-bench` | Prime Oolong benchmark | MLflow and PostHog off, `verbose = false`, cache off |
| `daytona-bench-40` | Extended benchmark | Same as `daytona-bench` with `rlm.max_iters = 40` |

The definitive comparison is generated, not hand-written: `scripts/generate_profile_matrix.py` renders `docs/reference/profile-matrix.md` from the TOML (`make profile-matrix`), including which environment names each profile requires. That matrix also tells the live verifier exactly which provider values it may look for; see [Live verification](features--live-verification).

### Loopback policy editing

A loopback-only `/api/settings` surface (`src/fleet_rlm/api/routes/settings.py` over `src/fleet_rlm/config_policy.py`'s `ConfigPolicyService`) lets a local operator edit non-secret TOML policy, such as switching `default_profile`. Edits apply to the next restart, never mutate secret values or environment variable names silently, and reject conflicts through `PolicyConflictError` / `PolicyAccessError`.

## Integration points

- Startup: the FastAPI lifespan resolves one required profile; an invalid policy raises `FleetConfigurationError` from `src/fleet_rlm/config.py` and fails closed.
- Composition: `src/fleet_rlm/composition/` reads the resolved `Settings` to install the Daytona inventory; private tests inject a deterministic composition explicitly.
- Observability: the `mlflow` and `posthog` blocks gate [MLflow tracing](features--mlflow-tracing) and analytics without changing Turn outcomes.
- Verification: `scripts/live_daytona_verify.py` derives its required credential names from the selected profile's `ProfileEnvironmentContract`.

```mermaid
graph LR
    toml["config/fleet.toml"] --> loader["load_runtime_settings (config.py)"]
    loader --> settings["Settings (strict, secrets as SecretStr)"]
    settings --> composition["composition/ runtime inventory"]
    settings --> tracing["observability/ tracing + posthog"]
    settings --> matrix["scripts/generate_profile_matrix.py"]
    policy["config_policy.py + /api/settings"] -. next restart .-> toml
```

## Key source files

| File | Role |
| --- | --- |
| `config/fleet.toml` | The policy itself; source of truth for profiles and env var names |
| `src/fleet_rlm/config.py` | `Settings`, `load_runtime_settings`, `ProfileEnvironmentContract`, fail-closed resolution |
| `src/fleet_rlm/config_policy.py` | `ConfigPolicyService` for loopback non-secret edits |
| `src/fleet_rlm/api/routes/settings.py` | HTTP surface for policy read/edit |
| `scripts/generate_profile_matrix.py` | Generator for `docs/reference/profile-matrix.md` |
| `docs/reference/profile-matrix.md` | Generated profile comparison (do not edit by hand) |
