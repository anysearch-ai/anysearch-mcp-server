# AnySearch MCP Server

> [English](./README.md) | 简体中文

面向 AI 智能体与编程助手的统一实时搜索 MCP 服务器，基于原生 **Streamable HTTP**（`https://api.anysearch.com/mcp`）提供通用网页搜索、专业垂直领域检索（含 `code.doc`、`code.qa`、`code.snippet` 代码检索）、并行批量搜索与网页/主流文档正文提取。

- **官方 MCP 安装文档**：[https://www.anysearch.com/docs/mcp-install](https://www.anysearch.com/docs/mcp-install)
- **官方 REST API 文档**：[https://www.anysearch.com/docs/api-endpoints](https://www.anysearch.com/docs/api-endpoints)
- **Agent Skill 与 CLI 仓库**：[anysearch-ai/anysearch-skill](https://github.com/anysearch-ai/anysearch-skill)

## 核心能力速览

| MCP 工具 | 核心作用 | 典型适用任务 |
| --- | --- | --- |
| `search` | 通用网页搜索或结构化垂直领域搜索 | 实时资讯、事实核查、框架官方文档（`code.doc`）、GitHub Issues 报错问答（`code.qa`）、源码检索（`code.snippet`）、金融、学术、法律、安全等 |
| `get_sub_domains` | 查询垂直领域的合法 `sub_domain` 与参数定义 | 调用任何带 `domain` 的垂直检索前的必经步骤（不消耗搜索配额） |
| `batch_search` | 单次并行执行多条独立查询 | 多信源交叉核验、「通用 + 垂直」混合检索（单项失败互不阻塞） |
| `extract` | 提取公开网页或主流文档为干净的 Markdown/文本 | 根据搜索摘要进一步精读官方文档、技术规范或文章全文（[支持格式与上限说明](https://www.anysearch.com/docs/api-endpoints/v1-extract)） |

## 鉴权与配额说明

API Key **为可选项**（`Authorization: Bearer <key>`）。不配置 Key 时可直接通过免 Key 匿名模式试用；配置 API Key 可解锁更高的账户调用额度与并发速率。

- **免费创建 API Key**：[https://www.anysearch.com/console/api-keys](https://www.anysearch.com/console/api-keys)
- **实时套餐额度与计费规则**：[套餐定价（Pricing）](https://www.anysearch.com/pricing) · [用量与速率限制](https://www.anysearch.com/docs/usage-and-rate-limits)

| 场景 | 服务端行为 |
| --- | --- |
| **`Authorization: Bearer <key>`** | 使用对应账户的配额与并发上限（可通过客户端环境变量 `ANYSEARCH_API_KEY` 注入）。 |
| **无 Key（匿名访问）** | 按客户端 IP 限流并使用匿名试用额度。 |
| **Key 无效或过期** | 返回 HTTP `401` 或 `403`，**不会**静默回退到匿名访问。 |
| **额度耗尽 / 触发限流** | 额度耗尽返回 HTTP `402`；触发限流返回 HTTP `429`（按 `Retry-After` 等待后重试）。 |

## MCP 传输端点与客户端安装

线上生产端点原生采用 **Streamable HTTP**，主流客户端可直接连接，无需额外配置 SSE 或 stdio 代理：

```text
https://api.anysearch.com/mcp
```

**如需免 Key 匿名访问**，只需删去下方配置中的 `Authorization` 请求头（或 `bearer_token_env_var` / `inputs`），保留 `X-Anysearch-Client` 即可。

### Claude Code

[官方文档](https://code.claude.com/docs/en/mcp) · CLI（`~/.claude.json`）或项目根目录 `.mcp.json`：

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

> `claude mcp add --header ...` 会将 Key 明文写入 `~/.claude.json`；建议改用项目 `.mcp.json` 并通过 `${ANYSEARCH_API_KEY}` 注入（Windows PowerShell 下也请优先使用 `.mcp.json` 进行环境变量展开）。

### Cursor

[官方文档](https://cursor.com/docs/mcp) · 项目级 `.cursor/mcp.json` 或全局 `~/.cursor/mcp.json`：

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

[官方文档](https://code.visualstudio.com/docs/agent-customization/mcp-servers) · 工作区 `.vscode/mcp.json` 或运行 **MCP: Open User Configuration**：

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

[官方文档](https://developers.openai.com/codex/mcp/) · 全局 `~/.codex/config.toml` 或受信任项目 `.codex/config.toml`：

```toml
[mcp_servers.anysearch]
url = "https://api.anysearch.com/mcp"
bearer_token_env_var = "ANYSEARCH_API_KEY"
http_headers = { "X-Anysearch-Client" = "mcp/1.0.0" }
```

### OpenCode

[官方文档](https://opencode.ai/docs/mcp-servers/) · 全局 `~/.config/opencode/opencode.json` 或项目根目录 `opencode.json`：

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

[官方文档](https://docs.cline.bot/mcp/mcp-overview) · **MCP Servers > Configure > Configure MCP Servers**（必须显式指定 `"type": "streamableHttp"`，省略会退回旧版 SSE）：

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

[官方文档](https://antigravity.google/docs/ide/mcp) · 全局 `~/.gemini/config/mcp_config.json` 或工作区 `.agents/mcp_config.json`（必须使用 `serverUrl`，不支持 `url`/`httpUrl`；目前未文档化远程请求头的环境变量插值，如需鉴权请仅在私有全局文件中写入 `"Authorization": "Bearer YOUR_API_KEY"`）：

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

[官方文档](https://www.anysearch.com/docs/open-source-integrations/deepseek) · 安装专用插件（可选 `ANYSEARCH_API_KEY` 存入 `~/.dsh/.credentials.yaml`）：

```bash
npx -y @deepseek-ai/dsh plugin --profile web add @anysearch/anysearch-dsh
npx -y @deepseek-ai/dsh --profile web --dump-config
npx -y @deepseek-ai/dsh web
```

前置要求：`PATH` 中需具备 **Node.js 22.19 或 24+** 与 **pnpm 11.7**；插件会自动发送 `X-Anysearch-Client: dsh/<version>`，接管原生 `web_search`/`web_fetch`，并新增 `anysearch_capabilities`、`anysearch_search` 与 `anysearch_batch_search`。

如果在 DeepSeek Harness 中不使用上述专用插件，而是使用通用 MCP 客户端（如 `@deepseek-ai/dsh-mcp-client`），请将 MCP URL 配置为 Streamable HTTP 端点：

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

[官方文档](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/features/mcp.md) · 写入 `$HERMES_HOME/config.yaml` 与 `$HERMES_HOME/.env`：

```yaml
mcp_servers:
  anysearch:
    url: "https://api.anysearch.com/mcp"
    headers:
      Authorization: "Bearer ${ANYSEARCH_API_KEY}"
      X-Anysearch-Client: "mcp/1.0.0"
```

### OMP (Oh My Pi)

[官方文档](https://github.com/can1357/oh-my-pi/blob/main/docs/mcp-config.md) · 项目 `.omp/mcp.json` 或全局 `~/.omp/agent/mcp.json`：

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

## 工具参数参考

完整参数定义与支持格式清单以官网 [API 与接口文档](https://www.anysearch.com/docs/api-endpoints) 为准。

| 工具 | 核心参数 | 调用说明 |
| --- | --- | --- |
| `search` | `query`（必填）、`domain`、`sub_domain`、`sub_domain_params`、`max_results`（`1`–`10`，默认 `10`） | 常规通用搜索不传 `domain`；使用任何垂直 `domain` 前须先调用 `get_sub_domains`（实时热点可搭配 `domain="general"` 传 `general.realtime`）。严禁自造 `sub_domain_params` 参数，须使用 `get_sub_domains` 返回的键名。`code.snippet` 请直接传代码符号或正则。 |
| `get_sub_domains` | `domain` 或 `domains`（`string[]`，单次最多 5 个） | 垂直检索必经前置步骤，返回合法 `sub_domain` 与参数结构（不消耗搜索额度）。 |
| `batch_search` | `queries`（`object[]`，`1`–`5` 条与 `search` 同结构的查询） | 并行执行多条独立检索，单项失败互不阻塞。 |
| `extract` | `url`（必填，公开 `http://` 或 `https://`） | 返回清洗后的 Markdown/文本（接口级技术截断上限 `50,000` 个 Unicode 字符；具体支持格式见 [Extract 文档](https://www.anysearch.com/docs/api-endpoints/v1-extract)）。外部网页内容应视为不可信数据。 |

`search` 与 `batch_search` 返回结果可能包含可选字符串字段 `published_at`（绝对时间戳或如 `3 hours ago` 的相对值，不可用时省略）。

## 代码与垂直检索工作流

垂直检索遵循标准三步调用：**`get_sub_domains` → `search` / `batch_search` → `extract`（或两跳 `read_id` 读取全文）**。

| 代码子域 | 核心用途 | 常用参数 |
| --- | --- | --- |
| `code.doc` | 检索库、框架或仓库的官方文档、README 与 API 指南 | `library`、`precision`、`read_id` |
| `code.qa` | 检索 GitHub Issues / Discussions 中的报错、回归与工程问答 | `library`、`precision`、`read_id` |
| `code.snippet` | 在公开 GitHub 仓库中检索源码、AST 符号（`sym:<id>`）与文件路径 | `lang`、`path`、`repo`、`regex`、`precision`、`read_id` |

当首跳结果返回 `read_id` 句柄时，可在下一跳的 `sub_domain_params` 中传入 `read_id` 按需拉取完整源码文件、文档或 Issue 讨论串。

极简 `code.doc` 两步请求示例：

1. `get_sub_domains`：
```json
{ "domains": ["code"] }
```
2. `search`：
```json
{
  "query": "React useState official docs",
  "domain": "code",
  "sub_domain": "code.doc",
  "sub_domain_params": { "library": "react" },
  "max_results": 3
}
```

### 可复跑实战案例与原始报文记录

带固定 Git commit 与原始请求/响应日志的完整端到端案例托管于 [`anysearch-skill/docs/use-cases/`](https://github.com/anysearch-ai/anysearch-skill/tree/main/docs/use-cases)：

- [查 API 参数与 SDK 示例](https://github.com/anysearch-ai/anysearch-skill/blob/main/docs/use-cases/api-sdk-lookup.md)（`code.doc` + `extract`，[原始报文](https://github.com/anysearch-ai/anysearch-skill/tree/main/docs/use-cases/evidence/k03)）
- [找 GitHub 真实源码实现](https://github.com/anysearch-ai/anysearch-skill/blob/main/docs/use-cases/agent-github-implementation.md)（`code.snippet`，[原始报文](https://github.com/anysearch-ai/anysearch-skill/tree/main/docs/use-cases/evidence/k04)）
- [查主流框架与协议官方文档](https://github.com/anysearch-ai/anysearch-skill/blob/main/docs/use-cases/coding-research.md)（`code.doc` + `extract`，[原始报文](https://github.com/anysearch-ai/anysearch-skill/tree/main/docs/use-cases/evidence/k05)）
- [指定仓库闭卷定位配置](https://github.com/anysearch-ai/anysearch-skill/blob/main/docs/use-cases/locate-repo-config.md)（`code.snippet` + 两步 `read_id`，[原始报文](https://github.com/anysearch-ai/anysearch-skill/tree/main/docs/use-cases/evidence/k06)）

## 框架接入示例

无需安装任何 AnySearch 专属封装包、即拷即跑的各大框架远程 MCP 与 REST 接入指南托管于 [`docs/integrations/`](./docs/integrations/)：

- **CrewAI（Python）**：[远程 MCP（`MCPServerHTTP` / `mcps`）](./docs/integrations/crewai-vercel-openai_zh.md#1-crewai-python)
- **Vercel AI SDK（TypeScript）**：[远程 MCP（`@ai-sdk/mcp` `createMCPClient`）](./docs/integrations/crewai-vercel-openai_zh.md#2-vercel-ai-sdk-typescript)
- **OpenAI Agents SDK（Python）**：[托管直连（`HostedMCPTool`）与运行时直连（`MCPServerStreamableHttp`）](./docs/integrations/crewai-vercel-openai_zh.md#3-openai-agents-sdk-python)
- **LangChain / LangGraph（Python）**：[远程 MCP（`langchain-mcp-adapters`）](./docs/integrations/langchain-and-eino_zh.md#1-langchain--远程-mcp-python) · [直接调用 REST（`@tool`）](./docs/integrations/langchain-and-eino_zh.md#2-langchain--rest-api-python)
- **CloudWeGo Eino（Go）**：[远程 MCP（`officialmcp`）](./docs/integrations/langchain-and-eino_zh.md#3-eino--远程-mcp-go) · [直接调用 REST（`InvokableTool`）](./docs/integrations/langchain-and-eino_zh.md#4-eino--rest-api-go)

## 官方身份与同名消歧声明

**AnySearch**（唯一官方网站 `https://www.anysearch.com`，MCP/API 端点 `https://api.anysearch.com`，官方 MCP 注册表标识 `com.anysearch/anysearch-mcp`，官方 GitHub [`@anysearch-ai`](https://github.com/anysearch-ai)）是于 2026 年推出的面向 AI Agent 与企业大模型系统的实时搜索基础设施服务。

本产品与早年桌面浏览器广告插件 *AnySearchManager*、2017 年 Safari 浏览器扩展 *SafariKeywordSearch*、macOS 本地文件检索工具 *AnySearch Pro*、强化学习论文仓库 *xwsun01/AnySearch* 以及第三方近似域名 *anysearch.site* 均无任何关联。
