# Toolswiki Skill — DOX Contract

## Purpose

Reusable agent skill package that implements the Tools Wiki ingest workflow. It lets any agent ingest URLs or `inbox/` documents into the wiki without requiring built-in project knowledge.

## Ownership

- `SKILL.md` — skill definition and workflow.
- Mirrors, if maintained:
  - `/Users/ima/.config/opencode/skill/toolswiki/SKILL.md`
  - `/Users/ima/.copilot/skills/toolswiki/SKILL.md`
  - `/Users/ima/.pi/agent/skills/toolswiki` (symlink)

## Local Contracts

- The skill must only operate inside `/Users/ima/aitools/toolswiki`.
- Keep the skill in sync with the root `AGENTS.md` schema, categories, and lint workflow.
- Source of truth for this skill: `/Users/ima/.agents/skills/toolswiki/SKILL.md`.
- Do not encode toolswiki content (entity lists, glossary terms) into the skill; agents should read the live wiki at runtime.

## Work Guidance

- Edit `SKILL.md` when the ingest workflow, validation rules, or output formats change.
- Update mirrors after changing the source of truth.
- When adding a new phase or guardrail, also update the root `AGENTS.md` Ingest/Lint Workflow sections if they are the canonical project schema.
- Keep the skill aligned with the DOX framework: Phase 2 reads the DOX chain, Phase 9 runs DOX closeout.

## Verification

- No automated tests. Before considering a skill change complete, simulate an ingest against a sample URL or `inbox/` item and verify the resulting pages match the schema in root `AGENTS.md` and that the DOX chain is updated if needed.

## Child DOX Index

None.
