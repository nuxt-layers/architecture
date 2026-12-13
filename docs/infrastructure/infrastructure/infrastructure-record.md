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
| Hetzner/Coolify production | Reference VPS and application S3 provider, independently provisioned installation, public DNS and reviewed TLS, region and provider assurance. No paid activation before explicit owner approval of the locally demonstrated MVP. |

Use the same public provider semantics across environments, not the same secrets, certificates, volumes or management authority. Native and production deployments have their own configuration and acceptance; Desktop is not their fallback. Production-specific assurance, sizing, data location and recovery must be established independently. Development fixtures and legacy synthetic profiles cannot serve operational data.

### Installation and change

- Inventory identifies the exact installation, supported platform, provider versions, resource capacity, networks, persistent volumes, security baseline and existing state without changing it.
- Preparation resolves reviewed immutable image and dependency identities, builds isolated candidates where necessary, and records a revision-bound plan and resumable preparation evidence. Assessment checks those exact candidates for provenance, licensing, vulnerabilities, compatibility and capacity without silently replacing them. Reject mismatched, incomplete, stale or unsafe plans.
- Installation requires a clean appropriate target, explicit approval, current assessment, scoped operator authority and independent recovery custody. Provision services and their persistent state, secure credentials, network boundaries, management and maintenance. Distinguish allocation, service start, protocol verification and owner acceptance. Do not automatically initialise application ownership or declare business readiness.
- Start and stop preserve the installation identity and owned persistent state. On interruption, reconcile actual resources and pending operations before admitting affected work. Do not remove markers, recreate databases, overwrite keys or reprovision an existing installation to bypass recovery. Gracefully stop writers and release resources where possible.
- Upgrade uses inventory, reconciliation, preparation, rehearsal and explicit application. Verify source and destination versions, quiescence, independent recovery, compatible migrations and owner-reviewed restore evidence before replacement. A pending upgrade blocks incompatible startup and backup changes. Application PostgreSQL is the implemented staged upgrade scope; other stateful transitions require separately reviewed migration and recovery procedures. Fresh-install bootstrap must never be used as an upgrade.
- Retirement is distinct from install and update: preview exact owned resources, obtain explicit destruction approval, stop operations, revoke credentials and remove only authorised state. Preserve independent recovery repositories, keys, required evidence, unrelated resources and host UTC policy unless separately authorised. Confirm disposal or qualify uncertainty.

**INF-03 — Qualified operations.** Desired state is not applied state. Changes progress from proposed to approved, applying and provider-acknowledged, then independently verified, failed, uncertain or compensated; cancellation is permitted only before an irreversible effect or through an approved compensating operation. Bind approval and retries to exact target, revision, operation identity and scope. Conflicting writers are refused; uncertain effects are reconciled rather than blindly retried. An observation may be ready, degraded, unavailable or unknown; freshness and evidence coverage are part of the result.

### Provider facilities

<a id="persistence--approved-provider-and-operations-boundary-22-november-2026"></a>
<a id="persistence-technology-provision-and-approved-selection-safeguards"></a>

| Facility | Required provision and constraints |
|---|---|
| Application persistence | PostgreSQL 18 with durable transactions, owner-specific migration, runtime and diagnostic identities; maintenance authority separately scoped. Provide compatible pooling, UTF-8, ICU, native full-text search, pg_textsearch (BM25), pgvector, pg_trgm and unaccent under ADR-0022; full ICU in the host Node runtime. Provision extensions without creating owner tables, models, indexes or business grants. Apache AGE supports justified graph workloads, PGMQ transport and pg_cron database-local maintenance; LISTEN/NOTIFY is non-durable signalling; UNLOGGED data is regenerable only. PgBouncer is conditional on measured need and compatible session/transaction semantics. |
| Durable execution | Temporal with its own database, schema lifecycle, execution and visibility state, scoped client and worker connectivity, mutually authenticated TLS and signed namespace-scoped credentials. Separate reader, writer and worker authority; renew tokens, rotate certificates and trust through coordinated procedures. No plaintext fallback. Legacy H1 is synthetic-only. Temporal is required when the selected mode requires it, not by every application. |
| Messaging and caching | Durable provider resources for Message Queue; PGMQ preferred for evaluated PostgreSQL transport, NATS JetStream conditional. Native owner-local caching or justified alternative, never a replacement for authoritative persistence. Valkey used by the management plane does not imply an application cache service. |
| Object storage | SeaweedFS S3 locally; Hetzner S3 reference production provider, with RustFS fallback only after failed local acceptance and approval. Allocate owner-scoped buckets and credentials; isolate raw provider administration. Support applicable uploads, private/public objects and application-file backup resources, multipart cleanup, lifecycle, presigned access, CORS, integrity, region and negative cross-bucket checks. Application object storage is not infrastructure disaster-recovery custody. Local filesystem is development-only where explicitly supported and is not S3 acceptance evidence. |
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

