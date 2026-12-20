# Deployment settings
Active contributors: Zachary Bensalem

## Purpose

Fleet reads runtime configuration from environment-backed `Settings` (`FLEET_` prefix). A deployment-wide subset of execution defaults can be overridden at runtime from Settings without a restart. The single `workspace_settings` row stores those overrides, and a read-only status block reports infrastructure state and decision-gate calibration provenance. The `GET /api/models` endpoint supplies the model catalog used by the picker and Settings dialog.

## Key abstractions

| Concept | Where | Meaning |
| --- | --- | --- |
| `Settings` | `backend/src/fleet_rlm/config.py` | Immutable process defaults and secrets, loaded once at startup (`lru_cache`). |
| `WorkspaceSettings` | `backend/src/fleet_rlm/db/models.py` | Singleton row (`id = 1`, `check (id = 1)`) whose `overrides_json` JSONB holds mutable overrides. |
| `WorkspaceSettingsFields` | `backend/src/fleet_rlm/http/models.py` | The editable schema and bounds for all overrideable fields. |
| `WorkspaceSettingsView` | `backend/src/fleet_rlm/http/settings.py` | `effective`, `defaults`, `overrides`, and `status`. |
| `GateCalibration` | `backend/src/fleet_rlm/http/settings.py` | Calibration state for a gate artifact: `none`, `verified`, `floating`, `mismatch`, `unknown`. |
| `ModelCatalog` | `backend/src/fleet_rlm/http/settings.py` | `workspace_default`, `catalog_status`, and model labels. |
| `runs.settings_snapshot` | migration `0017_project_files.py`, `backend/src/fleet_rlm/http/turn_common.py` | Nonsecret overrides frozen at admission and applied by `_effective_settings` during the turn. |

## How it works

```mermaid
graph LR
    Env["Settings (FLEET_ env)"] --> Merge["_merge_settings(base, overrides)"]
    Row["workspace_settings.overrides_json"] --> Merge
    Merge --> Effective["effective Settings"]
    Effective --> Turn["Turn / chat model resolution"]
    Effective --> View["GET /api/settings view"]
    Row --> View
```

### Global defaults and mutable overrides

Environment defaults come from `backend/src/fleet_rlm/config.py`: `rlm_max_iters` 20, `rlm_max_llm_calls` 50, `rlm_max_depth` 4, `rlm_max_output_chars` 10,000, `history_max_turns` 8, `history_max_chars` 16,000, `daytona_exec_timeout_seconds` 120, and model roles `llm_model`, `sub_llm_model`, and `decision_model` (default `typesafe:jev-latest`).

The editable fields are exactly `WorkspaceSettingsFields`: `llm_model`, `sub_llm_model`, `decision_model`, `rlm_max_iters`, `rlm_max_llm_calls`, `rlm_max_depth`, `rlm_max_output_chars`, `history_max_turns`, `history_max_chars`, `daytona_exec_timeout_seconds`. `_sanitize_overrides` keeps only these keys with non-null values, so stale or unknown keys in the row are ignored. `_merge_settings` applies them over the process defaults with `model_copy`.

Infrastructure settings — Daytona image/region/lifecycle, storage bucket, model gateway URL and key, MLflow, worker concurrency, and provider credentials — are not editable here; the runbook states they stay in environment variables.

### Settings routes

All routes are mounted under `/api` behind `require_auth`.

- `GET /api/settings` returns `WorkspaceSettingsView`.
- `PATCH /api/settings` accepts `WorkspaceSettingsPatch` (`extra="forbid"`). Model fields are stripped and rejected when empty. Any model field set to a ChatGPT plan reference (`chatgpt/...`) is rejected with 422; override plan models in local ChatGPT plan settings. `decision_model` is validated by `_validate_decision_model`; a rejected value returns 422. Non-null values merge into the JSONB; explicit `null` deletes that top-level key.
- `DELETE /api/settings` clears all overrides (sets `{}`) and returns the view.

`update_workspace_settings_overrides` merges under the singleton row lock with an `INSERT ... ON CONFLICT DO UPDATE` using JSONB concatenation and, for removed keys, the `-` operator with a text array. Before merging it calls `lock_model_providers`, which parses any `provider/<uuid>/<model>` value in the three model roles and locks each referenced provider row, raising `OptimizationConflictError` if the provider no longer exists (409).

### Decision model validation

`_validate_decision_model` accepts only TypeSafe Jev decision models: either `typesafe:jev...` directly, or `provider/<id>/<model>` where the stored provider's dialect is `typesafe` and the model id matches the Jev pattern.

### Status and gate calibration

`_workspace_settings_view` compiles a status snapshot including whether Postgres, Daytona, storage and model gateway keys are configured, the displayed (sanitised) base URLs, bearer-auth status, worker concurrency, MLflow, and paths of the optimized program, skill selector and memory gate. Promoted artifacts are shown as `promoted:<sha256 prefix>`.

