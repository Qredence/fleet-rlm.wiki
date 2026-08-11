# Configuration reference

Active contributors: Zachary BENSALEM

The authoritative policy is
`config/fleet.toml`.
`[config].default_profile` selects one profile; defaults are deep-merged with
that profile. Only environment names written in the selected policy are read.
Process exports win over `.env`, and ambient selectors or unreferenced
`FLEET_*` values are ignored.

## Profiles and environment matrix

| Profile | Root/Sub models | Provider environment names | Other required references |
| --- | --- | --- | --- |
| `daytona` | `deepseek-v4-flash` / `deepseek-v4-flash` | `FLEET_DAYTONA_API_KEY`, `FLEET_OPENCODE_GO_API_KEY`, `FLEET_OPENCODE_GO_BASE_URL` | `FLEET_DATABASE_URL` when SQL persistence is configured; local MLflow uses fixed URI/experiment |
| `daytona-recursive` | `deepseek-v4-flash` / `deepseek-v4-flash` | Same OpenCode Go names | Enables bounded `rlm_query`; default profile |
| `daytona-managed` | `deepseek-v4-flash` / `deepseek-v4-flash` | `FLEET_DAYTONA_API_KEY`, `DATABRICKS_TOKEN`, `FLEET_DATABRICKS_AI_GATEWAY_BASE_URL` | `FLEET_DATABASE_URL`, `FLEET_MLFLOW_EXPERIMENT_NAME`, `FLEET_MLFLOW_TRACE_CATALOG`, `FLEET_MLFLOW_TRACE_SCHEMA`, `FLEET_MLFLOW_TRACE_TABLE_PREFIX`, `FLEET_MLFLOW_TRACING_SQL_WAREHOUSE_ID` |
| `daytona-bench` | `deepseek-v4-flash` / `deepseek-v4-flash` | `FLEET_DAYTONA_API_KEY`, `DATABRICKS_TOKEN`, `FLEET_DATABRICKS_AI_GATEWAY_BASE_URL` | Benchmark-specific database; MLflow disabled |
| `daytona-bench-40` | `deepseek-v4-flash` / `deepseek-v4-flash` | Same Databricks names | 40 root iterations; MLflow disabled |

The inherited model provider service is
`uscentral.default.zencode-oai`. Interactive roles cap both model roles at
16,000 tokens and disable caching; managed/benchmark roles cap both at 8,000
tokens. The immutable Daytona Snapshot default is
`fleet-rlm-python313-v5`.

## Policy keys

| Section | Keys |
| --- | --- |
| `application` | `name` |
| `runtime` | `environment`, `live_enabled`, `turn_timeout_seconds`, `max_active_daytona_leases`, `heartbeat_seconds`, `stale_after_seconds` |
| `llm.<root|sub>` | `model`, `model_provider_service`, `api_key_env`, `base_url` or `base_url_env`, `max_tokens`, `temperature`, `reasoning_effort`, `cache`, `num_retries` |
| `rlm` | `max_iterations`, `max_llm_calls`, `max_output_chars`, `max_execution_output_chars`, `execution_timeout_s`, recursion limits, `autonomous_memory_categories`, `verbose` |
| `storage` | `data_root`, `max_upload_bytes`, `max_url_bytes`, `max_artifact_bytes`, `database_url_env` |
| `daytona` | `api_key_env`, `snapshot`, `org_id`, `volume_name`, `volume_mount_path` |
| `logging` | `level` |
| `mlflow` | `tracing_enabled`, `experiment_name`/`experiment_name_env`, `tracking_uri`, `expose_trace_id`, `async_logging`, `trace_sampling_ratio`, `trace_content_max_chars`, trace location values or env references |

## Default limits

| Setting | Default |
| --- | ---: |
| Turn timeout | 1,800 seconds |
| Active Daytona leases | 8 |
| Run heartbeat / stale threshold | 10 / 60 seconds |
| Root iterations / LM calls | 20 / 50 |
| Root output / execution output | 10,000 / 4,000 characters |
| Interpreter execution timeout | 120 seconds |
| Upload, URL source, Artifact bytes | 10 MiB each |
| Recursive calls / prompt bound | 4 / 50,000 characters |
| Recursive child iterations / LM calls / output | 8 / 12 / 4,000 characters |
| MLflow readable field bound | 10,000 characters |

`run_stale_after_seconds` must be at least three times
`run_heartbeat_seconds`. Autonomous Memory Candidate categories default to an
empty tuple, which disables proposals.

## MLflow references

The default MLflow policy enables tracing, exposes trace IDs, exports
asynchronously, samples at `1.0`, and bounds readable content at 10,000
characters. Local interactive profiles use:

```toml
[profiles.daytona.mlflow]
tracing_enabled = true
tracking_uri = "http://127.0.0.1:5001"
experiment_name = "fleet-rlm"
```

Managed profiles use `tracking_uri = "databricks"` and the six
`FLEET_MLFLOW_*` names in the matrix. Benchmark profiles override
`tracing_enabled = false`.

## Editing and validation

The loopback Settings API edits only allowlisted non-secret TOML fields. It
uses a SHA-256 revision, validates all profiles, preserves comments, writes
atomically, and takes effect after restart. It cannot edit autonomous Memory
categories through the settings field list and never resolves secret values.

```bash
uv run python scripts/db_init.py
uv run alembic check
make check
```

## Source map

| Concern | Full path |
| --- | --- |
| Policy file | `config/fleet.toml` |
| Resolver and profile contracts | `src/fleet_rlm/config.py` |
| Editable policy service | `src/fleet_rlm/config_policy.py` |
| Configuration tests | `tests/unit/backend/test_config.py` |
| Policy editor tests | `tests/unit/backend/test_config_policy.py` |

See [Configuration system](systems--configuration) and
[Profiles and policy](features--profiles-and-policy).
