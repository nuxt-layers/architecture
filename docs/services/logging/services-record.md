# Logging — Service Record

**Summary:** Logging keeps safe technical logs. It helps people with access find out what went wrong. It also shows where each log went and whether it got there. Logging owns its records from receipt to removal. It does not prove that business work succeeded or hold Audit evidence.

**Classification:** Technical service (foundation). This record specifies the intended design, not a shipped API. The owning package publishes its implemented contract separately.

## 1. Purpose and ownership

Logging works with or without a GUI. Its core is a reusable service. Its optional Nuxt workspace provides tools to view and manage logs. Logging owns:

- Validated diagnostic records, their receipt times and applied policies.
- Admission, routing, delivery, recovery, retention and disclosure rules.
- Its data stores, schemas, migrations, lifecycle state and committed events.
- Its public service, HTTP API, typed client and reusable GUI, including all Logging interaction logic and state.

The source of a log owns the work that caused it. A log receipt does not prove that work succeeded. If Logging fails, valid business changes must stand. Required security and Audit checks still apply.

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

A trusted source sends a small, structured event. Logging checks who sent it, checks its fields and applies the approved rules. It accepts or refuses the event. It saves accepted records in its durable store and sends them to allowed sinks. A sink is a place to which logs are sent.

Keep receipt, storage and delivery separate. Each has its own result and time. A sink may time out after it has written a log. If so, mark the result as uncertain. Do not claim success or failure.

| Stage | Required behaviour |
|---|---|
| Intake | Validate version, scope, code, severity, purpose, attributes, size and rate. Apply minimisation before storage or delivery. |
| Persistence | Use the required durable data layer. Report failure or uncertainty accurately; never silently fall back to memory. |
| Delivery | Use a bounded local sink. Optional external sinks have finite attempts, timeouts and explicit acknowledgements. |
| Recovery | Distinguish safe retry from reconciliation of an uncertain write. Use durable request identity where needed. Never blindly replay a possible write. |
| Retention | Apply purpose-based expiry, approved policy and independent preservation decisions. Record deletion, restriction and unresolved outcomes. |

Set limits on queues, work in progress, storage, retries and shutdown time. Show lost logs, gaps, the age of waiting logs and poor or unknown health. Keep an emergency health path that does not call the logger again. Keep relevant state when the service restarts. Handle repeated or out-of-order events. Do not promise that each event will reach a remote sink exactly once.

## 3. Public interfaces

Provide a typed service that does not depend on Nuxt. Trusted server code can call it. The optional Nuxt API offers the same tasks over HTTP. Both use the same rules and services. Neither the GUI nor a host writes those rules again.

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

Use trusted context to find the source, tenant and level of trust. Do not take them from the event body. Use approved rules to set the purpose, category and route. A source cannot grant itself wider access or longer retention. The code tells us which technical task took place. No free text is needed.

Return a safe, stable code and one of these states: accepted, rejected, throttled, unavailable or uncertain. Include an opaque receipt ID where needed. Acceptance does not prove delivery.

### Public queries and commands

The API uses **/api/logging**. Each path below starts from that prefix. These are design requirements. The root CONTRACT.md will state the actual inputs, outputs, access rules and error codes.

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

The workspace needs to check access and list the sources a caller may see. Use GET /sources and GET /access for these tasks. If a provider needs further data-rights commands, define them in the same public contract. Do not add a second set of rules or a catch-all command endpoint.

Each query must state its scope. Limit its date range, page size and filters. Allow source, severity, code and correlation filters as needed. Check access before any lookup. Use a stable sort order for pages. Return safe fields, the applied rules and relevant times. Show how fresh and complete the results are. Never reveal hidden records or their counts.

Check what the caller wants to do and where. Check access, the policy revision and the request ID as needed. Report whether the task is complete, pending, refused, blocked, unavailable or uncertain. Check access again before release or a protected change. Do not claim that a provider finished a task without proof from that provider.

The host can turn off the HTTP API. Remote intake has its own switch and starts off. A browser session cannot claim to be a trusted source. If browser logs are needed, the host can provide a separate safe, rate-limited path. Logging must still check each event.

### Events and export

Publish facts about key changes to Logging's rules, security, exports, retention, restrictions, erasure and sink health. Use an owned transactional outbox when delivery must be reliable. This saves an event with its related change so it can be sent later. The host may run public tasks or relay events. It must not read Logging's tables. Audit owns evidence and its receipt.

Logging exports its own data as CSV and JSON without Reporting. Export needs its own access decision and an approved purpose. Check which fields may leave the system, whether holds apply and what durable Audit evidence is required before release. State the scope, filters, limits, source and age of the data. State whether the data comes from a consistent snapshot. Refuse requests that are too large or clearly mark partial results. Guard CSV against formula injection.

## 4. Security and privacy

Apply the [Security Standard](../../standards/security-standard.md), [Privacy Standard](../../standards/privacy-standard.md) and [Identity and Access Standard](../../standards/identity-and-access-standard.md).

