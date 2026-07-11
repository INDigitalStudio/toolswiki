# Tine

**Category:** ecosystem
**Status:** active
**Added:** 2026-07-09
**Last verified:** 2026-07-09
**Tags:** outliner, knowledge-management, logseq, tauri, rust
**Type:** reference
**Level:** beginner

## Description

Tine is a fast, local, Logseq-compatible desktop outliner. Built with Tauri 2 (Rust shell), SolidJS (fine-grained reactive frontend), and a pure-Rust core, it operates directly on the standard Logseq graph layout — `journals/`, `pages/`, `assets/`, and `logseq/config.edn` — so users can point it at an existing Logseq graph and keep editing in either app (one at a time) with no import/export step. It adds built-in tabs, split view, browser-style back/forward navigation, focus mode, global quick-capture, sheets (recursive grids with typed fields and formula columns), and a real data-safety story with conflict detection and launch snapshots. Cross-platform on Linux (primary), macOS, Windows, and Android.

## Key Features

- Logseq-compatible markdown graph — reads and writes the same files, no lock-in
- Pure-Rust core for parsing, indexing, and queries
- SolidJS fine-grained reactive frontend — no virtual-DOM churn
- Built-in tabs with pin, drag-reorder, and keyboard close
- Split view with per-pane tabs/history and keyboard navigation
- Browser-style back/forward per-tab history
- Focus mode with dim-inactive-blocks
- Global quick-capture via `tine --capture` desktop hotkey
- Sheets — recursive grids, typed field tables, formula columns, filters, task/tag boards, CSV import
- PDF viewer with highlights stored Logseq-compatibly
- Conflict detection, launch snapshots with one-click restore, delete-to-trash
- Static HTML export with offline search
- Native Android build (Tauri v2)

## Links

- [Website](https://tine.page)
- [Demo Graph](https://tine.page/demo/)
- [GitHub](https://github.com/martinkoutecky/tine)
- [Source Summary](../sources/tine-repo.md)

## Related Pages

- [Ecosystem Index](index.md)
- [Glossary](../glossary.md)
