# Configuration
Active contributors: Zachary BENSALEM, Zochory


## Purpose

`src/fleet_rlm/config/loader.py`, `src/fleet_rlm/config/settings.py`, and
`src/fleet_rlm/config/policy.py` define Fleet's runtime-policy boundary.
Production settings come from the required `config/fleet.toml` document. Only
environment variables named by that document provide credentials or endpoints.
The loopback-only settings API edits non-secret policy for the next restart.

## Directory layout

```text
src/fleet_rlm/config/
├── __init__.py
├── loader.py      # TOML parsing, profile selection, env-reference resolution
├── settings.py    # typed Settings model and field-policy inventory
└── policy.py      # revision-checked, atomic non-secret TOML editing

config/
└── fleet.toml     # committed runtime policy
```

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `Settings` | `src/fleet_rlm/config/settings.py` | Fully resolved typed settings; secret values use `SecretStr`. |
| `LLMRoleSettings` | `src/fleet_rlm/config/settings.py` | Root or Sub model configuration, including named credential and endpoint variables. |
| `FleetFieldPolicy` | `src/fleet_rlm/config/settings.py` | Schema metadata used to derive supported TOML keys and editor fields. |
| `ProfileEnvironmentContract` | `src/fleet_rlm/config/loader.py` | Non-secret provider facts used by diagnostics and live verification. |
| `load_runtime_settings()` | `src/fleet_rlm/config/loader.py` | Reads the policy, resolves named variables, and returns `Settings`. |
| `require_live_execution()` | `src/fleet_rlm/config/loader.py` | Applies the `runtime.live_enabled` fail-closed gate. |
| `ConfigPolicyService` | `src/fleet_rlm/config/policy.py` | Reads and atomically edits the fixed TOML policy path. |
| `require_loopback_client` | `src/fleet_rlm/api/dependencies.py` | Rejects settings edits from non-loopback clients. |

## How it works

`load_runtime_settings()` follows one fixed sequence:

1. Read `config/fleet.toml` and require `schema_version = 1` plus the root
   tables `config`, `defaults`, and `profiles`.
2. Select `config.default_profile`. If it is absent, selection is allowed only
   when exactly one profile exists.
3. Deep-merge `[defaults]` with the selected `[profiles.<name>]` table and
   validate the complete shape against the field inventory in
   `src/fleet_rlm/config/settings.py`.
4. Resolve only `*_env` references. Process exports take precedence over values
   loaded from `.env`; unrelated ambient variables are ignored. Environment
   names must match the uppercase policy.
5. Construct `Settings`, attach the selected profile name, and keep resolved
   secrets in `SecretStr` fields.

The committed policy has one profile, `daytona-recursive`. Its profile table is
empty, so the effective policy is the `[defaults]` table: Daytona runtime,
Databricks OpenAI-compatible Root and Sub roles, recursive child RLMs, local
MLflow tracing, and PostHog analytics when its token is available. The current
values are authoritative in `config/fleet.toml`; the generated comparison is
`docs/reference/profile-matrix.md`.

The live switch is a policy field, not a provider selector. Explicit
credentialed commands still require an operator action such as `FLEET_LIVE=1`
where the command or test lane defines that gate. `require_live_execution()`
also refuses to construct live settings when the selected policy sets
`runtime.live_enabled = false`.

The loopback policy editor reads the TOML with `tomlkit`, exposes a closed
field inventory derived from `FleetFieldPolicy`, and checks the raw-file SHA-256
revision before applying changes. It validates the complete merged document and
writes one replacement file, or none. It never reads `.env` values and never
returns secret values. Changes affect a new process after restart.

```mermaid
graph TD
    TOML["config/fleet.toml"] --> Parse["validate and deep-merge policy"]
    Env["named os.environ values"] --> Resolve["resolve *_env references"]
    Dotenv[".env values"] --> Resolve
    Parse --> Resolve
    Resolve --> Settings["Settings"]
    Settings --> Compose["runtime composition"]
    Settings --> Doctor["doctor and live-command gates"]
    SettingsAPI["loopback /api/settings"] --> Policy["ConfigPolicyService"]
    Policy -->|revision-checked atomic write| TOML
```

## Integration points

- `src/fleet_rlm/app.py` resolves settings before the FastAPI lifespan installs
  the runtime inventory.
- `src/fleet_rlm/composition/live.py` turns the resolved settings into the
  Daytona, persistence, RLM, and observability graph.
- `src/fleet_rlm/rlm/program.py` uses the Root and Sub role values to build
  `dspy.LM` instances; application code does not construct provider clients.
- `src/fleet_rlm/api/routes/settings.py` exposes the revision-checked editor
  through the loopback guard.
- [Reference configuration](reference--configuration) lists each shipped
  key, and [Profiles and policy](features--profiles-and-policy) explains
  the operator workflow.

## Entry points for modification

- Add a policy setting in `src/fleet_rlm/config/settings.py`, then update the
  loader-derived field inventory and policy editor metadata.
- Add or change a shipped value in `config/fleet.toml`; do not encode provider
  choices in Python or shell aliases.
- Change settings API behavior in `src/fleet_rlm/config/policy.py` and
  `src/fleet_rlm/api/routes/settings.py`, keeping the loopback and revision
  checks intact.

## Key source files

| File | Role |
| --- | --- |
| `config/fleet.toml` | Committed runtime policy and named environment references |
| `src/fleet_rlm/config/loader.py` | Policy validation, profile resolution, and environment loading |
| `src/fleet_rlm/config/settings.py` | Typed settings and field-policy declarations |
| `src/fleet_rlm/config/policy.py` | Atomic non-secret policy editing |
| `src/fleet_rlm/api/routes/settings.py` | HTTP settings projection |
| `docs/reference/profile-matrix.md` | Generated profile/environment matrix |
