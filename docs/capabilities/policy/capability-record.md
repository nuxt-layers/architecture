# Policy — conceptual design specification

Policy provides the common, accountable management and deterministic evaluation of versioned governed policies for accounts, organisations and domain authorities. It manages policy records without taking authority over identity, law, procedures or the domain decisions that use them.

## 1. Purpose and ownership

Policy gives authorised account and organisational authorities a consistent way to define, revise, scope, activate, discover and explain governed rules. Domain capabilities use it to determine which declared policy applies and what that policy says about supplied, typed facts. This supports operational conditions and required procedures without embedding approval rules in IAM, Configuration or each consuming domain.

Policy owns policy records and immutable revisions, explicit scope associations, applicability and precedence resolution, bounded rule evaluation, simulation, policy-change evidence references, management queries and its own public events. Account or organisation authorities own and govern their records. A domain owner defines the meaning of a policy definition, its accepted facts, operators and outcomes, and remains responsible for the operation that consumes an evaluation.

| Responsibility | Owner |
|---|---|
| Accounts, tenants, groups, memberships, human and workload identity, assurance and access decisions | Identity, Authentication and Authorisation through the IAM suite |
| Policy record custody, revision, scope, resolution and deterministic evaluation | Policy, acting for the named governing authority |
| Fact truth, policy-definition meaning, business invariants and final domain outcome | The domain capability that owns the operation |
| Procedure definitions, execution, participants, approvals and completion | Workflow |
| Legal duty, jurisdictional applicability and qualified constraints | Legal Compliance and the relevant qualified authority |
| Consent, purpose, rights and specialist retention instructions | Privacy |
| Published policy documents and notices | Publisher and Content Editor |
| Accountable evidence custody | Audit |
| Application-specific routes, provider selection and composition | Host application |

Policy is a capability classified as foundation. It is usable headlessly; an optional reusable workspace supports policy administrators. It is not a legal adviser, permissions engine, procedure engine, configuration store, document publisher, universal business-rule interpreter or host orchestrator. A policy outcome never grants access or proves that a domain operation succeeded. Policy association, inheritance and scope never imply membership, ownership or permission.

Apply ADR-0002, ADR-0005, ADR-0006, ADR-0009, ADR-0011, ADR-0012, ADR-0016, ADR-0018, ADR-0019 and ADR-0022, and the Architecture, Identity and Access, Security, Privacy, Presentation, Information and Persistence standards. ADR-0018 governs policy authority and its boundary; this design does not change an accepted decision.

## 2. Functional design and lifecycle

### 2.1 Definitions and rules

A domain owner contributes a versioned PolicyDefinition as a declarative composition contribution. The host registers all trusted definitions in one batch at initialisation. Its retention class identifies the retention trigger, bounded period or completion event, archive/disposal action and treatment of qualified legal holds; a missing or invalid class prevents activation, and indefinite retention requires an explicit qualified basis. It identifies the owner and version; supported scopes; each fact name, type, required status and bound; permitted operators; named outcomes; the definition’s scope precedence and combination rule; procedure-requirement identifiers; and a retention class. The definition states its interpretation and whether absence is expected or signals missing coverage; it cannot choose the consuming operation’s outcome. The consuming domain defines what each result means for its operation. Policy validates and snapshots the exact definition version used by each revision. It does not call domain code to interpret facts or calculate outcomes. A missing or incompatible definition makes the policy unavailable for evaluation; a new definition version does not silently reinterpret existing revisions.

A fact is a boolean, bounded string, finite integer/decimal, UTC instant, opaque identifier, declared enum value or bounded set of declared enum values; nested objects and unconstrained free text are not accepted. String length, numeric range and set cardinality are declared by the definition. A rule is a bounded expression tree of conjunction, disjunction, negation and typed field comparisons using only the operators declared by its definition: equality/inequality and set membership, with ordered comparison only for numeric or temporal values and containment only for declared sets. Comparisons are type-exact; there is no coercion, arbitrary code, script, regular expression, SQL, network access or callback. Each rule selects a definition-declared outcome and may identify a declared procedure requirement. A definition’s explicit precedence and combination rule determines resolution. Equally ranked conflicting applicable rules produce an indeterminate result unless the definition explicitly defines a safe combination. Policy never assumes that the most restrictive, least restrictive or latest-created rule wins. Evaluation work is linear in the bounded expression and fact counts; timeout or resource exhaustion returns unavailable without a partial outcome.

Missing facts are unknown, not false or empty. Evaluation uses three-valued logic: false dominates conjunction, true dominates disjunction, and negation preserves unknown. An unknown required fact, invalid expression, unsupported definition or unresolved conflict cannot produce a positive domain outcome. An evaluation may return a definition-declared outcome only when the required facts and governing revisions are valid. “No applicable policy” is distinct from “policy unavailable”, “invalid”, “superseded”, “not yet effective” and “indeterminate”. The consuming domain decides what confirmed absence means for its operation; it must not treat unknown or unavailable as permission.

