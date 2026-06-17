# supabitapp/supacode Repository

**Category:** sources
**Type:** reference
**Level:** all
**Origin:** url
**Added:** 2026-06-17
**Raw:** https://supacode.sh/

## Summary

`supabitapp/supacode` is a native macOS coding-agent command center built on libghostty. It runs 50+ coding agents in parallel, each in its own isolated git worktree, and integrates GitHub natively (open PRs, review CI checks, resolve conflicts in-terminal). Bring your own agents — Claude Code, Codex, OpenCode, any CLI agent — with no translation layer. The repo is a Swift project managed with Tuist, containing modules such as `supacode`, `supacode-cli`, `SupacodeSettingsFeature`, `SupacodeSettingsShared`, `Frameworks`, `Configurations`, `ThirdParty`, `Tuist`, `Resources`, `bins`, `patches`, and `scripts`. It also bundles an agent skill at `.agents/skills/using-tuist-generated-projects`. Requires macOS 26 Tahoe. Free beta DMG and Homebrew (`brew install supacode`). Open source.

## Key Entities

- [Supacode](../orchestration/supacode.md)
- [libghostty](../glossary.md)
- [Git Worktree Isolation](../glossary.md)

## Notable Links

- [Website](https://supacode.sh/) — landing page with features and download
- [Repository](https://github.com/supabitapp/supacode) — Swift source, Tuist modules, agent skills
- [Releases](https://github.com/supabitapp/supacode/releases) — versioned beta builds
- [Docs](https://docs.supacode.sh) — documentation site
- [Download (beta DMG)](https://supacode.sh/download/latest/supacode.dmg) — direct macOS download
