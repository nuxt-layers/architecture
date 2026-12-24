# Process — conceptual design specification

Process lets an organisation or person define a repeatable business process, run each occurrence of it, and show what has been done, what is outstanding, who is responsible and how it ended. It follows the business process; it does not perform the business transactions that the process is about.

## 1. Purpose and ownership

### 1.1 Problem, users and outcomes

Work such as supplier qualification, onboarding, complaint handling and change control spans people, evidence and several systems. Without one record it is tracked in messages and spreadsheets, steps are missed, rules change under work in progress and nobody can later show why a conclusion was reached. Process (PROC-01–07) provides:

| User | Outcome |
|---|---|
| Process designer | Publishes a clear, versioned process from an owned draft or an adopted template |
| Initiator or source service | Starts an instance once, against an identified subject, and follows its result |
| Participant | Sees their outstanding work, supplies evidence and records stage decisions |
| Process owner or manager | Finds blocked and overdue instances, resolves exceptions, reassigns, pauses, returns, concludes and migrates |
| Auditor or reviewer | Reconstructs the version, evidence, decisions, waivers and reversals behind an outcome |
| Operator | Diagnoses delayed work and uncertain results and recovers safely |

The artefact is a headless TypeScript capability with an optional Nuxt workspace. Both use the same operations and storage (PROC-04). It is useful with no optional provider: manual processes with attestations, typed data, external references, timed waits and exceptions need no Workflow, Task, Scheduler or GUI.

### 1.2 Owned responsibilities (PROC-02)

Process owns process definitions and their immutable versions; instances, stage runs, requirements, evidence records and role assignments; stage decisions, waivers, exceptions, returns, reopenings and migrations; process-level outcomes; its command receipts, due work, history and outbox. It is the only authority for which stage of an instance is open and how the process concluded.

Essential functions are definition publication, instance progression, evidence, timing, exceptions, outcomes, history and export. Templates shared between contexts, approval, assigned-task, source-fact, document-upload, governed-policy, notification, discovery and workspace modes are optional and explicitly selected.

A process conclusion never proves that a payment, contract, employment decision, stock movement, access grant, credential or other domain result has happened. Where a process depends on such a result, it records the owner's qualified fact as evidence.

| Responsibility outside Process | Owner |
|---|---|
| Domain subjects, transactions, eligibility and final results | Originating domain capability |
| Human approval routes, votes, quorum, delegation and approval evidence | [Workflow](../workflow/capability-record.md) |
| Individually accountable work, progress and verification | [Task](../task/capability-record.md) |
| Bodies of work, milestones, budgets and milestone acceptance | [Project](../project/capability-record.md) |
| Technical due-time execution and retries | [Scheduler](../../services/scheduler/services-record.md) |
| Governed policy records and evaluation | Policy |
| Technical setting custody | Configuration |
| Identities, groups, tenants, sign-in, assurance, roles and grants | IAM suite |
| File bytes and file safety | Storage and Content Security |
| Accountable evidence custody; diagnostics; derived reports; shared discovery | Audit; Logging; Reporting; Search |
| Message transport; notice delivery; external connections | Message Queue; Notifications; Integrations |
| Routes, navigation, branding, provider selection and resources | Host application |

Process is not a general orchestration engine, script runner, approval service, task board, form builder, document repository or case-specific domain system. It runs no user-supplied code and calls no user-supplied address.

**Packaging (PROC-01).** Process is a separate package only when at least two independent consumers use it without duplicating it. [Checkout](../checkout/capability-record.md) (generic progression) and Project (process outcomes as gate evidence) are the intended first consumers; G3 verifies the condition. Until then a composition may embed the same public boundary.

## 2. Functional design and lifecycle

### 2.1 Ownership contexts and sharing

Every definition and instance has exactly one owner context, fixed by trusted server context and never changed by moving a person or reparenting a group.

| Context | Owner | Typical use |
|---|---|---|
| Installation | The installation | Platform-wide templates and the operator's own processes |
| Tenant | The tenant | Tenant-wide processes |
| Group | One group within a tenant | An organisation's or department's processes |
| Personal | A person's personal group, within a tenant or the installation's personal context | Private checklists and cases |

No context inherits access from another. There is no anonymous or public access. Public participation, such as a complaint from a visitor, is received by the responsible domain or host, which starts an instance with its service identity.

An instance always runs in the same context as its definition version. Definitions cross contexts only by **adoption**: the source owner offers a published version to named tenants, groups or people, or to all tenants for an installation definition; an authorised recipient copies it into their own context. Each recipient scope is authorised separately, and an offer discloses only the offered version. The copy records source definition and version. Later source versions are advertised to adopters but never applied automatically. Withdrawing an offer stops new adoption and does not alter copies. No instance, assignment, evidence or participant travels with a definition.

A participant from outside the owning tenant needs an explicit cross-tenant grant from Authorisation. They see only the assigned instance, limited to the stages and fields their role uses.

### 2.2 Definitions (PROC-02, PROC-05)

A definition has one editable draft and numbered immutable published versions: draft → validated → published → superseded or retired. Saving a draft invalidates its validation. Publication creates the next version and supersedes the previous one for new starts. Retirement stops new starts; existing instances continue. A draft may be deleted; a published version remains while any instance or retention obligation refers to it.

A version declares:

- name, description, category, permitted subject types, permitted start sources (people, or named source owners) and whether one subject may have only one open instance or several;
- roles, such as case handler or reviewer, that each instance binds to people or groups, each with optional default assignees and a statement of whether the initiator may choose them;
- typed start facts;
- stages and their requirements; and
- an optional instance due period and retention class.

A **stage** has a key, name, guidance, prerequisite stages (`after`), an optional applicability condition, a responsible role, zero or more requirements, automatic or manual completion, optional decision choices, permitted return targets with a return limit, and optional due, escalation-role and lapse settings.

A **requirement** has a key, title, guidance, contributor role, whether it is mandatory or waivable, whether another person must verify it and in which verifier role, an optional validity period and one kind:

| Kind | Satisfied by |
|---|---|
| confirmation | An attributable attestation by the contributor |
| data | Valid values for declared fields: boolean, integer, decimal, text, choice, date, instant or scoped reference |
| document | An uploaded file or an owner-qualified file or record reference |
| source | A current qualified fact of a declared type from a named domain owner, matching declared expected values |
| approval | A current qualified Workflow approval on a named route |
| task | A Task completion, reported or verified as declared |
| process | A linked instance of another published definition concluding with a declared result |
| wait | An elapsed period from stage activation, or arrival of a declared date fact |

Approval, wait and process requirements cannot be verified by hand. Approval requirements are never waivable.

Stages form an acyclic graph through `after`. Stages whose prerequisites are met run in parallel; a stage with several prerequisites waits for all of them. Conditions express choices. They use only start facts, data fields and decisions from preceding stages, with equality, ordering, membership, all, any and not. A missing or wrongly typed value blocks evaluation, including under negation. Repetition happens only through an authorised, bounded **return**.

Validation rejects unknown or duplicate keys, cycles, unreachable stages, conditions that read later or unknown values, no entry stage, an unbound role, a return target that is not a predecessor, mandatory requirements that could never be satisfied, unavailable selected providers, referenced definitions that are unpublished, recursive or nested more than five deep, and limits in §5.1. Provider availability includes support for the definition's actual owner context and target scope; an optional provider does not establish authority in an unsupported context. Publication and adoption validation refuse requirement kinds whose provider cannot serve that context. Do not substitute another tenant, group or installation scope. A version has at most 20 roles and 50 start facts, and a data requirement at most 50 fields. Preview takes example facts and returns the stages that would apply, without creating anything.

### 2.3 Instances and states (PROC-03, PROC-07)

