# Browser client

Active contributors: Zachary Bensalem

## Purpose

`frontend/` is the React single-page workspace for Fleet-RLM. It lists sessions (threads) and projects, streams each turn's AI SDK frames into a chat transcript, shows workspace files and artifacts beside the chat, and exposes project context, memory review, Skills, provider management, settings, and the optimization control plane. Every network call goes through one token-aware client in `frontend/src/lib/api.ts`. The browser holds no backend, sandbox, or provider credentials and renders only message parts the server produced. See [Architecture](overview--architecture) for the server side.

## Directory layout

| Path | Contents |
| --- | --- |
| `frontend/src/main.tsx` | Root render: `HashRouter`, `MotionConfig`, `TooltipProvider` |
| `frontend/src/App.tsx` | Shell, routes, sidebar wiring, session/project mutations, token storage |
| `frontend/src/pages/` | `ProjectPage`, `MemoriesPage`, `CapabilitiesPage`, `OptimizationPage` |
| `frontend/src/components/agent/` | `SessionWorkspace`, `ChatComposer`, `MessageParts`, previews, traces, settings |
| `frontend/src/components/optimization/` | Optimization control-plane sections and reports |
| `frontend/src/components/` | Sidebar, project context, dialogs, `Markdown`, `Deferred` |
| `frontend/src/components/ui/` | Local wrapper layer over Base UI, Streamdown, and layout primitives (46 files) |
| `frontend/src/hooks/` | Sessions, projects, chat, files, knowledge, optimizations, theme |
| `frontend/src/lib/` | API client, chat transport, message types, file tree, workspace state, helpers |
| `frontend/src/index.css` | Tailwind v4 entry and semantic tokens |
| `frontend/src/test/dom.ts` | jsdom setup shared by DOM tests |
| `frontend/check-design.mjs`, `frontend/check-lint.mjs` | Design and complexity lint ratchet |
| `frontend/e2e/project-workspace.spec.ts` | Playwright scenario against a live stack |

## Key abstractions

| Abstraction | Location | Role |
| --- | --- | --- |
| `Workspace` | `frontend/src/App.tsx` | Token-scoped API, sessions, projects, Skills, running state, sidebar, routes |
| `useSessions` | `frontend/src/hooks/use-sessions.ts` | Session list, remembered session in `localStorage`, serialized mutations |
| `useProjects` | `frontend/src/hooks/use-projects.ts` | Project list, revision merge, 409 reload, `useProjectFiles`, `saveToProject` |
| `useSessionChat` | `frontend/src/hooks/use-session-chat.ts` | One streaming chat per session; lazy transport load; rollback of rejected sends |
| `createStreamingChat` | `frontend/src/lib/chat-stream.ts` | AI SDK `Chat` with `DefaultChatTransport`; `ChatObserver` syncs `useChat` |
| `chatFetch` | `frontend/src/lib/chat-fetch.ts` | Retries a 409 right after Stop within `STOP_RETRY_WINDOW_MS` |
| `FleetMessage` | `frontend/src/lib/messages.ts` | `UIMessage` typed with Fleet data parts and tools |
| `SessionWorkspace` | `frontend/src/components/agent/SessionWorkspace.tsx` | Transcript, composer, dock or drawer Files panel, project views |
| `MessageParts` | `frontend/src/components/agent/MessageParts.tsx` | Reasoning, Python and subagent traces, activity summary, artifacts, answer |
| `useWorkspaceFiles` | `frontend/src/hooks/use-workspace-files.ts` | Merged session/workspace listing and upload queue |
| `workspaceSelection` | `frontend/src/lib/workspace-browser.ts` | Files panel tab, open path, inline preview, reveal, focus reducer |
| `useOptimizations` | `frontend/src/hooks/use-optimizations.ts` | Overview, datasets, jobs, SSE stream with retry and polling fallback |
| `Markdown` | `frontend/src/components/Markdown.tsx` | Streamdown config with deferred Shiki, KaTeX, Mermaid; drops raw HTML |
| `Deferred` / `DeferredOverlay` | `frontend/src/components/Deferred.tsx` | Suspense plus error boundary for lazy chunks and overlays |

