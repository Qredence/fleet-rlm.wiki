# Profiles and policy
Active contributors: Zachary BENSALEM


Profiles are named bundles of runtime settings in `config/fleet.toml` that select providers, models, recursion behavior, MLflow tracing, and the environment variables that may supply secrets and endpoints. The active profile is chosen by `[config] default_profile`; only environment variables explicitly referenced by that profile's policy are honored.

## Purpose

Fleet runs the same backend against different targets: a local BYOK provider, a Databricks AI Gateway, or benchmark harnesses. Profiles keep that switch declarative and safe. Because policy resolution is strict, the only values that reach the runtime are those the selected profile names, and ambient selector variables are ignored. This is what keeps secrets scoped and prevents a stray environment alias from redirecting a run.

## How it works

`config/fleet.toml` has a `[config]` section with `default_profile`, a `[defaults.*]` block that establishes shared defaults across scopes, and a `[profiles.*]` block with per-profile overrides. Profile values merge over the defaults. Five profiles ship: `daytona`, `daytona-recursive` (default), `daytona-managed`, `daytona-bench`, and `daytona-bench-40`.

```mermaid
flowchart TD
    TOML[config/fleet.toml] --> DEF[[defaults.* runtime / llm / rlm / storage / daytona / logging / mlflow]]
    TOML --> PROF[profiles.*]
    TOML --> CFG[config.default_profile]
    CFG --> ACTIVE[selected profile daytona-recursive]
    DEF --> MERGE[deep merge defaults + profile]
    PROF --> MERGE
    MERGE --> SETTINGS[Settings model_validate]
    SETTINGS --> ENV{explicit *_env references}
    ENV -->|named only| SECRETS[secrets + endpoints]
    SETTINGS --> COMPOSITION[Daytona composition + runtime]
    SETTINGS --> MLFLOW[MLflow tracing runtime]
```

- **Defaults scope.** `[defaults.runtime]`, `[defaults.llm.root/sub]`, `[defaults.rlm]`, `[defaults.storage]`, `[defaults.daytona]`, `[defaults.logging]`, and `[defaults.mlflow]` provide shared values such as `turn_timeout_seconds`, `max_upload_bytes`, `max_artifact_bytes`, the Daytona snapshot/volume, and `autonomous_memory_categories`.
- **Env-var policy.** Only variables explicitly referenced by policy (`api_key_env`, `base_url_env`, `database_url_env`, `experiment_name_env`, MLflow `*_env` names) may supply secrets or endpoints. Ambient `FLEET_CONFIG_PROFILE` and `FLEET_RUN_ENVIRONMENT` selectors are ignored; they do not choose the profile or environment.
- **Recursion and tracing vary by profile.** `daytona-recursive` sets `recursion_enabled = true`; `daytona-managed` routes MLflow to Databricks and requires managed-policy env vars; `daytona-bench` and `daytona-bench-40` stay traceless (and the latter raises `max_iterations` to 40).
- **Settings API.** Loopback-only `/api/settings` (GET and PATCH) reads and edits non-secret TOML policy for the next restart. It can set `default_profile` and update individual `scope.path` fields with a revision token; a newer revision returns 409 so the caller reloads before saving. It never reads `.env` or process env, so it cannot recover credentials.
- **TUI commands.** The pi-tui client exposes `/profiles` (switch the active profile through the settings policy) and `/settings` (browse and edit policy fields by scope).
- **Generated matrix.** `scripts/generate_profile_matrix.py` renders `docs/reference/profile-matrix.md` from the committed TOML, listing each profile's provider, models, max tokens, recursion, MLflow destination, and required environment names. The credentialed live verifier uses the selected row's provider env names and never hardcodes a provider credential.

## Integration points

- `src/fleet_rlm/config.py` owns strict resolution: it validates the policy structure and environment references and builds the `Settings` model and the `ProfileEnvironmentContract` (provider and managed-policy env names).
- `src/fleet_rlm/config_policy.py` owns the committed document: field definitions, revision hashing, atomic writes, and profile switching.
- The settings routes in `src/fleet_rlm/api/routes/settings.py` are loopback-only and depend on `require_loopback_client`.
- Composition reads the resolved profile to install the Daytona runtime, and `src/fleet_rlm/observability/mlflow_runtime.py` configures tracing from the same `Settings`.

## Entry points for modification

- Edit profiles or defaults in `config/fleet.toml`, then regenerate `docs/reference/profile-matrix.md` with `uv run python scripts/generate_profile_matrix.py generate`.
- Change which policy fields are editable, or add an editor kind, in `src/fleet_rlm/config_policy.py`.
- Change strict resolution or the profile contract in `src/fleet_rlm/config.py`.
- Add or change the settings routes in `src/fleet_rlm/api/routes/settings.py`.

## Key source files

| File | Role |
| --- | --- |
| `config/fleet.toml` | The committed runtime policy and profiles. |
| `src/fleet_rlm/config.py` | Strict settings resolution, profile contracts, env-reference validation. |
| `src/fleet_rlm/config_policy.py` | Editable non-secret policy service and field definitions. |
| `src/fleet_rlm/api/routes/settings.py` | Loopback-only `/api/settings` GET and PATCH. |
| `scripts/generate_profile_matrix.py` | Generates `docs/reference/profile-matrix.md`. |
| `docs/reference/profile-matrix.md` | Generated per-profile matrix (do not hand-edit). |

Related: [BYOK](features--byok), [MLflow tracing](features--mlflow-tracing), [Turn execution](features--turn-execution), and the [Configuration system](systems--configuration).
