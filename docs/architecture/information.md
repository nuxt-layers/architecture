# Information architecture

**Status:** Normative under [ADR-0022](../decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md).

## Ownership and common models

Each authoritative fact has one responsible owner. The owner controls its meaning, validation, approval, access, correction, retention and withdrawal. Physical storage, runtime representation and authority are distinct. Derived copies remain attributable, purpose-limited, replaceable and recoverable. Apply [Persistence](persistence.md), the Security and Privacy Standards and the Installation Architecture.

Use common, versioned logical models where information types recur. Do not standardise unrelated business entities into a universal record or require identical physical tables. The owner of the corresponding responsibility publishes the authoritative public schema and semantics; contributing artefacts use that contract without importing private implementation.

| Information type | Contract or schema authority | Required common meaning |
|---|---|---|
| Native guidance | Designated resource consumer for its common contract; source owns subject matter | Source namespace, stable topic and context keys, release, locale, revision, safe content, access intent |
| Interface messages | Source presentation owner; common resource convention under ADR-0011 and Presentation Standard | Namespace, message key, locale, typed parameters, approved value and release/revision |
| Discovery projection | Designated discovery owner; source owns disclosure and record semantics | Source and resource identity, revision, locale, searchable fields, access, provenance and lifecycle |
| Domain metadata | Shared vocabulary authority; source for assignments | Vocabulary/version, term identity, source attribution and applicable scope |
| Events | Originating owner; designated transport owner for delivery envelope | Stable origin and event identity, committed revision, type, correlation, minimal approved facts |
| Assets | Responsible record owner; designated byte-storage and media authorities for their public interfaces | Stable reference, ownership, media type, classification and scope |
| Errors | Originating owner; designated error-projection authority for shared result shapes | Stable code, category, message key, disclosure and outcome certainty |
| Diagnostics, evidence and telemetry | Respective diagnostic, accountable evidence and telemetry authorities | Separate approved diagnostic, accountable evidence, metric and trace models; no common record master |
| Caller, access and assurance | Responsible identity, session or access-decision authority | Trusted principal, executing service, scope, delegation, assurance, decision and validity |
| Time and temporal interpretation | Designated temporal contract authority | Instant, local date, time zone, effective interval and temporal provenance |
| Policy and procedure | Governed policy authority for evaluation; procedural authority for completion evidence; operation owner for execution | Applicable revisions, scope, facts, conditions, completion and validity, distinct from authority and execution |
| Operation outcomes, pagination, money and quantities | Responsible domain owner; common interoperability semantics governed by this model | Outcome certainty and operation identity; bounded continuation and completeness; currency/unit, exact representation, precision and rounding |

