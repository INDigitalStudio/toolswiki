# Ignis

**Category:** ecosystem
**Status:** active
**Added:** 2026-06-25
**Last verified:** 2026-06-25
**Tags:** obsidian, self-hosted, browser, knowledge-management
**Type:** reference
**Level:** intermediate

## Description

A compatibility shim that provides browser-compatible implementations of the Electron APIs used by Obsidian, allowing Obsidian to run in a standard browser while keeping your vault on the server. Self-hosted via Docker. Supports multi-vault, file upload/download, multi-tab workspaces with live sync, and headless sync.

## Key Features

- Runs Obsidian in any browser without remote desktop
- Multi-vault support with create, open, switch, rename, delete
- File upload from local machine and folder download as ZIP
- Live file sync between browser tabs via WebSocket
- Saved workspaces openable in separate browser tabs
- Headless sync (Obsidian Headless) for continuous sync without active browser
- LRU content cache (50 MB default) for bounded memory use
- Optional write coalescing for slow filesystems

## Links

- [GitHub](https://github.com/Nystik-gh/ignis)
- [Live demo](https://ignis-demo.thiefling.com)
- [Source Summary](../sources/ignis-repo.md)

## Related Pages

- [Glossary](../glossary.md)
