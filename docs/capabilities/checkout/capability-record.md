# Checkout

Checkout provides an independently consumable purchase journey from qualified proposal to attributable confirmation, durable submission and verified result. It serves guest and authenticated buyers, authorised organisational representatives, external/headless consumers and scoped operators.

## 1. Purpose and ownership

Checkout provides a reusable purchase journey from a qualified proposal to customer confirmation, submission and verified results. Any authorised application can use it, including Shop, Booking, Membership and external consumers. Neither Shop nor Shopping Basket is mandatory.

Checkout merits independent Domain ownership because its confirmation, attempt and recovery lifecycle is distinct from saved purchase intent, accepted orders and generic process progression. A stateless helper cannot provide durable recovery. A Process-only solution would move purchase-specific decisions into a generic capability. The core is framework-independent TypeScript; optional Nuxt presentation is separable. The default deployment is a modular monolith with durable workers.

Checkout owns:

- Mutable sessions: stable identity, revision, holder binding, initiating channel, tenant/seller scope, selections, preparation validity and profile revision.
- Immutable confirmed attempts: source proposal and quote revisions, minimum evidence of the terms actually shown and agreed, seller attribution, currency, confirmation time, completion criteria and submission key.
- Coordination: durable operation intents, stable owner-operation identifiers, source-qualified results, per-group disposition, recovery history and compensation requests.

Checkout does not own the basket, product, price, discounts, tax, exchange rate, seller/listing eligibility, reservations, accepted order, charge, invoice, ledger, payment, fulfilment, entitlement, personal profile or generic process/approval state. It is not a merchant of record, payment intermediary, legal interpreter, escrow or payout service.

Use host-supplied PostgreSQL infrastructure, Checkout-owned schema, migrations, persistence adapters and transactional outbox. Keep minimum snapshots and opaque source references; never access another owner's private schema. Optional Process retains its own generic instance and checkpoints. Checkout owns only its purchase-specific confirmation, operation correlation and disposition.

## 2. Functional design and lifecycle

**Session:** open → prepared → awaiting confirmation → confirmed → submitted; unsubmitted sessions may become abandoned or expired. A submitted session links to an immutable attempt. Changing material terms invalidates preparation. Expiry or browser closure never abandons submitted work.

**Attempt:** submitted → processing / customer action required / approval pending → completed, partially completed, rejected or cancelled; recovery required is an unresolved state, not final failure. A terminal result contradicted by qualified source evidence reopens recovery on the same attempt; append corrections and preserve previous evidence. Source operation outcomes remain distinct from the overall checkout result.

### Approved first-release profiles and execution

Use validated profiles, not arbitrary scripts. Each profile identifies the source offer/commitment authority, required checks, payment/fulfilment modes, seller grouping, completion criteria, permitted compensation and policy revision. Record the effective profile at confirmation. Current mandatory source restrictions still apply.

Support direct and basket-based checkout, guest and authenticated buyers, authorised representatives, physical and digital purchases, bookings, subscription initiation, zero-price and approved credit purchases, ordinary one-off payments and qualified seller-separated transactions. Recurring collection belongs to Subscription/Billing and execution to Payment Gateway; financing, escrow and split payouts are deferred.

1. Start from a qualified proposal or pinned basket revision. Verify holder, scope, seller, eligibility, current quote, terms and availability.
2. Present seller identity, goods/services, quantities, mandatory fees/taxes, exact payable amount and currency, delivery/collection, expiry, material terms and payment obligation. Use source-supplied amounts, checking arithmetic consistency without calculating price rules, taxes, FX or delivery charges. Never combine currencies into one total. Buyer, payer, recipient and payee may differ where authorised.
3. Obtain attributable confirmation of the exact prepared revision. Keep purchase agreement separate from marketing/privacy consent and recurring mandates. Reconfirm changes to amount, currency, seller, quantity, terms or fulfilment commitments before further affected irreversible acts.
4. Obtain applicable owner reservations or promotion holds. A pending Order is the normal commercial source for retail; another source may substitute only if its public contract establishes equivalent commitment and independent collection authority. Checkout cannot confer collection authority itself.
5. Coordinate eligible owner operations. A typical card journey holds stock, submits a pending Order, obtains collection authority, authorises payment, obtains seller acceptance and captures immediately or at dispatch as policy permits. Other profiles may accept before payment, require approval, use immediate-only rails, credit or free purchase. Buyer confirmation is not seller acceptance; authorisation is not capture; capture is not settlement.
6. Verify results against the profile. Return qualified owner references and notify the customer through the appropriate service. Returns, amendments and refunds after completion remain with source owners.

### Expiry, concurrency and recovery

Preparation validity ends at the earliest applicable quote, hold or policy expiry. Session inactivity is configurable within source constraints. Reopen expired unsubmitted sessions only after refreshing facts and confirmation. A material edit returns the session to open and invalidates preparation and confirmation. Abandoned sessions are closed. Submitted sessions are immutable as purchase intent; each confirmation produces at most one attempt. A second submission returns the original attempt, even with another key. Persist operation intent before dispatch; use stable attempt/step/seller keys, expected revisions and worker fencing. Repeating a key with changed payload is a conflict.

On timeout, cancellation, decline or interrupted execution, read back the original operation. Retry only if its owner establishes duplicate safety; never retry unknown money movement with a fresh key or silently switch providers. Use bounded backoff and escalate unresolved operations. Request void, refund, cancellation or release only under independent owner authority. Preserve committed facts and residual obligations; no distributed rollback, manual mark-paid override or automatic refund for browser closure.

### Seller groups and completion

Each seller has separate terms, commercial commitments, eligible merchant/payment operations, taxes and line outcomes. Disclose possible partial completion before confirmation. Do not offer purported atomic multi-seller checkout without owner guarantees. Use seller-separated collection in v1; unsupported consolidated collection is blocked. A single payment across sellers would require a separately qualified merchant-of-record and collection/allocation model. Restrict seller visibility to permitted groups.

Complete only when all required groups meet profile criteria. Partial completion requires at least one completed group and known non-complete results for the others. Unknown mandatory outcomes take precedence as pending/recovery required; show confirmed groups separately. Terminal rejection/cancellation requires known results and resolved obligations or an explicitly recorded residual exception. Accepted orders with deferred capture may satisfy checkout only when the profile allows it; label payment authorised/deferred, not paid. Resubmit failed groups only with fresh confirmation and duplicate protection. After submission, cancellation is a request pending owner reconciliation.

### Illustrative completion policies

| Journey | Required evidence (conditional on offer) |
|---|---|
| Physical goods | Seller-accepted Order, required reservation and payment authorisation/capture or approved credit terms; dispatch later |
| Booking/event/course | Applicable capacity/eligibility hold and source confirmation plus required payment; no automatic admission or qualification |
| Subscription/membership/hosted service | Authorised agreement/admission/source commitment and required initial charge/payment; provisioning and recurring mandate separately authorised |
| Free | Qualified zero payable amount and source acceptance; no payment operation |
| Procurement | Buyer representation, seller acceptance and applicable approval/credit terms; no immediate payment required |
| Digital | Qualified commercial acceptance and required verified payment; entitlement owner independently grants access |

### Owned logical information and durable work

Use private PostgreSQL schema `checkout`. All persistent records are scoped by installation, tenant and resource/group; installation may be implicit only in physically exclusive storage. Use UUID Generator for owned identifiers, Clock-qualified UTC instants, positive monotonic revisions and canonical public definitions under Information architecture. Source references specify owner/type/opaque ID/revision/scope; money is exact lossless decimal or minor-unit integer with ISO 4217 currency and scale; quantities are positive exact decimals with source unit and limits. Required fields unless marked ?. All foreign keys preserve scope; no cross-owner private schema references. The source remains authoritative for copied facts.

