# Search architecture

**Status:** Normative under [ADR-0022](../decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md).

## Responsibilities

Search owns reusable discovery, source registration, projection validation, ingestion, indexing, relevance, full-text and multilingual processing, optional semantic enrichment, query/filter/facet/suggestion operations, freshness, suppression, rebuild and recovery. It maintains its own derived datastore and indexes. Search does not own source records, prices, stock, publications, permissions, diagnostic records or evidence. Domain owners retain authoritative queries, current details, actions and domain-specific operational filtering. Logging and Audit retain specialist diagnostic and evidence query semantics; no automatic global indexing of their private contents.

Use Search for reusable free-text discovery in Help and other consuming domains; a full-text feature that requires Search declares it as required for that mode. Contextual lookup, exact reference resolution and browsing need not depend on Search. Do not implement a duplicate search engine to satisfy artificial independence. Source contributions are data/public interfaces, not reverse dependencies on Search. Validate actual bootstrap, calls and event feedback under ADR-0016. In particular, Help's compiler and corpus projection must initialise without Search query readiness; Search can register and ingest the approved projection independently of Help's query-consuming surface, then enable free-text retrieval. Source registration is an explicit composition contribution, not a mandatory dependency on a particular source. Search must not call a Help operation that requires Search during registration or retrieval. Where an actual required service cycle exists, redraw the contract boundary rather than hiding it in the host.

## Source contributions

Register explicitly selected sources from their published contracts, with source-owner approval and host policy. No crawling of private tables or arbitrary packages. A source may publish an approved SQL read interface under [Persistence](persistence.md#published-database-read-interfaces), a typed service, HTTP contract or resource contribution. Choose efficient bulk access appropriate to the selected provider. Search may ingest from a common PostgreSQL installation without per-record network calls. Do not require every source to use SQL or the same datastore.

The common logical projection includes the following information. Search owns its exact versioned schema and source registration contract; source owners define approved fields and semantics.

| Element | Meaning |
|---|---|
| Source, collection, resource type and stable ID | Unique owner-scoped canonical identity; locale/section variants distinguishable |
| Source revision, release applicability and provenance | Ordering or owner-supported comparison, source version and canonical reference |
| Title, summary, searchable text | Only approved discovery fields; original remains authoritative |
| Locale | Actual BCP 47 language of each variant |
| Typed attributes | Registered domain-specific filtering/sorting/faceting fields with declared types, bounds and disclosure rules |
| Access and isolation | Actual installation or tenant/group scope, item/field policy, applicable assurance and audience; no invented scope or index-derived grant |
| Eligibility, expiry and withdrawal | Current publication/moderation/suppression state; revisioned removal and erasure instructions |
| Rights and retention | Applicable reuse, purpose, region and lifecycle constraints |

A source must expose sufficient current authority to support discovery before result selection. If its permission semantics cannot be enforced within candidate retrieval, exclude the affected protected scope from indexing and retrieval. No unknown permission, ambiguous identity or unsupported schema is accepted.

## Ingestion and lifecycle

1. Validate registration, schema, field allowlist, source authority, access and lifecycle.
2. Load bounded consistent snapshots with checkpoints; reconcile release resources against selected package generations. Use approved SQL projections or other public source interfaces. Changes during a snapshot cannot be lost.
3. For mutable sources consume committed change notices through approved transport or replay interface; retrieve the latest authorised projection where necessary. Do not transmit protected record bodies in events contrary to Security §16.5.
4. Apply revisioned, idempotent updates and tombstones; distinguish queued, applied, rejected and uncertain. Persist checkpoints consistently with applied state. Reconcile gaps and prioritise withdrawal, correction and erasure.
5. Build replacement index generations from authoritative projections, validate access, coverage and compatibility, activate atomically for the applicable release/scope and retire old generations. Restore or rollback cannot revive prohibited information.

Search-owned derived persistence is the default for efficient cross-domain retrieval, relevance and pagination. Apply one index lifecycle to common discovery; the physical number of tables, partitions, collections and indexes remains an implementation decision. Domain-scoped authoritative queries remain separate. Do not synchronously fan out over all sources for every global query. Justified scoped live reads or provider alternatives must preserve security, ranking semantics, freshness and bounded cost.

## Retrieval and security

Resolve trusted caller, area, purpose, tenant/group, assurance and current Authorisation decisions before candidate selection. Constrain lexical/vector candidate retrieval, ranking, counts, facets, suggestions, highlights and pagination to authorised scope and fields. Source eligibility and policy revocation must be enforced independently of asynchronous index updates. Unknown protected authority fails closed. An index is never a grant.

Verify against the applicable threat model that shared index statistics, approximate candidate selection, caches, scores, timing and low counts do not disclose protected facts. Measure approximate retrieval recall separately from authorisation: approximate matching may miss relevant results within the authorised subset, but authorisation must not be implemented by discarding results from an unrestricted top-N. If an engine cannot enforce the pre-selection boundary, use isolated indexes or an exact authorised subset strategy. Disclose material retrieval limitations. Any authorisation cache must respect Security Standard §16.3 and the current revocation requirement above. Recheck current access before disclosure and again at authoritative detail/action retrieval. Scope cursors to query, generation, language and policy. Return provenance, qualified freshness and completeness; distinguish unavailable, stale, partial and valid empty.

## Multilingual and semantic search

Support Unicode, BCP 47, locale-aware normalisation, segmentation and appropriate linguistic analysis. Retain original content and apply compatible processing at indexing and query time; configure accent handling by language, preserve meaningful distinctions and use appropriate locale-aware sorting. Full ICU and Node.js Intl.Segmenter are the initial segmentation foundation, not proof of linguistic completeness. Assess representative scripts including CJK, Arabic, Indic and Thai, and adopt justified permissive specialist analysers if needed.

Support lexical relevance (BM25), fuzzy matching, structured filters and facets. Support optional semantic and hybrid retrieval, including multilingual embeddings and cross-language discovery for approved use cases. Separate embedding model/version, dimension, preprocessing, provenance and access boundaries; rebuild on incompatible changes. Embedding creation is not supplied by pgvector. Evaluate model and execution-provider licences, locality, privacy, security, quality, resource cost and recovery before adoption; no external transfer by default and no model is mandated. Semantic similarity neither grants access nor establishes factual authority.

## Infrastructure and verification

Use the standard search infrastructure facilities selected by [ADR-0022](../decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md). Install and operationally qualify compatible versions; create indexes and use embeddings only when justified and authorised. Prefer the existing shared database within an installation, with Search-owned schemas, scoped connections and workload isolation. Scale workers or separate the backend where measured demand requires it. Specialist engines require separate justification and approval.

Set measurable source coverage, freshness, latency, throughput, relevance, multilingual quality, revocation, erasure, index rebuild, workload isolation and recovery targets in Search's specification; demonstrate with real representative datasets and IAM, including restricted fields and negative cases. Test normal and failed snapshots, concurrent changes, duplicate/out-of-order events, unavailable sources, mixed releases, restore, policy revocation and approved semantic modes. Integrated acceptance must show native Help plus dynamic sources and specialist Logging/Audit boundaries. No provisioning or operational acceptance is implied by this document.