## How it works

### Shell, routing, and token

`frontend/src/main.tsx` mounts `App` in a `HashRouter`, so routes follow `#` (`/#/sessions/<id>`). `App` reads the bearer token from `sessionStorage` (`fleet-rlm.bearer-token`) and renders `Workspace` keyed by it; a new token remounts the shell against a fresh `createApi(token)`.

`Workspace` matches `/sessions/:id` and `/projects/:id` with `useMatch`, lists sessions, resolves the active session's project, and fetches Skills, filtered by the project's `skill_allowlist` when the thread belongs to a project. It renders `AppSidebar` (standalone sessions, projects, `/memories`, `/capabilities`, `/optimization`, theme, Settings), `SessionWorkspace` when a session is selected, and `SettingsDialog` in a `DeferredOverlay`. Routes are `/` (redirect to the remembered session or `ChatPlaceholder`), `/sessions/:id`, `/projects/:id`, `/memories`, `/capabilities/:name?`, `/optimization`, and `*`.

`SessionWorkspace`, `ProjectPage`, `MemoriesPage`, `CapabilitiesPage`, `OptimizationPage`, and `SettingsDialog` load through `lazy()`. Inside them, `MessageParts`, `FilePreview`, `SettingsDialogBody`, `ModelPicker`, `ProjectPolicyDialog`, `LaunchOptimizationDialog`, and `RunFullDiffSheet` load on demand. `Deferred` shows a reload prompt if a chunk fails. Two storage keys shape startup: `fleet-rlm.session` in `localStorage` reopens the last thread, and the `sidebar_state` cookie restores the sidebar toggle.

```mermaid
graph TD
    Main["main.tsx<br/>HashRouter + MotionConfig"] --> App["App<br/>token from sessionStorage"]
    App --> W["Workspace<br/>createApi(token)"]
    W --> API["lib/api.ts<br/>FleetApi"]
    W --> Side["AppSidebar"]
    W --> Chat["SessionWorkspace<br/>lazy"]
    W --> Routes["Routes"]
    Routes --> Project["ProjectPage<br/>lazy"]
    Routes --> Memories["MemoriesPage<br/>lazy"]
    Routes --> Caps["CapabilitiesPage<br/>lazy"]
    Routes --> Opt["OptimizationPage<br/>lazy"]
    W --> Dialog["SettingsDialog + Body<br/>lazy, DeferredOverlay"]

    Chat --> UseChat["useSessionChat"]
    UseChat --> Stream["lib/chat-stream.ts<br/>Chat + DefaultChatTransport"]
    Stream --> Fetch["chatFetch<br/>409 retry after Stop"]
    Fetch -->|"POST /api/sessions/:id/chat"| Server["FastAPI"]
    Chat --> Parts["MessageParts"]
    Parts --> Traces["PythonToolTrace / SubagentTrace<br/>TurnActivity / ExecutionEvidence"]
    Chat --> FilesH["useWorkspaceFiles"]
    Chat --> Panel["WorkspaceSidePanel<br/>FileTree, FilePreview, PdfPreview"]
    Project --> ProjFiles["useProjectFiles"]
    Project --> Know["useProjectKnowledge"]
    Opt --> UseOpt["useOptimizations<br/>SSE + polling"]
```

### Chat streaming

`SessionWorkspace` loads the newest transcript page with `api.getMessagePage(session.id, null)`. The server returns up to 25 turns plus a `Link: rel="prev"` header the client parses into `olderBefore`; "Load older messages" prepends earlier pages. Protocol details live in [Streaming turns and replay](api--sse-streaming), turn semantics in [Turns](features--turns).

`ChatComposer` (`frontend/src/components/agent/ChatComposer.tsx`) handles `@` mentions to pin Skills, attachments, and the model and reasoning-effort selectors. `submit` refuses while a turn is active, a model save is pending, or uploads are incomplete, then calls `chat.send(text, pins, onAccepted, selectedProjectFileIds)`.

