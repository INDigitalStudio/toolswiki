# kiac

**Category:** ecosystem
**Status:** active
**Added:** 2026-06-24
**Last verified:** 2026-06-24
**Tags:** kubernetes, apple-silicon, containers, dev-tool
**Type:** reference
**Level:** intermediate

## Description

kiac (Kubernetes in Apple Containers) creates local Kubernetes clusters where every node is its own lightweight VM on Apple's native `container` runtime. Each node boots as a separate VM with its own kernel, kubelet, and cgroups — hardware-grade isolation without Docker Desktop, Lima, or QEMU. Ships metrics-server, local-path storage, and MetalLB LoadBalancer preconfigured out of the box.

## Key Features

- Hardware-grade isolation — each node is one lightweight VM with its own kernel
- `kubectl top nodes` works immediately (metrics-server preconfigured)
- Default StorageClass (local-path-provisioner) for PVCs
- MetalLB LoadBalancer — Services get a real EXTERNAL-IP, no `<pending>`
- Direct networking — routable IPs on macOS 26+, hit NodePorts directly
- Multi-node clusters with `--workers N`
- Web console via `kiac ui`
- Coexists with Docker Desktop, kind, and k3d (never touches Docker socket)
- Kubernetes 1.32–1.36 support
- Homebrew install: `brew install saiyam1814/tap/kiac`

## Links

- [GitHub](https://github.com/saiyam1814/kiac)
- [Website](https://saiyam1814.github.io/kiac/)
- [Source Summary](../sources/kiac-repo.md)

## Related Pages

- [Glossary](../glossary.md)
