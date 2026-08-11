# Configuration and runtime policy
Active contributors: Zachary BENSALEM

Fleet configuration is policy-first and fail-closed. The committed source is
`config/fleet.toml`; a selected
profile supplies model roles, runtime limits, Daytona settings, storage
limits, logging, and optional MLflow policy. Environment variables provide
values only when the selected policy explicitly names them.

## Resolution flow

```mermaid
flowchart LR
    T["config/fleet.toml"] --> V["strict TOML validation"]
    V --> P["config.default_profile"]
    P --> M["defaults deep-merged with profile"]
    M --> E["named env/.env values"]
    E --> S["Settings"]
    S --> B["composition and model builders"]
```

`load_runtime_settings()` never uses ambient selectors such as
`FLEET_CONFIG_PROFILE` or `FLEET_RUN_ENVIRONMENT`. It reads the configured
`default_profile`, validates the entire selected policy, resolves declared
environment names with process exports taking precedence over repository `.env`,
and constructs a typed `Settings` model. Unreferenced `FLEET_*` variables are
ignored; retired variables are rejected by app startup.

## Schema and profiles

The TOML root allows only `config`, `defaults`, and `profiles`.
`config.schema_version` must be `1`; multiple profiles require
`config.default_profile`. Unknown tables, keys, role fields, environment names,
and conflicting literal/`*_env` pairs fail validation.

The committed profiles are:

| Profile | Purpose | Provider route | Special behavior |
| --- | --- | --- | --- |
| `daytona` | Interactive product path | OpenCode Go gateway | Native Daytona, MLflow local server, recursion off |
| `daytona-recursive` | Default interactive path | OpenCode Go gateway | Enables bounded native child RLM calls |
| `daytona-managed` | Managed deployment | Databricks AI Gateway | Requires Lakebase URL and managed MLflow references |
| `daytona-bench` | Oolong/benchmark tooling | Databricks AI Gateway | Cache and MLflow disabled |
| `daytona-bench-40` | Longer benchmark tooling | Databricks AI Gateway | Cache and MLflow disabled, 40 root iterations |

Every committed profile uses `deepseek-v4-flash` for Root and Sub roles.
Interactive roles use `FLEET_OPENCODE_GO_API_KEY` and
`FLEET_OPENCODE_GO_BASE_URL`; managed and benchmark roles use
`DATABRICKS_TOKEN` and `FLEET_DATABRICKS_AI_GATEWAY_BASE_URL`. Daytona always
uses the policy's `FLEET_DAYTONA_API_KEY` reference.

## Policy groups

| TOML group | Representative keys | Runtime effect |
| --- | --- | --- |
| `[runtime]` | `environment`, `live_enabled`, `turn_timeout_seconds`, `heartbeat_seconds`, `stale_after_seconds` | Product profile and Run liveness |
| `[llm.root]`, `[llm.sub]` | `model`, `model_provider_service`, `api_key_env`, `base_url_env`, `max_tokens`, `temperature`, `cache`, `num_retries` | Explicit Root/Sub model roles |
| `[rlm]` | iteration/call/output limits, execution timeout, recursion bounds, verbose | Native RLM and child budgets |
| `[storage]` | `data_root`, upload/URL/Artifact byte limits, `database_url_env` | Local bytes and database reference |
| `[daytona]` | API-key env, immutable Snapshot, organization, Volume name/mount | Provider resources |
| `[logging]` | `level` | Fleet and DSPy logger levels |
| `[mlflow]` | enablement, destination, sampling, content bound, async export | Opt-in engineering observability |

Important default limits are 1,800 seconds per Turn, at most 8 active Daytona
leases, 10-second heartbeats with a 60-second stale threshold, 20 root
iterations, 50 root LM calls, 10,000 output characters, 4,000 execution-output
characters, and a 120-second interpreter execution timeout. The stale threshold
must be at least three times the heartbeat interval. Recursive children default
to disabled, four calls, a 50,000-character prompt bound, eight iterations,
12 LM calls, and 4,000 output characters.

## Secrets and policy editing

`SecretStr` protects resolved Daytona and LM key values in `Settings` dumps.
The configuration loader returns only non-secret environment names in profile
contracts. The loopback-only Settings API uses
`ConfigPolicyService` to edit non-secret TOML values, preserves comments with
TOMLKit, validates every profile before writing, and uses a SHA-256 revision
for optimistic concurrency. Updates apply on the next restart; the service
never reads `.env` or process environment values and never reports
`environment_overridden = true`.

`runtime.live_enabled` is the repository-wide fail-closed switch for explicitly
invoked credentialed scripts. It does not itself launch a live command; the
operator must still invoke the verifier, benchmark, or optimization script.

## MLflow policy

The committed defaults enable tracing, expose trace IDs, use asynchronous
logging, sample at `1.0`, and bound readable trace content at 10,000
characters. `daytona` and `daytona-recursive` override the destination to
`http://127.0.0.1:5001` and experiment `fleet-rlm`. `daytona-managed` uses
`databricks` and declares environment references for the experiment, Unity
Catalog trace location, and SQL warehouse. Benchmark profiles explicitly
disable tracing.

## Source map

| Concern | Full path |
| --- | --- |
| Typed settings and policy resolver | `src/fleet_rlm/config.py` |
| Loopback policy editor | `src/fleet_rlm/config_policy.py` |
| Committed policy | `config/fleet.toml` |
| Policy tests | `tests/unit/backend/test_config.py` and `tests/unit/backend/test_config_policy.py` |

See [Profiles and policy](features--profiles-and-policy),
[Configuration reference](reference--configuration), and
[Composition](systems--composition).
