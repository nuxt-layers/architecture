# Logging — Service Record

**Summary:** Logging records technical diagnostics and tracks their delivery. It helps authorised users identify faults and assess service health.

## 1. Purpose and ownership (LOG-01, LOG-03)

Logging owns:

- Diagnostic records, submission, processing, destination selection, delivery, lifecycle execution and archive export and import.
- Data schemas, repositories, migrations and transactions.
- Initialisation, readiness, recovery and shutdown.
- Configuration schema, validation and application.
- Public contracts, declarations of required operation permissions and thin integrations with public provider contracts.
- Optional GUI, typed client, interaction logic and state.
- Native user help, stable help context identifiers, interface message catalogues, translations and version-compatible resource contributions.

All interactions use documented public interfaces or declared host-supplied ports. Neither Logging nor another artefact may access the other's private code, database schemas or internal state. Prohibit circular runtime and bootstrap dependencies; reciprocal public cooperation must not create recursive processing or mandatory mutual initialisation. The host supplies trusted resources, providers and application policy, not Logging-specific implementation.

Routine diagnostics must not make business operations wait for Logging persistence, remote communication, destination delivery or recovery. Logging failure or saturation must not block or undo an otherwise permitted business operation. Mandatory security and Audit controls retain their own independent guarantees.

| Responsibility outside the artefact | Owner |
|---|---|
| User and artefact identities, tenant hierarchy and registration | Identity; host composition |
| Trusted caller and producer identity | Authentication |
| Roles, grants, permission policy and resource access decisions | Authorisation |
| Message transport, custody, acknowledgement, redelivery, quarantine and transport recovery | Message Queue |
| Source operation, diagnostic data, associations, minimisation and applicable data-handling policy selection | Contributing artefact |
| Approved settings and policy revisions | Configuration and responsible policy owners |
| Applicable privacy, legal and preservation requirements | Privacy and Legal Compliance |
| Normalised error classification and safe error projection | Error Normalisation |
| Due-time scheduling and scheduled execution dispatch | Scheduler |
| Approval workflows and qualified approval outcomes | Workflow |
| Trusted time, applicable time validation and formatting | Clock |
| Cryptographic protection mechanisms | Cryptographic |
| Accountable evidence and custody | Audit |
| Metric histories, traces and alerts | Observability |
| Derived reports and indexes | Reporting and Search |
| Help discovery, validation, resolution, navigation and presentation | Help |
| Effective locale and approved fallback policy | Host application, using the applicable preference contracts |
| Infrastructure, credentials, deployment and database backup/restoration | Host and Infrastructure |

### Objectives and scope

Give authorised technical operators useful, accurate diagnostic information while protecting business-request latency and source authority. Support contributing artefacts, service operators, authorised investigators and independent downstream consumers. Logging is a technical service, not an authority for business outcomes, access grants, Audit evidence, metrics, traces or general reporting.

The framework-independent TypeScript service owns the complete diagnostic lifecycle; optional Nuxt presentation is independently consumable. The host selects and binds public providers and resources, not Logging-specific stores, adapters, screens or policies. Apply [Architecture](../../standards/architecture-standard.md), [Engineering](../../standards/engineering-standard.md), [Security](../../standards/security-standard.md), [Privacy](../../standards/privacy-standard.md), [Composition](../../standards/composition-standard.md), [Capability](../../standards/capability-standard.md), [TypeScript Package](../../standards/typescript-package-standard.md) and, when enabled, [Nuxt Layer](../../standards/nuxt-layer-standard.md) and [Presentation](../../standards/presentation-standard.md). The [descriptor](artefact.json) identifies the applicable accepted decisions.

### Applicability and unresolved matters

**Not Applicable — independent business-state ownership, business workflow, commercial entitlement or charging:** Logging owns technical diagnostics; sources and approved policy/approval authorities retain those responsibilities. Applicable policy restrictions and protected approvals still apply.

**Not Applicable — general search index, report engine, independent identity or permission service:** Logging owns scoped queries, summaries and diagnostic health; other artefacts own wider discovery, reporting and IAM.

**Not Applicable — mandatory Nuxt, remote HTTP, broker or external destination:** the minimum headless deployment uses direct typed calls and real persistence. Optional supported modes remain fully specified, not waived.

No outstanding conceptual scope decision or unresolved contract relationship is identified within the agreed Logging design. The independent host composition of Help resolves the previous reciprocal declaration; actual provider and package compatibility must be demonstrated at G2–G4. Exact shipped signatures, configuration values within approved limits, storage implementation and provider compatibility evidence belong to implementation and acceptance. This is an intended design, not an implementation status or G1 approval.

## 2. Diagnostic lifecycle (LOG-02, LOG-05, LOG-06)

<a id="design-functional-design"></a>

### Functional design and lifecycle

**Summary:** Defines technical diagnostic processing, governed lifecycle and source-owned effects (LOG-02, LOG-05, LOG-06).

Keep diagnostic submission, storage and delivery outcomes and times distinct.

| Stage | Required behaviour |
|---|---|
| Diagnostic submission | Offer a bounded non-blocking submission path for routine diagnostics. Validate the source-prepared diagnostic and policy references, consume trusted identity assertions from Authentication and enforce access decisions from Authorisation before accepting diagnostics. Defer expensive checks off the business request path; pending submissions are not accepted records. |
| Persistence | Persist permitted records asynchronously in bounded batches with their applied policy, revision and provenance. Commit before confirming durable storage. Report failure or uncertainty; never substitute memory for durable storage. |
| Delivery | Route only to currently permitted destinations. Isolate bounded asynchronous delivery to the local and optional external destinations; one slow or failed destination must not stall persistence or other destinations. Record attempts, acknowledgements, refusals and uncertain writes. |
| Recovery | Automatically reconcile interrupted and abandoned work during initialisation and normal operation. Retry only when safe, using durable request identity and qualified provider evidence. Recover without duplicating committed effects. |
| Retention | Identify eligible records using applicable retention policy. Obtain current preservation authority before disposal. Execute permitted expiry, restriction or erasure and record the outcome. |
| Archive import | Validate an authorised archive against current scope, integrity, disclosure, retention and preservation requirements. Preserve original provenance and record the import separately. |

<a id="design-functional-design-receipt-persistence-and-lifecycle"></a>

#### Receipt, persistence and lifecycle

Cursors bind to the authorised scope and filters. IDs and request IDs are scoped and opaque. Repeat the same event or command ID with the same content to obtain its known outcome; reject conflicting reuse. Pending means bounded hand-off, not diagnostic acceptance or durable storage; accepted means the diagnostic has passed validation and satisfies applicable requirements, with durability confirmed only by commit. Volatile pending work may be lost on interruption; expose this limitation and account for detectable losses and unknown coverage. Uncertain writes remain uncertain until qualified reconciliation. Provide a bounded submission mode and an explicit durable-confirmation mode for callers requiring it; routine business paths use the former and do not wait for remote acknowledgement.

