# Configuration reference

This page enumerates the committed `config/fleet.toml`. Resolution and
editing ownership are described in [Configuration](systems--configuration).
The generated profile comparison is `docs/reference/profile-matrix.md`.

## Resolution rules

`schema_version` must be `1`. The loader selects
`config.default_profile`, deep-merges `[defaults]` with the selected
`[profiles.<name>]`, validates the complete document, and resolves only
environment names explicitly supplied by `*_env` keys. Process exports take
precedence over repository `.env` values. Ambient selectors and unlisted
variables do not change the policy.

The committed document contains one profile, `daytona-recursive`, with no
overrides. Its effective values are the `[defaults]` values below.

## `[config]`

| Key | Current value | Meaning |
| --- | --- | --- |
| `schema_version` | `1` | Policy schema gate |
| `default_profile` | `"daytona-recursive"` | Selected profile |

## `[defaults.application]`

| Key | Current value | Meaning |
| --- | --- | --- |
| `name` | `"fleet-rlm"` | Application name |

## `[defaults.runtime]`

| Key | Current value | Meaning |
| --- | --- | --- |
| `environment` | `"daytona"` | Run environment implementation |
| `live_enabled` | `true` | Allows provider-backed runtime composition |
| `turn_timeout_seconds` | `1800` | Absolute Turn budget |
| `max_active_daytona_leases` | `8` | Active Daytona lease ceiling |
| `heartbeat_seconds` | `10` | Claim heartbeat interval |
| `stale_after_seconds` | `60` | Claim staleness threshold |

## `[defaults.llm.root]` and `[defaults.llm.sub]`

| Key | Root | Sub | Meaning |
| --- | --- | --- | --- |
| `model` | `databricks-deepseek-v4-flash-0731` | same | Provider model id |
| `api_key_env` | `DATABRICKS_TOKEN` | same | Named credential variable |
| `base_url_env` | `FLEET_LLM_BASE_URL` | same | Named OpenAI-compatible endpoint variable |
| `max_tokens` | `16384` | `16384` | Provider completion cap |
| `timeout_seconds` | `300` | `90` | Per-provider request timeout |
| `temperature` | unset | `0` | Sampling temperature |
| `num_retries` | `1` | `1` | Provider retry count |
| `cache` | `false` | `false` | DSPy/LiteLLM cache switch |

Fleet constructs these roles with `dspy.LM`. Application code does not import
LiteLLM directly.

## `[defaults.rlm]`

| Key | Current value | Meaning |
| --- | --- | --- |
| `max_iters` | `12` | Root native RLM iteration budget |
| `max_llm_calls` | `32` | Root LM-call budget |
| `max_output_chars` | `6000` | Retained declared-output cap |
| `max_execution_output_chars` | `4000` | Interpreter output cap |
| `execution_timeout_s` | `300` | Execution timeout setting |
| `wrap_up_seconds` | `300` | Wrap-up allowance |
| `recursion_enabled` | `true` | Enables child RLM tools |
| `recursion_max_calls` | `4` | Reserved child calls per Turn |
| `recursion_max_prompt_chars` | `50000` | Delegated prompt character cap |
| `recursion_child_max_iters` | `8` | Native child iteration budget |
| `recursion_child_max_llm_calls` | `12` | Child LM-call budget |
| `recursion_child_max_output_chars` | `4000` | Child output cap |
| `recursion_max_parallel_children` | `5` | Batch child concurrency |
| `autonomous_memory_categories` | `[]` | Autonomous Memory Candidate categories |
| `verbose` | `true` | DSPy host logging verbosity |

Native recursion depth is fixed in code at one child level and is not a TOML
key.

## `[defaults.storage]`

| Key | Current value | Meaning |
| --- | --- | --- |
| `data_root` | `".fleet_rlm"` | Host data directory |
| `max_upload_bytes` | `10485760` | Upload byte cap |
| `max_url_bytes` | `10485760` | URL fetch byte cap |
| `max_artifact_bytes` | `10485760` | Artifact byte cap |
| `database_url_env` | `FLEET_DATABASE_URL` | Named database URL variable |

## `[defaults.daytona]`

| Key | Current value | Meaning |
| --- | --- | --- |
| `api_key_env` | `FLEET_DAYTONA_API_KEY` | Named Daytona credential variable |
| `snapshot` | `fleet-rlm-python313-v5` | Immutable Snapshot identity |
| `volume_name` | `fleet-volume` | Shared Workspace Volume |
| `volume_mount_path` | `/home/daytona/fleet` | In-Sandbox mount path |

## `[defaults.logging]`

| Key | Current value | Meaning |
| --- | --- | --- |
| `level` | `INFO` | Backend logging level |

## `[defaults.mlflow]`

| Key | Current value | Meaning |
| --- | --- | --- |
| `tracing_enabled` | `true` | MLflow tracing switch |
| `tracking_uri` | `http://127.0.0.1:5001` | Local MLflow destination |
| `experiment_name` | `fleet-rlm` | MLflow experiment |
| `expose_trace_id` | `true` | Exposes optional SSE trace metadata |
| `async_logging` | `true` | Exports traces asynchronously |
| `trace_sampling_ratio` | `1.0` | Trace sampling fraction |
| `trace_content_max_chars` | `10000` | Span content bound |

## `[defaults.posthog]`

| Key | Current value | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Analytics switch |
| `project_token_env` | `POSTHOG_PROJECT_TOKEN` | Named PostHog token variable |
| `host` | `https://eu.i.posthog.com` | Ingestion host |

Analytics remain inactive when the named token is absent.

## Loopback editing

`ConfigPolicyService` in `src/fleet_rlm/config/policy.py` exposes a closed
non-secret field inventory. `GET /api/settings` returns policy metadata and a
revision. `PATCH /api/settings` requires that revision, validates the merged
document, and atomically replaces the TOML. `require_loopback_client` blocks
remote callers. The API edits references and policy values, never secret
values; changes apply after restart.

See [Policy and settings API](api--policy-and-settings) for the transport
contract and [Profiles and policy](features--profiles-and-policy) for the
operator workflow.
