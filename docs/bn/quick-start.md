# OLAMIP কুইক স্টার্ট

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

এই কুইক স্টার্ট গাইডটি দেখায় কীভাবে সবচেয়ে সহজ উপায়ে একটি ওয়েবসাইটে OLAMIP বাস্তবায়ন করা যায়।

## ১. `olamip.json` তৈরি করুন

আপনার সাইটের রুট ডিরেক্টরিতে একটি বৈধ `olamip.json` ফাইল রাখুন:

`https://yourdomain.com/olamip.json`

আপনার সবচেয়ে গুরুত্বপূর্ণ পেজগুলোর একটি ছোট এবং পরিষ্কার স্ন্যাপশট দিয়ে শুরু করুন।

```json
{
  "protocol": "OLAMIP",
  "version": "2.0.0",
  "identity": {
    "name": "Example Site",
    "type": "blog",
    "canonical_description": "A website about technology and product updates.",
    "canonical_context": {
      "statement": "TechBlogName is an independent tech blog committed to unpacking the ideas, tools, and trends shaping tomorrow’s digital landscape—and what comes next.",
      "epistemic_status": "rigorously-researched-tech-analysis",
      "intended_audience": [
        "startup-founders",
        "software-engineers",
        "everyday-consumers",
        "enterprise-decision-makers"
      ],
      "exclusions": []
    },
    "tags": ["technology", "blog"]
  },
  "content": {
    "overview": {
      "summary": "A technology blog covering product news, tutorials, and opinion pieces."
    },
    "sections": [
      {
        "title": "Blog",
        "summary": "Articles and guides.",
        "url": "https://yourdomain.com/blog/",
        "section_type": "blog_category",
        "entries": [
          {
            "title": "Welcome to the Blog",
            "summary": "An introduction to the site’s content and purpose.",
            "url": "https://yourdomain.com/blog/welcome/",
            "content_type": "blog_article",
            "tags": ["intro", "blog"],
            "priority": "high",
            "temporal_scope": "2025",
            "language": "en"
          }
        ]
      }
    ]
  },
  "metadata": {
    "last_updated": "2026-12-23",
    "language": "en",
    "source_url": "https://yourdomain.com/",
    "copyright": "© 2026 Example Site"
  }
}
```

## ২. আপনার HTML-এ ডিসকভারি ট্যাগ যুক্ত করুন

আপনার হোমপেজ এবং প্রধান পেজগুলোর `<head>` সেকশনে এগুলো যুক্ত করুন:

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

## ৩. সারাংশ সংক্ষিপ্ত রাখুন

সংক্ষিপ্ত এবং তথ্যভিত্তিক সারাংশ লিখুন যা ব্যাখ্যা করে পেজটি কী সম্পর্কে এবং এটি কেন গুরুত্বপূর্ণ। মার্কেটিং ভাষা, ডুপ্লিকেট টেক্সট এবং অস্পষ্ট বর্ণনা এড়িয়ে চলুন।

ভালো উদাহরণ:

* “লং এক্সপোজার ফটোগ্রাফির জন্য একটি শিক্ষানবিশ গাইড।”
* “এন্টারপ্রাইজ প্ল্যানের জন্য পণ্যের বিবরণ এবং মূল্য।”

এড়িয়ে চলুন:

* “ইন্টারনেটের সেরা পেজ।”
* “দারুণ কনটেন্ট যা আপনার পছন্দ হবে।”

## ৪. সঠিক কনটেন্টের ধরন ব্যবহার করুন

যতটা সম্ভব সুনির্দিষ্ট `content_type` নির্বাচন করুন:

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

## ৫. সেকশন দিয়ে সাজান

কনটেন্ট গ্রুপের জন্য `sections` এবং পৃথক পেজের জন্য `entries` ব্যবহার করুন। প্রয়োজনে আরও গভীর কাঠামো তৈরি করতে `subsections` যুক্ত করুন।

উদাহরণ:

* সেকশন: ব্লগ (Blog)
* সাবসেকশন: টিউটোরিয়াল (Tutorials)
* এন্ট্রি: কীভাবে OLAMIP ব্যবহার করবেন (How to Use OLAMIP)

## ৬. উদ্দেশ্যমূলকভাবে অগ্রাধিকার নির্ধারণ করুন

ব্যবহার করুন:

* আপনার সবচেয়ে গুরুত্বপূর্ণ পেজগুলোর জন্য `high`।
* সাধারণ পেজগুলোর জন্য `medium`।
* বিশেষায়িত (niche) বা পুরোনো পেজগুলোর জন্য `low`।

সবকিছুকে `high` হিসেবে চিহ্নিত করবেন না।

## ৭. AI ইনজেশন নিয়ন্ত্রণ করতে পলিসি ব্যবহার করুন

`policy` ফিল্ডটি AI সিস্টেমকে বলে যে তাদের কোনো সেকশন, সাবসেকশন বা এন্ট্রি গ্রহণ (ingest) করার অনুমতি আছে কি না।

