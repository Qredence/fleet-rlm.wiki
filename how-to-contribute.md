# How to contribute

This section covers day-to-day work in Fleet-RLM: the workflow from branch to merge, how to run and extend tests, how to debug common failures, the coding conventions enforced by tooling, and the build/lint/CI machinery.

## Where to start

- Read [Patterns and conventions](how-to-contribute--patterns-and-conventions) before changing code. Several rules (layering, design policy, secret handling) are enforced by scripts and lint.
- Use [Development workflow](how-to-contribute--development-workflow) for the branch, verification, and pull-request loop.
- Use [Testing](how-to-contribute--testing) to find the right suite and fixtures for your change.
- Use [Debugging](how-to-contribute--debugging) for logs, schema checks, and common errors.
- Use [Tooling](how-to-contribute--tooling) for Make targets, CircleCI jobs, pre-commit hooks, and local diagnostics.

## Expectations from `AGENTS.md`

- Reproduce bugs where feasible and rerun the failing case; extend nearby tests.
- Run focused tests and the applicable root checks: `make check-backend`, `make check-frontend`, or `make check` for both.
- Exercise changed UI behavior in a browser, checking viewports and keyboard interactions.
- Report commands, results, material assumptions, and gaps. Distinguish local evidence from CircleCI and live verification.
- Never weaken checks to pass. When a check fails, fix the cause rather than suppressing it.
- Preserve unrelated tracked and untracked work; check `git status --short` first.

## Definition of done

A change is ready when the applicable `make` checks pass, behavior is verified at the real entry point, documentation is updated where behavior or ownership changed, and no new lint or complexity violations are introduced against the merge base.

## Related pages

- [Patterns and conventions](how-to-contribute--patterns-and-conventions)
- [Development workflow](how-to-contribute--development-workflow)
- [Testing](how-to-contribute--testing)
- [Debugging](how-to-contribute--debugging)
- [Tooling](how-to-contribute--tooling)