A manual process with no domain subject uses the built-in subject type `process.case`: Process issues the subject identifier and the starter only names it, so the title is then required. Starting requires a published version, owner context, accountable owner (person or group), subject reference and revision where the subject is versioned, initiating source, typed facts and role bindings. A title, business reference and due instant are optional. An initiator binds only roles the definition lets them choose; defaults or a manager fill the others. A source may supply a correlation key. Process verifies the version, scope, source, facts and bindings, then creates the instance and activates its entry stages atomically. A repeated start with the same command or source correlation returns the original instance. Where the definition permits one open instance per subject, a second start is refused with the existing reference only if the caller may see it. Starting never proves the subject's domain state.

| State | Meaning | Permitted next states |
|---|---|---|
| pending | Accepted, awaiting a governed procedure required before it may start | active, cancelled, withdrawn |
| active | Stages may progress | paused, completed, failed, cancelled, withdrawn |
| paused | Progress stopped by an authorised person; evidence may still be received | active, cancelled, withdrawn |
| completed | Every applicable stage completed | active, by reopening |
| failed | Ended unsuccessfully by a decision, lapse or authorised failure | active, by reopening |
| cancelled | Stopped by process authority | none |
| withdrawn | Taken back by the initiator or source | none |

**Blocked**, **waiting**, **overdue** and **attention needed** are derived conditions with reasons, not states. Cancelled and withdrawn instances are never reopened; a new linked instance may be started. Cancellation and withdrawal require a reason. Failure, cancellation and withdrawal close open stages, request withdrawal of outstanding approval, task and child work, and do not reverse anything another owner has committed. A pending instance whose required procedure is refused is cancelled.

Stage runs are pending, active, completed, skipped, returned, failed or cancelled. A stage activates when all its prerequisites are completed or skipped and its condition is true; it is skipped when the condition is false; it remains pending and blocks the instance when the condition cannot be evaluated.

### 2.4 Evidence and progression

Each submission is a new evidence record: offered, accepted, rejected, withdrawn, revoked, expired or superseded. It is accepted immediately when no verification applies, otherwise after an eligible person other than the contributor verifies it. Earlier evidence may be offered again and is checked as new. Rejection needs a reason. Contributors may replace or withdraw their own evidence while its stage run is active; history is retained. A document is accepted only after its safety eligibility is confirmed.

Source facts arrive from an authenticated source service or are fetched through the source's evidence port. Process checks issuer, scope, subject, fact type, revision order and validity. An older revision never replaces a newer one. A client-entered statement about another owner's fact is only a confirmation or document, never a source fact.

A requirement is satisfied by current accepted evidence or a waiver. An approval is requested only when the stage's other mandatory requirements are satisfied, so that approvers decide on the complete evidence. It binds a digest of the instance, stage run, subject revision and accepted evidence; any change invalidates it and requires a new request. A task is requested when its stage activates through Task's source-owned work-request operation (`requestWork` in the Task design); preserve the Process owner, subject, revision, stable request key and imposed completion or verification requirement. Task's source admission supports group and installation scopes, not personal scope. A personal Process definition cannot publish with a Task requirement. A tenant-wide definition may use Task only where an explicitly authorised, provider-supported target scope can represent the same requirement without widening access or transferring ownership; until this binding is reconciled, refuse publication of that mode. For an existing unmet requirement, retain the blocker rather than fabricating a task. Withdrawal uses Task's `withdrawWork` for unfinished source work, and current completion/verification is read through `getWorkOutcome`; Task remains authoritative and an outcome does not complete the stage by itself. A child instance starts in the same context and is linked; its failure or cancellation leaves the requirement unmet and raises an exception.

A stage completes only when every mandatory requirement is satisfied and, immediately before commitment, source facts, approvals, task receipts, validity periods and any governing requirement are still current. Automatic completion applies only to a stage with no decision choices. Manual completion records the actor and chosen decision. A decision choice either continues the process or fails it. A definition may exclude the initiator from a decision. The instance completes when every stage is completed or skipped.

A waiver needs a waivable requirement, a reason and an authorised person who is neither the initiator nor a contributor to that requirement. It cannot waive a policy, legal, privacy or security condition.

When accepted evidence is later revoked, superseded or expires:

- in an active stage, the requirement becomes unmet;
- in a completed stage of an open instance, Process does not rewind automatically. It marks the completion contested, raises an exception and prevents further stage completion until new evidence, a permitted waiver or a return resolves it;
- in a concluded instance, the outcome becomes **contested** until reopened and concluded again.

**Return** reopens a declared earlier stage with a reason. It marks that stage run and every dependent run returned, withdraws their outstanding requests and starts fresh runs. Earlier evidence stays in history and may be reattached only if still current and re-accepted; approvals are never reused. **Reopen** applies the same rule to a completed or failed instance, preserves the earlier outcome as superseded and requires that records have not been disposed of.

**Outcome** records disposition, definition version, stage decisions, satisfied, waived and contested requirements, unresolved exceptions, evidence references, effective and recorded times, and revision. Its current qualification is current, contested or unknown. Consumers must check qualification when they use it, and apply their own rules before committing anything.

### 2.5 Ownership of work, timing and exceptions

Role bindings and the accountable owner may be changed by a manager with a reason. A binding names a person or group in the permitted context; a group binding allows any current member holding the required permission to act, and the actual person is recorded. When a bound person or group loses standing, the role becomes unfilled, the instance needs attention and no replacement is inferred. Membership alone never permits action.

Due, escalation, wait, lapse and evidence-expiry instants are calculated at activation or acceptance and stored with their calculation basis. Periods are elapsed durations or calendar days in a named time zone; business-day calendars are not supported. Overdue work is flagged, escalated to the declared role and notified; it never completes or fails anything. Only a declared lapse or an authorised command fails an instance. Pausing does not extend deadlines unless the manager records an explicit, reasoned extension; a lapse falling within a pause is assessed on resumption. All instants are rechecked on every consequential command, whether or not scheduled work has run.

An exception records kind (blocker, dispute, missing evidence, revoked evidence, unfilled role, integration failure), severity (low, medium, high or critical), affected stage or requirement, description, assignee and state open, acknowledged or resolved. Participants may raise one. A blocking exception prevents the affected stage from completing. Resolution needs a reason and, for system-raised exceptions, removal of the cause or an authorised disposition. Acknowledgement is not resolution.

### 2.6 Version migration

Instances keep their version. A manager may migrate selected open instances to a later published version of the same definition. A mapping states the fate of every changed or removed stage, requirement and role. Preview reports, per instance, what carries over, what must be reconfirmed, new work and reasons for refusal. Completion carries over only where the mapped requirement is no weaker: same kind, no new verification, no tighter value or validity rule. Otherwise it must be satisfied again. Migration is a durable job; each instance succeeds or is refused atomically against its expected revision. It never removes history or a governing condition.

### 2.7 Governed operations

Under [ADR-0018](../../decisions/ADR-0018-policy-governance-and-commercial-entitlements.md) a process rule about evidence is part of the definition; an organisation's governance rule belongs to Policy. The host composes Process with a Policy binding or an explicit declaration that no policy source applies. A missing declaration prevents readiness; an unavailable bound source is **unknown**, not absent.

With a binding, Process contributes the policy definition `process.governed-operation` (facts: operation, definition key, category and stage key) and evaluates it before publish, start, stage completion, waiver, failure, reopening and migration. Not-required proceeds at once. Required holds the command, without effect, until Workflow reports a current qualified completion bound to that operation, scope, revision and evidence digest. Process then commits it only if the actor still has authority and the preconditions still hold, and never reuses the completion; otherwise it refuses. A change of the bound revision ends the hold. Unknown or conflicting results refuse the operation. A definition cannot remove or weaken a governed condition.

