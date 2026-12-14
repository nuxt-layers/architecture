# Audit

**Summary:** Audit preserves and verifies accountable evidence of significant actions, decisions and outcomes. It provides trustworthy evidence custody, review and disclosure without assuming authority over the events it records.

## 1. Purpose and ownership

Audit is a platform capability for evidence producers, authorised auditors, evidence custodians and security, privacy and compliance officers. It provides independent, durable, tamper-evident custody of attributable assertions and the means to establish what was recorded, when, by whom, under which conditions, and with what degree of assurance.

Audit owns the evidence catalogue, admission and custody receipts, accepted assertions, integrity commitments, source coverage assessments, evidence reviews, preservation and disposition, disclosure records and qualified attestations. It operates independently of its optional presentation and external evidence services.

| Outside Audit | Responsible owner |
|---|---|
| Meaning, authoritative outcome, capture obligations and durable emission of a source event | Originating artefact |
| Identity, standing, authentication, access decisions and procedural approval | Designated IAM, policy and procedure owners |
| Legal applicability, lawful basis, rights and binding preservation constraints | Legal Compliance, Privacy and accountable governing authorities |
| Operational diagnostics, traces, metrics and wider analytics | Logging, Observability and Reporting |
| Transport, scheduling, file custody, document rendering and general investigations | Message Queue, Scheduler, Storage, Export and respective investigation or domain owners |

An Audit receipt establishes custody, not factual truth, permission, procedure completion, domain success, transport delivery, legal admissibility or compliance. Audit never changes a source owner's record, duplicates its event history, reads its private persistence or creates a universal business event schema. A review finding concerns evidence, not the source decision. Routine telemetry, indiscriminate user surveillance and unrestricted copies of source content are excluded.

Apply the [Architecture](../../standards/architecture-standard.md), [Capability](../../standards/capability-standard.md), [Security](../../standards/security-standard.md), [Privacy](../../standards/privacy-standard.md), [Identity and Access](../../standards/identity-and-access-standard.md), [Engineering](../../standards/engineering-standard.md), [Composition](../../standards/composition-standard.md) and [Presentation](../../standards/presentation-standard.md) Standards; [Information](../../architecture/information.md), [Persistence](../../architecture/persistence.md) and [Installation Architecture](../../architecture/installation-architecture.md). The following design retains the approved AUD-01–11 directions.

## 2. Functional design and lifecycle

### Evidence catalogue and capture (AUD-01, AUD-02, AUD-09)

Register source-owned event definitions by producer, event type and version. Audit validates required provenance, permitted actors and outcomes, purpose, sensitivity, risk, retention class, capture tier and coverage method. Definitions have effective revisions and activation and retirement dates; preserve their historical meaning. Reject incompatible changes, overlapping effective versions and unauthorised ownership changes. Unknown or invalid definitions are refused or quarantined without accepted custody.

The protected baseline applies to relevant installed producers and cannot be weakened by ordinary configuration. The fourteen event families classify significant events; membership in more than one family does not duplicate an assertion.

| Family | Minimum capture intent |
|---|---|
| 1. Authentication and sessions | Significant sign-in, recovery, assurance and revocation outcomes |
| 2. Authorisation and privileges | Significant denials, grant changes, privilege elevation and emergency access |
| 3. Identity and organisational governance | Material principal, membership, tenant, delegation and ownership changes |
| 4. Administration and configuration | Security-affecting settings, overrides and control changes |
| 5. Business transactions and decisions | Risk-selected commitments, approvals, cancellations and compensation |
| 6. Financial and value movement | Material postings, payments, refunds, asset and period-control decisions |
| 7. Data access and disclosure | Privileged or sensitive reads, sharing, bulk access and export |
| 8. Data and information lifecycle | High-risk creation, change, correction, migration, restoration and deletion |
| 9. Privacy, consent and subject rights | Material consent, privacy and rights decisions and breach-response milestones |
| 10. Legal, regulatory and compliance | Applicable holds, filings, exceptions, reviews and mandated disclosures |
| 11. Security controls and threats | Material attacks, control failures, unsafe input, security findings and key events |
| 12. External integration and authority | Connection, verification, authority, reconciliation and custody changes |
| 13. Operational control | Privileged deployments, recovery and critical execution or scheduler overrides |
| 14. Audit governance, access and integrity | Protected Audit access, control changes, verification, failures, holds and disposition |

