# Architecture

## Two Layer Design

Claude Versatile organizes external model access into two layers, each optimized for different task complexity.

```mermaid
graph LR
    subgraph Layer1[Layer 1: Direct API Calls]
        direction TB
        L1D[Single-shot tasks<br>Code review, search, generation]
        L1T[Low latency<br>One request, one response]
    end

    subgraph Layer2[Layer 2: Agent Delegation]
        direction TB
        L2D[Multi-step analysis<br>Codebase exploration, deep reasoning]
        L2T[Autonomous ReAct loop<br>Think, act, observe, judge]
    end

    Claude[Claude Code] --> Layer1
    Claude --> Layer2

    style Claude fill:#6366f1,color:#fff
    style Layer1 fill:#f0fdf4,stroke:#10b981
    style Layer2 fill:#fef3c7,stroke:#f59e0b
```

**Layer 1** wraps external model APIs as MCP tools. Claude calls them directly for well-defined, single-shot tasks. The request goes out, the response comes back, Claude integrates the result. Examples: ask Codex to review a function, ask Grok to search for documentation.

**Layer 2** launches an autonomous Agent in a child process. The Agent runs its own LLM-driven reasoning loop, incrementally reading files and searching patterns until it reaches a conclusion. Suitable for tasks that require exploring multiple files, building up context over several steps, or reasoning about large codebases.

## Request Flow

```mermaid
sequenceDiagram
    participant U as User
    participant C as Claude Code
    participant M as MCP Server
    participant P as Provider (OpenAI/Grok)

    U->>C: "Use codex to review this function"
    C->>C: Select tool: codex_chat
    C->>M: MCP tool call (prompt, model, params)
    M->>M: Load config from .versatile/
    M->>M: Initialize OpenAI client (lazy)
    M->>P: chat.completions.create()
    P-->>M: CompletionResult (content, usage)
    M-->>C: MCP response (text + usage footer)
    C->>C: Review result, decide next action
    C-->>U: Present findings
```

Key points:
- MCP Servers self-read configuration from `.versatile/` on startup
- OpenAI client is lazily initialized on first tool call (server starts without API key)
- All responses are normalized to `CompletionResult` format before returning to Claude
- Error mapping converts provider-specific errors to user-friendly MCP responses

## Agent ReAct Loop

The Agent runs in a separate child process, isolated from the MCP Server. It follows a ReAct (Reason + Act) pattern:

```mermaid
sequenceDiagram
    participant C as Claude Code
    participant M as MCP Server
    participant W as Worker Process
    participant LLM as External LLM

    C->>M: agent_execute(goal, model)
    M->>W: fork() + IPC: start

    loop ReAct Loop (max N iterations)
        W->>LLM: Prompt with goal + context + tool definitions
        LLM-->>W: tool_calls: [read_file, search_pattern, ...]
        W->>W: Execute read-only tools
        W->>W: Update context (sliding window + summary)
        W->>M: IPC: status update

        alt LLM calls "done" tool
            W->>M: IPC: complete(result)
        end
    end

    M-->>C: Formatted result (summary, files read, tokens used)
```

Design decisions:
- **Child process isolation**: Worker crash does not affect the MCP Server
- **Read-only tools**: `read_file`, `list_dir`, `search_pattern`, `done`. No write operations.
- **OpenAI function calling**: Tool invocation uses the `tools` parameter and `tool_calls` response, not hand-written XML/JSON. This is critical for reasoning models (gpt-5.4, o1, o3) where the `content` field is unreliable.
- **Context management**: Sliding window with automatic summarization prevents token explosion
- **Multi-model support**: The `model` parameter selects which LLM drives the reasoning loop (gpt-5.4, grok-4, etc.)

## Provider Abstraction

The shared library (`@claude-versatile/lib`) defines two core interfaces that decouple MCP Servers from specific API implementations:

```mermaid
classDiagram
    class CompletionProvider {
        <<interface>>
        +complete(request: CompletionRequest) CompletionResult
    }

    class ErrorMapper {
        <<interface>>
        +mapError(error: unknown, ctx: ErrorContext) ToolResponse
    }

    class OpenAICompletionProvider {
        -client: OpenAI
        -options: Options
        +complete(request: CompletionRequest) CompletionResult
    }

    class OpenAIErrorMapper {
        +mapError(error: unknown, ctx: ErrorContext) ToolResponse
    }

    CompletionProvider <|.. OpenAICompletionProvider : implements
    ErrorMapper <|.. OpenAIErrorMapper : implements

    note for CompletionProvider "Implement this for custom providers"
    note for OpenAICompletionProvider "Built-in: covers OpenAI, Grok, DeepSeek"
```

**CompletionProvider**: Unified interface for executing completion requests. The built-in `OpenAICompletionProvider` handles any OpenAI-compatible API. Custom providers (Gemini, Tavily) implement this interface directly.

**ErrorMapper**: Maps provider-specific errors to MCP-compatible `ToolResponse` format. The built-in `OpenAIErrorMapper` handles OpenAI SDK errors (401, 404, 429, 500+). Custom providers can implement their own error mapping logic.

**CompletionResult**: Normalized response format shared across all providers:
- `content`: The text response
- `model`: Model identifier used
- `toolCalls`: Optional function calling results (for Agent use)
- `usage`: Token counts (prompt, completion, total)

See the [Provider Development Guide](Provider-Development-Guide) for implementation details.

## Project Structure

```
ClaudeVersatile/
  packages/
    lib/          Shared library: types, config, client, completion, errors, bootstrap
    codex/        Codex MCP Server (claude-versatile-codex)
    grok/         Grok MCP Server (claude-versatile-grok)
    agent/        Agent MCP Server + Worker + Planner + Tools
    cli/          CLI init command (claude-versatile)
  skills/         Skill files for npm distribution
  tests/          Unit tests (vitest)
```

The project uses npm workspaces. Each MCP Server is an independent npm package, enabling `npx claude-versatile-codex@latest` for automatic updates. The shared library (`@claude-versatile/lib`) is also published to npm so sub-packages can declare it as a dependency.

## Key Design Decisions

**Claude stays in control**: External models never modify files or run commands. All suggestions come back as text. Claude reviews and applies changes, preserving full rewind capability.

**Lazy client initialization**: MCP Servers start without requiring an API key. The OpenAI client is created on the first tool call. This means the server process can launch and register tools even if the key is not yet configured.

**Self-reading configuration**: Each MCP Server reads its own config from `.versatile/` at startup. The `.mcp.json` `env` field is empty. No environment variable injection needed.

**OpenAI function calling as unified layer**: `CompletionResult.toolCalls` is the normalized abstraction. The Planner and ContextManager only depend on this interface. Future adapters for non-OpenAI APIs (Gemini, Claude) convert vendor responses to `CompletionResult` in `lib/adapters/`.