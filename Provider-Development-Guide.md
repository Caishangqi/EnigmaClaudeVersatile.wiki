# Provider Development Guide

## Overview

Claude Versatile uses a provider abstraction layer that makes it straightforward to add new AI model integrations. This guide walks through the process of creating a custom provider from scratch.

There are two types of providers:

```mermaid
graph TB
    subgraph Compatible["OpenAI-Compatible Providers"]
        direction TB
        C1[OpenAI / Codex]
        C2[Grok / xAI]
        C3[DeepSeek]
        C4["Any OpenAI-protocol API"]
    end

    subgraph Native["Native SDK Providers"]
        direction TB
        N1[Tavily Search]
        N2[Google Gemini]
        N3["Custom APIs"]
    end

    Compatible -->|"Use built-in<br>OpenAICompletionProvider"| Done[Ready to use]
    Native -->|"Implement<br>CompletionProvider interface"| Done

    style Compatible fill:#f0fdf4,stroke:#10b981
    style Native fill:#fef3c7,stroke:#f59e0b
    style Done fill:#6366f1,color:#fff
```

**OpenAI-compatible providers** use the `openai` npm package and work with the built-in `OpenAICompletionProvider` and `OpenAIErrorMapper`. You only need to write config and a thin MCP Server entry point (about 50 lines).

**Native SDK providers** use their own client library and must implement the `CompletionProvider` interface directly. This gives full control over request/response handling.

## Interface Reference

### BaseProviderConfig

All provider configs extend this base interface:

```typescript
interface BaseProviderConfig {
    apiKey: string;       // API key for authentication
    baseUrl: string;      // Base URL for the API endpoint
    defaultModel: string; // Default model identifier
    timeout: number;      // Request timeout in milliseconds
    maxRetries: number;   // Max retries for transient errors
}
```

```mermaid
classDiagram
    class BaseProviderConfig {
        +apiKey: string
        +baseUrl: string
        +defaultModel: string
        +timeout: number
        +maxRetries: number
    }

    class CodexProviderConfig {
    }

    class GrokProviderConfig {
    }

    class TavilyProviderConfig {
        +maxResults?: number
        +searchDepth?: string
    }

    BaseProviderConfig <|-- CodexProviderConfig
    BaseProviderConfig <|-- GrokProviderConfig
    BaseProviderConfig <|-- TavilyProviderConfig

    note for BaseProviderConfig "Shared fields for all providers"
    note for TavilyProviderConfig "Extend with provider-specific fields"
```

### CompletionProvider

The core interface for executing completion requests:

```typescript
interface CompletionProvider {
    complete(request: CompletionRequest): Promise<CompletionResult>;
}
```

**CompletionRequest** fields:
- `model`: Model identifier string
- `messages`: Array of chat messages (OpenAI format)
- `timeoutMs`: Optional per-call timeout override
- `signal`: Optional AbortSignal for cancellation
- `extra`: Optional pass-through parameters (temperature, max_tokens, etc.)

**CompletionResult** fields:
- `content`: The text response
- `model`: Model identifier used
- `toolCalls`: Optional array of function call results
- `usage`: Optional token counts (promptTokens, completionTokens, totalTokens)

### ErrorMapper

Optional interface for custom error handling:

```typescript
interface ErrorMapper {
    mapError(error: unknown, ctx: ErrorContext): ToolResponse;
}
```

If not implemented, you can handle errors directly in your tool handler's catch block.

## Step by Step Guide

### Example: Adding a Tavily Search Provider

This walkthrough creates a complete Tavily web search provider as a new package.

### Step 1: Create the package directory

```
packages/tavily/
  package.json
  tsconfig.json
  src/
    index.ts
```

### Step 2: Define the config interface

In `packages/lib/src/config.ts`, add your provider config:

```typescript
export interface TavilyProviderConfig extends BaseProviderConfig {
    maxResults?: number;
    searchDepth?: string;
}
```

Add a template entry:

