# Logging — Service Record

**Summary:** Logging records safe technical diagnostics. It helps authorised people and services understand what happened, what failed and whether diagnostic records reached their destinations. Logging owns the whole diagnostic lifecycle, from intake to disposal. It does not establish business success or hold Audit evidence.

**Classification:** Technical service (foundation). This record specifies the intended design, not a shipped API. The owning package publishes its implemented contract separately.

## 1. Purpose and ownership

Logging is a reusable, headless service with an optional Nuxt administration workspace. It owns:

- Validated diagnostic records, their receipt times and applied policies.
- Admission, routing, delivery, recovery, retention and disclosure rules.
- Its data stores, schemas, migrations, lifecycle state and committed events.
- Its public service, HTTP API, typed client and reusable GUI, including all Logging interaction logic and state.

The source of a diagnostic owns the operation that caused it. A log receipt does not prove that operation succeeded. Routine Logging failure must not undo a valid business transaction or weaken mandatory security or Audit controls.

| Outside Logging | Owner |
|---|---|
| Identity, tenant hierarchy, authentication and access decisions | IAM |
| Error classification at source | Producer; optional Error Normalisation library |
| Approved configuration and policy governance | Configuration and responsible authorities |
| Legal basis, rights and preservation decisions | Privacy and Legal Compliance |
| Accountable evidence and custody | Audit |
| Metric histories, traces and alerts | Observability |
| Derived reports and indexes | Reporting and Search |
| Infrastructure, credentials and deployment | Host and Infrastructure |

## 2. Diagnostic lifecycle

A trusted producer submits a small structured event. Logging authenticates the producer, validates the event and applies the approved policy. It admits or refuses the event, persists the accepted diagnostic in its durable store, and routes it to permitted sinks.

Keep intake, persistence and destination delivery separate. Each has its own outcome and time. A timeout after a possible write is uncertain, not proof of failure or success.

| Stage | Required behaviour |
|---|---|
| Intake | Validate version, scope, code, severity, purpose, attributes, size and rate. Apply minimisation before storage or delivery. |
| Persistence | Use the required durable data layer. Report failure or uncertainty accurately; never silently fall back to memory. |
| Delivery | Use a bounded local sink. Optional external sinks have finite attempts, timeouts and explicit acknowledgements. |
| Recovery | Distinguish safe retry from reconciliation of an uncertain write. Use durable request identity where needed. Never blindly replay a possible write. |
| Retention | Apply purpose-based expiry, approved policy and independent preservation decisions. Record deletion, restriction and unresolved outcomes. |

Bound queues, concurrency, capacity, retries and shutdown. Report losses, gaps, backlog age and degraded or unknown states. Use a separate, non-recursive emergency health path. Preserve relevant state across restart. Handle duplicate or reordered events explicitly; do not promise exactly-once distributed delivery.

## 3. Public interfaces

Provide a typed, framework-independent service for trusted server consumers. The optional Nuxt contribution exposes the same business operations through protected HTTP endpoints. Both call the same rules and services. Neither the GUI nor a host implements a second version of those rules.

### Diagnostic input

The agreed native version 1 envelope is:

| Field | Meaning |
|---|---|
| version | Envelope version, initially 1 |
| code | Stable source-owned technical event code |
| severity | debug, info, warn, error or fatal |
| occurrenceTime | UTC time when the source event occurred |
| correlation | Optional opaque correlation identifier |
| attributes | Optional allowlisted numeric or boolean values |

Resolve source, tenant and applicable assurance from trusted context, not the event body. Derive purpose, category and routing from approved policy; a producer cannot choose a wider disclosure or retention policy. A code identifies the technical operation. No free-text payload is needed.

Return an intake status: accepted, rejected, throttled, unavailable or uncertain, with a stable safe code and an opaque receipt identifier where applicable. An accepted intake is not a delivery receipt.

### Public queries and commands

The following is the intended HTTP surface under **/api/logging**. Paths are relative to that prefix. The implemented signatures, schemas, permissions, errors and transport status codes belong in Logging's root CONTRACT.md.

| Method | Path | Purpose |
|---|---|---|
| POST | /records | Submit a diagnostic as a trusted producer |
| GET | /records | Search and page through permitted records |
| GET | /records/:id | Read one permitted record and its provenance |
| GET | /summary | Read scoped diagnostic totals and coverage |
| GET | /health | Read technical pipeline health, loss and backlog |
| GET | /sinks | Read permitted destination status |
| GET | /delivery | Read delivery attempts and outcomes |
| GET | /policy | Read effective policy and revision |
| PUT | /policy | Request an authorised, approved policy change |
| POST | /delivery/retry | Retry an eligible delivery |
| POST | /delivery/reconcile | Resolve uncertainty using qualified evidence |
| POST | /exports | Request a protected CSV or JSON export |
| POST | /retention/run | Run bounded, approved retention work |
| POST | /records/:id/restrict | Restrict a record |
| POST | /records/:id/erase | Request erasure |
| GET | /operations/:id | Read the permitted outcome of a command |

