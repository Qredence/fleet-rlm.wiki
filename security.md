# Security and trust boundaries

Fleet-RLM treats the host backend as the trust anchor. The browser and the Daytona sandboxes are less trusted. This page describes the boundaries, credentials, authentication rules, input validation, and known advisories. The repository policy is in `SECURITY.md`.

## Trust boundaries

```mermaid
graph LR
    Browser["Browser<br/>(holds bearer token in sessionStorage)"] -->|HTTPS, bearer token| API["FastAPI host<br/>(all secrets live here)"]
    API -->|encrypted keys, DB URLs| PG["Postgres 18"]
    API -->|S3 endpoint + keys| S3["Object storage"]
    API -->|scoped sandbox token| Daytona["Daytona API"]
    API -->|scoped sandbox token| Sandbox["Sandbox VM<br/>(no host credentials)"]
    API -->|LLM, decision model| Providers["Model providers / ChatGPT plan"]
    Sandbox -->|workspace files only| API
```

- **Host backend.** Owns all database, storage, Daytona, and model credentials. `Settings` in `backend/src/fleet_rlm/config.py` uses `SecretStr` and `hide_input_in_errors=True`.
- **Sandbox.** Receives only the task inputs and Skills; the interpreter communicates with the host through its own transport. `backend/src/fleet_rlm/interpreter/sandbox.py` notes that the SDK sends only sandbox tokens to the toolbox, never the API key. Model, database, and storage credentials stay on the host.
- **Browser.** Holds one bearer token in session storage (`fleet-rlm.bearer-token`). It talks only to the API.
- **Object storage.** Private bucket; objects are accessed through the host with checksum verification (`backend/src/fleet_rlm/storage.py`).

## Authentication and authorization

`backend/src/fleet_rlm/http/dependencies.py`:

- **Local mode.** Direct loopback requests pass without a bearer token when no workspace token is configured. Health probes are unauthenticated by design. The policy asks that development servers stay on loopback and not be exposed through public proxies.
- **Workspace access.** When `FLEET_API_BEARER_TOKEN` is configured, `/api` requests require `Authorization: Bearer <token>`. The comparison uses `secrets.compare_digest`. Non-loopback requests without valid credentials are rejected.
- **Provider administration.** Provider writes and OpenAI ChatGPT plan connect/profiles require `require_provider_admin`. On a shared deployment this requires `FLEET_PROVIDER_ADMIN_TOKEN`; on loopback with a workspace token set, the admin token is also required. Admin token accepts only the admin bearer, not the workspace bearer.
- **Shared deployment validation.** `FLEET_SHARED_DEPLOYMENT=true` requires both tokens to be non-empty and different. `FLEET_CHATGPT_PLAN_ENABLED=true` is rejected in that mode.
- **CORS.** `_SettingsCORS` middleware restricts browser origins to `FLEET_CORS_ORIGINS` (defaults to `http://localhost:5173`).

## Credential handling

- **Provider keys.** Stored encrypted in `llm_providers.api_key_ciphertext` with Fernet (`FLEET_CREDENTIALS_ENCRYPTION_KEY`, accepting a Fernet key or passphrase of at least 16 characters). API responses only expose a hint. Keys are decrypted host-side when building LM roles (`backend/src/fleet_rlm/llm_registry.py`). Optimizer workers receive provider credentials and database URLs in separate private job files with owner-only permissions.
- **ChatGPT plan tokens.** Local files under `~/.config/fleet-rlm/chatgpt/credentials.json` and `chatgpt-models/defaults.json`, owner-only, never on a shared deployment (`backend/src/fleet_rlm/chatgpt_plan.py`).
- **Database URLs.** Postgres URLs are typed as `SecretStr`. `config.database_url_secrets` extracts URLs and passwords for exact-match redaction.
- **Redaction.** `config.scrub_secrets`, `_SECRET_SCAN_RE`, and `_LOG_SECRET_RE` cover provider key patterns, database URLs with credentials, bearer tokens, private keys, and common query-string secrets. `backend/src/fleet_rlm/activity.py` (`redact_evidence`, `evidence_secrets`), `backend/src/fleet_rlm/tracing.py`, `tracing.payload`, and log filters apply them to logs, traces, transcripts, and optimizer logs.

