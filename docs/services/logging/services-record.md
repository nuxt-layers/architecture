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

| Responsibility outside Logging | Owner |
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

## 2. Diagnostic lifecycle (LOG-02, LOG-05, LOG-06)

Keep diagnostic submission, storage and delivery outcomes and times distinct.

| Stage | Required behaviour |
|---|---|
| Diagnostic submission | Offer a bounded non-blocking submission path for routine diagnostics. Validate the source-prepared diagnostic and policy references, consume trusted identity assertions from Authentication and enforce access decisions from Authorisation before accepting diagnostics. Defer expensive checks off the business request path; pending submissions are not accepted records. |
| Persistence | Persist permitted records asynchronously in bounded batches with their applied policy, revision and provenance. Commit before confirming durable storage. Report failure or uncertainty; never substitute memory for durable storage. |
| Delivery | Route only to currently permitted destinations. Isolate bounded asynchronous delivery to the local and optional external destinations; one slow or failed destination must not stall persistence or other destinations. Record attempts, acknowledgements, refusals and uncertain writes. |
| Recovery | Automatically reconcile interrupted and abandoned work during initialisation and normal operation. Retry only when safe, using durable request identity and qualified provider evidence. Recover without duplicating committed effects. |
| Retention | Identify eligible records using applicable retention policy. Obtain current preservation authority before disposal. Execute permitted expiry, restriction or erasure and record the outcome. |
| Archive import | Validate an authorised archive against current scope, integrity, disclosure, retention and preservation requirements. Preserve original provenance and record the import separately. |

### Capacity and workload isolation

Apply configurable finite limits to payloads, batch size and age, local diagnostic hand-off capacity, concurrent work, storage, connection use, retries, timeouts and shutdown. Enforce producer and tenant quotas and fair acceptance and processing; use approved source-side filtering and severity priorities without overriding mandatory controls. On saturation, return explicit backpressure or refusal within a bounded time; never block the source, silently discard work or create unbounded retries. Report loss, throttling, backlog age, coverage gaps and degraded or unknown health through an independent, bounded emergency health path. Logging and its dependencies must not recursively submit diagnostics arising from failure of the same diagnostic processing chain; propagate a recursion guard across participating interfaces and suppress recursive submission without concealing degraded health.

Use bounded database batches, scope-aware indexes and partitioning where justified by volume and retention. Reserve processing and database capacity for diagnostic submission independently of queries, summaries, archive operations, retention and destination delivery. Bound query cost, page sizes and execution time; process large exports and imports asynchronously without starving interactive access or persistence.

Support horizontal scaling with scoped uniqueness, idempotency, exclusive work claims and atomic revision-checked state transitions. Fence stale workers; prevent competing delivery attempts for the same record and destination, and conflicting restriction, preservation, retention and erasure operations. Revalidate current preservation authority at disposal; coordinate concurrent changes or block disposal where a safe decision cannot be established. Reconcile uncertain external effects before retry. Preserve committed records and lifecycle state across restart; handle reordered events without promising exactly-once distributed delivery.

## 3. Public interfaces (LOG-04, LOG-08)

Provide one typed, framework-independent service contract for trusted server consumers, with transport-independent diagnostic semantics, scope, permissions and outcomes.

| Consumer location | Preferred interface |
|---|---|
| Co-located artefacts | Direct typed service invocation through the supplied public service; no internal HTTP round trip |
| Distributed artefacts | Optional Message Queue diagnostic submission through its public contract for committed source-owned outbox messages; authenticated HTTP for remote calls requiring request/response |
| Browser GUI and authorised external consumers | Protected HTTP API |

The composition root selects a conforming transport adapter without changes to source diagnostic logic. All transports converge on the same diagnostic submission and policy rules. The default co-located deployment requires no message broker, remote Logging service or HTTP listener for diagnostic submission.

### Diagnostic input (DiagnosticInput)

Required unless marked optional.

| Field | Type | Contents |
|---|---|---|
| version | integer | Envelope version, initially 1 |
| eventId | opaque ID | Source-generated event identity for safe resubmission |
| code | code | Stable source-owned diagnostic code |
| severity | enum | debug, info, warn, error, fatal |
| occurrenceTime | UTC timestamp | Time of the source event |
| occurrenceTimeEvidence | TimeEvidence (optional) | Source-supplied quality and provenance; not an assertion of Logging-observed time |
| context | object | Required operation code; optional process and execution IDs |
| references | ResourceReference[] (optional) | Associated resources |
| correlationId | opaque ID (optional) | Links related diagnostics across sources |
| category | code | Approved technical category |
| classification | code | Approved data classification |
| purpose | code | Approved processing purpose |
| retention | PolicyReference + UTC expiry | Retention policy and requested expiry |
| disclosure | PolicyReference + destination ID[] | Disclosure policy and permitted destinations |
| preservation | PolicyReference | Applicable preservation policy |
| attributes | map of number or boolean (optional) | Approved diagnostic fields |

A ResourceReference contains ownerArtefact, resourceType, resourceId and relation (subject, related or cause). These are opaque public identifiers, not embedded business data or access grants. Validate their scope and disclosure through the applicable source policy. Reject unverified or disallowed references.

A PolicyReference contains a policy ID and revision. All codes, IDs, lists, maps, dates and numeric values have documented finite limits and validation rules. Reject unknown fields, non-finite numbers, invalid timestamps and unapproved attribute keys.

The producer prepares minimised data and selects approved policies before diagnostic submission. Logging verifies these against trusted producer context and applicable policy. Missing, conflicting or unverified required policy prevents diagnostic acceptance. Metadata cannot widen approved permissions, destinations or retention.

### Timestamp quality and provenance

A `TimeEvidence` value contains a quality (`verified`, `degraded` or `unknown`), provenance kind (contributing source, trusted host time source or external provider), opaque source reference when known, and optional permitted qualification evidence reference. A `TimeObservation` contains a canonical UTC instant when available and its TimeEvidence; if no instant is available, quality is unknown and the absence is explicit. Quality describes the particular reading, not the record as a whole. A verified source timestamp requires evidence of source trust, not merely successful Clock validation. Do not store credentials, private provider responses or sensitive infrastructure identifiers in provenance.

Associate each Logging-owned observation with its own time evidence at the point it is obtained: receipt, acceptance, commit, delivery attempt, acknowledgement, lifecycle transition, operation start and completion, import, export and query/health observation. Preserve original source and imported timestamp evidence separately from new observations. Provider-reported event time is distinct from the time Logging observes the provider response. Unknown evidence does not invalidate a syntactically valid occurrence timestamp, but cannot support effects requiring verified time. A required lifecycle instant must be established before confirming a transition that depends on it. Use a missing observation only for qualified pending, unavailable or incomplete results, not as a fabricated committed timestamp. Expose permitted quality and provenance in queries and archives, including explicit omissions. Maintain existing published timestamp representations through compatible extensions where applicable.

### Stored diagnostic record (LoggingRecord)

Logging creates the record from the validated input and trusted context. Original diagnostic content and provenance are immutable after acceptance except for authorised data-protection transformations and disposal. Protect against unauthorised alteration with authenticated integrity protection and verify integrity before use; restrict suspect records and report discrepancies. Record lifecycle transitions separately, retaining only lawful evidence of transformations and disposal.

