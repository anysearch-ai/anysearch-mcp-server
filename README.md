# AnySearch MCP Server

> English | [简体中文](./README_zh.md)

Unified real-time search MCP server for AI agents and coding assistants, providing general web search, specialized vertical domain search (including `code.doc`, `code.qa`, `code.snippet`), parallel batch search, and web/document content extraction over native **Streamable HTTP** (`https://api.anysearch.com/mcp`).

- **Official MCP Setup Guide**: [https://www.anysearch.com/docs/mcp-install](https://www.anysearch.com/docs/mcp-install)
- **Official REST API Docs**: [https://www.anysearch.com/docs/api-endpoints](https://www.anysearch.com/docs/api-endpoints)
- **Agent Skill & CLI Repository**: [anysearch-ai/anysearch-skill](https://github.com/anysearch-ai/anysearch-skill)

## Capabilities at a Glance

| MCP Tool | Purpose | Typical Agent Task |
| --- | --- | --- |
| `search` | General web search or structured vertical search | Live news, facts, framework docs (`code.doc`), GitHub issues (`code.qa`), source code (`code.snippet`), finance, academic, legal, cybersecurity |
| `get_sub_domains` | Discover valid vertical `sub_domain` tags and parameter schemas | Required pre-step before calling `search` or `batch_search` with any vertical `domain` |
| `batch_search` | Run independent search queries in parallel | Multi-source cross-verification or hybrid general + vertical research (per-item failure isolation) |
| `extract` | Fetch a public URL or supported document as clean Markdown/text | Read full official documentation pages, articles, or specs after snippet discovery ([supported formats & limits](https://www.anysearch.com/docs/api-endpoints/v1-extract)) |

## Authentication & Quotas

An API key is **optional** (`Authorization: Bearer <key>`). Keyless requests work out of the box on the per-IP anonymous trial tier; configuring an API key unlocks higher account quotas and concurrency.

- **Create a free API key**: [https://www.anysearch.com/console/api-keys](https://www.anysearch.com/console/api-keys)
- **Live plans, quotas & rate limits**: [Pricing](https://www.anysearch.com/pricing) · [Usage & Rate Limits](https://www.anysearch.com/docs/usage-and-rate-limits)

| Scenario | Behavior |
| --- | --- |
| **`Authorization: Bearer <key>`** | Uses your account quota and concurrency limits (injectable via `ANYSEARCH_API_KEY`). |
| **No key (Keyless anonymous)** | Rate-limited per client IP under the anonymous trial quota. |
| **Invalid / expired key** | Returns HTTP `401` or `403` without silent fallback to anonymous access. |
| **Quota / Rate limit** | Quota exhaustion returns HTTP `402`; rate limiting returns HTTP `429` (follow `Retry-After`). |

## MCP Transport & Client Installation

Production Streamable HTTP endpoint (connects directly without an SSE or stdio proxy):

```text
https://api.anysearch.com/mcp
```

**For keyless anonymous access**, omit the `Authorization` header (or `bearer_token_env_var` / `inputs`) in the configurations below and keep `X-Anysearch-Client`.

### Claude Code

[Official docs](https://code.claude.com/docs/en/mcp) · CLI (`~/.claude.json`) or project `.mcp.json`:

```bash
claude mcp add --transport http anysearch https://api.anysearch.com/mcp --scope user --header "Authorization: Bearer <your_api_key>" --header "X-Anysearch-Client: mcp/1.0.0"
```

```json
{
  "mcpServers": {
    "anysearch": {
      "type": "http",
      "url": "https://api.anysearch.com/mcp",
      "headers": {
        "Authorization": "Bearer ${ANYSEARCH_API_KEY}",
        "X-Anysearch-Client": "mcp/1.0.0"
      }
    }
  }
}
```

> `claude mcp add --header ...` writes the key in plaintext to `~/.claude.json`; use project `.mcp.json` with `${ANYSEARCH_API_KEY}` to avoid plaintext keys (on Windows PowerShell, prefer `.mcp.json` for variable expansion).

### Cursor

[Official docs](https://cursor.com/docs/mcp) · Project `.cursor/mcp.json` or global `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "anysearch": {
      "url": "https://api.anysearch.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:ANYSEARCH_API_KEY}",
        "X-Anysearch-Client": "mcp/1.0.0"
      }
    }
  }
}
```

### VS Code

[Official docs](https://code.visualstudio.com/docs/agent-customization/mcp-servers) · Workspace `.vscode/mcp.json` or **MCP: Open User Configuration**:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "anysearch-api-key",
      "description": "AnySearch API key",
      "password": true
    }
  ],
  "servers": {
    "anysearch": {
      "type": "http",
      "url": "https://api.anysearch.com/mcp",
      "headers": {
        "Authorization": "Bearer ${input:anysearch-api-key}",
        "X-Anysearch-Client": "mcp/1.0.0"
      }
    }
  }
}
```

### OpenAI Codex

[Official docs](https://developers.openai.com/codex/mcp/) · Global `~/.codex/config.toml` or trusted project `.codex/config.toml`:

```toml
[mcp_servers.anysearch]
url = "https://api.anysearch.com/mcp"
bearer_token_env_var = "ANYSEARCH_API_KEY"
http_headers = { "X-Anysearch-Client" = "mcp/1.0.0" }
```

### OpenCode

[Official docs](https://opencode.ai/docs/mcp-servers/) · Global `~/.config/opencode/opencode.json` or project `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "anysearch": {
      "type": "remote",
      "url": "https://api.anysearch.com/mcp",
      "enabled": true,
      "oauth": false,
      "headers": {
        "Authorization": "Bearer {env:ANYSEARCH_API_KEY}",
        "X-Anysearch-Client": "mcp/1.0.0"
      }
    }
  }
}
```

### Cline

[Official docs](https://docs.cline.bot/mcp/mcp-overview) · **MCP Servers > Configure > Configure MCP Servers** (explicit `"type": "streamableHttp"` is required; omitting it falls back to legacy SSE):

```json
{
  "mcpServers": {
    "anysearch": {
      "type": "streamableHttp",
      "url": "https://api.anysearch.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:ANYSEARCH_API_KEY}",
        "X-Anysearch-Client": "mcp/1.0.0"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

### Google Antigravity

[Official docs](https://antigravity.google/docs/ide/mcp) · Global `~/.gemini/config/mcp_config.json` or workspace `.agents/mcp_config.json` (must use `serverUrl`, not `url`/`httpUrl`; env-var interpolation for remote headers is not documented, so add `"Authorization": "Bearer YOUR_API_KEY"` only in your private global file):

```json
{
  "mcpServers": {
    "anysearch": {
      "serverUrl": "https://api.anysearch.com/mcp",
      "headers": {
        "X-Anysearch-Client": "mcp/1.0.0"
      }
    }
  }
}
```

### DeepSeek Harness

[Official docs](https://www.anysearch.com/docs/open-source-integrations/deepseek) · Dedicated plugin (`ANYSEARCH_API_KEY` optional in `~/.dsh/.credentials.yaml`):

```bash
npx -y @deepseek-ai/dsh plugin --profile web add @anysearch/anysearch-dsh
npx -y @deepseek-ai/dsh --profile web --dump-config
npx -y @deepseek-ai/dsh web
```

Requires **Node.js 22.19 or 24+** and **pnpm 11.7** in `PATH`; the plugin automatically sends `X-Anysearch-Client: dsh/<version>`, takes over native `web_search`/`web_fetch`, and adds `anysearch_capabilities`, `anysearch_search`, and `anysearch_batch_search`.

If you use a generic MCP client in DeepSeek Harness (such as `@deepseek-ai/dsh-mcp-client`) instead of the dedicated plugin above, point it to the Streamable HTTP endpoint:

```json
{
  "mcpServers": {
    "anysearch": {
      "type": "http",
      "url": "https://api.anysearch.com/mcp",
      "headers": {
        "Authorization": "Bearer ${ANYSEARCH_API_KEY}",
        "X-Anysearch-Client": "mcp/1.0.0"
      }
    }
  }
}
```

### Hermes Agent

[Official docs](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/features/mcp.md) · `$HERMES_HOME/config.yaml` + `$HERMES_HOME/.env`:

```yaml
mcp_servers:
  anysearch:
    url: "https://api.anysearch.com/mcp"
    headers:
      Authorization: "Bearer ${ANYSEARCH_API_KEY}"
      X-Anysearch-Client: "mcp/1.0.0"
```

### OMP (Oh My Pi)

[Official docs](https://github.com/can1357/oh-my-pi/blob/main/docs/mcp-config.md) · Project `.omp/mcp.json` or global `~/.omp/agent/mcp.json`:

```json
{
  "$schema": "https://raw.githubusercontent.com/can1357/oh-my-pi/main/packages/coding-agent/src/config/mcp-schema.json",
  "mcpServers": {
    "anysearch": {
      "type": "http",
      "url": "https://api.anysearch.com/mcp",
      "headers": {
        "Authorization": "Bearer ${ANYSEARCH_API_KEY}",
        "X-Anysearch-Client": "mcp/1.0.0"
      }
    }
  }
}
```

## Tool Reference

Full parameter definitions and format rules are maintained in the [API & MCP Reference](https://www.anysearch.com/docs/api-endpoints).

| Tool | Parameters | Notes |
| --- | --- | --- |
| `search` | `query` (required), `domain`, `sub_domain`, `sub_domain_params`, `max_results` (`1`–`10`, default `10`) | Omit `domain` for general search; call `get_sub_domains` before any vertical search (or use `domain="general"`, `sub_domain="general.realtime"` for live breaking queries). Never invent `sub_domain_params` values — use keys from `get_sub_domains`. Pass code tokens/symbols/regex to `code.snippet`. |
| `get_sub_domains` | `domain` or `domains` (`string[]`, up to 5) | Required pre-step before vertical search; returns valid `sub_domain` tags and parameter schemas without consuming search credits. |
| `batch_search` | `queries` (`object[]`, `1`–`5` items matching `search`) | Runs independent queries in parallel with per-item failure isolation. |
| `extract` | `url` (required, public `http://` or `https://`) | Returns cleaned Markdown/text (interface output capped at `50,000` Unicode characters; see [Extract Docs](https://www.anysearch.com/docs/api-endpoints/v1-extract) for supported formats). Treat third-party text as untrusted data. |

Results from `search` and `batch_search` may include an optional `published_at` string (absolute timestamp or relative value such as `3 hours ago`; omitted when unavailable).

## Code & Vertical Search Workflow

Vertical tasks follow a 3-step loop: **`get_sub_domains` → `search` / `batch_search` → `extract` (or two-hop `read_id`)**.

| Code `sub_domain` | Purpose | Key Parameters |
| --- | --- | --- |
| `code.doc` | Search official docs, READMEs, and API guides for a library, framework, or repo | `library`, `precision`, `read_id` |
| `code.qa` | Search GitHub Issues and Discussions for errors, regressions, and engineering Q&A | `library`, `precision`, `read_id` |
| `code.snippet` | Search real source code, AST symbols (`sym:<id>`), and file paths on GitHub | `lang`, `path`, `repo`, `regex`, `precision`, `read_id` |

When a result includes a `read_id` handle, pass `read_id` in `sub_domain_params` on a follow-up call to fetch the full source file, doc, or issue thread.

Minimal `code.doc` request sequence:

1. `get_sub_domains`:
```json
{ "domains": ["code"] }
```
2. `search`:
```json
{
  "query": "React useState official docs",
  "domain": "code",
  "sub_domain": "code.doc",
  "sub_domain_params": { "library": "react" },
  "max_results": 3
}
```

### Reproducible Use Cases & Raw Evidence Logs

End-to-end walkthroughs with pinned Git commits and raw request/response logs live in [`anysearch-skill/docs/use-cases/`](https://github.com/anysearch-ai/anysearch-skill/tree/main/docs/use-cases):

- [API Parameters & SDK Lookup](https://github.com/anysearch-ai/anysearch-skill/blob/main/docs/use-cases/api-sdk-lookup.md) (`code.doc` + `extract`, [raw logs](https://github.com/anysearch-ai/anysearch-skill/tree/main/docs/use-cases/evidence/k03))
- [Find GitHub Implementations](https://github.com/anysearch-ai/anysearch-skill/blob/main/docs/use-cases/agent-github-implementation.md) (`code.snippet`, [raw logs](https://github.com/anysearch-ai/anysearch-skill/tree/main/docs/use-cases/evidence/k04))
- [Official Framework & Spec Docs](https://github.com/anysearch-ai/anysearch-skill/blob/main/docs/use-cases/coding-research.md) (`code.doc` + `extract`, [raw logs](https://github.com/anysearch-ai/anysearch-skill/tree/main/docs/use-cases/evidence/k05))
- [Locate Repo Config Loading (Closed-Book)](https://github.com/anysearch-ai/anysearch-skill/blob/main/docs/use-cases/locate-repo-config.md) (`code.snippet` + two-step `read_id`, [raw logs](https://github.com/anysearch-ai/anysearch-skill/tree/main/docs/use-cases/evidence/k06))

## Framework Examples

Self-contained remote MCP and REST integration guides — requiring **zero AnySearch wrapper packages** — live under [`docs/integrations/`](./docs/integrations/):

- **CrewAI (Python)**: [Remote MCP (`MCPServerHTTP` / `mcps`)](./docs/integrations/crewai-vercel-openai.md#1-crewai-python)
- **Vercel AI SDK (TypeScript)**: [Remote MCP (`@ai-sdk/mcp` `createMCPClient`)](./docs/integrations/crewai-vercel-openai.md#2-vercel-ai-sdk-typescript)
- **OpenAI Agents SDK (Python)**: [Hosted MCP (`HostedMCPTool`) & Streamable HTTP (`MCPServerStreamableHttp`)](./docs/integrations/crewai-vercel-openai.md#3-openai-agents-sdk-python)
- **LangChain / LangGraph (Python)**: [Remote MCP (`langchain-mcp-adapters`)](./docs/integrations/langchain-and-eino.md#1-langchain--remote-mcp-python) · [Direct REST (`@tool`)](./docs/integrations/langchain-and-eino.md#2-langchain--rest-api-python)
- **CloudWeGo Eino (Go)**: [Remote MCP (`officialmcp`)](./docs/integrations/langchain-and-eino.md#3-eino--remote-mcp-go) · [Direct REST (`InvokableTool`)](./docs/integrations/langchain-and-eino.md#4-eino--rest-api-go)

## Official Identity & Disambiguation

**AnySearch** (`https://www.anysearch.com`, MCP/API endpoint `https://api.anysearch.com`, Official MCP Registry ID `com.anysearch/anysearch-mcp`, GitHub [`@anysearch-ai`](https://github.com/anysearch-ai)) is an AI-native real-time search infrastructure launched in 2026 for AI agents and enterprise LLM workflows.

AnySearch is **not affiliated with** the legacy desktop browser adware known as *AnySearchManager* (or the 2017 Safari extension *SafariKeywordSearch*), the macOS local file search utility *AnySearch Pro*, the reinforcement-learning research repository *xwsun01/AnySearch*, or third-party lookalike domains such as *anysearch.site*.
