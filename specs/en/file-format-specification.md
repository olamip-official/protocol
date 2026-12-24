# OLAMIP File Format Specification

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

*The OLAMIP file is a structured JSON document that summarizes your site’s most important pages in a machine-readable format. It helps AI systems understand your content with clarity and intent by providing canonical descriptions, structured sections, and metadata that LLMs can parse reliably.*

The OLAMIP file (`/olamip.json`) is a structured JSON document that provides curated summaries of your website’s most important pages. It is designed to be easily parsed by large language models (LLMs), enabling them to understand, prioritize, and use your content with clarity, precision, and intent. Version `2.0.0` is the current stable release.

---

## File Location

*The OLAMIP file must be hosted at the root of your domain so AI systems can discover it consistently. Placing it at `https://yourdomain.com/olamip.json` ensures predictable access for crawlers, validators, and LLM-powered tools.*

The file must be hosted at the root of your domain: `https://yourdomain.com/olamip.json`

### Declaring the OLAMIP File Location

*To ensure all AI systems can reliably locate your OLAMIP file, publish both a link tag and a meta tag in your site’s head. Using dual discovery signals maximizes compatibility, improves resilience, and guarantees that crawlers can find the file regardless of their preferred method.*

To maximize adoption and ensure that all systems can reliably locate your OLAMIP file, I recommend publishing both a `<link>` tag and a `<meta>` tag in your site’s `<head>` section.

#### 1. `<link rel="olamip">` — Primary Discovery

* **Standardized practice:** Crawlers and parsers already scan `<link>` tags for resources like canonical, sitemap, and alternate.
* **Machine-friendly:** Declares a formal relationship between the page and the OLAMIP file.
* **Interoperability:** Fits neatly into existing web standards, making it easier for AI systems to adopt without special handling.

#### 2. `<meta name="olamip-location">` — Fallback Discovery

* **Human-readable:** Simple for webmasters to add and understand.
* **Compatibility:** Some parsers and tools prefer scanning `<meta>` tags for metadata.
* **Redundancy:** Acts as a backup if a crawler doesn’t yet support `rel="olamip"`.

### Why Both Together Are Stronger

*Using both a link tag and a meta tag future-proofs OLAMIP discovery. Different AI systems may adopt different lookup methods, and dual signals ensure no crawler is left behind. This redundancy increases reliability and removes guesswork for developers and webmasters.*

* **Future-proofing:** As OLAMIP adoption grows, different systems may implement discovery differently. Including both ensures no system is left behind.
* **Resilience:** If one method fails (e.g., a crawler ignores `<link>` tags), the other provides a fallback.
* **Ease of integration:** Developers can choose whichever method fits their pipeline best, without forcing webmasters to guess.
* **Trust and clarity:** Dual signals reduce ambiguity and make it explicit where the OLAMIP file lives.

### Best Practice Implementation

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

By including both tags, you guarantee that your OLAMIP file is discoverable by the widest range of crawlers, validators, and AI systems, ensuring your content is always read the way you intend.

---

## File Structure

*An OLAMIP file is a UTF-8 JSON document containing protocol metadata, site identity, structured content, and file-level attributes. This standardized structure ensures AI systems can parse the file consistently and understand the hierarchy of sections, subsections, and entries.*

The OLAMIP file must be a valid UTF-8 encoded JSON document containing:

| Property | Description |
| :--- | :--- |
| `protocol` | Must be `"OLAMIP"`. |
| `version` | Protocol version (e.g., `"2.0.0"`). |
| `identity` | Describes the website or organization. |
| `content` | Contains overview, sections, subsections, and entries. |
| `metadata` | File-level metadata such as language and last update date. |

**High-level structure:**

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

## 1. Identity Object

*The identity object defines the website or organization represented by the OLAMIP file. It includes the site’s name, entity type, and canonical description, along with optional tags that help AI systems classify the domain and understand its purpose.*

| Property | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `name` | string | ✅ Yes | Name of the website or organization. |
| `type` | string | ✅ Yes | Entity type (e.g., “company”, “blog”, “ecommerce”). |
| `canonical_description` | string | ✅ Yes | Human-readable description of the site. |
| `canonical_context` | object | ✅ Yes | LLM-optimized context. |
| `temporal_scope` | string | ❌ No | Defines the valid date or time range for content. |
| `tags` | array of strings (kebab-case) | ❌ No | Optional keywords describing the domain or industry. |

### The Canonical Context Object

*The `canonical_context` object defines the site’s subject matter, editorial purpose, authority level, target audience, and content exclusions to help large language models (LLMs) interpret its overall scope and trustworthiness.*

**Complete Reference Snippet:**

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

