# Deployment Settings

**Active contributors:** Zachary BENSALEM

Open **Settings** from the sidebar to change shared runtime defaults or inspect deployment status. The dialog separates **General**, **Models**, **RLM Limits**, and **Sandbox & Tracing**. The workspace overrides apply deployment-wide; a [Session model override](features--turns#choose-a-session-model) and local browser preferences are separate.

## Defaults, overrides, and status

`GET /api/settings` returns `defaults` (the backend's startup configuration from environment variables, `.env`, and code defaults), `overrides` (editable values stored in the Postgres `workspace_settings` singleton), `effective` (defaults merged with overrides), and read-only `status`. The form displays the effective values and marks the overridden fields.

**Save changes** sends changed workspace fields to `PATCH /api/settings`. At the API, an explicit `null` removes an override for that field; an omitted key leaves it unchanged. **Reset defaults** calls `DELETE /api/settings` to clear all workspace overrides without editing `.env` or clearing Session overrides. The backend reads effective values for new operations; saving does not reconfigure a Turn already running or change the target or auto-stop policy of an existing Daytona sandbox.

## What the workspace can edit

The code defaults below apply only when the deployment does not supply a value. The dialog shows the actual deployment defaults.

| Group | Field | Code default | Accepted values |
| --- | --- | --- | --- |
| Models | `llm_model`, `sub_llm_model` | Required at startup | Non-empty model IDs |
| Models | `decision_model` | `typesafe:jev-latest` | Non-empty model ID |
| RLM Limits | `rlm_max_iters` | `20` | `1`–`100` |
| RLM Limits | `rlm_max_llm_calls` | `50` | `1`–`500` |
| RLM Limits | `rlm_max_depth` | `4` | `1`–`7` |
| RLM Limits | `rlm_max_output_chars` | `10,000` | `500`–`200,000` |
| RLM Limits | `history_max_turns` | `8` | `0`–`100` |
| RLM Limits | `history_max_chars` | `16,000` | `1,000`–`200,000` |
| Sandbox & Tracing | `daytona_target` | Unset (provider default) | Target region; blank clears the override |
| Sandbox & Tracing | `daytona_auto_stop_minutes` | `15` | `1`–`1,440` minutes |
| Sandbox & Tracing | `daytona_exec_timeout_seconds` | `120` | `5`–`600` seconds |

## Model catalog and precedence

The composer loads the catalog from `GET /api/models` when the picker opens. The backend queries the configured OpenAI-compatible gateway's `/models` using the deployment credential, filters advertised non-text models, and returns gateway labels with `openai/`-prefixed IDs. It also returns the effective workspace default even when the catalog is `unavailable` (failed lookup) or `unconfigured` (no gateway base URL).

For the Root Run, Fleet uses the first of: **Session override → workspace `llm_model` override → deployment `FLEET_LLM_MODEL`**. The picker always offers **Workspace default**. For an ID not in the catalog, use the manual **Session model_override** field under **Models**; clearing it restores inheritance. This field saves through the Session API, not `PATCH /api/settings`. Subagent and decision models use their own workspace fields; see [Agent runtime](systems--agent-runtime) and [Optimization](systems--optimization).

## What only the deployment can change

Configure credentials, the gateway base URL, Daytona Volume and snapshot, worker concurrency, MLflow tracking URI and experiment, and optimization artifact paths through `FLEET_*` environment variables or `.env`. These cannot be written through the settings API. Where `status` exposes credential configuration, it returns flags, not secret values. **General** also checks `/readyz` separately from loading settings. Theme is a browser preference, and the optional API bearer token is held in the tab's `sessionStorage`; changing it does not configure server-side authentication.

**Key source files:** `frontend/src/components/agent/SettingsDialogBody.tsx`, `frontend/src/components/agent/ModelPicker.tsx`, `frontend/src/lib/settings-draft.ts`, `backend/src/fleet_rlm/config.py`, `backend/src/fleet_rlm/api.py`, and `backend/src/fleet_rlm/db.py`. See the [HTTP API](api) for endpoint details.
