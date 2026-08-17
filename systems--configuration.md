# Configuration

Active contributors: Zachary BENSALEM

## Purpose

`src/fleet_rlm/config.py` and `src/fleet_rlm/config_policy.py` define how Fleet
resolves runtime policy. Production settings come from exactly one required
TOML profile selected by `config/fleet.toml`; only the environment variables
explicitly *named* by that policy supply secrets or endpoints. Ambient
`FLEET_*` variables, unprefixed `DATABASE_URL`, and selector aliases such as
`FLEET_CONFIG_PROFILE` or `FLEET_RUN_ENVIRONMENT` never override TOML.
The loopback-only `/api/settings` routes edit only non-secret policy fields
for the next restart.

## Directory layout

```
src/fleet_rlm/
├── config.py          # Settings, ProfileEnvironmentContract, TOML resolution
├── config_policy.py   # Loopback policy editor over config/fleet.toml
└── api/routes/
    └── settings.py    # Loopback-only GET/PATCH /api/settings
config/
└── fleet.toml         # Committed policy: defaults + five profiles
```

## Key abstractions

| Type / function | File | Description |
|---|---|---|
| `Settings` | `src/fleet_rlm/config.py` | Fully resolved finishes; secrets in `SecretStr` fields |
| `LLMRoleSettings` / `LLMRoleBundle` | `config.py` | Non-secret Root/Sub role settings (`api_key_env` validated uppercase ENV name) |
| `ProfileEnvironmentContract` | `config.py` | Non-secret provider/profile facts used by doctor and the live verifier |
| `load_runtime_settings()` | `config.py` | Resolve the TOML-selected profile into `Settings` |
| `require_live_execution()` | `config.py` | Resolver plus the `runtime.live_enabled` fail-closed switch |
| `active_profile_contract()` | `config.py` | Non-secret contract for the selected profile; never reads ambient env |
| `ConfigPolicyService` | `src/fleet_rlm/config_policy.py` | Reads/writes only the committed TOML via tomlkit; never reads `.env` |
| `PolicyField` / `_FIELDS` | `config_policy.py` | Closed list of editable non-secret fields with editor kinds |
| `require_loopback_client` | `src/fleet_rlm/api/dependencies.py` | FastAPI guard rejecting non-loopback callers |

## How it works

Resolution order in `load_runtime_settings()`:

1. Read `config/fleet.toml` (hardcoded `_CONFIG_PATH`), require
   `config.schema_version = 1` and exactly the root tables `config`,
   `defaults`, `profiles`.
2. Pick the profile: `config.default_profile` if set, else the single profile
   when only one exists, else `FleetConfigurationError`.
3. Deep-merge `defaults` with the selected profile, validate the policy table
   shape, and flatten section values into `Settings` field names.
4. Resolve only named references: for each `*_env` value, read
   `os.environ[name]`, falling back to `.env` (via `dotenv_values`), stripping
   whitespace. `database_url`, `daytona_api_key`, `posthog_project_token`, and
   the `mlflow_*_env` endpoints resolve the same way. References must match
   `^[A-Z][A-Z0-9_]*$`.
5. For `daytona-managed`, every reference (database URL, Daytona key, LLM key
   and base URL envs, plus five `FLEET_MLFLOW_*` envs) must have a value or
   resolution fails closed.
6. Cross-validate (`run_stale_after_seconds >= 3 * run_heartbeat_seconds`,
   snapshot name, PostHog host URL, autonomous memory categories).

Shipped profiles (actual `config/fleet.toml` as read):

| Profile | Default | Notes |
|---|---|---|
| `daytona` | no | Daytona sandbox; `deepseek-v4-flash-0731` root/sub, 16000 max_tokens, cache disabled, local MLflow tracking `http://127.0.0.1:5001` |
| `daytona-recursive` | **yes** | Same models and MLflow, `recursion_enabled = true` on top of the global RLM defaults |
| `daytona-managed` | no | Managed Lakebase/MLflow; `tracking_uri = "databricks"`, 8000 max_tokens, named envs for experiment/catalog/schema/table/warehouse |
| `daytona-bench` | no | Benchmark "Prime Oolong" mechanics profile, `deepseek-v4-flash`, tracing and PostHog disabled, `rlm.verbose = false` |
| `daytona-bench-40` | no | Same bench profile with `rlm.max_iters = 40` |