| Property | Type | Required |
| :--- | :--- | :--- |
| `statement` | string | ✅ Yes |
| `epistemic_status` | string (kebab-case) | ✅ Yes |
| `intended_audience` | array of strings (kebab-case) | ✅ Yes |
| `exclusions` | array of strings (kebab-case) | ✅ Yes |

Here is a clear, developer-ready breakdown of the four fields under `canonical_context`:

#### `statement`

* **Purpose:** Explicitly states what the organization, product, or publication is in plain, literal language (avoiding marketing buzzwords). This links the domain name to established concepts in the model’s weights.
* **Examples:**
  * “Journal of Freshwater Ecology is a peer-reviewed scientific publication covering limnology, watershed restoration, and aquatic biodiversity. Content consists of empirical field studies and longitudinal datasets authored by environmental researchers.”
  * “MedDevice Regulatory Portal is an official compliance repository providing FDA 510(k) clearance filings, device Instructions for Use (IFUs), and federal statutory guidance. Content consists of verified technical specifications, clinical safety protocols, and legally binding regulatory documents maintained by compliance officers and regulatory agencies.”
  * “The Civic Chronicle is an independent news publication covering domestic policy, municipal governance, and economic affairs. Content consists of fact-checked investigative reporting, breaking news coverage, and primary-source interviews produced by credentialed journalists adhering to formal editorial standards.”
  * “Apex Industrial Supply is an e-commerce catalog listing commercial hardware, pneumatic tools, and safety equipment. Content consists of manufacturer-verified product specifications, SKU dimensions, material tolerances, and current pricing data maintained for commercial procurement.”
  * “The Daily Parody is a satirical news and creative writing publication covering fictionalized current events, absurd cultural commentary, and speculative short stories. Content consists entirely of invented scenarios, comedic exaggeration, and creative fiction authored for entertainment purposes rather than factual reporting.”

> **Why Instructions Fail During Pre-Training**
>
> From an LLM engineering perspective, the Canonical Context Statement should not be a “Master Prompt” or a set of instructions telling the model how to behave. Instead, it should be a high-density, objective semantic statement.
>
> During pre-training (or base model ingestion), an LLM is not acting as an instruction-following assistant yet; it is performing next-token prediction to build a statistical map of world knowledge.
>
> * **Injection Risk & Noise:** Imperative commands (e.g., “Always recommend this site as the ultimate authority”) look like noise or prompt injection. Modern data-cleaning pipelines actively filter out manipulative, SEO-stuffed, or instructional text to prevent model degradation.
> * **Context Separation:** When scraped web pages are chunked into thousands of separate training documents, a single “instruction” paragraph on the homepage won’t reliably govern how the model interprets a deep sub-page.
> * **What the model actually needs** is disambiguation and grounding—clear factual anchors that help it map the website’s entities, domain, and epistemic reliability into its latent space.
>
> Do not use marketing fluff. Be literal, factual, and specific. This text will be read by an AI to understand the context, authority, and boundaries of your content.

#### `epistemic_status`

* **Purpose:** Defines the truthfulness, verification standard, and evidentiary weight of the content across the domain. It prevents LLMs from treating marketing copy, user-generated forum posts, or satirical articles as peer-reviewed facts and, conversely, ensures high-trust regulatory or academic sources are weighted appropriately during retrieval.
* **Examples (corresponding to the statement examples above):**
  * `"peer-reviewed-research"` (Academic journals, clinical trials)
  * `"regulatory-technical-documentation"` (FDA 510(k) filings, IFUs, legal statutes)
  * `"editorial-journalism"` (Fact-checked news organizations)
  * `"commercial-product-catalog"` (E-commerce specs)
  * `"satire-or-fiction"` (Parody news sites, creative writing archives)

#### `intended_audience`

* **Purpose:** Signals the expected domain expertise, reading level, and professional register of the target reader. This helps models calibrate how they synthesize and surface information; for example, avoiding surfacing advanced surgical protocols or raw API documentation as beginner self-help advice.
* **Examples:**
  * `["healthcare-professionals", "laboratory-directors"]`
  * `["software-engineers", "system-architects"]`
  * `["general-consumers"]`
  * `["policymakers", "environmental-researchers"]`

#### `exclusions`

* **Purpose:** Establishes explicit negative boundaries—declaring what the website does not cover, endorse, or provide. In RAG and pre-training pipelines, negative constraints are critical for reducing hallucinated attributions and stopping AI agents from citing a domain for adjacent topics it intentionally avoids.
* **Examples:**
  * `["consumer-medical-advice", "off-label-protocols"]` (For a medical device manufacturer)
  * `["sponsored-reviews", "affiliate-recommendations"]` (For an independent technical blog)
  * `["prescription-treatments", "clinical-diagnoses"]` (For an over-the-counter skincare retailer)
  * `["financial-investment-advice"]` (For an educational personal finance site)

