# Primitives

Core domain concepts of Fleet RLM: what each one is, its invariants, and where it shows up. These pages define the vocabulary the rest of the wiki builds on; internals live under [Systems](systems) and shorter term definitions live in the [Glossary](overview--glossary).

- [Sessions and turns](primitives--sessions-and-turns), the conversation container, the versioned `TurnInput`, and the frozen `CommittedTurn` that is the only replay source.
- [Runs and claims](primitives--runs-and-claims), the unit of execution authority, the durable claim state machine, recovery, and cancellation.
- [Artifacts and attachments](primitives--artifacts-and-attachments), committed Run outputs promoted to durable Artifacts, and operator uploads staged into Runs.
- [Skills and profiles](primitives--skills-and-profiles), the immutable bundled Skill catalog with version-pinned selections, and the named TOML policy profiles that resolve all runtime settings.

Cross-cutting views: [Architecture](overview--architecture) for the process and data flow, and the systems pages for sessions, artifacts, configuration, and the turn pipeline.