```typescript
export const TEMPLATES: Record<string, unknown> = {
    // ... existing entries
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

### Step 3: Create package.json

```json
{
  "name": "claude-versatile-tavily",
  "version": "0.2.0",
  "description": "Tavily web search MCP Server for Claude Versatile",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "bin": {
    "claude-versatile-tavily": "./dist/index.js"
  },
  "files": ["dist/"],
  "scripts": {
    "build": "tsc"
  },
  "dependencies": {
    "@claude-versatile/lib": "*",
    "@modelcontextprotocol/sdk": "^1.12.0",
    "@tavily/core": "^0.6.0",
    "zod": "^3.24.0"
  },
  "repository": {
    "type": "git",
    "url": "https://github.com/Caishangqi/EnigmaClaudeVersatile",
    "directory": "packages/tavily"
  },
  "license": "MIT"
}
```

### Step 4: Create tsconfig.json

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"]
}
```

### Step 5: Implement the MCP Server

For a **native SDK provider** (Tavily uses its own SDK, not OpenAI-compatible):

```typescript
#!/usr/bin/env node

import {z} from "zod";
import {tavily} from "@tavily/core";
import {createServer, startServer, runServer} from "@claude-versatile/lib/bootstrap.js";
import {loadConfig, configValue} from "@claude-versatile/lib/config.js";
import type {TavilyProviderConfig} from "@claude-versatile/lib/config.js";

const cfg = loadConfig<TavilyProviderConfig>("tavily.agent.json");

// Initialize Tavily client
const apiKey = cfg.apiKey || process.env.TAVILY_API_KEY;
if (!apiKey) throw new Error("TAVILY_API_KEY is not set");
const client = tavily({apiKey});

const DEFAULT_MAX_RESULTS = configValue(cfg.maxResults, "TAVILY_MAX_RESULTS", 10);
const DEFAULT_SEARCH_DEPTH = configValue(cfg.searchDepth, "TAVILY_SEARCH_DEPTH", "basic");

const server = createServer({name: "claude-versatile-tavily", version: "0.2.0"});

server.tool(
    "tavily_search",
    "Search the web using Tavily for current information.",
    {
        query: z.string().min(1).max(10_000).describe("Search query"),
        max_results: z.number().int().min(1).max(20).default(DEFAULT_MAX_RESULTS),
        search_depth: z.enum(["basic", "advanced"]).default(DEFAULT_SEARCH_DEPTH),
    },
    async ({query, max_results, search_depth}) => {
        try {
            const response = await client.search(query, {
                maxResults: max_results,
                searchDepth: search_depth,
            });

            const text = response.results
                .map((r, i) => `[${i + 1}] ${r.title}\n${r.url}\n${r.content}`)
                .join("\n\n");

            return {content: [{type: "text", text}]};
        } catch (error) {
            const msg = error instanceof Error ? error.message : String(error);
            return {content: [{type: "text", text: `Error: ${msg}`}], isError: true};
        }
    },
);

runServer(() => startServer(server, "Tavily Search MCP Server"));
```

For an **OpenAI-compatible provider** (e.g., DeepSeek), the entry point is even simpler because you reuse the built-in completion and error handling:

