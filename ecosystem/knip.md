# Knip

**Category:** ecosystem
**Status:** active
**Added:** 2026-07-09
**Last verified:** 2026-07-09
**Tags:** linter, dead-code, dependency-analysis, tool
**Type:** reference
**Level:** intermediate

## Description

Knip is a project linter that detects unused files, dependencies, and exports in JavaScript and TypeScript projects. Rather than relying on simple import/export scanning, Knip resolves fine-grained entry points — source files, configuration files, scripts, and more — to build a precise dependency graph. This approach catches dead code that naive scanners miss, including unused npm packages, unreferenced files, and orphaned exports. With 40M+ monthly downloads and 150+ built-in plugins for frameworks and tools, Knip is a standard tool for keeping JS/TS codebases lean.

## Key Features

- **Unused dependency detection** — finds npm packages listed in `package.json` that are no longer imported or required.
- **150+ plugins** — built-in support for frameworks and tools (Next.js, Vite, Webpack, Jest, Vitest, Tailwind CSS, and more).
- **Entry-point analysis** — resolves fine-grained entry points (source files, configs, scripts, binaries) for accurate dead-code detection.
- **Playground** — interactive web playground at [knip.dev/playground](https://knip.dev/playground) for experimenting with configuration.

## Links

- [Website](https://knip.dev/)
- [GitHub](https://github.com/webpro-nl/knip)
- [Source Summary](../sources/knip-website.md)

## Related Pages

- [Ecosystem Index](index.md)
- [Glossary](../glossary.md)
