# OLAMIP 概览

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

## 开放语言对齐机器可解释协议 (Open Language‑Aligned Machine‑Interpretable Protocol)

OLAMIP 是一项开放标准，使网站能够与 AI 系统进行清晰且有意识的沟通。它无需强迫大语言模型（LLM）从充满噪声的 HTML、CSS 和 JavaScript 中猜测含义，而是为网站最重要的内容提供清晰、结构化且机器可解释的表示形式。

本文档从宏观角度介绍了 OLAMIP 的目标、理念、文件格式和更新模型。

---

## 1. 为什么创建 OLAMIP

现代网站是为浏览器构建的，而不是为 AI 构建的。因此，LLM 往往难以处理：

* 布局繁重的 HTML
* 由 JavaScript 渲染的内容
* 导航菜单、广告和样板文本（boilerplate）
* 重复或不相关的页面

LLM *已经*在抓取您的网站，但它们经常会产生误解。OLAMIP 通过准确提供 AI 系统所需的内容来解决这一问题：

* 轻量级 JSON 文件（`/olamip.json`）
* 清晰、经人工策划的摘要
* 结构化元数据
* 规范 URL（Canonical URLs）
* 清晰的节（sections）、小节（subsections）和条目（entries）层级结构

通过采用 OLAMIP，您可以掌控 AI 理解和呈现您内容的方式。

---

## 2. 核心理念：对人类友好 + 对机器友好

OLAMIP 被设计为人类与 AI 之间的沟通桥梁。协议的每一部分都必须做到：

| 原则 | 对人类友好 | 对机器友好 |
| --- | --- | --- |
| 文件格式 | 易于编写和验证 | 严格、可预测的 JSON |
| 字段名称 | 直观且不言自明 | 小写、符合 Schema 规范 |
| 摘要 | 清晰、符合品牌调性的语言 | 简洁、基于事实、语义丰富 |
| 优先级系统 | 简单的标签（`"high"`、`"medium"`、`"low"`） | 可映射为排序权重 |
| 文档 | 通俗易懂的指南 | JSON Schema、验证器规则 |
| 工具 | 生成器、CMS 插件 | CLI 工具、解析器、测试套件 |

* **对人类而言：** 无需深厚的技术专业知识即可轻松采用 OLAMIP。
* **对机器而言：** OLAMIP 必须是结构化、可预测且无歧义的。

---

## 3. OLAMIP 文件（`/olamip.json`）

OLAMIP 文件是一个托管在以下地址的结构化 JSON 文档：

`https://yourdomain.com/olamip.json`

它包含：

* `protocol` — 必须为 `"OLAMIP"`
* `version` — 协议版本
* `identity` — 您的身份信息
* `content` — 网站的结构化层级
* `metadata` — 语言、最后更新时间及其他全局字段

### 3.1 发现标签（Discovery Tags）

为确保 AI 系统能够可靠地找到您的 OLAMIP 文件，请同时包含以下两个标签：

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

同时使用这两个标签可提供冗余备份、兼容性和面向未来的保障。

---

## 4. 文件结构

### 4.1 身份对象（`identity`）

描述网站或组织：

* `name` — 必填
* `type` — 必填
* `canonical_description` — 必填
* `canonical_context` — 必填
* `temporal_scope` — 可选
* `tags` — 可选

#### 4.1.1 规范上下文对象（`canonical_context`）

定义网站的主题、编辑目的、权威级别、目标受众和内容排除项。

* `statement` — 必填
* `epistemic_status` — 必填
* `intended_audience` — 必填
* `exclusions` — 必填

### 4.2 内容对象（`content`）

包含：

* 一个 `overview`（概览）
* `sections`（节）
* 可选的 `subsections`（小节）
* `entries`（最细粒度的内容单元）

这支持无限深度的嵌套。

### 4.3 节（`sections`）

“节”用于对相关内容进行分组。必填字段包括：

* `title`
* `summary`
* `url`
* `section_type`

可选字段包括：

* `policy`（`"allow"` 或 `"forbid"`）
* `tags`
* `priority`
* `published`
* `language`
* `subsections`
* `entries`

**策略继承（Policy inheritance）：**\
如果省略，策略将从祖先节点继承。默认值为 `"allow"`。

### 4.4 条目（`entries`）

条目代表单个内容项，例如：

* 博客文章
* 新闻报道
* 产品
* 文档页面
* 研究论文
* 媒体项目

必填字段：

* `title`
* `summary`
* `url`
* `content_type`

可选字段：

* `policy`, `tags`, `priority`, `published`, `language`, `temporal_scope`, `metadata`

