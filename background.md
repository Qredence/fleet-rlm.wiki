# Background
Active contributors: Zachary BENSALEM


The Background pages collect the reasoning and history behind Fleet RLM's current shape. The main documentation describes how the system works today; these pages explain why it is built the way it is and what changed to get here. They are useful when a design choice looks surprising, when a migration has already happened and you only see its result, or when you want to know which trap a piece of code is defending against.

## What these pages cover

- [Design decisions](background--design-decisions): the fifteen or so decisions that define the architecture, each with its rationale, the files that carry it, and the trade-offs accepted.
- [Pitfalls](background--pitfalls): the danger zones the backend defends against, with the concrete mitigations and the file paths where each guard lives.
- [Migration context](background--migration-context): the surfaces that were removed (web frontend, `/api/v1`, WebSocket, hosted auth) and what replaced them, with dates pulled from git history.

The three pages share one theme: Fleet RLM repeatedly chooses a narrower, more contract-bound option over a wider one, and it fails closed rather than degrading silently. That pattern shows up in design, in pitfall handling, and in each migration.

## How this fits the rest of the wiki

Background sits behind the other sections. If you want the running system, start at [Overview](overview) and the [Architecture](overview--architecture) page. For how Turns flow and where persistence and claims live, see the [Turn pipeline](systems--turn-pipeline) and the [Persistence](systems--persistence) system pages. For the rules you must not break while editing, see [Patterns and conventions](how-to-contribute--patterns-and-conventions). For the raw commit and author figures behind the history, see [By the numbers](by-the-numbers), and for the narrative arc of the project, see [Lore](lore).

## Reading order

1. [Design decisions](background--design-decisions) if you want the architecture rationale.
2. [Pitfalls](background--pitfalls) if you are about to touch execution, memory, or the interpreter.
3. [Migration context](background--migration-context) if you are cleaning up dead code or wondering why a surface no longer exists.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/AGENTS.md` | The backend contract: the single source for architecture and invariants. |
| `docs/architecture.md` | The human-readable architecture narrative behind the implementation. |
| `docs/agent-harness/architecture-invariants.md` | The mechanical invariants that automated checks enforce. |
| `scripts/check_codebase_tree.py` | The AST check that enforces the Daytona SDK boundary and route injection rules. |
