# Recruitment — conceptual design

Recruitment helps an organisation fill roles fairly. It takes a request to hire from approval, through advertising, applications and selection, to an accepted offer handed to whoever creates the engagement. Candidates can apply, follow progress and exercise their rights without seeing anyone else's information.

## 1. Purpose and ownership

Recruitment is a domain capability with a framework-independent core, a complete headless interface and optional Nuxt presentation. A club may recruit a volunteer treasurer, a household a carer, a business a team of engineers or a public body an office holder. It replaces scattered email, spreadsheets and private shortlists with one controlled, explainable record of who was considered, against what, by whom and with what result.

| User | Outcome |
|---|---|
| Hiring manager | Request openings, assess candidates and see what needs attention |
| Recruiter | Run vacancies, applications, interviews, communication and offers |
| Approver | Authorise openings and offers with the exact terms in view |
| Panel member | Assess assigned candidates against agreed criteria |
| Candidate | Find a vacancy, apply, arrange interviews, answer an offer and manage their data |
| Recruitment agency | Submit represented candidates to vacancies it has been invited to |
| Privacy or appeals officer | Handle challenges, rights requests, holds and disposal |
| Operator | Keep intake, publication and delivery healthy without reading candidate files |

Essential functions are requisitions and openings, campaigns and public or internal vacancies, application intake, screening and structured evaluation, interviews, selection, offers, Employment handover, candidate self-service, appeals, rights and retention. Each works manually with no optional provider. Optional modes add external channels, an external applicant tracking system (ATS), agencies, attachments, a talent pool, equality monitoring, governed assistive suggestions and the standard presentation.

Recruitment owns requisitions and recruitment openings, campaigns, adverts and publication intent, application forms and selection plans, candidate records and applications, recruitment evidence references, evaluations, interviews, conflicts, selection, appeals, pre-engagement offers and assent evidence, handover, talent pool permissions, and the history, events and retention state of these records.

| Responsibility outside Recruitment | Owner |
|---|---|
| Reusable position definitions and requirements | Job |
| Employment agreement, engagement, establishment capacity, reservation and occupancy | Employment |
| Budgets and financial mandates | Accounting |
| Accounts, groups, memberships, sign-in, guest sessions, roles, grants and delegation | IAM suite |
| Canonical personal data of account holders | Profile |
| Employer and counterparty records | Party |
| Awards, verification findings and assessment instruments with their results | Qualification, Verification and Assessment |
| File bytes; malware and content assessment | Storage; Content Security |
| Message delivery and inboxes | Notifications and Mailer |
| Published documents, external transport, search, head metadata and site maps | Publisher, Integrations, Search and SEO |
| Procedure definitions and approval cases; policy evaluation | Workflow; Policy |
| Legal interpretation, privacy coordination, evidence custody, diagnostics and cross-domain reporting | Legal Compliance, Privacy, Audit, Logging, Observability and Reporting |
| Onboarding, pay, equipment and access after hiring | Employment, Payroll, Asset and IAM |
| Host routes, navigation, branding, abuse protection at the edge and composition | Host |

A candidate record never becomes a universal profile. Applying creates no account, membership or engagement, and no recruitment state grants access, reserves money or proves a right to work or practise. Candidate-specific comparison and selection belong to Recruitment (QUAL-16); position requirements belong to Job.

The design preserves these approved decisions: REC-01 separate ownership; REC-02 distinct requisition, opening, campaign and application; REC-03 native, manual and speculative intake; REC-04 candidate isolation; REC-05 selection, offer and engagement are separate; REC-06 provider-neutral publication with uncertain receipts; REC-07 public contract with explicit incomplete and unknown results; REC-08 privacy, appeal and fairness; REC-09 reciprocal boundaries; REC-10 dashboard, candidate portal and headless parity; REC-11 recruitment openings only; REC-12 Recruitment offer, Employment agreement; REC-13 scoped external authority; REC-14 purpose-limited sharing; REC-15 jurisdiction-gated assistive automation.

## 2. Functional design and lifecycle

### 2.1 Contexts, ownership and isolation

| Context | What exists in it | Access rule |
|---|---|---|
| Public | Open public campaigns and their adverts | Anyone; only published advert fields |
| Candidate (personal) | Own applications, offers, interviews and requests | Verified relationship to that application |
| Organisation | All staff-side recruitment records, owned by one tenant and group | Current explicit permission, narrowed by assignment where stated |
| Agency | Submissions made by that agency | IAM permission narrowed by an expiring invitation to named campaigns |
| Tenant | Settings, templates and tenant-scoped reports | Explicit tenant-scoped permission |
| Installation | Readiness, delivery and capacity | Operator authority; no candidate or vacancy content |

Every record belongs to one installation, tenant and owner group, fixed at creation. A personal group may own recruitment where tenant policy permits, as for a household employer. Group hierarchy, membership, creation, tenant administration, payment and job title give no access by themselves. Staff with several contexts select one; records, lists, counts, cursors, files, caches and events never cross it.

There is no cross-tenant staff query, shared candidate pool or duplicate matching across employers. A signed-in candidate may list their own applications across organisations in the installation; each is resolved in its own context and no organisation learns of the others. Sharing a candidate with another organisation requires a new application or submission made with the candidate's recorded permission. Internal-only campaigns are visible to principals with current eligibility decided through IAM; internal applications are not disclosed to line managers or the applicant's colleagues unless those people hold an authorised hiring role.

Nobody may assess, decide, approve or administer their own application, whatever other permissions they hold. A declared or recorded conflict removes the person's access to the affected candidate until an authorised person resolves it.

### 2.2 Information model

Recruitment owns the logical schema `recruitment`. Identifiers are opaque UUIDs. Every entity below carries `id`, `tenantId`, `ownerGroupId`, `version`, `createdAt` and `createdBy` unless it is append-only, in which case it carries its recording actor and instant. External references record source, identifier, revision, observed time and qualification status. Instants are UTC with millisecond precision. Text is Unicode-normalised, trimmed, length-bounded and rendered as text; rich advert descriptions and translated descriptions use the published Rich Text version 1 block profile (normalise, validate and read safe tree); all other fields are bounded plain text. The description limit is 16,384 Unicode scalar values per locale, subject to the aggregate request limit. Money is an exact decimal amount, ISO 4217 currency and pay period.

In the table, `?` marks an optional field; other fields are required and plural names are lists that may be empty. Classification is **P** public once published, **I** internal, **C** candidate confidential, or **R** restricted: special category, protected characteristic, criminal record, health, adjustment or right-to-work information.

| Entity | Fields beyond the common ones | Rules | Class |
|---|---|---|---|
| Requisition | code, title, employerRef?, positionRef? with revision or role summary, openingCount, category, location, payRange?, justification, hiringManagerRef, targetStart?, validUntil?, authority evidence, state | code unique per owner; title 1–160; openings 1–500 | I |
| Opening | requisitionId, number, state, applicationId?, capacityRef? | one unit of permission to recruit | I |
| AuthorityEvidence | kind (funding, capacity, approval, legal), sourceRef, scope, quantity or amount, validFrom, validUntil?, confirmation (source-confirmed, manually-attested), status | never edited; superseded by a newer revision | I |
| Campaign | requisitionId?, purpose (vacancy, speculative), visibility (public, internal, invited), opensAt, closesAt?, maxApplications?, advertRevisionId, formRevisionId?, planRevisionId?, teamAssignments, agencyInvitations (agencyRef, expiresAt), state | vacancy requires an approved requisition; speculative requires a pool purpose and expiry and promises no opening | I |
| AdvertRevision | number, title, summary, description, requirements, pay disclosure, location and work mode, category, language, translations, closing statement, adjustment contact, content digest | immutable once approved; translations approved with it | P |
| FormRevision | questions (≤50): id, type (text, long text, single or multiple choice, boolean, number, date, file), label, required, stage, screening rule?, classification; declarations; candidateNoticeRef | immutable once used; question purpose recorded | I |
| PlanRevision | stages (≤20), criteria (≤50): id, description, essential or desirable, weight 0–100, rating scale, evidence expected, method, sourceRef?; panel minimum, anonymised stages, scoring policy | immutable once used | I |
| Candidate | displayName, contact points with verification status, preferredLocale, preferredChannel?, principalRef?, guestRef? | scoped to one owner; no cross-owner matching | C |
| Application | candidateId, campaignId, source (direct, internal, agency, staff-entered, provider, pool), agencyRef?, representation evidence?, pinned advert, form and plan revisions, answers, documents, stageId, status, submittedAt?, receiptRef, flags | at most one active application per verified candidate and campaign | C |
| Document | applicationId, purpose, storageObjectRef, name, media type, size, digest, assessment status, uploadedBy | usable only after a passing assessment | C or R |
| Evaluation | applicationId, stageId, evaluatorRef, ratings and evidence notes per criterion, recommendation, submittedAt?, supersedesId? | append-only after submission | C |
| ConflictDeclaration | actorRef, campaignId, applicationId?, nature, resolution | recusal effective on recording | C |
| Interview | applicationId, stageId, mode, locationOrLinkRef, timeZone, slots, chosenSlot?, participants, state | times carry IANA zone | C |
| AdjustmentRequest | applicationId, need, agreed arrangement, state | visible to coordinators only; panel sees the arrangement only where necessary | R |
| Decision | applicationId, kind (screen-out, progress, select, reserve, reject, reopen, correct), reasonCode, reasonText, evidence refs, planRevision, policyRevision, actor | append-only; corrections link earlier decisions | C |
| Offer | applicationId, openingId, revision, terms (title, pay, hours, location, start, contract type, probation, documentRef?), conditions, respondBy, state, response evidence | terms immutable once presented | C |
| Condition | offerId, type, description, state (pending, satisfied, failed, waived, unknown), evidence refs, decidedBy | right-to-work and check evidence restricted | C or R |
| Handover | offerId, payloadDigest, state, engagementRef?, rejection code, attempts | one per accepted offer revision | C |
| Request | applicationId, kind (appeal, feedback, correction, rights), decisionId?, privacyCaseRef?, grounds, assigneeRef?, dueAt?, state, outcome?, linked decision or amendment | an appeal assignee must not have made the decision | C |
| Message | applicationId, authorRef, direction, text (≤5,000), documentRefs, sentAt | append-only; visible to the candidate and permitted staff | C |
| PoolConsent | candidateId, purpose, grantedAt, expiresAt, withdrawnAt?, evidence | specific, separate and withdrawable | C |
| MonitoringResponse | campaignId, unlinkable response token, chosen categories | optional; no staff read of individual responses | R |
| Publication | campaignId, advertRevisionId, channelRef, requested action, state, remoteRef?, evidence, observedAt | one current record per channel | I |
| ProviderBinding | connectionRef, channel or ATS, authority per fact class, mapping version, state | credentials held by Integrations | I |
| Template | kind (advert, form, plan, message, offer), content, locale, version | copied, never linked | I |
| Notice | applicationId, kind, channel, content revision, intent time, delivery status | delivery is not reading or assent | C |
| Hold and Disposition | targets, instruction ref, reason, state, outcome per custodian | append-only history | I |
| Receipt and Outbox | request key, actor scope, input digest, result; event envelope and delivery state | committed with the change | I |