The `defaults` block holds shared application/runtime/rlm/storage/daytona/
logging/mlflow/posthog policy (turn timeout 1800 s, 20 max iters, 8 Daytona
leases, `FLEET_DATABASE_URL` env name, snapshot `fleet-rlm-python313-v5`,
`FLEET_DAYTONA_API_KEY` env name, tracing on by default). Precedence is
`process env > .env > TOML defaults`, but only for names the TOML explicitly
declares.

Loopback policy editor: `ConfigPolicyService` loads the committed document
tomlkit-roundtripped so comments survive, whitelists the `_FIELDS` paths
(non-secret fields like `application.name`, `llm.root.model`,
`rlm.max_iters`, `mlflow.tracing_enabled`), re-runs the same
`_validate_policy_table`/flatten checks on the mutated document, and rejects
conflicting revisions (`PolicyConflictError`) and unsafe edits
(`PolicyAccessError`). `api/routes/settings.py` exposes it under
`Depends(require_loopback_client)`, so only clients on the same host can use
it; edited values apply on the next process restart. No route ever returns a
secret value.

```mermaid
graph TD
  TOML[config/fleet.toml] --> Profiles[defaults + selected profile]
  Profiles --> Merge[_deep_merge + _flatten_policy]
  Merge --> Refs{Named env refs}
  Env[os.environ] --> Refs
  Dotenv[.env file] --> Refs
  Refs --> Settings
  Settings --> Active[active_profile + Settings]
  Settings --> Doctor[require_live_execution / redacted summary]
  PolicySvc[ConfigPolicyService] -->|tomlkit roundtrip| TOML
  SettingsRoute["/api/settings (loopback)"] --> PolicySvc
```

## Integration points

- [Composition](systems--composition) calls `load_runtime_settings()` from the
  lifespan and requires `ensure_database_compatible` on the resolved
  `database_url`.
- `src/fleet_rlm/rlm/lm_factory.py` resolves the named
  `api_key_env` / `base_url_env` references into `dspy.LM` clients; LLM
  access happens only through DSPy (see [RLM runtime](rlm-runtime/index.md)).
- `src/fleet_rlm/observability/` reads the `mlflow_*` and `posthog_*` policy
  blocks for tracing and analytics toggles (see
  [Observability](systems--observability)).
- `scripts/generate_profile_matrix.py` produces the checked-in
  `docs/reference/profile-matrix.md` from the TOML; it matches the file above.
- `ProfileEnvironmentContract` names the exact env vars the operator must
  export before `fleet cli` or the live verifier; `fleet doctor daytona`
  consumes the contract rather than hardcoding provider names.

## Entry points for modification

- New runtime knob: add the TOML field under `defaults` (and any profile
  overrides), the `Settings` field, `_flatten_policy` mapping, and a
  `PolicyField` entry if it should be loopback-editable.
- New secret endpoint name: declare `*_env` in the profile; never pass raw
  values into `Settings`.
- New env-var naming convention: update `_ENVIRONMENT_NAME` in `config.py`
  (`api_key_env` must stay an uppercase name).
- Policy API behavior: `config_policy.py` whitelist and the
  `api/routes/settings.py` handlers (loopback guard stays).

## Key source files

| File | Role |
|---|---|
| `src/fleet_rlm/config.py` | Settings model, TOML resolution, env-name validation |
| `src/fleet_rlm/config_policy.py` | Loopback policy editor and closed field whitelist |
| `config/fleet.toml` | Shipped defaults and the five profiles (default `daytona-recursive`) |
| `src/fleet_rlm/api/routes/settings.py` | Loopback-only GET/PATCH `/api/settings` |
| `docs/reference/profile-matrix.md` | Generated matrix of profile env names |

Cross-references: [api/policy-and-settings](api--policy-and-settings) for
the HTTP surface, [reference/configuration](reference--configuration) for
the field-by-field reference, and [features/profiles-and-policy](features--profiles-and-policy)
for the operator narrative.