The fixed safety ceilings are 256 expression nodes per revision, nesting depth 16, 64 KiB of rule data, 128 fact fields and 64 KiB of normalised fact data per evaluation. List pages default to 25 and cannot exceed 100 records. Exceeding a limit rejects the operation before partial evaluation. These limits are part of the public contract and cannot be weakened by a tenant.

### 2.2 Records, scope and precedence

A policy is created as a draft against one registered definition. An authorised owner may revise the draft, validate it, simulate it against explicitly supplied facts, activate an eligible revision or withdraw the policy. Validation checks definition compatibility, field/operator types, limits, scope, effective interval, retention class, outcome references and procedure references. It does not assert that facts are true, law is satisfied or the domain operation is valid. Simulation has no policy-state, activation, event-publication or enforcement effect. A privileged simulation creates only a minimal Audit access assertion; it never persists facts. Its response is labelled simulation and does not reuse a live evaluation result.

Each binding names an exact installation, account, tenant, organisation, group, person, resource or activity scope accepted by the definition. Tenant and organisation identifiers are separate. No ancestry, parentage, account membership, group tree or tenant hierarchy is traversed to find policies. Inheritance is considered only through explicit, authorised policy bindings and only as declared by the definition. Shared use requires an explicit binding by the governing authority and successful authorisation in the receiving context. A client-supplied scope is a selector, never proof of authority.

At registration, the definition declares a complete ordering or combination rule for its eligible scope types. Resolution uses only those declared associations. A tie without an explicit combination rule is indeterminate. Policy does not introduce a global precedence between personal, organisational, tenant and platform scopes. Platform-wide definitions and records require host-designated platform authority and cannot weaken mandatory architecture or security controls.

### 2.3 Effective policy and procedures

Each immutable revision has a half-open UTC effective interval, starting at effectiveFrom and ending at effectiveUntil when present. Policy obtains current time from Clock; clients cannot set the time of a live evaluation. Historical or future evaluation is simulation only, requires the same protected scope checks and is clearly marked non-authoritative. Scheduled effective periods take effect by time resolution; no background activation job is required.

An amendment creates a new revision with a monotonically increasing revision number and the prior revision reference. Activation changes the effective revision only after all definition-specific conditions are satisfied. A replacement remains unapplied until then; withdrawal ends applicability at its committed effective instant. A correction never edits history. Policy reports the exact revision and definition versions used.

When an applicable policy requires a procedure, evaluation returns the declared procedure requirement and its binding conditions. The consuming domain starts and enforces that procedure through Workflow and verifies completion before committing its own operation, including on direct HTTP and typed calls. Workflow owns pending procedure state; Policy does not represent it as an approval case or treat it as permission.

For Policy’s own amendments, an activation or withdrawal requiring a procedure accepts only Workflow’s signed, final procedure-requirement evidence, bound to the exact policy, proposed revision digest, scope, command, requirement and route revisions, required participant identities/roles, completed outcome, issue/expiry instants and one-use evidence identifier. Caller assertions, an unbound approval, a stale or replayed receipt, or a procedure status without completion evidence is insufficient. Policy verifies the receipt using the published evidence profile and cryptographic public-key verification; the host pins the Workflow issuer key and profile in trusted composition context, and unknown, expired or revoked keys fail closed. Policy makes no runtime call to Workflow. This keeps policy management acyclic when Workflow itself consumes policy. If the evidence or trusted verification material is missing, invalid or expired, the amendment is refused and the previously effective revision remains authoritative. Policy never lets an amendment retrospectively satisfy its own procedure.

Policy writes are idempotent by command identifier. Revision-changing commands require the expected current revision; stale writes return a conflict and never overwrite a concurrent amendment. The record update and Policy outbox entry are one owner transaction. Active changes requiring independent audit remain pending and are not effective until Audit acknowledges the evidence; retries use the same event identifier. If Audit is unavailable, the command reports pending or unavailable truthfully, preserves the outbox and the prior effective policy, and permits reconciliation without duplicate mutation. An audit failure is not success.

### 2.4 Information model and persistence

Policy is authoritative for the following logical records in its own PostgreSQL schema, policy. The host supplies the scoped server-side pool; Policy owns migrations, transactions and queries. Physical layout is private.