The workspace also needs authorised source discovery and an access check. These may be exposed as GET /sources and GET /access. Document any additional provider-rights operations through the same public contract; do not create a separate policy or dispatch mechanism.

Queries require explicit scope and bounded filters, including dates, source, severity, code and correlation where relevant. Authorise before lookup. Return deterministic pages, safe fields, applied policy, relevant times and qualified freshness and completeness. Never disclose hidden records or counts.

Commands validate intent, scope, permissions, applicable revisions and request identity. Return clear completed, pending, refused, blocked, unavailable or uncertain outcomes as appropriate. Recheck authority before disclosure or protected change. Do not report provider completion without provider evidence.

The HTTP API can be switched off. Remote intake is separately controlled and is off by default. A browser session cannot assert a trusted producer identity. If browser diagnostics are needed, use a separately enabled, protected and throttled host producer path; the native intake still validates them.

### Events and export

Publish Logging-owned significant policy, security, export, retention, restriction, erasure and sink degradation/recovery facts. Use an owned transactional outbox where reliable delivery is required. The host may schedule its public tasks or relay these events; it never reads Logging's tables. Audit owns the evidence receipt and custody.

Logging supports authorised native CSV and JSON exports without Reporting. Export needs separate permission, purpose and disclosure controls, applicable preservation decisions and risk-appropriate durable Audit accountability before release. State scope, filters, limits, provenance, freshness and snapshot consistency. Refuse oversized requests or identify partial results. Protect CSV against formula injection.

## 4. Security and privacy

Apply the [Security Standard](../../standards/security-standard.md), [Privacy Standard](../../standards/privacy-standard.md) and [Identity and Access Standard](../../standards/identity-and-access-standard.md).

- Authenticate trusted producers separately from human readers and operators. Background and system producers do not need a human session.
- Enforce resource-aware, role-based access on the server for every protected page, read, command and export. Missing or failed decisions deny access.
- Keep installation, infrastructure, tenant and group scope distinct. Follow [ADR-0017](../../decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md). A parent tenant's authorised users may read a child tenant's permitted diagnostics only with an explicit, current descendant grant and the required role. Child authority grants no upward or sibling access. Independently authorised roles in another tenant are separate decisions. Neither hierarchy nor platform administration grants blanket access.
- Restrict infrastructure diagnostics to explicitly authorised host operators. Enforce isolation in storage, queries, aggregates, delivery, backup and disposal.
- Never record credentials, secrets, session tokens, private keys or payment instruments. Exclude raw requests, responses, documents, free text, private policy data and personal identifiers by default. Allow exceptional personal data only when necessary, lawful and explicitly governed. Version 1 attributes remain numeric or boolean and must not encode forbidden data.
- Validate and encode data, prevent log forging, and limit payloads, rates and cardinality. Treat failed redaction as a restricted incident, not a reason to store unsafe input.
- Apply step-up, independent approval and attributable evidence to high-risk operations as required. Do not infer export or deletion rights from read access.

Retention varies by purpose and classification. Apply approved limits, effective policy versions, data-region restrictions, legal holds and backup expiry. Refuse or hold work when preservation authority is unknown. Qualify external deletion, restriction and recovery; a local result is not proof of provider action. Mandatory security and legal floors cannot be weakened by configuration ([ADR-0018](../../decisions/ADR-0018-policy-governance-and-commercial-entitlements.md)).

## 5. Dependencies and composition

Follow [ADR-0012](../../decisions/ADR-0012-trivial-composition.md), [ADR-0002](../../decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) and [Installation Architecture](../../architecture/installation-architecture.md).

| Required operational input | Responsibility |
|---|---|
| Durable PostgreSQL-compatible pool | Host supplies a scoped connection; Logging owns the store, schema and migrations. PostgreSQL is the initial operational backend. |
| Bounded local sink | Host supplies or configures a conforming destination; Logging manages routing and delivery. |
| Trusted producer, caller and access decisions | Host binds IAM or conforming providers. Logging enforces the result. |
| Trusted clock and quality | Host binds Clock or a conforming time source; Logging preserves quality and provenance. |
| Approved rules and limits | Host supplies configuration; Logging validates and enforces it. |

