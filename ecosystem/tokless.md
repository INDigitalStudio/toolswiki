# tokless

**Category:** ecosystem
**Status:** active
**Added:** 2026-06-17
**Last verified:** 2026-06-25
**Tags:** token-optimizer, cli, installer
**Type:** reference
**Level:** beginner

## Description

One Go CLI that installs and updates every token-saving plugin for AI coding agents. `tokless` wires RTK, Caveman, CodeGraph, and Context-Mode into Claude Code, OpenCode, Codex, and Antigravity without changing how each plugin behaves. Cross-platform: macOS, Linux, Windows.

## Key Features

- One command installs four token-saving tools from their official sources.
- Supports Claude Code, OpenCode, Codex, and Antigravity.
- `tokless update` shows version diffs and upgrades the bundle.
- `tokless doctor` reports wiring status and warnings.
- `--agents` flag limits install to a subset of agents.
- `--dry-run` previews changes without writing files.

## Installation

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/HoangP8/tokless/main/scripts/install.sh | bash

# Windows (PowerShell)
irm https://raw.githubusercontent.com/HoangP8/tokless/main/scripts/install.ps1 | iex
```

After installing, restart the agents so they load the new config.

## Links

- [GitHub](https://github.com/HoangP8/tokless)
- [Source Summary](../sources/tokless-repo.md)

## Related Pages

- [RTK](rtk.md)
- [Caveman](../skills/caveman.md)
- [snip](snip.md)
- [tok](tok.md)
- [ntk](ntk.md)
- [Token Reduction Proxy](../glossary.md)
