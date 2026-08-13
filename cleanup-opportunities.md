# Cleanup opportunities
Active contributors: Zachary BENSALEM


This section catalogs concrete cleanup work in the `fleet-rlm` repository. Every page is grounded in read-only commands run against the current checkout, so the findings are verifiable and the effort is scoped. None of this is a blocker; it is a queue of low-risk, mostly mechanical tidy-ups that can be folded into ordinary maintenance work.

| Page | What it covers |
|------|----------------|
| [Dead ends](cleanup-opportunities--dead-ends) | 19 empty directories under `src/fleet_rlm/` with no files, and where dead-code detection would live |
| [TODOs and fixmes](cleanup-opportunities--todos-and-fixmes) | The marker situation in source: zero TODO/FIXME/HACK/XXX in code, with the only markers in build tooling |
| [Complexity hotspots](cleanup-opportunities--complexity-hotspots) | The largest source files by line count, the nested-ternary clarity check, and the coverage floor |
| [Dependency freshness](cleanup-opportunities--dependency-freshness) | Every deliberate pin, security ignore, and patched floor, with the reason and when to revisit each |

The running theme is that the tree is already disciplined: empty directories are the main structural debt, there are no in-code TODO markers, and the large files are mostly hand-written modules in `src/fleet_rlm/daytona/` and `src/fleet_rlm/rlm/`. See [By the numbers](by-the-numbers) for the broad repository statistics and [Reference](reference) for the component index.
