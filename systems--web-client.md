# Browser client

**Active contributors:** Zachary BENSALEM

Fleet-RLM's web client is a Vite SPA built with React, TypeScript, React Router, Tailwind, and shadcn-style Base UI primitives. It calls FastAPI directly through relative URLs. The Vite development server proxies `/api`, `/healthz`, and `/readyz` to `http://localhost:8000` and pipes the SSE response as it arrives; it does not parse or translate the stream.

## Routes

`frontend/src/main.tsx` mounts `App` inside `HashRouter`; browser URLs start with `#/`. `frontend/src/App.tsx` selects the view and keeps the workspace shell around it.

| Browser URL | View |
| --- | --- |
| `#/` | Entry to chat: redirects to a remembered or recent Session, or shows Session creation. |
| `#/sessions/:id` | Session transcript, composer, and Files panel. A missing Session offers a way back to chat. |
| `#/memories` | [Memory review](features--memory). `session_id` and `approved` in the hash route's query string set its filters. |
| `#/capabilities` and `#/capabilities/:name` | Catalog and read-only instructions for [Skills](systems--skills). Large screens show the catalog and detail side by side; small screens show one at a time. |
| `#/optimization` | Read-only status for configured programs and gates, plus copyable commands for [offline optimization](systems--optimization). It does not run jobs. |

Settings is a sidebar dialog rather than a route. Unknown routes show a fallback with a way back to chat.

## Shell, panes, and state

- `frontend/src/components/AppSidebar.tsx` owns navigation, Session filtering and actions, the active Run indicator, and theme and Settings entry points. The shared sidebar becomes an off-canvas overlay on mobile. `frontend/src/components/PageHeader.tsx` provides a common header and sidebar trigger.
- `frontend/src/components/agent/SessionWorkspace.tsx` composes the transcript, prompt, and Files inspector. At `80rem` or wider, Files is a resizable docked pane beside chat. Below that width, it opens in a right-side sheet. The file tree is reused for the transcript's Artifacts; both surfaces open the same preview dialog.
- Shared components in `frontend/src/components/ui/` include the prompt input, message scroller, trace rows, forms, dialogs, and sheets. The message scroller anchors to user prompts and offers **Jump to latest message**. `frontend/src/components/agent/MessageParts.tsx` interprets typed AI SDK parts for Markdown, reasoning, tools, Skills, and Artifacts; it recursively renders child tool output.
- `frontend/src/lib/api.ts` holds the typed HTTP calls for Sessions, files, memories, Skills, settings, and status. The optional bearer token is stored per tab in `sessionStorage` and passed as an `Authorization` header on authenticated calls. The last Session ID and theme preference are local browser choices; they are not the source of truth for [durable Session state](systems--persistence).
- `frontend/src/hooks/use-session-chat.ts` and `frontend/src/lib/chat-stream.ts` handle sends and expose the AI SDK state to the view. `ChatObserver` subscribes with `useChat`; `DefaultChatTransport` consumes the [native v1 SSE response](api--sse-streaming), with no custom SSE parser. After chat has opened, navigating to another workspace section retains that Session's chat instance and stream observer but hides the chat UI. The Session key changes when switching Sessions, unmounting the old chat.

## Deferred imports

`frontend/src/App.tsx` lazy-loads the chat workspace, Memories, Capabilities, Optimization, and the Settings dialog. On chat entry points it starts fetching the chat chunk alongside Session lookup. The deeper boundaries defer work until the user needs it: message rendering waits for the transcript, the streaming SDK loads on first Send, the model picker loads on first open, and Settings content and file previews load as overlays open. `frontend/src/components/agent/PdfPreview.tsx` imports PDF.js and its worker only for a PDF.

`frontend/src/components/Deferred.tsx` wraps deferred views in Suspense and an error boundary with **Reload app**. `DeferredOverlay` retains the overlay root after first use so the underlying primitive can animate out and restore focus. A failed chat-client import instead leaves the draft intact for another Send.

**Other key source files:** `frontend/vite.config.ts`, `frontend/src/index.css`, `frontend/src/hooks/use-sessions.ts`, `frontend/src/hooks/use-workspace-files.ts`, `frontend/src/pages/MemoriesPage.tsx`, `frontend/src/pages/CapabilitiesPage.tsx`, and `frontend/src/pages/OptimizationPage.tsx`.

See [Workspace features](features) for user flows or the [HTTP API](api) for server contracts.
