# Kimi Search Skills

基于 Kimi Web Search API 构建的搜索能力工具集，支持互联网搜索、网页内容获取及批量操作。

## 快速开始

### 1. 配置 API Key

**使用前必须替换 `config.json` 中的 `api_key`。**

编辑项目根目录下的 `config.json`：

```json
{
  "api_key": "sk-kimi-your-api-key-here",
  "search_url": "https://api.kimi.com/coding/v1/search",
  "fetch_url": "https://api.kimi.com/coding/v1/fetch",
  "timeout_seconds": 30,
  "user_agent": "KimiSearchMCP/1.0"
}
```

> API Key 来自 **KimiCode**，不是 Kimi 开放平台的 Key。

### 2. 核心能力

| 功能 | 说明 |
|------|------|
| **Search** | 互联网搜索，返回标题、URL、摘要，可选完整内容 |
| **Fetch** | 网页内容获取，返回 Markdown 格式文本 |
| **Batch Search** | 批量多关键词搜索（最多 5 个） |
| **Batch Fetch** | 批量获取多个网页（最多 5 个） |

### 3. 项目结构

```
.
├── config.json          # API 配置（需替换 api_key）
├── SKILL.md             # 完整技术规范文档
├── evals/
│   └── evals.json       # 评估配置
└── README.md            # 本文件
```

## 注意事项

- `config.json` 包含敏感信息，**请勿提交到代码仓库**。
- 批量操作采用串行执行，避免并发连接问题。
- Fetch 服务失败时会自动回退到直接 HTTP GET。

## 技术细节

完整 API 规范、TypeScript 类型定义、错误处理策略及 MCP 服务器构建规范，请参阅 [`SKILL.md`](SKILL.md)。
