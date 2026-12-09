# Logging — Service Record

**Summary:** Logging records technical diagnostics and tracks their delivery. It helps authorised users identify faults and assess service health.

## 1. Purpose and ownership (LOG-01, LOG-03)

Logging owns its diagnostic records, processing rules, delivery state, retention, persistence, lifecycle events, API and optional GUI.

A log receipt proves neither business success nor Audit custody. Routine Logging failure must not undo a committed business operation or weaken mandatory security or Audit controls.

| Responsibility outside Logging | Owner |
|---|---|
| Identity, authentication, tenant hierarchy and access decisions | IAM |
| Source operation and error classification | Producer; optional Error Normalisation library |
| Approved settings and policy | Configuration |
| Legal basis, rights and preservation decisions | Privacy and Legal Compliance |
| Accountable evidence and custody | Audit |
| Metric histories, traces and alerts | Observability |
| Derived reports and indexes | Reporting and Search |
| Infrastructure, credentials and deployment | Host and Infrastructure |

## 2. Diagnostic lifecycle (LOG-02, LOG-05, LOG-06)

Keep intake, storage and delivery outcomes and times distinct.

| Stage | Required behaviour |
|---|---|
| Intake | Verify trusted producer context and access, validate the envelope, apply approved rules and minimise data before storage or delivery. |
| Persistence | Save permitted records in the required durable store. Report failure or uncertainty; never fall back silently to memory. |
| Delivery | Use a bounded local sink and optional external sinks. Record attempts, acknowledgements, refusals and uncertain writes. |
| Recovery | Retry only when safe. Reconcile uncertain writes against provider evidence. Use durable request identity where needed. |
| Retention | Apply purpose-based expiry, restrictions, erasure and preservation decisions. Record the outcome. |

Bound queues, concurrent work, storage, retries and shutdown time. Report loss, backlog age, gaps and degraded or unknown health through a non-recursive emergency health path when needed.

Preserve records and relevant lifecycle state across restart. Handle duplicates and reordered events explicitly; do not promise exactly-once distributed delivery.

## 3. Public interfaces (LOG-04, LOG-08)

Provide a typed, framework-independent service for trusted server consumers. The optional Nuxt HTTP API uses the same service and rules.

### Diagnostic input

| Field | Meaning |
|---|---|
| version | Envelope version, initially 1 |
| code | Stable source-owned technical event code |
| severity | debug, info, warn, error or fatal |
| occurrenceTime | UTC time of the source event |
| correlation | Optional opaque correlation identifier |
| attributes | Optional allowlisted numeric or boolean values |

Resolve source, tenant and assurance from trusted context. Derive purpose, category, routing and retention from approved policy.

Return a stable safe code and an intake status: accepted, rejected, throttled, unavailable or uncertain. Include an opaque receipt ID where applicable.

### HTTP API

Base path: `/api/logging`.

| Method | Path | Purpose |
|---|---|---|
| POST | /records | Submit a diagnostic as a trusted producer |
| GET | /records | Search and page through records |
| GET | /records/:id | Read a record and its provenance |
| GET | /summary | Read diagnostic totals and coverage |
| GET | /health | Read pipeline health, loss and backlog |
| GET | /sinks | Read destination status |
| GET | /delivery | Read delivery attempts and outcomes |
| GET | /policy | Read effective policy and revision |
| PUT | /policy | Request a policy change |
| POST | /delivery/retry | Retry eligible delivery |
| POST | /delivery/reconcile | Resolve uncertain delivery |
| POST | /exports | Request CSV or JSON export |
| POST | /retention/run | Run bounded retention work |
| POST | /records/:id/restrict | Restrict a record |
| POST | /records/:id/erase | Request erasure |
| GET | /operations/:id | Read command status |
| GET | /sources | List permitted diagnostic sources |
| GET | /access | Check workspace access |

Use resource-specific endpoints for any further provider rights operations; no catch-all command endpoint.

**Queries:** require explicit scope and bounded date range, page size and filters. Support source, severity, code and correlation filters. Return stable pages, safe fields, policy provenance, relevant timestamps, freshness and coverage. Never reveal hidden records or counts.

**Commands:** validate intent, scope, applicable revisions and request identity. Report completed, pending, refused, blocked, unavailable or uncertain outcomes as appropriate. Provider completion requires provider evidence.

The host may disable the HTTP API. Remote intake is separately enabled and off by default. Browser sessions cannot assert producer identity. Any browser diagnostic path must use a protected, rate-limited host producer.

### Lifecycle events

Publish significant Logging-owned policy, security, export, retention, restriction, erasure and sink health changes. Use a transactional outbox when reliable delivery is required. Expose public tasks and event relay interfaces.

### Export

Provide native CSV and JSON export of owned diagnostic data without Reporting. Require separate export authority, approved purpose, field-level disclosure, applicable holds and risk-appropriate durable Audit accountability before release. Include scope, filters, limits, provenance, freshness and snapshot consistency. Refuse oversized requests or mark partial results. Prevent CSV formula injection.

## 4. Access Control and Data Protection