`useSessionChat` creates the chat on first send by importing `chat-stream.ts`. `createStreamingChat` builds `new Chat<FleetMessage>` from `@ai-sdk/react` with a `DefaultChatTransport` at `chatPath(id)` (`/api/sessions/{id}/chat`) and bearer headers. `prepareSendMessagesRequest` sends only the latest user message parts with `pinned_skills` and `selected_project_file_ids`; the server resolves history, the project, and pinned revisions. `ChatObserver` calls `useChat({ chat })` and copies `messages`, `status`, and `error` into state.

`chatFetch` wraps the transport's `fetch`. If the user pressed Stop within `STOP_RETRY_WINDOW_MS` (10 seconds) and the server answers 409, it cancels the body and retries after 300, 600, 1000, and 1500 ms, covering the window before the cancelled root run releases its lock. Other non-OK responses throw `ApiError` using the server `detail`. A successful POST marks the send accepted; the first turn also calls `onAccepted`, which refreshes the session list so the generated title appears. If a send fails before acceptance, the optimistic message is removed and the draft stays in the composer.

`FleetMessage` (`frontend/src/lib/messages.ts`) extends the AI SDK `UIMessage` with six data parts and two tools. `MessageParts` renders them:

- `data-skills` shows selected or pinned Skill badges with scores.
- `data-run-activity` rows cover sandbox setup, worker start, Skill routing, memory lookups, project file reads, model calls, output parsing, and publication. `frontend/src/lib/run-activity.ts` builds English titles and `frontend/src/components/agent/TurnActivity.tsx` renders rows with evidence.
- `data-web-call` shows search and open outcomes plus the shared allowance.
- `tool-python_exec` renders highlighted source, stdout, and a parsed traceback (`frontend/src/components/agent/PythonToolTrace.tsx`); `tool-subagent` nests child `MessageParts` (`frontend/src/components/agent/SubagentTrace.tsx`).
- `data-file-tree` and `data-python-submission` choose artifacts for the trace and Workspace tab; `data-turn-details` supplies runtime, counters, duration, and the MLflow trace link.

`MessageParts` computes an activity summary (Python actions, web requests, delegations, model calls, recovered errors), keeps live rows open, nests child rows under their parent, and renders `TurnSources` and `TurnDetailsActivity` with refine (`POST /runs/{id}/refine`) and recorded-trace loading (`api.getRunTrace`). Long text parts offer "Open in Workspace"; `AnswerFiles` surfaces file links inside the answer. Markdown goes through `frontend/src/components/Markdown.tsx`, which drops raw HTML nodes, replaces images with alt text, and loads `@streamdown/code`, `@streamdown/math`, and `@streamdown/mermaid` on first use. `frontend/src/lib/markdown-fragments.ts` resolves `#` anchors inside a message instead of letting HashRouter treat them as routes.

```mermaid
sequenceDiagram
    participant U as User
    participant C as ChatComposer
    participant H as useSessionChat
    participant T as DefaultChatTransport + chatFetch
    participant S as FastAPI /chat
    participant P as MessageParts

    U->>C: prompt, pins, project file choice
    C->>H: send(text, pins, selected)
    H->>T: dynamic import chat-stream, sendMessage
    T->>S: POST messages + pinned_skills + selected_project_file_ids
    alt 409 right after Stop
        T->>T: wait 300/600/1000/1500 ms, retry
    end
    S-->>T: SSE frames (start, reasoning, tool, data-*, text, finish)
    T-->>P: useChat updates message parts live
    S-->>T: raw [DONE]
    T-->>H: onFinish refreshes files and session list
    P-->>U: activity summary, traces, artifacts, answer
```

### Workspace panels

