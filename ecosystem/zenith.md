# ZenithDB

**Category:** ecosystem
**Status:** active
**Added:** 2026-06-25
**Last verified:** 2026-06-25
**Tags:** database, observability, ai-traces, columnar
**Type:** reference
**Level:** intermediate

## Description

ZenithDB is an open-source, columnar database engine purpose-built for AI agent trace observability. Written in Rust, it exposes HTTP, gRPC, and OTLP endpoints and speaks both SQL and ZenithQL. Its storage engine uses PAX segment format sorted by trace ID, trace-locality compaction, late materialization, embedded Tantivy full-text search, and WAL on object storage.

## Key Features

- PAX columnar segment format with per-row offset directories on wide string columns
- Trace-locality at compaction time — every span of a trace lands in one row group
- Late materialization in the scan operator — wide columns never decoded for filtered-out rows
- Tantivy embedded inline in segments for full-text search
- WAL on object storage with conditional PUT, queryable on PUT-ack
- 18 Rust crates under a single workspace
- Minimal Next.js web console for live segments, queries, compactions, and WAL metrics

## Links

- [GitHub](https://github.com/Polarityinc/zenith)
- [Website](https://zenith.polarity.so)
- [Source Summary](../sources/zenith-repo.md)

## Related Pages

- [Traceway](traceway.md)
- [SigNoz](signoz.md)
- [Glossary](../glossary.md)
