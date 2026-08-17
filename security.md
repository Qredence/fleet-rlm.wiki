# Security

Fleet-RLM's security model is a single-operator, bring-your-own-key backend with no
authentication surface of its own. The design keeps secrets out of every API response,
binds the service to loopback by default, runs all model-generated code inside a Daytona
sandbox, and bounds or validates everything that crosses the host boundary. The reporting
process lives in `SECURITY.md` (email `contact@qredence.ai`, no public issues for
vulnerabilities).

## Threat model

The assumed attacker is whoever or whatever can reach an exposed Fleet process or feed
content into it: a malicious URL fetched by a Tool, a crafted filename in an upload, or
model-generated code that tries to touch the host. The assumed defender boundary is the
host process plus the operator's own Daytona account. Multi-tenant isolation is out of
scope by design: one process, one operator, one workspace namespace. If Fleet is exposed
beyond loopback, an operator-owned auth layer must sit in front of it; see
[BYOK](features--byok) for the isolation rationale.

## Secrets and error hygiene

- `config/fleet.toml` profiles name environment variables; only variables explicitly
  referenced by the selected profile are resolved. Unreferenced ambient variables never
  reach provider clients, and ambient selectors (`FLEET_CONFIG_PROFILE`,
  `FLEET_RUN_ENVIRONMENT`) are ignored.
- Public API errors are sanitized: Run preparation, startup, and provider failures
  return closed public messages and never raw `str(exc)` provider internals, stack
  traces, or credentials. Typed validation errors (for example
  `AttachmentValidationError` in `src/fleet_rlm/api/routes/attachments.py`) carry fixed
  public strings; unknown failures collapse to generic 503s such as "Attachment storage
  is unavailable".
- Tool event views are fail-closed allowlists. `ToolEventView` in
  `src/fleet_rlm/rlm/tool_observer.py` projects only declared bounded metadata
  (`bound_event_text` caps structural values at 256 chars); tools without a view expose
  no arguments or results to SSE, traces, or the TUI.

## No-auth local API and bind safety

The local API accepts no `Authorization` header and no synthetic identity headers.
`src/fleet_rlm/api/local_scope.py` installs one deterministic process-local scope
(fixed `user_id`/`workspace_id` via `uuid5`), and the settings API is loopback-only via
`require_loopback_client`. Because there is no auth, binding matters:
`src/fleet_rlm/cli/bind_safety.py` rejects any non-loopback bind host unless the
operator passes `--allow-non-loopback-bind` deliberately. Raising `UnsafeBindError` at
bind time prevents casually exposing sessions, workspace operations, and BYOK model
execution on a network interface.

## Filesystem and upload protections

