# neurosnap/zmx Repository

**Category:** sources
**Type:** reference
**Level:** all
**Origin:** url
**Added:** 2026-06-17
**Raw:** https://github.com/neurosnap/zmx

## Summary

`neurosnap/zmx` is a terminal session attach/detach tool written in Zig. It persists shell sessions so a process keeps running after the client detaches; re-attaching restores prior terminal state and scrollback. Multiple clients can connect to the same session. It deliberately omits windows, tabs, and splits — window management is deferred to the OS window manager. The README argues this avoids the redundant window-manager stack that tmux introduces. Sponsored by pico.sh; requires Zig `v0.15` to build from source. Distributed via Homebrew (`neurosnap/tap/zmx`) and unofficial packages for Alpine, Arch (AUR), openSUSE, and Gentoo.

## Key Entities

- [zmx](../terminals/zmx.md)
- [libghostty](../glossary.md)
- [PTY (Pseudo-Terminal)](../glossary.md)

## Notable Links

- [Repository](https://github.com/neurosnap/zmx) — Zig source, build.zig, Dockerfile, Nix flake
- [Docs](https://zmx.sh) — official documentation site
- [You might not need tmux](https://bower.sh/you-might-not-need-tmux) — philosophy post cited in the README
- [zmx — intro (YouTube)](https://youtu.be/UIXj0_rhPgI) — feature walkthrough
- [zmx — AI portal (YouTube)](https://youtu.be/CV3skPYHP4Q) — AI-portal demo
