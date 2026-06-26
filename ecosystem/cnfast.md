# cnfast

**Category:** ecosystem
**Status:** active
**Added:** 2026-06-24
**Last verified:** 2026-06-24
**Tags:** utility, npm, tailwind, performance
**Type:** reference
**Level:** intermediate

## Description

Fast drop-in replacement for `cn` (clsx + tailwind-merge). Runs **3.8x faster** on average than `tailwind-merge`, up to **7x** on component-heavy code, with byte-identical output. Same API, no code changes needed.

## Key Features

- 3.8x average speedup over `tailwind-merge`, 4.3x on cached re-renders
- Byte-identical output — drop-in replacement, zero behavioral change
- Tagged template form caches by call-site identity for 4.3x re-render speedup
- Migration CLI: `npx cnfast migrate` converts existing clsx/classnames/tailwind-merge projects
- shadcn/ui registry integration: `npx shadcn@latest add aidenybai/cnfast/cn`
- Exports `clsx`, `twMerge`, and `twJoin` for gradual migration
- 9.43 KB gzipped bundle

## Links

- [GitHub](https://github.com/aidenybai/cnfast)
- [npm](https://npmjs.com/package/cnfast)
- [Source Summary](../sources/cnfast-repo.md)

## Related Pages

- [Nub](nub.md)
- [RTK](rtk.md)
- [Glossary](../glossary.md)
