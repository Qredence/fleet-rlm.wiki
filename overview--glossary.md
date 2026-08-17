# Glossary

Project-specific terms and domain vocabulary. Where a term maps to code, the owning file is linked.

| Term | Meaning |
| --- | --- |
| **RLM (Recursive LM)** | A DSPy recursive REPL agent (`dspy.RLM`) that alternates LM calls with Python execution in an interpreter. Never RAG or `dspy.Retrieve`. See `src/fleet_rlm/rlm/`. |
| **Turn** | One user request and its assistant response, executed as a single API call over SSE. See [Sessions and turns](primitives--sessions-and-turns). |
| **Run** | The concrete execution backing a Turn, including claim, preparation, RLM execution, and commit. See [Runs and claims](primitives--runs-and-claims). |
| **Claim** | The atomic fencing decision that binds a client (idempotency key) to at most one active Run. Applied through one `transition_claim()` seam in `src/fleet_rlm/chat/run_claim.py`. |
| **Run ownership** | Centralized holder for a claimed Run's lifetime state, receipts, and settlement (P21; `src/fleet_rlm/chat/run_ownership.py`, `run_runtime_owner.py`). |
| **Interpreter Lease** | Borrowed interpreter execution context used by the RLM; Daytona admission bounds acquiring or active leases (`src/fleet_rlm/daytona/admission.py`). |
| **Sandbox Lease** | Object owning one Daytona sandbox's confirmed creation and deletion with typed cleanup receipts (`src/fleet_rlm/daytona/sandbox_lease.py`). |
| **Workspace Volume Scope** | The `workspaces/<workspace_id>` subpath mounted for all durable user files, memory, attachments, and artifacts. |
| **Session Workspace** | Immediate private files under `sessions/{session_id}/workspace/`, independent of Turn Commit; edited through host-mediated workspace tools. |
| **Workspace Memory** | Workspace-wide `memory/MEMORIES.md` log with v1/v3 records, edited through `remember`/edit/forget tools; every Turn gets a bounded 4 KiB digest. See `src/fleet_rlm/daytona/workspace_memory.py`. |
| **Attachment** | User-uploaded bytes staged into the volume before metadata commits; referenced by runs. |
| **Artifact** | Committed deliverable content published at Turn Commit from private Artifact Candidates. |
| **Artifact Candidate** | Private run output staged for promotion; only Turn Commit publishes it (`src/fleet_rlm/artifacts/`). |
| **Memory Candidate** | Autonomous learning proposal recorded in host run state; promoted post-commit via the crash-recoverable outbox (P23). |
| **Committed Turn** | The only replay source: versioned durable record of a Turn's parts (`src/fleet_rlm/sessions/committed_turn.py`). |
| **AssistantPart** | Closed Pydantic discriminated union for durable assistant content (`src/fleet_rlm/sessions/assistant_parts.py`). |
| **RuntimeEvent** | Transport-neutral event emitted during a turn; projected to SSE by `src/fleet_rlm/api/sse.py`. |
| **Canonical event** | Closed semantic event vocabulary (`src/fleet_rlm/events/canonical.py`) that both live and durable wire shapes adapt into (P24). |
| **Idempotency-Key** | Required request header for `POST /api/sessions/{id}/turns`; binds retries to the same Run. |
| **SyncBridgeDispatcher** | The explicit, allowlisted async-to-sync seam exposed only to DSPy's synchronous `CodeInterpreter.execute()` path (`src/fleet_rlm/daytona/dspy_sync_bridge.py`). |
| **Workspace Agent** | Versioned program installed into the sandbox with a fail-closed handshake; runs constrained filesystem/memory operations locally (P22; `src/fleet_rlm/daytona/workspace_agent.py`). |
| **Broker** | HTTP-in-sandbox tool transport: pure source generation (`broker_source.py`) plus poller/fulfiller (`http_broker.py`). |
| **Profile** | Named runtime policy in `config/fleet.toml` selecting environment, LLM roles, limits, tracing. See [Profiles and policy](features--profiles-and-policy). |
| **Fail-closed** | Design rule: missing prerequisites (provider, handshake, profile) abort startup/execution instead of degrading. |
| **GEPA** | DSPy signature optimizer; used only in the offline optimization lane (`src/fleet_rlm/optimization/`, `scripts/optimize/`). |
| **Prime Oolong** | The long-context benchmark lane (`make benchmark-oolong`). |
| **BYOK** | Bring-your-own-key: deployments never leak server-level secrets to authenticated users; see [BYOK](features--byok). |
| **Fail settlement** | Lifecycle path that records a failed run durably without committing a Turn. |
| **Result snapshot** | Private commit-gated `result.json` derivative of a successful Run; not an Artifact or API resource (`src/fleet_rlm/result_snapshot.py`). |
| **Progressive disclosure** | Skill loading model: bounded cards at startup, full `SKILL.md` on invocation, resources after the body. See `src/fleet_rlm/skills/`. |
| **`session_context`** | Bounded per-Turn context payload injected into every Signature request. |
| **Trajectory reconciliation** | Post-completion use of the native RLM trajectory to fill live-observation gaps for the stream and durable record. |
| **Freshness guard / drift checks** | Repo hygiene lanes (`make check-docs`, `make check-codebase-tree`) that keep docs, contracts, and ownership maps aligned. |