| Entity | Logical fields and integrity |
|---|---|
| Session | ID PK, scope, revision, holder kind guest/account/service and reference, guest proof verifier?, channel, profile/revision, source proposal ref, basket ref?, selections (bounded item/quantity/options/contact/fulfilment refs), preparation ID?, state, created/updated/expiry. |
| Preparation | ID PK, session FK, session revision, quote/source/policy refs, seller groups and lines, eligible routes, disclosure/acknowledgement requirements, observed and valid-until time, canonical digest. Immutable; invalidated by material change. |
| Confirmation | ID PK, preparation and session FKs, unique prepared revision, digest, actor/holder, representation and assurance refs?, agreed terms versions, displayed values and acknowledgements, locale, route/payment obligation, policy/procedure evidence refs?, confirmed time. Immutable. |
| Attempt | ID PK, confirmation FK unique, session FK, scope/revision, pinned profile, disposition, correlation, accepted/updated/completed? times, cancellation request?, residual exception?, last observation?, next due?, executor and fence. |
| Seller group | ID PK, exactly one preparation or attempt parent, seller/merchant/payee refs and scope, currency, subtotal/discount/tax/mandatory fee/total, quote and terms, fulfilment ref?, payment mode, commitment/payment refs?, required step facts, disposition, observation/expiry?. Unique seller/currency per parent. |
| Line | ID PK, group FK, source line/item/variant refs, quantity/unit/options, displayed description and qualified amounts, fulfilment/reservation ref?, disposition, observation?. Unique source line within group; totals reconcile with quote. |
| Operation | ID PK, attempt/group FKs, step/owner, stable owner operation key unique in scope, request digest, source authority/preconditions, state, qualified result ref/safe code?, created/dispatched?/observed?/due? times, dispatch count, claim/fence, compensation-of FK?, receipt provenance. |
| History | ID PK, exactly one session/attempt FK, revision, action, actor/workload, assurance?, reason?, policy/source refs, previous/new disposition, occurred/observed times, correlation, evidence receipt?. Append-only; corrections link prior record. |
| Command receipt | Scope, caller/holder, operation, idempotency key, digest, result ref, outcome, recorded/expiry times. Unique scope/caller/operation/key; submitted-operation replay guard retained while source replay remains possible. |
| Outbox/inbox | Event ID, owner/schema version, scope, aggregate/revision, type, safe payload, causation/correlation, occurred/observed times, delivery state, attempt count, due time. Unique event identity. |

An owner operation moves intended → dispatched → pending/action-required/unknown → known succeeded or rejected. Retry retains the same identity and increments dispatch count. Withdraw only never-dispatched work or owner-confirmed cancellation. Compensation is a new linked owner operation, not rollback. Persist owned transitions, command receipt and outbox atomically; no distributed atomicity. Use fenced, recoverable claims and expected revision. A worker restart reconciles original operations before dispatch. Current mandatory source restrictions and policy remain binding; changes require revalidation and fresh confirmation where material. Never accept unverified client price, owner result or callback.

Expiry is inclusive at the earliest qualified deadline; browser time is not authoritative. Use Clock elapsed durations, UTC instants, local zone only for presentation. Missing qualified time blocks time-sensitive and irreversible work. Sweep due expiry/reconciliation/retention every configured interval; overdue ticks resume from durable due time, overlap shares claims, worker shutdown stops intake, persists checkpoints and fences outstanding claims. Cancel before submission releases holds through owners; after submission requires owner reconciliation. Continue safe read-back of unknown outcomes even after session expiry, retry exhaustion or browser closure.

Retain unsubmitted records only for configured purpose-limited period after release/reconciliation. Submitted evidence follows qualified legal retention rule; preserve holds, unresolved obligations and replay guards. Correction appends evidence; erase or restrict only with verified rights authority and report completed/partial/blocked counts. Export authorised versioned JSON and formula-safe CSV with scope, as-of, coverage, redaction and unknown values. Import live purchase records is Not Applicable — an import must not manufacture commitment; trusted migration/restore is supported with identifiers, source evidence and deduplication preserved. Restore in an isolated target; verify scope/integrity, reconcile all pending or recently dispatched operations before enabling dispatch, and preserve source effects after recovery. Use host backup custody. No separate cache is required; never cache authoritative eligibility, access, quote validity, confirmation, idempotency or outcome for decisions. Reusable reporting uses authorised source projections, never private storage.

Default pagination 25, maximum 100; stable opaque cursor, bounded scoped filters, no unbounded bulk mutation; export in pages ≤1,000. Command payload ≤256 KiB, text fields ≤1,024 characters, bounded profile, seller, line and step counts (§5). Throttle fairly per tenant/holder and reserve recovery capacity; reject excess before unsafe commitment. Scale ingress and fenced workers independently without shared memory correctness.


## 3. Public interfaces

Intended public typed operations, not existing exports. HTTP paths below are relative to `/api/checkout`; HTTP is required for enabled remote or native GUI consumption, not in-process headless calls. Use a common server authority and validation boundary for both. Commands carry trusted caller context (not client claims), key, correlation, expected revision where applicable; validate schema, bounded sizes, allowed values, source scope/authority and current policy. Results include ID/revision, source-qualified outcome and certainty, observed time, permitted actions and safe error/message key where applicable. Queries include purpose and authorised scope; never arbitrary SQL or expressions.

| Typed operation | HTTP method and path | Permission (checkout.*) | Input → output/effects |
|---|---|---|---|
| start | POST /sessions | session.create | Qualified proposal/profile/channel/key → open session, revision, expiry, guest proof if applicable |
| getSession | GET /sessions/:id | session.read | ID → scoped session/preparation/status/actions |
| listSessions | GET /sessions | session.list | scope/state/channel/source/period/cursor → page, as-of, coverage |
| claimSession | POST /sessions/:id/claim | session.claim | guest proof, authenticated account, revision/key → rotated binding; old proof revoked |
| updateSession | PATCH /sessions/:id | session.edit | selections/revision/key → revised session; invalidates material preparation |
| prepare | POST /sessions/:id/prepare | session.edit | revision/key → prepared groups, quote/holds/terms/expiry/blockers |
| abandon | POST /sessions/:id/abandon | session.cancel | revision/key/reason → closed session or pending release |
| confirm | POST /sessions/:id/confirm | purchase.confirm | prepared revision/digest, route, explicit acknowledgements/key → immutable confirmation or changed-terms result |
| submit | POST /sessions/:id/submit | purchase.submit | confirmed revision, eligible route, applicable procedure evidence/key → durable attempt receipt and qualified result; optional atomic confirm+submit |
| getAttempt | GET /attempts/:id | attempt.read | ID → scoped group/line outcomes, freshness, uncertainty, safe links/actions |
| listAttempts | GET /attempts | attempt.list | scope/state/seller/channel/source/period/age/cursor/sort → page, coverage |
| getHistory | GET /attempts/:id/history | evidence.read | ID/period/cursor → scoped attributed history and receipts |
| resumeAction | POST /attempts/:id/actions/:actionId/resume | attempt.action | revision/key/action ref → owner-qualified expiring hand-off or status |
| reconcile | POST /attempts/:id/reconcile | attempt.reconcile | revision/key/operation?/reason → durable read-back receipt |
| requestCancel | POST /attempts/:id/cancel | attempt.cancel | revision/key/group refs?/reason → request/qualified outcome, no implied reversal |
| requestCompensation | POST /attempts/:id/compensations | attempt.compensate | revision/key/owner operation/group/action/reason/authority → owner request/receipt |
| resolveResidual | POST /attempts/:id/residual-resolution | attempt.resolve | revision/key/source evidence/authority/reason → recorded exception or refusal |
| retryGroups | POST /attempts/:id/retry-groups | purchase.submit | known failed group refs/key → new session, fresh confirmation required |
| getSummary | GET /summary | attempt.list | scoped period/channel/seller → native counts, denominators, age/as-of/coverage |
| getProfiles | GET /profiles | session.create | channel/scope/proposal type → eligible modes/routes/blockers |
| getSettings | GET /settings | settings.read | scope → effective revision/limits/status; changes via Configuration |
| getHealth | GET /health | operations.read | scope → readiness, safe dependency status, queue age |
| exportFacts | POST /exports | export.read | scope/fields/format/period/key → authorised export page or durable receipt |
| getExport | GET /exports/:id | export.read | receipt/cursor → page/status; recheck access |
| applyRightsDisposition | POST /rights/dispositions | privacy.manage | verified rights/hold instruction/scope/key → disposition counts and receipts |
| readReportSource | GET /report-source | report.read | scope/period/dimensions/cursor → qualified facts, coverage, freshness, corrections |

