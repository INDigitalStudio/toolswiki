# Learning Category — DOX Contract

## Purpose

Category pages for articles, courses, videos, talks, podcasts, and other learning resources about AI-assisted development. This folder also owns the curated progressive learning paths under `paths/`.

## Ownership

- `index.md` — category index.
- Entity pages such as `karpathy-vibe-coding-agentic.md`, `big-school-ai-dev-course.md`, `comprehension-debt.md`.
- `paths/` subfolder with curated learning paths and skill tree.
- Exemplar for this category: `big-school-ai-dev-course.md`.

## Local Contracts

- Entity pages follow the root `AGENTS.md` entity-page template.
- `index.md` must surface the four curated paths in `paths/` and link to `paths/README.md`.
- Learning paths in `paths/` are structured curricula; keep them coherent and progressive.
- Link to source summaries in `sources/` when available and cross-link to related agents, skills, and specs.

## Work Guidance

- Read `index.md` and exemplar `big-school-ai-dev-course.md` before adding a resource.
- Decide whether a new resource belongs in the general learning list or in a curated `paths/` curriculum.
- Update `index.md` and the master `index.md` after any page change; update `paths/README.md` when adding or retiring a path.

## Verification

- Run the Lint Workflow from root `AGENTS.md`.
- Ensure `learning/index.md` links to `paths/README.md` and that every path file is reachable.

## Child DOX Index

- [`paths/AGENTS.md`](paths/AGENTS.md) — curated learning paths
