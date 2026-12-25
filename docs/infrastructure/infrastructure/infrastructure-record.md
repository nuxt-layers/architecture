# Infrastructure — canonical infrastructure specification

Infrastructure defines, provisions and maintains the environments in which Nuxt Layers applications operate. Its purpose is reproducible, secure and independently recoverable hosting, from local development to operational deployment.

## 1. Purpose and ownership

**INF-01 — Environment provision.** Infrastructure owns the hosting-environment build standard, provider selection and configuration, deployment manifests, installation and recovery procedures, operational credentials, networking, resource assurance and maintenance. Its authoritative implementation is [nuxt-layers/infrastructure](https://github.com/nuxt-layers/infrastructure). The root [public contract](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) defines supported consumption; exact releases, commands, schemas, technical procedures and execution evidence belong there.

Infrastructure is classified as infrastructure (CLS-15), not a software artefact, Nuxt Layer, application service or generic persistence capability. Its independent operator interfaces must remain usable when the application and its IAM, Scheduler, Workflow and Message Queue are unavailable.

| Responsibility outside Infrastructure | Owner |
|---|---|
| Application assembly, resource binding, initialisation and release of application access | Host composition; Infrastructure nominates the first owner and supplies secure activation prerequisites |
| Business information, schemas, indexes, migrations, transactions, outboxes, queries, tenant authorisation and logical recovery | Each source owner under [Persistence](../../architecture/persistence.md); no global migration, arbitrary SQL or shared business CRUD |
| Application identity, permissions, settings and governed policies | IAM, Configuration and designated policy authorities; no automatic infrastructure authority |
| Time interpretation, civil time zones, business deadlines and monotonic timing | Clock and consuming owners |
| Object semantics, integrity, admission, deletion and logical object recovery | Storage and source owners |
| Hostname claims, site binding, tenant association and trusted request-host resolution | Site Hosting |
| Workflow, schedules, messages, payments, mail, integration and content decisions | Respective artefacts; provider receipts do not establish their business outcomes |
| Application accountability, diagnostic retention and derived health histories | Audit, Logging and Observability; Infrastructure owns technical source evidence and independent operational recovery |
| Legal applicability, privacy rights, holds and commercial entitlements | Legal Compliance, Privacy, policy and source owners |

Apply the [Installation Architecture](../../architecture/installation-architecture.md): one exclusive physical or virtual environment, or exclusive set of environments, per operational installation. Development and acceptance may share appropriately isolated resources only under the non-operational exception. Separate installations never share internal operational stores or credentials. Domain 1 is the infrastructure authority; Domain 2 and Domain 3 have no inherited control of it.

## 2. Functional design and lifecycle

### Supported environments

| Environment | Purpose and approved direction |
|---|---|
| Docker Desktop development | Existing Windows workstation, Linux containers, synthetic data, private networks and loopback-only published endpoints; no additional local expenditure. |
| Native Debian/Coolify local acceptance | Independent Linux environment, production-representative deployment, synthetic DNS and CA/ACME, equivalent scoped roles and negative isolation checks. |
| Coolify production | Self-hosted VPS from any suitable supplier (Hetzner is one example) with S3-compatible application storage or AWS S3, independently provisioned installation, public DNS and reviewed TLS, region and provider assurance. No paid activation before explicit owner approval of the locally demonstrated MVP. |

Use the same public provider semantics across environments, not the same secrets, certificates, volumes or management authority. Native and production deployments have their own configuration and acceptance; Desktop is not their fallback. Production-specific assurance, sizing, data location and recovery must be established independently. Development fixtures and legacy synthetic profiles cannot serve operational data.

### Installation and change

Inventory is read-only. Preparation resolves immutable dependency identities and isolated candidates, producing a revision-bound, resumable plan. Assess those exact candidates for provenance, licensing, vulnerabilities, compatibility and capacity without replacement. Installation requires a clean appropriate target, current assessment, explicit operator approval and independent recovery custody. Provision persistent services, scoped credentials, network boundaries, management and maintenance; distinguish allocation, start, protocol verification and owner acceptance.

Start and stop preserve installation identity and state; quiesce writers and release resources. After interruption, reconcile actual resources and pending operations before admitting affected work. Never delete markers, recreate databases or overwrite keys to bypass recovery. Upgrade through inventory, reconciliation, preparation, rehearsal and explicit application, with compatible migrations, quiescence and owner-reviewed independent restore evidence. A pending upgrade blocks incompatible startup and backup changes. Application PostgreSQL has a staged upgrade procedure; other stateful transitions require separately reviewed migration and recovery. Fresh bootstrap is not upgrade.

Retirement requires preview of exact resources and explicit destruction approval. Revoke credentials and remove only authorised state; preserve independent repositories, keys, required evidence, unrelated resources and host UTC policy unless separately authorised. Confirm disposal or qualify uncertainty.

**INF-03 — Qualified operations.** Desired state is not applied state. Changes progress from proposed to approved, applying and provider-acknowledged, then independently verified, failed, uncertain or compensated; cancellation is permitted only before an irreversible effect or through an approved compensating operation. Bind approval and retries to exact target, revision, operation identity and scope. Conflicting writers are refused; uncertain effects are reconciled rather than blindly retried. An observation may be ready, degraded, unavailable or unknown; freshness and evidence coverage are part of the result.

### Provider facilities

<a id="persistence--approved-provider-and-operations-boundary-22-november-2026"></a>
<a id="persistence-technology-provision-and-approved-selection-safeguards"></a>

| Facility | Required provision and constraints |
|---|---|
| Application persistence | PostgreSQL 18 with durable transactions, owner-specific migration, runtime and diagnostic identities; maintenance authority separately scoped. Provide compatible pooling, UTF-8, ICU, native full-text search, pg_textsearch (BM25), pgvector, pg_trgm and unaccent under ADR-0022; full ICU in the host Node runtime. Provision extensions without creating owner tables, models, indexes or business grants. Apache AGE supports justified graph workloads, PGMQ transport and pg_cron database-local maintenance; LISTEN/NOTIFY is non-durable signalling; UNLOGGED data is regenerable only. PgBouncer is conditional on measured need and compatible session/transaction semantics. |
| Durable execution | Temporal with its own database, schema lifecycle, execution and visibility state, scoped client and worker connectivity, mutually authenticated TLS and signed namespace-scoped credentials. Separate reader, writer and worker authority; renew tokens, rotate certificates and trust through coordinated procedures. No plaintext fallback. Legacy H1 is synthetic-only. Temporal is required when the selected mode requires it, not by every application. |
| Messaging and caching | Durable provider resources for Message Queue; PGMQ preferred for evaluated PostgreSQL transport, NATS JetStream conditional. Native owner-local caching or justified alternative, never a replacement for authoritative persistence. Valkey used by the management plane does not imply an application cache service. |
| Object storage | SeaweedFS S3 locally; S3-compatible storage or AWS S3 in production, with no supplier required, with RustFS fallback only after failed local acceptance and approval. Allocate owner-scoped buckets and credentials; isolate raw provider administration. Support applicable uploads, private/public objects and application-file backup resources, multipart cleanup, lifecycle, presigned access, CORS, integrity, region and negative cross-bucket checks. Application object storage is not infrastructure disaster-recovery custody. Local filesystem is development-only where explicitly supported and is not S3 acceptance evidence. |
| Deployment and ingress | Docker/Compose, Coolify, Traefik, local CoreDNS and synthetic site/CA; production public DNS, ACME or approved PKI. Isolate management database, cache and control network from application data and workflow persistence. Register a management host only after verifying identity and accepting its authority. Preserve management deployment data, backups and SSH identity across restart; do not create a tenant deployment API. Validate exact hostname, authorised target and expected route revision; withdraw routes safely and observe actual route and certificate identity/validity. No initial wildcard custom-domain claim. Check trusted proxy headers, WebSockets, DNS proof, federation peers, webhook replay and SSRF/DNS rebinding protection as applicable. |
| Mail and external connectivity | Mailpit for synthetic SMTP and operator-only inspection, no real recipients or external relay. Zoho CPaaS transactional email is the approved reference for explicitly authorised live acceptance and production, with scoped independent credentials, verified sender DNS, region and mandatory STARTTLS/certificate verification on port 587; business mailboxes excluded. Restrict egress, timeouts, inbound webhooks and external API credentials; no silent fallback from synthetic to live. |
| Acceptance fixtures | Isolated DNS/TLS/ACME, network faults, SMTP authentication failures, OAuth/OIDC, WebAuthn, generic HTTP and webhook/replay, rate-limit and retry fixtures. Support deterministic offline payment simulation and Stripe Sandbox as approved first Integrations reference connector; no live credentials or financial transactions. Other accounting, payroll, marketplace, mapping and notification fixtures only where needed by owner acceptance. |
| Optional processing | Reviewed bounded malware scan/signature update, quarantine, image/media inspection, OCR, document/PDF conversion, reproducible fonts and isolated browser rendering; temporary inputs/outputs are owner-scoped and cleaned up. Apache Jena supports bounded RDF/OWL inference and SHACL validation on owner-supplied data, with no network or unrestricted SPARQL and no second Metadata authority. Collaboration transport and constraint solving are conditional on justified consumer need. Unavailable required processing refuses the affected operation; optional unused profiles need not run. |

Provide only selected resources; do not deploy parallel alternatives by default. Constrain provider workloads, including search, so one owner cannot exhaust another's reserved resources or infer hidden information through ranking, statistics or approximate top-N selection. Shared BM25 corpus statistics and vector ranking are not authorisation boundaries. Search and index ownership, embeddings, grant policy and derived-data correction remain with source owners.

### UTC synchronisation

<a id="reciprocal-invariant--verified-utc-upstream-separate-regional-zone-interpretation-17-november-2026"></a>

**INF-05 — Trusted UTC.** Infrastructure exclusively approves, applies and verifies the shared host UTC source policy (CFG-07). Choose permitted internet UTC sources for trust, resilience, host location and reachability; distinguish national time authorities, authenticated NTS providers and volunteer pools. Use compatible leap/smear semantics, controlled clock discipline, bounded holdover and recovery. Neither tenant preferences nor Configuration selects the shared source. Clock supplies interpretation and formatting where appropriate; its synchronous host instant is not a per-request NTP call.

Desktop uses native Windows Time and an independent authenticated, unsmeared NTS witness. Native NTP authentication is unverified; the witness provides independent quality evidence, not proof of native packet identity. Verify native and container clock bounds, applied policy, authentication, freshness, offset, uncertainty, drift/skew and source failover. Refuse conflicting host policy or domain-managed settings that cannot safely be changed. Publish atomic read-only assurance to explicitly nominated consumers; distinguish the interactive elevated publisher from Docker maintenance and application identities. One publisher only; interruption, malformed or expired evidence and holdover are untrusted by default. Restore original time settings and invalidate evidence on rollback. Native Linux has its own reviewed synchroniser and equivalent assurance requirements.

### Protection and recovery

**INF-04 — Independent recoverability.** Provide separately protected application and Temporal PostgreSQL backup chains and point-in-time recovery using pgBackRest; protect consistent file/configuration exports and object-provider snapshots using restic. Management control data also requires independent protection and verified migration/recovery. Keep repository and key custody independent of the installation and application buckets. A backup on the same physical failure domain demonstrates restoration, not disaster resilience.

- Back up databases without conflating application and workflow stores. Schedule and monitor protected backups independently of application orchestration. File backups require owner-approved consistent exports. Object backups require an approved outage window and stopped, clean provider state, exclusive writer control and exact-provider restart reconciliation. Do not imply cross-store atomicity.
- New protected Desktop database repositories target 14 days with at least two full backups; configured object repositories target 14 days and file repositories 30 days with at least two snapshots per path group. These are development defaults, not production retention policy. Expire only after successful backup, respect holds and active restore readers, retain recovery keys, and do not automatically apply expiry to existing or production repositories.
- Restore to an independent, initially isolated target using exact repository, backup/snapshot identity, compatible provider/image and separately held key. Verify integrity, point-in-time coverage and logical owner correctness; reconcile revocations, erasure, derived state, cross-owner consistency and applicable holds before promotion. No automatic promotion or overwrite of the source. Report incomplete restoration and uncertain coverage, preserving evidence.
- Automate bounded token renewal, database backup, configured file/object backup, certificate renewal and redacted monitoring using scoped infrastructure control, not application Scheduler or additional unrestricted control authority. Reconcile interrupted maintenance and missing prerequisites; a completed backup is not proof of restore, a written certificate is not proof of live TLS and a healthy container is not business readiness.

### Operational records and limits

Infrastructure owns installation inventory, immutable dependency/plan identities, applied provider configuration, credential allocation and rotation records, scoped resource descriptors, maintenance configuration, recovery references, operation markers and source observations. These persist independently of application records. Protect generation and revision changes against concurrent writers; use atomic publication for consumer observations, preserve pending recovery markers and reject inconsistent state. Derived status is rebuildable from authoritative provider observations; it expires rather than becoming a substitute for source evidence.

Set approved environment-specific CPU, memory, disk, process, connection, storage and workload budgets; measure against available capacity, including maintenance and recovery overhead. Bound requests, subprocesses, input size, timeouts and concurrency; isolate expensive operations and fail or defer safely under pressure. Reserve resources for essential recovery and protect against disk exhaustion, pool exhaustion, restart loops and denial of service. Establish measurable provider readiness age, convergence, response/throughput, renewal lead time, backup frequency, RPO and RTO in the selected operational profile before reliance; do not invent a universal target or infer production sizing from local fixtures.

## 3. Public interfaces

The independently consumable interface is the root [Infrastructure contract](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md), its versioned environment catalogue, schemas and operator procedures. These define actual input validation, command options, output formats, limits and connection endpoints. No TypeScript package, general management HTTP API or Nuxt dependency is implied. The conceptual operations below describe the approved responsibilities; their names are semantic identifiers, not invented exports.

### Operator operations

All mutations require Domain 1 authority, valid scope, current prerequisites and applicable approval; reads disclose only authorised information. Semantic operation names below describe the conceptual contract, not additional implemented exports. Exact CLI arguments, modes and limits are in the public contract.

| Operation | Input | Qualified result |
|---|---|---|
| Inventory / ReadInfrastructureStatus / ReadQualifiedConstraints | Installation, profile, resource scope | Read-only inventory, compatibility, limits and redacted observations; absent evidence unknown |
| Prepare / Assess | Accepted revision, target profile, reviewed dependency identities and budgets | Immutable plan/assessment; accepted candidate, rejected or incomplete; installation unchanged |
| ProposeOperationalChange / ApproveOrCancelChange | Target, revision, change, actor and approval | Approved, cancelled or refused intent; not applied |
| Install / ApplyOrReconcileChange / Start / Stop / Update | Approved plan or installation, expected state, security and recovery prerequisites | Changed/unchanged/pending/failed/uncertain; verify independently |
| Allocate / rotate credentials | Owner, resource, role, profile and scope | Validated scoped descriptor and protected material, or refusal; not acceptance |
| Configure ingress / register management host | Exact hostname, target, port and revision; or fingerprint and protected registration material | Desired route/registration and separately observed applied state |
| ConfigureTimeSynchronisation / publish / restore policy | Policy revision, nominated reader and explicit host-change authority | Applied policy, qualified assurance or restored settings and invalidated evidence |
| RequestBackupRestoreOrRecovery | Scope, repository, backup type/set or snapshot, restore identity, compatible image, custody, outage/quiescence | Receipt, coverage and integrity; logical verification/promotion distinct |
| Maintenance / Verify / IngestProviderEvidence | Selected check or approved scheduled action, resource and provenance | Timestamped qualified observation or failure; no domain effect |
| Retire | Installation, preview, custody and destruction approval | Removed, revoked, retained and unresolved resources |
| Invoke optional processing | Reviewed image, operation, bounded input and independent output location | Bounded output, nonconformance, refusal or failure |

Use scoped provider protocols directly; no invented Infrastructure network service.

### Resource and information contracts

Use [infrastructure.json](https://github.com/nuxt-layers/infrastructure/blob/master/infrastructure.json) and its schema to select an environment at one repository revision. Follow the selected manifest, connection schema and acceptance register at that revision. An uncatalogued environment has no inferred connection settings. The Desktop manifest is [infrastructure-consumer.json](https://github.com/nuxt-layers/infrastructure/blob/master/desktop/contracts/infrastructure-consumer.json).

| Resource / model | Required information and semantics |
|---|---|
| Environment catalogue / manifest | Schema version, classification, authority, unique environment/resource identifiers, declared or uncatalogued status, referenced manifests/schemas, supported scope, endpoints, networks, allocation and operations, acceptance IDs. Infrastructure is source; declaration is not readiness. |
| Application PostgreSQL | Resource `application-postgresql`; one owner schema and separate migration/runtime/diagnostic descriptors. Required schema, host, port, database, user and password fields defined by [database-owner.schema.json](https://github.com/nuxt-layers/infrastructure/blob/master/desktop/contracts/database-owner.schema.json). Host supplies runtime only to ordinary operations; never bootstrap credentials. |
| Temporal | Resource `temporal`; owner, Reader/Writer/Worker role, namespace, address, server name, CA/certificate/key/token file references, all required by [temporal-consumer.schema.json](https://github.com/nuxt-layers/infrastructure/blob/master/desktop/contracts/temporal-consumer.schema.json). Protect paths/material, reload tokens, coordinate certificate changes. Separate provider database inaccessible to application consumers. |
| Object storage | Resource `object-storage`; endpoint, region, path-style flag, bucket, access key identifier and secret access key as defined by [object-owner.schema.json](https://github.com/nuxt-layers/infrastructure/blob/master/desktop/contracts/object-owner.schema.json). Desktop allocates one scoped bucket and credential per allocation identity; no global administrator grant. Storage binds four independent role allocations as specified below. |
| SMTP | Resource `smtp`; environment-scoped endpoint/port, synthetic restriction or independently approved live transport and protected credentials; SMTP acceptance is not delivery. Mail inspection is not an application endpoint. |
| Ingress / DNS / management | Resources `ingress`, `dns`, `coolify`; authorised exact routes and revisions, target, explicit CA trust and resolver context, management host identity, operator-only control. Verify negotiated TLS and actual routing, not merely desired state. |
| Ontology / processing | Resource `ontology`; prepared compatible image or explicit reviewed archive, schema/data/shapes Turtle files (each at most 4 MiB), isolated execution, nonconformance distinguished from execution failure (exit 2 for ontology nonconformance). Optional processing accepts bounded regular files and an empty independent output location; exact tool/limits in the operator contract. |
| UTC assurance | Resource `utc-assurance`; [utc-assurance.schema.json](https://github.com/nuxt-layers/infrastructure/blob/master/desktop/contracts/utc-assurance.schema.json) defines required schema version, environment/host identity, desired/applied policy revisions, requested sources, actual native/witness source, native/witness authentication, synchronised/degraded/holdover/unavailable state and reason, observation/validity/last-trusted times, ages in seconds, native/container offsets and uncertainty in milliseconds, drift/skew in ppm, leap policy and trusted flag. Unknown measurements may be null as specified. Check provenance, expiry, consistency and domain thresholds; trusted flag alone is insufficient. |
| Operator administration | Resource `operator-web-administration`; ten local operator endpoints and their provider-specific credentials, trust and access controls; not application connections. |
| Installation / operation / recovery evidence | Installation/resource identity, source and revision, requested and applied state, actor/approval where relevant, observation time, result, coverage and limitations, recovery identity and verified checkpoint where relevant. Scope to the originating provider and retain protected references rather than copying secrets or domain records. |

Identifiers are unique within their owning installation/resource namespace; versioned descriptors are validated before use. Connection details and credential fields are server-side sensitive values, not public catalogue contents. Evidence timestamps are UTC instants with explicit quality; use Clock's applicable interpretation contract without making provider bootstrap depend on it. Configuration, secret and backup identities remain distinct. Invalidate obsolete descriptors on rotation, retirement or incompatible revision; do not consume unverified or expired evidence. No cross-owner authority is inferred from a shared endpoint.

### Storage resource binding

The [Storage specification](../../services/storage/services-record.md#infrastructure-resource-binding) owns the role-aware provider contract. Infrastructure supplies individual object-resource allocations; each has an installation-scoped allocation identity, a bucket and a credential authorised for that bucket. A technical allocation identity is not a new business owner or tenant.

For each selected Storage instance, the host binds exactly one independently allocated resource to each required role:

| Role | Required provider behaviour |
|---|---|
| uploads | Private staging; one-day object expiry and incomplete multipart cleanup; authorised signed PUT and required origin/header policy |
| private | Private objects; scoped reads/writes and signed delivery |
| public | Public read of published objects only; no anonymous listing or writes |
| backup | Private application-file backup; owner-approved retention and recovery, distinct from infrastructure disaster recovery |

The binding is a required four-entry map keyed by these role identifiers. Each entry identifies its allocation, endpoint, provider region, addressing mode, bucket and protected credential reference; the published provider schema defines concrete types and values. All allocations must belong to the selected installation and approved data region, have distinct buckets, valid role policies and usable scoped credentials. A provider's region label is not proof of geographic residency. Reject missing, duplicate, mismatched, unverified or overprivileged bindings before affected operations. Credentials may be distinct; a shared credential is permissible only where its verified scope is limited to the authorised installation resources. Never use operator credentials or combine unrelated allocations to evade isolation.

Desktop supports repeated independent allocations using its existing object-owner command and schema (for example, separate allocation identities for the four roles). It does not publish a four-bucket credential or a role-aware Storage API. The host supplies descriptors through Storage's public configuration; Storage owns routing, cross-role copy and failure reconciliation. Infrastructure retains provisioning, provider policy and readiness; the host does not implement an S3 adapter or gain direct access to application bytes. Allocation does not establish public-read policy, lifecycle support or provider acceptance; verify actual capabilities and deny affected modes if unavailable.

### External protocols, evidence and portability

Use the native published protocols for PostgreSQL, Temporal, S3, SMTP, DNS, HTTP(S), ACME, SSH and applicable provider administration. Apply provider authentication, validation, scoped operations, protocol status and supported compatibility. No additional generic HTTP routes, REST error envelopes, business event bus, subscriptions or domain outbox are required for this infrastructure specification. Provider-specific HTTP routes remain their owners' contract; application HTTP routes remain application-owned.

Export/import is limited to protected plans, configuration and evidence where authorised, scoped resource descriptors, consistent backups and independent restoration. Validate identities, compatible versions, integrity, region and scope; return confirmed, rejected or uncertain effects and reconcile before reuse. Never export raw credentials in diagnostic reports or treat a provider snapshot as a portable business-data contract.

Approved operational facts (InfrastructureChangeCommitted, InfrastructureIncidentChanged and SanitisedOperationalSummary) identify verified change, qualified incident or minimised source observation. They are conceptual evidence exchanges, not claimed implemented event exports. Bind resource, installation, source, revision, observation time, outcome and correlation to the evidence; retain replay-safe identity where exchanged asynchronously. Audit receives high-risk change, approval, break-glass and recovery evidence through its own accepted intake where composed; Logging receives bounded redacted diagnostics, Observability receives qualified measurements. Transport acknowledgement is not a durable Audit receipt or proof of operational effect. Local protected evidence and recovery remain independent when these application services are unavailable; required independent accountability must be established before a controlled action is accepted.

### Failure semantics

Existing commands and provider protocols report their actual failure status. The following stable conceptual codes and canonical Error Normalisation categories classify failures for any future composed interface; they are not emitted CLI codes. Do not parse exception prose as a machine contract.

| Code (prefix infrastructure.) | Category | Meaning; outcome; retry |
|---|---|---|
| invalid-input | invalid | Invalid input, scope, path or schema; rejected; no |
| unauthenticated | unauthenticated | Missing/invalid identity; rejected; no |
| access-denied | forbidden | Scope, authority or approval missing; rejected; no |
| conflict | conflict | Stale revision, competing writer or pending reconciliation; rejected/uncertain; conditional |
| incompatible | invalid | Unsupported provider, version, plan or protocol; rejected; no |
| not-configured | unavailable | Required resource, profile or custody absent; rejected; conditional |
| unavailable | unavailable | Provider or resource inaccessible; failed/uncertain; conditional |
| untrusted | forbidden | Failed integrity, certificate, policy or UTC assurance; rejected; no |
| limit-exceeded | throttled | Capacity or execution budget exceeded; rejected/failed; conditional |
| nonconformant | invalid | Required validation/acceptance condition unmet; rejected; no |
| timed-out | unavailable | Deadline elapsed; timed_out/uncertain; conditional |
| operation-failed | internal | Observed operation failed; failed/uncertain; conditional |
| outcome-unknown | unclassified | Effect or recovery not established; unknown/uncertain; unknown |

Message keys equal full codes; only safe resource, operation and non-sensitive limit/reason parameters may be disclosed under source authority. Retry is advisory; reconcile uncertain effects before replay, never infer non-commitment. Map through the designated Error Normalisation contract where a software interface is composed; use generic safe fallback for unknown mappings. Native commands remain independent of application libraries; a uniform emitted catalogue or new CLI format is not authorised by this reconciliation.

## 4. Roles, permissions and data protection

**INF-02 — Restricted infrastructure authority.** All management commands, provider dashboards, reports, exports, status, maintenance, time changes and recovery interfaces are Domain 1 only. OS/infrastructure-managed identity is primary; explicit appointment, strong authentication, scoped elevation and independent approvals for sensitive actions are required. A Domain 2 super-administrator, tenant administrator or ordinary user has no implied infrastructure privilege. Domain 2 may receive separately authorised application-level readiness information only; it is neither an operator session nor permission to inspect business data. Non-human consumers use separate scoped credentials.

| Authority | Permitted scope |
|---|---|
| Domain 1 operator | Authorised inventory and diagnostics; approved provision, changes, credentials, backup, restore and retirement; separate approval where required |
| Provider operator identity | Only the relevant native provider duties; Temporal browser operator read-only; no global application impersonation |
| Owner migration/runtime/diagnostic identity | Explicitly allocated schema or other resource role; runtime cannot own tables or bypass RLS; diagnostic access narrowly bounded |
| Temporal Reader/Writer/Worker and object owner | Namespace/role or bucket only; no other owner, provider control or bootstrap authority |
| Approved assurance reader | Read-only nominated observation, no clock, Docker, credential or administrative authority |

Enforce permissions at actual CLI, OS, network and provider boundaries, not just navigation. Prevent application access to private persistence, management, security, mail inspection and raw object networks; restrict loopback exposure, trusted proxy identity, credential relays and administrative sessions. Separate migration, runtime, diagnostics and recovery; no arbitrary cross-owner queries or automatic tenant authority. Revoke and rotate credentials on compromise, expiry, owner removal and retirement.

Use reviewed immutable images, source provenance, SBOM, vulnerability and licence assessment, least privilege, bounded workloads, secret isolation, encrypted transport and storage appropriate to risk, hardened OS/network, controlled updates, and independent recovery material. No secrets in Git, client bundles, process diagnostics or unprotected evidence. Enforce data region across primary, derived and backup stores, and provider assurance under ADR-0014 before use and annually. Protect operator identifiers and operational personal data; minimise collection, restrict retention/disclosure, honour holds and approved disposal, and record uncertain legal constraints for the responsible authority. Source owners establish logical erasure and restore replay; Infrastructure supplies the technical capability and qualified outcome. Do not grant Domain 1 business rights merely because technical access is possible.

<a id="cryptographic-technology-and-implementation-candidates"></a>

Apply ADR-0020 and Security Standard §8. Infrastructure supplies secure entropy, maintained native TLS/SSH/provider cryptography, protected secret and key custody, rotation, revocation, historical verification and compromise recovery. Assess actual negotiated algorithms, interoperability, downgrade, long-lived confidentiality, quantum migration, side channels, dependencies and resource cost. Prefer native Node crypto, Web Crypto and OpenSSL for applicable primitives; conditional candidates for gaps include noble post-quantum/ciphers/hashes/curves and liboqs; independently held threshold recovery may evaluate shamir-secret-sharing or reviewed alternatives. @quxtech/pqc-crypto and @digital-defiance/secrets-ts remain conditional candidates; hardware/PKCS#11 only after risk-based approval, no local purchase. Application cryptographic choices and durable keys remain with their owners and the Cryptographic library contract. No bespoke handshake, unverified downgrade or universal algorithm availability claim.

Maintain attributable change, privilege, recovery, incident and security evidence independently of the application. Distinguish local records, diagnostics and accepted Audit custody; protect evidence against unauthorised modification, maintain independently held checkpoints where required, and do not assert proof against complete administrator compromise.

## 5. Dependencies and composition

Apply [ADR-0012 DEP-01–08](../../decisions/ADR-0012-trivial-composition.md#mandatory-dependencies-and-provider-neutrality-29-november-2026), ADR-0002/0006/0014/0022. Infrastructure depends on the selected OS/container runtime, reviewed providers, protected storage, networking, trust and operator authority. Optional profiles in §2 require their providers only when selected; unavailable mandatory resources block affected work. Bootstrap, maintenance and recovery must not depend on application packages.

Host composition resolves the accepted environment catalogue and consumer requirements, verifies readiness and binds explicitly provisioned resources through published server-side ports. The host coordinates initialisation, migration order and shutdown; owners ship migrations and establish compatibility. No consumer provisions infrastructure, imports private scripts as runtime APIs, shares administrative credentials or substitutes ephemeral state. The Nuxt composition budget applies to consuming software, not installation scripts.

| Public cooperation | Exchange |
|---|---|
| Persistence / Search | Scoped pool and compatible facilities; owner migration/workload requirements and logical evidence |
| Temporal Gateway / Scheduler | Secured scoped Temporal execution through Gateway; owner handlers, Scheduler operation ledger and schedules; Workflow and Process interact indirectly through Scheduler. |
| Message Queue | Independent selected message-transport resource; no Temporal dependency. |
| Storage | Four role-bound scoped S3 allocations (§3); Storage selects the correct role connection and verifies object semantics, lifecycle and logical recovery |
| Site Hosting | Authorised exact-host plan/withdrawal; revision-matched route/TLS observations |
| Clock / Configuration | Host instant and UTC evidence; Clock interpretation, permitted application settings only |
| Mailer / Integrations | Approved synthetic or explicitly live resources; owner delivery, retry and merchant scope |
| Audit / Logging / Observability | Scoped technical evidence, diagnostics and measurements; independently authorised redacted Reporting/Notifications summaries |
| Privacy / Legal Compliance | Applicable region, transfer, retention and hold constraints; unresolved mandatory constraints block operations |

The versioned catalogue, selected manifest and provider schemas are canonical. Infrastructure owns these configuration groups; their exact fields, bounds and defaults belong to the implementation.

| Group | Logical types, scope and activation |
|---|---|
| Installation | Environment/installation IDs, revision, immutable dependencies, platform and resource budgets; required per plan |
| Resource/network | Resource/owner IDs, endpoint, role, region, secret/trust references and network binding; required per selected resource, explicit allocation |
| UTC | Source list, leap policy, quality/freshness bounds, reader and revision; required for trusted UTC, explicit activation |
| Protection | Repository/key references, coverage, schedule/window, retention, holds, restore target and RPO/RTO; required for operational protection, explicitly enabled file/object profiles, Desktop defaults in §2 |
| Maintenance | Job selection, identities, recurrence, timeout and observation age; disabled when unconfigured, missing required protection not healthy |
| External/processing | Profile, provider version, region, protocol/trust, budgets and live approval; synthetic by default in development |

Validate before activation, distinguish desired/effective revisions, preserve recovery state and reject incompatible changes. Select maintained complete-source commercially usable software; prefer permissive OSI-compatible licences, exclude required feature-locked/proprietary control planes, review exact dependencies and system-utility exceptions. Keep version/compatibility, provider exit, backup portability and assurance evidence in the implementation repository.

### Integration and acceptance boundaries

The role binding in §3 resolves the conceptual Storage relationship without changing Infrastructure. Storage's existing single-credential, four-bucket public configuration cannot consume the independently scoped Desktop allocations. Storage owns the required implementation and public-contract reconciliation before integration; ST-01 and ST-02 remain outstanding until actual provider policies, role credentials and recovery are verified. No host workaround or Infrastructure change is required by this conceptual resolution.

Native Debian and production VPS environments remain uncatalogued; their independent discovery and acceptance must precede consumption. Temporal on PostgreSQL 18 requires explicit compatibility acceptance, not assumed upstream support. Live email activation, credential rotation, owner recovery, UTC publisher lifecycle/failover and complete composed installation retain their assigned gates.

Native CLI and provider interfaces remain the actual contract; the semantic failure and evidence vocabulary in §3 does not imply new implemented interfaces. If a software mapping or optional workspace is selected, its owning public contract and acceptance must precede use. No material conceptual responsibility or interface decision remains unresolved within the defined Infrastructure scope; the specified integration and operational conditions are not passes or waivers.

## 6. Presentation, help and internationalisation

### Development provider administration

Provide native or officially supported development web administration for all selected providers: Coolify, Mailpit, pgAdmin, Valkey Admin, Traefik Dashboard, SeaweedFS Admin/Filer/Master/Volume and Temporal Web UI. Each is Domain 1 only and uses its provider's authorised session and least-privilege identity. Local HTTPS uses explicit local CA trust except the existing loopback Coolify onboarding boundary. Isolate raw storage, mail inspection, management and workflow persistence from application networks. Temporal UI uses a dedicated read-only operator identity; consumer namespaces remain separate. Verify actual authorised operations, denied access, direct-network bypass refusal, TLS, credential renewal and restart continuity. Do not enable an unsafe interface; keep its acceptance outstanding. No equivalent public production exposure follows.

<a id="persistence-operator-presentation"></a>

### Optional Infrastructure workspace

A separately approved reusable Domain 1 workspace may complement headless procedures; host owns navigation/placement (illustrative /admin/infrastructure), Infrastructure owns views and controls. No separate Persistence dashboard or mandatory GUI.

| View | Information and actions |
|---|---|
| Overview/resources | Provider inventory, region, utilisation, compatibility and qualified readiness |
| Deployment/database | Approved revision diff, versions and owner-published migration compatibility; no arbitrary SQL or global migration |
| Backup/recovery | Coverage, integrity, retention, RPO/RTO evidence and approved scoped operations |
| Time | Desired/applied policy, authentication, quality, expiry, controlled changes and recovery |
| Incidents/evidence | Scoped redacted history, diagnostics/accountability links and rotation status, not secrets |

Enforce §4 for every entry, query, command, link and export. Apply Presentation Standard, WCAG 2.2 AA and approved UI/theme contracts to the elected workspace: responsive navigation, context, keyboard/focus, safe confirmation/cancellation and distinct loading, empty, denied, stale, failed and uncertain states. No custom framework requirement for native administration.

**Help:** Published Infrastructure operator instructions cover operations, security, evidence and recovery; native provider help is provider-owned. An elected workspace contributes ADR-0011 operator-only contextual help for overview, deployment, backup, recovery, time and incidents, covering controls and failures in British English and supported locales, version-aligned and redacted. No application help dependency for bootstrap.

**Internationalisation:** Native provider locales remain provider-owned; machine identifiers and CLI contract output are stable. An elected workspace contributes British English and supported locale messages using stable infrastructure.status.*, infrastructure.action.*, infrastructure.confirm.*, infrastructure.error.* and infrastructure.evidence.* keys, typed safe resource/state/time/count/limit parameters, designated formatting, accessible wording, direction and British English fallback. Application resource contribution is not applicable to native-only/headless operation.

## 7. Acceptance criteria

Apply the [development protocol](../../../CONTRIBUTING.md), relevant Security, Privacy, Engineering and Presentation Standards and accepted ADRs. These are outcome requirements, not executed checks.

<a id="docker-desktop-development-readiness-29-november-2026"></a>

Infrastructure development readiness, artefact integration and complete installation acceptance are distinct. Use the selected revision's [deferred acceptance register](https://github.com/nuxt-layers/infrastructure/blob/master/desktop/contracts/deferred-acceptance.json) for resource gate IDs, accountable owners and procedures. Deferred gates are not waived; do not allocate permanent consumers or activate backup/deployment profiles merely to establish development readiness. The owner-maintained register and implementation evidence establish actual acceptance, not this conceptual specification.

| Gate | Required evidence and acceptance outcome |
|---|---|
| G2 — operational implementation | Published catalogue/schema, contract, selected manifests, scoped provision, status, lifecycle, recovery and maintenance procedures agree. Validate exact versions, environment identity, input constraints and failure semantics; no private consumer dependency or fabricated readiness. INF-01–05. |
| G3 — independent installation | Reproducible reviewed preparation, assessment, install, restart, stop, reconciliation and guarded retirement; preserve existing resources and management persistence. Reject conflicting engine, plan, privilege, revision and network context. Prove bounded capacity, supply-chain controls, failure isolation and recovery with the selected providers. Desktop INF-01, SEC-01, SEC-02, INF-ADMIN-01. |
| G3 — infrastructure recovery and UTC | Demonstrate separate backup custody, verified independent restore, retention guards, interruption recovery and accurate status; qualify recovery coverage and RPO/RTO. Verify native/witness quality, protected read-only evidence, expiry, source withdrawal/failover, rollback, publisher continuity and denial of clock/control privilege. UTC-01 where applicable. |
| G3 — independent consumer resources | Allocate and exercise real scoped DB roles, migrations, search/ICU, workload isolation, Temporal auth/reload/rotation, S3 semantics/denial, synthetic SMTP, isolated ontology and applicable processing. Refuse missing, unsafe or incompatible providers; validate no cross-owner or raw-control bypass. For Storage, verify all four role bindings, bucket-specific credentials, denial of cross-role access by individual credentials, private/public policies, staging expiry, multipart/signing, cross-role copy and recovery; deny incomplete or incompatible bindings. Resource gates DB-01, DB-SEARCH-01, WF-01/02, ST-01/02, ML-01, ONT-01, SH-01 require respective source-owner participation; ML-LIVE-01 only before approved live activation. |
| G3 — operational interfaces | Verify all ten local operator interfaces, authentication, provider permissions, TLS and restart continuity. For an elected workspace, independently verify authorised real operations, denial, accessible navigation, help/messages, responsive interaction and truthful stale/unknown views; absence does not impair CLI recovery. |
| G4 — complete installation | Host supplies real public bindings, establishes initial authority, verifies exact route/TLS and live renewal, real consumer credential lifecycle, owner logical recovery, independent backup custody, live schedules, monitoring and restart of deployed application. APP-01–04 and all applicable resource gates. No inferred success from component health. |
| Operational deployment | Before operational use establish exclusive environment, approved provider region/assurance, real protocol and cryptographic compatibility, actual capacity and recovery objectives, secure external connectivity, retained evidence and independent restore. Local failure blocks production; local success does not prove production acceptance or authorise paid activation. |

Infrastructure is not a software artefact: a conceptual artefact.json, generated software-artefact index entry, package exports, shared domain schema, generic application API, domain outbox and mandatory Nuxt workspace are not applicable. Its public discovery and provider contracts, technical procedures and independent environment acceptance are applicable instead.
