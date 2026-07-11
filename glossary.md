# Glossary

**Type:** reference
**Level:** all
**Status:** active
**Added:** 2026-05-18
**Last verified:** 2026-07-09

- **Agent** — An AI coding agent that interprets natural-language instructions, plans multi-step edits, and executes them across a codebase. Examples include [OpenCode](./ai-coding-agents/opencode.md), [Claude Code](./ai-coding-agents/claude-code.md), [Pi](./ai-coding-agents/pi-coding-agent.md), and [Warp](./terminals/warp.md).
- **Agent Harness** — A tool or framework that orchestrates and manages AI coding agents, often enabling multi-agent workflows or simplifying agent CLI usage. Examples include [AgentCraft](./orchestration/agentcraft.md) and [OpenCode Ensemble](./orchestration/opencode-ensemble.md).
- **Agent Skill (Fallow)** — A version-matched instruction package bundled with the `fallow` npm install, teaching agents how to consume Fallow's structured JSON, MCP tools, and audit verdicts. A core component of [Fallow](./protocols/fallow.md).
- **AI Coding Agent** — See **Agent**.
- **Agent Command Center** — A terminal or desktop application that hosts, isolates, and coordinates multiple coding agents at once, often with git worktree isolation and GitHub integration. Example: [Supacode](./orchestration/supacode.md).
- **Agent Development Environment (ADE)** — An integrated terminal-editor-terminal workspace built for AI coding agents, not human-first IDEs.
- **Agent State Tracking** — Semantic monitoring of agent progress (e.g., blocked, working, done, idle) as implemented by Herdr.
- **Agentic Workflow** — A development process where AI agents perform planning, coding, testing, or review tasks with human supervision.
- **Audit Verdict** — A pass/warn/fail signal emitted by `fallow audit` for changed-code PR gates, with exit code 0 for pass/warn and 1 for fail, plus gate-aware attribution between PR-introduced and pre-existing findings. Implemented by [Fallow](./protocols/fallow.md).
- **Bring Your Own Agent (BYOA)** — A product pattern where the user supplies their own CLI agent (Claude Code, Codex, OpenCode, etc.) instead of the tool bundling one.
- **BPE Path Shortening** — Tokenizer-aware compression that shortens file paths based on Byte Pair Encoding token counts.
- **Context Pruning** — The practice of intelligently removing irrelevant context from an agent's context window to optimize token usage and reduce API costs.
- **Copilot Instructions** — Reusable prompt templates and instruction files for enhancing GitHub Copilot's behavior across different development scenarios.
- **Declarative Filter DSL** — A domain-specific language expressed in declarative configuration (e.g., YAML) that defines rules for filtering, transforming, or compressing data. Used by tools like [snip](./ecosystem/snip.md).
- **DESIGN.md** — A design-system document that AI agents consume to generate consistent UI across a project, codifying tokens, components, and layout rules.
- **Deterministic Codebase Intelligence** — Repository analysis that produces stable, reproducible findings from graph-based static evidence without invoking LLMs inside the analyzer, so agents can trust the output. The core principle of [Fallow](./protocols/fallow.md).
- **Discipline Agents** — Specialized agent roles (orchestrator, deep worker, strategic planner) operating in a coordinated harness. Examples include Sisyphus, Hephaestus, and Prometheus in [Oh My OpenAgent](./orchestration/oh-my-openagent.md).
- **Dynamic Context** — Context that changes during an agent session based on relevance, often managed through pruning or retrieval mechanisms.
- **Ensemble** — A multi-agent team configuration where agents run in parallel with messaging between them, such as [OpenCode Ensemble](./orchestration/opencode-ensemble.md).
- **Factory Architecture** — The orchestration pillar of ASDLC's agent-driven development model, coordinating agent workflows as part of the Three Pillars framework.
- **Git Worktree Isolation** — A parallel-agent pattern where each coding agent runs against its own git worktree of the same repository, preventing concurrent agents from overwriting each other's changes. Implemented by [Supacode](./orchestration/supacode.md).
- **Hash-Anchored Edits** — Content-hash-based line identification that prevents stale-line modification errors (e.g., `LINE#ID`). Used by harnesses such as [Oh My OpenAgent](./orchestration/oh-my-openagent.md).
- **Hook-Based Auto-Rewrite** — Agent integration pattern where shell commands are transparently rewritten (e.g., `git status` → `rtk git status`) before execution.
- **Ingest** — A cross-agent skill that reads raw source files and produces structured, interlinked wiki pages while preventing self-ingestion loops. See [Ingest Skill](./skills/ingest.md).
- **Knowledge Graph** — A structured representation of information and relationships, often used by agents to navigate and reason about complex domains.
- **libghostty** — The shared native terminal rendering library behind Ghostty, [cmux](./terminals/cmux.md), and [Supacode](./orchestration/supacode.md), enabling fully-native (non-Electron) macOS terminal applications with GPU-accelerated rendering.
- **MCP Server** — A Model Context Protocol server that allows external tools and services to expose capabilities to AI agents programmatically, such as [Context7](./protocols/context7.md) or [Draw.io MCP](./protocols/drawio-mcp.md).
- **Notification Ring** — Visual UI indicator in a terminal that alerts when an AI agent requires human attention.
- **Orchestration** — The coordination and management of multiple AI agents to collaborate on complex software engineering tasks.
- **Plan Validation** — The process of reviewing agent plans before execution, such as with [Plannotator](./orchestration/plannotator.md).
- **PROSE Framework** — Five architectural constraints for reliable, verifiable, and maintainable AI agent output, introduced in [The Agentic SDLC Handbook](./learning/agentic-sdlc-handbook.md).
- **Prompt Engineering** — The practice of crafting and structuring prompts to guide Large Language Models in generating more reliable and consistent code.
- **PTY (Pseudo-Terminal)** — A virtual terminal interface used by tools like Herdr and Terax to run real shell processes with programmatic control.
- **Query** — A cross-agent skill that answers questions by reading the wiki index and relevant pages, synthesizing cited answers grounded in ingested knowledge. See [Query Skill](./skills/query.md).
- **SDD (Spec-Driven Development)** — A development methodology where specifications drive agent behavior and code generation, using lightweight spec frameworks like [OpenSpec](./specs/openspec.md) or [Spec Kit](./specs/spec-kit.md).
- **Semantic Compression** — AI-driven compression of command output that understands meaning before reducing tokens. A core capability of [NTK](./ecosystem/ntk.md).
- **Semantic Extraction** — LLM-driven extraction of meaning and concepts from documents and code, transforming raw source material into structured, queryable knowledge graphs. A core capability of [Graphify](./protocols/graphify.md).
- **Session Attach/Detach** — A terminal feature that keeps a shell session running after the client disconnects and allows reconnection later, restoring state and scrollback. Implemented by [zmx](./terminals/zmx.md).
- **Skill** — A reusable set of instructions, prompts, or capabilities that extend an AI agent's behavior, packaged for easy installation and sharing.
- **Sub-agent** — A specialized agent instance delegated to handle a specific task or role within a larger multi-agent team, such as in [Claude Task Master](./orchestration/claude-task-master.md).
- **Token Optimization** — Strategies and techniques to reduce the number of tokens consumed by AI agents during conversations, such as the [Caveman skill](./skills/caveman.md), [Ponytail skill](./skills/ponytail.md), or [dynamic context pruning](./skills/opencode-dynamic-context-pruning.md).
- **Token Reduction Proxy** — A CLI intermediary that intercepts shell command output and compresses or filters it before it reaches an AI agent's context window, reducing LLM token consumption by 60–90%. Examples include [RTK](./ecosystem/rtk.md) and [snip](./ecosystem/snip.md).
- **Typed Output Contract** — A versioned TypeScript type (e.g., `CheckOutput`) shipped with a tool that pins the exact JSON schema, enabling agents to import and consume outputs without runtime parsing. A core principle of [Fallow](./protocols/fallow.md).
- **Vibe Coding** — A playful, prompt-driven approach to coding where developers describe what they want in natural language rather than typing code manually. See [Karpathy on Vibe Coding](./learning/karpathy-vibe-coding-agentic.md).
- **YAML Filter Engine** — A filtering system that applies declarative YAML-defined rules to process and compress data, enabling extensible token reduction without code changes. A core component of [snip](./ecosystem/snip.md).
- **Loop** — A repeatable, bounded agent workflow with built-in feedback: defines what to accomplish, how to verify success, what to do with the result, and when to stop. Central concept of [Loop Library](./skills/loop-library.md).
- **Visual RAG** — Retrieval-augmented generation that operates over document screenshots rather than parsed text, preserving visual structure (tables, charts, layout). Implemented by [PixelRAG](./ecosystem/pixelrag.md).
- **Apple Container** — Apple's native container runtime (`apple/container`) that boots each container as its own lightweight VM on `Virtualization.framework`, providing hardware-grade isolation. Used by [kiac](./ecosystem/kiac.md).
- **Replayable Execution Trace** — A recorded, replayable log of an agent's actions during a session, enabling auditing, debugging, and review. A core feature of [ORG2](./ai-coding-agents/org2.md).
- **Context Folding** — Reversible compaction that preserves old context in tagged summaries (`{#code FOLDED}`) the agent can unfold or recall, instead of lossy all-or-nothing compaction. Implemented by [Accordion](./ecosystem/accordion.md).
- **Loop Engineering** — Designing the system that prompts your agents instead of prompting them manually. Encompasses five building blocks (automations, worktrees, skills, plugins, sub-agents) plus memory/state. Central concept of [Loop Engineering](./orchestration/loop-engineering.md).
- **GEO (Generative Engine Optimization)** — Optimization of web content for citation and retrieval by AI search engines, covering structured data, semantic HTML, and answer-ready content. Measured by [Crawlie](./ecosystem/crawlie.md).
- **Pod** — A self-contained workspace in Lemma holding tables, files, agents, workflows, permissions, approvals, apps, and surfaces — portable as a directory of plain files. Central concept of [Lemma](./orchestration/lemma.md).
- **AgentRouter** — A routing layer that normalizes agent execution across multiple runtimes (Claude Code, Codex, OpenClaw, Hermes, OpenCode), keeping agent identity stable while switching harness per task. Implemented by [AgentSpace](./orchestration/agentspace.md).
- **Token Derivation** — Minting reduced-scope, short-lived JWT or macaroon tokens from long-lived API keys, verifiable offline without a database lookup. A core feature of [Talos](./ecosystem/talos.md).

- **MLX** — Apple's machine learning framework optimized for Apple Silicon, providing GPU-accelerated tensor operations and LLM inference. Used by [oMLX](./ecosystem/omlx.md) and [Osaurus](./ai-coding-agents/osaurus.md) for on-device model serving.
- **Tiered KV Cache** — Block-based KV cache management across hot (RAM) and cold (SSD) tiers with prefix sharing and Copy-on-Write, enabling cached context to persist across server restarts. Implemented by [oMLX](./ecosystem/omlx.md).
- **Agent Harness** — A native application or framework that hosts, runs, and manages AI agents with features like persistent memory, tool access, and autonomous execution. Example: [Osaurus](./ai-coding-agents/osaurus.md).
- **Text-Space Optimization** — Training approach that treats a natural-language skill document as the trainable state of a frozen LLM agent, optimizing it through rollout, reflection, bounded edits, and held-out validation gates — without modifying model weights. Implemented by [SkillOpt](./skills/skillopt.md).

- **Observational Memory** — A Pi extension pattern where the agent continuously captures observations from its environment and distills them into reflections that survive context compaction and session boundaries. Implemented by [pi-observational-memory](./ecosystem/pi-observational-memory.md).