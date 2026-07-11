# peerd

**Category:** ai-coding-agents
**Status:** active
**Added:** 2026-06-29
**Last verified:** 2026-06-29
**Tags:** browser, agent, extension, byok, sandbox, p2p
**Type:** reference
**Level:** advanced

## Description

peerd is the first AI agent harness that runs entirely inside the browser. It ships as a Chrome/Firefox extension (Manifest V3) with no backend, no telemetry, and no build step — just vanilla JS. The main agent acts as an orchestrator that drives your browser tabs, spins up sandboxed compute environments (JS Notebooks, WASM Linux VMs, client-side apps), and shares what it builds peer-to-peer over WebRTC. Each environment is driven by a keyless actor sub-agent, and every action is verified against the live page. BYOK to Anthropic, OpenRouter, or Ollama. A local encrypted vault unlocks via WebAuthn/passkey, relying on the browser's own security model (V8 isolates, WebCrypto, opaque-origin iframes). Status: 0.x experimental beta.

## Key Features

- **Browser-native agent loop** — full agent loop runs inside the browser with no backend server
- **Chrome/Firefox extension (Manifest V3)** — installs as a standard browser extension
- **Sandboxed compute** — JS Notebooks, WASM Linux VMs, and client-side apps as execution environments
- **P2P WebRTC agent-to-agent communication** (preview) — agents share what they build peer-to-peer
- **BYOK to Anthropic/OpenRouter/Ollama** — bring your own API key, no intermediary
- **Local encrypted vault with WebAuthn/passkey unlock** — keys never leave the browser
- **No build step** — vanilla JS, no compilation pipeline
- **Chrome DevTools Protocol** — drives browser tabs directly for automation
- **Eval engine** — built-in testing for agent behavior

## Links

- [GitHub](https://github.com/NotASithLord/peerd)
- [Source Summary](../sources/peerd-repo.md)

## Related Pages

- [Glossary](../glossary.md)
- [Claude Code](../ai-coding-agents/claude-code.md)
- [OpenCode](../ai-coding-agents/opencode.md)
- [Pi Coding Agent](../ai-coding-agents/pi-coding-agent.md)