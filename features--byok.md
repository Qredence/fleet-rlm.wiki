# Bring your own key
Active contributors: Zachary BENSALEM


Fleet RLM is a bring-your-own-key (BYOK) backend. Operators supply their own model credentials and Daytona access through the selected policy, and the local API runs against one deterministic process-local User and Workspace scope. There is no hosted identity, no Authorization header, and no provider credential is ever accepted or returned through an API request.

## Purpose

The local BYOK contract keeps the API single-user and credential-free. The operator configures the runtime policy with environment-variable references to their own secrets, runs the backend on loopback, and talks to it without any login or bearer-token ceremony. This removes the entire hosted-auth attack surface: there is no token store, no identity service, and nothing for an API client to authenticate against or steal.

## How it works

```mermaid
flowchart TD
    CLIENT[pi-tui client] -->|POST /api/sessions and /api/sessions/{id}/turns, no auth headers| API[FastAPI app]
    API --> SCOPE[get_local_scope: deterministic uuid5 User + Workspace]
    SCOPE --> RT[Runtime inventory in src/fleet_rlm/composition]
    RT --> LLM[LLM profile root/sub]
    RT --> DAY[Daytona provider]
    LLM -->|reads env refs only| ENV[FLEET_OPENCODE_GO_API_KEY, base URL]
    DAY -->|reads env refs only| DAYENV[FLEET_DAYTONA_API_KEY]
    LLM --> SAN[sanitize client-facing errors]
    DAY --> SAN
    SAN --> RESP[closed public SSE/errors]
```

`get_local_scope` in `src/fleet_rlm/api/local_scope.py` returns a stable `LocalScope` holding a process-local User id and Workspace id, both derived deterministically with `uuid5` from `fleet-rlm/local-user` and `fleet-rlm/local-workspace` namespace URLs. Every session and Turn in the process resolves to this single scope. The API accepts no Authorization, `x-fleet-user-id`, or `x-fleet-workspace-id` headers, and the OpenAPI schema publishes no `securitySchemes` or identity headers.

## Credential policy

Secrets never enter the API surface. The TOML policy in `config/fleet.toml` references environment variables by name: `FLEET_OPENCODE_GO_API_KEY` and `FLEET_OPENCODE_GO_BASE_URL` for the `daytona` Root and Sub models, `FLEET_DAYTONA_API_KEY` for the Daytona provider, and `DATABRICKS_TOKEN` with `FLEET_DATABRICKS_AI_GATEWAY_BASE_URL` for the managed and benchmark profiles. Only environment variables explicitly referenced by the selected policy supply secrets or endpoints; ambient `FLEET_CONFIG_PROFILE` and `FLEET_RUN_ENVIRONMENT` selectors are ignored, and referenced secret values are never exposed back to API clients. Live verification resolves provider environment names by name only and asserts `secret_audit_passed` in its receipt.

## Sanitization

`src/fleet_rlm/rlm/sanitize.py` redacts client-facing prepare and startup errors so raw exceptions, stack traces, credentials, and provider or Daytona internals never reach an API client. It applies redaction patterns for secret-like assignments and bearer tokens, provider token prefixes, DSN connection strings, host paths, stack and traceback noise, and prompt-ish dumps. A separate group of patterns validates declared model outputs for concrete disclosure shapes without rewriting the model's declared output.

## Loopback-only settings

The settings surface is loopback-only. `src/fleet_rlm/api/routes/settings.py` exposes `GET` and `PATCH /api/settings` behind a `require_loopback_client` dependency. It edits only non-secret TOML policy (profile selection and non-secret scope values) for the next restart, uses revision checks to reject conflicts, and never reads or returns referenced secret values.

## Contract tests

`tests/contracts/backend/test_local_byok_scope.py` pins the boundary: session and Turn creation succeed with no identity or authorization headers, and the OpenAPI schema contains no `authorization`, `x-fleet-user-id`, `x-fleet-workspace-id`, or `securitySchemes`.

The historical hosted `AUTH_MODE=neon` work (Fernet-at-rest encryption of API keys and a `workspace_runtime_settings` store) was removed from the canonical backend and is not part of this contract.

## Integration points

- The local scope is injected through the FastAPI dependency `get_local_scope` in `src/fleet_rlm/api/local_scope.py`.
- Policy resolution and environment-contract enforcement live in `src/fleet_rlm/config.py` and `src/fleet_rlm/config_policy.py`.
- The settings editor and its loopback guard live in `src/fleet_rlm/api/routes/settings.py` and `src/fleet_rlm/api/dependencies.py`.

## Entry points for modification

- Change the deterministic scope derivation in `src/fleet_rlm/api/local_scope.py`.
- Tighten or extend redaction in `src/fleet_rlm/rlm/sanitize.py`.
- Add non-secret settings fields in `src/fleet_rlm/api/routes/settings.py` and the policy schema.
- Extend the no-auth contract assertions in `tests/contracts/backend/test_local_byok_scope.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/api/local_scope.py` | Deterministic process-local User and Workspace scope. |
| `src/fleet_rlm/rlm/sanitize.py` | Public-safe error redaction and output validation. |
| `src/fleet_rlm/api/routes/settings.py` | Loopback-only settings policy editor. |
| `src/fleet_rlm/api/dependencies.py` | `require_loopback_client` and dependency aliases. |
| `src/fleet_rlm/config.py` | Runtime policy resolution and environment contract. |
| `config/fleet.toml` | Profiles and env-var secret references. |
| `tests/contracts/backend/test_local_byok_scope.py` | No-auth and no-identity-header contract. |

BYOK resolves everything through the selected policy, so see [Profiles and policy](features--profiles-and-policy) for how profiles reference environment secrets, and [Composition](systems--composition) for how the runtime inventory wires the local scope into routes.