## Input validation and isolation

- **Paths and names.** Workspace paths use `safe_workspace_component` (no traversal, no unsafe components). Upload filenames must be safe components; the `files/inline-message-` prefix is reserved. Project paths must be under `sources/`, `results/`, or `notes/`. Skill install accepts only generated `artifacts/.../SKILL.md` artifacts with matching SHA-256 and a 64 KiB cap.
- **Body limits.** The app limit is 1 MiB; chat can raise it via `FLEET_CHAT_MAX_BODY_BYTES` (3 MiB example in docs); uploads 100 MiB; dataset upload 10 MiB. Request validation maps extra fields and hides internal error text.
- **Project publication.** Versioned project files verify bytes outside SQL, bind request IDs and expected head IDs, and reject stale or conflicting writes with 409/410/412. Content digests (`sha256`) and sizes are checked before committing.
- **Artifact publication.** Scans are bounded (10,000 entries, 2 GiB, 64 nested directories) and publication enforces per-turn file/byte limits; violations fail the batch rather than silently publishing partial output. A rejected publication discards the uncommitted answer.
- **SSRF guard.** `backend/src/fleet_rlm/llm_registry.py` blocks private and loopback LLM/provider endpoints unless `FLEET_ALLOW_PRIVATE_LLM_ENDPOINTS=true`.
- **Sandbox isolation.** Each session has a private workspace reconciled from the manifest at turn start; uncommitted scratch files and symlinks are removed, and only files matching committed size and digest are retained (`backend/src/fleet_rlm/workspace_files.py`). Each delegated run gets a fresh interpreter so variables never leak across runs.
- **Evidence bounds.** Activity evidence is redacted, capped at 16 KiB per row and 128 KiB per turn, and filters fields matching private patterns (credentials, reasoning, system prompts, memories, history). Trace capture caps payloads at 16 KiB per input/output and omits exception bodies and binary attachments. Trace links verify experiment, session, and run tags before returning spans.

## Database and response security

- SQL uses SQLAlchemy parameter binding. Locking is fenced in Postgres (single-writer partial unique index on running roots, active optimization job index, active promotion index, project/session lock order).
- Memory search uses Postgres full-text search with a fallback fallback; queries are bounded by limit (max 100 with search, 500 list).
- Error responses avoid leaking internals: Daytona errors return 502 "Workspace service unavailable"; storage failures 503; validation messages are collapsed.

## Secrets in the sandbox and logs

- Sandboxes install packages only with `uv`; `pip` is replaced by a script that fails with a message (`backend/snapshot/Dockerfile`).
- MLflow capture policy in `backend/src/fleet_rlm/tracing.py` records error classes and omits exception bodies, stacks, and binary attachments. `FLEET_MLFLOW_FULL_TRACE_CAPTURE=true` retains task/context/output for synthetic replay and requires a dedicated experiment name.
- Known advisory: DiskCache 5.6.3 is a DSPy dependency and is reported as GHSA-w8v5-vhqr-4h9v. DSPy 3.5.0 uses a restricted deserializer for its response cache; do not opt out with `restrict_pickle=False` or load untrusted cache files, and keep `DSPY_CACHEDIR` writable only by the service account.

## Reporting vulnerabilities

Report privately to `contact@qredence.ai` with sanitized steps, impact, and optional fixes. Do not open a public GitHub issue for security vulnerabilities. See `SECURITY.md` for the response timeline.

## Related pages

- [Configuration](reference--configuration)
- [Persistence](systems--persistence)
- [Optimization](systems--optimization)
- [Tracing](how-to-monitor--tracing)
- [Deployment](deployment)
