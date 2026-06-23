# ponytail Repository

**Category:** sources
**Type:** reference
**Level:** all
**Origin:** url
**Added:** 2026-06-17
**Raw:** https://github.com/DietrichGebert/ponytail

## Summary

`DietrichGebert/ponytail` is a reusable skill/ruleset that pushes coding agents toward the smallest correct implementation first via a six-rung "lazy ladder" (YAGNI → stdlib → native feature → existing dependency → one line → minimum that works). It ships adapters or rule files for Claude Code, Codex, GitHub Copilot CLI, Pi, OpenCode, Gemini/Antigravity, OpenClaw, Cursor, Windsurf, Cline, Kiro, and other agent surfaces. Current benchmark notes in the repository report a mean ~54% LOC reduction (with larger reductions on over-build-prone tasks), plus lower token/cost/runtime against a no-skill baseline in the referenced agentic benchmark setup.

## Key Entities

- [ponytail](../skills/ponytail.md)
- [Caveman](../skills/caveman.md)
- [Token Optimization](../glossary.md)

## Notable Links

- [Repository](https://github.com/DietrichGebert/ponytail) — ruleset, skills, benchmarks, agent adapters
- [Agent portability](https://github.com/DietrichGebert/ponytail/blob/main/docs/agent-portability.md) — file-to-agent mapping matrix
- [Benchmarks](https://github.com/DietrichGebert/ponytail/tree/main/benchmarks) — reproducible promptfoo suite
- [Agentic benchmark writeup](https://github.com/DietrichGebert/ponytail/blob/main/benchmarks/results/2026-06-18-agentic.md) — methodology and per-task results
- [Examples](https://github.com/DietrichGebert/ponytail/tree/main/examples) — before/after code samples
