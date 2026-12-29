# LangChain (Python) & Eino (Go) Integration Guide

> English | [简体中文](./langchain-and-eino_zh.md)

Self-contained, copy-paste-runnable patterns for integrating **AnySearch** into **LangChain / LangGraph (Python)** and **CloudWeGo Eino (Go)** agents via either **Remote Streamable HTTP MCP** or the **Direct REST API**.

> **Keyless trial out of the box**: Leave `ANYSEARCH_API_KEY` unset to test immediately with per-IP anonymous access, or set a real API key from the [AnySearch Console](https://www.anysearch.com/console/api-keys) for higher quotas and concurrency (see [Pricing](https://www.anysearch.com/pricing)). Never leave a literal `"YOUR_KEY"` placeholder, which returns HTTP `401`.

## Choose an Integration Path

| Requirement | Recommended Path | Jump to Example |
| --- | --- | --- |
| Automatic tool discovery (`search`, `get_sub_domains`, `batch_search`, `extract`) & server-side parallel batching | **Remote MCP** (`https://api.anysearch.com/mcp`) | [1. LangChain + MCP](#1-langchain--remote-mcp-python) · [3. Eino + MCP](#3-eino--remote-mcp-go) |
| Custom HTTP timeouts/retries, explicit `X-Request-ID` logging, or deterministic vertical `tag` + `params` wrappers | **Direct REST API** (`https://api.anysearch.com/v1/*`) | [2. LangChain + REST](#2-langchain--rest-api-python) · [4. Eino + REST](#4-eino--rest-api-go) |

---

## 1. LangChain + Remote MCP (Python)

Connects directly to `https://api.anysearch.com/mcp` over `streamable_http` using the official `langchain-mcp-adapters` client (tested on Python 3.11+ with `langchain-core` and `langchain-mcp-adapters`).

```bash
pip install langchain-mcp-adapters langchain-core
# Optional if binding to a LangGraph ReAct agent:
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

    # Load all MCP tools asynchronously (search, get_sub_domains, batch_search, extract)
    tool_list = await client.get_tools()
    tools = {t.name: t for t in tool_list}
    print("Discovered MCP tools:", list(tools.keys()))

    # Direct tool call (Note: MCP tools in LangChain are async-only; always use ainvoke)
    result = await tools["search"].ainvoke(
        {"query": "Model Context Protocol Streamable HTTP specification", "max_results": 3}
    )
    print(result)

    # Optional: bind `tool_list` directly to a LangGraph agent
    # from langchain_openai import ChatOpenAI
    # from langgraph.prebuilt import create_react_agent
    # agent = create_react_agent(ChatOpenAI(model="gpt-4o"), tool_list)
    # resp = await agent.ainvoke({"messages": [("user", "Compare React and Vue state management docs")]})


if __name__ == "__main__":
    asyncio.run(main())
```

---

## 2. LangChain + REST API (Python)

Wraps `POST /v1/search` and `POST /v1/extract` as standard `@tool` functions with explicit timeout control and `X-Request-ID` diagnostic logging.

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
    """Search the web or vertical domains (e.g. tag='code.doc', params={'library': 'fastapi/fastapi'})."""
    body: Dict[str, Any] = {"query": query, "max_results": max_results}
    if tag:
        body["tag"] = tag
    if params:
        body["params"] = params
    return _post("/v1/search", body, timeout=30)


@tool
def anysearch_extract(url: str) -> Dict[str, Any]:
    """Extract clean readable Markdown/text from a public HTTP(S) webpage or supported document URL."""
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
    print("request_id:", out.get("request_id"), "results:", len(out.get("data", {}).get("results", [])))
```

---

## 3. Eino + Remote MCP (Go)

Connects CloudWeGo **Eino** to `https://api.anysearch.com/mcp` via `mcp.StreamableClientTransport` and `officialmcp.GetTools` (tested on Go 1.24+ with `eino v0.6.1`, `officialmcp v0.1.0`, and `modelcontextprotocol/go-sdk v1.0.0`).

> **Go 1.24 version note**: `officialmcp v0.1.1` requires Go ≥ 1.25. On Go 1.24, pin `github.com/cloudwego/eino-ext/components/tool/mcp/officialmcp@v0.1.0` and set `GOTOOLCHAIN=local`.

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
	return nil, fmt.Errorf("tool %q not found", name)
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

Encapsulates `POST /v1/search` directly as an Eino `tool.InvokableTool` using only `github.com/cloudwego/eino` and Go's standard `net/http`.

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
	// Retain HTTP status and request_id on non-2xx responses for diagnostics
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
		Desc: "Search the web or vertical domains via AnySearch REST API",
		ParamsOneOf: schema.NewParamsOneOfByParams(map[string]*schema.ParameterInfo{
			"query":       {Type: schema.String, Desc: "Single-intent search query", Required: true},
			"max_results": {Type: schema.Integer, Desc: "Number of results (1-10)", Required: false},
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

## Integration Checklist & Edge Cases

- **Keyless vs. Authenticated**: Omit `Authorization` when `ANYSEARCH_API_KEY` is unset to use keyless anonymous access; invalid or expired keys return HTTP `401`/`403` without silent fallback.
- **Parallel Batching**: `batch_search` (1–5 parallel queries with isolated item failures) is exposed on the MCP server. There is no `/v1/batch_search` REST endpoint; run concurrent `/v1/search` requests client-side when using REST.
- **Vertical & Code Search**: Call `get_sub_domains` (MCP) or `GET /v1/sub-domains?domain=code` (REST) before vertical searches to discover valid tags (`code.doc`, `code.qa`, `code.snippet`) and structured parameters.
- **Extraction & Quota Errors**: Supported formats and output limits for `/v1/extract` (and MCP `extract`) are documented in the [Extract API Reference](https://www.anysearch.com/docs/api-endpoints/v1-extract). On HTTP `402` (quota exhausted), log the status and `request_id` and stop retrying (see [Pricing & Quotas](https://www.anysearch.com/pricing)); on HTTP `429`, respect `Retry-After`.

## Related Links

- **MCP Setup Guide**: [https://www.anysearch.com/docs/mcp-install](https://www.anysearch.com/docs/mcp-install)
- **REST API Reference**: [https://www.anysearch.com/docs/api-endpoints](https://www.anysearch.com/docs/api-endpoints)
- **Open-Source Integrations**: [https://www.anysearch.com/docs/open-source-integrations](https://www.anysearch.com/docs/open-source-integrations)
- **Console API Keys**: [https://www.anysearch.com/console/api-keys](https://www.anysearch.com/console/api-keys)
