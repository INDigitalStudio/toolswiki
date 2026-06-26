# Ponytail

**Category:** skills
**Status:** active
**Added:** 2026-06-17
**Last verified:** 2026-06-25
**Tags:** skill, token-optimizer, ruleset
**Type:** reference
**Level:** beginner

## Description

A reusable skill/ruleset that makes AI agents act like the laziest senior engineer: write the smallest correct solution first. Now works with 14 agents. ~54% less code, ~22% fewer tokens, ~20% cheaper, ~27% faster on real agentic benchmarks. Ships as plugins, rules, and skills for Claude Code, Codex, GitHub Copilot CLI, Pi, OpenCode, Gemini/Antigravity, OpenClaw, Cursor, Windsurf, Cline, Kiro, and more.

## Key Features

- Always-on "lazy ladder": YAGNI, stdlib, native platform, existing dependency, one line, minimum that works
- Trust-boundary validation, error handling, security, and accessibility are never skipped
- Commands: `/ponytail [lite|full|ultra|off]`, `/ponytail-review`, `/ponytail-audit`, `/ponytail-debt`, `/ponytail-help`
- Every shortcut annotated with a `ponytail:` comment naming its upgrade path
- Optional `PONYTAIL_DEFAULT_MODE` env var or `~/.config/ponytail/config.json` for session default
- OpenClaw skills: ponytail-audit, ponytail-debt, ponytail-gain, ponytail-help, ponytail-review
- Benchmarked against real Claude Code sessions on a real open-source repo (FastAPI + React)

## Installation

```bash
# Claude Code
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail

# OpenCode
{ "plugin": ["./.opencode/plugins/ponytail.mjs"] }

# Pi
pi install git:github.com/DietrichGebert/ponytail
```

For other agents see the repository's [agent portability](https://github.com/DietrichGebert/ponytail/blob/main/docs/agent-portability.md) matrix.

## Benchmarks

Current agentic benchmark notes in the repository report (against a no-skill baseline on feature-task runs):

| Metric | Improvement |
|---|---|
| Lines of code | ~54% less on average (up to ~94% in over-build cases) |
| Token usage | ~22% lower |
| Cost | ~20% lower |
| Runtime | ~27% faster |

## Links

- [Repository](https://github.com/DietrichGebert/ponytail)
- [Source Summary](../sources/ponytail-repo.md)
- [Benchmarks](https://github.com/DietrichGebert/ponytail/tree/main/benchmarks)
- [Agentic benchmark writeup](https://github.com/DietrichGebert/ponytail/blob/main/benchmarks/results/2026-06-18-agentic.md)
- [Examples](https://github.com/DietrichGebert/ponytail/tree/main/examples)

## Related Pages

- [Caveman](caveman.md)
- [Anthropics Skill Creator](anthropics-skill-creator.md)
- [The Agent Skills Directory](agent-skills-directory.md)
- [RTK](../ecosystem/rtk.md)
- [Token Optimization](../glossary.md)
