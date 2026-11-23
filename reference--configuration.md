# Configuration

The backend reads process environment variables and a `.env` file relative to its working directory. For local development, copy `backend/.env.example` to `backend/.env` and launch from `backend/` (as `make dev-backend` does). Environment values override the file. Keep the populated file out of Git, and restart the backend to apply changes to its startup configuration.

## Required provider inputs

| Input | Purpose |
| --- | --- |
| `FLEET_DATABASE_URL` | Pooled Neon Postgres 18 URL for application queries. Runtime disables psycopg prepared statements for PgBouncer compatibility. |
| `FLEET_DATABASE_DIRECT_URL` | Direct Neon URL used by online Alembic migrations with `NullPool`. Both database variables accept `postgresql://` (normalized to `postgresql+psycopg://`) or `postgresql+psycopg://`. |
| `FLEET_DAYTONA_API_KEY`, `FLEET_DAYTONA_VOLUME_ID` | Daytona host credential and the Volume that holds per-Session workspace files. Provision the configured snapshot as well; see [Sandboxes](systems--sandboxes). Unset legacy `DAYTONA_API_URL` and `DAYTONA_V2_API_URL` when using the SDK. |
| `FLEET_LLM_MODEL`, `FLEET_SUB_LLM_MODEL`, `FLEET_LLM_API_KEY` | Startup root model and sub-model IDs, and the host-side serving credential. Both use `FLEET_LLM_BASE_URL` if supplied. |
| `TYPESAFE_API_KEY` | Provider credential for the default TypeSafe Jev decision model (skill selection and Memory consolidation). Supply it in the process environment: it is not a `FLEET_*` setting, and Pydantic reading `backend/.env` does not export it to the provider. |

Do not put host provider or database credentials into sandbox environments. A session's `model_override`, set via `PATCH /api/sessions/{session_id}`, takes precedence only for its root model. With a configured gateway base URL, `GET /api/models` queries its `/models` endpoint server-side and returns the usable text model IDs; the browser does not receive the provider key.

## Editable Deployment Settings

`GET /api/settings` returns `defaults` (the resolved environment values), `overrides`, merged `effective` values, and read-only `status`. `PATCH /api/settings` accepts only the API fields below. Omit a field to leave it unchanged; send `null` to remove its override and fall back to the environment value. `DELETE /api/settings` clears all overrides. Values apply when the backend next reads effective settings; changing the Daytona target or auto-stop interval does not reconfigure a sandbox already bound to a Session.

| API key | Environment variable | Built-in default / accepted range |
| --- | --- | --- |
| `llm_model` | `FLEET_LLM_MODEL` | Required at startup |
| `sub_llm_model` | `FLEET_SUB_LLM_MODEL` | Required at startup |
| `decision_model` | `FLEET_DECISION_MODEL` | `typesafe:jev-latest`; pin the exact Jev snapshot when serving ReAnchor artifacts |
| `rlm_max_iters` | `FLEET_RLM_MAX_ITERS` | `20` (`1–100`) |
| `rlm_max_llm_calls` | `FLEET_RLM_MAX_LLM_CALLS` | `50` (`1–500`) |
| `rlm_max_depth` | `FLEET_RLM_MAX_DEPTH` | `4` (`1–7`) |
| `rlm_max_output_chars` | `FLEET_RLM_MAX_OUTPUT_CHARS` | `10000` (`500–200000`) |
| `history_max_turns` | `FLEET_HISTORY_MAX_TURNS` | `8` (`0–100`) |
| `history_max_chars` | `FLEET_HISTORY_MAX_CHARS` | `16000` (`1000–200000`) |
| `daytona_target` | `FLEET_DAYTONA_TARGET` | Unset; blank overrides are treated as `null` |
| `daytona_auto_stop_minutes` | `FLEET_DAYTONA_AUTO_STOP_MINUTES` | `15` (`1–1440` minutes) |
| `daytona_exec_timeout_seconds` | `FLEET_DAYTONA_EXEC_TIMEOUT_SECONDS` | `120` (`5–600` seconds) |

## Environment-only options

The required credentials and infrastructure coordinates above, as well as these optional inputs, cannot be changed through `/api/settings` and are not stored in `workspace_settings`.

| Environment variable | Built-in default / behavior |
| --- | --- |
| `FLEET_DB_POOL_SIZE`, `FLEET_DB_MAX_OVERFLOW`, `FLEET_DB_POOL_RECYCLE_SECONDS` | `2`, `5`, `300` seconds |
| `FLEET_API_BEARER_TOKEN` | Unset disables bearer auth on protected API routes; omit the variable to disable auth rather than setting it to an empty string |
| `FLEET_CORS_ORIGINS` | `["http://localhost:5173"]` (JSON array) |
| `FLEET_MAX_CONCURRENT_TURNS_PER_WORKER` | `16` (`1–256`) |
| `FLEET_STALE_RUN_TIMEOUT_SECONDS` | `900` (`30–86400` seconds) |
| `FLEET_DAYTONA_SNAPSHOT` | `fleet-rlm-py313-dspy35-v1` |
| `FLEET_LLM_BASE_URL` | Unset; optional serving API base URL |
| `FLEET_SKILLS_DIR` | `skills`, relative to the backend process working directory |
| `FLEET_OPTIMIZED_PROGRAM_PATH`, `FLEET_SKILL_SELECTOR_PATH`, `FLEET_MEMORY_GATE_PATH` | Unset; paths to the compiled RLM program or calibrated gates. The API validates the RLM program JSON at startup. |
| `FLEET_MLFLOW_TRACKING_URI` | Unset; the API does not enable DSPy autologging without it |
| `FLEET_MLFLOW_EXPERIMENT` | `fleet-rlm` |

The status response includes credential configuration booleans, not key/token values or database connection strings. It does return some infrastructure values verbatim, including the serving base URL, MLflow URI, Daytona Volume ID and snapshot, and artifact paths. Keep credentials out of visible URLs. Status booleans indicate configuration, not provider connectivity.

The SPA calls relative API paths. In development, Vite proxies `/api`, `/healthz`, and `/readyz` to `http://localhost:8000`; browser requests can attach the Fleet bearer token, not the backend's provider credentials.

**Sources:** `backend/.env.example`, `backend/src/fleet_rlm/config.py`, `backend/src/fleet_rlm/api.py`, `backend/src/fleet_rlm/agent.py`, `backend/src/fleet_rlm/db.py`, `backend/src/fleet_rlm/interpreter.py`, `backend/alembic/env.py`, `frontend/vite.config.ts`, `frontend/src/lib/api.ts`, `Makefile`.

See also [Deployment Settings](features--deployment-settings), [Optimization](systems--optimization), and [Tracing](how-to-monitor--tracing).
