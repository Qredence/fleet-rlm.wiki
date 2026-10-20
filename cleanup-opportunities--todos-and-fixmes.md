# TODOs and FIXMEs

There are none. Running `rg -n "TODO|FIXME|HACK|XXX" src tests scripts` at commit `26e199728`
returns no matches.

Active contributors: Zachary Bensalem

## What replaces comment debt

Follow-ups live in structured places instead of inline comments:

| Follow-up | Recorded in | Condition to resolve |
| --- | --- | --- |
| DSPy 3.5 compatibility | `pyproject.toml` dependency comment | Verify Flex helper imports from DSPy internals |
| `PYSEC-2026-2447` suppression | `Makefile` `check-security` target, `CONTRIBUTING.md` | DSPy drops `diskcache`, or a fixed release ships |
| Python 3.14 support | `CONTRIBUTING.md`, `.circleci/config.yml` manual probe | Widen `requires-python` after the probe and tests pass |
| GitHub Actions retirement | `CONTRIBUTING.md` | CircleCI passes on PR and `main` and branch protection requires `quality` |
| ReAnchor calibration | Architecture/evaluation notes | A compatible calibration client exists |
| Benchmark trace exclusion | `AGENTS.md`, evaluation docs | Never; this is policy, not debt |
| Legacy table names | `src/fleet_rlm/store/db.py` | Never required; additive migrations preserve old names |

## Why this is credible

The repository was rewritten in one refactor (PR #623) and then hardened with focused commits. The
absence of TODO comments reflects a policy in `AGENTS.md`: describe current behavior only, and record
follow-ups in the owning document rather than leaving stale intentions in code.

## How to keep it this way

- Put a follow-up in the document that owns the decision (runbook, reference page, pyproject
  comment), not in a random function.
- If you must leave a marker, open a tracking issue and reference it.
- When removing a suppression or probe, delete the note that explains it in the same change.

## Related

- [Cleanup opportunities](cleanup-opportunities)
- [Development workflow](how-to-contribute--development-workflow)