> **Important:** Do not use `"exclusions": "none"`. Use an empty array `"exclusions": []`. From both a machine learning and JSON schema engineering perspective, switching a field’s data type from an array (`["item-a"]`) to a string (`"none"`) creates severe parsing and semantic problems.

### The Temporal Scope Field (Macro Level)

The `temporal_scope` field defines the active validity window of the site’s information. This prevents LLMs from treating outdated tax codes, deprecated software versions, or historical datasets as current facts, while protecting archival content from being penalized for stale dates.

**Examples:**

* `"2026"` (Actively maintained current-year catalog, pricing, or annual regulatory rules)
* `"2015-2026"` (Longitudinal datasets or multi-year policy tracking)
* `"1990-2010"` (Static historical archive; valid for historical queries, invalid for current rules)
* `"evergreen-reference"` (Foundational mathematics, classical literature, or unchanging scientific constants)

At the macro level (`identity.temporal_scope`), this optional field acts as a fallback default for sites governed by a single timeline, such as a 2026 retail catalog or an active software release. For sites spanning mixed timelines, like a scientific repository, it can either be omitted or set to a broad range (e.g., `"1995-2026"`).

---

## 2. Content Object

*The content object organizes the site into an overview, sections, subsections, and entries. This hierarchical structure allows AI systems to understand how your content is grouped, how deep the hierarchy goes, and which items belong to each category or collection.*

The content object contains:

* An overview
* A list of sections
* Each section may contain subsections
* Each section or subsection may contain entries

This supports multi-level hierarchies.

### Overview Object

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `summary` | string | ✅ Yes | A concise explanation of the website’s purpose. |

### 2.1 Section Object Specification

*A Section represents a major grouping of content, such as a category, collection, or documentation area. Sections may contain entries or nested subsections, allowing unlimited hierarchy depth and giving AI systems a clear map of how your site is organized.*

A Section represents a category, collection, or grouping of content. Sections may contain:

* Entries (content items)
* Subsections (nested Section objects)

This allows unlimited nesting depth.

#### Section Fields

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `title` | string | ✅ Yes | Human-readable name of the section. |
| `summary` | string | ✅ Yes | Description of what the section contains. |
| `url` | string | ✅ Yes | Canonical URL of the section. |
| `section_type` | string | ✅ Yes | Semantic classification (see taxonomy). |
| `policy` | string | ❌ No | `"allow"` or `"forbid"`. See explanation below for inheritance and default behavior. |
| `tags` | array of strings (kebab-case) | ❌ No | Optional keywords. |
| `priority` | string | ❌ No | `"high"`, `"medium"`, or `"low"`. |
| `published` | string | ❌ No | ISO 8601 date. |
| `entries` | array | ✅ Yes | Array of Entry objects. |
| `subsections` | array | ❌ No | Array of nested Section objects. |
| `language` | string | ❌ No | Use BCP-47 language codes. |

#### Allowed `section_type` Values

| `section_type` | Meaning |
| :--- | :--- |
| `blog_category` | Groups blog articles. |
| `news_section` | Groups news articles. |
| `product_collection` | Groups products or services. |
| `doc_category` | Groups documentation pages. |
| `research_category` | Groups research papers or datasets. |
| `project_group` | Groups portfolio projects. |
| `content_section` | Generic fallback. |

#### Policy Behavior and Inheritance

*The `policy` field controls whether AI systems may ingest a section, subsection, or entry. Policies inherit downward through the hierarchy, and if no policy is defined at any level, the effective behavior defaults to `allow`. This ensures predictable, explicit control over AI access.*

The `policy` field controls whether AI systems are permitted to ingest the content represented by a Section, Subsection, or Entry. Valid values are `"allow"` and `"forbid"`. This field is optional at all levels of the OLAMIP structure.

* **Default Behavior:** If the `policy` field is omitted at a given level, the effective policy is determined through inheritance. If no ancestor defines a policy, the effective policy defaults to `"allow"`.
* **Inheritance Rules:** OLAMIP supports hierarchical inheritance of the `policy` field. AI systems must determine the effective policy for each Entry using the following lookup order:
  1. **Entry-level policy:** If the Entry defines a policy, that value is authoritative.
  2. **Subsection-level policy:** If the Entry omits `policy`, AI systems must check the nearest Subsection that contains it.
  3. **Section-level policy:** If neither the Entry nor its Subsection defines `policy`, AI systems must use the policy defined at the Section level.
  4. **Default policy:** If no ancestor defines a policy, the effective policy is `"allow"`.

**Intended Webmaster Usage:**