The source selects an applicable governed capture tier subject to the protected floor:

- **Standard:** the source commits its attributable event durably with its own outcome and reconciles subsequent Audit custody. The operation may continue before Audit acceptance.
- **Controlled:** the approved recoverable capture guarantee, deadline and escalation apply. Pending capture remains visible and must be reconciled; the source continues only as permitted.
- **Critical:** the source must establish the required independent custody or stronger assurance before reporting the protected outcome final. If it cannot, it refuses or retains an expressly approved recoverable pending state. Evidence of an attempted action is never evidence of a completed action.

Separate source commitment, durable source emission, transport acknowledgement, Audit custody, integrity verification, external acceptance and notification delivery. No unconditional synchronous dependency on Audit is implied.

### Custody and information model (AUD-02, AUD-05, AUD-09)

Accept only a bounded, authenticated, registered source assertion in its authorised scope. Validate admission against effective definition, purpose, retention, region and assurance constraints before accepting new evidence. An unauthenticated actor may be anonymous or unknown, but the submitting producer must be trusted. Quarantine, when permitted, is restricted, time-limited unaccepted material, never a way to retain prohibited content.

| Model | Required meaning and relationships |
|---|---|
| Definition | Source and stable type/version; approved meaning, allowed actor/outcome classes, evidence family, capture tier, sensitivity, purpose, policy revision, retention and coverage rules |
| Assertion | Trusted installation and tenant scope, optional group/resource scope; source event ID, type/version, target type and public ID, source revision or reference, outcome, occurrence and observation times, actor kind and qualified subject/service/delegation references where known, assurance provenance, optional sequence and safe correlation; minimised typed facts or references where admitted |
| Custody receipt | Audit evidence ID, scoped source identity, disposition, receipt and recording times, accepted definition/policy revision, duplicate association, qualified time/provenance and independent custody certainty |
| Checkpoint and proof | Scope, expected source range or other independently supplied expectation, observed progress, commitment, algorithm/profile version, verification time, witness reference where applicable, gaps and limitations |
| Review and disposition | Attributable request and entry IDs, linked evidence, review or finding type, reason, authority and applicable approval, dates, policy revision, retention deadline, restrictions, holds, disclosure and disposal outcomes |
| Exchange and attestation | Scoped request, purpose, external classification, provider/recipient, package or statement version and commitment, intent and receipt, trust and verification status, omissions and effective authority interval |

Identifiers are stable, opaque and scoped; use the shared UUID contract for generated UUIDs and the shared time contract for temporal values. UTC instants retain their source and quality; source effective, occurrence, observation, receipt, recording and verification times are distinct. Never invent actor identity, assurance, sequence, time or outcome. Supported outcomes include attempted, denied, authorised, pending, committed, failed, compensated, reversed, cancelled and unconfirmed.

The source event identity is unique within its trusted installation, tenant and source. Identical replay reconciles to the original receipt, including disposition after disposal; conflicting assertion, sequence or external identity is refused. Acceptance commits the evidence, integrity metadata and receipt together. An ambiguous commit returns uncertain, not rejected or accepted; replay the same identity and content to reconcile. Transport claims and source checkpoints are independently validated. Preserve delayed and out-of-order assertions without implying their order of occurrence from their receipt order.

Evidence is accepted only after durable custody. Accepted content and historical definitions remain immutable except for governed redaction or disposal. Corrections, reversals, disputes and corroboration append linked assertions or review entries; never replace an earlier claim. Custody, integrity, coverage, review, preservation and disclosure have separate states. A disposed receipt must never re-create deleted content.

### Verification, review and discovery (AUD-03, AUD-06, AUD-08, AUD-10)

Verify accepted assertions, control and review history within a declared scope, cutoff and threat model. Check integrity, continuity and expected source progress independently. Report verified, failed, incomplete or unknown integrity; distinguish covered, incomplete and unknown source coverage. Missing checkpoints, unavailable content, unsupported proof, lost keys, stale restoration and untrusted time remain explicit limitations. Audit cannot prove events that were never emitted or otherwise independently expected, nor infer source truth from a valid commitment.