One requisition has `openingCount` openings and any number of campaigns. A campaign has many applications; an application has one candidate, many documents, evaluations, interviews, decisions and offer revisions, and at most one live offer. All children share the parent's scope. There are no cross-schema keys. Pipeline positions, counts, scores and search entries are derived.

### 2.3 Requisitions and openings

| Transition | Preconditions | Behaviour | Result |
|---|---|---|---|
| Draft → pending approval | Complete fields; required evidence present | Freeze content digest | Awaiting decision |
| Pending → approved or rejected | Current authority, approver is not the requester, procedure evidence where required | Approval creates the openings | Permission to recruit only |
| Pending → draft | Requester recalls or approver returns | Approval evidence lapses | Editable |
| Approved ↔ suspended | Reason | Stops new campaigns, publication, submissions, offers | Existing records unchanged |
| Approved → expired | `validUntil` passed or mandatory evidence expired or revoked | Same effect as suspension until reapproved | Derived from time |
| Approved → closed | All openings filled or cancelled, or closure reason; no live offer | Closes campaigns | Terminal unless reapproved as a new revision |
| Draft, pending or approved → cancelled | Reason; no accepted offer awaiting handover | Cancels campaigns, withdraws adverts, closes applications with notice | Terminal |

Changing opening count, pay range, category, position revision or employer after approval requires reapproval; other edits are versioned. Counts cannot fall below reserved, committed and filled openings.

An opening moves **available → reserved** when a candidate is selected, **→ committed** when the offer is accepted, and **→ filled** when the engagement is confirmed. Decline, expiry, withdrawal, failed condition or rejected handover returns it to available by an attributable release. Cancelled openings cannot be reused. Reservation and state change are atomic: live claims never exceed openings. An opening reservation is not an Employment capacity reservation or a budget commitment.

**Authority evidence (FAC-D01, FAC-D04).** Settings and policy state which evidence a requisition needs. Accounting mandates are read from Accounting where selected. Capacity evidence is recorded by the owning source or an authorised person against the exact Employment reference, revision, quantity and expiry. Manual attestation is labelled as such and accepted only where policy allows. When an opening no longer needs reserved capacity, Recruitment raises a release request event and task; it remains outstanding until evidence of release, expiry or reassignment is recorded. Missing or unknown mandatory evidence blocks approval, never approves it.

### 2.4 Campaigns, adverts and publication

A campaign moves **draft → approved → open → closed**, or cancelled. Approval requires an approved advert, form and plan (where used), candidate privacy notice, closing rule and permitted disclosure. Open and closed follow `opensAt` and `closesAt` without a background job. An authorised user may close early or extend with a reason; extension updates adverts. A closed vacancy campaign may reopen only while its requisition permits.

Content checks before approval: essential criteria are job-related and recorded; pay disclosure meets applicable constraints; prohibited or discriminatory wording identified by qualified constraints blocks approval; an accessible alternative way to apply is given. A linked Job revision is pinned. A newer or withdrawn revision flags the campaign for review and never rewrites it. A revised advert is a new approved revision; substantive requirement changes after submissions require a reason, notice to affected candidates and re-evaluation on the same basis.

Publication is tracked per channel: **requested → acknowledged → confirmed**, or rejected or unknown; then **update or withdrawal requested → confirmed**, or unknown. Acknowledgement is not publication. Only evidence that the listing exists or is gone confirms it. The native public listing is confirmed by commit. Closure, suspension and cancellation stop native intake immediately and request external withdrawal; late external submissions are held for review, neither silently accepted nor discarded.

### 2.5 Applying

1. A visitor or signed-in principal starts a draft against an open campaign. Drafts may be saved and resumed.
2. A visitor proves control of a contact point through Authentication's guest flow before saving personal data beyond that contact. A signed-in principal uses their session; Profile may prefill fields the person confirms.
3. Submission validates the form, declarations, notice revision, documents and closing time, then commits the application, receipt and event together.
4. The candidate receives a reference and can follow it in the portal.

Submitted answers are not edited in place: a correction is requested and recorded as an attributable amendment, while contacts and preferences can be updated and are reverified where needed. Submission succeeds only if committed before `closesAt`; authorised late entry records actor, reason and receipt time. A second active application from the same verified contact returns the existing reference to that candidate. Public responses never reveal whether an address is already known. Possible duplicates from unverified or agency sources are flagged for human review and never merged automatically. Linking a guest application to an account requires both proofs; a matching email address is not proof.

Staff may enter paper, telephone or accessible-format applications, recording source and how the notice was given; the candidate is offered verification to gain access. Agency submissions require a current campaign invitation and recorded candidate permission. The first valid application holds the active slot; a later direct or agency submission is flagged for an attributable decision and reveals nothing to the other party. Applications without a vacancy are speculative or pooled, with their own purpose and expiry.

A candidate may withdraw at any time. Withdrawal closes the application, cancels interviews and pending invitations, releases any reserved opening and is not an erasure request. Unsubmitted drafts are deleted after the configured inactivity period, with one prior reminder where contact is verified.

Documents default to five per application, 10 MiB each and 25 MiB in total: PDF, DOCX, ODT, RTF, TXT, PNG and JPEG. Active content and archives are refused. A document is unavailable until Content Security passes it; unknown or failed assessment is shown to the candidate with a replacement route. Without Storage and Content Security, attachments are disabled and text answers remain.

### 2.6 Screening, evaluation and interviews (STD-B)

Status is **draft → submitted → active → selected**, ending **unsuccessful**, **withdrawn** or **closed**; reopening needs a reason. A selected application returns to active if its reservation is released without ending the candidacy. Stage records progress within active status and is independent of status. Stage moves follow the pinned plan; skipping or returning needs a reason.

Criteria may be seeded from the pinned Job requirements, preserving essential and desirable groups; any one listed alternative satisfies its group. Screening rules compare an answer with a stated value and only raise a flag. A person confirms every rejection, individually or as a reviewed bulk action of at most 200 named applications sharing one reason. Missing evidence is *not evidenced*, never failure.

Panel members see only assigned campaigns, applications and stage-relevant fields. Anonymised stages hide name, contact, photograph, dates of birth and education dates in structured fields and withhold attachments; free text is flagged as potentially identifying, and anonymity is not guaranteed. Each evaluator rates criteria with evidence notes and submits before seeing others' ratings. Submitted evaluations are corrected only by a linked new version.

Where the plan scores, a criterion score is the mean of current submitted ratings; the total is `Σ(weight × mean) ÷ Σ(weight × scale maximum)` as a percentage to one decimal place, half-up. It is calculated only when every weighted criterion has the panel minimum. Recused evaluations are excluded. Ties stay tied. Scores inform a person and never select or reject.

Methods may record validation evidence, limitations and source revision. A method the applicable policy requires to be validated, whose evidence is missing or stale, marks results review-required. Assessment results and Qualification or Verification findings are referenced with issuer, scope, freshness and revocation; a revoked or disputed finding flags affected decisions for human re-evaluation.

Interviews move **proposed → scheduled → completed**, or cancelled or no-show. A recruiter offers slots; the candidate chooses one or asks for alternatives. Concurrent choices of an exclusive slot admit one. Overlaps with participants' Recruitment interviews are warned; external calendars are not consulted. Rescheduling keeps history. Delivery failure never changes selection. Adjustment requests can be made at any stage and are answered before the affected activity, or the activity is rescheduled.

