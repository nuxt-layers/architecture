# Persistence — approved architectural boundary

**Status:** Approved conceptual architecture (PERS-01–03). Persistence is a cross-capability responsibility, not an independent capability, service, library or GUI. Each data-owning artefact publishes its own public contract.

**Governing authority:** [ADR-0002](../decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md), [ADR-0006](../decisions/ADR-0006-polyglot-persistence-and-data-store-security.md), ADR-0012, ADR-0015, the Capability Standard and the Security Standard govern this model.

## Purpose, decisions and authority

Persistence is the practice of retaining and recovering capability-owned information securely and reliably. It **does not** own data, schemas, policies, credentials, events, user permissions, global queries, migrations, operations or screens. Do not introduce a `PersistenceService`, shared business tables, private cross-schema SQL, global CRUD API, central migration runner or mandatory ORM.

| Approved decision | Result |
|---|---|
| **PERS-01 — classification** | No standalone Persistence capability or public contract. Each stateful artefact or host owns its authoritative data, schema, migrations, transactions, indexes, store interface, applicable outbox, lifecycle, retention, erasure and storage register. |
| **PERS-02 — operations** | The host/Infrastructure provides validated resources, connections, credentials, TLS, region, deployment and recovery. Optional administrative screens belong to Infrastructure, not Persistence. |
| **PERS-03 — documentation** | Persistence is documented under `docs/architecture/`, not in the software artefact catalogue. |
| **Supplementary safeguards** | Tenant isolation, server-side authorisation, least privilege, fail-closed absent resources, recoverable migrations, verified restores, source authority, provider-neutral ports and capability-owned durable outboxes. |

Each piece of information has **one authoritative owner and system of record**; caches, indexes and replicas are derived, rebuildable, scope-filtered and subject to retention, revocation, legal holds and erasure. Where PostgreSQL is used, give each owner its own schema and migrations, restricted roles and relevant row-level security; no private cross-owner schema access or shared foreign keys. Explicitly published read-only database interfaces are permitted under ADR-0022 and the rules below. Other stores must preserve equivalent isolation and ownership.

## Published database read interfaces

Under [ADR-0022](../decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md), owners may publish versioned, read-only SQL interfaces when co-location and bulk access provide material benefits. A published view or equivalent bounded read function is a public contract, not a private schema entitlement. Direct typed service calls remain the default for domain operations. No owner may require an unnecessary HTTP hop solely to preserve encapsulation.

- The source owner defines and maintains the projection, schema/version, allowed columns, scope, purpose, access and disclosure semantics, limits, snapshot/change/withdrawal contract and compatibility in its public `CONTRACT.md`. Its own migrations manage the interface and permissions; consumers do not manage source tables.
- The host explicitly approves the consumer and supplies a separately scoped, least-privilege server-side read binding. Grant access only to named published interfaces, not underlying private tables, privileged arbitrary queries, write operations, schema creation or elevated roles. Review view/function ownership, execution rights, RLS, search paths, grants and security-barrier behaviour against the selected PostgreSQL version. A view does not by itself prove isolation.
- Enforce current source disclosure and IAM scope before records leave the interface, including item/field restrictions, region, purpose and tenant/group isolation. Separate service-ingestion authority from end-user query authority. Neither a connection nor a projection grants permission to disclose results. Unknown authority fails closed. Do not trust client-supplied scope or unrestricted session settings.
- Declare co-location and provider/version requirements where applicable. A compatible typed or remote alternative may be supplied when justified, but no mandatory duplicate provider or distributed mode is required. No cross-owner foreign keys, direct writes, shared transactions, private joins or distributed transaction protocol.
- Restrict resource use, concurrency, timeouts and paging. Provide consistent bounded snapshots and a committed change position or equivalent documented reconciliation mechanism. Maintain source-owned outboxes for mutable facts other artefacts must learn about. Consumers own derived data, checkpoints and recovery.
- Verify positive and negative access, private-table and write denial, tenant/field isolation, revocation, compatibility, concurrent snapshot/change handling, failure and workload isolation before use. Record the interface and derived storage in the applicable threat model and storage register. Preserve installation independence.

## Distributed public input and output contracts

**Persistence exposes no independent commands, queries, events, endpoints or `CONTRACT.md`.** These are owner-specific integration responsibilities, **not** newly published function signatures. The host-composed interfaces and any source implementation are verified independently against their own published contracts.

