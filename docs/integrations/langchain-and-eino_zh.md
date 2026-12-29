# LangChain（Python）与 Eino（Go）框架接入指南

> [English](./langchain-and-eino.md) | 简体中文

单文件、即拷即跑的 **AnySearch** 框架集成指南，覆盖 **LangChain / LangGraph（Python）** 与 **CloudWeGo Eino（Go）** 通过 **远程 Streamable HTTP MCP** 或 **直接调用 REST API** 两种接入路径。

> **免 Key 开箱即用**：不设置环境变量 `ANYSEARCH_API_KEY` 即可直接走按 IP 限流的匿名试用模式；前往 [AnySearch 控制台](https://www.anysearch.com/console/api-keys) 获取真实 API Key 可解锁更高配额与并发（各档规则详见 [套餐定价](https://www.anysearch.com/pricing)）。请勿保留 `"YOUR_KEY"` 占位字符串，否则服务端会返回 HTTP `401`。

## 选择接入路径

| 业务需求 | 推荐路径 | 代码示例跳转 |
| --- | --- | --- |
| 让框架自动发现工具（`search`、`get_sub_domains`、`batch_search`、`extract`）并使用服务端并行批量检索 | **远程 MCP**（`https://api.anysearch.com/mcp`） | [1. LangChain + MCP](#1-langchain--远程-mcp-python) · [3. Eino + MCP](#3-eino--远程-mcp-go) |
| 需要自定义 HTTP 超时/重试中间件、显式记录 `X-Request-ID`，或固定封装 `tag` + `params` 垂直参数 | **直接调用 REST API**（`https://api.anysearch.com/v1/*`） | [2. LangChain + REST](#2-langchain--rest-api-python) · [4. Eino + REST](#4-eino--rest-api-go) |

---

## 1. LangChain + 远程 MCP (Python)

使用官方 `langchain-mcp-adapters` 客户端，通过 `streamable_http` 直接连接 `https://api.anysearch.com/mcp`（已在 Python 3.11+、`langchain-core` 与 `langchain-mcp-adapters` 环境下实测）。

```bash
pip install langchain-mcp-adapters langchain-core
# 如需直接绑定到 LangGraph ReAct Agent，可额外安装：
# pip install langgraph langchain-openai
```

```python
import asyncio
import os
from langchain_mcp_adapters.client import MultiServerMCPClient


async def main() -> None:
    headers = {
        "X-Anysearch-Client": "mcp/1.0.0",
        "X-Anysearch-Agent": "langchain",
    }
    if api_key := os.getenv("ANYSEARCH_API_KEY"):
        headers["Authorization"] = f"Bearer {api_key}"

    client = MultiServerMCPClient(
        {
            "anysearch": {
                "transport": "streamable_http",
                "url": "https://api.anysearch.com/mcp",
                "headers": headers,
            }
        }
    )

    # 异步拉取远程 MCP 工具清单（search / get_sub_domains / batch_search / extract）
    tool_list = await client.get_tools()
    tools = {t.name: t for t in tool_list}
    print("已加载 MCP 工具:", list(tools.keys()))

    # 直接调用工具（注意：LangChain 中的 MCP 工具仅支持异步 ainvoke，同步调用 invoke 会报错）
    result = await tools["search"].ainvoke(
        {"query": "Model Context Protocol Streamable HTTP specification", "max_results": 3}
    )
    print(result)

    # 可选：将 tool_list 直接绑定给 LangGraph Agent
    # from langchain_openai import ChatOpenAI
    # from langgraph.prebuilt import create_react_agent
    # agent = create_react_agent(ChatOpenAI(model="gpt-4o"), tool_list)
    # resp = await agent.ainvoke({"messages": [("user", "对比 React 与 Vue 官方状态管理文档")]})


if __name__ == "__main__":
    asyncio.run(main())
```

---

## 2. LangChain + REST API (Python)

将 `POST /v1/search` 与 `POST /v1/extract` 封装为标准 `@tool` 工具函数，便于精细控制客户端超时并统一记录 `X-Request-ID`。

```bash
pip install langchain-core requests
```

```python
import os
from typing import Any, Dict, Optional
import requests
from langchain_core.tools import tool

API_BASE = "https://api.anysearch.com"


def _post(path: str, payload: Dict[str, Any], timeout: int = 30) -> Dict[str, Any]:
    headers = {
        "Content-Type": "application/json",
        "X-Anysearch-Client": "sdk/1.0.0",
        "X-Anysearch-Agent": "langchain",
    }
    if api_key := os.getenv("ANYSEARCH_API_KEY"):
        headers["Authorization"] = f"Bearer {api_key}"

    resp = requests.post(f"{API_BASE}{path}", json=payload, headers=headers, timeout=timeout)
    if not resp.ok:
        req_id = resp.headers.get("X-Request-ID", "unknown")
        raise RuntimeError(f"AnySearch HTTP {resp.status_code}; request_id={req_id}")
    return resp.json()


@tool
def anysearch_search(
    query: str,
    max_results: int = 5,
    tag: Optional[str] = None,
    params: Optional[Dict[str, Any]] = None,
) -> Dict[str, Any]:
    """执行通用网页或垂直领域搜索（例如 tag='code.doc', params={'library': 'fastapi/fastapi'}）。"""
    body: Dict[str, Any] = {"query": query, "max_results": max_results}
    if tag:
        body["tag"] = tag
    if params:
        body["params"] = params
    return _post("/v1/search", body, timeout=30)


@tool
def anysearch_extract(url: str) -> Dict[str, Any]:
    """提取公开 HTTP(S) 网页或支持格式文档 URL 的清洗后 Markdown/文本内容。"""
    return _post("/v1/extract", {"url": url}, timeout=60)


if __name__ == "__main__":
    out = anysearch_search.invoke(
        {
            "query": "FastAPI Depends yield dependency cleanup",
            "tag": "code.doc",
            "params": {"library": "fastapi/fastapi"},
            "max_results": 3,
        }
    )
    print("request_id:", out.get("request_id"), "结果条数:", len(out.get("data", {}).get("results", [])))
```

---

## 3. Eino + 远程 MCP (Go)

使用 `mcp.StreamableClientTransport` 与 `officialmcp.GetTools` 将 CloudWeGo **Eino** 连接至 `https://api.anysearch.com/mcp`（已在 Go 1.24+、`eino v0.6.1`、`officialmcp v0.1.0`、`modelcontextprotocol/go-sdk v1.0.0` 下实测）。

> **Go 版本与依赖提示**：`officialmcp v0.1.1` 要求 Go ≥ 1.25；本机为 Go 1.24 时请锁定 `v0.1.0` 并设置 `GOTOOLCHAIN=local`。国内网络首次拉取模块超时可设置 `GOPROXY=https://goproxy.cn,direct`。

```bash
go mod init anysearch-eino-mcp
go get github.com/cloudwego/eino@v0.6.1 \
       github.com/cloudwego/eino-ext/components/tool/mcp/officialmcp@v0.1.0 \
       github.com/modelcontextprotocol/go-sdk@v1.0.0
```

```go
package main

import (
	"context"
	"fmt"
	"log"
	"net/http"
	"os"

	"github.com/cloudwego/eino/components/tool"
	omcp "github.com/cloudwego/eino-ext/components/tool/mcp/officialmcp"
	"github.com/modelcontextprotocol/go-sdk/mcp"
)

type headerTransport struct {
	base    http.RoundTripper
	headers map[string]string
}

func (t *headerTransport) RoundTrip(req *http.Request) (*http.Response, error) {
	clone := req.Clone(req.Context())
	for k, v := range t.headers {
		clone.Header.Set(k, v)
	}
	return t.base.RoundTrip(clone)
}

func findTool(ctx context.Context, tools []tool.BaseTool, name string) (tool.InvokableTool, error) {
	for _, bt := range tools {
		info, err := bt.Info(ctx)
		if err == nil && info.Name == name {
			if inv, ok := bt.(tool.InvokableTool); ok {
				return inv, nil
			}
		}
	}
	return nil, fmt.Errorf("未找到工具 %q", name)
}

func main() {
	ctx := context.Background()
	headers := map[string]string{
		"X-Anysearch-Client": "mcp/1.0.0",
		"X-Anysearch-Agent":   "eino",
	}
	if key := os.Getenv("ANYSEARCH_API_KEY"); key != "" {
		headers["Authorization"] = "Bearer " + key
	}

	transport := &mcp.StreamableClientTransport{
		Endpoint:   "https://api.anysearch.com/mcp",
		HTTPClient: &http.Client{Transport: &headerTransport{base: http.DefaultTransport, headers: headers}},
	}
	session, err := mcp.NewClient(&mcp.Implementation{Name: "anysearch-eino", Version: "1.0.0"}, nil).Connect(ctx, transport, nil)
	if err != nil {
		log.Fatal(err)
	}
	defer session.Close()

	tools, err := omcp.GetTools(ctx, &omcp.Config{
		Cli:          session,
		ToolNameList: []string{"search", "get_sub_domains", "batch_search", "extract"},
	})
	if err != nil {
		log.Fatal(err)
	}

	searchTool, err := findTool(ctx, tools, "search")
	if err != nil {
		log.Fatal(err)
	}
	out, err := searchTool.InvokableRun(ctx, `{"query":"Model Context Protocol specification","max_results":3}`)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(out)
}
```

---

## 4. Eino + REST API (Go)

仅依赖 `github.com/cloudwego/eino` 与标准库 `net/http`，将 `POST /v1/search` 封装为 Eino `tool.InvokableTool`。

```bash
go mod init anysearch-eino-rest
go get github.com/cloudwego/eino@v0.6.1
```

```go
package main

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"io"
	"log"
	"net/http"
	"os"
	"time"

	"github.com/cloudwego/eino/components/tool"
	"github.com/cloudwego/eino/schema"
)

type restClient struct {
	apiKey string
	http   *http.Client
}

func (c *restClient) post(ctx context.Context, path string, payload any) ([]byte, error) {
	body, err := json.Marshal(payload)
	if err != nil {
		return nil, err
	}
	req, err := http.NewRequestWithContext(ctx, http.MethodPost, "https://api.anysearch.com"+path, bytes.NewReader(body))
	if err != nil {
		return nil, err
	}
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("X-Anysearch-Client", "sdk/1.0.0")
	req.Header.Set("X-Anysearch-Agent", "eino")
	if c.apiKey != "" {
		req.Header.Set("Authorization", "Bearer "+c.apiKey)
	}

	resp, err := c.http.Do(req)
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()

	data, err := io.ReadAll(resp.Body)
	if err != nil {
		return nil, err
	}
	// 非 2xx 保留 HTTP 状态码与 request_id 便于诊断排查
	if resp.StatusCode != http.StatusOK {
		return nil, fmt.Errorf("HTTP %d; request_id=%s", resp.StatusCode, resp.Header.Get("X-Request-ID"))
	}
	return data, nil
}

type searchTool struct{ rest *restClient }

var _ tool.InvokableTool = (*searchTool)(nil)

func (t *searchTool) Info(context.Context) (*schema.ToolInfo, error) {
	return &schema.ToolInfo{
		Name: "anysearch_search",
		Desc: "通过 AnySearch REST API 执行网页或垂直领域搜索",
		ParamsOneOf: schema.NewParamsOneOfByParams(map[string]*schema.ParameterInfo{
			"query":       {Type: schema.String, Desc: "单意图查询文本", Required: true},
			"max_results": {Type: schema.Integer, Desc: "返回结果条数 (1-10)", Required: false},
		}),
	}, nil
}

func (t *searchTool) InvokableRun(ctx context.Context, args string, _ ...tool.Option) (string, error) {
	var input struct {
		Query      string `json:"query"`
		MaxResults int    `json:"max_results"`
	}
	if err := json.Unmarshal([]byte(args), &input); err != nil {
		return "", err
	}
	if input.MaxResults == 0 {
		input.MaxResults = 5
	}
	data, err := t.rest.post(ctx, "/v1/search", map[string]any{
		"query":       input.Query,
		"max_results": input.MaxResults,
	})
	return string(data), err
}

func main() {
	ctx := context.Background()
	st := &searchTool{
		rest: &restClient{
			apiKey: os.Getenv("ANYSEARCH_API_KEY"),
			http:   &http.Client{Timeout: 30 * time.Second},
		},
	}
	out, err := st.InvokableRun(ctx, `{"query":"CloudWeGo Eino MCP tool integration","max_results":3}`)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(out)
}
```

---

## 接入要点与边界速查

- **匿名与鉴权**：未设置 `ANYSEARCH_API_KEY` 时省略 `Authorization` 即可走匿名试用；无效或过期 Key 会返回 HTTP `401`/`403`，不会静默回退至匿名模式。
- **批量并行检索**：`batch_search`（单次 1–5 条并行且单项失败隔离）为 MCP 专属工具；REST API 无 `/v1/batch_search` 端点，多查询请在客户端并发调用 `/v1/search`。
- **垂直与代码检索**：调用垂直检索前，请先通过 MCP `get_sub_domains` 或 REST `GET /v1/sub-domains?domain=code` 获取当前合法的子域（如 `code.doc`、`code.qa`、`code.snippet`）及参数定义。
- **提取范围与错误码**：`/v1/extract`（及 MCP `extract`）具体支持的文件格式与输出上限以官网 [Extract 接口文档](https://www.anysearch.com/docs/api-endpoints/v1-extract) 为准。遇到 HTTP `402`（额度耗尽）时记录状态码与 `request_id` 并停止盲目重试（额度规则见 [Pricing](https://www.anysearch.com/pricing)）；遇到 HTTP `429` 请遵循 `Retry-After` 等待后重试。

## 相关文档

- **MCP 接入文档**：[https://www.anysearch.com/docs/mcp-install](https://www.anysearch.com/docs/mcp-install)
- **REST API 接口参考**：[https://www.anysearch.com/docs/api-endpoints](https://www.anysearch.com/docs/api-endpoints)
- **开源生态集成页**：[https://www.anysearch.com/docs/open-source-integrations](https://www.anysearch.com/docs/open-source-integrations)
- **控制台 API Keys**：[https://www.anysearch.com/console/api-keys](https://www.anysearch.com/console/api-keys)
