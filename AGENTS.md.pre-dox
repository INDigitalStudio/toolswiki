# Tools Wiki — Agent Schema

> **Universal agent instructions.** Any AI assistant should read this file before modifying files in `/Users/ima/aitools/toolswiki`.

---

## Purpose

Tools Wiki is a structured, interlinked knowledge base of **AI tools and related developer tools**, maintained at `/Users/ima/aitools/toolswiki`.

It follows the Karpathy pattern:
1. **Inbox** — raw links, documents, and notes dropped in `inbox/`.
2. **Schema** — this file (`AGENTS.md`) defines structure, conventions, and workflows.
3. **AI-maintained wiki** — agents ingest URLs and documents, create/update pages, and keep cross-references consistent.

This wiki does **not** use a flat `links.md` dump. URLs and documents are ingested directly from `inbox/` or from skill arguments into `sources/` and the relevant category folder.

---

## Repository Layout

```
/Users/ima/aitools/toolswiki/
├── AGENTS.md              ← This schema file
├── README.md              ← Human usage guide
├── index.md               ← Master index of all pages
├── overview.md            ← Big-picture summary and narrative
├── glossary.md            ← Domain terms and definitions
├── log.md                 ← Chronological activity log
├── inbox/                 ← Raw ingestion input (URLs, documents, notes)
├── ai-coding-agents/      ← Coding agents (Claude Code, Codex, OpenCode, …)
│   └── index.md
├── terminals/             ← Terminal emulators, session managers, agent-native terminals
│   └── index.md
├── orchestration/         ← Multi-agent control, governance, task management
│   └── index.md
├── protocols/             ← MCP servers, context providers, inter-agent protocols
│   └── index.md
├── ecosystem/             ← Supporting tools, proxies, utilities, other dev tools
│   └── index.md
├── specs/                 ← Spec-driven development frameworks and standards
│   └── index.md
├── skills/                ← Reusable expertise, instructions, skill packages
│   └── index.md
├── learning/              ← Articles, courses, videos, talks, podcasts
│   └── index.md
└── sources/               ← Summaries of ingested URLs/documents
    └── index.md
```

**Rules:**
- The root `.md` files and category subfolders constitute the wiki. They are the AI-maintained output layer.
- `inbox/` is the only raw-source folder. Agents may read from `inbox/` but must never treat the root wiki files or category pages as raw sources.
- `AGENTS.md` is the single source of truth for wiki structure and conventions.
- There is no `links.md` file.

---

## Page Types

### Entity pages (`ai-coding-agents/`, `terminals/`, `orchestration/`, `protocols/`, `ecosystem/`, `specs/`, `skills/`, `learning/`)

```markdown
# <Page Title>

**Category:** <category>
**Status:** active | deprecated | experimental
**Added:** YYYY-MM-DD
**Last verified:** YYYY-MM-DD
**Tags:** tag1, tag2
**Type:** reference
**Level:** beginner | intermediate | advanced

## Description
Short paragraph explaining what it is, what it does, and why it matters.

## Key Features
- bullet list
- of notable capabilities

## Links
- [Official site](https://example.com)
- [Documentation](https://docs.example.com)
- [GitHub](https://github.com/org/repo)
- [Source Summary](../sources/<slug>.md)

## Related Pages
- [Peer Tool](../terminals/peer.md)
- [Glossary](../glossary.md)
```

### Category index pages (`<category>/index.md`)

```markdown
# <Category Name> Index

**Category:** <category>
**Status:** active
**Added:** YYYY-MM-DD
**Last verified:** YYYY-MM-DD
**Type:** index
**Level:** all
**Tags:** tag1, tag2

## Summary
One-line description of what this category contains.

## Pages
- [Page Title](page.md) — one-line description.

## Related Pages
- [Master Index](../index.md)
- [Wiki Overview](../overview.md)
- [Glossary](../glossary.md)
```

### Sources (`sources/`)

```markdown
# <Source Slug>

**Category:** sources
**Type:** reference
**Level:** all
**Origin:** inbox | url
**Added:** YYYY-MM-DD
**Raw:** https://example.com

## Summary
Brief description of what this source contains.

## Key Entities
- [Entity](../<category>/entity.md)

## Notable Links
- [Title](https://example.com) — brief note
```

---

## Categories

| Category | Scope | Exemplar |
|---|---|---|
| `ai-coding-agents` | Coding agents that interpret natural language and edit code. | `claude-code.md` |
| `terminals` | Terminal emulators, session managers, and terminals built for agentic workflows. | `zmx.md` |
| `orchestration` | Multi-agent control, governance, task management, and meta-agent frameworks. | `supacode.md` |
| `protocols` | MCP servers, context providers, and inter-agent communication standards. | `fallow.md` |
| `ecosystem` | Supporting tools, CLI proxies, utilities, and other dev tools agents invoke. | `rtk.md` |
| `specs` | Spec-driven development frameworks and standards. | `openspec.md` |
| `skills` | Reusable expertise, instructions, and skill packages that extend agent behavior. | `caveman.md` |
| `learning` | Articles, courses, videos, talks, podcasts. | `big-school-ai-dev-course.md` |
| `sources` | Summaries of ingested URLs and documents. | `zmx-repo.md` |

**How to choose a category:** read the target category's `index.md` Summary and Pages list, then place the new entity alongside its closest peers. If it genuinely spans two categories, pick the one that best describes its primary purpose and cross-link from the other.

---

## Ingest Workflow

1. **Validate input.** Confirm the repo exists. For URLs, validate `http`/`https`. For documents in `inbox/`, confirm the path is inside `inbox/`.
2. **Dedupe against the wiki.** Search the root and category folders for an existing page or source summary about the same subject/URL. If found, update it instead of duplicating.
3. **Ground yourself.** Read this schema, the master `index.md`, the target category `index.md`, and one existing exemplar page in that category.
4. **Fetch.** Read the URL content or inbox document.
5. **Summarize.** Create/update `sources/<slug>.md`.
6. **Entity page.** Create/update `<category>/<slug>.md`.
7. **Indexes.** Update the category `index.md`, the master `index.md`, and `glossary.md`. Bump `Last verified` on any page you edit.
8. **Overview (conditional).** Update `overview.md` only if the new material changes the big picture (new category, category thesis shift, or ecosystem-wide change).
9. **Log.** Append an entry to `log.md` with date, inputs, pages created/updated, category rationale, and lint confirmation.
10. **Lint.** Verify dead links, orphans, frontmatter, and Related Pages.

---

## Lint Workflow

Before finishing a wiki update, run these checks:

- **Dead links**: every relative markdown link resolves to a real file.
- **Orphans**: every new page is reachable from `index.md` or a category index.
- **Frontmatter**: every page has `Category`, `Status`, `Added`, `Last verified`.
- **Related Pages**: every entity page has at least one related link.
- **Last verified**: bump the date on every page you edit.

If any issues are found, fix them or note them in `log.md`.

---

## Cross-Linking Convention

- From a root page to a category page: `[Terminals](terminals/index.md)`
- From a category subfolder to a root page: `[Glossary](../glossary.md)`
- From a category subfolder to a sibling category: `[Supacode](../orchestration/supacode.md)`
- From `sources/` to a category page: `[zmx](../terminals/zmx.md)`
- Use the exact page title as link text when possible.

---

## Slug Convention

- Lowercase, hyphenated.
- Derived from the project/repo name.
- Avoid generic words.

---

## Version

Schema version: **2026-06-17**