For every Workflow request, including definition-declared approvals, Process implements Workflow's `procedure-requirement-evidence` source binding: it vouches for the operation and digest and reports the governing requirement, or its confirmed absence. Verification reads current state only and never calls back into Workflow or mutates an instance.

### 2.8 Information model

The logical schema is `process`. Identifiers are owner-generated UUIDs. References carry owner artefact, type, identifier, revision and scope. Revisions are positive increasing integers; instants are qualified UTC with millisecond precision; dates are ISO 8601. Every record carries installation, context kind, tenant and group identifiers where applicable, creation and update instants and actor references. Creator identity is provenance, not access.

| Model: field | Type | Required / cardinality | Meaning and constraints |
|---|---|---|---|
| Definition: key, name, description, category, owner context, adoption source, offer | Token, bounded text, context, reference, list | Key, name, context required | Key unique in context, immutable |
| Draft and Version: subject types, start sources, multiplicity, start facts, roles, stages, due period, retention class, digest, validation result, publication actor and time | Structures above | One draft at most; versions 0 to many | Version immutable; digest covers all behaviour |
| Instance: definition version, title, business reference, owner, subject, source, correlation key, facts, state, outcome qualification, due, predecessor, parent requirement | References, text, typed map, enums, instants | Version, owner, subject, source, state required | Subject reference is opaque; facts minimal and immutable |
| Assignment: role, assignee, effective period, reason | Token, principal or group reference | 0 to many per role | Current bindings unique per assignee; history retained |
| Stage run: stage, sequence, state, activation, due, lapse, completion, decision, actor, contest flag | Token, integer, enum, instants | One or more per activated stage | At most one open run per stage |
| Evidence: requirement, run, kind, values or reference, contributor, verifier, source revision, observed time, valid until, status, reason | Typed values or references | 0 to many per requirement and run | Append-only apart from status; document bytes held by Storage |
| External request: requirement, provider, provider reference, binding digest, observed status, certainty | References, enum | 0 to 1 current per requirement and run | Provider remains authoritative |
| Waiver, Exception, Migration | Target, actor, reason, proofs, times, state | 0 to many | Attributable; history never overwritten |
| Outcome: disposition and contents in §2.4 | References, enums, instants | One per conclusion | Earlier outcomes preserved |
| Receipt, due item, outbox entry, export, disposition | Command UUID, fingerprint, result, due time, attempts | As needed | Atomic with the change that creates them |

A definition has many versions; a version many instances; an instance many runs, assignments, exceptions and outcomes; a run many evidence records. All related records share one owner context. External references are checked through their owners; an unavailable reference blocks the affected operation and never cascades deletion.

### 2.9 Consistency, asynchronous work and recovery

Process commits state, revision, command receipt, due items, evidence intent and outbox together in one owner-local transaction, and holds none open across a remote call. Commands on one instance are serialised by expected revision; independent contributions to different requirements may be retried safely against the new revision. A repeated command identity with the same input returns the original receipt; different input conflicts. A lost response is reconciled by command identity.

Requests to Workflow, Task, Storage and child processes are recorded before dispatch with a stable identity, then retried with bounded exponential backoff. An uncertain result is reconciled with the provider before any repeat. Exhausted work raises an exception and stays visible.

Due work (waits, lapses, escalation, expiry, request dispatch, outbox relay, role and source revalidation, retention) is persisted. Without Scheduler, Process's own maintenance handles it at startup and at least every 60 seconds; with Scheduler, the same idempotent handlers are registered. Claims are leased and fenced. Late, repeated or missed triggers re-evaluate current state and time and apply at most one transition.

Readiness follows migration, provider checks and recovery of claims and uncertain requests. Shutdown stops admission and finishes or releases claims. After restore, current revocations, holds and erasures are reapplied and external requests reconciled before protected use; no vote, task or domain action is replayed. Additive compatible migrations preserve identifiers, pinned versions and history.

Records are kept for their retention class and applicable legal duties. Verified instructions can restrict, export, correct, anonymise or erase Process-held data, including documents through Storage. Holds prevent disposal. Where lawful, a minimal tombstone preserves identifiers, disposition and replay protection. Account, group and tenant closure follow the same verified instructions; export precedes disposal where the owner is entitled to it.

Published versions may be cached by installation, context, definition, version and digest after current authorisation; invalidation follows restriction or disposal. Access decisions, instance state, evidence currency and outcomes are never cached. A failed cache is bypassed.

### 2.10 Capacity and performance

The reference workload is 100 tenants, 500,000 retained and 50,000 open instances, 100 concurrent callers and 20 commands per second for 15 minutes. With healthy local providers, 95th-percentile list and detail responses are at most 500 ms and local command receipts at most one second, excluding human and external waits; due work is evaluated within 60 seconds. Queries are paged and indexed, workers bounded and shared fairly between scopes. At a limit Process throttles or refuses before acceptance; it never drops accepted work. Scaling adds coordinated workers over the same owner store.

## 3. Public interfaces

### 3.1 Common semantics

Operations are asynchronous, server-side, framework-independent and accept trusted context from the host, never client-supplied identity or assurance. Mutations take a command UUID and, for existing records, the expected revision. They return a receipt: command, resource, revision, state, correlation and result `committed`, `pending` (a named procedure, evidence capture or provider result is outstanding), `refused` or `unknown`. A pending command takes effect only when what it awaits is confirmed and its authority and preconditions still hold. A committed receipt proves only Process's own commitment.

HTTP paths are relative to `/api/process` and apply the same validation, permissions and invariants as typed calls. Commands accept `Idempotency-Key` and `If-Match`; conflicts with body values are invalid. Status: 201 committed creation; 200 success; 202 pending; 400 or 422 invalid; 401; 403; 404 absent or undisclosable; 409 conflict; 413; 429; 503 unavailable or unknown with a reconciliation reference. Errors use RFC 9457 safe projections. GET never changes business state. Unknown fields and unsupported schema versions are refused.

Lists require an authorised scope, offer only declared exact, range and prefix filters, stable sorting with an identifier tie-break, pages of 1–100 (default 50) and opaque cursors bound to caller, scope and filters. Results state the as-of instant and completeness. Instance filters are definition, version, state, condition, outcome qualification, stage, owner, assignee, subject, business reference, title prefix and date ranges; sorting is by due, updated or started time or title.

### 3.2 Operations and HTTP mapping

