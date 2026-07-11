# Recall

**Category:** skills
**Status:** active
**Added:** 2026-06-29
**Last verified:** 2026-06-29
**Tags:** memory, claude-code, local, privacy, summarizer
**Type:** reference
**Level:** intermediate

## Description

Fully-local project memory for Claude Code. Keeps a log of sessions (`.recall/history.md`) and condenses it into a resume-ready summary (`.recall/context.md`) using a local TF-IDF + TextRank summarizer — no LLM calls, no API keys, nothing leaves your machine. Fills the gap between `CLAUDE.md` (manual instructions), `--continue` (full transcript replay), and context compaction (in-session only).

## Key Features

- Local TF-IDF + TextRank summarizer (vendored, numpy optional)
- Automatic capture via Stop/SessionEnd hooks
- SessionStart surfaces `context.md` so new sessions resume with prior context
- Slash commands: `/recall:save`, `/recall:show`, `/recall:log`
- Redaction of secrets before writing to disk
- Git diff stats included in context summary
- Configurable via `recall.config.json` with `auto_save_context` on-end option
- Privacy guarantee: no network calls, nothing leaves your machine

## Links

- [GitHub](https://github.com/raiyanyahya/recall)
- [Source Summary](../sources/recall-repo.md)

## Related Pages

- [Glossary](../glossary.md)
- [Caveman](caveman.md)
- [Ponytail](ponytail.md)