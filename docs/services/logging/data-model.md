# Logging — Data model

**Summary:** Defines conceptual information, provenance, identity, state and storage constraints. Physical schemas, migrations and implemented types remain with Logging's implementation.

## Diagnostic input (DiagnosticInput)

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

## Timestamp quality and provenance

A `TimeEvidence` value contains a quality (`verified`, `degraded` or `unknown`), provenance kind (contributing source, trusted host time source or external provider), opaque source reference when known, and optional permitted qualification evidence reference. A `TimeObservation` contains a canonical UTC instant when available and its TimeEvidence; if no instant is available, quality is unknown and the absence is explicit. Quality describes the particular reading, not the record as a whole. A verified source timestamp requires evidence of source trust, not merely successful Clock validation. Do not store credentials, private provider responses or sensitive infrastructure identifiers in provenance.

Associate each Logging-owned observation with its own time evidence at the point it is obtained: receipt, acceptance, commit, delivery attempt, acknowledgement, lifecycle transition, operation start and completion, import, export and query/health observation. Preserve original source and imported timestamp evidence separately from new observations. Provider-reported event time is distinct from the time Logging observes the provider response. Unknown evidence does not invalidate a syntactically valid occurrence timestamp, but cannot support effects requiring verified time. A required lifecycle instant must be established before confirming a transition that depends on it. Use a missing observation only for qualified pending, unavailable or incomplete results, not as a fabricated committed timestamp. Expose permitted quality and provenance in queries and archives, including explicit omissions. Maintain existing published timestamp representations through compatible extensions where applicable.

## Stored diagnostic record (LoggingRecord)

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

## Common API values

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

Cursors bind to authorised scope, filters and deterministic ordering. IDs and request IDs are scoped and opaque. Repeat an identical scoped event or command ID to retrieve its known outcome; reject conflicting reuse. See [functional design](functional-design.md#receipt-persistence-and-lifecycle) for receipt and commitment rules.

## Additional public projections

The named values below are Logging-owned bounded results, not additional authoritative domain records. Every projection is filtered by current operation, resource and field authority, with observation time and coverage or omissions where relevant.

| Model | Required information |
|---|---|
| Diagnostic summary | Scope and filter binding, permitted totals and severity distribution, observation TimeObservation, coverage and omissions; unknown counts remain unknown. |
| Destination status | Scoped destination ID, permitted configuration/status reference, qualified observed health, pending/backlog and latest attempt/acknowledgement evidence where permitted, observation TimeObservation and coverage. |
| Source discovery item | Verified artefact/source identifier permitted for the declared discovery purpose; no unrelated identity attributes or grants. |
| Presentation access | Workspace scope, permitted screens, fields and actions, applicable assurance requirements, observation TimeObservation; no authority independent of the current server decision. |
| Export result | Export ID, scoped authorised format, content or bounded stream, filters, limits, observation, coverage and expiry; content available only while authorised. |
| Import status | Scoped import ID, operation reference, accepted/duplicate/refused/uncertain counts, safe validation results and original provenance where permitted. |

## Lifecycle event

Publish committed Logging-owned changes only, using a transactional outbox when reliable delivery is required. A lifecycle event contains schema version, stable event ID, source namespace `logging`, event type, trusted scope, permitted resource or operation reference and revision, transition TimeObservation, qualified outcome, applicable policy reference, optional opaque correlation/causation and a minimal approved payload or reference. The event states the committed Logging fact, not the original business outcome, Audit acceptance or transport success.

| Event family | Meaning |
|---|---|
| Policy | An approved Logging settings revision was activated, rejected or blocked; state the actual recorded disposition. |
| Security | A Logging-owned restriction, integrity or protection incident/outcome was recorded; no raw secret or security evidence payload. |
| Export and import | A qualified archive operation status changed; distinguish ready, completed, refused and uncertain outcomes. |
| Retention, restriction and erasure | A qualified lifecycle operation changed state; confirm disposal only from committed evidence. |
| Destination health | An observed destination health state changed with its freshness, coverage and qualification. |

## Scheduled invocation

A handler receives its registered name, registration identity/revision, trusted execution identity and scope, stable occurrence ID, distinct attempt ID, planned and actual execution TimeObservations, deadline, applicable source revision and optional opaque correlation. Use the provider's compatible public invocation shape; exact types and mapping belong in root CONTRACT.md. A trigger or worker acknowledgement is not permission or evidence of Logging completion.

## Portable archive

An archive contains an archive ID, schema version, originating installation, authorised scope, export TimeObservation, coverage, original record identities, diagnostic data, timestamps, references, policy provenance and permitted delivery and lifecycle history. A manifest binds the contents and identifies the integrity and authenticity protection. Apply approved encryption, trusted signer verification and key handling appropriate to the classification. A disclosure-limited archive must identify omissions; it cannot claim complete reconstruction.

## Owned work and custody state

These are logical data requirements, not mandated physical tables. Store only the information necessary to establish each qualified result, and protect it under [security](security.md).

| Model | Identity and required information | Lifetime and integrity |
|---|---|---|
| Receipt / deduplication evidence | Scoped installation, domain, source and event identity; canonical content identity or safe conflict-detection evidence; receipt/durability state, available record reference, time observations, approved retry disposition | Policy-bounded; identical repeats retrieve known outcomes; conflicting reuse refused. No retained payload beyond lawful need. |
| Delivery work | Scoped record and destination, stable work identity, revision/claim validity, bounded attempt number and deadline, delivery state, approved next eligible action and qualified provider evidence | Persist enough to fence stale workers, recover interrupted work and reconcile uncertainty. Recheck current disclosure before any effect. |
| Lifecycle operation | Scoped operation/request identity, action and target reference, effective expected revision and required approval/policy references, status, time evidence, qualified result/continuation | Idempotent per scoped request; retain permitted operation evidence and conflict detection, not disposed payload. |
| Committed outbox item | Stable scoped event ID, envelope version, source-owned payload or approved reference, commit evidence, applicable policy, qualified custody/checkpoint state | Commit before external claim. Protect against conflicting reuse; retain until proven custody or lawful disposition. Pending local hand-off is a separate volatile state. |
| Relay claim / checkpoint | Registered relay identity and scope, bounded event set, claim request identity, token, validity, checkpoint, qualified custody result | Claims expire without asserting custody; acknowledge idempotently; recover unconfirmed events and reject stale/conflicting claims. |
| Scheduled work | Registered handler/revision, execution identity and scope, occurrence and affected-work identity, attempt ID, deadline, qualified result and permitted evidence | Repeated attempts do not duplicate effects; retain enough for reconciliation and current-authority checks within approved retention. |
| Temporary export/import material | Scoped operation and export/import ID, bounded format/size, authorised purpose, validation/coverage/protection state, expiry and original provenance where applicable | Stage safely; release only after fresh access and mandatory evidence; withdraw and remove expired or prohibited material without resurrecting records. |

## Logical relationships and storage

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

Use owner-controlled PostgreSQL-compatible persistence and separate logical records, not shared cross-artefact schemas. Atomic acceptance/commit, lifecycle changes and committed event publication preserve consistency; never confirm a write or release when its commit is unknown. Concurrency, scope-aware indexes, migrations, backup/restore requirements and resource budgets follow [operational requirements](operational-requirements.md). Apply [security](security.md) to classification, retention, restriction, preservation, erasure, protection and disclosure. Stored original content and provenance are immutable except authorised data-protection transformations and disposal. Derived summaries, authorised projections and transient hand-off or archive staging do not acquire source authority.
