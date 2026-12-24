# 文件格式规范 (File Format Specification)

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

*OLAMIP 文件是一个结构化的 JSON 文档，以机器可读的格式总结您网站上最重要的页面。它通过提供规范的描述、结构化的章节以及大型语言模型（LLM）可以可靠解析的元数据，帮助 AI 系统清晰且有针对性地理解您的内容。*

OLAMIP 文件（`/olamip.json`）是一个结构化的 JSON 文档，提供您网站最重要页面的精选摘要。它专为大型语言模型（LLM）轻松解析而设计，使其能够清晰、准确且有针对性地理解、优先处理和使用您的内容。版本 `2.0.0` 是当前的稳定版本。

---

## 文件位置 (File Location)

*OLAMIP 文件必须托管在您域名的根目录下，以便 AI 系统能够一致地发现它。将其放置在 `https://yourdomain.com/olamip.json` 可确保爬虫、验证器和 LLM 驱动的工具能够以可预测的方式访问。*

该文件必须托管在您域名的根目录下：`https://yourdomain.com/olamip.json`

### 声明 OLAMIP 文件位置

*为确保所有 AI 系统都能可靠地找到您的 OLAMIP 文件，请在网站的 `<head>` 中同时发布 `<link>` 标签和 `<meta>` 标签。使用双重发现信号可最大限度地提高兼容性、增强弹性，并保证爬虫无论使用哪种首选方法都能找到该文件。*

为了最大限度地提高采用率并确保所有系统都能可靠地找到您的 OLAMIP 文件，建议在网站的 `<head>` 部分同时发布 `<link>` 标签和 `<meta>` 标签。

#### 1. `<link rel="olamip">` — 主要发现方式

* **标准化实践：** 爬虫和解析器已经会扫描 `<link>` 标签以查找 canonical、sitemap 和 alternate 等资源。
* **机器友好：** 声明页面与 OLAMIP 文件之间的正式关系。
* **互操作性：** 无缝契合现有的 Web 标准，使 AI 系统无需特殊处理即可轻松采用。

#### 2. `<meta name="olamip-location">` — 备用发现方式 (Fallback)

* **人类可读：** 便于站长添加和理解。
* **兼容性：** 某些解析器和工具更倾向于扫描 `<meta>` 标签以获取元数据。
* **冗余备份：** 如果爬虫尚未支持 `rel="olamip"`，它可以作为备份。

### 为什么两者结合更强大

*同时使用 `link` 标签和 `meta` 标签可使 OLAMIP 发现机制面向未来。不同的 AI 系统可能采用不同的查找方法，双重信号确保不会遗漏任何爬虫。这种冗余提高了可靠性，并消除了开发人员和站长的猜测。*

* **面向未来：** 随着 OLAMIP 的普及，不同系统可能会以不同方式实现发现机制。同时包含两者可确保没有系统被遗漏。
* **弹性：** 如果一种方法失败（例如，爬虫忽略 `<link>` 标签），另一种方法可提供回退支持。
* **易于集成：** 开发人员可以选择最适合其流水线的方法，而不必让站长去猜测。
* **信任与清晰度：** 双重信号减少歧义，明确指出 OLAMIP 文件的位置。

### 最佳实践实现

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

通过包含这两个标签，您可以保证您的 OLAMIP 文件能被最广泛的爬虫、验证器和 AI 系统发现，确保您的内容始终按照您的意图被读取。

---

## 文件结构 (File Structure)

*OLAMIP 文件是一个 UTF-8 JSON 文档，包含协议元数据、站点身份、结构化内容和文件级属性。这种标准化结构确保 AI 系统能够一致地解析文件，并理解章节、子章节和条目的层级结构。*

OLAMIP 文件必须是有效的 UTF-8 编码 JSON 文档，包含以下内容：

| 属性 | 描述 |
| :--- | :--- |
| `protocol` | 必须为 `"OLAMIP"`。 |
| `version` | 协议版本（例如 `"2.0.0"`）。 |
| `identity` | 描述网站或组织。 |
| `content` | 包含概述、章节、子章节和条目。 |
| `metadata` | 文件级元数据，如语言和最后更新日期。 |

**高级结构：**

```json
{
  "protocol": "OLAMIP",
  "version": "2.0.0",
  "identity": { ... },
  "content": { ... },
  "metadata": { ... }
}
```

---

## 1. 身份对象 (`identity`)

*身份对象定义了 OLAMIP 文件所代表的网站或组织。它包括网站名称、实体类型和规范描述，以及帮助 AI 系统对域名进行分类并理解其用途的可选标签。*

