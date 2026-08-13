# Fun facts
Active contributors: Zachary BENSALEM

Verified items from git history and the current tree. For the timeline behind these, see [Lore](lore); for the size and activity numbers, see [By the numbers](by-the-numbers).

## The oldest surviving code is from day two

The first commit (`a2fc51a4d`, "Implement rlm-dspy-modal Python package and Typer CLI", 2026-02-06) was a packaging exercise for a package called `rlm-dspy-modal`. It did not survive long: within a day the tree was reorganized, egg-info files were removed, and compiled `__pycache__` artifacts were deleted. None of the files added in the first commit exist today.

What *did* survive is the day-two batch: `src/fleet_rlm/config.py` and `src/fleet_rlm/__init__.py`, added 2026-02-07 by commit `d54cc645e` ("chore: prepare fleet-rlm for PyPI release"), alongside `pyproject.toml`, `uv.lock`, and the `Makefile`. Six months, several platform cutovers, and 2,398 commits later, `config.py` is still the settings core of the backend, now 945 lines and still holding the typed `SecretStr`-guarded process settings. That is the oldest continuously maintained code in the repository.

## Zero TODO markers in maintained source

`git grep -n -E "TODO|FIXME|HACK" -- src scripts tools/fleet-tui/src` returns zero matches. In a repository with nearly 2,400 commits and roughly 119,000 lines of tracked Python and TypeScript (104k Python, 15k TypeScript, per [By the numbers](by-the-numbers)), there is no `TODO`, no `FIXME`, no `HACK`. Outstanding work is tracked in plans under `.scratch/` and in `docs/`, not as code comments. It is an unusual state for a codebase this size, and it means there is no "oldest TODO" to report: there are simply none.

## Dependency archaeology: an exact-pin policy with one deliberate git override

The dependency file reads like a contract: `dspy>=3.3.0,<3.4`, `daytona==0.202.0`, `fastapi[standard]==0.141.1`. Two stories stand out.

First, GEPA. The lock declares `gepa[dspy]==0.1.1`, but the optimizer lane needs the "omni" API (`optimize_best_of` and `gepa.oa` engines), which as of August 2026 exists only on GEPA's `main` branch. So `pyproject.toml` deliberately overrides the lock with a commit hash, `gepa @ git+https://github.com/gepa-ai/gepa@0310bb7b4952d4695718f9f557e450fd6781301e`. The comment is candid that this is a stopgap meant to disappear once a PyPI release ships the omni API.

Second, LiteLLM. Fleet never imports it directly: it stays a transitive dependency of DSPy, pinned under `[tool.uv].override-dependencies` to `litellm>=1.87.0` specifically to close seven CVEs tracked in the override comment. That policy is not just a comment: `tests/unit/test_litellm_invariant.py` enforces it mechanically with AST parsing (no source file may import litellm or call `forward()` on an LM-shaped receiver) and a `tomllib` check that litellm never appears in `[project].dependencies`.

## Naming origins

- **fleet** predates the backend: the first commit called the whole thing `rlm-dspy-modal`. Today the `fleet` CLI supervises Daytona plus the terminal client, and the default profile is `daytona-recursive`, with siblings `daytona`, `daytona-managed`, and the benchmark profile `daytona-bench-40`.
- **fleet-volume** is the durable workspace volume name, mounted at `/home/daytona/fleet` inside sandboxes, running snapshot `fleet-rlm-python313-v5`.
- **Prime Oolong** is the benchmark script name, `scripts/benchmarks/run_prime_oolong.py`. Its docstring is matter-of-fact: "Run the pinned PrimeIntellect Oolong task set against a live Fleet API."
- The working icon pulses through `["◇", "◈", "◆", "◈"]` every 250 ms (`tools/fleet-tui/src/tui/working-icon.ts`).
- All five TOML profiles (`daytona`, `daytona-recursive`, `daytona-managed`, `daytona-bench`, `daytona-bench-40`) point both the root and sub models at `deepseek-v4-flash`.

## The largest files, generated and hand-written

The single biggest source file is generated: `tools/fleet-tui/src/generated/openapi.ts` at 1,993 lines, produced by `make api-sync` and never hand-edited. Among hand-written files, the longest Python is a test: `tests/unit/backend/daytona/test_workspace_memory.py` (1,446 lines) covering the `memory/MEMORIES.md` workspace-memory store. The longest hand-written production module is `src/fleet_rlm/daytona/workspace_agent_runtime.py` (1,189 lines), home of the workspace memory, attachments, and the `delete/edit` workspace tools.

## A note on CI and failure behavior

The CircleCI config runs a "Smarter Testing" atom split: `circleci run testsuite "pytest-unit"` and `circleci run testsuite "pytest-e2e"` on parallel executors, with `parallelism: 4`. And if you ever ask the sandboxed interpreter to do the same thing twice with no progress, it pushes back with a repair message ("Choose a different action, use the existing output, or call SUBMIT.") before refusing entirely with `RunNoProgressError`. The runtime would rather fail a turn than let it spin.