Optional external sinks, Configuration resolution, Audit delivery, Observability, Reporting, Search, Message Queue, Scheduler and Workflow use public ports. They introduce no mandatory package dependency merely by exchanging information. A missing optional integration has an explicit absence or degraded mode. A protected operation that needs independent approval, preservation, Audit or provider evidence must not proceed without it.

All producers use the same intake contract. Their own records define which diagnostics they emit. Error Normalisation is a pure producer-side library; it never calls Logging. Audit and Logging outcomes remain independent.

Supply one documented composition operation. Logging constructs its own store and service and manages its lifecycle. The host supplies connections, secrets, configuration and genuine host policy. No Logging-specific repositories, migration implementation, lifecycle orchestration, API wrappers or reusable presentation state belong in the host.

Use standard Nuxt app, server and shared directories for the optional contribution. Keep the compiled headless service independent of Nuxt and Vue. Follow [ADR-0009](../../decisions/ADR-0009-headless-capability-layers.md) and [ADR-0019](../../decisions/ADR-0019-framework-independent-software-architecture.md). Keep dependencies directional and acyclic.

## 6. Optional administration workspace

Logging owns its six standard screens and all their reusable interaction logic. The host owns route placement, navigation, branding and genuine application-specific journeys. The workspace calls Logging's public HTTP API and can be disabled without disabling the headless service.

| Screen | Default route | Function |
|---|---|---|
| Overview | /logging | Severity, recent errors, health, loss, backlog and uncertainty |
| Diagnostic explorer | /logging/records | Filter, search, page and follow safe correlation |
| Record detail | /logging/records/:id | Permitted fields, timestamps, provenance and delivery |
| Delivery and sinks | /logging/delivery | Destination health, attempts, retry and reconciliation |
| Settings | /logging/settings | Effective rules, policy revision and retention settings |
| Data management | /logging/data-management | Protected export, restriction, erasure, retention and command status |

Use the public UI Library components and Theme Manager's semantic vocabulary. Logging owns its message catalogue, localisation, filters, selection, pagination, loading, errors and operation state. Follow the [Presentation Standard](../../standards/presentation-standard.md), including WCAG 2.2 AA, keyboard access, responsive layout, visible focus, non-colour status cues and light/dark presentation. Never rely on hidden controls for security.

## 7. Acceptance criteria

| Outcome | Required evidence |
|---|---|
| Safe, useful diagnostics | Trusted actual source operations, including background tasks, produce permitted records; unsafe data is refused. |
| Durable and bounded operation | Real PostgreSQL records, delivery and lifecycle state survive restart; missing stores, full capacity, sink failures and uncertain writes have safe outcomes. |
| Isolation | Unauthenticated, denied, revoked, upward and sibling access is refused; explicitly delegated descendant reads succeed only within scope. |
| Governed operations | Policy, retention, holds, export, erasure, retry and reconciliation respect independent authority, scope and truthful outcomes. |
| Independent service | Headless package works without Nuxt; missing optional integrations do not disable valid native operation. |
| Encapsulation | One public composition call and no more than 50 lines of complete artefact-specific host integration. No host-owned Logging business logic or reusable UI state. |
| Independent GUI | All six screens and controls use the public API, real persistence and server-side protection; responsive and accessible. |
| Consumer contract | A consumer can install, compose and use Logging from its root CONTRACT.md alone. |

The independent test application supplies host resources and test identities. After composition it exercises Logging through public API endpoints and the rendered workspace, not private implementation. Test fakes are isolated and refused outside test configuration. Verify the finished artefact independently before integrating it into the application test template.

## 8. Approved decisions

| ID | Decision |
|---|---|
| LOG-01 | Independent technical diagnostic responsibility; implementation and deployment are separate choices. |
| LOG-02 | Bounded local native sink; external destinations optional. |
| LOG-03 | Keep Logging, Audit, Observability and Reporting separate. |
| LOG-04 | Versioned, typed, sanitised, trusted diagnostic intake. |
| LOG-05 | Finite best-effort normal delivery, transparent loss and separate mandatory Audit guarantees. |
| LOG-06 | Purpose-based minimised retention, tenant/privacy/legal constraints and policy provenance. |
| LOG-07 | Headless service and optional protected six-screen workspace. |
| LOG-08 | Scoped public queries, exports and Logging-owned committed lifecycle notifications. |

These decisions remain the governing Logging design. No further conceptual policy decision is identified here. Exact implementation signatures, technical details and verification evidence belong in their owning repositories. Changes to approved boundaries require owner review.
