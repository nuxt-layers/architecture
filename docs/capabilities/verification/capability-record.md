# Verification — conceptual capability specification

Verification assesses evidence about people, organisations, issuers and attributed claims and supplies purpose-limited, provenance-qualified findings. It supports native and external proofing, independent local trust decisions, reconsideration and continuing status assurance without owning external facts or granting access.

## 1. Purpose and ownership

A platform capability with a framework-independent TypeScript core, durable domain records and optional HTTP and native presentation. Holders, relying domains, reviewers, trust administrators and operators use it to establish the strength, scope, validity and limitations of evidence. Native checks and interrogation work without a commercial provider or GUI. External methods require an approved provider and effective constraints.

Verification owns requests, challenges, evidence admissibility, issuer/method trust, findings, local attestations, status observations, disclosure, rechecks, revocation, restricted evidence references and attributable history. Valid signatures do not necessarily establish fact, legal sufficiency or permission.

| Responsibility outside the artefact | Owner |
|---|---|
| Principals, groups, tenants, memberships and digital governance | Identity |
| Sessions, authenticator and authentication assurance | Authentication |
| Roles, grants and access decisions | Authorisation |
| Local legal parties and representation records; original facts | Party and relevant source authorities |
| Portable credential issuance, registry and source revocation | Credentials or external issuer |
| Grades, achievement, awards, recognition, admission, seller standing, hiring, content access, participation | Assessment, Training, Qualification, Enrolment, Marketplace, Recruitment, Publisher, Attendance and relevant domain owners |
| Legal applicability, rights coordination, governed policy and procedures | Legal Compliance, Privacy, designated policy authority and Workflow |
| Provider transport, authenticated callback, secrets and agreements | Integrations and host |
| Federation transport and peers | Federation; receiving installation independently evaluates trust |

Preserve VER-01–12: independent proofing from IAM (01), reusable capability (02), distinct identity/age/representation/eligibility claims (03), minimise originals (04), retain issuer, method, assurance, validity, provenance and revocation (05), replaceable methods (06), standards profiles where appropriate (07), no portable membership or commercial standing (08), local trust per installation (09), bounded freshness and rechecks (10), privacy-preserving age/threshold (11), legal efficacy distinct from cryptographic correctness (12). Age assurance is a claim type, not a separate required artefact. No universal verified flag, reputation score, cross-party tracker, automatic entitlement or credential issuance.

Host selects modes, lawful purposes, resource bindings and optional route placement. Verification owns its rules, persistence, tasks, interfaces and screens. Consumers never duplicate verification rules or access private evidence.

## 2. Functional design and lifecycle

### 2.1 Claims and methods

Each request binds one proposition, subject, purpose, audience, jurisdiction profile and effective policy revision. Multiple claims use separate requests. Representation binds representative, represented party, action/scope and effective interval.

| Claim | Input proposition | Qualified result |
|---|---|---|
| Identity | Policy-registered typed attributes or match to opaque subject | Permitted attribute match/value and proofing strength |
| Age threshold/band | Integer threshold 0–150, at-least or under; inclusive lower/exclusive upper band with lower < upper ≤151 | Boolean or band; no birth date by default |
| Organisation | Registry jurisdiction, identifier scheme/value or approved registration/status attribute | Match or status with registry provenance |
| Representation | Representative, represented party, specific scope and mandate | Support or non-support for precise mandate |
| Issuer trust | Issuer, evidence type, intended use and mandate scope | Scoped sufficiency, not blanket accreditation |
| Eligibility evidence | Registered claim type/version, typed predicate and source attributes | Fact/predicate; domain decides eligibility |

Reject ambiguous, unsupported, unbound or ill-typed claims. Age uses civil calendar, jurisdictional zone and explicit leap-day birthday rule; absent rule means unsupported. Do not calculate age by elapsed seconds. Record calculation date and rule. A reliably false predicate qualifies as false; insufficient confidence is indeterminate. Self-declaration, appearance or payment-card ownership alone is not authoritative. Estimates must carry validated error bounds and conservative margin; no positive threshold where confidence interval intersects it.

Native baseline validates bounded signed JSON/JWS against approved public keys and algorithm profiles, issuer mandate, subject binding, audience, purpose, expiry and source status. Also assess authenticated authoritative source facts and independently corroborated manual evidence. Evidence digest alone does not prove origin. External adapters and wallet formats extend native controls. Biometric capture, matching and storage are excluded from core; approved external method only where lawful, with efficacy, accessibility, anti-spoofing and custody evidence. Method registry defines claim support, source authority, binding, assurance profile, required checks, status protocol, alternatives, validity/freshness and legal applicability. Preserve original assurance scheme and version; no implicit mapping between unlike scales.

Assess authenticity, source authority, holder binding, factual support, status, legal applicability and local reliance independently as supported, insufficient, contradictory, unavailable or not applicable with reason. All required dimensions must be supported before qualification. Explicit reliable negative fact may establish negative proposition.

### 2.2 Processes

| Function / state transition | Trigger and preconditions | Behaviour and invariants | Result and certainty |
|---|---|---|---|
| OpenVerification (VER-I01) | Authorised actor, subject, lawful purpose/audience and effective profile | Deduplicate; validate constraints and procedure; offer approved accessible methods | Created request or refused/unsupported |
| Issue challenge | Open request, bound holder/source, selected method | Unpredictable single-use nonce bound to request, holder, method, audience, installation and expiry; replace earlier challenge atomically | Challenge only |
| SubmitPresentation (VER-I02) | Valid challenge or authenticated provider correlation | Validate size, schema, suite, binding and provenance; consume challenge atomically with receipt; assess or queue | Receipt, pending or committed outcome |
| EvaluateIssuerTrust / VerifyClaim (VER-I03/I04) | Admitted evidence or scoped attestation | Apply dimensions and effective policy; wrong key/scope/binding or known invalid source refused; uncertainty indeterminate | Qualified, refused, unsupported or indeterminate; issuer sufficient/insufficient/rejected/indeterminate |
| Publish finding | Assessment and required evidence custody satisfied | Commit finding, attestation, disclosure scope and event atomically; no positive result before commitment | Qualified proposition, provenance, expiry, caveats |
| CheckAttestationStatus (VER-I05) | Current authority and exact reliance scope | Check local status, required source status, policy and freshness; read-time invalidation | Valid, invalid, expired, revoked, suspended, superseded, unsupported, unavailable or indeterminate |
| RecheckOrChallenge (VER-I06) | Holder/relying owner/operator reason | Preserve original; linked recheck/review; suspend on credible fraud or binding/status doubt | Pending or new version |
| Independent review | Assigned qualified reviewer distinct from submitter and original decision-maker | Corroborate; second reviewer for adverse override/high-risk manual qualification; never waive required checks | Uphold, correct with replacement, refuse, reopen or indeterminate |
| ManageTrustPolicy (VER-I07) | Privileged proposer and distinct approver; applicable verified procedure | Validate scope, keys, methods, assurance, constraints and effective dates; compare-and-set revision | Draft or effective revision; withdrawal invalidates affected reliance immediately |
| SuspendRevokeSupersede (VER-I08) | Qualified source status, holder withdrawal or authorised operator | Scoped reason, effective time, provenance; revocation irreversible for version; queue recheck and notify | Local status, not source revocation |
| ProviderEvidencePort (VER-I09) | Approved connection and authenticated response | Match source receipt, correlation, challenge, audience, replay; reconcile uncertainty before retry; late response cannot resurrect closed case | Receipt, pending, refused or unknown |
| RightsAndEvidenceOperations (VER-I10) | Verified requester/controller and lawful scope | Minimise disclosure, correct via linked result, restrict or erase eligible records; record external receipt separately | Per-record committed/held/refused/unknown outcome |