### 2.7 Selection, offers and handover

Selection requires an available opening, current requisition and authority, completed mandatory stages, the panel minimum, resolved conflicts and no essential criterion rated not met. An essential criterion not yet evidenced may only become an explicit offer condition. The decision-maker records reasons and reserves the opening. Ranked reserve candidates may be recorded; promotion is a new decision. Unsuccessful candidates are told when the decision-maker releases notices, not automatically.

An offer moves **draft → approved → presented → accepted**, or declined, expired or withdrawn. Approval by someone other than the preparer is required by default. Terms must fall within the approved requisition; anything outside needs reapproval. `respondBy` defaults to 7 days, at most 90. Any change to presented terms withdraws that revision and creates a new one needing approval and assent. Acceptance is evidence bound to the exact revision by the verified candidate, or recorded by staff with signed or witnessed evidence. Expiry follows time without a job. Negotiation messages are recorded against the offer but change nothing.

Conditions remain visible until satisfied, failed or waived by an authorised person; legal conditions that cannot be waived are marked by qualified constraints. Withdrawal of an accepted offer requires a reason and elevated authority, and makes no claim about its legal effect.

A handover is ready once the offer is accepted and conditions required before engagement are met. It contains only the candidate's confirmed identity fields and contact, agreed terms, position and capacity references, condition outcomes with evidence references, and source revisions. It never includes evaluations, other candidates, monitoring or adjustment notes. Recruitment publishes a scoped, immutable, qualified transfer through its existing getHandover operation: handover identity, content revision, exact payload and digest, actual installation/tenant/owner, observation and bounded expiry, disclosure evidence. An authorised delivery workload or person supplies that qualified transfer as a value to Employment's existing createEngagement operation independently of Recruitment's availability. Employment checks source authenticity, scope, freshness, qualification, digest and known revocations using independently supplied evidence; it never calls Recruitment or imports its runtime. A handover is not permission to activate an engagement. Employment owns admission, independent approval and assent, deduplication and its own decisions. The host performs only authorised delivery and return of source-owned outcomes, not verification of domain rules. A delayed, revoked, expired, unqualified or conflicting transfer cannot establish a new commitment; recipient effects already committed remain separately attributable. The qualified Employment or manual outcome is delivered to Recruitment using recordHandoverOutcome: **acknowledged**, **rejected** or **engagement confirmed**, bound to the same immutable digest. No response is pending; a lost or contradictory response is unknown and is reconciled by handover identifier before retry. Withdrawal or changed offer revokes the handover; any commitment already made is reconciled and a confirmed engagement is not undone by Recruitment. Accepted is not engaged.

### 2.8 Communication, appeals, rights and talent pool (STD-C, STD-D)

Candidate notices cover verification, receipt, invitations, changes, outcomes, offers, requests and rights. Each has a source definition, locale, content revision and intent, then independently reported delivery. Panel notes and reasons are never inserted automatically. Staff can message one candidate or a reviewed selection; a portal message thread keeps replies with the application. Without a delivery provider, notices appear in the portal and staff can record manual correspondence.

A candidate may request feedback, correction, review of a decision, access, export, restriction, objection or erasure. Appeals move **received → under review → upheld, rejected or withdrawn**. Upholding creates a new decision; history is not rewritten. Privacy coordinates data rights; Recruitment reports each action as completed, partial, held, refused or failed.

Keeping a candidate for future vacancies requires a separate PoolConsent. Pool members can be searched only within the same owner for the stated purpose, and invited to apply; nothing is submitted for them. Expiry or withdrawal removes them from search at once.

Equality monitoring, when enabled, is voluntary, separated at submission and reported only in aggregate with cohorts of at least 10 and complementary suppression. It never appears in a candidate file, export of an application or event.

### 2.9 External authority and interchange (STD-E)

Native authority is the default. A provider binding designates one authority for each fact class (advert status, applications, stages, interviews, offers) per campaign. Externally authoritative facts are read-only mirrors, visibly labelled; local selection and offer decisions remain Recruitment's unless the binding explicitly names the provider. Imports validate schema, scope, permission, source identity and revision, deduplicate, and never confer approval. Stale, duplicate or out-of-order updates cannot regress a newer fact; contradictions open a reconciliation task. Authority changes are staged, compared, approved and recorded, with no dual writing. Losing a provider keeps mirrored history readable as stale and leaves native operation available.

Bulk import accepts versioned JSON: up to 500 applications per request for migration, with validate-only, per-entry results and source mapping. Export offers permitted JSON or CSV with formula-leading cells neutralised, snapshot time, filters, completeness and redactions. A candidate export contains their own supplied data, notices, interviews, offers and the decision information Privacy permits. Mappings to HR Open Standards and schema.org `JobPosting` are optional adapters, not the stored model.

### 2.10 Policy resolution and assistive automation (STD-A)

For each consequential operation Recruitment: establishes the caller or candidate; resolves scope and resource; identifies purpose, jurisdiction and effective date; obtains applicable legal and privacy constraints; applies settings without weakening mandatory floors; obtains the access decision and any procedure evidence; validates state, evidence freshness and mandate; then commits state, decision basis, evidence intent and events together. Results are allowed, denied, evidence required or indeterminate, with safe reasons and permitted next actions. Unknown mandatory authority or law holds only the affected operation. Policy changes apply forward; affected pending cases are flagged and re-evaluated by attributable decisions.

Assistive suggestions are off by default. Enabling requires a recorded purpose, jurisdiction assessment, provider and model version, validation and bias evidence, candidate notice and review date. Only job-related fields are sent; monitoring, adjustment and protected data never are. Output is labelled, explainable enough to challenge, shown after or alongside the evaluator's own inputs as policy directs, and never changes status, order of record or score. Candidates can ask for human review. If any condition lapses, suggestions stop.

### 2.11 Concurrency, scheduled work, recovery and limits

Commands carry a request key and, except creation, the expected version. A repeat with the same input returns the original receipt after current authorisation; different input conflicts. Competing decisions, slot choices, reservations and closures are serialised. Bulk operations report each item and overall completeness. A lost response is uncertain until the receipt or record is read.

Time decides truth: opening, closing, expiry and validity apply at the instant of use even if nothing has run. Bounded task handlers deliver outbox entries, send reminders (closing drafts, interviews, offers, overdue appeals), request advert withdrawal, reconcile providers, and identify or execute due disposal. They may be run by Scheduler or an authorised control, run one at a time per resource, resume after interruption, catch up missed work in order and recheck authority, state and holds before acting. Retries use capped exponential delay with jitter; after 10 attempts work is quarantined for review. Cancelling a bulk job stops unstarted items only.

All state, receipts and outbox are transactional in the owner store. Restore verifies scope, references, opening counts, file references and outbox, reapplies later erasures, and keeps affected writes closed until possible lost commitments are reconciled.

| Concern | Requirement |
|---|---|
| Representative load | Per tenant: 200 open campaigns, 100,000 retained applications, 5,000 per campaign, 200 staff; installation burst 50 submissions per second |
| Responsiveness | With 500 concurrent public readers: p95 public list or advert ≤500 ms; staff page ≤750 ms; command or submission ≤2 s excluding upload and remote authority calls; dependency calls time out at 3 s, synchronous requests at 10 s |
| Bounds | Request 256 KiB excluding files; page 100 (default 25); bulk 200; import 500 entries or 4 MiB; export 5,000 records per job |
| Overload | Protect submission and candidate access ahead of reports and exports; refuse excess with retry advice before commit |
| Scaling | Stateless request handling; per-tenant quotas so one tenant cannot exhaust intake |
| Durability | No acknowledged write lost on restart; 99% of events handed off within 60 s under healthy providers; recovery targets RPO ≤1 h and RTO ≤4 h, subject to the selected infrastructure |

## 3. Public interfaces

### 3.1 Contract rules

Conceptual interfaces: `vacancy-lifecycle`, `candidate-application`, `selection-decision`, `conditional-offer`, `employment-handover`, `recruitment-query`, `recruitment-public-vacancies`, events, HTTP, errors, portability, search and report sources, privacy custodian, settings, task handlers, diagnostics, presentation, help and messages. Typed operations are authoritative; HTTP under `/api/recruitment/v1` is an equivalent adapter. Both, and workers and imports, enforce the same checks.

The server derives actor, scope and candidate relationship. Supplied tenant, group or candidate identifiers only select a target. **Write** means `requestId` (1–128 characters) and `expectedVersion`, carried over HTTP as `Idempotency-Key` and `If-Match`. A **Receipt** holds request and resource references, version, time, outcome (committed, accepted-pending, rejected, uncertain), safe code and correlation. A **Page** holds items, next cursor, `asOf`, completeness and redaction notes. Cursors bind scope, filters and sort and expire after 15 minutes; authority is rechecked for every page. Filters are exact identifiers, state, stage, source, dates and bounded text on codes, titles and candidate names; sorts are date, title, stage and score where visible, with identifier tie-break. Successful creation returns 201, pending work 202, otherwise 200; errors map in §3.3. Responses containing personal data are `no-store`.

### 3.2 Typed operations and HTTP mapping

