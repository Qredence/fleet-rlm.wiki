# Glossary
Active contributors: Zachary BENSALEM

Domain vocabulary used across the codebase and documentation. Terms are defined as the backend uses them; see [Backend context](https://github.com/qredence/fleet-rlm/blob/main/src/fleet_rlm/CONTEXT.md) for the full shared product language.

## Core objects

| Term | Definition |
| --- | --- |
| Turn | One user request executed by a fresh RLM, opened via `POST /api/sessions/{session_id}/turns` with an `Idempotency-Key`. Streams RuntimeEvents over SSE and commits atomically. |
| Session | A conversation container owning ordered committed Turn history. Owned by the local BYOK User/Workspace scope. |
| Run | The execution record behind a Turn: claim, liveness, final state. Runs and Claims are separate primitives from the Turn's durable content. |
| Run Claim | The idempotent acquisition of a Run identity for a Turn request; transitions are governed by the pure policy in `src/fleet_rlm/chat/run_claim.py` (`transition_claim()`). |
| RLM | Recursive Language Model: DSPy's REPL code agent (`dspy.RLM`). The Root uses Python, native Sub-LM queries, or isolated child RLMs. |
| Root / Sub | Model roles in the delegation ladder: Root is the main RLM; Sub is the cheaper semantic helper LM. |
| Child RLM | An isolated recursive RLM spawned by `rlm_query_batched` (Root-only), one native level deep, returning evidence to the Root. |
| Interpreter Lease | The bounded acquisition of a Daytona interpreter for one Run; admission caps active leases (`max_active_daytona_leases`). |
| Sandbox | A Daytona workspace runtime. Replacing a sandbox remounts the Workspace Volume but drops Python globals. |
| RuntimeEvent | Transport-neutral event emitted during a Turn (reasoning, code, output, tool activity, lifecycle). |
| AssistantPart | Closed Pydantic discriminated union for durable assistant content in committed Turns (`src/fleet_rlm/sessions/assistant_parts.py`). |
| CommittedTurn | The only replay source for Session history, validated through AssistantPart. |

## Storage and files

| Term | Definition |
| --- | --- |
| Workspace Volume Scope | The durable Daytona volume layout owned by Fleet: attachments, artifacts, memory, projects, Session Workspace, Run state, private result snapshots. |
| Session Workspace | Immediate private files under `sessions/{session_id}/workspace/`; survives failed Runs and sandbox replacement. |
| Workspace Memory | Workspace-wide durable log at `memory/MEMORIES.md`; read via `read_workspace_memory`, appended via `remember`, plus list/search/edit/forget tools. |
| Memory digest | Bounded <= 4 KiB relevant-plus-recent digest injected into every Turn's `session_context`. |
| Attachment | A durable uploaded file staged for a Run before execution. |
| Artifact | A published Run output with verified bytes at a UUID-unique durable path; only Turn Commit publishes it. |
| Artifact Candidate | Private Run output staged for promotion; `RunLifecycle.finish()` promotes candidates. |
| Result snapshot | Private commit-gated `result.json` derivative retained for a successful Daytona Run; not an Artifact or API resource. |
| MEMORIES.md lock | Stable zero-byte advisory lock used for one mounted-agent read-modify-publish on memory mutations. |

## Skills and policy

| Term | Definition |
| --- | --- |
| Skill Card | Bounded discovery metadata for one bundled Skill; the startup discovery surface. |
| Bundled Skills | The five shipped Skills: `dspy-rlm`, `long-context`, `workspace-files`, `data-analysis`, `report-builder`. |
| Profile | A named runtime policy in `config/fleet.toml` (e.g., `daytona-recursive`, `daytona-managed`, `daytona-bench`) selecting provider, model, recursion, and tracing settings. |
| default_profile | The `[config] default_profile` key selecting the active profile; changed via TUI `/profiles` or editing TOML, then restart. |
| BYOK | Bring-your-own-key: the local API accepts no Authorization or synthetic identity headers; one deterministic process-local User and Workspace scope. |
| FLEET_* env vars | The only environment variables referenced by the selected policy that supply secrets or endpoints. Ambient `FLEET_CONFIG_PROFILE`/`FLEET_RUN_ENVIRONMENT` selectors are ignored. |

## Runtime and streaming

| Term | Definition |
| --- | --- |
| RuntimeInventory | The complete dynamic route-facing graph installed by FastAPI lifespan (`composition/`), detached before shutdown. |
| SSE chunk | One typed frame of the AI SDK UI v1 stream projected by `src/fleet_rlm/api/sse.py`; validated by the TUI against generated tables. |
| TraceId | Optional public trace correlation on existing `start`/`finish` chunk `messageMetadata` when policy enables MLflow trace exposure. |
| Delegation ladder | Root's cheapest-sufficient ordering: Python, native Sub-LM queries, one child RLM, ordered child batch. |
| Snapshot (Daytona) | The immutable sandbox image `fleet-rlm-python313-v5` used for provisioning. |
| traceId | See TraceId. |

## Tooling

| Term | Definition |
| --- | --- |
| pi-tui | The terminal rendering library (`@earendil-works/pi-tui@0.84.0`); the only renderer. |
| `fleet` CLI | Supervised launcher (`src/fleet_rlm/cli/main.py`) that runs backend + pi-tui, doctor, and backend-only modes. |
| `make api-sync` | The only way to regenerate `openapi.yaml` and the TUI generated types; never hand-edit either. |
| Idempotency-Key | Required header on Turn creation; same-key retries replay or return the claimed Run. |
