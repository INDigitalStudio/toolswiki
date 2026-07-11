# Pythia

**Category:** ecosystem
**Status:** active
**Added:** 2026-07-09
**Last verified:** 2026-07-09
**Tags:** oracle, prediction, agent-tool, local-ai
**Type:** reference
**Level:** beginner

## Description

Pythia is a local AI oracle that gives agents the entire live state of the planet via one API call. It fuses 30+ free, keyless live feeds (conflict, disasters, markets, displacement, disease, unrest, cyber, weather, space, infrastructure) into a single world view and forecasts what happens next across 24h, week, month, and year horizons. Runs entirely on Ollama — no cloud, no API keys, no cost.

A four-persona swarm council (Strategist, Economist, Naturalist, Skeptic) deliberates every forecast, surfacing consensus and dissent with Brier-weighted voting. The engine tracks its own accuracy with a running scorecard (Brier score, hit rate, calibration chart) and learns from its record.

## Key Features

- **Global event awareness** — 30+ keyless live feeds covering conflict, disasters, markets, displacement, disease, unrest, cyber, weather, space, and infrastructure
- **Local inference** — runs entirely on Ollama with any installed model; no cloud dependency
- **Multi-horizon predictions** — forecasts at 24h, week, month, and year horizons with probability, reasoning, and location
- **Swarm deliberation** — four specialist personas re-score every forecast; consensus, dissent, and splits surfaced
- **Brier-weighted consensus** — persona votes weighted by actual track record
- **Agent-friendly API** — clean HTTP + JSON at `localhost:8088` with `/agent/view`, `/agent/events`, `/predictions`, `/chat`, `/state/stream` (SSE), and full OpenAPI spec
- **MCP server** — stdio MCP server for direct integration with Claude Code and any MCP client
- **Track record** — running Brier score, hit rate, calibration chart, per-horizon and per-persona accuracy
- **What-if forecasting** — `/whatif` endpoint for counterfactual scenario analysis
- **Webhook push** — outbound POSTs for high-probability forecasts and high-salience events
- **Swarm model picker** — assign different Ollama models per persona; per-model scorecard doubles as a live model bake-off

## Links

- [GitHub](https://github.com/jangles-byte/Pythia)
- [Source Summary](../sources/pythia-repo.md)

## Related Pages

- [Ecosystem Index](index.md)
- [Glossary](../glossary.md)