Native integrity protection detects unauthorised alteration, deletion or reordering within its stated scope. Local commitments alone cannot establish protection against a privileged custodian who can rewrite both evidence and verification metadata. When the applicable assurance profile requires it, obtain and verify an independent, authenticated, monotonic witness outside the primary custody trust domain; verify exact scope, commitment, time, key status and rollback protection. Record qualified attestations, including negative or unknown results. Preserve historical verification across algorithm/key rotation and mark compromise, lost proof or unverifiable history honestly. Never claim universal non-repudiation.

Authorised evidence reviews link assertions, annotate, dispute, corroborate and record findings, disposition and review history. A bounded evidence review can be opened, assigned where required, closed and reopened; broader case investigation, adjudication and remediation remain external. Links to source resources confer no source access.

Provide exact resource and authorised stream queries, filters, timelines, as-of views, definition and receipt inventories, provenance, coverage and operational exceptions. Scope before retrieval; page against a stable cutoff and distinguish no matches from withheld, unavailable and incomplete results. Search and Reporting may receive authorised, minimised projections with source, effective revision, cutoff, completeness and revocation constraints; they do not become evidence custodians. No external indexing, reporting or notification service is necessary for native review. Persist significant findings and escalation status even if alert delivery fails.

### Preservation, disposition and portability (AUD-04, AUD-07, AUD-11)

Determine applicable lawful retention at admission and on authorised policy change. Apply holds, disclosure restrictions, subject-rights decisions, retention expiry and approved erasure/redaction. Holds apply to their defined scope and authority; review and release them explicitly. An eligible item cannot be disposed of while a valid hold applies. Conflicting duties block the affected disposition and expose an attributable conflict.

Disposal commits a qualified disposition record and removes or restricts content as authorised, including residual metadata where required. Retain proof, receipt identifiers or commitments only where their continuing purpose and lawfulness are established; a digest is not presumed anonymous. Preserve verifiable surviving history without falsely verifying removed content. Apply the same requirements to review/control records, import links, derived views and recovery copies. No indefinite retention by default. Report backup expiry or unresolved removal separately; never represent logical deletion as proven physical destruction.

Native export provides a bounded, redacted, machine-verifiable package and human-readable evidence view with scope, cutoff, classification, provenance, commitments, applicable verification, omissions and disclosure record. A renderer or attachment failure does not change custody. Supporting content remains with its authorised owner; record its version, digest, custody and disposition when relevant, and qualify missing content.

Import validates authority, format, provenance, classification, package identity and independent receipt before submitting a distinct externally sourced assertion. Preserve immutable linkage between external package and local assertion; external acceptance and local custody remain separate. A duplicate package reconciles; conflicting source identity is refused.

An approved external repository may become authoritative only for an explicitly defined tenant, source/class and interval after compatible retention, legal placement, access, independently verified custody, integrity, continuity and reconciliation are demonstrated. Record transfer intent, receipt, verification and separate activation decision. Maintain exactly one active custody authority for that partition; preserve protected originals until lawful disposition is approved. If the required provider is unavailable, report pending or unknown and block activation or affected operations. External authority activation, eligible classes and disconnected recovery require specific owner approval; native local custody and optional export/import do not depend on it.

### Persistence and operations

Keep owned evidence, definitions, control history, reviews, commitments, receipt and exchange state durably isolated by installation and tenant. Separate migration, runtime and recovery authority. Enforce uniqueness, concurrency and atomic local transitions for intake, holds, dispositions and control changes; external calls use durable scoped intent and idempotent receipt reconciliation, not an assumed distributed transaction. Source outboxes remain source-owned; Audit owns any outbox for its own qualified events.

Publish bounded input, payload, batch, page, query-window, verification-work, deadline and concurrency limits. Initial acceptance preserves 128-character opaque identifiers, default 100 and maximum 500 query items, maximum 100 retention items per batch and a 100,000-record verification window; provide segmented verification for larger scopes without presenting unchecked data as verified. Bound untrusted validation and provider calls. Isolate expensive verification, export and retention from intake; apply tenant fairness, capacity alarms, admission backpressure and reserved capacity for critical evidence. No silent drop, unbounded wait or in-memory substitute for required custody. Deployment profiles state measurable intake latency/throughput, verification and export capacity, recovery objectives and critical-capture deadlines for the representative workload before activation.

