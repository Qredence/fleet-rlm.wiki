# Policy and settings API
Active contributors: Zachary BENSALEM

`/api/settings` is a local administration surface for the committed
`config/fleet.toml` policy. It never reads `.env` or process secrets and never
changes a running composition. A policy edit is validated against every
configured profile, written atomically, and takes effect after restart.

## Access boundary

Both endpoints depend on `require_loopback_client`:

- the connected client address must be loopback;
- `X-Forwarded-For`, `Forwarded`, and `X-Real-IP` are rejected even when empty;
- forwarding a remote request through a local proxy does not turn it into a
  local settings request.

The normal API may be bound elsewhere for development, but this route remains
local-only. The endpoint is not an authentication system and does not expose
secret values.

## Endpoints

### `GET /api/settings`

Returns:

```json
{
  "revision": "sha256-of-current-TOML",
  "active_profile": "daytona-recursive",
  "default_profile": "daytona-recursive",
  "available_profiles": [
    "daytona",
    "daytona-recursive",
    "daytona-managed",
    "daytona-bench",
    "daytona-bench-40"
  ],
  "restart_required": true,
  "scopes": [
    {
      "name": "defaults",
      "fields": [
        {
          "path": "rlm.max_iterations",
          "group": "RLM",
          "label": "Maximum iterations",
          "value": 20,
          "editor": "number",
          "choices": [],
          "environment_overridden": false
        }
      ]
    }
  ]
}
```

Scopes include `defaults` and every named profile. A field describes its TOML
path, editor kind (`text`, `number`, `boolean`, `single_choice`, or
`multi_choice`), current non-secret value, and any allowed choices. Environment
variable references are shown as names only.

### `PATCH /api/settings`

The request must include the current 64-character lowercase SHA-256 `revision`.
It performs one of two operations.

Update one policy field:

```json
{
  "revision": "...",
  "scope": "defaults",
  "path": "rlm.max_iterations",
  "value": 21
}
```

Select the next profile:

```json
{
  "revision": "...",
  "profile": "daytona"
}
```

The response is the same `SettingsPolicyResponse` shape as GET, with a new
revision. Callers should send either a profile selection or one scope/path/value
update; invalid or unsupported fields return `422`.

## Failure contract

| Condition | Status and code | Behavior |
| --- | --- | --- |
| Non-loopback client or forwarding header | `403` `settings_local_only` | No policy read/write |
| Policy unavailable or unreadable | `503` `settings_unavailable` | No partial data |
| Revision differs from current file | `409` `settings_revision_conflict` | Caller must GET and retry |
| Unknown scope/path, wrong editor type, invalid choice, invalid TOML policy | `422` `settings_policy_invalid` | File remains unchanged |

Writes use a temporary file, flush/fsync, atomic replace, and directory fsync.
Validation happens before replacement and includes merged defaults plus every
profile. A stale editor therefore cannot overwrite a newer setting, and a
failed validation cannot leave a partially edited policy.

## What policy controls

The editor exposes application identity; runtime live switch, timeouts,
heartbeat and stale-claim limits; Root/Sub model IDs, endpoints and secret
variable names; RLM iteration/call/output limits; one-level recursion limits;
storage bounds; Daytona snapshot/Volume settings; logging; and MLflow
sampling/content/trace-ID policy. It does not expose `.env` contents or
replace explicit environment references with ambient `FLEET_*` overrides.

`config.default_profile` is the selector used at the next process startup.
`FLEET_CONFIG_PROFILE` is ignored. Existing Turns retain their runtime and
active profile; the settings route is not a hot-reload mechanism.

## Source and tests

| Responsibility | Full repository-root path |
| --- | --- |
| Settings routes | `src/fleet_rlm/api/routes/settings.py` |
| Loopback dependency | `src/fleet_rlm/api/dependencies.py` |
| Policy service and revision writes | `src/fleet_rlm/config_policy.py` |
| Public settings schemas | `src/fleet_rlm/api/schemas.py` |
| Committed policy | `config/fleet.toml` |
| Configuration reference | `docs/reference/configuration.md` |
| Loopback/revision contract | `tests/contracts/backend/test_settings_api.py` |