| Field | Type | Authority and contents |
|---|---|---|
| id | opaque ID | Logging-generated record identity |
| recordVersion | integer | Logging record schema version, initially 1 |
| diagnostic | DiagnosticInput | Validated source event, context, associations and submitted policies |
| origin | object | Verified artefact ID, producer principal ID and principal kind |
| scope | object | Trusted installation and security domain; tenant and owning group IDs where applicable |
| receiptTime | TimeObservation | Logging receipt time and its individual quality/provenance |
| acceptanceTime | TimeObservation | Logging diagnostic acceptance time and its individual quality/provenance |
| appliedPolicy | object | Verified policy references, effective purpose, classification, destinations and expiry at diagnostic submission |
| persistence | object | Stored state and commit TimeObservation |
| delivery | DeliveryAttempt[] | Destination-specific attempts and outcomes |
| lifecycle | object | active, restricted, expired or erased; effective state TimeObservation, current applicable policy references and preservation outcome |
| lifecycleEvents | opaque ID[] and bounded permitted event projections | References to committed Logging lifecycle facts and safe chronological state-change summaries with TimeObservation, outcome and coverage |
| importProvenance | object (optional) | Archive ID, original installation and record ID, import operation ID, importing principal, import TimeObservation and integrity verification result |

DeliveryAttempt contains destinationId, attempt number, attempt TimeObservation, outcome (pending, delivered, refused, exhausted or uncertain), optional acknowledgement TimeObservation and safe provider evidence reference. Preserve any separately supplied provider-reported instant and its provenance without treating it as Logging-observed time. Retain bounded history and explicit coverage. Record visibility and policy apply to these projections too.

A durable record has a committed persistence state; an unconfirmed write is not returned as a stored record. Expiry and erasure remove the diagnostic payload and associations as required. Retain only independently permitted lifecycle evidence and minimal deduplication markers. No credential, authentication token or private provider response enters a record.

### Common API values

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

Cursors bind to the authorised scope and filters. IDs and request IDs are scoped and opaque. Repeat the same event or command ID with the same content to obtain its known outcome; reject conflicting reuse. Pending means bounded hand-off, not diagnostic acceptance or durable storage; accepted means the diagnostic has passed validation and satisfies applicable requirements, with durability confirmed only by commit. Volatile pending work may be lost on interruption; expose this limitation and account for detectable losses and unknown coverage. Uncertain writes remain uncertain until qualified reconciliation. Provide a bounded submission mode and an explicit durable-confirmation mode for callers requiring it; routine business paths use the former and do not wait for remote acknowledgement.

### Primary typed service and transport mapping

Expose a framework-independent TypeScript `LoggingService` through composition. Logging supplies a caller-bound service or trusted per-call context binding; source artefacts receive the interface, not the implementation. Bind producer identity to verified server context, never caller-supplied diagnostic fields. Bind changing user and resource scope per invocation; a shared service instance must not capture another caller's authority.

`submit(input: DiagnosticInput): Receipt` is synchronous and performs bounded local hand-off only, including when the selected adapter uses remote transport. It neither waits for network, policy resolution or persistence nor claims acceptance before validation. Reject invalid local input or unavailable capacity safely; qualify pending work by the selected hand-off guarantee. Logging owns bounded local diagnostic hand-off and its shutdown. Message Queue owns message transport retry and recovery when used; Logging's thin integration maps qualified provider outcomes without implementing transport mechanisms.

`submitDurable(input: DiagnosticInput): Promise<Receipt>` waits for a qualified durable outcome within the documented deadline, never destination delivery. All other operations return promises of their declared outputs (export content may be a bounded stream). Expected failures have typed safe outcomes; provider exceptions do not escape into routine diagnostic callers.

The table defines the typed operation names, ordered inputs, outputs, permissions and optional HTTP mapping. Scope and command inputs use the shared types above; the root `CONTRACT.md` defines exact exported signatures, context binding, supporting types, deadlines and error codes. HTTP paths are relative to `/api/logging`. `getAccess` is presentation-only; other operations are headless.

| Typed operation | HTTP method and path | Permission | Input → Output |
|---|---|---|---|
| submit | POST /records (handoff) | logging.submit | DiagnosticInput → Receipt |
| submitDurable | POST /records (durable) | logging.submit | DiagnosticInput → Receipt with committed durability or qualified non-commit outcome |
| getReceipt | GET /receipts/:eventId | logging.submit (own submissions) | Scope, event ID → permitted Receipt or safe unknown outcome |
| queryRecords | GET /records | logging.read | RecordQuery → Page of permitted LoggingRecord projections |
| getRecord | GET /records/:id | logging.read | Scope, record ID → permitted LoggingRecord projection or safe refusal |
| getSummary | GET /summary | logging.read | Scope and bounded filters → diagnostic counts, severity distribution, coverage |
| getHealth | GET /health | logging.health.read | Scope, bounded observation range → Health |
| getSinks | GET /sinks | logging.delivery.read | Scope, bounded page size/cursor → bounded page of destination status |
| queryDelivery | GET /delivery | logging.delivery.read | RecordQuery, optional destination filter → Page of record IDs and delivery projections |
| getPolicy | GET /policy | logging.policy.read | Scope → Policy |
| updatePolicy | PUT /policy | logging.policy.change | Command, approved policy change and expected revision → Operation |
| retryDelivery | POST /delivery/retry | logging.delivery.retry | Command, record and destination IDs → Operation |
| reconcileDelivery | POST /delivery/reconcile | logging.delivery.reconcile | Command, record and destination IDs → Operation |
| exportRecords | POST /exports | logging.export | Command, RecordQuery, format (CSV/JSON/archive), purpose → Operation |
| getExport | GET /exports/:id | logging.export | Scope, export ID → authorised export content and coverage |
| importArchive | POST /imports | logging.import | Command, bounded archive stream, purpose → Operation with import ID |
| getImport | GET /imports/:id | logging.import.read | Scope, import ID → authorised import status, counts and safe validation results |
| runRetention | POST /retention/run | logging.retention.run | Command, bounded batch size and optional cursor → Operation |
| restrictRecord | POST /records/:id/restrict | logging.restrict | Command, record ID → Operation |
| eraseRecord | POST /records/:id/erase | logging.erase | Command, record ID → Operation |
| applyProviderRights | POST /records/:id/provider-rights | logging.provider.rights | Command, record and destination IDs, restriction/erasure/recovery action → Operation |
| queryOperations | GET /operations | logging.operations.read | OperationQuery → Page of permitted Operation projections |
| getOperation | GET /operations/:id | logging.operations.read | Scope, operation ID → Operation |
| getSources | GET /sources | Applicable declared operation permission for the requested purpose | Requested scope, declared discovery purpose, bounded page size/cursor → Page of sources permitted for that operation |
| getAccess | GET /access | logging.presentation.read | Requested workspace scope → IAM-qualified screen, action and field visibility, applicable assurance requirements and observation time |

Diagnostic receipt lookup is limited to the verified originating producer within its authorised scope. It does not grant diagnostic read access. Resolve receipt identity by installation, scope, source and event ID. Retain bounded, policy-governed receipt status and deduplication evidence; an expired or lost pending receipt returns a qualified unknown outcome, not proof of rejection or permission to create a new event identity. Retry with the original event ID. HTTP diagnostic submission explicitly selects handoff (default) or durable mode; HTTP authentication and network latency are outside the local synchronous hand-off guarantee.

Export operations return an export ID when ready. A scoped, time-limited export retrieval requires a fresh export decision, disclosure and preservation checks; expired or withdrawn exports are unavailable. Export storage follows the applicable retention and protection rules.

