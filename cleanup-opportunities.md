# Cleanup opportunities

This section is a maintenance ledger, not a blame ledger. Every entry was
verified against the checkout on 2026-08-17 with `rg`, `git blame`, and file
inspection; items that turned out to be live during verification were dropped
rather than listed. Read each page as a queue of small, low-risk changes with
the caveats attached, not as criticism of the code that shipped.

## Sub-pages

| Page | What it covers | Scale of the backlog |
| --- | --- | --- |
| [Dead ends](cleanup-opportunities--dead-ends) | Code paths and scripts that are retained but never executed | 3 verified items |
| [TODOs and FIXMEs](cleanup-opportunities--todos-and-fixmes) | Explicit TODO/FIXME/HACK markers | 3 items, all in the `Makefile` security lane; application code is clean |
| [Complexity hotspots](cleanup-opportunities--complexity-hotspots) | Largest source files and whether they are structured to split | Top 10 files by line count |
| [Dependency freshness](cleanup-opportunities--dependency-freshness) | Pin rationale, CVE floors, and unpatched advisories | 8 intentional floors, 1 git-commit pin, 3 ignored advisories |

## Related pages

- [By the numbers](by-the-numbers) for overall repository size context.
- [Fun facts](fun-facts) for the observation that application code has essentially no TODO markers.
- [Reference: dependencies](reference--dependencies) for the full declared dependency list.
