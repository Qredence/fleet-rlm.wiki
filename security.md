# Security
Active contributors: Zachary BENSALEM


fleet-rlm is a bring-your-own-key (BYOK) backend. There is no login and no API authentication: one deterministic process-local User and Workspace scope is assumed, and the local API accepts no Authorization header or synthetic identity header. The security model therefore rests on three boundaries: keeping server secrets out of client responses, bounding what public events expose, and keeping the dependency tree patched.

## Purpose

The backend runs provider code on behalf of an operator and streams evidence back to a client, so the trust boundaries are what matter. Server-level secrets (Gemini or OpenCode keys, Daytona keys, MLflow tokens) must never reach an authenticated user. Client-facing prepare and startup errors must be sanitized, not echoed raw. Public RuntimeEvents and tool events must expose only bounded allowlisted metadata. And the dependency graph must stay free of known vulnerabilities through pinned overrides and CI checks.

## How it works

```mermaid
flowchart TD
    REQ[client request, no Authorization header] --> BYOK[deterministic process-local User + Workspace scope]
    BYOK --> TURN[Turn lifecycle]
    TURN --> FAIL[provider / transport failure]
    FAIL --> DIAG[normalize_turn_failure closed public message]
    TURN --> EV[RuntimeEvent / tool event projection]
    EV --> ALLOW[bounded allowlisted metadata only]
    TURN --> ART[Artifact Candidate publication]
    ART --> COMMIT[atomic Turn Commit only]
    DEPS[uv override-dependencies pins] --> DEPSCAN[pip-audit + bandit in check-security]
```

Failure normalization in `src/fleet_rlm/observability/failure_diagnostics.py` walks the exception cause chain and returns a closed diagnostic: a cause type, a provider status category, and a sanitized message. Provider exceptions never cross the `daytona/` boundary into routes or public events. MLflow trace payloads are sanitized and bounded before export, so engineering traces never carry credentials, provider paths, or prompt dumps.

## Key details

- BYOK local scope: the loopback-only settings API accepts no Authorization or synthetic identity headers and never displays `.env` values. It edits only non-secret TOML policy for the next restart.
- Credential policy: never leak server-level secrets (Gemini/OpenCode keys, Daytona keys) to authenticated users. Client-facing prepare and startup errors are sanitized; the raw `str(exc)`, stack traces, credentials, and Daytona/provider internals are never exposed.
- Closed messages: provider and transport failures produce closed public messages. Tool event views expose only bounded allowlisted metadata; a Tool with no declared view exposes no arguments or results.
- Daytona SDK confinement: all Daytona SDK imports live in `src/fleet_rlm/daytona/`; no other module imports the SDK.
- Artifact and memory safety: delete operations never recurse or follow symlinks, and support `expected_sha256` preconditions. Artifact Candidates remain private until byte promotion and atomic Turn Commit succeed. Orphan bytes may be GC-eligible but never become public rows or public success claims.
- MLflow trace safety: span inputs, outputs, and attributes are sanitized before export, with readable content bounded to `trace_content_max_chars` (default 10000). Public `traceId` exposure is limited to optional `messageMetadata` on existing `start`/`finish` SSE chunks, never a new event kind or a credential-bearing payload.
- Dependency security: `make check-security` runs `uvx pip-audit` with three documented ignores (`GHSA-5239-wwwm-4pmq` Pygments, `CVE-2026-3219` pip 26.0.1, `CVE-2025-69872` DiskCache) plus `uvx bandit -q -r src/fleet_rlm -x tests -lll`.
- Pinned floors: `[tool.uv] override-dependencies` forces patched releases for aiohttp, idna, mako, gitpython, starlette, litellm (>=1.87.0, closing 7 CVEs), and urllib3. `tests/unit/test_litellm_invariant.py` enforces that litellm remains a transitive dependency only, never imported from `src/`.
- Vulnerability reporting: `SECURITY.md` documents supported versions (0.4.x) and a responsible-disclosure contact (`contact@qredence.ai`) with acknowledgment and assessment targets. `.github/dependabot.yml` keeps dependencies up to date.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/observability/failure_diagnostics.py` | Sanitized closed failure diagnostics at transport boundaries. |
| `src/fleet_rlm/observability/tracing.py` | MLflow span sanitization and trace content bounds. |
| `src/fleet_rlm/daytona/errors.py` | Provider error classification and message sanitization. |
| `src/fleet_rlm/artifacts/` | Candidate validation and atomic publication policy. |
| `src/fleet_rlm/files/` | Workspace write/delete/edit with checksum preconditions. |
| `Makefile` | `check-security` (pip-audit + bandit) target. |
| `pyproject.toml` | `[tool.uv] override-dependencies` patched floors. |
| `tests/unit/test_litellm_invariant.py` | Enforces litellm transitive-only. |
| `SECURITY.md` | Supported versions and disclosure policy. |
| `.github/dependabot.yml` | Dependency update automation. |

The local authentication scope is described in [BYOK](features--byok), and the sanitized failure diagnostics and trace protection are covered in [Observability](systems--observability).