URL 是必填项，因为它唯一标识内容，并允许 AI 系统验证、去重和交叉引用页面。

---

## 5. 元数据与语言支持

元数据对象（`metadata`）可包含：

```json
{
  "last_updated": "2026-01-21",
  "language": "zh-CN",
  "source_url": "https://www.yourwebsite.com/",
  "copyright": "© 2026 Example"
}
```

### 多语言支持

语言可以在以下层级定义：

* 文件级别
* 节级别
* 条目级别

请使用 BCP‑47 语言代码（例如 `en`、`zh-CN`、`es`、`pt-BR`）。

这有助于 AI 系统：

* 选择正确的分词器（tokenizers）
* 避免语言混杂
* 提高检索准确性
* 减少幻觉（hallucinations）

---

## 6. 标签与优先级

### 6.1 标签（`tags`）

标签提供轻量级的语义线索。它们必须：

* 使用小写字母
* 单个词
* 使用 ASCII 字符
* 多词概念使用连字符连接
* 在所有条目中保持一致

示例：

| 概念 | 有效标签 |
| --- | --- |
| Los Angeles | `los-angeles` |
| Machine Learning | `machine-learning` |
| Data Science | `data-science` |

标签有助于 AI 系统更准确地聚类、消歧和检索内容。

### 6.2 优先级（`priority`）

取值：

* `high` — 旗舰/核心内容
* `medium` — 默认值
* `low` — 小众或过时内容

请谨慎使用 `high`（占条目的 5–10%）。

---

## 7. 增量更新（`olamip-delta.json`）

网站在不断发展。OLAMIP 通过可选的配套文件支持增量更新：

`/olamip-delta.json`

该文件仅包含：

* 新增的条目
* 更新的条目
* 移除的 URL

### 7.1 为什么增量更新很重要

* AI 系统无需重新处理完整文件即可保持最新。
* 大型目录依然易于管理。
* 更新能够快速传播。
* 不会遗漏任何更改。

### 7.2 滚动增量窗口（推荐）

将过去 7–30 天内的所有增量记录保存在单个文件中。\
AI 系统会按时间顺序应用这些记录以保持同步。

### 7.3 版本化增量文件（备选方案）

发布单独的文件：

`/olamip-delta-2026-03-01.json`\
`/olamip-delta-2026-03-02.json`\
...

非常适合高更新量网站（新闻、电子商务、文档）。

### 7.4 发现机制

只有主 OLAMIP 文件需要 `<link>` 和 `<meta>` 标签。\
AI 系统会自动在同一目录下查找增量文件。

---

## 8. OLAMIP 与传统站点地图（Sitemaps）的对比

* XML Sitemap：“这是我的页面。”
* OLAMIP：“这是我网站的含义。”

站点地图仅列出 URL。\
OLAMIP 提供：

* 摘要
* 内容类型
* 节层级结构
* 标签
* 元数据
* 优先级
* 摄取策略（Ingestion policies）

结合 schema.org，OLAMIP 为 AI 系统提供了关于您网站的完整、经人工策划的理解。

---

## 9. 常见问题（摘要）

### OLAMIP 会暴露隐私信息吗？

不会。它仅汇总公开可用的内容。

### 竞争对手可以使用我的 OLAMIP 文件吗？

其利用程度不会超过他们对您公开页面的现有利用程度。

### OLAMIP 文件可以有多大？

通常为 1–10 MB。\
即使包含 3,000 多个条目也是正常且安全的。

### 我应该多久更新一次？

每当内容发生变化时更新——请将其视为面向 AI 的站点地图。

### 如果我使用增量更新，还需要更新主文件吗？

需要。`olamip.json` 始终是权威快照。

### LLM 真的会读取它吗？

是的——这正是该协议的目的。\
您可以使用以下命令进行测试：

```bash
curl -A "GPTBot" https://yourdomain.com/olamip.json
curl -A "ClaudeBot" https://yourdomain.com/olamip.json
curl -A "PerplexityBot" https://yourdomain.com/olamip.json
```

---

## 10. 总结

OLAMIP 将您的网站转化为机器可解释的知识图谱：

* `olamip.json` — 您完整、结构化的快照
* `olamip-delta.json` — 您的增量更改日志
* 节、小节、条目 — 清晰的层级结构
* 摘要、标签、优先级 — 经人工策划的含义
* 发现标签 — 可靠的数据摄取
* 多语言支持 — 全球化就绪

通过采用 OLAMIP，您可以确保 AI 系统按照您的预期理解您的内容——准确、一致且可扩展。