# Dead ends: empty source directories
Active contributors: Zachary BENSALEM


Command: `find src/fleet_rlm -type d -empty | sort` returns 19 empty directories. None of them contain files, not even `__init__.py`, so they are pure namespace scaffolding left over from earlier refactors. They are safe to delete once you confirm nothing imports them.

| Path (from repo root) |
|-----------------------|
| `src/fleet_rlm/api/auth` |
| `src/fleet_rlm/api/events` |
| `src/fleet_rlm/api/routers/optimization` |
| `src/fleet_rlm/api/routers/ws` |
| `src/fleet_rlm/api/runtime_services` |
| `src/fleet_rlm/api/schemas` |
| `src/fleet_rlm/integrations/config` |
| `src/fleet_rlm/integrations/database` |
| `src/fleet_rlm/integrations/daytona` |
| `src/fleet_rlm/integrations/llm_profiles` |
| `src/fleet_rlm/integrations/observability` |
| `src/fleet_rlm/quality/eval` |
| `src/fleet_rlm/runtime/agent` |
| `src/fleet_rlm/runtime/content` |
| `src/fleet_rlm/runtime/execution` |
| `src/fleet_rlm/runtime/modules` |
| `src/fleet_rlm/runtime/tools` |
| `src/fleet_rlm/scaffold` |
| `src/fleet_rlm/utils` |

The list breaks into four groups by intent:

| Group | Paths | Notes |
|-------|-------|-------|
| API surface that was cut | `api/auth`, `api/events`, `api/runtime_services`, `api/schemas`, `api/routers/optimization`, `api/routers/ws` | The legacy top-level chat, `/api/v1`, and WebSocket surfaces were removed (see the workspace map). `routers/ws` and `routers/optimization` have no live routes. |
| Integration wrappers | `integrations/config`, `integrations/database`, `integrations/daytona`, `integrations/llm_profiles`, `integrations/observability` | Real equivalents live elsewhere, for example Daytona logic in `src/fleet_rlm/daytona/`, persistence in `src/fleet_rlm/persistence/`, and profiles in `src/fleet_rlm/config.py`. |
| Quality and runtime scaffolding | `quality/eval`, `runtime/agent`, `runtime/content`, `runtime/execution`, `runtime/modules`, `runtime/tools` | The `runtime/` split predates the current layout where execution lives under `src/fleet_rlm/chat/`, `src/fleet_rlm/rlm/`, and `src/fleet_rlm/daytona/`. |
| Loose namespaces | `scaffold`, `utils` | `utils` never gained a home; `scaffold` is unused. |

Before deleting, run `rg "fleet_rlm\.(api\.auth|utils|scaffold|runtime\.)"` to confirm no live imports remain. None of these are referenced by the current entrypoints in `src/fleet_rlm/main.py` or `src/fleet_rlm/cli/`.

## Where dead-code detection would live

There is no dedicated dead-code pass today. `git grep -n -E "TODO|FIXME|HACK|XXX"` and an AST walk in `scripts/check_codebase_tree.py` enforce boundaries and nested-ternary clarity, but unused-symbol detection is left to the linters. `uv run ruff check src/fleet_rlm` is not clean, so the reliable signal for unused imports would be the Ruff `F401` (unused import) rule against a pre-existing baseline, and `uvx deptry .` (wired as `make check-deps`) for unused dependencies. A low-cost habit is to run `uv run ruff check src/fleet_rlm --select F401 --output-format=concise` after the empty directories are removed. See [Architecture](overview--architecture) for where these namespaces fit.
