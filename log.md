# Log

**Type:** meta
**Status:** active
**Added:** 2026-06-17
**Last verified:** 2026-06-25


## 2026-06-24

- **Processed 6 URL inputs from direct ingest request.**
  - Inputs:
    - `https://github.com/StarTrail-org/PixelRAG`
    - `https://github.com/yorgai/ORG2` (to keep an eye on)
    - `https://github.com/SigNoz/signoz`
    - `https://github.com/saiyam1814/kiac`
    - `https://github.com/fendouai/best-humanizer-handbook`
    - `https://github.com/Forward-Future/loop-library`
  - New vs existing:
    - **All new** — none of the 6 inputs matched existing wiki pages.
  - **PixelRAG ingest output (new):**
    - Source summary: `sources/pixelrag-repo.md`
    - Entity page: `ecosystem/pixelrag.md`
    - Category rationale: placed in `ecosystem` because it is a visual RAG/search tool with a Claude Code plugin, not a standalone coding agent, terminal surface, protocol, or spec framework.
  - **ORG2 ingest output (new):**
    - Source summary: `sources/org2-repo.md`
    - Entity page: `ai-coding-agents/org2.md`
    - Category rationale: placed in `ai-coding-agents` because it is an open-source Cursor-style agent IDE — a coding agent surface, not an orchestration harness or utility.
  - **SigNoz ingest output (new):**
    - Source summary: `sources/signoz-repo.md`
    - Entity page: `ecosystem/signoz.md`
    - Category rationale: placed in `ecosystem` because it is an observability platform (developer tool), not a coding agent, terminal, protocol, or spec.
  - **kiac ingest output (new):**
    - Source summary: `sources/kiac-repo.md`
    - Entity page: `ecosystem/kiac.md`
    - Category rationale: placed in `ecosystem` because it is a local Kubernetes dev tool, not a coding agent, terminal, protocol, or spec.
  - **Best AI Humanizer Handbook ingest output (new):**
    - Source summary: `sources/best-humanizer-handbook-repo.md`
    - Entity page: `learning/best-ai-humanizer-handbook.md`
    - Category rationale: placed in `learning` because it is an educational guide/reference, not a skill, tool, or spec.
  - **Loop Library ingest output (new):**
    - Source summary: `sources/loop-library-repo.md`
    - Entity page: `skills/loop-library.md`
    - Category rationale: placed in `skills` because it is an installable agent skill package for discovering and designing agent loops.
  - **Indexes updated:** `ecosystem/index.md`, `ai-coding-agents/index.md`, `learning/index.md`, `skills/index.md`, `sources/index.md`, `index.md`
  - **Glossary updated:** Added 4 new terms: Loop, Visual RAG, Apple Container, Replayable Execution Trace.
  - **Lint confirmation:** verified added/updated links resolve, new pages are reachable from category and master indexes, edited pages retain required metadata fields, and entity pages include Related Pages.
## 2026-06-23

- **Processed 2 URL inputs from direct ingest request.**
  - Inputs:
    - `https://nubjs.com`
    - `https://github.com/DietrichGebert/ponytail`
  - New vs existing:
    - **New:** Nub (`nubjs.com`)
    - **Existing (updated):** Ponytail (`DietrichGebert/ponytail`)
  - **Nub ingest output (new):**
    - Source summary: `sources/nub-website.md`
    - Entity page: `ecosystem/nub.md`
    - Category rationale: placed in `ecosystem` because it is a developer utility/toolchain augmenting Node workflows rather than a standalone coding agent, terminal surface, protocol, or spec framework.
  - **Ponytail refresh (existing):**
    - Updated source summary: `sources/ponytail-repo.md`
    - Updated entity page: `skills/ponytail.md`
    - Updated benchmark framing to match the repository's newer agentic benchmark writeup and added direct writeup links.
  - **Indexes updated:** `ecosystem/index.md`, `skills/index.md`, `sources/index.md`, `index.md`
  - **Lint confirmation:** verified added/updated links resolve, new page is reachable from category and master indexes, edited pages retain required metadata fields, and entity pages include Related Pages.

## 2026-06-18

- **Installed the DOX self-documenting AGENTS.md framework and updated the toolswiki skill.**
  - Backed up the original root `AGENTS.md` to `AGENTS.md.pre-dox`.
  - Rewrote root `AGENTS.md` to prepend the DOX core contract and add a Child DOX Index.
  - Created child `AGENTS.md` files for every durable boundary:
    - `inbox/AGENTS.md`
    - `.agents/skills/toolswiki/AGENTS.md`
    - `ai-coding-agents/AGENTS.md`
    - `terminals/AGENTS.md`
    - `orchestration/AGENTS.md`
    - `protocols/AGENTS.md`
    - `ecosystem/AGENTS.md`
    - `specs/AGENTS.md`
    - `skills/AGENTS.md`
    - `learning/AGENTS.md` (with child index pointing to `learning/paths/AGENTS.md`)
    - `learning/paths/AGENTS.md`
    - `sources/AGENTS.md`
  - Updated `README.md` to mention the DOX framework.
  - Updated `.agents/skills/toolswiki/SKILL.md` to read the DOX chain before editing and to run a DOX closeout pass before reporting completion.
  - Verified: every relative markdown link inside every `AGENTS.md` resolves to a real file.
  - No source code, config, or wiki content pages were modified.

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

