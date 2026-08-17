# Complexity hotspots

Largest source files by line count (`find src tools/fleet-tui/src scripts
-name '*.py' -o -name '*.ts' | xargs wc -l`, 2026-08-17). Generated files are
flagged, not treated as cleanup targets.

## Top files

| Lines | File | What lives in it |
| --- | --- | --- |
| 2058 | `tools/fleet-tui/src/generated/openapi.ts` | Generated OpenAPI types; owned by `make api-sync`, never hand-edit. Excluded from cleanup. |
| 1189 | `src/fleet_rlm/daytona/workspace_agent_runtime.py` | Stdlib-only Workspace Agent program injected into Daytona sandboxes (P22) |
| 1119 | `scripts/benchmarks/run_rlm_latency.py` | Latency benchmark driver |
| 1032 | `src/fleet_rlm/config.py` | Typed TOML-profile process settings |
| 1016 | `scripts/live_daytona_tunnel_probe.py` | Live tunnel probe script |
| 999 | `scripts/optimize/optimize_signature_omni.py` | GEPA omni optimization lane runner |
| 977 | `src/fleet_rlm/daytona/workspace_fs.py` | Workspace Volume filesystem gateway |
| 901 | `scripts/benchmarks/run_prime_oolong.py` | Prime Oolong benchmark driver |
| 889 | `scripts/live_daytona_verify.py` | Live Daytona MVP proof |
| 866 | `tools/fleet-tui/src/tui/commands.ts` | TUI slash-command layer |

Runners-up in the 800-line band: `src/fleet_rlm/rlm/runner.py` (843),
`src/fleet_rlm/rlm/dspy_contract.py` (838), `src/fleet_rlm/rlm/recursive_calls.py`
(820), `src/fleet_rlm/daytona/interpreter.py` (819),
`src/fleet_rlm/files/url_tool.py` (808),
`src/fleet_rlm/daytona/session_manager.py` (807),
`src/fleet_rlm/chat/run_execution.py` (802).

## The top three runtime files

- `src/fleet_rlm/daytona/workspace_agent_runtime.py` (1189 lines) is a
  self-contained remote program: it is packaged via `importlib.resources` and
  sent to Daytona `code_run` as text, so it deliberately cannot import host
  modules. Its size is the price of being stdlib-only and standalone; splitting
  it would require a packaging step that does not exist today.
- `src/fleet_rlm/config.py` (1032 lines) holds the whole typed Settings
  surface for TOML profiles. It is large because policy is centralized by
  design; sibling `src/fleet_rlm/config_policy.py` already carries the
  loopback-editing side, so the file grew along one axis only.
- `src/fleet_rlm/daytona/workspace_fs.py` (977 lines) is the Workspace Volume
  filesystem gateway handling upload/edit/delete semantics, empty-directory
  rules, and the non-atomic overwrite fallback. The adjacent
  `workspace_memory.py` and `workspace_gateway.py` split was already done, so
  further splitting has a clear template.

## Structured or not

The repo's track record on splitting is good: `src/fleet_rlm/chat/` was
already decomposed into coordinator, lifecycle, preparation, ownership, and
cleanup modules across P21, and the Turn pipeline is spread over single-owner
files rather than a monolith. The remaining big files are big for structural
reasons (remote program constraints, centralized policy) rather than
accumulated drift, and test files (`projection.test.ts` at 817,
`commands.test.ts` at 807) scale with the features they pin down.

Cross-reference [By the numbers](by-the-numbers) for total line counts
per tree, and [Dead ends](cleanup-opportunities--dead-ends) for the note that none of these large
files are unused.
