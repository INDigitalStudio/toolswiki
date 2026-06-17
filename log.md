# Log

**Type:** meta
**Status:** active
**Added:** 2026-06-17
**Last verified:** 2026-06-17

## 2026-06-17

- **Created the Tools Wiki skeleton.**
  - Flat structure at `/Users/ima/aitools/toolswiki` (root = wiki; no nested `wiki/` folder).
  - Added `inbox/` for raw ingestion input.
  - Added `AGENTS.md`, `README.md`, `index.md`, `overview.md`, `glossary.md`, `log.md`.
  - Added category indexes: `ai-coding-agents`, `terminals`, `orchestration`, `protocols`, `ecosystem`, `learning`, `sources`.

- **Seeded the wiki with two ingested tools.**
  - **zmx** (`https://github.com/neurosnap/zmx`) — Zig terminal session attach/detach tool. Persists shell sessions, restores scrollback, supports multiple clients, and sends commands without attaching. Deliberately omits windows/tabs/splits in favor of the OS window manager.
    - Source summary: `sources/zmx-repo.md`
    - Entity page: `terminals/zmx.md`
    - Category: `terminals`
  - **Supacode** (`https://supacode.sh/`) — Native macOS coding-agent command center built on libghostty. Runs 50+ agents in parallel with git worktree isolation; bring-your-own-agent (Claude Code, Codex, OpenCode); GitHub-native PR/CI/conflict resolution in-terminal.
    - Source summary: `sources/supacode-repo.md`
    - Entity page: `orchestration/supacode.md`
    - Category: `orchestration` (primary purpose is multi-agent coordination; terminal is the surface)
  - **Rationale for category choices:** zmx is a session-persistence terminal tool, so it lives in `terminals`. Supacode is primarily an agent command center/orchestrator, so it lives in `orchestration` and cross-links to `terminals`.
  - **Lint confirmation:** all internal relative links resolve; every entity page has a Related Pages section and complete frontmatter.

## Migrated chapter-devex log entries

The following entries were copied from `chapter-devex/wiki/log.md` and adapted to the flat `toolswiki` paths.

## 2026-06-17

- **Ingested 2 sources into the wiki from `other-material/links.md`.**
  - **zmx** (`neurosnap/zmx`) — Session attach/detach for the terminal, written in Zig (build.zig + build.zig.zon, Zig v0.15). Persists shell sessions across detach/reattach, restores native scrollback, allows multiple clients on the same session, and sends commands without attaching. Deliberately omits windows/tabs/splits — defers window management to the OS WM (philosophy: avoids the redundant window-manager stack tmux introduces). Distributed via Homebrew (`neurosnap/tap/zmx`) and unofficial packages for Alpine, Arch (AUR), openSUSE, Gentoo. Sponsored by pico.sh.
    - Source summary: `sources/zmx-repo.md`
    - Entity page: `terminals/zmx.md`
  - **Supacode** (`supabitapp/supacode`) — Native macOS coding-agent command center built on libghostty. Runs 50+ coding agents in parallel, each in its own isolated git worktree (no conflicts, true parallel development). Bring your own agents (Claude Code, Codex, OpenCode — any CLI agent, no translation layer). GitHub-native: open PRs, review CI checks, resolve conflicts in-terminal. Swift project, Tuist-managed modules, bundled `.agents/skills/using-tuist-generated-projects`. Requires macOS 26 Tahoe. Free beta DMG + Homebrew (`brew install supacode`). Open source.
    - Source summary: `sources/supacode-repo.md`
    - Entity page: `orchestration/supacode.md`
  - **Updated indexes:** `ai-coding-agents/index.md`, `sources/index.md`
  - **Updated master index:** `index.md` (Last updated: 2026-06-17)
  - **Categorization rationale:** Both placed in `execution-surfaces` — they are terminal environments where AI-assisted development happens, consistent with cmux, Terax, and Warp. zmx is a session-persistence layer (complementary to any terminal); Supacode is a full agent command center. Both pair with CLI coding agents rather than orchestrating multiple agents (governance) or acting as standalone utilities (ecosystem).

## 2026-06-05

- **Company-agnostic strip pass: removed all "Plain Concepts" mentions from wiki prose, in preparation for publishing the wiki to a public repository under `divosuplente/agentic-wiki`.**
  - Rewrote 4 dedicated pages to be company-agnostic: `skills/plainconcepts-skills.md`, `skills/francho-copilot.md`, `ecosystem/one-to-all-plain-agents-jam.md`, `orchestration/spike-openspec-flow.md`.
  - Updated 17 in-place files (README, indexes, landing pages, learning path, tasks, sources) to drop "Plain Concepts" framing in descriptions, summaries, and back-links.
  - Per user direction, kept factual references to the real GitHub org `PlainConcepts` inside `skills/plainconcepts-skills.md` (page title, clone URL, GitHub section) — these are not brand mentions but the actual repo path being documented.
  - Verified: zero "Plain Concepts" (with space) references remain in `wiki/`. Five `PlainConcepts` references remain, all of them either the actual GitHub path in `skills/plainconcepts-skills.md` or a single back-link in `skills/agent-skills-directory.md`.

