# CrewAI、Vercel AI SDK 与 OpenAI Agents SDK 接入指南

> [English](./crewai-vercel-openai.md) | 简体中文

通过原生 **Streamable HTTP 远程 MCP**（`https://api.anysearch.com/mcp`），将 **CrewAI**、**Vercel AI SDK** 与 **OpenAI Agents SDK** 直接接入 AnySearch——**无需安装或维护任何 AnySearch 专属 SDK 封装包**，云端新增垂直领域与检索能力升级会自动生效。

> **免 Key 开箱即用**：不设置 `ANYSEARCH_API_KEY`（不传 `Authorization` 头）即可直接按客户端 IP 免费试用匿名额度；配置 [AnySearch 控制台](https://www.anysearch.com/console/api-keys) 的真实 API Key 可获得更高配额与并发（详见 [定价与额度](https://www.anysearch.com/pricing)）。切勿填入 `"YOUR_KEY"` 这类占位字符串，否则会返回 HTTP `401`。

## 接入方式一览

| 开发框架 | 原生远程 MCP 接口 | 跳转示例 |
| --- | --- | --- |
| **CrewAI (Python)** | `MCPServerHTTP`（同步、异步与部署环境均稳健）或 `mcps=["https://..."]` 简写 | [1. CrewAI](#1-crewai-python) |
| **Vercel AI SDK (TypeScript / Node.js)** | `@ai-sdk/mcp` 的 `createMCPClient`（`type: 'http'`） | [2. Vercel AI SDK](#2-vercel-ai-sdk-typescript) |
| **OpenAI Agents SDK (Python)** | `HostedMCPTool`（Responses API 托管直连）或 `MCPServerStreamableHttp`（本地运行时直连） | [3. OpenAI Agents SDK](#3-openai-agents-sdk-python) |

连接成功后，Agent 会自动发现 AnySearch 公开的 MCP 工具（通用网页与专业垂直领域 `search`、目录发现 `get_sub_domains`、并行批量检索 `batch_search` 与正文提取 `extract`，参数与支持范围详见[官方接口文档](https://www.anysearch.com/docs/api-endpoints)）。

---

## 1. CrewAI (Python)

### 生产推荐写法：`MCPServerHTTP`（兼容同步、异步 `akickoff` 与云端部署）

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
    role="技术调研分析师",
    goal="基于可核验的实时网页与专业垂域数据回答技术与行业问题",
    backstory="擅长交叉核对官方文档、开源源码与实时网页信息。",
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
    description="对比 React 与 Vue 官方文档对组件状态管理的推荐方案，并附上官方文档原文链接。",
    expected_output="带官方文档出处的简明对比表。",
    agent=researcher,
)

crew = Crew(agents=[researcher], tasks=[task])
result = crew.kickoff()
print(result)
```

### 一行极简写法（适合本地同步快速脚本）

无需自定义请求头时，可直接传 HTTPS 地址（末尾加 `#search` 可限定只暴露单个工具）：

```python
from crewai import Agent

agent = Agent(
    role="联网研究员",
    goal="快速检索最新事实与出处",
    backstory="使用实时搜索核验事实。",
    mcps=["https://api.anysearch.com/mcp"],  # 或 "https://api.anysearch.com/mcp#search"
)
```

---

## 2. Vercel AI SDK (TypeScript)

使用官方 `@ai-sdk/mcp` 的 `createMCPClient`（`type: 'http'`）直连 Streamable HTTP 端点，调用结束后在 `finally`（流式场景用 `onFinish` / `onEnd`）关闭连接即可：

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
        '使用 AnySearch 查找 Model Context Protocol Streamable HTTP 传输规范的官方文档，并总结请求交互流程。',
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

OpenAI Agents SDK 提供两种免装包直连方式：

### 方式 A：`HostedMCPTool`（由 OpenAI Responses API 直接代调远程 MCP）

使用 OpenAI Responses 模型时，无需本地建立 MCP 连接，由 OpenAI 服务端直接调用 `https://api.anysearch.com/mcp`：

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
        instructions="回答前先调用 AnySearch MCP 工具获取可核验的来源链接。",
        tools=[HostedMCPTool(tool_config=tool_config)],
    )

    result = await Runner.run(
        agent,
        "查找 Next.js App Router 缓存机制的最新官方文档并列出核心 API。",
    )
    print(result.final_output)


if __name__ == "__main__":
    asyncio.run(main())
```

### 方式 B：`MCPServerStreamableHttp`（由你的应用运行时直接管理连接）

适合自建后端环境或搭配任意兼容模型运行：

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
            instructions="执行垂直领域检索前，先调用 get_sub_domains 查看可用子域和参数。",
            mcp_servers=[anysearch_server],
        )
        result = await Runner.run(
            agent,
            "通过 AnySearch 的 code.doc 查询 React useActionState 官方文档并给出原文链接。",
        )
        print(result.final_output)


if __name__ == "__main__":
    asyncio.run(main())
```
