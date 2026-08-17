# Policy and settings API

The `/api/settings` routes in `src/fleet_rlm/api/routes/settings.py` edit the committed TOML policy in `config/fleet.toml` for the next process restart. They are a local administration surface, not a general API feature.

## Loopback-only guard

Both routes depend on `require_loopback_client` in `src/fleet_rlm/api/dependencies.py`. It rejects any request carrying proxy-forwarding headers (`x-forwarded-for`, `forwarded`, `x-real-ip`) by header presence alone, then verifies the client address is loopback. This keeps filesystem and compute administration local even when the API is bound to a network interface; violations return 403 `settings_local_only`.

## What the editor can change

`src/fleet_rlm/config_policy.py` `ConfigPolicyService` owns the document. It reads and writes only the fixed policy path and never reads `.env` or process environment variables, so the route cannot be used to recover credentials. The editable surface is a closed table of about 75 `PolicyField` entries spanning application name, runtime knobs (environment, `live_enabled`, timeouts, lease caps, heartbeat), root/sub LLM profile fields (model, provider service, `*_env` names of secret-holding variables, base URLs, token/temperature/retry/reasoning settings), RLM budgets (`max_iters`, `max_llm_calls`, output and execution bounds, the `recursion_*` family), storage paths and byte caps, Daytona snapshot/volume fields, logging level, MLflow tracing switches, and PostHog analytics toggles. Secret values themselves are never editable or returned, only the names of the environment variables that hold them.

## Read and write contract

- `GET /api/settings` returns a `SettingsPolicyResponse` snapshot: a `revision` (SHA-256 of the raw TOML text), the `active_profile`, the `default_profile` from the `[config]` table, `available_profiles`, and per-scope field lists. Profile scopes inherit missing values from the `defaults` scope. Each field carries its declared editor kind (`text`, `number`, `boolean`, `single_choice`, `multi_choice`, `string_list`) and choice list, so a UI can render the editor without parsing TOML.
- `PATCH /api/settings` accepts a `SettingsPolicyPatchRequest` with the current 64-hex `revision` plus either `profile` (switch `config.default_profile`; the target must exist in `[profiles]`) or `scope` + `path` + `value` (update one field in the `defaults` scope or a named profile).

Writes are guarded end to end. The value is normalized against the field's editor (rejecting wrong types, disallowed choices, or invalid Workspace Memory categories for `string_list`). The revision is compared under a lock, and a mismatch raises `PolicyConflictError`, surfaced as 409 `settings_revision_conflict`, so two editors cannot silently overwrite each other. The document is rendered with tomlkit (preserving formatting and comments), reparsed with `tomllib`, and revalidated by flattening the policy through the same `Settings` validation used at startup; only then is it written atomically via temp file, `fsync`, `os.replace`, and a directory `fsync`. Structural problems raise 503 `settings_unavailable` on read or 422 `settings_policy_invalid` on write.

Changes take effect on the next restart: `restart_required` is always true in the response. Successful patches capture a PostHog `settings_policy_updated` event with the update kind (`profile` or `field` plus scope/path), when analytics are enabled by policy. See [Profiles and policy](features--profiles-and-policy) and [Configuration](systems--configuration) for the resolution model the editor feeds.

## Related read-only surfaces

Three other routes in this family follow the same bounded, sanitized pattern:

- `GET /api/skills` and `GET /api/skills/{skill_id}` (`src/fleet_rlm/api/routes/skills.py`) read the static bundled Skill catalog installed by `create_app()`. They return Card metadata only (id, name, description, scope, version, trust, affordances, `resources_available`), never instruction or resource bodies; the optional `q` query ranks matches deterministically. Catalog absence falls back to the closed 503 used everywhere else, and listings capture a PostHog `skill_listed` event.
- `GET /api/volume/tree` (`src/fleet_rlm/api/routes/volume.py`) is a read-only logical view of the LocalScope Workspace Volume. The `root` query must stay under the configured volume mount path (escapes fail with 400 `volume_tree_invalid`), results are capped by `max_depth` (≤32) and `max_files` (≤10,000), and paths are returned mount-relative; at the top level, the response also names the five workspace directories (`artifacts`, `attachments`, `files`, `projects`, `sessions`). It is not a general filesystem browser.
- `GET`/`PATCH /api/settings` sit one dependency layer apart from the scoped runtime routes: they use `ConfigPolicyDep` and `require_loopback_client` instead of `LocalScopeDep`.

The endpoint-by-endpoint details are tabulated in [REST endpoints](api--rest-endpoints).
