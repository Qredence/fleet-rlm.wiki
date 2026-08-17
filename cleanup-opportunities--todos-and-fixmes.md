# TODOs and FIXMEs

The application code is essentially free of TODO markers. A full scan
(`rg -in '\btodo\b|\bfixme\b|\bhack\b|\bXXX\b'` across `src/`,
`tools/fleet-tui/src/`, `scripts/`, and `migrations/` for `*.py` and `*.ts`)
returns one hit, and it is a false positive: a `vitest` assertion in
`tools/fleet-tui/src/tui/tests/commands.test.ts:136` that formats a volume
path literally named `todo.md`.

The entire real inventory is three TODO comments in one place: the
`check-security` target of the root `Makefile`, lines 169-174. Each records
why a `pip-audit` advisory ignore exists and when it can be lifted.

## Inventory

| Location | Date (git blame) | Content | Exit condition |
| --- | --- | --- | --- |
| `Makefile:169-170` | 2026-03-25 (`06eddf52`) | Remove the ignore once Pygments ships a patched release | GHSA-5239-wwwm-4pmq / CVE-2026-4539 fixed upstream |
| `Makefile:171-172` | 2026-04-24 (`6b66bd73`) | Remove the pip ignore once the `uvx pip-audit` runtime no longer pulls pip 26.0.1 | CVE-2026-3219 irrelevant to the audit toolchain |
| `Makefile:173-174` | 2026-04-26 (`fb7d1bda`) | Remove the DiskCache ignore once upstream ships a patched release or DSPy drops the transitive dependency | CVE-2025-69872 fixed or dependency removed |

These are tracked-unpatched advisories rather than code debt; each has a
documented owner condition. The oldest is roughly five months old at the time
of writing, which is consistent with waiting on upstream Pygments rather
than neglect.

## Interpretation

The near-zero count matches the observation in [Fun facts](fun-facts):
deferred work in this repo is expressed as shipped guardrails with comments
(fail-closed checks, explicit overrides in `pyproject.toml`) instead of
`TODO` strings. Cleanup here means monitoring the three upstream fixes and
deleting the ignores, not hunting markers in the source tree.

Related: [Dependency freshness](cleanup-opportunities--dependency-freshness) covers the same
three advisories from the version-pin side.