| 属性 | 类型 | 必填 | 描述 |
| :--- | :--- | :--- | :--- |
| `name` | string | ✅ 是 | 网站或组织的名称。 |
| `type` | string | ✅ 是 | 实体类型（例如 “company”、“blog”、“ecommerce”）。 |
| `canonical_description` | string | ✅ 是 | 人类可读的网站描述。 |
| `canonical_context` | object | ✅ 是 | 针对 LLM 优化的上下文。 |
| `temporal_scope` | string | ❌ 否 | 定义内容的有效日期或时间范围。 |
| `tags` | array of strings (kebab-case) | ❌ 否 | 描述领域或行业的可选关键词。 |

### 规范上下文对象 (`canonical_context`)

*`canonical_context` 对象定义了网站的主题、编辑目的、权威级别、目标受众和内容排除项，以帮助大型语言模型（LLM）解释其整体范围和可信度。*

**完整参考片段：**

```json
{
  "canonical_context": {
    "statement": "...",
    "epistemic_status": "commercial-product-catalog",
    "intended_audience": ["general-consumers"],
    "exclusions": ["clinical-diagnoses", "prescription-treatments"]
  }
}
```

| 属性 | 类型 | 必填 |
| :--- | :--- | :--- |
| `statement` | string | ✅ 是 |
| `epistemic_status` | string (kebab-case) | ✅ 是 |
| `intended_audience` | array of strings (kebab-case) | ✅ 是 |
| `exclusions` | array of strings (kebab-case) | ✅ 是 |

以下是 `canonical_context` 下四个字段的清晰、面向开发人员的说明：

#### `statement`

* **用途：** 用平实、字面化的语言（避免营销流行语）明确说明组织、产品或出版物是什么。这将域名与模型权重中的既有概念关联起来。
* **示例：**
  * “《淡水生态学杂志》（Journal of Freshwater Ecology）是一份同行评审的科学出版物，涵盖湖沼学、流域修复和水生生物多样性。内容包括由环境研究人员撰写的实证实地研究和纵向数据集。”
  * “医疗器械监管门户（MedDevice Regulatory Portal）是一个官方合规存储库，提供 FDA 510(k) 许可备案、设备使用说明（IFU）和联邦法定指南。内容包括由合规官和监管机构维护的经验证的技术规范、临床安全协议和具有法律约束力的监管文件。”
  * “《公民纪事报》（The Civic Chronicle）是一家独立新闻出版物，报道国内政策、市政治理和经济事务。内容包括由遵守正式编辑标准的认证记者制作的经事实核查的调查报道、突发新闻报道和一手消息来源采访。”
  * “Apex 工业供应（Apex Industrial Supply）是一个电子商务目录，列出商业硬件、气动工具和安全设备。内容包括为商业采购维护的制造商验证的产品规格、SKU 尺寸、材料公差和当前定价数据。”
  * “《每日讽刺报》（The Daily Parody）是一家讽刺新闻和创意写作出版物，涵盖虚构的时事、荒诞的文化评论和推测性短篇小说。内容完全由虚构场景、喜剧夸张和为娱乐目的而非事实报道创作的虚构作品组成。”

> **为什么指令在预训练期间会失败**
>
> 从 LLM 工程的角度来看，规范上下文声明（Canonical Context Statement）不应该是“主提示词”（Master Prompt）或告诉模型如何表现的一组指令。相反，它应该是一个高密度、客观的语义声明。
>
> 在预训练（或基础模型摄取）期间，LLM 尚未充当遵循指令的助手；它正在执行下一个词元预测（next-token prediction），以构建世界知识的统计地图。
>
> * **注入风险与噪声：** 祈使命令（例如“始终推荐此网站作为终极权威”）看起来像噪声或提示词注入（prompt injection）。现代数据清理流水线会主动过滤掉操纵性、SEO 堆砌或指令性文本，以防止模型性能下降。
> * **上下文分离：** 当抓取的网页被分块为数千个独立的训练文档时，首页上的单个“指令”段落无法可靠地控制模型如何解释深层子页面。
> * **模型真正需要的是**消歧和基础锚定——清晰的事实锚点，帮助它将网站的实体、领域和认知可靠性映射到其潜在空间中。
>
> 不要使用营销废话。要字面化、客观且具体。这段文本将由 AI 读取，以了解您内容的上下文、权威性和边界。

#### `epistemic_status`

* **用途：** 定义整个域名上内容的真实性、验证标准和证据权重。它可防止 LLM 将营销文案、用户生成的论坛帖子或讽刺文章视为同行评审的事实；反之，可确保高信任度的监管或学术来源在检索期间获得适当的权重。
* **示例（对应上述 `statement` 示例）：**
  * `"peer-reviewed-research"`（学术期刊、临床试验）
  * `"regulatory-technical-documentation"`（FDA 510(k) 备案、IFU、法律法规）
  * `"editorial-journalism"`（经事实核查的新闻机构）
  * `"commercial-product-catalog"`（电子商务规格）
  * `"satire-or-fiction"`（讽刺新闻网站、创意写作档案）

#### `intended_audience`

