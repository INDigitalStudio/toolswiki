# NoteFlow

**Category:** ecosystem
**Status:** active
**Added:** 2026-06-25
**Last verified:** 2026-06-25
**Tags:** notes, tasks, markdown, self-hosted
**Type:** reference
**Level:** beginner

## Description

A lightweight, Markdown-based note-taking application with task management. Stores everything in a single `notes.md` file per folder. Runs locally, no cloud, no account. Features AI assist via any OpenAI-compatible endpoint, cross-folder global tasks, web archiving, file embedding sigils, image management, and autosave.

## Key Features

- One big Markdown file per folder — version-controllable with your code
- Active task tracking with inline metadata: priorities (`!p1`), due dates (`@YYYY-MM-DD`), tags (`#tag`)
- Cross-folder global tasks with SQLite-backed index
- AI assist via any OpenAI-compatible endpoint (OpenAI, Anthropic, Ollama, LM Studio, etc.)
- Web archiving: prefix URL with `+` to save self-contained local copy
- File embed sigil: `+file:path#10-25` expands to fenced code block on save
- Image lightbox, hover-to-delete, and uploaded-files panel with orphan detection
- Autosave at configurable interval, Smart Enter for list continuation
- MathJax math support (`$...$`, `$$...$$`)

## Links

- [GitHub](https://github.com/Xafloc/NoteFlow)
- [PyPI](https://pypi.org/project/noteflow/)
- [Source Summary](../sources/noteflow-repo.md)

## Related Pages

- [tududi](tududi.md)
- [Glossary](../glossary.md)
