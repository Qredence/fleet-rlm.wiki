# Workspace features

**Active contributors:** Zachary BENSALEM

The Fleet-RLM browser workspace keeps the conversation, its inputs, and its Artifacts together in a Session. Use the sidebar to start a Session, review memories, browse Skills, inspect optimization configuration, or open Settings.

| If you want to… | Read |
| --- | --- |
| Create or reopen a Session, choose its model, and send or stop a prompt | [Sessions and Turns](features--turns) |
| Upload inputs, preview or download Artifacts, or install a generated Skill | [Workspace files](features--workspace-files) |
| Change model defaults and execution limits, or check what's configured | [Deployment Settings](features--deployment-settings) |
| Review, approve, edit, or delete memories | [Memory](features--memory) |
| Browse available Skills and understand how they are selected | [Skills](systems--skills) |
| See what is configured for offline optimization | [Optimization](systems--optimization) |

The workspace shell lives in `frontend/src/App.tsx`; `frontend/src/components/AppSidebar.tsx` defines the primary navigation and Session actions. See the [browser client](systems--web-client) for routes and component boundaries or the [HTTP API](api) to integrate another client.