```typescript
#!/usr/bin/env node

import {z} from "zod";
import {createClientFactory} from "@claude-versatile/lib/client.js";
import {executeCompletion, formatUsageLine} from "@claude-versatile/lib/completion.js";
import {mapErrorToResponse} from "@claude-versatile/lib/errors.js";
import {createServer, startServer, runServer} from "@claude-versatile/lib/bootstrap.js";
import {loadConfig, configValue} from "@claude-versatile/lib/config.js";
import type {BaseProviderConfig} from "@claude-versatile/lib/config.js";

const cfg = loadConfig<BaseProviderConfig>("deepseek.agent.json");

if (cfg.apiKey && !process.env.DEEPSEEK_API_KEY) process.env.DEEPSEEK_API_KEY = cfg.apiKey;
if (cfg.baseUrl && !process.env.DEEPSEEK_BASE_URL) process.env.DEEPSEEK_BASE_URL = cfg.baseUrl;

const getClient = createClientFactory({
    apiKeyEnv: "DEEPSEEK_API_KEY",
    baseUrlEnv: "DEEPSEEK_BASE_URL",
    defaultBaseUrl: "https://api.deepseek.com/v1",
    maxRetries: cfg.maxRetries,
});

const DEFAULT_MODEL = configValue(cfg.defaultModel, "DEEPSEEK_DEFAULT_MODEL", "deepseek-chat");
const REQUEST_TIMEOUT = configValue(cfg.timeout, "DEEPSEEK_REQUEST_TIMEOUT", 60_000);

const server = createServer({name: "claude-versatile-deepseek", version: "0.2.0"});

server.tool(
    "deepseek_chat",
    "Send a prompt to DeepSeek API.",
    {
        prompt: z.string().min(1).max(100_000),
        model: z.string().default(DEFAULT_MODEL),
    },
    async ({prompt, model}) => {
        try {
            const messages = [{role: "user" as const, content: prompt}];
            const result = await executeCompletion(getClient(), {model, messages}, REQUEST_TIMEOUT);
            return {content: [{type: "text", text: result.content + formatUsageLine(result)}]};
        } catch (error) {
            return mapErrorToResponse(error, {serviceName: "DeepSeek", model});
        }
    },
);

runServer(() => startServer(server, "DeepSeek MCP Server"));
```

### Step 6: Register in the workspace

Add the package to the root `tsconfig.json` references:

```json
{
  "references": [
    {"path": "packages/lib"},
    {"path": "packages/codex"},
    {"path": "packages/grok"},
    {"path": "packages/agent"},
    {"path": "packages/cli"},
    {"path": "packages/tavily"}
  ]
}
```

### Step 7: Build and test

```bash
npm install
npm run build
npm test
```

### Step 8: Register in .mcp.json

```json
{
  "mcpServers": {
    "tavily": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "claude-versatile-tavily@latest"],
      "env": {}
    }
  }
}
```

## Code Examples

### Minimal CompletionProvider implementation

```typescript
import type {CompletionProvider, CompletionRequest, CompletionResult} from "@claude-versatile/lib";

class MyProvider implements CompletionProvider {
    async complete(request: CompletionRequest): Promise<CompletionResult> {
        // Call your API here
        const response = await fetch("https://my-api.com/chat", {
            method: "POST",
            headers: {"Content-Type": "application/json"},
            body: JSON.stringify({model: request.model, messages: request.messages}),
            signal: request.signal,
        });

        const data = await response.json();

        return {
            content: data.text,
            model: request.model,
            usage: {
                promptTokens: data.usage.input,
                completionTokens: data.usage.output,
                totalTokens: data.usage.input + data.usage.output,
            },
        };
    }
}
```

### Minimal ErrorMapper implementation

```typescript
import type {ErrorMapper, ErrorContext, ToolResponse} from "@claude-versatile/lib";

class MyErrorMapper implements ErrorMapper {
    mapError(error: unknown, ctx: ErrorContext): ToolResponse {
        if (error instanceof Response && error.status === 429) {
            return {
                content: [{type: "text", text: `${ctx.serviceName} rate limit exceeded.`}],
                isError: true,
            };
        }

        const msg = error instanceof Error ? error.message : String(error);
        return {
            content: [{type: "text", text: `${ctx.serviceName} error: ${msg}`}],
            isError: true,
        };
    }
}
```

## Checklist

When adding a new provider, make sure you have:

1. Config interface extending `BaseProviderConfig` (in `packages/lib/src/config.ts`)
2. Template entry in `TEMPLATES` (in `packages/lib/src/config.ts`)
3. Package directory under `packages/` with `package.json`, `tsconfig.json`, `src/index.ts`
4. MCP Server entry point using `createServer` + `startServer` + `runServer` from shared lib
5. Reference added to root `tsconfig.json`
6. Export added to `packages/lib/src/index.ts` if new types were added
7. Build passes: `npm run build`
8. Tests pass: `npm test`
