# Profiles and policy
Active contributors: Zachary BENSALEM

Fleet configuration is policy-driven and fail-closed. The committed
`config/fleet.toml` contains non-secret defaults and explicit named profiles.
`config.default_profile` selects the profile at process startup; a running
process does not switch provider, model, runtime, or tracing policy in place.

## Profile model

`[defaults]` is deep-merged into one selected `[profiles.<name>]` table. The
shipped profiles are:

| Profile | Provider route | RLM behavior | Tracing |
| --- | --- | --- | --- |
| `daytona` | OpenCode Go; `deepseek-v4-flash`; 16,000 output tokens | Recursion disabled | Local MLflow enabled |
| `daytona-recursive` | Same Root/Sub models and gateway | One bounded native child level enabled | Local MLflow enabled |
| `daytona-managed` | Databricks AI Gateway; 8,000 output tokens | Standard Turn | Databricks MLflow destination |
| `daytona-bench` | Databricks AI Gateway; 8,000 output tokens | Benchmark limits; host verbose off | Disabled |
| `daytona-bench-40` | Databricks AI Gateway; 8,000 output tokens | 40 Root iterations; host verbose off | Disabled |

All profiles use the `daytona` Run Environment. Provider credentials,
endpoints, database URL, Daytona key, and managed MLflow destinations are
represented by environment-variable names in policy. Only names referenced by
the selected profile are read. Process exports win over repository `.env` for
those named values; ambient `FLEET_CONFIG_PROFILE`, `FLEET_RUN_ENVIRONMENT`,
model, endpoint, runtime, and MLflow variables are ignored.

Bare model IDs for OpenAI-compatible endpoints are normalized to the
`openai/` provider namespace before constructing `dspy.LM`. Application code
does not call `litellm` directly.

## Runtime limits

Policy controls Turn timeout, claim heartbeat/stale windows, active Daytona
lease count, RLM iterations/LLM calls/output, interpreter output and timeout,
storage upload/URL/Artifact limits, and MLflow sampling/content limits.
`rlm.verbose` changes host logs only. `runtime.live_enabled=false` fails closed
before explicit provider/Daytona commands construct clients.

Recursive child depth is not an editable policy setting: Fleet fixes native
child depth at `RLM_NATIVE_CHILD_DEPTH = 1`. The recursive profile enables the
Tool and configures call, prompt, child iteration, child LLM-call, and child
output bounds.

## Editing policy locally

The pi-tui `/settings` command uses
[GET/PATCH `/api/settings`](api--policy-and-settings). It presents
`defaults` and every named profile as typed editor fields, never displays
credentials, and saves only after:

1. the caller's revision still matches the file;
2. the value matches its declared editor and choice constraints;
3. the merged policy validates against every profile; and
4. the TOML file is atomically replaced.

The `/profiles` command selects `config.default_profile` through the same
loopback API. It labels the running profile separately from a profile selected
for restart. Saved changes apply only when Fleet restarts; active Turns and
existing runtime composition are unchanged.

## Secret boundary

Policy may expose `FLEET_OPENCODE_GO_API_KEY` or `DATABRICKS_TOKEN` as a
reference name, but never its value. Public API errors and UI settings must not
include provider exceptions, URL credentials, Daytona keys, database
connection strings, Sandbox paths, or stack traces.

## Source and tests

| Responsibility | Full repository-root path |
| --- | --- |
| Committed profiles | `config/fleet.toml` |
| Policy resolution and environment references | `src/fleet_rlm/config.py` |
| Settings editor service | `src/fleet_rlm/config_policy.py` |
| Settings routes | `src/fleet_rlm/api/routes/settings.py` |
| Configuration reference | `docs/reference/configuration.md` |
| Profile policy tests | `tests/unit/backend/test_config.py` |
| Settings policy tests | `tests/unit/backend/test_config_policy.py` |
| HTTP settings contract | `tests/contracts/backend/test_settings_api.py` |
