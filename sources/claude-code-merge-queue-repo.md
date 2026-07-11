# funador/claude-code-merge-queue Repository

**Category:** sources
**Type:** reference
**Level:** all
**Origin:** url
**Added:** 2026-07-09
**Raw:** https://github.com/funador/claude-code-merge-queue

## Summary

`funador/claude-code-merge-queue` is a local, zero-cost merge queue for parallel Claude Code agents. It serializes landings, tests before merge, and keeps history clean — all without a remote CI dependency. Written in TypeScript under the MIT license with 297 stars. Features include build-lock (prevents concurrent builds from colliding), land (FIFO merge with pre-merge testing), sync (keeps branches up to date with main), promote (fast-track urgent changes), preview (dry-run what would land), a pre-push hook (catches conflicts before push), and a crash-safe queue-lock (survives agent crashes without corrupting state).

## Key Entities

- [Claude Code Merge Queue](../orchestration/claude-code-merge-queue.md)

## Notable Links

- [Repository](https://github.com/funador/claude-code-merge-queue) — TypeScript source, MIT license, 297 stars
