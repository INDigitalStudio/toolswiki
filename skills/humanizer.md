# humanizer

**Category:** skills
**Status:** active
**Last verified:** 2026-07-09
**Tags:** writing, humanizer, skill, ai-detection
**Type:** reference
**Level:** beginner

## Description

A portable agent skill that removes signs of AI-generated writing from text, making it sound more natural and human. Ships as plain Markdown `SKILL.md` and runs in any harness that supports skill-style instructions. Based on Wikipedia's "Signs of AI writing" guide maintained by WikiProject AI Cleanup. Detects 33 patterns across content, language, style, communication, and filler/hedging categories. Includes voice calibration from user writing samples, a final AI-generated audit pass, and a second rewrite to ensure output reads naturally.

## Key Features

- 33 detected patterns with before/after examples across five categories (content, language, style, communication, filler/hedging)
- Voice calibration from user writing samples to match target tone and register
- Cross-agent install via `npx skills add blader/humanizer`
- Claude Code plugin marketplace install supported
- Two-pass rewrite: audit against all patterns, then fix with a second rewrite
- Final AI-generated audit pass verifies output no longer triggers detection
- Wikipedia-sourced pattern taxonomy (WikiProject AI Cleanup)
- Works in any agent harness as plain Markdown — no runtime dependency

## Links

- [GitHub](https://github.com/blader/humanizer)
- [Source Summary](../sources/humanizer-repo.md)

## Related Pages

- [Glossary](../glossary.md)
- [Best AI Humanizer Handbook](../learning/best-ai-humanizer-handbook.md)
- [Caveman](../skills/caveman.md)