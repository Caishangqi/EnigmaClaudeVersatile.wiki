# Claude Versatile

Claude Versatile lets Claude Code act as the primary orchestrator, delegating sub-tasks to external AI models (OpenAI, Grok, Gemini) through MCP (Model Context Protocol). Claude retains full control and context awareness while dispatching work to the best-fit model for each task.

```mermaid
graph TB
    User([User]) --> Claude[Claude Code<br>Primary Orchestrator]

    Claude -->|Layer 1: Direct API| MCP1[MCP Server: Codex]
    Claude -->|Layer 1: Direct API| MCP2[MCP Server: Grok]
    Claude -->|Layer 2: Agent| MCP3[MCP Server: Agent]

    MCP1 --> OpenAI[OpenAI API<br>Code generation, analysis]
    MCP2 --> Grok[xAI API<br>Web search, real-time data]
    MCP3 --> Worker[Agent Worker Process]

    Worker -->|ReAct Loop| OpenAI
    Worker -->|ReAct Loop| Grok

    style Claude fill:#6366f1,color:#fff
    style MCP1 fill:#f59e0b,color:#fff
    style MCP2 fill:#f59e0b,color:#fff
    style MCP3 fill:#f59e0b,color:#fff
    style OpenAI fill:#10b981,color:#fff
    style Grok fill:#10b981,color:#fff
    style Worker fill:#ef4444,color:#fff
```

## Core Principles

**Claude stays in control**: External models are strictly read-only. They cannot modify files, run commands, or access git. All code edits are executed by Claude after reviewing external model suggestions. This ensures Claude Code's rewind mechanism can fully roll back any changes.

**Best model for each task**: Route work to the model with the strongest capability for that specific task: GPT for code reasoning, Grok for web search, Gemini for large context analysis (planned).

**Extensible provider system**: Adding a new AI provider requires implementing a single interface (`CompletionProvider`). OpenAI-compatible providers work out of the box.

## Pages

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Installation, configuration, first run |
| [Architecture](Architecture) | System design, layers, data flow |
| [Configuration](Configuration) | Config files, priority chain, environment variables |
| [Provider Development Guide](Provider-Development-Guide) | How to implement a custom provider |

## Quick Links

- [npm packages](https://www.npmjs.com/org/claude-versatile): `claude-versatile-codex`, `claude-versatile-grok`, `claude-versatile-agent`
- [GitHub Repository](https://github.com/Caishangqi/EnigmaClaudeVersatile)
- [MIT License](https://github.com/Caishangqi/EnigmaClaudeVersatile/blob/master/LICENSE)
