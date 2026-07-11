# LLM Council

**Category:** ecosystem
**Status:** active
**Added:** 2026-07-09
**Last verified:** 2026-07-09
**Tags:** llm, multi-model, evaluation
**Type:** reference
**Level:** intermediate

## Description

LLM Council by Andrej Karpathy is a simple local web app that groups multiple LLMs into a council that answers questions together. Instead of asking a single LLM, you can group them into your "LLM Council" — it uses OpenRouter to send your query to multiple models, then asks them to review and rank each other's work, and finally a Chairman LLM produces the final response.

## Key Features

- Stage 1: First opinions — each LLM responds individually
- Stage 2: Review — each LLM reviews anonymized responses from others
- Stage 3: Final response — Chairman LLM compiles into a single answer
- OpenRouter integration for multi-model access
- Local web app (FastAPI + React)

## Links

- [GitHub](https://github.com/karpathy/llm-council)
- [Source Summary](../sources/llm-council-repo.md)

## Related Pages

- [Ecosystem Index](index.md)
- [Glossary](../glossary.md)