Request states: created → awaiting-evidence → assessing → awaiting-review if required → qualified/refused/unsupported/indeterminate. Nonterminal cases may cancel or expire. Indeterminate may reopen before deadline with new attempt; otherwise linked request. Terminal results immutable. Cancellation reports external cancellation separately. Attestation active on commitment; may suspend, expire, revoke or supersede. Suspended returns active only after fresh successful same-proposition assessment under effective policy; otherwise replacement. Expired/revoked/superseded terminal. Trust draft → approved → effective → superseded/suspended/withdrawn; rejected cannot activate. Emergency suspension immediate with privileged reason and mandatory evidence; reinstatement independent approval and fresh evaluation. Future-effective changes apply on read when due.

Expiry earliest of source/evidence expiry, method/policy maximum, legal limit and requested expiry. Freshness measured from last successful authoritative status observation, not cache retrieval. Offline denied by default; explicit low-risk profile may allow prior authenticated status within strictest source, caller and policy bound (maximum 24h); never for high-risk or regulated reliance. Withdrawal, source/key compromise, changed binding, source revocation or credible dispute invalidates or suspends affected scope before next positive result even during bulk recheck. Historical status labelled as known at the time, not current authority.

Mutations require expected revision and scoped idempotency key; authenticated source events use source/event ID. Same key and canonical intent returns receipt after reauthorisation; changed intent conflicts. Recheck authority and policy at commitment; no transaction held across remote calls. Durable attempts and compare-and-set reject competing late completions. No cross-owner atomicity.

### 2.3 Logical information

Schema namespace `verification`, scoped application database. All persistent models carry installation, explicit tenant or authorised installation scope (not null-as-global), opaque generated UUID, revision ≥1, creation/update UTC time and actor/service reference; immutable records creation only. External references include owner/type/opaque ID/scope and optional source revision; not access grants. All fields required except optional (0..1), repeated (0..n) or expressly conditional. Restricted personal data unless demonstrated otherwise; bounds §2.5.

| Field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| Request: subject, requester, audience, claim, purpose, jurisdiction, profileRevision | Scoped references; typed claim; registered codes and revision | 1 each | Exact binding and constraints |
| Request: state, deadline, selectedMethod, predecessor | Enum, instant, references | method/predecessor 0..1 | State machine, linked same-scope request |
| Challenge: request, method, binding, nonceCommitment, expiresAt, consumedAt | References, protected digest, instants | consumedAt 0..1 | Raw nonce returned once, never persisted plaintext |
| Evidence: request, challenge, source, issuer/key, method, format/version, provenance, proofDigest | References, profile IDs, bounded provenance, digest | challenge/key 0..1 | Source observed/effective time, binding and approved status reference; no arbitrary URL |
| Evidence: sourceEffectiveAt, observedAt, sourceExpiresAt, custody, retentionUntil, restriction | Instants, external/minimal-local enum, policy ref | sourceExpiresAt 0..1 | Restricted pointer or encrypted minimal proof; no unrestricted originals |
| Assessment: request, evidenceRefs, policyRevision, checkResults, outcome, reasonCodes, checkedAt, assessor | References, dimension results, enum, instant, actor | evidenceRefs 1..n except unsupported; reasons 0..n | Immutable original assurance/profile, caveats and decision |
| Attestation: assessment, claimResult, subjectBinding, purpose, audience, issuer, method, assurance, policyRevision, validity, status | References, typed proposition/value, interval, enum | 1 each | Checked time, freshness deadline, caveats, status reference |
| Attestation: predecessor, successor, statusReason, statusEffectiveAt | References, reason, instant | predecessor/successor 0..1 | Acyclic immutable lineage |
| Status observation: source/attestation, status, sourceRevision, effectiveAt, observedAt, freshUntil, provenance | References, enum, instants | sourceRevision 0..1 | Authenticated observation; failure cannot renew |
| Trust revision: issuer/source, claim/mandate scopes, keys, methods, assurance/profile, jurisdiction, freshness, validity, legal basis, approval, state | Scoped refs, lists, intervals, enum | scopes/keys/methods 1..n; approval conditional on activation | Public keys or protected handles; effective revisions immutable |
| Review: target, reason, reviewer, evidenceRefs, state, decision, linkedOutcome, deadline | References, reason, enum, instant | reviewer/decision/outcome conditional; evidence 0..n | Independent reconsideration |
| Rights case: subject, requester, action, scope, basis, deadline, state, hold, decisions, receipt | Scoped references, action enum, qualified constraint, UTC instant, state enum, per-record results | hold/receipt optional, decisions 0..n | requested → validating → awaiting-authority or processing → completed/partially-completed/refused/held; pending/uncertain external actions remain explicit; cancelled only before irreversible disposition |
| Disclosure/disposition: target, audience/requester, purpose, action, basis, hold, outcome, receipt, time | References, enum, constraints, instant | hold/receipt 0..1 | Minimum fields disclosed or deletion receipt |
| Provider attempt: request, connection, operation, correlation, sourceReceipt, state, nextAttempt, deadline, cost | References, enum, instants, measured money | receipt/nextAttempt/cost 0..1 | Provider receipt, currency, confirmed/provisional; no ledger |
| Work/idempotency/outbox: target, kind, intent digest, key, due, attempts, lease, state, result/event reference | Scoped references, tokens, instants, counter | due/lease/result conditional | Durable accepted work, receipt, sequence, recovery |
| Export: requester, projection/filter, format, state, expiresAt, resultReference | References, bounded filters, CSV/JSON, enum, instant | result conditional | Scope and reauthorised retrieval |

