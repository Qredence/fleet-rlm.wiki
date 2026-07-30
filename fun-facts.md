# Fun facts

*Data collected on 2026-07-30.*

Small, verifiable oddities pulled from fleet-rlm's git history and configuration.

## The repo had another name for exactly one day

The first commit (a2fc51a4, 2026-02-06) shipped a package called `rlm-dspy-modal`. The next day, 2026-02-07, d54cc645 renamed it and "prepare[d] fleet-rlm for PyPI release". Every release tag since has been under the new name. The `make`, `src/fleet_rlm/cli.py`, and README scaffolding from that single rename day are the oldest files still in use: `pyproject.toml`, `README.md`, `Makefile`, `AGENTS.md`, and `src/fleet_rlm/cli.py` all trace their addition to 2026-02-07 and are still load-bearing.

## Zero TODOs on purpose

A repo-wide grep for `TODO` and `FIXME` across `src/`, `tools/`, and `scripts/` currently returns zero matches. For a codebase moving at roughly 300 commits a month, that appears to be enforced discipline rather than luck: work items live in `TODOS.md` and `.scratch/` planning files instead of inline markers.

## The beta pin with its own CI watchdog

`pyproject.toml` pins `dspy==3.3.0b1` exactly, with an inline comment explaining why: "dspy 3.3.0b1 adds SandboxSerializable (#9411) used for native RLM". The pin is guarded by a dedicated CI workflow, `.github/workflows/check-dspy-pin.yml`, that probes the pin in a virtualenv (added 2026-07-25, 04524674) so a dependency bump cannot silently float the project off the beta it is built against. The same zero-tolerance pattern guards litellm: `tests/unit/test_litellm_invariant.py` fails the build if litellm ever reappears as a direct dependency.

## A quarter-megabyte memory budget, by constant not config

`read_session_history` enforces a fixed 256 KiB aggregate UTF-8 byte budget on returned session history, and it is a host constant, deliberately not a `FLEET_*` setting. Oversized histories are trimmed by whole-message omission with `truncated`, `bytes_returned`, and `skipped_ordinal` continuation metadata, a quiet design choice to keep one operator from blowing up another's context window.

## The version-number speedrun

The `pyproject.toml` history shows 0.4.x consuming 0.4.1 through 0.4.9, then jumping to 0.4.92 to 0.4.99 as the series ran out of single-digit patches, followed by 0.5.31, 0.5.40, and 0.5.50 where the patch slot was used in tens. Thirty-seven version bumps in five months puts average release cadence at better than one per week.

## The largest file is the ORM's turn ledger

The biggest hand-written source file in the repo is `src/fleet_rlm/persistence/repositories/turns.py` at 809 lines; the only larger file overall, `tools/fleet-tui/src/generated/openapi.ts` at 1,537 lines, is generated and must never be hand-edited.
