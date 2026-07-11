# peerd Repository

**Category:** sources
**Type:** reference
**Level:** all
**Origin:** url
**Added:** 2026-06-29
**Raw:** https://github.com/NotASithLord/peerd

## Summary

`NotASithLord/peerd` is the first AI agent harness native to the browser. It ships as a Chrome/Firefox extension (Manifest V3) that runs a full agent loop entirely inside the browser — no backend, no telemetry, no build step (vanilla JS). The main agent acts as an orchestrator, driving browser tabs via the Chrome DevTools Protocol and spinning up sandboxed compute environments (JS Notebooks, WASM Linux VMs, client-side apps). Each environment is driven by a keyless actor sub-agent, and every action is verified against the live page. Agents communicate peer-to-peer over WebRTC (preview feature). BYOK to Anthropic, OpenRouter, or Ollama. Local encrypted vault unlocks via WebAuthn/passkey, leveraging the browser's own security model (V8 isolates, WebCrypto, opaque-origin iframes). Status: 0.x experimental beta, 248 stars, Apache 2.0.

## Key Entities

- [peerd](../ai-coding-agents/peerd.md)

## Notable Links

- [Repository](https://github.com/NotASithLord/peerd) — browser-native agent harness extension
- [License](https://github.com/NotASithLord/peerd/blob/main/LICENSE) — Apache 2.0