| Relationship | Target model / owner | Cardinality | Integrity and lifecycle rule |
|---|---|---|---|
| Request → challenges, evidence, assessments, reviews, attempts | Verification | 1:0..n | Same scope; one live challenge; no orphan |
| Assessment → evidence and trust revision | Verification | n:1..n evidence except unsupported; n:1 revision | Immutable provenance |
| Attestation → assessment, observations, disclosures | Verification | 1:1 assessment; 1:0..n others | One per qualified assessment; current lineage unique |
| Subject/actor/audience/source → external owner | IAM, Party, issuer, relying domain | n:1 per role | Validate scope; departure revokes access, not history |
| Rights case → dispositions and export | Verification | 1:0..n dispositions, 1:0..n exports | Each per-record result bound to scope and constraint; partial completion remains explicit |
| Event/work/receipt → target | Verification | n:1 | Atomic source state/outbox; minimum tombstone for replay/hold |

Transactional owner schema, scoped uniqueness/referential integrity, separate migration/runtime roles, versioned migrations; derived views rebuildable. No private cross-owner joins. Restore isolated, verify scope, integrity, holds, outbox and external status before promotion; suspend positive reliance until fresh reconciliation. Preserve idempotency and invalidation across restore. Native authorised JSON/CSV export; no raw document/biometric dump, no import of externally issued findings as authoritative local state. Evidence import uses regular validation; migration preserves provenance, receipt and reconciliation.

### 2.4 Work and retention

Durable work: recheck before freshness deadline, expiry, provider reconciliation, review reminders, disposal, invalidation fan-out, outbox. Handler accepts work ID/scope/revision/time, claims bounded lease and compares state. Native authorised due-work invocation or unattended Scheduler mode use same owner handler; no host business logic or process timers as authority. Dispatch each minute; detect overdue/missed/overlapping execution; retry transient faults after 1, 5, 15, 60 minutes then hourly until deadline. Uncertain remote effect reconciled before retry; escalate after 24h, never repeat uncertain non-idempotent call. Cancel work on termination except reconciliation, disposal or evidence delivery. Notice delivery separate, safe link/reference only. No automatic adverse domain decision.

Default retention subject to qualified lawful schedule: challenge secret never stored; replay/idempotency 30 days after termination; transient proof bytes discarded after validation, at most 5 minutes; minimal local evidence 30 days after final outcome; cases/findings/disclosure/review 365 days after final expiry/closure; attempts 90 days after reconciliation; non-personal aggregates 365 days. Keep minimum invalidation/replay tombstone through all reliance/replay windows. Holds suspend deletion only; record authority, scope, review and release. Missing essential retention constraint prevents new processing; uncertain disposal restrict and escalate. Erase derived copies/queued payloads; backups expire per approved schedule; restore reapplies deletion/hold markers before service. External controller/provider receipt separate from local erasure.

### 2.5 Limits and recovery

Defaults: proof 256 KiB, command 64 KiB, JSON depth 16, strings 4 KiB except proof, IDs 128 chars, 32 evidence items/request, 10 challenges/subject/hour, 100 admissions/tenant/minute, 5 concurrent assessments/tenant and 100/installation, page 50 maximum 100, export 10,000 rows/job, work batch 100, remote timeout 10s, request 24h max 30d, challenge 5min max 15min, attestation 30d max 365d, status freshness 15min max 24h (high-risk ≤5min online only), lease 10min. Scope rate limits by actor/subject, tenant, installation, method; fair claims, backpressure, safe retry. No arbitrary code, remote schema/URL resolution, uncontrolled decompression or eviction of authoritative data.

Baseline 100,000 historical requests, 10,000 active attestations, 20 tenants, 50 concurrent callers on 4 vCPU/8 GiB app with scoped PostgreSQL: p95 local status/query ≤250ms, native signed proof ≤1s excluding remote waits, durable acceptance ≤500ms, 20 local requests/s for 10min; include access and persistence. No starvation; external operation returns durable pending rather than block beyond 10s. Target 99.9% monthly local availability excluding maintenance; correctness overrides availability. Committed writes survive process restart; disaster target RPO ≤24h/RTO ≤4h under approved profile; disclose actual coverage and suspend reliance during restore reconciliation.

## 3. Public interfaces

### 3.1 Shared contract

Transport-independent typed operations, implementation publishes exact exports. Trusted server context supplies actor/service assertion, installation, active tenant/group, scope, assurance and correlation; client cannot assert authority. Commands use scoped idempotency and expected revision. Result discriminates accepted/pending, committed/completed, rejected/not-committed, cancelled or uncertain/unknown, with reference, revision, checked/effective time, reason and recoverable receipt. Domain outcome separate from command outcome. Pure validation synchronous, persistence asynchronous completion, external/review/export/bulk work durable pending. Preserve VER-I01–I10 and VER-O01–O09.

| Field | Type | Contents |
|---|---|---|
| RequestInput | Object | Subject, typed claim, purpose, audience, jurisdiction/profile revision, acceptable methods, deadline |
| PresentationInput | Object | Request/challenge, format/version, bounded proof or approved source reference, issuer/method, binding |
| TrustInput | Object | Issuer/source, intended use/mandate, audience, jurisdiction, assurance/profile, evidence reference |
| ClaimCheck | Object | Attestation/evidence ref, exact claim, subject/purpose/audience, required assurance, max age, profile revision |
| RequestView (VER-O01) | Object | ID/revision, state, deadline, method options and challenge only to bound presenter |
| QualifiedFinding (VER-O02/O05) | Object | ID/revision, claim/value, audience-specific opaque subject binding, issuer/source, method/profile/assurance, policy, checked/effective/expiry and freshness, caveats, status ref, disclosure restrictions |
| IssuerFinding (VER-O03) | Object | Scoped sufficient/insufficient/rejected/indeterminate, dimensions, issuer/source, mandate, assurance, policy, times, caveats |
| StatusResult (VER-O04) | Object | State/reason, evaluation and last successful check, freshness bound, expiry, scope, historical label when applicable |
| ReviewResult (VER-O06) | Object | State, original/new ref, permitted reason, deadline, correction/invalidation |
| LifecycleEvent (VER-O07) | Object | Versioned owner event §3.3 |
| Query/Disposition (VER-O08) | Object | Scoped rows/aggregates, revision/as-of/coverage, cursor, per-record result, receipt/redaction |
| OperationalView (VER-O09) | Object | Readiness, work age/count, provider health, failure class, cost/currency/certainty, correlation; no evidence |

### 3.2 Operations and HTTP

Default /api/verification/v1. GET side-effect-free; POST JSON with idempotency and revision precondition where applicable; proof only supported bounded formats. Opaque cursor bound to scope/filter/sort; default createdAt descending then ID, allowed checkedAt/expiry/state sort; filters authorised subject, state, claim kind, purpose, issuer/method, due/date range max 366d. No arbitrary PII search. HTTP 200 completed/query, 201 created, 202 durable pending, 400 invalid, 401 unauthenticated, 403 denied (404 for concealed ID), 409 conflict/replay, 412 stale revision, 413 size, 429 throttle, 503 unavailable, 500 internal; body preserves certainty. Direct API cannot bypass procedure/evidence/authority. Permission prefix verification.; bound holder or scoped service authority mandatory where applicable.