Permission names omit the `recruitment.` prefix. **Public** needs no sign-in. **Self** means the verified candidate of that record.

| Typed operation | HTTP method and path | Permission | Input → Output |
|---|---|---|---|
| listPublicVacancies | GET /public/vacancies | Public | owner or host scope, filters, locale → Page of adverts |
| getPublicVacancy | GET /public/vacancies/{id} | Public | campaign, locale → advert, form outline, notice, closing time |
| listInternalVacancies / getInternalVacancy | GET /vacancies, /vacancies/{id} | eligible principal | same, internal campaigns |
| startApplication | POST /public/applications | Public; eligible principal for internal | campaign, contact or session → draft reference and any guest challenge |
| saveApplication | PUT /candidate/applications/{id} | Self | answers, Write → draft, validation |
| addDocument / removeDocument | POST, DELETE /candidate/applications/{id}/documents[/{docId}] | Self, or application.manage | file or reference, Write → Receipt, assessment status |
| getDocument | GET /applications/{id}/documents/{docId} | Self, application.read, or assigned evaluate | authorised stream or short-lived grant |
| submitApplication | POST /candidate/applications/{id}/submit | Self | declarations, notice revision, Write → Receipt |
| claimApplication | POST /candidate/applications/{id}/claim | Self and signed-in | both proofs → Receipt |
| updateMyDetails | PUT /candidate/applications/{id}/details | Self | contacts, locale, channel preference, Write → Receipt, verification where changed |
| withdrawApplication | POST /candidate/applications/{id}/withdraw | Self, or application.manage with evidence | reason?, Write → Receipt |
| listMyApplications / getMyApplication | GET /candidate/applications[/{id}] | Self | → own candidate view |
| sendMessage | POST /applications/{id}/messages | Self or application.manage | text, documents, Write → Receipt |
| chooseInterviewSlot / requestOtherSlot | POST /candidate/interviews/{id}/response | Self | slot or request, Write → Receipt |
| requestAdjustment | POST /candidate/applications/{id}/adjustments | Self | need → Receipt |
| respondToOffer | POST /candidate/offers/{id}/response | Self | accept or decline, offer revision, assent, Write → Receipt |
| submitRequest | POST /candidate/applications/{id}/requests | Self | appeal, feedback or rights request → Receipt |
| setPoolConsent | PUT /candidate/pool-consent/{ownerRef} | Self | purpose, expiry or withdrawal, Write → Receipt |
| submitMonitoring | POST /candidate/applications/{id}/monitoring | Self | optional categories → accepted |
| listRequisitions / getRequisition | GET /requisitions[/{id}] | read | scope, filters → Page or detail with openings and evidence |
| saveRequisition | POST /requisitions, PUT /requisitions/{id} | requisition.manage | fields, Write → Receipt |
| transitionRequisition | POST /requisitions/{id}/transitions | requisition.manage; approve and reject need requisition.approve | submit, recall, approve, reject, suspend, resume, close or cancel; reason, evidence, Write → Receipt |
| recordAuthorityEvidence | POST /requisitions/{id}/evidence | authority.record | evidence revision → Receipt |
| releaseOpening | POST /openings/{id}/release | requisition.manage | reason, Write → Receipt |
| listCampaigns / getCampaign | GET /campaigns[/{id}] | read | → Page or detail with revisions and publication |
| saveCampaign | POST /campaigns, PUT /campaigns/{id} | campaign.manage | advert, form, plan, dates, visibility, Write → Receipt |
| validateCampaign | POST /campaigns/{id}/validate | campaign.manage | → issues and reference status; no change |
| transitionCampaign | POST /campaigns/{id}/transitions | campaign.manage; approve needs campaign.publish | approve, close, extend, reopen, cancel; Write → Receipt |
| setCampaignTeam | PUT /campaigns/{id}/team | campaign.manage | principals and duties, Write → Receipt |
| setAgencyAccess | PUT /campaigns/{id}/agencies | campaign.publish | agency invitation, expiry, Write → Receipt |
| publishAdvert / withdrawAdvert | POST, DELETE /campaigns/{id}/publications/{channel} | campaign.publish | Write → pending Receipt |
| copyRecord | POST /copies | manage permission for the source and destination | requisition or campaign → new draft |
| listTemplates / saveTemplate | GET, POST /templates | campaign.manage | → templates or Receipt |
| enterApplication | POST /applications | application.manage | candidate, campaign, source, answers, notice evidence → Receipt |
| submitAgencyApplication | POST /agency/applications | agency.submit | candidate, permission evidence, answers → Receipt |
| listAgencyApplications | GET /agency/applications | agency.submit | own submissions → permitted status only |
| getWorkQueue | GET /work-items | any staff permission | scope → due items, each filtered by its own record permission |
| listInterviews | GET /interviews | application.manage, or assigned application.evaluate | dates, campaign → Page |
| listAgencyCampaigns | GET /agency/campaigns | agency.submit | → invited campaigns and expiry |
| listProviders | GET /providers | integration.manage | → bindings, authority and status |
| listApplications / getApplication | GET /applications[/{id}] | application.read, or assigned application.evaluate | → Page or stage-permitted detail |
| getRestrictedDetail | GET /applications/{id}/restricted | application.restricted | stated purpose → adjustments, restricted evidence |
| changeStage | POST /applications/stage-changes | application.manage | 1–200 items, stage, reason, Write → per-item Receipt |
| rejectApplications | POST /applications/rejections | selection.decide | 1–200 named items, reason, notice choice → per-item Receipt |
| reopenApplication | POST /applications/{id}/reopen | selection.decide | reason, Write → Receipt |
| saveEvaluation / submitEvaluation | PUT /applications/{id}/evaluations/mine[, POST …/submit] | application.evaluate | ratings, notes, Write → Receipt |
| getEvaluations | GET /applications/{id}/evaluations | selection.decide, or own after submission | → evaluations, score, coverage |
| declareConflict / resolveConflict | POST /conflicts, /conflicts/{id}/resolve | self-declaration for any team member; resolve needs selection.decide | Write → Receipt |
| saveInterview | POST /applications/{id}/interviews, PUT /interviews/{id} | application.manage | slots, participants, outcome, Write → Receipt |
| answerAdjustment | POST /adjustments/{id}/answer | application.restricted | arrangement, Write → Receipt |
| recordSelection | POST /applications/{id}/selection | selection.decide | select or reserve rank, reasons, opening, Write → Receipt |
| releaseNotices | POST /campaigns/{id}/notices | selection.decide | named outcomes → per-item intent |
| saveOffer | POST /applications/{id}/offers | offer.manage | terms, conditions, respondBy, Write → Receipt |
| transitionOffer | POST /offers/{id}/transitions | offer.manage; approve needs offer.approve; withdrawing accepted also offer.approve | approve, present, withdraw, record offline response; Write → Receipt |
| decideCondition | POST /offers/{id}/conditions/{conditionId} | offer.manage; restricted types also application.restricted | state, evidence, Write → Receipt |
| listHandovers / getHandover | GET /handovers[/{id}] | handover.manage or handover.receive | → permitted handover payload |
| recordHandoverOutcome | POST /handovers/{id}/outcomes | handover.receive or handover.manage | digest, outcome, engagementRef?, Write → Receipt |
| listRequests / decideRequest | GET /requests, POST /requests/{id}/decision | appeal.decide | assignee, state, outcome, reasons, Write → Receipt |
| searchPool / inviteFromPool | GET /pool, POST /pool/invitations | pool.manage | purpose, filters or members → Page or per-item intent |
| getHistory | GET /{recordType}/{id}/history | history.read plus record read | → Page of attributable changes |
| getOperation | GET /operations/{requestId} | original permission or Self | → original Receipt or unknown |
| importApplications | POST /imports | data.import + application.manage | versioned JSON, validate or commit → per-entry results |
| requestExport / getExport | POST /exports, GET /exports/{id} | data.export plus read of fields | scope, filters, format → job, then authorised file |
| requestMyExport / getMyExport | POST /candidate/exports, GET /candidate/exports/{id} | Self | → job, then own data |
| getReport | GET /reports/{reportId} | report.read | period, grouping, filters → qualified measures |
| placeHold / releaseHold | POST /holds, /holds/{id}/release | data.dispose | instruction, targets → Receipt |
| listDisposals / executeDisposal | GET /disposals, POST /disposals | data.dispose | approved targets → per-target, per-custodian outcome |
| executePrivacyAction | POST /privacy/actions | privacy.execute | authorised case action → custodian outcome |
| configureProvider / previewSync / applySync | PUT /providers/{id}, POST /providers/{id}/preview, /apply | integration.manage | mapping, authority, records → comparison or Receipt |
| receiveProviderUpdate | POST /providers/{id}/updates | verified provider identity | normalised callback from Integrations → accepted or duplicate |
| getSearchSource / getReportSource | GET /sources/search, /sources/report | search.ingest / report.ingest | checkpoint → permitted projections and withdrawals |
| getHealth / reconcileWork | GET /health, POST /work/reconcile | operate | → redacted status; inspect or replay ≤100 items |

Task handlers are host-registered typed entry points without public routes. Settings are changed through Configuration.

