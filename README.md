# Tools Wiki

A structured, AI-maintained knowledge base of AI tools and related developer tools.

## Location

`/Users/ima/aitools/toolswiki`

## How to add a tool

Use the `toolswiki` skill with one or more URLs:

```bash
@toolswiki https://github.com/neurosnap/zmx https://supacode.sh/
```

Or drop documents/links into `inbox/` and run the skill against them.

The skill will:
1. Validate the URLs or inbox documents.
2. Create/update a source summary in `sources/`.
3. Create/update an entity page in the appropriate category folder.
4. Update indexes, glossary, and log.

There is no `links.md` file. Inputs are ingested directly.

## Wiki structure

See [`AGENTS.md`](AGENTS.md) for the full schema.

Categories:
- `ai-coding-agents` — coding agents
- `terminals` — terminal emulators and session managers
- `orchestration` — multi-agent control and governance
- `protocols` — MCP servers and context providers
- `ecosystem` — supporting tools and utilities
- `specs` — spec-driven development frameworks
- `skills` — reusable expertise and skill packages
- `learning` — articles, courses, videos, talks
- `sources` — summaries of ingested URLs/documents

## Entry points

- [`index.md`](index.md) — master index
- [`overview.md`](overview.md) — big-picture narrative
- [`glossary.md`](glossary.md) — terms
- [`log.md`](log.md) — activity log
- [`inbox/`](inbox/) — raw ingestion input