## 2026-06-17

- **Ingested 4 sources into the wiki.**
  - **tokless** (`HoangP8/tokless`) — Unified Go CLI that installs and updates token-saving plugins (RTK, Caveman, CodeGraph, Context-Mode) for Claude Code, OpenCode, Codex, and Antigravity.
    - Source summary: `sources/tokless-repo.md`
    - Entity page: `ecosystem/tokless.md`
    - Category: `ecosystem` (installer/utility that agents invoke)
  - **ponytail** (`DietrichGebert/ponytail`) — Reusable skill/ruleset that makes agents write the smallest correct implementation first via a six-rung "lazy ladder". Ships as plugins/skills for 13+ agents.
    - Source summary: `sources/ponytail-repo.md`
    - Entity page: `skills/ponytail.md`
    - Category: `skills` (reusable agent instructions/ruleset)
  - **tududi** (`chrisvel/tududi`) — Self-hosted productivity system for tasks, projects, notes, areas, and tags, with recurring tasks, CalDAV, Telegram, OIDC/SSO, and a personal API.
    - Source summary: `sources/tududi-repo.md`
    - Entity page: `ecosystem/tududi.md`
    - Category: `ecosystem` (supporting developer/productivity tool)
  - **Open Knowledge Format (OKF)** (`cloud.google.com`) — Google Cloud blog post announcing OKF v0.1, a vendor-neutral markdown+YAML format for agent-readable knowledge bundles.
    - Source summary: `sources/open-knowledge-format-blog.md`
    - Entity page: `specs/open-knowledge-format.md`
    - Category: `specs` (open specification for knowledge sharing)
  - **Google Cloud Knowledge Catalog** (`GoogleCloudPlatform/knowledge-catalog`) — Official repository for Knowledge Catalog tools, agents, and samples; includes the OKF v0.1 spec, BigQuery enrichment agent, static OKF visualizer, and sample bundles.
    - Source summary: `sources/knowledge-catalog-repo.md`
    - Entity page: cross-linked from `specs/open-knowledge-format.md`
    - Category: `specs` / `sources`
  - **Updated indexes:** `ecosystem/index.md`, `skills/index.md`, `specs/index.md`, `sources/index.md`
  - **Updated master index:** `index.md` (Last updated: 2026-06-17)
  - **Updated overview, glossary, and log.**
  - **Lint confirmation:** all relative links introduced by this ingest resolve; frontmatter and Related Pages sections are complete; new entity pages are reachable from their category indexes.

## 2026-06-24

- **Processed 1 URL input from direct ingest request.**
  - Inputs:
    - `https://github.com/aidenybai/cnfast`
  - New vs existing:
    - **New:** cnfast (`aidenybai/cnfast`)
  - **cnfast ingest output (new):**
    - Source summary: `sources/cnfast-repo.md`
    - Entity page: `ecosystem/cnfast.md`
    - Category rationale: placed in `ecosystem` because it is a developer utility/toolchain (npm package for class-name merging) rather than a standalone coding agent, terminal surface, protocol, or spec framework.
  - **Indexes updated:** `ecosystem/index.md`, `sources/index.md`, `index.md`
  - **Lint confirmation:** verified added/updated links resolve, new page is reachable from category and master indexes, edited pages retain required metadata fields, and entity pages include Related Pages.

## 2026-06-25

