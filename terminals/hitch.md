# Hitch

**Category:** terminals
**Status:** active
**Added:** 2026-06-25
**Last verified:** 2026-06-25
**Tags:** terminal, agent, proxy, sharing
**Type:** reference
**Level:** intermediate

## Description

A lightweight Rust CLI for sharing a real terminal with AI coding agents. Run `hitch` and agents get your terminal context, can run keys or commands, and inspect output. Helps with agents running duplicate dev servers, tunnels, and copy-pasting logs. Not a terminal multiplexer UI — it just proxies input/output and exposes agent-friendly commands.

## Key Features

- Share current terminal context with coding agents
- Agents can inspect output and run commands
- Ships with SKILL.md for agent integration via `npx skills`
- `hitch` to start sharing, `unhitch` or `hitch off` to stop
- macOS and Linux on arm64 or x64

## Links

- [GitHub](https://github.com/maxktz/hitch)
- [npm](https://www.npmjs.com/package/hitch-cli)
- [Source Summary](../sources/hitch-repo.md)

## Related Pages

- [zmx](zmx.md)
- [cmux](cmux.md)
- [Glossary](../glossary.md)
