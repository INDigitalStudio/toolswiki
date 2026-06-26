# Breathe CLI

**Category:** ecosystem
**Status:** active
**Added:** 2026-06-25
**Last verified:** 2026-06-25
**Tags:** terminal, wellness, breathing, hrv
**Type:** reference
**Level:** beginner

## Description

A terminal app that paces resonance breathing at ~6 breaths per minute for vagal tone training. Single Python file, no dependencies, runs on macOS and Windows 11. Time-of-day auto-select presets, custom ratios, session logging, and safety constraints enforced in code.

## Key Features

- Time-of-day auto-select: balanced (morning), extended (afternoon), calm (evening)
- Custom ratios: `--ratio IN-EX` with safety constraints (no holds, no rapid breathing)
- Session logging to `~/.breathe_log.csv`
- Audio cues via system sounds, toggleable mute
- Immediate exit with terminal restoration
- Safety constraints: no breath retention, no cycles under 8 seconds, exhale at most 2x inhale

## Links

- [GitHub](https://github.com/marekkowalczyk/breathe-cli)
- [PyPI](https://pypi.org/project/breathe-cli/)
- [Source Summary](../sources/breathe-cli-repo.md)

## Related Pages

- [Glossary](../glossary.md)