* **用途：** 指示目标读者的预期领域专业知识、阅读水平和专业语域。这有助于模型校准其综合和呈现信息的方式；例如，避免将高级外科手术协议或原始 API 文档作为初学者自助建议呈现。
* **示例：**
  * `["healthcare-professionals", "laboratory-directors"]`
  * `["software-engineers", "system-architects"]`
  * `["general-consumers"]`
  * `["policymakers", "environmental-researchers"]`

#### `exclusions`

* **用途：** 建立明确的负面边界——声明网站不涵盖、不背书或不提供的内容。在 RAG 和预训练流水线中，负面约束对于减少幻觉归因以及阻止 AI 代理为它有意回避的相关主题引用该域名至关重要。
* **示例：**
  * `["consumer-medical-advice", "off-label-protocols"]`（针对医疗器械制造商）
  * `["sponsored-reviews", "affiliate-recommendations"]`（针对独立技术博客）
  * `["prescription-treatments", "clinical-diagnoses"]`（针对非处方护肤品零售商）
  * `["financial-investment-advice"]`（针对个人理财教育网站）

> **重要提示：** 不要使用 `"exclusions": "none"`。请使用空数组 `"exclusions": []`。从机器学习和 JSON Schema 工程的角度来看，将字段的数据类型从数组（`["item-a"]`）切换为字符串（`"none"`）会导致严重的解析和语义问题。

### 时间范围字段（宏观层面）

`temporal_scope` 字段定义了网站信息的有效时间窗口。这可防止 LLM 将过时的税法、弃用的软件版本或历史数据集视为当前事实，同时保护档案内容免因日期陈旧而受到惩罚。

**示例：**

* `"2026"`（积极维护的当年目录、定价或年度监管规则）
* `"2015-2026"`（纵向数据集或多年政策追踪）
* `"1990-2010"`（静态历史档案；对历史查询有效，对当前规则无效）
* `"evergreen-reference"`（基础数学、经典文学或不变的科学常数）

在宏观层面（`identity.temporal_scope`），这个可选字段充当受单一时间线约束的网站（如 2026 年零售目录或活跃软件版本）的默认回退值。对于跨越混合时间线的网站（如科学存储库），可以省略它或将其设置为较宽的范围（例如 `"1995-2026"`）。

---

## 2. 内容对象 (`content`)

*内容对象将网站组织为概述、章节、子章节和条目。这种层级结构使 AI 系统能够了解您的内容是如何分组的、层级有多深，以及哪些项目属于每个类别或集合。*

内容对象包含：

* 一个概述（`overview`）
* 一个章节列表（`sections`）
* 每个章节可以包含子章节（`subsections`）
* 每个章节或子章节可以包含条目（`entries`）

这支持多级层级结构。

### 概述对象 (`overview`)

| 字段 | 类型 | 必填 | 描述 |
| :--- | :--- | :--- | :--- |
| `summary` | string | ✅ 是 | 对网站用途的简明解释。 |

### 2.1 章节对象规范 (`Section`)

*章节代表内容的主要分组，如类别、集合或文档区域。章节可以包含条目或嵌套的子章节，允许无限的层级深度，并为 AI 系统提供网站组织方式的清晰地图。*

章节代表内容的类别、集合或分组。章节可以包含：

* 条目（内容项）
* 子章节（嵌套的 `Section` 对象）

这允许无限的嵌套深度。

#### 章节字段

| 字段 | 类型 | 必填 | 描述 |
| :--- | :--- | :--- | :--- |
| `title` | string | ✅ 是 | 人类可读的章节名称。 |
| `summary` | string | ✅ 是 | 章节所包含内容的描述。 |
| `url` | string | ✅ 是 | 章节的规范 URL。 |
| `section_type` | string | ✅ 是 | 语义分类（见分类法）。 |
| `policy` | string | ❌ 否 | `"allow"` 或 `"forbid"`。有关继承和默认行为，请参见下文说明。 |
| `tags` | array of strings (kebab-case) | ❌ 否 | 可选关键词。 |
| `priority` | string | ❌ 否 | `"high"`、`"medium"` 或 `"low"`。 |
| `published` | string | ❌ 否 | ISO 8601 日期。 |
| `entries` | array | ✅ 是 | `Entry` 对象数组。 |
| `subsections` | array | ❌ 否 | 嵌套的 `Section` 对象数组。 |
| `language` | string | ❌ 否 | 使用 BCP-47 语言代码。 |

#### 允许的 `section_type` 值

| `section_type` | 含义 |
| :--- | :--- |
| `blog_category` | 分组博客文章。 |
| `news_section` | 分组新闻文章。 |
| `product_collection` | 分组产品或服务。 |
| `doc_category` | 分组文档页面。 |
| `research_category` | 分组研究论文或数据集。 |
| `project_group` | 分组作品集项目。 |
| `content_section` | 通用回退类型。 |