| Model | Required fields and constraints |
|---|---|
| policy.records | policyId (UUID primary identity), installationId (opaque host-derived ID), definitionId (stable identifier), governingAuthorityKind (account, organisation, domain or platform), governingAuthorityId (opaque ID), ownerAccountId (opaque ID, required except platform-wide), tenantId (opaque ID or null only outside tenant scope), state (draft, active, pending_evidence, withdrawn or expired), activeRevisionNumber (positive integer), optional activeRevisionId/pendingRevisionId (UUIDs), createdAt/updatedAt (UTC instants). Unique installationId + policyId; tenant and organisation are distinct. |
| policy.revisions | policyId and revisionId (UUIDs), revisionNumber (positive integer), definitionId and definitionVersion (stable identifiers), definitionSnapshot and ruleData (bounded typed JSON objects), effectiveFrom/effectiveUntil (UTC instants, optional exclusive end), optional reviewDueAt (UTC instant), retentionClass (definition-owned stable ID), contentDigest and digestProfile (provider-defined commitment), state (draft, validated, pending_evidence, active, superseded, withdrawn or expired) and optional predecessorRevisionId. Unique installationId + policyId + revisionNumber; intervals are non-empty. |
| policy.bindings | bindingId and policyId (UUIDs), installationId, tenantId (opaque ID or null only outside tenant scope), scopeKind (definition-declared enum), scopeId (opaque public ID), precedence (definition-declared integer), optional combinationKey and explicit parent policy/revision references. Unique policyId + scopeKind + scopeId; every cross-scope binding has an auditable grant from its governing authority. |
| policy.outbox | eventId, policyId and revisionId (UUID references), kind (audit evidence or committed domain event), deliveryState (pending, acknowledged or rejected), attempt count and UTC timestamps. Unique eventId; immutable payload contains no evaluation facts or rules. |
| EvaluationResult | Transient only: status enum (resolved, no_applicable_policy, not_yet_effective, expired, superseded, indeterminate, invalid or unavailable), optional definition-declared outcome, evaluatedAt, exact definition/revision/digest references, winning scopes, stable reason keys, required procedure references and validity boundary. It contains no fact values or access grant. |

Actor identity, authentication material and organisation profiles are not copied into Policy records. Audit owns actor/action evidence; Policy stores only an opaque evidence reference. Names, contact details, credentials and raw evaluation facts are not policy fields. Definitions are domain-owned declarative contributions; their exact version is snapshotted with a revision for interpretation, not to transfer semantic authority.

All reads and writes constrain installation, owner and tenant context in the server query and authorisation resource. Database row policies are defence in depth, not the access boundary. Each operation is atomic within Policy’s database. There is no cross-schema foreign key, cross-store transaction or direct SQL into another artefact. Restores and migrations preserve immutable revisions, digests and outbox identities; reconciliation never invents an actor, policy or completion receipt.

Policy does not retain evaluation facts or ordinary evaluation results. An owning domain may record its own applied outcome with the revision reference. Policy-history retention follows the revision’s mandatory retention class; a definition without a valid class cannot be activated. A qualified privacy or legal custodial instruction may restrict, correct, export or erase scoped policy data, subject to an applicable legal hold. Policy exposes a custodian interface for those instructions and records their source and result. It does not query Privacy or Legal Compliance during a request. Erasure removes owned content and scope links as instructed while preserving only independently justified evidence references and audit records. Backup expiry and restoration follow the host’s infrastructure policy.

### 2.5 Queries, reporting and portability

Policy supports scoped filtering by definition, authority, scope, status, effective interval and review due date; stable cursor pagination; and deterministic ordering by effective time then policyId. It supports direct lookup and revision history without unrestricted full-text search. Management reports provide authorised counts of drafts, active, scheduled, withdrawn and review-due records by permitted definition and scope. Evaluation facts and outcomes are not aggregated because they are not retained.

Export produces a versioned JSON bundle containing selected revisions, definition snapshots, bindings, digests and provenance references. It omits secrets, personal facts and Audit evidence. Import validates every item against a currently registered definition, remaps identities and creates drafts only. It cannot transfer authority, tenant access, active state, procedure completion or audit evidence. The destination owner must review and activate the imported draft under its own permissions and procedures.

### 2.6 Events, operations and temporal behaviour

Policy owns a transactional outbox and publishes policy.record.created, policy.revision.proposed, policy.revision.activated, policy.record.withdrawn and policy.custodial-instruction.applied after the corresponding owner transaction and required evidence acceptance. Events carry eventId, policyId, revision, owner/scope references, committedAt and an outcome code; they never carry rules, fact values or sensitive reasons. Delivery is at least once, consumers deduplicate by eventId, and ordering is per policy revision. Consumers retrieve authorised current detail through Policy’s public interface. Failed delivery is retried from the outbox; no event delivery is reported as a Policy commit.

Effective time is an RFC 3339 UTC instant. Validity is start-inclusive and end-exclusive. Clock uncertainty, malformed instants or an unavailable authoritative clock prevent live resolution. A time-zone choice in the workspace is a display/input concern; the stored instant and evaluation semantics remain unambiguous.

