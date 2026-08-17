# Reference

The reference lens holds the knob-level, schema-level, and pin-level ground
truth for Fleet RLM: the committed TOML policy file, the durable SQL schema and
JSON codecs, and the locked dependency set with its override policy. These
pages describe what is shipped, not how it is assembled; for the architecture
narrative behind each area, follow the linked systems pages.

| Page | Covers |
|---|---|
| [Configuration](reference--configuration) | Every section and key of `config/fleet.toml`, profiles, named env vars, loopback-editable subset |
| [Data models](reference--data-models) | SQLAlchemy tables in `src/fleet_rlm/persistence/models.py`, constraints, Alembic baseline, JSON codecs |
| [Dependencies](reference--dependencies) | Runtime deps from `pyproject.toml`, `[tool.uv]` overrides, extras, TUI packages |

Related reading: [systems/configuration](systems--configuration) for the
resolution architecture and [systems/persistence](systems--persistence)
for the repository and claim machinery that sits on top of the schema.
