# Settings and policy
Active contributors: Zachary BENSALEM


The settings surface is a loopback-only administration endpoint that reads and edits the committed non-secret runtime policy in `config/fleet.toml`. It is separate from the general Session-first API and is deliberately narrow: it can never display or change `.env` values, process secrets, or any referenced provider credential.

## Purpose

fleet-rlm resolves one required runtime profile from `config/fleet.toml` at startup. `src/fleet_rlm/config.py` owns strict runtime resolution, `src/fleet_rlm/config_policy.py` owns the editable policy snapshot, and the loopback-only `src/fleet_rlm/api/routes/settings.py` exposes read and revision-update operations on that policy. Ambient `FLEET_CONFIG_PROFILE` and `FLEET_RUN_ENVIRONMENT` selectors are ignored; only environment variables explicitly referenced by the policy supply secrets or endpoints. The settings endpoint gives an operator a way to inspect and change that policy without touching the TOML by hand, with the change applied on the next restart.

## How it works

`GET /api/settings` returns a `SettingsPolicyResponse` snapshot: a `revision` (the 64-hex fingerprint used for optimistic concurrency), `active_profile`, `default_profile`, `available_profiles`, `restart_required` (always true today), and `scopes` with editable `fields`. Each field carries a `path`, `group`, `label`, `value`, an `editor` type (`text`, `number`, `boolean`, `single_choice`, `multi_choice`, `string_list`), `choices`, and `environment_overridden`.

`PATCH /api/settings` requires a matching `revision` (64 hex) and one of two intents:

- `profile` set: select a new `default_profile` from the available set.
- `scope` + `path` + `value` set: update one non-secret policy value.

A stale revision returns `409` with code `settings_revision_conflict` (`"Settings changed; reload before saving"`). `PolicyConflictError`, `PolicyAccessError`, and `FleetConfigurationError` map to closed HTTP responses that never leak exception text. See `src/fleet_rlm/config_policy.py` and `src/fleet_rlm/config.py`.

## What it never does

The settings surface never displays `.env` values or referenced secret values. It edits only non-secret policy for the next restart and rejects non-loopback clients, including when the API has been explicitly bound to a network interface. This keeps the BYOK contract intact: provider credentials stay host-side and never reach an authenticated user. See [Reference configuration](systems--configuration) and [Composition](systems--composition).

## Restart semantics

Policy edits are revision-guarded writes to `config/fleet.toml` and take effect on the next process restart. `restart_required` is always true in the current response, and the TUI signals "restart to apply". The running process does not hot-reload secret resolution from an edit mid-Turn.

## TUI commands

The maintained terminal client (`tools/fleet-tui/`) exposes two commands in `tools/fleet-tui/src/tui/commands.ts`:

- `/settings`: edits policy values through the settings endpoint.
- `/profiles`: lists available profiles, distinguishes the running profile from the restart-selected one, opens a profile picker, and `PATCH`es the selection as the new `default_profile`. Cancelling, reselecting the pending default, or reselecting the running profile are no-ops.

Both operate through `tools/fleet-tui/src/fleet-api-client.ts`, which reads `GET /api/settings` and sends `PATCH /api/settings`. The commands read `available_profiles`, `active_profile`, and the restart-selected `default_profile` from the policy snapshot.

## Integration points

- Loopback gating: `require_loopback_client` in `src/fleet_rlm/api/dependencies.py`.
- Policy snapshot: `src/fleet_rlm/config_policy.py`.
- Profile selection at startup: `src/fleet_rlm/config.py` resolving the required profile from `config/fleet.toml`.
- TUI commands: `tools/fleet-tui/src/tui/commands.ts` and `tools/fleet-tui/src/fleet-api-client.ts`.
- Runtime resolution and the BYOK model are described in [Configuration](systems--configuration).

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/api/routes/settings.py` | Loopback-only settings GET/PATCH routes |
| `src/fleet_rlm/api/dependencies.py` | `require_loopback_client` and `ConfigPolicyDep` |
| `src/fleet_rlm/api/schemas.py` | Settings policy request and response models |
| `src/fleet_rlm/config_policy.py` | Editable policy snapshot and revision updates |
| `src/fleet_rlm/config.py` | Strict runtime profile resolution |
| `tools/fleet-tui/src/tui/commands.ts` | `/settings` and `/profiles` handlers |
| `tools/fleet-tui/src/fleet-api-client.ts` | Settings API client |