- **Processed 20 URL inputs from direct ingest request.**
  - Inputs:
    - `https://github.com/Polarityinc/zenith`
    - `https://github.com/kunchenguid/lavish-axi`
    - `https://github.com/marekkowalczyk/breathe-cli`
    - `https://github.com/maxktz/hitch`
    - `https://github.com/trailbaseio/trailbase`
    - `https://github.com/Nystik-gh/ignis`
    - `https://github.com/simjanos-dev/LinguaCafe`
    - `https://github.com/shadcn/improve`
    - `https://github.com/nvidia/skillspector`
    - `https://github.com/n8n-io/n8n`
    - `https://github.com/ksimback/looper`
    - `https://github.com/modem-dev/sideshow`
    - `https://www.nushell.sh/`
    - `https://github.com/starmynd-org/infinite-brain-os`
    - `https://github.com/tracewayapp/traceway`
    - `https://github.com/Xafloc/NoteFlow`
    - `https://github.com/chrisvel/tududi` (update)
    - `https://github.com/HoangP8/tokless` (update)
    - `https://github.com/DietrichGebert/ponytail` (update)
    - `https://github.com/fendouai/best-humanizer-handbook` (update)
  - New vs existing:
    - **16 new** — none matched existing wiki pages.
    - **4 existing (updated)** — tududi, tokless, ponytail, best-humanizer-handbook.
  - **ZenithDB ingest output (new):**
    - Source summary: `sources/zenith-repo.md`
    - Entity page: `ecosystem/zenith.md`
    - Category rationale: placed in `ecosystem` because it is a database engine (developer infrastructure), not a coding agent, terminal, protocol, or spec.
  - **Lavish AXI ingest output (new):**
    - Source summary: `sources/lavish-axi-repo.md`
    - Entity page: `ecosystem/lavish-axi.md`
    - Category rationale: placed in `ecosystem` because it is an HTML artifact editor/CLI tool, not a coding agent, terminal, protocol, or spec.
  - **Breathe CLI ingest output (new):**
    - Source summary: `sources/breathe-cli-repo.md`
    - Entity page: `ecosystem/breathe-cli.md`
    - Category rationale: placed in `ecosystem` because it is a wellness terminal app (developer tool), not a coding agent, terminal surface, protocol, or spec.
  - **Hitch ingest output (new):**
    - Source summary: `sources/hitch-repo.md`
    - Entity page: `terminals/hitch.md`
    - Category rationale: placed in `terminals` because it is a terminal-sharing CLI for agents, alongside zmx and cmux.
  - **TrailBase ingest output (new):**
    - Source summary: `sources/trailbase-repo.md`
    - Entity page: `ecosystem/trailbase.md`
    - Category rationale: placed in `ecosystem` because it is a backend platform (Firebase alternative), not a coding agent, terminal, protocol, or spec.
  - **Ignis ingest output (new):**
    - Source summary: `sources/ignis-repo.md`
    - Entity page: `ecosystem/ignis.md`
    - Category rationale: placed in `ecosystem` because it is a self-hosted Obsidian browser shim (developer tool), not a coding agent, terminal, protocol, or spec.
  - **LinguaCafe ingest output (new):**
    - Source summary: `sources/linguacafe-repo.md`
    - Entity page: `ecosystem/linguacafe.md`
    - Category rationale: placed in `ecosystem` because it is a self-hosted language learning app (developer tool), not a coding agent, terminal, protocol, or spec.
  - **Improve ingest output (new):**
    - Source summary: `sources/improve-repo.md`
    - Entity page: `skills/improve.md`
    - Category rationale: placed in `skills` because it is an installable agent skill for codebase auditing and planning.
  - **SkillSpector ingest output (new):**
    - Source summary: `sources/skillspector-repo.md`
    - Entity page: `ecosystem/skillspector.md`
    - Category rationale: placed in `ecosystem` because it is a security scanner (developer tool), not a coding agent, terminal, protocol, or spec.
  - **n8n ingest output (new):**
    - Source summary: `sources/n8n-repo.md`
    - Entity page: `ecosystem/n8n.md`
    - Category rationale: placed in `ecosystem` because it is a workflow automation platform (developer tool), not a coding agent, terminal, protocol, or spec.
  - **Looper ingest output (new):**
    - Source summary: `sources/looper-repo.md`
    - Entity page: `skills/looper.md`
    - Category rationale: placed in `skills` because it is an installable agent skill for designing agent loops.
  - **Sideshow ingest output (new):**
    - Source summary: `sources/sideshow-repo.md`
    - Entity page: `ecosystem/sideshow.md`
    - Category rationale: placed in `ecosystem` because it is a visual surface tool (developer utility), not a coding agent, terminal, protocol, or spec.
  - **Nushell ingest output (new):**
    - Source summary: `sources/nushell-website.md`
    - Entity page: `terminals/nushell.md`
    - Category rationale: placed in `terminals` because it is a modern shell, alongside zmx, cmux, and Hitch.
  - **Infinite Brain OS ingest output (new):**
    - Source summary: `sources/infinite-brain-os-repo.md`
    - Entity page: `orchestration/infinite-brain-os.md`
    - Category rationale: placed in `orchestration` because it is a multi-agent business OS with governance and task management, alongside Supacode and Oh My OpenAgent.
  - **Traceway ingest output (new):**
    - Source summary: `sources/traceway-repo.md`
    - Entity page: `ecosystem/traceway.md`
    - Category rationale: placed in `ecosystem` because it is an observability platform (developer tool), alongside SigNoz and ZenithDB.
  - **NoteFlow ingest output (new):**
    - Source summary: `sources/noteflow-repo.md`
    - Entity page: `ecosystem/noteflow.md`
    - Category rationale: placed in `ecosystem` because it is a note-taking/productivity tool, alongside tududi.
  - **Updates:**
    - **tududi** — refreshed description, expanded key features with new capabilities (subtasks, pomodoro, productivity assistant, calendar tokens, task events, multiple OIDC providers, CalDAV conflict detection).
    - **tokless** — added cross-platform note to description.
    - **ponytail** — refreshed description with 14-agent support and benchmark numbers, reorganized key features.
    - **best-humanizer-handbook** — bumped Last verified.
  - **Indexes updated:** `ecosystem/index.md`, `terminals/index.md`, `orchestration/index.md`, `skills/index.md`, `sources/index.md`, `index.md`
  - **Lint confirmation:** verified added/updated links resolve, new pages are reachable from category and master indexes, edited pages retain required metadata fields, and entity pages include Related Pages.
