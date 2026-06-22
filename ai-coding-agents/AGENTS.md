# AI Coding Agents Category — DOX Contract

## Purpose

Category pages for coding agents that interpret natural-language instructions, plan multi-step edits, and execute them across a codebase.

## Ownership

- `index.md` — category index.
- Entity pages such as `claude-code.md`, `codex-cli.md`, `opencode.md`, `pi.md`, `stitch.md`, `github-copilot.md`.
- Exemplar for this category: `claude-code.md`.

## Local Contracts

- Every entity page must use the entity-page frontmatter and sections defined in the root `AGENTS.md`: `Category`, `Status`, `Added`, `Last verified`, `Tags`, `Type`, `Level`.
- Entity pages must link to a source summary in `sources/` when one exists.
- Cross-link to sibling agents and related tools (terminal, ecosystem, skills) using exact page titles as link text.
- `index.md` must list every page in the category with a one-line description and link to the master index, overview, glossary, and related categories.

## Work Guidance

- Before adding a new agent, read `index.md` and the exemplar `claude-code.md` to match tone and depth.
- Choose the category by comparing the agent against the category summaries in root `AGENTS.md`; if it is primarily a coding assistant, it belongs here.
- After creating/updating a page, bump `Last verified`, update `index.md`, and update the master `index.md`.

## Verification

- Run the Lint Workflow from root `AGENTS.md`: dead links, orphans, frontmatter, related pages, and bumped `Last verified` dates.

## Child DOX Index

None.
