# ADR-0001 — Capability Repositories and Thin Composition Shells

**Status:** Accepted  

> **Summary:** capabilities live in their own repositories when independence earns it, and applications stay thin composition roots that select capabilities, pass infrastructure and own routes and branding. Layers meet only through public contracts; the default runtime is one modular monolith.

## The decision

A **capability** is defined by the responsibility and rules it owns and the public contract it offers, not by its framework, package or deployment. A user-facing feature need not be a separate capability or repository. Responsibility, implementation and deployment are separate decisions.

A capability MAY use a Nuxt Layer, a framework-independent TypeScript implementation with a Nuxt adapter, or another justified form. A Nuxt Layer remains a framework integration mechanism, not the definition of a capability. Stateless libraries (ADR-0011) and infrastructure integration libraries (ADR-0015) remain distinct: using TypeScript alone does not make a package a capability.

The `nuxt-layers` organisation will host separate repositories for cohesive bounded capabilities where independent development provides material value.

Applications will remain lightweight composition roots, whether Nuxt-based or framework-independent. They integrate the latest accepted development revisions of capabilities, provide application and deployment configuration, connect infrastructure and own application-specific routing and branding.

Cross-capability interaction occurs through declared public contracts. Repository separation does not permit consumers to depend upon another capability's private implementation.

The default runtime remains a modular monolith. A separate repository does not mean that the capability must run as a separate service.

## Guardrails

A new repository requires a cohesive artefact responsibility and independent-development justification under ADR-0019. Microscopic repositories are discouraged.

The combined dependency graph (including contract requirements and direct Nuxt extension edges) must remain acyclic. Capability services are connected through their public ports by the host's composition call ([ADR-0012](ADR-0012-trivial-composition.md)), never by mutual domain dependencies. Deliberate Nuxt `extends` for documented public framework contributions and schema-validated specialisation are permitted under [ADR-0016](ADR-0016-controlled-layer-specialisation-and-composition.md); this does not grant access to private implementation or alter domain ownership.

<a id="installation-architecture-supplement-29-november-2026"></a>

## Installation architecture

Apply [Installation Architecture](../architecture/installation-architecture.md). Every operational installation has exclusive supporting physical or virtual infrastructure (or an exclusive set), subject to the non-operational test exception. The host composition owns initialisation and durable technical coordination, not source-owned domain facts; federation preserves installation independence.
