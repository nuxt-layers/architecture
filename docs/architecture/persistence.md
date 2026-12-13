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

The source owner validates scoped commands, expected revisions, idempotency and applicable policy; supplies authorised queries, committed facts, migration requirements and recovery invariants; and qualifies uncertain outcomes. The host/Infrastructure supplies compatible scoped connections, provider and migration prerequisites, readiness, operational capacity and qualified backup/restore evidence. Approved consumers use only source-authorised public read models, events or published SQL interfaces, maintain their own derived state and reconcile withdrawals. Source commitment, transport custody, accountable evidence and consumer effect are distinct. Apply [Information architecture](information.md) for common command, query, event, context, provenance and error semantics; apply [Security Standard §16](../standards/security-standard.md#16-data-stores) for access and atomic outbox requirements. No shared Persistence API or global migration operation.

## Durable multi-owner execution

Owner-local transactions protect authoritative state; do not share write transactions across private schemas. A multi-owner operation is not globally atomic merely because it uses asynchronous calls, a queue or a workflow. Identify the owner of the initiating business obligation, the participating authorities and the owner of durable coordination. Use the designated Workflow contract when durable multi-stage coordination is required and the message transport where recoverable delivery is justified; do not duplicate their reusable functions. Each participant retains its business rules, transactions and authoritative result.

Define prerequisites, expected revisions, reservation/commit/release semantics where required, stable operation and idempotency identities, causal ordering, expiry, deadlines and retry responsibility. Persist the accepted work and required dispatch intent before acknowledging durable acceptance. Use atomic source-state/outbox changes when notifying other owners; use recoverable claims, deduplication and idempotent effects, with documented handling of duplicates, reordering, interrupted work and uncertain external outcomes. Do not claim exactly-once delivery. Resolve unknown commitment from the authoritative source before repeating consequential effects; propagate the initiating and executing authority and revalidate current requirements at execution.

Distinguish request acceptance, reservation, execution, committed outcome, partial completion, failed/unknown state and reconciliation. Record outstanding obligations and their owner; completion requires the actual necessary authoritative results. Define authorised compensating business operations (release, reversal, refund or corrective action as applicable), including failure of compensation and irreversible effects. A compensation is not a rollback of another owner's transaction. Preserve original facts and provenance. Expose safe status and recovery operations through public contracts; clients need not hold open a request for lengthy work. No mandatory queue or Workflow dependency for simple immediate operations.

Verify concurrency, competing reservations, duplicate messages, crash between commit and delivery, lost response, uncertain external effect, partial completion, compensation failure, cancellation and recovery where applicable. Select representative multi-owner journeys at integrated acceptance; do not treat a transport receipt, Promise resolution or workflow completion as proof of business commitment.

<a id="reciprocal-capability-relationships"></a>
<a id="error-normalisation-logging-audit-and-reporting"></a>

## Relationships between capabilities

The [Infrastructure specification](../infrastructure/infrastructure/infrastructure-record.md) and host supply scoped resources and qualified recovery. Each source owner controls its authoritative state, lifecycle, migrations, source outbox and disclosure. Provider errors, diagnostic intake, Audit custody, transport acknowledgement and Reporting results never determine source transaction commitment. Apply [Information architecture](information.md) and [Responsibility boundaries](responsibility-boundaries.md) for owner and consumer semantics. Required accountable evidence may block or hold the affected operation under governing policy; independent delivery or diagnostic failure must not invent a domain outcome.

## Security, privacy, provider and recovery controls

- **Security:** Apply ASVS 5 Level 2 and applicable Level 3 controls for critical flows. Use per-owner database roles, encrypted connections and backups, protected secrets and keys, and least privilege. Prevent tenant/group inference and authorise every protected read or write on the server. Where appropriate, use non-bypass PostgreSQL row security and transaction-local tenant context. Never trust an unsanitised client-supplied tenant label.
- **Privacy:** privacy-by-design, lawful purpose, scoped retention, holds and erasure across derived copies/backups under assessed effective policy. Privacy/Legal Compliance own legal interpretation; technical architecture alone is not certification or GDPR compliance. Authentication retains its approved credential-ID exception.
- **Provider neutrality:** PostgreSQL is the default relational store, but justified polyglot storage is permitted. The host may share a cluster while keeping private schemas or deploy independent databases. No proprietary SaaS, platform-wide ORM, direct vendor SDK in owner public contracts or automatic extra datastore is required.
- **Deployment:** owner declares requirements → host provisions validated least-privilege resources/region → approved rollout applies owner-authored migrations → schema/tenant/isolation/readiness checks → operate, monitor, back up and **test restore** → reconcile source/outbox state on recovery. A partially applied migration blocks unsafe writes; backups without restore exercises are not proven recoverable. Agree and measure RPO/RTO for each deployment; distinguish desired, observed and unknown status.
- **Failure:** missing/wrong-version/wrong-region provider fails closed, with in-memory fallback only in explicit local/test mode. Mark remote-commit uncertainty, stale caches and incomplete event/audit/report coverage; do not invent durability or exactly-once distributed delivery.

## Shared capacity and coordinated recovery

The installation owner budgets shared database connections, CPU, memory, I/O, storage, network and worker capacity against selected artefact requirements. Each artefact declares applicable workload, connection/concurrency limits, bounded query and job sizes, timeouts, retry/backpressure behaviour and capacity needs; enforce its own limits. Infrastructure and host configure scoped resource allocations and monitor actual contention. Prevent bulk indexing, reporting, background work or noisy tenants from exhausting capacity needed by primary operations. Use bounded queues, controlled retries, failed-work isolation and backlog/age monitoring; scale workers or separate deployment only where justified by measured requirements. No universal pool size, quota or service split is prescribed.

Installation recovery coordinates authoritative databases, object storage, durable execution, outboxes, transport checkpoints, security/key material and relevant derived state. Define recovery objectives and consistent recovery points or explicit reconciliation of differing points. Fence or quiesce affected writers and external effects before restoring where needed; verify provider and schema compatibility, ownership, authority, policy and key validity. Reconcile committed outcomes and external effects before resuming retries; retain or re-establish deduplication and prevent replay of settled work. Reapply current revocations, withdrawals, erasures, holds and other obligations using authoritative evidence before protected access resumes. If necessary current evidence cannot be established, hold affected operations rather than revive stale rights or data. Rebuild or reconcile derived representations from approved sources. A successful restore of one store is not proof of installation recovery.

The host coordinates recovery readiness; owners retain migration, integrity, domain reconciliation and lifecycle responsibilities. Verify representative restoration, partial recovery, workload contention, failure isolation and RPO/RTO at installation acceptance. Apply the [Installation Architecture](installation-architecture.md) for deployment responsibility.

<a id="standards-and-regulatory-guidance"></a>
<a id="established-standards-and-regulatory-guidance--approved-conceptual-mapping-22-november-2026"></a>
<a id="open-source-technology-selection"></a>
<a id="complete-source-commercially-permissive-open-source-technology-selection-22-november-2026"></a>
<a id="primary-minimal-stack-and-placement"></a>
<a id="standard-search-facilities"></a>
<a id="approved-alternatives-and-narrowly-scoped-optional-extensions"></a>
<a id="exclusions-and-selection-safeguards"></a>
<a id="gui-and-test-host-integration"></a>

## Standards, technology and operator presentation

Apply [Security Standard §16](../standards/security-standard.md#16-data-stores) and [storage security and regulatory guidance](../standards/security-standard.md#19-storage-security-regulatory-and-continuity-guidance), the Privacy Standard, and ADR-0002, ADR-0006, ADR-0012 and ADR-0022. Infrastructure owns the [persistence technology provision and selection safeguards](../infrastructure/infrastructure/infrastructure-record.md#persistence-technology-provision-and-approved-selection-safeguards) and [operator presentation](../infrastructure/infrastructure/infrastructure-record.md#persistence-operator-presentation). The [Engineering Standard](../standards/engineering-standard.md#owner-local-database-tooling) owns approved owner-local tooling guidance. No Persistence GUI or independent runtime service.

<a id="completion-and-implementation-handover"></a>
<a id="independent-acceptance"></a>
<a id="architectural-relationships"></a>

## Conceptual acceptance criteria

Demonstrate owner-local atomic mutation and outbox, scoped publication and reads, missing/unsafe provider refusal, migration and compatibility, replay and uncertain-result reconciliation, current access and lifecycle restrictions, shared-capacity isolation and coordinated restore with owner invariants and measured recovery objectives. Verify independently through the applicable acceptance gates and owner contracts. No global CRUD, private cross-owner SQL, global migration or atomic distributed transaction is implied.