- Attachment names pass through `sanitize_filename` in `src/fleet_rlm/files/safety.py`:
  path-shaped input (`/`, `\`, `..`) is rejected before basename extraction, names must
  match a 255-character allowlist regex, and hidden dotfiles are refused. Uploads are
  size-capped at 10 MiB (`DEFAULT_MAX_BYTES`), and empty or negative sizes fail.
- Session Workspace paths pass `normalize_workspace_path` in
  `src/fleet_rlm/files/workspace_validation.py`: relative POSIX only, no `\`, NUL, or
  relative components, a reserved `.fleet` segment is refused, and paths are bounded at
  8 segments, 255 bytes per segment, 1 024 bytes total. Lexical validation happens
  without filesystem normalization, so no symlink or canonicalization trick can widen a
  path.
- Mutating workspace tools (`delete_workspace_path`, `edit_workspace_text`, and the
  `delete_project_path`/`edit_project_text` pairs) target regular files and empty
  directories only, never follow symlinks, and fail closed on FIFOs and other
  non-regular nodes. Optional `expected_sha256` checksum preconditions guard writes,
  edits, and deletes against clobbering content that changed since the caller read it;
  compare-and-mutate happens inside one mounted Workspace Agent operation with inode
  revalidation, closing the cross-sandbox TOCTOU window.

## URL tool SSRF defenses

`src/fleet_rlm/files/url_tool.py` keeps public-text retrieval behind the host. Before
any bytes move, `_public_address` resolves the host and requires every resolved address
to be globally routable (`ipaddress.is_global`), rejecting loopback, private, and
link-local targets. Redirects are capped at 3 and re-canonicalized, fetches are bounded
by a 10-second timeout, 64 KiB read chunks, an allowlist of text media types, and
per-response byte caps; the session source cache is bounded at 64 entries and 64 MiB
total. The `urllib3` client is configured not to inherit ambient proxy settings.

## Memory and skill injection guardrails

Workspace Memory (`memory/MEMORIES.md`) rows get one addressable id; duplicates fail
closed, and `remember` is idempotent for the same record, so a model cannot corrupt the
log by replaying appends. Each Turn receives only a bounded 4 KiB memory digest.
Bundled Skills can supply the model instructions and manifest-declared UTF-8 resources
through `load_skill` and `read_skill_resource` only; they can never register executable
tools, so a Skill document is not a code-execution vector. See
[Skills](systems--skills).

## Sandbox and dependency containment

All `dspy.RLM`-generated code executes inside a Daytona sandbox interpreter, not on the
host; the host only wraps bounded Tools and observes the interpreter boundary. Daytona
SDK imports are confined to `src/fleet_rlm/daytona/`, checked by
`scripts/check_codebase_tree.py`. On the dependency side, `pyproject.toml`
`override-dependencies` pins `litellm>=1.87.0` (DSPy 3.3.x's transitive metadata pins
older releases affected by 7 CVEs), floors `aiohttp` and `urllib3` at patched releases,
and `make check-security` runs `pip-audit` plus `bandit -lll` with three explicitly
tracked ignores (Pygments GHSA-5239-wwwm-4pmq, the uvx runtime pip CVE-2026-3219, and
DiskCache CVE-2025-69872). Application code reaches LLMs only through `dspy.LM`, never
through litellm directly. The daily `check-dspy-pin` workflow (see
[Deployment](deployment)) guards the pinned DSPy line against yanked releases.

## What the repo does not do

- No user authentication or authorization model anywhere in the API; identity is the
  single local scope, and remote access is explicitly not provided.
- Secrets live in environment variables only. There is no secret store, no encrypted
  config, and the settings API can edit non-secret policy but can never read back or
  inject a referenced secret value.
- No real PyPI rollback: the CircleCI rollback plan in `.circleci/rollback.yml` is a
  stub, since published PyPI versions cannot be revoked.
- No multi-tenant network defense: everything above assumes loopback plus an
  operator-provided auth layer if the bind is widened.

## Key source files

| Path | Role |
|------|------|
| `src/fleet_rlm/api/local_scope.py` | Deterministic single-user/single-workspace scope |
| `src/fleet_rlm/api/dependencies.py` | `require_loopback_client` for the settings API |
| `src/fleet_rlm/cli/bind_safety.py` | Loopback-only bind enforcement with explicit opt-in |
| `src/fleet_rlm/files/safety.py` | Attachment filename sanitization and 10 MiB size cap |
| `src/fleet_rlm/files/workspace_validation.py` | Lexical workspace path policy (depth/byte bounds, reserved segments) |
| `src/fleet_rlm/files/url_tool.py` | SSRF-safe bounded public URL fetching |
| `src/fleet_rlm/rlm/tool_observer.py` | Fail-closed allowlisted Tool event views |
| `pyproject.toml` | `override-dependencies` CVE floors (litellm, aiohttp, urllib3) |
| `SECURITY.md` | Reporting policy and supported versions |

## Related pages

- [BYOK](features--byok)
- [Deployment](deployment)
- [Skills](systems--skills)
- [Files and workspace](systems--files-workspace)