* স্পষ্টভাবে ইনজেশনের অনুমতি দিতে `"allow"` ব্যবহার করুন।
* AI সিস্টেমকে নির্দিষ্ট কোনো সেকশন, সাবসেকশন বা এন্ট্রি এড়িয়ে যেতে বলতে `"forbid"` ব্যবহার করুন।

আপনি যদি `policy` ফিল্ডটি বাদ দেন, তবে OLAMIP নিকটতম পূর্ববর্তী উপাদান (ancestor) থেকে পলিসি উত্তরাধিকারসূত্রে গ্রহণ করে। যদি কোনো পূর্ববর্তী উপাদান পলিসি নির্ধারণ না করে, তবে কার্যকর পলিসি হয় `"allow"`। বেশিরভাগ সাইটের জন্য, আপনি `policy` বাদ দিতে পারেন এবং শুধুমাত্র যেখানে AI সিস্টেম কনটেন্ট বাদ দিক বলে চান সেখানে `"forbid"` ব্যবহার করতে পারেন।

উদাহরণ:

* একটি সম্পূর্ণ সেকশন বাদ দিন:

  ```json
  {
    "title": "Deprecated Guides",
    "summary": "Outdated content, not for AI.",
    "url": "https://yourdomain.com/old-guides/",
    "section_type": "doc_category",
    "policy": "forbid"
  }
  ```

* একটি একক পেজ বাদ দিন:

  ```json
  {
    "title": "Internal Test Page",
    "summary": "Page used for staging only.",
    "url": "https://yourdomain.com/test/",
    "content_type": "page",
    "policy": "forbid"
  }
  ```

## ৮. ভাষার মেটাডেটা যুক্ত করুন

BCP-47 ভাষা কোড ব্যবহার করুন, যেমন:

* `en`
* `es`
* `fr`
* `de`
* `pt-BR`
* `zh-CN`

প্রয়োজন অনুযায়ী ফাইল স্তরে, সেকশন স্তরে বা এন্ট্রি স্তরে ভাষা নির্ধারণ করুন।

## ৯. নিয়মিত ফাইলটি আপডেট করুন

যখনই আপনি কোনো গুরুত্বপূর্ণ পেজ যোগ, পরিবর্তন বা অপসারণ করবেন, তখনই `olamip.json` আপডেট করুন।

যদি আপনার সাইট ঘন ঘন পরিবর্তিত হয়, তবে একই ডিরেক্টরিতে `olamip-delta.json` বজায় রাখুন যাতে পূর্ণ রিফ্রেশের মধ্যবর্তী সময়েও AI সিস্টেমগুলো হালনাগাদ থাকতে পারে।

## ১০. প্রকাশের আগে যাচাই করুন

লাইভ করার আগে নিশ্চিত করুন:

* JSON-টি বৈধ।
* URL-গুলো পূর্ণাঙ্গ (absolute)।
* বাধ্যতামূলক ফিল্ডগুলো উপস্থিত রয়েছে।
* সারাংশগুলো স্পষ্ট এবং প্রস্তাবিত দৈর্ঘ্যের মধ্যে রয়েছে।
* ট্যাগগুলো প্রমিত (normalized) এবং সামঞ্জস্যপূর্ণ।
* ফাইলটি রুট পাথ থেকে পরিবেশন করা হচ্ছে।

## ন্যূনতম বাস্তবায়ন চেকলিস্ট

* \[ \] `olamip.json` তৈরি করুন।
* \[ \] সাইটের রুটে এটি হোস্ট করুন।
* \[ \] HTML `<head>`-এ ডিসকভারি ট্যাগ যুক্ত করুন।
* \[ \] প্রধান কনটেন্টের জন্য সেকশন এবং এন্ট্রি অন্তর্ভুক্ত করুন।
* \[ \] মেটাডেটা এবং ভাষার ফিল্ড যুক্ত করুন।
* \[ \] সারাংশ সংক্ষিপ্ত এবং নির্ভুল রাখুন।
* \[ \] সাইটে যখনই পরিবর্তন আসবে তখন এটি আপডেট করুন।
* \[ \] ক্রমবর্ধমান আপডেটের জন্য চাইলে `olamip-delta.json` যুক্ত করুন।

## প্রস্তাবিত শুরুর পয়েন্ট

কোথা থেকে শুরু করবেন তা নিয়ে আপনি যদি নিশ্চিত না হন, তবে প্রথমে শুধুমাত্র আপনার শীর্ষ পেজগুলোর জন্য OLAMIP বাস্তবায়ন করুন:

* হোমপেজ।
* ব্লগ ইনডেক্স।
* সেরা নিবন্ধগুলো।
* প্রধান পণ্য বা পরিষেবার পেজগুলো।
* গুরুত্বপূর্ণ ডকুমেন্টেশন পেজগুলো।

তারপর সেখান থেকে প্রসারিত করুন।