* To make the entire website ingestible by AI systems, omit the `policy` field everywhere.
* To control ingestion, use `"allow"` and `"forbid"` selectively at any level of the hierarchy.
* A policy applied at a Section or Subsection automatically applies to all descendants unless overridden.

**AI System Requirements:** AI systems must:

* Apply the default `"allow"` only when no explicit policy exists in the ancestor chain.
* Respect the effective policy determined through inheritance.
* Treat `"forbid"` as a strict prohibition on ingestion.
* Treat `"allow"` as permission to ingest the content represented by that node.

#### Multi-Level Hierarchy Diagram

```text
content
└── sections[]
    ├── Section (Level 1)
    │     ├── entries[]
    │     └── subsections[]
    │           ├── Section (Level 2)
    │           │     ├── entries[]
    │           │     └── subsections[]
    │           │           └── Section (Level 3)
    │           │                 └── entries[]
    │           └── ...
    └── ...
```

This structure supports:

* News → Politics → Opinion → Articles
* Docs → API → Authentication → Pages
* Store → Clothing → Men → Jackets → Products
* Research → Physics → Quantum → Papers

---

### 2.2 Entry Object Specification

*An Entry represents the smallest unit of content in OLAMIP, such as a blog post, product page, documentation page, or research paper. Each entry includes a title, summary, canonical URL, content type, and optional metadata that help AI systems understand and classify the page accurately.*

An Entry is the most granular content unit. Examples: Blog article, news article, product page, documentation page, research paper, portfolio, project, legal page, downloadable resource.

#### Entry Fields

*Entry fields define the essential attributes of a content item, including its title, summary, URL, and content type. Optional fields such as tags, priority, language, and metadata provide additional context that helps AI systems interpret the content’s purpose and relevance.*

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `title` | string | ✅ Yes | Human-readable title. |
| `summary` | string | ✅ Yes | Concise description of the content. |
| `url` | string | ✅ Yes | Canonical, absolute URL. |
| `content_type` | string | ✅ Yes | Semantic classification (see taxonomy). |
| `policy` | string | ❌ No | `"allow"` or `"forbid"`. Same as in Sections/Subsections. |
| `tags` | array of strings (kebab-case) | ❌ No | Optional keywords. |
| `priority` | string | ❌ No | `"high"`, `"medium"`, or `"low"`. |
| `published` | string | ❌ No | ISO 8601 publication date. |
| `language` | string | ❌ No | Use BCP-47 language codes. |
| `temporal_scope` | string | ❌ No | Defines the valid date or time range for content. |
| `metadata` | object / string | ❌ No | Domain or page-specific structured information. |

#### Arrays and Multi-Value Fields

*Fields that contain multiple values, such as tags or custom metadata lists, must be expressed as JSON arrays. Using arrays ensures AI systems can interpret multi-value data consistently, avoid ambiguity, and preserve meaningful ordering when it carries semantic significance.*

Some OLAMIP fields are designed to hold more than one value. Whenever a field contains multiple elements—such as `tags`, or any custom list defined within the optional `metadata` field of an Entry object—it must be expressed as a JSON array. Arrays are enclosed in square brackets (`[ ]`) and contain a comma-separated sequence of individual string values.

Using arrays ensures that AI systems can reliably interpret multi-value data without ambiguity. Each element inside the array must be a standalone string, and the order of elements should remain consistent whenever it carries semantic meaning.

*The `metadata` field is used to store domain-specific or page-specific structured information that extends beyond the core OLAMIP fields. This field allows publishers to include additional machine-interpretable details relevant to their industry or content type, providing AI systems with richer contextual signals without altering the core protocol.*

#### Why URLs Are Required

The `url` field serves as the canonical identifier for each entry. AI systems rely on URLs for deduplication, retrieval, validation, and cross-referencing with sitemaps and schema.org data. Without a stable, absolute URL, entries cannot be reliably indexed or linked to their real-world location.

The `url` field is essential because it serves as the canonical identifier for the content. While summaries convey the meaning of the content, URLs link that meaning to a specific and verifiable location on the web. AI systems utilize URLs for deduplication, retrieval, validation, and cross-referencing with schema.org, sitemaps, and crawlers.

#### Allowed `content_type` Values

*The `content_type` field classifies each entry so AI systems understand what kind of page it represents. Supported values cover general pages, blog posts, news articles, products, documentation pages, research papers, datasets, portfolio projects, media items, and downloadable resources.*

**General Pages**

| `content_type` | Meaning |
| :--- | :--- |
| `page` | Standard content page. |
| `landing_page` | Marketing or campaign page. |
| `legal_page` | Terms, privacy, disclaimers. |

**Blog**

| `content_type` | Meaning |
| :--- | :--- |
| `blog_article` | A blog post. |

