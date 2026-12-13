# Information architecture

**Summary:** Each fact has one authoritative owner. Other artefacts use common public definitions to exchange information without taking over the source's responsibilities.

Apply ADR-0022, [Persistence](persistence.md) and the Security and Privacy Standards.

## Ownership and common models

The source owner defines the meaning, validation, approval, access, correction, retention and withdrawal of its information. A derived copy remains attributable to its source and may be rebuilt or erased without changing source authority.

Use a common logical model when several artefacts exchange the same type of information. Do not force unrelated business entities into one record type or physical schema. The designated owner defines the public schema and meaning; [Responsibility boundaries](responsibility-boundaries.md#shared-information-and-consumption-authorities) identifies approved authorities.

| Information | Common meaning |
|---|---|
| Native guidance and interface messages | Source namespace, stable topic/context or message key, release, locale, revision, safe content, access intent and typed message parameters |
| Discovery projections | Source/resource identity, revision, permitted fields, access, language, provenance and lifecycle |
| Metadata | Vocabulary version, term identity, attribution and scope |
| Events | Origin, event identity, committed revision, type, correlation and approved facts |
| Assets | Stable reference, ownership, media type, classification and scope |
| Errors | Source code and category, message key, safe disclosure and outcome certainty |
| Diagnostics, evidence and telemetry | Distinct diagnostic, accountable evidence, metric and trace models |
| Caller and access | Trusted principal, executing service, scope, delegation, assurance, decision and validity |
| Time | Instant, local date, zone, effective interval and temporal provenance |
| Policy and procedure | Applicable revisions, scope, facts, conditions, completion and validity, distinct from authority and execution |
| Operation results, paging and quantities | Operation identity and certainty, bounded continuation and completeness, explicit units and precision |

The owner's public contract specifies actual field types, cardinality, validation and limits. No universal data package, business schema or CRUD service is required.

## Shared interoperability semantics (FAC-06, FAC-11)

These principles govern the meaning of exchanged information. The applicable public interface shapes in ADR-0012 take precedence.

- **Authority and identity:** distinguish initiating actor, executing service, delegation, current assurance and recency. Use opaque, scoped owner-issued references with the relevant type, revision and disclosure constraints. Real-world parties, digital principals and personal profile references are not interchangeable. Never trust client-supplied authority.
- **Money and quantities:** use exact decimal values, currency or unit, precision, scale and rounding rule/version. Do not infer conversion, financial recognition or entitlement from a quantity or payment status.
- **Time:** distinguish an instant, local date, zone, effective interval, observation time and recording time. Use documented interval boundaries and handle ambiguous or non-existent local times through the designated temporal contract.
- **Commands and results:** use stable operation and idempotency references, expected revisions and request digests where consequential. Distinguish accepted, rejected, pending, committed, partial and unknown outcomes. Reconcile the original operation before repeating an uncertain effect.
- **Events:** retain originating identity, type/version, scope, source revision, effective and recorded time, correlation, causation and minimal evidence. Apply the atomic outbox rules in the Security Standard. Transport custody and consumer effect are separate outcomes.
- **Errors:** identify the originating artefact and safe code, category, message and outcome certainty. Error projection is advisory; it does not decide a retry, rollback or business result.
- **Provenance:** retain source authority, validity, observation, completeness, effective policy, purpose and audience. Qualify stale or unknown facts; apply disclosure independently. A reference transfers neither authority nor rights.

### FAC-06 — Consumption evidence

The resource owner measures and corrects usage. The entitlement authority defines allowances; the charging authority assesses charges; the analytical authority reports derived results. Their approved allocations are in [Responsibility boundaries](responsibility-boundaries.md#shared-information-and-consumption-authorities).

A measurement records its source, stable resource and measurement identities, metric definition/version, exact quantity and unit. Distinguish counters, deltas, durations and snapshots. Define conversion, rounding and reset rules.

Record the effective period (normally start-inclusive and end-exclusive), relevant zone, observation and recording times, tenant, beneficiary or allocation reference and authorised purpose. Qualify evidence, coverage and provisional, confirmed or unknown status. Corrections identify the exact earlier revision.

A consumer records its receipt of the evidence revision separately from its business outcome. It handles duplicates, late arrival, resets, missing coverage and corrections. A measurement is not a reservation or charge. Resource owners control applicable capacity; stale allowance evidence cannot authorise allocation.

Do not turn missing usage into zero or retain unnecessary personal activity details. Acceptance must establish that duplicates cannot charge twice, corrections preserve history, incompatible units are refused and tenant isolation holds. No central meter or duplicate ledger is required.

### Cross-owner exchange semantics

The producer's evidence is not the consumer's decision. A planned assignment does not establish attendance; a payment receipt does not determine accounting recognition; a procedural approval does not commit the business operation.

The consumer establishes its own outcome through its authorised rules. Preserve the exact source revision and limitations. Do not infer membership, contractual assent, award, publication authority, access or automatic revocation from evidence alone.

Applicable duties, rights, restrictions and legal holds are applied by each responsible owner. Report actual completed, blocked, partial or unknown results. Validate contract compatibility and behaviour at the applicable acceptance gates.

## Canonical public contracts

For recurring information and public interfaces, identify one authority for the definition. Agree meaning, invariants, validation, compatibility and failure behaviour before implementation.

Publish versioned machine-readable definitions where applicable: schemas for serialisable data, public types and signatures for callable interfaces, and protocol definitions for external exchanges. Use the appropriate format rather than imposing one schema language on all behaviour.

Derive types, runtime validation, documentation and fixtures reproducibly where supported. Otherwise verify equivalence. Retain a self-contained human-readable public contract and independent exports.

Declare supported versions and semantic constraints. Passing a type or schema check does not establish behavioural compatibility. Use positive, negative, compatibility and failure cases across independent consumers and providers. Prevent incompatible handwritten copies.

A focused public contract package is permitted when justified. Keep definitions independent of private state and provider SDKs; avoid importing implementation solely for types. Apply ADR-0008 and ADR-0016 to versions and dependencies. No universal runtime package or registry is required.

## Resource contributions and activation

Select resources from exact package releases or approved protected providers. Apply ADR-0011 and the [Composition Standard](../standards/composition-standard.md#public-resource-contributions). Source files remain with their owners, including native help and message catalogues. The host contributes its own resources under the same convention.

The consumer validates schema, identity, provenance, language, access and compatibility. Reconcile additions, changes and removals by stable identity and revision. Validate a complete generation before activation; a failed or partial generation must not replace a valid one.

Match each representation to its applicable application release. Rollback must not revive current suppression, withdrawals or revoked rights. Keep protected resources outside public distributions, browser bundles and public caches.

Use derived persistence when justified; it does not transfer editorial authority. Cache read-mostly resources where useful rather than querying a store for each static label. Independent publications and translation workflows retain their owners. Apply [Application composition](application-composition.md#declarative-contributions-and-activation) for the dependency boundary.

## Published information exchange

Use public typed calls by default, with HTTP, approved database reads or asynchronous transport where appropriate. Apply [Persistence](persistence.md#published-database-read-interfaces) for database access.

Declare the owner, version, schema, allowed fields, purpose, scope, rights, snapshot and change semantics, withdrawal, readiness and failure behaviour. A connection or declaration is not a permission.

Mutable sources provide bounded consistent snapshots and committed change positions where incremental maintenance is required. Publish required changes using the source's transactional outbox under Security Standard §16.5. Reconcile release resources at deployment rather than inventing per-file events.

Consumers own their checkpoints, retries, duplicate handling and recovery. No host-specific domain mapping or global ingestion service is required.

## Shared discovery and derived retrieval

Source owners retain authoritative queries, operational filtering, disclosure and detail/action decisions. The designated shared discovery owner under ADR-0022 defines the public projection and retrieval contract.

A selected mode requiring reusable free-text discovery must consume that contract. Exact retrieval, contextual lookup and browsing may operate independently. Do not duplicate common retrieval to avoid a dependency.

Publish only approved minimal projections: source identity and revision, searchable fields and attributes, language, access, rights and lifecycle rules. Prefer efficient bounded bulk exchange and justified derived indexes over per-query fan-out. Do not automatically include specialist diagnostics, evidence or other private records in general discovery.

Apply Security Standard §16.3 before candidate selection and disclosure. Recheck source detail and action permissions. State freshness, completeness, provenance and uncertainty; unavailable coverage is not a confirmed empty result. The responsible specification defines ranking, ingestion and performance requirements.

## Cross-owner information lifecycle

The source publishes applicable creation, correction, supersession, restriction, withdrawal and erasure facts. Consumers reconcile their representations within documented bounds, preserving provenance and revision.

A reference is not permission to delete another owner's record. Each owner applies retention, legal holds and erasure obligations to its own custody. Track incomplete and uncertain actions where required. Transport delivery is not completion. Reapply current access and lifecycle obligations on restore.

## Acceptance

Demonstrate independent providers and consumers using compatible public definitions and approved source information. Verify selected resource activation, current access, corrections, withdrawal, erasure, failure and recovery. Measure ingestion cost, resource use and latency against justified targets. Use the applicable acceptance gates; a conceptual model is not an implemented schema.