Queries use stable pagination and return only authorised fields, counts and references. For cross-source queries, obtain applicable scoped decisions from Authorisation before accessing records or computing aggregates. Source discovery requires the grant for its declared purpose (for example logging.read, logging.health.read or logging.delivery.read), with Authorisation deciding source visibility for that purpose. Filter before pagination; do not expose a source, count, diagnostic or broader permission merely because discovery is permitted. Record queries use documented deterministic ordering with stable tie-breakers; supported sort options must be bounded and bind to the cursor. Lifecycle history is a bounded authorised record projection. Operation history and status require both the operation-read grant and authority over the underlying operation or its permitted result; filter before pagination and disclosure. Commands return completed, pending, refused, blocked, unavailable or uncertain outcomes as appropriate. Provider completion requires evidence. Define stable, versioned, transport-independent typed error codes and retry dispositions for invalid input, permanent refusal, throttling, temporary unavailability, conflicts, integrity failure and uncertain outcomes. Preserve their meaning across adapters and supported versions; include bounded retry guidance where safe. Missing and inaccessible resources must not reveal confidential existence.

HTTP uses 200 for successful reads and completed commands, 202 for accepted or pending work, 400 for invalid input, 401 for missing authentication, 403 for denied scope/action, 404 for unavailable resources where existence is protected, 409 for conflicts or blocked commands, 429 for throttling and 503 for unavailable dependencies. Return uncertain outcomes explicitly; never map them to confirmed success.

The host may disable the HTTP API and separately enable remote service diagnostic submission (off by default). Remote HTTP requires verified producer identity and scope, including trustworthy delegated context where applicable. Browser sessions cannot assert producer identity; any browser diagnostic submission uses a protected, rate-limited host producer.

### Clock consumption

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

### Error definitions and normalisation

Logging owns its error meanings, observed operational outcomes and recovery decisions. Consume the public contract of [Error Normalisation](../../libraries/error-normalisation/stateless-library-record.md) (`@nuxt-layers/error-normalisation`) for pure classification, validation and sanitised public and technical error projections. Do not implement a competing normaliser or let normalisation determine commitment, access, retry or recovery.

The initial Logging error catalogue uses source namespace `logging` and definition version 1. Each definition has a stable code, category, meaning, applicable diagnostic severity, stable localisable message key, advisory retry characteristic and approved disclosure profile. The implementation publishes the authoritative versioned definitions and their mappings through its public contract; derive validation and documentation from those definitions. Severity and observed outcome must reflect the actual operation context, not an invented outcome. The following minimum codes define their conceptual meanings and default retry advice.

| Logging error family | Code | Normalised category | Meaning | Retry advice |
|---|---|---|---|---|
| Validation | `INVALID_DIAGNOSTIC` | `invalid` | Diagnostic fails its declared schema or bounds. | no |
| Validation | `UNSUPPORTED_VERSION` | `invalid` | Input or interface version is unsupported. | no |
| Validation | `INVALID_REFERENCE` | `invalid` | Resource association cannot be validated or permitted. | no |
| Access | `ACCESS_DENIED` | `forbidden` | Required access decision is negative. | no |
| Access | `AUTHORITY_UNAVAILABLE` | `unavailable` | Required trusted decision or assertion is unavailable. | conditional |
| Configuration | `INVALID_CONFIGURATION` | `invalid` | Proposed settings fail validation. | no |
| Configuration | `CONFIGURATION_CONFLICT` | `conflict` | Expected configuration revision differs from current revision. | conditional |
| Configuration | `POLICY_UNAVAILABLE` | `unavailable` | Required applicable policy cannot be resolved. | conditional |
| Capacity | `RATE_LIMIT_EXCEEDED` | `throttled` | Applicable submission or operation rate limit reached. | conditional |
| Capacity | `CAPACITY_EXCEEDED` | `throttled` | Bounded processing or storage capacity is unavailable. | conditional |
| Persistence | `PERSISTENCE_UNAVAILABLE` | `unavailable` | Required persistence provider is unavailable. | conditional |
| Persistence | `PERSISTENCE_FAILED` | `internal` | Persistence failure is established; no successful commit is asserted. | conditional |
| Persistence | `PERSISTENCE_UNCERTAIN` | `unavailable` | Commit outcome cannot be established. | unknown |
| Delivery | `DESTINATION_UNAVAILABLE` | `unavailable` | Configured diagnostic destination is unavailable. | conditional |
| Delivery | `DELIVERY_REFUSED` | `forbidden` | Destination or applicable policy refuses delivery. | no |
| Delivery | `DELIVERY_EXHAUSTED` | `unavailable` | Approved delivery retry budget is exhausted. | conditional |
| Delivery | `DELIVERY_UNCERTAIN` | `unavailable` | Destination effect cannot be established. | unknown |
| Integrity | `INTEGRITY_FAILED` | `internal` | Required integrity or authenticity verification fails. | no |
| Integrity | `PROTECTION_UNAVAILABLE` | `unavailable` | Required cryptographic protection cannot be established. | conditional |
| Lifecycle | `PRESERVATION_REQUIRED` | `conflict` | Applicable preservation constraint prevents disposal. | no |
| Lifecycle | `RETENTION_BLOCKED` | `conflict` | Required retention or disposal conditions are not satisfied. | conditional |
| Lifecycle | `LIFECYCLE_CONFLICT` | `conflict` | Concurrent or incompatible lifecycle change prevents the requested effect. | conditional |
| Archive | `INVALID_ARCHIVE` | `invalid` | Archive fails structural, safety or validation requirements. | no |
| Archive | `ARCHIVE_INCOMPATIBLE` | `invalid` | Archive format or version is unsupported. | no |
| Archive | `ARCHIVE_CONFLICT` | `conflict` | Archive contains conflicting record identities or provenance. | no |
| Recovery | `RECOVERY_REQUIRED` | `conflict` | An unresolved effect requires reconciliation before further action. | conditional |
| Recovery | `RECOVERY_FAILED` | `internal` | Diagnostic processing recovery failed; preserve the established or uncertain outcome. | unknown |
| General | `OPERATION_UNSUPPORTED` | `invalid` | Operation is unsupported by the selected interface or mode. | no |
| General | `INTERNAL_ERROR` | `internal` | Unexpected internal failure without safe specific classification. | unknown |

Retry advice uses Error Normalisation's vocabulary (`yes`, `no`, `conditional`, `unknown`). Conditional advice requires the applicable current policy, authority, idempotency and provider evidence; unknown does not permit blind retry. Reconcile uncertain effects before retry. A failed, refused or timed-out call does not itself establish non-commit. Retain the actual observed outcome separately from the error code and retry advice.

Supply the explicitly selected input code, immutable source-owned catalogue (schema version, source and mapping revision), known outcome facts and separate public/diagnostic disclosure choices to Error Normalisation. Do not supply raw errors for interpretation; Logging's provider integrations select codes using approved mappings. Logging error families are explanatory groupings, not additional normalised categories. Use only the library's published categories and optional severity vocabulary (info, warning, error, critical), distinct from diagnostic record severity. Approve message parameters, field/correction references, correlation and cause independently as required by the library; correlation and cause never enter the public view. Preserve another artefact's original source namespace and code where safely disclosed; do not redefine its error catalogue. Use a Logging-owned code only for Logging's own qualified outcome, with a permitted cause reference where appropriate. Public and technical projections must remain distinct; never expose raw provider text, credentials, stack traces or protected resource existence by default. Map missing or inaccessible resources to indistinguishable safe public outcomes where required. Expected diagnostic statuses and successful acknowledgements are not themselves errors.

