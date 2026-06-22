# Ponytail

**Category:** skills
**Status:** active
**Added:** 2026-06-17
**Last verified:** 2026-06-17
**Tags:** skill, token-optimizer, ruleset
**Type:** reference
**Level:** beginner

## Description

A reusable skill/ruleset that makes AI agents act like the laziest senior engineer: write the smallest correct solution first. Ponytail installs into Claude Code, Codex, GitHub Copilot CLI, Pi, OpenCode, Gemini/Antigravity, and OpenClaw; it also ships rule files for Cursor, Windsurf, Cline, Kiro, and GitHub Copilot.

## Key Features

- Always-on "lazy ladder": YAGNI → stdlib → native platform → existing dependency → one line → minimum that works.
- Trust-boundary validation, error handling, security, and accessibility are never skipped.
- Commands: `/ponytail [lite|full|ultra|off]`, `/ponytail-review`, `/ponytail-audit`, `/ponytail-debt`, `/ponytail-help`.
- Every shortcut is annotated with a `ponytail:` comment naming its upgrade path.
- Optional `PONYTAIL_DEFAULT_MODE` env var or `~/.config/ponytail/config.json` for session default.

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

Median across five everyday tasks on Haiku, Sonnet, and Opus, no-skill baseline vs ponytail:

| Metric | Improvement |
|---|---|
| Lines of code | 80–94% less |
| Latency | 3–6× faster |
| Claude API cost | 42–75% lower |

## Links

- [Repository](https://github.com/DietrichGebert/ponytail)
- [Source Summary](../sources/ponytail-repo.md)
- [Benchmarks](https://github.com/DietrichGebert/ponytail/tree/main/benchmarks)
- [Examples](https://github.com/DietrichGebert/ponytail/tree/main/examples)

## Related Pages

- [Caveman](caveman.md)
- [Anthropics Skill Creator](anthropics-skill-creator.md)
- [The Agent Skills Directory](agent-skills-directory.md)
- [RTK](../ecosystem/rtk.md)
- [Token Optimization](../glossary.md)
