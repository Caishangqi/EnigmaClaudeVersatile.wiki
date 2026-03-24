# Getting Started

## Prerequisites

- Node.js 18+ (ES2022 support required)
- Claude Code (CLI or IDE extension)
- API keys for at least one provider: OpenAI or Grok (xAI)

## Installation

### Option A: Install via npm (recommended)

Install the CLI tool globally:

```bash
npm install -g claude-versatile
```

Then initialize your project:

```bash
claude-versatile init
```

### Option B: Install from source

```bash
git clone https://github.com/Caishangqi/EnigmaClaudeVersatile.git
cd EnigmaClaudeVersatile
npm install
npm run build
```

## Register MCP Servers

Add the servers to your `.mcp.json` file (project root or global config).

### npm installation

```json
{
  "mcpServers": {
    "codex": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "claude-versatile-codex@latest"],
      "env": {}
    },
    "grok": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "claude-versatile-grok@latest"],
      "env": {}
    },
    "agent": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "claude-versatile-agent@latest"],
      "env": {}
    }
  }
}
```

Using `@latest` ensures you always get the newest version. npx caches packages locally and auto-updates when a new version is published.

### Source installation

```json
{
  "mcpServers": {
    "codex": {
      "type": "stdio",
      "command": "node",
      "args": ["<path-to-repo>/packages/codex/dist/index.js"],
      "env": {}
    },
    "grok": {
      "type": "stdio",
      "command": "node",
      "args": ["<path-to-repo>/packages/grok/dist/index.js"],
      "env": {}
    },
    "agent": {
      "type": "stdio",
      "command": "node",
      "args": ["<path-to-repo>/packages/agent/dist/index.js"],
      "env": {}
    }
  }
}
```

Replace `<path-to-repo>` with the absolute path to your cloned repository.

## Configure API Keys

Edit the config files in `.versatile/` (auto-generated on first run):

```bash
.versatile/codex.agent.json    # OpenAI: apiKey, baseUrl, defaultModel, timeout
.versatile/grok.agent.json     # Grok:   apiKey, baseUrl, defaultModel, timeout
.versatile/agent.json           # Agent:  defaultModel, maxIterations, maxTimeMs
```

Example `codex.agent.json`:

```json
{
  "apiKey": "sk-your-openai-key-here",
  "baseUrl": "https://api.openai.com/v1",
  "defaultModel": "gpt-4o",
  "timeout": 60000,
  "maxRetries": 3
}
```

See [Configuration](Configuration) for full details on the config system.

## Initialize Skills (optional)

Skills provide enhanced behavior orchestration on top of MCP tools. They are optional: the tools are self-describing and work without Skills.

```bash
npx claude-versatile init
```

This creates:
- `.claude/skills/codex-task/SKILL.md`: auto-collects code context for Codex
- `.claude/skills/grok-search/SKILL.md`: optimizes search queries for Grok
- `.versatile/`: config templates (if not already present)

## Verify Installation

1. Restart Claude Code to pick up the new MCP servers
2. Check that the following tools appear in the available tools list:
   - `codex_chat`: send prompts to OpenAI
   - `grok_search`: web search via Grok
   - `agent_execute`: launch autonomous analysis agent
   - `agent_status`, `agent_result`, `agent_wait`, `agent_cancel`: agent management
3. Test with a simple command: "use codex to explain what this project does"

## Troubleshooting

**Tools not appearing**: Ensure `.mcp.json` is in the correct location (project root or global config). Restart Claude Code after changes.

**API key errors**: Check `.versatile/codex.agent.json` has a valid key. The placeholder `YOUR_API_KEY_HERE` is detected and ignored with a warning.

**Build errors (source install)**: Run `npm run build` from the repo root. The build compiles `packages/lib` first, then all other packages in parallel.

**Agent timeout**: Increase `maxTimeMs` in `.versatile/agent.json` (default: 300000ms = 5 minutes).
