# Providers and models
Active contributors: Zachary Bensalem

## Purpose

Fleet stores LLM providers in Postgres, encrypting API keys on the host, and resolves three model roles (primary, sub-LLM, decision) plus a per-session primary override. A local-only ChatGPT plan integration adds subscription-backed models without storing keys. Provider administration routes are protected by a separate administrator token.

## Directory layout

- `backend/src/fleet_rlm/llm_registry.py` — dialect registry, Fernet encryption, SSRF guard, `/models` probing, DSPy LM construction, reasoning-effort tables, `RoleModelConfig`, `settings_lm`, `resolve_decision_lm`.
- `backend/src/fleet_rlm/http/providers.py` — provider CRUD, probe, model refresh, ChatGPT plan routes and `callback_router`.
- `backend/src/fleet_rlm/chatgpt_plan.py` — local ChatGPT OAuth and inference engine.
- `backend/src/fleet_rlm/db/providers.py` — provider records, model locks, provider-deletion guards.
- `backend/src/fleet_rlm/http/models.py` — interactive model resolution, session overrides, OpenAI-compatible adapter selection.
- `frontend/src/components/agent/ModelPicker.tsx`, `ModelSelector.tsx`, `ChatGPTPlanSettings.tsx` — composer picker and plan controls.
- `frontend/src/components/optimization/ProvidersSection.tsx`, `ModelCombobox.tsx` — Settings provider management and model selection.

## Key abstractions

| Concept | Where | Meaning |
| --- | --- | --- |
| `LLMProvider` | `backend/src/fleet_rlm/db/models.py` | Provider row: `name`, `dialect`, `api_mode`, `base_url`, `api_key_ciphertext`, `api_key_hint`, `default_model`, `cached_models_json`, `last_tested_at`. |
| `ProviderDialect` / `ProviderApiMode` | `backend/src/fleet_rlm/config.py` | Dialect and wire-format literals, mirrored by database check constraints. |
| `ProviderDialectSpec` | `backend/src/fleet_rlm/llm_registry.py` | Per-dialect defaults: base URL, auth scheme, key/URL requirements, models path, API-mode support. |
| `RoleModelConfig` | `backend/src/fleet_rlm/llm_registry.py` | Frozen host-only role credentials shared with optimization workers. |
| `ChatGPTPlan` | `backend/src/fleet_rlm/chatgpt_plan.py` | Local OAuth profile store and `dspy.LM` engine. |
| `LLMProviderView` | `backend/src/fleet_rlm/http/providers.py` | API representation exposing `has_api_key` and `api_key_hint`, never the key. |
| `ModelCatalog` / `ChatModel` | `backend/src/fleet_rlm/http/settings.py`, `backend/src/fleet_rlm/http/models.py` | Listing and resolved model with supported reasoning efforts. |

## How it works

```mermaid
graph TD
    UI["Settings → Providers"] -->|admin token| PR["http/providers.py"]
    PR -->|validate base URL| SSRF["validate_endpoint_url (DNS SSRF guard)"]
    PR -->|encrypt key| Fernet["encrypt_secret (Fernet, key from FLEET_CREDENTIALS_ENCRYPTION_KEY)"]
    PR --> DB["llm_providers"]
    PR -->|probe /models| Prov["fetch_provider_models (no redirects, 2 MiB cap)"]
    Chat["Chat turn"] --> Resolve["http/models.py resolution"]
    Resolve --> DB
    Resolve -->|decrypt key| Fernet
    Resolve --> LM["build_dspy_lm (dspy.LM)"]
    Resolve --> Plan["chatgpt_plan.build_lm (loopback only)"]
```

### Dialects

`PROVIDER_DIALECTS` defines eleven dialects:

| Dialect | Default base URL | Auth | Requires key | Requires base URL | API mode |
| --- | --- | --- | --- | --- | --- |
| `openai` | `https://api.openai.com/v1` | bearer | yes | no | yes |
| `openai_compatible` | none | bearer | no | yes | yes (default `chat`) |
| `anthropic` | `https://api.anthropic.com/v1` | `x-api-key` | yes | no | no |
| `gemini` | `https://generativelanguage.googleapis.com/v1beta` | `x-goog-api-key` | yes | no | no |
| `openrouter` | `https://openrouter.ai/api/v1` | bearer | yes | no | no |
| `xai` | `https://api.x.ai/v1` | bearer | yes | no | no |
| `groq` | `https://api.groq.com/openai/v1` | bearer | yes | no | no |
| `deepseek` | `https://api.deepseek.com` | bearer | yes | no | no |
| `ollama` | `http://localhost:11434/v1` | bearer | no | no | no (default `chat`) |
| `vllm` | `http://localhost:8000/v1` | bearer | no | no | no (default `chat`) |
| `typesafe` | `https://api.typesafe.ai` | bearer | yes | no | no (`/v1/models`) |

