# oMLX Repository

**Category:** sources
**Type:** reference
**Level:** all
**Origin:** url
**Added:** 2026-07-03
**Raw:** https://github.com/jundot/omlx

## Summary

`jundot/omlx` is an LLM inference server optimized for Apple Silicon, featuring continuous batching and tiered KV caching (hot RAM + cold SSD). It exposes OpenAI- and Anthropic-compatible APIs (`/v1/chat/completions`, `/v1/messages`, `/v1/embeddings`, `/v1/rerank`) on `http://localhost:8000`. A native Swift/SwiftUI macOS menu bar app manages the server without a terminal. Key features include multi-model serving with LRU eviction, model pinning, per-model TTL, per-model settings and profiles, VLM/OCR support, built-in chat UI, model downloader from HuggingFace, one-click integrations with OpenClaw/OpenCode/Codex/Copilot/Pi, Claude Code context-scaling optimization, and MCP tool integration. 17.4k GitHub stars, Apache 2.0, requires macOS 15.0+ and Apple Silicon (M1–M4). Installable via DMG, Homebrew (`brew tap jundot/omlx`), or from source. Built on Apple's MLX and mlx-lm; started from vllm-mlx.

## Key Entities

- [oMLX](../ecosystem/omlx.md)
- [MLX](../glossary.md)

## Notable Links

- [Repository](https://github.com/jundot/omlx) — Python server + Swift macOS app source
- [Website](https://omlx.ai) — oMLX.ai landing page
- [Benchmarks](https://omlx.ai/benchmarks) — performance benchmarks
- [Releases](https://github.com/jundot/omlx/releases) — macOS DMG downloads
- [mlx-lm](https://github.com/ml-explore/mlx-lm) — Apple's MLX LLM library (upstream dependency)