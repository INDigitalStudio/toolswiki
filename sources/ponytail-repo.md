# ponytail Repository

**Category:** sources
**Type:** reference
**Level:** all
**Origin:** url
**Added:** 2026-06-17
**Raw:** https://github.com/DietrichGebert/ponytail

## Summary

`DietrichGebert/ponytail` is a multi-agent ruleset and skill package that trains coding agents to write the smallest correct implementation first. It ships as plugins for Claude Code, Codex, GitHub Copilot CLI, Pi, OpenCode, Gemini/Antigravity, and OpenClaw, plus rule files for Cursor, Windsurf, Cline, Kiro, and GitHub Copilot. Agents follow a six-rung "lazy ladder" (YAGNI → stdlib → native feature → existing dependency → one line → minimum that works) before adding code. Benchmarks claim 80–94% less code, 3–6× faster latency, and 42–75% lower Claude API cost compared with a no-skill baseline.

## Key Entities

- [ponytail](../skills/ponytail.md)
- [Caveman](../skills/caveman.md)
- [Token Optimization](../glossary.md)

## Notable Links

- [Repository](https://github.com/DietrichGebert/ponytail) — ruleset, skills, benchmarks, agent adapters
- [Agent portability](https://github.com/DietrichGebert/ponytail/blob/main/docs/agent-portability.md) — file-to-agent mapping matrix
- [Benchmarks](https://github.com/DietrichGebert/ponytail/tree/main/benchmarks) — reproducible promptfoo suite
- [Examples](https://github.com/DietrichGebert/ponytail/tree/main/examples) — before/after code samples
