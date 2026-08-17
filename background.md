# Background

This section holds the technical rationale behind Fleet RLM's design rather than how-to instructions. Codes and docs describe what the system does; these pages record why it is shaped this way, so a reader can tell a deliberate constraint from an accident worth fixing.

The pages:

- [Design decisions](background--design-decisions), the durable architecture choices (DSPy-only LLM access, transport-neutral events, ownership splits, the exclusive Daytona boundary) with the reasoning from `docs/architecture.md`, `src/fleet_rlm/AGENTS.md`, and `src/fleet_rlm/CONTEXT.md`.
- [Pitfalls](background--pitfalls), the danger zones where a plausible-looking change breaks an invariant, and the guard that enforces each one.
- [Migration context](background--migration-context), what remains relevant today from the project's renames, resets, and cutovers when you touch migrated surfaces.

For the narrative timeline, see [Lore](lore). For the implementation view of the same constraints, see [Architecture](overview--architecture) and the systems pages.
