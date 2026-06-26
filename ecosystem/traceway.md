# Traceway

**Category:** ecosystem
**Status:** active
**Added:** 2026-06-25
**Last verified:** 2026-06-25
**Tags:** observability, opentelemetry, tracing, monitoring
**Type:** reference
**Level:** intermediate

## Description

An OpenTelemetry-native observability platform combining logs, traces, metrics, session replay/RUM, exceptions, and AI tracing. Point an OTLP exporter at it and data flows. Self-hosted in 90 seconds via Docker. MIT licensed — every feature is in the box. Ships agent skills for setup and querying.

## Key Features

- Logs, traces, metrics, exceptions, session replay, and AI observability in one system
- Native OTLP/HTTP ingest — no Collector, no glue code, no per-language vendor SDK
- Pure Go symbolicator: sub-microsecond to open a compiled map, p99 lookup under a millisecond
- Standalone OpenTelemetry Collector processor for source map symbolication
- Agent skills: `/traceway-setup` wires OTel, `/traceway` queries telemetry
- Embedded mode: run Traceway inside your Go process with SQLite
- Configurable alerts: Slack, GitHub, email, webhook, Pushover, Telegram

## Links

- [GitHub](https://github.com/tracewayapp/traceway)
- [Website](https://tracewayapp.com)
- [Docs](https://docs.tracewayapp.com)
- [Source Summary](../sources/traceway-repo.md)

## Related Pages

- [SigNoz](signoz.md)
- [ZenithDB](zenith.md)
- [Glossary](../glossary.md)