`SessionWorkspace` uses a `ResizablePanelGroup`. When the shell is at least `chatMinRem` (22) plus `filesMinRem` (32) plus one rem wide, measured in `rem` by `fitsDock`, the Files panel docks as a resizable `aside` at 48% width; otherwise `WorkspaceSidePanel` renders in `DeferredSheet`. Focus is managed explicitly: closing moves focus to the trigger, a reopened drawer restores the named control, and an inline preview returns focus to the message button.

`WorkspaceSidePanel` has Workspace and Artifacts tabs. `FilePreview` detects text, image, PDF, inline document, or an unavailable type, reads at most 128 KiB of text and 20 MiB of media, and hands PDFs to `PdfPreview` with a lazily imported `pdfjs-dist` worker. A thread's `artifacts/…/SKILL.md` can be installed from the preview after reviewing its digest. `workspaceSelection` keeps tab, open path, reveal, and focus transitions deterministic.

A project thread swaps the panel to Threads and Context. Context is `ProjectContext`: shared folders (`sources`, `results`, `notes`), memories, Skills, recent conversations, debounced search, and file previews. Chosen project files stay in `toggleProjectChoice` (`frontend/src/lib/project-choice.ts`), one version per path, capped at 16. Saving goes through `SaveToProjectDialog` and `saveToProject`, which replays a receipt up to 30 times at two-second intervals, treats 410 as needing a new `request_id`, retries 503 and network errors, and surfaces 412 as another session saving a newer revision while keeping the draft. See [Project workspaces](features--project-workspaces).

### Pages

- **ProjectPage** (`frontend/src/pages/ProjectPage.tsx`) starts a thread with uploads, Skill pins, model override, and reasoning effort; `Workspace.startThread` creates the session, applies settings, and opens it with a one-shot `launch` payload. The overview shows Threads and Context, plus a menu for instructions and Skills (`ProjectPolicyDialog`), rename, and archive.
- **MemoriesPage** (`frontend/src/pages/MemoriesPage.tsx`) is the review queue. Filters live in search params (`session_id`, `q`, `kind`, `scope`, `approved`, `memory_id`) and pages go backward with `before_id`. Each memory offers approval at its allowed scope (session, project, global), editing, deletion, and an evaluation report that polls the job route. An approved procedure opens a thread with a `skillDraft` in router state. See [Memory](systems--memory).
- **CapabilitiesPage** (`frontend/src/pages/CapabilitiesPage.tsx`) lists Skills with search and renders each `SKILL.md` as static Markdown. See [Skills](systems--skills).
- **OptimizationPage** (`frontend/src/pages/OptimizationPage.tsx`) has Runs, Metrics, Datasets, Providers, and CLI tabs, with `TargetSummaryGrid`, `ActiveRunBanner`, `RunHistorySection`, `RunInspectorPanel`, `LaunchOptimizationDialog`, `RunFullDiffSheet`, and `ProvidersSection`. `useOptimizations` opens `/api/optimizations/jobs/{id}/events`, retries three times with backoff, then falls back to five-second polling with a warning. See [Optimization](systems--optimization).

### Settings and providers

