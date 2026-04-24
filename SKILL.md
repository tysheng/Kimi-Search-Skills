---
name: kimi-web-search
description: >
  Kimi Web Search API 使用指南和 MCP 服务器构建规范。
  当用户提到 Kimi 搜索、网页获取、web search、fetch URL、
  构建搜索 MCP 服务器、或者需要了解 Kimi 搜索 API 的调用方式时，
  必须使用此 skill。
  适用于：集成 Kimi 搜索能力到项目、构建 MCP 搜索工具、
  实现网页内容获取、批量搜索/获取操作。
---

# Kimi Web Search 技术规范

## 概述

Kimi 提供两个核心 API：
- **Search API**: 互联网搜索，返回标题、URL、摘要，可选完整内容
- **Fetch API**: 网页内容获取，返回 Markdown 格式文本

两个 API 共享同一套认证机制，适合构建 MCP (Model Context Protocol) 搜索服务器。

## API 认证

### 获取 API Key

API Key 来自 **KimiCode**（不是 Kimi 开放平台的 Key）。

### 配置方式

在 skill 同目录下创建 `config.json`：

```json
{
  "api_key": "sk-kimi-your-api-key-here",
  "search_url": "https://api.kimi.com/coding/v1/search",
  "fetch_url": "https://api.kimi.com/coding/v1/fetch",
  "timeout_seconds": 30,
  "user_agent": "KimiSearchMCP/1.0"
}
```

> 文件位置：`~/.claude/skills/kimi-web-search/config.json`

在代码中读取：

```typescript
import { readFileSync } from "fs";
import { join, dirname } from "path";
import { fileURLToPath } from "url";

const __dirname = dirname(fileURLToPath(import.meta.url));
const configPath = join(__dirname, "config.json");
const config = JSON.parse(readFileSync(configPath, "utf-8"));

const apiKey = config.api_key;
const searchUrl = config.search_url;
const fetchUrl = config.fetch_url;
```

### 请求头格式

所有请求需要以下请求头：

```
Authorization: Bearer ${apiKey}
Content-Type: application/json
User-Agent: ${config.user_agent}
X-Msh-Tool-Call-Id: ${unique_call_id}
```

> 安全提示：切勿将 `config.json` 提交到代码仓库。如需分享 skill，请先删除其中的 API key。

## Search API

### 端点

```
POST https://api.kimi.com/coding/v1/search
```

### 请求体

```json
{
  "text_query": "搜索关键词",
  "limit": 10,
  "enable_page_crawling": false,
  "timeout_seconds": 30
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `text_query` | string | 搜索关键词，必需 |
| `limit` | integer | 返回数量，1-20，默认 10 |
| `enable_page_crawling` | boolean | 是否获取页面完整内容，默认 false |
| `timeout_seconds` | integer | 超时时间，默认 30 |

### 响应格式

```json
{
  "search_results": [
    {
      "site_name": "网站名称",
      "title": "文章标题",
      "url": "https://example.com/article",
      "snippet": "内容摘要...",
      "content": "完整内容（当 enable_page_crawling=true 时）",
      "date": "2024-01-15",
      "icon": "https://example.com/favicon.ico",
      "mime": "text/html"
    }
  ]
}
```

### 响应字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `site_name` | string | 网站名称 |
| `title` | string | 文章标题 |
| `url` | string | 网页链接 |
| `snippet` | string | 内容摘要 |
| `content` | string | 完整内容（可选，可能为空） |
| `date` | string | 发布日期 |
| `icon` | string | 网站图标 URL |
| `mime` | string | MIME 类型 |

### TypeScript 类型定义

```typescript
export interface SearchResult {
  site_name: string;
  title: string;
  url: string;
  snippet: string;
  content: string;
  date: string;
  icon: string;
  mime: string;
}