| Typed operation | HTTP method and path | Permission | Input → Output |
|---|---|---|---|
| OpenVerification (VER-I01) | POST /requests | request.create | RequestInput → RequestView |
| ListRequests / GetRequest | GET /requests ; GET /requests/:id | request.read | Filters/cursor or ID → Query/RequestView |
| IssueChallenge | POST /requests/:id/challenges | evidence.submit | Method, revision → RequestView |
| SubmitPresentation (VER-I02) | POST /requests/:id/presentations | evidence.submit | PresentationInput → receipt/finding |
| CancelRequest | POST /requests/:id/cancel | request.cancel | Reason/revision → receipt |
| EvaluateIssuerTrust (VER-I03) | POST /issuer-evaluations | finding.evaluate | TrustInput → IssuerFinding/pending |
| VerifyClaim/Threshold (VER-I04) | POST /claim-evaluations | finding.evaluate | ClaimCheck → qualified/indeterminate/pending |
| GetEvaluation | GET /evaluations/:id | finding.read | ID → assessment and permitted finding |
| GetAttestation / ListAttestations | GET /attestations/:id ; GET /attestations | finding.read | ID/purpose/audience or filters → finding/Query |
| CheckAttestationStatus (VER-I05) | POST /attestations/:id/status-check | finding.check | ClaimCheck, optional historical asOf → StatusResult |
| RecheckOrChallenge (VER-I06) | POST /attestations/:id/rechecks | review.request | Reason, corrective evidence ref → ReviewResult |
| OpenRequestReview | POST /requests/:id/reviews | review.request | Reason/evidence ref → ReviewResult |
| ListReviews / GetReview | GET /reviews ; GET /reviews/:id | review.read | Filter or ID → Query/ReviewResult |
| AssignReview | POST /reviews/:id/assign | review.assign | Reviewer, reason, revision → ReviewResult |
| DecideReview | POST /reviews/:id/decision | review.decide | Evidence refs, decision, reason, revision → ReviewResult |
| ReadRestrictedEvidence | GET /evidence/:id | evidence.read | ID/purpose → minimised review evidence |
| ListTrust / GetTrust | GET /trust ; GET /trust/:id | trust.read | Filters/ID → scoped revisions |
| ProposeTrustPolicy (VER-I07) | POST /trust | trust.propose | Issuer/method revision, constraint refs → draft |
| ApproveTrustPolicy | POST /trust/:id/approve | trust.approve | Revision/procedure receipt → effective revision |
| WithdrawTrustPolicy | POST /trust/:id/withdraw | trust.withdraw | Reason/revision → status/work receipt |
| SuspendRevokeSupersede (VER-I08) | POST /attestations/:id/status-changes | finding.revoke | Action, reason, provenance, effective time, replacement if applicable → StatusResult |
| ReceiveProviderEvidence (VER-I09) | POST /providers/:connection/callback | provider.ingest | Authenticated envelope/receipt/binding → receipt |
| ReconcileProvider | POST /providers/attempts/:id/reconcile | operations.reconcile | Attempt ID/reason → OperationalView |
| DiscloseFinding (VER-I10) | POST /attestations/:id/disclosures | finding.disclose | Recipient/purpose/fields/authority revision → packet/receipt |
| RequestRightsAction | POST /rights | rights.request | Subject/access/correction/export/erasure/restriction → case |
| ApplyDisposition | POST /rights/:id/disposition | rights.manage | Per-record action, constraint/hold/revision → Disposition |
| GetRightsStatus | GET /rights/:id | rights.read | ID → disposition |
| GetSettings / ChangeSettings | GET /settings ; POST /settings/changes | settings.read / settings.manage | Scope or validated intent/approval → effective revision/pending |
| GetReport | GET /reports | report.read | Scope/measures/dimensions/interval → Query |
| RequestExport | POST /exports | report.export | Projection, CSV/JSON, filters → job |
| GetExport / CancelExport | GET /exports/:id ; POST /exports/:id/cancel | report.export | ID/reason → scoped result/cancellation |
| GetOperations | GET /operations | operations.read | Scope → OperationalView |
| RunDueWork | Not HTTP; registered server task | operations.execute | Work ID or bounded batch, scope → receipts |
| ReceiveSourceStatus | Not HTTP; authenticated source event | provider.ingest | Source/event ID, revision, status/effective time → observation/reconciliation |
| GetHelpResources / GetInterfaceMessages | Not HTTP; declared resource contribution | See §6 | Compatible version → resources |
| ComposeVerification / GetPresentationContributions | Not HTTP; server composition | Trusted host | Declared inputs/mode → service/lifecycle/optional contributions |

Export reauthorises generation and delivery; expires after 24h, schema/version, scope, coverage/as-of, minimised rows; UTF-8 JSON and CSV formula-safe cells, bounded streaming, no public object URL. No raw evidence export or broad claimant search/bulk status mutation; bounded individual commands with receipts.

### Qualified awarding-mandate and qualification-claim findings

The existing issuer-trust and qualified-finding interfaces serve Qualification through bounded projections of EvaluateIssuerTrust, VerifyClaim, GetEvaluation and CheckAttestationStatus. This is an additive consumer purpose, not an awarding or recognition decision and not a change to the Credentials-facing facet. The target typed operation evaluateAwardingMandate accepts issuer, exact scheme revision, optional centre and cohort, jurisdiction, requested act, mandate reference, ordered delegation-chain references and asOf. It returns a qualified mandate finding or an explicit pending/unavailable result through the existing evaluation lifecycle; getAwardingMandateFinding reads the finding for the same exact query plus finding reference. The value contains finding, the full query binding, determination (sufficient, insufficient, rejected or indeterminate), authority/evidence references, policy revision, checkedAt, effectiveAt, validUntil, limitations, and qualified chain links (mandate, delegator, delegate, scheme revision, optional centre/cohort, jurisdiction, permitted acts, effectiveAt, validUntil and finding reference). Each parent authority, delegation and ratification required by applicable constraints must be independently current and qualified, and must confer the requested act and scope; no implicit inheritance. A positive result does not itself grant IAM access or make an award decision.

The target verifyQualificationClaim and getQualificationClaimFinding operations qualify exact evidence, claim, subject, issuer, intended use, audience, assurance profile and optional asOf; read also binds finding reference. Value contains finding, full query binding, determination (sufficient, insufficient, rejected or indeterminate), policy revision, evidence references, checkedAt, effectiveAt, validUntil and limitations. Revoked, disputed, stale, partial, unverified or out-of-scope evidence is never a positive finding. Owner evaluation and attestation status remain authoritative. Preserve native evaluation identifiers; duplicate evaluation/request identity honours existing idempotency and status reconciliation.

