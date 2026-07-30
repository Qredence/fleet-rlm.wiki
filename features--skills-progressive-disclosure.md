# Skill disclosure

Fleet-RLM ships five bundled Skills that teach the RLM how to work in this environment. Skills are revealed progressively: a bounded card at startup, the full body only when loaded, and resources only on demand. Operators can also pin exact Skill versions to control what a Turn may use.

## Bundled Skills

The catalog is static and in-memory, installed by `create_app()` from `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/skills/bundled/`:

| Skill | Version | Purpose |
| --- | --- | --- |
| `dspy-rlm` | 1.0.0 | Defines `dspy.RLM` as the Recursive LM / REPL loop (never RAG or `dspy.Retrieve`) |
| `long-context` | 2.0.0 | Working within long contexts and the history byte budget |
| `workspace-files` | 1.0.0 | Using Session Workspace files and Workspace Memory |
| `data-analysis` | 1.0.0 | Data analysis workflow; the only Skill with a custom DSPy Signature |
| `report-builder` | 1.0.0 | Writing long reports to files and submitting short summaries |

## Progressive disclosure

The disclosure ladder has three rungs:

1. **Skill Cards.** At startup the backend hands the RLM bounded cards: identity, version, and summary only. `GET /api/skills` returns the same card list to clients.
2. **Full body.** The RLM loads a Skill body with the host tool `load_skill` (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/skills/tools.py`).
3. **Resources.** Bundled resource files arrive only through the host tool `read_skill_resource`.

Resolution and version matching live in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/skills/resolver.py`.

## Selection modes

- **No selection.** The RLM decides on its own and may load up to four Skills per Turn.
- **Pinned selection.** The operator picks exact name-plus-version pairs (TUI `/skills` and `/skill`). Those versions preload before the Turn starts and the Turn is restricted to them; the RLM cannot load anything outside the selection.

## Rules and limits

- At most one selected Skill may supply a custom validated DSPy Signature. Today that is `data-analysis`; its Signature shapes the RLM call for the Turn.
- Skill markdown cannot register host tools. A Skill is instructions and resources only; every executable capability comes from the host tool surface.
- All five Skills are version-pinned packages owned by the host. There is no user-installed Skill path.

## Related pages

- [Skill system internals](systems--skills)
- [Workspace files and memory](features--workspace-files-memory)
- [Glossary](overview--glossary)
