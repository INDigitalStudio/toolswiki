# Kyde

**Category:** ecosystem
**Status:** active
**Added:** 2026-06-29
**Last verified:** 2026-06-29
**Tags:** editor, git, diff, native, rust, macos
**Type:** reference
**Level:** intermediate

## Description
Kyde is a fast native commit and diff code editor for macOS, built in Rust on gpui (Zed's GPU-rendered GUI framework) — no web, no Electron. It renders at 120fps via the GPU and provides a focused workflow around Git diffs and commits. The side-by-side diff view includes word-level highlighting and a center gutter that lets you stage or revert individual hunks — a visual `git add -p`. Syntax highlighting is powered by tree-sitter with on-demand language plugin installation. An embedded PTY-backed multi-tab terminal runs alongside the editor. Git operations cover commit, diff, branch switcher, history, and rollback. Fuzzy finders provide Find in Files (via git grep), Go to File, and Find Action. Markdown live preview, hand-tuned dark and light themes, and WebStorm/VSCode keymap presets round out the experience. The `ky` shell command installs the app.

## Key Features
- Native GPU rendering via gpui (120fps) — no Electron, no web
- Side-by-side diff with word-level highlighting
- Hunk stage/revert from center gutter (visual `git add -p`)
- Tree-sitter syntax highlighting with on-demand language pack installation
- Embedded multi-tab PTY-backed terminal
- Git commit, diff, branch switcher, history, and rollback
- Find in Files (git grep), Go to File, and Find Action fuzzy finders
- Markdown live preview
- Hand-tuned dark and light themes
- WebStorm and VSCode keymap presets
- `ky` shell command install

## Links
- [GitHub](https://github.com/kyle-ssg/kyde)
- [Source Summary](../sources/kyde-repo.md)

## Related Pages
- [Glossary](../glossary.md)
- [Sideshow](../ecosystem/sideshow.md)
- [Nub](../ecosystem/nub.md)