export interface SearchParams {
  query: string;
  limit?: number;
  include_content?: boolean;
}
```

## Fetch API

### 端点

```
POST https://api.kimi.com/coding/v1/fetch
```

### 请求头

```
Accept: text/markdown
```

### 请求体

```json
{
  "url": "https://example.com/page"
}
```

### 响应

直接返回网页内容的 Markdown 格式文本。

## 回退策略：直接 HTTP GET

当 Kimi Fetch 服务不可用时，回退到直接 HTTP 获取：

1. 发送 HTTP GET 请求，使用标准浏览器 User-Agent
2. 检查 Content-Type：纯文本/ Markdown 直接返回
3. HTML 内容需要提取有意义文本

### HTML 文本提取算法

```typescript
function extractMeaningfulText(html: string): string {
  // 1. 移除脚本、样式、noscript 和注释
  const stripped = html
    .replaceAll(/<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>/gis, " ")
    .replaceAll(/<style\b[^<]*(?:(?!<\/style>)<[^<]*)*<\/style>/gis, " ")
    .replaceAll(/<noscript\b[^<]*(?:(?!<\/noscript>)<[^<]*)*<\/noscript>/gis, " ")
    .replaceAll(/<!--([\s\S]*?)-->/g, " ")
    // 2. 块级标签转换行
    .replaceAll(/<\/?(h[1-6]|p|div|article|section|li|tr|td|th|ul|ol|br)\b[^>]*>/gi, "\n")
    // 3. 移除其他所有标签
    .replaceAll(/<[^>]+>/g, " ");

  // 4. 解码 HTML 实体并规范化空白
  return stripped
    .replaceAll(/&nbsp;/g, " ")
    .replaceAll(/&amp;/g, "&")
    .replaceAll(/&lt;/g, "<")
    .replaceAll(/&gt;/g, ">")
    .replaceAll(/&quot;/g, '"')
    .replaceAll(/&#39;/g, "'")
    .replaceAll(/&#(\d+);/g, (_, code) => String.fromCodePoint(Number(code)))
    .replaceAll(/&#x([\da-fA-F]+);/g, (_, code) => String.fromCodePoint(Number.parseInt(code, 16)))
    .replaceAll(/\r\n?/g, "\n")
    .replaceAll(/\t/g, " ")
    .replaceAll(/[  ]+/g, " ")
    .replaceAll(/\n{3,}/g, "\n\n")
    .trim();
}
```

## 批量操作模式

### 设计原则

- **串行执行**：避免并发连接问题
- **数量限制**：最多 5 个查询/URL
- **独立标识**：每个子请求有独立的 `toolCallId`（加后缀 `_batch_${index}` 或 `_fetch_${index}`）
- **结果合并**：所有结果合并为单个 Markdown 输出，用分隔线区分

### 批量搜索实现

```typescript
async function executeBatchSearch(
  queries: Array<{ query: string; limit?: number; include_content?: boolean }>,
  baseCtx: SearchContext
): Promise<string> {
  const limitedQueries = queries.slice(0, 5);
  const results = [];

  for (let i = 0; i < limitedQueries.length; i++) {
    const ctx = {
      ...baseCtx,
      toolCallId: `${baseCtx.toolCallId}_batch_${i}`,
    };
    const result = await executeSearch({
      query: limitedQueries[i].query,
      limit: limitedQueries[i].limit ?? 5,
      include_content: limitedQueries[i].include_content ?? false,
    }, ctx);
    results.push({ query: limitedQueries[i].query, result });
  }

  // 合并为 Markdown 格式输出
  return formatBatchResults(results);
}
```

### 批量获取实现

```typescript
async function executeBatchFetch(
  urls: Array<{ url: string }>,
  baseCtx: FetchContext
): Promise<string> {
  const limitedUrls = urls.slice(0, 5);
  const results = [];

  for (let i = 0; i < limitedUrls.length; i++) {
    const ctx = {
      ...baseCtx,
      toolCallId: `${baseCtx.toolCallId}_fetch_${i}`,
    };
    const result = await executeFetch({ url: limitedUrls[i].url }, ctx);
    results.push({ url: limitedUrls[i].url, result });
  }

  return formatBatchResults(results);
}
```

## 错误处理策略

### 错误分级

| 错误类型 | 场景 | 处理方式 |
|----------|------|----------|
| 配置错误 | 未设置 API Key、baseUrl 为空 | 返回明确配置指引 |
| HTTP 错误 | 状态码非 200 | 返回状态码 + 服务不可用提示 |
| 解析错误 | 响应格式不符合预期 | 返回具体解析失败原因 |
| 网络错误 | 请求超时、连接失败 | 返回网络错误详情 |
| 回退错误 | 直接 HTTP GET 也失败 | 返回最终失败原因 |

### 超时控制

```typescript
const controller = new AbortController();
const timeout = setTimeout(() => controller.abort(), timeoutMs);

try {
  const response = await fetch(url, {
    signal: controller.signal,
    // ... other options
  });
  // ...
} finally {
  clearTimeout(timeout);
}
```

## MCP 服务器构建规范

### 工具定义

一个完整的 Kimi Search MCP 服务器应提供 4 个工具：

1. **`kimi_search`** - 单关键词搜索
2. **`kimi_fetch`** - 获取单个网页
3. **`kimi_batch_search`** - 批量多关键词搜索（最多 5 个）
4. **`kimi_batch_fetch`** - 批量获取多个网页（最多 5 个）

### 工具 Schema 设计要点

- `additionalProperties: false` - 禁止额外属性
- 明确的 `description` - 让 LLM 理解何时使用该工具
- 合理的默认值 - 如 `limit` 默认 10，`include_content` 默认 false
- 批量工具的 `queries`/`urls` 数组限制 `maxItems: 5`

### 上下文构建

```typescript
interface SearchContext {
  toolCallId: string;
  userAgent: string;
  config: {
    baseUrl: string;
    apiKey: string;
    timeoutSeconds: number;
    customHeaders?: Record<string, string>;
  };
}

interface FetchContext {
  toolCallId: string;
  userAgent: string;
  service?: {
    baseUrl: string;
    apiKey: string;
    customHeaders?: Record<string, string>;
  };
}
```

### 平台标识头

可选的平台标识请求头（用于统计和追踪）：

```
X-Msh-Platform: kimi_cli
X-Msh-Version: 1.0.0
X-Msh-Device-Name: kimi-search-mcp
X-Msh-Device-Model: kimi-search-mcp
X-Msh-Os-Version: darwin
X-Msh-Device-Id: kimi-search-mcp
```

## 完整调用示例

### 搜索请求

```bash
curl -X POST https://api.kimi.com/coding/v1/search \
  -H "Authorization: Bearer sk-kimi-xxx" \
  -H "Content-Type: application/json" \
  -H "User-Agent: MyApp/1.0" \
  -H "X-Msh-Tool-Call-Id: search_001" \
  -d '{
    "text_query": "MCP protocol introduction",
    "limit": 5,
    "enable_page_crawling": false,
    "timeout_seconds": 30
  }'
```

### 获取请求

```bash
curl -X POST https://api.kimi.com/coding/v1/fetch \
  -H "Authorization: Bearer sk-kimi-xxx" \
  -H "Content-Type: application/json" \
  -H "Accept: text/markdown" \
  -H "User-Agent: MyApp/1.0" \
  -H "X-Msh-Tool-Call-Id: fetch_001" \
  -d '{
    "url": "https://modelcontextprotocol.io"
  }'
```

## 输出格式化规范

### 搜索结果格式化

每个结果格式化为：

```
Title: {title}
Date: {date}
URL: {url}
Summary: {snippet}

{content}
```

多个结果之间用 `---\n\n` 分隔。

### 批量结果格式化

```markdown
# 批量搜索结果 ({n} 个查询)

================================================================================
## 查询 1: "{query}"
================================================================================

{搜索结果}

================================================================================
## 查询 2: "{query}"
================================================================================

{搜索结果}
```

## 最佳实践

1. **优先使用 Kimi Fetch**：比自己解析 HTML 更准确，返回 Markdown 格式
2. **合理设置 limit**：默认 10，批量搜索时建议每个查询 5 条
3. **谨慎使用 include_content**：会消耗更多 token，只在需要详细内容时启用
4. **串行执行批量操作**：避免并发连接问题，保持稳定性
5. **始终实现回退**：Fetch 服务失败时回退到直接 HTTP GET
6. **完整的错误信息**：返回用户友好的错误提示，包含可能的原因和解决方案
7. **超时控制**：使用 AbortController，防止请求挂起
8. **环境变量配置**：API Key 通过 `KIMI_CODE_API_KEY` 环境变量传入
