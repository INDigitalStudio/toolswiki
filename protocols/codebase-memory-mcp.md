# Codebase Memory MCP

**Category:** protocols
**Status:** active
**Added:** 2026-07-09
**Last verified:** 2026-07-09
**Tags:** mcp, code-intelligence, knowledge-graph, c
**Type:** reference
**Level:** intermediate

## Description

Codebase Memory MCP is a high-performance code intelligence MCP server that indexes entire codebases into a persistent knowledge graph. It supports 158 programming languages and delivers sub-millisecond queries, consuming 99% fewer tokens than raw file reads by returning only the relevant symbols and their relationships. Written in C and distributed as a single static binary with zero runtime dependencies, it provides fast, offline code intelligence for any MCP-compatible AI coding agent.

## Key Features

- **158 language support** — broadest language coverage of any code intelligence MCP server
- **Sub-millisecond queries** — instant symbol lookup and relationship traversal
- **99% fewer tokens** — returns only relevant symbols and edges instead of raw file contents
- **Persistent knowledge graph** — indexes survive across sessions, no re-indexing needed
- **Single static binary** — zero runtime dependencies, trivial installation
- **MCP server** — standard Model Context Protocol interface for any MCP-compatible agent

## Links

- [GitHub](https://github.com/DeusData/codebase-memory-mcp)
- [Source Summary](../sources/codebase-memory-mcp-repo.md)

## Related Pages

- [Protocols Index](index.md)
- [CodeGraph](codegraph.md)
- [Glossary](../glossary.md)
