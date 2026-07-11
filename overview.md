# Overview

> **TL;DR:** This wiki catalogs AI coding agents, terminals, reusable skills, orchestration harnesses, protocols, and spec-driven development standards. Start with a category index or jump to [learning paths](learning/paths/README.md).

The landscape of AI-assisted development in 2026 is defined by a growing ecosystem of specialized agents, reusable skills, and orchestration tools.

## Coding agents and terminals

At the core are coding agents such as [OpenCode](ai-coding-agents/opencode.md), [Claude Code](ai-coding-agents/claude-code.md), [Pi](ai-coding-agents/pi-coding-agent.md), and [GitHub Copilot](ai-coding-agents/github-copilot.md), augmented by local intelligence layers like [CodeGraph](protocols/codegraph.md) and [Graphify](protocols/graphify.md). Each offers distinct approaches to AI-native development: OpenCode as an open-source CLI with deep IDE integration and multi-model support; Pi as a lightweight, package-based agent with a composable skill ecosystem; and Claude Code as a deep filesystem-integrated agent.

Terminals are the surfaces where these agents run. [Warp](terminals/warp.md) reimagines the terminal for the AI era; [cmux](terminals/cmux.md) and [Supacode](orchestration/supacode.md) are native macOS command centers built on libghostty; [Terax](terminals/terax.md) is a cross-platform AI-native terminal emulator; and [zmx](terminals/zmx.md) provides session persistence without reimplementing window management.

## Skills

The skill ecosystem has matured into a formal packaging and distribution layer. Community hubs like [The Agent Skills Directory](skills/agent-skills-directory.md) and [Vercel Skills](skills/vercel-skills.md) provide CLI-installable packages, while specialized repos offer tailored instructions for specific frameworks. Skills now address operational concerns — [Caveman](skills/caveman.md) optimizes token usage, [Opencode Dynamic Context Pruning](skills/opencode-dynamic-context-pruning.md) reduces context window pressure, and [Modern Web Guidance](skills/modern-web-guidance.md) brings browser-vendor expertise to agent workflows.

## Orchestration

Multi-agent orchestration is maturing from novelty to necessity. Harnesses such as [Gastown](orchestration/gastown.md), [Claude Task Master](orchestration/claude-task-master.md), [OpenCode Ensemble](orchestration/opencode-ensemble.md), and [Oh My OpenAgent](orchestration/oh-my-openagent.md) enable teams of specialized agents to work in parallel, delegate tasks, and message each other. [AgentCraft](orchestration/agentcraft.md) reimagines orchestration as an RTS game interface. [Paseo](orchestration/paseo.md) extends this to mobile, while [Supacode](orchestration/supacode.md) brings 50+ isolated worktree agents into a native terminal. [Loop Engineering](orchestration/loop-engineering.md) provides patterns and CLI tools for designing the system that prompts your agents. [Fugu](orchestration/fugu.md) delivers multi-agent orchestration as a single model. A new wave of human+agent workspaces — [AgentSpace](orchestration/agentspace.md), [Lemma](orchestration/lemma.md), and [Paca](orchestration/paca.md) — brings agents into shared team structures with roles, governance, and task boards.

## Protocols and specs

[Protocols](protocols/index.md) like [MCP servers](protocols/context7.md), [Fallow](protocols/fallow.md), and [CodeGraph](protocols/codegraph.md) give agents programmatic access to external systems. [Specs](specs/index.md) provide the structural backbone: [OpenSpec](specs/openspec.md) defines lightweight, API-key-free specifications, [Spec Kit](specs/spec-kit.md), [BMAD-METHOD](specs/bmad-method.md), and [ASDLC.io](specs/asdlc.md) offer GitHub-native, team-oriented, and industrial-scale approaches, and [Open Knowledge Format](specs/open-knowledge-format.md) standardizes agent-readable knowledge bundles.

## Ecosystem

Surrounding tools fill the gaps agents do not cover natively. [RTK](ecosystem/rtk.md), [snip](ecosystem/snip.md), [tok](ecosystem/tok.md), [tkn](ecosystem/tkn.md), [tokf](ecosystem/tokf.md), [ntk](ecosystem/ntk.md), and [tokless](ecosystem/tokless.md) reduce token consumption. [Knowhere](ecosystem/knowhere.md) provides document memory for RAG. [Freestyle](ecosystem/freestyle.md) gives local voice-to-text dictation. [tududi](ecosystem/tududi.md) is a self-hosted productivity system. [Accordion](ecosystem/accordion.md) brings reversible context folding to pi sessions. [Crawlie](ecosystem/crawlie.md) provides SEO/GEO auditing with an MCP server. [Kyde](ecosystem/kyde.md) is a native GPU-rendered commit and diff editor. [Talos](ecosystem/talos.md) is a security-hardened API key server for AI agents.

## Learning

The learning curve is steep but well-documented. From [BIG School's AI Development Course](learning/big-school-ai-dev-course.md) and [Microsoft Learn Labs](learning/microsoft-learn-labs.md) to the [Kaggle 5-Day AI Agents curriculum](learning/kaggle-5-day-ai-agents.md), developers can build competency in tool use, planning, and orchestration. [The Agentic SDLC Handbook](learning/agentic-sdlc-handbook.md) provides a comprehensive PROSE framework.

## How to use this wiki

Start with a category index, follow Related Pages links, or read the [glossary](glossary.md) for terms. The [log](log.md) tracks every ingest and update.