- Check the identity of each trusted source apart from human readers and operators. System tasks do not need a human session.
- Check roles and access to each resource on the server. This applies to all protected pages, reads, commands and exports. Deny access if the check fails or is missing.
- Keep installation, infrastructure, tenant and group scope distinct. Follow [ADR-0017](../../decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md). A user in a parent tenant may read logs in a child tenant only with the right role and a valid, explicit grant. A child role grants no access to its parent or peers. A separate role in another tenant needs its own access decision. Neither tenant links nor platform admin rights give blanket access.
- Only host operators with explicit rights may read infrastructure logs. Keep scopes separate in storage, queries, totals, delivery, backups and disposal.
- Never record credentials, secrets, session tokens, private keys or payment instruments. Exclude raw requests, responses, documents, free text, private policy data and personal identifiers by default. Allow exceptional personal data only when necessary, lawful and explicitly governed. Version 1 attributes remain numeric or boolean and must not encode forbidden data.
- Validate and encode data, prevent log forging, and limit payloads, rates and cardinality. Treat failed redaction as a restricted incident, not a reason to store unsafe input.
- Apply step-up, independent approval and attributable evidence to high-risk operations as required. Do not infer export or deletion rights from read access.

Keep logs only as long as their purpose and class allow. Apply current approved rules, limits on data location, legal holds and backup expiry. Block work when the right to remove data is unknown. Show what external providers confirm about deletion, restriction and recovery. A local change does not prove a provider made the same change. Settings cannot weaken mandatory security or legal rules ([ADR-0018](../../decisions/ADR-0018-policy-governance-and-commercial-entitlements.md)).

## 5. Dependencies and composition

Follow [ADR-0012](../../decisions/ADR-0012-trivial-composition.md), [ADR-0002](../../decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) and [Installation Architecture](../../architecture/installation-architecture.md).

| Required operational input | Responsibility |
|---|---|
| Durable PostgreSQL-compatible pool | Host supplies a scoped connection; Logging owns the store, schema and migrations. PostgreSQL is the initial operational backend. |
| Bounded local sink | Host supplies or configures a conforming destination; Logging manages routing and delivery. |
| Trusted producer, caller and access decisions | Host binds IAM or conforming providers. Logging enforces the result. |
| Trusted clock and quality | Host binds Clock or a conforming time source; Logging preserves quality and provenance. |
| Approved rules and limits | Host supplies configuration; Logging validates and enforces it. |

External sinks, Configuration, Audit, Observability, Reporting, Search, Message Queue, Scheduler and Workflow connect through public ports where needed. Data exchange alone does not require a package import. If an optional service is missing or fails, show the effect. If a protected task needs approval, a hold check, Audit or proof from a provider, block that task until the requirement is met.

All sources use the same intake contract. Each source's design states which logs it sends. Error Normalisation is a pure library for the source to use. It never calls Logging. Logging and Audit have separate results.

Provide one documented setup call. Logging builds its own store and service. It starts and stops its own work. The host gives it connections, secrets, settings and host policy. The host must not write Logging stores, migrations, start/stop logic, API wrappers or reusable GUI state.

Use the standard Nuxt app, server and shared folders. The compiled service must work without Nuxt or Vue. Follow [ADR-0009](../../decisions/ADR-0009-headless-capability-layers.md) and [ADR-0019](../../decisions/ADR-0019-framework-independent-software-architecture.md). Keep dependencies directional and acyclic.

## 6. Optional administration workspace

Logging owns its six screens and how they work. The host chooses routes, links and branding. It owns journeys unique to that application. The workspace calls Logging's public HTTP API. Turn off the workspace without turning off the core service.

| Screen | Default route | Function |
|---|---|---|
| Overview | /logging | Severity, recent errors, health, loss, backlog and uncertainty |
| Diagnostic explorer | /logging/records | Filter, search, page and follow safe correlation |
| Record detail | /logging/records/:id | Permitted fields, timestamps, provenance and delivery |
| Delivery and sinks | /logging/delivery | Destination health, attempts, retry and reconciliation |
| Settings | /logging/settings | Effective rules, policy revision and retention settings |
| Data management | /logging/data-management | Protected export, restriction, erasure, retention and command status |

Use public UI Library components and Theme Manager's semantic tokens. Logging owns its text and translations. It also owns filters, selected rows, pages, loading, errors and the state of tasks. Follow the [Presentation Standard](../../standards/presentation-standard.md), including WCAG 2.2 AA, keyboard access, responsive layout, visible focus, non-colour status cues and light/dark presentation. Never rely on hidden controls for security.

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

The test host gives Logging its resources and test identities. After setup it uses only the public API and screens. It does not call private code. Keep test fakes isolated and reject them outside test mode. Test the finished service on its own before adding it to the application test template.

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

These decisions govern the design. No further design decision is identified here. Keep code details and test results in their own repositories. Changes to approved boundaries need owner review.
