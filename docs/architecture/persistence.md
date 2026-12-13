# Persistence

**Summary:** Each stateful artefact owns its information and the means of keeping it correct and recoverable. The host supplies compatible infrastructure; it does not own the artefact's data.

Apply ADR-0002, ADR-0006, ADR-0012, ADR-0015, ADR-0022 and the Security and Privacy Standards.

## Purpose, decisions and authority

PERS-01–03 establish that persistence is an architectural responsibility, not a software artefact. Document persistence here, not in the software artefact catalogue. There is no separate persistence service, public API or GUI.

Each owner controls its authoritative store, schema, migrations, indexes, transactions, public store interfaces, outbox where applicable, retention, erasure and storage register. The host and infrastructure authority supply scoped connections, credentials, region, deployment, capacity and recovery facilities.

Keep private schemas and credentials separate. Do not introduce shared business tables, private cross-owner SQL, cross-owner foreign keys, a global migration runner or a mandatory ORM. Derived stores remain subject to source correction, access, retention and erasure.

## Published database read interfaces

Direct typed calls remain the default for domain operations. ADR-0022 permits versioned, read-only database interfaces where co-location or bulk access justifies them. Such an interface is a public contract, not access to private storage.

The source owner defines its schema and version, allowed columns, purpose, scope, current access, disclosure, limits, compatibility and snapshot/change/withdrawal behaviour. Its migrations manage the interface. Consumers do not manage the source's tables.

The host approves the consumer and supplies separate, least-privilege server-side credentials. Grant only the named interface: no underlying private tables, arbitrary privileged queries, writes, schema creation or elevated roles. For PostgreSQL review ownership, execution rights, row security, search paths, grants and security-barrier behaviour against the selected version.

Enforce current source disclosure and tenant/group, field, region and purpose restrictions before information leaves the interface. Ingestion authority is not end-user authority. Refuse unknown or untrusted scope.

Declare required co-location and provider/version compatibility. An alternative public interface is justified only where needed; no mandatory distributed mode. Bound queries, concurrency, paging and timeouts. Provide consistent snapshots and change positions or an equivalent reconciliation method.

Verify access, private-table and write denial, revocation, compatibility, concurrent changes, failure and workload isolation. Record the interface and derived storage in the relevant threat model and storage register. Preserve installation independence.

## Distributed public input and output contracts

The source owner validates commands, access, policy, expected revisions and idempotency. It publishes authorised reads, committed facts, migration requirements and recovery invariants, and qualifies uncertain outcomes.

The host supplies compatible, scoped resources and qualified readiness and recovery evidence. Consumers use approved public interfaces and own their derived representations and checkpoints.

Apply [Information architecture](information.md) for shared meanings and Security Standard §16 for store and outbox controls. No shared persistence API is created.

## Durable multi-owner execution

A transaction protects one owner's authoritative state. Do not share write transactions across owners. A multi-owner operation is not globally atomic merely because it uses a queue or durable coordination.

Identify the owner of the initiating obligation, each participating authority and the owner of coordination state. Consume the designated durable execution or delivery contracts where required; do not duplicate them or make them prerequisites of simple immediate operations.

Define the prerequisites, operation identity, expected revisions, reservations, commit/release rules, causal order, expiry, deadlines and retry responsibility. Persist accepted work and required dispatch intent before confirming durable acceptance. Commit source state and its required outbox together.

Use recoverable work claims and design for lost responses, duplicate or reordered messages, interrupted work and uncertain external effects. Bound retries, deduplicate effects and prevent indefinite event feedback. Preserve initiating and executing authority; revalidate current requirements when executing. Do not claim exactly-once delivery.

Distinguish accepted, reserved, committed, partial, failed and unknown outcomes. Reconcile uncertain commitment with the source before repeating consequential work. Record outstanding obligations and their owners. Completion requires the necessary confirmed results.

Where necessary, define authorised compensation such as release, refund or reversal, including failure of compensation and irreversible effects. Compensation is a new business operation, not rollback of another owner's transaction. Preserve original facts and expose safe status and recovery interfaces.

Verify competing reservations, duplicate delivery, interruption between commit and delivery, lost responses, partial completion, cancellation and recovery where applicable. Use representative multi-owner journeys for integrated acceptance.

## Source outcomes and independent evidence

A provider error, diagnostic receipt, evidence custody acknowledgement, transport receipt or derived report does not establish the source's transaction outcome.

Required accountable evidence must be captured in accordance with the Security Standard and governing policy; where applicable, hold or refuse the affected operation. Independent diagnostic or delivery failure does not reverse an already committed operation. The source owner reconciles uncertainty.

## Security, privacy, provider and recovery controls

Apply Security Standard §16 and the Privacy Standard. Enforce server-side current access, least privilege, tenant/group isolation, protected credentials, encrypted connections and backups, and appropriate non-bypass row security. Preserve personal-data ownership, the credential-identifier exception, retention, holds, erasure and region requirements under ADR-0005 and ADR-0006.

PostgreSQL is the accepted relational baseline; justified other stores are permitted. A shared cluster within an installation may contain independently owned stores. Provider neutrality means compatibility with the approved contract, not an arbitrary technology.

The owner declares requirements and authors migrations. The host provisions verified resources and performs the approved rollout. Block unsafe writes if resources or schema versions are incompatible or a migration is incomplete.

Never substitute temporary state for mandatory persistence. Explicitly isolated test fixtures follow ADR-0012 DEP-05 and cannot establish operational or real-provider acceptance. Report stale derived state, incomplete evidence and uncertain remote commitment accurately.

## Shared capacity and coordinated recovery

The installation operator budgets connections, CPU, memory, I/O, storage, network and workers against selected workloads. Each artefact declares and enforces its own connection, concurrency, query/job size, timeout and retry limits. Monitor contention and prevent secondary workloads or noisy tenants from exhausting primary capacity. Scale workers or separate deployment only where justified.

Agree recovery point and recovery time objectives. Coordinate databases, object storage, durable work, outboxes, delivery checkpoints, security/key material and derived state. Use consistent recovery points or explicitly reconcile differences.

Where needed, stop affected writers and external effects before restore. Verify schemas, providers, ownership, authority, policy and keys. Reconcile commitments and external effects before retries resume; prevent replay of settled work.

Reapply current revocations, withdrawals, erasures and holds before protected access resumes. If required current evidence is missing, hold the affected operation. Rebuild or reconcile derived state from approved sources.

The host coordinates recovery; owners verify restored invariants and their own business state. A backup or successful restore of one store is not proof of installation recoverability.

## Technology provision and operational controls

The infrastructure specification owns technology selection, qualification and operator presentation. Preserve ADR-0022's approved technology provision. Apply the [Engineering Standard](../standards/engineering-standard.md#owner-local-database-tooling) and [storage security and regulatory guidance](../standards/security-standard.md#19-storage-security-regulatory-and-continuity-guidance). No independent persistence runtime or screens.

## Conceptual acceptance criteria

Demonstrate owner-local atomic state and outbox, scoped read interfaces, missing or incompatible resource refusal, safe migration, current access, lifecycle enforcement, duplicate and uncertain-result reconciliation, workload isolation and coordinated restore against recovery objectives. Apply the acceptance gates and owner contracts; architecture approval is not recovery evidence.