| Public interface owner | Inputs received | Outputs supplied | Authority and failure |
|---|---|---|---|
| **Stateful capability** | Documented provider connection/pool; authenticated caller/tenant/assurance and access decision; validated domain commands, idempotency and expected version; effective legal/policy/retention constraints | Authorised records and results, committed domain events in the originating capability's outbox, schema/migration and backup requirements, evidence of actions within the authorised scope | The responsible artefact determines the business result and access. Invalid permission, wrong tenant, missing/unsafe store or unresolved hold fails closed. Commit may be confirmed, rejected or **unknown**, never guessed |
| **Host / Infrastructure** | Owner's schema/provider/region requirements, version compatibility, backup/recovery objectives and authorised operator commands | Validated scoped provider and connections; desired/applied readiness, schema compatibility, region, pool health, backup/restore verification, failure and recovery status | Host owns provider lifecycle, **not** other capabilities' records or migration meaning. Resource readiness does not prove transaction success |
| **Approved consumers** | Source-authorised, versioned read models/events or published SQL read interfaces and deletion/invalidation; applicable permission and disclosure context | Derived results, delivery state or evidence under their own contracts | No access to private tables, object buckets or unscoped raw records. Derived data never becomes authoritative |

### Interaction rules

**Commands:** Data owners validate subject, access scope, tenant, policy, expected revision and idempotency before changing state. For writes that other artefacts must learn about, the owner atomically commits the change and its originating outbox under [Security Standard §16.5](../standards/security-standard.md#165-integrity-and-events). Do not substitute non-atomic event publication when a provider lacks the required guarantee. If a timeout leaves commitment uncertain, reconcile through source status/idempotency rather than blind retry.

**Queries:** All filtering, including tenant/group and permitted resource scope, happens at the authoritative source **before** disclosure; return source/revision, consistency, as-of time, freshness, pagination, omissions and completeness where material.

**Events:** Only committed facts owned by the originating artefact enter its outbox. Message Queue transports them at-least-once; consumers handle duplicates, reordering and replay. A queue acknowledgement is not domain commitment, an Audit receipt or guaranteed downstream processing.

**Context and errors:** Carry proportionate trusted identity/tenant/resource, assurance, correlation, idempotency, version, time/Clock interpretation, policy/provenance and results with their certainty stated, without imposing a universal request object. Treat missing evidence and unverified provider state as unknown; preserve useful safe error codes without exposing credentials or database details. Cross-capability distributed transactions and `migrateAll()` are unsupported; coordinate multi-owner actions through public contracts and workflows.

## Durable multi-owner execution

Owner-local transactions protect authoritative state; do not share write transactions across private schemas. A multi-owner operation is not globally atomic merely because it uses asynchronous calls, a queue or a workflow. Identify the owner of the initiating business obligation, the participating authorities and the owner of durable coordination. Use the designated Workflow contract when durable multi-stage coordination is required and the message transport where recoverable delivery is justified; do not duplicate their reusable functions. Each participant retains its business rules, transactions and authoritative result.

Define prerequisites, expected revisions, reservation/commit/release semantics where required, stable operation and idempotency identities, causal ordering, expiry, deadlines and retry responsibility. Persist the accepted work and required dispatch intent before acknowledging durable acceptance. Use atomic source-state/outbox changes when notifying other owners; use recoverable claims, deduplication and idempotent effects, with documented handling of duplicates, reordering, interrupted work and uncertain external outcomes. Do not claim exactly-once delivery. Resolve unknown commitment from the authoritative source before repeating consequential effects; propagate the initiating and executing authority and revalidate current requirements at execution.

Distinguish request acceptance, reservation, execution, committed outcome, partial completion, failed/unknown state and reconciliation. Record outstanding obligations and their owner; completion requires the actual necessary authoritative results. Define authorised compensating business operations (release, reversal, refund or corrective action as applicable), including failure of compensation and irreversible effects. A compensation is not a rollback of another owner's transaction. Preserve original facts and provenance. Expose safe status and recovery operations through public contracts; clients need not hold open a request for lengthy work. No mandatory queue or Workflow dependency for simple immediate operations.

Verify concurrency, competing reservations, duplicate messages, crash between commit and delivery, lost response, uncertain external effect, partial completion, compensation failure, cancellation and recovery where applicable. Select representative multi-owner journeys at integrated acceptance; do not treat a transport receipt, Promise resolution or workflow completion as proof of business commitment.

<a id="reciprocal-capability-relationships"></a>

## Relationships between capabilities

These are **directional information exchanges**, not mandatory package imports.

| Related capability | Provides to data owners or Infrastructure | Receives back; retained ownership |
|---|---|---|
| [Infrastructure](../infrastructure/infrastructure/infrastructure-record.md) and host | Validated pool, region, credentials, backup/restore and operational readiness | Owner provider/migration requirements and owner-side integrity checks; Infrastructure controls only provider operations |
| [Identity](../capabilities/identity/capability-record.md), [Authentication](../capabilities/authentication/capability-record.md), [Authorisation](../capabilities/authorisation/capability-record.md) | Trusted tenant/person, assurance, verified access decisions and visible scopes | Authorised resource/action context and operation outcome; neither identity labels nor hierarchy bypass checks |
| [Configuration](../capabilities/configuration/capability-record.md), [Clock](../services/clock/services-record.md) | Valid settings in effect and standard interpretation of time | Configuration and time information with limitations stated; settings cannot weaken mandatory legal or security requirements |
| [Privacy](../capabilities/privacy/capability-record.md), [Legal Compliance](../capabilities/legal-compliance/capability-record.md), [Profile](../capabilities/profile/capability-record.md) | Applicable rights, residency, retention, hold and personal-data ownership | Scoped completion/blocked/unknown evidence; each owner executes its own lawful data lifecycle |
| [Storage](../services/storage/services-record.md), [Media](../capabilities/media/capability-record.md) | Authorised file and byte operations | Owner-approved file requests; object storage success never grants business rights |
| [Caching](../services/caching/services-record.md), [Search](../services/search/services-record.md) | Authorised derived search/cache results and lag/health | Derived views and invalidation, revocation, erasure and correction signals from the responsible artefact; no new authoritative facts |
| [Message Queue](../services/message-queue/services-record.md) | Delivery, replay and transport status | Committed owner outbox entries; transport neither owns nor creates source facts |
| [Logging](../services/logging/services-record.md), [Audit](../capabilities/audit/capability-record.md), [Reporting](../capabilities/reporting/capability-record.md), [Observability](../services/observability/services-record.md) | Distinct technical diagnostics, evidence receipts, reports with their limitations, and telemetry | Independently authorised, minimised operational/source facts; no recipient gains database authority |

### Error Normalisation, Logging, Audit and Reporting

Use the [Error Normalisation conceptual design](../libraries/error-normalisation/stateless-library-record.md) and the canonical Logging, Audit and Reporting designs. Consume actual public interfaces through their owning `CONTRACT.md`. None requires a shared Persistence API.

| Recipient | Source/host supplies (input) | Recipient returns (output) | Limit |
|---|---|---|---|
| **Error Normalisation** | Recognised native/provider exception, approved versioned mapping, operation context, known/unknown outcome and disclosure profile | Safe stable code/category, `messageKey`, sanitised view, retry advice `yes/no/conditional/unknown` | Pure, deterministic library: no retry, storage, logs, events or commitment decision |
| **Logging** | Safe structured connection/SQL failure **category** (not raw query values), migration/pool/retry diagnostic, source/severity, trusted scope and correlation | Accepted/rejected/uncertain intake, bounded diagnostics and reported destination health, backlog and loss, including uncertainty | Technical receipt does not prove business commitment, audit custody or remote delivery |
| **Audit** | Selected accountable security access/denial, sensitive modification, privileged migration, erasure, backup/restore verification or legal-hold action, with trusted actor, source event/outcome, provenance and idempotency/checkpoint | Accepted/pending/rejected/unknown evidence receipt, evidence identity, scoped integrity/completeness and review status | Audit owns custody, not source facts. Mandatory **critical** capture can require owner-enforced fail-closed/pending operation; ordinary source outbox may deliver later |
| **Reporting** | Authorised, versioned operation/incident/recovery facts, denominators, source corrections, coverage, as-of/freshness and permitted Audit/Logging/Observability aggregates | Scoped report/result/export, trends, exceptions, freshness, missing coverage and corrections | No private schema access, log-lines-as-business-totals or timeout-as-confirmed-failure; outage does not block source operations |

A provider timeout may be classified and logged, with a separately qualifying Audit event where policy requires it. Only the originating capability may confirm or reconcile business commitment; Reporting uses corrected authoritative outcomes. Each intake and receipt is independent.

## Security, privacy, provider and recovery controls

- **Security:** Apply ASVS 5 Level 2 and applicable Level 3 controls for critical flows. Use per-owner database roles, encrypted connections and backups, protected secrets and keys, and least privilege. Prevent tenant/group inference and authorise every protected read or write on the server. Where appropriate, use non-bypass PostgreSQL row security and transaction-local tenant context. Never trust an unsanitised client-supplied tenant label.
- **Privacy:** privacy-by-design, lawful purpose, scoped retention, holds and erasure across derived copies/backups under assessed effective policy. Privacy/Legal Compliance own legal interpretation; technical architecture alone is not certification or GDPR compliance. Authentication retains its approved credential-ID exception.
- **Provider neutrality:** PostgreSQL is the default relational store, but justified polyglot storage is permitted. The host may share a cluster while keeping private schemas or deploy independent databases. No proprietary SaaS, platform-wide ORM, direct vendor SDK in owner public contracts or automatic extra datastore is required.
- **Deployment:** owner declares requirements → host provisions validated least-privilege resources/region → approved rollout applies owner-authored migrations → schema/tenant/isolation/readiness checks → operate, monitor, back up and **test restore** → reconcile source/outbox state on recovery. A partially applied migration blocks unsafe writes; backups without restore exercises are not proven recoverable. Agree and measure RPO/RTO for each deployment; distinguish desired, observed and unknown status.
- **Failure:** missing/wrong-version/wrong-region provider fails closed, with in-memory fallback only in explicit local/test mode. Mark remote-commit uncertainty, stale caches and incomplete event/audit/report coverage; do not invent durability or exactly-once distributed delivery.

<a id="established-standards-and-regulatory-guidance--approved-conceptual-mapping-22-november-2026"></a>

## Shared capacity and coordinated recovery

The installation owner budgets shared database connections, CPU, memory, I/O, storage, network and worker capacity against selected artefact requirements. Each artefact declares applicable workload, connection/concurrency limits, bounded query and job sizes, timeouts, retry/backpressure behaviour and capacity needs; enforce its own limits. Infrastructure and host configure scoped resource allocations and monitor actual contention. Prevent bulk indexing, reporting, background work or noisy tenants from exhausting capacity needed by primary operations. Use bounded queues, controlled retries, failed-work isolation and backlog/age monitoring; scale workers or separate deployment only where justified by measured requirements. No universal pool size, quota or service split is prescribed.

Installation recovery coordinates authoritative databases, object storage, durable execution, outboxes, transport checkpoints, security/key material and relevant derived state. Define recovery objectives and consistent recovery points or explicit reconciliation of differing points. Fence or quiesce affected writers and external effects before restoring where needed; verify provider and schema compatibility, ownership, authority, policy and key validity. Reconcile committed outcomes and external effects before resuming retries; retain or re-establish deduplication and prevent replay of settled work. Reapply current revocations, withdrawals, erasures, holds and other obligations using authoritative evidence before protected access resumes. If necessary current evidence cannot be established, hold affected operations rather than revive stale rights or data. Rebuild or reconcile derived representations from approved sources. A successful restore of one store is not proof of installation recovery.

The host coordinates recovery readiness; owners retain migration, integrity, domain reconciliation and lifecycle responsibilities. Verify representative restoration, partial recovery, workload contention, failure isolation and RPO/RTO at installation acceptance. Apply the [Installation Architecture](installation-architecture.md) for deployment responsibility.

## Standards and regulatory guidance

The following references guide **data-owning capabilities and host Infrastructure**, not a non-existent central Persistence service. These are approved standards-selection recommendations, not evidence of implementation conformity, certification or legal applicability. Apply them proportionately to processing purpose, jurisdiction, threat model and provider. Accepted Nuxt Layers ADR-0002/0006/0012, the Capability Standard, OWASP ASVS 5 L2 (L3 for critical operations) and WCAG 2.2 AA remain governing platform floors; an external standard does not silently override a binding ADR.

| Authority / reference | Use within this architecture | Owner / applicability |
|---|---|---|
| [ISO/IEC 27001:2022](../../RESOURCES.md#isoiec-270012022) and [ISO/IEC 27002:2022](../../RESOURCES.md#isoiec-270022022) | Risk-based management and security controls: privileged access, encryption, change control, supplier assurance, incident response | Host/security governance; each source owner implements relevant controls; certification is a **separate** undertaking |
| [ISO/IEC 27040:2024](../../RESOURCES.md#isoiec-270402024) | Specialist storage-security design: media, encryption/key protection, access isolation and lifecycle | Source-owner storage ports and Infrastructure/provider environment |
| [ISO/IEC 27701:2025](../../RESOURCES.md#isoiec-277012025) | Privacy information management, controller/processor responsibilities, information lifecycle | Privacy and Legal Compliance coordinate applicable policy; each source owner implements scoped processing |
| [ISO 22301:2019](../../RESOURCES.md#iso-223012019) | Continuity planning, service recovery objectives, exercises and evidence | Host/Infrastructure operates resilient services; data owners establish acceptable loss/restore and reconciliation objectives |
| [ISO/IEC 27017:2026](../../RESOURCES.md#isoiec-270172026) | Cloud security control guidance for hosted databases and providers | Host/operator and infrastructure supplier; avoid treating certification as an automatic requirement |
| [ISO/IEC 9075:2023](../../RESOURCES.md#isoiec-90752023) (SQL family) | Relational database semantics/portability reference; assess actual PostgreSQL features and documented deviations | Each relational source owner; not a ban on PostgreSQL-specific capabilities or non-SQL stores |
| [UK NCSC Cloud Security Principles](../../RESOURCES.md#uk-ncsc-cloud-security-principles) | Provider assessment, protected data at rest, separation, service resilience and secure disposal | Infrastructure/host and supplier assurance |
| [ICO Guide to Data Security](../../RESOURCES.md#ico-guide-to-data-security) / UK GDPR Articles 5(1)(f), 25 and 32 | Integrity/confidentiality, protection by design, appropriate security and recoverability; complementary retention, lawful erasure and residency obligations apply according to assessed circumstances | Privacy/Legal Compliance establish applicable duties; owning capabilities and host fulfil their assigned measures. Guidance notes pending legal updates, so recheck current law before use |
| [NIST SP 800-53 Rev. 5](../../RESOURCES.md#nist-sp-800-53-rev-5) | Supplementary control catalogue: AC, AU, CP, SC, SI and privacy controls | Security and audit risk-assessment crosswalk, not universally mandatory US federal certification |
| [NIST SP 800-88 Rev. 2](../../RESOURCES.md#nist-sp-800-88-rev-2) | Sanitisation/disposal of physical, virtual and cloud storage media; establish provider-supported verification and backup lifecycle | Infrastructure/provider disposal with source-owner deletion/hold decisions |
| [OWASP ASVS 5.0.0](../../RESOURCES.md#owasp-asvs-500) | Application/server-side access, data protection, input validation and defensible verification criteria | Each source-owner implementation and host-facing service; mandatory project baseline L2 and relevant L3 |
| [W3C WCAG 2.2](../../RESOURCES.md#w3c-wcag-22) Level AA | Accessibility of optional Infrastructure operator screens, not a storage-engine protocol | Infrastructure presentation; preserve existing WAI accessibility, i18n and Theme Manager requirements |
| [PCI DSS 4.0.1](../../RESOURCES.md#pci-dss-401) | Specific controls for stored cardholder data and any system in the payment-card data environment | **Conditional** on actual cardholder-data scope and contractual applicability, with Payment Gateway/owning domain and Legal Compliance determining boundaries |

### Design and acceptance implications

1. **Minimum risk-based baseline:** source owners must document their owned store, tenant/group filtering, RBAC/row security as appropriate, TLS/encryption/key custody, migration/backward-compatibility controls, retention/erasure across copies, outbox consistency and provider-failure behaviour. Infrastructure documents provider trust, least-privilege credentials, backups, restore drills and data region.
2. **Evidence instead of assumed compliance:** each owner defines verifiable security and recovery acceptance, with provenance, applied versions, tested restore outcomes and scoped Audit/Logging/Observability evidence. No ISO certification, PCI attestation, GDPR compliance or successful production recovery is inferred from adopting a reference.
3. **Conditional regulatory rules:** Legal Compliance and Privacy determine applicable UK/EU and sector obligations, jurisdiction, effective date, legal holds and contractual supplier conditions; source owners apply them. No generic Persistence policy engine or global data-deletion operation is created.
4. **Operator presentation:** any datastore health/admin screen is an Infrastructure function accessible only to explicitly authorised **host super-administrators** under INF-02, meeting WCAG 2.2 AA; it cannot expose domain tables or privileged generic SQL.
5. **Version governance:** track the published edition and later amendments at each implementation review; new standards are assessed for relevance instead of automatically becoming new mandatory package dependencies.

<a id="complete-source-commercially-permissive-open-source-technology-selection-22-november-2026"></a>

## Open-source technology selection

**Selection criteria:** Prefer maintained projects with complete public source and OSI-compatible permissive licences. The selected component must permit free commercial deployment, modification and self-hosting. Exclude open-core dependencies, feature-locked community distributions, delayed community-only releases and compulsory proprietary managed control planes. Verify licences, dependencies and releases at the exact pinned revision. Optional paid support does not disqualify a fully free codebase. The shortlist approves candidates unless a governing decision selects standard provision; it does not establish implemented integration or acceptance. ADR-0022 selects the PostgreSQL search facilities.

### Primary minimal stack and placement

| Project / upstream source | Licence | Intended role and choice | Boundary / evidence |
|---|---|---|---|
| [PostgreSQL](../../RESOURCES.md#postgresql) | PostgreSQL License (permissive) | **Default open-source relational engine** operated by host Infrastructure; keep the existing PostgreSQL 18 environment baseline while assessing newly released major versions separately | Complete community source; owner-specific schemas, policies, transactions, RLS and migrations remain with their respective capability |
| [node-postgres / pg](../../RESOURCES.md#node-postgres--pg) | MIT | **Default Node/TypeScript driver** and ADR-0012 `pg`-compatible host pool | Host provides connection; each data-owning capability implements its own published store port |
| [Kysely](../../RESOURCES.md#kysely) | MIT | Preferred **optional** type-safe SQL query builder when a source owner needs one | Internal tool, not a platform-mandated runtime API, business policy engine or schema owner |
| [node-pg-migrate](../../RESOURCES.md#node-pg-migrate) | MIT | Preferred **optional** migration authoring/execution tool per source-owner schema | Capability ships and versions its own migrations; approved host/operator rollout executes them |
| [PgBouncer](../../RESOURCES.md#pgbouncer) | ISC | Optional Infrastructure connection pooler when load/capacity warrants | Host lifecycle; check session/transaction pooling, prepared statements, `SET LOCAL` and transaction assumptions |
| [pgBackRest](../../RESOURCES.md#pgbackrest) | MIT | Preferred Infrastructure backup, PITR and restore candidate | Backups require real restore exercises and source-owner verification; do not assume object-store features replace DB recovery |

### Standard search facilities

Apply ADR-0022 for the mandatory infrastructure provision. Use individual facilities only for justified workloads; qualification remains the Infrastructure owner's responsibility.

| Project / source | Licence | Intended use |
|---|---|---|
| [pgvector](../../RESOURCES.md#pgvector) | PostgreSQL License | Standard provision under ADR-0022; owner-authorised vector indexing only, with permission, lifecycle and invalidation controls |
| pg_textsearch | PostgreSQL License | Standard provision for BM25, subject to exact-version provider acceptance |
| PostgreSQL FTS, pg_trgm, unaccent and ICU | PostgreSQL / applicable permissive Unicode licence | Standard lexical, fuzzy and multilingual search facilities under ADR-0022; verify actual build and dependencies |
### Approved alternatives and narrowly scoped optional extensions

| Project / source | Licence | Use only if justified |
|---|---|---|
| [Postgres.js](../../RESOURCES.md#postgresjs) | Unlicense | Alternative driver; not the ADR-0012 default `pg`-compatible pool, so avoid imposing it on consumers |
| [Drizzle ORM](../../RESOURCES.md#drizzle-orm) | Apache-2.0 | Alternative owner-local SQL/ORM tooling; choose it **instead of**, not automatically alongside, Kysely; assess tooling/dependency licences separately |
| [Apache AGE](../../RESOURCES.md#apache-age) | Apache-2.0 | Optional graph extension for genuine graph workloads; verify exact PostgreSQL-major-version support and source/packaging compatibility |
| [pg_cron](../../RESOURCES.md#pg_cron) | PostgreSQL License | Database-local housekeeping or TTL under Infrastructure/owner policy; not platform Scheduler's business workflow |
| [PGMQ](../../RESOURCES.md#pgmq) | PostgreSQL License | Message Queue's provider choice for PostgreSQL-backed transport; originating capability still owns outbox/events |
| [libpg_query](../../RESOURCES.md#libpg_query) | BSD-3-Clause / PostgreSQL | Optional internal SQL parsing/analysis tools; not a normal query runtime requirement |

### Exclusions and selection safeguards

- **Exclude** software whose required functionality is withheld in proprietary/paid editions, whose public source is materially stale relative to the required production implementation, or whose licence restricts commercial modification/distribution. Do not build the baseline on Neo4j, Redis, Elasticsearch or similar open-core/licensing compromises merely because partial community source exists.
- Prefer the **smallest necessary subset**: PostgreSQL + `pg` is sufficient for many owners. Kysely and migration tooling are deliberate *owner-local* choices; PgBouncer and pgBackRest are *host operating* choices; search, graph, scheduling and queue extensions retain their own capability boundaries.
- Full project source availability **does not imply** all bundled binaries, plugins, fonts, example data, dependencies or third-party hosted services share its licence. Capture exact upstream repository, revision, SPDX and transitive dependency/SBOM evidence, security maintenance, release cadence, supported Node/PostgreSQL versions, and whether any recommended feature depends on a nonfree service.
- **No mandatory universal ORM, migration service, shared DB client SDK or schema registry.** Preserve ADR-0012's documented pool shape, per-owner schema/data responsibility and 50-line Nuxt host composition budget.
- PostgreSQL 18 is the governing baseline under ADR-0022. Assess major upgrades and extension compatibility separately; availability of a new release does not establish a validated production upgrade.
- **Do not select WAL-G as an unqualified all-permissive recommendation:** upstream documents optional LZO support licensed GPL-3.0+. Its core may be Apache-2.0 but the complete selected build and dependency licences must be reviewed. pgBackRest is the simpler fully permissive backup default.
- **Implementation acceptance:** use CI/user-executed integration, privilege isolation, extension compatibility, migration rollback/fail-closed, backup/restore and operational security verification. Selection is not certification or production proof.

## GUI and test-host integration

**No Persistence screens or routes.** Source artefacts present their own business data. Operational infrastructure presentation belongs to Infrastructure under INF-02. Access to actual infrastructure controls requires Domain 1 authority under the [Installation Architecture](installation-architecture.md#2-three-security-domains). Restrict any host-exposed status pages or deep links to explicitly authorised installation super-administrators; they grant no Domain 1 privilege or tenant business-data access. Ordinary users, tenant/group administrators and lesser host administrators cannot access them.

Use the reference application test template identified by ADR-0013 for applicable independent consumer and presentation acceptance. Retrieve its actual accepted revision and configuration before integration; do not assume particular routes or enabled test modes. Any unauthenticated test mode is isolated and must never serve production operations.

| Infrastructure page (proposed, not shipped) | Input via authorised public contracts | Presentation / permitted output |
|---|---|---|
| **Infrastructure overview** (e.g. host-defined `/admin/infrastructure`) | Host provider readiness, checked-at time, region, health/uncertainty | Healthy/degraded/unavailable/**unknown** status and navigation; never claim domain success |
| **Database services** | Version, connection/pool capacity and provider region | Read-only bounded operational inventory, no credentials, raw SQL or domain rows |
| **Schema and migrations** | Per-owner published version prerequisites and verified applied/migration status | Read-only compatible/blocked/failed view; no cross-capability `migrateAll()` |
| **Backups and recovery** | Host backup/restore evidence, RPO/RTO, test result and retention | Verified vs unverified recovery and evidence links; sensitive actions only under recent strong assurance and recorded approvals |
| **Diagnostics / controlled maintenance** (optional) | Independently authorised Logging/Observability/Audit context and specific host maintenance requests | Scoped links or approved pending/completed/failed/unknown workflow; no general table explorer or arbitrary queries |

The host controls its menu and routes. Infrastructure owns its operational interfaces; Theme Manager supplies semantic styling. Enforce server-side authorisation for menus, APIs, deep links and exports. Apply the Presentation Standard for accessibility, responsive design and internationalisation. Redact sensitive facts and report missing or partial evidence accurately. CLI bootstrap and recovery MUST remain usable without a GUI.

## Conceptual acceptance criteria

| Scenario | Expected behaviour and authoritative proof |
|---|---|
| Owner receives a valid provider/tenant-scoped command | Authorised durable source result and atomic owner outbox; result distinguishes commit from pending/unknown |
| Missing provider, wrong region, schema incompatibility or partial migration | Owner refuses unsafe operations; host reports readiness or failure, including uncertainty; no implicit in-memory fallback |
| Tenant A requests tenant B data, including via Reporting/GUI | Denied before disclosure; no sensitive count, unauthorised cross-owner access or parent-admin bypass |
| Duplicate command, outbox relay outage or reordered event | Idempotent owner outcome and eventual replay without duplicate business effects; no exactly-once claim |
| Timeout after possible write | Source reconciles through idempotency/status; Error Normalisation and Logging never assert transaction rollback |
| Privacy erasure collides with hold, cached copies or backup retention | Owner enforces effective constraints, revokes derived views and reports completed/blocked/unknown state with evidence |
| Important security change with mandatory Audit capture | Source emits attributable evidence and honours its approved capture tier; Audit receipt and source commit remain distinct |
| Backup exists but restore test missing/fails | Infrastructure does not assert verified recoverability; source owner validates restored invariants |
| Reporting source facts are incomplete/stale or corrected | Report labels gap/as-of/freshness, reconciles corrections and protects aggregate disclosure |
| Host super-admin opens Infrastructure dashboard | Only authorised scoped provider/status, truthful unknowns and evidence links; no raw business tables |
| Tenant admin or direct URL accesses operations dashboard | Server-side denial, no private metadata leaks, no menu entry |
| Host has no GUI or test template's unauthenticated mode is exposed | Headless recovery still works; production test-mode exposure is prohibited |
| Consumer asks for universal persistence CRUD, global SQL or atomic cross-owner transaction | Explicitly unsupported; use owner public contracts and cross-owner orchestration |

These are **design acceptance requirements**, not executed test results.

<a id="completion-and-implementation-handover"></a>

## Independent acceptance

Persistence remains an architectural boundary, not a separate artefact or public contract. Each data owner establishes the applicable public contract, provider compatibility, licensing/SBOM, tenant isolation, migration, source outbox and restore acceptance against its actual selected providers. Apply the [Artefact Definition](../artefact-definition.md#conceptual-design-completeness-criteria) and governing standards to each software artefact; implementation evidence stays with the owner.

## Architectural relationships

- [infrastructure](../infrastructure/infrastructure/infrastructure-record.md): Infrastructure supplies validated resources and operates provider recovery; source owners validate restored invariants.
- [application-composition](application-composition.md): Host supplies scoped provider connections through documented ports.
- [identity](../capabilities/identity/capability-record.md): Protected owner operations use trusted scope, assurance and access decisions.
- [authentication](../capabilities/authentication/capability-record.md): Protected owner operations use trusted scope, assurance and access decisions.
- [authorisation](../capabilities/authorisation/capability-record.md): Protected owner operations use trusted scope, assurance and access decisions.
- [configuration](../capabilities/configuration/capability-record.md): Effective settings and canonical time semantics remain independently owned.
- [clock](../services/clock/services-record.md): Effective settings and canonical time semantics remain independently owned.
- [privacy](../capabilities/privacy/capability-record.md): Applicable rights, retention, holds and personal-data authority remain separate.
- [legal-compliance](../capabilities/legal-compliance/capability-record.md): Applicable rights, retention, holds and personal-data authority remain separate.
- [profile](../capabilities/profile/capability-record.md): Applicable rights, retention, holds and personal-data authority remain separate.
- [storage](../services/storage/services-record.md): File and byte operations preserve source ownership.
- [media](../capabilities/media/capability-record.md): File and byte operations preserve source ownership.
- [caching](../services/caching/services-record.md): Derived projections, invalidation and erasure do not establish source truth.
- [search](../services/search/services-record.md): Derived projections, invalidation and erasure do not establish source truth.
- [message-queue](../services/message-queue/services-record.md): Transport delivers entries from the originating artefact's outbox without taking ownership of events.
- [error-normalisation](../libraries/error-normalisation/stateless-library-record.md): Independent error, diagnostic, evidence and reporting boundaries; no shared persistence API.
- [logging](../services/logging/services-record.md): Independent error, diagnostic, evidence and reporting boundaries; no shared persistence API.
- [audit](../capabilities/audit/capability-record.md): Independent error, diagnostic, evidence and reporting boundaries; no shared persistence API.
- [reporting](../capabilities/reporting/capability-record.md): Independent error, diagnostic, evidence and reporting boundaries; no shared persistence API.
- [observability](../services/observability/services-record.md): Independent error, diagnostic, evidence and reporting boundaries; no shared persistence API.