The approved business surfaces map as follows: R-IN-01 requisitions and evidence; R-IN-02 position pinning; R-IN-03 applications and documents; R-IN-04 IAM and policy resolution; R-IN-05 evaluation; R-IN-06 interviews; R-IN-07 publication and providers; R-IN-08 offers and handover outcomes; R-IN-09 requests, holds and disposal; R-IN-10 provider configuration. R-OUT-01 requisitions; R-OUT-02 public vacancies and publication; R-OUT-03 application views; R-OUT-04 decisions and appeals; R-OUT-05 offers and handover; R-OUT-06 notices; R-OUT-07 history and export; R-OUT-08 events; R-OUT-09 reconciliation status.

### 3.3 Errors

Use Error Normalisation catalogue schema 1, prefix `recruitment.` and message keys `recruitment.error.<suffix>`. Outcome is rejected and not committed unless stated. Public and candidate projections give no hidden existence, state, staff identity, internal reason or provider detail. Unknown failures map to `internal` with unknown outcome unless the source can qualify it.

| Suffix | Meaning / category | HTTP and retry |
|---|---|---|
| invalid | Malformed or failed field validation / invalid | 400; after correction |
| limit | Size, count or quota exceeded / invalid | 413; reduce |
| unsupported-file | Type or content refused / invalid | 400; replace file |
| file-unassessed | Assessment pending, failed or unknown / conflict | 409; wait or replace |
| unauthenticated | No trusted caller or guest session / unauthenticated | 401; sign in or verify |
| forbidden | Permission, assignment or relationship missing / forbidden | 403; no |
| assurance-required | Recent or stronger authentication needed / forbidden | 403; reauthenticate |
| self-action | Acting on own application or required independence missing / forbidden | 403; another actor |
| conflicted | Actor is recused / forbidden | 403; after resolution |
| not-found | Absent or undisclosable / not_found | 404; no |
| stale-version | Expected version differs / conflict | 409; reread |
| idempotency-conflict | Key reused with different input / conflict | 409; no |
| invalid-state | Transition not allowed / conflict | 409; after legitimate change |
| closed | Campaign not open for this action / conflict | 409; no unless extended |
| duplicate | Active application or identifier exists / conflict | 409; use existing |
| no-opening | No opening available / conflict | 409; after release |
| slot-taken | Interview slot no longer available / conflict | 409; choose another |
| offer-changed | Revision superseded, withdrawn or expired / conflict | 409; review current |
| authority-required | Funding, capacity, procedure or approval evidence missing or stale / forbidden | 403; obtain it |
| policy-blocked | Applicable constraint refuses the action / forbidden | 403; no without change |
| held | Hold or retention prevents disposal / conflict | 409; after release |
| cursor-expired | Query snapshot expired / conflict | 409; new query |
| source-conflict | External facts disagree / conflict | 409; reconcile |
| throttled | Rate or concurrency limit / throttled | 429; back off |
| unavailable | Required dependency unavailable or incompatible; nothing committed / unavailable | 503; later |
| uncertain | Commit or external effect unknown / unavailable | 503; read with same key |
| internal | Unexpected failure / internal | 500; reconcile before repeating |

Validation errors return allowlisted field paths and safe parameters, never submitted values.

### 3.4 Events, evidence, diagnostics and reporting

Events use envelope version 1: event ID, source `recruitment`, type, schema version, tenant, owner, resource reference and version, recorded and effective times, correlation and state. No names, contact, answers, ratings, reasons, pay or file references. Types: `requisition.changed`, `opening.changed`, `capacity.releaseRequested`, `campaign.changed`, `publication.changed`, `application.submitted`, `application.changed`, `interview.changed`, `selection.recorded`, `selection.corrected`, `offer.changed`, `handover.changed`, `appeal.resolved`, `authority.changed`, `disposition.changed`. Emit only committed facts through the outbox; delivery is at least once without global order. Consumers deduplicate, detect version gaps, re-read with their own authority and treat no event as a command. Recruitment revalidates source changes it receives (position, qualification, verification, mandate, capacity, standing, delivery) by source revision; duplicates are harmless and older revisions ignored.

Audit definitions, all prefixed `recruitment.`, are: `requisition.changed`, `requisition.decided`, `opening.changed`, `evidence.recorded`, `campaign.changed`, `campaign.approved`, `publication.requested`, `team.changed`, `application.entered`, `application.submitted`, `application.changed`, `candidate-file.read`, `restricted.read`, `document.accessed`, `evaluation.submitted`, `conflict.changed`, `interview.changed`, `selection.decided`, `offer.changed`, `offer.responded`, `condition.decided`, `handover.changed`, `request.decided`, `pool.accessed`, `data.exported`, `data.imported`, `hold.changed`, `disposal.executed`, `provider.changed`, `settings.changed`, `suggestion.used`, `access.denied` and `work.reconciled`. Each records actor or service, scope, opaque target, action, outcome, reason code, policy and source revisions, times and correlation. Evidence intent commits with the change. Exports, restricted reads and irreversible disposal require Audit custody first; otherwise delivery failure keeps intent pending without reversing committed facts. Candidate reads of their own data are diagnostic, not audit, unless policy says otherwise.

Diagnostic codes, all prefixed `recruitment`: `.operation.rejected` (warning), `.dependency.unavailable` (error), `.commit.uncertain` (error), `.work.retry` (warning), `.work.quarantined` (error), `.publication.unconfirmed` (warning), `.document.assessmentStalled` (warning), `.capacity.exceeded` (warning), `.abuse.throttled` (warning), `.integrity.failure` (critical), `.lifecycle.ready` and `.stopped` (info). Include code, operation, correlation, duration, dependency class and outcome. Exclude personal data, content, contacts, tokens, file names and raw provider errors. Metrics cover latency, outcomes, intake rate, backlog age, quarantine, assessment delay and provider status, without identifiers as labels. Diagnostic failure changes no business outcome.

Native reports: openings by state; campaigns closing; pipeline counts and conversion by stage and source; time to fill (approval to acceptance) and time to hire (submission to acceptance) as median and 90th percentile; offer acceptance rate; interview and adjustment turnaround; overdue candidate actions and appeals; publication status; and optional monitoring aggregates. Dimensions are owner, campaign, category, source, location and period. Each result states definition, period, time zone, `asOf`, coverage and missing data; zero denominators are unavailable, not zero. Reports suppress small cohorts wherever they could reveal a person, and offer JSON and CSV. Reporting may consume the report source for cross-domain views.

The search source offers public advert projections with withdrawal markers, and optionally opaque internal vacancy entries. Candidate files are never indexed externally. The host or SEO may derive `JobPosting` metadata and site map entries only from currently public adverts and must remove them on closure. Only public adverts may be cached, keyed by campaign, revision and locale for at most 60 seconds, invalidated on change and checked against closing time. Staff and candidate data, access decisions and availability are never cached. Cache failure reads the source.

## 4. Roles, permissions and data protection

Staff access uses trusted caller resolution and a current IAM access decision for the exact operation, scope and resource. Candidate access uses a verified relationship to the record. Agency and service access use their own purpose-scoped identities. Recruitment keeps no accounts, roles, grants or membership cache. Team assignment narrows an IAM grant and never creates one. Revocation, departure, recusal or grant expiry takes effect on the next protected action, including downloads, cursors and queued jobs.

| Permission (`recruitment.`) | Purpose | Scope and constraints |
|---|---|---|
| read | Requisitions, campaigns, publication status | Owner; no candidate data |
| requisition.manage / requisition.approve | Prepare / authorise permission to recruit | Owner; approval independent and recently authenticated |
| authority.record | Record source or attested evidence | Requisition; source identity or attested reason |
| campaign.manage / campaign.publish | Prepare / approve, publish and invite agencies | Owner or campaign; publish is external disclosure |
| application.read | Candidate files without restricted data | Owner or campaign; audited |
| application.manage | Enter, progress, schedule, correspond | Owner or campaign |
| application.evaluate | Assess assigned candidates | Assigned campaign and stage only |
| application.restricted | Adjustments and restricted checks | Named purpose; recent authentication |
| selection.decide | Decide, reject, reopen, resolve conflicts | Campaign; not own application |
| offer.manage / offer.approve | Prepare and present / approve and withdraw accepted | Campaign; separate people by default; approval recently authenticated |
| handover.manage / handover.receive | Manage handover / receive and report outcome | Owner; receive suits a scoped service identity |
| appeal.decide | Appeals and requests | Independent of the original decision |
| pool.manage | Search consented pool and invite | Owner and purpose |
| agency.submit | Submit and follow own candidates | Named campaigns, expiring |
| history.read | Attributable change history | Also requires record access |
| report.read | Aggregate reports | Granted owner or tenant |
| data.export / data.import | Bulk transfer | Recent authentication; field permissions also required |
| data.dispose | Holds and irreversible disposal | Recent phishing-resistant authentication; independent approval |
| privacy.execute | Execute authorised Privacy action | Scoped service or privacy role |
| integration.manage | Provider mapping and authority | Connection; recent authentication |
| report.ingest / search.ingest | Source projections | Named service identity; no user query rights |
| operate | Health and work reconciliation | Operational scope; no business content |

