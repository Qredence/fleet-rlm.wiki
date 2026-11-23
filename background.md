# Background

The 0.14 cutover moved Fleet-RLM from a terminal-first app to a browser workspace. It also moved Turn ownership out of the API worker, so a Session does not depend on the process handling one request.

- [Design decisions](background--design-decisions) explains the storage, execution, and streaming boundaries.
- [Migration context](background--migration-context) points returning contributors from old entry points to current code.
- [Lore](lore) covers the dated history rather than the current implementation.

`docs/PRD.md` records the architecture specification. `docs/phases/` records the implementation sequence. Those phase plans are useful historical context, but use the current source for route counts, command names, and supported behavior.