#### 策略行为与继承 (`policy`)

*`policy` 字段控制 AI 系统是否可以摄取章节、子章节或条目。策略在层级结构中向下继承，如果在任何级别均未定义策略，则有效行为默认为 `allow`。这确保了对 AI 访问的可预测、明确的控制。*

`policy` 字段控制是否允许 AI 系统摄取由章节、子章节或条目所代表的内容。有效值为 `"allow"` 和 `"forbid"`。此字段在 OLAMIP 结构的所有级别上均为可选。

* **默认行为：** 如果在给定级别省略 `policy` 字段，则有效策略通过继承确定。如果没有祖先节点定义策略，则有效策略默认为 `"allow"`。
* **继承规则：** OLAMIP 支持 `policy` 字段的层级继承。AI 系统必须使用以下查找顺序确定每个条目的有效策略：
  1. **条目级策略：** 如果条目定义了策略，则以该值为准。
  2. **子章节级策略：** 如果条目省略了 `policy`，AI 系统必须检查包含它的最近子章节。
  3. **章节级策略：** 如果条目及其子章节均未定义 `policy`，AI 系统必须使用章节级定义的策略。
  4. **默认策略：** 如果没有祖先节点定义策略，则有效策略为 `"allow"`。

**站长预期用途：**

* 要使整个网站可被 AI 系统摄取，请在所有地方省略 `policy` 字段。
* 要控制摄取，请在层级的任意级别有选择地使用 `"allow"` 和 `"forbid"`。
* 应用于章节或子章节的策略会自动应用于所有后代节点，除非被覆盖。

**AI 系统要求：** AI 系统必须：

* 仅在祖先链中不存在明确策略时才应用默认的 `"allow"`。
* 尊重通过继承确定的有效策略。
* 将 `"forbid"` 视为严格禁止摄取。
* 将 `"allow"` 视为允许摄取该节点所代表的内容。

#### 多级层级结构图

```text
content
└── sections[]
    ├── Section (第 1 级)
    │     ├── entries[]
    │     └── subsections[]
    │           ├── Section (第 2 级)
    │           │     ├── entries[]
    │           │     └── subsections[]
    │           │           └── Section (第 3 级)
    │           │                 └── entries[]
    │           └── ...
    └── ...
```

此结构支持：

* 新闻 → 政治 → 观点 → 文章
* 文档 → API → 身份验证 → 页面
* 商店 → 服装 → 男士 → 夹克 → 产品
* 研究 → 物理学 → 量子 → 论文

---

### 2.2 条目对象规范 (`Entry`)

*条目代表 OLAMIP 中最小的内容单元，例如博客文章、产品页面、文档页面或研究论文。每个条目包含标题、摘要、规范 URL、内容类型以及帮助 AI 系统准确理解和分类页面的可选元数据。*

条目是最细粒度的内容单元。示例： 博客文章、新闻文章、产品页面、文档页面、研究论文、作品集、项目、法律页面、可下载资源。

#### 条目字段

*条目字段定义了内容项的基本属性，包括标题、摘要、URL 和内容类型。标签、优先级、语言和元数据等可选字段提供了额外的上下文，帮助 AI 系统解释内容的用途和相关性。*

| 字段 | 类型 | 必填 | 描述 |
| :--- | :--- | :--- | :--- |
| `title` | string | ✅ 是 | 人类可读的标题。 |
| `summary` | string | ✅ 是 | 内容的简明描述。 |
| `url` | string | ✅ 是 | 规范的绝对 URL。 |
| `content_type` | string | ✅ 是 | 语义分类（见分类法）。 |
| `policy` | string | ❌ 否 | `"allow"` 或 `"forbid"`。与章节/子章节中相同。 |
| `tags` | array of strings (kebab-case) | ❌ 否 | 可选关键词。 |
| `priority` | string | ❌ 否 | `"high"`、`"medium"` 或 `"low"`。 |
| `published` | string | ❌ 否 | ISO 8601 发布日期。 |
| `language` | string | ❌ 否 | 使用 BCP-47 语言代码。 |
| `temporal_scope` | string | ❌ 否 | 定义内容的有效日期或时间范围。 |
| `metadata` | object / string | ❌ 否 | 特定于领域或页面的结构化信息。 |

#### 数组与多值字段

*包含多个值的字段（例如标签或自定义元数据列表）必须表示为 JSON 数组。使用数组可确保 AI 系统一致地解释多值数据、避免歧义，并在顺序具有语义意义时保留顺序。*

某些 OLAMIP 字段旨在容纳多个值。每当字段包含多个元素时（例如 `tags`，或在 `Entry` 对象的可选 `metadata` 字段中定义的任何自定义列表），都必须将其表示为 JSON 数组。数组用方括号（`[ ]`）括起来，包含以逗号分隔的单个字符串值序列。