There are no recurring Policy jobs. Effective periods are resolved at request time, and review due dates are queryable. Pending audit evidence is reconciled through an authorised operation or host-triggered retry. A host may schedule that operation without transferring Policy state or rules.

### 2.7 Installation and operation

At initialisation, Policy verifies its owner-scoped database connection and migrations, loads registered definitions and checks mandatory providers. It reports ready only when all mandatory core services are available; optional presentation and event delivery are reported separately. It creates no default policies or authority. Shutdown stops new work, commits or rolls back in-flight owner transactions and leaves undelivered outbox items durable. There are no Policy-owned workers or hidden background processes.

## 3. Public interfaces

All operations are server-side, framework-independent typed operations. They accept a resolved caller and trusted installation context from the host, not client-supplied identity, assurance or tenant claims. Every response includes a contract version, request/correlation identifier and explicit result certainty. A command result is committed, pending_evidence, refused or unknown, with commandId and exact resource/revision references. An evaluation result is resolved, no_applicable_policy, not_yet_effective, expired, superseded, indeterminate, invalid or unavailable; only resolved carries a definition-declared outcome. Results include evaluation time, revision/digest references, explicit winning scope, safe reason keys, required procedure references and validity boundary, never fact values. Cursor tokens are opaque, scoped and short-lived. Mutations carry commandId; revision mutations also carry expectedRevision. Repeating a commandId with identical input returns its recorded outcome; reuse with different input is rejected.

### 3.1 Typed operations and HTTP mapping

The HTTP adapter exposes the same validation, permissions, preconditions and outcomes as the typed interface. Routes are relative to /api/policy/v1.

| Typed operation | Method and path | Permission | Input → output |
|---|---|---|---|
| registerDefinitions | Composition contribution; no HTTP route | policy.definition.register, installation scope | Domain-owned versioned definition → validated registered definition reference; only trusted composition may call it. |
| createPolicy | POST /policies | policy.create | commandId, definitionId, governing scope, first draft, reason → created draft and revision reference. |
| listPolicies | GET /policies | policy.metadata.view | permitted definition/scope/status/time filters, cursor, limit → authorised metadata page and next cursor. |
| getPolicy | GET /policies/{policyId} | policy.content.view | policyId and exact scope → permitted record and current rule revision. |
| listRevisions | GET /policies/{policyId}/revisions | policy.history.view | policyId, scope and cursor → immutable revision metadata and audit evidence references. |
| revisePolicy | POST /policies/{policyId}/revisions | policy.amend | commandId, expectedRevision, bounded changes, effective interval and reason → new inactive draft revision. |
| validatePolicy | POST /policies/{policyId}/revisions/{revision}/validate | policy.validate | policyId, revision and scope → validation findings, compatibility and content digest; no state change. |
| simulatePolicy | POST /policies/{policyId}/revisions/{revision}/simulate | policy.simulate | candidate revision, authorised scope, typed facts and optional historical instant → explicitly non-authoritative evaluation with no persisted facts. |
| resolvePolicy | GET /resolve | policy.evaluate | definitionId and exact requested scope → effective revision references, no-policy or qualified unavailable/indeterminate status. |
| evaluatePolicy | POST /evaluate | policy.evaluate | definitionId, exact scope, typed facts and domain operation reference → transient result, reason keys and required procedure conditions. |
| activatePolicy | POST /policies/{policyId}/activate | policy.activate | commandId, expectedRevision, candidate revision and any required signed procedure receipt → activated revision or truthful refused/pending result. |
| withdrawPolicy | POST /policies/{policyId}/withdraw | policy.withdraw | commandId, expectedRevision, reason and any required signed procedure receipt → committed withdrawal and effective boundary. |
| exportPolicy | GET /policies/{policyId}/export | policy.export | policyId, revision selection and scope → bounded versioned JSON bundle. |
| importPolicy | POST /imports | policy.import | commandId, bundle, new authorised owner scope and reason → validated inactive draft references. |
| reconcilePendingEvidence | POST /evidence/reconcile | policy.evidence.reconcile | bounded event IDs or permitted scope → delivery/receipt status; never fabricates evidence or repeats a distinct mutation. |
| applyCustodialInstruction | POST /custodial-instructions | policy.custodian.manage | source-authenticated instruction ID, exact scoped subject/resource, action, retention/hold basis and issuer evidence → applied, restricted, refused or unknown disposition. |
| getManagementReport | GET /reports | policy.report.view | allowed scope, definition and period filters → fresh scoped counts and freshness time. |
| getReadiness | GET /health | policy.operations.view | no caller-controlled scope → redacted readiness and dependency availability, without credentials or policy content. |