| Typed operation | Method and path | Permission | Input → output |
|---|---|---|---|
| listDefinitions | GET /definitions | process.definition:view | Filters, including offered → summaries, available actions |
| getDefinition | GET /definitions/:id | process.definition:view | Version or draft → content, lifecycle, provenance |
| compareVersions | GET /definitions/:id/comparison | process.definition:view | Two versions or draft → structured differences |
| createDefinition | POST /definitions | process.definition:edit | Context, key, initial content → draft |
| saveDraft | PUT /definitions/:id/draft | process.definition:edit | Revision, content → draft |
| deleteDraft | DELETE /definitions/:id/draft | process.definition:edit | Revision → receipt |
| validateDefinition | POST /definitions/:id/validation | process.definition:edit | Draft revision → located findings, digest |
| previewDefinition | POST /definitions/:id/preview | process.definition:view | Version or draft, facts → applicable stages; no effect |
| publishDefinition | POST /definitions/:id/versions | process.definition:publish | Validated draft revision → version |
| retireDefinition | POST /definitions/:id/retirement | process.definition:publish | Revision, reason → receipt |
| setOffer | PUT /definitions/:id/offer | process.definition:share | Version, recipients or none → offer |
| adoptDefinition | POST /adoptions | process.definition:edit | Offered version, own context, key → draft |
| exportDefinition | GET /definitions/:id/export | process.definition:view | Version → portable JSON |
| importDefinition | POST /imports | process.definition:edit | JSON, context, reference mapping → draft or findings |
| startInstance | POST /instances | process.instance:start | Start request (§2.3) → instance receipt |
| startInstances | POST /instance-batches | process.instance:start | 1–100 independent starts → ordered receipts |
| listInstances | GET /instances | process.instance:view | §3.1 filters → summaries |
| getInstance | GET /instances/:id | process.instance:view | ID → stages, requirements, blockers, assignments, allowed actions |
| getHistory | GET /instances/:id/history | process.instance:view | Cursor, filters → attributable timeline |
| listWork | GET /work | process.instance:view | Due and kind filters → caller's actionable items |
| getOutcome | GET /instances/:id/outcome | process.instance:view | Expected subject → outcome and current qualification |
| assignRole | PUT /instances/:id/roles/:role | process.instance:manage | Assignees, reason → receipt |
| transferOwner | POST /instances/:id/owner | process.instance:manage | New owner, reason → receipt |
| submitEvidence | POST /instances/:id/evidence | process.instance:contribute | Requirement; values, reference or earlier evidence → evidence |
| withdrawEvidence | POST /evidence/:id/withdrawal | process.instance:contribute | Reason → receipt |
| beginUpload | POST /instances/:id/uploads | process.instance:contribute | Requirement, file metadata → bounded staged transfer |
| completeUpload | POST /uploads/:id/completion | process.instance:contribute | Transfer result → offered evidence, pending safety check |
| verifyEvidence | POST /evidence/:id/verification | process.instance:verify | Accept or reject, reason → receipt |
| getEvidence | GET /evidence/:id | process.evidence:view | ID → protected values and provenance |
| getEvidenceContent | GET /evidence/:id/content | process.evidence:view | Purpose → authorised file delivery |
| refreshEvidence | POST /evidence/:id/refresh | process.instance:contribute | Revision → current source observation |
| submitSourceEvidence | POST /source-evidence | process.evidence:submit_source | Authenticated fact, binding, revision → receipt |
| completeStage | POST /instances/:id/stages/:stage/completion | process.instance:progress | Run, decision, reason → receipt |
| waiveRequirement | POST /instances/:id/waivers | process.instance:waive | Requirement, reason → receipt |
| returnToStage | POST /instances/:id/return | process.instance:manage | Target stage, reason → receipt |
| setPause | PUT /instances/:id/pause | process.instance:manage | Paused or resumed, reason, extensions → receipt |
| cancelInstance | POST /instances/:id/cancellation | process.instance:manage | Reason → receipt |
| failInstance | POST /instances/:id/failure | process.instance:manage | Reason → receipt |
| withdrawInstance | POST /instances/:id/withdrawal | process.instance:start | Initiator or source only, reason → receipt |
| reopenInstance | POST /instances/:id/reopening | process.instance:correct | Stage, reason → receipt |
| listExceptions | GET /exceptions | process.instance:view | State, severity, assignee filters → exceptions |
| raiseException | POST /instances/:id/exceptions | process.instance:contribute | Kind, target, description, blocking → receipt |
| updateException | POST /exceptions/:id | process.instance:manage | Acknowledge, assign, escalate or resolve, reason → receipt |
| previewMigration | POST /migration-previews | process.instance:manage | Versions, mapping, selection → per-instance effects |
| startMigration | POST /migrations | process.instance:manage | Accepted preview → job |
| listMigrations | GET /migrations | process.instance:manage | Definition, state filters → jobs in the caller's scope |
| getMigration | GET /migrations/:id | process.instance:manage | Job → progress and per-instance results |
| exportInstances | POST /exports | process.instance:export | Bounded query, format, purpose → export job |
| listExports | GET /exports | process.instance:export | Caller's own unexpired export jobs → summaries |
| getExport | GET /exports/:id | process.instance:export | Job → status and authorised JSON or CSV |
| getMeasures | GET /measures | process.report:view | Scope, period, grouping → measures and coverage |
| getReceipt | GET /receipts/:id | Permission of the original operation | Command ID → result |
| getStatus | GET /operations | process.operations:view | Filters → readiness, lag, failed and unknown work |
| reconcile | POST /operations/reconciliations | process.operations:reconcile | Work reference, reason → receipt; no business decision |
| applyDisposition | POST /dispositions | process.disposition:apply | Verified instruction, targets → per-target result |

A list, count or export includes only what the caller may view. `allowedActions` is advice; each operation authorises again. There is no bulk stage completion, waiver or cancellation.

Server-only handlers, with registered service identity and no HTTP route, are `processDue`, `relayCommitted`, `receiveSourceChange`, `receiveProviderOutcome` (Workflow, Task, Storage and safety results, always rechecked with the provider) and `verifyProcedureEvidence` (§2.7).

### 3.3 Supplied ports

A source domain implements the **evidence source** port for each fact type it offers: `describe()` returns versioned fact types, value shapes and the permitted scopes; `verify(context, subject, factType, reference?)` returns current, not-current, not-found or unavailable, with value, revision, observed time and validity. It may also push changes through `submitSourceEvidence`. The owner supplies the implementation; the host only binds it. Missing or unverifiable bindings prevent publication or block the requirement. External systems reach Process only through a domain owner or an Integrations-backed evidence source; Process has no provider connector.

### 3.4 Events, portability and reporting

Committed events use the common event envelope, version 1, source `process`: `definition.published`, `definition.retired`, `definition.offer-changed`, `instance.started`, `instance.state-changed`, `instance.concluded`, `instance.reopened`, `instance.qualification-changed`, `instance.migrated`, `stage.activated`, `stage.completed`, `stage.returned`, `stage.overdue`, `requirement.changed`, `assignment.changed`, `exception.raised`, `exception.resolved` and `disposition.completed`, each prefixed `process.`. They carry identifiers, revision, scope, state, correlation and causation, never facts, evidence values, reasons or personal details. The outbox preserves per-aggregate order; delivery through Message Queue is at least once; consumers deduplicate, detect gaps by revision and confirm by query. Without Message Queue, queries remain authoritative.

Definition export is versioned UTF-8 JSON of behaviour and text, without tenant identifiers, people, offers or instances. Import treats it as untrusted, requires local mapping of roles, routes, source types and child definitions, and creates a draft only. Instance export is a purpose-limited snapshot: JSON keeps history and provenance; CSV gives summaries, neutralises formulae and states omissions. Instances cannot be imported; recovery uses owner restore.

Measures are instances by definition, version and outcome; open, blocked and overdue counts; cycle time and stage duration, with paused time shown separately; due-date attainment; returns, waivers, exceptions and contested outcomes. Each states period, denominator, snapshot time, coverage and unknowns, respects scope and suppresses identifying small groups. Optional Reporting consumes this source contract; optional Search receives only authorised definition and instance titles, references and state, and results are rechecked on opening.

Notification intents cover assignment, due soon, overdue, escalation, exception, verification needed and conclusion, addressed to current role holders, with a safe link and no evidence. Delivery proves nothing.

### 3.5 Errors

Codes are `process.<suffix>`, with the same message key, projected through Error Normalisation schema 1. Parameters are safe field paths and tokens only. Unknown or malformed errors become a generic result with approved correlation; raw messages, stacks and protected existence are never disclosed.

