# Background

Why the runtime looks the way it does. These pages record the refactor that produced Fleet RLM Lite
and the design trade-offs that survived it.

Active contributors: Zachary Bensalem

## Pages

| Page | Covers |
| --- | --- |
| [Refactor to Lite](background--refactor-to-lite) | What the legacy architecture was, when it was removed, what replaced it |
| [Design decisions](background--design-decisions) | Decisions with consequences, and where each is implemented |

## Why this section exists

The repository history is short but dense: 2,834 commits between February and October 2026, ending in
a full replacement of the application (PR #623). Code alone does not explain why workspace bytes live
on a Daytona Volume instead of Postgres, why the HTTP API has no authentication, or why a transport
failure is treated as an unknown outcome. Those answers are in the commits, the architecture
document, and the design decisions collected here.

## Related

- [Lore](lore) — the dated narrative history
- [Architecture](overview--architecture) — the current system
- [Security](security) — trust boundaries in practice