Use the library's standard error formatting when producing HTTP Problem Details; Logging selects the HTTP status and safe response facts, and its HTTP adapter sends the result. Normalisation is bounded and deterministic. If normalisation fails or input is unrecognised, return a bounded safe unclassified result without recursive normalisation or diagnostic submission. Routine submission must not wait for external services. Error Normalisation neither calls Logging nor owns any Logging state. Preserve error meanings, message keys, disclosure and qualified retry semantics across supported versions and transport mappings.

### Optional Message Queue integration

Logging may consume [Message Queue](../message-queue/services-record.md) through its public contract for asynchronous diagnostic submission in distributed deployments. The Message Queue contract accepts committed source-owned outbox messages. Where this mode is selected, Logging supplies a bounded producer-side diagnostic outbox through its own public integration. After synchronous local hand-off, Logging commits the source-owned diagnostic envelope and recoverable hand-off checkpoint asynchronously to its own scoped durable store; Message Queue consumes committed items through public claim/acknowledgement ports. Logging retains the item until qualified durable transport custody is established, subject to current policy and lawful disposal. Preserve verified producer context, scope, envelope version and original event identity. Protect outbox contents under the same applicable disclosure, retention and cryptographic constraints. Pending volatile hand-off may be lost before outbox commit; an outbox commit or transport custody receipt does not establish destination Logging acceptance or durable diagnostic storage. Report bounded capacity, loss and uncertain outcomes. No producer-written outbox, source business transaction, database wait or network wait is required for routine diagnostic submission. Provision the required durable resources only for the configured queue mode.

Message Queue owns transport custody, routing, acknowledgement, redelivery, retry, quarantine and transport recovery. Logging owns diagnostic validation, acceptance, persistence, deduplication, diagnostic processing recovery and receipt generation. Consume identity assertions from Authentication and enforce decisions supplied by Authorisation through their public contracts. A transport acknowledgement is not a Logging diagnostic receipt. Return the qualified durable diagnostic outcome or terminal disposition required by the Message Queue consumer contract; Message Queue manages the transport acknowledgement and subsequent disposition.

Logging owns its source-side diagnostic outbox, checkpoint and thin public-contract integration, not another queue implementation. Message Queue and other dependencies on the active diagnostic processing path must have a configured direct or HTTP diagnostic submission path that does not depend on the failing provider. Cryptographic returns safe typed outcomes without depending on Logging; no recursive diagnostic path or mandatory mutual initialisation. Diagnostic producers remain independent of transport selection. Receipt retrieval, durable confirmation, queries and administration use a conforming authorised request/response interface; declare operations unsupported by asynchronous diagnostic submission explicitly.

### Lifecycle events and public relay

Publish committed Logging-owned changes only, using a transactional outbox when reliable delivery is required. A lifecycle event contains schema version, stable event ID, source namespace `logging`, event type, trusted scope, permitted resource or operation reference and revision, transition TimeObservation, qualified outcome, applicable policy reference, optional opaque correlation/causation and a minimal approved payload or reference. The event states the committed Logging fact, not the original business outcome, Audit acceptance or transport success.

| Event family | Meaning |
|---|---|
| Policy | An approved Logging settings revision was activated, rejected or blocked; state the actual recorded disposition. |
| Security | A Logging-owned restriction, integrity or protection incident/outcome was recorded; no raw secret or security evidence payload. |
| Export and import | A qualified archive operation status changed; distinguish ready, completed, refused and uncertain outcomes. |
| Retention, restriction and erasure | A qualified lifecycle operation changed state; confirm disposal only from committed evidence. |
| Destination health | An observed destination health state changed with its freshness, coverage and qualification. |

The following headless relay operations describe the logical public contract. Use the compatible Message Queue claim/acknowledgement contract where composed; exact signatures and supported versions belong in root CONTRACT.md.

| Operation | Permission | Input | Output and meaning |
|---|---|---|---|
| Claim committed events | logging.events.relay | Authorised scope, registered relay identity, bounded batch limit, recoverable checkpoint and claim request ID | Bounded committed event envelopes, scoped claim token, checkpoint, claim validity and qualified coverage/status; a claim is not custody transfer. |
| Acknowledge event custody | logging.events.relay | Scope, relay identity, claim token, event IDs, qualified durable custody evidence and request ID | Per-event confirmed, refused or uncertain checkpoint outcome; release only items with proven custody under the applicable contract. |
| Reconcile relay claim | logging.events.relay | Scope, relay identity, event or claim reference and permitted custody evidence | Qualified known or uncertain custody/checkpoint state and safe next action; no duplicate confirmed effects. |

Bind claims and checkpoints to authorised scope and consumer identity. Validate current access and disclosure before claim and acknowledgement; preserve recoverability of unconfirmed items. Repeated acknowledgements are idempotent, conflicting or stale tokens are refused, and unknown custody remains unknown pending reconciliation. Message Queue owns transport custody, attempts and redelivery; Logging owns only its committed facts and source-side checkpoints. Neither relay nor transport accesses private stores.

### Scheduled operations

Logging exposes named task handlers through the documented ADR-0012 scheduled-work port (`tasks`), with approved recurrence and scope configured through the responsible authority. Scheduler or a conforming execution provider determines due time and dispatches registered handlers. Logging owns execution eligibility, effects, idempotency and qualified results, not a separate scheduling service.

A handler receives its registered name, registration identity/revision, trusted execution identity and scope, stable occurrence ID, distinct attempt ID, planned and actual execution TimeObservations, deadline, applicable source revision and optional opaque correlation. Use the provider's compatible public invocation shape; exact types and mapping belong in root CONTRACT.md. A trigger or worker acknowledgement is not permission or evidence of Logging completion.

| Handler purpose | Required permission | Bounded input and result |
|---|---|---|
| Retention processing | logging.retention.run | Approved scope and batch/cursor limits; return qualified Operation, counts and continuation where permitted. |
| Delivery retry and reconciliation | logging.delivery.retry or logging.delivery.reconcile, respectively | Approved destination/record scope and batch limits; return per-work qualified outcomes and remaining work, preserving uncertainty until reconciled. |
| Diagnostic processing recovery | logging.recovery.run | Approved scope and batch limits; return recovered, pending, refused or uncertain work counts and continuation. Revalidate original operation authority before protected effects. |
| Temporary archive cleanup | logging.retention.run | Approved scope, expiry and batch limits; return qualified disposal outcomes and continuation, subject to current preservation constraints. |
| Cryptographic rotation and migration | logging.protection.rotate | Approved scope, protection profile, key references, revision and batch limits; return qualified migration outcomes, remaining work and evidence references. Key custody and approval remain with their owners. |

Declare the two task-specific permissions in Authorisation; they do not grant general diagnostic access, arbitrary key operations or authority to bypass the underlying operation's requirements. Handler results use Operation semantics and safe error codes, with source-owned evidence and applicable TimeObservations. Derive stable work identity from the scoped registration, occurrence and affected work; repeated attempts must not duplicate effects. Enforce current permissions, policy, preservation, approval and delegation at execution, respect bounded deadlines and return qualified pending or uncertain results rather than claiming success. Startup recovery and bounded local processing retain their existing semantics; scheduled processing requires a conforming execution provider. No scheduler reads private stores.

### Export and archive import

Provide native CSV and JSON exports and a versioned, portable diagnostic archive without Reporting. Require separate export authority, approved purpose, field-level disclosure, applicable holds and risk-appropriate durable Audit accountability before release. Include scope, filters, limits, provenance, freshness and snapshot consistency. Refuse oversized requests or mark partial results. Prevent CSV formula injection.