On startup validate scoped resources, migrations, definitions, policy, provider compatibility and recovery status before readiness. On shutdown stop new work, drain or durably preserve in-flight intent and release owned resources. Restore under authorised control, reconcile source progress and independent witnesses before claiming integrity or complete custody; never restore disposed access or content contrary to current constraints. Compatible upgrades preserve interpretation, receipt identity, isolation, retention and verification across schema and proof versions. Reconcile delayed/replayed work and report uncertain outcomes.

## 3. Public interfaces

The following are intended typed operations, not claims of implemented exports. Use the canonical public definitions under the Information architecture for shared identity, time, commands, events and errors. Publish versioned, validated models, limits and failure semantics. Every operation binds trusted caller, tenant, permitted scope and purpose; requests cannot override those facts. List results carry a cutoff, cursor, coverage and disclosure qualification.

| Logical surface / typed operation | Permission | Input → output |
|---|---|---|
| evidence-definition: catalogue | audit.catalogue | Scope → definitions, effective revisions and protected baseline coverage |
| evidence-definition: changeDefinition | audit.definition.change | Definition, effective revision, request ID and authority → applied, rejected, pending or uncertain |
| evidence-intake: submit, reconcileReceipt | audit.submit | Assertion or stable replay identity → accepted, pending, rejected or uncertain receipt; duplicate association |
| evidence-query: query | audit.query | Authorised stream, filters, cutoff, cursor → qualified minimised timeline |
| evidence-query: resourceQuery, detail | audit.resource.query / audit.detail | Exact resource or evidence ID, scope and purpose → permitted records or provenance; no stream-wide grant inferred |
| integrity-and-completeness: verify | audit.verify | Scoped interval and assurance profile → integrity, checked range, proof and limitations |
| integrity-and-completeness: anchor, verifyAnchor | audit.anchor / audit.anchor.verify | Scope, request and profile → independently witnessed commitment or qualified verification |
| evidence-review: recordReview, review | audit.review / audit.review.read | Evidence/review references, request, reason and action or filters → durable review history and findings |
| retention-and-preservation: hold, release | audit.preserve | Scope, evidence/hold reference, reason and governing authority → hold or release result |
| retention-and-preservation: dispose, retention | audit.dispose / audit.retention.run | Scope, approved disposition or bounded eligible batch → per-item qualified outcome and remaining work |
| evidence-portability: exportEvidence | audit.export | Permitted evidence set, purpose, redaction and destination → bounded package, manifest and disclosure receipt |
| evidence-portability: importEvidence, exchange, exchanges | audit.import / audit.exchange / audit.exchange.read | Verified package/reference, direction, scoped request or filters → distinct external/local receipts, provenance and exchange status |
| coverage-and-reconciliation: recordCheckpoint, coverage | audit.checkpoint / audit.coverage | Trusted source expectation, scoped interval → checkpoint receipt, observed progress and explicit gaps |
| health-and-control-evidence: health | audit.health | Scope → observed readiness, counts, backlog, exceptions and unmeasured indicators |
| evidence-attestation: attest | audit.attest | Scope, purpose and assurance profile → durable statement, proof and independent verification limits |

Stable requests include expected revisions when conflicts are consequential. All mutating commands distinguish commitment, refusal, pending and uncertainty; a successful read does not imply verification. Reconcile uncertain commands before retrying with new identities. Scope-restricted reads must not reveal whether other tenants' evidence exists.

### HTTP and asynchronous interactions

Headless consumers use typed calls. When the optional operator workspace is enabled, provide an artefact-owned, relocatable authenticated JSON operation endpoint, default `POST /api/audit/operator`, mapping only authorised catalogue, query, verification, review, preservation, portability, attestation and control operations above. The input is the operation discriminator and its validated typed request; the response is the corresponding qualified result or safe error. Use bounded parsing, request binding, server-side permission checks, CSRF protection where applicable and no-store responses. Map malformed input to 400, unauthenticated to 401, refused scope to 403 or non-disclosing 404, conflicts to 409, unavailable to 503 and accepted asynchronous intent to 202; never infer custody from HTTP status. Do not expose trusted producer submission, relay or scheduled work through the operator endpoint. A native browser-independent public HTTP ingestion protocol is not required; external integrations use verified public ports.