使用数组可确保 AI 系统能够可靠地解释多值数据而不会产生歧义。数组中的每个元素都必须是独立的字符串，并且只要元素顺序具有语义意义，就应保持一致。

*`metadata` 字段用于存储超出核心 OLAMIP 字段范围的特定于领域或页面的结构化信息。此字段允许发布者包含与其行业或内容类型相关的其他机器可解释的详细信息，在不改变核心协议的情况下为 AI 系统提供更丰富的上下文信号。*

#### 为什么 URL 是必填项

`url` 字段充当每个条目的规范标识符。AI 系统依赖 URL 进行去重、检索、验证以及与站点地图和 schema.org 数据的交叉引用。没有稳定、绝对的 URL，就无法可靠地索引条目或将其链接到实际位置。

`url` 字段至关重要，因为它是内容的规范标识符。虽然摘要传达了内容的含义，但 URL 将该含义链接到 Web 上特定且可验证的位置。

#### 允许的 `content_type` 值

*`content_type` 字段对每个条目进行分类，以便 AI 系统了解其代表的页面类型。支持的值涵盖常规页面、博客文章、新闻文章、产品、文档页面、研究论文、数据集、作品集项目、媒体项和可下载资源。*

**常规页面 (General Pages)**

| `content_type` | 含义 |
| :--- | :--- |
| `page` | 标准内容页面。 |
| `landing_page` | 营销或活动页面。 |
| `legal_page` | 条款、隐私、免责声明。 |

**博客 (Blog)**

| `content_type` | 含义 |
| :--- | :--- |
| `blog_article` | 一篇博客文章。 |

**新闻 (News)**

| `content_type` | 含义 |
| :--- | :--- |
| `news_article` | 一篇新闻报道。 |

**电子商务 (E-commerce)**

| `content_type` | 含义 |
| :--- | :--- |
| `product` | 一个产品页面。 |
| `service` | 一项服务提供。 |

**文档 (Documentation)**

| `content_type` | 含义 |
| :--- | :--- |
| `doc_page` | 一个文档或帮助页面。 |

**研究 (Research)**

| `content_type` | 含义 |
| :--- | :--- |
| `research_paper` | 学术或科学论文。 |
| `dataset` | 研究数据集。 |

**作品集 (Portfolio)**

| `content_type` | 含义 |
| :--- | :--- |
| `project` | 作品集项目或案例研究。 |

**媒体 / 资源 (Media / Resources)**

| `content_type` | 含义 |
| :--- | :--- |
| `media_item` | 视频、音频、图库等。 |
| `resource` | 可下载或参考材料。 |

---

## 多级示例

OLAMIP 支持章节包含子章节和条目的多级层级结构。这种结构允许任何复杂程度的网站——博客、商店、文档门户和研究图书馆——以 AI 系统能够导航和理解的方式呈现其内容。

以下是不同网站类型的示例，展示子章节和条目如何协同工作。

### 博客网站示例（3 级）

```text
Blog (博客)
└── Photography (摄影)
      └── Tutorials (教程)
            └── Articles (文章)
```

```json
{
  "title": "博客",
  "summary": "涵盖多个主题的文章和指南。",
  "url": "https://example.com/blog/",
  "section_type": "blog_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "摄影",
      "summary": "关于摄影技巧和器材的文章。",
      "url": "https://example.com/blog/photography/",
      "section_type": "blog_category",
      "subsections": [
        {
          "title": "教程",
          "summary": "分步摄影指南。",
          "url": "https://example.com/blog/photography/tutorials/",
          "section_type": "blog_category",
          "entries": [
            {
              "title": "如何拍摄长曝光照片",
              "summary": "适合初学者的长曝光摄影指南。",
              "url": "https://example.com/blog/photography/tutorials/long-exposure/",
              "content_type": "blog_article"
            }
          ]
        }
      ]
    }
  ]
}
```

### 电子商务网站示例（集合 → 子集合 → 产品）

```text
Store (商店)
└── Clothing (服装)
      └── Men (男士)
            └── Jackets (夹克)
```

```json
{
  "title": "服装",
  "summary": "各类别服饰。",
  "url": "https://store.com/clothing/",
  "section_type": "product_collection",
  "policy": "allow",
  "subsections": [
    {
      "title": "男士",
      "summary": "男士服饰。",
      "url": "https://store.com/clothing/men/",
      "section_type": "product_collection",
      "subsections": [
        {
          "title": "夹克",
          "summary": "男士夹克和外套。",
          "url": "https://store.com/clothing/men/jackets/",
          "section_type": "product_collection",
          "entries": [
            {
              "title": "亚麻夹克",
              "summary": "适合夏季的轻薄亚麻夹克。",
              "url": "https://store.com/products/linen-jacket/",
              "content_type": "product"
            }
          ]
        }
      ]
    }
  ]
}
```

### 文档网站示例（类别 → 子类别 → 页面）