Apply the [Security](../../standards/security-standard.md), [Privacy](../../standards/privacy-standard.md) and [Identity and Access](../../standards/identity-and-access-standard.md) standards.

### Access control

- Consume trusted producer and caller context from host-supplied security providers. Request resource-specific access decisions from Authorisation; deny missing or failed decisions.
- Enforce these decisions on the server for every protected page, query and command. Check before lookup and recheck before disclosure or protected changes.
- Enforce the authorised tenant scope, including explicit descendant read grants under [ADR-0017](../../decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md). Child authority grants no upward or sibling access. Independent grants in other tenants remain separate decisions.
- Restrict infrastructure logs to explicitly authorised host operators. Preserve installation, infrastructure, tenant and group isolation in storage, queries, delivery, backups and disposal.
- Require evidence of applicable assurance, independent approval and authority for privileged operations. Read access confers no export or deletion rights.

Logging does not authenticate identities, maintain tenant hierarchies, assign roles or issue access grants.

### Data protection

- Never log credentials, secrets, session tokens, private keys or payment instruments. Exclude raw requests, responses, documents, free text, private policy data and personal identifiers by default.
- Allow personal data only where necessary, lawful and expressly governed. Numeric and boolean attributes must not encode forbidden data.
- Enforce allowlists, safe encoding, anti-forgery controls, payload and rate limits. Refuse unsafe data; treat failed redaction as a restricted incident.
- Apply approved purpose and classification-based retention, policy versions, data-region constraints, legal holds and backup expiry. Block disposal when preservation authority is unknown. Distinguish local deletion or restriction from confirmed provider action.
- Settings must not weaken mandatory security or legal rules ([ADR-0018](../../decisions/ADR-0018-policy-governance-and-commercial-entitlements.md)).

## 5. Dependencies and composition

| Required input | Host supplies |
|---|---|
| Durable storage | Scoped PostgreSQL-compatible pool |
| Local sink | Bounded, approved destination |
| Trusted security context | Producer and caller resolution, access decisions |
| Clock | Trusted UTC time and time quality |
| Policy | Approved rules and limits |

Logging constructs its own store and service, owns its schema and migrations, and manages its lifecycle. PostgreSQL is the initial operational backend.

Optional external sinks, Configuration, Audit, Observability, Reporting, Search, Message Queue, Scheduler and Workflow connect through public ports. Report the effect of missing or failed integrations. Block protected operations that lack required approval, preservation, Audit or provider evidence.

Producers define their own diagnostic codes and coverage. Error Normalisation may supply a safe source-side projection; it does not call Logging.

Apply [ADR-0012](../../decisions/ADR-0012-trivial-composition.md): one public composition call and at most 50 lines of complete Logging-specific host integration. The host supplies resources and its own policy, not Logging stores, migrations, lifecycle logic, API wrappers or reusable GUI state.

Use the standard Nuxt `app/`, `server/` and `shared/` structure. Keep the compiled core independent of Nuxt and Vue ([ADR-0009](../../decisions/ADR-0009-headless-capability-layers.md), [ADR-0019](../../decisions/ADR-0019-framework-independent-software-architecture.md)).

## 6. Optional Graphical User Interface (GUI) (LOG-07)

| Screen | Default route | Function |
|---|---|---|
| Overview | /logging | Severity, recent errors, health, loss and backlog |
| Diagnostic explorer | /logging/records | Search, filter, page and follow correlations |
| Record detail | /logging/records/:id | Safe fields, timestamps, provenance and delivery |
| Delivery and sinks | /logging/delivery | Destination health, attempts, retry and reconciliation |
| Settings | /logging/settings | Effective rules, policy changes and retention settings |
| Data management | /logging/data-management | Export, restriction, erasure, retention and command status |

Logging owns its screens, typed API client, message catalogue, translations and all reusable UI state. Screens use the public HTTP API.

Use UI Library components and Theme Manager's semantic tokens. Meet the [Presentation Standard](../../standards/presentation-standard.md), including accessibility, responsive layout and light/dark modes. The host controls route placement, navigation and branding, and may disable the workspace without disabling the core.

## 7. Acceptance criteria

| Outcome | Acceptance condition |
|---|---|
| Safe intake | Actual source operations, including background tasks, produce permitted diagnostics. Unsafe data is refused. |
| Persistence and delivery | Real PostgreSQL state survives restart. Missing stores, full capacity, sink failure, degraded clocks and uncertain writes have bounded, truthful outcomes. |
| Isolation | Unauthenticated, denied, revoked, upward and sibling access fails. Explicit descendant grants permit only scoped reads. |
| Protected operations | Policy, export, retention, holds, erasure, retry and reconciliation enforce the required authority and preserve evidence. |
| Independence | Headless operation requires no Nuxt or Vue. Optional integration failures have explicit outcomes. |
| Composition | Complete host attribution meets the 50-line ceiling. The root CONTRACT.md alone is sufficient to compose and use Logging. |
| GUI | All six screens and their controls work against real persistence through protected public endpoints. |

After composition, the independent test host exercises Logging only through its public API and GUI. Keep test fakes isolated and reject them outside test mode. Complete independent acceptance before integration into the application test template.