| Suffix | Condition and category | Outcome and retry |
|---|---|---|
| invalid-input, invalid-definition, invalid-mapping, invalid-import | Request or content breaks a stated rule (invalid) | Refused; correct first |
| limit-exceeded | Size or capacity bound (invalid) | Refused; reduce or ask the administrator |
| unauthenticated | No trusted identity (unauthenticated) | Refused; sign in |
| denied, assurance-required, separation, not-assignee, scope-invalid | Authority or isolation rule (forbidden) | Refused; step up or obtain authority where permitted |
| not-found | Absent or concealed (not_found) | Refused; no retry |
| stale-revision, duplicate-command, instance-exists, state-invalid, version-retired, return-not-permitted, requirements-unmet, evidence-stale, assignee-ineligible | Current state forbids the change (conflict) | Refused; reload and correct |
| procedure-required | Current qualified approval absent (conflict) | Pending or refused; follow the named request |
| procedure-invalid | Unbound, expired, revoked or replayed proof (forbidden) | Refused; obtain fresh approval |
| policy-unavailable, source-unavailable, provider-unavailable, time-unavailable, settings-unavailable, audit-unavailable, identity-unavailable, store-unavailable | Required dependency cannot answer (unavailable) | Refused or pending as stated; retry with the same command |
| content-rejected | File fails safety eligibility (invalid) | Refused; supply another file |
| rate-limited | Request rate exceeded (throttled) | Refused; retry after delay |
| outcome-unknown | Commitment uncertain (unavailable) | Unknown; reconcile the same command |
| internal | Unexpected failure (internal) | Qualified certainty; reconcile before retry |

## 4. Roles, permissions and data protection

### 4.1 Enforcement

Every protected operation needs a trusted caller from the IAM suite and a current Authorisation decision for the exact action, resource and context, including typed calls, HTTP, handlers, counts, exports and file delivery. Lists constrain the query to authorised scopes before paging or counting. Unknown identity, context, assurance or decision refuses the operation. Revocation applies to the next command and disclosure, and due work never restores it.

A permission is necessary, not sufficient. Process also applies participation: without `process.instance:oversee` or `process.instance:manage` for the instance or its context, a caller views only instances they own, initiated or are assigned to, and contributes, verifies or progresses only where the stage or requirement role includes them. A role binding grants no permission. Authorisation owns roles and grants; host role templates may bundle participant, designer, manager, reviewer and operator permissions.

Installation administrators manage installation definitions and technical state; they gain no access to tenant, group or personal definitions or instances. Tenant parentage, group hierarchy, ownership of the application, payment and creation grant nothing. Cross-tenant work needs a separately authorised, target-specific grant. Service identities start, supply source facts and run handlers within registered scopes; they never attest, verify, decide, waive or approve.

### 4.2 Permissions

| Permission | Purpose | Risk and constraints |
|---|---|---|
| process.definition:view | Read, preview, compare and export definitions | Low, view |
| process.definition:edit | Draft, validate, adopt and import | Medium |
| process.definition:publish | Publish and retire | High; governed procedure where required |
| process.definition:share | Offer definitions across contexts | High |
| process.instance:start | Start and withdraw own or source instances | Medium |
| process.instance:view | View participating instances, work, outcomes and exceptions | Medium, view |
| process.instance:oversee | View every instance in the granted scope without participating | High, view |
| process.instance:contribute | Supply, upload, refresh and withdraw evidence; raise exceptions | Medium; assigned role |
| process.instance:verify | Verify another person's evidence | High; independent human |
| process.instance:progress | Complete a stage and record decisions | Medium; assigned role |
| process.instance:manage | Assign, transfer, pause, return, cancel, fail, resolve exceptions, migrate | High |
| process.instance:waive | Waive a waivable requirement | High; independent human |
| process.instance:correct | Reopen a concluded instance | High |
| process.instance:export | Export instances | High; purpose required |
| process.evidence:view | Read protected evidence values and files | High, view; assigned contributors and verifiers need it only for others' evidence |
| process.evidence:submit_source | Submit owned source facts | Medium; service only, own fact types |
| process.report:view | Read scoped measures | Medium, view |
| process.operations:view | Read redacted technical status | Medium, view |
| process.operations:reconcile | Retry or reconcile technical work | High; no business effect beyond the original command |
| process.disposition:apply | Apply verified preservation or erasure instructions | Critical |

Assurance follows Authorisation's defaults and any stronger setting. All permissions exclude public and guest use.

### 4.3 Security and privacy

Untrusted inputs include clients, imports, uploaded files, source facts, provider callbacks and definition text. Validate bounded structures and references; render text safely; evaluate only the declared condition language; fetch no supplied address; protect HTTP sessions against CSRF; rate-limit each actor to 60 commands a minute and each scope to 600. File access is authorised per object and short-lived. Stores follow Security Standard §16: scoped credentials, tenant and group filtering with row-level containment, encryption, and region restrictions. No secrets are held in definitions, facts or settings.

Process holds only what progression needs. Prefer references to copies; designers can mark data fields confidential, which limits them to the contributor role and `process.evidence:view`. Special-category or regulated data needs a prior risk assessment and qualified constraint. Each purpose, lawful handling, retention, hold, subject right and jurisdictional duty is qualified by Privacy and Legal Compliance; Process enforces it and invents no legal conclusion. UK GDPR and the Data Protection Act 2018 apply to the first intended use. Process decisions about people are recorded human or declared-rule decisions that can be explained and challenged; no automated profiling is provided.

Threats covered include cross-scope disclosure through lists, counts, search, events, errors or timing; forged or replayed source facts and approvals; self-verification; substitution of evidence after approval; return or migration used to shed obligations; hostile files and imports; and resource exhaustion.

### 4.4 Audit and logging

Audit events are prefixed `process.`: `definition.changed`, `definition.published`, `definition.retired`, `definition.shared`, `definition.exchanged`, `instance.started`, `instance.controlled` (pause, cancel, withdraw, fail), `instance.reassigned`, `instance.reopened`, `instance.migrated`, `instance.concluded`, `stage.decided`, `stage.returned`, `evidence.recorded`, `evidence.verified`, `evidence.disclosed`, `requirement.waived`, `exception.changed`, `instance.exported`, `operation.reconciled`, `disposition.applied` and `access.denied`. Each gives source event identity, version, actor and assurance, action, resource and revision, scope, outcome and certainty, governing policy and procedure references, correlation and qualified time, without evidence values or free text.

Publication, sharing, waiver, reopening, migration, disposition, export and protected evidence disclosure take effect or disclose only after Audit accepts the evidence; until then they are pending. Other changes commit with durable evidence intent and are relayed until accepted. History shows custody status and never presents intent as custody.

Diagnostic codes, prefixed `process.`, are `validation-failed` and `capacity-rejected` (info), `dependency-unavailable`, `request-retry`, `result-unknown` and `relay-lag` (warning), `work-exhausted` and `storage-failed` (error), `invariant-failed` (critical), and `readiness-changed`, `recovery-started` and `recovery-completed` (info). They carry opaque correlation, operation, duration and result class only. Logging failure changes no business result and is never logged recursively.

## 5. Dependencies and composition

Apply [Persistence](../../architecture/persistence.md), [Installation Architecture](../../architecture/installation-architecture.md) and ADR-0012 DEP-01–08. The dependency graph is acyclic: Workflow, Task, Policy and source domains never require Process to answer a request that Process makes of them. Composition rejects any selected set of optional modes whose providers would in turn require Process.

