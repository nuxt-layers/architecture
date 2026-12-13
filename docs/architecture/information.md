# Information architecture

**Status:** Normative under [ADR-0022](../decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md).

## Ownership and common models

Each authoritative fact has one responsible owner. The owner controls its meaning, validation, approval, access, correction, retention and withdrawal. Physical storage, runtime representation and authority are distinct. Derived copies remain attributable, purpose-limited, replaceable and recoverable. Apply [Persistence](persistence.md), the Security and Privacy Standards and the Installation Architecture.

Use common, versioned logical models where information types recur. Do not standardise unrelated business entities into a universal record or require identical physical tables. The owner of the corresponding responsibility publishes the authoritative public schema and semantics; contributing artefacts use that contract without importing private implementation.

| Information type | Contract or schema authority | Required common meaning |
|---|---|---|
| Native help | Help; source owns subject matter | Source namespace, stable topic and context keys, release, locale, revision, safe content, access intent |
| Interface messages | Source presentation owner; common resource convention under ADR-0011 and Presentation Standard | Namespace, message key, locale, typed parameters, approved value and release/revision |
| Search projection | Search; source owns disclosure and record semantics | Source and resource identity, revision, locale, searchable fields, access, provenance and lifecycle |
| Domain metadata | Metadata for shared vocabularies; source for assignments | Vocabulary/version, term identity, source attribution and applicable scope |
| Events | Originating owner; Message Queue for transport envelope | Stable origin and event identity, committed revision, type, correlation, minimal approved facts |
| Assets | Responsible record owner; Storage/Media for their public interfaces | Stable reference, ownership, media type, classification and scope |
| Errors | Originating owner; Error Normalisation for shared result shapes | Stable code, category, message key, disclosure and outcome certainty |
| Diagnostics, evidence and telemetry | Logging, Audit and Observability respectively | Separate approved diagnostic, accountable evidence, metric and trace models; no common record master |

Specific field types, cardinality, limits and compatibility belong in the responsible conceptual specification and actual public contract. Do not create a universal data model package, central CRUD service or shared business schema.

## Resource contributions and activation

Selected artefacts declare their public resources through the [Composition Standard](../standards/composition-standard.md). Discover from exact selected package releases or approved protected providers; never scan arbitrary installed packages. Source files (including `help/` and `i18n/`) remain source-owned release resources. The host contributes its own resources through the same conventions.

The responsible consumer validates schema, identities, source provenance, version, language, access and compatibility, then compiles or ingests into its owned runtime representation. Bulk load and reconcile by stable keys and revisions. Stage and validate a complete generation before switching; distinguish removed, changed, unchanged and newly contributed resources. Failed validation cannot activate a partial or incompatible required generation. Rollback restores matching releases and representations without reviving current suppression, withdrawal or revoked access. Where multiple application releases coexist, isolate or filter representations by applicable release.

Use persistent runtime stores where they improve query, lifecycle or operational behaviour. A compiled resource representation does not become a competing editorial authority. Cache read-mostly resources where beneficial; justify runtime persistence and avoid repeated store access for individual static values. Independently managed translations and publications retain their designated authority. The [application composition model](application-composition.md#help) defines the approved native-help and message resource integration boundaries. Protected resources stay outside public distributions, client bundles and public caches.

## Published information exchange

Use direct typed calls by default; use approved database read interfaces, HTTP or asynchronous transport where appropriate to the workload and deployment. Apply the [Persistence public data interface rules](persistence.md#published-database-read-interfaces). Declare source owner, public contract and version, schema, selected scope, field allowlist, purpose, access and rights, snapshot/change/withdrawal semantics, readiness and failure behaviour. Consumers must not infer permission from access to a connection or a resource declaration.

For mutable sources, provide consistent bounded snapshots and committed change positions where consumers require incremental maintenance. Apply the transactional outbox requirements in [Security Standard §16.5](../standards/security-standard.md#165-integrity-and-events) to changes other artefacts must learn about. Release-bound resources reconcile on deployment; do not invent per-file events. Consumers maintain their own checkpoints, retry, deduplication and recovery state. No host-specific domain mapping or global data ingestion service is required.

## Acceptance

Demonstrate that the common model is consumable by independent contributors, that selected releases reconcile without manual per-record wiring, that authoritative and derived representations remain distinguishable, and that corrections, access changes, withdrawal, erasure, failure and recovery preserve owner and installation boundaries. Measure representative ingestion cost, resource use and runtime latency against justified targets. Apply the four acceptance gates; the architecture does not establish an implemented schema or provider.
