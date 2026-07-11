# SkillOpt

**Category:** skills
**Status:** active
**Added:** 2026-07-06
**Last verified:** 2026-07-06
**Tags:** skill, skill-optimization, text-space, frozen-agent, validation-gate
**Type:** reference
**Level:** advanced

## Description

SkillOpt is a text-space optimizer that trains reusable natural-language skills for frozen LLM agents — developed by Microsoft Research. Instead of fine-tuning model weights or hand-crafting prompts, SkillOpt treats a compact skill document (`best_skill.md`, typically 300–2,000 tokens) as the trainable state and optimizes it through a disciplined loop that mirrors deep-learning training: rollout (forward pass), reflection (backward pass), bounded edits (textual learning rate), and held-out validation gates. A separate optimizer model proposes structured add/delete/replace edits on the skill document; a candidate is accepted only when it strictly improves held-out validation performance. The deployed artifact runs against the unchanged target model with zero extra inference-time calls.

Across six benchmarks, seven target models, and three execution harnesses (direct chat, Codex CLI, Claude Code CLI), SkillOpt achieves best or tied-best results on all 52 evaluated (model, benchmark, harness) cells. On GPT-5.5 it lifts average no-skill accuracy by +23.5 points in direct chat, +21.8 inside the Codex agentic loop, and +18.6 inside Claude Code. Optimized skill artifacts transfer across model scales, between harnesses, and to nearby benchmarks without further optimization.

## Key Features

- **Text-space optimization** — trains the skill document, not model weights; frozen agent stays unchanged
- **Training loop** — rollout → reflect → aggregate → select → update → evaluate, with epochs, mini-batch size, and textual learning rate
- **Validation-gated updates** — candidate edits accepted only when held-out selection score improves
- **Bounded edits** — textual learning rate prevents destructive rewrites while maintaining plasticity
- **Rejected-edit buffer** — failed edits become negative feedback for the optimizer
- **Slow/meta updates** — epoch-wise slower updates and optimizer-side meta skill for longer-horizon stability
- **Multi-backend support** — OpenAI, Azure, Claude, Qwen, MiniMax chat backends; Codex CLI and Claude Code CLI execution harnesses
- **Six built-in benchmarks** — SearchQA, SpreadsheetBench, OfficeQA, DocVQA, LiveMathBench, ALFWorld
- **SkillOpt-Sleep** — nightly offline self-evolution engine (harvest → mine → replay → consolidate) behind a held-out validation gate, shipped as `skillopt-sleep` CLI
- **Cross-tool plugin shells** — Claude, Codex, Copilot, Devin, and OpenClaw
- **WebUI dashboard** — Gradio-based monitoring dashboard (port 7860)
- **Transferable artifacts** — exported `best_skill.md` transfers across model scales, harnesses, and nearby benchmarks
- **PyPI package** — `pip install skillopt`

## Installation

```bash
pip install skillopt
# WebUI (optional)
pip install -e ".[webui]"
python -m skillopt_webui.app
```

## Results Summary

| Target Model | Harness | Avg Gain |
|---|---|---|
| GPT-5.5 | Direct chat | +23.5 |
| GPT-5.5 | Codex CLI | +21.8 |
| GPT-5.5 | Claude Code CLI | +18.6 |
| GPT-5.4 | Direct chat | +12.8 |
| GPT-5.4-mini | Direct chat | +12.7 |
| GPT-5.4-nano | Direct chat | +24.9 |
| GPT-5.2 | Direct chat | +16.6 |
| Qwen3.5-4B | Direct chat | +19.2 |
| Qwen3.6-35B-A3B | Direct chat | +9.1 |

Best or tied-best on all 52/52 evaluated cells across 7 models × 6 benchmarks × 3 harnesses.

## Links

- [Repository](https://github.com/microsoft/SkillOpt)
- [Project Page](https://microsoft.github.io/SkillOpt/)
- [Paper (arXiv)](https://arxiv.org/abs/2605.23904)
- [PyPI](https://pypi.org/project/skillopt/)
- [Demo Video](https://youtu.be/JUBMDTCiM0M)
- [Source Summary](../sources/skillopt-repo.md)

## Related Pages

- [Caveman](caveman.md) — token-optimization skill for agent output
- [Ponytail](ponytail.md) — minimal-code skill that constrains agent solutions
- [Improve](improve.md) — skill that audits codebases and writes implementation plans
- [Loop Library](loop-library.md) — catalog of repeatable agent loops
- [Glossary](../glossary.md)