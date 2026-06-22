# DOX framework — Tools Wiki

- DOX is a self-documenting AGENTS.md hierarchy installed here
- Any agent working in this repo must follow DOX instructions across any edit
- Source of the DOX contract: https://github.com/agent0ai/dox

## Core Contract

- `AGENTS.md` files are binding work contracts for their subtrees
- Work products, source materials, instructions, records, assets, and durable docs must stay understandable from the nearest applicable `AGENTS.md` plus every parent `AGENTS.md` above it

## Read Before Editing

1. Read the root `AGENTS.md` (this file)
2. Identify every file or folder you expect to touch
3. Walk from the repository root to each target path
4. Read every `AGENTS.md` found along each route
5. If a parent `AGENTS.md` lists a child `AGENTS.md` whose scope contains the path, read that child and continue from there
6. Use the nearest `AGENTS.md` as the local contract and parent docs for repo-wide rules
7. If docs conflict, the closer doc controls local work details, but no child doc may weaken DOX

Do not rely on memory. Re-read the applicable DOX chain in the current session before editing.

## Update After Editing

Every meaningful change requires a DOX pass before the task is done.

Update the closest owning `AGENTS.md` when a change affects:

- purpose, scope, ownership, or responsibilities
- durable structure, contracts, workflows, or operating rules
- required inputs, outputs, permissions, constraints, side effects, or artifacts
- user preferences about behavior, communication, process, organization, or quality
- `AGENTS.md` creation, deletion, move, rename, or index contents

Update parent docs when parent-level structure, ownership, workflow, or child index changes. Update child docs when parent changes alter local rules. Remove stale or contradictory text immediately. Small edits that do not change behavior or contracts may leave docs unchanged, but the DOX pass still must happen.

## Hierarchy

- Root `AGENTS.md` is the DOX rail: project-wide instructions, global preferences, durable workflow rules, and the top-level Child DOX Index
- Child `AGENTS.md` files own domain-specific instructions and their own Child DOX Index
- Each parent explains what its direct children cover and what stays owned by the parent
- The closer a doc is to the work, the more specific and practical it must be

## Child Doc Shape

- Create a child `AGENTS.md` when a folder becomes a durable boundary with its own purpose, rules, responsibilities, workflow, materials, or quality standards
- Work Guidance must reflect the current standards of the project or user instructions; if there are no specific standards or instructions yet, leave it empty
- Verification must reflect an existing check; if no verification framework exists yet, leave it empty and update it when one exists

Default section order:

- Purpose
- Ownership
- Local Contracts
- Work Guidance
- Verification
- Child DOX Index

## Style

- Keep docs concise, current, and operational
- Document stable contracts, not diary entries
- Put broad rules in parent docs and concrete details in child docs
- Prefer direct bullets with explicit names
- Do not duplicate rules across many files unless each scope needs a local version
- Delete stale notes instead of explaining history
- Trim obvious statements, repeated rules, misplaced detail, and warnings for risks that no longer exist

## Closeout

1. Re-check changed paths against the DOX chain
2. Update nearest owning docs and any affected parents or children
3. Refresh every affected Child DOX Index
4. Remove stale or contradictory text
5. Run existing verification when relevant
6. Report any docs intentionally left unchanged and why

---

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
├── AGENTS.md              ← DOX rail + wiki schema
├── README.md              ← Human usage guide
├── index.md               ← Master index of all pages
├── overview.md            ← Big-picture summary and narrative
├── glossary.md            ← Domain terms and definitions
├── log.md                 ← Chronological activity log
├── tasks.md               ← Wiki maintenance task notes
├── badges.md              ← Wiki badge definitions
├── inbox/                 ← Raw ingestion input (URLs, documents, notes)
├── .agents/skills/toolswiki/ ← Agent skill package
│   └── SKILL.md
├── ai-coding-agents/      ← Coding agents (Claude Code, Codex, OpenCode, …)
├── terminals/             ← Terminal emulators, session managers, agent-native terminals
├── orchestration/         ← Multi-agent control, governance, task management
├── protocols/             ← MCP servers, context providers, inter-agent protocols
├── ecosystem/             ← Supporting tools, proxies, utilities, other dev tools
├── specs/                 ← Spec-driven development frameworks and standards
├── skills/                ← Reusable expertise, instructions, skill packages
├── learning/              ← Articles, courses, videos, talks, podcasts
│   └── paths/             ← Curated, progressive learning paths
└── sources/               ← Summaries of ingested URLs/documents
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
- From a root page to a root page: `[Glossary](glossary.md)`
- From a category subfolder to a sibling category: `[Supacode](orchestration/supacode.md)` (from a peer folder such as `terminals/` the relative form is `../orchestration/supacode.md`)
- From `sources/` to a category page: `[zmx](terminals/zmx.md)` (from `sources/` the relative form is `../terminals/zmx.md`)
- Use the exact page title as link text when possible.

---

## Slug Convention

- Lowercase, hyphenated.
- Derived from the project/repo name.
- Avoid generic words.

---

## User Preferences

- No `links.md` file: inputs are ingested directly into `sources/` and category folders.
- Wiki pages are the output layer; `inbox/` is the only raw-source folder.
- Category choice is made by comparing against each category index's Summary and Pages list.

---

## Version

Schema version: **2026-06-17**

---

## Child DOX Index

Direct children of the root:

- [`inbox/AGENTS.md`](inbox/AGENTS.md) — raw ingestion input
- [`.agents/skills/toolswiki/AGENTS.md`](.agents/skills/toolswiki/AGENTS.md) — agent skill package
- [`ai-coding-agents/AGENTS.md`](ai-coding-agents/AGENTS.md) — coding agents category
- [`terminals/AGENTS.md`](terminals/AGENTS.md) — terminal/session manager category
- [`orchestration/AGENTS.md`](orchestration/AGENTS.md) — multi-agent orchestration category
- [`protocols/AGENTS.md`](protocols/AGENTS.md) — MCP/context-provider category
- [`ecosystem/AGENTS.md`](ecosystem/AGENTS.md) — supporting tools category
- [`specs/AGENTS.md`](specs/AGENTS.md) — spec-driven development category
- [`skills/AGENTS.md`](skills/AGENTS.md) — reusable skill packages category
- [`learning/AGENTS.md`](learning/AGENTS.md) — learning resources category (contains `learning/paths/`)
- [`sources/AGENTS.md`](sources/AGENTS.md) — ingested source summaries category
