# Sources Category — DOX Contract

## Purpose

Summaries of ingested URLs and documents. `sources/` is the processed output of the ingest workflow, not a raw input folder.

## Ownership

- `index.md` — category index.
- Source summary pages such as `zmx-repo.md`, `supacode-repo.md`, `tokless-repo.md`, `ponytail-repo.md`, `tududi-repo.md`, `open-knowledge-format-blog.md`, `knowledge-catalog-repo.md`, `agentic-sdlc-handbook.md`.
- Exemplar for this category: `zmx-repo.md`.

## Local Contracts

- Source summaries use the sources template from root `AGENTS.md`:
  - `Category: sources`
  - `Type: reference`
  - `Level: all`
  - `Origin: inbox | url`
  - `Added: YYYY-MM-DD`
  - `Raw: https://example.com`
- Each source summary must link to related entity pages in the `Key Entities` section.
- Entity pages must link back to their source summary in the `Links` section.
- `sources/links.md` and `sources/links-categorized.md` are legacy digests; do not add new raw-link dumps here.

## Work Guidance

- Create a source summary whenever the ingest workflow processes a new URL or `inbox/` document.
- Name the slug after the project/repo or document subject, not the raw URL.
- Update `index.md` after adding or changing a source summary.

## Verification

- Run the Lint Workflow from root `AGENTS.md`.
- Confirm every entity page with a source has a reciprocal link.

## Child DOX Index

None.