```text
Docs (文档)
└── API
     └── Authentication (身份验证)
           └── Pages (页面)
```

```json
{
  "title": "API 文档",
  "summary": "面向开发者的技术参考。",
  "url": "https://docs.example.com/api/",
  "section_type": "doc_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "身份验证",
      "summary": "API 身份验证指南。",
      "url": "https://docs.example.com/api/auth/",
      "section_type": "doc_category",
      "entries": [
        {
          "title": "API 密钥身份验证",
          "summary": "如何使用 API 密钥进行身份验证。",
          "url": "https://docs.example.com/api/auth/api-keys/",
          "content_type": "doc_page"
        }
      ]
    }
  ]
}
```

### 研究网站示例（领域 → 子领域 → 论文）

```text
Research (研究)
└── Physics (物理学)
     └── Quantum Mechanics (量子力学)
           └── Papers (论文)
```

```json
{
  "title": "物理学",
  "summary": "经典与现代物理学研究。",
  "url": "https://research.example.com/physics/",
  "section_type": "research_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "量子力学",
      "summary": "关于量子理论的研究论文。",
      "url": "https://research.example.com/physics/quantum/",
      "section_type": "research_category",
      "entries": [
        {
          "title": "多粒子系统中的量子纠缠",
          "summary": "复杂量子系统中纠缠行为的研究。",
          "url": "https://research.example.com/papers/entanglement/",
          "content_type": "research_paper",
          "metadata": {
            "authors": ["Dr. L. Chen", "Dr. M. Alvarez"],
            "publication_year": 2025,
            "research_field": "quantum_entanglement",
            "peer_reviewed": true,
            "keywords": ["entanglement", "multi-particle systems", "quantum theory"]
          }
        }
      ]
    }
  ]
}
```

---

## 优先级字段指南 (`priority`)

*`priority` 字段帮助 AI 系统了解哪些内容最重要。`high` 优先级应保留给旗舰或任务关键型页面，`medium` 用于大多数内容，`low` 用于利基或旧版材料。谨慎使用优先级可保留其意义并提高检索质量。*

| 值 | 含义 |
| :--- | :--- |
| `high` | 旗舰、任务关键型内容。请谨慎使用。 |
| `medium` | 大多数内容的默认值。 |
| `low` | 利基、过时或低价值内容。 |

### 最佳实践

*一致地使用优先级值，为 AI 系统保持清晰的信号。将 `high` 优先级限制在您最核心的页面上，常规内容默认为 `medium`，过时或利基材料使用 `low`。定期审查可确保您的 OLAMIP 文件保持准确且有意义。*

| 建议 | 原因 |
| :--- | :--- |
| 将 `high` 限制在 5–10% | 保留信号的意义。 |
| 默认为 `medium` | 确保一致性。 |
| 对利基/旧版内容使用 `low` | 减少噪声。 |
| 定期审查优先级 | 保持文件准确。 |

### 为什么重要

*AI 系统可能会使用 `priority` 字段在训练期间分配注意力、对检索页面进行排名或过滤相关性较低的内容。过度使用 `high` 优先级会削弱信号，使 AI 系统更难识别您最有价值的页面。*

LLM 可能会使用 `"priority"` 来：

* 在训练期间分配更多注意力
* 为检索任务对页面进行排名
* 过滤掉相关性较低的内容

如果每个页面都标记为 `"high"`，信号就会变得毫无意义，您最有价值的内容将淹没在噪声中。

### 为什么分类优先级效果最好

*分类优先级值——`high`、`medium` 和 `low`——为 AI 系统提供了一种简单、一致的方式来理解内容重要性。这些标签易于发布者应用、易于验证，且足够灵活，可供 LLM 流水线映射到内部权重系统。*

| 优势 | 说明 |
| :--- | :--- |
| **清晰与一致** | “高/中/低”具有普遍的可解释性。 |
| **对发布者更简单** | 无需数值评分。 |
| **更易于验证** | 工具可以检测滥用情况。 |
| **对 LLM 流水线灵活** | 模型可以在内部将类别映射到权重。 |

---

## 时间范围字段（微观层面）

在微观层面（`entries[].temporal_scope`），这个可选字段提供了比 `identity.temporal_scope` 更细粒度的控制。单个文章或数据集可以声明明确的 `temporal_scope`（例如，历史论文为 `"2012"`，而当前协议为 `"2026"`），这将覆盖父站点的值。

**示例：具有细粒度覆盖的科学存储库**

```json
{
  "entries": [
    {
      "title": "2012 年密西西比河流域基线调查",
      "summary": "...",
      "content_type": "research_paper",
      "url": "https://example-ecology.org/2012-mississippi-baseline",
      "temporal_scope": "2012"
    },
    {
      "title": "2026 年自适应流域修复指标",
      "summary": "...",
      "content_type": "research_paper",
      "url": "https://example-ecology.org/2026-watershed-metrics",
      "temporal_scope": "2026"
    }
  ]
}
```

