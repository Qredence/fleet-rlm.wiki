# Debugging

This page collects the failure modes you are likely to hit while running or changing Fleet-RLM, how to find logs and trace evidence, and where to look in the code. For runtime observability infrastructure, see [How to monitor](how-to-monitor).

## API and database

**Startup fails with "Database schema is incompatible".**
`backend/src/fleet_rlm/api.py` calls `store.check_schema_revision` in the lifespan before serving. The message names current and expected Alembic heads and the config path. Fix by applying migrations with the same `.env`:

```bash
cd backend && uv run --locked --env-file .env alembic upgrade head
```

If the database is newer than the installed package, deploy a Fleet-RLM version that supports that revision. Use the direct URL for migrations and the pooled URL at runtime.

**`/readyz` returns 503.** Either `runtime.daytona is None` ("Workspace client is not ready") or `SELECT 1` failed ("Database is not ready"). Check the `.env` database URL and PowerShell connection requirements (TLS and channel binding) and the startup log.

**Settings validation fails on startup.** `Settings` in `backend/src/fleet_rlm/config.py` raises when `FLEET_SHARED_DEPLOYMENT=true` without distinct non-empty `FLEET_API_BEARER_TOKEN` and `FLEET_PROVIDER_ADMIN_TOKEN`, when local ChatGPT plan is enabled on a shared deployment, or when `FLEET_MLFLOW_FULL_TRACE_CAPTURE=true` is paired with the default experiment name. The API returns a truncated message through `hide_input_in_errors=True`.

**Missing or invalid settings in the CLI.** `fleet-rlm` commands print the missing `FLEET_*` names and suggest `fleet-rlm init`. Non-interactive terminals cannot run `init`.

## Turns and streaming

**Chat returns 409 "Session already has a running turn".** A root `Run` is active or a stale one has not been reaped. The handler tries `reap_stale_runs` with `FLEET_STALE_RUN_TIMEOUT_SECONDS` before returning 409; if your run is actually alive, the client must wait or cancel it.

**Chat returns 409 "Session already has an upload in progress".** An upload lease (`upload_key`/`upload_started_at`, five-minute lease) is active on the session. Wait for the upload to finish or fail and release.

**Chat returns 503 "Fleet is busy"** with `Retry-After: 1`. The worker's `turn_semaphore` (`FLEET_MAX_CONCURRENT_TURNS_PER_WORKER`, default 16) was full for 15 seconds during admission.

**Stream ends without an answer or with "Could not confirm the turn outcome."** Finalization failed (publication rejected or commit fence lost). The database may hold a failed transcript with details in the `data-turn-details` part; check the error type logged by `TurnExecution` (`_LOG.warning("Turn %s failed (%s)", ...)`). The run's `ui_parts` and `runs` rows show terminal state and any `error` field.

**Python cell appears stuck or a turn times out.** The Daytona execution timeout is `FLEET_DAYTONA_EXEC_TIMEOUT_SECONDS` (default 120). Check sandbox stdout and warnings in `backend/src/fleet_rlm/interpreter/code.py`; a cleanup failure raises `SandboxCleanupError`, which retires the sandbox.

**"Could not start the workspace" (503).** `SandboxStartupError` wraps a Daytona error; the API logs only the error type. Common causes: image not `ready`, region mismatch, missing `read:sandboxes` permission for events, capacity exhaustion after retries, or stale sandbox names (see `docs/daytona-v2-migration.md`).

**Sandbox replaced unexpectedly or files missing.** Workspace files reconcile against the manifest at turn start; uncommitted scratch files are deleted and committed inputs/artifacts are restored from object storage. Verify the `files` table and object storage objects. `reconcile_managed_workspace` in `backend/src/fleet_rlm/workspace_files.py` performs the check.

## Skills, memories, and models

**A skill is missing or shows as unavailable.** Skill listing hides Skills with an `unavailable_reason` (missing host credential, invalid definition). Bundled skills load from `backend/skills/` in a checkout or `fleet_rlm/bundled_skills` in a wheel. Installed skills come from the `installed_skills` table; project Skills from `project_skills`. Check `FLEET_SKILLS_DIR` and the installed-skill rows.

**Skill install returns 409.** Identical bytes succeed on retry; different bytes under an existing name, or a bundled name/alias collision, fail. The generated artifact must be under `artifacts/.../SKILL.md` and its SHA-256 must match the previewed file.

**Memory gate skipped or no memories saved.** Consolidation requires an admitted submodel and capacity on `runtime.memory_semaphore` (min 4, `max_concurrent_turns_per_worker`); skips log at info in `backend/src/fleet_rlm/http/turn_context.py`. Gate decisions use the decision model (`FLEET_DECISION_MODEL`). Pending memories await review in the Memories page.

**Global procedure approval rejected.** `_check_global_approval` in `backend/src/fleet_rlm/http/workspace.py` requires a matching, current memory evaluation report for procedures before Global approval.

**Provider calls fail with SSRF or config error.** `backend/src/fleet_rlm/llm_registry.py` blocks private endpoints unless `FLEET_ALLOW_PRIVATE_LLM_ENDPOINTS=true` and requires `FLEET_CREDENTIALS_ENCRYPTION_KEY` to decrypt stored provider keys. Keys stored before a passphrase change must be re-entered.

**MLflow link returns `{url: null}`.** The trace ID must match `tr-<32 hex>`, belong to this experiment, and be reachable within a 3-second timeout. Chat continues during MLflow outages; turns record `trimmed` trace capture.

## Frontend

**Blank page or failed Vite proxy.** Check that `make dev-backend` is running on 8000 and that Vite proxy routes match (`frontend/vite.config.ts`). `pnpm dev` uses port 5173 with strict port so a conflict fails fast.

**"Could not load chat. Your draft is still here."** The dynamic chat import failed or the send request never completed; `frontend/src/hooks/use-session-chat.ts` keeps the draft and allows retry. Check the network tab for `/api/sessions/:id/chat`.

**Design policy lint fails.** `pnpm lint` reports violations relative to the merge base with guidance in `frontend/check-lint.mjs`: replace fixed JSX `style` with semantic classes or variants; use covered `@/components/ui/*` wrappers instead of Base UI imports directly. See [Patterns and conventions](how-to-contribute--patterns-and-conventions).

## Getting evidence

- **Activity panel and run trace.** `GET /api/sessions/{id}/runs/{run_id}/trace` returns redacted spans; the SSE `data-turn-details` part includes `trace_url`.
- **MLflow.** Run `make mlflow` and set `FLEET_MLFLOW_TRACKING_URI`. Find a trace by `fleet.run_id` or the MLflow session id.
- **Server logs.** Uvicorn access logs pass through `chatgpt_plan.CallbackLogFilter` to redact callback secrets; application warnings come from named loggers (see [Logging](how-to-monitor--logging)).
- **Offline replay.** `scripts/diagnostics/project_replay.py` and `scripts/diagnostics/project_cases.py` replay recorded project traces without executing Python or calling models.

## Related pages

- [How to monitor](how-to-monitor)
- [Logging](how-to-monitor--logging)
- [Tracing](how-to-monitor--tracing)
- [Testing](how-to-contribute--testing)
- [Sandboxes](systems--sandboxes)
- [Persistence](systems--persistence)
