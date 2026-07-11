# pi-observational-memory

**Category:** ecosystem
**Status:** active
**Added:** 2026-07-09
**Last verified:** 2026-07-09
**Tags:** pi-extension, memory, observations, reflections, compaction-resilience
**Type:** reference
**Level:** intermediate

## Description

pi-observational-memory is a Pi extension that maintains agent memory across compactions, handoffs, and multi-day sessions. It continuously captures observations from the agent's environment and distills them into reflections — structured summaries that survive context compaction and session boundaries. The V3 memory model provides a `recall` tool that lets the agent retrieve past observations and reflections, making long-running agent sessions coherent despite the lossy compaction that normally erases session history.

## Key Features

- Session memory — persistent observations across compactions and handoffs
- Observations — continuous capture of agent environment and state
- Reflections — distilled structured summaries from raw observations
- Compaction resilience — memory survives lossy context compaction
- Recall tool — agent retrieves past observations and reflections on demand
- Pi extension — integrates natively with the Pi coding agent harness

## Links

- [GitHub](https://github.com/elpapi42/pi-observational-memory)
- [Source Summary](../sources/pi-observational-memory-repo.md)

## Related Pages

- [Ecosystem Index](index.md)
- [Accordion](accordion.md)
- [Glossary](../glossary.md)