Roles are illustrative and assignable by the organisation. A service identity never impersonates a person or makes a human decision. Recent authentication means within five minutes with phishing-resistant assurance or a stricter policy. Candidates use guest or account assurance; accepting an offer, exporting or erasing needs fresh verification. When identity, permission, relationship or assurance cannot be established, the operation is refused without disclosing whether the record exists. Organisational procedures follow ADR-0018: Recruitment verifies decision evidence, target, content digest and expiry, and never treats access permission as approval.

**Threats and controls.** Public intake and uploads are hostile. Apply per-source, per-contact, per-campaign and per-tenant rate limits, application caps, accessible abuse challenges through the host, strict validation, safe rendering, assessment before use and isolated file delivery with attachment disposition. Prevent identifier guessing, address enumeration, count and filter inference, mass export, CSV injection, forged approvals and callbacks, request forgery, and server-side fetch of candidate links. Guest links are single-purpose, expiring, revocable and never logged. Encrypt in transit and at rest, using Cryptographic authenticated-encryption and cryptographic-profiles for restricted data under host-managed, purpose- and scope-bound wrapping keys (cms-a256gcm-kek-v1 while approved; no downgrade, unauthenticated plaintext release or local key fallback). Use separate migration and runtime roles with database tenant isolation. No secrets are stored in Recruitment records. Apply the Security Standard and ASVS 5.0 Level 2, with Level 3 controls for restricted data, export and disposal.

**Privacy and law.** Collect only what each stage needs; restricted questions appear only at a lawful stage with a recorded condition. Consent is used for the talent pool and optional monitoring, not assumed as the basis for recruitment. Notices are versioned and recorded. Cross-border transfer and agency sharing need their own permission. Legal Compliance determines applicability by jurisdiction and date, including equality and anti-discrimination, disability adjustments, data protection and automated decisions, employment agency rules, right-to-work and background checks, criminal record disclosure, pay transparency and AI regulation. For example, UK automated decision safeguards (UK GDPR Articles 22A–22D), EU AI Act duties for recruitment systems from 2 December 2027, and national implementations of Directive (EU) 2023/970 on pay disclosure and pay history all arrive as qualified constraints. Questions about pay history are refused unless a qualified constraint expressly permits them. This design asserts no compliance or certification.

**Retention.** Settings give review periods, which qualified floors, ceilings and holds override: unsubmitted drafts 30 days of inactivity; unsuccessful, withdrawn and closed applications 6 months after campaign closure; hired candidates' files 12 months after confirmed engagement; pool consent 12 months, at most 24; monitoring responses anonymised 6 months after closure; decision and requisition records without candidate identity 6 years; receipts 30 days; delivered outbox 90 days. Disposal removes files, answers, notes and derived copies, keeps only lawful minimal evidence, records each custodian's outcome and suppresses restored copies. Holds suspend disposal without widening access. Departure of staff changes no ownership. Closing a candidate's account does not erase application history; a rights request does, where lawful. Tenant closure exports permitted records, then follows the same hold and disposal rules.

**Standards (STD-F).** Design guidance: ISO 30405 and ISO 30415, ISO 10667 for assessments, ISO 15489-1, ISO/IEC 27701, ISO 37301, ISO/IEC 25010 and WCAG 2.2 AA. They are not certification claims. Implementation keeps a traceability record linking each obligation to source and edition, applicability, owner, operation, guard, data class, failure behaviour, acceptance scenario and evidence state.

## 5. Dependencies and composition

Apply ADR-0001, ADR-0002, ADR-0008, ADR-0009, ADR-0011, ADR-0012 DEP-01–08, ADR-0016–0019 and ADR-0022, and the Architecture, Capability, Security, Privacy, IAM, Engineering, Composition and Presentation Standards.

Recruitment and Employment exchange independently qualified immutable handover and outcome values as specified in §2.7. Neither requires the other's callable functionality; the source owns generation and revocation, the authorised delivery workload conveys the records, and the recipient independently validates and decides. Capacity release is announced by event and evidenced inward. This removes the Recruitment-specific dependency cycle without exempting selected compositions from FAC-10 or ADR-0016.

| Dependency | Public contracts | Required when | If unavailable or failing |
|---|---|---|---|
| IAM integration; Identity | caller-resolution, access-decision-port; standing-query | Always | Refuse protected operations |
| Authentication | authentication-assertion, reauthentication; guest-authentication | Sign-in always; guest for accountless candidates | Refuse affected action; signed-in intake continues without guest |
| Clock | current-time, temporal-validation, time-zone-interpretation | Always | Refuse time-dependent actions; no local fallback |
| Configuration | effective-settings, setting-declaration, setting-change | Always | Refuse affected actions |
| Legal Compliance; Privacy | qualified-constraint, hold-instruction; disclosure-constraint, retention-coordination | Always | Hold consequential, disclosure or disposal actions; drafts continue |
| Error Normalisation; Cryptographic; UUID Generator | normalise-error; content-digests, authenticated-encryption, cryptographic-profiles; generate-uuid | Always | Safe minimal failure; refuse unsafe writes and restricted disclosure |
| Rich Text | normalise-rich-text, validate-rich-text, safe-content-tree | Always for advert content | Refuse affected advert write or publication; no arbitrary HTML or permissive parser fallback |
| Audit; Logging | evidence-intake; diagnostic-intake | Always bound | Keep intent; gate protected disclosure; diagnostics degrade |
| Storage; Content Security | staged-transfer, file-delivery, file-deletion; assessment-request, eligibility | Attachments | Disable upload or access; text application continues |
| Notifications; Mailer | notice-intake; mail-dispatch for recipients without a supported account | External notices | Portal and recorded manual correspondence; delivery pending |
| Policy; Workflow | policy-evaluation; approval-outcome, procedure-requirement-evidence | Configured governed decisions | Refuse the governed action |
| Job | position-query, position-revision | Linked positions | Manual role description; hold actions needing the source |
| Party; Accounting | party-reference; budgets-and-allocations | Linked employer; funded approval | Owner group named; hold approval needing mandate |
| Qualification; Verification; Assessment | award-history; qualified-finding, verification-status; assessment-results | Selected evidence | Not evidenced or pending; manual assessment where permitted |
| Identity | directory-query | Choosing team members in the standard presentation | Host supplies principal references |
| Profile | profile-query | Prefill for account holders | Candidate types details |
| Publisher | publication-query | Offer documents | Terms shown natively |
| Integrations | provider-operation, synchronisation, callback-intake | External channels, ATS or suggestions | Native operation; external state unknown |
| Message Queue | message-handoff | Event distribution | Outbox retained |
| Scheduler | schedule-registration, occurrence-dispatch | Unattended tasks | Authorised manual run |
| Caching | cache-read, cache-write, cache-invalidation | Optional public caching | Direct read |
| Theme Manager; UI | effective-theme; component-library | Standard presentation | Headless unaffected |
| Help; Localisation | contextual-help; translation-request | Selected | Native resources and manual translation remain |

Employment, Reporting, Search, SEO, Observability and hosts consume Recruitment's public sources; none is a runtime prerequisite.

The host supplies a transactional application database (the approved PostgreSQL profile) with separate migration and runtime roles and backup, plus bound ports. Recruitment declares its schema, migrations, permissions, routes, events, handlers, settings, sources, privacy custodian, help and messages through public composition, with one composition operation and no private imports, host business logic or mandatory Nuxt inheritance. It maintains a root storage register and `CONTRACT.md` sufficient for independent use.

Startup verifies schema compatibility, required contracts, time and settings, and recovers receipts and outbox before admitting writes. Readiness is reported per mode. Shutdown refuses new work, finishes or records in-flight outcomes and releases resources. Upgrades preserve pinned revisions, history, permissions, event identities and published operations; changes are additive within a version, breaking changes use a new version with notice and migration, and incompatible mixed-version writers are refused.

| Setting (`recruitment.`) | Type and default | Constraint |
|---|---|---|
| requiredEvidence | list; `approval` | funding, capacity, approval, legal; policy floors cannot be removed |
| independentApproval | boolean; true | requisitions and offers |
| publicIntakeEnabled | boolean; false | gates public self-service intake; abuse limits required; signed-in eligible public intake does not require guest authentication, accountless intake requires the complete guest binding |
| defaultOpenDays | integer; 28 | 1–365 |
| offerResponseDays | integer; 7 | 1–90 |
| panelMinimum | integer; 1 | 1–10; plan may only raise |
| documents | count 5, fileMiB 10, totalMiB 25 | installation ceilings apply |
| retention | §4 periods | positive; qualified limits take precedence |
| disposalMode | review | review or automatic; automatic needs approved policy |
| talentPoolEnabled | boolean; false | consent notice required |
| monitoringEnabled, monitoringMinimumCohort | false; 10 | cohort 10–100; complementary suppression, narrower scopes may only raise the floor |
| assistiveEnabled | boolean; false | §2.10 conditions |
| channels, providerBindings | empty | approved connections only |
| defaultLocale | BCP 47; `en-GB` | supported tag |

Precedence is installation floor, tenant, then owner; narrower levels may only tighten security, privacy and limit settings. Configuration stores values and controls change; Recruitment validates meaning and records the effective revision with decisions. Changes apply to new actions and never rewrite presented offers or pinned revisions. Changing a setting needs Configuration's own authority. There are no secret-valued settings.

## 6. Presentation, help and internationalisation

