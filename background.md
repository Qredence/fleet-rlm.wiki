# Background and design rationale

These pages explain why the current architecture has its seams. They are
different from the [lore](lore): lore records what Git says happened and
when; background records the engineering rationale that remains relevant now.

## Rationale map

- [Design decisions](background--design-decisions) explains native DSPy, Daytona,
  composition, live-versus-durable contracts, and Run ownership.
- [Pitfalls](background--pitfalls) records failure modes that shaped those decisions.
- [Migration context](background--migration-context) records dated hard cutovers and
  removed surfaces without presenting them as current APIs.

## Current reading order

Start with [system architecture](overview--architecture), then read the
[Turn pipeline](systems--turn-pipeline) and
[RLM runtime](systems--rlm-runtime). Use this section when a
boundary seems more elaborate than a direct implementation: the complexity is
usually protecting replay, provider isolation, or evidence integrity.
