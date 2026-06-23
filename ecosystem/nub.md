# Nub

**Category:** ecosystem
**Status:** active
**Added:** 2026-06-23
**Last verified:** 2026-06-23
**Tags:** nodejs, typescript, runtime, package-manager, tool
**Type:** reference
**Level:** intermediate

## Description
Nub is a Rust-based all-in-one toolkit for Node.js that augments stock Node rather than introducing a replacement runtime. It combines TypeScript-first execution, script and package command acceleration, dependency installation, package-manager shims, and Node version management under a single CLI.

## Key Features
- `nub <file>` runs `.ts/.tsx/.jsx` on stock Node with `tsconfig` path support and `.env` loading.
- `nub run` is a `npm run`/`pnpm run`-compatible script runner with monorepo filters.
- `nubx` provides `npx`/`pnpm exec`-style package binary execution.
- `nub install` offers package installation with lockfile-compatibility goals across npm/pnpm/bun workflows.
- `nub node` resolves and installs Node versions from project pins (`.node-version`, `.nvmrc`, `engines`).

## Links
- [Official site](https://nubjs.com)
- [Documentation](https://nubjs.com/docs)
- [GitHub](https://github.com/nubjs/nub)
- [Source Summary](../sources/nub-website.md)

## Related Pages
- [RTK](rtk.md)
- [tokless](tokless.md)
- [Token Optimization](../glossary.md)
