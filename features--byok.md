# BYOK
Active contributors: Zachary BENSALEM, Zochory


## Purpose

Fleet secures production deployments on a bring-your-own-key model: the Fleet
host never holds shared provider credentials, and only credentials the local
operator supplies in the operator's environment can reach LLM providers or
Daytona. Server-level secrets never surface to API clients, and the public API
deliberately carries no authentication surface of its own.

## How it works

- **Policy-named environment only.** `config/fleet.toml` selects one required
  profile, and only the environment variables explicitly referenced by that
  profile's contract can supply secrets or endpoints. Ambient selectors such as
  `FLEET_CONFIG_PROFILE` and `FLEET_RUN_ENVIRONMENT` are ignored; unreferenced
  variables never reach provider clients.
- **No identity headers.** The settings API at
  `src/fleet_rlm/api/routes/settings.py` is loopback-only
  (`require_loopback_client`), and the BYOK API accepts no `Authorization`
  header or synthetic identity headers. `src/fleet_rlm/api/local_scope.py`
  installs one deterministic process-local scope (`LocalScope` with fixed
  `user_id`/`workspace_id` via `uuid5`) so every local Run reads and writes one
  stable namespace. There is no tenant isolation layer to misconfigure because
  there is only one tenant.
- **Sanitized provider errors.** Run preparation and startup never return raw
  `str(exc)`, stack traces, Daytona internals, or provider response bodies to
  API clients. Public tool outcomes and error events are closed vocabulary;
  internal details stay in host logs and MLflow traces.
- **Non-secret policy edits only.** `GET`/`PATCH /api/settings` edits non-secret
  TOML policy (default profile, non-secret fields) for the next restart. The
  API can never read back or inject a referenced secret value; `/settings` in
  the TUI edits the same loopback surface.
- **Fail-closed profile resolution.** Missing keys or profiles fail startup
  instead of defaulting to any ambient provider configuration.

## Isolation rationale

BYOK trades multi-tenant auth for a hard rule: one Fleet process, one operator,
one set of credentials, one workspace namespace. This is what makes the
incident surface small enough to reason about: a leaked sandbox stays inside
the operator's own Daytona account, and a mis-scoped tool cannot reach another
tenant's volume because there is no second tenant. Remote access is not
provided by design; if Fleet is exposed beyond loopback it must be behind a
separate operator-owned auth layer.

## Integration points

- Profile contract: [Profiles and policy](features--profiles-and-policy) covers profile
  shape and the `fleet.toml` schema.
- Secret hygiene rules in code: `src/fleet_rlm/api/dependencies.py`
  (`require_loopback_client`), `src/fleet_rlm/config/loader.py` (env-var resolution
  through profile references only), and the sanitized error paths under
  `src/fleet_rlm/rlm/result.py` and `src/fleet_rlm/observability/`.
- Organization-level threat model and reporting: [Security](security).

## Key source files

| Path | Role |
|------|------|
| `src/fleet_rlm/api/local_scope.py` | Deterministic single-user/single-workspace scope for the local BYOK API |
| `src/fleet_rlm/config/loader.py` | Strict TOML-profile settings; only policy-referenced env vars supply secrets |
| `src/fleet_rlm/api/routes/settings.py` | Loopback-only non-secret policy read and patch |
| `src/fleet_rlm/api/dependencies.py` | `require_loopback_client` dependency; route-level scope hand-off |
| `README.md` | BYOK operator-facing guidance |

## Related pages

- [Security](security)
- [Profiles and policy](features--profiles-and-policy)
