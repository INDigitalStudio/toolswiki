# Pi Interactive Subagents

**Category:** orchestration
**Status:** active
**Added:** 2026-07-09
**Last verified:** 2026-07-09
**Tags:** subagents, orchestration, pi, multiplexer
**Type:** reference
**Level:** intermediate

## Description

Pi Interactive Subagents provides async subagent capabilities for Pi — spawn, orchestrate, and manage sub-agent sessions in multiplexer panes without blocking the main agent loop. It integrates with cmux, tmux, zellij, and WezTerm, giving each subagent its own pane for isolated execution and live visibility.

## Key Features

- **Async subagents** — spawn and manage sub-agents without blocking the main agent loop
- **Multiplexer integration** — supports cmux, tmux, zellij, and WezTerm for pane-based isolation
- **Non-blocking** — subagents run independently, main agent continues working
- **5 bundled agents** — planner, scout, worker, reviewer, visual-tester
- **caller_ping** — subagents can signal the parent agent when they need attention
- **subagent_resume** — resume and inspect completed subagent output

## Links

- [GitHub](https://github.com/hazat/pi-interactive-subagents)
- [Source Summary](../sources/pi-interactive-subagents-repo.md)

## Related Pages

- [Orchestration Index](index.md)
- [Pi](../ai-coding-agents/pi.md)
- [cmux](../terminals/cmux.md)
- [Glossary](../glossary.md)
