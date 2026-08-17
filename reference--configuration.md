# Configuration

This page enumerates every section and key of the committed policy file
`config/fleet.toml` as it currently exists, plus the environment variables it
names and the subset editable through the loopback settings API. The resolution
model, fail-closed rules, and ownership belong to
[systems/configuration](systems--configuration); the durable docs mirror
lives at `docs/reference/configuration.md` (generated matrix at
`docs/reference/profile-matrix.md`).

Note: `config/fleet.toml` was recently edited. All four LLM-bearing profile
families now point Root and Sub roles at the Databricks AI Gateway
(`api_key_env = "DATABRICKS_TOKEN"`,
`base_url_env = "FLEET_DATABRICKS_AI_GATEWAY_BASE_URL"`); the older
`docs/reference/configuration.md` still names `FLEET_OPENCODE_GO_*` variables
for the `daytona` / `daytona-recursive` families and lags the committed file.
The tables below describe the TOML exactly as read.

## Resolution rules in one paragraph

`config.schema_version` must be `1`; the only allowed root tables are `config`,
`defaults`, and `profiles`. The profile comes from
`[config] default_profile` (or the single profile when only one exists).
`[defaults]` deep-merges into the selected `[profiles.<name>]`. Only env vars
explicitly named by an `*_env` key are read (`os.environ` first, repo `.env`
second); ambient `FLEET_*` selectors are ignored. See
[features/profiles-and-policy](features--profiles-and-policy) for the
operator narrative.

## [config]

| Key | Type | Current value | Meaning |
|---|---|---|---|
| `schema_version` | int | `1` | Policy schema gate; anything else fails startup |
| `default_profile` | str | `"daytona-recursive"` | Profile selected at startup |

## [defaults.application]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `name` | str | `"fleet-rlm"` | Application identity surfaced in settings and docs |

## [defaults.runtime]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `environment` | str | (profile sets it) | Canonical Run Environment; only `"daytona"` ships |
| `live_enabled` | bool | `true` | Fail-closed switch for explicit live commands; `false` refuses to build provider/Daytona clients |
| `turn_timeout_seconds` | int | `1800` | Wall-clock cap per Turn |
| `max_active_daytona_leases` | int | `8` | Concurrent Sandbox Lease ceiling |
| `heartbeat_seconds` | int | `10` | Run claim heartbeat interval |
| `stale_after_seconds` | int | `60` | Claim staleness threshold; must be at least 3x heartbeat |

## [defaults.llm.root] and [defaults.llm.sub]

Flat LLM profile fields. Root is the top-level RLM LM; Sub is the semantic
sub-LM. Both default blocks here set only the shared gateway policy.

| Key | Type | Default / profile value | Meaning |
|---|---|---|---|
| `model` | str | `deepseek-v4-flash-0731` (bench: `deepseek-v4-flash`) | Provider model id |
| `model_provider_service` | str | `"uscentral.default.zencode-oai"` | Gateway-side provider-service routing hint |
| `api_key_env` | str (UPPER_SNAKE name) | `DATABRICKS_TOKEN` | Env var holding the LM credential |
| `base_url_env` | str | `FLEET_DATABRICKS_AI_GATEWAY_BASE_URL` | Env var holding the gateway endpoint |
| `base_url` | str | unset | Literal endpoint alternative to `base_url_env` |
| `max_tokens` | int | 16000 (managed/bench: 8000) | Completion token budget |
| `temperature` | float | Sub only: `0` | Sampling temperature |
| `cache` | bool | `false` in all profiles | DSPy/LiteLLM cache; disabled because streaming retries re-enter identical prompts and a hit yields zero deltas |
| `num_retries` | int | unset (SDK default) | Request retries |
| `reasoning_effort` | str | `"low"` (interactive/managed) | Reasoning effort hint for capable models |

## [defaults.rlm]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `max_iters` | int | `20` | DSPy RLM iteration budget end to end (bench-40: `40`) |
| `max_llm_calls` | int | `50` | Total LM call budget shared across the recursion tree |
| `max_output_chars` | int | `10000` | Final answer character cap |
| `max_execution_output_chars` | int | `4000` | Bound on interpreter output fed back to the LM |
| `execution_timeout_s` | int | `120` | Per-execution sandbox timeout |
| `recursion_enabled` | bool | `true` | Master switch for child RLM delegation (also set explicitly by `daytona-recursive`) |
| `recursion_max_calls` | int | `4` | Child RLM invocations per Turn |
| `recursion_max_prompt_chars` | int | `50000` | Bound on child prompt payloads |
| `recursion_child_max_iters` | int | `8` | Per-child iteration budget |
| `recursion_child_max_llm_calls` | int | `12` | Per-child LM call budget (reserved under a lock) |
| `recursion_child_max_output_chars` | int | `4000` | Per-child output cap |
| `recursion_max_parallel_children` | int | `5` | Upper bound for `rlm_query_batched` ordered children |
| `autonomous_memory_categories` | list[str] | `[]` | Root-only Memory Candidate category allowlist; empty disables autonomous proposals |
| `verbose` | bool | `true` | DSPy host-logger verbosity (`false` in bench profiles; live SSE stays the operator surface) |

## [defaults.storage]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `data_root` | str | `".fleet_rlm"` | Host data root (logs, managed blobs) |
| `max_upload_bytes` | int | `10485760` (10 MiB) | Upload and workspace-file cap |
| `max_url_bytes` | int | `10485760` | Fetched public URL source cap |
| `max_artifact_bytes` | int | `10485760` | Artifact body cap |
| `database_url_env` | str | `FLEET_DATABASE_URL` | Env var naming the SQLAlchemy database URL |

