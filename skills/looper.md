# Looper

**Category:** skills
**Status:** active
**Added:** 2026-06-25
**Last verified:** 2026-06-25
**Tags:** skill, loops, agent-workflow, design
**Type:** reference
**Level:** intermediate

## Description

A skill for designing visual, review-gated agent loops before running them. Looper interviews the user, critiques the goal against built-in rubrics, wires in a cross-model reviewer or judge, and produces a portable loop spec. Complements Claude Code's `/goal` and `/loop` commands by providing the design layer that sits in front of both.

## Key Features

- Goal coaching: critiques vague goals and tightens them into checkable criteria
- Verification classification: programmatic (command returns pass/fail), judge (model scores rubric), or human (sign-off)
- Cross-model council: recommends a different model family than the host for review
- Gates and control: plan gate + delivery gate, revision and iteration caps, no-progress signals, budget limits
- Portable artifacts: `loop.yaml`, `loop.resolved.json`, `RUN_IN_SESSION.md`, `run-loop.py`
- Same-session execution handoff or external Python runner
- Built-in rubrics: control, council, goal, verification, model detection

## Links

- [GitHub](https://github.com/ksimback/looper)
- [Source Summary](../sources/looper-repo.md)

## Related Pages

- [Loop Library](loop-library.md)
- [Improve](improve.md)
- [Glossary](../glossary.md)
