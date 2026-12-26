# 面向 AI 就绪型 Web 内容交付的 MCP 与 OLAMIP 协议架构集成

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

## 1. 引言

现代 AI 系统受益于结构化、机器可读的内容交付，而不是仅仅依赖盲目抓取（blind crawling）、启发式爬取（heuristic scraping）或临时性的 HTML 解析。在此架构中，**OLAMIP** 与 **MCP** 协同工作，提供更具确定性的内容管道。

* **OLAMIP / OLAMIP-DELTA：** 网站内容的语义化、层次化表示，以及增量更新机制。
* **MCP（Model Context Protocol，模型上下文协议）：** 一种通过结构化接口向 AI 客户端公开工具、资源和提示词（prompts）的标准化协议。

两者共同支持一个高信噪比的处理管道：

`Website → OLAMIP → OLAMIP-DELTA → MCP tools/resources → AI agents / RAG pipelines`

本指南描述了如何以符合 OLAMIP 语义以及 MCP 作为集成协议的当前角色的方式来实现该架构。

---

## 2. OLAMIP：语义快照层（The Semantic Snapshot Layer）

OLAMIP（`olamip.json`）是网站内容结构和元数据的权威、机器可解释表示。它旨在提供一个稳定的语义层，供 AI 系统用于数据摄取（ingestion）、导航和事实锚定（grounding）。

### 2.1 文件发现（Discovery）

发布者应使用双重发现信号公开 OLAMIP：

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

这些信号使爬虫、验证器和 AI 系统能够一致地发现该文件。

### 2.2 核心文件结构

OLAMIP 文件是一个有效的 UTF-8 JSON 文档，包含以下内容：

* `protocol`：必须为 `"OLAMIP"`。
* `version`：协议版本，例如 `"1.0.0"`。
* `identity`：站点或组织身份。
* `content`：概述、章节、子章节和条目。
* `metadata`：文件级元数据，如语言和更新日期。

### 2.3 身份对象（`identity`）

`identity` 对象定义了 OLAMIP 文件所代表的网站或组织。

* `name`：必填。
* `type`：必填。
* `canonical_description`：必填。
* `canonical_context`：必填。
* `temporal_scope`：可选。
* `tags`：可选。

#### 2.3.1 规范上下文对象（`canonical_context`）

`canonical_context` 对象定义了网站的主题、编辑目的、权威级别、目标受众和内容排除项，以帮助大语言模型（LLMs）解释其总体范围和可信度。

`canonical_context` 对象包含：

* `statement`：必填。
* `epistemic_status`：必填。
* `intended_audience`：必填。
* `exclusions`：必填。

### 2.4 内容对象（`content`）

`content` 对象包含：

* `overview`
* `sections`
* 嵌套的 `subsections`
* 叶子条目（leaf `entries`）

这支持多级层次结构。

### 2.5 章节对象（`Section`）

章节代表内容的主要分组，例如博客分类、文档分类、产品集合或项目组。

**必填字段：**

* `title`
* `summary`
* `url`
* `section_type`
* `entries`

**可选字段：**

* `policy`
* `tags`
* `priority`
* `published`
* `subsections`
* `language`

**允许的 `section_type` 值包括：**

* `blog_category`
* `news_section`
* `product_collection`
* `doc_category`
* `research_category`
* `project_group`
* `content_section`

### 2.6 条目对象（`Entry`）

条目是 OLAMIP 中最小的内容单元。

**必填字段：**

* `title`
* `summary`
* `url`
* `content_type`

**可选字段：**

* `policy`
* `tags`
* `temporal_scope`
* `priority`
* `published`
* `language`
* `metadata`

**允许的 `content_type` 值包括：**

* `page`
* `landing_page`
* `legal_page`
* `blog_article`
* `news_article`
* `product`
* `service`
* `doc_page`
* `research_paper`
* `dataset`
* `project`
* `media_item`
* `resource`

### 2.7 URL 规则

`url` 字段是每个章节或条目的规范标识符（canonical identifier）。

* 必须是绝对路径。
* 必须保持稳定。
* 必须用于去重和检索。
* 应映射到内容的真实位置。

### 2.8 策略继承（`policy`）

`policy` 字段控制 AI 系统是否可以摄取（ingest）某个章节、子章节或条目。

* **有效值：** `allow`、`forbid`
* **默认行为：** 如果在祖先链的任何位置都未设置策略，则有效策略为 `allow`。
* 策略通过层次结构向下继承。
* `forbid` 是对摄取的严格禁止。
* `allow` 允许摄取所代表的节点。

