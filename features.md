# Features

Active contributors: Zachary Bensalem

Fleet-RLM's user-facing capabilities cluster around one object: a thread (a `Session` in the API) where a prompt streams an agent turn, optionally inside a project, with files, models, Skills, and memories layered around it. This page is the index for those feature pages.

## User-facing capabilities

| Capability | What the user does | Page |
| --- | --- | --- |
| Threads and streaming turns | Create a thread, choose a model or thinking effort, send a prompt, watch Python cells, subagent traces, reasoning and artifacts stream in, stop or retry a turn, page back through history, replay after reload | [Sessions and turns](features--turns) |
| Project workspaces | Group threads in a project that owns versioned files, reviewed knowledge, project Skills and a policy; start project turns against selected file versions | [Project workspaces](features--project-workspaces) |
| Workspace files | Upload inputs, browse the live sandbox workspace, preview and download published artifacts, save files and answers into a project | [Workspace files](features--workspace-files) |
| Deployment settings | View effective runtime settings, override workspace-wide limits and model defaults, reset to environment defaults | [Deployment settings](features--deployment-settings) |
| Providers and models | Register LLM providers with encrypted keys, discover models, pick the primary/sub/decision models, connect the local ChatGPT plan | [Providers and models](features--providers-and-models) |
| Skill installation | List bundled, installed and project Skills, pin a Skill per message, install a generated `SKILL.md` artifact | [Skill installation](features--skill-installation) |
| Memory | Review, approve, edit, scope and delete facts and procedures that turns retrieve, and start procedure evaluations | [Memory](systems--memory) |

## How the features flow through systems

```mermaid
graph LR
    Turn["Thread: send a turn"] --> Chat["HTTP chat + TurnExecution<br/>backend/src/fleet_rlm/http/"]
    Proj["Project workspace"] --> Chat
    Proj --> Knowledge["Skills + memory<br/>skills.py, memory.py"]
    Files["Workspace files"] --> Storage["Object storage<br/>storage.py"]
    Files --> Chat
    Set["Settings and models"] --> Runtime["Agent runtime<br/>agent.py, rlm.py, tools.py"]
    Skill["Skill install and pins"] --> Knowledge
    Mem["Memory review"] --> Knowledge
    Chat --> DB["Persistence<br/>Postgres db/"]
    Chat --> Runtime
    Chat --> Knowledge
    Runtime --> Sandbox["Daytona sandbox<br/>interpreter/"]
    Chat --> Storage
```

## Reading order

- Start with [Sessions and turns](features--turns) for the primary loop.
- Read [Project workspaces](features--project-workspaces) when threads belong to a project.
- See [Providers and models](features--providers-and-models) and [Deployment settings](features--deployment-settings) for configuration surfaces.
- Follow [Workspace files](features--workspace-files) and [Skill installation](features--skill-installation) for the file and Skill lifecycles.

## Related pages

- [Architecture](overview--architecture) for the component map and turn lifecycle.
- [Systems](systems) for per-subsystem internals: [Agent runtime](systems--agent-runtime), [Sandboxes](systems--sandboxes), [Persistence](systems--persistence), [Skills](systems--skills), [Memory](systems--memory), [Optimization](systems--optimization), [Web client](systems--web-client).
- [HTTP API](api), [Endpoint reference](api--endpoints) and [Streaming turns and replay](api--sse-streaming) for the wire contracts.
- [Glossary](overview--glossary) for Session, Turn, Run, Skill, Memory and other terms.
