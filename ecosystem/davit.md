# Davit

**Category:** ecosystem
**Status:** active
**Added:** 2026-07-09
**Last verified:** 2026-07-09
**Tags:** container, macos, swiftui, apple-silicon
**Type:** reference
**Level:** beginner

## Description

Davit is a native macOS UI for Apple's container platform (`apple/container`). Built entirely in SwiftUI, it provides a graphical dashboard for managing Apple's Linux-containers-as-lightweight-VMs stack — the same containers the `container` CLI manages, accessed directly over XPC with no CLI dependency. Think OrbStack or Docker Desktop, but purpose-built for Apple's own container runtime on Apple silicon.

## Key Features

- **Native SwiftUI** — fully native macOS app, no Electron or web views
- **XPC integration** — talks to `container-apiserver` directly over XPC, same path as the CLI
- **Dashboard** — service status, resource counts, disk usage, live aggregate CPU chart
- **Container management** — start/stop/kill/restart/delete, Edit & Recreate, detail views with logs, stats, inspect JSON, terminal, and filesystem browser
- **Image management** — pull with streaming progress, tag, delete, prune, build images via BuildKit
- **Volume management** — create, delete, prune, reveal backing image in Finder
- **Network management** — create with subnet/internal options, delete, prune
- **Machine management** — create/boot/stop/delete Apple container machines (lightweight VMs) with CPU/memory sizing
- **Compose import** — parse and run Docker Compose files with healthcheck, depends_on, profiles, env_file, and /etc/hosts-based service discovery
- **Image building** — drive the platform's BuildKit builder from a context folder and Dockerfile
- **Registry support** — sign in to Docker Hub, ghcr.io, or any registry; Docker credential helpers honored
- **Menu bar extra** — service status and per-container quick actions
- **In-app updates** — checks GitHub Releases, downloads, verifies Developer ID signature, swaps atomically
- **Headless CLI mode** — the app binary doubles as a CLI tool for exec, compose, build, machine, and platform management

## Links

- [GitHub](https://github.com/wouterdebie/davit)
- [Website](https://davit.app)
- [Source Summary](../sources/davit-repo.md)

## Related Pages

- [Ecosystem Index](index.md)
- [dory](dory.md)
- [Glossary](../glossary.md)