`_gate_calibration` classifies each gate:

- If an active `OptimizationPromotion` exists for the target, `_promoted_gate` compares the model and provider recorded on the promotion with the model and provider that would run now.
- Otherwise, for an artifact path on disk, `_local_gate` compares the model recorded in the artifact (skill calibrations record a decision model; memory gates record none) with `effective.decision_model` under the workspace provider.
- `classify_gate` returns `floating` for floating decision reference models, `unknown` when the model or provider evidence is missing, `mismatch` when models or providers differ, and `verified` only when both match. Sibling outcome is surfaced as `detail` text in the UI.

### Model catalog

`GET /api/models` returns `ModelCatalog` with `Cache-Control: private, no-store`. It combines:

1. Local ChatGPT plan models when the request is a direct loopback request and the plan service is enabled, plus the plan's default primary model.
2. Every `provider/<id>/<model>` from stored providers: their cached model list plus `default_model`.
3. `openai/<label>` entries fetched from the configured model gateway (`_gateway_model_labels`): a 5-second, no-redirect `/models` GET with the bearer key, rejecting non-http(s), userinfo, query or fragment URLs and keeping only text-capable models.

`catalog_status` is `ready`, `unavailable` (gateway fetch failed) or `unconfigured` (no gateway and no other models). `workspace_default` prefers the local ChatGPT plan default primary, otherwise `effective.llm_model`.

### Persistence

Migration `0002_workspace_settings` creates the singleton `workspace_settings` table. Migration `0017_project_files` adds `runs.settings_snapshot`, the nonsecret overrides frozen at admission so a turn sees a consistent set and concurrent edits do not change a running turn. `_effective_settings` uses that snapshot when present and reads the current row otherwise.

### Browser UI

`SettingsDialog` lazy-loads `SettingsDialogBody`, which exposes five tabs: General, Providers, Models, RLM Limits, and Sandbox & Tracing. It loads `GET /api/settings` (with a 15-second timeout and serialised reads/writes), `GET /api/readyz`, providers and ChatGPT status. All editable fields are strings in a `SettingsDraft`; `frontend/src/lib/settings-draft.ts` converts to and from the API shape, checks changes, rebases an in-flight draft over refreshed values, validates integer bounds, and builds a minimal patch containing only changed fields. Overridden fields display an "Overridden" badge. `Reset defaults` calls `DELETE /api/settings`. Gate calibration states render as labels with the explanatory detail. The Models tab also chooses the active session's model override.

## Integration points

- Provider records and model selection: `features/providers-and-models.md`.
- Turn admission and snapshot use: `features/turns.md`.
- Configuration reference and env vars: `reference/configuration.md`.
- Deployment and shared-access restrictions: `security.md` and `deployment.md`.

## Key source files

| Path | Role |
| --- | --- |
| `backend/src/fleet_rlm/http/settings.py` | Settings routes, gate classification, model catalog. |
| `backend/src/fleet_rlm/http/models.py` | Editable field schema, override merge, model resolution helpers. |
| `backend/src/fleet_rlm/db/models.py` | `WorkspaceSettings`, `Run.settings_snapshot`, `LLMProvider`. |
| `backend/src/fleet_rlm/db/providers.py` | Settings override read/update/reset, provider locking. |
| `backend/src/fleet_rlm/config.py` | Process defaults and bounds. |
| `backend/alembic/versions/0002_workspace_settings.py` | Singleton table migration. |
| `backend/alembic/versions/0017_project_files.py` | Adds `runs.settings_snapshot`. |
| `frontend/src/components/agent/SettingsDialogBody.tsx` | Settings tabs, save/reset, status and gate rows. |
| `frontend/src/lib/settings-draft.ts` | Draft conversion, validation and patch building. |

## Entry points for modification

- Add an editable setting: add it to `Settings`, `WorkspaceSettingsFields`, `WorkspaceSettingsPatch`, `SettingsDraft`, and `NUMERIC_FIELDS` (or the non-empty string list) in `frontend/src/lib/settings-draft.ts`.
- Change bounds: `WorkspaceSettingsPatch` fields and `WorkspaceSettingsFields` constraints.
- Change decision-model rules: `_validate_decision_model` in `backend/src/fleet_rlm/http/models.py`.
- Change calibration messaging: `classify_gate`, `_promoted_gate`, `_local_gate` in `backend/src/fleet_rlm/http/settings.py` and `GATE_STATE_LABELS` in `frontend/src/components/agent/SettingsDialogBody.tsx`.
- Change model catalog sources: `list_models` and `_gateway_model_labels` in `backend/src/fleet_rlm/http/settings.py`.
