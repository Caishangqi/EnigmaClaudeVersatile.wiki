# Provider Development Guide

## Overview

Claude Versatile uses a provider lifecycle framework (`defineProvider`) that makes it straightforward to add new AI model integrations. You declare a descriptor object with your provider's configuration and implement lifecycle hooks: the framework handles config loading, server creation, and startup automatically.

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

    Compatible -->|"defineProvider type: openai<br>~25 lines"| Done[Ready to use]
    Native -->|"defineProvider type: native<br>~35 lines"| Done

    style Compatible fill:#f0fdf4,stroke:#10b981
    style Native fill:#fef3c7,stroke:#f59e0b
    style Done fill:#6366f1,color:#fff
```

**OpenAI-compatible providers** use `defineProvider({type: "openai", ...})`. The framework handles config loading, env injection, OpenAI client creation, error mapping, and response formatting. You only implement `onRegisterTools` to define your MCP tool.

**Native SDK providers** use `defineProvider({type: "native", ...})`. You implement `onCreateClient` (to initialize your SDK) and `onRegisterTools` (to register tools). The framework still handles config loading and server startup.

## Provider Lifecycle

```mermaid
flowchart LR
    A["onLoadConfig"] --> B["onCreateClient"]
    B --> C["onRegisterTools"]
    C --> D["onServerReady"]

    style A fill:#6366f1,color:#fff
    style B fill:#f59e0b,color:#fff
    style C fill:#10b981,color:#fff
    style D fill:#94a3b8,color:#fff
```

Each phase has a default implementation. Override only what you need:

| Phase | `type: "openai"` default | `type: "native"` default |
|-------|--------------------------|--------------------------|
| onLoadConfig | loadConfig + env injection | loadConfig (no env injection) |
| onCreateClient | createClientFactory (lazy OpenAI client) | **Must override** |
| onRegisterTools | **Must override** | **Must override** |
| onServerReady | runServer + startServer | runServer + startServer |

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

### OpenAIProviderContext

Passed to `onRegisterTools` for OpenAI-compatible providers. Provides convenience methods:

```typescript
interface OpenAIProviderContext {
    defaultModel: string;      // Resolved default model name
    requestTimeout: number;    // Resolved timeout in ms
    serviceName: string;       // For error messages (e.g. "OpenAI", "Grok")
    complete(opts): Promise<ToolResponse>;  // Full pipeline in one call
    getClient(): OpenAI;       // Direct access to the OpenAI client
}
```

`ctx.complete()` encapsulates: message building, `executeCompletion`, `formatUsageLine`, and `mapErrorToResponse`. Most OpenAI-compatible tools need only `return ctx.complete({...})`.

For custom message building (e.g. Grok's default system prompt), use `ctx.getClient()` with `executeCompletion` directly.

## Step by Step Guide

### Adding an OpenAI-Compatible Provider (DeepSeek)

#### Step 1: Create the package directory

```
packages/deepseek/
  package.json
  tsconfig.json
  src/
    index.ts
```

#### Step 2: Define the config template

In `packages/lib/src/config.ts`, add a template entry:

```typescript
export const TEMPLATES: Record<string, unknown> = {
    // ... existing entries
    "deepseek.agent.json": {
        apiKey: "YOUR_API_KEY_HERE",
        baseUrl: "https://api.deepseek.com/v1",
        defaultModel: "deepseek-chat",
        timeout: 60000,
        maxRetries: 3,
    },
};
```

#### Step 3: Create package.json

```json
{
  "name": "claude-versatile-deepseek",
  "version": "0.2.0",
  "description": "DeepSeek MCP Server for Claude Versatile",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "bin": {
    "claude-versatile-deepseek": "./dist/index.js"
  },
  "files": ["dist/"],
  "scripts": {
    "build": "tsc"
  },
  "dependencies": {
    "@claude-versatile/lib": "*",
    "@modelcontextprotocol/sdk": "^1.12.0",
    "zod": "^3.24.0"
  },
  "license": "MIT"
}
```

#### Step 4: Create tsconfig.json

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

#### Step 5: Implement the MCP Server

```typescript
#!/usr/bin/env node

import {z} from "zod";
import {defineProvider} from "@claude-versatile/lib/provider.js";

