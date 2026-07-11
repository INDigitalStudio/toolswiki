# Chief

**Category:** ecosystem
**Status:** active
**Added:** 2026-07-09
**Last verified:** 2026-07-09
**Tags:** attention, agent, orchestration
**Type:** reference
**Level:** intermediate

## Description

Chief is a local-first attention management layer for AI agents. It sits between you and everything that wants your attention — agents, heartbeats, CI, RSS, watchers. Everything flows into it; it thinks for itself; then it does exactly one of three things: interrupt you (only when worth it), dispatch work to your agents (and verify the result), or curate into memory.

## Key Features

- Three-stage worthiness engine: hard rules (µs) → similarity classifier (ms) → LLM judge (only when needed)
- Scene-aware timing: sleeping / deep work / meeting / commute — per-scene interrupt thresholds
- Shadow mode: first 7 days never actually interrupts, shows what it would have done
- Explainable, editable policy: everything it learns distills into a human-readable POLICY.md
- Verified dispatch: agents report "done"; Chief checks with acceptance command or LLM second opinion
- Local-first: one SQLite file + markdown under ~/.chief
- Evaluated: 326 offline tests, 200-case golden set, 100-user learning benchmark

## Links

- [GitHub](https://github.com/SmileLikeYe/agent-chief)
- [Source Summary](../sources/agent-chief-repo.md)

## Related Pages

- [Ecosystem Index](../ecosystem/index.md)
- [Glossary](../glossary.md)
