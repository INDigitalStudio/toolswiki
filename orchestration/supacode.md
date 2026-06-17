# Supacode

**Category:** orchestration
**Status:** active
**Added:** 2026-06-17
**Last verified:** 2026-06-17
**Tags:** terminal, agent, macOS, worktree
**Type:** reference
**Level:** intermediate

## Description

Supacode is a native macOS terminal coding-agent command center built on libghostty. It runs 50+ coding agents in parallel, each in its own isolated git worktree, so agents never step on each other. It is fully native (no Electron, no web wrappers), open source, and GitHub-native: you can open PRs, review CI checks, and resolve conflicts without leaving the terminal. Bring your own agents — Claude Code, Codex, OpenCode, any CLI agent — with no translation layer.

## Key Features

- **Fully native**: Built on libghostty; pure macOS performance, no Electron/web wrappers
- **Bring your own agents (BYOA)**: Run Claude Code, Codex, OpenCode — any CLI agent, no translation layer
- **Worktree isolation**: Every agent gets its own git worktree — no conflicts, true parallel development
- **GitHub native**: Open PRs, review CI checks, resolve conflicts in-terminal
- **50+ agents**: Run dozens of coding agents simultaneously, each isolated
- **Open source**: Fully open on GitHub; fork, read every line
- Requires macOS 26 Tahoe
- Ships an agent skills directory (e.g. `using-tuist-generated-projects`) under `.agents/skills/`

## Installation

### Direct download

Download the beta DMG from [supacode.sh/download/latest/supacode.dmg](https://supacode.sh/download/latest/supacode.dmg).

### Homebrew

```bash
brew install supacode
```

## Links

- [Website](https://supacode.sh/)
- [Repository](https://github.com/supabitapp/supacode)
- [Releases](https://github.com/supabitapp/supacode/releases)
- [Docs](https://docs.supacode.sh)
- [@khoiracle](https://x.com/khoiracle)
- [Source Summary](../sources/supacode-repo.md)

## Related Pages

- [zmx](../terminals/zmx.md) — Zig terminal session attach/detach tool
- [Orchestration Index](../orchestration/index.md)
- [Glossary](../glossary.md)
