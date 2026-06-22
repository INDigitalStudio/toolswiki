# Tools Wiki

A structured, AI-maintained knowledge base of AI tools and related developer tools.

## Location

- GitHub: https://github.com/INDigitalStudio/toolswiki
- Local: `/Users/ima/aitools/toolswiki`

## Agent skill

This repository includes its own ingest skill at `.agents/skills/toolswiki/SKILL.md` so any agent that can read `.agents/skills/` can locate and use it.

To ingest a URL or inbox document:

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

This repo follows the DOX self-documenting AGENTS.md framework. Agents must read the applicable AGENTS.md chain before editing. The root [`AGENTS.md`](AGENTS.md) contains the full wiki schema.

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