An archive contains an archive ID, schema version, originating installation, authorised scope, export TimeObservation, coverage, original record identities, diagnostic data, timestamps, references, policy provenance and permitted delivery and lifecycle history. A manifest binds the contents and identifies the integrity and authenticity protection. Apply approved encryption, trusted signer verification and key handling appropriate to the classification. A disclosure-limited archive must identify omissions; it cannot claim complete reconstruction.

Import only the supported archive format, not analytical CSV or arbitrary JSON. Consume the trusted caller assertion from Authentication and enforce the import decision from Authorisation; verify archive origin, signature, integrity, schema, limits and permitted destination scope before committing records. Stage and validate bounded data without executing archive content or following embedded links. Enforce compressed and expanded size, entry count, nesting depth and processing limits; reject path traversal, unsafe entry types and resource-exhaustion attempts. Reject corrupt or untrusted archives before committing affected records. Do not silently remap identities, tenants or groups between installations; any mapping requires verified authority. Apply current retention, disclosure, restriction, erasure and preservation decisions, including changes since export. Refuse or hold records when those decisions cannot be verified. Never resurrect erased records or reset retention through import.

Preserve original identities and provenance, record the importing principal and operation separately, distinguish imported records in queries, and deduplicate by original installation, record identity and source event identity. Refuse conflicting duplicates. Imports are not live diagnostic submission and must not trigger ordinary destination delivery. Record qualified outcomes, including partial or refused imports, and independently accountable import evidence. Delete temporary archive material under approved retention and protection rules.

Imported diagnostics may support authorised reporting and Audit assessment through public queries and exports. They do not become independent Audit evidence or prove original business outcomes. Operational database backup and restoration remain Infrastructure responsibilities.

## 4. Roles, permissions and data protection

Apply the [Security](../../standards/security-standard.md), [Privacy](../../standards/privacy-standard.md) and [Identity and Access](../../standards/identity-and-access-standard.md) standards.

### Roles and permissions

Logging declares the action permissions in the interface, relay and scheduled-operation tables to Authorisation's permission catalogue and enforces the decisions it receives. Identity owns principal registration and standing; Authentication verifies caller and producer identity; Authorisation owns permission policy, roles, grants and access decisions. Logging does not implement authentication, role management, permission evaluation or independent access decisions. Installation alone grants no permission.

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
| Scheduled execution service | Applicable task-specific grants in the Scheduled operations table, limited to its registered scope and work |

These profiles guide IAM role composition; they are not Logging-owned roles or automatic bundles. A service principal needs no human session or GUI permission. Scheduled and background operations use least-privilege execution identities or qualified delegated authority, never an implicit administrator identity. Bind delegation to the original principal, permitted purpose, scope and validity period; execution identities must not widen delegated authority. Event relay and other public headless tasks require the corresponding scoped action grant.

At each diagnostic submission, query, command and protected page, request Authorisation for the trusted actor, action, resource and context. Proceed only on explicit permission. Check the requested scope before lookup; resolve resource metadata within that scope and obtain the resource decision before disclosure or change. Revalidate current authority and delegation before protected effects, including retries and recovery after restart. IAM decisions and policy resolutions may use bounded, scope- and revision-aware caches only under the owning provider's freshness and revocation guarantees; missing, stale or uncertain authority fails closed. Resolve receipt and operation status, export retrieval and source discovery against their underlying scope. Protected writes need applicable assurance and independent approval; no read grant implies mutation or export.

Apply [ADR-0017](../../decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md): explicit descendant read grants only; no upward or sibling access by implication. Independent roles in other tenants require separate decisions. Preserve installation, infrastructure, tenant and group isolation. Infrastructure logs require explicit operator authority.

### Data protection

