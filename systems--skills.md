# Skills

**Active contributors:** Zachary BENSALEM

An Agent Skill is a Markdown instruction set, not an executable plugin. The registry in `backend/src/fleet_rlm/skills.py` reads YAML frontmatter and the Markdown body. The browser's **Capabilities** page lists the catalog and previews instructions via `GET /api/skills` and `GET /api/skills/{name}`.

## Bundled and installed Skills

At startup the API loads `<skills_dir>/*/SKILL.md` (`FLEET_SKILLS_DIR`, default `skills` relative to the process). The seven definitions bundled in `backend/skills/` are `chart-visualization`, `data-analysis`, `document-extraction`, `recursive-synthesis`, `scientific-computing`, `skill-creator`, and `spreadsheet-audit`.

1. Ask Fleet to create a Skill, optionally pinning `@skill-creator`. That Skill instructs Fleet to write `/workspace/artifacts/<name>/SKILL.md`. Creating the Artifact does not install it.
2. Open the Artifact in the [Workspace file preview](features--workspace-files) and review its YAML and instructions. **Install skill** is offered when the browser can hash the complete preview (up to 64 KiB).
3. The install request sends the Artifact path and its SHA-256 to `POST /api/sessions/{session_id}/skills`. The API checks the registered Artifact and the current file bytes against that digest. If the file changed, reopen the preview. The file must be UTF-8, with YAML frontmatter containing a nonempty `description`, a lowercase kebab-case `name` of up to 64 characters, and a nonempty body.

The registry writes installed definitions atomically under `<skills_dir>/.installed/<name>.md`. The API overlays them on the bundled catalog when it lists Skills or prepares a Turn. Names cannot overwrite bundled definitions or different installed content. Installs are available to all Sessions served from that directory, not just the source Session; deployments with multiple replicas need a shared, persistent, writable skills directory for consistent visibility.

## Selecting a Skill for a Turn

- **Explicit:** Pick Skills in the composer or type a known `@skill-name` in the prompt. The API merges mentions with `pinned_skills`, deduplicates them, and rejects unknown explicit pins with HTTP 422. Pins bypass the automatic selector and apply to the request, not a saved Session preference.
- **Automatic:** With no pins, Fleet sends at most 40 candidates to a standalone TypeSafe Jev `dspy.Predict`, shortlisting by lexical overlap with names and descriptions if necessary. `Noul` decides whether any Skill is needed. With multiple candidates, `Choice` supplies the primary label and probability evidence. When a Skill is needed, Fleet takes up to two candidates with probabilities at least 0.25, ranked using calibration weights when available, or falls back to the primary label when none qualify. A single candidate uses only the yes/no decision. See [Optimization](systems--optimization) for the optional selector calibration.

Selected bodies become the RLM's `active_skills` input, and the [Turn stream](features--turns) reports active names and scores. Optional `allowed_tools` (`allowed-tools` is also accepted) names can only match tools explicitly bound by the host; the chat API does not supply such a binding. `mcp_servers` is parsed as metadata, not connected automatically. Neither field grants new runtime access.

| Source | Responsibility |
| --- | --- |
| `backend/skills/skill-creator/SKILL.md` | Instructions for authoring the installable Artifact |
| `backend/src/fleet_rlm/skills.py` | Registry, validation, atomic installation, and Jev selection |
| `backend/src/fleet_rlm/api.py` | Catalog, verified installation, and Turn pin handling |
| `backend/src/fleet_rlm/agent.py` | Skill instructions and host-tool binding |
| `frontend/src/pages/CapabilitiesPage.tsx` | Catalog and Skill detail |
| `frontend/src/components/agent/FilePreview.tsx`, `frontend/src/components/agent/ChatComposer.tsx` | Review and install an Artifact; pin Skills |
