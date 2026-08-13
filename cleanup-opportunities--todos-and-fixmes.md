# TODOs and fixmes
Active contributors: Zachary BENSALEM


Command: `git grep -n -E "TODO|FIXME|HACK|XXX" -- src scripts tools/fleet-tui/src migrations` returns zero matches. The source tree, scripts, the TUI `src`, and `migrations` contain no in-code markers. That is a deliberate discipline: marker cleanup has already run, and pending work is tracked in `TODOS.md` rather than scattered comments.

The only markers in the repository (7 lines repo-wide) sit in build tooling, and three of them are duplicates of the same idea.

| File | Line | Marker |
|------|------|--------|
| `Makefile` | 169 | `# TODO: Remove this ignore once Pygments ships a patched release for GHSA-5239-wwwm-4pmq / CVE-2026-4539.` |
| `Makefile` | 171 | `# TODO: Remove the pip ignore once the uvx pip-audit runtime no longer pulls pip 26.0.1 / CVE-2026-3219.` |
| `Makefile` | 173 | `# TODO: Remove the DiskCache ignore once upstream ships a patched release or DSPy removes the transitive dependency.` |
| `.github/workflows/release.yml` | 70 | Same Pygments ignore marker, duplicated |
| `.github/workflows/release.yml` | 72 | Same pip ignore marker, duplicated |
| `.github/workflows/release.yml` | 74 | Same DiskCache ignore marker, duplicated |
| `TODOS.md` | 1 | `# Replacement-readiness TODOS (`dev-0.7`)` (a tracking doc, not a code marker) |

These three `TODO` comments are the pip-audit ignores in `make check-security`. They are duplicated between `Makefile` (lines 169-173) and `.github/workflows/release.yml` (lines 70-74), so the two can drift out of sync. Because each documents the exact advisory and the removal condition, they are safe to delete only when the upstream fix lands. That cleanup is tracked in the dependency-freshness page.

## Age

`git log -S "TODO" --format="%ad" --date=short -- src/fleet_rlm | tail -1` reports the oldest `TODO` in the backend was introduced on 2026-02-08 (commit `896c2c1c1`). It no longer exists in the current tree, which confirms the backend markers were retired rather than accumulated. `FIXME` and `XXX` follow the same pattern: their oldest introductions are gone from today's source.

## Why this matters

A codebase with zero in-code markers is low-noise but also easy to break: without markers, partially-completed refactors leave no trace. The intended safety net is the linter gate (`make check`) and the issue-tracker convention described in the workspace map, where planning issues live in local Markdown under `.scratch/<feature>/`. Keep that convention if new work is added, and do not reintroduce scattered markers in `src/`. See [By the numbers](by-the-numbers) for validation-lane detail.
