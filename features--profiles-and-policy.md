# Profiles and policy
Active contributors: Zachary BENSALEM, Zochory


## Purpose

Fleet keeps runtime behavior in `config/fleet.toml`. The selected policy
controls the Daytona environment, Root and Sub model roles, RLM budgets,
storage limits, tracing, and analytics. Secret values stay outside the file;
the policy names the environment variables that may supply them.

## How it works

The file has three layers:

- `[config]` contains `schema_version` and `default_profile`.
- `[defaults]` contains the complete shared policy.
- `[profiles.<name>]` contains optional overrides.

The committed document declares only `daytona-recursive`. Its profile table is
empty, so `[defaults]` is the effective policy. It uses an
OpenAI-compatible Chat Completions endpoint with Root and Sub model
`databricks-deepseek-v4-flash-0731`, `DATABRICKS_TOKEN`, and
`FLEET_LLM_BASE_URL`. Recursion is enabled with one native child level,
four reserved child calls, and up to five concurrent child workers.

`src/fleet_rlm/config/loader.py` validates the document, deep-merges the
selected profile, and resolves only names explicitly present in `*_env`
fields. Process exports win over `.env`; unrelated ambient variables and
selectors such as `FLEET_CONFIG_PROFILE` are ignored. A missing or malformed
policy fails closed before provider resources are constructed.

`runtime.live_enabled` is the policy-level switch for explicit provider-backed
commands. Separate live test and benchmark entry points also require the
operator's `FLEET_LIVE=1` gesture. These controls are complementary: neither
one enables credentials implicitly.

## Operator editing

`src/fleet_rlm/config/policy.py` exposes `ConfigPolicyService`, which edits
only a closed list of non-secret TOML fields. `GET /api/settings` returns the
revision, active profile, available profiles, and editor metadata. `PATCH
/api/settings` requires that revision and writes one validated batch
atomically. `require_loopback_client` in
`src/fleet_rlm/api/dependencies.py` blocks remote callers. Profile and field
changes take effect after Fleet restarts.

```mermaid
graph LR
    toml["config/fleet.toml"] --> loader["load_runtime_settings"]
    loader --> settings["typed Settings"]
    settings --> compose["Daytona composition"]
    settings --> rlm["Root/Sub DSPy roles"]
    settings --> obs["MLflow and PostHog policy"]
    api["loopback /api/settings"] --> editor["ConfigPolicyService"]
    editor -->|revision-checked write| toml
```

## Integration points

- [Configuration](systems--configuration) documents the resolution
  internals and every policy section.
- [BYOK](features--byok) explains why Fleet stores references rather than provider
  secrets.
- [MLflow tracing](features--mlflow-tracing) and [Live verification](features--live-verification)
  consume the selected policy without changing the Turn contract.

## Key source files

| File | Role |
| --- | --- |
| `config/fleet.toml` | Committed defaults and the `daytona-recursive` profile |
| `src/fleet_rlm/config/loader.py` | Strict policy and environment resolution |
| `src/fleet_rlm/config/settings.py` | Typed fields and policy metadata |
| `src/fleet_rlm/config/policy.py` | Atomic non-secret editing |
| `src/fleet_rlm/api/routes/settings.py` | Loopback settings API |
| `scripts/generate_profile_matrix.py` | Profile-matrix generator |