- **Ingested 3 GitHub repositories into the wiki.**
  - **Freestyle** (`freestyle-voice/freestyle`) — Free, open-source, local-first voice-to-text dictation app. Hold-to-record hotkey pastes cleaned text at the cursor; multi-provider STT (OpenAI, Groq, Anthropic, Google, Deepgram, ElevenLabs, BYO key); post-processing for grammar/punctuation, custom phrase dictionaries, and contextual correction (auto-formatting by target app). Cross-platform (macOS, Windows, Linux), MIT licensed.
    - Source summary: `sources/freestyle-repo.md`
    - Entity page: `ecosystem/freestyle.md`
  - **Knowhere** (`Ontos-AI/knowhere`) — Open-source document memory layer for AI agents and RAG. Ingests PDFs, Office files, images, tables, Markdown, and text into structured chunks with hierarchy reconstruction (tree-like algorithm preserves full document structure, prevents semantic fragmentation) and a cross-document memory graph. Agentic retrieval combines keyword/path/content/semantic signals (RRF) with autonomous navigation through section trees; every result returns traceable evidence (source, section, chunk, linked assets). Model-agnostic (default DeepSeek + Qwen-VL). Apache 2.0; open-sourced May 7, 2026. Internal benchmarks: +36% first-try accuracy, +11% recall vs raw docs and parser output.
    - Source summary: `sources/knowhere-repo.md`
    - Entity page: `ecosystem/knowhere.md`
  - **specification.website** (`jdevalk/specification.website`) — Platform-agnostic website specification by Joost de Valk (Yoast) collecting the layer cake of web standards (WHATWG HTML, WCAG 2.2, IETF, MDN, W3C, schema.org, llmstxt.org) into one sourced reference. 10 categories: Foundations, SEO, Accessibility, Security, Well-Known URIs, Agent Readiness, Performance, Privacy, Resilience, Internationalisation. Status levels: Required / Recommended / Optional / Avoid. Built with Astro + TypeScript on Cloudflare Pages; ships a bundled MCP server. Content CC BY 4.0, code MIT.
    - Source summary: `sources/specification-website-repo.md`
    - Entity page: `specs/specification-website.md`
  - **Updated indexes:** `ecosystem/index.md`, `specs/index.md`, `sources/index.md`
  - **Updated master index:** `index.md` (Last updated: 2026-06-05)
  - **Categorization rationale:** Freestyle and Knowhere placed in `ecosystem` (developer tools that augment workflows); specification.website placed in `specs` (it is literally a specification document with status levels matching the specs category format).

## 2026-06-04

- **Ingested Fallow repository into the wiki.**
  - **Fallow** (`fallow-rs/fallow`) — Deterministic Rust-native codebase intelligence engine for TypeScript and JavaScript. Free static layer (unused code, duplication, circular deps, complexity hotspots, architecture boundaries, dependency hygiene; 108 framework plugins; zero config) plus optional paid runtime layer (V8/Istanbul coverage → hot-path/cold-path evidence). Bundled MCP server, LSP server, and version-matched Agent Skill. "No AI inside the analyzer" — produces stable, machine-actionable JSON (typed `CheckOutput` contract, `actions` array per issue with `auto_fixable` flag). Distributions: npm (`fallow`), crates.io (`fallow-cli`), GitHub Action (`fallow-rs/fallow@v2`), VS Code extension. Key commands: `fallow audit` (PR risk gate with pass/warn/fail verdict), `fallow health --score`, `fallow dead-code`, `fallow dupes` (4 modes), `fallow fix --dry-run`, `fallow impact`. CI integration: GitHub Action, GitLab CI template (typed `review-gitlab` envelope v2), generic CLI flags for any CI.
    - Source summary: `sources/fallow-repo.md`
    - Entity page: `protocols/fallow.md`
  - **Updated indexes:** `protocols/index.md`, `sources/index.md`
  - **Updated master index:** `index.md` (Last updated: 2026-06-04)
  - **Added glossary terms:** Agent Skill (Fallow), Audit Verdict, Deterministic Codebase Intelligence, Typed Output Contract

## 2026-05-28

- **Major wiki reorganization: learning paths, role entry points, task-based guide, and frontmatter enrichment.**
  - Created `learning/paths/` with four learning paths and a skill-tree diagram.
    - [First-Time Agent User](learning/paths/first-time-agent-user.md) — 8-module beginner path.
    - [Agent Customizer](learning/paths/agent-customizer.md) — 10-module intermediate path.
    - [Multi-Agent Orchestrator](learning/paths/multi-agent-orchestrator.md) — 12-module advanced path.
    - [Spec-Driven Developer](learning/paths/spec-driven-developer.md) — 8-module intermediate–advanced path.
    - [Skill Tree](learning/paths/skill-tree.md) — Mermaid diagram linking all paths.
  - Rewrote `README.md` as a role-based entry point (USE / CUSTOMIZE / ORCHESTRATE / SET standards).
  - Created `tasks.md` for task-based navigation ("I want to ___" format).
  - Added `**Type:**` and `**Level:**` frontmatter fields to all 8 category indices and 4 root pages.
  - Updated `learning/index.md` with learning paths section.

## 2026-05-22

- **Ingested Chrome Modern Web Guidance into the wiki.**
  - **Modern Web Guidance** — Google Chrome's evergreen, expert-vetted skill package that guides AI coding agents across common web-development use cases (accessibility, performance, security, PWAs, web components, Baseline conformance).
    - Source summary: `sources/modern-web-guidance.md`
    - Entity page: `skills/modern-web-guidance.md`
  - **Updated indexes:** `skills/index.md`, `sources/index.md`
  - **Updated master index:** `index.md` (Last updated: 2026-05-22)
  - **Updated overview:** Added mention of Modern Web Guidance as an industry-vetted skill package bridging browser vendor expertise and AI-assisted development
  - **Next steps:** Run `lint-wiki.md` audit to check cross-references and link health.