Producers may call intake directly or deliver committed source claims through their own relay and Message Queue. The consumer verifies the source claim and invokes native intake; acknowledges only the custody guarantee required by the source. Preserve the same claim on uncertainty. Audit publishes versioned, minimised custody, significant control, verification failure, gap, disposition and exchange-status events where subscribed; use durable emission with scoped IDs and at-least-once delivery, never infer downstream completion. Retention, verification and reconciliation handlers accept trusted bounded work and return progress or qualified failure; the scheduler owns timing and execution, not Audit state.

### Errors

Audit owns stable source codes and safe message references. Apply Error Normalisation for shared error classification and disclosure; the source retains actual outcome and retry authority. The table groups codes with identical handling. Use `audit.error.<lower-case code without AUDIT_>` as the message key; no raw assertion, identity, secret, stack or private provider response in a public error.

| Codes (prefix AUDIT_) | Meaning / category | Outcome and retry |
|---|---|---|
| INVALID_COMPOSITION, INVALID_BASELINE, INVALID_DEFINITION, DUPLICATE_DEFINITION, BASELINE_UNSATISFIED, DEFINITION_CONSTRAINT | Invalid or unsafe configuration | Refuse initialisation or change; correct approved configuration |
| INVALID_ASSERTION, INVALID_QUERY, INVALID_CONTROL, UNSUPPORTED_DEFINITION | Invalid or unsupported request | Rejected; correct request or compatible version |
| UNTRUSTED_PRODUCER, DENIED, APPROVAL_REQUIRED | Untrusted or unauthorised request | Refused; establish valid authority, never retry blindly |
| IDEMPOTENCY_CONFLICT, SEQUENCE_CONFLICT, EXTERNAL_IDENTITY_CONFLICT | Conflicting stable identity or content | Refused; reconcile source identity without overwrite |
| EVIDENCE_NOT_FOUND, HOLD_NOT_FOUND, HOLD_RELEASED, EVIDENCE_DISPOSED | Missing or inapplicable lifecycle reference | Refused or already resolved; re-read permitted state |
| PRESERVATION_HOLD, RETENTION_NOT_ELIGIBLE | Disposition preconditions unmet | Refused; resolve hold or eligibility lawfully |
| POLICY_REQUIRED, POLICY_UNAVAILABLE, TIME_UNAVAILABLE, UNAVAILABLE | Required policy, time or provider unavailable | Refused before commitment or uncertain if commitment cannot be established; recover prerequisite |
| CUSTODY_UNCERTAIN, CONTROL_UNCERTAIN | Durable outcome cannot be established | Unknown; reconcile or replay identical request |
| INTEGRITY_FAILED, COVERAGE_INCOMPLETE, EXTERNAL_UNVERIFIED | Failed check, observed gap or unverified provider | Qualified result; investigate or reconcile, never treat as success |

The last three codes express intended design outcomes; the eventual contract must reconcile stable existing reason values without obscuring compatibility. Diagnostics and source-owned evidence use safe qualified reason codes and correlation.

## 4. Roles, permissions and data protection

Trusted service and human authority comes from independent server-side identity, authentication and authorisation contracts or independently verifiable evidence from those authorities. Bind producer registration, principal standing, tenant, assurance and delegation to each operation. Anonymous or unknown actor claims do not grant submission authority. Recheck current authorisation for protected reads, commands, exports, disclosure and revocation. A tenant parent, recorded actor, infrastructure operator or group member has no implicit evidence access. Installation-level authority is separate from tenant authority; record initialisation, administrative assignment, recovery, revocation, ownership transfer and scoped cross-domain operations.

Permissions in §3 are distinct grants, constrained to installation/tenant, source, exact resource, purpose and applicable sensitivity. Producer rights do not confer review rights; reviewer rights do not confer export, policy or disposition rights. Separate evidence custodian, disclosure officer, reviewer, policy administrator, preservation authority and infrastructure custodian. Require applicable fresh assurance, independent approval and verified procedural completion for sensitive actions; no additional approval state where governed policy requires none. Bind approval to exact operation, scope, request, revision and consequential inputs; refuse stale, missing or substituted approval. No direct typed or HTTP bypass.

Audit validates and applies evidence-specific rules. Governing authorities own applicable legal duties, policy, procedural requirements and commercial entitlement; Audit consumes qualified constraints and does not reproduce their engines. Resolve conflict rather than weakening a protected floor. Entitlement never grants access.

