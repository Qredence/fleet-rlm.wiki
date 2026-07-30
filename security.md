# Security

fleet-rlm follows a bring-your-own-key model: every credential lives in the process environment, is named indirectly by the selected `config/fleet.toml` profile, and is never returned by any API. The codebase enforces this through closed error sanitization, loopback-only admin surfaces, bind-time guards, and a dependency CVE floor. Vulnerability reports go to `contact@qredence.ai` per `SECURITY.md`.

## Trust boundaries and the BYOK model

- Profiles reference secrets by environment-variable name only (`api_key_env`, `base_url_env`, `database_url_env` in `config/fleet.toml`). Values are resolved at startup from env or `.env`; ambient selector variables like `FLEET_CONFIG_PROFILE` are ignored.
- The local API has no authentication. `src/fleet_rlm/api/local_scope.py` derives one deterministic process-local User and Workspace via `uuid5`, and routes accept no `Authorization` header or synthetic identity headers.
- Daytona SDK imports are confined to `src/fleet_rlm/daytona/`, so provider clients cannot leak into route or persistence layers. Live verifier scripts such as `scripts/live_daytona_verify.py` keep credentials out of Sandboxes and write bounded local evidence.
- Databricks auth for managed MLflow stays on the standard `DATABRICKS_HOST` / `DATABRICKS_TOKEN` SDK conventions; trace configuration in `src/fleet_rlm/observability/tracing.py` bridges those two variables only when dotenv supplied them and never logs values.

## Sanitization rules

`src/fleet_rlm/rlm/sanitize.py` is the single redaction module.

- `sanitize_public_error()` converts exceptions into closed client messages. Typed errors keep their `public_message`; everything else is stripped of tokens, secret-shaped assignments, DSNs, host paths, prompt dumps, and stack noise, capped at 240 characters, and collapses to `Turn failed` when a traceback survives. Raw `str(exc)`, stack traces, credentials, and provider internals never reach a client.
- `sanitize_public_text()` and `sanitize_public_value()` bound and redact model-authored detail, redacting sensitive structured keys (`*_api_key`, `*_token`, and siblings) wholesale.
- `validate_declared_public_value()` fails closed: a declared Turn output containing real credentials, connection strings, private paths (outside the `/home/daytona/fleet` volume root), stack dumps, or system-prompt material rejects the Turn rather than rewriting the output.
- `truncate_head_tail()` bounds sandbox output for the code-repair loop without redacting it, because that text is internal model input, not public evidence.

## Loopback-only surfaces and bind safety

- `/api/settings` reads and patches non-secret TOML policy. Every route in `src/fleet_rlm/api/routes/settings.py` depends on `require_loopback_client`, which rejects non-loopback peers and also rejects requests carrying `x-forwarded-for` or `forwarded` headers so a local reverse proxy cannot make remote clients appear local.
- `src/fleet_rlm/cli/bind_safety.py` `require_safe_bind_host()` refuses to bind the unauthenticated API beyond loopback (`localhost`, `127.0.0.1`, `::1`, or any loopback literal) unless the operator passes an explicit `--allow-non-loopback-bind` opt-in. The docstring states why: a wildcard bind would expose Sessions, workspace operations, Attachments, Artifacts, and BYOK model execution to the network.
- Volume path safety lives in `src/fleet_rlm/files/volume_paths.py`: mount paths must be absolute, non-root, and free of traversal, and path ids must be UUID-shaped tokens with no separators, so ids cannot escape the Fleet volume root.

## Dependency CVE policy

`pyproject.toml` `[tool.uv] override-dependencies` pins patched floors that upstream metadata does not yet require: `litellm>=1.87.0` (DSPy's transitive dependency, not a direct import), `aiohttp>=3.13.4`, `idna>=3.16`, `mako>=1.3.12`, `gitpython>=3.1.50`, `starlette>=1.3.1`, `urllib3>=2.7.0`, and `python-dotenv>=1.2.2`. Each override carries a comment naming the advisory it addresses. `make check-security` runs `uvx pip-audit` with three explicitly commented ignores (Pygments GHSA-5239-wwwm-4pmq, the pip runtime CVE-2026-3219, and DiskCache CVE-2025-69872) and `uvx bandit -q -r src/fleet_rlm -x tests -lll`. The same audit runs in the release pipeline preflight, so unpatched CVEs block a release.

## Artifact verification

Release artifacts are verified before publish: `scripts/validate_release.py wheel` requires the backend modules and bundled Skill files inside the wheel and forbids frontend payloads, and `twine check` validates the distributions. The release pipeline smoke test installs the built wheel fresh and serves `/health` from it. Publishing uses GitHub OIDC trusted publishing, so no static PyPI token exists to leak.

## What the API deliberately never exposes

- Credential values, provider keys, or `.env` contents, even to loopback callers.
- Raw exception text, stack traces, or Daytona/provider internals in prepare, startup, or Turn errors.
- Tool arguments or results outside a bounded allowlisted metadata view; Tools without a view expose nothing.
- New surfaces for observability: `traceId` may appear only as optional `messageMetadata` on existing SSE `start`/`finish` chunks, never as a credential-bearing payload or a new RuntimeEvent kind.

## Next steps

- [Deployment](deployment) — release gates and environment variables
- [Overview: Architecture](overview--architecture) — how a Turn crosses these boundaries
