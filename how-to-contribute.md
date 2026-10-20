# Contributing

Fleet RLM Lite is a single-maintainer project with a strict non-live quality gate. Contributions
follow the rules in `AGENTS.md` and `CONTRIBUTING.md`; this section explains how to work inside them.

Active contributors: Zachary Bensalem

## Pick up work

1. Read the owning code and its tests. Ownership is mapped in `AGENTS.md` and in
   [Architecture](overview--architecture); the subsystem sections in
   [Systems](systems) name the entry files.
2. Confirm the change is in scope. Keep edits focused; do not mix refactors with behavior changes.
3. Preserve uncommitted work. The repository may contain user changes; never revert or overwrite them.

## Definition of done

A change is done when:

- The behavior change has regression coverage (unless it is documentation-only).
- Focused tests pass: `uv run pytest -q <path>`.
- The appropriate quality gate passes: `make check` for code, `make check-docs` plus
  `git diff --check` for documentation.
- Public behavior changes update the docs and, for API changes, `openapi.yaml` via `make api-sync`.
- External integrations that were not exercised are reported as unverified rather than implied to work.

Live Daytona, model-provider, database, and evaluation runs require explicit authorization and real
resources. Ordinary CI never depends on them.

## Pull requests

- Use a conventional prefix: `feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`.
- Summarize behavior, validation, and anything left unverified.
- Never include credentials or `.env` files.
- Report security issues through `SECURITY.md`, not a public issue.
- Do not commit, push, publish, or deploy without explicit authorization.

## Review expectations

Reviewers check that runtime invariants in `AGENTS.md` still hold: the `direct`/`flex`/`rlm` route
vocabulary, native DSPy contracts, host-side evidence for scoring, approval identity checks, and
durable session semantics. A passing test suite does not prove provider compatibility or a measured
quality improvement, and reviews should say so when those claims appear.

## Where to go next

| Page | Covers |
| --- | --- |
| [Development workflow](how-to-contribute--development-workflow) | Setup, branches, commits, CI, releases |
| [Testing](how-to-contribute--testing) | Frameworks, suites, running tests, live vs non-live |
| [Debugging](how-to-contribute--debugging) | Logs, failed Turns, common failure classes |
| [Patterns and conventions](how-to-contribute--patterns-and-conventions) | Code style, error handling, DSPy usage |
| [Tooling](how-to-contribute--tooling) | Make targets, Ruff, ty, scripts, pre-commit |

## Related

- [Getting started](overview--getting-started)
- [Architecture](overview--architecture)
- [Reference](reference)
