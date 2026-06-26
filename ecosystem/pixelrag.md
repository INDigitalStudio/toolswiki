# PixelRAG

**Category:** ecosystem
**Status:** active
**Added:** 2026-06-24
**Last verified:** 2026-06-24
**Tags:** rag, search, visual, screenshot, retrieval
**Type:** reference
**Level:** intermediate

## Description

Visual retrieval-augmented generation system that renders documents as screenshots and retrieves over the images directly. Preserves visual structure (tables, charts, layout, infographics) that text-based parsing loses. Ships a pre-built FAISS index of 8.28M Wikipedia articles, a `pixelshot` CLI, and a Claude Code plugin (pixelbrowse) for screenshot-based browsing. From Berkeley SkyLab & BAIR.

## Key Features

- Document → screenshot tiles via `pixelshot` CLI (Playwright/CDP)
- Visual search over pre-built 8.28M Wikipedia index — no setup, no API key
- Qwen3-VL-Embedding model LoRA-fine-tuned on screenshot data
- Claude Code plugin: `/screenshot` command reads pages as images (charts, diagrams, tables)
- Full pipeline: render → chunk → embed → build-index → serve (FAISS)
- Works on Linux (CUDA) and macOS (Apple Silicon / MPS)
- Apache 2.0 license

## Links

- [GitHub](https://github.com/StarTrail-org/PixelRAG)
- [Live demo](https://pixelrag.ai)
- [API endpoint](https://api.pixelrag.ai)
- [Paper](https://github.com/StarTrail-org/PixelRAG/blob/main/assets/pixelrag-paper.pdf)
- [Source Summary](../sources/pixelrag-repo.md)

## Related Pages

- [Claude Code](../ai-coding-agents/claude-code.md)
- [Knowhere](knowhere.md)
- [Glossary](../glossary.md)