## [defaults.daytona]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `api_key_env` | str | `FLEET_DAYTONA_API_KEY` | Env var holding the Daytona credential |
| `snapshot` | str | `fleet-rlm-python313-v5` | Daytona Snapshot image |
| `volume_name` | str | `fleet-volume` | Shared Workspace Volume |
| `volume_mount_path` | str | `/home/daytona/fleet` | Volume mount path inside the Sandbox |
| `org_id` | str | unset (policy-editable) | Optional Daytona organization scope |

## [defaults.logging]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `level` | str | `"INFO"` | Fleet/DSPy logger level |

## [defaults.mlflow]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `tracing_enabled` | bool | `true` | Fail-soft MLflow DSPy tracing master switch (bench profiles override to `false`) |
| `expose_trace_id` | bool | `true` | Allow optional `traceId` on SSE `messageMetadata` |
| `async_logging` | bool | `true` | Keep trace export off the Turn critical path |
| `trace_sampling_ratio` | float | `1.0` | Fraction of Turns exported; explicit so `MLFLOW_TRACE_SAMPLING_RATIO` cannot override it |
| `trace_content_max_chars` | int | `10000` | Bound on span content |
| `tracking_uri` | str | profile-set | `http://127.0.0.1:5001` local, `"databricks"` managed |
| `experiment_name` / `experiment_name_env` | str | profile-set; managed uses `FLEET_MLFLOW_EXPERIMENT_NAME` | MLflow experiment |
| `trace_catalog_env` / `trace_schema_env` / `trace_table_prefix_env` / `tracing_sql_warehouse_id_env` | str | managed only: `FLEET_MLFLOW_TRACE_CATALOG`, `FLEET_MLFLOW_TRACE_SCHEMA`, `FLEET_MLFLOW_TRACE_TABLE_PREFIX`, `FLEET_MLFLOW_TRACING_SQL_WAREHOUSE_ID` | Managed trace destinations; all required under `daytona-managed` |

## [defaults.posthog]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `enabled` | bool | `true` | PostHog product analytics; disabled in bench profiles |
| `project_token_env` | str | `POSTHOG_PROJECT_TOKEN` | Env var for the project token; analytics stay silently off when absent and never block startup |
| `host` | str | `https://eu.i.posthog.com` | Ingestion endpoint (project 15008, EU region) |

## Profiles

All five profiles set `runtime.environment = "daytona"`. Differences from
`[defaults]`:

| Profile | Model | max_tokens | MLflow | PostHog | RLM / other |
|---|---|---|---|---|---|
| `daytona` | `deepseek-v4-flash-0731` root+sub | 16000 | local `http://127.0.0.1:5001`, experiment `fleet-rlm` | on (defaults) | `reasoning_effort = "low"`, `cache = false`, sub `temperature = 0` |
| `daytona-recursive` (default) | same as `daytona` | 16000 | same | on | adds explicit `rlm.recursion_enabled = true` |
| `daytona-managed` | same | 8000 | `tracking_uri = "databricks"`, five `FLEET_MLFLOW_*` env refs required | on | Managed Lakebase/MLflow; fails closed if any named env is missing |
| `daytona-bench` | `deepseek-v4-flash` | 8000 | `tracing_enabled = false` | `enabled = false` | `rlm.verbose = false`, `cache = false` (shared context window) |
| `daytona-bench-40` | `deepseek-v4-flash` | 8000 | `tracing_enabled = false` | `enabled = false` | `rlm.max_iters = 40` |

Env vars named across all profiles: `FLEET_DATABASE_URL`,
`FLEET_DAYTONA_API_KEY`, `DATABRICKS_TOKEN`,
`FLEET_DATABRICKS_AI_GATEWAY_BASE_URL`, `FLEET_MLFLOW_EXPERIMENT_NAME`,
`FLEET_MLFLOW_TRACE_CATALOG`, `FLEET_MLFLOW_TRACE_SCHEMA`,
`FLEET_MLFLOW_TRACE_TABLE_PREFIX`, `FLEET_MLFLOW_TRACING_SQL_WAREHOUSE_ID`
(managed only), `POSTHOG_PROJECT_TOKEN`.

## Loopback-editable subset

`src/fleet_rlm/config_policy.py` defines the closed `_FIELDS` whitelist of
non-secret paths, and `src/fleet_rlm/api/routes/settings.py` exposes
`GET`/`PATCH /api/settings` behind `require_loopback_client`, so only
same-host clients can edit. Changes apply on the next process restart; patched
revision conflicts return `409`. Editable paths:

| Scope | Paths |
|---|---|
| Application | `application.name` |
| Runtime | `runtime.environment` (single choice `daytona`), `runtime.live_enabled`, `runtime.turn_timeout_seconds`, `runtime.max_active_daytona_leases`, `runtime.heartbeat_seconds`, `runtime.stale_after_seconds` |
| Root/Sub LLM | `model`, `model_provider_service`, `api_key_env`, `base_url`, `base_url_env`, `max_tokens`, `temperature`, `cache`, `num_retries`, `reasoning_effort` (each role) |
| RLM | all `rlm.*` bounds listed above, `recursion_*`, `autonomous_memory_categories`, `verbose` |
| Storage | `data_root`, `max_upload_bytes`, `max_url_bytes`, `max_artifact_bytes`, `database_url_env` |
| Daytona | `api_key_env`, `snapshot`, `org_id`, `volume_name`, `volume_mount_path` |
| Logging / MLflow / PostHog | `logging.level`; MLflow toggles (tracing, async logging, sampling, trace exposure); PostHog enable and host |

Secret *values* are never readable or writable; the editor only stores
`*_env` names. `PATCH` also supports changing `default_profile` itself (the
TUI `/profiles` command uses this).

See also: [systems/configuration](systems--configuration) for resolution
internals and [api/policy-and-settings](api--policy-and-settings) for the
HTTP contract.
