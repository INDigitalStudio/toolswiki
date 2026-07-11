# jangles-byte/Pythia Repository

**Category:** sources
**Type:** reference
**Level:** all
**Origin:** url
**Added:** 2026-07-09
**Raw:** https://github.com/jangles-byte/Pythia

## Summary

`jangles-byte/Pythia` is a local AI oracle that gives agents the entire live state of the planet via one API call. It fuses two open-source projects — MiroFish (swarm-intelligence prediction engine) and Osiris (live global-intelligence globe) — into a single machine that ingests 30+ free, keyless live feeds and forecasts the future across 24h, week, month, and year horizons. Runs entirely on Ollama with no cloud, no API keys, and no cost. Written in TypeScript and Python, MIT licensed, 367 stars.

The engine exposes a machine-readable API at `http://localhost:8088` with endpoints for world state, events, predictions, chat, scorecard, and SSE streaming. Ships an MCP server for direct agent integration. Features a four-persona swarm council (Strategist, Economist, Naturalist, Skeptic) that deliberates every forecast with Brier-weighted consensus.

## Key Entities

- [Pythia](../ecosystem/pythia.md)

## Notable Links

- [Repository](https://github.com/jangles-byte/Pythia) — TypeScript + Python source, engine, overlays, MCP server
- [MiroFish](https://github.com/666ghj/MiroFish) — swarm-intelligence prediction engine Pythia is built on
- [Osiris](https://github.com/simplifaisoul/osiris) — live global-intelligence globe Pythia overlays
- [Ollama](https://ollama.com) — local LLM runtime Pythia requires
