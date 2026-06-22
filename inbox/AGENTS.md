# Inbox — DOX Contract

## Purpose

Raw ingestion input for the Tools Wiki. This folder is a temporary holding area for URLs, documents, and notes that have not yet been processed into the structured wiki.

## Ownership

- Any files dropped here by users or agents before ingest: bookmarks, exported documents, link dumps, notes, partial drafts.
- This folder does **not** contain wiki output pages.

## Local Contracts

- Agents may **read** from `inbox/` during ingest, but must never treat `inbox/` files as authoritative wiki content.
- Do not move or copy `inbox/` files directly into category folders or `sources/`.
- Ingest must create a new `sources/<slug>.md` summary and, when appropriate, a new `<category>/<slug>.md` entity page.
- Delete or archive processed `inbox/` items only after the ingest workflow is complete and lint passes.

## Work Guidance

- To ingest a URL: use the `toolswiki` skill or run the manual ingest workflow from the root `AGENTS.md`.
- To ingest an `inbox/` document: validate the path is inside `inbox/`, dedupe against existing wiki pages, fetch/read the document, then create the source summary and entity page.
- If an `inbox/` item is unclear or lacks a clear subject, note it in `log.md` rather than guessing a category.

## Verification

- No automated checks. After ingest, confirm the source summary exists and the input is no longer needed in `inbox/`.

## Child DOX Index

None.
