# SkillOpt Repository

**Category:** sources
**Type:** reference
**Level:** all
**Origin:** url
**Added:** 2026-07-06
**Last verified:** 2026-07-06
**Status:** active
**Raw:** https://github.com/microsoft/SkillOpt

## Summary

GitHub repository for SkillOpt, a text-space optimizer that trains reusable natural-language skills for frozen LLM agents. Developed by Microsoft Research. Treats a skill document (`best_skill.md`, typically 300–2,000 tokens) as the trainable state of a frozen agent and optimizes it through a loop mirroring deep-learning training: rollout (forward pass), reflection (backward pass), bounded edits (textual learning rate), and held-out validation gates. Ships as a Python package (`pip install skillopt`) with six built-in benchmarks, multi-backend support (OpenAI, Azure, Claude, Qwen, MiniMax), execution harness integration (direct chat, Codex CLI, Claude Code CLI), a WebUI dashboard, and the `skillopt-sleep` nightly self-evolution engine.

## Key Entities

- [SkillOpt](../skills/skillopt.md)

## Notable Links

- [Repository](https://github.com/microsoft/SkillOpt) — source code, configs, checkpoints
- [Project Page](https://microsoft.github.io/SkillOpt/) — visual walkthrough and results
- [Paper (arXiv)](https://arxiv.org/abs/2605.23904) — full method, ablations, per-cell results
- [PyPI](https://pypi.org/project/skillopt/) — install package
- [Demo Video](https://youtu.be/JUBMDTCiM0M) — visual overview of the training loop
- [v0.2.0 Release](https://github.com/microsoft/SkillOpt/releases/tag/v0.2.0) — SkillOpt-Sleep, cross-tool backends