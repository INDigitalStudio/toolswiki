# tududi

**Category:** ecosystem
**Status:** active
**Added:** 2026-06-17
**Last verified:** 2026-06-25
**Tags:** productivity, self-hosted, task-manager
**Type:** reference
**Level:** beginner

## Description

A calm, open-source system for organizing life and work: tasks, subtasks, projects, areas, notes, and tags. Self-host via Docker or use managed hosting. Features CalDAV sync, OIDC/SSO, Telegram integration, and a personal REST API.

## Key Features

- Hierarchical organization: areas, projects, tasks, subtasks
- Recurring tasks with multiple patterns, completion-based recurrence, and RRULE support
- Quick notes assignable to projects; tags on tasks and notes
- Telegram integration for capture and daily digests
- CalDAV sync (Nextcloud, Baikal, Apple Reminders, Thunderbird, tasks.org)
- OIDC/SSO with JIT provisioning, account linking, and admin-by-domain
- Personal REST API with Bearer tokens and Swagger docs
- 24-language localization and responsive UI
- Subtasks with progress tracking
- Project sharing and collaboration
- Recurring task parent-child linking with direct parent editing
- Pomodoro timer support
- Productivity assistant with auto-suggest next actions
- Calendar tokens for external calendar integration
- Task events and scheduling
- Multiple OIDC providers (Google, Okta, Keycloak, Authentik, PocketID, Azure AD)
- CalDAV bidirectional sync with conflict detection

## Installation

```bash
docker pull chrisvel/tududi:latest

docker run \
  -e TUDUDI_USER_EMAIL=admin@example.com \
  -e TUDUDI_USER_PASSWORD=your-secure-password \
  -e TUDUDI_SESSION_SECRET=$(openssl rand -hex 64) \
  -v ~/tududi_db:/app/backend/db \
  -v ~/tududi_uploads:/app/backend/uploads \
  -p 3002:3002 \
  -d chrisvel/tududi:latest
```

Then open http://localhost:3002.

## Links

- [GitHub](https://github.com/chrisvel/tududi)
- [Website](https://tududi.com)
- [Docs](https://docs.tududi.com)
- [Source Summary](../sources/tududi-repo.md)

## Related Pages

- [Glossary](../glossary.md)