Worker-only typed operations: consumeSourceEvent, claimDueWork, advanceAttempt, expireSessions, reconcileDue, disposeEligible, publishOutbox, releaseClaim. Inputs are trusted workload/claim/fence, bounded event or batch; results include committed revisions, counts, next due and safe failures. No browser HTTP mapping. Composition registers settings, permissions, source/resource contributions and lifecycle via public entry, not public HTTP. External callbacks enter Payment Gateway/Integrations; browser return is not proof. Source owner commands carry confirmed proposal/source revision, scope, action, stable operation identity, amount/quantity where applicable, independent authority and correlation. Owners revalidate and return qualified outcome/ref/revision/expiry/next action. Reject inconsistent source responses.

HTTP reads 200, creation 201, durable pending acceptance 202; synchronous commands 200/201. 202 never proves source success. Malformed 400, invalid proof 401, denied 403 or non-disclosing 404, conflict 409, expired 410 where safe, stale revision 412, invalid business inputs 422, limit 429, unavailable before commitment 503. RFC 9457 safe errors. Return qualified pending receipt for uncertain accepted commands, otherwise explicit unknown and same-key read-back guidance. Repeated keys return prior receipt only with current access. Sorting by created/updated/recovery age and ID; exact permitted filters; no bulk irreversible actions. Direct invocation enforces every required procedure.

### Error definitions

Error Normalisation catalogue v1 source checkout; stable code/message key `checkout.<suffix>`, mapped to the canonical categories below, safe approved parameters, observed outcome and advisory retry. No raw exceptions or automatic money retry from a category. Unknown owner codes map to dependency-failure or outcome-unknown, with private qualified evidence.

| Suffix | Category | Retry | Meaning and recovery |
|---|---|---|---|
| invalid-input, invalid-selection, limit-exceeded | invalid | no | correct malformed, invalid or excessive request |
| authentication-required, holder-invalid | unauthenticated | no | Establish current proof without enumeration |
| access-denied, scope-invalid | forbidden | no | Establish qualified scope/authority without enumeration |
| assurance-required, representation-invalid | forbidden | no | step-up or qualified representation |
| not-found | not_found | no | Safe absence |
| session-expired, session-closed | conflict | conditional | Refresh/restart if permitted |
| stale-revision, idempotency-conflict, invalid-state | conflict | conditional | read current record, resolve conflict |
| unsupported-profile, route-ineligible, source-ineligible | invalid | no | unavailable qualified mode/route/offer |
| quote-expired, terms-changed, price-inconsistent, hold-unavailable, disclosure-incomplete | conflict | conditional | refresh and reconfirm; no unsafe commitment |
| authority-missing, procedure-required, procedure-invalid | forbidden | no | Establish required evidence before affected act |
| policy-unavailable | unavailable | conditional | Recover required policy authority before affected act |
| payment-declined, customer-action-required | conflict | conditional | known owner decline or qualified next action |
| source-rejected, compensation-rejected, residual-unresolved | conflict | conditional | known rejection or outstanding obligation; reconcile |
| dependency-unavailable, dependency-incompatible, dependency-failure, time-unavailable, audit-unavailable | unavailable | conditional | refuse affected uncommitted work; recover required authority/provider |
| throttled, capacity-unavailable | throttled | conditional | bounded backpressure; same-key recovery |
| outcome-unknown, recovery-required | unavailable | unknown | read original operation; never new-key financial retry |
| internal-error | internal | unknown | generic safe failure, preserve actual certainty and correlation |

Source-supplied outcome is one of rejected, failed, cancelled, timed_out, uncertain, unknown, not_committed or committed, never inferred from category. Preserve actual certainty and source correlation; normalisation is pure and does not authorise retry. Unknown or malformed inputs produce a safe unclassified projection. Use only authorised public projection externally.

### Events and derived information

Owned versioned committed events: checkout.session-started, checkout.prepared, checkout.confirmed, checkout.submitted, checkout.action-required, checkout.disposition-changed, checkout.recovery-required, checkout.cancellation-requested, checkout.compensation-requested, checkout.closed, checkout.session-expired, checkout.corrected, checkout.disposed. Trigger on corresponding committed transition; stable event ID, schema version, scope, aggregate/revision, safe group/line/owner refs, changed disposition, effective/observed times, causation/correlation and completeness. Outbox committed atomically, at-least-once delivery and deduplication by event ID; no cross-owner exactly-once. Verify incoming source event provenance, scope and version (quote/hold invalidation, seller/eligibility change, payment/commercial result, procedure completion, privacy/hold). Ignore duplicates/stale events, reconcile on gaps; no new execution authority from event transport. No sensitive personal details or payment credentials. Replay cannot repeat purchase.

Report funnel by distinct started/prepared/confirmed/submitted sessions, completed/partial/rejected/unknown attempts and seller groups, abandonment, latency, action/recovery age and compensation/notice outcomes. Filter by authorised scope/channel/profile/seller/status/time, group by time bucket and qualified currency as applicable; explicit denominator, as-of, freshness, coverage and corrections. Native counts read owned state; Reporting owns derived measures and snapshots, optional enrichment absent safely. Missing is not zero, unknown is not failed, checkout complete is not revenue or captured payment. No public search index for purchase records.

## 4. Roles, permissions and data protection

Apply governing OWASP ASVS 5 L2 and applicable L3 for financial, privileged and sensitive operations; WCAG 2.2 AA. Threat model: cross-tenant or seller leakage, guest session theft, price/merchant tampering, duplicate submission, replay, reservation races, malicious redirects, forged callbacks, confused deputy, approval bypass, insecure recovery and excessive data retention. Server checks every command/query; opaque revocable holder credentials, secure cookie/token handling, CSRF protection where applicable, rate/quantity limits, expected revisions, step-up when risk requires, bounded external callbacks via owning service, secret management and least privilege. Guest does not imply an Identity account. Require proof of both holder and account for claim; no automatic cross-scope merge.

Under ADR-0017/0018 distinguish immutable security/legal floors, checkout-owned orchestration rules, source-owner commercial/collection policies, approved Configuration values, and published terms. Record effective scope/version/approval and expiry; protected policy changes cannot immediately weaken controls for the requester. Legal Compliance supplies applicability, Privacy lawful purpose/retention/rights; Checkout enforces its own obligations. Minimise snapshots and logs, retain confirmation evidence only as justified, support scoped access/export/correction/erasure and legal holds. Expiry does not erase unresolved financial operations. Card data belongs in provider-hosted/tokenised payment boundary; no PAN/CVV or secret credentials in Checkout, events, logs or analytics. PCI DSS scope must be assessed for the actual integration, not claimed eliminated. Applicable consumer disclosures, order correction, cancellation, acknowledgement, payment authentication, tax and privacy rules depend on jurisdiction and merchant model; no universal legal interpretation. UK Consumer Contracts Regulations, Consumer Rights Act, applicable e-commerce rules, UK GDPR and payment rules are implementation legal-review references, not certification.

### Error Normalisation, Logging, Audit and Reporting — public exchanges

CHK-07/09 safeguards and each neighbour's authority remain binding. These are logical interfaces, not verified runtime exports.

