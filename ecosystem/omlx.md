# oMLX

**Category:** ecosystem
**Status:** active
**Added:** 2026-07-03
**Last verified:** 2026-07-03
**Tags:** inference, apple-silicon, mlx, local-llm
**Type:** reference
**Level:** intermediate

## Description

oMLX is an LLM inference server optimized for Apple Silicon, featuring continuous batching and tiered KV caching (hot RAM + cold SSD). It exposes OpenAI- and Anthropic-compatible APIs so any coding agent — Claude Code, Codex, OpenCode, Copilot, Pi — can connect to locally served models without cloud dependencies. A native Swift/SwiftUI menu bar app manages the server lifecycle without a terminal. 17.4k GitHub stars, Apache 2.0.

## Key Features
- **Tiered KV Cache** — block-based KV cache with prefix sharing and Copy-on-Write across hot (RAM) and cold (SSD) tiers; cold blocks persist across server restarts
- **Continuous Batching** — concurrent request handling via mlx-lm's BatchGenerator; configurable max concurrency
- **Multi-Model Serving** — LLMs, VLMs, embedding models, and rerankers in one server with LRU eviction, model pinning, per-model TTL, and process memory enforcement
- **OpenAI + Anthropic API Compatibility** — drop-in replacement for `/v1/chat/completions`, `/v1/messages`, `/v1/embeddings`, `/v1/rerank`
- **Vision-Language Models** — multi-image chat, base64/URL/file inputs, tool calling with vision context; auto-detected OCR models (DeepSeek-OCR, DOTS-OCR, GLM-OCR)
- **Claude Code Optimization** — context scaling for smaller-context models, SSE keep-alive for long prefill
- **macOS Menu Bar App** — native Swift/SwiftUI (not Electron); start/stop/monitor server, auto-restart on crash, Sparkle auto-update
- **Admin Dashboard** — web UI at `/admin` for monitoring, model management, chat, benchmarking, per-model settings; fully offline (vendored CDN deps); multilingual (8 languages)
- **Model Downloader** — search and download MLX models from HuggingFace within the dashboard
- **One-Click Integrations** — OpenClaw, OpenCode, Codex, Copilot, Pi — configured from the admin panel
- **MCP Tool Integration** — optional MCP support via `pip install mcp`
- **Tool Calling & Structured Output** — auto-detected tool parsers for Llama, Qwen, DeepSeek, GLM, MiniMax, Mistral, Kimi K2, Longcat; JSON schema validation

## Installation
```bash
# Homebrew
brew tap jundot/omlx https://github.com/jundot/omlx
brew install omlx
omlx start

# Or download the DMG from Releases
# Or from source
pip install -e ".[mcp]"
omlx serve --model-dir ~/models
```

## Links
- [GitHub](https://github.com/jundot/omlx)
- [Website](https://omlx.ai)
- [Benchmarks](https://omlx.ai/benchmarks)
- [Source Summary](../sources/omlx-repo.md)

## Prerequisites
- macOS 15.0+ (Sequoia)
- Apple Silicon (M1/M2/M3/M4)
- Python 3.10+ (for CLI/source install)

## Related Pages
- [Osaurus](../ai-coding-agents/osaurus.md)
- [Pi Coding Agent](../ai-coding-agents/pi-coding-agent.md)
- [Glossary](../glossary.md)