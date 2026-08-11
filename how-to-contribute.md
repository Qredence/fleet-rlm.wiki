# Contribute to Fleet RLM

Fleet RLM is a Python backend with a maintained pi-tui terminal client. Treat
`AGENTS.md`,
`CONTEXT-MAP.md`, source,
tests, and generated contracts as the repository contract.

## Contribution path

1. Inspect the branch and working tree, then read the applicable
   `AGENTS.md`.
2. Find the owning module in
   `docs/reference/codebase-map.md`.
3. Make the smallest change that preserves ownership boundaries.
4. Add or update focused tests alongside behavior changes.
5. Run the narrow lane first, then the required repository gates.
6. Regenerate generated artifacts; never edit them by hand.
7. Describe behavior, validation, generated files, and skipped credentialed
   evidence in review.

Use ignored `.scratch/` for
local notes and receipts. Do not commit credentials, raw provider failures,
stack traces, or temporary plans.

## Definition of done

A contribution is review-ready when it preserves public contracts, includes
focused tests, updates authoritative documentation, and reports validation
results. Broad contract changes should pass `make check`,
`make check-release`, and `git diff --check`. Credentialed Daytona, database,
and provider lanes require explicit authorization and must be identified when
not run.

Use focused conventional commit prefixes such as `feat:`, `fix:`, `test:`,
`docs:`, `refactor:`, or `chore:`. Report vulnerabilities through
[Security](security), not a public issue.

See [Development workflow](how-to-contribute--development-workflow), [Testing](how-to-contribute--testing),
[Debugging](how-to-contribute--debugging), and [Tooling](how-to-contribute--tooling).