The standard presentation is optional, uses only §3 operations and remains subject to the same server checks. Apply the [Presentation Standard](../../standards/presentation-standard.md), including its shared visual language and screen checklist, and the effective theme. The host owns the application shell, sidebar, global Help, branding and placement. Default roots are `/careers` (public), `/recruitment/my` (candidate) and `/recruitment` (staff). Screens and main panels are embeddable.

### 6.1 Experience principles

- **One obvious next step.** Each screen has at most one primary action, labelled with a verb and its object, such as “Submit application” or “Approve offer”.
- **Say what happens next.** After every action, show what was done, who acts now and by when.
- **Explain in place.** A short sentence under the page title states the purpose. Unfamiliar fields and consequences are explained beside them; Help adds depth but is never needed to finish a task.
- **Show only what is needed.** Lead with work and decisions; put history, provenance and technical detail in labelled disclosures.
- **Never ask twice or lose work.** Save drafts on the server, prefill known values for confirmation, keep input after errors and return lists to the same filters and position.
- **Preview before commitment.** Adverts, forms, offers, notices, handovers and bulk actions show exactly what others will receive.
- **Plain words.** Use “Vacancy” for a public campaign, “Check your answers” rather than “Validate”, and never show internal codes, identifiers or state names to candidates.

### 6.2 Visual design

The presentation looks calm, spacious and dependable. Colour, type, radius, spacing, elevation and density come only from theme tokens; Recruitment defines no palette or font. The accepted Configuration interface is the adaptive reference and Logging the reference for dense staff lists.

| Surface | Character | Composition |
|---|---|---|
| Public | Welcoming, editorial, suited to the employer's brand | Organisation name and supplied logo; large page title; generous spacing; advert text no wider than 75 characters; key facts panel |
| Candidate | Quiet and reassuring | Single column up to 45rem; large controls; progress and next step first |
| Staff | Efficient and scannable | Rounded workspace, icon and text section navigation with neutral selected fill and bottom indicator, toolbar, then lists or a main column with a context panel |
| Operations | Diagnostic | Status summary, then compact detail lists |

**Hierarchy.** Page title, one-line purpose, primary action, filters, then content. Section headings divide content; avoid cards inside cards. Numbers appear only when they lead to a filtered list. Decorative illustration, gradients, candidate photographs and charts without a decision to support are excluded. A candidate is shown by name, or a neutral reference in anonymised stages.

**Buttons.** Primary is filled, secondary outlined or quiet, destructive uses the danger role and is separated from routine actions. Disabled actions that a permitted user might expect state why, such as “Two more evaluations needed”.

**Status.** Every status is a passive badge with text and icon, using these meaning roles consistently:

| Role | Examples |
|---|---|
| Neutral | Draft, closed, withdrawn, cancelled |
| Information | Submitted, scheduled, presented, in progress |
| Success | Approved, open, confirmed, accepted, satisfied |
| Warning | Due soon, awaiting approval, pending, unknown, stale, review required |
| Danger | Overdue, failed, rejected publication or file, quarantined |

A candidate's unsuccessful outcome is neutral, never danger. Colour never carries meaning alone.

**Recurring patterns.** A *progress path* shows the candidate's steps (applied, review, interview, decision, offer) and only those the campaign discloses. A *next-action panel* states the action, deadline with time zone and primary button. A *criteria grid* pairs each criterion with evidence and rating, with “Not yet evidenced” distinct from zero. A *context panel* holds status, owner, dates and related records. A *receipt* shows outcome, reference and what follows.

**Adaptation.** Layout follows container width. From 64rem, detail screens use a main column and context panel. From 48rem, the panel collapses below a summary. Narrower, lists become labelled stacked rows, comparison shows one candidate at a time with a selector, filters open in a panel showing the active count, and the primary action stays in a bottom bar that never covers content or focus. Motion is brief, explains change only and respects reduced motion.

### 6.3 Navigation

| Audience | Destinations |
|---|---|
| Public | Vacancies; My applications |
| Candidate | Applications; Invitations; Privacy and preferences |
| Staff | Overview; Requisitions; Campaigns; Candidates; Interviews; Offers; Requests; Talent pool; Reports; Administration |
| Agency | Vacancies; My submissions |
| Operator | Operations |

Show only permitted destinations; a panel member with no other duties sees Overview and their assignments. The selected organisation is always named. Changing it clears previous data, selections and filters. Detail screens have breadcrumbs or a back link to the originating list. Deep links open the exact record after sign-in and permission checks.

### 6.4 Screens

**Public and candidate**

| Screen | Layout and content | Actions and states | Operations |
|---|---|---|---|
| Vacancies `/careers` | Search, location and category filters; result rows with title, organisation, location and work mode, pay, closing date | “No open vacancies” and “No matches” with Clear filters | listPublicVacancies, listInternalVacancies |
| Vacancy `/careers/{id}` | Title, key facts (pay, location, type, closing time), About, What you will do, What we need split into essential and desirable, How we decide, privacy notice, adjustments and other ways to apply | “Apply”; closed adverts say so and remove Apply | getPublicVacancy, getInternalVacancy |
| Apply `/careers/{id}/apply` | Steps: Verify contact, About you, Questions, Documents, Check answers. “Step 2 of 5”, estimated time, saved indicator, required fields marked, optional ones labelled | Back, Save and finish later, Continue, Submit application; upload progress and checking state per file; receipt with reference and next steps | startApplication, saveApplication, addDocument, removeDocument, submitApplication, submitMonitoring |
| My applications `/recruitment/my` | Next-action panels first, then rows with role, organisation, plain status and last update | Empty state links to vacancies | listMyApplications, claimApplication |
| My application `/recruitment/my/{id}` | Progress path, next action, messages, interview, documents, what you sent | Send message, Choose time, Ask for adjustment, Withdraw (with effect explained), Request feedback or review | getMyApplication, sendMessage, chooseInterviewSlot, requestOtherSlot, requestAdjustment, withdrawApplication, submitRequest |
| Offer | Key terms as a readable summary, full document, conditions, respond-by time | Accept offer and Decline offer with equal clarity; confirmation restates terms; no pre-selected answer or countdown pressure | respondToOffer |
| Privacy and preferences | Contacts, language, channel, pool choices, what is held and why | Save, Download my data, Make a privacy request | updateMyDetails, setPoolConsent, requestMyExport, getMyExport, submitRequest |

**Staff, agency and operator**