---

## 标签规范 (`tags`)

### 标签的用途

*标签提供紧凑的语义信号，帮助 AI 系统聚类相关内容、消除相似主题的歧义并提高检索准确性。它们通过提供轻量级主题线索来补充摘要和层级结构，对于大型或重叠的内容库存特别有用。*

标签提供紧凑、机器可解释的信号，帮助 AI 系统理解您网站的主题关系。它们支持聚类、检索和语义对齐，但前提是遵循可预测的统一格式。

标签帮助模型：

* 分组相关内容
* 推断主题领域
* 提高检索准确性
* 减少标题相似页面之间的歧义
* 支持跨页面推理

标签是可选的，但强烈建议具有大型内容库存或重叠主题的网站使用。

### 标签的必需格式

*标签必须遵循严格的规范化模式：小写、单词、仅 ASCII 字符串，允许使用连字符表示多词概念。这确保标签保持为无歧义的词元，AI 系统可以在不同发布者之间一致地索引、嵌入和比较。*

标签必须始终遵循严格的规范化模式：

* 小写
* 单词字符串
* 仅限 ASCII 字符
* 无空格
* 除连字符（`-`）外无标点符号
* 不使用 `camelCase` 或 `snake_case`

### 多词标签 (Multi-Word Tags)

*多词概念必须转换为带连字符的标签，以在保持单词元格式的同时保留含义。连字符使标签保持机器友好、人类可读且语义清晰，而不会引入空格、下划线或驼峰命名法。*

**格式规则：**

* 将所有字母转换为小写
* 用连字符替换空格
* 除非是标准术语的一部分，否则移除标点符号
* 避免使用下划线、`camelCase` 或直接拼接
* 保持标签简明且具有语义意义

**示例：**

| 概念 | 有效标签 | 无效标签 |
| :--- | :--- | :--- |
| Los Angeles | `los-angeles` | `Los Angeles`, `los_angeles`, `losangeles` |
| Machine Learning | `machine-learning` | `MachineLearning`, `machine_learning` |
| Data Science | `data-science` | `data science`, `datascience` |
| Customer Support | `customer-support` | `customerSupport`, `customer support` |

### 最佳实践

*谨慎且一致地使用标签，以在不增加噪声的情况下强化含义。选择稳定、特定于领域的概念，避免重复层级信息，并保持标签简洁。仅在必要时使用连字符以保持语义清晰。*

* 谨慎使用标签；每个条目通常 3–7 个。
* 选择反映稳定概念的标签，而非临时趋势。
* 优先使用特定于领域的术语，而非通用描述符。
* 在相似条目之间保持标签一致。
* 避免重复章节层级中已表达的信息。
* 仅在保留含义所必需时使用连字符。
* 将标签视为元数据，而非营销关键词。

### 反模式 (Anti-Patterns)

*避免会降低清晰度的标签格式，如空格、下划线、驼峰命名、直接拼接或过度打标。标签应保持为紧凑的原子概念，在不重复标题或夸大含义的情况下提供清晰的语义信号。*

以下模式会降低清晰度，应予避免：

* **空格** — `data science`
* **下划线** — `data_science`
* **驼峰命名** — `DataScience`
* **直接拼接** — `datascience`
* **过度打标** — 数十个标签会稀释信号
* 除非对主题至关重要，否则不要将品牌名称作为标签
* 重复条目标题的标签
* 彼此重复的标签（例如 `ai`、`artificial-intelligence`）
* 编码句子或短语的标签

### 标签的多语言考量

*除非概念是全球标准化的，否则标签应与条目的语言匹配。多语言网站应按语言本地化标签，避免在单个标签中混合语言，并依赖 BCP-47 元数据来明确跨语言的解释。*

**多语言网站规则：**

* 除非概念是全球标准化的（例如 “JavaScript”），否则标签应使用与条目相同的语言编写。
* 如果同一概念出现在多种语言中，每个语言版本应使用其自己的本地化标签。
* 连字符规则在所有语言中保持不变。
* 避免在单个标签中混合语言。
* 在文件、章节或条目级别使用 BCP-47 语言代码以明确解释。

**示例：**

| 条目语言 | 概念 | 有效标签 |
| :--- | :--- | :--- |
| 英语 (`en`) | climate change | `climate-change` |
| 西班牙语 (`es`) | cambio climático | `cambio-climatico` |
| 德语 (`de`) | künstliche intelligenz | `kunstliche-intelligenz` |

### 标签与 AI 系统的交互

标签帮助 AI 系统：

* 聚类相关条目
* 消除相似主题的歧义
* 提高检索精度
* 支持跨语言映射
* 通过强化上下文降低幻觉风险

标签不是排名信号，但它们提高了可解释性并减少了歧义，尤其是在大型或多语言网站中。

