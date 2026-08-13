# Primitives
Active contributors: Zachary BENSALEM


Primitives are the foundational domain objects that appear across three or more subsystems in fleet-rlm. This lens describes the object model and invariants of each primitive and where it shows up, and links to the systems pages for implementation depth. The companion [glossary](overview--glossary) defines the shared vocabulary.

## What counts as a primitive

A primitive is a domain value with a stable shape, enforced invariants, and a presence that spans multiple systems. In fleet-rlm the primitives are:

- **Sessions and Turns**: the conversation container and one user request executed by a fresh RLM.
- **Runs and Claims**: the execution record behind a Turn, including idempotent identity acquisition and transition policy.
- **Artifacts and Attachments**: durable uploaded input staged before a Run, and verified published Run output.
- **Skills and Profiles**: bounded discovery metadata for model workflows, and named runtime policy.
- **Runtime Events**: transport-neutral records of what happened during a Turn.

The primitives share a spine: a Session owns an ordered list of committed Turns, each Turn is backed by one Run, each Run claims an identity and produces an Artifact at commit, and every Turn emits Runtime Events while it runs.

## How the primitives interrelate

```mermaid
graph LR
    S[Session<br/>sessions/models.py] -->|owns ordered committed Turns| T[Turn<br/>sessions/committed_turn.py]
    T -->|backed by one Run| R[Run + Claim<br/>chat/run_claim.py]
    R -->|idempotent claim, transition policy| C[ClaimState<br/>running/settling/terminal]
    R -->|publishes at Turn Commit| A[Artifact<br/>artifacts/promotion.py]
    R -->|emits during execution| E[RuntimeEvents<br/>rlm/events.py]
    T -->|selected input| P[Profile<br/>config/fleet.toml]
    T -->|bounded discovery| SK[Skill Card<br/>skills/models.py]
    E -->|projected by| SSE[SSE stream<br/>api/sse.py]
    A -->|verified bytes| DL[GET /api/artifacts/{id}]
```

Reading left to right, a Turn request binds a Session, a Run claim, and selected Skills to a chosen Profile. The Run's RLM execution produces Runtime Events that are projected over SSE. On commit the same Run publishes Artifacts into the Session history, and only then does the committed Turn become replayable.

## Pages in this lens

- [Sessions and Turns](primitives--sessions-and-turns): the conversation container and the committed durable result.
- [Runs and Claims](primitives--runs-and-claims): execution identity, liveness, and pure transition policy.
- [Artifacts and Attachments](primitives--artifacts-and-attachments): staged input and published output.
- [Skills and Profiles](primitives--skills-and-profiles): discovery metadata and named runtime policy.
- [Runtime Events](primitives--runtime-events): transport-neutral delivery records and the SSE projection.

## Systems links

For implementation depth, see the systems pages: [Turn pipeline](systems--turn-pipeline), [Sessions and history](systems--sessions-history), [Artifacts](systems--artifacts), [Skills](systems--skills), and [Configuration](systems--configuration).

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/sessions/models.py` | Session, Turn input, and History domain values. |
| `src/fleet_rlm/sessions/committed_turn.py` | The durable committed Turn aggregate. |
| `src/fleet_rlm/sessions/assistant_parts.py` | Closed Pydantic vocabulary for durable assistant content. |
| `src/fleet_rlm/chat/run_claim.py` | Pure Run claim transition policy. |
| `src/fleet_rlm/artifacts/promotion.py` | Pure Artifact promotion policy. |
| `src/fleet_rlm/rlm/events.py` | Closed Runtime Event delivery records. |
| `src/fleet_rlm/skills/models.py` | Skill Card and selection domain types. |
