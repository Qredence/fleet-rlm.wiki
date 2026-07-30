# Background

Rationale and cautionary knowledge for the fleet-rlm backend: why the architecture looks the way it does, and the known ways to break it.

## What this section covers

The [overview](overview--architecture) pages describe what the system is, and [lore.md](lore) tells the story of how it got here. This section records something different: the reasoning behind load-bearing rules, and the traps that catch contributors who do not know them.

## Pages

- [Design decisions](background--design-decisions) — the invariants the backend enforces, with file evidence and the reasoning behind each one, drawn from `docs/agent-harness/architecture-invariants.md` and `docs/adr/0003-dspy-program-composition.md`.
- [Pitfalls](background--pitfalls) — the failure modes that come from violating those decisions: pinned pre-release DSPy, fail-closed config, non-atomic workspace writes, and more.

## How to use it

Read design decisions before changing anything under `src/fleet_rlm/rlm/`, `src/fleet_rlm/daytona/`, or `src/fleet_rlm/chat/`. Read pitfalls before bumping a dependency, renaming an environment variable, or touching Turn settlement. If you are looking for how to write code that follows these rules day to day, see [patterns and conventions](how-to-contribute--patterns-and-conventions).