| Component | Checkout supplies | Component returns / supplies |
|---|---|---|
| [error-normalisation](../../libraries/error-normalisation/stateless-library-record.md) | Source-owned stable error code/namespace, mapping and disclosure policy, operation context, explicitly observed outcome, opaque correlation and source retry information | Pure versioned category/code/message key, safe public and diagnostic projections, advisory retry characteristic; unknown remains unknown. No network, store, event or evidence intake |
| [Logging](../../services/logging/services-record.md) | Allowlisted technical diagnostic event, severity, operation, safe error code, trusted scope, duration, dependency/attempt correlation and recovery diagnostics | Accepted/rejected/throttled/unavailable/uncertain intake, authorised diagnostic reads and sink/health status; acceptance is not persistence, Audit custody or checkout success |
| [Audit](../audit/capability-record.md) | Policy-selected significant action evidence: confirmation/submission, scoped access denial, material policy/authority changes, cancellation/compensation, privileged reconciliation and disposition changes; stable source event/revision, actor/assurance, tenant/seller scope, policy and source references, occurrence time, outcome and sensitivity/retention class | Independent accepted/pending/rejected/uncertain receipt, evidence ID, integrity/coverage and permitted review/export status; independent custody is not proof of payment or Order acceptance |
| [Reporting](../reporting/capability-record.md) | Authorised versioned session, attempt and seller-group facts; preparation/submission/completion times, disposition, partial/unknown outcomes, abandonment, action/recovery age, denominators, corrections, source/as-of/freshness/completeness and scope; optional committed refresh events | Authorised derived measures, funnel, latency, exception and recovery reports, filters, lineage and qualified partial/unknown results where consumed; Reporting owns definitions, calculations and snapshots, not Checkout state |
| Observability | Latency, error/unknown rates, outbox lag and reconciliation age | Health indicators; no raw customer/payment data |
| Notifications | Authorised purpose, recipient reference and template context | Delivery status; no notice proves purchase |

**Failure and authority:** Checkout owns transaction decisions, idempotency, retry eligibility, source reconciliation and disclosure. A normalised error or diagnostic receipt is not evidence of commitment; never retry money movement solely from an error category. Routine Logging/Reporting failure does not undo committed checkout or trigger compensation; use bounded diagnostics and explicit unavailable status without recursive logging. Audit intake/custody is separate from Checkout's outbox, deduplicated by source event identity. Where mandatory evidence capture applies, enforce a policy-defined gate or explicitly approved recoverable pending pattern before the affected act; do not equate outbox delivery or Logging receipt with Audit acceptance. Reporting uses authorised source queries and optional refresh events, not private schemas or unqualified log counts. Never treat missing facts as zero, unknown as failed, or completed checkout as captured payment/revenue. Use explicit session/attempt/seller-group denominators; source-owner financial measures come from Payment Gateway, Order, Billing or Accounting as appropriate. Reporting is optional for checkout execution; a host may consume derived reports without a circular dependency. No raw card data, secrets, full customer details or unbounded provider payloads in any exchange; minimise evidence and apply purpose/scope/retention independently. 

### Operational and policy defaults

Configuration supplies supported profile settings, inactivity/expiry limits, channels and merchant-approved options. Checkout validates its orchestration rules; each source enforces its own policy. Retention follows purpose and applicable authority: short justified unsubmitted retention, necessary submitted evidence, protected unresolved operations and lawful holds. Customer recovery is scoped, time-limited and revocable; no bearer credentials in URL logs or analytics. Notifications distinguish receipt, acceptance and payment status.

### Scope, permissions and procedure enforcement

Installation operators have no purchase access solely through infrastructure credentials. Require trusted current standing, authentication assertion and authoritative access decision through IAM. Owner is initiating tenant/group or personal group; seller sees only explicitly authorised seller-group projections. Payer, recipient, buyer, seller, organisation and entitlement remain distinct; parent tenancy and group hierarchy grant no implicit privilege. Cross-tenant commerce uses qualified references and separate grants, never shared internal sessions or storage across installations. Public initiation requires permitted offer/channel and holder proof; no anonymous record access or guest enumeration. Claim requires both current guest proof and account authority in same scope, rotates/revokes old proof; no automatic merge. Service principal needs delegated purchase authority and attributable confirmation, not token alone. Invalid/revoked/unavailable context fails closed, including HTTP, workers, exports and GUI.

Full permissions are checkout.session.create/read/edit/cancel/claim/list; checkout.purchase.confirm/submit; checkout.attempt.read/action/cancel/list/reconcile/compensate/resolve; checkout.evidence.read; checkout.settings.read/manage; checkout.operations.read; checkout.export.read; checkout.report.read; checkout.privacy.manage; checkout.worker.execute (each slash suffix a separate permission). Mapping in §3; settings.manage is enforced through Configuration; worker.execute is workload-only with fenced scope. Guest holder grant restricted to own session, confirmation/submission and customer result/action/cancel/retry, no admin/list/evidence/export. Role assignment belongs to Authorisation. Elevated compensation, residual resolution, sensitive export and settings changes require phishing-resistant authentication within five minutes or approved stronger workload authority; ordinary authenticated actions require current standing/session. IAM owns assurance; Payment Gateway owns payment SCA.

Apply ADR-0018: technical settings, governing instruments, source authority, procedure, execution and independent evidence are distinct. Declare supported policy facts (scope, actor/representation, seller, profile, amount/currency, route, source revision, purpose, risk and legal qualification) and outcomes (eligibility, route, deadlines, procedure, compensation, completion and retention constraints). Consume qualified policy and legal facts with authority, revision, validity, applicability and in-flight rules. Where confirmed no procedure required, execute directly; otherwise verify completion bound to operation, scope, participants, consequential inputs, policy/procedure revision, expiry, provenance and current preconditions; replay/substitution denied. Workflow owns pending procedure, not Checkout. Missing or ambiguous mandatory evidence blocks the affected act. No procedure bypass on direct API, no local approval engine.

### Source diagnostics and audit vocabulary

Logging events (checkout.*): command-rejected (warn), dependency-unavailable (warn), source-inconsistent (error), operation-unknown (warn), reconciliation-failed (error), duplicate-suppressed (info), work-throttled (warn), audit-unavailable (error), outbox-delayed (warn), storage-failure (error), ready/stopped (info), unexpected-failure (error). Include operation, trusted scope, safe code, correlation/attempt/owner ref, qualified time, duration and outcome certainty; redact raw details and secrets. Bound buffering and expose degraded health on sink failure, no recursive logging.

Audit events (checkout.*): confirmation-recorded, submission-accepted, holder-claimed, access-denied (significant denial), procedure-verified, disposition-recorded, cancellation-requested, compensation-requested, privileged-reconciliation, residual-exception, settings-effective-changed, evidence-accessed, exported, rights-disposition. Include stable source ID/revision, actor/workload/assurance, action/resource/scope, applicable policy and source revision, time/outcome/certainty, sensitivity, retention class and correlation. Independent custody receipt required where policy mandates evidence before irreversible act or explicitly approved pending pattern. Refuse/hold gated work on missing receipt, reconcile already committed effects; no rollback on diagnostics or independent evidence failure. Audit owns review/export of its evidence. Operational signals: local/source latency, throughput, queue/outbox lag, unresolved count/age, error/unknown rates, duplicates, capacity and evidence coverage; no raw customer data.

### Standards and regulatory guidance

WCAG 2.2 AA and OWASP ASVS 5 Level 2 with applicable Level 3 controls are mandatory. The following alignment does not assert certification, legal conformity or implementation. Applicable legal duties depend on jurisdiction, merchant, customer, offering and effective date, determined through Legal Compliance and qualified advisers.

