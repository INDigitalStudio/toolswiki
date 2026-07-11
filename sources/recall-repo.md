# recall Repository

**Category:** sources
**Type:** reference
**Level:** all
**Origin:** url
**Added:** 2026-06-29
**Raw:** https://github.com/raiyanyahya/recall

## Summary

`raiyanyahya/recall` is a fully-local project memory system for Claude Code. It keeps a running log of sessions in `.recall/history.md` and condenses it into a resume-ready summary in `.recall/context.md` using a vendored TF-IDF + TextRank summarizer — no LLM calls, no API keys, nothing leaves your machine. It fills the gap between `CLAUDE.md` (manual instructions), `--continue` (full transcript replay), and context compaction (in-session only). Automatic capture runs via Stop/SessionEnd hooks; SessionStart surfaces `context.md` so a fresh session resumes with prior project context. Slash commands `/recall:save`, `/recall:show`, and `/recall:log` provide manual control. Secrets are redacted before anything is written to disk, and git diff stats are included in the context summary. Configuration lives in `recall.config.json` with an `auto_save_context` on-end option.

## Key Entities

- [recall](../skills/recall.md)
- [Caveman](../skills/caveman.md)
- [Ponytail](../skills/ponytail.md)
- [Glossary](../glossary.md)

## Notable Links

- [Repository](https://github.com/raiyanyahya/recall) — source, hooks, summarizer, config
- [README](https://github.com/raiyanyahya/recall/blob/main/README.md) — installation and usage