### 2.9 数组与多值字段

任何包含多个值的字段都必须表示为 JSON 数组。

**示例包括：**

* `tags`
* `metadata` 中的自定义列表

**数组规则：**

* 使用方括号（`[]`）。
* 使用逗号分隔的值。
* 每个元素必须是独立的字符串。
* 当顺序具有语义含义时，应保留顺序。

### 2.10 元数据对象（`metadata`）

文件级的 `metadata` 对象可以存储如下属性：

* `last_updated`
* `language`
* `source_url`
* `copyright`

**示例：**

```json
{
  "metadata": {
    "last_updated": "2026-01-21",
    "language": "en",
    "source_url": "https://www.yourwebsite.com/",
    "copyright": "© year Copyright Holder"
  }
}
```

### 2.11 多语言支持

可以在文件、章节或条目级别定义语言。

请使用 **BCP-47** 代码，例如：

* `en`
* `es`
* `fr`
* `de`
* `pt-BR`
* `zh-CN`
* `ar`

**指南：**

* 除非概念是全球标准化的，否则标签应与条目的语言相匹配。
* 避免在单个标签中混合使用多种语言。
* 使用语言元数据来提高检索、翻译和跨语言推理能力。

### 2.12 标签（`tags`）

标签提供紧凑的语义信号，帮助 AI 系统对相关内容进行聚类、消除相似主题的歧义，并提高检索准确性。

**规则：**

* 小写（Lowercase）。
* 单一词元（Single-token）格式。
* 仅限 ASCII 字符。
* 多词概念允许使用连字符（`-`）。
* 不允许空格。
* 除连字符外不允许标点符号。
* 不允许 `camelCase`。
* 不允许 `snake_case`。

**最佳实践：**

* 每个条目通常使用 3–7 个标签。
* 优先选择稳定、特定于领域的概念。
* 避免重复层次结构信息。
* 避免过度打标签。
* 将标签视为元数据，而不是营销关键词。

**反模式（Anti-patterns）：**

* 空格。
* 下划线（`_`）。
* 驼峰命名（CamelCase）。
* 无分隔符拼接（Concatenation）。
* 过多标签。
* 重复标题的标签。
* 彼此重复的标签。

### 2.13 优先级（`priority`）

`priority` 字段是一个分类重要性信号。

**允许的值：**

* `high`
* `medium`
* `low`

**指导：**

* `high` 用于旗舰或任务关键型内容。
* `medium` 作为大多数内容的默认值。
* `low` 用于小众、过时或遗留内容。
* 保持 `high` 的稀缺性，以使该信号保持意义。

### 2.14 验证规则

OLAMIP 文件必须是有效的 JSON，并遵循严格的结构规则。

* 必填字段必须存在。
* URL 必须是规范的绝对 URL。
* 摘要应保持简洁，理想情况下少于 500 个字符。
* 子章节必须遵循 `Section` 模式（schema）。
* 为了向前兼容，解析器可以忽略未知字段，而发布者则应根据最新的模式进行验证。

### 2.15 语义对齐

OLAMIP 对 `schema.org` 和 JSON-LD 起到补充作用。

* `schema.org` 描述了页面*是什么*。
* OLAMIP 解释了它*为什么*重要以及 LLM 应该*如何*解释它。
* 两者结合使用可为 AI 系统提供更强大的结构化数据层。

---

## 3. OLAMIP-DELTA：增量更新层（The Incremental Update Layer）

OLAMIP-DELTA（`olamip-delta.json`）是一个可选的配套文件，仅包含自上次刷新以来的更改。它允许 AI 系统在不重新处理完整 OLAMIP 快照的情况下更新其索引。

### 3.1 Delta 的目的

Delta 文件帮助 AI 系统与网站的实时变更保持同步，例如：

* 新页面。
* 修订页面。
* 已下线/已退休页面。
* 新章节或子章节。
* 结构层次变化。

### 3.2 Delta 操作

**支持的操作：**

* `added`
* `updated`
* `removed`

**规则：**

* `added` 项目是受影响类型的完整 OLAMIP 对象。
* `updated` 项目可以是部分的或完整的。
* `removed` 项目仅包含 `url`。
* `url` 必须是规范且绝对的。
* 在同一个 delta 对象中，任何 URL 都不应出现超过一次。

### 3.3 Delta 结构

统一的 delta 对象应包含所有三个数组，即使它们为空：

```json
{
  "date": "2026-03-02",
  "added": [],
  "updated": [],
  "removed": []
}
```

