# Accordion

**Category:** ecosystem
**Status:** active
**Added:** 2026-06-29
**Last verified:** 2026-06-29
**Tags:** context, compaction, pi-extension, folding
**Type:** reference
**Level:** advanced

## Description

A pi extension for intelligent context management. Accordion renders the agent's entire context window as a grid of colored, token-weighted blocks (the Map) and lets you fold and unfold context sections like an accordion — reversibly, instead of the lossy compaction that throws information away. It ships with interchangeable Conductors (automatic fold/unfold strategies), the strongest being Thermocline, which uses a 500M parameter model's attention to rank block relevance and decide what to fold. The desktop app is built with Tauri + SvelteKit. Every folded block gets a deterministic `{#code FOLDED}` digest the agent can recall as a tool result, so nothing is permanently lost.

## Key Features

- Context Map view — entire context window as a grid of token-weighted colored blocks
- Reversible folding — fold and unfold sections instead of lossy compaction
- Conductors — interchangeable auto fold/unfold strategies; Thermocline uses a 500M parameter model's attention to rank block relevance
- Involvement locks and consent gates — user controls what gets folded
- Live link to pi sessions — real-time context view alongside the running agent
- Protected working tail (~20k tokens) — always-unfolded working set preserved
- LLM-generated summaries cached once — no repeated generation cost

## Links

- [GitHub](https://github.com/a-Fig/Accordion)
- [Source Summary](../sources/accordion-repo.md)

## Related Pages

- [Pi Coding Agent](../ai-coding-agents/pi-coding-agent.md)
- [Glossary](../glossary.md)