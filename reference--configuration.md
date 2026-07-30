# Configuration

This page is the exhaustive field reference for `config/fleet.toml`, the one required, committed runtime policy file. Startup resolves exactly one profile by deep-merging `[defaults]` into `[profiles.<name>]`; unknown keys, missing values, and bad environment references fail startup. For the loading mechanics and the loopback settings editor, see [configuration architecture](systems--configuration).

Sources of truth: `config/fleet.toml`, `src/fleet_rlm/config.py`, `docs/reference/configuration.md`.

## Root tables

| Table | Keys | Purpose |
| --- | --- | --- |
| `[config]` | `schema_version` (must be `1`), `default_profile` | Selects the active `[profiles.<name>]`; required when more than one profile exists. If exactly one profile exists, it is used without `default_profile`. |
| `[defaults]` | application, runtime, llm, rlm, storage, daytona, logging, mlflow | Base policy merged with the selected profile. |
| `[profiles.<name>]` | same tables as defaults | Per-profile overrides; validated against the same closed key set. |

Strict rules enforced by `src/fleet_rlm/config.py`:

- Only `config`, `defaults`, and `profiles` are allowed at the document root.
- `config.schema_version` must equal `1`.
- Every table key is closed; unknown keys raise `FleetConfigurationError`.
- Ambient environment variables such as `FLEET_CONFIG_PROFILE` and `FLEET_RUN_ENVIRONMENT` are never consulted. Only variables explicitly named by `*_env` references in the selected profile are read, with process exports winning over `.env` entries.

## Sections and fields

### `[defaults.application]`

| Key | Default | Notes |
| --- | --- | --- |
| `name` | `"fleet-rlm"` | Application identity surfaced as `app_name`. |

### `[defaults.runtime]`

| Key | Default | Notes |
| --- | --- | --- |
| `environment` | `"daytona"` (Settings default) | `"deno"` or `"daytona"`; required per profile in practice. |
| `turn_timeout_seconds` | `1800` | Wall-clock budget per Turn; must be > 0. |
| `max_active_daytona_leases` | `8` | Process-wide interpreter lease bound; must be 1..8. |
| `heartbeat_seconds` | `10` | Run claim heartbeat interval. |
| `stale_after_seconds` | `60` | Claim staleness cutoff; must be at least 3x `heartbeat_seconds`. |

### `[defaults.llm.root]` and `[defaults.llm.sub]`

Root and Sub model roles with identical shape. A role may set `base_url` or `base_url_env`, never both.

| Key | Default | Notes |
| --- | --- | --- |
| `model` | profile-specific | DSPy model id (`provider/model`); required. |
| `api_key_env` | `"FLEET_LLM_API_KEY"` | Uppercase env var naming the API key; validated against `^[A-Z][A-Z0-9_]*$`. |
| `base_url` | none | Literal OpenAI-compatible base; must start with `http://` or `https://`. |
| `base_url_env` | none | Env var naming the base URL (alternative to `base_url`). |
| `max_tokens` | none | Optional output-token cap, >= 1. |
| `temperature` | none | Optional sampling temperature. |
| `reasoning_effort` | none | `none`, `low`, `medium`, or `high`. |
| `cache` | `true` | DSPy LM cache. |
| `num_retries` | `3` | Transport retries, >= 0. |

The parent task references vendor-style wire-protocol names (`openai_responses`, `openai_chat_completion`, `anthropic_messages`); in the committed code there is no `interface` field. Provider choice is encoded in the `model` id prefix, and `LLMRoleSettings.extra = "forbid"` rejects unknown keys, so an `interface` key would fail validation.

### `[defaults.rlm]`

| Key | Default | Notes |
| --- | --- | --- |
| `max_iterations` | `20` | DSPy `dspy.RLM` iteration cap. |
| `max_llm_calls` | `50` | Total LM calls per Turn. |
| `max_output_chars` | `10000` | Final `SUBMIT` output budget. |
| `max_execution_output_chars` | `4000` | Interpreter stdout/stderr budget per execution. |
| `execution_timeout_s` | `120` | Per-execution interpreter timeout. |
| `recursion_max_depth` | `2` | `rlm_query(prompt)` nested depth; locked to `Literal[2]` in Settings. |
| `recursion_max_calls` | `4` | Nested child call count cap. |
| `recursion_max_prompt_chars` | `50000` | Nested prompt size budget. |
| `recursion_child_max_iterations` | `8` | Child iteration cap. |
| `recursion_child_max_llm_calls` | `12` | Child LM call cap. |
| `recursion_child_max_output_chars` | `4000` | Child output budget. |
| `verbose` | `true` | Host logger verbosity for native DSPy only; not SSE projection. |

### `[defaults.storage]`

