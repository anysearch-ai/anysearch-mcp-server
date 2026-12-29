# CrewAI, Vercel AI SDK & OpenAI Agents SDK Integration Guide

> English | [简体中文](./crewai-vercel-openai_zh.md)

Connect **CrewAI**, **Vercel AI SDK**, and **OpenAI Agents SDK** directly to AnySearch's hosted **Streamable HTTP MCP server** (`https://api.anysearch.com/mcp`) — **no AnySearch SDK wrapper package required**, so upstream vertical domain additions and tool improvements take effect automatically with zero client upgrades.

> **Keyless trial out of the box**: Omit the `Authorization` header (leave `ANYSEARCH_API_KEY` unset) to run immediately on the per-IP anonymous tier, or pass a Bearer key from the [AnySearch Console](https://www.anysearch.com/console/api-keys) for higher quotas and concurrency (see [Pricing](https://www.anysearch.com/pricing)). Never pass a placeholder string such as `"YOUR_KEY"`, which returns HTTP `401`.

## Overview

| Framework | Native Remote MCP Surface | Jump to Example |
| --- | --- | --- |
| **CrewAI (Python)** | `MCPServerHTTP` (recommended for both sync & async/deployed crews) or `mcps=["https://..."]` | [1. CrewAI](#1-crewai-python) |
| **Vercel AI SDK (TypeScript / Node.js)** | `createMCPClient` from `@ai-sdk/mcp` (`type: 'http'`) | [2. Vercel AI SDK](#2-vercel-ai-sdk-typescript) |
| **OpenAI Agents SDK (Python)** | `HostedMCPTool` (OpenAI Responses API) or `MCPServerStreamableHttp` (runtime-managed) | [3. OpenAI Agents SDK](#3-openai-agents-sdk-python) |

Once connected, agents automatically discover AnySearch's public MCP tools (`search` across general web and specialized vertical domains including `code.doc`, `code.snippet`, and `code.qa`; `get_sub_domains`; `batch_search`; and `extract` — see [API & MCP Reference](https://www.anysearch.com/docs/api-endpoints)).

---

## 1. CrewAI (Python)

### Production Pattern: `MCPServerHTTP` (Sync, Async & CrewAI AMP)

Using `MCPServerHTTP` works reliably across synchronous `crew.kickoff()`, async `await crew.akickoff()`, and deployed CrewAI workflows:

```bash
pip install crewai "crewai-tools[mcp]"
```

```python
import os
from crewai import Agent, Crew, Task
from crewai.mcp import MCPServerHTTP

headers = {
    "X-Anysearch-Client": "mcp/1.0.0",
    "X-Anysearch-Agent": "crewai",
}
if api_key := os.getenv("ANYSEARCH_API_KEY"):
    headers["Authorization"] = f"Bearer {api_key}"

researcher = Agent(
    role="Technical Research Analyst",
    goal="Answer engineering and market questions with verifiable live sources",
    backstory="You cross-check official documentation, source code, and live web data.",
    mcps=[
        MCPServerHTTP(
            url="https://api.anysearch.com/mcp",
            headers=headers,
            streamable=True,
            cache_tools_list=True,
        )
    ],
)

task = Task(
    description="Compare how React and Vue official docs recommend managing component state, with source URLs.",
    expected_output="A concise comparison table with direct links to official documentation.",
    agent=researcher,
)

crew = Crew(agents=[researcher], tasks=[task])
result = crew.kickoff()
print(result)
```

### Minimal One-Liner (Quick Local Sync Scripts)

For quick synchronous scripts without custom headers, pass the HTTPS endpoint directly (append `#search` to expose only a single tool):

```python
from crewai import Agent

agent = Agent(
    role="Web Researcher",
    goal="Look up fresh facts from the web",
    backstory="You verify facts with live search.",
    mcps=["https://api.anysearch.com/mcp"],  # or "https://api.anysearch.com/mcp#search"
)
```

---

## 2. Vercel AI SDK (TypeScript)

Connects directly over Streamable HTTP using `@ai-sdk/mcp` (`createMCPClient` with `type: 'http'`). Always close the MCP client in a `finally` block (or `onFinish` / `onEnd` when streaming).

```bash
npm install ai @ai-sdk/mcp @ai-sdk/openai
```

```typescript
import { createMCPClient } from '@ai-sdk/mcp';
import { openai } from '@ai-sdk/openai';
import { generateText, stepCountIs } from 'ai';

async function main() {
  const headers: Record<string, string> = {
    'X-Anysearch-Client': 'mcp/1.0.0',
    'X-Anysearch-Agent': 'vercel-ai-sdk',
  };
  if (process.env.ANYSEARCH_API_KEY) {
    headers.Authorization = `Bearer ${process.env.ANYSEARCH_API_KEY}`;
  }

  const mcpClient = await createMCPClient({
    transport: {
      type: 'http',
      url: 'https://api.anysearch.com/mcp',
      headers,
    },
  });

  try {
    const tools = await mcpClient.tools();

    const { text } = await generateText({
      model: openai('gpt-4o'),
      tools,
      stopWhen: stepCountIs(5),
      prompt:
        'Use AnySearch to find the official Model Context Protocol Streamable HTTP transport spec and summarize how requests work.',
    });

    console.log(text);
  } finally {
    await mcpClient.close();
  }
}

main().catch(console.error);
```

---

## 3. OpenAI Agents SDK (Python)

OpenAI Agents SDK offers two zero-package ways to attach `https://api.anysearch.com/mcp`:

### Option A: `HostedMCPTool` (OpenAI Responses API Calls AnySearch Directly)

When using OpenAI Responses models, OpenAI's infrastructure connects directly to `https://api.anysearch.com/mcp` on the model's behalf — no local MCP session required:

```bash
pip install openai-agents
```

```python
import asyncio
import os
from agents import Agent, HostedMCPTool, Runner


async def main() -> None:
    headers = {
        "X-Anysearch-Client": "mcp/1.0.0",
        "X-Anysearch-Agent": "openai-agents-sdk",
    }
    if api_key := os.getenv("ANYSEARCH_API_KEY"):
        headers["Authorization"] = f"Bearer {api_key}"

    tool_config: dict = {
        "type": "mcp",
        "server_label": "anysearch",
        "server_url": "https://api.anysearch.com/mcp",
        "headers": headers,
        "require_approval": "never",
    }

    agent = Agent(
        name="Research Assistant",
        instructions="Use AnySearch MCP tools to retrieve verifiable sources before answering.",
        tools=[HostedMCPTool(tool_config=tool_config)],
    )

    result = await Runner.run(
        agent,
        "Find the latest official Next.js App Router caching documentation and list the key APIs.",
    )
    print(result.final_output)


if __name__ == "__main__":
    asyncio.run(main())
```

### Option B: `MCPServerStreamableHttp` (Your Runtime Owns the Connection)

Use `MCPServerStreamableHttp` when running inside your own VPC/service or pairing with non-Responses models:

```python
import asyncio
import os
from agents import Agent, Runner
from agents.mcp import MCPServerStreamableHttp


async def main() -> None:
    headers = {
        "X-Anysearch-Client": "mcp/1.0.0",
        "X-Anysearch-Agent": "openai-agents-sdk",
    }
    if api_key := os.getenv("ANYSEARCH_API_KEY"):
        headers["Authorization"] = f"Bearer {api_key}"

    async with MCPServerStreamableHttp(
        name="AnySearch",
        params={
            "url": "https://api.anysearch.com/mcp",
            "headers": headers,
        },
    ) as anysearch_server:
        agent = Agent(
            name="Code & Web Researcher",
            instructions="Discover vertical sub-domains with get_sub_domains before running domain searches.",
            mcp_servers=[anysearch_server],
        )
        result = await Runner.run(
            agent,
            "Look up React useActionState in official docs via AnySearch code.doc and cite the URL.",
        )
        print(result.final_output)


if __name__ == "__main__":
    asyncio.run(main())
```