| Provider: public contract | Required | Purpose and behaviour when unavailable |
|---|---|---|
| IAM Integration: caller-resolution, access-decision-port | Yes | Refuse protected operations |
| Identity: directory-query | Yes | Validate assignees and owners; refuse binding changes and hold group actions |
| Authorisation: access-scope-query | Yes | Constrain lists; refuse queries |
| Clock: current-time, temporal-arithmetic, temporal-validation, time-zone-interpretation | Yes | Refuse time-dependent transitions; no local fallback |
| Configuration: effective-settings | Yes | Refuse new work when required settings are invalid |
| Audit: evidence-intake | Yes | Hold gated operations; queue other evidence |
| Privacy: disclosure-constraint, retention-coordination | Yes | Restrict disclosure and disposal when unknown |
| Cryptographic: content-digests, authenticated-encryption, cryptographic-profiles | Yes | Refuse publication, bindings and cursors |
| UUID Generator: generate-uuid; Error Normalisation: normalise-error | Yes | Refuse creation; use the generic safe error |
| Policy: policy-evaluation | When a policy source is bound | Refuse governed operations |
| Workflow: approval-case, approval-outcome | For approval requirements and governed operations | Publication refused if unselected; open requirements stay unmet |
| Task: task-definition, task-completion, task-verification | For task requirements in supported, explicitly authorised scope | Source-owned requestWork, getWorkOutcome and withdrawWork; publication refused for unsupported contexts or unavailable binding; open requirements stay unmet |
| Storage: staged-transfer, file-delivery, file-deletion; Content Security: assessment-request, eligibility | For document upload | References still usable; uploads unavailable |
| Legal Compliance: qualified-constraint | When a legal constraint applies | Hold affected operations when unknown |
| Scheduler: schedule-registration, occurrence-dispatch | Optional | Own maintenance handles due work |
| Message Queue: message-handoff | Optional | Outbox retained; queries unaffected |
| Notifications: notice-intake | Optional | Work list remains; no delivery claimed |
| Logging: diagnostic-intake; Observability: signal-intake | Optional | Bounded local health counters |
| Search: source-registration | Optional | Native filtering remains |
| Theme Manager: effective-theme; UI: component-library | For the workspace | Headless operation unaffected |

Reporting, Help, Localisation, Project, Checkout and source domains consume or contribute through public contracts without becoming Process prerequisites. Temporal Gateway is not used directly; Scheduler may use it.

