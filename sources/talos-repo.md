# talos-repo

**Category:** sources
**Type:** reference
**Level:** all
**Origin:** https://github.com/ory/talos
**Added:** 2026-06-29
**Raw:** https://github.com/ory/talos

## Summary
Talos is a web-scale, security-hardened API key server by Ory. It issues, verifies, revokes, and derives API keys and short-lived tokens (JWT, macaroon) for high-throughput systems including user, service, machine-to-machine, and AI-agent workloads. Token derivation produces fine-grained capability tokens that mitigate common API key pitfalls such as over-broad permissions and inability to revoke without rotating the root key. Written in Go; ships as a single binary with three deployment modes (admin, self-service, all-in-one). Supports a side-car deployment pattern for fast local verification with caching and eventual revocation. Part of the broader Ory identity and access ecosystem (Kratos, Hydra, Oathkeeper, Keto). Apache 2.0 for indie/self-hosted deployments; Ory Enterprise License for scalable/HA production. Also available as the managed Ory Network service.

## Key Entities
- [Talos](../ecosystem/talos.md)

## Notable Links
- [GitHub](https://github.com/ory/talos) — source repository (172 stars, Go, Apache 2.0)
- [Ory Network](https://www.ory.sh/) — managed service offering