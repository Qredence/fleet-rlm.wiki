# Configuration
Active contributors: Zachary BENSALEM


Runtime policy lives in `config/fleet.toml`. A strict resolver in `src/fleet_rlm/config.py` turns the selected profile and its explicitly referenced environment variables into typed `Settings`; a separate non-secret editor in `src/fleet_rlm/config_policy.py` lets the loopback-only settings API change policy for the next restart.

## Purpose

Configuration separates the committed TOML policy from runtime values. Secrets and endpoints are never hard-coded in TOML: each policy field that needs an external value names an uppercase environment variable, and `load_runtime_settings()` resolves only those references from the process environment or `.env`. Ambient `FLEET_CONFIG_PROFILE` and `FLEET_RUN_ENVIRONMENT` selectors are deliberately ignored, so the committed `[config] default_profile` is authoritative. This keeps stale deployment overrides from leaking into the resolved policy.

## Directory layout

```
config/fleet.toml            # policy document: [config], [defaults.*], [profiles.*]
src/fleet_rlm/config.py      # Settings model, TOML parsing, profile contract, load_runtime_settings
src/fleet_rlm/config_policy.py # ConfigPolicyService: read + atomic non-secret edits for restart
scripts/generate_profile_matrix.py # generates docs/reference/profile-matrix.md
docs/reference/profile-matrix.md   # generated profile summary
```

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| Settings model | `src/fleet_rlm/config.py` | Pydantic model with every resolved field, `SecretStr` secrets, and role getters. |
| Policy parser | `src/fleet_rlm/config.py` | `_policy_document_from_mapping`, `_validate_policy_table`, `_deep_merge`, `_flatten_policy`. |
| Profile contract | `src/fleet_rlm/config.py` | `ProfileEnvironmentContract` and `load_profile_environment_contracts`. |
| Runtime loader | `src/fleet_rlm/config.py` | `load_runtime_settings()` resolves the active profile and referenced env vars. |
| Policy service | `src/fleet_rlm/config_policy.py` | `ConfigPolicyService.read/update/set_default_profile` with revision conflicts and atomic writes. |
| Profile matrix | `scripts/generate_profile_matrix.py` | Regenerates `docs/reference/profile-matrix.md` from TOML. |

## How it works

```mermaid
flowchart TD
    TOML[config/fleet.toml] --> PARSE[parse + validate structure]
    PARSE --> MERGE[deep-merge defaults with selected profile]
    MERGE --> FLAT[flatten to Settings field names]
    FLAT --> RESOLVE[resolve env references from os.environ / .env]
    RESOLVE --> SETTINGS[typed Settings]
    SETTINGS --> ROLE[root_lm / sub_lm role bundles]
    TOML --> EDITOR[ConfigPolicyService]
    EDITOR -->|read / update / set_default_profile| ATOMIC[atomic no-replace write]
    SETTINGS --> CONTRACT[ProfileEnvironmentContract for diagnostics]
```

`load_runtime_settings()` reads `config/fleet.toml`, validates the root document and each profile table, deep-merges `[defaults.*]` with the selected profile, flattens the merged policy into `Settings` fields, and resolves every `*_env` reference (database, daytona API key, LLM base URLs, MLflow fields). `_require_managed_profile_environment_values` fails early for the `daytona-managed` profile when its explicit Lakebase/MLflow values are missing. `ProfileEnvironmentContract` exposes only non-secret provider facts for operator diagnostics and the credentialed verifier.

## Integration points

- The TOML default profile is `daytona-recursive`; `config/fleet.toml` `[config] schema_version=1` and `default_profile` select it.
- `Settings` feeds the model builders, the run-state liveness settings, the Daytona resources, and the MLflow runtime. `config_policy.py` `_FIELDS` is the editable allowlist surfaced by the loopback-only `/api/settings` routes.
- `scripts/generate_profile_matrix.py` generates `docs/reference/profile-matrix.md`; do not hand-edit that file, regenerate it.
- Only env vars explicitly referenced by the selected policy supply secrets or endpoints. The local BYOK API uses one deterministic process-local User/Workspace and accepts no Authorization or synthetic identity headers.

## Entry points for modification

- Change defaults or a profile by editing `config/fleet.toml` directly, then regenerate the matrix with `uv run python scripts/generate_profile_matrix.py`.
- Add a settings field by extending the `Settings` model in `src/fleet_rlm/config.py` and its mapping in `_TABLE_KEYS`/`_flatten_policy`.
- Add an editable field to the policy by appending a `PolicyField` in `src/fleet_rlm/config_policy.py` `_FIELDS`.
- Change the loopback-only settings routes (they call `ConfigPolicyService`) and run `make api-sync`/`make api-check` if the HTTP contract changes.

## Key source files

| File | Role |
| --- | --- |
| `config/fleet.toml` | Committed runtime policy and profiles. |
| `src/fleet_rlm/config.py` | Settings model, TOML parsing, env resolution, profile contract. |
| `src/fleet_rlm/config_policy.py` | Non-secret policy read/edit service for restart. |
| `scripts/generate_profile_matrix.py` | Profile matrix generator. |
| `docs/reference/profile-matrix.md` | Generated profile summary. |

See [Composition](systems--composition) for how settings are consumed at startup, and [MLflow tracing](features--mlflow-tracing) for how the `[mlflow]` policy drives observability.
