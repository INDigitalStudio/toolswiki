---
name: toolswiki
description: Ingest one or more URLs or inbox documents into the /Users/ima/aitools/toolswiki wiki. Creates source summaries and entity pages; no links.md file is used.
---

# Tools Wiki Ingest

Use this skill to ingest URLs or `inbox/` documents directly into the Tools Wiki, a structured knowledge base for AI tools and related developer tools.

## Scope

- Repo root: `/Users/ima/aitools/toolswiki`
- Inbox: `/Users/ima/aitools/toolswiki/inbox/`
- Wiki output: root repo folder and category subfolders (`ai-coding-agents/`, `terminals/`, `orchestration/`, `protocols/`, `ecosystem/`, `specs/`, `skills/`, `learning/`, `sources/`)
- No `links.md` intermediate file; inputs are ingested directly.

## Input contract

- One or more absolute URLs (`http://` or `https://`), **or**
- One or more document paths inside `inbox/` (relative to the repo root).
- Args are space-separated.
- If no input is provided, ask for at least one URL or inbox path and stop.

## Workflow

### Phase 1: Validate
1. Validate the repo exists at `/Users/ima/aitools/toolswiki`.
2. Validate every URL format is `http` or `https`.
3. Validate every document path is inside `inbox/`.
4. Deduplicate inputs within the same invocation.

### Phase 2: Ground yourself in the live wiki
Before writing any new page, read the DOX chain and the live wiki:
1. Read `/Users/ima/aitools/toolswiki/AGENTS.md` (root DOX rail + wiki schema).
2. Walk from the root to every file or folder you expect to touch and read each `AGENTS.md` along the route.
3. Read `/Users/ima/aitools/toolswiki/index.md` (master index + ingest notes).
4. Read the target category's `index.md`.
5. Read one existing exemplar page in that category (e.g. `terminals/zmx.md`, `orchestration/supacode.md`, `skills/caveman.md`).

### Phase 3: Decide new vs update
Search the wiki (file names + page titles + source summaries) for an existing page about the same subject or URL.
- If found: update the existing source summary and entity page; bump `Last verified`.
- If not found: create new pages.

### Phase 4: Fetch and summarize
1. Read the URL content or inbox document.
2. Identify subject, category, key features, links, and related concepts.
3. Choose the category by comparing against each category index's Summary + Pages list; place the entity alongside its closest peers.

### Phase 5: Write source summary
Create/update `sources/<slug>.md` using the Sources format in `AGENTS.md`.

### Phase 6: Write/update entity page
Create/update `<category>/<slug>.md` using the category format in `AGENTS.md`.

### Phase 7: Update indexes and logs
1. Add/update the entry in the relevant `<category>/index.md`; bump its `Last verified`.
2. Add/update the entry in `index.md`; bump `Last updated` and `Last verified`.
3. Add new terms to `glossary.md` if needed; bump its `Last verified`.
4. Append an entry to `log.md`; bump its `Last verified`.
5. Update `overview.md` only if the new material changes the big picture (new category, category thesis shift, or ecosystem-wide change). If updated, bump its `Last verified`.

### Phase 8: Lint
- Dead links: every relative markdown link resolves to a real file.
- Orphans: every new page is reachable from `index.md` or a category index.
- Frontmatter: every page has `Category`, `Status`, `Added`, `Last verified`.
- Related Pages: every entity page has at least one related link.
- Last verified: every edited page was bumped.

### Phase 9: DOX closeout

1. Re-check changed paths against the DOX chain.
2. Update the closest owning `AGENTS.md` if the change affects purpose, ownership, structure, contracts, workflows, or child indexes.
3. Refresh every affected Child DOX Index.
4. Remove stale or contradictory text from any updated `AGENTS.md`.
5. Run existing verification when relevant.

### Phase 10: Report
- URLs / inbox documents processed
- Which were new vs already present
- New pages created
- Pages updated
- Category chosen per input and brief rationale
- Lint confirmation

## Guardrails

- Only operate inside `/Users/ima/aitools/toolswiki`.
- Never ingest files from the wiki root or category folders as raw sources; only `inbox/` is a raw-source folder.
- Do not create a `links.md` file.
- When editing an existing page, bump `Last verified`.
- Keep wiki structure (categories, file naming, frontmatter) consistent with `AGENTS.md` and existing pages.
- Follow the DOX framework: read the applicable `AGENTS.md` chain before editing and run a DOX closeout pass before reporting completion.

## Universal availability notes

This skill is intended to be available in OpenCode, Pi, OMP, and Copilot.

- Source of truth: `/Users/ima/.agents/skills/toolswiki/SKILL.md`
- OpenCode mirror: `/Users/ima/.config/opencode/skill/toolswiki/SKILL.md`
- Copilot mirror: `/Users/ima/.copilot/skills/toolswiki/SKILL.md`
- Pi link: `/Users/ima/.pi/agent/skills/toolswiki` -> `../../../.agents/skills/toolswiki`
- OMP reads shared skills from `.agents`.