One composition operation takes the scoped database connection, the providers above, the Policy declaration, evidence sources and workspace selection (with the host's choosers, §6.5); registers permissions, the policy definition, settings, handlers, help and messages; and returns typed operations, the HTTP adapter and lifecycle hooks within ADR-0012's 50-line host limit. The host adds no process rules, stores or mappings.

Process needs a durable transactional database (the PostgreSQL 18 baseline) with separate migration, runtime and diagnostic roles; it owns its schema, migrations, storage register and restore verification. Recovery targets are a 15-minute recovery point and 60-minute recovery time where the selected infrastructure supports them. A missing store means not ready; memory is never a substitute. Readiness is separate from liveness. Status shows open and blocked counts, oldest due and relay age, pending and unknown provider requests, exhausted work, and recovery position.

Preferred internal libraries, subject to current licence, security and compatibility checks, are [XState](../../../RESOURCES.md#xstate) v5 for transition evaluation and [Ajv](../../../RESOURCES.md#ajv) for definition schemas. Neither is part of the public contract.

### 5.1 Configuration

Settings are declared to Configuration as `process.*`. The installation sets ceilings and defaults; a tenant may only narrow them; there is no personal override. Invalid safety settings block affected new work; pinned deadlines and existing records are unchanged. Changes apply to later operations and never delete data.

| Setting | Type and default | Range and effect |
|---|---|---|
| maxStages | integer, 50 | 1–100 per version |
| maxRequirementsPerStage | integer, 30 | 1–50 |
| maxOpenInstances | integer, 50,000 | 1–500,000 per tenant or installation context |
| maxReturnsPerStage | integer, 5 | 0–20 ceiling |
| maxRequestBytes | integer, 262,144 | 4,096–1,048,576 |
| maxTextChars | integer, 4,000 | 100–10,000 for guidance, values and reasons |
| maxDocumentBytes | integer, 26,214,400 | 0–104,857,600; 0 disables upload |
| maxExportRows | integer, 10,000 | 1–100,000; refuse rather than truncate |
| exportExpiryMinutes | integer, 60 | 5–1,440 |
| dueSoonHours | integer, 24 | 1–336 |
| maintenanceIntervalSeconds | integer, 30 | 5–60 |
| retryMaxAttempts | integer, 8 | 1–20 |
| retryMaxDelaySeconds | integer, 900 | 10–3,600 |
| closedInstanceRetentionDays | integer, 2,190 | 30–3,650; review default, not a lawful basis |
| receiptRetentionDays | integer, 365 | 30–3,650; not shorter than replay horizon |
| workspaceEnabled | boolean, false | Installation selection only |

Retention classes may lengthen or shorten the closed-instance default within qualified limits.

## 6. Presentation, help and internationalisation

The optional workspace (PROC-06) is the complete participant, designer, manager and operator surface. Apply the [Presentation Standard](../../standards/presentation-standard.md), including UX-01–12 and its shared visual language, with the accepted Logging workspace as the primary visual reference. Colour, type and spacing come only from Theme Manager roles; controls come from [UI](../../presentation/ui/presentation-record.md).

### 6.1 Experience principles and usability targets

1. **Next action first.** Every screen leads with what the viewer can or must do now; history and detail follow.
2. **Self-explanatory.** Plain task language, visible labels and a one-line purpose under each heading. An unavailable action relevant to the viewer's role states why and who can act; actions outside their permissions are not shown.
3. **One primary action** per screen or panel. Secondary actions are quieter; destructive ones are set apart.
4. **Progressive disclosure.** Participants never need designer or operator concepts. Identifiers, revisions and provenance sit under "Details".
5. **Never lose work or overstate success.**

Usability targets, measured at G3 with at least five representative first-time users for each of participant, designer and manager, using no training or help page:

| Task | Target (first attempt) |
|---|---|
| Find the next assigned item and submit a confirmation or data requirement | 90% succeed; median 60 seconds |
| Start a process from a published definition | 90% succeed; median 2 minutes |
| Say why an instance is blocked and who can unblock it | 90% succeed; median 30 seconds |
| Create, validate and publish a three-stage process | 80% succeed; median 15 minutes |
| Resolve an exception or return a stage | 80% succeed; median 3 minutes |

No unresolved problem that stops a task or causes an unintended consequential action is accepted. Median ease rating for each role is at least 5 on a 7-point scale, and the owner approves visual quality.

### 6.2 Navigation and page frame

The host places one **Process** entry and optional dashboard card (my open and overdue counts) and supplies context and theme. Inside, a section navigation with icon, label and current-page indicator offers Overview, My work, Instances, Exceptions, Definitions, Migrations, Reports and Operations; only permitted sections appear. A participant lands on My work, others on Overview.

```text
Process  ·  [context name]                         [primary action]
Overview | My work | Instances | Exceptions | Definitions | …
--------------------------------------------------------------------
Page title, one-line purpose, freshness                     Help (?)
Toolbar: search, filters, sort
Content
```

Detail pages show a "back to list" link that restores the list's filters, sort and position. Filters and the selected stage are deep-linkable without protected values. The context name is always visible; changing context returns to the section's first page and clears protected state. After an action, focus stays on the affected item or moves to the next one.

### 6.3 Visual design

The look is calm and record-like: a rounded workspace on a neutral surface, content grouped in bordered panels, generous spacing between groups and compact spacing within them. Hierarchy is page title, panel heading, item title, then supporting text; only the first three use emphasis weight. Body text lines do not exceed about 80 characters. Lists use comfortable density, with a compact option for Instances, Operations and Reports. Icons accompany words and never replace them on actions or statuses. Motion is limited to brief disclosure and progress feedback and respects reduced motion.

Status is a badge with an icon and word; tone alone carries no meaning:

| Tone | Instance, stage, requirement or condition |
|---|---|
| neutral | cancelled, withdrawn, skipped, pending stage, waiting, waived |
| info | active, needed |
| notification | awaiting approval or verification, attention needed, unfilled role |
| success | completed, met |
| warning | paused, due soon, blocked, returned, contested, expired, revoked, stale, unknown |
| error | failed, overdue, rejected |

Exception severity low, medium, high and critical uses success, info, warning and error. An item shows its state badge and at most its two most urgent conditions, with "+n" revealing the rest.

Due times show relative wording ("Due in 2 days") with the exact date and zone available without hover. People show the name their owner permits, never a raw identifier.

### 6.4 Screens

| Screen and route | Content | Actions and operations |
|---|---|---|
| Overview `/process` | Counts of my work, due soon, overdue, blocked; recent conclusions | Open a filtered list; listWork, listInstances, getMeasures as permitted |
| My work `/process/work` | Actionable items | listWork and the instance actions |
| Instances `/process/instances` | Filtered, sorted, paged list | listInstances, startInstances, exportInstances, listExports, getExport |
| Start `/process/start` | Guided start | listDefinitions, getDefinition, startInstance |
| Instance `/process/instances/:id` | One case in full | All instance, evidence, exception, waiver, return, reopen and outcome operations permitted to the caller |
| Exceptions `/process/exceptions` | Open exceptions by severity, then age | listExceptions, updateException |
| Definitions `/process/definitions` | Own and offered definitions with status and version | createDefinition, adoptDefinition, importDefinition, exportDefinition, setOffer, retireDefinition |
| Designer `/process/definitions/:id` | Draft editor and versions | getDefinition, saveDraft, deleteDraft, validateDefinition, previewDefinition, compareVersions, publishDefinition |
| Migrations `/process/migrations` | Past and running jobs; new migration | listMigrations, previewMigration, startMigration, getMigration |
| Reports `/process/reports` | Measures with period, grouping, coverage and definitions | getMeasures |
| Operations `/process/operations` | Readiness, lag, failed and unknown work | getStatus, getReceipt, reconcile, applyDisposition |

**Overview** shows up to four count tiles that link to filtered lists, then "Next for you" (five items) and recent conclusions. It has no decorative charts.

**My work** groups items as Overdue, Due soon and Later. Each row reads as a sentence: the action ("Verify insurance certificate"), process and subject, stage, due time and one button. Tabs filter by All, Supply, Verify and Decide.

**Instances** is a table of title, process, subject, stage, state, owner and due; search and the most used filters are visible and others sit under "More filters". Active filters are removable chips. Selection applies only to export; starting several is a separate, previewed list entry.

**Start** has three steps with a step indicator: choose a process (search, category, description and stage summary); give details (subject, title, facts, people, due date), showing only what the definition needs; review and start. Back keeps entries. From a domain screen the subject is already filled.

**Instance** answers, in order: what is this, where is it, what is needed from me.

```text
[Title]  [state] [conditions]        Owner · Subject · Due     [More ▾]
Blocked: Insurance certificate is needed from Case handler — [name]
Stages:  ✓ Apply ─ ● Checks ─┬─ ○ Approve ─ ○ Set up
--------------------------------------------+-----------------------
Current stage: Checks            1 of 3 met | People and roles
  ● Insurance certificate  needed   [Upload] | Dates
  ✓ Company details        met      [View]   | Open exceptions (1)
  ○ Manager approval       after the others  | Outcome (when ended)
  [Complete stage]  (2 requirements remain)  |
--------------------------------------------+-----------------------
Tabs: Activity | Evidence | Exceptions | About this process
```

The stage map shows state by icon, word and position, scrolls within its own region and has an equivalent ordered list naming prerequisites; selecting a stage shows it in the stage panel. Parallel active stages appear as separate panels, the viewer's own first. Each requirement says what is needed, who supplies it and its state, expanding to guidance, evidence and history. "More" holds permitted management actions: pause, return, cancel, fail, reopen, migrate, transfer and assign.

**Exceptions** lists severity, kind, instance, stage, age and assignee. Opening one shows its cause, what it blocks and the permitted remedy beside acknowledge, assign, escalate and resolve.

**Definitions** separates "Mine" and "Offered to me". Each row shows name, category, latest version and draft marker, with Open as the action.

**Designer** edits one stage at a time:

```text
[Name]  Draft of version 3 · unsaved changes   [Save] [Preview] [Publish]
Stages (ordered list, add, move) | Selected stage
  1 Apply                        | Name, guidance, comes after, applies when
  2 Checks        ⚠ 1            | Who is responsible
  3 Approve                      | Requirements (add by kind, move, remove)
Settings: subjects, roles, facts | Completion, choices, returns, deadlines
--------------------------------------------------------------------
Problems (1): Checks has no one responsible  →  go to field
Diagram (read-only)  |  Compare versions
```

Adding a requirement starts from a plain-language choice ("Someone confirms", "Upload a document", "Get an approval") and reveals only that kind's fields. Keys are suggested from names and editable before first publication. Conditions are built from field, comparison and value selectors with a sentence preview. Rarely used settings are collapsed with their current values summarised. Saving is explicit. Publish is available for a saved draft that validates; its confirmation summarises changes and effect on new starts.

**Migrations** guides select versions, map only changed items, select instances, preview and start; the preview groups carried over, to be redone and refused, with reasons. **Reports** pairs each chart with its table, period and coverage. **Operations** lists problems first with age, affected item and the safe next step; disposition is a separately confirmed action.

### 6.5 Choosing people and subjects

The host binds to the workspace one accessible people-and-group chooser over its IAM suite and, for each domain subject type or scoped reference it offers, the owner's chooser. A chooser returns a reference only and discloses only what its owner allows the caller; Process validates the choice. Without a subject chooser that type can be started only from the domain's screen or a typed call. Without a people chooser the workspace is not ready. Headless use needs neither.

### 6.6 Journeys

| Journey | Steps and completion |
|---|---|
| Design | Create or adopt → add stages and requirements → fix listed problems → preview with example facts → save → publish (and offer). Confirmation links to Start |
| Start | Choose → details → review → start. Lands on the instance, showing who acts next |
| Supply | Open from My work at the requirement → confirm, enter, upload or link → submitted state and who acts next → offer the next item |
| Verify | See the evidence, its contributor and requirement together → accept, or reject with a reason |
| Decide | Review satisfied requirements → choose decision → confirm effect → stage completes and next stages appear |
| Unblock | Blocked banner → cause and owner → remedy (supply, assign, waive with reason, resolve) |
| Put right | Return or reopen → preview of stages that reset and evidence to reconfirm → reason → confirm |
| Manage | Pause, cancel, fail, withdraw or transfer → effect on outstanding work → reason → confirm |
| Export | Filter → Export → purpose and format → progress → download from listExports until expiry |
| Recover | Operations → failed or unknown item → receipt → reconcile → result |

A governed operation or approval shows "Awaiting approval", names the next step and links to Workflow where permitted; users may leave and return.

### 6.7 Adaptive behaviour

Layout follows the workspace's container width: narrow below 600 CSS pixels, medium 600–1,023, wide from 1,024. All sizes offer the same authorised functions.

| Element | Medium | Narrow |
|---|---|---|
| Section navigation | Wraps | Wraps as a compact labelled list |
| Tables | Lower-priority columns move into row details | Labelled cards with action last |
| Instance | Side panel moves below the stage panel | Header, blocker, current stage, then collapsed stage list, side details and tabs |
| Designer | Stage list above the editor | Stage list, then one stage on its own view with back; problems reachable from a sticky count |
| Toolbars | Wrap | Search visible; filters in a panel showing the active count |
| Forms and steps | One column | One column; "Step 2 of 3"; primary action full width |

Targets are at least 44 by 44 CSS pixels. Sticky actions never cover focused fields.

### 6.8 States, feedback and wording

Every screen distinguishes loading (layout placeholders), empty, filtered-empty, denied, unavailable, partial, stale, pending, contested and unknown. Empty states say what the area is for and offer the permitted next step:

| Where | Message and action |
|---|---|
| My work | "Nothing needs your attention." View instances |
| Instances | "No processes have been started here." Start a process |
| Filtered list | "No matches for these filters." Clear filters |
| Definitions | "No process definitions yet." Create or import |
| Exceptions | "No open exceptions." |

Field problems appear beside the field and in a linked summary, saying how to fix them. Consequential actions use a dialogue that names the item and effect, labels its button with the verb ("Cancel process", with "Keep process" to dismiss) and asks for a reason where required. No optimistic success: controls show progress, and a timeout is reconciled by command identity ("Checking whether this was saved"). A revision conflict keeps unsent input and shows what changed. Unsaved designer or evidence input is warned about before leaving. Live changes are announced and offered for refresh without moving content under the user.

The workspace meets WCAG 2.2 AA in light and dark modes. All editing and navigation works by keyboard, touch and assistive technology without drag-and-drop or a diagram.

### 6.9 Embeddable components

For domain screens, each with host-supplied context and the same checks: **work list** (optionally limited to a subject), **start form** (subject prefilled; reports the new instance), **instance view** (compact: state, blocker and current stage, with a link to the full page) and **outcome summary** (disposition, version, time and current qualification). Each has loading, denied, unavailable and empty states and owns no navigation outside itself. Source evidence submission and server handlers are headless. Settings use Configuration's screens.

### 6.10 Help

Process supplies native help under `help/` with stable `process.<topic>` identifiers: overview, contexts-and-access, designing, publishing-and-sharing, starting, my-work, evidence-and-verification, approvals-and-tasks, deadlines, exceptions, returns-and-reopening, migration, outcomes, export-and-retention, reports, operations and recovery, and errors. Every screen and error links to its topic; essential instructions stay on screen. Topics are filtered by audience; restricted guidance stays out of public bundles. Headless composition still contributes them. The root `CONTRACT.md` documents all operations, models, ports, errors, events, permissions, settings, lifecycle and a minimal consumer, sufficient without reading private source. Process owns their accuracy.

### 6.11 Internationalisation

Process owns the `process` message namespace with a complete en-GB catalogue: `process.screen.<screen>.<element>`, `process.state.<kind>.<value>`, `process.action.<operation>`, `process.requirement.<kind>`, `process.permission.<resource>.<action>`, `process.notice.<intent>`, `process.help.<topic>` and every error key. Selected BCP 47 locales fall back deterministically to en-GB; parameters are typed and bounded. Dates, numbers, plurals, lists and sorting use CLDR through `Intl`, with Clock time-zone interpretation and right-to-left layouts supported. Definition text and user entries are content in their authored language; they are not machine-translated or treated as translated evidence. Host overrides follow ADR-0011.

## 7. Acceptance criteria

Governing decisions are ADR-0001, 0002, 0006, 0008, 0009, 0011, 0012, 0016–0019, 0021 and 0022. [BPMN 2.0.2](../../../RESOURCES.md#omg-bpmn-202) informs vocabulary only: no BPMN, DMN or CMMN interchange or execution conformance is provided. [ISO 9001](../../../RESOURCES.md#iso-9001) informs controlled versions and traceability and implies no certification. Security assurance is [OWASP ASVS 5.0.0](../../../RESOURCES.md#owasp-asvs-500) Level 2, with applicable Level 3 controls, and accessibility is [WCAG 2.2](../../../RESOURCES.md#w3c-wcag-22) AA.

| Gate | Outcome | Acceptance condition |
|---|---|---|
| G2 | Complete implementation (§§1–6) | Every model, operation, route, permission, error, event, audit and diagnostic code, setting, handler, screen, help topic and message agrees with the root contract and storage register; no placeholder or private cross-owner access |
| G3 | Definitions (§2.2) | Draft, validate, preview, publish, offer, adopt, export and import; refuse cycles, unreachable or unsatisfiable stages, unknown values, recursion and missing providers; published versions never change |
| G3 | Start and isolation (§2.1, §2.3) | One instance per repeated start; second open instance refused where single; personal, group, tenant and installation users cannot read, count, infer or change each other's records through any operation, export, event or error; no hierarchy or operator inheritance |
| G3 | Progression (§2.3–2.5) | Parallel, conditional, skipped, decided, failed, lapsed, returned and reopened paths reach the specified states; missing facts block; concurrent completion yields one transition; paused and cancelled instances behave as stated |
| G3 | Evidence (§2.4) | Self-verification, stale source revision, unsafe file, changed evidence after approval, forbidden waiver and replayed proof are refused; revocation and expiry have the specified effect on active, completed and concluded work |
| G3 | Exceptions and migration (§2.5–2.6) | Unfilled roles and provider exhaustion become visible; blocking exceptions hold stages; migration preview matches results, never weakens a condition and preserves history |
| G3 | Governed operations (§2.7) | No binding declaration means not ready; not-required proceeds without Workflow; required, unknown, stale and conflicting results cannot be bypassed by typed or HTTP calls |
| G3 | Interfaces (§3, §4) | Typed and HTTP behaviour, permissions, errors, paging and idempotency agree for every operation; denial and assurance cases are exercised; services cannot make human decisions |
| G3 | Reliability and privacy (§2.9) | With a real database, crash, lost response, duplicate or late delivery, provider outage, restore, hold and erasure leave one consistent result, no duplicate external request and no restored revoked access |
| G3 | Performance (§2.10) | The reference workload meets the stated limits; limit and throttling behaviour is demonstrated |
| G3 | Independent consumption | A consumer using only `CONTRACT.md` runs a manual process headlessly with required providers only, within 50 lines; each optional provider works present and absent as §5 states |
| G3 | Workspace (§6) | Every journey in §6.6 passes on representative 320, 390, 768, 1024, 1440 and 1920 pixel widths and narrow containers, in light and dark, with keyboard, screen reader and touch, including loading, empty, failure, conflict and locale fallback; screens match §6.2–6.4 and §6.7–6.8, with owner visual approval |
| G3 | Usability (§6.1) | Recorded sessions meet every usability target; failures are corrected and retested |
| G3 | Package condition (PROC-01) | Two independent consumers use the public contract without duplicating process state |
| G4 | Domain cooperation | A source domain starts a process, supplies verified facts and reads a qualified outcome, then applies its own checks before committing; Process completion alone changes no domain result, Workflow decision, Task or Project milestone |
| G4 | Installation | Bootstrap does not depend on Process; scoped connections, readiness, restart, recovery and revocation are demonstrated in the composed host |

No conceptual decision or relationship remains unresolved. Delivery and verification of providers belong to later gates; approval of this design asserts no implementation or operational availability.

## Provider scope qualification and mode selection

Source references always carry the actual Process scope. Provider-specific record scopes (for example an Audit stream, Workflow case or Storage object) remain the provider's own and may be bound only through a qualified explicit association with that exact source reference; do not relabel the Process resource or use the provider reference as access authority. A tenant authority anchor or permanent personal group is resolved and verified independently by Identity and Authorisation; an installation-personal context remains application authority and never becomes installation administration. Provider projections must preserve source purpose, revision, ownership, correlation, authority, evidence and certainty. Where a selected optional provider cannot serve the true source scope or required feature, refuse validation and keep existing requirements unmet. For document upload the selected Storage binding must provide a bounded signed staged upload and protected signed delivery in the exact qualified scope; a mediated-only binding is not selected for that mode. No new HTTP route, provider URL invention, transfer of file-byte ownership or bypass of Content Security. Optional workspace depends on accepted compatible Theme Manager and UI bindings; absence switches off presentation only. No test fixture supplies operational authority.
