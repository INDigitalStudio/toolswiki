# Loop Engineering

**Category:** orchestration
**Status:** active
**Added:** 2026-06-29
**Last verified:** 2026-07-09
**Tags:** loops, orchestration, patterns, cli, audit
**Type:** reference
**Level:** intermediate

## Description

Loop Engineering is the practice of designing the system that prompts your AI coding agents instead of prompting them manually. The `loop-engineering` repo provides CLI tools, production loop patterns, and an MCP server to operationalise this: `loop-audit` scores your loop readiness, `loop-init` scaffolds a starter with budget and run-log, `loop-cost` estimates token spend, and `loop-sync` detects drift between your `STATE.md` and `LOOP.md`. Seven ready-to-run production patterns cover triage, PR babysitting, CI sweeping, dependency updates, changelog drafting, post-merge cleanup, and issue triage. Five building blocks — Automations/Scheduling, Worktrees, Skills, Plugins/Connectors, Sub-agents, plus Memory/State — define the architecture surface for any loop you build.

## Key Features

- **loop-audit CLI** — assesses your setup and emits a Loop Ready badge with a readiness score
- **loop-init scaffolding** — interactive starter generator with pattern and tool selection, budget limits, and run-log
- **loop-cost estimator** — projects token spend per loop before you run it
- **loop-sync** — detects drift between `STATE.md` and `LOOP.md` so loops stay grounded
- **MCP server** — pattern lookup so agents can query available loops at runtime
- **7 production loop patterns** — Daily Triage, PR Babysitter, CI Sweeper, Dependency Sweeper, Changelog Drafter, Post-Merge Cleanup, Issue Triage
- **Multi-agent examples** — Claude Code, Codex, Grok, and GitHub Actions configurations
- **Interactive showcase** — pattern picker and live demos in the browser

## Links

- [GitHub](https://github.com/cobusgreyling/loop-engineering)
- [Interactive Showcase](https://cobusgreyling.github.io/loop-engineering/)
- [Source Summary](../sources/loop-engineering-repo.md)

## Related Pages

- [Glossary](../glossary.md)
- [Loop Library](../skills/loop-library.md)
- [Supacode](../orchestration/supacode.md)
- [Herdr](../orchestration/herdr.md)