Protect sensitive evidence in transit and at rest; minimise claims at admission, prohibit credentials, tokens, raw session values and unrestricted payloads. Use bounded allowlisted fields, purpose-limited disclosure, safe references and independently enforced access to attachments. Apply the approved region, rights, retention and preservation requirements in §2. Redact protected values consistently in native and derived views and exports. Do not assume hash values or opaque identifiers are anonymous. Enforce abuse resistance, workload isolation, least privilege and qualified cryptographic protection under [ADR-0020](../../decisions/ADR-0020-cryptographic-agility-and-long-term-security.md). Audit owns proof purpose, integrity and lifecycle; use the designated cryptographic contract for reusable protection.

Record significant protected Audit reads, export, denial, control changes, integrity failures, witness and recovery actions, and disposition in separately protected control history. Required self-accountability must commit before disclosure or final control success; if unavailable, refuse or report uncertainty. Prevent recursion: recording control evidence does not invoke another protected public Audit operation. Preserve refusal even if denial evidence cannot be recorded; surface the capture gap through independent operational diagnostics. Establish initial authority under the Installation Architecture, not by an unrestricted bootstrap permission. Audit emits its own safe diagnostic facts and telemetry; independent host collection must not make Audit custody depend on a Logging or Observability operation that in turn requires Audit.

Applicable profiles may map NIST SP 800-53 AU, ISO/IEC 27001/27002, ISO 15489, ISO/IEC 27037/27043, PCI DSS requirement 10 and OWASP guidance, alongside the governing ASVS and privacy/security requirements. Record selected revision, controls, applicability, required evidence/settings, owner, exclusions and assessed met, not met, partial or unknown results. These are conditional evidence profiles, not legal conclusions, certification or universal retention rules.

## 5. Dependencies and composition

Use one documented framework-independent composition entry point. The host selects compatible providers, scoped infrastructure, authority and enabled contributions, not Audit business logic. The optional workspace does not affect core custody. Use published contracts only; no private tables, source callbacks to establish business truth or reciprocal blocking calls.

| Requirement or contribution | Applicability and failure |
|---|---|
| Clock, current-time and temporal semantics | Required for receipt, effective time and expiry; preserve qualified/degraded/unknown readings; block operations requiring stronger assurance |
| Error Normalisation; UUID Generator; Cryptographic | Required shared error definitions, generated UUIDs and reusable protection respectively; unsupported contract or mandatory protection blocks affected function |
| Authentication, Identity, Authorisation | Trusted producer and caller authority, standing and scoped permission decisions required. Use independently established authority/evidence; the provider must complete its decision without waiting for the Audit operation it authorises. Refuse absent or unverifiable authority |
| Configuration, Legal Compliance, Privacy and applicable governing/procedure authorities | Effective declared settings and qualified constraints supplied under their public boundaries. The approved policy and retention/region decision is mandatory for new custody; absent, conflicting or stale constraints block affected operations. Independently verifiable approval evidence avoids reciprocal execution dependencies |
| Scoped durable relational database | Mandatory application persistence; Infrastructure supplies compatible PostgreSQL 18 resource in the current Desktop catalogue, distinct migration/runtime roles, backup and recovery facilities; no ephemeral substitution or host provisioning by Audit |
| UI and Theme Manager | Required when the optional workspace is enabled; absent, headless operation remains available |
| Independent witness, external custody and supporting content | Required only for selected assurance, connected custody or attachment features; unavailable required proof/custody blocks or qualifies those operations; native custody remains independent |
| Messaging, scheduling, diagnostics, notifications, search, reporting, help and rendering | Host composes source transport, scheduled invocation, independent collection and optional derived consumers using public contributions. No required dependency merely because these artefacts consume Audit output or invoke a handler; no feedback loop or substituted custody |

