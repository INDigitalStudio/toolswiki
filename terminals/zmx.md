# zmx

**Category:** terminals
**Status:** active
**Added:** 2026-06-17
**Last verified:** 2026-06-17
**Tags:** terminal, session, pty
**Type:** reference
**Level:** intermediate

## Description

zmx is a terminal session attach/detach tool written in Zig. It persists shell sessions so a process keeps running after you detach, and clients can re-attach later to restore the previous terminal state and scrollback. Multiple clients can connect to the same session simultaneously. It deliberately omits windows, tabs, and splits — the OS window manager handles those.

## Key Features

- Persist terminal shell sessions across detach/reattach
- Attach/detach from a shell session without killing it
- Native terminal scrollback (re-attaching restores prior state and output)
- Multiple clients can connect to the same session
- Send commands to a session without attaching (`zmx run`)
- Print scrollback history of a session in plain text (`zmx history`)
- Shell completions for bash, zsh, fish, and nu
- Works on macOS and Linux; built with Zig
- `ZMX_SESSION` env var and `ZMX_SESSION_PREFIX` for namespacing
- No windows, tabs, or splits — defers window management to the OS WM

## Commands

```
zmx attach <name> [command...]    Attach to session, creating if needed
zmx run <name> [-d] [command...]  Send command without attaching
zmx send <name> <text...>         Send raw input to session PTY
zmx print <name> <text...>         Inject text into session display
zmx write <name> <file_path>       Write stdin to file_path through the session
zmx detach                         Detach all clients (ctrl+\ for current)
zmx list|ls [--short]              List active sessions
zmx kill <name>... [--force]       Kill session and all attached clients
zmx history <name> [--vt|--html]   Output session scrollback
zmx wait <name>...                 Wait for session tasks to complete
zmx tail <name>...                 Follow session output
zmx completions <shell>            Shell completions (bash, zsh, fish, nu)
zmx version                        Show version and metadata
```

## Installation

### Homebrew

```bash
brew install neurosnap/tap/zmx
```

### From source

Requires Zig `v0.15`:

```bash
zig build -Doptimize=ReleaseSafe --prefix ~/.local
```

Binaries for macOS (aarch64, x86_64) and Linux (aarch64, x86_64) are published at [zmx.sh](https://zmx.sh). Unofficial packages exist for Alpine, Arch (AUR), openSUSE, and Gentoo.

## Philosophy

The argument for zmx over tmux: window/pane/split management should be the job of the OS window manager, not the terminal. Running tmux adds a redundant window manager to your dev stack and holds back modern terminal features (both the terminal emulator and tmux must support them). zmx focuses only on session persistence and defers window management upward.

## Links

- [Repository](https://github.com/neurosnap/zmx)
- [Docs](https://zmx.sh)
- [You might not need tmux](https://bower.sh/you-might-not-need-tmux)
- [zmx — intro (YouTube)](https://youtu.be/UIXj0_rhPgI)
- [zmx — AI portal (YouTube)](https://youtu.be/CV3skPYHP4Q)
- [Source Summary](../sources/zmx-repo.md)

## Related Pages

- [Supacode](../orchestration/supacode.md) — native macOS multi-agent command center, also built on libghostty
- [Terminals Index](../terminals/index.md)
- [Glossary](../glossary.md)