All mutations require scoped Domain 1 authority, valid input, an approved target and current applicable prerequisites. Read operations expose only authorised, minimised information. Exact command parameters and supported modes are published by Infrastructure; the following are the required semantic input/output boundaries.

| Operation | Inputs and preconditions | Result and certainty |
|---|---|---|
| Inventory / ReadInfrastructureStatus / ReadQualifiedConstraints | Selected installation/profile; authorised resource scope | Read-only inventory, compatibility, redacted provider/status and observed limits; missing evidence unknown |
| Prepare / Assess | Accepted source revision, target profile, resolved dependencies and budgets | Immutable plan/assessment identity; accepted candidate, rejected or incomplete; no installed-state change |
| ProposeOperationalChange / ApproveOrCancelChange | Target, expected revision, change, actor/approval reference; applicable independent approval | Approved, cancelled or refused intent; not applied evidence |
| Install / ApplyOrReconcileChange / Start / Stop / Update | Approved plan or existing installation identity, expected state, reviewed security and recovery prerequisites | Scoped changed/unchanged/pending/failed/uncertain effects, evidence and reconciliation requirements; verify separately |
| Allocate or rotate resource credentials | Owner, resource/role, approved profile, credential scope and explicit authority | Validated scoped connection descriptor, protected credential material or refusal; allocation is not acceptance |
| Configure ingress / register management host | Exact hostname, target alias/port, revision, approved operation; or host fingerprint and protected registration material | Desired route or management registration and independently observed applied state; reject stale/unapproved target |
| ConfigureTimeSynchronisation / publish / restore time policy | Approved source policy/revision, reader identity, explicit host-change authority | Applied policy and qualified assurance; restore prior settings, invalidate obsolete evidence |
| RequestBackupRestoreOrRecovery | Scope, approved repository/profile, backup type or snapshot/set/restore identity, compatible image and protected custody; required outage/quiescence | Backup/check/restore receipt, coverage, integrity and qualification; logical verification/promotion distinct |
| Maintenance / verification / provider evidence | Explicit selected check or scheduled approved action, resource and expected provenance | Redacted timestamped observation, actual check outcome, unknown or failure; no change to domain records |
| Retire | Exact installation identity, preview, retention/custody conditions and explicit destruction approval | Scoped removal/revocation evidence, retained resources and unresolved effects |
| Invoke optional processing | Reviewed image, authorised input/output location, operation, bounded resources; ontology inputs as required | Bounded output or nonconformance/refusal/failure; no owner data mutation |

Prepare, assess, install, update, status, verify, backup, restore and retire are operator CLI responsibilities. Provider protocols are used directly through scoped connections, not proxied through an invented Infrastructure service. The published contract also defines more specific resource allocation, rotation, maintenance and verification entry points.

### Resource and information contracts

