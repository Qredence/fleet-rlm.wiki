# Maintainers

Ownership of Fleet RLM Lite by subsystem. There is no CODEOWNERS file; this table combines the
de facto ownership record in `AGENTS.md` with git history on `main`.

## Ownership

| Subsystem | Source path | Recent contributors | Last activity |
| --- | --- | --- | --- |
| Engine and Turn pipeline | `src/fleet_rlm/engine/` | Zachary Bensalem | 2026-10-19 |
| Sandbox and execution transport | `src/fleet_rlm/sandbox/` | Zachary Bensalem | 2026-10-19 |
| Store and migrations | `src/fleet_rlm/store/` | Zachary Bensalem | 2026-10-19 |
| Optimization and GEPA | `src/fleet_rlm/optimize/` | Zachary Bensalem | 2026-10-19 |
| HTTP API and SSE | `src/fleet_rlm/api/` | Zachary Bensalem | 2026-10-20 |
| Terminal client | `src/fleet_rlm/tui/` | Zachary Bensalem | 2026-10-20 |
| Configuration and models | `src/fleet_rlm/config.py` | Zachary Bensalem | 2026-10-19 |
| Skills | `src/fleet_rlm/skills.py` | Zachary Bensalem | 2026-10-19 |
| Session registry and launcher | `src/fleet_rlm/session.py`, `src/fleet_rlm/launcher.py` | Zachary Bensalem | 2026-10-19 |
| Tracing and redaction | `src/fleet_rlm/observability.py` | Zachary Bensalem | 2026-10-19 |

Bot accounts (`copilot-swe-agent[bot]`, `dependabot[bot]`, `coderabbitai[bot]`, `circleci-app[bot]`,
and similar) are excluded. Git history shows one regular human committer.

## Bus factor

One. The repository has a single human maintainer. Every subsystem route for questions resolves to the
same person. This is a real risk, documented rather than hidden; the architecture docs and this wiki
exist partly to reduce it.

## De facto ownership record

`AGENTS.md` states change ownership explicitly:

- `config.py`: settings, defaults, validation, and model construction.
- `skills.py`: Skill validation and bundled plus `.fleet/skills/` synchronization.
- `sandbox/`: Daytona sandbox lifecycle (`manager.py`), the DSPy interpreter (`interpreter.py`), the
  `run_code` transport (`repl.py`), and the sandbox-side runtime (`runtime/repl.py`).
- `engine/`: routes and signatures (`signatures.py`), the Turn program, and child agents.
- `store/`: PostgreSQL access and Turn commits.
- `optimize/`: datasets, scorers, the GEPA metric and runner, compiled-program artifacts.
- `observability.py`: redacted activity previews and MLflow tracing setup.
- `api/`: the FastAPI app, dependencies, schemas, one router per area, and the Turn event stream.
- `session.py`: the per-Session runtime and its registry.
- `engine/turn.py`: one Turn end to end.
- `tui/`: terminal client.
- `cli.py`: the `fleet` command-line entry point.

## How to become a maintainer

There is no formal process recorded. Contributions follow [Contributing](how-to-contribute);
sustained changes in a subsystem, with tests and documentation, are the visible path to ownership.

## Related

- [Contributing](how-to-contribute)
- [Architecture](overview--architecture)
- [Systems](systems)
