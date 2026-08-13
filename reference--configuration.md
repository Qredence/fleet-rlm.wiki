# Configuration
Active contributors: Zachary BENSALEM


Runtime policy for fleet-rlm lives in the committed `config/fleet.toml` document. This page describes the exact structure of that file, the defaults sections, every declared profile, the environment-variable policy, the MLflow and storage settings, how the resolver in `src/fleet_rlm/config.py` turns policy into typed `Settings`, and how the loopback-only settings API edits non-secret policy.

## Purpose

Configuration separates committed policy from runtime values. Secrets and endpoints are never hard-coded in the TOML: each field that needs an external value names an uppercase environment variable, and the resolver reads only those references from the process environment or the repository `.env`. This keeps stale deployment overrides from leaking into the resolved policy. The active profile is chosen by the `[config] default_profile` key, never by ambient selectors.

## Policy document structure

The root document has three tables: `[config]`, `[defaults.*]`, and `[profiles.*]`. `[config]` holds `schema_version` (must be `1`) and `default_profile`. `[defaults.*]` provides the shared baseline. Each named profile deep-merges over `[defaults.*]` and may override any section.

```toml
[config]
schema_version = 1
default_profile = "daytona-recursive"

[defaults.application] name = "fleet-rlm"
[defaults.runtime] live_enabled = true, turn_timeout_seconds = 1800, ...
[defaults.llm.root/.sub] model_provider_service = "uscentral.default.zencode-oai"
[defaults.rlm] max_iterations = 20, recursion_enabled = false, ...
[defaults.storage] data_root = ".fleet_rlm", ...
[defaults.daytona] snapshot = "fleet-rlm-python313-v5", ...
[defaults.mlflow] tracing_enabled = true, ...
```

The resolver validates that unknown keys, invalid environment references, a missing profile, or malformed TOML fail startup. `_TABLE_KEYS` and `_ROLE_KEYS` in `src/fleet_rlm/config.py` define the accepted keys for each section.

## Defaults sections

`[defaults.*]` centralizes the shared policy. The committed values are:

| Section | Key | Value |
| --- | --- | --- |
| `application` | `name` | `fleet-rlm` |
| `runtime` | `live_enabled` | `true` |
| `runtime` | `turn_timeout_seconds` | `1800` |
| `runtime` | `max_active_daytona_leases` | `8` |
| `runtime` | `heartbeat_seconds` | `10` |
| `runtime` | `stale_after_seconds` | `60` |
| `llm.root` | `model_provider_service` | `uscentral.default.zencode-oai` |
| `llm.sub` | `model_provider_service` | `uscentral.default.zencode-oai` |
| `rlm` | `max_iterations` | `20` |
| `rlm` | `max_llm_calls` | `50` |
| `rlm` | `max_output_chars` | `10000` |
| `rlm` | `max_execution_output_chars` | `4000` |
| `rlm` | `execution_timeout_s` | `120` |
| `rlm` | `recursion_enabled` | `false` |
| `rlm` | `recursion_max_calls` | `4` |
| `rlm` | `recursion_max_prompt_chars` | `50000` |
| `rlm` | `recursion_child_max_iterations` | `8` |
| `rlm` | `recursion_child_max_llm_calls` | `12` |
| `rlm` | `recursion_child_max_output_chars` | `4000` |
| `rlm` | `recursion_max_parallel_children` | `2` |
| `rlm` | `autonomous_memory_categories` | `[]` |
| `rlm` | `verbose` | `true` |
| `storage` | `data_root` | `.fleet_rlm` |
| `storage` | `max_upload_bytes` | `10485760` |
| `storage` | `max_url_bytes` | `10485760` |
| `storage` | `max_artifact_bytes` | `10485760` |
| `storage` | `database_url_env` | `FLEET_DATABASE_URL` |
| `daytona` | `api_key_env` | `FLEET_DAYTONA_API_KEY` |
| `daytona` | `snapshot` | `fleet-rlm-python313-v5` |
| `daytona` | `volume_name` | `fleet-volume` |
| `daytona` | `volume_mount_path` | `/home/daytona/fleet` |
| `logging` | `level` | `INFO` |
| `mlflow` | `tracing_enabled` | `true` |
| `mlflow` | `expose_trace_id` | `true` |
| `mlflow` | `async_logging` | `true` |
| `mlflow` | `trace_sampling_ratio` | `1.0` |
| `mlflow` | `trace_content_max_chars` | `10000` |

The three storage limits are independent: `max_upload_bytes` bounds uploads and workspace files, `max_url_bytes` bounds fetched public URL sources, and `max_artifact_bytes` bounds artifact bodies.

## Profiles

The committed profiles all use `deepseek-v4-flash` for both Root and Sub. The interactive profiles route through OpenCode Go; the managed and benchmark profiles route through the Databricks AI Gateway.

| Profile | Provider | Credential env | Base URL env | Max tokens | Cache | MLflow | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `daytona` | OpenCode Go | `FLEET_OPENCODE_GO_API_KEY` | `FLEET_OPENCODE_GO_BASE_URL` | 16000 | `false` | local `http://127.0.0.1:5001` | non-recursive; `reasoning_effort=low`, Sub `temperature=0` |
| `daytona-recursive` | OpenCode Go | `FLEET_OPENCODE_GO_API_KEY` | `FLEET_OPENCODE_GO_BASE_URL` | 16000 | `false` | local | default; adds `rlm.recursion_enabled=true` |
| `daytona-managed` | Databricks AI Gateway | `DATABRICKS_TOKEN` | `FLEET_DATABRICKS_AI_GATEWAY_BASE_URL` | 8000 | (default) | Databricks, requires managed env names | 8000-token roles |
| `daytona-bench` | Databricks AI Gateway | `DATABRICKS_TOKEN` | `FLEET_DATABRICKS_AI_GATEWAY_BASE_URL` | 8000 | `false` | `tracing_enabled=false` | `rlm.verbose=false` |
| `daytona-bench-40` | Databricks AI Gateway | `DATABRICKS_TOKEN` | `FLEET_DATABRICKS_AI_GATEWAY_BASE_URL` | 8000 | `false` | `tracing_enabled=false` | `rlm.max_iterations=40` |