| Reference / issuing body | Applicability and design consequence |
|---|---|
| [ISO 10008:2022](../../../RESOURCES.md#iso-100082022) | Primary B2C electronic commerce guidance: transparent purchase information, confirmation, transaction reliability, customer support and continuous improvement |
| ISO 9001, [ISO 10002:2018](../../../RESOURCES.md#iso-100022018), ISO 31000 | Quality, complaint referral and risk-based design; complaints and binding remedies remain with relevant owners |
| [ISO/IEC 27001:2022](../../../RESOURCES.md#isoiec-270012022), ISO/IEC 27002:2022, [ISO/IEC 27701:2025](../../../RESOURCES.md#isoiec-277012025) | Security and privacy management/control guidance; risk, access, minimisation, retention, incident evidence |
| ISO 22301, [ISO/IEC 25010:2023](../../../RESOURCES.md#isoiec-250102023) | Continuity, recovery and product quality; test interrupted and uncertain attempts |
| ISO 4217, ISO 8601, IETF RFC 3339, BCP 47 | Exact source-qualified currency/scale, trusted time and language representations; Pricing and Clock remain authoritative |
| [W3C WCAG 2.2](../../../RESOURCES.md#w3c-wcag-22), WAI-ARIA and internationalisation | Mandatory AA; review/correct financial submissions (3.3.4), avoid redundant entry (3.3.7), accessible authentication (3.3.8), accessible status messages (4.1.3), timing adjustment (2.2.1, applicable exceptions); semantic HTML first, responsive and localised input |
| [W3C Web Payments](../../../RESOURCES.md#w3c-web-payments) | Payment Request API and Payment Method Identifiers optional; Secure Payment Confirmation subject to specification maturity, browser/provider support and fallbacks; no mandatory browser API |
| [OWASP ASVS 5](../../../RESOURCES.md#owasp-asvs-500), NIST [SP 800-63-4](../../../RESOURCES.md#sp-800-63-4), SP 800-53 Rev.5, FIDO2/WebAuthn | Governing ASVS baseline; risk-based identity assurance, replay protection, resource access, audit and step-up through IAM. Payment authentication remains with payment owner |
| PCI SSC PCI DSS 4.0.1 and [payment-page security guidance](../../../RESOURCES.md#payment-page-security-guidance) | Conditional card environment; assess actual scope, script authorisation/integrity and tamper monitoring where applicable (6.4.3/11.6.1); hosted or embedded payment forms do not automatically eliminate obligations. [SAQ A eligibility guidance](../../../RESOURCES.md#saq-a-eligibility-guidance) |
| [EMVCo EMV 3-D Secure](../../../RESOURCES.md#emvco-emv-3-d-secure), EMV Payment Tokenisation/Secure Remote Commerce, ISO 20022 | Conditional provider/rail standards through Payment Gateway; support challenge, safe hand-off and qualified results, not direct implementation in Checkout |
| [OECD consumer protection in e-commerce (2016)](../../../RESOURCES.md#oecd-consumer-protection-in-e-commerce-2016), [UNCITRAL electronic commerce model texts](../../../RESOURCES.md#uncitral-electronic-commerce-model-texts) | Fair disclosures, explicit confirmation, payment protection and redress; technology-neutral evidence. Model laws and guidance are not universally binding |
| IETF RFC 9110, [RFC 9457](../../../RESOURCES.md#rfc-9457-2), RFC 9562; OpenAPI/JSON Schema where appropriate | HTTP semantics, safe structured errors and identifiers; business idempotency still requires durable operation identity, not HTTP method alone |
| OASIS UBL, Peppol, GS1 | Conditional trading-partner interoperability through Order, Invoice, Product and Logistics; no checkout-owned EDI or invoice authority |
| BSI BS 8878 (withdrawn; use ISO/IEC 30071-1), BS EN 301 549 / ETSI EN 301 549 | Accessibility process and applicable ICT procurement requirements; confirm relevant edition and jurisdiction; not a substitute for WCAG or legal accessibility assessment |

### National and regional legal design constraints

- UK: [Consumer Contracts Regulations 2013, regulation 14](../../../RESOURCES.md#consumer-contracts-regulations-2013-regulation-14), Consumer Rights Act 2015, Electronic Commerce Regulations 2002 and applicable DMCC Act 2024 requirements. Present trader identity, material terms, total payable amount and relevant fees, correction and explicit payment obligation immediately before commitment; retain confirmation evidence and support owner-led cancellation/redress and durable acknowledgement where applicable. [CMA209 price transparency guidance](../../../RESOURCES.md#cma209-price-transparency-guidance) and [CMA mandatory delivery fee guidance](../../../RESOURCES.md#cma-mandatory-delivery-fee-guidance) reinforce source-qualified total prices at all applicable purchase stages; no drip pricing or preselected paid extras. Pricing supplies amounts; Checkout presents them and blocks missing required evidence.
- UK: UK GDPR/Data Protection Act 2018 as amended, PECR where applicable, [ICO privacy by design guidance](../../../RESOURCES.md#ico), Equality Act 2010, applicable Payment Services Regulations 2017 and [FCA SCA requirements](../../../RESOURCES.md#fca-sca-requirements). No forced marketing consent, unnecessary personal collection or self-authorised payment exemptions. Payment Gateway/provider determines payment challenge and exemption eligibility under applicable rules.
- EU/EEA: GDPR, Consumer Rights Directive 2011/83/EU as amended and national transpositions, [European Accessibility Act (Directive 2019/882)](../../../RESOURCES.md#european-accessibility-act-directive-2019882), applicable payment services/SCA rules and marketplace obligations. Qualify country-specific scope and exceptions, including accessibility obligations for covered e-commerce services. Other markets require local consumer, privacy, tax and payment applicability; do not export UK assumptions.
- Subscription-specific renewal/cancellation duties, digital-content consent and cancellation exceptions, age or product restrictions, regulated finance and marketplace trader disclosures require relevant owner/legal qualification. No generic checkout policy may waive a statutory requirement.

**Acceptance implications:** prove full price and seller disclosure, correction before confirmation, explicit payment obligation, no preselected extras, accessible timeout/challenge/status handling, optional browser payment fallback, no raw card data, safe hosted return, source-authorised cancellation and evidence of actual confirmation. Retain policy/version/source attribution, qualified legal applicability and minimal evidence. Map mandatory controls to tests and owner responsibility; implementation must verify current editions, applicable laws, actual provider PCI scope and evidence, not claim certification. No new external service or protocol dependency is mandated.

## 5. Dependencies and composition

Apply [Information](../../architecture/information.md), [Persistence](../../architecture/persistence.md), [Installation Architecture](../../architecture/installation-architecture.md), ADR-0012, ADR-0016, ADR-0017/0018, ADR-0019 and ADR-0022. The descriptor records actual intended public-contract requirements, not shipped interfaces. Required core: scoped PostgreSQL, Clock, UUID Generator, Cryptographic proof/digest profiles, Error Normalisation, IAM authentication/standing/access, Configuration settings and Audit. Qualified commercial source and applicable legal/privacy/policy evidence required for live mode. Feature contracts mandatory when selected; without source authority or rail, disable affected profile. Free/approved credit may operate without Payment Gateway. UI and Theme Manager required only when native presentation enabled; otherwise headless. Reporting consumes source facts, no reciprocal dependency. Policy is designated authority under ADR-0018; its conceptual record exists but no indexed descriptor/interface at baseline. Do not invent an implementation: refuse governed acts without qualified current policy evidence and reconcile approved Policy contract before live binding. Source terms are versioned publication/evidence, not technical settings. No direct provider callback or payment integration; owners use Integrations as appropriate. Preserve stable source identity through provider change; no silent switching.

### Settings and effective values

Configuration owns revisions and authorised changes; Checkout declares/validates and enforces definitions. Installation ceilings, tenant and delegated organisational settings apply only within authority; most restrictive legal/security/policy/source constraint prevails. No client override. Changes affect new work; pin profile revision and revalidate current mandatory conditions before irreversible actions. Missing/invalid required values disable affected mode. Secrets remain host supplied separately. Settings read/manage permissions and applicable evidence govern changes; no duplicate settings editor.

| checkout.* setting | Type, default, bounds |
|---|---|
| profiles | Required typed list, no live default; max 32 per scope and 32 steps/group; source type/authority, scope/channel, route, seller grouping, conditions, completion, allowed ordering/compensation, policy revision/deadlines; no executable scripts |
| enabled | Boolean false until ready; installation/tenant |
| sessionIdleMinutes | Integer 30 (5–120), earlier source expiry prevails |
| guestProofMinutes | Integer 30 (5–120), within authorised validity, revoke/rotate on claim/recovery |
| unsubmittedRetentionDays | Integer 7 (1–30), lawful purpose/hold prevails |
| submittedRetentionRule | Required qualified instruction ref; no guessed default; live mode blocked without applicable rule |
| maxLines / maxSellerGroups | Integers 100/10 (1–200/1–20) |
| maxActiveSessionsPerHolder / maxActiveAttemptsPerTenant | Integers 5/500 (1–20/1–5,000) |
| commandsPerHolderMinute | Integer 30 (5–120), separate proof-abuse limits |
| ownerTimeoutSeconds | Integer 10 (1–30); timeout not outcome |
| workBatchSize / workerConcurrency | Integers 25/8 (1–100/1–32), fair scoped claims |
| claimLeaseSeconds | Integer 60 (30–300), greater than owner timeout plus persistence margin; fencing |
| retryInitialSeconds / retryMaximumSeconds | Integers 5/300 (1–30/30–900), max ≥ initial, jittered backoff |
| recoveryEscalationMinutes | Integer 15 (1–60); max 10 automatic dispatch retries, then operator-qualified further dispatch; safe read-back continues |
| sweepSeconds | Integer 60 (15–300), missed work stays due |
| customerPresentation / operatorPresentation | Boolean false/false, independent, required theme/UI |
| allowedReturnTargets | Validated host route identifiers, empty default, max 64, no arbitrary URL |
| localeFallback | Supported BCP 47 tag en-GB |

### Infrastructure and lifecycle

Host supplies scoped PostgreSQL 18-compatible connection with separate migration/runtime credentials, private owner schema, transactional outbox, isolation and backup. No bootstrap credentials, shared private schemas, ephemeral fallback, new broker or Redis. Infrastructure's Docker Desktop declared provider is not verified readiness: DB-01 (Checkout roles, migrations, denial and restore), UTC-01 (Infrastructure time), APP-02/03/04 (host backup/monitoring/restart), WF-01/02 only through selected Workflow/Temporal owner, SH-01 if Site Hosting, ML-01/ML-LIVE-01 only through selected Mailer. Non-catalogued environments cannot be assumed ready. One composition entry binds own store, trusted sources/caller/access/time/settings/evidence and selected mode ports; register permissions, settings, events, report/help/i18n and optional UI contributions. Checkout supplies owner adapters and test-only fakes; host supplies bindings and route/brand selection only. Migrate with scoped migration identity; runtime validates role, schema, versions, settings, required providers; reconcile durable intents before enabling affected acts. Readiness ready/degraded/unavailable/unknown, safe queue age and dependencies. Shutdown stops claims, persists and fences. Versioned additive schema/contract evolution, compatible readers and fenced incompatible workers; breaking changes require explicit migration, recovery and consumer acceptance, never downgrade known effects. One install/composition call, 50-line host ceiling, root CONTRACT.md, infrastructure requirements and STORAGE-REGISTER.md; no consumer reads implementation.


### Cooperating capabilities — inputs and outputs

| Partner | Checkout consumes → supplies |
|---|---|
| [Shop](../../compositions/shop/compositions-record.md) | Trusted channel and customer intent → reusable checkout UI/headless operations and qualified outcomes; Shop owns presentation only |
| [Shopping Basket](../shopping-basket/capability-record.md) | Pinned line intent → checkout/line correlation and verified conversion facts; Basket owns saved intent and conversion status |
| [Product](../product/capability-record.md) | Saleable item, variant, options and revision → qualified item selection and enquiry; no product master |
| [Pricing](../pricing/capability-record.md) | Firm quote, tax/discount breakdown, promotion hold and expiry → scoped quote/hold requests and accepted source references; no recalculation |
| [Inventory](../inventory/capability-record.md), [Booking](../booking/capability-record.md) | Qualified hold/availability/outcome → scoped reserve/confirm/release intent; no capacity ledger |
| [Order](../order/capability-record.md) | Seller commitment and collection authority as applicable → confirmed proposal and qualified seller-scoped submission; no acceptance authority |
| [Payment Gateway](../../services/payment-gateway/services-record.md) | Verified payment/challenge/unknown outcome → authorised execution request, source and operation identity; no payment data or provider adapter |
| [Billing](../billing/capability-record.md) | Approved charge and collection authority where applicable → qualified purchase context and operation references; no automatic charge |
| [Invoice](../invoice/capability-record.md), [Accounting](../accounting/capability-record.md) | Optional document/financial references for permitted status views → qualified commercial references where authorised; no automatic issue, journal or revenue assertion |
| [Marketplace](../marketplace/capability-record.md) | Venue/listing/seller standing → seller-scoped checkout correlation and permitted outcomes |
| Subscription, Membership, Enrolment, Course, Events and other initiating domains | Offer, eligibility, capacity/admission or agreement policy → source-qualified checkout result; domain decides admission, agreement or entitlement |
| [Process](../process/capability-record.md), [Workflow](../workflow/capability-record.md) | Generic checkpoints and approval evidence → checkout-specific action requests and outcomes; no second engine |
| Scheduler, Message Queue, Temporal Gateway | Timed triggers, delivered source events and execution results → scoped scheduled work, committed events and execution/recovery requests; no domain authority |
| Logistics or applicable delivery/service owner | Eligible delivery/collection options, fees, constraints and availability → selected option, scoped delivery context and commitment references; no dispatch authority |
| Identity / Authentication / Authorisation | Trusted actor, tenant, assurance and resource-access decision → scoped permission requests and accountable actor references; no identity/session ownership |
| Profile / Verification | Purpose-limited party/contact information and verified eligibility claims where required → scoped requests and qualified references; no profile or identity master |
| Configuration / Privacy / Legal Compliance / Clock | Effective settings, lawful purpose and retention/rights requirements, applicable legal constraints and trusted time → setting validation, scoped applicability/rights requests and evidence; no legal interpretation or policy override |

Dependencies are explicit public-contract requirements, including host-bound ports; their selected-mode graph must be acyclic, not merely free of reciprocal package imports. Basket supplies a qualified pinned proposal as input and consumes Checkout's conversion facts: Checkout must not synchronously call Basket when Basket requires Checkout reconciliation. A consuming initiating domain likewise supplies independently verifiable facts and acts on Checkout outcomes; no reciprocal runtime dependence disguised by a host adapter. If required source revalidation or commitment cannot be obtained independently, refuse the affected mode. Consumer can depend on Checkout's contract; Checkout depends only on abstract owner interfaces supplied by composition, never on the consumer's package. Required: durable store, Clock, IAM, Configuration, Audit, UUID Generator, Cryptographic, Error Normalisation, qualified commercial source and applicable policy; Pricing/Order or equivalent source authority and payment/capacity ports are conditional on journey. Optional Basket/Shop/Marketplace, generic process engine, reporting and GUI have documented absence modes. Native execution supports simple journeys without Temporal; Scheduler dispatches unattended maintenance when selected. Without Scheduler an authorised native executor can claim the same durable due work; no unattended promise without an executor. Complex execution may use the existing gateway through a declared public adapter, with one active execution authority per attempt and recoverable handover. No direct external provider integration, new broker, Redis or shared persistence. Provider replacement/migration is through the relevant owner; preserve operation identity, pending status and reconciliation, no silent dual authority.

### Implementation boundary and library selection

Framework-independent TypeScript headless service with optional Nuxt adapter; one documented composition entry and independent minimal consumer. Nuxt adapter must meet one install/one server composition call/50-line host budget. Own persistence adapters and test fakes; publish concise root CONTRACT.md, storage register and threat model at implementation. No runtime package chosen.

### Permissive open-source library shortlist

**Owner-approved library selection approach (24 November 2026).** The selected upstream library must publish the complete current usable source under a commercially permissive licence (MIT, BSD or Apache-2.0), without a feature-restricted or deliberately delayed community edition, mandatory hosted service, usage cap or paid runtime extension. This is a package-level assessment, not a guarantee of every product offered by its maintainers. Verify the selected stable tag, licence and transitive notices, source/package correspondence, maintenance, vulnerabilities and compatibility before adoption; no dependencies installed.

| Library and source / release evidence | Licence | Recommended role |
|---|---|---|
| [Zod](../../../RESOURCES.md#zod) ([licence](../../../RESOURCES.md#licence-3), [releases](../../../RESOURCES.md#releases-2)) | MIT | Preferred runtime validation of commands, profiles, owner responses and configuration; stable v4 |
| [node-postgres (pg)](../../../RESOURCES.md#node-postgres--pg) ([licence](../../../RESOURCES.md#licence-2), [package versions](../../../RESOURCES.md#package-versions)) | MIT | Existing host-supplied PostgreSQL pool, transactions, private schema and outbox; stable v8 |
| [Kysely](../../../RESOURCES.md#kysely) ([licence](../../../RESOURCES.md#licence-5), [releases](../../../RESOURCES.md#releases-4)) | MIT | Optional typed SQL over existing pg; maintained 0.x release line, not a 1.x compatibility promise; omit if native pg is sufficient |
| [decimal.js](../../../RESOURCES.md#decimaljs) ([releases](../../../RESOURCES.md#releases-7)) | MIT | Conditional exact representation checks/conversion only; prefer existing owner-supplied integer/decimal amounts and native BigInt where adequate. No price/tax rule engine |
| [XState](../../../RESOURCES.md#xstate) ([licence](../../../RESOURCES.md#licence-7), [releases](../../../RESOURCES.md#releases-8)) | MIT | Conditional complex local transition modelling, stable supported v5; v6 beta excluded. Public runtime is distinct from commercial Stately visual tooling; no paid tooling required. If simple explicit transition guards suffice, omit entirely. Never rely on in-memory actors for durable recovery or duplicate Process/Temporal |
| [Ajv](../../../RESOURCES.md#ajv) ([licence](../../../RESOURCES.md#licence), [releases](../../../RESOURCES.md#releases)) | MIT | Alternative when externally supplied JSON Schema validation is required; not a second default validator alongside Zod |
| [VeeValidate](../../../RESOURCES.md#veevalidate) ([releases](../../../RESOURCES.md#releases-5)) | MIT | Optional Vue form interaction and error presentation, only if shared UI/native Vue cannot meet needs; authoritative validation remains server-side |
| [Vitest](../../../RESOURCES.md#vitest) ([licence](../../../RESOURCES.md#licence-8), [releases](../../../RESOURCES.md#releases-9)) | MIT | Existing test framework, development only |
| [fast-check](../../../RESOURCES.md#fast-check) ([licence](../../../RESOURCES.md#licence-4), [releases](../../../RESOURCES.md#releases-3)) | MIT | Property-based tests for lifecycle invariants, duplicate/reordered events and seller coverage, development only |
| [Playwright](../../../RESOURCES.md#playwright) ([licence](../../../RESOURCES.md#licence-6), [releases](../../../RESOURCES.md#releases-6)) | Apache-2.0 | Existing independent host acceptance and browser interaction tests, development only; accessibility still needs manual evaluation |

Prefer native Node crypto.randomUUID and cryptographically secure tokens, AbortSignal and exact BigInt where sufficient; use the platform Clock, error-normalisation, UI and Theme Manager contracts, and existing Temporal Gateway for optional durable execution. No additional UUID, retry, date, payment SDK, ORM, broker, cache or commerce engine by default. Retry semantics are Checkout-owned and source-authorised, not generic blanket retries. Payment provider SDKs belong exclusively to Payment Gateway or its adapters. Avoid full ecommerce stacks, open-core/source-available editions, proprietary workflow engines and duplicate commerce ownership. Reuse existing platform dependency baseline rather than pinning arbitrary current versions during conceptual review. CI/user performs acceptance; no local tests run.

## 6. Presentation, help and internationalisation

Mandatory headless public contract; optional reusable customer checkout presentation and separate authorised operator dashboard. Host owns branding, routes, navigation, authentication/context and feature selection; no Shop shell required. Host placement follows the governing Presentation Standard and reference composition. Local test mode is not production security.

### Host application placement and entry points (owner-approved)

Checkout is a shared transactional journey, not a storefront, a permanent customer menu section or a second orders/payments dashboard. The host composes it once and makes it available from whichever enabled capability initiates a qualified purchase. The initiating screen supplies an authorised proposal/reference and permitted return context; Checkout prepares and confirms it using source-owner facts. All routes below are illustrative host decisions, not fixed public endpoints.

| Host application area | Entry action | Checkout use and return destination |
|---|---|---|
| Shop product detail or listing | Buy now | Direct purchase without a basket; return to order detail or storefront |
| Shopping Basket | Proceed to checkout | Prepare selected basket revision; return to remaining basket or qualified order outcomes |
| Marketplace listing/basket | Purchase / checkout | Seller-separated review and transactions; return to marketplace purchase history or seller-specific order detail |
| Booking / appointments / facilities | Confirm reservation and pay | Selected resource/time and qualified capacity/fee; return to booking detail |
| Events | Buy tickets / register for paid event | Qualified tickets, capacity and applicable fees; return to event registration or ticket owner |
| Course / Enrolment | Enrol / pay course fee | Qualified course offer and admission context; return to enrolment status, not automatic course access |
| Membership | Join / renew / upgrade | Scheme offer, eligibility and fee; return to membership application or status |
| Subscription / service plans | Subscribe / purchase upgrade | Initial or explicitly authorised one-off purchase; return to agreement/service status; ongoing billing remains outside Checkout |
| Hosted service onboarding | Select and purchase a plan | Commercial confirmation and payment as required; return to onboarding/provisioning status; no automatic tenant enablement |
| Procurement / purchasing | Submit purchase / confirm approved purchase | Authorised organisational buyer, approvals and payment/credit terms; return to purchase order or requisition status |
| Customer account or secure guest recovery | Resume checkout / action required | Recover a permitted unfinished session or submitted attempt; link to owner records after completion |
| Administration / Capabilities sidebar | Checkout | Operator dashboard for authorised attempts, exceptions and reconciliation; not a replacement for Order, Billing or Payment Gateway administration |
| External application or automated process | Public service command | Headless initiation, confirmation evidence, submission and status/event consumption; no GUI required |

**Navigation pattern:** originating capability → Checkout review/details → payment hand-off if applicable → qualified result or pending/recovery screen → originating capability or authoritative order/booking/agreement page. Cancel/back before submission returns to the origin without inventing a commitment; after submission, cancellation is a request and pending operations remain recoverable. Provider returns lead to a Checkout status/reconciliation view, never directly to a success assertion. Return targets are host-validated internal destinations or explicitly allowed integrations; no arbitrary redirect URLs or trusted commercial facts in query parameters. The host preserves correlation and safe navigation context, while Checkout persists its own session/attempt state. A secure recovery link or account action is scoped and revocable; guest recovery does not require installing Shop.

**Presentation placement:** customer checkout is a contextual page or embedded multi-step journey in the host's customer-facing shell; optional admin navigation is separate, capability-enabled and permission-controlled. Customer accounts may show resumable checkouts or links from order/booking history, but completed commercial records remain in their owner screens. Do not force an admin sidebar, global Checkout menu, standalone shop or basket into every host. A derived test host should demonstrate direct initiation, basket initiation, interrupted payment recovery, seller-specific partial outcomes, admin reconciliation and headless operation with the customer/admin GUI independently disabled. The host owns route mounting, branding, navigation and trusted context; Checkout owns reusable components and their public service interactions. All entry points apply the same server-side scope, confirmation and idempotency rules.

### Screen inventory and interaction design

**Owner-approved presentation design (24 November 2026).** Prefer a short, adaptive checkout, not a compulsory fixed wizard. Customer and operator presentation can be enabled independently. All routes are illustrative and host-remappable.

| Audience / screen | Content and actions | Initial scope |
|---|---|---|
| Customer — review and details (`/checkout/:session`) | Seller-grouped items, quantities and qualified totals by currency; buyer/contact and delivery or service choices only as required; source expiry, restrictions and errors; amend permitted selections or return to origin. | Essential customer component |
| Customer — payment selection (`/checkout/:session/payment`) | Eligible card/other payment hand-off, approved credit or free route; disclose applicable charges; never collect raw card data in Checkout. Skip if not required. | Essential when applicable |
| Customer — final review and confirmation | Seller identity, material terms, complete amount and explicit payment obligation; accessible correction and confirmation; changed terms require fresh confirmation. May share page with review/payment selection. | Essential |
| Customer — processing / action required / return | Pending status, safe provider challenge hand-off, retry only when owner-qualified, resume or leave safely. Browser return triggers authoritative read-back, not success. | Essential |
| Customer — result / recovery (`/checkout/:session/result`) | Per-seller accepted, rejected, pending and unknown outcomes; source-qualified payment status; link to relevant Order/Booking/agreement and secure recovery. Cancellation is a request after submission. | Essential |
| Operator — dashboard (`/checkout/admin`) | Scope selector where authorised; active, awaiting customer/approval, recovery required, completed and expired attempt counts with as-of time and denominators; exception queue preview; navigation to attempts. Native scoped counts, optional Reporting enrichment; no inferred revenue. | Essential operator component |
| Operator — attempt list / exception queue (`/checkout/admin/attempts`) | Filter by permitted tenant/seller, status, period, channel, source reference, age; paginated results, unknown/stale indicators, prioritised unresolved operations. No cross-tenant global access by default. | Essential |
| Operator — attempt detail (`/checkout/admin/attempts/:id`) | Confirmation revision, grouped outcomes, attributed owner references, operation timeline, source freshness and recovery evidence; authorised reconcile/cancel/compensation request with reason, expected revision and assurance. No mark paid/accepted override, raw provider payload or direct record editing. | Essential |
| Operator — settings/profile summary | View supported profiles, effective source/merchant policy and dependency availability; link to Configuration or relevant policy owner for authorised changes. No generic workflow designer or duplicated merchant/payment settings. | Read-only summary initially; separate editor not required |

**Customer layout:** shared host branding and responsive content; desktop may show purchase details beside a persistent order summary, mobile uses a single column with visible total and accessible expandable summary. Present the applicable seller and currency groups separately. Progress labels reflect actual required stages, not arbitrary fixed steps. The final action states the applicable payment obligation; prevent duplicate interaction without relying on the UI for idempotency. A free/credit journey omits unnecessary payment forms. Preserve entered data when permitted, announce errors/status, move focus to meaningful headings or error summary, allow review/correction, and show expiry with a safe refresh/reconfirmation path. Provider hand-off must have accessible fallback and secure return.

**Operator layout:** derived host sidebar **Capabilities → Checkout**, using the same host-owned navigation pattern as Theme Manager at `/theme-manager`. The selected link opens the dashboard in the existing `NuxtPage` region; optional admin test card links to the same destination. Dashboard presents a small set of scoped operational counts and an exception queue, not a second storefront, Order or Payment Gateway console. Attempt details use an attributable chronological timeline and seller/operation status table; action controls reflect server-granted permissions and require explicit confirmation for significant requests. Separate permissions for view, sensitive evidence, reconcile, cancel, compensation and configuration; no hidden reliance on menu visibility. Reporting absence leaves native operational queries available, with unavailable/stale enrichment labelled. Customer account/guest recovery is contextual, not an administrative route.

**Shared implementation boundaries:** use UI components and Theme Manager semantic vocabulary (no private imports or hard-coded independent theme), localisation message keys and Clock/source money presentation. Meet WCAG 2.2 AA including keyboard focus, error prevention, accessible status/challenge, non-colour state indicators, responsive reflow and reduced motion; show loading, empty, denied, expired, partial and unavailable states. Host selects and mounts optional presentation, branding, navigation and trusted caller; no universal menu registration or second host shell. Public presentation consumes the same scoped session/prepare/confirm/submit/read/cancel/reconcile contracts, including authoritative version and outcome checks. Derived `checkout-test` may be created later from the existing template, not as part of this conceptual PR. The template's local unauthenticated Theme Manager test mode is never a production security model.

### Owned help and messages

Contribute native help under root `help/` per ADR-0011; stable context IDs checkout.start, review, delivery, price, confirmation, payment, challenge, result, guest-recovery, cancellation, partial-outcome, operator-queue, reconcile, compensation, residual-resolution, settings, privacy, integration. Initial en-GB topics explain eligibility, disclosures, authority, expiry/reconfirmation, payment distinctions, recovery, procedure, permission, report denominators, privacy and escalation; public help excludes protected data, operator/integration help audience-qualified. Contribute version, locale, visibility, stable context identifiers through public resource discovery; central Help absence does not remove resources. Root CONTRACT.md explains complete independent consumption.

Own root `i18n/` initial en-GB catalogue, stable checkout-prefixed keys for all fields, actions, screen titles, statuses, error suffixes, help labels, validation, accessible announcements and explicit payment obligation. Typed safe parameters only (counts, qualified amount/currency, time, refs/status). BCP 47 negotiation, host locale then supported fallback en-GB, CLDR/ECMA-402 and Clock for dates, currency, number, calendar, time zone and RTL. Preserve authoritative legal terms text/revision/locale; authorised Localisation output labelled as translation, never a change of terms. If required language unavailable refuse affected confirmation. No runtime translation dependency for interface messages, no hard-coded user-facing strings.

## 7. Acceptance criteria

| Scenario | Required proof |
|---|---|
| Direct course/booking purchase without Shop/Basket | Headless consumer composes with applicable source only; verified result; no hidden dependency |
| Basket purchase and concurrent edit | Pinned attempt, stale confirmation rejected, line conversion attributed without overwriting other intent |
| Free/credit versus card | No gratuitous payment; verified independent collection authority and explicit completion criteria |
| Price/terms/hold expire or seller withdrawn | Revalidate and reconfirm; fail closed before unsafe action |
| Double submit, replay and concurrent workers | Stable operation identity, same payload returns prior result, changed payload conflicts; no duplicate charge/order |
| Provider timeout, callback reorder or browser closure | Recover original operation, verified owner read-back; unknown never displayed as success |
| Authorisation succeeds but seller rejects; capture fails after acceptance | Explicit owner-approved compensation/recovery and retained residual obligation |
| Multi-seller partial result | Separate seller scope, payment eligibility and line coverage; no unsupported split or false aggregate completion |
| Tenant/guest takeover, forged client price or redirect | Denied and safe audit/diagnostics; no disclosure or financial action |
| Process/Workflow absent or delayed | Documented native safe mode; approval-required operation holds; no duplicate process history |
| Privacy, reporting, outbox and audit failure | Minimal evidence, scoped rights, replay tolerance, accurate completeness; critical gate only where approved |
| GUI disabled/enabled | Headless independent consumer, independently selectable customer/admin presentation, accessible direct and basket journeys, server access, Nuxt composition budget |
| Operator dashboard, queue and detail | Scoped native counts and paginated attempts, permitted links, stale/unknown states, independently authorised recovery; no false paid override; Reporting absent still usable |
| Responsive customer review and challenge | Mobile/desktop, keyboard and screen reader, exact currency/seller totals, correction, explicit confirmation, free/credit skip, changed terms and accessible pending/recovery; no duplicate submit |
| Host entry and return navigation | Direct purchase from non-Shop domain, optional basket, safe guest/account recovery, verified payment return and source-owner destination; no open redirect or duplicate submission |

Additional measurable acceptance at G3/G4: 100 concurrent duplicate submissions and two workers produce one attempt and at most one source commitment per step; changed keys/payloads and stale revisions cannot bypass guards. Inject crash before and after source commit, before receipt/outbox/audit custody, during capture/cancel and restore; original identity retained and unknown never shown as success. Demonstrate all selected profiles and both absent/enabled optional modes, direct HTTP procedure enforcement, guest proof rotation and cross-tenant/group/installation denial, scoped rights/export and no PAN/credentials in payload/storage/logs. Actual provider checks include DB-01 and qualified Clock, conditional execution and host gates in §5. Measure dataset of 100,000 attempts across 20 tenants, 100 active holders and 8 workers; 20 local reads/s and 10 local durable commands/s for 15 minutes, p95 local read ≤250 ms and durable acceptance ≤500 ms excluding separately measured owner latency; recovery begins within two sweep intervals at configured load, no unbounded work or tenant starvation. Overload refuses before unsafe commitment. Verify all typed/HTTP permissions, filters, errors, event vocabularies, settings, retention, compatibility and independently consumed help/i18n. Headless and both optional GUI modes independently accepted with 50-line ceiling and WCAG 2.2 AA.

Preserve CHK-01–09: independent purchase-specific responsibility, direct/optional Basket, explicit source authority/completion, durable recovery, distinct Process/Workflow/Scheduler, seller-separated scope, security/legal floors, optional GUI and reciprocal public alignment. FAC-D01–04: Party supplies purpose-qualified buyer/seller/payer and representation, not Checkout ownership of identity, payment or commercial commitment. G1 owner approval precedes implementation; actual published source contracts and selected-mode dependency graph must be verified before G2/G3. Policy lacks indexed interface at baseline; live governed submission is blocked without qualified authority. No source authority or merchant model is invented. 