For this protected source projection, the caller is authenticated by the selected IAM port, and the owner verifies the actual source scope, subject, declared purpose and field-level sharing grant. The source reference preserves owner, resource type, ID, actual installation/tenant/group scope (where applicable) and opaque native revision; never fabricate a group or translate revisions by guessing. A complete response carries exact value and source revision, actual scope, observedAt, asOf and freshUntil; partial/stale responses carry limitations and no positive current inference; concealed, denied, unavailable and unknown carry a safe code and correlation ID only. Historical or superseded facts are not current proof. A changed source revision invalidates reliance and requires an authorised reread. No consumer store access or reverse dependency.

### 3.3 Events, audit, diagnostics and reporting

Business events, schema version 1: VerificationRequested (committed request), AttestationQualified (committed finding), AttestationRefused (refused/unsupported/indeterminate with distinct reason), AttestationSuspended/Revoked/Expired/Superseded, IssuerTrustChanged (effective revision/withdrawal), RecheckRequired (accepted work), ReviewResolved, DisclosureRecorded, DispositionCompleted. Payload event ID/version, source, scoped opaque resource ID, revision/sequence, safe state/reason, occurred/effective time, correlation/causation; no claim value, personal detail, proof or secrets. Atomic outbox; at-least-once Message Queue when distributed mode selected; transport receipt separate. Consumers deduplicate owner/event, reconcile gaps via authorised queries; stale event cannot restore validity. Authorised bounded replay. Consume authenticated source/key/credential invalidation, IAM standing, policy/retention and provider receipts; deduplicate and reconcile current source, no echo loops or authorisation by event.

Audit vocabulary source verification v1: request.opened/cancelled, evidence.submitted/accessed/rejected, finding.evaluated/qualified/refused/disclosed, status.checked/changed, review.opened/assigned/decided, trust.proposed/approved/withdrawn, rights.requested/disposed/held, settings.changed, provider.reconciled, export.requested/delivered, access.denied, work.intervened. Emit on actual security-sensitive actions and outcomes, including material denial, protected read, approval and state change. Capture trusted actor/service, resource/scope, action/outcome/certainty, source/policy/authority/procedure revision, qualified time and correlation; no raw evidence or claim. For positive qualification, sensitive disclosure, trust change, review decision or disposition, durably record authorised intent and obtain required independent Audit custody before committing the protected effect. Atomically record the actual committed outcome and its evidence-delivery intent with the state change. If independent outcome custody is pending, return truthful committed-but-evidence-pending receipt to the authorised operator, withhold positive reliance/disclosure and activation until custody is established; a committed destructive disposition cannot be reversed. Hold/refuse before commitment when intent custody cannot be established. Reconcile outcome custody without repeating business effect. Audit outage must not prevent restrictive emergency invalidation: atomically preserve its required evidence and withhold all affected reliance pending reconciliation. Audit owns evidence history.

Diagnostics source verification v1: provider.unavailable/timeout/malformed/replay, assessment.indeterminate, trust.invalidated, work.overdue/retry/exhausted, persistence.failed, audit.unavailable, outbox.delayed, configuration.invalid, clock.untrusted, capacity.throttled, recovery.reconciled, unexpected.failure. Info recovery/retry; warning expected degradation, malformed/replay, throttle, invalidation, overdue; error unavailable persistence/provider/clock/audit, exhausted work and delayed delivery; critical suspected compromise or integrity loss. Safe source/version, approved provider ref, class, elapsed time, bounded correlation/work age and outcome; never proof, names, DOB, tokens, raw URL/stack/provider text. Diagnostic failure degrades health, bounded non-recursive counters; no reversal. Observability counts, latency, backlog, retries, invalidation and freshness, no subject labels.

Native report source: counts by request state, outcome/reason, claim kind, method/profile, issuer/provider category, authorised tenant, time bucket; completion rate = qualified assessments including reliable negative / all terminal assessments, expose numerator/denominator and unknown separately; median/p95 elapsed, overdue review/recheck, coverage/freshness, confirmed/provisional cost by currency (no mixed sum). Include as-of, source revision, coverage, definitions, corrections; suppress groups <10 beyond privileged case administration, prevent differencing. No person-level reporting or age distribution by default. Reporting consumes projection, native query/export independent. No shared subject/evidence search index or caching positive status, trust or access. Native reports scoped authoritative projections, stale/unavailable never zero.

### 3.4 Errors

Error Normalisation schema 1, source verification, code verification.<suffix>, message key verification.error.<suffix>, explicitly extracted trusted input code, source-supplied certainty; N no retry, C conditional after correction, U reconcile first. Generic fallback for unknown/malformed errors; conceal protected IDs; no raw message/stack.

| Code | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| verification.invalid-input | Invalid schema/threshold/scope / invalid | rejected C | invalid-input; safe field |
| verification.limit-exceeded | Size/query bound / invalid | rejected C reduce | limit-exceeded |
| verification.unauthenticated | Missing assertion / unauthenticated | rejected C authenticate | unauthenticated |
| verification.denied | Scope/purpose/permission/procedure / forbidden | rejected C establish authority | denied |
| verification.not-found | Missing/concealed / not_found | rejected N | not-found |
| verification.assurance-required | Recency/assurance / forbidden | rejected C step-up | assurance-required |
| verification.conflict | Revision/intent mismatch / conflict | rejected C reread | conflict |
| verification.replay | Challenge/event replay / conflict | rejected N; new challenge if permitted | replay |
| verification.expired | Challenge/deadline / conflict | rejected C new request | expired |
| verification.unsupported | No method/profile / invalid | rejected C approved alternative | unsupported |
| verification.evidence-invalid | Authenticity/binding / invalid | rejected or committed refusal C new evidence | evidence-invalid |
| verification.evidence-insufficient | Insufficient support / invalid | committed indeterminate or rejected input C corroborate | evidence-insufficient |
| verification.source-stale | Status beyond freshness / unavailable | no positive outcome C fresh check | source-stale |
| verification.policy-unavailable | Required effective constraint absent / unavailable | not_committed C restore | policy-unavailable |
| verification.provider-unavailable | Source unavailable/malformed / unavailable | pending or not_committed C reconcile | provider-unavailable |
| verification.provider-uncertain | Remote effect unknown / unavailable | uncertain U | provider-uncertain |
| verification.audit-unavailable | Required custody absent / unavailable | hold/not_committed or actual committed pending custody C reconcile | audit-unavailable |
| verification.clock-untrusted | Time assurance absent / unavailable | not_committed C restore | clock-untrusted |
| verification.throttled | Scoped capacity / throttled | rejected C bounded retry | throttled |
| verification.storage-unavailable | Persistence/commit failure / unavailable | not_committed or uncertain U | storage-unavailable |
| verification.hold-active | Verified hold / conflict | held/rejected C authorised release | hold-active |
| verification.internal | Unexpected / internal | actual known or unknown U | internal generic |