### 3.4 文件级规则

对于 OLAMIP-DELTA 文件：

* `protocol` 必须为 `"OLAMIP-DELTA"`。
* `version` 必须遵循文档化的版本控制方案。
* `window_days`（如果存在）必须是正整数。
* `deltas` 必须非空。
* 每个 delta 对象必须包含 ISO 8601 格式的日期。
* Delta 对象应按日期升序排列。

### 3.5 滚动窗口（Rolling window）

滚动窗口会将最近的更改保留一段定义的时间，通常为 7–30 天。

**为什么这很有用：**

* 它降低了错过更新的风险。
* 它使延迟摄取更加安全。
* 它防止 delta 文件无限增长。

**典型指导：**

* 每日更新：7 天。
* 每周更新：14–30 天。
* 每月更新：30–60 天。
* 高容量网站：至少 30 天。

### 3.6 版本化 Delta 文件

版本化 delta 每个文件存储一天的数据，而不是使用滚动窗口。

**示例：**

* `olamip-delta-2026-03-01.json`
* `olamip-delta-2026-03-02.json`
* `olamip-delta-2026-03-03.json`

这种方式非常适合：

* 新闻网站。
* 大型目录。
* 频繁更新的文档。

### 3.7 发现（Discovery）

在 OLAMIP 模型中，首先通过标准发现标签发现 `olamip.json`，而 `olamip-delta.json` 可以在同一目录中或通过约定的命名规范找到。

一种安全的实现方法是：

1. 首先发现 `olamip.json`。
2. 检查同一目录中是否存在 delta 文件。
3. 根据网站选择的打包策略应用滚动或版本化 delta。

### 3.8 与基础快照的关系

* `olamip.json` 是权威的完整快照。
* `olamip-delta.json` 是增量变更日志。
* Delta 不是完整快照的替代品。

### 3.9 章节与子章节 Delta

Delta 协议既适用于条目，也适用于章节和子章节。

**示例：**

* `added` 用于新章节或子章节。
* `updated` 用于重命名或修订的章节或子章节。
* `removed` 用于已下线的章节或子章节。

**对于章节级添加：**

* 包含完整的章节对象。
* 使用规范的绝对 URL。
* 使用正确的 `section_type`。

**对于更新：**

* 包含 `url`。
* 仅包含更改的字段，或包含完整对象。

**对于移除：**

* 仅包含 `url`。

### 3.10 最佳实践

* 将 delta 生成与 CMS 或部署事件绑定。
* 每当内容发生更改时更新 delta。
* 保持时间戳准确。
* 维护最新的完整 `olamip.json`。
* 使用稳定的规范 URL。

---

## 4. MCP：智能体集成层（The Agent Integration Layer）

MCP 是一种用于向 AI 客户端公开工具、资源和提示词（prompts）的标准化协议。它的范围比单纯的数据检索更广，但仍应将其描述为集成协议，而不是通用智能体运行时（agent runtime）。

MCP 通常支持：

* 能力发现（Capability discovery）。
* 结构化工具模式（schema）。
* 结构化输出。
* 传输级请求/响应交互。
* 在适用情况下，传输层支持的流式传输（streaming）或进度更新。
* 与工具并列的资源和提示词。

近期的 MCP 资料也指出在 `2026-07-28` 修订版中呈现出更无状态（stateless）的方向，从协议核心中移除了会话（sessions）和初始化（initialization）。

---

## 5. 面向 OLAMIP 的 MCP 工具架构

### 5.1 推荐工具集

| 工具 | 用途 |
| :--- | :--- |
| `get_olamip_snapshot` | 检索完整快照或受支持的部分快照。 |
| `get_partial_snapshot` | 检索特定章节、条目或元数据。 |
| `get_olamip_delta` | 检索最新的 delta 文件。 |
| `get_delta_since` | 检索自给定时间戳以来的更新。 |
| `list_sections` | 枚举 OLAMIP 层次结构。 |
| `get_entry` | 通过规范 URL 检索条目。 |
| `resolve_url` | 获取 HTML 或规范文档以进行事实锚定（grounding）。 |
| `get_metadata_only` | 返回轻量级摄取元数据。 |
| `subscribe_deltas` | 服务器实现的可选自定义更新工作流。 |

### 5.2 工具模式（Schema）要求

每个工具都应定义：

* 输入模式（Input schema）。
* 输出模式（Output schema）。
* 错误模式（Error schema）。
* 模式版本（Schema version）。
* 流式传输支持（如适用）。

### 5.3 能力发现