`SettingsDialog` is a lazy modal with General (theme, API bearer token, health and readiness, infrastructure status), Providers, Models (workspace defaults and the active session's override), RLM Limits, and Sandbox & Tracing tabs. The token field writes `sessionStorage` through `App`, which remounts the API client. `ProvidersSection` is shared with the Optimization page for create, edit, delete, probe, and model refresh. Settings drafts are pure helpers in `settings-draft.ts`: `toDraft`, `hasDraftChanges`, `rebaseSettingsDraft`, `parseNumericSetting`, and `buildSettingsPatch` validate ranges before a PATCH; writes are serialized per API instance. See [Deployment settings](features--deployment-settings) and [Providers and models](features--providers-and-models).

### Design system and lint policy

`frontend/src/index.css` imports Tailwind v4 and defines semantic tokens: `--surface-1` through `--surface-8`, `--background`/`--foreground`, `--card`, `--muted`, `--primary`, `--destructive`, `--border`, `--ring`, status colors, radius, shadow, z-index, and a type scale; `.dark` overrides the palette. Font weights use the `weight-normal` and `weight-semibold` utilities instead of inline `fontWeight`. Primitives in `frontend/src/components/ui/` wrap Base UI (`select`, `dialog`, `popover`, `tabs`, `toggle-group`, `sidebar`), Streamdown blocks (`code-block`, `trace`), and Fluid/motion helpers (`fluid-tabs`, `message-scroller`, `prompt-input`, `use-fluid-hover`, `use-merge-split`) backed by springs in `frontend/src/lib/springs.ts`.

`pnpm lint` runs `oxlint` and `node check-lint.mjs`. The script runs oxlint's complexity rule against the source at the git base (`FLEET_HYGIENE_BASE`, `HEAD^` on CircleCI main, or `git merge-base HEAD origin/main`), compares counts per file and rule, and fails on any increase. It then calls `newDesignViolations` from `frontend/check-design.mjs`, which parses each TSX file with Vite's parser and rejects new static JSX `style` values (including the `fontWeights` presets), literal palette or color values in classes, arbitrary numeric typography, `transition-all`, and direct imports or re-exports of covered Base UI primitives that bypass the local wrapper. Matches are keyed by file and syntax, so moved violations count as new; the `wrappers` map in `frontend/check-design.mjs` is the list to update when a wrapper is added. Policy fixtures live in `frontend/check-design.test.mjs`. See [Patterns and conventions](how-to-contribute--patterns-and-conventions).

### Dev proxy, build, and tests

`frontend/vite.config.ts` uses `@vitejs/plugin-react` and `@tailwindcss/vite`, aliases `@` to `src`, excludes `e2e/**` from Vitest, and proxies `/api`, `/healthz`, and `/readyz` to `http://127.0.0.1:8000`. On `text/event-stream` responses it sets `x-accel-buffering: no`, keeping SSE unbuffered through upstream proxies. `pnpm dev` runs Vite, `make dev-frontend` starts it on port 5173 with `--strictPort`, `pnpm build` runs `tsc -b` then `vite build` into `frontend/dist/`, and `pnpm typecheck` checks both TypeScript configs.

`frontend/index.html` sets a Content Security Policy allowing only same-origin, blob, and data images and fonts, and applies the stored theme before first paint.

Vitest runs in Node by default. Component tests add `// @vitest-environment jsdom` on the first line and import `@/test/dom`, which cleans up after each test and stubs `scrollIntoView`, `ResizeObserver`, and `matchMedia`; they query by role and label and stub `fetch`. The suite has 30 test files. `frontend/playwright.config.ts` runs `e2e/` with one worker against a live stack (`make dev-backend`, `make dev-frontend`, or `FLEET_E2E_URL`). `frontend/e2e/project-workspace.spec.ts` has two browser tabs race to save `sources/data.csv`, checks the 412 alert keeps the losing draft and allows downloading or renaming it, and verifies deleted-session artifacts and a 390-pixel viewport. See `frontend/README.md` and [Testing](how-to-contribute--testing).

## Integration points

- **Backend HTTP API.** `frontend/src/lib/api.ts` holds every path and request shape: sessions, messages, files, workspace, projects, files, policy, memories, Skills, models, ChatGPT plan, settings, optimization overview, datasets, jobs, providers, trace links, health, and readiness. `responseError` normalizes failures into `ApiError` with the FastAPI `detail` string or validation list.
- **Chat stream protocol.** AI SDK v1 frames end in raw `[DONE]`; the client relies on `useChat` to assemble parts and on `FleetMessage` for data parts. See [Streaming turns and replay](api--sse-streaming).
- **Optimization event stream.** Named SSE events parsed by `consumeSseStream` in `use-optimizations.ts`, with polling fallback. Server side is [Optimization](systems--optimization).
- **Skills and memory.** Skill list calls accept an optional `project_id`; memory review and evaluation use the memory and optimization job routes. See [Skills](systems--skills) and [Memory](systems--memory).
- **Auth.** A configured bearer token is sent as `Authorization: Bearer …` and lives only in the tab's `sessionStorage`. See [Security](security).

## Key source files

| File | Why it matters |
| --- | --- |
| `frontend/src/App.tsx` | Routes, shell state, session and project mutations, token, sidebar, settings |
| `frontend/src/lib/api.ts` | `createApi`, resource types, route paths, `ApiError` |
| `frontend/src/lib/chat-stream.ts` | `createStreamingChat`, `ChatObserver`, request body preparation |
| `frontend/src/lib/chat-fetch.ts` | 409-after-Stop retry and `STOP_RETRY_WINDOW_MS` |
| `frontend/src/lib/messages.ts` | `FleetMessage` data parts, tools, activity and evidence types |
| `frontend/src/hooks/use-session-chat.ts` | Stream lifecycle, rejected-send rollback, Stop handling |
| `frontend/src/hooks/use-workspace-files.ts` | Workspace listing, upload queue, project share handoff |
| `frontend/src/components/agent/SessionWorkspace.tsx` | Chat panel, dock or drawer layout, project views, launch |
| `frontend/src/components/agent/MessageParts.tsx` | Part rendering and activity summary |
| `frontend/src/components/Markdown.tsx` | Streamdown setup and deferred plugins |
| `frontend/src/hooks/use-optimizations.ts` | SSE consumer, retry, polling fallback, job helpers |
| `frontend/src/pages/OptimizationPage.tsx` | Optimization tabs and job lifecycle wiring |
| `frontend/src/pages/MemoriesPage.tsx` | Memory filters, approval scopes, evaluation report |
| `frontend/src/lib/settings-draft.ts` | Draft, rebase, validation, patch building |
| `frontend/src/index.css` | Tailwind v4 entry, semantic tokens, type scale |
| `frontend/check-design.mjs` | Design policy parser and wrapper map |
| `frontend/check-lint.mjs` | Complexity and design ratchet against the git base |
| `frontend/vite.config.ts` | Aliases, Vitest config, dev proxy with SSE header |
| `frontend/e2e/project-workspace.spec.ts` | End-to-end project file race scenario |

## Entry points for modification

- **Add a route or page.** Register the lazy import and `<Route>` in `frontend/src/App.tsx`, add navigation in `frontend/src/components/AppSidebar.tsx`, and add the page under `frontend/src/pages/` using `PageHeader` and a `Deferred` fallback.
- **Add a streamed data part.** Extend `FleetData` in `frontend/src/lib/messages.ts` and handle the `data-*` part in `MessageParts.tsx`; row titles for activity belong in `frontend/src/lib/run-activity.ts`. The emitting side is `backend/src/fleet_rlm/ui_stream.py`.
- **Add an API call.** Add a typed method to `createApi` in `frontend/src/lib/api.ts`, reusing `json`, `request`, and `writeJson` for auth and error handling.
- **Add a UI wrapper or token.** Add the wrapper in `frontend/src/components/ui/`, update `wrappers` in `frontend/check-design.mjs`, and add a fixture in `frontend/check-design.test.mjs`. Put reusable colors, sizes, and surfaces in `frontend/src/index.css`.
- **Change chat transport behavior.** `chat-stream.ts` owns the body and endpoint, `chat-fetch.ts` owns HTTP retries and acceptance, and `use-session-chat.ts` owns UI state; tests are `chat-stream.test.ts`, `chat-fetch.test.ts`, and `use-session-chat.test.ts` beside them.
- **Change optimization job tracking.** `use-optimizations.ts` holds `consumeSseStream` and `runOptimizationEventStream`; tests are in `use-optimizations.test.ts` and `OptimizationPage.test.tsx`.

## Related pages

- [Architecture](overview--architecture)
- [Turns](features--turns)
- [Project workspaces](features--project-workspaces)
- [Memory](systems--memory)
- [Skills](systems--skills)
- [Deployment settings](features--deployment-settings)
- [Providers and models](features--providers-and-models)
- [Streaming turns and replay](api--sse-streaming)
- [Optimization](systems--optimization)
