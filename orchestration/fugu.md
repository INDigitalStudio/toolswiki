# Fugu

**Category:** orchestration
**Status:** active
**Last verified:** 2026-07-09
**Tags:** multi-agent, orchestration, sakana, model-routing
**Type:** reference
**Level:** advanced

## Description

Sakana Fugu is a multi-agent system delivered as a single model. Rather than picking one frontier LLM, Fugu dynamically orchestrates a pool of them — delegating subtasks, routing by capability, and designing the communication topology between agents on the fly. You call one API (Sakana's Chat Completions or Responses endpoint) and Fugu handles the rest, presenting itself as a single LLM that internally coordinates multiple models.

Built on two ICLR 2026 papers:
- **TRINITY** — an evolutionarily-optimized LLM coordinator that delegates three specialized roles to a pool of LLMs, selecting the right model for each role.
- **Conductor** — an RL-trained model that designs agent-to-agent communication topologies, deciding which agents talk to which and in what order.

In Sakana's June 2026 evaluation, Fugu outperformed Gemini 3.1 Pro, Opus 4.8, and GPT 5.5.

## Key Features

- **Multi-agent orchestration as a single API** — call one endpoint, Fugu routes to the right models internally
- **TRINITY coordinator** — evolutionary-optimized, delegates three roles across a pool of LLMs
- **Conductor model** — RL-trained, designs agent-to-agent communication topologies dynamically
- **Sakana API access** — Chat Completions and Responses endpoints
- **One-line Codex install** — `curl -fsSL https://sakana.ai/fugu/install | bash` then `codex-fugu`
- **Demos** — autonomous research (autoresearch) and humanoid robot control

## Install

```bash
curl -fsSL https://sakana.ai/fugu/install | bash
codex-fugu
```

## Links

- [GitHub](https://github.com/SakanaAI/fugu)
- [Source Summary](../sources/fugu-repo.md)

## Related Pages

- [Glossary](../glossary.md)
- [Oh My OpenAgent](../orchestration/oh-my-openagent.md)
- [AgentSpace](../orchestration/agentspace.md)