将 MCP 的能力处理描述为发现与功能选择。

客户端可能会询问服务器是否支持：

* 流式传输或进度通知。
* 部分快照检索。
* 按时间戳检索 delta。
* 特定的模式版本。

服务器应仅公开其实际支持的能力。

---

## 6. 为 OLAMIP 实现 MCP 服务器

### 6.1 实现生命周期

1. 定义工具。
2. 实现处理程序（handlers）。
3. 声明模式和支持的能力。
4. 在服务器上注册工具。
5. 部署 MCP 服务器。
6. 允许客户端连接。
7. 允许客户端发现能力。
8. 公开工具供使用。

### 6.2 处理程序（Handler）职责

每个处理程序应：

* 验证输入。
* 返回经模式验证的输出。
* 提供结构化错误。
* 遵守支持的能力标志。
* 在请求时支持部分检索。
* 仅在传输层和服务器实现允许的情况下支持流式传输。

### 6.3 部署选项

可能的部署目标：

* 云虚拟机（Cloud VM）。
* 容器化微服务。
* CMS 后端。
* 企业网络服务。
* 边缘侧集成（Edge-side integration）。

只要客户端能够访问服务器且所选传输方式受支持，就可以发现并使用这些工具。

---

## 7. AI 系统如何使用 MCP + OLAMIP

### 7.1 初始同步

1. 客户端发现支持的能力。
2. 它检索完整或部分的 OLAMIP 快照。
3. 它构建本地语义索引。
4. 它缓存快照以备后用。

### 7.2 增量同步

1. 如果支持，客户端会检索自上次已知时间戳以来的 delta。
2. 或者它轮询最新的 delta 文件。
3. 它按时间顺序应用更新。

### 7.3 内容检索

1. 当需要更深层的事实锚定（grounding）时，客户端通过 `resolve_url` 获取完整 HTML 或规范内容。
2. 如果服务器公开了该选项，它可能仅请求部分内容。
3. 然后它对内容进行向量化嵌入（embed）、摘要或索引。

### 7.4 RAG 集成

* OLAMIP 摘要为嵌入和检索管道提供输入。
* 规范 URL 提供事实锚定（grounding）。
* 标签和优先级有助于排序（ranking）。
* 策略指导哪些内容应该或不应该被摄取。

### 7.5 持续更新

* Delta 文件帮助系统保持同步。
* 通常可以减少重复处理。
* 缓存和新鲜度检查可以降低带宽和计算资源消耗。

---

## 8. 网站管理员最佳实践

### 8.1 OLAMIP 质量

* 维护干净、经过验证的 JSON。
* 保持摘要简洁。
* 一致地使用规范 URL。
* 规范化标签。
* 使用 BCP-47 语言代码。

### 8.2 Delta 管理

* 自动化生成 delta。
* 如有需要，支持按时间戳检索 delta。
* 如果看重操作简便性，请使用滚动窗口。
* 保持移除规则具有确定性。

### 8.3 MCP 服务器最佳实践

* 使用描述性的工具名称。
* 明确声明模式版本。
* 返回结构化错误。
* 仅在有用且受支持的情况下支持流式传输。
* 当涉及大量内容集时，提供部分快照端点。
* 针对客户端缓存和新鲜度验证进行设计。

### 8.4 性能

* 在适当时使用 ETag 或时间戳。
* 压缩大型响应。
* 如果传输层和服务器支持，对大型传输进行流式处理。
* 尽可能优先使用增量更新，而不是重复的完整传输。

---

## 9. 架构优势

* **无盲目抓取：** 合规的智能体可以使用结构化接口，而不是启发式发现。
* **无启发式爬取：** OLAMIP 摘要直接提供语义。
* **减少歧义：** 规范 URL 和策略减少了理解错误。
* **降低幻觉风险：** 条目在被视为权威信息之前，必须先存在于结构化源中。
* **可选的深度锚定：** 需要时仍可获取完整的 HTML。
* **确定性摄取：** AI 系统接收的是可预测、经过验证的数据。

---

## 10. 结论

MCP 和 OLAMIP 可以构成 AI 就绪型 Web 架构的基础：

* **OLAMIP** 提供语义结构。
* **OLAMIP-DELTA** 提供增量更新。
* **MCP** 为工具、资源、发现和结构化访问提供标准化接口。

与单纯的盲目抓取相比，它们共同帮助 AI 系统以更高的可靠性和更少的歧义来理解、索引和检索内容。它们并不能消除对验证、刷新逻辑或回退抓取的需求，但提供了一个更加可控的数据摄取模型。