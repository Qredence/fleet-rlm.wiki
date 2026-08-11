# Fleet RLM by the numbers

## Measurement note

The measurements on this page were collected on **2026-08-11** from the
checkout's current `HEAD` (`742a21b2e`) and tracked files. Source measurements
cover `src/`, `tests/`, `scripts/`, `tools/fleet-tui/`, `config/`, and
`migrations/`; generated files are included because they are part of the
tracked repository. Line counts are newline-based and are not a measure of
executable statements.

## Repository shape

- 556 tracked files in the checkout.
- 476 tracked files in the source, test, tooling, client, configuration, and
  migration roots above.
- 113,343 lines in those 476 files.
- 186 files and 38,588 lines under `src/`.
- 202 files and 49,043 lines under `tests/`.
- 38 files and 12,019 lines under `scripts/`.
- 55 files and 13,450 lines under `tools/fleet-tui/`.
- `config/` contributes 1 file and 202 lines; `migrations/` contributes 8
  files and 481 lines.

## Language mix

The chart counts lines by language in the measured roots. TypeScript combines
`.ts` and `.tsx`; YAML combines `.yaml` and `.yml`.

```mermaid
xychart-beta
    title "Measured lines by language"
    x-axis ["Python", "TypeScript", "Markdown", "YAML", "TOML", "JSON", "Mako", "Text", "Other"]
    y-axis "lines" 0 --> 105000
    bar [98361, 11899, 1430, 1315, 202, 66, 26, 4, 40]
```

Python is 401 files and 98,361 lines. TypeScript is 46 files and 11,899
lines. The remaining measured files are 17 Markdown files, 2 YAML files, 1
TOML file, 3 JSON files, 1 JSONL file, 1 Mako file, 1 text file, 2 files
without an extension, and 1 `.typed` marker.

## Tests and history

The repository has 202 tracked test files. The largest current test files are
`tests/unit/backend/daytona/test_workspace_memory.py` (1,446 lines),
`tests/live/backend/test_fleet_rlm_daytona_mvp.py` (1,090 lines), and
`tests/live/backend/test_memory_semantics_live.py` (735 lines).

The current branch contains 2,365 commits from 2026-02-06 through 2026-08-11.
The history has one dominant human contributor, so this page intentionally
does not publish individual contributor rankings. A transparent lower bound
for automation is 196 commits whose author identity matches a bot or agent
identity in the current `HEAD` history: 158 Copilot, 20 Dependabot, 8
CircleCI, 5 Anthropic code agent, 2 CodeRabbit, 1 OpenAI code agent, 1 Droid,
and 1 Copilot identity. This is an attribution count, not an estimate of
human effort; commits authored by a human and committed by automation are not
reclassified.

## Largest tracked files

The largest current files by line count are:

| Lines | Path |
| ---: | --- |
| 1,873 | `tools/fleet-tui/src/generated/openapi.ts` |
| 1,446 | `tests/unit/backend/daytona/test_workspace_memory.py` |
| 1,311 | `tools/fleet-tui/pnpm-lock.yaml` |
| 1,297 | `src/fleet_rlm/daytona/workspace_agent.py` |
| 1,090 | `tests/live/backend/test_fleet_rlm_daytona_mvp.py` |
| 1,086 | `scripts/benchmarks/run_rlm_latency.py` |
| 1,030 | `src/fleet_rlm/daytona/interpreter.py` |
| 1,021 | `scripts/live_daytona_tunnel_probe.py` |
| 1,017 | `src/fleet_rlm/rlm/runner.py` |
| 981 | `src/fleet_rlm/daytona/workspace_fs.py` |

These are maintenance signals, not automatic refactoring targets. See
[complexity hotspots](cleanup-opportunities--complexity-hotspots).
