# SkillSpector

**Category:** ecosystem
**Status:** active
**Added:** 2026-06-25
**Last verified:** 2026-06-25
**Tags:** security, scanner, skills, nvidia
**Type:** reference
**Level:** intermediate

## Description

A security scanner for AI agent skills from NVIDIA. Detects vulnerabilities, malicious patterns, and security risks before installing agent skills. Covers 17 vulnerability categories with 68 patterns including prompt injection, data exfiltration, privilege escalation, supply chain, excessive agency, and MCP least privilege.

## Key Features

- Multi-format input: Git repos, URLs, zip files, directories, or single files
- 68 vulnerability patterns across 17 categories
- Two-stage analysis: fast static analysis + optional LLM semantic evaluation
- Live OSV.dev CVE lookups with automatic offline fallback
- Multiple output formats: terminal, JSON, Markdown, SARIF
- Risk scoring (0-100) with severity labels
- Baseline / false-positive suppression via glob-rule or fingerprint baseline
- Docker image for no-Python-required usage

## Links

- [GitHub](https://github.com/nvidia/skillspector)
- [Source Summary](../sources/skillspector-repo.md)

## Related Pages

- [Improve](../skills/improve.md)
- [Ponytail](../skills/ponytail.md)
- [Glossary](../glossary.md)
