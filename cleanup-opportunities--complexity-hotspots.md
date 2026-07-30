# Complexity hotspots

The largest maintained source files in fleet-rlm, what they contain, and gentle split suggestions. Measured with `git ls-files ... | xargs wc -l | sort -rn` on branch `dev-0.7`; generated files and the `src/fleet_rlm/rlm/direct_response.py` ghost path are excluded.

## Largest Python files

| Lines | File | Role |
| --- | --- | --- |
| 828 | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/scripts/live_daytona_verify.py` | Opt-in live Daytona proof script (~28 KB, the largest file by bytes) |
| 809 | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/persistence/repositories/turns.py` | SQLAlchemy Turn repository, including the shared `transition_claim` policy |
| 735 | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/daytona/session_manager.py` | Sandbox acquisition, canonical directory creation, mount conflict handling |
| 695 | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/rlm/runner.py` | Per-Turn native RLM construction and execution |
| 689 | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/daytona/workspace_agent.py` | In-sandbox workspace agent |
| 658 | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/daytona/workspace_fs.py` | Workspace Volume filesystem operations |
| 653 | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/daytona/interpreter.py` | Custom Daytona interpreter for the RLM REPL |
| 615 | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/rlm/dspy_contract.py` | DSPy private-protocol construction boundary |
| 613 | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/chat/turn_coordinator.py` | Stream settlement, terminal ordering, cleanup |
| 598 | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/config.py` | TOML policy, profiles, BYOK env naming (~25 KB) |
| 576 | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/daytona/http_broker.py` | Pooled HTTP poll/fulfill loop to Sandboxes |
| 545 | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/sessions/committed_turn.py` | CommittedTurn validation, the sole replay source |
| 507 | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/chat/turn_lifecycle.py` | Artifact publication and atomic Turn Commit |

## Largest TypeScript files (tools/fleet-tui, generated excluded)

| Lines | File | Role |
| --- | --- | --- |
| 654 | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/tools/fleet-tui/src/tui/tests/projection.test.ts` | Projection test suite |
| 593 | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/tools/fleet-tui/src/tui/projection.ts` | Live/reload event projection |
| 581 | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/tools/fleet-tui/src/tui/tests/runner.test.ts` | Runner test suite |
| 543 | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/tools/fleet-tui/src/tui/commands.ts` | Operator commands |
| 470 | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/tools/fleet-tui/src/tui/store.ts` | Atomic hydration store |

The tui tree is roughly 8000 lines total, about a third of it tests; nothing here is alarming.

## Reading the pattern

The top of the Python table is dominated by integration seams, not business logic: five of the top files are the `daytona/` boundary, and three more are Turn settlement and persistence. That matches the system's shape (see [architecture](overview--architecture)): fleet-rlm is a thin orchestration core around heavyweight external contracts, so its complexity pools where those contracts are adapted.

## Gentle split suggestions

- `scripts/live_daytona_verify.py` (828 lines) is a script, and the script boundary rule only requires it to support `--help` and be listed in `scripts/README.md`. Its scenario steps could move to a small `scripts/live/` package, but as a single opt-in proof it is also fine to leave alone.
- `persistence/repositories/turns.py` (809) mixes the shared pure `transition_claim` policy with SQLAlchemy mechanics. Extracting the pure policy into its own module would make the in-memory/SQL sharing explicit and shrink both adapters.
- `config.py` (598 lines, ~25 KB) holds TOML loading, profile resolution, BYOK env naming, and validation. Splitting profile resolution from settings parsing would match the one-source-of-truth rule documented in [systems/configuration.md](systems--configuration).
- The `daytona/` cluster is size from breadth of provider surface, not tangles; splits should follow the SDK-boundary rule in [design decisions](background--design-decisions), keeping all SDK imports inside the subpackage.
- Test files over 500 lines (`projection.test.ts`, `runner.test.ts`) could be split per behavior area, but large suites are low-risk debt.

## Related

- [Cleanup opportunities](cleanup-opportunities) for the zero-TODO discipline and dead ends
- [Dependency freshness](cleanup-opportunities--dependency-freshness) for the pin side of cleanup
