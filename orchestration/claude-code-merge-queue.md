# Claude Code Merge Queue

**Category:** orchestration
**Status:** active
**Added:** 2026-07-09
**Last verified:** 2026-07-09
**Tags:** merge-queue, parallel, claude-code, git
**Type:** reference
**Level:** intermediate

## Description

Claude Code Merge Queue is a local, zero-cost merge queue for parallel Claude Code agents. It serializes landings, runs pre-merge tests, and keeps git history clean — all without a remote CI dependency. Designed for teams running multiple Claude Code agents in parallel who need a safe, crash-resistant way to land changes without stepping on each other.

## Key Features

- **Local merge queue** — zero-cost, no remote CI or infrastructure required
- **Build serialization** — build-lock prevents concurrent builds from colliding
- **FIFO landing** — changes land in order, preserving history and reducing conflicts
- **Crash-safe locks** — queue-lock survives agent crashes without corrupting state
- **Pre-push hook** — catches conflicts before push, reducing failed merges
- **Emergency hatch** — promote command fast-tracks urgent changes past the queue
- **Preview mode** — dry-run what would land without actually merging

## Links

- [GitHub](https://github.com/funador/claude-code-merge-queue)
- [Source Summary](../sources/claude-code-merge-queue-repo.md)

## Related Pages

- [Orchestration Index](../orchestration/index.md)
- [Glossary](../glossary.md)
