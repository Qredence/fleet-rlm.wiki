# Primitives
Active contributors: Zachary BENSALEM, Zochory

Primitives are the shared domain objects of fleet-rlm: the closed, validated
value types that the FastAPI backend, the persistence layer, and the TUI all humor
about when they talk about a Turn, a Run claim, an Artifact, a Skill, or an event.
They are transport-neutral; each wire format (SSE chunks, durable rows, TUI state)
adapts into them instead of defining its own vocabulary.

| Domain | Primitive objects | Canonical source | Page |
|--------|-------------------|------------------|------|
| Sessions and turns | `SessionRecord`, `TurnInput`, `CommittedTurn`, the 13-member `AssistantPart` union | `src/fleet_rlm/sessions/` | [Sessions and turns](primitives--sessions-and-turns) |
| Runs and claims | `ClaimState`, `ClaimCommand`, `decide_claim_transition`, `RunAuthority`, idempotency-key/heartbeat/fence vocabulary | `src/fleet_rlm/chat/run_claim.py` | [Runs and claims](primitives--runs-and-claims) |
| Artifacts and attachments | `AttachmentRef`, `ArtifactCandidate`, `ArtifactRef`, `VolumePaths`, Workspace Memory records | `src/fleet_rlm/workspace/`, `src/fleet_rlm/artifacts/` | [Artifacts and attachments](primitives--artifacts-and-attachments) |
| Skills and profiles | `SkillCard`, `SkillManifest`, `SkillSelectionRef`, `config/fleet.toml` profile blocks | `src/fleet_rlm/skills/`, `config/fleet.toml` | [Skills and profiles](primitives--skills-and-profiles) |
| Runtime events | The 20-kind canonical event union (`turn_start` … `structured_result`) | `src/fleet_rlm/rlm/events.py` | [Runtime events](primitives--runtime-events) |
| Sandbox bindings | `SandboxBinding`, provider-neutral volume subpaths | `src/fleet_rlm/runtime/bindings.py` | [Sessions and turns](primitives--sessions-and-turns#runtime-bindings) |

## Reading order

Start with [runtime events](primitives--runtime-events) to see the single closed
vocabulary every projection converges on, then
[sessions and turns](primitives--sessions-and-turns) for the durable side of a Turn.
Implementation detail lives on the systems pages
([turn pipeline](systems--turn-pipeline),
[persistence](systems--persistence)); the cross-cutting narrative lives in
[canonical events](features--canonical-events).
