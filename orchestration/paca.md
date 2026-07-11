# Paca

**Category:** orchestration
**Status:** active
**Added:** 2026-06-29
**Last verified:** 2026-06-29
**Tags:** project-management, scrum, ai-native, self-hosted, wasm-plugins
**Type:** reference
**Level:** intermediate

## Description

Paca is a self-hosted, AI-native project management platform that positions itself as a free, open-source alternative to Jira, Trello, ClickUp, and Monday. Its central idea: AI agents participate in the Scrum process as first-class teammates — assigned to sprints, picking up tasks from the board, collaborating on BDD Gherkin specs, and contributing to System Design Documents. The platform ships as a lightweight Go core with a WASM plugin sandbox, MCP server, and Claude Code skill. Every workflow, status, field, and board layout is configuration-driven — no code needed to adapt it to a team's process.

## Key Features

- **Unified Scrumban board** — humans and AI agents share a single real-time board; no separate "AI workspace"
- **In-app AI chat** — chat with AI agents at the project level to plan work, create epics/stories/tasks, and update documentation in plain English
- **Activity diff & revert** — every field change shows a before/after diff; one click reverts a change
- **BDD Gherkin collaboration** — Gherkin scenario editor co-authored by POs, BAs, and AI agents
- **System Design Documents (SDD)** — living architecture docs that keep AI agents contextually grounded
- **MCP server** — connect Claude, custom agents, or any MCP-compatible tool into Paca's data layer
- **Claude Code skill** — `/paca` slash command for task, doc, and sprint management from inside the editor
- **WASM plugin sandbox** — capability-based permission model; plugins declare exactly what host functions they need
- **Real-time updates** — Socket.IO delivery of all board changes
- **Self-hosted Docker Compose** — single-command deploy; your data never leaves your infrastructure
- **OpenHands agent SDK** — AI agents run in isolated sandbox containers via OpenHands
- **Plugin marketplace** — browse and install community plugins from the UI with one click

## Links

- [GitHub](https://github.com/Paca-AI/paca)
- [Source Summary](../sources/paca-repo.md)

## Related Pages

- [Glossary](../glossary.md)
- [Lemma](../orchestration/lemma.md)
- [AgentSpace](../orchestration/agentspace.md)
- [Vibe Kanban](../orchestration/vibe-kanban.md)