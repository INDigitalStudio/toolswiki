# Crawlie

**Category:** ecosystem
**Status:** active
**Added:** 2026-06-29
**Last verified:** 2026-06-29
**Tags:** seo, geo, crawler, mcp, rust, claude-code
**Type:** reference
**Level:** intermediate

## Description
Crawlie is a fast, free, open-source technical SEO and GEO (Generative Engine Optimization) crawler built in Rust. It crawls any site for broken links, redirects, missing metadata, and 40+ SEO and Generative-Engine checks, providing plain-English guidance on every fix. It runs locally and ships three interfaces: a CLI, an MCP server, and a signed macOS Tauri desktop app. Crawlie returns three distinct scores — Health (SEO), GEO (AI-search readiness), and Accessibility (WCAG) — making it a comprehensive audit tool for both traditional search and AI-driven discovery. A Claude Code plugin marketplace install is available, along with standalone agent skills for audit playbooks.

## Key Features
- 40+ SEO and GEO checks with plain-English fix guidance
- Three separate scores: Health (SEO), GEO (AI-search readiness), Accessibility (WCAG)
- CLI with pretty, JSON, CSV, and HTML output formats
- MCP server with 6 tools: `crawl_site`, `audit_url`, `audit_urls`, `explain_issue`, `list_rules`, `list_reports`/`get_report`
- Claude Code plugin marketplace install available
- Standalone agent skills for audit playbooks
- CI/CD gating via `--fail-on` flag
- Respects robots.txt and sitemap.xml
- Configurable crawl scope with include/exclude globs
- Signed macOS desktop app via Tauri
- Save and replay crawl reports
- npm install for CLI + MCP

## Links
- [GitHub](https://github.com/spronta/crawlie)
- [Source Summary](../sources/crawlie-repo.md)

## Related Pages
- [Glossary](../glossary.md)
- [Sideshow](../ecosystem/sideshow.md)
- [SigNoz](../ecosystem/signoz.md)