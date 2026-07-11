# Talos

**Category:** ecosystem
**Status:** active
**Added:** 2026-06-29
**Last verified:** 2026-06-29
**Tags:** api-keys, security, auth, oidc, go
**Type:** reference
**Level:** advanced

## Description
Talos is a web-scale, security-hardened API key server for users, services, machine-to-machine communication, and AI agents. It issues, verifies, revokes, and derives API keys and short-lived tokens (JWT, macaroon) for high-throughput systems. Token derivation brings fine-grained capability tokens that avoid common API key pitfalls such as over-broad scopes and inability to granularly revoke. Ships as a single Go binary with three deployment modes and an optional side-car pattern for fast offline verification. Part of the Ory ecosystem (Kratos, Hydra, Oathkeeper, Keto). Open source under Apache 2.0 for indie deployments; Ory Enterprise License for scalable/HA production. Also available as the managed Ory Network service.

## Key Features
- API key issuance, verification, and revocation at scale
- Token derivation — JWT and macaroon tokens derived from long-lived API keys
- Offline verification for derived tokens (no database lookup required)
- Horizontal scaling with Postgres, MySQL, or CockroachDB backends
- Side-car deployment for fast local verification with caching and eventual revocation
- Three deployment modes: admin, self-service, all-in-one
- Structured logging, metrics, and tracing built in
- Import externally-issued API keys
- Ory Network managed service option

## Links
- [GitHub](https://github.com/ory/talos)
- [Source Summary](../sources/talos-repo.md)

## Related Pages
- [Glossary](../glossary.md)
- [Sideshow](../ecosystem/sideshow.md)
- [RTK](../ecosystem/rtk.md)