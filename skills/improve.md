# Improve

**Category:** skills
**Status:** active
**Added:** 2026-06-25
**Last verified:** 2026-06-25
**Tags:** skill, audit, planning, code-review
**Type:** reference
**Level:** intermediate

## Description

An agent skill by shadcn that audits any codebase and writes implementation plans for other agents to execute. Uses the most capable model for analysis and planning, then dispatches execution to cheaper models. The plan is the product — self-contained specs with verification gates and hard boundaries.

## Key Features

- Nine audit categories: correctness, security, performance, test coverage, tech debt, dependencies, DX, docs, direction
- Parallel subagent fan-out for audit, then advisor re-reads every cited location to vet findings
- Prioritized findings table ordered by leverage (impact / effort, weighted by confidence)
- Self-contained plans with inline code excerpts, verification gates, and STOP conditions
- `execute <plan>` spawns cheaper executor in isolated worktree, reviews result
- `reconcile` refreshes backlog: verify, unblock, retire
- `--issues` publishes plans as GitHub issues
- Never modifies source code itself — only writes to `plans/`

## Links

- [GitHub](https://github.com/shadcn/improve)
- [Source Summary](../sources/improve-repo.md)

## Related Pages

- [Ponytail](ponytail.md)
- [Caveman](caveman.md)
- [Glossary](../glossary.md)