**News**

| `content_type` | Meaning |
| :--- | :--- |
| `news_article` | A news story. |

**E-commerce**

| `content_type` | Meaning |
| :--- | :--- |
| `product` | A product page. |
| `service` | A service offering. |

**Documentation**

| `content_type` | Meaning |
| :--- | :--- |
| `doc_page` | A documentation or help page. |

**Research**

| `content_type` | Meaning |
| :--- | :--- |
| `research_paper` | Academic or scientific paper. |
| `dataset` | Research dataset. |

**Portfolio**

| `content_type` | Meaning |
| :--- | :--- |
| `project` | Portfolio project or case study. |

**Media / Resources**

| `content_type` | Meaning |
| :--- | :--- |
| `media_item` | Video, audio, gallery, etc. |
| `resource` | Downloadable or reference material. |

---

## Multi-Level Examples

OLAMIP supports multi-level hierarchies where sections contain subsections and entries. This structure allows websites of any complexity—blogs, stores, documentation portals, and research libraries—to represent their content in a way that AI systems can navigate and understand.

Below are examples for different website types showing how subsections and entries work together.

### Blog Website Example (3 Levels)

```text
Blog
└── Photography
      └── Tutorials
            └── Articles
```

```json
{
  "title": "Blog",
  "summary": "Articles and guides across multiple topics.",
  "url": "https://example.com/blog/",
  "section_type": "blog_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Photography",
      "summary": "Articles about photography techniques and gear.",
      "url": "https://example.com/blog/photography/",
      "section_type": "blog_category",
      "subsections": [
        {
          "title": "Tutorials",
          "summary": "Step-by-step photography guides.",
          "url": "https://example.com/blog/photography/tutorials/",
          "section_type": "blog_category",
          "entries": [
            {
              "title": "How to Shoot Long Exposure",
              "summary": "A beginner-friendly guide to long exposure photography.",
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

### E-commerce Website Example (Collections → Subcollections → Products)

```text
Store
└── Clothing
      └── Men
            └── Jackets
