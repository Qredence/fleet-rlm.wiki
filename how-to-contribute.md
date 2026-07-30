# How to contribute

Fleet RLM is a solo-maintainer backend-first RLM workbench with one Python backend (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/`) and one terminal client (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/tools/fleet-tui/`). Work is picked up from a local Markdown tracker, and every change must pass the repository validation gate before it is done.

## Pick up work

Issues, PRDs, and Wayfinder maps live as local Markdown under `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/.scratch/<effort>/`. The directory is gitignored on purpose: it is a coordination surface for agents sharing a checkout, not a canonical roadmap. Conventions from `docs/agents/issue-tracker.md`:

- One effort per directory; only direct non-archive children of `.scratch/` are active.
- Ordinary issues are `.scratch/<effort>/issues/<NN>-<slug>.md`, numbered from `01`, with a `Status:` line near the top.
- Completed plans and evidence move to `.scratch/archive/<period>/`; archived material is noncanonical.
- Change `Status: open` to `Status: claimed` before doing any work, and resolve at most one Wayfinder ticket per session.

Triage labels (`docs/agents/triage-labels.md`) follow the standard vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. Wayfinder `open`, `claimed`, `resolved` statuses are coordination states, not triage roles.

## PR process

- Use focused conventional commits (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`) per `CONTRIBUTING.md`.
- The PR body describes before/after behavior, lists validation results, and calls out any credentialed evidence still outstanding.
- The base branch for the current Codex Cloud delivery sequence is `dev-0.7`; never target `main` or `master`.
- Report vulnerabilities through `SECURITY.md`, not a public issue.

## Review expectations

- Keep changes scoped to one concern and preserve the architecture invariants in `docs/agent-harness/architecture-invariants.md`.
- Update documentation in the same change when behavior moves; `docs/index.md` is the documentation reachability root.
- Coding rules and module boundaries are covered in [Patterns and conventions](how-to-contribute--patterns-and-conventions).

## Definition of done

A change is done when the full validation gate from `AGENTS.md` passes in the checkout:

```bash
make check            # lint + format-check + typecheck + coverage + api-check + tui-check + boundary and docs checks
make test-deno        # Deno-marked contract lane
make check-security   # pip-audit + bandit
make build-release && make check-release
git diff --check
```

Live credentialed lanes require `FLEET_LIVE=1`; report any live lanes intentionally not run. See [Development workflow](how-to-contribute--development-workflow) for the lane-escalation policy and [Testing](how-to-contribute--testing) for lane details.

## Related pages

- [Development workflow](how-to-contribute--development-workflow), setup, branches, commits
- [Patterns and conventions](how-to-contribute--patterns-and-conventions), enforced coding rules
- [Tooling](how-to-contribute--tooling): Make targets, scripts, CI