defineProvider({
    type: "openai",
    name: "deepseek",
    version: "0.2.0",
    serverLabel: "DeepSeek MCP Server",
    configFile: "deepseek.agent.json",
    envPrefix: "DEEPSEEK",
    defaultBaseUrl: "https://api.deepseek.com/v1",
    modelEnv: "DEEPSEEK_DEFAULT_MODEL",
    timeoutEnv: "DEEPSEEK_REQUEST_TIMEOUT",
    defaults: {model: "deepseek-chat", timeout: 60_000},
    serviceName: "DeepSeek",

    hooks: {
        onRegisterTools(server, ctx) {
            server.tool(
                "deepseek_chat",
                "Send a prompt to DeepSeek API and get a response.",
                {
                    prompt: z.string().min(1).max(100_000).describe("The prompt to send"),
                    system_prompt: z.string().max(20_000).optional().describe("Optional system prompt"),
                    model: z.string().default(ctx.defaultModel).describe(`Model (default: ${ctx.defaultModel})`),
                },
                async ({prompt, system_prompt, model}) => {
                    return ctx.complete({model, prompt, system_prompt});
                },
            );
        },
    },
});
```

That is the entire entry point. The framework handles config loading, env injection, client creation, error handling, and server startup.

### Adding a Native SDK Provider (Tavily)

For providers that use their own SDK (not OpenAI-compatible), use `type: "native"`:

```typescript
#!/usr/bin/env node

import {z} from "zod";
import {tavily} from "@tavily/core";
import {defineProvider} from "@claude-versatile/lib/provider.js";
import {configRequired, configValue} from "@claude-versatile/lib/config.js";

let client: ReturnType<typeof tavily>;

defineProvider({
    type: "native",
    name: "tavily",
    version: "0.2.0",
    serverLabel: "Tavily Search MCP Server",
    configFile: "tavily.agent.json",

    hooks: {
        onCreateClient(cfg) {
            const apiKey = configRequired(cfg.apiKey, "TAVILY_API_KEY", "Tavily API key");
            client = tavily({apiKey});
        },
        onRegisterTools(server) {
            const DEFAULT_MAX_RESULTS = 10;
            const DEFAULT_SEARCH_DEPTH = "advanced";

            server.tool(
                "tavily_search",
                "Search the web using Tavily for current information.",
                {
                    query: z.string().min(1).max(400).describe("Search query"),
                    max_results: z.number().min(1).max(20).default(DEFAULT_MAX_RESULTS),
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
        },
    },
});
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
    {"path": "packages/deepseek"}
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
    "deepseek": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "claude-versatile-deepseek@latest"],
      "env": {}
    }
  }
}
```

## Advanced: Custom Lifecycle Hooks

You can override any lifecycle phase for full control:

```typescript
defineProvider({
    type: "openai",
    name: "custom",
    // ...
    hooks: {
        // Custom config loading
        onLoadConfig(configFile) {
            return {apiKey: process.env.MY_KEY, defaultModel: "my-model"};
        },
        // Custom client creation
        onCreateClient(cfg) {
            return () => new OpenAI({apiKey: cfg.apiKey, baseURL: "https://my-proxy.com/v1"});
        },
        onRegisterTools(server, ctx) {
            // Register tools as usual
        },
        // Custom server startup
        onServerReady(server, label) {
            // Custom startup logic
        },
    },
});
```

## Code Examples

### Minimal CompletionProvider implementation

For cases where you need to bypass `defineProvider` entirely:

```typescript
import type {CompletionProvider, CompletionRequest, CompletionResult} from "@claude-versatile/lib";

class MyProvider implements CompletionProvider {
    async complete(request: CompletionRequest): Promise<CompletionResult> {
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

## Checklist

When adding a new provider, make sure you have:

1. Template entry in `TEMPLATES` (in `packages/lib/src/config.ts`)
2. Package directory under `packages/` with `package.json`, `tsconfig.json`, `src/index.ts`
3. Entry point using `defineProvider()` from `@claude-versatile/lib/provider.js`
4. Reference added to root `tsconfig.json`
5. Build passes: `npm run build`
6. Tests pass: `npm test`