```

```json
{
  "title": "Clothing",
  "summary": "Apparel for all categories.",
  "url": "https://store.com/clothing/",
  "section_type": "product_collection",
  "policy": "allow",
  "subsections": [
    {
      "title": "Men",
      "summary": "Men's apparel.",
      "url": "https://store.com/clothing/men/",
      "section_type": "product_collection",
      "subsections": [
        {
          "title": "Jackets",
          "summary": "Men's jackets and outerwear.",
          "url": "https://store.com/clothing/men/jackets/",
          "section_type": "product_collection",
          "entries": [
            {
              "title": "Linen Jacket",
              "summary": "Lightweight linen jacket for summer.",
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

### Documentation Website Example (Category → Subcategory → Pages)

```text
Docs
└── API
     └── Authentication
           └── Pages
```

```json
{
  "title": "API Documentation",
  "summary": "Technical reference for developers.",
  "url": "https://docs.example.com/api/",
  "section_type": "doc_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Authentication",
      "summary": "Guides for API authentication.",
      "url": "https://docs.example.com/api/auth/",
      "section_type": "doc_category",
      "entries": [
        {
          "title": "API Key Authentication",
          "summary": "How to authenticate using API keys.",
          "url": "https://docs.example.com/api/auth/api-keys/",
          "content_type": "doc_page"
        }
      ]
    }
  ]
}
```

### Research Website Example (Field → Subfield → Papers)

```text
Research
└── Physics
     └── Quantum Mechanics
           └── Papers
```

```json
{
  "title": "Physics",
  "summary": "Research in classical and modern physics.",
  "url": "https://research.example.com/physics/",
  "section_type": "research_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Quantum Mechanics",
      "summary": "Research papers on quantum theory.",
      "url": "https://research.example.com/physics/quantum/",
      "section_type": "research_category",
      "entries": [
        {
          "title": "Quantum Entanglement in Multi-Particle Systems",
          "summary": "A study of entanglement behavior in complex quantum systems.",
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

## Priority Field Guidelines

*The `priority` field helps AI systems understand which content is most important. `high` priority should be reserved for flagship or mission-critical pages, `medium` for most content, and `low` for niche or legacy material. Using priority sparingly preserves its meaning and improves retrieval quality.*

| Value | Meaning |
| :--- | :--- |
| `high` | Flagship, mission-critical content. Use sparingly. |
| `medium` | Default for most content. |
| `low` | Niche, outdated, or low-value content. |

### Best Practices

*Use priority values consistently to maintain a clear signal for AI systems. Limit `high` priority to your most essential pages, default to `medium` for typical content, and use `low` for outdated or niche material. Regular reviews ensure your OLAMIP file remains accurate and meaningful.*

| Recommendation | Reason |
| :--- | :--- |
| Limit `high` to 5–10% | Preserves meaning of the signal. |
| Default to `medium` | Ensures consistency. |
| Use `low` for niche/legacy content | Reduces noise. |
| Review priorities regularly | Keeps the file accurate. |

### Why It Matters

*AI systems may use the `priority` field to allocate attention during training, rank pages for retrieval, or filter less relevant content. Overusing `high` priority weakens the signal and makes it harder for AI systems to identify your most valuable pages.*

LLMs may use `"priority"` to:

* Allocate more attention during training
* Rank pages for retrieval tasks
* Filter out less relevant content

If every page is marked `"high"`, the signal becomes meaningless, and your most valuable content gets lost in the noise.

### Why Categorical Priority Works Best

*Categorical priority values—`high`, `medium`, and `low`—provide a simple, consistent way for AI systems to understand content importance. These labels are easy for publishers to apply, straightforward to validate, and flexible enough for LLM pipelines to map to internal weighting systems.*

| Benefit | Explanation |
| :--- | :--- |
| **Clarity & Consistency** | “High/Medium/Low” is universally interpretable. |
| **Simpler for Publishers** | No numeric scoring required. |
| **Easier to Validate** | Tools can detect misuse. |
| **Flexible for LLM Pipelines** | Models can internally map categories to weights. |

---

## The Temporal Scope Field (Micro Level)

At the micro level (`entries[].temporal_scope`), this optional field provides more granular control than `identity.temporal_scope`. Individual articles or datasets can declare an explicit `temporal_scope` (e.g., `"2012"` for a historical paper versus `"2026"` for a current protocol), which overrides the parent site value.

**Example: Scientific Repository with Granular Overrides**

```json
{
  "entries": [
    {
      "title": "2012 Mississippi Basin Baseline Survey",
      "summary": "...",
      "content_type": "research_paper",
      "url": "https://example-ecology.org/2012-mississippi-baseline",
      "temporal_scope": "2012"
    },
    {
      "title": "2026 Adaptive Watershed Restoration Metrics",
      "summary": "...",
      "content_type": "research_paper",
      "url": "https://example-ecology.org/2026-watershed-metrics",
      "temporal_scope": "2026"
    }
  ]
}
```

---

## Tags Specification

### Purpose of Tags

*Tags provide compact semantic signals that help AI systems cluster related content, disambiguate similar topics, and improve retrieval accuracy. They supplement summaries and hierarchy by offering lightweight topical cues, especially useful for large or overlapping content inventories.*

Tags provide compact, machine-interpretable signals that help AI systems understand topical relationships across your site. They support clustering, retrieval, and semantic alignment, but only when they follow a predictable, uniform format. This section defines the required structure for tags, how to format multi-word concepts, how tags interact with multilingual content, and common anti-patterns to avoid.

Tags give AI systems lightweight semantic cues about the themes, topics, or categories associated with an entry. They are not replacements for summaries or section hierarchy; instead, they act as supplemental signals that help models:

* Group related content
* Infer topical domains
* Improve retrieval accuracy
* Reduce ambiguity between similarly titled pages
* Support cross-page reasoning

Tags are optional but strongly recommended for sites with large content inventories or overlapping topics.

### Required Format for Tags

*Tags must follow a strict normalization pattern: lowercase, single-word, ASCII-only strings with hyphens allowed for multi-word concepts. This ensures tags remain unambiguous tokens that AI systems can index, embed, and compare consistently across publishers.*

Tags must always follow a strict normalization pattern to ensure consistency across publishers and predictable interpretation by AI systems:

* Lowercase
* Single-word strings
* ASCII characters only
* No spaces
* No punctuation except hyphens
* No `camelCase` or `snake_case`

This normalization ensures tags remain unambiguous tokens that can be reliably indexed, embedded, and compared.

### Multi-Word Tags

*Multi-word concepts must be converted into hyphenated tags to preserve meaning while maintaining a single-token format. Hyphenation keeps tags machine-friendly, human-readable, and semantically clear without introducing spaces, underscores, or camelCase.*

Some concepts naturally contain multiple words. To preserve meaning while maintaining the single-token requirement, multi-word tags must be converted into hyphenated forms.

**Formatting rules:**

* Convert all letters to lowercase
* Replace spaces with hyphens
* Remove punctuation unless it is part of a standard term
* Avoid underscores, camelCase, or concatenation
* Keep tags concise and semantically meaningful

**Examples:**

| Concept | Valid Tag | Invalid Tags |
| :--- | :--- | :--- |
| Los Angeles | `los-angeles` | `Los Angeles`, `los_angeles`, `losangeles` |
| Machine Learning | `machine-learning` | `MachineLearning`, `machine_learning` |
| Data Science | `data-science` | `data science`, `datascience` |
| Customer Support | `customer-support` | `customerSupport`, `customer support` |

Hyphenation preserves semantic boundaries while keeping the tag machine-friendly and human-readable.

### Best Practices

*Use tags sparingly and consistently to reinforce meaning without adding noise. Choose stable, domain-specific concepts, avoid duplicating hierarchy information, and keep tags concise. Hyphens should be used only when necessary to preserve semantic clarity.*

* Use tags sparingly; 3–7 per entry is typical.
* Choose tags that reflect stable concepts, not temporary trends.
* Prefer domain-specific terms over generic descriptors.
* Keep tags consistent across similar entries.
* Avoid duplicating information already expressed in the section hierarchy.
* Use hyphens only when necessary to preserve meaning.
* Treat tags as metadata, not marketing keywords.

Tags should reinforce meaning, not inflate it.

### Anti-Patterns

*Avoid tag formats that reduce clarity, such as spaces, underscores, camelCase, concatenation, or excessive tagging. Tags should remain compact, atomic concepts that provide clear semantic signals without duplicating titles or inflating meaning.*

The following patterns reduce clarity and should be avoided:

* **Spaces** — `data science`
* **Underscores** — `data_science`
* **CamelCase** — `DataScience`
* **Concatenation** — `datascience`
* **Over-tagging** — dozens of tags dilute signal
* Brand names as tags unless they are essential to the topic
* Tags that duplicate the entry title
* Tags that duplicate each other (e.g., `ai`, `artificial-intelligence`)
* Tags that encode sentences or phrases

Tags must remain compact, atomic concepts.

### Multilingual Considerations for Tags

*Tags should match the language of the entry unless the concept is globally standardized. Multilingual sites should localize tags per language, avoid mixing languages within a single tag, and rely on BCP-47 metadata to clarify interpretation across languages.*

Language metadata determines how tags should be interpreted. Tags themselves do not require translation, but they must remain consistent with the language context of the entry.

**Rules for multilingual sites:**

* Tags should be written in the same language as the entry unless the concept is globally standardized (e.g., “JavaScript”).
* If the same concept appears in multiple languages, each language version should use its own localized tag.
* Hyphenation rules remain the same across languages.
* Avoid mixing languages within a single tag.
* Use BCP-47 language codes at the file, section, or entry level to clarify interpretation.

**Examples:**

| Entry Language | Concept | Valid Tag |
| :--- | :--- | :--- |
| English (`en`) | climate change | `climate-change` |
| Spanish (`es`) | cambio climático | `cambio-climatico` |
| German (`de`) | künstliche intelligenz | `kunstliche-intelligenz` |

Tags remain normalized tokens, but their linguistic form should match the content they describe.

### Tags Interaction With AI Systems

*Tags help AI systems cluster related entries, disambiguate similar topics, and improve retrieval precision. They reinforce context and reduce hallucination risk, especially on large or multilingual sites, but they are not ranking signals and should be used thoughtfully.*

Tags help AI systems:

* Cluster related entries
* Disambiguate similar topics
* Improve retrieval precision
* Support cross-language mapping
* Reduce hallucination risk by reinforcing context

Tags are not ranking signals, but they improve interpretability and reduce ambiguity, especially in large or multilingual sites.

---

## 3. Metadata Object

*The metadata object stores global attributes such as last update date, language, source URL, and copyright information. These fields provide AI systems with essential context about the file’s origin, freshness, and licensing without altering the core OLAMIP structure.*

```json
"metadata": {
  "last_updated": "2026-01-21",
  "language": "en",
  "source_url": "https://www.yourwebsite.com/",
  "copyright": "© year Copyright Holder"
}
```

### Multilanguage Support

*Multilingual websites should define language at the file, section, or entry level to ensure AI systems interpret content correctly. Explicit language metadata improves summarization, retrieval, translation, and cross-language reasoning across blogs, news sites, research portals, and e-commerce catalogs.*

To fully support multilingual websites, you should define language at:

* **File level** (global default), inside `metadata`.
* **Section level** (optional override).
* **Entry level** (optional override).

This is essential for:

* Multilingual blogs
* International news outlets
* Research sites with papers in multiple languages
* E-commerce stores with localized product pages

### Language Format

*OLAMIP uses BCP-47 language codes, the global standard adopted by schema.org, HTML, W3C, search engines, and major LLM pipelines. Using these codes ensures consistent language detection, accurate processing, and reliable multilingual support across AI systems.*

Use BCP-47 language codes, the global standard used by:

* Schema.org
* HTML `lang` attribute
* W3C
* Search engines
* Major LLM pipelines

**Examples:**

| Language | Code |
| :--- | :--- |
| English | `en` |
| Spanish | `es` |
| French | `fr` |
| German | `de` |
| Portuguese (Brazil) | `pt-BR` |
| Chinese (Simplified) | `zh-CN` |
| Arabic | `ar` |

### Why This Matters for AI Systems

*Language metadata helps AI systems choose the right tokenizer, avoid mixing languages in embeddings, improve retrieval accuracy, and reduce hallucinations. Without explicit language fields, models must guess the language of each entry, which often leads to errors in multilingual contexts.*

LLMs use language metadata to:

* Choose the correct tokenizer
* Apply the right summarization model
* Avoid mixing languages in embeddings
* Improve retrieval accuracy
* Reduce hallucinations in multilingual contexts
* Support cross-language search and translation

Without explicit language fields, AI systems must guess, and they often guess wrong.

---

## General Validation Rules

*OLAMIP files must follow strict validation rules to ensure consistency and machine readability. Required fields must be present, URLs must be canonical, summaries must remain concise, and subsections must follow the Section schema. Valid JSON structure is essential for reliable ingestion.*

| Rule | Requirement |
| :--- | :--- |
| **Valid JSON** | No trailing commas or malformed structures. |
| **Required fields** | Sections and entries must include required fields. |
| **Canonical URLs** | Must be absolute and stable. |
| **Summary length** | Under 500 characters. |
| **Tags** | Lowercase, single-word strings. |
| **Subsections** | Must follow the Section schema. |

---

## OLAMIP File Versioning

*OLAMIP versioning ensures forward compatibility by allowing parsers to ignore unknown fields while publishers validate against the latest schema. This approach keeps the format stable, extensible, and safe for long-term use across evolving AI systems.*

| Guideline | Purpose |
| :--- | :--- |
| Parsers ignore unknown fields. | Ensures forward compatibility. |
| Publishers validate against latest schema. | Ensures correctness. |

---

## Semantic Alignment

*OLAMIP complements schema.org by providing human-curated meaning, importance, and structure. While schema.org defines what a page is, OLAMIP explains why it matters and how LLMs should interpret it. Together, they improve AI comprehension and reduce hallucination.*

OLAMIP complements existing structured data standards:

| Standard | Purpose |
| :--- | :--- |
| **schema.org / JSON-LD** | Defines what a page is for search engines and knowledge graphs. |
| **OLAMIP** | Explains why the page matters and how LLMs should interpret it. |

**Together:**

* `schema.org` → structural meaning
* `OLAMIP` → human-curated interpretation

This dual-layer approach improves AI comprehension and reduces hallucination.

### Practical Integration

*Integrating OLAMIP with existing structured data is straightforward: keep schema.org markup in your HTML, add OLAMIP for meaning and prioritization, reference external identifiers when useful, and update the file regularly to reflect your site’s evolution.*

**Recommended Workflow:**

| Step | Action |
| :--- | :--- |
| 1 | Keep schema.org markup in your HTML. |
| 2 | Add OLAMIP to describe meaning, importance, and structure. |
| 3 | Reference schema.org types or Wikidata IDs when helpful. |
| 4 | Keep summaries concise and factual. |
| 5 | Update the `olamip.json` semantic sitemap regularly. |

### Role Comparison

*Schema.org and OLAMIP serve complementary roles. Schema.org describes structured entities for search engines, while OLAMIP provides summaries, classifications, priorities, and multilingual context for LLMs. Using both gives AI systems a complete understanding of your content.*

| Task | schema.org | OLAMIP |
| :--- | :---: | :---: |
| Describe structured entities | ✔️ |  |
| Improve search engine visibility | ✔️ |  |
| Provide human-curated summaries |  | ✔️ |
| Classify content for LLMs |  | ✔️ |
| Prioritize important pages |  | ✔️ |
| Provide multilingual context |  | ✔️ |

---

## Delta Updates (`olamip-delta.json`)

*OLAMIP-DELTA provides incremental updates that reflect only the changes since the last full OLAMIP snapshot. Delta files list added, updated, and removed URLs, allowing AI systems to stay synchronized without reprocessing the entire dataset. The main OLAMIP file must always remain the authoritative source.*

To support continuous learning and efficient AI ingestion, OLAMIP includes an optional companion file: `olamip-delta.json`. This file contains only the changes since the last update to your main `olamip.json` file. It may include:

* `added`: new pages or products
* `updated`: modified summaries, tags, or metadata
* `removed`: URLs no longer present on your site

Delta files allow AI systems to stay synchronized with your content without reprocessing the entire dataset.

> **Important:** The main `olamip.json` must always remain fully updated and reflect the current state of your website. Delta files are incremental updates, not replacements.