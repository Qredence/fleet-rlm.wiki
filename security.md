# Security and trust boundaries

Fleet-RLM 0.14 is designed for a trusted deployment. Its optional shared bearer token gates API access; it does not isolate users or tenants within a deployment.

## API and browser

The development backend binds to loopback. `FLEET_API_BEARER_TOKEN` is unset by default, so the `/api` routes accept requests without credentials unless the server is configured otherwise. With a non-empty token configured, all `/api` routes, including `/api/settings`, require the same bearer credential. The Settings API has no additional loopback-only check. The health and readiness routes remain unauthenticated. CORS controls which browser origins can use the API cross-origin; it does not restrict non-browser callers or replace network access controls.

The browser stores an entered token in tab-scoped `sessionStorage` and attaches it to API and chat requests; entering or removing it does not configure the server. Treat the token as a deployment credential, not as a user login or a secret isolated from scripts running in the app's origin.

The server does not attach a caller identity, ownership check, or role to Sessions, files, Memories, Skills, or Settings. Anyone admitted by the API can list Sessions, access Session transcripts and indexed files, edit Memories, install eligible Skill artifacts, and change workspace-wide overrides. Session UUIDs, the Root Run lock, and the sandbox Volume subpath serve addressing, concurrency, and execution needs; they are not authorization controls. Global Memories are shared within the deployment, and an installed Skill can become available beyond the Session that produced it. See [HTTP API](api), [Memory](features--memory), and [Skills](systems--skills).

## Server, sandbox, and providers

The backend holds database and provider credentials. [Deployment Settings](features--deployment-settings) exposes only a defined allowlist of writable runtime controls; database URLs, secrets, gateway base URL, Daytona Volume and snapshot, worker concurrency, MLflow settings, and artifact paths are managed outside the API. Read-only status can still reveal deployment metadata such as service URLs, Volume ID, and local paths. Avoid putting credentials in URLs or other status-visible values.

Model-generated Python runs inside Daytona, not on a FastAPI worker. Fleet mounts the configured Volume's `sessions/{session_id}` subpath at `/workspace` and creates a fresh Python interpreter context for each Run that uses Python. The context can be discarded without discarding Volume bytes. The backend does not pass its LLM or database credentials into sandbox environment variables. Code can use its mounted workspace and the tools Fleet exposes through the interpreter bridge; a fresh context is not a substitute for controlling what data and capabilities a Run receives. Trust the snapshot, Skills, and compiled artifacts configured for the deployment, and apply any network or egress restrictions at the appropriate infrastructure boundary.

Postgres holds prompts, answers, saved UI parts, file metadata, Memories, and Settings overrides. Workspace bytes are in Daytona. Model providers receive task context as required by their calls, and optional MLflow tracing can capture sensitive run details. Protect each service and set retention for each separately. Deleting a Session is not a guarantee of deleting Volume bytes, trace data, or provider records. See [Architecture](overview--architecture), [Sandbox lifecycle](systems--sandboxes), [Agent runtime](systems--agent-runtime), and [Persistence](systems--persistence).

## Deployment guidance

Keep local development on loopback. If sharing a deployment, restrict it to trusted callers behind network access controls, use TLS, set a strong shared token consistently across workers, and keep any allowed cross-origin browser origins narrowly scoped. Protect operator-only routes at the perimeter as appropriate, including default FastAPI documentation routes if exposed. Keep secrets out of logs, client builds, and shared browser contexts. Restrict access to Postgres, Daytona, Skills storage, the model gateway, and MLflow independently. Apply quotas, rate limits, and request limits appropriate to your deployment; the per-worker turn semaphore and per-Session Root Run lock are not caller quotas. If users must not share data or privileges, provision separate deployment resources or implement and verify tenant-aware authorization; adding login at a proxy alone does not partition data inside Fleet.

## Vulnerability reporting

Follow the reporting process in the repository's `SECURITY.md`: email [contact@qredence.ai](mailto:contact@qredence.ai) privately instead of opening a public GitHub issue. Include a description, sanitized reproduction steps, potential impact, and optional suggested fixes. Do not include credentials, `.env` values, private trace content, or raw provider errors. The policy states that maintainers will acknowledge receipt within 48 hours and aim to provide an initial assessment within five business days.

Use `SECURITY.md` for reporting, not as a description of this runtime. Its `0.10.x` maintenance table, root-level source references, and statements that caller authentication is absent and Settings is loopback-only do not describe the 0.14 source layout or behavior. The source version is in `backend/pyproject.toml`; that version does not establish an audit or support commitment.

**Source:** `backend/src/fleet_rlm/api.py`, `backend/src/fleet_rlm/config.py`, `backend/src/fleet_rlm/db.py`, `backend/src/fleet_rlm/interpreter.py`, `frontend/src/App.tsx`, `frontend/src/lib/api.ts`, `Makefile`, and `SECURITY.md`.
