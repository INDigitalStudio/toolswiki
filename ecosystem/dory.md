# Dory

**Category:** ecosystem
**Status:** active
**Added:** 2026-07-09
**Last verified:** 2026-07-09
**Tags:** container-management, docker, macos, open-source
**Type:** reference
**Level:** beginner

## Description

Dory is a free, open-source native macOS app for Docker & Linux containers, written in Swift with a SwiftUI interface. It is an alternative to OrbStack and Docker Desktop that runs every container in a single shared Linux micro-VM, achieving ~4.7× less idle memory than per-container VM approaches. Universal for Intel and Apple Silicon, GPL-3.0 licensed.

## Key Features

- **One-VM architecture** — all containers run in a single persistent Linux micro-VM via Apple's open-source containerization framework, dramatically reducing memory overhead
- **Docker API compatible** — serves the Docker API on `~/.dory/dory.sock` with a `dory` Docker context; `docker run`, `docker compose`, and existing scripts work unchanged
- **Kubernetes** — one-click k3s inside the shared VM with cluster browser (pods, deployments, services, config maps, secrets, ingresses) and live health, pod exec, scale/restart/rollout controls
- **Linux machines** — full Ubuntu, Debian, Fedora, Alpine, Arch VMs with snapshots, terminal access, and use-case recipes (Node, Python, Go, Rust)
- **Compose support** — `up`/`down` with `.env` + variable interpolation, `depends_on` ordering, and `service_healthy` waiting
- **Networking** — published ports on `localhost`, automatic `*.dory.local` domains, local HTTPS via a local CA
- **x86/amd64 emulation** — runs Intel images on Apple Silicon
- **Migration** — imports images and containers from Docker Desktop or OrbStack
- **Native SwiftUI** — ~6 MB app, ~0% idle CPU, menu-bar agent + full dashboard, light and dark mode, no Electron, no telemetry
- **Free forever** — no per-seat license, no commercial tier, no account, no sign-in

## Links

- [GitHub](https://github.com/Augani/dory)
- [Website](https://augani.github.io/dory)
- [Source Summary](../sources/dory-repo.md)

## Related Pages

- [Ecosystem Index](index.md)
- [davit](davit.md)
- [Glossary](../glossary.md)
