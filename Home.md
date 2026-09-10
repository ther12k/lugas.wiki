# LugasJS Wiki

**Lugas** is a Bun-native TypeScript web framework: Bun's native router stays authoritative, public APIs are small, explicit, object-based, and statically searchable, and both compile-time and runtime facts are honest systems.

- **Repository:** https://github.com/ther12k/lugas
- **Runtime:** [Bun](https://bun.sh) 1.4.x only
- **License & governance:** see [Governance](Governance)

## Status at a glance

| Capability | Status |
|---|---|
| Bun-native server, typed routes, modules | Available |
| Standard Schema validation (Zod, Valibot, any v1 validator) | Available |
| Ordered guards with typed context enrichment | Available |
| Wire-honest responses (`json`/`text`/`problem`/`empty`) | Available |
| RFC 9457 Problem Details + redacted 500s | Available |
| End-to-end typed client (`lugas/client`, browser-safe) | Available |
| Prebuilt browser artifact (`lugas/client/browser`) | Available |
| Static route manifest + inspection CLI (`lugas-manifest-v1`) | Available |
| Opt-in public asset serving (Linux `dirs`, all-platform `files`) | Available |
| Body budgets (app default + per-route, server ceiling) | Available |
| Service lifecycle (init / drain-ordered shutdown) | Available |
| First-party CORS (`defineApp({ cors })`) | Available (in attested candidate) |
| Server-Sent Events (`sse()` helper) | Available (in attested candidate) |
| Structured logging (`defineApp({ logging })`) | Available (in attested candidate) |
| OpenAPI 3.1 + Scalar reference UI (`defineApp({ openapi })`) | Available (in attested candidate) |
| Drizzle ORM adapter (`lugas/drizzle`, application-owned instance) | Attested in the `0.1.0-beta.3` candidate (M9-001) |

`lugas@0.1.0-beta.2` is published under npm `beta` (it carries the four M8 batteries and the npm README logo fix); `latest` still points at `0.1.0-beta.1` pending an owner dist-tag action. The `v0.1.0-beta.3` candidate (Drizzle, M9-001) is fully attested (source `f3c72e6`, tarball `11d7033e…`) pending owner publication.

The docs site now carries seven per-topic guides — [routing](https://ther12k.github.io/lugas/routing/), [validation](https://ther12k.github.io/lugas/validation/), [guards](https://ther12k.github.io/lugas/guards/), [responses & errors](https://ther12k.github.io/lugas/responses/), [services & lifecycle](https://ther12k.github.io/lugas/services/), the [typed client](https://ther12k.github.io/lugas/client/), and [testing](https://ther12k.github.io/lugas/testing/) — mirrored from `docs/*.md` on `main`.

## Start here

- [[Getting Started]] — install, hello world, validation, guards, client, testing, CLI
- [[CORS]] — opt-in, fail-closed cross-origin policy
- [[Server-Sent Events]] — streaming `sse()` helper with deterministic cleanup
- [[Structured Logging]] — sink contract, access logs, request IDs
- [[OpenAPI and Scalar]] — generated OpenAPI 3.1 + reference UI
- [[Drizzle]] — application-owned Drizzle instance as a service
- [[Service Lifecycle]] — `service()`, drain-ordered shutdown, deadline invariant
- [[Assets and Body Limits]] — public asset serving, body budgets
- [[Compatibility and Roadmap]] — verified matrix, planned batteries
- [[Governance]] — ADRs, owner decision records, evidence reports