Every protected operation maps to the listed server-side permission and an exact resource. API authentication, CSRF protection where applicable, rate limits, request-size limits and resource checks are enforced before returning protected information. Hiding a control or applying route middleware is not authorisation. Direct calls cannot skip definition validation, resource scope, optimistic revision checks, procedure evidence, audit gating or custodial restrictions. Lists never become an unscoped discovery endpoint.

Successful commands return committed only when the owner transaction is known. Audit-gated changes distinguish committed, pending evidence, refused and unknown; a timeout is not success and callers reconcile by commandId. Invalid inputs map to 400/422, unauthenticated to 401, forbidden to 403 or safe non-disclosing 404, stale revision/idempotency conflict to 409, bounded rate/size limits to 429/413, and provider unavailability or uncertain completion to 503/202 with a reconciliation reference. A simulation or evaluation outcome is a typed result, not an HTTP error.

### 3.2 Permissions

Authorisation is resource- and scope-specific. Each decision checks installation, account standing, active membership where relevant, tenant isolation, requested policy binding, action, current delegation and assurance. No permission implies another, and no role name or group/tenant hierarchy is built into Policy. The host assigns roles and grants through Authorisation. Apply OWASP ASVS 5.0 Level 2 and relevant Level 3 controls for privileged administration, scoped APIs, tenant isolation, data stores and abuse resistance. Sensitive mutations follow Authentication’s current recency and step-up rules; privileged platform administration uses phishing-resistant authentication as required by the Security Standard. Policy sets no separate assurance threshold.

| Permission | Permitted operation |
|---|---|
| policy.definition.register | Register a domain definition during trusted composition only. |
| policy.metadata.view | List permitted policy metadata. |
| policy.content.view | Read permitted rule content. |
| policy.history.view | Read revision and evidence references. |
| policy.create, policy.amend | Create drafts and propose scoped revisions. |
| policy.validate, policy.simulate | Validate or simulate a selected revision. |
| policy.evaluate | Resolve or evaluate only within the caller’s or workload’s authorised scope. |
| policy.activate, policy.withdraw | Change effective policy state after all required conditions. |
| policy.export, policy.import | Export permitted bundles or stage imported drafts. |
| policy.evidence.reconcile | Reconcile Policy’s own pending evidence outbox. |
| policy.custodian.manage | Apply a qualified, source-authenticated custodial instruction. |
| policy.report.view | Read scoped aggregate management reports. |
| policy.operations.view | Read redacted operational readiness. |

Privileged authority changes, platform-wide policy, scope sharing and activation require current server-side authority and the assurance required by the governing authentication and security policy. Policy does not decide assurance thresholds or create platform administrator roles.

### 3.3 Errors

Policy owns stable lower-case dotted codes compatible with Error Normalisation schema 1. The code suffix maps to the stable message key policy.errors.<suffix>. Parameters are omitted by default; an approved schema field path may be supplied, never its value. Categories and retry advice use the shared schema.

| Code | Category | Condition and retry advice |
|---|---|---|
| policy.request.invalid | invalid | Malformed or contradictory request; correct it before retry. |
| policy.definition.unknown | not_found | Definition is not registered; retry only after trusted composition changes. |
| policy.definition.unavailable | unavailable | Required definition version is temporarily unavailable; conditional retry. |
| policy.rule.invalid | invalid | Rule type, operator or reference violates its definition; correct before retry. |
| policy.limit.exceeded | invalid | A fixed request or rule limit is exceeded; retry only with a smaller request. |
| policy.record.not_found | not_found | Record or revision is absent within the authorised scope; no retry. |
| policy.scope.invalid | invalid | Scope is malformed or unsupported by the definition; correct before retry. |
| policy.scope.denied | forbidden | Caller lacks authority for the selected scope; no retry without authority. |
| policy.policy.ambiguous | conflict | Eligible policies have no declared resolution; correct the policy set before retry. |
| policy.clock.unavailable | unavailable | Qualified time is unavailable; conditional retry. |
| policy.revision.conflict | conflict | expectedRevision is stale; retrieve current state before a new command. |
| policy.revision.invalid_transition | conflict | Revision is ineligible for this lifecycle transition; no retry until corrected. |
| policy.procedure.required | conflict | A required signed procedure receipt is missing; retry after completion. |
| policy.procedure.invalid | forbidden | Receipt is untrusted, unbound, replayed or incompatible; do not reuse it. |
| policy.procedure.expired | conflict | Receipt or issuer key is expired or revoked; obtain current evidence. |
| policy.audit.pending | unavailable | Evidence delivery is pending and effective state is unchanged; reconcile by commandId. |
| policy.audit.unavailable | unavailable | Audit could not accept required evidence; conditional retry with the same eventId. |
| policy.evidence.unknown | unavailable | Completion or custodial evidence cannot be verified; no state change. |
| policy.idempotency.conflict | conflict | commandId was reused with different input; do not retry with that identifier. |
| policy.privacy.restricted | forbidden | Qualified restriction or hold prevents disclosure or disposition; no retry until authority changes it. |
| policy.import.invalid | invalid | Bundle or definition version is invalid; correct before retry. |
| policy.cursor.invalid | invalid | Cursor is malformed, expired or bound to another scope; restart the query. |
| policy.rate_limited | throttled | Scoped request rate is exceeded; retry after the bounded server delay. |
| policy.storage.unavailable | unavailable | Owner persistence is unavailable; conditional retry. |
| policy.crypto.unavailable | unavailable | Required digest/signature service or profile is unavailable; conditional retry. |
| policy.iam.unavailable | unavailable | Caller or access decision cannot be established; conditional retry. |
| policy.assurance.insufficient | forbidden | Required current assurance is absent; retry only after approved step-up authentication. |

