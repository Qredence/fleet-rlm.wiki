# HTTP API

Fleet-RLM 0.14 exposes a FastAPI application. The React client makes ordinary JSON and file requests, then uses AI SDK `useChat` with `DefaultChatTransport` for the POST that streams a Turn. The browser does not need a Fleet-specific SSE parser, a WebSocket, or a server-side chat proxy.

- [Endpoint reference](api--endpoints) covers probes, Sessions, messages, files, Memories, Skills, models, and Settings.
- [Streaming and replay](api--sse-streaming) covers the chat payload, frame types, Stop, and what a refresh can recover.
- [Security and trust boundaries](security) covers the deployment-wide bearer token, provider access, and reporting.

## Access

`GET /healthz` and `GET /readyz` do not require a bearer token. All `/api` routes use the same check: if the backend starts with `FLEET_API_BEARER_TOKEN` set to a non-empty secret, send `Authorization: Bearer <token>`. Absent or invalid credentials then return `401` with `WWW-Authenticate: Bearer`. The default is unset, which disables this check; an explicitly empty value is not equivalent to leaving it unset, and no submitted token can satisfy it. The token is deployment-wide, not scoped to a user, Session, or operation. See [Getting started](overview--getting-started) for the local development setup.

For cross-origin browser requests, `FLEET_CORS_ORIGINS` defaults to `http://localhost:5173`. CORS allows `GET`, `POST`, `PATCH`, and `DELETE`, permits `Authorization` and `Content-Type` request headers, and exposes the AI SDK stream header. CORS is not authentication. The browser API client uses relative URLs and adds a bearer header when the tab has a token.

## State and request lifetime

FastAPI workers share no in-memory Session state. Postgres stores Sessions, Runs, message snapshots, file metadata, Memories, and workspace overrides. A partial unique index allows only one running Root Run per Session across workers; the worker semaphore limits concurrent Turns on each worker, not across the deployment. Workers use short database transactions rather than keeping a transaction open for the stream. Daytona holds workspace bytes and provides fresh Python contexts for Runs. Optional MLflow tracing is separate from the chat transport and transcript.

See [Architecture](overview--architecture), [Persistence](systems--persistence), [Sandbox lifecycle](systems--sandboxes), and [Web client](systems--web-client).

**Source:** `backend/src/fleet_rlm/api.py`, `backend/src/fleet_rlm/config.py`, `backend/src/fleet_rlm/db.py`, `frontend/src/lib/api.ts`, and `frontend/src/lib/chat-stream.ts`.
