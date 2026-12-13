# Logging — Public interfaces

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

The following intended operation names, inputs, outputs and permission references are independent of transport. See [data model](data-model.md), [security](security.md), [error catalogue](error-catalogue.md) and [HTTP API](http-api.md). Root CONTRACT.md defines exact exported signatures, context binding, supporting types, deadlines and error mappings. `getAccess` is presentation-only; other operations are headless.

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

Queries use stable pagination and return only authorised fields, counts and references. For cross-source queries, obtain applicable scoped decisions from Authorisation before accessing records or computing aggregates. Source discovery requires the grant for its declared purpose (for example logging.read, logging.health.read or logging.delivery.read), with Authorisation deciding source visibility for that purpose. Filter before pagination; do not expose a source, count, diagnostic or broader permission merely because discovery is permitted. Record queries use documented deterministic ordering with stable tie-breakers; supported sort options must be bounded and bind to the cursor. Lifecycle history is a bounded authorised record projection. Operation history and status require both the operation-read grant and authority over the underlying operation or its permitted result; filter before pagination and disclosure. Commands return completed, pending, refused, blocked, unavailable or uncertain outcomes as appropriate. Provider completion requires evidence. Define stable, versioned, transport-independent typed error codes and retry dispositions for invalid input, permanent refusal, throttling, temporary unavailability, conflicts, integrity failure and uncertain outcomes. Preserve their meaning across adapters and supported versions; include bounded retry guidance where safe. Missing and inaccessible resources must not reveal confidential existence.

## Lifecycle events and public relay

The following headless relay operations describe the logical public contract. Use the compatible Message Queue claim/acknowledgement contract where composed; exact signatures and supported versions belong in root CONTRACT.md.

| Operation | Permission | Input | Output and meaning |
|---|---|---|---|
| Claim committed events | logging.events.relay | Authorised scope, registered relay identity, bounded batch limit, recoverable checkpoint and claim request ID | Bounded committed event envelopes, scoped claim token, checkpoint, claim validity and qualified coverage/status; a claim is not custody transfer. |
| Acknowledge event custody | logging.events.relay | Scope, relay identity, claim token, event IDs, qualified durable custody evidence and request ID | Per-event confirmed, refused or uncertain checkpoint outcome; release only items with proven custody under the applicable contract. |
| Reconcile relay claim | logging.events.relay | Scope, relay identity, event or claim reference and permitted custody evidence | Qualified known or uncertain custody/checkpoint state and safe next action; no duplicate confirmed effects. |

See [functional design](functional-design.md#committed-lifecycle-facts-and-custody) for custody semantics and [data model](data-model.md#lifecycle-event) for event content.

## Scheduled operations

| Handler purpose | Required permission | Bounded input and result |
|---|---|---|
| Retention processing | logging.retention.run | Approved scope and batch/cursor limits; return qualified Operation, counts and continuation where permitted. |
| Delivery retry and reconciliation | logging.delivery.retry or logging.delivery.reconcile, respectively | Approved destination/record scope and batch limits; return per-work qualified outcomes and remaining work, preserving uncertainty until reconciled. |
| Diagnostic processing recovery | logging.recovery.run | Approved scope and batch limits; return recovered, pending, refused or uncertain work counts and continuation. Revalidate original operation authority before protected effects. |
| Temporary archive cleanup | logging.retention.run | Approved scope, expiry and batch limits; return qualified disposal outcomes and continuation, subject to current preservation constraints. |
| Cryptographic rotation and migration | logging.protection.rotate | Approved scope, protection profile, key references, revision and batch limits; return qualified migration outcomes, remaining work and evidence references. Key custody and approval remain with their owners. |

Named handlers use the invocation model in [data model](data-model.md#scheduled-invocation) and the execution rules in [functional design](functional-design.md#scheduled-execution). Exact registration names and signatures belong in the public contract; stable handler identities must not change incompatibly.

## Public contributions and supporting interfaces

Expose the versioned error definitions and safe message references ([error catalogue](error-catalogue.md)); approved configuration schema and validation; required permission declarations; scoped readiness, recovery and shutdown interfaces; and the workspace, six screens, navigation and native resource declarations in [composition](composition.md). The root public contract defines exact entry points, contribution schema/version, required context and absence behaviour. Consumers use only public contracts. All operations, including provider integration and administrative commands, preserve qualified outcomes, current permissions and version compatibility. No private storage, arbitrary provider access or undocumented administrative route is public.