The [responsibility allocations](responsibility-boundaries.md#shared-information-and-consumption-authorities) and accepted ADRs identify designated owners. Specific field types, cardinality, limits and compatibility belong in the responsible conceptual specification and actual public contract. Do not create a universal data model package, central CRUD service or shared business schema.

## Shared interoperability semantics (FAC-06, FAC-11)

These are shared semantic requirements, not a universal request type, implementation SDK or new service. The public interface structures defined in ADR-0012 take priority; implementation-specific schemas belong in each owner's independently published contract.

| Semantic concern | Required interoperability |
|---|---|
| Caller, authority and scope | Host-supplied trusted caller and current resource-aware access decision; distinguish initiating actor, executing service, delegation, assurance and recency; preserve tenant/group/resource scope; never trust client-supplied authority |
| Identity and reference | Opaque owner-issued ID, owner/contract identity, type where necessary, scope, source revision and permitted disclosure; Real-world party, digital principal and descriptive personal references are not interchangeable |
| Money and quantities | Exact decimal representation, explicit currency/unit, scale and rounding rule/version; never infer unit conversion or financial recognition from quantity or payment status |
| Time | Distinguish instant, local date, zone, effective interval, observation and recording time; the designated temporal authority defines how time values are interpreted; use explicit interval boundary conventions and ambiguous/non-existent local time handling |
| Commands and outcomes | Stable operation/idempotency reference, expected revision and request digest where consequential; distinguish accepted, rejected, pending, committed, partial and unknown; reconcile original operation before retry; transport receipts never prove source commit |
| Events and evidence | Event ID, type and version assigned by the originating artefact, source scope/revision, effective/recorded time, correlation/causation and minimised evidence; source transaction and outbox atomic where durable mutation requires an event; transport custody and consumer effect independently acknowledged |
| Errors | Error code and category identifying the originating artefact, safe message and explicit outcome certainty; the error-projection authority provides advisory projection only; no automatic retry or rollback |
| Provenance and disclosure | Source authority, observation/validity, completeness, policy/effective version, purpose and audience; redact independently, propagate stale/unknown; no evidence or rights transfer by reference alone |

### FAC-06 — Consumption evidence

Resource owners own actual measurement, its quality and corrections. Keep contractual allowance and seat allocation, rating and assessed charges, and derived analytical views with their respective authorities. Apply the approved [responsibility allocations](responsibility-boundaries.md#shared-information-and-consumption-authorities). Do not introduce a central metering owner or duplicate ledger.

| Logical field | Semantics |
|---|---|
| Source owner, resource and measurement ID | Stable scoped identity, no inferred customer or party |
| Metric/definition version, quantity and unit | Exact quantity; distinguish cumulative counter, delta, duration and snapshot; documented conversion, rounding and reset rules |
| Period and timestamps | Explicit effective interval (prefer start-inclusive/end-exclusive), zone where required, observed/recorded instant |
| Scope and attribution | Trusted tenant, eligible resource, attributable beneficiary/allocation reference and authorised purpose |
| Quality and lineage | Measurement source, revision, evidence, coverage, provisional/confirmed/unknown status; supersedes or corrects exact prior revision |
| Receipt and correction | Consumer acknowledges exact evidence revision as accepted/held/rejected/unknown; no implied charge or entitlement; reconcile duplicates, late arrival, resets, corrections and missing coverage |

Resource owner validates measurement and applies its own atomic capacity control where required. The entitlement authority supplies allowance and allocation policy/revision; a measurement is not a capacity reservation. The charging authority validates applicability, rating period and duplicate evidence, then owns charge adjustment; the analytical authority states how complete and current its results are. Never silently turn missing usage into zero. Avoid personal activity detail unless separately justified. No common physical meter store is mandated.

Acceptance verifies that duplicate delivery never charges twice. Late corrections affect only the appropriate subsequent owner revision. Reject incompatible units, identify counter resets and qualify missing coverage as unknown. Stale allowances do not authorise allocation. Tenant switching never exposes another tenant's usage. Each consumer qualifies its receipt independently. These conditions describe intended behaviour, not verified implementation.

### Cross-owner exchange semantics

Information exchange conveys the producer's qualified fact, not the recipient's decision or an automatic change of authority. Distinguish:

| Producer truth | Consumer responsibility |
|---|---|
| Qualified identity or representation reference at a stated revision | Independently establish the applicable domain role or immutable transaction snapshot |
| Contractual terms, approved time or planned assignment | Determine the applicable domain result; a plan is not actual activity or entitlement |
| Commitment, charge, issued document or provider execution evidence | Independently establish financial recognition, settlement or coordination outcome |
| Committed event and transport custody | Independently apply and deduplicate consumer effects; delivery is not completion |
| Presence, learning finding or formal determination | Independently decide specialist recognition or issuance; no automatic award or revocation |
| Assessment evidence or adjudicated finding | Independently enforce the source's obligations; the finding does not grant publication authority |
| Governed rule or procedural completion bound to an operation and revisions | Validate the applicable conditions and current evidence; the operation owner independently commits |
| Applicable legal duty, right, retention restriction or hold | Apply the instruction within owner scope; report completed, blocked, partial or uncertain outcomes |

Actual producer and consumer allocations follow the accepted ADRs, [Responsibility boundaries](responsibility-boundaries.md) and the source specifications. Do not infer a mandatory dependency from an exchange example. Validate declared contract versions and required inputs through the [artefact discovery model](artefact-discovery.md), independent consumer fixtures and the applicable acceptance gates.

## Canonical public contracts

For recurring public interfaces and information shapes, identify one responsible contract authority, including a governing common definition where no individual domain owns the shared semantics. Approve meaning, invariants, constraints, compatibility and failure behaviour before deriving implementation definitions. The responsible owner publishes a versioned machine-readable representation where applicable: a schema for serialisable data (for example JSON Schema), public TypeScript types/signatures for callable interfaces, and protocol schemas for external exchanges. No single schema language is imposed on non-serialisable behaviour.

Derive types, runtime validation, documentation extracts and conformance fixtures reproducibly from the canonical definitions where the formats support it. Where derivation is not possible, verify equivalence against the authoritative definitions. Retain self-contained human-readable public contracts and independently consumable exports. Declare exact supported schema and contract versions, semantic constraints and compatibility; a TypeScript assignment, generated type or passing schema check does not establish behaviour. Use representative positive, negative, version-compatibility and failure/outcome fixtures across independent providers and consumers. Prevent handwritten incompatible copies and detect drift during acceptance.

Owner-published public contract exports or small independently versioned, dependency-light contract packages may be used where they materially reduce divergence. Keep contract definitions free of private runtime state and provider SDKs; avoid importing an implementation solely for types, and assess actual package and runtime graphs under ADR-0016. Reuse existing approved definitions before creating packages; no universal shared package, duplicate schema authority or mandatory runtime registry. Select and record compatible contract definitions under ADR-0008. Establish actual definitions and distribution in the responsible artefact reviews; the governing model is not a claim of implemented schemas.

## Resource contributions and activation

Selected artefacts declare their public resources through the [Composition Standard](../standards/composition-standard.md). Discover from exact selected package releases or approved protected providers; never scan arbitrary installed packages. Source files (including `help/` and `i18n/`) remain source-owned release resources. The host contributes its own resources through the same conventions.

The responsible consumer validates schema, identities, source provenance, version, language, access and compatibility, then compiles or ingests into its owned runtime representation. Bulk load and reconcile by stable keys and revisions. Stage and validate a complete generation before switching; distinguish removed, changed, unchanged and newly contributed resources. Failed validation cannot activate a partial or incompatible required generation. Rollback restores matching releases and representations without reviving current suppression, withdrawal or revoked access. Where multiple application releases coexist, isolate or filter representations by applicable release.

Use persistent runtime stores where they improve query, lifecycle or operational behaviour. A compiled resource representation does not become a competing editorial authority. Cache read-mostly resources where beneficial; justify runtime persistence and avoid repeated store access for individual static values. Independently managed translations and publications retain their designated authority. Apply [ADR-0011](../decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) for the approved native guidance and message resource conventions, and [Application composition](application-composition.md#declarative-contributions-and-activation) for generic activation and dependency rules. Protected resources stay outside public distributions, client bundles and public caches.

## Published information exchange

Use direct typed calls by default; use approved database read interfaces, HTTP or asynchronous transport where appropriate to the workload and deployment. Apply the [Persistence public data interface rules](persistence.md#published-database-read-interfaces). Declare source owner, public contract and version, schema, selected scope, field allowlist, purpose, access and rights, snapshot/change/withdrawal semantics, readiness and failure behaviour. Consumers must not infer permission from access to a connection or a resource declaration.

For mutable sources, provide consistent bounded snapshots and committed change positions where consumers require incremental maintenance. Apply the transactional outbox requirements in [Security Standard §16.5](../standards/security-standard.md#165-integrity-and-events) to changes other artefacts must learn about. Release-bound resources reconcile on deployment; do not invent per-file events. Consumers maintain their own checkpoints, retry, deduplication and recovery state. No host-specific domain mapping or global data ingestion service is required.

## Shared discovery and derived retrieval

Source owners retain authoritative records, operational queries, domain-specific filtering, disclosure rules and detail/action decisions. Reusable cross-domain discovery consumes explicitly approved, minimal, versioned source projections or resource contributions through published contracts. Apply ADR-0022 for the designated discovery owner. A contribution alone does not create a reverse dependency. Consumers requiring reusable free-text discovery declare that contract for the selected mode; contextual lookup, exact reference resolution and native browsing need not depend on it. Do not duplicate common discovery solely to avoid a genuine dependency.

Sources establish canonical resource identity, revision/provenance, approved searchable fields and typed attributes, language, current access and eligibility, rights, retention and correction/withdrawal semantics. The designated discovery owner defines its exact public projection contract; sources retain field semantics and authority. Select efficient bounded bulk exchange, consistent snapshots and committed changes; apply the resource activation, published exchange and lifecycle requirements above and below. Do not automatically include private diagnostic, evidence or other specialist operational records in general discovery; owners retain their specialist query semantics. No discovery result is an access grant or authoritative source detail. Apply [Security Standard §16.3](../standards/security-standard.md#163-authorisation-and-isolation) to candidate selection, inference and current access, including derived results.

Prefer owned derived representations where justified by retrieval, relevance and pagination needs rather than per-query fan-out across all sources. Qualify freshness, completeness, provenance and uncertainty; a valid empty result differs from unavailable or incomplete coverage. Consumers re-authorise authoritative details and actions at the source. The responsible conceptual specification defines discovery functionality, ingestion, ranking, exact projection and operational targets.

## Cross-owner information lifecycle

Each owner controls its records and reference validity. Publish applicable creation, correction, supersession, withdrawal, erasure and restriction changes using approved source contracts. Consumers preserve provenance, scope and effective revision, handle unavailable or withdrawn references without inventing replacement facts, and reconcile derived copies and dependent effects within documented bounds. A reference to another owner's record is not authority to delete it; retention, legal holds and lawful erasure are independently evaluated by each responsible owner. Keep durable status of incomplete, blocked and uncertain lifecycle actions where required; transport delivery is not completion. Apply current access and retention obligations on restore under the Persistence architecture.

## Acceptance

Demonstrate canonical contract conformity and behavioural interoperability between independent providers and consumers, including permission-aware discovery from representative release-bound and dynamic sources where applicable. Demonstrate that the common model is consumable by independent contributors, that selected releases reconcile without manual per-record wiring, that authoritative and derived representations remain distinguishable, and that corrections, access changes, withdrawal, erasure, failure and recovery preserve owner and installation boundaries. Measure representative ingestion cost, resource use and runtime latency against justified targets. Apply the four acceptance gates; the architecture does not establish an implemented schema or provider.
