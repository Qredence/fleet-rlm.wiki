# Reference

Reference pages collect the exact, version-pinned facts of the project: the committed TOML policy schema, the durable data shapes, and the pinned dependency set. Use them when you need a field name, a default, or a constraint rather than a narrative.

## Pages

| Page | Scope |
| --- | --- |
| [configuration.md](reference--configuration) | Exhaustive `config/fleet.toml` reference: sections, fields, defaults, environment references, and profile overrides |
| [data-models.md](reference--data-models) | ORM tables, migration baseline, `CommittedTurn` parts, the `RuntimeEvent` union, and the result snapshot schema |
| [dependencies.md](reference--dependencies) | Core, optional, and TUI dependencies with pin policy, CVE overrides, and external services |

## Related pages

- [Configuration architecture](systems--configuration) for how policy loading works
- [Persistence internals](systems--persistence) for engine and repository behavior
- [Getting started](overview--getting-started) for the fast path to a running backend
