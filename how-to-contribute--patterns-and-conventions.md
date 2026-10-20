# Patterns and conventions

How code in this repository is written. The rules are enforced by Ruff, `ty`, pytest configuration,
and review expectations in `AGENTS.md`; this page explains what they mean in practice.

## Language and formatting

- Four-space indentation, Ruff formatting with `line-length = 120` (`pyproject.toml`).
- The formatter owns quotes and trailing commas; lint does not select `Q` or `COM`.
- Python 3.11+ syntax throughout: `StrEnum`, `X | None`, `slots=True` dataclasses, `from __future__`
  is used where forward references need it.
- Public API in `src/` carries Google-style docstrings (pydocstyle `D`, `D105`/`D107` ignored).
  Tests and scripts are exempt from docstring rules.

## Imports and typing

- Imports are sorted (`I`) with `from __future__ import annotations` first where present.
- `ty check` runs on `src/` only. Tests use duck-typed fakes and stay unchecked, so type precision is
  expected in library code, not in test doubles.
- Prefer `Any` at true boundaries (DSPy internals, provider payloads) and precise types elsewhere.
  The codebase pins DSPy internals in `src/fleet_rlm/dspy_support.py` with contract tests rather than
  spreading `# type: ignore` through the tree.

## Error handling

Patterns visible across the runtime:

- **Typed exceptions at boundaries.** `IdempotencyConflictError` (`src/fleet_rlm/store/db.py`) means a
  key was reused for a different task and is safe to show the caller. `ExecutionOutcomeUnknownError`
  (`src/fleet_rlm/sandbox/repl.py`) means a transport failure left the result unknown.
- **Unknown is a first-class outcome.** A failed sandbox transport aborts the Turn; code is never
  replayed. Incomplete streams are labeled unknown, not persisted. Missing usage stays unknown rather
  than being estimated.
- **Sanitized errors over raw ones.** API errors are translated at the route boundary
  (`src/fleet_rlm/api/deps.py`). Route-error logging strips the active API key
  (`_safe_route_error` in `src/fleet_rlm/engine/programs.py`).
- **No blind retries for side effects.** Ambiguous sandbox creation is not retried. Artifact
  verification runs once. Retries exist only for idempotent reads (maintenance calls).

## DSPy integration

- Signatures live in one file, `src/fleet_rlm/engine/signatures.py`. Field names are stable because
  GEPA tunes instructions against them.
- Use native DSPy: `dspy.RLM`, `dspy.Flex`, `dspy.GEPA`, `dspy.Predict`, `dspy.ChainOfThought`. Do not
  reimplement framework logic.
- Version-sensitive internals (`SandboxLM`, `SHIM_SETUP`, callback identity, usage tracker, GEPA
  proposer enumeration) are isolated in `src/fleet_rlm/dspy_support.py` and covered by native
  contract tests. Upgrading DSPy requires revalidating them.
- Model and adapter settings use scoped `dspy.context` overrides, not global mutation.

## Persistence and state

- Every SQL statement lives in `src/fleet_rlm/store/db.py`. Methods take the Session ID explicitly.
- Schema changes are numbered additive migrations recorded in a migration ledger; startup applies
  pending migrations under a transaction lock. Do not rename or drop legacy tables casually.
- Workspace bytes live on the Daytona Volume, not in Postgres. Postgres holds Sessions, Turns,
  memories, and replay snapshots.
- Interpreter variables are never treated as durable state.

## Observability

- Use MLflow spans with explicit names (`fleet_turn`, `sandbox.exec`, preparation spans) and bounded,
  redacted payloads. `activity_preview` and `activity_text` in `src/fleet_rlm/observability.py` are
  the redaction helpers; do not hand-roll redaction.
- New spans should record timing and identity, not file contents or credentials.
- Usage accounting goes through the native DSPy usage scopes in `src/fleet_rlm/lm_usage.py` so nested
  spans are not double-counted.

## Logging

- `logging.getLogger(__name__)` per module; no `print` in `src/` (Ruff `T20`). Exceptions:
  `src/fleet_rlm/optimize/gepa.py` and `src/fleet_rlm/optimize/dataset.py` print operator-facing CLI
  output and are allow-listed in `pyproject.toml`.
- Log lines do not echo credentials. Where an exception message might contain one, redact it.

## Testing

- `pytest` with `pytest-asyncio` in strict mode, `strict = true` for markers and parametrization IDs.
- Non-live tests must not require Daytona, model-provider, database, or production credentials.
  Live canaries are separate and explicitly authorized.
- Prefer fakes at external boundaries (DSPy LM, Daytona client, MLflow) over network mocks.
- Agent instructions in `AGENTS.md` require regression coverage for changed behavior and the
  focused test first, then `make check`.

## Naming

- `Route` values (`direct`, `flex`, `rlm`) are wire, trace, and label names. Preserve the vocabulary.
- Persisted table names keep their `fleet_lite_` prefix even where the concept predates the Lite
  refactor.
- Boolean settings read as assertions (`allow_non_loopback_bind`, `linked_children`,
  `record_replay`); mode strings are lowercase.

## Comments and documentation

- Docstrings state behavior, not marketing. Inline comments explain non-obvious constraints (for
  example why `FLEET_RESULT` batches output: Daytona drops websocket connections on stdout bursts).
- Prose documentation in `docs/` and root markdown is maintained; `make check-docs` validates local
  links. Do not describe removed APIs or legacy clients as current behavior.
- Do not use `cat`-style heredocs for source edits in agent workflows; follow repository tooling.

## Commits

Conventional prefixes: `feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`. Never commit
credentials or `.env` files. Commits and releases are not pushed without explicit authorization.

## Related

- [Development workflow](how-to-contribute--development-workflow)
- [Testing](how-to-contribute--testing)
- [Tooling](how-to-contribute--tooling)
