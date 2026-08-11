# Glossary

Fleet uses distinct names for application scope, conversation state, execution
state, compute, and durable files. These definitions follow
`CONTEXT.md` and the type boundaries in `src/fleet_rlm/`.

## Identity and conversation

**User** is the deterministic process-local actor namespace used by the single
user BYOK API. It is an ownership scope, not caller-supplied authentication.

**Workspace** is the deterministic process-local namespace owning Sessions,
Skills, Attachments, and Artifacts. It is not a Daytona Sandbox checkout or a
provider Volume.

**Session** is a durable conversation with ordered Turns. See [Sessions and
Turns](primitives--sessions-and-turns).

**Turn** is one user message processed to a terminal outcome within a Session.
It is not the same as a Run attempt.

**Run** is one execution attempt for a Turn. It includes claim ownership,
preparation, progress, cancellation, settlement, and cleanup. See [Runs and
claims](primitives--runs-and-claims).

**Committed Turn** is the versioned durable semantic aggregate used for Session
replay. It is not a live trajectory buffer or an SSE frame.

## Compute and storage

**Run Environment** is the explicitly selected execution profile. The public
set contains `daytona`; deterministic testing composition is private.

**Sandbox** is an isolated Daytona compute environment with its own processes,
filesystem, network context, and lifecycle.

**Interpreter Context** is Python state reused across interpreter calls within
one Run. Later Runs receive fresh state.

**Interpreter Lease** is the Run-scoped ownership handle for a Daytona
interpreter and Sandbox binding.

**Workspace Volume Scope** is the Workspace-owned mounted subtree containing
Attachments, Artifacts, Session Workspace files, Memory, Projects, and private
Run files.

**Session Workspace** is immediate private text-file state under
`sessions/{session_id}/workspace/`. It survives failed Runs and Sandbox
replacement but is not committed history.

**Workspace Memory** is the Daytona-only `memory/MEMORIES.md` log. It is
workspace-wide immediate state, distinct from Session History. A bounded
relevant-plus-recent digest may be placed in the next Turn's
`session_context`; full records remain behind Memory Tools. See [Workspace
Memory](systems--workspace-memory).

**Attachment** is a user-provided input owned by the Workspace and staged for a
Run.

**Artifact Candidate** is private generated output pending validation and
promotion.

**Artifact** is a committed, integrity-checked output published at Turn Commit.

**Result Snapshot** is an optional private `result.json` derivative for a
successful Daytona Run. It is not an Artifact or replay source.

## Skills and execution

**RLM** is DSPy's Recursive Language Model execution module. Fleet creates one
fresh native instance per Turn.

**Skill** is a versioned instruction package with a manifest, bounded discovery
metadata, a `SKILL.md` body, and optional resources.

**Skill Card** is the bounded identity, version, name, and description shown
during discovery. It is not the full Skill body or an executable Tool.

**Host Capability** is a trusted host-owned executable capability registered as
an explicit `dspy.Tool`.

**Task Contract** is the host-declared DSPy Signature and bounded
input/output policy selected during Turn preparation.

**Runtime Event** is the closed transport-neutral record of Run progress and
completion. `src/fleet_rlm/api/sse.py` projects it into public UI chunks.

**Tool Event View** is the host-owned allowlist controlling which bounded Tool
metadata can become public evidence.

**Turn Commit** is the atomic successful finalization owned by
`src/fleet_rlm/chat/run_lifecycle.py` after result validation and Artifact
promotion.

## Non-current terms

The current product does not implement Root Sessions, Child Sessions,
cross-Run interpreter state, caller-selectable Execution Mode, `RLMAgent`,
large-input staging modes, Chat Execution Context, public Turn Controls, or
automatic unbounded learned Memory. They should not be used as synonyms for
the implemented Session, Run, or Workspace Memory contracts.

For the implementation map, see [system architecture](overview--architecture) and
[domain primitives](primitives).
