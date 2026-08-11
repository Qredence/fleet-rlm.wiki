# Security and trust boundaries

Report vulnerabilities privately through the repository
`SECURITY.md`; do not disclose
an exploitable issue in a public ticket.

## Credential boundaries

`config/fleet.toml` declares environment-variable names but contains no secret
values. `src/fleet_rlm/config.py` resolves the selected profile at startup;
process exports win over repository `.env` values for named variables only.
The loopback-only settings API edits non-secret policy for the next restart and
never reads or displays credentials. Daytona credentials are provider keys,
not Fleet API bearer tokens. Never log, return, or store provider keys,
Databricks tokens, cloud deployment tokens, or connection strings.

## Error and path safety

Provider failures pass through
`src/fleet_rlm/daytona/errors.py` and public turn diagnostics before reaching a
client. Sanitization removes credential-like values and private paths; clients
receive bounded categories/messages rather than raw `str(exc)` or stack traces.

Workspace paths are normalized and scoped by
`src/fleet_rlm/files/workspace_validation.py` and Daytona provisioning. Reject
traversal, mismatched workspace volume subpaths, symlinks, FIFOs, and other
non-regular nodes. Workspace operations are bounded by configured file, upload,
URL, and artifact limits. Do not weaken these checks to make a failing request
convenient.

## Runtime isolation

FastAPI routes retrieve composed services through
`src/fleet_rlm/api/dependencies.py`. Daytona SDK imports remain under
`src/fleet_rlm/daytona/`; child recursive runtimes receive no Fleet tools or
credentials and use a private sibling volume scope. Alembic owns live schema
changes; startup must not run arbitrary table creation.

MLflow is engineering observability, not an authorization layer. Traces are
bounded and sanitized but can contain readable request, reasoning, generated
code, tool, and response previews; treat the trace destination as sensitive.
Tracing is fail-soft and must never change Turn results. Public trace IDs are
optional metadata only when policy enables exposure.

## Review checklist

- No secrets, raw provider errors, private paths, prompts, or generated code in
  logs, receipts, tests, or commits.
- No new auth bypass, environment alias, compatibility route, or WebSocket
  execution surface.
- No direct provider SDK imports outside the owned adapter boundary.
- Validate path, size, checksum, and workspace scope at the boundary.
- Run `make check-security`, focused tests, and `git diff --check`.
