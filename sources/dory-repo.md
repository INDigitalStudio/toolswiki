# Augani/dory Repository

**Category:** sources
**Type:** reference
**Level:** all
**Origin:** url
**Added:** 2026-07-09
**Raw:** https://github.com/Augani/dory

## Summary

`Augani/dory` is a free, open-source native macOS app for Docker & Linux containers, written in Swift (87.5%) with a SwiftUI interface. It is an alternative to OrbStack and Docker Desktop, running every container in a single shared Linux micro-VM for dramatically lower memory usage (~4.7× less idle memory than per-container VMs). Universal for Intel and Apple Silicon. GPL-3.0 licensed. 930 stars, 21 forks.

Key features: one-VM architecture built on Apple's open-source containerization framework, Docker API compatibility (serves `~/.dory/dory.sock` with a `dory` Docker context), k3s Kubernetes cluster browser, Linux machine VMs (Ubuntu, Debian, Fedora, Alpine, Arch) with snapshots, Compose support, `*.dory.local` domains with local HTTPS, x86/amd64 emulation on Apple Silicon, migration from Docker Desktop or OrbStack, and a ~6 MB native app with ~0% idle CPU. Distributed via Homebrew cask and notarized DMG.

## Key Entities

- [Dory](../ecosystem/dory.md)

## Notable Links

- [Repository](https://github.com/Augani/dory) — Swift source, Xcode project, scripts
- [Website](https://augani.github.io/dory) — project site
- [COMPATIBILITY.md](https://github.com/Augani/dory/blob/main/COMPATIBILITY.md) — per-feature status matrix
- [Benchmark Methodology](https://github.com/Augani/dory/blob/main/docs/research/benchmark-methodology.md) — memory comparison methodology
