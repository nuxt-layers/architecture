# ADR-0022 — Cohesive domain architecture and shared information

**Status:** Accepted

## Decision

The platform comprises highly cohesive, loosely coupled, domain-encapsulated artefacts with explicit responsibility constraints. Independent consumption means composition through published contracts with all required prerequisites; it does not mean independent operation without them. Functional completeness and efficient cooperation take precedence over artificial self-sufficiency.

1. Apply the [Architecture Standard](../standards/architecture-standard.md) to all six artefact types. Require dependencies that are necessary to fulfil the selected operating mode. Do not duplicate another owner's functionality or invent fallback modes to avoid dependencies. Preserve the modular-monolith default, acyclic software dependency graph and owner-controlled security and lifecycle.
2. Use shared infrastructure within an installation where appropriate. Retain one authoritative owner for each fact. Standardise recurring information models, resource contributions and public data interfaces under [Information architecture](../architecture/information.md). Use persistence where justified, including derived runtime resources; neither mandate nor prohibit databases indiscriminately.
3. Amend ADR-0002 and the corresponding data-store controls to permit explicitly published, versioned, read-only database interfaces under [Persistence](../architecture/persistence.md). Private schemas, direct writes to another owner's data and cross-owner foreign keys remain prohibited. No application or client may bypass owner disclosure rules, IAM or installation boundaries.
4. Search owns reusable full-text, multilingual, semantic and cross-domain discovery, approved projections, derived indexes and their lifecycle under [Search architecture](../architecture/search.md). Owners retain authoritative queries, domain-specific filtering and retrieval. Help consumes Search for free-text discovery; Help owns context resolution, native resource validation, direct topic retrieval and presentation. A source does not depend on Search or Help merely to contribute information.
5. Adopt PostgreSQL native full-text search, pg_textsearch, pg_trgm, unaccent and pgvector, with ICU-capable PostgreSQL and full-ICU Node.js, as the standard search infrastructure provision. Availability is distinct from use or acceptance; exact release, dependencies, security, recovery and suitability remain subject to provider acceptance. Select multilingual embedding models and execution providers only after licence, quality, security and deployment assessment. Retain the permissive licence policy; do not introduce pg_search, PGroonga, or another specialist engine without separate architectural approval.
6. Adopt these requirements through the normal conceptual design, implementation and acceptance gates in dependency order. Demonstrate a representative integrated application before widespread adoption. Reconcile affected artefacts without blanket storage or package migrations. Programme sequencing and progress remain in the development register and pull requests under ADR-0004 and ADR-0010.

## Compatibility and guardrails

ADR-0001, ADR-0002, ADR-0006, ADR-0008, ADR-0009, ADR-0011, ADR-0012, ADR-0016 and ADR-0019 remain in force as expressly amended. Existing installation isolation, mandatory evidence, privacy, security, public contract compatibility and composition-budget requirements are not weakened. Existing designs are reconciled through approved design reviews; an old optionality or technology decision that conflicts with this ADR is superseded for future acceptance. Do not rely on a proposed interface until its owning implementation contract and verification establish it.

The linked architectural models define detailed operation; this decision does not approve a specific physical table layout, new universal runtime package, embedding model, production deployment or implementation merge.