- Never log credentials, secrets, session tokens, private keys or payment instruments. Exclude raw requests, responses, documents, free text, private policy data and personal identifiers by default.
- Allow personal data only where necessary, lawful and expressly governed. Numeric and boolean attributes must not encode forbidden data.
- Validate source-prepared diagnostics against Logging's schema and allowlists. Apply contract-defined sanitisation, safe encoding, anti-forgery controls, payload and rate limits. Reject unsafe input; treat failed redaction as a restricted incident.
- Retain the diagnostic submission policy references, revisions and provenance. Apply subsequent authoritative policy changes and current preservation decisions, including legal holds, data-region constraints and backup expiry. Block disposal if preservation authority is unknown. Distinguish local deletion or restriction from confirmed provider action.
- Apply [Security Standard §8](../../standards/security-standard.md#8-secrets-and-cryptography) and the cryptographic agility principles in [ADR-0020](../../decisions/ADR-0020-cryptographic-agility-and-long-term-security.md). Use the public contract of [Cryptographic](../../libraries/cryptographic/stateless-library-record.md) (`@nuxt-layers/cryptographic`) for application-level encryption, integrity, signatures and key-envelope operations. Protect confidential diagnostics, staging, exports, backups and remote transport in transit and at rest according to classification. Use reviewed authenticated encryption (AES-256-GCM initial profile), safe nonce management, envelope encryption and scoped keys. Adopt standardised lattice-based post-quantum protection from initial release: ML-KEM (FIPS 203) for applicable key establishment or recipient key encapsulation and ML-DSA (FIPS 204) for archive authenticity and applicable long-lived signatures; use reviewed hybrid profiles where appropriate. Do not invent protocols, silently downgrade or claim post-quantum protection for unsupported transports. Block operations requiring unavailable mandatory protection. Perform cryptographic processing outside routine business request paths.
- Logging owns protection purpose, key references and data lifecycle; trusted key providers own key custody and cryptographic key operations within their declared boundary. Version algorithms, envelopes and key identifiers. Support controlled rotation, rewrapping or re-encryption, historical verification, revocation and compromise recovery without exposing key material. Preserve authorised historical readability and legal holds; retire keys only when permitted and recovery dependencies are resolved. Do not retain data or keys beyond lawful requirements.
- Settings must not weaken mandatory security or legal rules ([ADR-0018](../../decisions/ADR-0018-policy-governance-and-commercial-entitlements.md)).

## 5. Dependencies and composition

Declare dependencies by operating mode under [ADR-0012](../../decisions/ADR-0012-trivial-composition.md). Mandatory contracts may be fulfilled by conforming host-supplied providers; they do not imply direct package imports. Conditional contracts are mandatory for the affected operation or enabled feature. In the conceptual descriptor, optional means the core can operate without that provider; it does not waive mandatory policy, evidence, protection or presentation requirements for affected operations. Host applications with presentation must compose Theme Manager under ADR-0009.

| Dependency or authority | Required public contract and purpose | Applicability | Unavailable behaviour |
|---|---|---|---|
| Identity | Verified principal, producer registration and scope standing | Mandatory | Refuse diagnostic acceptance and protected access |
| Authentication | Trusted caller and producer assertions | Mandatory | Refuse unauthenticated operations |
| Authorisation | Scoped access decisions and current delegation | Mandatory | Fail closed |
| Clock | Current time, temporal validation, arithmetic/comparison and formatting/conversion; see Clock consumption in Section 3 | Mandatory for core temporal operations; formatting applies to presentation and interchange | Report unavailable or degraded time-source quality; refuse effects requiring verified time or missing required timestamps |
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
| Help | Public contextual help presentation for Logging-owned help references | Optional presentation integration | Omit unavailable help affordances; all Logging operations and screens remain usable |

PostgreSQL is the initial operational backend. Support single-process deployment with its supplied pool and bounded local destination, and independently scalable replicas and workers through conforming providers. Infrastructure replacement within published compatibility boundaries must not change producer logic or diagnostic semantics. No distributed infrastructure is required for the minimum deployment.

Reporting, Search and authorised Audit consumers use Logging's public queries, exports or qualified events; they are not core dependencies. Producers own diagnostic codes and coverage. Where an error requires normalisation, the source consumes Error Normalisation's public contract for classification and safe projection; Logging validates the submitted diagnostic against its own schema and data-handling requirements, not a competing error-normalisation implementation. Error Normalisation does not call Logging. Consume Clock for the temporal requirements in Section 3 without duplicating its functionality. Scheduler or a conforming host execution provider owns due-time scheduling; Logging owns task handlers and bounded internal processing loops, not a general scheduling service. Workflow or a conforming approval authority supplies approval outcomes; Logging enforces them, not an independent approval engine. Privacy and Legal Compliance supply applicable constraints; Logging verifies and enforces them, never determines lawful policy. Cryptographic implements the required protection mechanisms and returns safe typed failures; Logging supplies its protection requirements and consumes the library without duplicating its implementation. Logging owns its direct Cryptographic integration and thin reusable integrations with other providers' public contracts; it does not reproduce their functionality.

### Configuration model

Logging owns its versioned configuration schemas, defaults, validation, compatibility and application. The following settings have explicit scopes and authorities; narrower overrides are permitted only by approved policy.

| Area | Configurable properties | Scope | Authority |
|---|---|---|---|
| Diagnostic submission | Enabled sources and categories, severity thresholds, payload and rate limits, quotas and acceptance priorities | Installation, tenant, source | Approved operational policy |
| Persistence | Storage capacity and thresholds, batch size, flush interval and connection budget | Installation, deployment | Infrastructure capacity and approved operational policy |
| Delivery | Enabled destinations, destination selection, concurrency, retry policy, timeouts and circuit-breaking thresholds | Installation, tenant, source, destination | Approved operational and disclosure policy |
| Retention | Approved policy references, periods, processing frequency and batch limits | Installation, tenant, classification, category | Privacy and Legal Compliance constraints; approved operational policy |
| Archive | Permitted formats, import/export limits, protection profiles and temporary storage expiry | Installation, tenant, classification | Approved disclosure, retention and security policy |
| Presentation | Enablement, route placement, navigation, localisation and wording overrides | Host application | Host presentation policy; IAM controls access |
| Operations | Worker allocation, diagnostic processing recovery intervals, health thresholds, local diagnostic hand-off and configured outbox budgets, shutdown limits | Installation, deployment | Infrastructure capacity and approved operational policy |
| Cryptographic protection | Approved profiles, scoped key-provider references, rotation intervals and migration requirements | Installation, security domain, tenant, classification | Security policy, trusted key authority and Cryptographic-supported profiles |

Configuration owns approved values, revisions and distribution when composed; otherwise the host supplies approved values through the same contract. Logging's policy operation submits change requests to the responsible authority and applies approved effective revisions; it does not maintain a competing configuration registry, approval workflow or policy authority. Authorisation determines permission to view or change settings; Logging enforces its decisions. Infrastructure supplies resources and connections; the host owns composition and presentation choices.

Validate candidate revisions, scope, compatibility, dependencies and effective override precedence before activation. Apply approved changes atomically within their scope; distinguish dynamic changes from those requiring restart or migration. Retain the last valid revision only while still authorised, current and safe. Reject invalid updates without disrupting unaffected operations; missing or invalid mandatory settings block affected operations. No default or override may weaken mandatory security, privacy, disclosure or preservation requirements. Report effective revision, activation status and safe failure reasons.

### Host configuration and initialisation

1. Install `@nuxt-layers/logging`.
2. Declare Logging in the host configuration, including API and optional GUI enablement.
3. Supply the required connections, trusted providers and approved configuration values.
4. Initialise Logging through one documented public composition call.
5. Consume Logging through its public interfaces.

Logging validates configuration and dependency readiness, constructs its services and stores, manages schema migrations and recovery, registers its public task handlers and shuts down its own services. The host binds infrastructure and execution providers without duplicating these responsibilities.

All upgrades must remain backwards compatible with earlier published consumer contracts and supported persisted records, queues and archives. Preserve operation signatures, meanings, permissions and error semantics; add compatible extensions and explicit version negotiation. Use resumable, non-destructive schema migrations compatible with mixed-version deployment and safe rollback or recovery. Validate compatibility before activation, reject unknown unsupported versions safely and retain authorised historical decoding and verification. Security or legal requirements override unsafe legacy behaviour; any unavoidable incompatibility requires a separate accepted architectural decision, never a silent breaking change.

Apply [ADR-0012 §1](../../decisions/ADR-0012-trivial-composition.md#1-a-composition-budget): one public composition call and at most 50 lines of complete Logging-specific composition (steps 1–4). Ordinary public-interface consumption (step 5) is excluded; required integration wiring and reusable capability-specific interaction logic count wherever they reside.

The root `CONTRACT.md` specifies configuration property names, types, defaults, ranges, scopes, override precedence and restart requirements, provider bindings, composition signature, transport selection, receipt and durability guarantees, capacity limits and a complete working minimal integration example.

Maintain one authoritative, versioned implementation definition for each public schema, operation, permission, configuration setting and error code, aligned with this conceptual design and governing standards. Derive TypeScript types, runtime validation, permission registration, transport mappings, machine-readable API documentation and the corresponding parts of `CONTRACT.md` from those definitions wherever practical; verify consistency where generation is impractical. Publish consumer-facing definitions through public package exports and compatible interface documentation. Documentation must explain semantics, limits and composition without duplicating independently maintained normative definitions.

Use the standard `app/`, `server/` and `shared/` source structure according to runtime responsibility, with root resource directories under the Capability Standard §3. Keep the compiled core independent of Nuxt and Vue ([ADR-0009](../../decisions/ADR-0009-headless-capability-layers.md), [ADR-0019](../../decisions/ADR-0019-framework-independent-software-architecture.md)).

## 6. Presentation, help and internationalisation (LOG-07)

### Embeddable presentation

Under [ADR-0009](../../decisions/ADR-0009-headless-capability-layers.md), publish the complete Logging workspace and each of its six screens as independently consumable public Vue components through the optional Nuxt presentation entry point. A host may render the workspace, render a single screen in an existing page or panel, or use the supplied default routes. Default pages compose the same public screen components; do not maintain a second implementation. Allow default page registration to be disabled independently of component availability, and disable the entire presentation part independently of the headless service and explicitly enabled API.

Once Logging is composed, ordinary component invocation must be sufficient to render a functioning screen. Logging owns its typed client, data loading, enforcement of supplied access decisions, screen state, validation, commands, navigation intent, error handling and cleanup. The host supplies its existing authenticated context, permitted scope, effective theme and locale through documented composition inputs; screen inputs select context but never confer authority. Use documented component inputs and emitted navigation or selection events, with configurable destination resolution, so embedded screens do not assume the default route hierarchy or take over the host router, layout, global navigation, theme or application shell. Resolve cross-screen navigation within the host's configured placement; when a destination is not available, omit or disable its link without disabling unrelated functions. Preserve accessibility, focus, container reflow and equivalent authorised functionality when embedded; support independent instances without leaking state or authority between scopes, and cancel instance-owned work on removal. No iframe, separate application, consumer-written Logging wrapper, store or API adapter is required.

Document public component entry points, inputs, emitted events, context and navigation configuration, page registration, disabling and minimal workspace and single-screen composition examples in root `CONTRACT.md`. Ordinary component invocation is consumption, not composition, under ADR-0012; required host wiring still counts towards the 50-line ceiling.

### Common workspace behaviour

Design intuitive, visually appealing and readily understandable screens: purpose, information hierarchy, available actions and navigation must be visually evident without reliance on colour or icons alone. Use a responsive operational workspace with consistent icon-led, labelled section navigation, clear headings, semantic status indicators, grouped filters and controls, and accessible record views. Prioritise task completion, legibility, discoverability and predictable interactions across devices and input methods; avoid unnecessary complexity. Use UI Library components and Theme Manager's semantic tokens under the [Presentation Standard](../../standards/presentation-standard.md), including conformance to the latest published [W3C WCAG Recommendation](https://www.w3.org/WAI/standards-guidelines/wcag/) at Level AA (currently WCAG 2.2), keyboard and touch operation, assistive technology, localised messages and formatting, light/dark modes and container-aware reflow. Review the published standard at release; adopt successor requirements through the governing Presentation Standard, never treat a working draft as a conformance standard. Preserve equivalent authorised functionality at desktop, tablet and mobile widths. The host controls route placement, navigation and branding and may disable the workspace without disabling the core.

All data and commands use the public HTTP mappings in Section 3 through Logging's typed client. `getAccess` projects decisions from Authorisation using trusted Identity and Authentication context; Logging exposes permission-addressable navigation, routes, panels, fields and controls. The host uses the access result for its navigation entry. Re-evaluate on scope or session change and revocation; unavailable decisions fail closed, clear previously visible protected state and cancel obsolete requests. Direct navigation and each API operation remain server-authorised. A workspace grant alone exposes no diagnostic data. Open the first permitted screen if Overview is unavailable; omit navigation and refuse access if none is permitted.

Each screen presents its permitted scope, observation time, coverage and freshness where applicable. Use bounded server-side queries, stable cursor pagination, debounced filters and bounded refresh; cancel superseded requests and do not fetch hidden data. Preserve permitted filter context on navigation without putting sensitive data in URLs. Distinguish loading, empty, partial, stale, restricted, unavailable, degraded and unknown results; never present missing data as zero or success. Show actionable localised errors and retry only where safe.

Protected commands show target scope, purpose, consequences, applicable preservation constraints, required assurance and approval before submission. Use explicit confirmation for consequential changes, stable request identity and revision checks. Show pending, completed, refused, blocked, unavailable and uncertain outcomes; track authorised results with bounded refresh and allow safe reconciliation rather than blind resubmission. Recheck access before displaying results or downloading data.

### Help and internationalisation resources

Help and interface message contributions remain independently applicable when presentation is disabled. Publish native resources and stable message references through their public contribution interfaces; headless diagnostic processing must not load presentation or translation machinery.

Apply [ADR-0011](../../decisions/ADR-0011-content-rich-text-help-and-internationalisation.md), particularly sections 6 and 8–11, and the Presentation Standard. Logging owns the meaning, accuracy, stable identifiers, wording, translations and release compatibility of its native resources. Maintain the following separate directories in the Logging repository.

| Directory | Owned content |
|---|---|
| `/docs/` | Developer and maintainer documentation; not live user help. |
| `/help/` | Native user help, language variants and descriptive metadata only. |
| `/i18n/` | Interface message catalogues and translations for the Logging presentation part. |

Publish the applicable resources with the artefact release through documented public contribution interfaces. The consuming build discovers them from explicitly composed artefacts under ADR-0011. Root `CONTRACT.md` documents the contribution entry points, resource schemas, namespace, version compatibility, context and message identifiers, and minimal composition example. No consumer-written resource copying, per-topic or per-message registration, or additional resource database is required.

**Help.** Logging supplies user help explaining its own screens, fields, actions, states, errors and workflows. Each topic has a stable `logging.*` context identifier independent of route placement and language, descriptive metadata, a compatible release range, language tag and applicable visibility requirements. Supply complete initial help in `en-GB`; translations preserve topic identity and meaning. Include task instructions, interpretation of qualified outcomes, limitations, prerequisites and safe corrective actions without revealing protected information. Use the applicable ADR-0011 content profile for formatted help. Expose only eligible resources and context references under the corresponding screen, field or action permissions.

[Help](../../presentation/help/presentation-record.md) alone supplies reusable help discovery, validation, resolution, navigation and presentation. Logging supplies content and context references, not a help engine, viewer, renderer, index, search, mapping registry or independent help preferences. Default routes and embedded components expose the same context identifiers and use the composed Help public presentation interface where available. The host controls placement and enablement of Help. Help resolves compatible content using the host's effective locale and approved fallback policy, identifies the actual language, and enforces current server-side access for restricted topics. Logging must not expose restricted help through client bundles or public metadata. Without Help, omit unavailable help affordances and retain equivalent Logging functionality. Native Logging help does not require Publisher; independently managed supplementary publications are outside Logging's ownership.

**Internationalisation.** All Logging-owned human-readable interface wording must resolve through its namespaced message catalogue rather than be hard-coded in Vue templates, presentation logic or domain logic. Publish a complete initial `en-GB` catalogue and allow additional BCP 47 language variants without changing component or domain logic. Shared UI primitives retain ownership of their own wording. Keep stable domain codes, identifiers and source diagnostic facts distinct from display text; localise approved labels and message references, not the underlying values. Include navigation, headings, descriptions, field labels, hints, placeholders, tooltips, filters, table headings, chart labels, actions, confirmations, validation, errors, corrections, empty/loading/partial/stale/unavailable states, status and severity labels, accessible names, instructions and assistive-technology announcements. Map all Logging error definitions to stable message keys and approved parameters and correction references where applicable. Do not construct translated sentences by concatenating fragments or expose raw provider error text.

Use the effective host locale and approved deterministic fallback policy. Validate message keys, parameter contracts, translation coverage and explicit host overrides under ADR-0011; reject ambiguous keys and unauthorised namespace collisions. Use Clock for temporal presentation and governing locale-aware formatting rules for numbers, plurals, lists and sorting. Support language and direction metadata, right-to-left layout and text expansion in default and embedded screens. Existing approved translations resolve locally through the composed presentation resources without runtime Localisation, Help or Publisher dependencies. Localisation may assist translation production and review; Logging retains adoption and release authority. Help and interface translation remain independent.

### Screen definitions

The following routes are defaults under the protected administration namespace. All screens require `logging.presentation.read` plus the applicable operation permissions in Section 3; the permission column identifies the additional grants. Partial grants expose only the relevant permitted panels and actions.

#### Overview — `/admin/logging`

| Aspect | Requirement |
|---|---|
| Purpose | Assess operational diagnostic health and identify issues requiring investigation. |
| Presentation | Scoped diagnostic totals and severity distribution, recent errors and fatal diagnostics, diagnostic submission loss and throttling, backlog age, destination health and observation coverage. Use summary indicators, an accessible severity chart or equivalent table, and recent-record links. Distinguish diagnostic severity from service health. |
| Interaction and behaviour | Select permitted source and bounded time range, refresh or use bounded automatic refresh, and drill down to the explorer or delivery screen with applicable filters. Disable unavailable drill-downs. |
| Public operations | `getSources`, `getSummary`, `queryRecords`, `getHealth`, `getSinks`. |
| Permissions | `logging.read` for diagnostic totals and recent records; `logging.health.read` for health; `logging.delivery.read` for destination information. Source discovery uses the applicable panel's permission and purpose. |
| Help resources | Context `logging.overview`; publish native topics for Severity versus health, diagnostic totals, loss and throttling, backlog, destination health, coverage and drill-down. Use stable subordinate context references for complex fields, actions and applicable errors. Help presents these resources. |
| Internationalisation resources | Message namespace `logging.overview.*`; Navigation/title, summary indicators, severity chart and accessible equivalent, time/source filters, refresh and drill-down controls. Include all applicable common wording and accessible announcements. |

#### Diagnostic explorer — `/admin/logging/records`

| Aspect | Requirement |
|---|---|
| Purpose | Find and compare relevant diagnostic records within authorised scope. |
| Presentation | Paginated records with permitted occurrence time, severity, source, code, category, operation, live/imported origin and qualified lifecycle and delivery state. Provide a readable table or equivalent responsive record layout. |
| Interaction and behaviour | Structured search by supported code, operation, reference and correlation ID; filters for source, date range, severity, category and origin. Use supported stable server-side ordering and cursor navigation. Open detail and follow permitted correlation and resource references without exposing inaccessible associations. |
| Public operations | `getSources`, `queryRecords`, `getRecord`. |
| Permissions | `logging.read`; delivery and policy details require their corresponding read permissions where applicable. |
| Help resources | Context `logging.explorer`; publish native topics for Search syntax and filters, scope, pagination, correlation, record origins and incomplete results. Use stable subordinate context references for complex fields, actions and applicable errors. Help presents these resources. |
| Internationalisation resources | Message namespace `logging.explorer.*`; Navigation/title, filter labels and hints, column headings, sorting, pagination, record links and empty/partial results. Include all applicable common wording and accessible announcements. |

#### Record detail — `/admin/logging/records/:id`

| Aspect | Requirement |
|---|---|
| Purpose | Understand a diagnostic's origin, meaning, handling and qualified outcome. |
| Presentation | Permitted structured diagnostic fields, producer provenance, references, occurrence/receipt/commit times and time quality, policy references, persistence, destination attempts, lifecycle and import provenance. Use labelled detail groups and chronological permitted lifecycle and delivery history; identify gaps and transformations. |
| Interaction and behaviour | Return to the preserved explorer context, navigate to related permitted records, inspect destination and policy projections, and open applicable data-management or delivery actions with the record selected. Restricted or erased content is not reconstructed. |
| Public operations | `getRecord`, `queryRecords`, `queryDelivery`, `getPolicy`; lifecycle history through the permitted record projection. |
| Permissions | `logging.read`; `logging.delivery.read` and `logging.policy.read` for protected delivery and policy projections; relevant command grants for linked actions. |
| Help resources | Context `logging.record`; publish native topics for Source and provider provenance, time evidence, persistence, lifecycle, correlation, protected fields and related records. Use stable subordinate context references for complex fields, actions and applicable errors. Help presents these resources. |
| Internationalisation resources | Message namespace `logging.record.*`; Title, detail groups, field labels, time quality, lifecycle and delivery history, restricted/erased states and related-record actions. Include all applicable common wording and accessible announcements. |

#### Delivery and destinations — `/admin/logging/delivery`

| Aspect | Requirement |
|---|---|
| Purpose | Diagnose destination failures and manage safe delivery recovery. |
| Presentation | Permitted destination status, backlog, attempts, acknowledgement evidence, failure and uncertainty codes, retry eligibility and observation coverage. Distinguish stored diagnostics from delivered diagnostics. |
| Interaction and behaviour | Filter by permitted destination, source, time range and supported record filters; inspect individual attempts and follow permitted record links. Request retry only when eligible; reconcile uncertain effects before retry. Show operation status and qualified provider outcomes; never imply successful delivery from command acceptance. |
| Public operations | `getSinks`, `queryDelivery`, `getHealth` where authorised, `getRecord`, `retryDelivery`, `reconcileDelivery`, `getOperation`. |
| Permissions | `logging.delivery.read`; `logging.health.read` for health queries; `logging.read` for record links; `logging.delivery.retry`, `logging.delivery.reconcile` for commands; `logging.operations.read` and underlying authority for command status. |
| Help resources | Context `logging.delivery`; publish native topics for Destination states, acknowledgements, backlog, uncertainty, retry eligibility and reconciliation; explain effects of protected commands. Use stable subordinate context references for complex fields, actions and applicable errors. Help presents these resources. |
| Internationalisation resources | Message namespace `logging.delivery.*`; Navigation/title, destination and attempt labels, filters, status and evidence labels, retry/reconciliation actions, confirmations and outcomes. Include all applicable common wording and accessible announcements. |

#### Settings — `/admin/logging/settings`

| Aspect | Requirement |
|---|---|
| Purpose | Understand and request authorised changes to effective Logging settings. |
| Presentation | The eight configuration areas in Section 5, permitted effective and inherited values, scope, authority, revision, constraints and activation status. Distinguish read-only settings, dynamic changes and restart/migration requirements. Never display secrets or private key material. |
| Interaction and behaviour | Select permitted configuration scope, edit eligible values, validate against published configuration definitions, review changes and submit with expected revision and required approval. Reflect responsible policy-owner outcomes, validation failures and conflicts; retain the current effective revision until activation is confirmed. Host-owned settings are read-only or managed through the host's authorised configuration surface. |
| Public operations | `getPolicy`, `updatePolicy`, `getOperation`. |
| Permissions | `logging.policy.read`; `logging.policy.change` for eligible changes; `logging.operations.read` and underlying authority for command status. |
| Help resources | Context `logging.settings`; publish native topics for All eight configuration areas, effective/inherited values, scope, authority, validation, revision conflict and activation/restart requirements. Use stable subordinate context references for complex fields, actions and applicable errors. Help presents these resources. |
| Internationalisation resources | Message namespace `logging.settings.*`; Navigation/title, configuration groups, field labels and hints, constraints, validation, revision and activation labels, change review and confirmation. Include all applicable common wording and accessible announcements. |

#### Data management — `/admin/logging/data-management`

| Aspect | Requirement |
|---|---|
| Purpose | Perform governed data portability and lifecycle operations. |
| Presentation | Permitted export criteria and formats, archive selection and validation results, import counts and provenance, retention and preservation status, restriction and erasure outcomes, provider-rights actions and scoped operation history. |
| Interaction and behaviour | Request bounded exports by permitted scope, query and purpose; monitor readiness and retrieve authorised content before expiry. Submit supported archives through bounded upload with purpose and required approval; show validation and import outcomes, duplicates and refusals. Inspect permitted records and applicable preservation constraints before restriction, erasure or provider-rights commands. Run bounded retention batches and follow authorised command progress. Do not treat an accepted command as completed disposal or import. |
| Public operations | `queryRecords`, `getRecord`, `getPolicy`, `exportRecords`, `getExport`, `importArchive`, `getImport`, `runRetention`, `restrictRecord`, `eraseRecord`, `applyProviderRights`, `queryOperations`, `getOperation`. |
| Permissions | At least one applicable data-management permission; expose each operation only with its Section 3 grant. `logging.read` and `logging.policy.read` govern record and policy projections. `logging.operations.read` and underlying authority govern operation history and status. |
| Help resources | Context `logging.data-management`; publish native topics for Export/import, archive validation and provenance, retention, preservation, restriction, erasure, provider rights and operation history; explain irreversible effects and uncertainty. Use stable subordinate context references for complex fields, actions and applicable errors. Help presents these resources. |
| Internationalisation resources | Message namespace `logging.data-management.*`; Navigation/title, export/import controls, formats, progress and counts, lifecycle actions, preservation warnings, confirmations and qualified outcomes. Include all applicable common wording and accessible announcements. |

## 7. Acceptance criteria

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