No-policy and indeterminate are typed evaluation results, not errors; neither is silently converted to an allow decision. Validation errors use safe field paths and message keys and never echo supplied values. Unknown, malformed or incompatible errors produce the shared generic safe projection. Raw exceptions, rules, facts, secrets, stack traces and provider messages are never returned. Retry advice is conditional unless Policy can establish that the operation did not commit and the same idempotency key is safe. Error Normalisation projections reveal neither record existence outside scope nor provider detail.

## 4. Roles, permissions and data protection

The trusted caller and assurance come from the host’s IAM suite. Policy asks Authorisation for a current decision on each protected operation, scoped to the precise record or binding. A client-provided tenant, group, person, owner or platform scope is never trusted. Missing identity, stale assurance, ambiguous access, unavailable IAM or changed membership fails closed. Reads, evaluation, mutation, export and custodial operations are separately authorised.

Every record is bound to one installation and governing account/authority. Tenant scope is explicit and enforced in every query; organisation identity is a separate relation. Policy has no anonymous policy-management or evaluation interface. Public notices and legal-policy documents are published through Publisher; Policy exposes only authorised structured policy data. Cross-tenant or cross-organisation sharing requires an explicit owner-authorised binding, receiving-context authorisation and an attributable event. Moving a person, ending membership or changing a parent group never moves policy ownership or grants access.

Policy facts are untrusted input even when supplied by a domain capability. Validate their structure and declared type, process them only for the requested evaluation, and discard them on completion. Do not include them in caches, logs, errors, audit assertions, events or metrics. Policy content and results are confidential to their governing authority and authorised consumers. No browser cache may retain protected policy content across session or context changes.

The host-supplied PostgreSQL owner connection is separate from migration and diagnostic roles. Policy applies prepared parameterised queries and owner-scope filters; tenant-specific composite keys and row-level policies add containment. It does not use a shared schema, public tables, arbitrary SQL or a cross-tenant superuser runtime role. Requests and expression sizes are bounded to prevent resource exhaustion. Repeated validation/evaluation and exports are rate-limited within the authenticated resource scope.

Mandatory architecture and security invariants cannot be represented as tenant-overridable rules. Policy definitions reject outcomes that purport to grant permissions, bypass security controls or assert legal compliance. Legal uncertainty and mandatory constraints remain with Legal Compliance and the domain owner; a missing required constraint is not treated as satisfied. Holds and privacy instructions affect disclosure, export, retention and erasure only through qualified owner-authenticated custodial instructions. Policy makes no legal determination.

### Accountability, logging and audit

Audit owns the durable evidence, integrity and retention of Policy events. Policy submits attributable evidence for policy.record.created, policy.revision.proposed, policy.revision.activated, policy.record.withdrawn, policy.binding.changed, policy.content.viewed, policy.simulation.executed, policy.export.created, policy.custodial-instruction.applied, policy.evidence.reconciled and policy.access.denied. Each assertion identifies the authenticated actor/workload, action, exact policy/revision and scope, command/correlation ID, qualified time, outcome, reason code and evidence reference. It contains no rules, facts, secrets or free text. Policy audits rule-content/history disclosure before returning the content; metadata lists need only their authorised query. Routine domain evaluation is not duplicated in Policy Audit; the consuming domain records its own applied outcome with the returned revision references. If required Audit intake is unavailable, protected content is not disclosed and a state-changing operation remains pending, never effective.

When Logging is composed, Policy emits structured codes policy.command.rejected, policy.audit.pending, policy.dependency.unavailable, policy.evaluation.indeterminate, policy.storage.failure and policy.outbox.retry_failed at appropriate warning/error levels. Records contain bounded duration, event code, correlation/command ID, provider class and result category only; identifiers are opaque and facts, rule values, user content, secrets and raw errors are excluded. Redacted counts and durations may be sent to Observability without high-cardinality scope, actor or policy labels. Logging or telemetry failure never changes a committed result.

