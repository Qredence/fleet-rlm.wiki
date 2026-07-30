# Glossary

Project-specific terms used throughout the wiki and codebase.

| Term | Meaning |
| --- | --- |
| Run Environment | The execution backend for Turns. The canonical public set is `deno` and `daytona`. |
| Turn | One unit of user-initiated work on a Session: input, execution, streamed evidence, and an atomic commit. |
| Run | The execution attempt behind a Turn. A Turn may replay a committed Run instead of re-executing. |
| Claim | The atomic ownership state of a Turn/Run, driven by the pure state machine in `src/fleet_rlm/chat/turn_claim.py` (`transition_claim`). |
| CommittedTurn | The only durable, replayable record of a Turn. Serialized solely by `CommittedTurnCodec` in `src/fleet_rlm/sessions/committed_turn.py`. |
| CommittedPart | A typed fragment of a CommittedTurn (reasoning, code, output, tool call, text, usage, artifact, ...). |
| RLM | Recursive Language Model — DSPy's `dspy.RLM`, a REPL-driven recursive execution loop. Never RAG or `dspy.Retrieve`. |
| RuntimeEvent | A transport-neutral typed event emitted during execution (`src/fleet_rlm/rlm/events.py`), projected to SSE. |
| Interpreter Lease | A checked-out Daytona Sandbox interpreter for one Turn, acquired via `DaytonaSessionManager`. |
| Workspace Volume Scope | The Daytona Volume subtree owned by the process-local Workspace: attachments, artifacts, Session Workspace, memory. |
| Session Workspace | Durable per-Session files under the Volume; append/update-only, no delete Tool. |
| Workspace Memory | A fixed `MEMORIES.md` at the Workspace Volume root, appended as UTC-timestamped records, immediate and commit-independent. |
| Attachment | An uploaded durable input file staged for the Runs that reference it. |
| Artifact Candidate | A private Run output file. Becomes a durable Artifact only when verified bytes and metadata commit with the Turn. |
| Result snapshot | A private commit-gated `result.json` derivative of a successful Daytona Run (`src/fleet_rlm/result_snapshot.py`). Not an Artifact. |
| Skill | A bundled, host-owned instruction package (SKILL.md plus resources) discoverable through bounded Skill Cards. |
| Skill Card | The bounded startup discovery surface for a Skill: identity, version, summary. |
| Profile | A named policy section in `config/fleet.toml` selecting the Run Environment, model roles, and env-var names for secrets. |
| BYOK | Bring Your Own Key: the API never returns provider credentials; profiles name the environment variables that hold them. |
| AI SDK UI v1 stream | The public SSE chunk protocol (`x-vercel-ai-ui-message-stream: v1`) projected by `src/fleet_rlm/api/sse.py`. |
| Live proof | The opt-in `FLEET_LIVE=1` Daytona MVP verification receipt produced by `scripts/live_daytona_verify.py`. |
| Snapshot | The immutable Daytona image (`-v<integer>` versioned, e.g. `fleet-rlm-python313-v4`) used to create Sandboxes. |
| Local scope | The deterministic process-local User and Workspace, resolved by `src/fleet_rlm/api/local_scope.py`. No Authorization headers. |
| LLM role | A flat model assignment in a profile: `root` (main RLM LM) or `sub` (recursive sub-LM). |
| `read_session_history` | The host Tool exposing bounded committed history (256 KiB aggregate byte budget) to the RLM. |
