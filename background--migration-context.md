# Migration context

What someone touching historically migrated surfaces must know today. The full narrative timeline is in [Lore](lore); this page is the operational summary of what each migration left behind.

## The rlm-dspy-modal rename (February 2026)

The project began as `rlm-dspy-modal` on 2026-02-06 and renamed itself within 24 hours; the egg-info was deleted 2026-02-07 and `v0.1.0` tagged minutes later. Practical residue: ancient documentation or package metadata mentioning `rlm-dspy-modal` describes nothing that survives. The Modal substrate itself was removed two months later, so any reference to it is doubly dead.

## The 0.5 reset (2026-04-25)

`v0.5.0` declared Fleet RLM a Daytona-only workbench and removed the Modal runtime surface, the FastMCP server surface, `fleet-rlm init`, and the hosted-worker orchestration path in one release. Whoever touches `src/fleet_rlm/daytona/` should know it is the first and only substrate since that date; there is no pluggable-backend seam intended for a second provider, only the private deterministic testing composition. The DSPy ReAct `FleetAgent` core this release introduced was itself replaced in July.

## MIPROv2 lived six days (2026-06-11 to 2026-06-17)

MIPROv2 arrived in `v0.5.50` and was removed in `v0.6.0`, which made GEPA (`src/fleet_rlm/optimization/`, `scripts/optimize/`) the sole public optimizer. Residue: benchmark or eval docs claiming MIPROv2 results describe a deleted code path; do not "restore" it. GEPA's dataset and judge alignment flow through the Unity Catalog evaluation dataset in `scripts/benchmarks/rlm_eval_dataset.py`.

## The RLM-native cutover (2026-07-13)

`71e792710` restored the clean-backend exit-bar invariances and `a36b25605` swapped the parallel backend in on 2026-07-13; the same day deleted the React frontend (`754effdb6`, replaced by `tools/fleet-tui`), the legacy top-level chat, `/api/v1`, and WebSocket execution. Ten days later (`ffacff706`, 2026-07-22) the last compatibility shims were pruned. What this means today:

- There is no legacy backend to keep compatible with. The reintroduction of `/api/v1`, WebSocket execution, or a dual-serve path is an affirmed anti-goal in `src/fleet_rlm/AGENTS.md`.
- `src/fleet_rlm/app.py` in its current form dates to 2026-07-11 (`f61fd0454`), not to the original package; treat pre-cutover docs about server layout as folklore unless re-verified.
- The TUI that replaced the web frontend is pi-tui only; a future graphical client is separate work that must consume the FastAPI HTTP/SSE contract, not resurrect the old surfaces.

## The DSPy 3.3.0 migration (June to August 2026)

`v0.5.50` (2026-06-11) dropped Fleet's local DSPy monkeypatch modules in favor of pinned upstream `3.3.0b1`; `v0.7.0` (2026-08-15) finalized against the released `3.3.0` and adopted `max_iters` verbatim end-to-end with no adapter layer (`55c480c86`). Residue: every model must resolve a provider under the pinned DSPy line; rlms accept `max_iters`, not a Fleet budget ledger; CI pins the supported DSPy version (`.github/workflows/check-dspy-pin*`). Do not reintroduce patch modules or compatibility adapters.

## Legacy memory root migration

Workspace Memory used to live at the Volume root as `MEMORIES.md`; the canonical location is now `memory/MEMORIES.md` under the already workspace-scoped Volume mount. The migration happens on first open and never loses content: a pre-existing root file moves into `memory/` and remains readable under the v1/v2 tolerance rules. Reach for `src/fleet_rlm/daytona/workspace_memory.py`, not filename heuristics, when working near this surface.

## AssistantPart v1 replay

Durable assistant content is validated through the closed Pydantic discriminated union in `src/fleet_rlm/sessions/assistant_parts.py`. Older committed Turns serialize under a v1 AssistantPart fingerprint; `TurnInput.acceptable_fingerprints` (`src/fleet_rlm/sessions/models.py`) declares which fingerprints a replay may accept, and `src/fleet_rlm/persistence/repositories/run_claim_decisions.py` rejects idempotent replay of a fingerprint outside that set. Anyone extending the AssistantPart vocabulary must extend the fingerprint policy so existing committed history stays replayable; changing the durable vocabulary without touching `acceptable_fingerprints` silently breaks replay of old turns.

## Related pages

- [Lore](lore) for the commit-level timeline behind these dates.
- [Design decisions](background--design-decisions) for the invariants the cutover installed.
- [Pitfalls](background--pitfalls) for the guards that keep removed surfaces from returning.