## 5. Dependencies and composition

Policy is an owner of PostgreSQL persistence, not an infrastructure provider. A host supplies its scoped PostgreSQL connection and runs Policy’s migrations and lifecycle within the selected installation. No database schema, migration, credential, network or operator interface is shared with another capability. The infrastructure contract remains the source for provider availability, secure connection allocation, backup, restore and operations.

| Provider or contribution | Requirement and reason | Behaviour when unavailable |
|---|---|---|
| IAM suite via iam-integration: caller-resolution and access-decision-port | Required for caller, standing, assurance and every protected operation. No direct private dependency on Identity, Authentication or Authorisation. | Refuse protected operation; never infer a caller or permit access. |
| Clock: current-time | Required for live effectiveness, expiry and audit timestamps. | Refuse live resolution and time-sensitive mutations; historical simulation remains explicitly non-authoritative only if its required evidence is available. |
| UUID Generator: generate-uuid | Required for owned policy, revision, command and outbox identifiers. | Refuse creation; do not invent a weaker identity. |
| Cryptographic: content-digests, cryptographic-profiles and digital-signatures | Required for canonical revision commitments and verification of bound procedure evidence. | No activation or procedure-gated change without a verified eligible profile and receipt. |
| Audit: evidence-intake | Required for accountable changes, protected rule-content/history disclosure, simulation and export. Policy owns the durable pending outbox and will not report an unaudited effective change or disclose protected content without its required receipt. | Preserve pending evidence; do not activate or expose a result whose required evidence has not been accepted. |
| Error Normalisation: normalise-error | Required for safe public error projection. | Use only the specified generic safe fallback; never expose raw errors. |
| Workflow: signed procedure-requirement-evidence | Information exchange, not a runtime or package dependency. Workflow owns and issues completion receipts; Policy verifies the signed receipt independently for its own governed changes. | Refuse the affected amendment; ordinary policy operations continue. No callback or reciprocal dependency. |
| Privacy and Legal Compliance | Policy exposes a scoped custodial interface and accepts qualified, source-authenticated instructions; their authorities call Policy through its public interface. | No inbound custodial operation is inferred. Policy does not make their decisions or call them synchronously. |
| Message Queue: message-handoff | Optional delivery of Policy’s committed events through its own outbox. | Retain and retry outbox events; direct policy reads and evaluation remain correct. |
| Logging: diagnostic-intake; Observability: signal-intake | Optional redacted diagnostics and operational signals. | Core results remain unchanged; no facts, rules or secrets are emitted. |
| Theme Manager: effective-theme; UI: component-library | Optional reusable Policy workspace. | Headless APIs remain available; no unthemed reusable screens are exposed. |

Policy has no Configuration dependency: governed policy records are Policy-owned information, not technical settings. Fixed safety limits and the definition schema are versioned public behaviour. It has no Scheduler dependency because effective periods are resolved using Clock at request time and retry is explicit. It uses no external system or provider-specific rule language. It has no required Search or external cache dependency; authorised filtering is implemented within its own data boundary, and only immutable compiled rule plans may be cached in process by exact revision and definition version. Effective selections and evaluation results are never served from a stale cache. No cache entry crosses installation or scope.

The optional report-source, help, internationalisation, event and presentation contributions are public contributions, not reverse dependencies. Domain owners supply definitions and facts through typed public contracts; Policy does not import their private code or call them back. These boundaries keep the actual runtime dependency graph acyclic.

## 6. Presentation, help and internationalisation

The optional workspace gives authorised policy administrators a single Policies entry in the host’s active account or organisational workspace. The host supplies navigation and current context; context selection never grants access. The presentation contribution is disabled unless the host supplies Theme Manager’s effective theme and the shared UI component contract. Hosts may compose the public headless operations into their own shell but must not duplicate Policy’s validation, precedence or lifecycle rules.

| Screen | User journey and behaviour |
|---|---|
| Policy overview | Scoped list with clear account/tenant/organisation context, status, definition, effective interval and review date. Search/filter by permitted scope, definition and status; sort and paginate deterministically. Uses listPolicies (policy.metadata.view) and getManagementReport (policy.report.view). Empty, loading, stale, denied and unavailable states explain what is missing without implying access. |
| Policy detail and history | Shows authority, explicit bindings, precedence, effective interval, current and prior revisions, digest, validation state and safe evidence references. Uses getPolicy (policy.content.view) and listRevisions (policy.history.view). The UI distinguishes current, scheduled, draft, withdrawn and expired states. |
| Create and revise | A guided form selects an available domain definition and permitted scope, then presents only its typed fields, operators and allowed outcomes. Uses createPolicy (policy.create), revisePolicy (policy.amend) and validatePolicy (policy.validate). Inline validation explains field-level problems. There is no free-form script editor or hidden scope inheritance. Unsaved work survives a correctable conflict but is cleared on logout or context change. |
| Validate and simulate | Shows validation findings and lets an authorised user enter permitted test facts. Uses validatePolicy (policy.validate) and simulatePolicy (policy.simulate). Labels the result as simulation, identifies the exact candidate revision and shows unknown/conflict reasons and required procedure conditions. It never stores facts or reuses a simulation as a live result. |
| Activate, withdraw and import/export | A review step summarises scope, affected revision and effective time; required procedure evidence is shown as a separate Workflow-owned action. Uses activatePolicy (policy.activate), withdrawPolicy (policy.withdraw), exportPolicy (policy.export) and importPolicy (policy.import). Confirmation precedes consequential changes. Pending audit, uncertain completion and failure states remain visible until reconciled. Import always creates drafts. |

