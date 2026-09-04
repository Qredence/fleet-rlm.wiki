# Maintainers

Ownership data is derived from `git log origin/main`; the repository has no
`CODEOWNERS` file. Bot accounts are excluded. The history is concentrated in
one maintainer name family, with occasional contributions from test and
automation identities.

| Subsystem | Recent human contributors | Source boundary | Last active area |
| --- | --- | --- | --- |
| RLM execution | Zachary BENSALEM, Zochory | `src/fleet_rlm/rlm/` | Native RLM, DSPy contract, recursion, Session runtime |
| Daytona provider | Zachary BENSALEM, Zochory | `src/fleet_rlm/daytona/` | Broker, leases, Session sandboxes, Workspace Agent |
| Turn pipeline | Zachary BENSALEM, Zochory | `src/fleet_rlm/chat/` | Claims, preparation, lifecycle, authority, cleanup |
| Persistence and Sessions | Zachary BENSALEM, Zochory | `src/fleet_rlm/persistence/`, `src/fleet_rlm/sessions/` | Run state, committed History, migrations |
| Workspace and artifacts | Zachary BENSALEM, Zochory | `src/fleet_rlm/workspace/`, `src/fleet_rlm/artifacts/`, `src/fleet_rlm/attachments/` | Volume files, Memory, attachments, Artifact promotion |
| API and composition | Zachary BENSALEM, Zochory | `src/fleet_rlm/api/`, `src/fleet_rlm/composition/` | FastAPI routes, SSE, runtime inventory, live/test wiring |
| Configuration and observability | Zachary BENSALEM, Zochory | `src/fleet_rlm/config/`, `src/fleet_rlm/observability/` | TOML policy, settings edits, MLflow, PostHog, diagnostics |
| Fleet TUI | Zachary BENSALEM, Zochory | `tools/fleet-tui/` | SSE projection, canonical reducer, rendering, commands |
| Optimization and benchmarks | Zachary BENSALEM, Zochory | `src/fleet_rlm/optimization/`, `scripts/benchmarks/` | GEPA preflight, routing evaluation, lifecycle and long-context benchmarks |

For current contracts, start with [Architecture](overview--architecture),
[Turn pipeline](systems--turn-pipeline), or [RLM runtime](systems--rlm-runtime).
Changes to the terminal client must also follow
`tools/fleet-tui/AGENTS.md`.