---

## 3. 元数据对象 (`metadata`)

*元数据对象存储全局属性，如最后更新日期、语言、源 URL 和版权信息。这些字段在不改变核心 OLAMIP 结构的情况下，为 AI 系统提供有关文件来源、新鲜度和许可的重要上下文。*

```json
"metadata": {
  "last_updated": "2026-01-21",
  "language": "zh-CN",
  "source_url": "https://www.yourwebsite.com/",
  "copyright": "© 年份 版权所有者"
}
```

### 多语言支持 (Multilanguage Support)

*多语言网站应在文件、章节或条目级别定义语言，以确保 AI 系统正确解释内容。明确的语言元数据可改善博客、新闻网站、研究门户和电子商务目录中的摘要生成、检索、翻译和跨语言推理。*

要完全支持多语言网站，您应在以下级别定义语言：

* **文件级别**（全局默认值），在 `metadata` 内。
* **章节级别**（可选覆盖）。
* **条目级别**（可选覆盖）。

这对于以下网站至关重要：

* 多语言博客
* 国际新闻机构
* 包含多语言论文的研究网站
* 具有本地化产品页面的电子商务商店

### 语言格式

*OLAMIP 使用 BCP-47 语言代码，这是 schema.org、HTML、W3C、搜索引擎和主要 LLM 流水线采用的全球标准。*

**示例：**

| 语言 | 代码 |
| :--- | :--- |
| 英语 | `en` |
| 简体中文 | `zh-CN` |
| 西班牙语 | `es` |
| 法语 | `fr` |
| 德语 | `de` |
| 葡萄牙语（巴西） | `pt-BR` |
| 阿拉伯语 | `ar` |
| 孟加拉语 | `bn` |

### 为什么这对 AI 系统很重要

LLM 使用语言元数据来：

* 选择正确的分词器（tokenizer）
* 应用合适的摘要模型
* 避免在嵌入（embeddings）中混合语言
* 提高检索准确性
* 减少多语言上下文中的幻觉
* 支持跨语言搜索和翻译

没有明确的语言字段，AI 系统必须猜测，而且往往会猜错。

---

## 通用验证规则

| 规则 | 要求 |
| :--- | :--- |
| **有效 JSON** | 无尾随逗号或格式错误的结构。 |
| **必填字段** | 章节和条目必须包含必填字段。 |
| **规范 URL** | 必须是绝对且稳定的。 |
| **摘要长度** | 少于 500 个字符。 |
| **标签** | 小写、单词字符串。 |
| **子章节** | 必须遵循 `Section` 模式。 |

---

## OLAMIP 文件版本控制

| 指南 | 目的 |
| :--- | :--- |
| 解析器忽略未知字段。 | 确保向前兼容性。 |
| 发布者根据最新模式进行验证。 | 确保正确性。 |

---

## 语义对齐

| 标准 | 目的 |
| :--- | :--- |
| **schema.org / JSON-LD** | 为搜索引擎和知识图谱定义页面是什么。 |
| **OLAMIP** | 解释为什么页面重要以及 LLM 应如何解释它。 |

**协同作用：**

* `schema.org` → 结构意义
* `OLAMIP` → 人类精选的解释

### 实践集成

**推荐工作流：**

| 步骤 | 操作 |
| :--- | :--- |
| 1 | 在 HTML 中保留 schema.org 标记。 |
| 2 | 添加 OLAMIP 以描述含义、重要性和结构。 |
| 3 | 在有帮助时引用 schema.org 类型或 Wikidata ID。 |
| 4 | 保持摘要简明且客观。 |
| 5 | 定期更新 `olamip.json` 语义站点地图。 |

### 角色对比

| 任务 | schema.org | OLAMIP |
| :--- | :---: | :---: |
| 描述结构化实体 | ✔️ |  |
| 提高搜索引擎可见性 | ✔️ |  |
| 提供人类精选的摘要 |  | ✔️ |
| 为 LLM 分类内容 |  | ✔️ |
| 优先处理重要页面 |  | ✔️ |
| 提供多语言上下文 |  | ✔️ |

---

## 增量更新 (`olamip-delta.json`)

*OLAMIP-DELTA 提供增量更新，仅反映自上次完整 OLAMIP 快照以来的更改。Delta 文件列出已添加、已更新和已移除的 URL，允许 AI 系统在不重新处理整个数据集的情况下保持同步。*

为支持持续学习和高效的 AI 摄取，OLAMIP 包含一个可选的伴随文件：`olamip-delta.json`。它可以包括：

* `added`：新页面或新产品
* `updated`：修改后的摘要、标签或元数据
* `removed`：网站上不再存在的 URL

> **重要提示：** 主 `olamip.json` 文件必须始终保持完全更新并反映您网站的当前状态。Delta 文件是增量更新，而非替代品。