A diagnostic remains pending until validation and applicable decisions are complete. Acceptance and durable commitment are separate facts; only a confirmed commit exposes a stored record. On known refusal or known non-commit, return the corresponding safe receipt; uncertain effects require reconciliation using the original identity. Source retry must not invent a new event identity. The [data model](#design-data-model) defines the states, identity and time evidence; [operational requirements](#design-operational-requirements) defines work limits and recovery.

A delivery attempt begins only for a committed permitted record and currently permitted destination. Record each attempt separately; delivered requires qualified acknowledgement, refusal is terminal for that attempt, exhaustion is the approved retry limit and uncertain requires reconciliation before another effect. A restriction blocks affected disclosure/delivery; expiry or erasure removes protected payload and associations as required. Never restore prohibited data from a retry, cache, archive or backup. Keep independently permitted lifecycle evidence and deduplication markers only. The current authority and policy determine eligible transitions; no retrospective claim of source success.

<a id="design-functional-design-distributed-diagnostic-submission"></a>

#### Distributed diagnostic submission

Logging may consume [Message Queue](../message-queue/services-record.md) through its public contract for asynchronous diagnostic submission in distributed deployments. The Message Queue contract accepts committed source-owned outbox messages. Where this mode is selected, Logging supplies a bounded producer-side diagnostic outbox through its own public integration. After synchronous local hand-off, Logging commits the source-owned diagnostic envelope and recoverable hand-off checkpoint asynchronously to its own scoped durable store; Message Queue consumes committed items through public claim/acknowledgement ports. Logging retains the item until qualified durable transport custody is established, subject to current policy and lawful disposal. Preserve verified producer context, scope, envelope version and original event identity. Protect outbox contents under the same applicable disclosure, retention and cryptographic constraints. Pending volatile hand-off may be lost before outbox commit; an outbox commit or transport custody receipt does not establish destination Logging acceptance or durable diagnostic storage. Report bounded capacity, loss and uncertain outcomes. No producer-written outbox, source business transaction, database wait or network wait is required for routine diagnostic submission. Provision the required durable resources only for the configured queue mode.

Message Queue owns transport custody, routing, acknowledgement, redelivery, retry, quarantine and transport recovery. Logging owns diagnostic validation, acceptance, persistence, deduplication, diagnostic processing recovery and receipt generation. Consume identity assertions from Authentication and enforce decisions supplied by Authorisation through their public contracts. A transport acknowledgement is not a Logging diagnostic receipt. Return the qualified durable diagnostic outcome or terminal disposition required by the Message Queue consumer contract; Message Queue manages the transport acknowledgement and subsequent disposition.

Logging owns its source-side diagnostic outbox, checkpoint and thin public-contract integration, not another queue implementation. Message Queue and other dependencies on the active diagnostic processing path must have a configured direct or HTTP diagnostic submission path that does not depend on the failing provider. Cryptographic returns safe typed outcomes without depending on Logging; no recursive diagnostic path or mandatory mutual initialisation. Diagnostic producers remain independent of transport selection. Receipt retrieval, durable confirmation, queries and administration use a conforming authorised request/response interface; declare operations unsupported by asynchronous diagnostic submission explicitly.

<a id="design-functional-design-committed-lifecycle-facts-and-custody"></a>

#### Committed lifecycle facts and custody

Publish only committed Logging-owned lifecycle facts. The [data model](#design-data-model-lifecycle-event) defines the event envelope and the [public interfaces](#design-public-interfaces-lifecycle-events-and-public-relay) define relay operations. Claims and transport custody do not confirm downstream effects.

Bind claims and checkpoints to authorised scope and consumer identity. Validate current access and disclosure before claim and acknowledgement; preserve recoverability of unconfirmed items. Repeated acknowledgements are idempotent, conflicting or stale tokens are refused, and unknown custody remains unknown pending reconciliation. Message Queue owns transport custody, attempts and redelivery; Logging owns only its committed facts and source-side checkpoints. Neither relay nor transport accesses private stores.

<a id="design-functional-design-scheduled-execution"></a>

#### Scheduled execution

Logging exposes named task handlers through the documented ADR-0012 scheduled-work port (`tasks`), with approved recurrence and scope configured through the responsible authority. Scheduler or a conforming execution provider determines due time and dispatches registered handlers. Logging owns execution eligibility, effects, idempotency and qualified results, not a separate scheduling service.

Handler results use Operation semantics and safe error codes, with source-owned evidence and applicable TimeObservations. Derive stable work identity from the scoped registration, occurrence and affected work; repeated attempts must not duplicate effects. Enforce current permissions, policy, preservation, approval and delegation at execution, respect bounded deadlines and return qualified pending or uncertain results rather than claiming success. Startup recovery and bounded local processing retain their existing semantics; scheduled processing requires a conforming execution provider. No scheduler reads private stores.

<a id="design-functional-design-export-and-archive-import"></a>

#### Export and archive import

Provide native CSV and JSON exports and a versioned, portable diagnostic archive without Reporting. Require separate export authority, approved purpose, field-level disclosure, applicable holds and risk-appropriate durable Audit accountability before release. Include scope, filters, limits, provenance, freshness and snapshot consistency. Refuse oversized requests or mark partial results. Prevent CSV formula injection.

Import only the supported archive format, not analytical CSV or arbitrary JSON. Consume the trusted caller assertion from Authentication and enforce the import decision from Authorisation; verify archive origin, signature, integrity, schema, limits and permitted destination scope before committing records. Stage and validate bounded data without executing archive content or following embedded links. Enforce compressed and expanded size, entry count, nesting depth and processing limits; reject path traversal, unsafe entry types and resource-exhaustion attempts. Reject corrupt or untrusted archives before committing affected records. Do not silently remap identities, tenants or groups between installations; any mapping requires verified authority. Apply current retention, disclosure, restriction, erasure and preservation decisions, including changes since export. Refuse or hold records when those decisions cannot be verified. Never resurrect erased records or reset retention through import.

Preserve original identities and provenance, record the importing principal and operation separately, distinguish imported records in queries, and deduplicate by original installation, record identity and source event identity. Refuse conflicting duplicates. Imports are not live diagnostic submission and must not trigger ordinary destination delivery. Record qualified outcomes, including partial or refused imports, and independently accountable import evidence. Delete temporary archive material under approved retention and protection rules.

Imported diagnostics may support authorised reporting and Audit assessment through public queries and exports. They do not become independent Audit evidence or prove original business outcomes. Operational database backup and restoration remain Infrastructure responsibilities.

<a id="design-functional-design-queries-and-derived-information"></a>

#### Queries and derived information

Logging owns bounded record, delivery, operation, policy, source and health projections and permitted aggregates. Derive results only from authorised records and current policy; filter before paging or aggregation. Return observation time, coverage, omissions and applicable freshness. Search and Reporting consume permitted public projections or committed events and own their own derived indexes and reports. No private-store access, global reporting engine or unrestricted index is supplied. Invalidate restricted or erased content and affected cached/derived results when authority, scope, data or policy changes; unavailable source information must not be reported as zero. See [public interfaces](#design-public-interfaces), [security](#design-security) and [operational requirements](#design-operational-requirements).

<a id="design-data-model"></a>

### Data model

**Summary:** Defines conceptual information, provenance, identity, state and storage constraints. Physical schemas, migrations and implemented types remain with Logging's implementation.

<a id="design-data-model-diagnostic-input-diagnosticinput"></a>

#### Diagnostic input (DiagnosticInput)

Logging validates this source-owned, transient input against the trusted producer and current policy before accepting it. Required unless marked optional; lists and maps are bounded.

| Field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| version | integer | Required | Envelope version, initially 1 |
| eventId | opaque ID | Required | Source-generated event identity for safe resubmission |
| code | code | Required | Stable source-owned diagnostic code |
| severity | enum | Required | debug, info, warn, error, fatal |
| occurrenceTime | UTC timestamp | Required | Time of the source event |
| occurrenceTimeEvidence | TimeEvidence | Optional | Source-supplied quality and provenance; not an assertion of Logging-observed time |
| context | object | Required | Required operation code; optional process and execution IDs |
| references | ResourceReference[] | Optional; 0 or more | Associated resources |
| correlationId | opaque ID | Optional | Links related diagnostics across sources |
| category | code | Required | Approved technical category |
| classification | code | Required | Approved data classification |
| purpose | code | Required | Approved processing purpose |
| retention | PolicyReference + UTC expiry | Required | Retention policy and requested expiry |
| disclosure | PolicyReference + destination ID[] | Required | Disclosure policy and permitted destinations |
| preservation | PolicyReference | Required | Applicable preservation policy |
| attributes | map of number or boolean | Optional; bounded entries | Approved diagnostic fields |

A ResourceReference contains ownerArtefact, resourceType, resourceId and relation (subject, related or cause). These are opaque public identifiers, not embedded business data or access grants. Validate their scope and disclosure through the applicable source policy. Reject unverified or disallowed references.

A PolicyReference contains a policy ID and revision. All codes, IDs, lists, maps, dates and numeric values have documented finite limits and validation rules. Reject unknown fields, non-finite numbers, invalid timestamps and unapproved attribute keys.

The producer prepares minimised data and selects approved policies before diagnostic submission. Logging verifies these against trusted producer context and applicable policy. Missing, conflicting or unverified required policy prevents diagnostic acceptance. Metadata cannot widen approved permissions, destinations or retention.

<a id="design-data-model-timestamp-quality-and-provenance"></a>

#### Timestamp quality and provenance

A `TimeEvidence` value contains a quality (`verified`, `degraded` or `unknown`), provenance kind (contributing source, trusted host time source or external provider), opaque source reference when known, and optional permitted qualification evidence reference. A `TimeObservation` contains a canonical UTC instant when available and its TimeEvidence; if no instant is available, quality is unknown and the absence is explicit. Quality describes the particular reading, not the record as a whole. A verified source timestamp requires evidence of source trust, not merely successful Clock validation. Do not store credentials, private provider responses or sensitive infrastructure identifiers in provenance.

Associate each Logging-owned observation with its own time evidence at the point it is obtained: receipt, acceptance, commit, delivery attempt, acknowledgement, lifecycle transition, operation start and completion, import, export and query/health observation. Preserve original source and imported timestamp evidence separately from new observations. Provider-reported event time is distinct from the time Logging observes the provider response. Unknown evidence does not invalidate a syntactically valid occurrence timestamp, but cannot support effects requiring verified time. A required lifecycle instant must be established before confirming a transition that depends on it. Use a missing observation only for qualified pending, unavailable or incomplete results, not as a fabricated committed timestamp. Expose permitted quality and provenance in queries and archives, including explicit omissions. Maintain existing published timestamp representations through compatible extensions where applicable.

<a id="design-data-model-stored-diagnostic-record-loggingrecord"></a>

#### Stored diagnostic record (LoggingRecord)

Logging creates the record from the validated input and trusted context. Original diagnostic content and provenance are immutable after acceptance except for authorised data-protection transformations and disposal. Protect against unauthorised alteration with authenticated integrity protection and verify integrity before use; restrict suspect records and report discrepancies. Record lifecycle transitions separately, retaining only lawful evidence of transformations and disposal.

| Field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| id | opaque ID | Required | Logging-generated record identity |
| recordVersion | integer | Required | Logging record schema version, initially 1 |
| diagnostic | DiagnosticInput | Required while retained; absent after authorised removal | Validated source event, context, associations and submitted policies; never reconstruct disposed payload |
| origin | object | Required | Verified artefact ID, producer principal ID and principal kind |
| scope | object | Required | Trusted installation and security domain; tenant and owning group IDs where applicable |
| receiptTime | TimeObservation | Required | Logging receipt time and its individual quality/provenance |
| acceptanceTime | TimeObservation | Required | Logging diagnostic acceptance time and its individual quality/provenance |
| appliedPolicy | object | Required | Verified policy references, effective purpose, classification, destinations and expiry at diagnostic submission |
| persistence | object | Required | Stored state and commit TimeObservation |
| delivery | DeliveryAttempt[] | 0 or more | Destination-specific attempts and outcomes |
| lifecycle | object | Required | active, restricted, expired or erased; effective state TimeObservation, current applicable policy references and preservation outcome |
| lifecycleEvents | opaque ID[] and bounded permitted event projections | 0 or more | References to committed Logging lifecycle facts and safe chronological state-change summaries with TimeObservation, outcome and coverage |
| importProvenance | object | Optional | Archive ID, original installation and record ID, import operation ID, importing principal, import TimeObservation and integrity verification result |

DeliveryAttempt contains destinationId, attempt number, attempt TimeObservation, outcome (pending, delivered, refused, exhausted or uncertain), optional acknowledgement TimeObservation and safe provider evidence reference. Preserve any separately supplied provider-reported instant and its provenance without treating it as Logging-observed time. Retain bounded history and explicit coverage. Record visibility and policy apply to these projections too.

A durable record has a committed persistence state; an unconfirmed write is not returned as a stored record. Expiry and erasure remove the diagnostic payload and associations as required. Retain only independently permitted lifecycle evidence and minimal deduplication markers. No credential, authentication token or private provider response enters a record.

<a id="design-data-model-common-api-values"></a>

#### Common API values

| Value | Required contents |
|---|---|
| Scope | Requested installation and security domain, tenant/group where applicable, and optional source selector (one or a bounded set of artefacts). Submission binds the verified originating source. Queries without a source selector cover only explicitly authorised sources within the requested scope; omission never grants wider access. Values select resources; trusted context and Authorisation determine access. |
| RecordQuery | Scope, UTC from/to, bounded page size; optional cursor, severity, code, category, operation, reference, correlationId and live/imported origin filters |
| Page | Permitted items, next cursor or end, observation TimeObservation, coverage and omissions |
| Receipt | Diagnostic submission status (pending, accepted, rejected, throttled, unavailable, uncertain), durability (unconfirmed or committed), safe code, eventId and record ID when known; available receipt and acceptance TimeObservations; retry guidance for temporary refusal |
| Command | Request ID, scope, operation-specific inputs, applicable expected revision and independent approval reference where required |
| Operation | Operation ID, request ID, scope, action, status, safe code, applicable start, completion and other lifecycle TimeObservations and authorised result or evidence reference; retention returns counts and next cursor; import returns accepted, duplicate, refused and uncertain counts with safe reasons |
| OperationQuery | Scope, bounded UTC from/to, page size and optional cursor, action and status filters |
| Policy | Permitted effective and inherited configuration values, approved rules, policy references, revisions, limits, provenance, authority, editability and activation requirements/status |
| Health | Scoped counts, loss, backlog age, destination health, observation TimeObservation and coverage |

Cursors bind to authorised scope, filters and deterministic ordering. IDs and request IDs are scoped and opaque. Repeat an identical scoped event or command ID to retrieve its known outcome; reject conflicting reuse. See [functional design](#design-functional-design-receipt-persistence-and-lifecycle) for receipt and commitment rules.

<a id="design-data-model-additional-public-projections"></a>

#### Additional public projections

The named values below are Logging-owned bounded results, not additional authoritative domain records. Every projection is filtered by current operation, resource and field authority, with observation time and coverage or omissions where relevant.

| Model | Required information |
|---|---|
| Diagnostic summary | Scope and filter binding, permitted totals and severity distribution, observation TimeObservation, coverage and omissions; unknown counts remain unknown. |
| Destination status | Scoped destination ID, permitted configuration/status reference, qualified observed health, pending/backlog and latest attempt/acknowledgement evidence where permitted, observation TimeObservation and coverage. |
| Source discovery item | Verified artefact/source identifier permitted for the declared discovery purpose; no unrelated identity attributes or grants. |
| Presentation access | Workspace scope, permitted screens, fields and actions, applicable assurance requirements, observation TimeObservation; no authority independent of the current server decision. |
| Export result | Export ID, scoped authorised format, content or bounded stream, filters, limits, observation, coverage and expiry; content available only while authorised. |
| Import status | Scoped import ID, operation reference, accepted/duplicate/refused/uncertain counts, safe validation results and original provenance where permitted. |

<a id="design-data-model-lifecycle-event"></a>

#### Lifecycle event

Publish committed Logging-owned changes only, using a transactional outbox when reliable delivery is required. A lifecycle event contains schema version, stable event ID, source namespace `logging`, event type, trusted scope, permitted resource or operation reference and revision, transition TimeObservation, qualified outcome, applicable policy reference, optional opaque correlation/causation and a minimal approved payload or reference. The event states the committed Logging fact, not the original business outcome, Audit acceptance or transport success.

| Event family | Meaning |
|---|---|
| Policy | An approved Logging settings revision was activated, rejected or blocked; state the actual recorded disposition. |
| Security | A Logging-owned restriction, integrity or protection incident/outcome was recorded; no raw secret or security evidence payload. |
| Export and import | A qualified archive operation status changed; distinguish ready, completed, refused and uncertain outcomes. |
| Retention, restriction and erasure | A qualified lifecycle operation changed state; confirm disposal only from committed evidence. |
| Destination health | An observed destination health state changed with its freshness, coverage and qualification. |

<a id="design-data-model-scheduled-invocation"></a>

#### Scheduled invocation

A handler receives its registered name, registration identity/revision, trusted execution identity and scope, stable occurrence ID, distinct attempt ID, planned and actual execution TimeObservations, deadline, applicable source revision and optional opaque correlation. Use the provider's compatible public invocation shape; exact types and mapping belong in root CONTRACT.md. A trigger or worker acknowledgement is not permission or evidence of Logging completion.

<a id="design-data-model-portable-archive"></a>

#### Portable archive

An archive contains an archive ID, schema version, originating installation, authorised scope, export TimeObservation, coverage, original record identities, diagnostic data, timestamps, references, policy provenance and permitted delivery and lifecycle history. A manifest binds the contents and identifies the integrity and authenticity protection. Apply approved encryption, trusted signer verification and key handling appropriate to the classification. A disclosure-limited archive must identify omissions; it cannot claim complete reconstruction.

<a id="design-data-model-owned-work-and-custody-state"></a>

#### Owned work and custody state

These are logical data requirements, not mandated physical tables. Store only the information necessary to establish each qualified result, and protect it under [security](#design-security).

| Model | Identity and required information | Lifetime and integrity |
|---|---|---|
| Receipt / deduplication evidence | Scoped installation, domain, source and event identity; canonical content identity or safe conflict-detection evidence; receipt/durability state, available record reference, time observations, approved retry disposition | Policy-bounded; identical repeats retrieve known outcomes; conflicting reuse refused. No retained payload beyond lawful need. |
| Delivery work | Scoped record and destination, stable work identity, revision/claim validity, bounded attempt number and deadline, delivery state, approved next eligible action and qualified provider evidence | Persist enough to fence stale workers, recover interrupted work and reconcile uncertainty. Recheck current disclosure before any effect. |
| Lifecycle operation | Scoped operation/request identity, action and target reference, effective expected revision and required approval/policy references, status, time evidence, qualified result/continuation | Idempotent per scoped request; retain permitted operation evidence and conflict detection, not disposed payload. |
| Committed outbox item | Stable scoped event ID, envelope version, source-owned payload or approved reference, commit evidence, applicable policy, qualified custody/checkpoint state | Commit before external claim. Protect against conflicting reuse; retain until proven custody or lawful disposition. Pending local hand-off is a separate volatile state. |
| Relay claim / checkpoint | Registered relay identity and scope, bounded event set, claim request identity, token, validity, checkpoint, qualified custody result | Claims expire without asserting custody; acknowledge idempotently; recover unconfirmed events and reject stale/conflicting claims. |
| Scheduled work | Registered handler/revision, execution identity and scope, occurrence and affected-work identity, attempt ID, deadline, qualified result and permitted evidence | Repeated attempts do not duplicate effects; retain enough for reconciliation and current-authority checks within approved retention. |
| Temporary export/import material | Scoped operation and export/import ID, bounded format/size, authorised purpose, validation/coverage/protection state, expiry and original provenance where applicable | Stage safely; release only after fresh access and mandatory evidence; withdraw and remove expired or prohibited material without resurrecting records. |

<a id="design-data-model-logical-relationships-and-storage"></a>

#### Logical relationships and storage

Logging owns records, delivery attempts, receipts and deduplication evidence, lifecycle and operation history, outbox entries, relay claims/checkpoints, scheduled work identity and temporary archive material. Policy snapshots retain references and provenance, not another owner's policy authority. Source diagnostics and provider evidence remain attributable to their origin; resource identifiers refer to authoritative owners. Scope and source are part of each protected identity.

| Relationship | Target model / owner | Cardinality | Integrity and lifecycle rule |
|---|---|---|---|
| Diagnostic receipt to event | DiagnosticInput / verified originating producer | One scoped event to zero or one accepted record | Deduplicate by installation, scope, source and event identity; reject conflicting reuse; preserve unknown outcome after receipt expiry. |
| Stored diagnostic to delivery attempts | DeliveryAttempt / Logging | Zero or more per record and destination | Bound history; exclusive work claims; retain only lawful evidence after disposal. |
| Record to resource and policy references | Source artefact; approved policy authority | Zero or more associations; applicable policy references required | Opaque scoped references; validate before acceptance/disclosure; no shared foreign keys or private joins. |
| Record to lifecycle events and operations | Logging | Zero or more | Commit lifecycle effects and required outbox facts atomically; preserve ordered, revision-bound history; remove payload on lawful disposal. |
| Operation to request | Logging | One scoped request identity per action and immutable input | Repeated identical requests return known outcome; conflicting reuse refused; fence stale workers. |
| Archive to original records | Logging / originating installation | Zero or more permitted records; optional import provenance per record | Original identity and retention remain authoritative; no resurrection or live delivery on import. |
| Outbox to relay custody | Logging; Message Queue owns transport custody | One event to applicable scoped claim/checkpoint history | Recover unconfirmed items, reject stale claims; release only on qualified custody under policy. |
| Task occurrence to attempt | Scheduler or conforming execution provider; Logging owns work effect | One scoped occurrence, zero or more attempts | Stable work identity; repeated attempts do not duplicate effects. |

Use owner-controlled PostgreSQL-compatible persistence and separate logical records, not shared cross-artefact schemas. Atomic acceptance/commit, lifecycle changes and committed event publication preserve consistency; never confirm a write or release when its commit is unknown. Concurrency, scope-aware indexes, migrations, backup/restore requirements and resource budgets follow [operational requirements](#design-operational-requirements). Apply [security](#design-security) to classification, retention, restriction, preservation, erasure, protection and disclosure. Stored original content and provenance are immutable except authorised data-protection transformations and disposal. Derived summaries, authorised projections and transient hand-off or archive staging do not acquire source authority.

<a id="design-operational-requirements"></a>

### Operational requirements

**Summary:** Defines bounded operation, lifecycle management, recovery, performance and scalability.

<a id="design-operational-requirements-capacity-and-workload-isolation"></a>

#### Capacity and workload isolation

Apply configurable finite limits to payloads, batch size and age, local diagnostic hand-off capacity, concurrent work, storage, connection use, retries, timeouts and shutdown. Enforce producer and tenant quotas and fair acceptance and processing; use approved source-side filtering and severity priorities without overriding mandatory controls. On saturation, return explicit backpressure or refusal within a bounded time; never block the source, silently discard work or create unbounded retries. Report loss, throttling, backlog age, coverage gaps and degraded or unknown health through an independent, bounded emergency health path. Logging and its dependencies must not recursively submit diagnostics arising from failure of the same diagnostic processing chain; propagate a recursion guard across participating interfaces and suppress recursive submission without concealing degraded health.

Use bounded database batches, scope-aware indexes and partitioning where justified by volume and retention. Reserve processing and database capacity for diagnostic submission independently of queries, summaries, archive operations, retention and destination delivery. Bound query cost, page sizes and execution time; process large exports and imports asynchronously without starving interactive access or persistence.

Support horizontal scaling with scoped uniqueness, idempotency, exclusive work claims and atomic revision-checked state transitions. Fence stale workers; prevent competing delivery attempts for the same record and destination, and conflicting restriction, preservation, retention and erasure operations. Revalidate current preservation authority at disposal; coordinate concurrent changes or block disposal where a safe decision cannot be established. Reconcile uncertain external effects before retry. Preserve committed records and lifecycle state across restart; handle reordered events without promising exactly-once distributed delivery.

<a id="design-operational-requirements-initialisation-readiness-recovery-and-shutdown"></a>

#### Initialisation, readiness, recovery and shutdown

Logging validates configuration and dependency readiness, constructs its services and stores, manages schema migrations and recovery, registers its public task handlers and shuts down its own services. The host binds infrastructure and execution providers without duplicating these responsibilities.

All upgrades must remain backwards compatible with earlier published consumer contracts and supported persisted records, queues and archives. Preserve operation signatures, meanings, permissions and error semantics; add compatible extensions and explicit version negotiation. Use resumable, non-destructive schema migrations compatible with mixed-version deployment and safe rollback or recovery. Validate compatibility before activation, reject unknown unsupported versions safely and retain authorised historical decoding and verification. Security or legal requirements override unsafe legacy behaviour; any unavoidable incompatibility requires a separate accepted architectural decision, never a silent breaking change.

Validate required settings, provider contracts and resources before admitting affected operations; initialise in dependency order and report actual readiness by scope and selected mode. Recover committed records, pending operations, durable outboxes, attempts and checkpoints using stable identities and qualified evidence. Do not report a successful restart until required migrations and reconciliation permit safe operation. Stop admission of new work, drain within approved bounds, preserve recoverable committed work and release owned resources; report pending loss and uncertain effects explicitly. Never silently substitute fixtures or ephemeral storage for operational persistence.

<a id="design-operational-requirements-deployment-performance-and-resilience"></a>

#### Deployment, performance and resilience

| Operational concern | Requirement / limit | Failure and recovery behaviour |
|---|---|---|
| Routine submission | Bounded synchronous hand-off; no network, storage, policy or destination wait on business path | Reject/backpressure safely, qualify pending loss; business operations continue under independent mandatory controls. |
| Durable submission | Documented finite confirmation deadline, never wait for delivery | Return actual committed, refused or uncertain result and scoped receipt; reconcile before retry. |
| Persistence and workloads | Finite storage, batches, concurrency, query cost, quotas and connection budgets; protect ingestion from other work | Qualified failure/uncertainty, no in-memory substitution; recover committed state. |
| Delivery and outbox | Bounded per-destination work, attempts, timeouts and recoverable custody | Isolate sinks, fence workers, reconcile uncertain effect, preserve distinct transport and diagnostic outcomes. |
| Performance acceptance | Establish deployment-specific sustained/burst rates, latency, business request impact, query latency, backlog recovery, resource budgets and permitted loss before acceptance | Measure saturation, degradation, loss/coverage and safe recovery against real providers; do not claim unsupported throughput. |
| Backup and restoration | Host/Infrastructure owns provider backup and restore; Logging verifies recovered owned invariants and applicable retention/protection | Block affected operations on incompatible/unsafe restored state; reconcile outbox and current authority before activation. |
| Operational observation | Independent bounded health, scoped loss/throttling/backlog/freshness/coverage; optional safe Observability signals | Emergency health does not recursively call Logging or failing dependency; explicitly report unknown coverage. |

Apply approved deployment capacity and recovery objectives, including restoration/retention constraints and RPO/RTO where applicable; report measured evidence at G3/G4. PostgreSQL-compatible minimum deployment runs in one process; scale replicas and workers only with conforming scoped durable resources and safe claim fencing. Bound synchronous execution with monotonic budgets distinct from qualified Clock time semantics in [composition](#design-composition).

## 3. Public interfaces (LOG-04, LOG-08)

<a id="design-public-interfaces"></a>

### Public interfaces

**Summary:** Defines the framework-independent typed contract and public integration surfaces (LOG-04, LOG-08).

Provide one typed, framework-independent service contract for trusted server consumers, with transport-independent diagnostic semantics, scope, permissions and outcomes.

| Consumer location | Preferred interface |
|---|---|
| Co-located artefacts | Direct typed service invocation through the supplied public service; no internal HTTP round trip |
| Distributed artefacts | Optional Message Queue diagnostic submission through its public contract for committed source-owned outbox messages; authenticated HTTP for remote calls requiring request/response |
| Browser GUI and authorised external consumers | Protected HTTP API |

The composition root selects a conforming transport adapter without changes to source diagnostic logic. All transports converge on the same diagnostic submission and policy rules. The default co-located deployment requires no message broker, remote Logging service or HTTP listener for diagnostic submission.

Expose a framework-independent TypeScript `LoggingService` through composition. Logging supplies a caller-bound service or trusted per-call context binding; source artefacts receive the interface, not the implementation. Bind producer identity to verified server context, never caller-supplied diagnostic fields. Bind changing user and resource scope per invocation; a shared service instance must not capture another caller's authority.

`submit(input: DiagnosticInput): Receipt` is synchronous and performs bounded local hand-off only, including when the selected adapter uses remote transport. It neither waits for network, policy resolution or persistence nor claims acceptance before validation. Reject invalid local input or unavailable capacity safely; qualify pending work by the selected hand-off guarantee. Logging owns bounded local diagnostic hand-off and its shutdown. Message Queue owns message transport retry and recovery when used; Logging's thin integration maps qualified provider outcomes without implementing transport mechanisms.

`submitDurable(input: DiagnosticInput): Promise<Receipt>` waits for a qualified durable outcome within the documented deadline, never destination delivery. All other operations return promises of their declared outputs (export content may be a bounded stream). Expected failures have typed safe outcomes; provider exceptions do not escape into routine diagnostic callers.

The following intended operation names, inputs, outputs and permission references are independent of transport. See [data model](#design-data-model), [security](#design-security), [error catalogue](#design-error-catalogue) and [HTTP API](#design-http-api). Root CONTRACT.md defines exact exported signatures, context binding, supporting types, deadlines and error mappings. `getAccess` is presentation-only; other operations are headless.

| Typed operation | Permission | Input → Output |
|---|---|---|
| `submit` | logging.submit | DiagnosticInput → Receipt |
| `submitDurable` | logging.submit | DiagnosticInput → Receipt with committed durability or qualified non-commit outcome |
| `getReceipt` | logging.submit (own submissions) | Scope, event ID → permitted Receipt or safe unknown outcome |
| `queryRecords` | logging.read | RecordQuery → Page of permitted LoggingRecord projections |
| `getRecord` | logging.read | Scope, record ID → permitted LoggingRecord projection or safe refusal |
| `getSummary` | logging.read | Scope and bounded filters → diagnostic counts, severity distribution, coverage |
| `getHealth` | logging.health.read | Scope, bounded observation range → Health |
| `getSinks` | logging.delivery.read | Scope, bounded page size/cursor → bounded page of destination status |
| `queryDelivery` | logging.delivery.read | RecordQuery, optional destination filter → Page of record IDs and delivery projections |
| `getPolicy` | logging.policy.read | Scope → Policy |
| `updatePolicy` | logging.policy.change | Command, approved policy change and expected revision → Operation |
| `retryDelivery` | logging.delivery.retry | Command, record and destination IDs → Operation |
| `reconcileDelivery` | logging.delivery.reconcile | Command, record and destination IDs → Operation |
| `exportRecords` | logging.export | Command, RecordQuery, format (CSV/JSON/archive), purpose → Operation |
| `getExport` | logging.export | Scope, export ID → authorised export content and coverage |
| `importArchive` | logging.import | Command, bounded archive stream, purpose → Operation with import ID |
| `getImport` | logging.import.read | Scope, import ID → authorised import status, counts and safe validation results |
| `runRetention` | logging.retention.run | Command, bounded batch size and optional cursor → Operation |
| `restrictRecord` | logging.restrict | Command, record ID → Operation |
| `eraseRecord` | logging.erase | Command, record ID → Operation |
| `applyProviderRights` | logging.provider.rights | Command, record and destination IDs, restriction/erasure/recovery action → Operation |
| `queryOperations` | logging.operations.read | OperationQuery → Page of permitted Operation projections |
| `getOperation` | logging.operations.read | Scope, operation ID → Operation |
| `getSources` | Applicable declared operation permission for the requested purpose | Requested scope, declared discovery purpose, bounded page size/cursor → Page of sources permitted for that operation |
| `getAccess` | logging.presentation.read | Requested workspace scope → IAM-qualified screen, action and field visibility, applicable assurance requirements and observation time |

Diagnostic receipt lookup is limited to the verified originating producer within its authorised scope. It does not grant diagnostic read access. Resolve receipt identity by installation, scope, source and event ID. Retain bounded, policy-governed receipt status and deduplication evidence; an expired or lost pending receipt returns a qualified unknown outcome, not proof of rejection or permission to create a new event identity. Retry with the original event ID.

Export operations return an export ID when ready. A scoped, time-limited export retrieval requires a fresh export decision, disclosure and preservation checks; expired or withdrawn exports are unavailable. Export storage follows the applicable retention and protection rules.

Queries use stable pagination and return only authorised fields, counts and references. For cross-source queries, obtain applicable scoped decisions from Authorisation before accessing records or computing aggregates. Source discovery requires the grant for its declared purpose (for example logging.read, logging.health.read or logging.delivery.read), with Authorisation deciding source visibility for that purpose. Filter before pagination; do not expose a source, count, diagnostic or broader permission merely because discovery is permitted. Record queries use documented deterministic ordering with stable tie-breakers; supported sort options must be bounded and bind to the cursor. Lifecycle history is a bounded authorised record projection. Operation history and status require both the operation-read grant and authority over the underlying operation or its permitted result; filter before pagination and disclosure. Commands return completed, pending, refused, blocked, unavailable or uncertain outcomes as appropriate. Provider completion requires evidence. Return the stable versioned codes and retry dispositions in the [error catalogue](#design-error-catalogue), preserving their meaning across supported adapters and versions. Missing and inaccessible resources must not reveal confidential existence.

<a id="design-public-interfaces-lifecycle-events-and-public-relay"></a>

#### Lifecycle events and public relay

The following headless relay operations describe the logical public contract. Use the compatible Message Queue claim/acknowledgement contract where composed; exact signatures and supported versions belong in root CONTRACT.md.

| Operation | Permission | Input | Output and meaning |
|---|---|---|---|
| Claim committed events | logging.events.relay | Authorised scope, registered relay identity, bounded batch limit, recoverable checkpoint and claim request ID | Bounded committed event envelopes, scoped claim token, checkpoint, claim validity and qualified coverage/status; a claim is not custody transfer. |
| Acknowledge event custody | logging.events.relay | Scope, relay identity, claim token, event IDs, qualified durable custody evidence and request ID | Per-event confirmed, refused or uncertain checkpoint outcome; release only items with proven custody under the applicable contract. |
| Reconcile relay claim | logging.events.relay | Scope, relay identity, event or claim reference and permitted custody evidence | Qualified known or uncertain custody/checkpoint state and safe next action; no duplicate confirmed effects. |

See [functional design](#design-functional-design-committed-lifecycle-facts-and-custody) for custody semantics and [data model](#design-data-model-lifecycle-event) for event content.

<a id="design-public-interfaces-scheduled-operations"></a>

#### Scheduled operations

| Handler purpose | Required permission | Bounded input and result |
|---|---|---|
| Retention processing | logging.retention.run | Approved scope and batch/cursor limits; return qualified Operation, counts and continuation where permitted. |
| Delivery retry and reconciliation | logging.delivery.retry or logging.delivery.reconcile, respectively | Approved destination/record scope and batch limits; return per-work qualified outcomes and remaining work, preserving uncertainty until reconciled. |
| Diagnostic processing recovery | logging.recovery.run | Approved scope and batch limits; return recovered, pending, refused or uncertain work counts and continuation. Revalidate original operation authority before protected effects. |
| Temporary archive cleanup | logging.retention.run | Approved scope, expiry and batch limits; return qualified disposal outcomes and continuation, subject to current preservation constraints. |
| Cryptographic rotation and migration | logging.protection.rotate | Approved scope, protection profile, key references, revision and batch limits; return qualified migration outcomes, remaining work and evidence references. Key custody and approval remain with their owners. |

Named handlers use the invocation model in [data model](#design-data-model-scheduled-invocation) and the execution rules in [functional design](#design-functional-design-scheduled-execution). Exact registration names and signatures belong in the public contract; stable handler identities must not change incompatibly.

<a id="design-public-interfaces-public-contributions-and-supporting-interfaces"></a>

#### Public contributions and supporting interfaces

Expose the versioned error definitions and safe message references ([error catalogue](#design-error-catalogue)); approved configuration schema and validation; required permission declarations; scoped readiness, recovery and shutdown interfaces; and the workspace, six screens, navigation and native resource declarations in [composition](#design-composition). The root public contract defines exact entry points, contribution schema/version, required context and absence behaviour. Consumers use only public contracts. All operations, including provider integration and administrative commands, preserve qualified outcomes, current permissions and version compatibility. No private storage, arbitrary provider access or undocumented administrative route is public.

<a id="design-http-api"></a>

### HTTP API

**Summary:** Maps the same typed operations to optional protected HTTP transport; no duplicate business logic.

<a id="design-http-api-transport-mappings"></a>

#### Transport mappings

Paths are relative to `/api/logging`. The request and response semantics, permission references, model definitions and qualified outcomes are defined in [public interfaces](#design-public-interfaces), [data model](#design-data-model) and [security](#design-security). Use the same current trusted context and safe error catalogue across transports.

| Method and path / protocol operation | Public operation | Transport input / response | Security and failure mapping |
|---|---|---|---|
| `POST /records` | `submit` | Explicit handoff mode (default); Receipt | logging.submit |
| `POST /records` | `submitDurable` | Explicit durable mode; Receipt with qualified durability | logging.submit |
| `GET /receipts/:eventId` | `getReceipt` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.submit (own submissions) |
| `GET /records` | `queryRecords` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.read |
| `GET /records/:id` | `getRecord` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.read |
| `GET /summary` | `getSummary` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.read |
| `GET /health` | `getHealth` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.health.read |
| `GET /sinks` | `getSinks` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.delivery.read |
| `GET /delivery` | `queryDelivery` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.delivery.read |
| `GET /policy` | `getPolicy` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.policy.read |
| `PUT /policy` | `updatePolicy` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.policy.change |
| `POST /delivery/retry` | `retryDelivery` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.delivery.retry |
| `POST /delivery/reconcile` | `reconcileDelivery` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.delivery.reconcile |
| `POST /exports` | `exportRecords` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.export |
| `GET /exports/:id` | `getExport` | Operation input encoded as bounded path, query or body as applicable; declared result or bounded stream. | logging.export |
| `POST /imports` | `importArchive` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.import |
| `GET /imports/:id` | `getImport` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.import.read |
| `POST /retention/run` | `runRetention` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.retention.run |
| `POST /records/:id/restrict` | `restrictRecord` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.restrict |
| `POST /records/:id/erase` | `eraseRecord` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.erase |
| `POST /records/:id/provider-rights` | `applyProviderRights` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.provider.rights |
| `GET /operations` | `queryOperations` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.operations.read |
| `GET /operations/:id` | `getOperation` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.operations.read |
| `GET /sources` | `getSources` | Operation input encoded as bounded path, query or body as applicable; declared result. | Applicable declared operation permission for the requested purpose |
| `GET /access` | `getAccess` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.presentation.read |

HTTP uses 200 for successful reads and completed commands, 202 for accepted or pending work, 400 for invalid input, 401 for missing authentication, 403 for denied scope/action, 404 for unavailable resources where existence is protected, 409 for conflicts or blocked commands, 429 for throttling and 503 for unavailable dependencies. Return uncertain outcomes explicitly; never map them to confirmed success.

The host may disable the HTTP API and separately enable remote service diagnostic submission (off by default). Remote HTTP requires verified producer identity and scope, including trustworthy delegated context where applicable. Browser sessions cannot assert producer identity; any browser diagnostic submission uses a protected, rate-limited host producer.

HTTP diagnostic submission explicitly selects handoff (default) or durable mode; authentication and network latency are outside the synchronous local hand-off guarantee. Bind IDs from paths and filters from validated query values; structured commands use bounded validated bodies and stable request identity. Archives use bounded streams, not arbitrary executable content. Reject incompatible versions, unsupported media and malformed or oversized requests before effects; disclose only authorised fields and safe qualified results. Apply anti-forgery, output encoding, applicable secure session controls, rate/size limits and server-side authorisation. HTTP status does not establish business commitment or delivery. Use Error Normalisation's public Problem Details formatting with Logging-selected status and approved response facts; no raw provider exceptions.

<a id="design-error-catalogue"></a>

### Error catalogue

**Summary:** Defines all 29 Logging-owned error codes, their stable semantics and safe projections.

Logging owns its error meanings, observed operational outcomes and recovery decisions. Consume the public contract of [Error Normalisation](../../libraries/error-normalisation/stateless-library-record.md) (`@nuxt-layers/error-normalisation`) for pure classification, validation and sanitised public and technical error projections. Do not implement a competing normaliser or let normalisation determine commitment, access, retry or recovery.

The initial Logging error catalogue uses source namespace `logging` and definition version 1. Each definition has a stable code, category, meaning, applicable diagnostic severity, stable localisable message key, advisory retry characteristic and approved disclosure profile. The implementation publishes the authoritative versioned definitions and their mappings through its public contract; derive validation and documentation from those definitions. Severity and observed outcome must reflect the actual operation context, not an invented outcome. The following minimum codes define their conceptual meanings and default retry advice.

The stable message key for each code is `logging.error.<CODE>`, where CODE is the exact case-sensitive code below. The initial namespace and catalogue version remain logging and 1. Use [internationalisation](#design-internationalisation) for message coverage and parameter validation. No default parameter is required; where a specific approved correction or field reference is needed, define a bounded typed parameter and its disclosure independently. Never embed raw provider text.

| Code | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| `INVALID_DIAGNOSTIC` | Validation: Diagnostic fails its declared schema or bounds. (`invalid`) | Actual observed outcome; retry: no | `logging.error.INVALID_DIAGNOSTIC`; approved projection only |
| `UNSUPPORTED_VERSION` | Validation: Input or interface version is unsupported. (`invalid`) | Actual observed outcome; retry: no | `logging.error.UNSUPPORTED_VERSION`; approved projection only |
| `INVALID_REFERENCE` | Validation: Resource association cannot be validated or permitted. (`invalid`) | Actual observed outcome; retry: no | `logging.error.INVALID_REFERENCE`; approved projection only |
| `ACCESS_DENIED` | Access: Required access decision is negative. (`forbidden`) | Actual observed outcome; retry: no | `logging.error.ACCESS_DENIED`; approved projection only |
| `AUTHORITY_UNAVAILABLE` | Access: Required trusted decision or assertion is unavailable. (`unavailable`) | Actual observed outcome; retry: conditional | `logging.error.AUTHORITY_UNAVAILABLE`; approved projection only |
| `INVALID_CONFIGURATION` | Configuration: Proposed settings fail validation. (`invalid`) | Actual observed outcome; retry: no | `logging.error.INVALID_CONFIGURATION`; approved projection only |
| `CONFIGURATION_CONFLICT` | Configuration: Expected configuration revision differs from current revision. (`conflict`) | Actual observed outcome; retry: conditional | `logging.error.CONFIGURATION_CONFLICT`; approved projection only |
| `POLICY_UNAVAILABLE` | Configuration: Required applicable policy cannot be resolved. (`unavailable`) | Actual observed outcome; retry: conditional | `logging.error.POLICY_UNAVAILABLE`; approved projection only |
| `RATE_LIMIT_EXCEEDED` | Capacity: Applicable submission or operation rate limit reached. (`throttled`) | Actual observed outcome; retry: conditional | `logging.error.RATE_LIMIT_EXCEEDED`; approved projection only |
| `CAPACITY_EXCEEDED` | Capacity: Bounded processing or storage capacity is unavailable. (`throttled`) | Actual observed outcome; retry: conditional | `logging.error.CAPACITY_EXCEEDED`; approved projection only |
| `PERSISTENCE_UNAVAILABLE` | Persistence: Required persistence provider is unavailable. (`unavailable`) | Actual observed outcome; retry: conditional | `logging.error.PERSISTENCE_UNAVAILABLE`; approved projection only |
| `PERSISTENCE_FAILED` | Persistence: Persistence failure is established; no successful commit is asserted. (`internal`) | Actual observed outcome; retry: conditional | `logging.error.PERSISTENCE_FAILED`; approved projection only |
| `PERSISTENCE_UNCERTAIN` | Persistence: Commit outcome cannot be established. (`unavailable`) | Actual observed outcome; retry: unknown | `logging.error.PERSISTENCE_UNCERTAIN`; approved projection only |
| `DESTINATION_UNAVAILABLE` | Delivery: Configured diagnostic destination is unavailable. (`unavailable`) | Actual observed outcome; retry: conditional | `logging.error.DESTINATION_UNAVAILABLE`; approved projection only |
| `DELIVERY_REFUSED` | Delivery: Destination or applicable policy refuses delivery. (`forbidden`) | Actual observed outcome; retry: no | `logging.error.DELIVERY_REFUSED`; approved projection only |
| `DELIVERY_EXHAUSTED` | Delivery: Approved delivery retry budget is exhausted. (`unavailable`) | Actual observed outcome; retry: conditional | `logging.error.DELIVERY_EXHAUSTED`; approved projection only |
| `DELIVERY_UNCERTAIN` | Delivery: Destination effect cannot be established. (`unavailable`) | Actual observed outcome; retry: unknown | `logging.error.DELIVERY_UNCERTAIN`; approved projection only |
| `INTEGRITY_FAILED` | Integrity: Required integrity or authenticity verification fails. (`internal`) | Actual observed outcome; retry: no | `logging.error.INTEGRITY_FAILED`; approved projection only |
| `PROTECTION_UNAVAILABLE` | Integrity: Required cryptographic protection cannot be established. (`unavailable`) | Actual observed outcome; retry: conditional | `logging.error.PROTECTION_UNAVAILABLE`; approved projection only |
| `PRESERVATION_REQUIRED` | Lifecycle: Applicable preservation constraint prevents disposal. (`conflict`) | Actual observed outcome; retry: no | `logging.error.PRESERVATION_REQUIRED`; approved projection only |
| `RETENTION_BLOCKED` | Lifecycle: Required retention or disposal conditions are not satisfied. (`conflict`) | Actual observed outcome; retry: conditional | `logging.error.RETENTION_BLOCKED`; approved projection only |
| `LIFECYCLE_CONFLICT` | Lifecycle: Concurrent or incompatible lifecycle change prevents the requested effect. (`conflict`) | Actual observed outcome; retry: conditional | `logging.error.LIFECYCLE_CONFLICT`; approved projection only |
| `INVALID_ARCHIVE` | Archive: Archive fails structural, safety or validation requirements. (`invalid`) | Actual observed outcome; retry: no | `logging.error.INVALID_ARCHIVE`; approved projection only |
| `ARCHIVE_INCOMPATIBLE` | Archive: Archive format or version is unsupported. (`invalid`) | Actual observed outcome; retry: no | `logging.error.ARCHIVE_INCOMPATIBLE`; approved projection only |
| `ARCHIVE_CONFLICT` | Archive: Archive contains conflicting record identities or provenance. (`conflict`) | Actual observed outcome; retry: no | `logging.error.ARCHIVE_CONFLICT`; approved projection only |
| `RECOVERY_REQUIRED` | Recovery: An unresolved effect requires reconciliation before further action. (`conflict`) | Actual observed outcome; retry: conditional | `logging.error.RECOVERY_REQUIRED`; approved projection only |
| `RECOVERY_FAILED` | Recovery: Diagnostic processing recovery failed; preserve the established or uncertain outcome. (`internal`) | Actual observed outcome; retry: unknown | `logging.error.RECOVERY_FAILED`; approved projection only |
| `OPERATION_UNSUPPORTED` | General: Operation is unsupported by the selected interface or mode. (`invalid`) | Actual observed outcome; retry: no | `logging.error.OPERATION_UNSUPPORTED`; approved projection only |
| `INTERNAL_ERROR` | General: Unexpected internal failure without safe specific classification. (`internal`) | Actual observed outcome; retry: unknown | `logging.error.INTERNAL_ERROR`; approved projection only |

Retry advice uses Error Normalisation's vocabulary (`yes`, `no`, `conditional`, `unknown`). Conditional advice requires the applicable current policy, authority, idempotency and provider evidence; unknown does not permit blind retry. Reconcile uncertain effects before retry. A failed, refused or timed-out call does not itself establish non-commit. Retain the actual observed outcome separately from the error code and retry advice.

Supply the explicitly selected input code, immutable source-owned catalogue (schema version, source and mapping revision), known outcome facts and separate public/diagnostic disclosure choices to Error Normalisation. Do not supply raw errors for interpretation; Logging's provider integrations select codes using approved mappings. Logging error families are explanatory groupings, not additional normalised categories. Use only the library's published categories and optional severity vocabulary (info, warning, error, critical), distinct from diagnostic record severity. Approve message parameters, field/correction references, correlation and cause independently as required by the library; correlation and cause never enter the public view. Preserve another artefact's original source namespace and code where safely disclosed; do not redefine its error catalogue. Use a Logging-owned code only for Logging's own qualified outcome, with a permitted cause reference where appropriate. Public and technical projections must remain distinct; never expose raw provider text, credentials, stack traces or protected resource existence by default. Map missing or inaccessible resources to indistinguishable safe public outcomes where required. Expected diagnostic statuses and successful acknowledgements are not themselves errors.

For HTTP Problem Details, follow the [HTTP API](#design-http-api) mapping and use the library's public standard formatting. Normalisation is bounded and deterministic. If normalisation fails or input is unrecognised, return a bounded safe unclassified result without recursive normalisation or diagnostic submission. Routine submission must not wait for external services. Error Normalisation neither calls Logging nor owns any Logging state. Preserve error meanings, message keys, disclosure and qualified retry semantics across supported versions and transport mappings.

## 4. Roles, permissions and data protection

<a id="design-security"></a>

### Security and permissions

**Summary:** Defines trusted context, permissions, disclosure, preservation, protection and independent evidence requirements.

Apply the [Security](../../standards/security-standard.md), [Privacy](../../standards/privacy-standard.md) and [Identity and Access](../../standards/identity-and-access-standard.md) standards.

<a id="design-security-roles-and-permissions"></a>

#### Roles and permissions

Logging declares the following source-owned action permissions to Authorisation's permission catalogue and enforces the decisions it receives. Identity owns principal registration and standing; Authentication verifies caller and producer identity; Authorisation owns permission policy, roles, grants and access decisions. Logging does not implement authentication, role management, permission evaluation or independent access decisions. Installation alone grants no permission.

| Permission | Purpose / action | Resource and scope | Authority / constraints |
|---|---|---|---|
| `logging.submit` | Submit and read own receipt | Verified registered source and permitted scope | Trusted producer; no general read |
| `logging.read` | Query/read diagnostics and permitted summaries | Authorised scope, source, record and field | Read only; independent decisions for protected projections |
| `logging.health.read` | Read diagnostic health | Permitted operational scope | No implied record read |
| `logging.delivery.read` | Read destinations and attempts | Permitted destination, source and record scope | No delivery mutation |
| `logging.policy.read` | Read effective policy | Permitted settings scope and fields | No secrets or policy change |
| `logging.policy.change` | Request approved policy change | Permitted settings and expected revision | Current approval/assurance and approved policy owner |
| `logging.delivery.retry` | Retry delivery | Permitted record and destination | Eligible known effect, no blind retry |
| `logging.delivery.reconcile` | Reconcile delivery | Permitted record and destination | Qualified evidence, current authority |
| `logging.export` | Request and retrieve export | Permitted scope, purpose, fields and export | Independent disclosure, preservation and Audit gate |
| `logging.import` | Import archive | Permitted destination scope and archive | Verified authority, integrity and required approval/evidence |
| `logging.import.read` | Read import status | Permitted import and result | No general diagnostic access |
| `logging.retention.run` | Run retention or temporary archive cleanup | Approved scoped batch | Current preservation decision and qualified time |
| `logging.restrict` | Restrict record | Permitted record and scope | Current policy, required approval and preservation |
| `logging.erase` | Erase record | Permitted record and scope | Current preservation, required approval and evidence |
| `logging.provider.rights` | Request provider rights action | Permitted record/destination | Qualified provider evidence and current authority |
| `logging.operations.read` | Read operation status/history | Underlying authorised operation/result | No broader grant from status |
| `logging.presentation.read` | Access Logging workspace | Permitted workspace context | No diagnostic access without operation grants |
| `logging.events.relay` | Claim, acknowledge and reconcile events | Registered relay and permitted scope | Current disclosure and qualified custody evidence |
| `logging.recovery.run` | Run diagnostic recovery | Registered execution identity and approved scope | Least privilege, original authority revalidated |
| `logging.protection.rotate` | Run protection migration | Approved key/profile references, revision and scope | No arbitrary key operations; key custody and approvals remain external |

The two task-specific permissions do not grant general diagnostic access, arbitrary key operations or bypass underlying requirements. Source discovery requires the underlying operation grant, not a new permission.

| Role profile | Permissions needed |
|---|---|
| Contributing artefact | logging.submit for its registered source, permitted scope and own submission receipts |
| Diagnostic consumer (human or service) | logging.read; logging.health.read and logging.delivery.read only as needed |
| Workspace user | logging.presentation.read plus the permissions for each visible operation |
| Delivery operator (human or service) | logging.delivery.read, logging.delivery.retry and/or logging.delivery.reconcile as assigned |
| Policy operator | logging.policy.read and logging.policy.change |
| Data management operator (human or service) | Individual grants for logging.export, logging.import, logging.import.read, logging.retention.run, logging.restrict, logging.erase and logging.provider.rights |
| Operation-status consumer | logging.operations.read plus authority to view the underlying operation or its permitted result |
| Lifecycle relay service | logging.events.relay for permitted lifecycle events |
| Scheduled execution service | Applicable task-specific grants in [Public interfaces](#design-public-interfaces-scheduled-operations), limited to its registered scope and work |

These profiles guide IAM role composition; they are not Logging-owned roles or automatic bundles. A service principal needs no human session or GUI permission. Scheduled and background operations use least-privilege execution identities or qualified delegated authority, never an implicit administrator identity. Bind delegation to the original principal, permitted purpose, scope and validity period; execution identities must not widen delegated authority. Event relay and other public headless tasks require the corresponding scoped action grant.

At each diagnostic submission, query, command and protected page, request Authorisation for the trusted actor, action, resource and context. Proceed only on explicit permission. Check the requested scope before lookup; resolve resource metadata within that scope and obtain the resource decision before disclosure or change. Revalidate current authority and delegation before protected effects, including retries and recovery after restart. IAM decisions and policy resolutions may use bounded, scope- and revision-aware caches only under the owning provider's freshness and revocation guarantees; missing, stale or uncertain authority fails closed. Resolve receipt and operation status, export retrieval and source discovery against their underlying scope. Protected writes need applicable assurance and independent approval; no read grant implies mutation or export.

Apply [ADR-0017](../../decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md): explicit descendant read grants only; no upward or sibling access by implication. Independent roles in other tenants require separate decisions. Preserve installation, infrastructure, tenant and group isolation. Infrastructure logs require explicit operator authority.

<a id="design-security-data-protection"></a>

#### Data protection

- Never log credentials, secrets, session tokens, private keys or payment instruments. Exclude raw requests, responses, documents, free text, private policy data and personal identifiers by default.
- Allow linkable opaque identifiers only where necessary, lawful and expressly governed; treat them as personal data where applicable. Do not include personal details, secrets or query text containing them in event or diagnostic payloads. Numeric and boolean attributes must not encode forbidden data.
- Validate source-prepared diagnostics against Logging's schema and allowlists. Apply contract-defined sanitisation, safe encoding, anti-forgery controls, payload and rate limits. Reject unsafe input; treat failed redaction as a restricted incident.
- Retain the diagnostic submission policy references, revisions and provenance. Apply subsequent authoritative policy changes and current preservation decisions, including legal holds, data-region constraints and backup expiry. Block disposal if preservation authority is unknown. Distinguish local deletion or restriction from confirmed provider action.
- Apply [Security Standard §8](../../standards/security-standard.md#8-secrets-and-cryptography) and the cryptographic agility principles in [ADR-0020](../../decisions/ADR-0020-cryptographic-agility-and-long-term-security.md). Use the public contract of [Cryptographic](../../libraries/cryptographic/stateless-library-record.md) (`@nuxt-layers/cryptographic`) for application-level encryption, integrity, signatures and key-envelope operations. Protect confidential diagnostics, staging, exports, backups and remote transport in transit and at rest according to classification. Use reviewed authenticated encryption (AES-256-GCM initial profile), safe nonce management, envelope encryption and scoped keys. Adopt standardised lattice-based post-quantum protection from initial release: ML-KEM (FIPS 203) for applicable key establishment or recipient key encapsulation and ML-DSA (FIPS 204) for archive authenticity and applicable long-lived signatures; use reviewed hybrid profiles where appropriate. Do not invent protocols, silently downgrade or claim post-quantum protection for unsupported transports. Block operations requiring unavailable mandatory protection. Perform cryptographic processing outside routine business request paths.
- Logging owns protection purpose, key references and data lifecycle; trusted key providers own key custody and cryptographic key operations within their declared boundary. Version algorithms, envelopes and key identifiers. Support controlled rotation, rewrapping or re-encryption, historical verification, revocation and compromise recovery without exposing key material. Preserve authorised historical readability and legal holds; retire keys only when permitted and recovery dependencies are resolved. Do not retain data or keys beyond lawful requirements.
- Settings must not weaken mandatory security or legal rules ([ADR-0018](../../decisions/ADR-0018-policy-governance-and-commercial-entitlements.md)).

<a id="design-security-accountable-evidence-and-operational-protection"></a>

#### Accountable evidence and operational protection

Apply Security Standard §9 and the applicable ASVS baseline, including relevant Level 3 controls for privileged administration, protected data and cryptographic operations. Logging supplies independently attributable, minimised evidence for its own policy changes, privileged access and commands, export/import, restriction, erasure, retention, protection changes and integrity/security incidents according to approved capture policy. Record actual actor or supported unknown status, source, operation, scope, applicable assurance and policy revision, time evidence, qualified outcome and safe opaque correlation. Mandatory Audit receipt or approved durable pending/hold is independent of diagnostic submission; refuse protected effects or release when required evidence cannot be established. Do not create Audit-of-Audit or recursive Logging processing. Observability receives only approved redacted operational signals; independent Logging health remains available when it fails.

Implement threat modelling, dependency and supply-chain controls, storage register, secure development and applicable verification under the governing standards. Scope provider credentials and protect server-only bindings; never expose protected help, records, settings, counts, metadata or evidence through public client output. The host and Infrastructure own infrastructure backup and restoration; Logging validates restored state against current retention, preservation, access, protection and data integrity before enabling affected operations.

## 5. Dependencies and composition

<a id="design-composition"></a>

### Composition and dependencies

**Summary:** Defines public provider requirements, supported operating modes, automatic composition and ownership boundaries.

Declare dependencies by operating mode under [ADR-0012](../../decisions/ADR-0012-trivial-composition.md). Mandatory contracts may be fulfilled by conforming host-supplied providers; they do not imply direct package imports. Conditional contracts are mandatory for the affected operation or enabled feature. In the conceptual descriptor, optional means the core can operate without that provider; it does not waive mandatory policy, evidence, protection or presentation requirements for affected operations. Host applications with presentation must compose Theme Manager under ADR-0009.

| Dependency or authority | Required public contract and purpose | Applicability | Unavailable behaviour |
|---|---|---|---|
| Identity | Verified principal, producer registration and scope standing | Mandatory | Refuse diagnostic acceptance and protected access |
| Authentication | Trusted caller and producer assertions | Mandatory | Refuse unauthenticated operations |
| Authorisation | Scoped access decisions and current delegation | Mandatory | Fail closed |
| Clock | Current time, temporal validation, arithmetic/comparison and formatting/conversion; see Clock consumption below | Mandatory for core temporal operations; formatting applies to presentation and interchange | Report unavailable or degraded time-source quality; refuse effects requiring verified time or missing required timestamps |
| Infrastructure | Scoped PostgreSQL-compatible pool, bounded approved local destination and trusted key-provider operations | Mandatory | Block affected operations; report persistence or protection failure |
| Cryptographic | Application-level authenticated encryption, signatures and key envelopes | Mandatory direct library dependency | Block operations requiring unavailable protection |
| Error Normalisation | Pure validation, classification and safe public/technical error projections | Mandatory direct library dependency for Logging error handling | Return bounded safe unclassified outcome on normalisation failure; no recursive processing |
| Privacy | Approved processing, disclosure and retention constraints | Mandatory where applicable | Refuse processing or disclosure without verified applicable authority |
| Legal Compliance | Applicable legal constraints and preservation decisions | Mandatory where applicable | Block affected processing or disposal if authority is uncertain |
| Audit | Independent accountable evidence submission and qualified receipt | Mandatory for independently accountable operations | Block protected effect or release where required evidence is unavailable |
| Configuration | Approved effective settings, revisions and change requests | Optional provider | Use approved host-supplied settings through the same contract; refuse unauthorised changes |
| Message Queue | Committed source-owned outbox transport, qualified custody and consumer acknowledgement | Optional distributed diagnostic submission | Direct or configured HTTP diagnostic submission remains available; report queue failure without silent transport downgrade |
| Scheduler | Registration and invocation of public task handlers | Optional execution provider | Scheduled processing unavailable unless another conforming execution provider is configured; bounded local processing and startup recovery remain available |
| Workflow | Qualified approval outcomes for applicable protected operations | Optional orchestration provider | Use conforming approval authority; block operations requiring missing approval; no Logging-owned approval engine |
| Observability | Safe operational telemetry signal submission | Optional | Retain independent health reporting |
| External destinations | Approved destination delivery, acknowledgement and reconciliation | Optional per destination | Isolate failure and report delivery outcome |
| UI Library | Public components and interaction primitives | Mandatory when GUI enabled | GUI unavailable; headless service unaffected |
| Theme Manager | Effective theme and semantic tokens | Mandatory when GUI enabled | GUI unavailable; headless service unaffected |
| Help resource consumer (host-composed; not a Logging dependency) | Logging contributes native help and context keys through generic UI slots and public resources; the host independently composes Help | Optional host presentation | Without composed Help, markers are inert and controls are absent; all Logging operations and screens remain usable |

PostgreSQL is the initial operational backend. Support single-process deployment with its supplied pool and bounded local destination, and independently scalable replicas and workers through conforming providers. Infrastructure replacement within published compatibility boundaries must not change producer logic or diagnostic semantics. No distributed infrastructure is required for the minimum deployment.

Reporting, Search and authorised Audit consumers use Logging's public queries, exports or qualified events; they are not core dependencies. Producers own diagnostic codes and coverage. Where an error requires normalisation, the source consumes Error Normalisation's public contract for classification and safe projection; Logging validates the submitted diagnostic against its own schema and data-handling requirements, not a competing error-normalisation implementation. Error Normalisation does not call Logging. Consume Clock for the temporal requirements below without duplicating its functionality. Scheduler or a conforming host execution provider owns due-time scheduling; Logging owns task handlers and bounded internal processing loops, not a general scheduling service. Workflow or a conforming approval authority supplies approval outcomes; Logging enforces them, not an independent approval engine. Privacy and Legal Compliance supply applicable constraints; Logging verifies and enforces them, never determines lawful policy. Cryptographic implements the required protection mechanisms and returns safe typed failures; Logging supplies its protection requirements and consumes the library without duplicating its implementation. Logging owns its direct Cryptographic integration and thin reusable integrations with other providers' public contracts; it does not reproduce their functionality.

<a id="design-composition-clock-consumption"></a>

#### Clock consumption

Logging consumes Clock's public contracts for the following temporal requirements.

| Requirement | Use of Clock | Purpose |
|---|---|---|
| Diagnostic occurrence time | Validate and interpret the supplied canonical instant. | Preserve the contributing artefact's event time without treating validation as proof of authenticity. |
| Diagnostic receipt and lifecycle times | Obtain current UTC instants from the configured trusted server time source through Clock. | Record receipt, persistence, delivery attempts and acknowledgements, lifecycle transitions and archive operations at their respective boundaries. |
| Retention and preservation | Validate and compare applicable expiry instants against qualified current time; use temporal arithmetic where required. | Determine whether the approved retention threshold has been reached; execute disposal only with current applicable authority. |
| Queries and operational durations | Validate range boundaries, compare instants and calculate differences using Clock. | Provide consistent time-range filtering, ordering, backlog age and elapsed diagnostic durations with declared precision and coverage. |
| Presentation and interchange | Use Clock's conversion, formatting and serialisation contracts with explicit effective locale, time zone and interchange format. | Preserve canonical UTC storage while presenting understandable local times and interoperable timestamps. |

The trusted host time source establishes the quality and provenance of current-time readings; Clock supplies temporal semantics and the reading, not independent certification of source accuracy. Logging records the applicable time quality and provenance for its own timestamps, distinguishes source occurrence time from its own observations, and never substitutes a browser clock or silently invents an instant. The source remains authoritative for the meaning of its occurrence time. Logging owns the diagnostic lifecycle and applies approved expiry rules; Clock does not decide retention, preservation, access or scheduled execution.

Reject malformed, ambiguous or unsupported temporal inputs with qualified safe outcomes. If trusted current time is degraded, retain explicitly qualified readings only where the applicable operation permits them. If a reading is unavailable, do not fabricate a timestamp: report the missing observation and its coverage, and block any transition whose required timestamp cannot be established. Refuse time-dependent protected effects (including expiry and disposal) when verified time is required but unavailable. Routine submission remains bounded and non-blocking; report affected processing, pending work or loss truthfully. Do not substitute local wall-clock arithmetic for Clock's temporal semantics; runtime monotonic measurement of execution budgets and timeouts remains distinct from calendar/UTC interpretation. If presentation conversion fails, identify the limitation and use an explicitly labelled canonical UTC representation only where valid; never silently guess a time zone.

<a id="design-composition-host-configuration-and-initialisation"></a>

#### Host configuration and initialisation

1. Install `@nuxt-layers/logging`.
2. Declare Logging in the host configuration, including API and optional GUI enablement.
3. Supply the required connections, trusted providers and approved configuration values.
4. Initialise Logging through one documented public composition call.
5. Consume Logging through its public interfaces.

Apply [ADR-0012 §1](../../decisions/ADR-0012-trivial-composition.md#1-a-composition-budget): one public composition call and at most 50 lines of complete Logging-specific composition (steps 1–4). Ordinary public-interface consumption (step 5) is excluded; required integration wiring and reusable capability-specific interaction logic count wherever they reside.

The root `CONTRACT.md` specifies configuration property names, types, defaults, ranges, scopes, override precedence and restart requirements, provider bindings, composition signature, transport selection, receipt and durability guarantees, capacity limits and a complete working minimal integration example.

Maintain one authoritative, versioned implementation definition for each public schema, operation, permission, configuration setting and error code, aligned with this conceptual design and governing standards. Derive TypeScript types, runtime validation, permission registration, transport mappings, machine-readable API documentation and the corresponding parts of `CONTRACT.md` from those definitions wherever practical; verify consistency where generation is impractical. Publish consumer-facing definitions through public package exports and compatible interface documentation. Documentation must explain semantics, limits and composition without duplicating independently maintained normative definitions.

Use the standard `app/`, `server/` and `shared/` source structure according to runtime responsibility, with root resource directories under the Capability Standard §3. Keep the compiled core independent of Nuxt and Vue ([ADR-0009](../../decisions/ADR-0009-headless-capability-layers.md), [ADR-0019](../../decisions/ADR-0019-framework-independent-software-architecture.md)).

<a id="design-composition-declarative-composition-and-dependency-direction"></a>

#### Declarative composition and dependency direction

Apply [Composition Standard](../../standards/composition-standard.md#declarative-artefact-composition) and [ADR-0012 §2b](../../decisions/ADR-0012-trivial-composition.md#2b-declarative-composition). Publish documented versioned metadata for the explicitly selected package instance. Direct composition remains supported; reusable tooling validates declarations, binds trusted approved providers, and invokes the public entry point once per documented scope/instance. The host selects operating modes, resources, provider identities, settings and enabled contributions. Missing required, incompatible or ambiguous bindings fail affected readiness; optional absence follows the table. Do not scan unselected packages, install dependencies dynamically, expose protected declarations or create a runtime relay/service locator.

| Dependency or contribution | Public contract / resource | Required or optional / applicability | Inputs, outputs and behaviour when unavailable or failing |
|---|---|---|---|
| Logging service | Typed service and declared ports | Mandatory core | Bind scoped providers, validate before activation, direct public operations; no consumer-written store or relay. |
| Configuration and infrastructure | Published configuration and infrastructure requirements | Mandatory applicable resources; optional Configuration provider | Host selects approved settings and supplies verified PostgreSQL pool, destination and key-provider ports; Logging owns schema and validation. |
| Permission and error declarations | Source-owned permission IDs and versioned error catalogue | Mandatory applicable definitions | Register through Authorisation and expose errors to Error Normalisation; no implied grant. |
| Help and messages | Versioned native resource contributions and generic UI context markers | Applicable resource sets independent of GUI; optional Help consumer | Host aggregates selected resources using shared contribution envelope, no per-resource registration or reverse dependency. |
| Presentation and navigation | Public Vue components, routes, navigation/access projection | Optional enabled GUI; effective UI and theme required | Host mounts enabled contributions, checks collisions and current visibility; no automatic privileged exposure. |
| Events and tasks | Scoped committed-event relay and named handlers | Applicable selected transport/execution modes | Explicit approved subscriptions and registrations; no implicit authority. |
| Lifecycle | Public composition, readiness, recovery and shutdown | Mandatory core | Owner manages migration and recovery; host orders bindings and shutdown; qualified readiness, no assumed success. |

The host composes Logging's independent diagnostic service before binding Help's optional diagnostics, when both are selected. Logging screens publish stable context keys through generic UI markers/slots; Help installs its own provider and owns the global and local controls. Logging does not import, invoke, initialise or require Help. Resource contribution and host assembly are information exchange, not a reverse contract edge. Without Help the marker is inert. This applies equally to default routes and embedded components. See [Help composition](../../presentation/help/presentation-record.md#design-composition-dependency-direction-and-cycle-prevention). The only optional service dependency in this pair is Help's diagnostic submission to Logging. Do not route Logging failures through Help.

Core direct mode: Identity, Authentication, Authorisation, Clock, Cryptographic and Error Normalisation supply the required contracts; scoped persistence, local destination and trusted key-provider resources are supplied independently. Conditional privacy/legal, Audit, Configuration, Workflow, Scheduler and Observability bindings operate only for their applicable feature or requirement. No dependency may require Logging to initialise or synchronously complete its own prerequisite. Use independent bootstrap and diagnostic paths, never suppress required security or Audit evidence. Queue mode additionally binds Message Queue and its required durable hand-off resources; Message Queue and any active dependency use direct or configured HTTP diagnostics that do not rely on the failed provider. HTTP/GUI modes add the authenticated HTTP adapter, public UI and effective theme as applicable; Help is host-composed. Validate the complete actual required and optional graph, direct package and extension edges, startup, synchronous call chains and bounded event feedback under [ADR-0016](../../decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) and [FAC-10](../../architecture/artefact-discovery.md#fac-10--conceptual-dependency-evidence-and-validation). The descriptor declares conceptual requirements, not evidence of actual bindings.

<a id="design-configuration"></a>

### Configuration

**Summary:** Defines the approved settings model and activation rules; actual configuration schema and values belong to the implementation.

Logging owns its versioned configuration schemas, defaults, validation, compatibility and application. The following settings have explicit scopes and authorities; narrower overrides are permitted only by approved policy.

| Setting | Type / default | Scope / constraints | Authority and activation |
|---|---|---|---|
| Diagnostic submission | Bounded source/category allowlists, severity thresholds, payload/rate limits, quotas and acceptance priorities; approved policy required | Installation, tenant, source; documented units, finite bounds and deterministic policy precedence | Approved operational policy; validate before activation |
| Persistence | Storage capacity/thresholds, batch size, flush interval and connection budget; positive bounded quantities, approved limits required | Installation, deployment; within real resource capacity | Infrastructure capacity and approved operational policy; validate dynamic versus restart-required changes |
| Delivery | Bounded enabled destination set, routing rules, concurrency, retry limits, timeouts and circuit-breaking thresholds; external destinations disabled unless approved | Installation, tenant, source, destination; approved destinations only | Approved operational and disclosure policy; revalidate on activation and delivery |
| Retention | Policy references, bounded periods, processing frequency and batch limits; approved values required | Installation, tenant, classification, category; current preservation controls take precedence | Privacy and Legal Compliance constraints; approved operational policy |
| Archive | Permitted format set (CSV, JSON and supported archive; archive-only import), import/export bounds, protection profiles and temporary storage expiry; approved values required | Installation, tenant, classification; bounded staging and disclosure limits | Approved disclosure, retention and security policy; validate before release |
| Presentation | Explicit enablement, route placement, navigation, locale and wording overrides; host-selected, no automatic privileged exposure | Host application; approved compatible resources; no weakening access or accessibility | Host presentation policy; IAM controls access |
| Operations | Worker allocation, recovery intervals, health thresholds, local hand-off and configured outbox budgets, shutdown limits; finite approved values | Installation, deployment; scoped workload capacity and qualified observation | Infrastructure capacity and approved operational policy; validate before activation |
| Cryptographic protection | Approved profiles, scoped key-provider references, rotation intervals and migration requirements; required approved protection | Installation, security domain, tenant, classification; no raw keys or silent downgrade | Security policy, trusted key authority and Cryptographic-supported profiles; controlled migration and activation |

Configuration owns approved values, revisions and distribution when composed; otherwise the host supplies approved values through the same contract. Logging's policy operation submits change requests to the responsible authority and applies approved effective revisions; it does not maintain a competing configuration registry, approval workflow or policy authority. Authorisation determines permission to view or change settings; Logging enforces its decisions. Infrastructure supplies resources and connections; the host owns composition and presentation choices.

Validate candidate revisions, scope, compatibility, dependencies and effective override precedence before activation. Apply approved changes atomically within their scope; distinguish dynamic changes from those requiring restart or migration. Retain the last valid revision only while still authorised, current and safe. Reject invalid updates without disrupting unaffected operations; missing or invalid mandatory settings block affected operations. No default or override may weaken mandatory security, privacy, disclosure or preservation requirements. Report effective revision, activation status and safe failure reasons.

<a id="design-configuration-defaults-types-and-validation"></a>

#### Defaults, types and validation

The implementation publishes bounded typed settings and exact supported defaults/ranges under the root CONTRACT.md. At conceptual level, numeric capacity, rates, durations, batch and concurrency limits are finite positive values in documented units, bounded by approved policy and available infrastructure; enums and identifiers are validated against supported profiles and scoped allowlists. Boolean feature switches are explicit. Lists of sources, destinations, attributes and rules are finite, scoped and uniquely identified. Policy, key and infrastructure values are opaque references or scoped ports, not secret contents.

Routine submission defaults to local hand-off, not durable confirmation. Remote service diagnostic submission is off by default; the HTTP API and GUI are independently enabled by the host, with public component availability independent of default page registration. External destinations, queue transport and external execution are not required for the minimum mode and must be explicitly approved. No unapproved sink, unsafe policy, default tenant, mock durable store or fabricated time is a fallback. Required operational limits, retention/disclosure/preservation settings and trusted resource bindings must be established before enabling affected work; absent approved defaults require supplied values. Choose deployment-specific numeric bounds and targets in the implementation/acceptance plan rather than asserting unsupported performance here.

Settings may be overridden only within approved scope, authority, compatibility and safety limits. The [data model](#design-data-model) defines the effective Policy projection; [composition](#design-composition) defines provider binding; [operational requirements](#design-operational-requirements) defines measurable workload and recovery conditions.

## 6. Presentation, help and internationalisation (LOG-07)

<a id="design-presentation"></a>

### Presentation

**Summary:** Defines the optional workspace, six public screen components and their authorised interactions (LOG-07).

<a id="design-presentation-embeddable-presentation"></a>

#### Embeddable presentation

Under [ADR-0009](../../decisions/ADR-0009-headless-capability-layers.md), publish the complete Logging workspace and each of its six screens as independently consumable public Vue components through the optional Nuxt presentation entry point. A host may render the workspace, render a single screen in an existing page or panel, or use the supplied default routes. Default pages compose the same public screen components; do not maintain a second implementation. Allow default page registration to be disabled independently of component availability, and disable the entire presentation part independently of the headless service and explicitly enabled API.

Once Logging is composed, ordinary component invocation must be sufficient to render a functioning screen. Logging owns its typed client, data loading, enforcement of supplied access decisions, screen state, validation, commands, navigation intent, error handling and cleanup. The host supplies its existing authenticated context, permitted scope, effective theme and locale through documented composition inputs; screen inputs select context but never confer authority. Use documented component inputs and emitted navigation or selection events, with configurable destination resolution, so embedded screens do not assume the default route hierarchy or take over the host router, layout, global navigation, theme or application shell. Resolve cross-screen navigation within the host's configured placement; when a destination is not available, omit or disable its link without disabling unrelated functions. Preserve accessibility, focus, container reflow and equivalent authorised functionality when embedded; support independent instances without leaking state or authority between scopes, and cancel instance-owned work on removal. No iframe, separate application, consumer-written Logging wrapper, store or API adapter is required.

Document public component entry points, inputs, emitted events, context and navigation configuration, page registration, disabling and minimal workspace and single-screen composition examples in root `CONTRACT.md`. Ordinary component invocation is consumption, not composition, under ADR-0012; required host wiring still counts towards the 50-line ceiling.

<a id="design-presentation-common-workspace-behaviour"></a>

#### Common workspace behaviour

Design intuitive, visually appealing and readily understandable screens: purpose, information hierarchy, available actions and navigation must be visually evident without reliance on colour or icons alone. Use a responsive operational workspace with consistent icon-led, labelled section navigation, clear headings, semantic status indicators, grouped filters and controls, and accessible record views. Prioritise task completion, legibility, discoverability and predictable interactions across devices and input methods; avoid unnecessary complexity. Use UI Library components and Theme Manager's semantic tokens under the [Presentation Standard](../../standards/presentation-standard.md), including conformance to the governing published WCAG Level AA baseline (currently WCAG 2.2), keyboard and touch operation, assistive technology, localised messages and formatting, light/dark modes and container-aware reflow. Review the published standard at release; adopt successor requirements through the governing Presentation Standard, never treat a working draft as a conformance standard. Preserve equivalent authorised functionality at desktop, tablet and mobile widths. The host controls route placement, navigation and branding and may disable the workspace without disabling the core.

All data and commands use the [public HTTP mappings](#design-http-api) through Logging's typed client. `getAccess` projects decisions from Authorisation using trusted Identity and Authentication context; Logging exposes permission-addressable navigation, routes, panels, fields and controls. The host uses the access result for its navigation entry. Re-evaluate on scope or session change and revocation; unavailable decisions fail closed, clear previously visible protected state and cancel obsolete requests. Direct navigation and each API operation remain server-authorised. A workspace grant alone exposes no diagnostic data. Open the first permitted screen if Overview is unavailable; omit navigation and refuse access if none is permitted.

Each screen presents its permitted scope, observation time, coverage and freshness where applicable. Use bounded server-side queries, stable cursor pagination, debounced filters and bounded refresh; cancel superseded requests and do not fetch hidden data. Preserve permitted filter context on navigation without putting sensitive data in URLs. Distinguish loading, empty, partial, stale, restricted, unavailable, degraded and unknown results; never present missing data as zero or success. Show actionable localised errors and retry only where safe.

Protected commands show target scope, purpose, consequences, applicable preservation constraints, required assurance and approval before submission. Use explicit confirmation for consequential changes, stable request identity and revision checks. Show pending, completed, refused, blocked, unavailable and uncertain outcomes; track authorised results with bounded refresh and allow safe reconciliation rather than blind resubmission. Recheck access before displaying results or downloading data.

<a id="design-presentation-screen-definitions"></a>

#### Screen definitions

The following routes are defaults under the protected administration namespace. All screens require `logging.presentation.read` plus the applicable operation permissions in [Public interfaces](#design-public-interfaces); the permission column identifies the additional grants. Partial grants expose only the relevant permitted panels and actions.

<a id="design-presentation-overview--adminlogging"></a>

##### Overview — `/admin/logging`

| Aspect | Requirement |
|---|---|
| Purpose | Assess operational diagnostic health and identify issues requiring investigation. |
| Presentation | Scoped diagnostic totals and severity distribution, recent errors and fatal diagnostics, diagnostic submission loss and throttling, backlog age, destination health and observation coverage. Use summary indicators, an accessible severity chart or equivalent table, and recent-record links. Distinguish diagnostic severity from service health. |
| Interaction and behaviour | Select permitted source and bounded time range, refresh or use bounded automatic refresh, and drill down to the explorer or delivery screen with applicable filters. Disable unavailable drill-downs. |
| Public operations | `getSources`, `getSummary`, `queryRecords`, `getHealth`, `getSinks`. |
| Permissions | `logging.read` for diagnostic totals and recent records; `logging.health.read` for health; `logging.delivery.read` for destination information. Source discovery uses the applicable panel's permission and purpose. |
| Help resources | Context `logging.overview`; see [native help](#design-help). |
| Internationalisation resources | Message family `logging.overview.*`; see [internationalisation](#design-internationalisation). |

<a id="design-presentation-diagnostic-explorer--adminloggingrecords"></a>

##### Diagnostic explorer — `/admin/logging/records`

| Aspect | Requirement |
|---|---|
| Purpose | Find and compare relevant diagnostic records within authorised scope. |
| Presentation | Paginated records with permitted occurrence time, severity, source, code, category, operation, live/imported origin and qualified lifecycle and delivery state. Provide a readable table or equivalent responsive record layout. |
| Interaction and behaviour | Structured search by supported code, operation, reference and correlation ID; filters for source, date range, severity, category and origin. Use supported stable server-side ordering and cursor navigation. Open detail and follow permitted correlation and resource references without exposing inaccessible associations. |
| Public operations | `getSources`, `queryRecords`, `getRecord`. |
| Permissions | `logging.read`; delivery and policy details require their corresponding read permissions where applicable. |
| Help resources | Context `logging.explorer`; see [native help](#design-help). |
| Internationalisation resources | Message family `logging.explorer.*`; see [internationalisation](#design-internationalisation). |

<a id="design-presentation-record-detail--adminloggingrecordsid"></a>

##### Record detail — `/admin/logging/records/:id`

| Aspect | Requirement |
|---|---|
| Purpose | Understand a diagnostic's origin, meaning, handling and qualified outcome. |
| Presentation | Permitted structured diagnostic fields, producer provenance, references, occurrence/receipt/commit times and time quality, policy references, persistence, destination attempts, lifecycle and import provenance. Use labelled detail groups and chronological permitted lifecycle and delivery history; identify gaps and transformations. |
| Interaction and behaviour | Return to the preserved explorer context, navigate to related permitted records, inspect destination and policy projections, and open applicable data-management or delivery actions with the record selected. Restricted or erased content is not reconstructed. |
| Public operations | `getRecord`, `queryRecords`, `queryDelivery`, `getPolicy`; lifecycle history through the permitted record projection. |
| Permissions | `logging.read`; `logging.delivery.read` and `logging.policy.read` for protected delivery and policy projections; relevant command grants for linked actions. |
| Help resources | Context `logging.record`; see [native help](#design-help). |
| Internationalisation resources | Message family `logging.record.*`; see [internationalisation](#design-internationalisation). |

<a id="design-presentation-delivery-and-destinations--adminloggingdelivery"></a>

##### Delivery and destinations — `/admin/logging/delivery`

| Aspect | Requirement |
|---|---|
| Purpose | Diagnose destination failures and manage safe delivery recovery. |
| Presentation | Permitted destination status, backlog, attempts, acknowledgement evidence, failure and uncertainty codes, retry eligibility and observation coverage. Distinguish stored diagnostics from delivered diagnostics. |
| Interaction and behaviour | Filter by permitted destination, source, time range and supported record filters; inspect individual attempts and follow permitted record links. Request retry only when eligible; reconcile uncertain effects before retry. Show operation status and qualified provider outcomes; never imply successful delivery from command acceptance. |
| Public operations | `getSinks`, `queryDelivery`, `getHealth` where authorised, `getRecord`, `retryDelivery`, `reconcileDelivery`, `getOperation`. |
| Permissions | `logging.delivery.read`; `logging.health.read` for health queries; `logging.read` for record links; `logging.delivery.retry`, `logging.delivery.reconcile` for commands; `logging.operations.read` and underlying authority for command status. |
| Help resources | Context `logging.delivery`; see [native help](#design-help). |
| Internationalisation resources | Message family `logging.delivery.*`; see [internationalisation](#design-internationalisation). |

<a id="design-presentation-settings--adminloggingsettings"></a>

##### Settings — `/admin/logging/settings`

| Aspect | Requirement |
|---|---|
| Purpose | Understand and request authorised changes to effective Logging settings. |
| Presentation | The eight [configuration areas](#design-configuration), permitted effective and inherited values, scope, authority, revision, constraints and activation status. Distinguish read-only settings, dynamic changes and restart/migration requirements. Never display secrets or private key material. |
| Interaction and behaviour | Select permitted configuration scope, edit eligible values, validate against published configuration definitions, review changes and submit with expected revision and required approval. Reflect responsible policy-owner outcomes, validation failures and conflicts; retain the current effective revision until activation is confirmed. Host-owned settings are read-only or managed through the host's authorised configuration surface. |
| Public operations | `getPolicy`, `updatePolicy`, `getOperation`. |
| Permissions | `logging.policy.read`; `logging.policy.change` for eligible changes; `logging.operations.read` and underlying authority for command status. |
| Help resources | Context `logging.settings`; see [native help](#design-help). |
| Internationalisation resources | Message family `logging.settings.*`; see [internationalisation](#design-internationalisation). |

<a id="design-presentation-data-management--adminloggingdata-management"></a>

##### Data management — `/admin/logging/data-management`

| Aspect | Requirement |
|---|---|
| Purpose | Perform governed data portability and lifecycle operations. |
| Presentation | Permitted export criteria and formats, archive selection and validation results, import counts and provenance, retention and preservation status, restriction and erasure outcomes, provider-rights actions and scoped operation history. |
| Interaction and behaviour | Request bounded exports by permitted scope, query and purpose; monitor readiness and retrieve authorised content before expiry. Submit supported archives through bounded upload with purpose and required approval; show validation and import outcomes, duplicates and refusals. Inspect permitted records and applicable preservation constraints before restriction, erasure or provider-rights commands. Run bounded retention batches and follow authorised command progress. Do not treat an accepted command as completed disposal or import. |
| Public operations | `queryRecords`, `getRecord`, `getPolicy`, `exportRecords`, `getExport`, `importArchive`, `getImport`, `runRetention`, `restrictRecord`, `eraseRecord`, `applyProviderRights`, `queryOperations`, `getOperation`. |
| Permissions | At least one applicable data-management permission; expose each operation only with its [public operation grant](#design-public-interfaces). `logging.read` and `logging.policy.read` govern record and policy projections. `logging.operations.read` and underlying authority govern operation history and status. |
| Help resources | Context `logging.data-management`; see [native help](#design-help). |
| Internationalisation resources | Message family `logging.data-management.*`; see [internationalisation](#design-internationalisation). |

<a id="design-presentation-contextual-presentation-and-host-placement"></a>

#### Contextual presentation and host placement

Publish the same stable context identifiers on default and embedded screens through public UI markers/slots. The host independently composes Help's single global top-right toolbar entry and optional local context controls. Logging neither invokes Help nor maintains its viewer or context resolver. Without Help, omit the controls; all labels, corrections and Logging workflows remain usable. Apply [help](#design-help) and [internationalisation](#design-internationalisation) independently of optional GUI enablement.

<a id="design-help"></a>

### Native help

**Summary:** Defines source-owned contextual help coverage and safe contribution; not actual help articles.

Apply [ADR-0011](../../decisions/ADR-0011-content-rich-text-help-and-internationalisation.md), the [Presentation Standard](../../standards/presentation-standard.md) and [Composition Standard](../../standards/composition-standard.md#public-resource-contributions). Native resources belong to Logging, ship with compatible releases and are discovered from explicitly composed packages through the public contribution envelope. Root CONTRACT.md documents resource entry points, schemas, namespaces, compatibility, context/message identifiers and minimal composition. No consumer-written copying, individual registration or resource database. Headless processing does not load presentation or translation machinery. Developer and maintainer documentation remains in root `docs/`, not live help.

Maintain native user help, metadata and language variants in root `help/`. Logging supplies user help explaining its own screens, fields, actions, states, errors and workflows. Each topic has a stable `logging.*` context identifier independent of route placement and language, descriptive metadata, a compatible release range, language tag and applicable visibility requirements. Supply complete initial help in `en-GB`; translations preserve topic identity and meaning. Include task instructions, interpretation of qualified outcomes, limitations, prerequisites and safe corrective actions without revealing protected information. Use the applicable ADR-0011 content profile for formatted help. Expose only eligible resources and context references under the corresponding screen, field or action permissions.

[Help](../../presentation/help/presentation-record.md) alone supplies discovery, validation, resolution, navigation and presentation. Logging provides content and stable context references via neutral UI markers; the host independently composes Help's controls. No Logging dependency on Help, no help engine, viewer, renderer, help index, help search, mapping registry or independent help preferences. Default and embedded screens expose identical keys. Help resolves compatible content under host locale/fallback and current server access; public client bundles and metadata must not expose restricted help. Without Help omit unavailable affordances and preserve Logging functionality. Native help does not require Publisher; independently managed supplementary publications are outside Logging's scope.

<a id="design-help-context-and-topic-coverage"></a>

#### Context and topic coverage

| Context / topic | Audience and access | Required coverage | Locale / contribution constraints |
|---|---|---|---|
| `logging.overview` | Authorised users of corresponding screen, field or action | Severity versus health, diagnostic totals, loss and throttling, backlog, destination health, coverage and drill-down | en-GB; compatible approved variants; safe public/protected contribution |
| `logging.explorer` | Authorised users of corresponding screen, field or action | Search syntax and filters, scope, pagination, correlation, record origins and incomplete results | en-GB; compatible approved variants; safe public/protected contribution |
| `logging.record` | Authorised users of corresponding screen, field or action | Source and provider provenance, time evidence, persistence, lifecycle, correlation, protected fields and related records | en-GB; compatible approved variants; safe public/protected contribution |
| `logging.delivery` | Authorised users of corresponding screen, field or action | Destination states, acknowledgements, backlog, uncertainty, retry eligibility and reconciliation; explain effects of protected commands | en-GB; compatible approved variants; safe public/protected contribution |
| `logging.settings` | Authorised users of corresponding screen, field or action | All eight configuration areas, effective/inherited values, scope, authority, validation, revision conflict and activation/restart requirements | en-GB; compatible approved variants; safe public/protected contribution |
| `logging.data-management` | Authorised users of corresponding screen, field or action | Export/import, archive validation and provenance, retention, preservation, restriction, erasure, provider rights and operation history; explain irreversible effects and uncertainty | en-GB; compatible approved variants; safe public/protected contribution |

Every complex field, action, state, error and workflow needing assistance has a stable subordinate `logging.*` context reference and associated topic. Apply screen/field/action visibility, compatible release range and approved metadata; publish task instructions, prerequisites, limitations, qualified outcomes and safe corrective actions. Essential instructions and error correction remain visible without Help. Publicly distributed resources contain only publicly releasable material; protect restricted topics and their metadata through approved private distribution or protected server delivery. No duplicate Help engine or runtime translation dependency.

<a id="design-internationalisation"></a>

### Internationalisation

**Summary:** Defines Logging-owned interface messages, locale behaviour and complete catalogue coverage.

Maintain root `i18n/` with version-compatible namespaced interface message catalogues and translations. Apply the common contribution requirements in [composition](#design-composition-declarative-composition-and-dependency-direction) and ADR-0011; the host assembles messages from selected resources. All Logging-owned human-readable interface wording must resolve through its namespaced message catalogue rather than be hard-coded in Vue templates, presentation logic or domain logic. Publish a complete initial `en-GB` catalogue and allow additional BCP 47 language variants without changing component or domain logic. Shared UI primitives retain ownership of their own wording. Keep stable domain codes, identifiers and source diagnostic facts distinct from display text; localise approved labels and message references, not the underlying values. Include navigation, headings, descriptions, field labels, hints, placeholders, tooltips, filters, table headings, chart labels, actions, confirmations, validation, errors, corrections, empty/loading/partial/stale/unavailable states, status and severity labels, accessible names, instructions and assistive-technology announcements. Map all Logging error definitions to stable message keys and approved parameters and correction references where applicable. Do not construct translated sentences by concatenating fragments or expose raw provider error text.

Use the effective host locale and approved deterministic fallback policy. Validate message keys, parameter contracts, translation coverage and explicit host overrides under ADR-0011; reject ambiguous keys and unauthorised namespace collisions. Use Clock for temporal presentation and governing locale-aware formatting rules for numbers, plurals, lists and sorting. Support language and direction metadata, right-to-left layout and text expansion in default and embedded screens. Existing approved translations resolve locally through the composed presentation resources without runtime Localisation, Help or Publisher dependencies. Localisation may assist translation production and review; Logging retains adoption and release authority. Help and interface translation remain independent.

<a id="design-internationalisation-message-coverage"></a>

#### Message coverage

| Message key / key family | Usage and coverage | Approved parameters | Locale / formatting constraints |
|---|---|---|---|
| `logging.error.<CODE>` | Every exact stable source code in [error catalogue](#design-error-catalogue) | Approved bounded typed correction/field references only where defined; no raw data | en-GB and approved compatible variants; safe localised errors |
| `logging.common.*` | Shared workspace navigation, controls, status, severity, validation, empty/loading/partial/stale/unknown states and assistive announcements | Named typed values only; validate before resolution | en-GB; deterministic approved fallback and host overrides |
| `logging.overview.*` | Navigation/title, summary indicators, severity chart and accessible equivalent, time/source filters, refresh and drill-down controls | Named bounded approved parameters only | en-GB; approved locale variants, fallback and accessible formatting |
| `logging.explorer.*` | Navigation/title, filter labels and hints, column headings, sorting, pagination, record links and empty/partial results | Named bounded approved parameters only | en-GB; approved locale variants, fallback and accessible formatting |
| `logging.record.*` | Title, detail groups, field labels, time quality, lifecycle and delivery history, restricted/erased states and related-record actions | Named bounded approved parameters only | en-GB; approved locale variants, fallback and accessible formatting |
| `logging.delivery.*` | Navigation/title, destination and attempt labels, filters, status and evidence labels, retry/reconciliation actions, confirmations and outcomes | Named bounded approved parameters only | en-GB; approved locale variants, fallback and accessible formatting |
| `logging.settings.*` | Navigation/title, configuration groups, field labels and hints, constraints, validation, revision and activation labels, change review and confirmation | Named bounded approved parameters only | en-GB; approved locale variants, fallback and accessible formatting |
| `logging.data-management.*` | Navigation/title, export/import controls, formats, progress and counts, lifecycle actions, preservation warnings, confirmations and qualified outcomes | Named bounded approved parameters only | en-GB; approved locale variants, fallback and accessible formatting |

Define actual stable keys and parameter contracts in the published resource definition; key families require complete verifiable coverage, not dynamic string concatenation. Native help language variants are separately governed by [help](#design-help). Shared UI owns its own messages. The source owns wording, translations and adoption; Localisation may assist without becoming a runtime requirement.

## 7. Acceptance criteria

These conditions apply under the [development protocol](../../../CONTRIBUTING.md#four-acceptance-gates).

<a id="design-acceptance-criteria"></a>

### Acceptance criteria

**Summary:** Defines G2 implementation, G3 independent artefact acceptance and G4 integrated application acceptance. This is not verification evidence.

Apply the [four acceptance gates](../../../CONTRIBUTING.md#four-acceptance-gates). G1 assesses CDC-01–38 across the complete specification set. G2 requires complete code and prepared verification, not executed test claims. G3 precedes reference or operational integration; G4 establishes acceptance of the actual selected host.

<a id="design-acceptance-criteria-g2--implementation-completion"></a>

#### G2 — Implementation completion

| Outcome / requirement reference | Acceptance condition |
|---|---|
| Functional design and model | All diagnostic, delivery, retention, archive, relay and scheduled lifecycle requirements implemented with owned schemas, migrations, bounded work and qualified outcomes; no placeholder behaviour. |
| Public interfaces and errors | All 25 primary operations, relay/task interfaces, 29 error codes, HTTP mappings, model definitions and permission references implemented and consistent; root CONTRACT.md independently sufficient. |
| Security and configuration | Scoped IAM enforcement, applicable Audit evidence, privacy, cryptographic protection, settings, operational limits, real-provider requirements and storage register complete; no hidden host logic. |
| Composition and lifecycle | Documented declarative contributions, public entry point, direct headless mode, compatible optional modes, readiness, recovery/shutdown and actual contract/package/extension declarations complete; no reverse Help dependency. |
| Presentation and resources | All six optional public screen components and workspace, default and embedded modes, stable context keys, native help and complete initial message catalogue implemented; no duplicated viewer or host adapters. |
| Verification preparation | Trace applicable requirements to code and reproducible checks, independent consumer and real resources, negative paths, security, performance, visual and compatibility checks; no unverified pass. |

<a id="design-acceptance-criteria-g3--independent-artefact-acceptance"></a>

#### G3 — Independent artefact acceptance

| Outcome | Acceptance condition |
|---|---|
| Safe diagnostic submission | Actual source operations, including background tasks, submit minimised diagnostics with applicable policy references. Invalid data, forged associations, denied producers and unverified policy are refused. Repeated event IDs return the known outcome without duplicate acceptance. |
| Persistence and delivery | Real PostgreSQL state survives restart. Missing stores, full capacity, destination failure, degraded clocks and uncertain writes have bounded, truthful outcomes. |
| Temporal semantics | Demonstrate consumption of Clock for occurrence validation, lifecycle instants, retention comparisons, query ranges, durations and presentation/interchange. Preserve source time, individual lifecycle observations with their own time-source quality and provenance, and distinct provider-reported times; reject invalid temporal values, report degraded or unavailable time and block affected protected effects without fabricated timestamps or blocking routine business operations. |
| Performance and scale | Establish deployment-specific sustained and burst event rates, producer hand-off latency, business-request latency impact, query latency, backlog recovery, resource budgets and permitted loss before acceptance. Demonstrate bounded non-blocking diagnostic submission during provider failure and saturation, fair tenant allocation, isolated workloads and safe concurrent replicas against real providers. Report measured limits and failure behaviour; make no unqualified throughput claims. |
| Deployment portability | The minimum deployment uses direct typed diagnostic submission without HTTP or a broker. Distributed HTTP and optional public Message Queue integration preserve the contract, security, idempotency and qualified receipt semantics without changes to producer diagnostic logic. Verify Logging-owned asynchronous source-outbox commitment, recoverable custody transfer, bounded pending loss and distinct diagnostic confirmation where Message Queue is used; no source business wait or consumer-written outbox. Transport custody and recovery remain Message Queue responsibilities. Verify independent submission for Message Queue's own diagnostics without recursive dependency. Prove bounded synchronous hand-off, durable confirmation and scoped receipt recovery; verify equivalent authorised outcomes across supported transports. |
| Isolation | Consume trusted identity assertions and Authorisation decisions through public contracts; no local access-decision implementation. Unauthenticated, denied, revoked, upward and sibling access fails. Explicit descendant grants permit only scoped reads. Cross-source results, aggregates and purpose-specific source discovery disclose only sources and fields permitted by Authorisation. |
| Protected operations | Policy, export, import, retention, holds, erasure, retry and reconciliation require applicable authority. Subsequent holds block disposal despite earlier diagnostic submission expiry. Preserve policy provenance and evidence. |
| Archive portability | Authorised archive round-trip preserves original provenance and qualified coverage. Reject tampering, unauthorised scope, conflicting duplicates and erased-record resurrection. Imported records remain distinguishable, obey current policy and do not trigger live delivery. |
| Integrity and compatibility | Detect tampering; prove controlled key rotation and historical verification, recovery of interrupted work, concurrent lifecycle conflict handling and backwards-compatible upgrades with earlier consumers and supported records and archives. |
| Configuration | Approved revisions activate atomically within scope; invalid, unauthorised or incompatible changes cannot replace valid settings or weaken mandatory controls. Verify effective settings, override precedence and safe dynamic or restart-required activation. |
| Independence | Headless operation requires no Nuxt or Vue. Optional integration failures have explicit outcomes; absent conditional providers block affected functions without weakening required authority or enabling unstyled presentation. |
| Lifecycle relay and scheduled execution | Verify committed event meaning, scoped claim/acknowledgement and custody reconciliation, stable checkpoints, idempotent handler occurrences, current authority at execution, bounded work and qualified outcomes through documented public contracts. Neither transport acknowledgement nor scheduled invocation proves a diagnostic effect. |
| Public interface completeness | Every declared public operation is functional, correctly authorised and consistent with its documented inputs, outputs and failure semantics across supported interfaces. |
| Composition | All Logging-owned implementation remains within its artefact repository. The host supplies declared resources, providers and application policy within the 50-line composition ceiling. An independent consumer integrates and operates Logging using only its root CONTRACT.md. |
| Contract consistency | Public schemas, operations, permissions, configuration and errors have single authoritative implementation definitions. Verify the versioned Logging error catalogue against Error Normalisation, including safe projections, source provenance, uncertain outcomes and non-recursive failure handling. Verify generated or checked documentation, validation and transport mappings against those definitions; reject contract drift and undeclared dependencies before release. |
| Help resources | Verify complete native help coverage for all six screens and their documented field/action/error contexts; validate stable identifiers, language variants, compatibility, safe content and visibility. Demonstrate resolution and presentation by composed Help for default and embedded screens, authorised fallback and no restricted resource leakage. Verify Logging remains usable without Help or Publisher and contains no duplicate help engine or viewer. |
| Internationalisation resources | Verify complete initial interface catalogue, coverage of all six screens and all Logging-owned error message references, parameter/override validation, deterministic fallback, locale-aware formatting, accessible wording, text expansion and right-to-left behaviour. Demonstrate compatible additional locale resources without component changes, build discovery without per-resource host registration, and rendering approved wording without Help, Localisation or Publisher. |
| GUI | All six screen specifications and authorised workflows work through the public HTTP mappings against real persistence. Verify responsive layout, accessible interactions, localised semantic states, bounded queries, qualified command outcomes and manual visual/usability approval under the Presentation Standard. Demonstrate intuitive navigation, obvious information and action semantics, visual quality and equivalent task completion across representative devices; establish WCAG conformance through automated and manual accessibility evaluation, not automated checks alone. IAM grants and revocation govern navigation, screens, fields and actions; direct routes and API calls cannot bypass decisions. Demonstrate both default routes and direct embedding of the workspace and each individual screen in an existing host layout using only documented public components and configuration, with no consumer-written reusable Logging interaction logic. Verify host-controlled navigation, isolated instance state, cleanup and permission parity; disabling pages must not disable embedded components, and disabling presentation must leave the headless service unchanged. Headless consumers retain equivalent service operations without GUI access. |

Satisfy all applicable acceptance criteria in the independent consumer before integration into the application test template or any consuming application. Exercise only documented public interfaces against conforming operational providers. Keep test fakes isolated from operational acceptance and reject them outside test mode. Use proportionate, non-duplicative verification focused on demonstrating the required functional, architectural, security and operational outcomes.

<a id="design-acceptance-criteria-g4--integrated-application-acceptance"></a>

#### G4 — Integrated application acceptance

| Outcome / requirement reference | Acceptance condition |
|---|---|
| Accepted dependency and integration baseline | Integrate only after G3; actual host and accepted dependency revisions identified, provider compatibility and readiness established. Use independent test consumer first, then the reference application and actual consuming host. |
| Declarative composition and isolation | Host selects Logging once and composes public declarations; validate actual required/optional dependency and extension graph, initialisation, bindings, route collisions, resource registration and shutdown. Measure complete Logging-specific wiring within ADR-0012; no reusable Logging logic in host. |
| Real source diagnostics and independent evidence | Demonstrate authorised real source operations (including background work), scoped retrieval, time provenance, source identity, coverage/loss and non-blocking failure behaviour; required Audit evidence and Observability signals remain distinct. No fixture-only intake as operational acceptance. |
| Cross-artefact cooperation | Verify applicable IAM decisions, Clock, configuration/policy, cryptographic protection, persistence, optional queue/scheduler, legal/privacy and evidence paths; absent providers fail affected work safely. No recursive calls, silent transport downgrade, or invented outcome. |
| Composed presentation and resources | When enabled, verify actual host default/embedded workflows, authorised navigation and direct API protection, scope/session changes and revocation, current theme, Help markers and host-composed global/local controls, message discovery and localisation. Without Help, screens remain usable; Help's diagnostic use cannot form a reverse dependency. |
| Resilience and upgrades | Verify selected host restart/recovery, scoped concurrent processing, bounded saturation and loss reporting, archive portability and compatible upgrade independence under ADR-0008 with unchanged consumer source where applicable. Report actual coverage, exact revisions, remaining limitations and owner acceptance. |

Production readiness and release are separate. Record executed results, exact provider/host revisions and explicit Not Applicable reasons in the owning PR or designated acceptance record.