| Key | Default | Notes |
| --- | --- | --- |
| `data_root` | `".fleet_rlm"` | Local data root (SQLite default location, logs). |
| `max_upload_bytes` | `10485760` (10 MiB) | Attachment upload cap. |
| `max_artifact_bytes` | `10485760` (10 MiB) | Artifact body cap. |
| `database_url_env` | `"FLEET_DATABASE_URL"` | Env var naming the async SQLAlchemy URL. |

### `[defaults.daytona]`

| Key | Default | Notes |
| --- | --- | --- |
| `api_key_env` | `"FLEET_DAYTONA_API_KEY"` | Env var naming the Daytona key. |
| `snapshot` | `"fleet-rlm-python313-v4"` | Must be immutable, ending in `-v<positive integer>`. |
| `org_id` | none | Optional Daytona organization id. |
| `volume_name` | `"fleet-volume"` | Workspace Volume name. |
| `volume_mount_path` | `"/home/daytona/fleet"` | Sandbox mount path for the Volume. |

### `[defaults.logging]`

| Key | Default | Notes |
| --- | --- | --- |
| `level` | `"INFO"` | One of `CRITICAL`, `ERROR`, `WARNING`, `INFO`, `DEBUG`; applied to `fleet_rlm` and `dspy` loggers. |

### `[*.mlflow]` (optional per profile)

Enable engineering observability; fail-soft and never changes Turn outcomes. For each of `experiment_name`, `trace_catalog`, `trace_schema`, `trace_table_prefix`, and `tracing_sql_warehouse_id`, a profile must set either the literal key or its `*_env` variant, never both.

| Key | Notes |
| --- | --- |
| `tracing_enabled` | Boolean gate for DSPy autolog + tracking. |
| `tracking_uri` | e.g. `http://127.0.0.1:5001` or `"databricks"`. |
| `experiment_name` / `experiment_name_env` | Experiment. |
| `expose_trace_id` | When true, `traceId` may appear on SSE `start`/`finish` metadata. |
| `trace_catalog[_env]`, `trace_schema[_env]`, `trace_table_prefix[_env]`, `tracing_sql_warehouse_id[_env]` | Managed Unity Catalog trace-table coordinates. |

There is no `[defaults.observability]` table; observability policy lives under `mlflow`.

## Profile override mechanics

Profiles deep-merge over defaults recursively. Any merged profile with missing required fields fails at startup. The `daytona-managed` profile additionally requires every referenced env var (`FLEET_DATABASE_URL`, `FLEET_DAYTONA_API_KEY`, root `DATABRICKS_TOKEN` and base URL, and the five managed MLflow references) to resolve to a non-empty value.

| Profile | Env | Notable overrides |
| --- | --- | --- |
| `local-deno` | deno | `runtime.environment = "deno"`; inherits default `openai/deepseek-v4-flash-free` models and `FLEET_LLM_API_KEY`. |
| `daytona` | daytona | Root `uscentral.default.deepseek-v4-flash`, Sub `uscentral.ai_gateway.databricks-qwen35-122b-a10b` (`temperature = 0`, `reasoning_effort = "none"`); `DATABRICKS_TOKEN` + `FLEET_DATABRICKS_AI_GATEWAY_BASE_URL`; `max_tokens = 8000`; MLflow tracing to `http://127.0.0.1:5001`, experiment `fleet-rlm`. |
| `daytona-managed` | daytona | Same models as `daytona`; `tracking_uri = "databricks"` with all five managed MLflow `*_env` references. |
| `daytona-bench` | daytona | Both roles `databricks-qwen35-122b-a10b`, `cache = false`; no MLflow. |
| `daytona-bench-40` | daytona | Same as `daytona-bench` plus `rlm.max_iterations = 40`. |

## Environment variable naming

- `*_env` values must match `^[A-Z][A-Z0-9_]*$`; references are validated, not renamed.
- Secret values never appear in TOML; only their variable names do, and `Settings` stores resolved secrets as `SecretStr`.
- The committed file references: `FLEET_LLM_API_KEY`, `FLEET_DATABASE_URL`, `FLEET_DAYTONA_API_KEY`, `DATABRICKS_TOKEN`, `FLEET_DATABRICKS_AI_GATEWAY_BASE_URL`, and for `daytona-managed` also `FLEET_MLFLOW_EXPERIMENT_NAME`, `FLEET_MLFLOW_TRACE_CATALOG`, `FLEET_MLFLOW_TRACE_SCHEMA`, `FLEET_MLFLOW_TRACE_TABLE_PREFIX`, `FLEET_MLFLOW_TRACING_SQL_WAREHOUSE_ID`.

## Related pages

- [Configuration architecture](systems--configuration)
- [Observability](systems--observability)
- [Data models](reference--data-models)
- [REST endpoints](api--rest-endpoints)