The interactive profiles route traces to the local `fleet-rlm` experiment at `http://127.0.0.1:5001`. The managed profile uses `tracking_uri = "databricks"` and requires the Unity Catalog, table-prefix, SQL-warehouse, and database environment names listed below.

## Environment-variable policy

Only environment variables explicitly referenced by the selected policy supply secrets or endpoints. Ambient `FLEET_CONFIG_PROFILE` and `FLEET_RUN_ENVIRONMENT` selectors are ignored. Process exports win over the `.env` file for referenced names. Values are resolved once at startup and applied only after restart.

| Variable | Policy reference | Meaning |
| --- | --- | --- |
| `FLEET_DATABASE_URL` | `storage.database_url_env` | Async SQLAlchemy URL; required by managed and durable deployments |
| `FLEET_DAYTONA_API_KEY` | `daytona.api_key_env` | Daytona provider credential for every profile |
| `FLEET_OPENCODE_GO_API_KEY` | Root/Sub `api_key_env` in `daytona` / `daytona-recursive` | OpenCode Go credential |
| `FLEET_OPENCODE_GO_BASE_URL` | Root/Sub `base_url_env` in `daytona` / `daytona-recursive` | OpenCode Go endpoint |
| `DATABRICKS_TOKEN` | Root/Sub `api_key_env` in managed and benchmark profiles | Databricks AI Gateway credential |
| `FLEET_DATABRICKS_AI_GATEWAY_BASE_URL` | Root/Sub `base_url_env` in managed and benchmark profiles | Databricks AI Gateway endpoint |
| `FLEET_MLFLOW_EXPERIMENT_NAME` | `daytona-managed.mlflow.experiment_name_env` | Managed MLflow experiment |
| `FLEET_MLFLOW_TRACE_CATALOG` / `FLEET_MLFLOW_TRACE_SCHEMA` | `daytona-managed.mlflow.*_env` | Unity Catalog destination |
| `FLEET_MLFLOW_TRACE_TABLE_PREFIX` / `FLEET_MLFLOW_TRACING_SQL_WAREHOUSE_ID` | `daytona-managed.mlflow.*_env` | Trace table prefix and SQL warehouse |

The managed profile fails startup early when any referenced value is missing, via `_require_managed_profile_environment_values`. The `read_session_history` 256 KiB budget is a host constant, not a `FLEET_*` setting.

## How resolution works

`src/fleet_rlm/config.py` owns strict runtime resolution. `load_runtime_settings()` reads the TOML, validates the root document and each profile table, deep-merges `[defaults.*]` with the selected profile, flattens the merged policy into `Settings` field names, and resolves every `*_env` reference from `os.environ` then `.env`. Secrets become `SecretStr` so public dumps never expose plaintext. `ProfileEnvironmentContract` and `load_profile_environment_contracts()` expose only non-secret provider facts for diagnostics and the credentialed verifier.

`src/fleet_rlm/config_policy.py` owns the committed policy document only. `ConfigPolicyService` reads and edits non-secret TOML for the next restart. It never reads `.env` or process variables, so callers cannot use it to recover credentials. Edits are revision-checked (SHA-256 of the raw document), atomically written, and validated against every profile before saving.

## MLflow settings

The `[mlflow]` defaults keep trace export off the Turn critical path. `async_logging=true`, `trace_sampling_ratio=1.0`, and `trace_content_max_chars=10000`. `mlflow.trace_content_max_chars` bounds each readable field (prompt, reasoning, generated code, tool payloads, response). Trace content is readable by default; there is no hashing "safe" content mode, so treat the trace destination as a sensitive consumer. The benchmark profiles keep tracing disabled. See [Observability](systems--observability) for how policy drives tracing.

## Settings API

The loopback-only `/api/settings` routes read and edit non-secret policy through `ConfigPolicyService`. The editable allowlist is `_FIELDS` in `src/fleet_rlm/config_policy.py`. `set_default_profile()` writes `config.default_profile` for restart. The pi-tui `/settings` and `/profiles` commands drive the same routes. A saved policy takes effect only after Fleet restarts; running composition and active Turns are never changed in place.

## Profile matrix

`scripts/generate_profile_matrix.py` reads `config/fleet.toml` and generates `docs/reference/profile-matrix.md`, showing provider, token, recursion, and environment contract for each profile. Do not hand-edit the generated file; regenerate it with `uv run python scripts/generate_profile_matrix.py`.

## Key source files

| File | Role |
| --- | --- |
| `config/fleet.toml` | Committed runtime policy and profiles. |
| `src/fleet_rlm/config.py` | Settings model, TOML parsing, env resolution, profile contracts, `load_runtime_settings`. |
| `src/fleet_rlm/config_policy.py` | `ConfigPolicyService` read/edit and `set_default_profile`. |
| `scripts/generate_profile_matrix.py` | Profile matrix generator. |
| `docs/reference/profile-matrix.md` | Generated profile summary. |
| `docs/reference/configuration.md` | Canonical configuration prose in the source tree. |

See [Configuration system](systems--configuration) for the resolver behavior and [Persistence](systems--persistence) for how `FLEET_DATABASE_URL` reaches the database layer.