Use [infrastructure.json](https://github.com/nuxt-layers/infrastructure/blob/master/infrastructure.json) and its schema to select an environment at one repository revision. Follow the selected manifest, connection schema and acceptance register at that revision. An uncatalogued environment has no inferred connection settings. The Desktop manifest is [infrastructure-consumer.json](https://github.com/nuxt-layers/infrastructure/blob/master/desktop/contracts/infrastructure-consumer.json).

| Resource / model | Required information and semantics |
|---|---|
| Environment catalogue / manifest | Schema version, classification, authority, unique environment/resource identifiers, declared or uncatalogued status, referenced manifests/schemas, supported scope, endpoints, networks, allocation and operations, acceptance IDs. Infrastructure is source; declaration is not readiness. |
| Application PostgreSQL | Resource `application-postgresql`; one owner schema and separate migration/runtime/diagnostic descriptors. Required schema, host, port, database, user and password fields defined by [database-owner.schema.json](https://github.com/nuxt-layers/infrastructure/blob/master/desktop/contracts/database-owner.schema.json). Host supplies runtime only to ordinary operations; never bootstrap credentials. |
| Temporal | Resource `temporal`; owner, Reader/Writer/Worker role, namespace, address, server name, CA/certificate/key/token file references, all required by [temporal-consumer.schema.json](https://github.com/nuxt-layers/infrastructure/blob/master/desktop/contracts/temporal-consumer.schema.json). Protect paths/material, reload tokens, coordinate certificate changes. Separate provider database inaccessible to application consumers. |
| Object storage | Resource `object-storage`; endpoint, region, path-style flag, bucket, access key identifier and secret access key as defined by [object-owner.schema.json](https://github.com/nuxt-layers/infrastructure/blob/master/desktop/contracts/object-owner.schema.json). Desktop allocates one scoped bucket per owner; no global administrator grant. |
| SMTP | Resource `smtp`; environment-scoped endpoint/port, synthetic restriction or independently approved live transport and protected credentials; SMTP acceptance is not delivery. Mail inspection is not an application endpoint. |
| Ingress / DNS / management | Resources `ingress`, `dns`, `coolify`; authorised exact routes and revisions, target, explicit CA trust and resolver context, management host identity, operator-only control. Verify negotiated TLS and actual routing, not merely desired state. |
| Ontology / processing | Resource `ontology`; prepared compatible image or explicit reviewed archive, schema/data/shapes Turtle files (each at most 4 MiB), isolated execution, nonconformance distinguished from execution failure (exit 2 for ontology nonconformance). Optional processing accepts bounded regular files and an empty independent output location; exact tool/limits in the operator contract. |
| UTC assurance | Resource `utc-assurance`; [utc-assurance.schema.json](https://github.com/nuxt-layers/infrastructure/blob/master/desktop/contracts/utc-assurance.schema.json) defines required schema version, environment/host identity, desired/applied policy revisions, requested sources, actual native/witness source, native/witness authentication, synchronised/degraded/holdover/unavailable state and reason, observation/validity/last-trusted times, ages in seconds, native/container offsets and uncertainty in milliseconds, drift/skew in ppm, leap policy and trusted flag. Unknown measurements may be null as specified. Check provenance, expiry, consistency and domain thresholds; trusted flag alone is insufficient. |
| Operator administration | Resource `operator-web-administration`; ten local operator endpoints and their provider-specific credentials, trust and access controls; not application connections. |
| Installation / operation / recovery evidence | Installation/resource identity, source and revision, requested and applied state, actor/approval where relevant, observation time, result, coverage and limitations, recovery identity and verified checkpoint where relevant. Scope to the originating provider and retain protected references rather than copying secrets or domain records. |

Identifiers are unique within their owning installation/resource namespace; versioned descriptors are validated before use. Connection details and credential fields are server-side sensitive values, not public catalogue contents. Evidence timestamps are UTC instants with explicit quality; use Clock's applicable interpretation contract without making provider bootstrap depend on it. Configuration, secret and backup identities remain distinct. Invalidate obsolete descriptors on rotation, retirement or incompatible revision; do not consume unverified or expired evidence. No cross-owner authority is inferred from a shared endpoint.

### External protocols, evidence and portability

Use the native published protocols for PostgreSQL, Temporal, S3, SMTP, DNS, HTTP(S), ACME, SSH and applicable provider administration. Apply provider authentication, validation, scoped operations, protocol status and supported compatibility. No additional generic HTTP routes, REST error envelopes, business event bus, subscriptions or domain outbox are required for this infrastructure specification. Provider-specific HTTP routes remain their owners' contract; application HTTP routes remain application-owned.

Export/import is limited to protected plans, configuration and evidence where authorised, scoped resource descriptors, consistent backups and independent restoration. Validate identities, compatible versions, integrity, region and scope; return confirmed, rejected or uncertain effects and reconcile before reuse. Never export raw credentials in diagnostic reports or treat a provider snapshot as a portable business-data contract.

Approved operational facts (InfrastructureChangeCommitted, InfrastructureIncidentChanged and SanitisedOperationalSummary) identify verified change, qualified incident or minimised source observation. They are conceptual evidence exchanges, not claimed implemented event exports. Bind resource, installation, source, revision, observation time, outcome and correlation to the evidence; retain replay-safe identity where exchanged asynchronously. Audit receives high-risk change, approval, break-glass and recovery evidence through its own accepted intake where composed; Logging receives bounded redacted diagnostics, Observability receives qualified measurements. Transport acknowledgement is not a durable Audit receipt or proof of operational effect. Local protected evidence and recovery remain independent when these application services are unavailable; required independent accountability must be established before a controlled action is accepted.

### Failure semantics

Operator commands and native protocols report their actual failure status; the following stable conceptual identifiers classify failures for documentation and any future composed normalisation. They are not claims that existing PowerShell commands emit these codes. Do not parse exception prose as a machine contract.

| Code | Category / meaning | Outcome and retry |
|---|---|---|
| infrastructure.invalid-input | Validation; invalid profile, scope, schema, path or limit | Rejected; correct input |
| infrastructure.access-denied | Permission; identity, scope, approval or trust missing | Rejected; no automatic retry |
| infrastructure.conflict | Conflict; stale revision, competing writer, incompatible target or pending reconciliation | Rejected or uncertain; reconcile first |
| infrastructure.incompatible | Configuration; unsupported version, provider, plan, image or protocol | Rejected; correct compatibility |
| infrastructure.not-configured | Configuration; required resource, profile, custody or credential absent | Rejected/unavailable; establish prerequisite |
| infrastructure.unavailable | Dependency; provider inaccessible or required resource unavailable | Unavailable or uncertain; bounded retry only if safe |
| infrastructure.untrusted | Security; failed integrity, identity, certificate, policy or UTC quality | Refused/degraded; restore verified trust |
| infrastructure.limit-exceeded | Resource; capacity, input or execution budget exceeded | Rejected/degraded; adjust approved budget |
| infrastructure.nonconformant | Validation; ontology or provider acceptance condition not met | Confirmed nonconformance; correct source or prerequisite |
| infrastructure.operation-failed | Internal/dependency; observed operation failed | Failed or partial; inspect evidence before retry |
| infrastructure.outcome-unknown | Uncertainty; effect or recovery not established | Unknown; reconcile, never blindly replay |

For these conceptual definitions the message key is the code; safe parameters are resource identifier, operation and non-sensitive limit or reason classification only. Use generic safe failure if unmapped; detailed diagnostics stay in protected operator custody. No caller-facing error may assert absence of an effect without evidence. A composed software interface must use the designated Error Normalisation contract and its accepted categories, message and disclosure rules, rather than inventing a second error service. Standalone native operator commands do not depend on the application library. A uniform emitted error catalogue is not defined by the current operator contract; no new CLI error format is authorised by this design reconciliation.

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

Apply [ADR-0012 DEP-01–08](../../decisions/ADR-0012-trivial-composition.md#mandatory-dependencies-and-provider-neutrality-29-november-2026), [ADR-0002](../../decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md), ADR-0006, ADR-0014 and ADR-0022. Infrastructure depends on the selected OS/container runtime, compatible providers, protected storage, networking, approved trust and operator authority. Optional processing, workflow, external transport and other profiles depend on their selected reviewed providers only when required; their absence cannot silently weaken a mandatory consumer mode. Bootstrap, monitoring and recovery must not depend on application packages or a running application.

Host composition reads the accepted catalogue, resolves the selected environment, checks the consumer's infrastructure requirements, obtains explicitly provisioned resources and binds the consumer's published ports using trusted server-side configuration. Each artefact owns its domain operations, provider-independent contract and failure handling; no consumer provisions resources, imports private infrastructure scripts as runtime APIs, shares administrative credentials or reproduces provider management. The host coordinates initialisation, migration order and shutdown; source owners ship migrations and establish compatibility. The host releases ordinary access only after required results and authority are confirmed. The Nuxt composition budget applies to consuming software artefacts, not infrastructure installation scripts.

| Exchange | Binding and failure rule |
|---|---|
| Persistence and Search | Host supplies owner-scoped pool and compatible extension/runtime capabilities; source owner supplies migration and workload requirements. Missing/incompatible mandatory resource blocks affected operation. |
| Temporal Gateway, Workflow, Scheduler and Message Queue | Host supplies scoped execution, worker or transport connections; owners control handlers, operation ledger, schedules, delivery and business state. No shared business registry or plaintext fallback. |
| Storage | Host supplies S3 resources and custody policy; Storage/source owner verifies object semantics and logical recovery. No default filesystem substitution. |
| Site Hosting | Owner supplies authorised exact-host plan/withdrawal; Infrastructure returns revision-matched route/TLS observations. No activation on desired state alone. |
| Clock and Configuration | Host supplies native instant and qualified UTC observation; Clock interprets, Configuration retains permitted application settings only. Infrastructure governs synchroniser policy. |
| Mailer and Integrations | Host supplies approved synthetic or explicitly live external resources and scoped credentials; owners control delivery, retry, merchant scope and business outcomes. |
| Audit, Logging, Observability | Public, scoped evidence exchanges when composed; independent infrastructure maintenance continues without them, with local protected evidence and qualified failures. Reporting and Notifications may consume separately authorised redacted summaries; no direct provider control. |
| Privacy / Legal Compliance | Host obtains applicable region, retention, transfer and hold constraints from responsible authorities; unresolved mandatory constraints block affected operations. |

The public environment catalogue and its referenced schema are canonical. Infrastructure owns these configuration groups; implementation manifests and procedures define exact field names, required values, defaults and validation at the selected revision.

| Configuration group | Logical types, scope and activation |
|---|---|
| Installation and image selection | Environment and installation identity, approved revision, immutable provider/image and dependency references, platform, CPU/memory/disk/network budgets; required per selected plan. Unknown or incompatible values block provisioning. |
| Resource/network and credentials | Resource/owner identifiers, scoped endpoint/role/region, secret references, trust and network bindings; required for each selected resource, explicit operator allocation, no production defaults from Desktop. Rotate and revoke through approved procedures. |
| Time | Approved sources, compatible leap policy, quality and freshness bounds, nominated reader, policy revision; required for trusted UTC, apply explicitly and validate observations. |
| Backup/recovery | Repository and independent key references, coverage, schedule/window, retention/holds, restore target and recovery objectives; required for operational protection, explicitly enabled file/object profiles, development defaults in §2. No key in public configuration. |
| Maintenance/monitoring | Selected jobs, distinct identities, timeouts, observation age, limits and approved recurrence; disabled when unconfigured; required missing protection is not healthy. |
| External providers and processing | Selected provider/profile, source versions, region, protocol/trust, resource bounds and approved live activation; synthetic by default in development, no implicit live enablement. |

Validate configuration before activation, distinguish desired/effective revisions, preserve prior state for safe recovery and publish only redacted observations. Reconcile incompatible changes rather than silently migrating or applying stale approvals. Select maintained complete-source commercially usable software; prefer OSI-compatible permissive licences, avoid required proprietary or feature-locked control planes, assess exact dependencies and any system-utility exceptions. Provider candidates are not proof of accepted releases. Keep version/compatibility, provider exit, backup portability and security evidence in the Infrastructure repository.

### Unresolved integration boundaries

The current Desktop object-owner contract allocates one scoped bucket; the current Storage public contract expects four named buckets. The host must not invent a compatible allocation, share an administrator credential or bypass Storage. Establish the approved resource binding before that integration is accepted. Native Debian and Hetzner are not catalogued in the current public discovery contract; no settings may be inferred. Temporal on PostgreSQL 18 requires explicit compatibility acceptance; the selected provider baseline is not a claim of upstream support. Live email activation, live credential rotation, owner recovery, UTC publisher lifecycle/failover and complete composed installation remain subject to their assigned acceptance gates.

The current root contract publishes CLI and provider interfaces, not a uniform machine-readable operational error catalogue or the idealised general change/event interfaces in §3. Those semantic requirements do not establish additional implemented entry points. Actual normalised exchange mappings and any independently composed dashboard require an approved contract before consumption. No architecture restructuring or implementation changes are implied.

## 6. Presentation, help and internationalisation

### Development provider administration

Provide native or officially supported development web administration for all selected providers: Coolify, Mailpit, pgAdmin, Valkey Admin, Traefik Dashboard, SeaweedFS Admin/Filer/Master/Volume and Temporal Web UI. Each is Domain 1 only and uses its provider's authorised session and least-privilege identity. Local HTTPS uses explicit local CA trust except the existing loopback Coolify onboarding boundary. Isolate raw storage, mail inspection, management and workflow persistence from application networks. Temporal UI uses a dedicated read-only operator identity; consumer namespaces remain separate. Verify actual authorised operations, denied access, direct-network bypass refusal, TLS, credential renewal and restart continuity. Do not enable an unsafe interface; keep its acceptance outstanding. No equivalent public production exposure follows.

<a id="persistence-operator-presentation"></a>

### Optional Infrastructure workspace

A separately approved reusable operator workspace may complement, never replace, headless procedures. Its host owns navigation and route placement (illustrative /admin/infrastructure); Infrastructure owns qualified operational views and controls. Do not expose a separate Persistence dashboard or make an application dashboard necessary for recovery. The workspace is optional and not asserted shipped by the current contract.

| View | Information and actions |
|---|---|
| Overview and resources | Read scoped provider inventory, region, utilisation, compatibility, observed time and readiness; distinguish unknown, stale and degraded from healthy. |
| Deployment / database | Approved plan and revision diff, provider versions, owner-published migration compatibility and failure details; no arbitrary SQL, business rows or global migration action. |
| Backup and recovery | Snapshot/restore coverage, integrity, retention and qualified RPO/RTO evidence; approved scoped operations with confirmation, approval and uncertain outcomes. |
| Time synchronisation | Desired/applied policy, source/authentication, clock quality, expiry and recovery; controlled changes only through the operator contract. |
| Incidents and evidence | Scoped redacted status, history and approved links to independent diagnostics/accountability; secret rotation status, not credentials. |

Every entry, query, command, deep link and export is checked at the server/provider boundary against §4. Provide accessible responsive navigation, visible context, keyboard/focus management, safe confirmation/cancellation, and explicit loading, empty, denied, stale, failed and uncertain states. Apply the [Presentation Standard](../../standards/presentation-standard.md), WCAG 2.2 AA, approved theme and reusable UI contracts where the optional application workspace is composed. No custom GUI framework requirement for native administration.

**Help:** Infrastructure owns operator instructions, recovery, security and evidence interpretation in the published operator documentation. Native provider help remains provider-owned. If the optional application workspace is composed, contribute contextual operator-only help under ADR-0011 with stable contexts for overview, deployment, backup, recovery, time and incidents, initial British English, version-aligned and translated with supported workspace locales. Cover safe actions, failure and recovery; do not disclose protected configuration. Application help aggregation is not a bootstrap dependency.

**Internationalisation:** Native provider messages/locales belong to their providers; CLI contract output and machine identifiers remain stable, not localised for parsing. If the optional workspace is selected, Infrastructure owns its British English message resources and corresponding supported locale variants under ADR-0011: stable infrastructure.status.*, infrastructure.action.*, infrastructure.confirm.*, infrastructure.error.* and infrastructure.evidence.* families; safe typed resource/state/time/count/limit parameters, localised dates and units via designated formatting contracts, accessible text, direction and British English fallback. No raw provider exceptions in interface messages. Application resource contribution is not required in headless/native-only operation.

## 7. Acceptance criteria

Apply the [development protocol](../../../CONTRIBUTING.md), relevant Security, Privacy, Engineering and Presentation Standards and accepted ADRs. These are outcome requirements, not executed checks.

<a id="docker-desktop-development-readiness-29-november-2026"></a>

Infrastructure development readiness, artefact integration and complete installation acceptance are distinct. Use the selected revision's [deferred acceptance register](https://github.com/nuxt-layers/infrastructure/blob/master/desktop/contracts/deferred-acceptance.json) for resource gate IDs, accountable owners and procedures. Deferred gates are not waived; do not allocate permanent consumers or activate backup/deployment profiles merely to establish development readiness. The owner-maintained register and implementation evidence establish actual acceptance, not this conceptual specification.

| Gate | Required evidence and acceptance outcome |
|---|---|
| G2 — operational implementation | Published catalogue/schema, contract, selected manifests, scoped provision, status, lifecycle, recovery and maintenance procedures agree. Validate exact versions, environment identity, input constraints and failure semantics; no private consumer dependency or fabricated readiness. INF-01–05. |
| G3 — independent installation | Reproducible reviewed preparation, assessment, install, restart, stop, reconciliation and guarded retirement; preserve existing resources and management persistence. Reject conflicting engine, plan, privilege, revision and network context. Prove bounded capacity, supply-chain controls, failure isolation and recovery with the selected providers. Desktop INF-01, SEC-01, SEC-02, INF-ADMIN-01. |
| G3 — infrastructure recovery and UTC | Demonstrate separate backup custody, verified independent restore, retention guards, interruption recovery and accurate status; qualify recovery coverage and RPO/RTO. Verify native/witness quality, protected read-only evidence, expiry, source withdrawal/failover, rollback, publisher continuity and denial of clock/control privilege. UTC-01 where applicable. |
| G3 — independent consumer resources | Allocate and exercise real scoped DB roles, migrations, search/ICU, workload isolation, Temporal auth/reload/rotation, S3 semantics/denial, synthetic SMTP, isolated ontology and applicable processing. Refuse missing, unsafe or incompatible providers; validate no cross-owner or raw-control bypass. Resource gates DB-01, DB-SEARCH-01, WF-01/02, ST-01/02, ML-01, ONT-01, SH-01 require respective source-owner participation; ML-LIVE-01 only before approved live activation. |
| G3 — operational interfaces | Verify all ten local operator interfaces, authentication, provider permissions, TLS and restart continuity. For an elected workspace, independently verify authorised real operations, denial, accessible navigation, help/messages, responsive interaction and truthful stale/unknown views; absence does not impair CLI recovery. |
| G4 — complete installation | Host supplies real public bindings, establishes initial authority, verifies exact route/TLS and live renewal, real consumer credential lifecycle, owner logical recovery, independent backup custody, live schedules, monitoring and restart of deployed application. APP-01–04 and all applicable resource gates. No inferred success from component health. |
| Operational deployment | Before operational use establish exclusive environment, approved provider region/assurance, real protocol and cryptographic compatibility, actual capacity and recovery objectives, secure external connectivity, retained evidence and independent restore. Local failure blocks production; local success does not prove production acceptance or authorise paid activation. |

Infrastructure is not a software artefact: a conceptual artefact.json, generated software-artefact index entry, package exports, shared domain schema, generic application API, domain outbox and mandatory Nuxt workspace are not applicable. Its public discovery and provider contracts, technical procedures and independent environment acceptance are applicable instead.