Actions are shown only when useful to the current permission, but the server repeats all checks. Every view and action remains available by keyboard and assistive technology. Use semantic tables with responsive labelled cards at narrow widths, visible focus, non-colour status cues, accessible error summaries and focus restoration. Use design tokens, high contrast, light/dark themes, responsive density, 44-by-44 CSS-pixel touch targets and WCAG 2.2 AA. Desktop, tablet and mobile provide equivalent authorised functionality without horizontal page overflow.

Policy owns the contextual help contribution. Topics cover scope and authority, definitions and supported rule fields, versioning/effective dates, simulation, activation/withdrawal, procedure evidence, import/export and safe handling of unknown results. Help visibility follows the same permissions as the described content and never reveals a hidden policy. The host’s Help capability presents the contribution; Policy does not implement a second help system.

Policy owns interface messages under the policy namespace. Provide en-GB source messages with stable keys for every control, status, validation finding, error, audit-pending state and accessibility announcement. Localised values use BCP 47 language tags and CLDR/ECMA-402 date/time/number formatting. The user’s selected locale is negotiated by the host with an explicit en-GB fallback. Dates are stored as UTC instants and displayed in the authorised user’s locale/time zone; policy expressions and identifiers are never translated. Policy contributes messages to Localisation without depending on its translation workflow.

## 7. Acceptance criteria

The conceptual design is complete when an independent implementation can meet all of the following without deciding domain semantics or asking routine functional questions:

1. A headless consumer can register a versioned domain definition, create and revise a scoped draft, validate and simulate it, activate or withdraw it, resolve current policy and evaluate transient typed facts using only the documented public operations.
2. Every public operation has its owned purpose, exact typed input/output, permission and HTTP mapping where applicable. Every endpoint invokes the same server-side operation and checks; direct invocation cannot bypass scope, validation, procedure, revision, audit or custodial controls.
3. Identical facts, definition version, policy revisions and qualified evaluation time produce the same result. Missing facts, invalid definitions, ties, no applicable policy, unavailable providers and stale revisions remain distinguishable; no unknown result grants access or business success.
4. Changes are immutable, attributable and idempotent. Concurrent revisions conflict explicitly. Procedure receipts bind the exact command, scope and digest; invalid, expired, replayed or unrelated evidence is refused. Workflow is not a runtime dependency of Policy.
5. Audit failure preserves pending evidence and never reports an unaudited revision as effective. Retry and reconciliation do not duplicate changes or events. Restore preserves revisions, digests and outbox state.
6. A principal in one account, tenant, organisation, group or personal scope cannot list, read, evaluate, change, export or infer another scope’s policies without an explicit authorised binding. Parentage, membership, group hierarchy and policy inheritance confer no access.
7. No raw evaluation facts, credentials, secrets or policy contents enter logs, errors, metrics or events. Custodial instructions are source-authenticated, scoped, auditable and respect applicable holds and retention classes.
8. The rule engine rejects undeclared types/operators, arbitrary code, excessive depth/nodes/bytes and unsupported definitions before execution; bounded queries and evaluation complete without partial effects under concurrency and resource exhaustion.
9. Events are committed after their owning transaction, deduplicate by eventId and omit confidential facts. Reports are scoped, current and do not imply a stored evaluation history. Export/import preserves provenance while importing only as inactive drafts.
10. Optional providers fail according to section 5; there is no hidden fallback, private source import, cross-schema access, cross-store atomicity claim or dependency cycle. Infrastructure remains responsible for provider provisioning and recovery.
11. Every workspace action has an authorised operation, a responsive accessible screen, explicit pending/empty/error/success states, localised messages and contextual help. Headless use remains complete when presentation is not composed.
12. G1 acceptance assesses the full design against CDC-01–38, reconciles this record, artefact.json and architecture index, and receives owner acceptance through the protected architecture PR. No implementation, test, build, CI, integrated acceptance or production-readiness claim follows from this conceptual design.