Negative reliable predicates, expired/revoked or indeterminate findings are typed domain results, not automatically errors. Normalisation never determines outcome or triggers retry.

## 4. Roles, permissions and data protection

All protected operations use authoritative server-side IAM. Accountless holder mode if enabled uses qualified Authentication guest/service assertion plus bound single-use challenge; no anonymous privileged access. Identity supplies current standing, group/tenant and active scope. Client identifier, parent tenant, platform administrator, membership or subscription does not grant evidence access. Installation trust catalogue contains public keys/method metadata only; tenant case history isolated. Tenant may narrow explicitly shared defaults. Cross-tenant reliance is a new lawful authorised recipient-scoped disclosure and independent assessment, never shared case store. Independent installations have separate resources, policies, trust and secrets. Departure revokes access/assignments. Infrastructure operator distinct from application/evidence authority. Missing current authority fails closed.

| Permission | Purpose / action | Resource and scope | Authority / constraints |
|---|---|---|---|
| verification.request.create/read/cancel | Initiate/inspect/cancel | Bound or delegated case | Separate grants |
| verification.evidence.submit/read | Present/examine | Bound challenge or assigned review | Read elevated qualified reviewer |
| verification.finding.evaluate/read/check/disclose/revoke | Assess/read/check/disclose/invalidate | Exact subject, purpose, audience and resource | Disclosure/revocation elevated |
| verification.review.request/read/assign/decide | Dispute/assign/decide | Bound or assigned case | Decision elevated; separate duties |
| verification.trust.read/propose/approve/withdraw | Govern trust | Explicit tenant/installation scope | Elevated changes, distinct approver |
| verification.provider.ingest | Source intake | Approved connection/method/attempt | Service only |
| verification.rights.request/read/manage | Rights and disposition | Verified subject/controller | Manage elevated; hold/authority |
| verification.settings.read/manage | Settings | Explicit scope | Manage elevated |
| verification.report.read/export | Aggregate/export | Authorised scope | Personal export elevated |
| verification.operations.read/reconcile/execute | Health/recovery/task | Assigned scope | Reconcile elevated; execute service |

Slash-separated names are distinct identifiers. Elevated human operations require phishing-resistant authentication, AAL2-equivalent or stronger governing assurance, recency ≤5min; ordinary current assertion and policy-required assurance. Require AAL3 where mandated; no partial-level compliance claim. Recheck at commit and delivery. Validate independently produced procedure completion bound to intent/resource/revision under ADR-0018; Workflow owns procedure, Verification owns evidence reconsideration. Commercial entitlement never grants access.

Prefer external custody/selective disclosure. No raw national ID or biometric storage in native mode. Exceptional minimal proof requires controller-approved purpose, lawful basis, encryption, custody and retention; no evidence in browser storage, analytics or logs. Approved crypto profiles, authenticated encryption, scoped key handles, rotation/revocation, TLS, role-separated database, RLS containment and encrypted backups. Reject replay, issuer confusion, spoofing, substitution, SSRF, injection, enumeration and resource abuse; no arbitrary key URLs, executable proof rendering or linkable cross-purpose status endpoints. Clear notice, accessible alternatives, lawful access/correction/erasure/restriction and independent reconsideration. Consent when required obtained by owner before processing; not universal lawful basis. Apply ASVS 5.0 L2 plus relevant L3, Security/Privacy Standards, threat model and storage register.

Legal Compliance qualifies jurisdiction, category, operative rule version, lawful basis, transfer/residency, evidence/certification, retention and purpose; Privacy qualifies disclosure/rights. Consume authenticated, effective scoped inputs independently of any reciprocal live callback; missing/expired/contradictory required constraint prevents affected processing. No universal provider, national identifier or recognition. Support China, Russia, Saudi Arabia and other profiles where lawfully selected, without assuming provider availability, anonymity or transfer permission.