`_format_model_and_type` converts a stored model id into a DSPy route. OpenAI-compatible and OpenAI models resolve to `openai-chat:<id>` (chat) or `openai:<id>` / `openai:/<id>` (responses with namespaced ids), with `model_type` set to `chat` or `auto`. Other dialects resolve to `<prefix>:<id>` where prefix is the dialect (`openai` for `openai_compatible`). Gemini strips a leading `models/`. `settings_lm` forces `model_type="chat"` for `openai/` or `openai:` names when a model gateway `llm_base_url` is configured, because gateways reject Responses history. Keyless registered providers send the placeholder `fleet-keyless` so DSPy never falls back to host provider env keys.

### Key encryption and rotation

API keys are encrypted with Fernet. `encrypt_secret` accepts either a valid Fernet key or a passphrase of at least 16 characters, deriving a key with PBKDF2-HMAC-SHA256 (600,000 iterations) and a random 16-byte salt; the stored ciphertext is prefixed `v1.<salt hex>.` so the salt travels with the ciphertext. `FLEET_CREDENTIALS_ENCRYPTION_KEY` must be present on every worker and be backed up with the database. Creating a provider with a key without this setting returns 400. `mask_secret_hint` produces a safe write-only hint (known prefixes plus the last four characters).

Rotation: save a new key on the provider row, or clear it. Changing the endpoint (`base_url` or `dialect`) with a saved key requires replacing or clearing the key in the same request, or returns 422. Updating the key or endpoint clears the model cache and `last_tested_at`. Decryption failures are reported as `CredentialEncryptionError`; a probe returns `ok=false` with the error text, and model resolution fails with a 400/502 as applicable. `scrub_secrets` strips submitted keys from error text.

### SSRF guard

`validate_endpoint_url` requires http(s), rejects embedded credentials, query strings and fragments, normalises the path, and resolves the hostname with `socket.getaddrinfo`. It always blocks metadata hostnames, link-local, unspecified, multicast, reserved ranges and AWS IPv6 IMDS. Loopback, RFC1918, CGNAT and IPv6 unique-local addresses are blocked unless `FLEET_ALLOW_PRIVATE_LLM_ENDPOINTS=true`. Plain `http` is only allowed for `localhost`, `127.0.0.1` and `::1`. The same resolver guards `validate_database_url`.

### `/models` discovery

`fetch_provider_models` validates the endpoint with the SSRF guard, sends the dialect's auth header, forbids redirects, caps the response at 2 MiB, applies an 8-second timeout by default, and normalises the payload: `data` for OpenAI-style, `models` for Gemini (keeping only `generateContent` models), filtering non-text models and validating ids against whitespace/control characters. Labels prefer `display_name` then `name`.

Provider routes:

| Route | Auth | Behaviour |
| --- | --- | --- |
| `GET /api/optimizations/providers` | workspace | Lists providers, dialects, `encryption_configured`, `allow_private_endpoints`. |
| `POST /api/optimizations/providers` | provider admin | Create provider; validates base URL, encrypts key, unique name (409). |
| `PATCH /api/optimizations/providers/{id}` | provider admin | Update with optimistic `expected_updated_at`; key rotation rules; clears cache on endpoint/key change. |
| `DELETE /api/optimizations/providers/{id}` | provider admin | Refuses if referenced by workspace defaults, an active promotion, a session override or an active optimization job. |
| `POST /api/optimizations/providers/probe` | provider admin | Dry-run `/models` for a dialect or stored provider. |
| `POST /api/optimizations/providers/{id}/models` | provider admin | Fetch and cache models, stamp `last_tested_at`. |

Model listing caches live in `cached_models_json`; `cached_models()` validates entries into `LLMProviderModelItem`.

### Provider administration and tokens

`backend/src/fleet_rlm/http/dependencies.py` computes an access level for every `/api` request: `local` (direct loopback, no shared deployment, no workspace token, no admin token), `workspace`, or `provider_admin`. Shared deployments require both `FLEET_API_BEARER_TOKEN` and a distinct `FLEET_PROVIDER_ADMIN_TOKEN`, enforced by a `Settings` validator. `require_provider_admin` allows `provider_admin` access, or `local` access when no admin token is configured; otherwise 403. In **Settings → General** the administrator token can be entered and stored in the browser. Non-loopback workspace access requires HTTPS.

### Model roles and resolution

Three roles are resolved from effective settings:

- Primary (`llm_model`) and sub (`sub_llm_model`): if the value is `provider/<id>/<model>`, `_registered_chat_model` validates the provider URL, decrypts its key (or uses `fleet-keyless`) and builds a `dspy.LM`. Otherwise it uses `settings_lm` or the cached root LM built at startup. The default OpenAI gateway path uses `llm_api_key` and `llm_base_url`.
- Decision (`decision_model`): `typesafe:jev...` or a `typesafe` provider; `_request_decision_lm` builds a registered model or `dspy.LM`. `resolve_decision_lm` reuses the current DSPy LM when it already matches.

A session's `model_override` replaces the primary choice for that session. Its `reasoning_override` stores `{model, effort}` and is applied only when the stored model id matches the resolved model and the effort is in `ChatModel.efforts`.

### Session model overrides and reasoning effort

