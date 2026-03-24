# Configuration

## Directory Structure

All configuration lives in the `.versatile/` directory at your project root. This directory is gitignored by default to protect API keys.

```
.versatile/
  codex.agent.json    # OpenAI / Codex provider settings
  grok.agent.json     # Grok / xAI provider settings
  agent.json          # Agent behavior settings
```

Files are auto-generated from templates on first run. If a single file is deleted, it will be regenerated from the template the next time the server starts.

## Priority Chain

Configuration values are resolved through a three-level priority chain:

```mermaid
flowchart LR
    A[".versatile/*.json"] -->|not found| B["process.env"]
    B -->|not found| C["Hardcoded default"]

    style A fill:#6366f1,color:#fff
    style B fill:#f59e0b,color:#fff
    style C fill:#94a3b8,color:#fff
```

For example, the Codex default model is resolved as:
1. `codex.agent.json` → `defaultModel` field
2. `CODEX_DEFAULT_MODEL` environment variable
3. `"gpt-4o"` hardcoded fallback

This is implemented by the `configValue()` helper in `packages/lib/src/config.ts`:

```typescript
const DEFAULT_MODEL = configValue(cfg.defaultModel, "CODEX_DEFAULT_MODEL", "gpt-4o");
```

## Provider Config Files

### codex.agent.json

Settings for the OpenAI / Codex MCP Server.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `apiKey` | string | (required) | OpenAI API key |
| `baseUrl` | string | `https://api.openai.com/v1` | API endpoint URL |
| `defaultModel` | string | `gpt-4o` | Default model for `codex_chat` |
| `timeout` | number | `60000` | Request timeout in milliseconds |
| `maxRetries` | number | `3` | Max retries for transient errors (408/429/500+) |

Environment variable fallbacks: `OPENAI_API_KEY`, `OPENAI_BASE_URL`, `CODEX_DEFAULT_MODEL`, `CODEX_REQUEST_TIMEOUT`

### grok.agent.json

Settings for the Grok / xAI MCP Server.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `apiKey` | string | (required) | Grok / xAI API key |
| `baseUrl` | string | `https://api.x.ai/v1` | API endpoint URL |
| `defaultModel` | string | `grok-4` | Default model for `grok_search` |
| `timeout` | number | `60000` | Request timeout in milliseconds |
| `maxRetries` | number | `3` | Max retries for transient errors |

Environment variable fallbacks: `GROK_API_KEY`, `GROK_BASE_URL`, `GROK_DEFAULT_MODEL`, `GROK_REQUEST_TIMEOUT`

### agent.json

Settings for the Agent MCP Server behavior (not a provider config).

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `defaultModel` | string | `gpt-4o` | Default LLM for agent reasoning |
| `maxIterations` | number | `20` | Max ReAct loop iterations per task. When `autoMode=true`, serves as hard safety cap (minimum 50) |
| `maxTimeMs` | number | `300000` | Total task timeout (5 minutes) |
| `singleCallTimeout` | number | `120000` | Per-LLM-call timeout (2 minutes) |
| `autoMode` | boolean | `true` | Enable adaptive iteration control (L1 complexity estimation + L2 repetition/token controls) |
| `maxTokenBudget` | number | `100000` | Maximum cumulative token budget. 0 = unlimited. Only enforced when `autoMode=true` |

Environment variable fallbacks: `AGENT_DEFAULT_MODEL`, `AGENT_MAX_ITERATIONS`, `AGENT_MAX_TIME_MS`, `AGENT_SINGLE_CALL_TIMEOUT`, `AGENT_AUTO_MODE`, `AGENT_MAX_TOKEN_BUDGET`

The Agent reads API keys from `codex.agent.json` and `grok.agent.json` to pass to its Worker process. It routes to the correct provider based on model name prefix: `grok-*` uses Grok keys, everything else uses OpenAI keys.

## Template Auto-Generation

```mermaid
flowchart TD
    Start[MCP Server starts] --> Check{".versatile/ exists?"}
    Check -->|No| Create["Create directory<br>Generate ALL templates"]
    Check -->|Yes| FileCheck{"Config file exists?"}
    FileCheck -->|No| GenOne["Generate missing file<br>from template"]
    FileCheck -->|Yes| Parse["Parse JSON"]
    Parse --> KeyCheck{"apiKey == placeholder?"}
    KeyCheck -->|Yes| Warn["Log warning<br>Ignore placeholder key"]
    KeyCheck -->|No| Use["Use config values"]

    Create --> Done[Ready]
    GenOne --> Done
    Warn --> Done
    Use --> Done

    style Start fill:#6366f1,color:#fff
    style Done fill:#10b981,color:#fff
    style Warn fill:#f59e0b,color:#fff
```

The placeholder API key `YOUR_API_KEY_HERE` is detected and treated as missing. The server will log a warning and fall back to environment variables.

## Custom Provider Configuration

All provider configs extend `BaseProviderConfig`:

```typescript
interface BaseProviderConfig {
    apiKey: string;
    baseUrl: string;
    defaultModel: string;
    timeout: number;
    maxRetries: number;
}
```

To add a new provider, extend this interface with provider-specific fields:

```typescript
interface TavilyProviderConfig extends BaseProviderConfig {
    maxResults?: number;
    searchDepth?: string;
}
```

Then add a template entry in `packages/lib/src/config.ts`:

```typescript
export const TEMPLATES: Record<string, unknown> = {
    // ... existing templates
    "tavily.agent.json": {
        apiKey: "YOUR_API_KEY_HERE",
        baseUrl: "https://api.tavily.com",
        defaultModel: "tavily-search",
        timeout: 30000,
        maxRetries: 2,
        maxResults: 10,
        searchDepth: "basic",
    },
};
```

See the [Provider Development Guide](Provider-Development-Guide) for the full walkthrough.
