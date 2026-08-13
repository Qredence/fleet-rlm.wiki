# Reference
Active contributors: Zachary BENSALEM


The reference section holds authoritative, implementation-level detail about the fleet-rlm runtime so you can find exact field names, table shapes, version pins, and file paths without re-reading source. It complements the system pages, which explain behavior, and the feature pages, which describe operator-visible flows. Use the reference pages when you need the precise contract, not the rationale.

## Purpose

Reference pages are the single place to look up concrete facts: the structure of `config/fleet.toml`, the layout of the database schema and its codec shapes, the pinned dependency graph, and the toolchain versions the repository builds with. They are intentionally dense and table-heavy. Where behavior matters, they point to the corresponding system or feature page.

## Pages

| Page | Covers |
| --- | --- |
| [Configuration system](systems--configuration) | How `config/fleet.toml` is parsed, merged, and resolved into typed `Settings`. |
| [Configuration](reference--configuration) | The full `fleet.toml` structure: defaults sections, every profile, environment-variable policy, MLflow settings, storage limits, resolution order, the settings API, and the profile matrix. |
| [Data models](reference--data-models) | Database tables and entities, relationships, JSON codec shapes, the `CommittedTurn` and `AssistantPart` vocabulary, and the repository-to-table mapping. |
| [Dependencies](reference--dependencies) | Python runtime dependency table, optional extras, uv overrides with reasons, the TUI dependency table, and toolchain versions. |

## How the pages relate

The reference pages assume you already understand the runtime model. Start with [Architecture](overview--architecture) for the broad picture and [Glossary](overview--glossary) for the domain vocabulary. The [Persistence](systems--persistence) system page explains how the tables in [Data models](reference--data-models) are read and written, while [Configuration system](systems--configuration) explains the resolver behind [Configuration](reference--configuration).

## Source of truth

Every value in these pages comes from the committed repository. The following files are the authoritative inputs, and the pages should be updated whenever these change:

- `config/fleet.toml`
- `src/fleet_rlm/config.py` and `src/fleet_rlm/config_policy.py`
- `src/fleet_rlm/persistence/models.py`
- `migrations/versions/019f5b3c96bd_canonical_coordinated_turn_baseline.py`, `019f7950a1b2_add_turn_settling_recovery.py`, and `019f8c1d2e3f_add_run_recovery_scan_index.py`
- `pyproject.toml`
- `tools/fleet-tui/package.json`
- `scripts/generate_profile_matrix.py`, which generates `docs/reference/profile-matrix.md`

## Conventions

- Every table name, column, and field is written exactly as it appears in source.
- Every file reference is a full path from the repository root.
- Version constraints are quoted exactly as they appear in `pyproject.toml` or `tools/fleet-tui/package.json`.
- The profile matrix is generated; edit the TOML and regenerate it with `uv run python scripts/generate_profile_matrix.py` rather than hand-editing.

## Key source files

| File | Role |
| --- | --- |
| `config/fleet.toml` | Committed runtime policy document and profiles. |
| `src/fleet_rlm/config.py` | Settings model, TOML parsing, profile contracts, environment resolution. |
| `src/fleet_rlm/config_policy.py` | Non-secret policy read/edit service for the settings API. |
| `src/fleet_rlm/persistence/models.py` | SQLAlchemy ORM tables. |
| `migrations/versions/` | Alembic migrations that own live schema evolution. |
| `pyproject.toml` | Python dependencies, extras, uv overrides, and toolchain config. |
| `tools/fleet-tui/package.json` | TUI runtime and dev dependencies. |

See [Persistence](systems--persistence) and [Configuration system](systems--configuration) for behavior, and [Glossary](overview--glossary) for terminology.
