# Brain Map

**Category:** skills
**Status:** active
**Added:** 2026-06-29
**Last verified:** 2026-06-29
**Tags:** knowledge-map, obsidian, visualization, skill, markdown
**Type:** reference
**Level:** beginner

## Description

A Python skill that generates an interactive HTML knowledge map from a folder of Markdown notes — an Obsidian vault or gbrain export. Produces a self-contained HTML file with a force-directed graph colored by theme (top-level folders), a scrubbable growth timeline with Play animation, and a click-to-inspect detail panel. Reads YAML frontmatter (tags, created), `[[wikilinks]]`, and folder structure for theme/type classification. Ships with a prebuilt demo (992 fictional notes) so you can explore with zero setup. Works standalone or as an installable agent skill for Claude Code, OpenAI Codex, Cursor, Gemini CLI, and OpenClaw. Pairs with the save-note skill for a capture-then-visualize workflow.

## Key Features

- **Force-directed graph** — nodes colored by theme (top-level folders), edges from `[[wikilinks]]`
- **Growth timeline** — scrubbable slider with Play animation showing how the knowledge base grew over time
- **Click-to-inspect detail panel** — see tags, created date, backlinks, and note content for any node
- **Filter by theme/type** — live counts update as you filter
- **Search highlighting** — find notes and highlight matching nodes in the graph
- **Responsive** — works down to phone screens
- **Optional networkx** — builder auto-detects networkx/numpy/scipy for pre-computed layout
- **Prebuilt demo** — 992 fictional notes, zero setup required
- **Agent skill install** — one command for Claude Code, Codex, Cursor, Gemini CLI, OpenClaw
- **Pairs with save-note skill** — capture notes with save-note, visualize with brain-map

## Links

- [GitHub](https://github.com/vladignatyev/brain-map-skill)
- [Source Summary](../sources/brain-map-repo.md)

## Related Pages

- [Glossary](../glossary.md)
- [Caveman](caveman.md)
- [Loop Library](loop-library.md)