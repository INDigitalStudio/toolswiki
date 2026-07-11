# humanizer Repository

**Category:** sources
**Type:** reference
**Level:** all
**Origin:** url
**Last verified:** 2026-07-09
**Raw:** https://github.com/blader/humanizer

## Summary

`blader/humanizer` is a portable agent skill that removes signs of AI-generated writing from text, making it sound more natural and human. It ships as a plain Markdown `SKILL.md` that runs in any harness supporting skill-style instructions (Claude Code, Codex, Copilot CLI, Pi, OpenCode, Gemini, and others). The pattern taxonomy is sourced from Wikipedia's "Signs of AI writing" guide maintained by WikiProject AI Cleanup, covering 33 patterns across content, language, style, communication, and filler/hedging categories. The skill performs a two-pass rewrite — first auditing the text against all 33 patterns, then applying a second rewrite after voice calibration — and includes a final AI-generated audit pass to verify the output no longer triggers detection. MIT-licensed with ~27k stars.

## Key Entities

- [humanizer](../skills/humanizer.md)

## Notable Links

- [Repository](https://github.com/blader/humanizer) — SKILL.md, pattern taxonomy, installation instructions
- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_cleanup/Signs_of_AI_writing) — source taxonomy for the 33 detected patterns