Apply UK GDPR/GDPR and applicable law; UK Online Safety Act and [Ofcom age assurance](https://www.ofcom.org.uk/online-safety/protecting-children/age-assurance) assess technical accuracy, robustness, reliability, fairness, accessibility and effectiveness; consultation distinct from effective law. UK [DVS trust framework](https://www.gov.uk/government/collections/uk-digital-verification-services-trust-framework) and [GPG45](https://www.gov.uk/government/publications/how-to-check-someones-identity-1-0) use operative version and certification/registration where applicable, including gamma-to-1.0 transition. EU [2024/1183](https://eur-lex.europa.eu/eli/reg/2024/1183/oj/eng), eIDAS/EUDI implementing acts for relevant roles. NIST [SP800-63A-4](https://pages.nist.gov/800-63-4/sp800-63a.html) proofing/IAL distinct from 63B/63C. ISO/IEC TS29003, ISO/IEC 30107-3 (biometric only), ETSI TS119461, ISO/IEC 27001/27701/29100 inform selected assurance/privacy controls. Pin effective editions and applicability, review on change; no certification inferred.

Native approved JWS/JWT profile with explicit suite/key allowlist and bound claims. Optional W3C VC Data Model 2.0, Data Integrity/JOSE/COSE, [Bitstring Status List 1.0](https://www.w3.org/TR/vc-bitstring-status-list/), OpenID4VP 1.0/HAIP 1.0, RFC9901 SD-JWT, ISO/IEC 18013-5/TS18013-7; OpenID4VCI issuance belongs to Credentials. Reject unsupported versions/remote contexts; preserve provenance. See [Resources](../../../RESOURCES.md). Prefer maintained permissive narrow libraries (jose, Ajv, Identity Common TS or suitable specialist adapters); avoid obsolete standalone oid4vc-ts/sd-jwt-js foundations and broad agent frameworks without justification; cryptographic owner supplies shared primitives. Verify exact release licence/source/provenance/security/compatibility before selection.

## 5. Dependencies and composition

Single composition entry point with documented provider-neutral ports and declared lifecycle, permissions, errors, settings, work, events, report source, help/messages and optional HTTP/GUI. Core independent of Nuxt, host supplies shared structural ports under ADR-0012, no consumer evaluator/relay or Nitro plugin. Actual exports and resource requirements belong to implementation contracts.

| Dependency or contribution | Public contract / resource | Required or optional / applicability | Inputs, outputs and behaviour when unavailable or failing |
|---|---|---|---|
| Identity, Authentication, Authorisation | standing-query, authentication-assertion, access-decision | Required | Current actor/scope/decision; deny without authority |
| Clock | current-time, temporal-validation, temporal-arithmetic | Required | Qualified UTC, uncertainty and validity; block positive/time-sensitive operations if unknown |
| Cryptographic, UUID Generator | profiles, digests, digital-signatures, authenticated-encryption, generate-uuid | Required | Proof, protected state and IDs; fail affected operation |
| Error Normalisation | normalise-error | Required | Source catalogue → safe projection |
| Audit | evidence-intake | Required operational evidence | Independent receipt; hold affected sensitive actions |
| Configuration | setting-declaration, effective-settings | Required | Effective scoped revisions; block affected operations if unavailable |
| Logging | diagnostic-intake | Required operational composition | Safe diagnostic receipt; degraded health, no rollback |
| Integrations | provider-operation, callback-intake, connection-management | Required remote mode; optional natively | Authenticated provider evidence/receipt; no remote mode absent binding |
| Scheduler | schedule-registration, occurrence-dispatch | Required unattended; optional native | Same owner task; authorised native invocation and read-time expiry |
| Message Queue | message-handoff | Required distributed mode; optional local | Outbox delivery; native queries and pending outbox remain |
| Observability / Notifications | signal-intake / notice-intake | Optional | Safe signals/notices; native progress/health remains |
| Theme Manager / UI | effective-theme / component-library | Required enabled GUI; optional headless | No unstyled mode |
| Help / Localisation | Resource contribution / translation-handoff | Optional discovery/translation | Native resources/original evidence remain |
| PostgreSQL | Host scoped database port | Required all modes | Owner schema, transactions, migrations, restricted roles, backups; refuse unsafe store |
| External evidence custody | Approved scoped connection | Required selected externally held evidence | No raw-document fallback |

Legal Compliance, Privacy, governed policy, Workflow procedure receipts, Party facts, source credential status and relying-domain requests are independently supplied authenticated data representations with scope, version, expiry and authority; not live reciprocal calls. Legal Compliance and Workflow may consume Verification findings; do not call a provider waiting on same finding. Validate source status through independent evidence or approved Integrations connection; no Credentials callback to evaluate Verification's own finding. Federation transports only. Reporting consumes source, not reverse requirement. Resolve selected-mode contract graph, initialise upstream providers first, reject actual cycles, bound interactions and deduplicate events. Optional means absence of that feature, never unsafe fallback.

Infrastructure: application PostgreSQL 18 and qualified UTC via scoped host resources; unattended mode accepted execution provider through Scheduler. No direct Temporal database, infrastructure admin account or shared cache/search/object storage required. Installation isolation, DEP-01–08, synthetic Desktop data only; live mode requires real approved provider and legal/custody acceptance.

### Configuration and operations

Configuration owns settings mechanism; Verification declares definitions/validation, owns domain trust revisions. Installation defaults → tenant narrowing → stricter request. No group/user override of legal floor. Non-secret values or opaque handles only. settings.read/manage, trust changes separate. Invalid change rejected, previous still-valid revision retained; unknown required revision blocks affected work. Tightening invalidates relevant reliance immediately; loosening never retroactive upgrade.

| Setting | Type / default | Scope / constraints | Authority and activation |
|---|---|---|---|
| verification.enabled-methods | Set of method revision IDs / native eligible | Approved subset | settings.manage plus trust approval |
| verification.jurisdiction-profiles | Map jurisdiction/purpose → profile / no regulated profile | Required applicable case; no fallback | Trust/qualified legal authority |
| verification.request-ttl, challenge-ttl, attestation-ttl, status-freshness, offline-max | Durations / §2.5; offline 0 | Bounds §2.5; tenant narrows | Effective revision |
| verification.retention | Per-record duration map / §2.4 | Lawful schedule/holds | Controller authority |
| verification.capacity | Integer limits / §2.5 | Within installation maxima | settings.manage |
| verification.provider-timeout, retry-profile, work-lease | Duration/schedule / §2.4–5 | Bounded, idempotent retry only | settings.manage |
| verification.assurance-profiles | Approved refs / native profile | No implicit mappings | Trust approval |
| verification.connections | Method → opaque connection/key handles / empty | Required remote method; no secrets | Connection authority |
| verification.presentation, unattended, distributed, notices | Booleans / false | Selected providers required | Host/settings authority |

Initialise compatible schema, roles, time, crypto, settings and required providers; reconcile unfinished work/outbox before readiness. No implicit trust bootstrap. Report mode readiness, last qualified time, provider coverage, overdue work, evidence backlog, safe capacity. Configured ≠ available ≠ authorised ≠ operational. Shutdown stops admission, persists accepted work, releases leases, closes resources. Restart resumes without duplicate effects. Restrict mutations/positive status during unsafe maintenance. Versioned compatible contracts and migrations preserve historical semantics; reject incompatible event versions without losing receipt; controlled deprecation and rollback, no unplanned breaking upgrade. Scoped accountable operator intervention only.

### Quality cooperation

Supply issuer-trust and qualified-finding through the existing EvaluateIssuerTrust, VerifyClaim, GetEvaluation and CheckAttestationStatus conceptual operations; exact purpose, audience, profile, source, subject, validity and restrictions must be qualified. Preserve existing Credentials- and age-assurance-facing facets and their permissions; no implicit grant to Quality. The canonical minimum exchange shape, source mapping, failure semantics and independent acceptance obligations are in [Quality — qualified cross-owner exchange](../quality/capability-record.md#qualified-cross-owner-exchange-compatibility-1). This is conditional information exchange under the existing ownership and public interface families, not a required runtime dependency, new permission or change to an existing consumer contract.

## 6. Presentation, help and internationalisation

Complete headless mode; optional Verification-owned workspace and contextual holder widget, default prefix /verification, host navigation link/admin launcher. Accountless entry only configured bound challenge mode. No duplicate sign-in/admin. Theme Manager/UI mandatory when enabled. Authorised SSR, no protected prefetch, clear scope/sensitive inputs on sign-out/navigation. All screens responsive desktop/tablet/mobile, light/dark/high contrast, WCAG 2.2 AA, keyboard/touch, visible focus, semantic tables, announced validation and pending state, reduced motion; no colour-only status or forced inaccessible biometric route. Common loading/empty/partial/unknown/unavailable/denied/success/failure; show certainty/currentness, confirm destructive actions, safe retry receipt, server reauthorisation. Each screen uses message family verification.screen.<screen> and help topic verification.<screen>.

| Screen / default route | Purpose, fields and interactions | Public operations / permission |
|---|---|---|
| Dashboard / | Counts, unknowns, expiry, work and provider health; filtered drill-down | GetReport/GetOperations; report.read/operations.read |
| Requests /requests, /new | Filters/cursor/sort; subject, purpose, audience, claim, jurisdiction, method/deadline | ListRequests/OpenVerification; request.read/create |
| Case /requests/:id | State, method, deadline, result, caveats, safe history, cancel/review | GetRequest/CancelRequest/OpenRequestReview; corresponding grants |
| Holder /mine, /present/:id | Bound purpose notice, method/challenge/proof, progress, alternative, disclosure and status | IssueChallenge/SubmitPresentation/GetRequest/GetAttestation/CheckAttestationStatus; scoped grants |
| Evidence review /reviews, /reviews/:id | Assigned queue, due, minimal evidence, dimensions, assignment, decision/correction | ListReviews/GetReview/ReadRestrictedEvidence/AssignReview/DecideReview; review/evidence grants |
| Appeals /appeals | Dispute reason, corrective evidence and independent outcome | RecheckOrChallenge/OpenRequestReview/GetReview; review grants |
| Attestations /attestations, /attestations/:id | Proposition, issuer/method, scope, freshness, caveats, status, disclosure/invalidation | ListAttestations/GetAttestation/CheckAttestationStatus/DiscloseFinding/SuspendRevokeSupersede; finding grants |
| Issuer trust /issuers | Issuer/key/method, mandate, assurance, validity, proposal/approval/withdrawal | ListTrust/GetTrust/ProposeTrustPolicy/ApproveTrustPolicy/WithdrawTrustPolicy; trust grants |
| Providers /providers | Safe state, attempt/reconciliation and cost, no secrets | GetOperations/ReconcileProvider; operations grants |
| Rights /rights/:id | Access/correction/erasure/restriction, hold/outcome | RequestRightsAction/GetRightsStatus/ApplyDisposition; rights grants |
| Reports /reports | Measures, dimensions, interval, coverage, export/cancel | GetReport/RequestExport/GetExport/CancelExport; report grants |
| Settings /settings | Effective revision, limits, methods/profile, validation/change | GetSettings/ChangeSettings; settings grants |

Dashboard hides unauthorised panels, never zero for unknown. Contextual widget uses same typed operations and binding; relying domain receives authorised disclosure only. Native root help/ and i18n/ per ADR-0011, source-scoped contribution with locale/version/visibility. Standalone CONTRACT.md includes install, modes, ports, operations, storage, permissions, errors, provider requirements, lifecycle and safe example; maintainer technical design/storage register separate.

| Context / topic | Audience and access | Required coverage | Locale / contribution constraints |
|---|---|---|---|
| verification.dashboard, requests, case, holder, attestations | Authorised holder/consumer | Claim, purpose, proof, deadline, status, disclosure and alternative | en-GB; no PII |
| verification.review, appeals, issuers | Reviewer/admin/bound appellant | Independence, assurance, disputes, revocation and approval | Scoped visibility |
| verification.providers, rights, reports, settings | Corresponding permissions | Reconciliation, holds, export, settings/errors | Restricted operational detail |
| verification.integration | Developer/operator | Ports, modes, safe outcomes, custody/recovery | Version-compatible |

| Message key / key family | Usage and coverage | Approved parameters | Locale / formatting constraints |
|---|---|---|---|
| verification.screen.<screen>.<field-or-action> | All fields/actions/hints/confirmations/loading/empty/error states | Safe count, duration, instant, authorised label | Complete en-GB initial catalogue |
| verification.state.<state>, verification.reason.<code> | Every lifecycle state and safe reason | Optional count/expiry | Unknown distinct from negative |
| verification.claim.<kind>, verification.method.<method> | All claim/method labels, assurance caveats | Threshold/band integers, approved label | Locale never changes semantics |
| verification.error.<suffix> | Every error and generic unknown | Safe field/limit/duration | No personal/provider text |
| verification.notice.<event> | Review, expiry, invalidation, rights progress | Opaque safe reference/link and time | No claim value |

BCP47 user locale → installation default → en-GB, CLDR/ECMA-402 date/time/number/currency, direction-aware layout. Original evidence language authoritative; authorised minimised translation via Localisation labelled derived. No unapproved evidence translation or tracking.

## 7. Acceptance criteria

Apply governing Architecture, Capability, Engineering, Security, Privacy, Identity and Access, Presentation, TypeScript, Nuxt and Composition Standards, ADR-0001/0002/0003/0005/0006/0008/0009/0011/0012/0016/0017/0018/0019/0020/0021/0022, canonical information/persistence and installation architecture.

| Gate | Outcome / requirement reference | Acceptance condition |
|---|---|---|
| G2 | §1–3 functionality | All claim types, native methods, states, typed/HTTP mappings, errors, events, schema, queries/export implemented with qualified outcomes |
| G2 | §2–5 integrity | Scoped migrations, idempotency, outbox, evidence, permissions/settings, work, safe diagnostics, storage register and standalone contract consistent |
| G2 | §6 resources | Complete native help/messages and enabled optional workspace; no GUI dependency headless |
| G3 | Native proof | Approved issuer/binding qualifies precise proposition; false distinct from insufficient, forged, revoked, expired, stale, unsupported or unavailable; no DOB by default |
| G3 | Trust/status | Replay, wrong audience/key/holder, concurrency, policy withdrawal, offline bound, clock/status outage never false positive; read-time invalidation and linked independent review |
| G3 | External modes | Real approved connections; replay, malformed, uncertain commit, cancellation/late callback, failure/reconciliation no duplicates; absent mode unavailable |
| G3 | IAM/privacy | Tenant/group/subject/audience/purpose/installation negative tests, no enumeration, guest/service scope, elevated recency, independent procedure, mandatory Audit failure, holds/erasure/export |
| G3 | Recovery | Restart accepted/committed boundaries, missed/overlapping work, duplicate/reordered events, Audit/Logging/Reporting outages, restore; no lost commit or unsafe reliance |
| G3 | Capacity | §2.5 measured bounds/latency/throughput and scoped throttling with real persistence/access; profile RPO/RTO |
| G3 | Independent contract | Consume root CONTRACT.md alone, one entry point, ≤50 host composition lines, no private access/reimplementation, CSV/JSON, enabled/absent modes |
| G3 | Presentation | Complete holder/reviewer/admin alternative, denied/unknown/cancel journeys, keyboard/screen reader, mobile/tablet/desktop, contrast/light/dark, server authority |
| G4 | Cross-owner journeys | Identity/Party representation, Assessment issuer trust, age threshold, Credentials status, Federation receipt; domain independently decides, revocation/correction propagated |
| G4 | Installation | Accepted real scoped infrastructure, selected Scheduler/Queue/Integrations, IAM/config/evidence/resource bindings, no cycle/direct API bypass, measured composition |
| G4 | Regulated mode | Each enabled profile current legal scope, documented efficacy, certification where required, custody/transfer and accessible alternative; no universal compliance claim |

No material unresolved conceptual relationship remains in this scope; required source-owned constraints are independently supplied inputs, and selected mode dependencies are explicitly declared. Actual provider selection, published implementation contracts, selected jurisdiction-specific effective profiles and real operational evidence belong to later gates. No implementation availability or certification is asserted.
