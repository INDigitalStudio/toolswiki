# Open Knowledge Format (OKF)

**Category:** specs
**Status:** active
**Added:** 2026-06-17
**Last verified:** 2026-06-17
**Tags:** spec, knowledge-graph, data-sharing
**Type:** reference
**Level:** intermediate

## Description

Open Knowledge Format (OKF) is a vendor-neutral, agent-readable specification for packaging curated knowledge. A bundle is a directory of markdown concept files with YAML frontmatter; the only required structured field is `type`. OKF is designed to be produced by humans, metadata exports, or enrichment agents and consumed by viewers, search indexes, or other agents without a translation layer.

## Key Features

- **Just markdown + YAML frontmatter** — no SDK, runtime, or proprietary account required.
- **File path as identity** — concepts are linked with normal markdown links, forming a knowledge graph.
- **Producer/consumer independence** — human-authored bundles and LLM-generated bundles share the same format.
- **Minimal opinions** — only `type` is required; producers define their own content models.
- **Versioned and backward-compatible** — v0.1 is intentionally small and designed to grow.

## Example Bundle

```text
sales/
├── index.md
├── datasets/
│   ├── index.md
│   └── orders_db.md
├── tables/
│   ├── index.md
│   ├── orders.md
│   └── customers.md
└── metrics/
    ├── index.md
    └── weekly_active_users.md
```

Concept files use YAML frontmatter for structured fields and markdown for narrative content:

```yaml
---
type: BigQuery Table
title: Orders
description: One row per completed customer order.
resource: https://console.cloud.google.com/bigquery?p=acme&d=sales&t=orders
tags: [sales, revenue]
timestamp: 2026-05-28T14:30:00Z
---
```

## Links

- [OKF spec and reference implementations](https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/main/okf)
- [Google Cloud Knowledge Catalog repository](../sources/knowledge-catalog-repo.md)
- [Google Cloud blog announcement](../sources/open-knowledge-format-blog.md)
- [Google Cloud Knowledge Catalog](https://cloud.google.com/blog/products/data-analytics/introducing-the-google-cloud-knowledge-catalog)
- [Karpathy LLM Wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

## Related Pages

- [Ingest Skill](../skills/ingest.md)
- [Query Skill](../skills/query.md)
- [Lint Skill](../skills/lint.md)
- [Glossary](../glossary.md)
- [Google Cloud Knowledge Catalog](../sources/knowledge-catalog-repo.md)