`GET /api/chat-model` and `GET /api/sessions/{id}/chat-model` return a `ChatModel` (id, label, `efforts`, current `effort`) with `Cache-Control: private, no-store`. `efforts` comes from `chat_reasoning_efforts`, keyed by dialect and exact model, and is empty for custom base URLs. Tables cover `openai`, `anthropic`, `gemini`, `xai`, `deepseek`, `openrouter`, and ChatGPT plan models. `_applied_effort` returns the stored effort only when both model and effort still match.

`PATCH /api/sessions/{id}` validates a `chatgpt/...` model override only on local loopback (403 otherwise), locks any referenced provider, and verifies the reasoning effort against the current resolved model: a stale model id returns 409 ("The active model changed") and an unsupported effort returns 422. Changing `model_override` clears `reasoning_override` when the model changed and keeps it when unchanged. Migration `0011_session_reasoning_override` adds `sessions.reasoning_override`; `sessions.model_override` dates from `0001_initial_schema`.

### ChatGPT plan (local only)

`ChatGPTPlan` writes `credentials.json` and `chatgpt-models/defaults.json` under `~/.config/fleet-rlm/` (owner-only directories, `0o600` lock files, atomic replace) when `FLEET_CHATGPT_PLAN_ENABLED=true`. A `Settings` validator rejects that flag on shared deployments. Routes: `GET /api/chatgpt`, `POST /api/chatgpt/authorize`, `POST /api/chatgpt/profiles/{id}/select`, `.../models`, `.../sign-out`, `PATCH /api/chatgpt/defaults`. All except the status route require the provider admin token and a loopback request. The OAuth callback `GET /auth/chatgpt/callback` is mounted outside `/api` (`callback_router`); it accepts only `127.0.0.1:8000`, no proxy headers, and a single-use state. Plan model references use `chatgpt/<profile_id>/<model>`; `build_lm` returns a `dspy.LM` backed by a custom sync/async engine calling the OpenAI Responses endpoint with the stored access token. Plan models support text chat; tool calls or non-text parts raise `PlanError`. Plan models are rejected in workspace settings overrides and must be set through plan defaults.

### Browser components

`ModelSelector` lazily imports `ModelPicker` (a combobox over `GET /api/models`) with search, "Workspace default", and status messages for `unavailable`/`unconfigured`. `SessionWorkspace` renders a thinking-effort select when the resolved model exposes efforts and saves it through `onChatSettingsChange`. `ProvidersSection` lists providers with dialect badge, API mode, key hint, default model, refresh-models action and delete confirmation; its form presets defaults per dialect, enforces encryption presence, probes `/models`, and warns when private endpoints are disabled for Ollama/vLLM. `ChatGPTPlanSettings` handles connect, select profile, reconnect, refresh models, sign out and plan defaults. `ModelCombobox` (used by optimization launch forms) supports typed custom ids plus refresh of cached models.

## Integration points

- Settings overrides and decision-model validation: `features/deployment-settings.md`.
- Provider credential handling in the security model: `security.md`.
- Optimization jobs consuming `RoleModelConfig`: `systems/optimization.md`.
- Chat stream model use: `features/turns.md` and `api/sse-streaming.md`.

## Key source files

| Path | Role |
| --- | --- |
| `backend/src/fleet_rlm/llm_registry.py` | Dialects, SSRF, encryption, models probing, DSPy LM factory. |
| `backend/src/fleet_rlm/http/providers.py` | Provider admin routes and ChatGPT routes. |
| `backend/src/fleet_rlm/chatgpt_plan.py` | Local ChatGPT OAuth profiles and inference. |
| `backend/src/fleet_rlm/db/providers.py` | Provider persistence, locking, deletion guards. |
| `backend/src/fleet_rlm/http/models.py` | Role resolution, session overrides, effort tables. |
| `backend/src/fleet_rlm/http/workspace.py` | `PATCH /api/sessions/{id}` model and reasoning validation. |
| `frontend/src/components/agent/ModelPicker.tsx` | Composer model catalog picker. |
| `frontend/src/components/optimization/ProvidersSection.tsx` | Provider management UI. |

## Entry points for modification

- Add a dialect: `PROVIDER_DIALECTS` in `backend/src/fleet_rlm/llm_registry.py`, the `ProviderDialect` literal in `backend/src/fleet_rlm/config.py`, the `LLMProvider` check constraint (migration) and `_build_models_request` parsing.
- Change SSRF policy: `_ALWAYS_BLOCKED_NETWORKS`, `_PRIVATE_NETWORKS`, `_check_ip_allowed`.
- Change reasoning efforts: `_REASONING_EFFORTS` and `_OPENAI_EFFORTS` in `backend/src/fleet_rlm/llm_registry.py`.
- Change provider API fields or guards: `LLMProviderCreate`/`LLMProviderUpdate` and `delete_llm_provider`.
- Change ChatGPT plan constraints: `_local_chatgpt` and `require_provider_admin` in `backend/src/fleet_rlm/http/dependencies.py`, and `Settings.require_shared_credentials`.