Audit requires a trusted authority boundary, not an unconditional dependency on every producer. Where a policy or IAM provider also produces Audit evidence, resolve the decision independently before submitting the evidence; if the provider cannot complete without the same Audit operation, that mode is blocked pending architectural resolution. Likewise Help and Logging may consume Audit facts, and Audit publishes its own resources and diagnostic facts without requiring either to complete custody. Apply the [dependency assessment](../../architecture/artefact-discovery.md#dependencies-fac-10) to every selected mode.

Settings are versioned, validated and scoped to installation, tenant or producer as applicable. Configuration stores declared technical settings; binding governing instruments and legal decisions remain distinct.

| Setting group | Required value and activation |
|---|---|
| Producer inventory and definitions | Required applicable registered producer/type/version and minimum tier; protected floor; no arbitrary empty baseline |
| Admission and disclosure | Required lawful purpose, region, allowed fields, actor/outcome classes, retention schedule and authorised disclosure scope; no unlimited default |
| Capture and capacity | Standard/controlled/critical selection, bounded payloads, pages, batches, deadlines, quotas, priority and reconciliation; valid positive limits with safe defaults and measured deployment targets |
| Assurance and retention | Native qualified integrity baseline; optional independent witness profiles; hold/review, disposal, verification and escalation intervals, key/profile compatibility and recovery |
| External exchange | Disabled unless approved; scoped provider, destination/region, proof, retention, authority interval and reconciliation policy |
| Presentation | Optional enablement, host placement, locale and display zone; cannot alter evidence facts or permissions |

Authorised changes have attributable effective revisions and impact validation, preserve historical interpretation and cannot silently downgrade required controls. Invalid or missing mandatory inputs prevent affected readiness. No secrets in definitions or messages. Publish readiness by required mode and observed resource/verification status, not merely declared availability.

Declare public package entry points, provider requirements, worker handlers, optional operator endpoint and presentation, help and internationalisation resource contributions under the common composition convention. Startup and shutdown follow §2. Independent consumers use only the root public contract. No direct Nuxt dependence in the core; the applicable complete 50-line capability-specific composition ceiling includes adapters.

**Unresolved boundaries:** deployment owners must establish concrete capture tiers, applicable legal duties, witness trust and workload bounds; external authority activation is not approved merely by an exchange receipt. Reconcile counterpart-specific capture obligations against their own canonical designs; the descriptor retains conceptual information exchanges, not blanket mandatory dependencies. Missing or insufficient provider contracts, including the common reusable cryptographic and UUID contracts, block affected implementation acceptance rather than permit duplication. Existing overlapping IAM/Audit or diagnostics capture paths require operation-level acyclic proof before integration; no architectural restructuring is implied.

## 6. Presentation, help and internationalisation

The optional Audit workspace is embeddable, with default host placement `/audit`. Its overview and local navigation lead to the following views; the host may relocate or disable them. The core remains independently consumable. Separate tenant review from installation administration. Enforce all permissions and fresh approval at the service, regardless of displayed controls.

| View | User task, public operations and presentation |
|---|---|
| Overview and exceptions | health, catalogue, coverage: distinguish observed counts, missing sources, failures, backlog, unknown and unmeasured status; refresh and drill down |
| Evidence explorer and detail | query, resourceQuery, detail, review: scoped filters and paging, assertion versus receipt, source and receipt times, provenance, correction/dispute links, restrictions and safe detail |
| Integrity and coverage | verify, coverage, anchor, verifyAnchor: select interval, show exact checked scope, gaps, witness, limitations and unresolved verification |
| Sources, definitions and profiles | catalogue, changeDefinition: show effective version, baseline, applicability, proposed changes, impact and refusal; guarded activation |
| Review and findings | review, recordReview: inspect linked evidence, open/close/reopen reviews, record qualified annotations, disputes and findings; no source remediation |
| Retention and controls | hold, release, dispose, retention, health: eligibility, authority and impact, confirmation and cancellation, separate pending/uncertain outcomes and control history |
| Portability and proof | exportEvidence, importEvidence, exchange, exchanges, attest: select authorised scope, preview redaction, show manifest and qualified receipt/proof, reconcile pending exchange and download safely |

Use the designated UI and Theme Manager contracts and shared operational workspace visual language. Provide responsive keyboard and assistive-technology access, clear status text rather than colour alone, predictable focus, accessible tables and forms, explicit loading/empty/refused/unavailable/partial/uncertain states, actionable validation and confirmed destructive actions. Clear protected transient data on scope change, cancellation or revocation; never cache evidence in browser storage. Recheck server permissions and prevent stale response disclosure. The host owns shell/navigation, not Audit screens or business decisions.

Audit supplies native `help/` topics for `audit.overview`, `audit.evidence`, `audit.integrity`, `audit.definitions`, `audit.review`, `audit.retention`, `audit.portability`, `audit.capture` and `audit.integration`. Topics cover respective views, permission/assurance limits, failures, receipt reconciliation, privacy, proof interpretation and safe operation. Operator topics are scoped to authorised audiences; integration topics to authorised developers/operators. Resource contributions are source-owned, versioned, access-classified and resolved by the designated Help contract when enabled; essential instructions remain accessible without it.

Own the `audit` namespace in `i18n/`, with complete initial en-GB messages, deterministic approved fallback, and support for additional BCP 47 locales and right-to-left presentation. Define key families `audit.view.<view>.<element>` for headings, labels, actions and instructions in every view above, `audit.status.<status>` for every qualified outcome, `audit.validation.<field>` for every validated form field, `audit.confirm.<action>` for protected changes, and `audit.error.<code>` for §3. Parameters are approved bounded counts, dates, public labels or safe identifiers only; never raw evidence or secrets. Format times in the selected zone with source UTC and quality available, using locale-aware formatting. Discover and validate native messages and help together with the selected release; no consumer copies, hard-coded interface wording or public distribution of restricted help.

## 7. Acceptance criteria

G2 requires implementation of the complete applicable design and reconciled root contract, public definitions, declarations, storage register, resource contributions and prepared verification. G3 demonstrates the following with the independent consumer and actual conforming providers, not fixtures alone. G4 demonstrates the same guarantees in composed source workflows. Apply the [four acceptance gates](../../../CONTRIBUTING.md#four-acceptance-gates).

| Requirement | Observable acceptance condition |
|---|---|
| AUD-01, AUD-09 — taxonomy and admission | All fourteen families and applicable protected producer inventory can be represented; unsafe downgrades, invalid versions, prohibited input and untrusted sources are refused; valid historical meaning survives activation, retirement and upgrade |
| AUD-02 — capture and custody | Standard/controlled/critical source paths demonstrate distinct source, transport and Audit outcomes, durable acceptance, duplicate reconciliation, conflicting replay refusal, delayed delivery, ambiguous commit recovery and failure gating |
| AUD-03 — proof and coverage | Alteration, deletion, sequence gaps, compromised or unavailable witness, restore rollback and missing expected source information yield precisely scoped results; no false verification or completeness, and larger intervals are bounded/segmented |
| AUD-04 — retention and privacy | Held evidence cannot be disposed of; lawful expiry, restriction, erasure, residual metadata, derived views and backup limitations are evidenced without resurrecting disposed content; concurrency preserves holds and custody |
| AUD-05 — trust and isolation | Unauthorised producer, spoofed actor/assurance, revoked authority, cross-tenant/resource reads and commands, direct API bypass and substituted approval are refused without leakage |
| AUD-06, AUD-10 — review and derived views | Authorised timelines, findings, corrections, resource queries and as-of disclosures remain qualified; unavailable source attachments and derived projections cannot fabricate evidence, widen permissions or change source state |
| AUD-07 — portability | Redacted packages and qualified proof are independently inspectable; import identity, external receipts, replays and partial transfers reconcile separately from local custody; unapproved authority activation is blocked |
| AUD-08 — self-accountability | Sensitive access and control changes are attributable and integrity protected without recursion; unavailable control custody prevents protected disclosure or final success; diagnostics outage cannot erase a persisted finding |
| AUD-11 — profiles and assurance | Selected legal, privacy and standards controls have qualified applicability, effective revision, evidence and explicit limitations; no universal certification claim |
| Provider and lifecycle | Real scoped application database demonstrates persistence, role isolation, migration, recovery and provider failure; startup/shutdown, backup reconciliation and verified qualified time as applicable meet Infrastructure DB-01, UTC-01 and installation APP-02/03/04 responsibilities |
| Capacity and compatibility | Representative workload meets approved measurable latency, throughput, deadline, resource and recovery bounds; backpressure and workload isolation preserve required evidence; compatible upgrades do not require undocumented consumer changes |
| Composition and presentation | Independent headless consumer and optional workspace integrate solely through root CONTRACT.md within applicable composition ceiling; actual authorised journeys, denied/unknown states, accessible responsive presentation, messages and contextual help are demonstrated |
| Integrated source workflows | Real source operations, policy-selected capture, IAM decisions, transport reconciliation, retention and recovery demonstrate complete accountable outcomes without private access, reciprocal waiting or host-owned Audit logic |

G1 acceptance does not establish implementation completion, independent acceptance, host acceptance or production evidential assurance.