| Screen | Layout and content | Actions and states | Operations |
|---|---|---|---|
| Overview | “Needs your attention” list grouped Overdue, Due today, Coming up; each row says what, for whom and by when; then open campaigns with stage counts | One action opens the exact task; “You're up to date” when empty | getWorkQueue, listCampaigns |
| Requisitions | List with title, hiring manager, openings filled of total, state | New requisition | listRequisitions |
| Requisition | Form in sections: Role, Openings and pay, Why, Evidence. Context panel: approval progress and openings | Submit for approval; approver sees a summary, changes since last approval and Approve or Return with reason | getRequisition, saveRequisition, transitionRequisition, recordAuthorityEvidence, releaseOpening |
| Campaigns | List with title, visibility, closing date, applications, channel status; start blank, from template or copy | New campaign | listCampaigns, copyRecord, listTemplates |
| Campaign editor | Tabs: Advert, Application form, Assessment plan, Team, Publishing. Readiness checklist links each missing item to its field | Preview as candidate, Request approval, Approve, Publish, Extend, Close; per-channel status with last evidence time | getCampaign, saveCampaign, validateCampaign, transitionCampaign, setCampaignTeam, setAgencyAccess, publishAdvert, withdrawAdvert, saveTemplate |
| Candidates `/recruitment/candidates` | Campaign selector; stage summary; stage board or sortable table (user's choice); card shows name or reference, stage age, flags, evaluation coverage | Search, filter, Add application; select rows for stage move or reviewed rejection; board drag has a “Move to” equivalent | listApplications, enterApplication, changeStage, rejectApplications, releaseNotices |
| Application | Header with name or reference, stage and next step. Tabs: Application, Evidence, Interviews, Messages, History. Document preview beside answers on wide screens | Move stage, Schedule interview, Message; restricted detail opens only after stating purpose; previous and next within the list | getApplication, getDocument, getRestrictedDetail, getHistory, sendMessage, saveInterview, answerAdjustment, reopenApplication |
| Evaluation | Evidence beside the criteria grid; each criterion shows its description and rating scale in words; notes field; progress “4 of 6 rated” | Autosaved draft, Declare conflict, Submit with notice that changes create a new version; others' ratings stay hidden until then | saveEvaluation, submitEvaluation, declareConflict |
| Interviews | Agenda by day with time zone, participants, mode, adjustment marker where permitted | Offer times, Reschedule, Record outcome; clashes and unanswered invitations highlighted | listInterviews, saveInterview |
| Selection | Candidates side by side by criterion, coverage, flags and score, ordered by name unless the user sorts; openings remaining always visible | Select, Add to reserve, Not select, each with reasons; blockers listed with links | getEvaluations, resolveConflict, recordSelection |
| Offers and handover | List by state and date. Offer editor with approved limits shown beside terms; conditions checklist; handover payload preview and status timeline | Request approval, Approve, Send, Withdraw; Retry appears only after reconciliation | saveOffer, transitionOffer, decideCondition, listHandovers, getHandover, recordHandoverOutcome |
| Requests and retention | Queue with type and due date; decision view shows original decision and evidence; disposal preview lists records, holds and custodians | Decide with reasons; Place hold; Delete records requires typed confirmation and shows each custodian's result | listRequests, decideRequest, placeHold, releaseHold, listDisposals, executeDisposal, executePrivacyAction |
| Talent pool | Stated purpose, consented candidates, consent expiry | Search, Invite to apply | searchPool, inviteFromPool |
| Reports | Period and owner filters; few headline measures with definitions, then tables with optional charts | Export; missing data shown as unavailable, never zero | getReport, requestExport, getExport |
| Administration | Settings with effective value and source; templates; providers and authority; imports | Preview changes before applying; import shows row-by-row results | listTemplates, saveTemplate, listProviders, configureProvider, previewSync, applySync, importApplications; Configuration for settings |
| Agency | Invited vacancies with expiry; submission form with permission evidence; own submissions | Submit candidate | listAgencyCampaigns, submitAgencyApplication, listAgencyApplications |
| Operations `/recruitment/operations` | Readiness, oldest pending work, quarantine, file assessment and provider status; no candidate content | Inspect and replay with confirmation | getHealth, reconcileWork |

People, positions, employers and settings are chosen through their owners' public lookup or management contracts, never retyped identifiers. Any screen reads an uncertain outcome with getOperation. getSearchSource, getReportSource and receiveProviderUpdate are headless.

### 6.5 Core journeys

| Journey | Experience |
|---|---|
| Candidate applies | Read the advert without signing in → Apply → verify → four short steps → receipt. A phone user can complete it, resume later and attach a file from the device |
| Candidate follows up | Notice link → verify → the one thing to do is at the top → done, with a receipt |
| Manager opens a role | New requisition, optionally from a Job position → submit → approval progress visible without chasing |
| Recruiter launches | Start from a copy or template → work through the readiness checklist → preview → approve and publish |
| Panel member evaluates | Overview task → evidence and criteria together → submit → next assigned candidate |
| Decision and offer | Compare by criterion → record reasons → prepare offer → approval → send → conditions → handover |
| Officer handles a challenge | Due queue → original decision and evidence → outcome and reasons → candidate notice preview |

### 6.6 Feedback, forms and accessibility

Loading keeps the layout stable. Lists distinguish nothing yet, no matches, not permitted and unavailable, each with a useful next step where one exists. Validate a field on leaving it and the whole step on Continue, with an error summary linked to fields and messages saying how to fix them. Disable repeat submission while pending. Use inline confirmation for routine success and a dialog, with safe Cancel default, only for consequential or irreversible actions; name the target and effect. A conflict keeps the user's input and shows what changed. Uncertain outcomes say “We're checking whether this went through” and offer status, not resubmission. Never show pending publication, delivery or handover as complete.

Meet WCAG 2.2 AA: keyboard operation, visible focus, one main landmark, labelled controls, status announcements, non-drag alternatives, table alternatives to boards and charts, 44 px targets, reflow from 320 px, text resizing, high contrast and reduced motion. Allow paste and password-manager use in verification, require no puzzle or memory test, and warn before session expiry while preserving the draft. No names, contacts or candidate data in titles, URLs, referrers or browser storage.

### 6.7 Help and internationalisation

**Help.** Recruitment owns versioned `help/` resources with contexts vacancies, apply, my-applications, offer-response, privacy, overview, requisitions, campaigns, candidates, application, evaluation, interviews, selection, offers, handover, rights, pool, reports, admin, agency and operations, plus `recovery`, `permissions` and `errors`. Each explains purpose, fields, actions, states and what to do next, filtered by audience: public, candidate, staff by permission, agency and operator. Guidance covers fair criteria, structured evaluation, adjustments, offers, uncertainty and retention. Essential instructions stay on screen when Help is absent. Developer documentation covers composition, operations, models, errors, events, handover, ports and recovery, with worked native and headless journeys.

**Internationalisation.** Recruitment owns `i18n/` keys under `recruitment.screen.<context>.*`, `recruitment.state.*`, `recruitment.notice.*`, `recruitment.report.*`, `recruitment.permission.*` and `recruitment.error.*`, with complete `en-GB` covering every label, field, action, state, validation message, confirmation, notice and announcement in each context. Use typed parameters, plural rules, right-to-left support and BCP 47 negotiation: chosen locale, its language, campaign default, then `en-GB`. Format dates, numbers and money through platform locale contracts; show deadlines with time zone and never convert currency. Adverts, forms and offer text are content: translations are reviewed and approved with the revision, fallback language is labelled and machine translation is never published unreviewed. Candidate answers stay in their original language.

## 7. Acceptance criteria

| Gate | Outcome | Acceptance condition |
|---|---|---|
| G2 | Native journey (§2.3–2.7) | With no optional provider: approve two openings, publish internally, enter and submit applications, evaluate, interview, select, offer, accept and record a manual engagement; states and history remain distinct |
| G2 | Lifecycles | Every allowed and forbidden transition, closing boundary, expiry, reapproval, cancellation, reopen and release behaves as specified without a scheduler |
| G2 | Concurrency | Competing selections never exceed openings; one exclusive slot and one active application win; same-key replay returns the receipt; changed input conflicts; lost responses reconcile |
| G2 | Fair selection (STD-B) | Independent evaluation hidden until submission; score formula, coverage, ties and recusal verified; rules and suggestions never reject; missing and revoked evidence stay qualified |
| G2 | Isolation and authority | Cross-tenant, cross-owner, cross-candidate, agency, unassigned panel, conflicted and self-application attempts fail without disclosure through typed, HTTP, file, cursor, count, export, event and worker paths; revocation takes effect |
| G2 | Public intake | Guest verification, enumeration resistance, limits, hostile files and unavailable assessment verified; no account or membership created |
| G2 | Offers and handover (REC-05, REC-12) | Superseded or expired revision cannot be accepted; unreachable Employment leaves accepted offer pending; duplicate and contradictory outcomes are safe; payload excludes restricted data |
| G2 | Authority evidence (FAC-D01/D04) | Missing, expired or unknown mandatory evidence blocks approval; attestation is labelled; release stays outstanding until evidenced |
| G2 | Publication and providers | Acknowledgement never shows confirmed; withdrawal tracked; duplicate callback harmless; external mirrors cannot overwrite native authority |
| G2 | Policy (STD-A) | Unknown mandatory law or authority holds only affected actions; new policy changes future decisions while history keeps its basis |
| G2 | Rights and retention (STD-C, STD-D) | Appeal, correction, export, erasure, hold, pool expiry, monitoring suppression and per-custodian disposal outcomes verified; restore does not resurrect erased data |
| G2 | Contract completeness | Every operation, route, permission, screen action, error, event and setting reconciles in both directions |
| G2 | Performance and recovery | §2.11 load, latency, limits, throttling, delivery and recovery targets met on a representative conforming deployment |
| G3 | Independent consumption | A consumer using only `CONTRACT.md` and real required providers completes the headless journey, rejection, appeal, disposal and restart |
| G3 | Screens and states (§6.3–6.4, §6.6) | Every listed screen, action, empty, error, conflict, pending and uncertain state works with its stated operations and permissions; no permitted task lacks a route from navigation |
| G3 | Visual quality (§6.2) | Representative screens reviewed at 320, 390, 768, 1024, 1440 and 1920 px, narrow containers, light, dark and high contrast; hierarchy, status roles and spacing consistent; no overflow or clipping; owner visual approval recorded |
| G3 | Usability (§6.1, §6.5) | In moderated sessions with at least five first-time users per candidate, manager and recruiter role, and keyboard and screen-reader users included, at least four in five complete each core journey without help, no one commits an unintended irreversible action, and serious problems found are fixed and retested; a candidate with details ready applies on a phone in under 10 minutes |
| G3 | Accessibility and independence | Keyboard, screen-reader, locale and right-to-left checks and the Presentation Standard checklist pass; disabled presentation leaves headless complete |
| G4 | Composition | Real IAM, policy, files, delivery, Audit and events across two tenants prove isolation and recovery within the composition budget; optional Job, Employment, Accounting, Integrations, Reporting and Search journeys use public contracts only |

Representative scenarios:

| Scenario | Required behaviour |
|---|---|
| Stale mandatory policy | Consequential action held; unrelated drafting continues |
| Unsupported assessment method | Human review required with qualified evidence |
| Candidate cannot use the online form | Accessible alternative entry; same criteria and rights |
| Expired retention under legal hold | Disposal deferred with recorded reason; access not widened |
| Channel acknowledges but sends no proof | Pending or unknown; repeated callback has one effect |
| Position revised while advertising | Pinned revision kept; campaign flagged for review |
| Candidate applies to two employers | Two isolated records; neither employer learns of the other |
| Hiring manager applies for their own team's role | No access to panel, peers' files or own assessment |
| Qualification revoked before selection | Decision flagged; no automatic rejection |

No unresolved conceptual decision remains. Jurisdiction-specific rules are supplied by Legal Compliance and organisational policy rather than fixed here. Implementation, verification, legal assurance and release remain separate gates.
