# Task

Task records accountable work: what must be done, for whom, by whom, by when, how far it has got and what shows that it was done. People use it for personal and team work; other artefacts use it to have human work carried out and to learn the qualified result. It works with no Project, Process, Workflow, file storage, external provider or graphical interface.

**Identity:** `task` · platform capability. **Decisions:** TASK-01–19, including TASK-02A, TASK-03A, TASK-03B and TASK-04A. All names, interfaces and routes below describe the intended design, not an implemented contract.

## 1. Purpose and ownership

### Problem and outcomes

Work requested in conversations, messages and separate business screens is easily lost, has unclear ownership and leaves no reliable evidence. Task gives every piece of work one accountable owner, one current state and an attributable history.

| User | Useful outcome |
|---|---|
| Individual | Keep private to-dos, plan them, repeat routine ones and complete them |
| Requester | Ask for work, follow it and receive a result whose basis is clear |
| Worker | See one prioritised list of offered, assigned and claimable work |
| Coordinator | Allocate team queues, spot overdue and blocked work and reassign it |
| Verifier | Check evidence and accept or return reported completion |
| Source artefact or host | Create work idempotently and read a qualified outcome without owning task logic |
| Administrator and operator | Set tenant rules, meet retention duties and recover delayed or uncertain work |

### Owned responsibilities

Task owns tasks and their revisions, assignments and offers, participants, checklists, parent and dependency relationships, planned and actual task time, reported effort, resource requirements, evidence associations, completion and verification statements, templates and recurring series, task history, operation receipts and its event outbox. It alone applies the rules that change them.

| Responsibility outside Task | Owner |
|---|---|
| Identities, groups, tenants, memberships and lineage | Identity |
| Sign-in, sessions and assurance; access decisions, roles and grants | Authentication; Authorisation |
| Business stages; routed approvals; milestones, budgets and project acceptance | Process; Workflow; Project |
| Simple native checklist items and personal collections | Todo |
| Calendar events, planned shifts, bookings and worked-time records | Events, Workforce Scheduling, Booking, Time & Attendance |
| Resource availability, reservation, stock, purchase and money | Asset, Inventory, Booking, Employment, Order, Accounting |
| File bytes; malware and content safety decisions | Storage; Content Security |
| Threaded discussion | Comments Engine |
| Notice delivery and recipient preferences | Notifications |
| Independent evidence custody; diagnostics; cross-domain analytics; shared search | Audit; Logging; Reporting; Search |
| Technical scheduling and background execution | Host scheduler or Scheduler |
| Navigation, branding, provider selection and installation initialisation | Host |

Completing a task is not verifying it. Neither completion nor verification is a Workflow vote, Process stage completion, Project acceptance, attendance proof, resource reservation or financial transaction. Other artefacts receive qualified evidence and keep their own decisions. Task runs no user-supplied code and fetches no user-supplied address. Background `tasks` handlers under ADR-0012 are not task records.

The headless core is framework-independent. The Nuxt workspace and HTTP adapter are optional and use the same operations (TASK-07).

### Decision identifiers

| Decision | Subject | Section | Decision | Subject | Section |
|---|---|---|---|---|---|
| TASK-01 | Independent durable work | 1, 2.2 | TASK-11 | Planned and actual time | 2.9 |
| TASK-02, 02A | Qualified completion, independent verification | 2.3, 2.5 | TASK-12 | Typed, acyclic dependencies | 2.8 |
| TASK-03, 03A, 03B | Versioned lifecycle, one accountable owner, preservation | 2.3, 2.4 | TASK-13 | Resource declarations | 2.10 |
| TASK-04, 04A | Essential access and persistence; native authority | 4.2, 5, 3.4 | TASK-14 | History and evidence references | 3.2, 4.4 |
| TASK-05 | Public ports and outbox | 2.15, 3.6 | TASK-15 | Contexts and isolation | 2.1 |
| TASK-06 | Accountable evidence and diagnostics | 4.4 | TASK-16 | Templates and recurrence | 2.13 |
| TASK-07 | Optional interface | 6 | TASK-17 | Bulk change and exchange | 3.4 |
| TASK-08 | Source-outage safeguards | 2.12 | TASK-18 | Notices and following | 2.14 |
| TASK-09 | Attachments | 2.11 | TASK-19 | Capacity, retention and operation | 2.16, 2.17, 5.3 |
| TASK-10 | Recursive subtasks | 2.7 | | | |

### Supported modes

| Mode | Scope |
|---|---|
| Core | All work, assignment, planning, verification, template, history, query and export functions; references and links as evidence |
| File evidence | Adds uploads where Storage and Content Security are both bound |
| Connected | Adds notices, event delivery, shared search, reporting contribution, governed policy and external synchronisation, each independently |
| Workspace | Adds the optional screens and embeddable components |

Selecting fewer modes never weakens access, integrity or history. There are no anonymous, guest or publicly visible tasks. A public request reaches Task only when the artefact that accepts it creates the task under its own service identity.

## 2. Functional design and lifecycle

### 2.1 Contexts and ownership (TASK-15)

Every task, template and series has exactly one owning context.

| Context | Ownership and visibility |
|---|---|
| Personal | Tenant and the person's personal group. Only that person has access unless they grant it through Authorisation |
| Group or organisation | Tenant and owning group, such as a team, organisation or committee. Access follows current Authorisation decisions |
| Installation | Operational work of the installation itself, available only to explicitly appointed Domain 2 actors |

A tenant-wide task is owned by whichever group the organisation designates; Task infers no tenant-wide visibility. Group and tenant hierarchy confer no access. Creating, requesting, being assigned or following a task never grants a permission. The creator's departure does not move ownership.

A task may be `standard` or `restricted`. A restricted task is visible only to its creator, requester, accountable person, offeree, contributors and verifier, and to holders of `task.restricted:view`, each of whom must also hold the ordinary permission. For a restricted task held by a queue, a member who has not claimed it sees only its title, due time, priority and owning group.

`transferTask` moves a task, not its subtree, to another group in the same tenant. It requires authority in both groups, removes the assignment, verifier and followers that are no longer eligible and keeps history. Tasks never move between tenants or installations.

### 2.2 Functions

| Function | What it does and why |
|---|---|
| Define and publish (TASK-01) | Draft a title, instructions, priority, labels, checklist, completion criteria and required evidence, then publish it as work |
| Assign (TASK-03A) | Place accountability with one person or group queue, directly or by offer; add contributors, a verifier and followers |
| Perform | Start, record progress and effort, block and unblock, tick checklist items and report completion |
| Verify (TASK-02A) | Independently accept or return reported completion where required |
| Correct (TASK-03B) | Cancel, reopen, archive and restore without rewriting what happened |
| Plan (TASK-10–13) | Break work into subtasks, order it with dependencies, set dates and estimates and declare resources |
| Evidence (TASK-09) | Attach files, document references and links and show which requirement each satisfies |
| Repeat (TASK-16) | Create tasks from templates, once or on a calendar rule |
| Follow up (TASK-18) | Show due, overdue, blocked and waiting work set personal reminders and request notices |
| Exchange (TASK-17) | Query, change in bounded batches, export, import and synchronise |

Parts of a task that Task does not interpret, such as instructions and notes, are bounded plain text. Labels are task-owned strings; where Metadata is selected by the host, a label may instead carry a Metadata term reference that the host supplies and Task stores unchanged.

### 2.3 Work lifecycle

States are `draft`, `open`, `in-progress`, `blocked`, `awaiting-verification`, `completed`, `cancelled` and `archived`.

| From → to | Operation and preconditions | Effect |
|---|---|---|
| (new) → draft | `createTask` with valid context | Unassigned work visible to its creator and authorised editors |
| draft → open | `publishTask`; title and accountable person or queue | Work becomes actionable |
| draft → removed | `deleteDraft`; never published | Draft and its staged attachments are disposed |
| open → in-progress | `startTask`; blocking start conditions met | Records the first actual start |
| open or in-progress → blocked → previous | `blockTask` with reason; `unblockTask` | Keeps why work stopped |
| open or in-progress → awaiting-verification | `reportCompletion` when verification is required; completion gate met | Freezes the completion statement and evidence set |
| open or in-progress → completed | `reportCompletion` when none is required; completion gate met | Completed, qualified as self-reported |
| awaiting-verification → completed | `verifyCompletion` accepting | Completed, qualified as verified |
| awaiting-verification → in-progress | `verifyCompletion` returning, or `recallCompletion` by the reporter; reason | Keeps the rejected or recalled statement |
| open, in-progress, blocked or awaiting-verification → cancelled | `cancelTask` with reason | Stops work; kept |
| completed or cancelled → open | `reopenTask` with reason | New work cycle; earlier completion stays in history |
| completed or cancelled → archived → same | `archiveTask`; `restoreTask` | Leaves or returns to working lists; outcome unchanged |

Any other transition returns `task.invalid-state`. Reported completion may skip `in-progress`; the actual start then stays unknown rather than invented. While awaiting verification, definition, checklist and evidence cannot change. Archived tasks are read-only apart from restoration, holds and disposal.

**Completion gate.** A task archived after completion counts as `completed` here and for dependencies. At commitment: every mandatory checklist item is ticked; every mandatory evidence requirement is satisfied by eligible evidence; every required subtask is `completed`, or explicitly waived by a permitted override; and every blocking finish dependency is met or overridden. The gate is checked again on verification.

### 2.4 Accountability and assignment

A published, unfinished task always has exactly one accountable principal or group queue. Contributors help but are not accountable.

- **Direct assignment** takes effect at once. **Offer** leaves current accountability in place until the offeree accepts; decline, withdrawal or expiry (seven days by default) changes nothing else. A task has at most one open offer, which may be given up to 30 days. Where `task.assignment.acceptanceRequired` applies, assigning another person is always an offer. A draft offered before publication is held by the owning group until accepted.
- **Queues.** An eligible member may `claimTask`; concurrent claims commit once. `releaseTask` returns a claimed or assigned task, with a reason, to its last queue or the owning group. Where `task.assignment.individualRequiredToStart` applies, work held by a queue must be claimed before it starts; `startTask` claims and starts in one step when the caller may do both.
- **Eligibility.** A person named as accountable, offeree, contributor or verifier must have current standing in the task's tenant (or installation) and already qualify for the matching permission on that task. Otherwise the change is refused with `task.participant-ineligible`; the organisation may grant access separately through Authorisation. A queue must be a current group in the same tenant.
- **Loss of standing or access.** Every operation uses current access, so revocation takes effect immediately. On a confirmed Identity or Authorisation change, and at least daily, Task removes ineligible participants, returns their unfinished accountability to the queue or owning group, marks it `needs-reassignment` and tells coordinators. History keeps the original attribution. Paused membership suppresses assignments and notices without reassigning; suspension or ending reassigns.

### 2.5 Verification (TASK-02A)

`verificationMode` is `none`, `review` or `independent`. The effective mode is the strictest of the task, its source, the context setting and any governing policy. An editor may raise it but never lower it below those floors, and it cannot be lowered while verification is awaited.

- `review`: the verifier must not be the person who reported completion.
- `independent`: the verifier must not have been accountable, a contributor or the reporter during the current work cycle.

A named verifier, if set, is the only person who may verify unless replaced by someone with `task.work:assign`. A decision is bound to the exact completion statement, evidence versions and source revision. Returning work requires a reason. Verification of recorded work does not survive reopening.

### 2.6 Progress, blockers and conditions

Progress is a self-reported whole percentage and note; it never completes work. Checklist counts and subtask state counts are shown separately, not blended into it. Derived conditions, each with its reason, are:

- **overdue:** unfinished and past due;
- **due soon:** within the configured window;
- **waiting:** a blocking dependency is unmet or unknown;
- **at risk:** a predecessor's due time makes the planned start or due time unachievable;
- **prerequisite changed:** a satisfied predecessor was reopened or withdrawn after work began;
- **needs reassignment**, **pending source confirmation** and **evidence unavailable**.

Conditions never change state by themselves.

### 2.7 Subtasks (TASK-10)

A task has at most one parent. Parent and child share a tenant or installation but may have different owning groups. Self-parenting and cycles are refused. Each child has its own assignment, state, evidence and access; neither inherits permissions from the other. A child is `requiredForParent` by default.

`setParent` needs `task.structure:change` on the child and on both old and new parents. Cancelling a parent does not cancel children unless `cancelTask` asks for it; the command then previews the affected tasks and applies only if the caller may cancel every unfinished one, atomically, within 200 tasks. Larger trees are cancelled in parts.

Parent summaries count only children the caller may see and say whether others exist. A completion refused because of a hidden child reveals no more than that.

### 2.8 Dependencies (TASK-12)

A dependency links a successor to a predecessor task in the same tenant, or to an external prerequisite identified by its owner, reference and revision.

| Type | Successor may not … until the predecessor has … |
|---|---|
| finish-to-start (default) | start; completed |
| start-to-start | start; started |
| finish-to-finish | report completion; completed |
| start-to-finish | report completion; started |

Lag is signed elapsed minutes (up to 366 days either way); negative lag is lead and may make a condition true before the predecessor event only when a planned time establishes it. An unknown time never satisfies a lead. Each dependency is `blocking` or `advisory`. A cancelled predecessor satisfies nothing. An external prerequisite is `satisfied`, `unsatisfied` or `unknown`, supplied only by its bound owner; unknown does not satisfy a block.

Blocking dependencies, together with parent reliance on required children, must stay acyclic. A dependency between an ancestor and its descendant is refused. `overrideDependency`, also used to waive a required child, needs `task.work:override`, a reason and applies to one relationship in one work cycle.

### 2.9 Time and effort (TASK-11)

`plannedStart`, `plannedFinish` and `due` are each either a calendar date with an IANA zone or an instant with its zone. A date-only due time passes at the end of that day in that zone. Finish must not precede start. A source may set a latest due time that editors cannot exceed. Changing a displayed time zone never moves a stored value.

Estimated effort (minutes of work) and planned duration (elapsed minutes) are distinct; Task calculates no working calendar. Actual start and completion are Clock instants recorded on transition. A person may report a different effective time with a reason; both are kept, and a reported time cannot be in the future.

Work entries record who worked, for how long, optionally when, and a note. A person records their own; recording for another needs `task.work:assign` and names both. Corrections append. Overlaps are flagged, not rejected. Work entries are not attendance, payroll or billing evidence. Where Time & Attendance is used, the host may exchange task and interval references so that discrepancies can be reported; neither ledger is copied.

### 2.10 Resources (TASK-13)

A requirement names a type (person, skill, equipment, material, service or facility), description, decimal quantity and unit, optional period, role, estimated cost with currency and target owner reference. It reserves, purchases and pays for nothing. The bound resource owner may report allocation or use as `pending`, `confirmed`, `refused`, `released` or `unknown`, with its revision; only that report establishes it. A user's own report of use is labelled self-reported. Cancelling or changing a confirmed requirement flags the owner reference for the user to resolve with that owner.

### 2.11 Evidence (TASK-09)

An attachment is a `file`, a `document` or `evidence` reference to another owner, or a `link`. It records title, contributor, time, source revision or digest, and the requirement it supports.

- **Files** move `uploading → assessing → eligible | rejected | failed`, then possibly `withdrawn` or `removed`. Task authorises the upload, Storage holds the bytes and Content Security assesses the exact claimed version. Only eligible files can be downloaded or satisfy a requirement. Loss of eligibility withdraws it at once.
- **References** are `verified` only when the bound owner confirms the exact revision; otherwise `unverified`. An unverified or withdrawn reference cannot satisfy mandatory evidence.
- **Links** allow only `http` and `https`, are never fetched and satisfy a requirement only where the requirement accepts unverified links.

Removing an attachment used by a completion statement hides it from current use but keeps its identity, digest and attribution; bytes follow retention and hold rules. Where evidence that supported completed work becomes unavailable, the task stays completed, is marked `evidence unavailable` and the source and coordinators are told.

### 2.12 Source-requested work (TASK-08)

A trusted source workload creates a task with its artefact name, reference, revision and a request key. The same key and content returns the same task; different content conflicts. A source may set floors for verification, evidence and latest due time, restrict who may cancel, and require a current source confirmation before verification.

- The source reads an outcome projection: state, completion qualification, completion and verification times, actor references it may see, evidence references, revision and limitations. It gets no notes, work entries or other content without ordinary permission.
- `reviseSourceTask` applies a newer source revision in order. A material change while awaiting verification returns the work to `in-progress`. Completed work is flagged, not silently reopened.
- `confirmSourceTask` states that a source revision is current until an expiry of at most 24 hours. Where required, verification without an unexpired confirmation is refused and the task shows `pending source confirmation`.
- `withdrawSourceTask` either cancels unfinished work or releases it to continue independently. After completion it records only the disposition; evidence and history remain.

Task never calls back into a source to answer the source's own request, so no dependency cycle arises. When a source is unavailable, work continues; nothing claims its confirmation or acceptance.

A client cannot claim to be a source. A user may record an informational origin reference. Todo promotes an item by calling `createTask` with the user's authority and its own stable request key; Task owns the result from then on.

### 2.13 Templates and recurring work (TASK-16)

A template owns a task definition, checklist, evidence requirements, verification mode, default queue, relative dates and up to 50 subtasks with their dependencies. Saving creates an immutable revision; a created task records it and later template changes do not alter it. Creation is atomic and rechecks every participant. An installation may publish templates for selected tenants to copy; tenants cannot change the original.

`repeatTask` makes an existing task repeat in one step: atomically it saves the task's definition and unticked checklist as a template and activates a series in the same context, with the existing task as the first occurrence. It copies no progress, proof or history. A task already in a series is refused.

A template may have one recurring series: daily, weekly, monthly or yearly, with interval, weekdays or month day, local time, zone, start and optional end or count. A month day beyond the month's end means its last day. Clock resolves skipped and repeated local times, using the next valid time and the earlier occurrence respectively. Each slot creates at most one task however often it is processed. After downtime, Task creates the newest missed occurrences up to `task.recurrence.maxCatchUp` and records the rest as skipped. A series runs under the authority recorded by the person who activated it, rechecked for every occurrence; if that fails, or the template or queue is no longer valid, it pauses with a reason. Pausing or editing affects future slots only.

### 2.14 Notices (TASK-18)

Task asks Notifications to tell eligible people about offers, assignment, verification requests and returns, blocks, due-soon and overdue work, cancellation, changed prerequisites, reassignment needs, failed evidence and paused series. Recipients come from current participants, followers and, for exceptions, holders of `task.work:assign`. Eligibility is rechecked before submission. Each intent has a stable key, so retries do not duplicate it. Content has a generic message and authorised link; a title is included only where `task.notices.includeTitle` allows. Delivery proves nothing about reading or acceptance, and failure never undoes work.

Anyone who can view a task may set up to five private reminders on it, each at an instant or an offset before its due time. An offset follows a rescheduled due time and is dormant while there is none. Reminders go only to their author, through the same eligibility check and delivery, and end when the task closes or access is lost. A missed reminder is sent once, or not at all after closure.

### 2.15 Consistency, idempotency and recovery

Each task has one increasing revision. Every change states the expected revision; a stale one returns `task.revision-conflict` without effect. Commands carry an idempotency key scoped to context and caller; a repeat returns the original receipt after rechecking disclosure, and a reused key with different content conflicts. Receipts are kept for at least 30 days and while unresolved.

One transaction commits the change, history entry, receipt and outbox records. Hierarchy and dependency changes are serialised so that concurrent commands cannot together create a cycle or exceed a limit. Calls to other owners follow a committed intent with a stable key; an uncertain result is queried before repetition and is never reported as success or failure. Bulk changes give each item its own authorisation and result and are not atomic across items.

Due work is processed by idempotent handlers. Overdue and other conditions are calculated when read, so a late handler delays notices and recurrence but never misstates a task.

### 2.16 Retention and disposal

Closed tasks archive after `task.archive.afterDays`. Unpublished drafts and abandoned uploads are purged after their configured periods. Other records are kept until a configured retention period, an authorised rights instruction or lawful context closure applies, and never while a hold covers them.

Disposal removes content, asks Storage to remove owned files, withdraws search and report contributions and leaves a minimal record of identifier, scope, time and authority. A referenced task is replaced by that record, not a dangling link. Stored bytes, issued exports, notices and copies held by others are reported separately as pending or outside Task's control. Restored data reapplies current revocations, erasures and holds before use.

Group archival stops new assignment and recurrence. Tenant restriction stops changes. Group deletion or tenant closure proceeds only on an Identity instruction, after permitted export, and reports disposed, held and uncertain counts.

### 2.17 Capacity and performance

| Limit | Value |
|---|---|
| Title / instructions / note or reason | 200 / 20,000 / 4,000 characters |
| Labels; checklist items; evidence requirements | 20; 100; 20 |
| Contributors; followers | 20; 100 |
| Own reminders per task; saved views per context | 5; 50 |
| Attachments; resource requirements; dependencies (each direction) | 50; 50; 50 |
| Work entries per task | 1,000 |
| Depth; direct children; tasks in one tree | 8 by default, at most 32; 200; 2,000 |
| Page; bulk or graph nodes per response | 1–100 (default 25); 100; 500 |
| Import batch; export snapshot | 500; 10,000 tasks |
| File size | 25 MiB by default, at most 100 MiB |

A limit refuses with `task.limit-exceeded` and never truncates silently. The reference workload is 2 million tasks across 100 tenants, 10,000 unfinished in the largest group, 200 concurrent users, 50 queries and 10 commands a second. On the accepted reference deployment, excluding network transit and file transfer:

| Operation | p95 target |
|---|---|
| Task detail; list or summary | 300 ms; 500 ms |
| Single command; 100-item bulk command | 500 ms; 3 s |
| Tree or graph response | 1 s |
| 10,000-task export | 60 s |
| Outbox dispatch and notice submission after commit | 60 s |
| Recurrence creation after its slot | 5 minutes |

Per-actor and per-tenant limits (by default 120 commands a minute for an actor) protect other tenants. Service workloads have their own quotas. Scaling application instances must not change behaviour.

## 3. Public interfaces

### 3.1 Shared semantics

The typed contract is canonical; HTTP maps to it. Every call takes a trusted caller and context resolved by the host, correlation and purpose. Client-supplied tenant, group or actor values are requests to be verified, never proof. Commands also take `idempotencyKey` and, for existing records, `expectedRevision`. Unknown fields are rejected.

`CommandResult` is `committed`, `unchanged`, `accepted` (durable work not finished), `rejected`, or `unknown`, with operation ID, record ID and revision where disclosable, safe error and observation time. `Page<T>` has items, opaque `nextCursor`, `asOf` and completeness. Cursors are bound to caller, context and filters, expire after 15 minutes and are reauthorised. Counts include only authorised records.

### 3.2 Information model

All identifiers are opaque UUIDs, unique within the installation. Every stored record also carries its scope (installation, or tenant and owning group), creation and change times and actors, and classification. References to other owners are `{owner, type, id, revision?}`, confer no access and are validated through that owner's binding where one exists. `?` marks optional fields and `[]` repeated ones.

| Model | Fields and constraints |
|---|---|
| `Task` | id, revision, state, visibility `standard`/`restricted`, title, instructions?, priority `low`/`normal`/`high`/`urgent` (default normal), labels[], verificationMode, progressPercent? 0–100, parentId?, requiredForParent, requesterRef?, originRef?, source?, templateRevisionRef?, seriesSlot?, schedule, workCycle ≥1, closedAs? |
| `Assignment` | taskId, accountable? (principal or group), lastQueueRef?, offer? {offereeRef, offeredBy, offeredAt, expiresAt}, acceptedAt?, needsReassignment |
| `Participant` | taskId, principalRef, kind `contributor`/`verifier`/`follower`; unique per kind; at most one verifier |
| `ChecklistItem` | id, taskId, text ≤500, position, mandatory, tickedBy?, tickedAt? |
| `EvidenceRequirement` | id, taskId, description ≤500, acceptedKinds[], mandatory, sourceImposed |
| `Attachment` | id, taskId, requirementId?, kind, title ≤200, contributorRef, status (§2.11), storageRef?, ownerRef?, url? ≤2,048, mediaType?, bytes?, digest?, assessmentRef? |
| `Completion` | id, taskId, workCycle, reportedBy, reportedAt, effectiveAt?, statement?, evidence versions[], sourceRevision?, decision? `accepted`/`returned`/`recalled`, decidedBy?, decidedAt?, reason?; immutable once decided |
| `Schedule` | plannedStart?, plannedFinish?, due? (each date+zone or instant+zone), estimatedEffortMinutes?, plannedDurationMinutes?, actualStart?, actualCompletion?, reported alternatives and reasons |
| `WorkEntry` | id, taskId, workerRef, recordedBy, minutes >0, startedAt?, note?, correctionOf? |
| `Dependency` | id, successorId, predecessor (task id or external reference), type, lagMinutes, strength, externalStatus?, override? {actor, reason, at, workCycle} |
| `ResourceRequirement` | id, taskId, type, description, quantity, unit, period?, role?, estimatedCost?, targetRef?, allocationFacts[] {status, sourceRef, revision, observedAt} |
| `SourceLink` | taskId, owner, ref, revision, requestKey (unique per owner and context), floors, disposition `active`/`withdrawn`/`released`, confirmedUntil? |
| `Template` | id, revision, state `active`/`retired`, name ≤200, visibility, definition, subtasks[], dependencies[], relative schedule offsets |
| `Series` | templateId (at most one), rule, state `active`/`paused`/`ended`, activatedBy, lastSlot?, pauseReason? |
| `ExternalMapping` | id, taskId, connectionRef, remoteId (unique per connection), remoteRevision, checkpoint, field directions, conflict? {fields, observedAt, revision} |
| `Hold` | id, scope or task selection, authorityRef, reason, reviewAt, placedBy, releasedBy?, releasedAt? |
| `Reminder` | id, taskId, ownerRef, instant or offset from due, lastSentAt? |
| `SavedView` | id, ownerRef, context, name ≤100, filters, sort, columns, layout |
| `HistoryEntry` | id, taskId, taskRevision, action, actorRef, executingServiceRef?, assurance, recordedAt, effectiveAt?, reason?, changed fields with permitted before and after values, sourceRevision?, correlationId; append-only |
| `Operation`, `Outbox` | idempotency key and request digest, status, result, safe error, expiry; event identity, payload and delivery state |

Personal data appears in participant references, free text, evidence, work entries and history. Derived conditions, counts and trees are not stored authorities.

### 3.3 Operations and HTTP mapping

Paths are relative to `/api/task`. Permissions are shown in full. “Task” in an input means task ID and expected revision. Creating operations return 201, other commands and queries 200 and accepted work 202.

| Typed operation | HTTP | Permission | Input → output |
|---|---|---|---|
| `createTask` | POST `/tasks` | `task.work:create` | context, definition, schedule?, parentId?, assignment?, publish?, originRef?; source binding from trusted server calls only → Task |
| `reviseTask` | PATCH `/tasks/:id` | `task.work:edit` | Task, definition fields, visibility, verificationMode, requirements → Task |
| `publishTask` / `deleteDraft` | POST `/tasks/:id/publish`; DELETE `/tasks/:id` | `task.work:edit` | Task → result |
| `assignTask` | PUT `/tasks/:id/assignment` | `task.work:assign` | Task, person or queue, direct or offer, expiry?; or withdraw offer → Assignment |
| `respondToOffer` | POST `/tasks/:id/assignment/response` | `task.work:perform` | Task, accept or decline, reason? → Assignment |
| `claimTask` / `releaseTask` | POST `/tasks/:id/claim`, `/release` | `task.work:claim` | Task, reason on release → Assignment |
| `setParticipants` | PUT `/tasks/:id/participants` | `task.work:assign` | Task, contributors, verifier?, followers → participants |
| `followTask` | PUT `/tasks/:id/follow` | `task.work:view` | Task, on or off → own setting |
| `startTask` | POST `/tasks/:id/start` | `task.work:perform` | Task, effectiveAt? → Task |
| `recordProgress` | POST `/tasks/:id/progress` | `task.work:perform` | Task, percent?, note? → Task |
| `blockTask` / `unblockTask` | POST `/tasks/:id/block`, `/unblock` | `task.work:perform` | Task, reason → Task |
| `tickChecklistItem` | POST `/tasks/:id/checklist/:itemId` | `task.work:perform` | Task, ticked → Task |
| `updateChecklist` | PUT `/tasks/:id/checklist` | `task.work:edit` | Task, items → Task |
| `reportCompletion` / `recallCompletion` | POST `/tasks/:id/completion`, `/completion/recall` | `task.work:perform` | Task, statement?, effectiveAt?, reason → Completion |
| `verifyCompletion` | POST `/tasks/:id/verification` | `task.work:verify` | Task, completion ID, accept or return, reason? → Completion |
| `cancelTask` / `reopenTask` | POST `/tasks/:id/cancel`, `/reopen` | `task.work:cancel` | Task, reason, includeSubtasks?, preview? → affected tasks |
| `archiveTask` / `restoreTask` | POST `/tasks/:id/archive`, `/restore` | `task.work:archive` | Task → Task |
| `transferTask` | POST `/tasks/:id/transfer` | `task.work:edit` here and `task.work:create` in target | Task, target group, reason → Task and removals |
| `scheduleTask` | PUT `/tasks/:id/schedule` | `task.work:schedule` | Task, schedule, reason? → Task |
| `logWork` / `correctWork` | POST `/tasks/:id/work`, `/work/:entryId/correction` | `task.work:perform` | Task, WorkEntry fields, reason → entry |
| `listWork` | GET `/tasks/:id/work` | `task.work:view`; others' entries `task.history:view` | task, cursor → Page |
| `setParent` | PUT `/tasks/:id/parent` | `task.structure:change` | Task, parent? with revision → Task |
| `addDependency` / `removeDependency` | POST `/tasks/:id/dependencies`; DELETE `/tasks/:id/dependencies/:depId` | `task.structure:change` on successor, `task.work:view` on predecessor | Task, Dependency fields → Dependency |
| `overrideDependency` | POST `/tasks/:id/overrides` | `task.work:override` | Task, dependency or child, reason → override |
| `setResources` | PUT `/tasks/:id/resources` | `task.resources:manage` | Task, requirements → requirements |
| `reportResourceUse` | POST `/tasks/:id/resources/:resourceId/use` | `task.resources:manage` | Task, quantity, period? → self-reported fact |
| `startUpload` / `completeUpload` | POST `/tasks/:id/uploads`, `/uploads/:uploadId/complete` | `task.evidence:attach` | Task, file facts, requirement? → transfer grant; Attachment |
| `addAttachment` / `removeAttachment` | POST `/tasks/:id/attachments`; DELETE `/tasks/:id/attachments/:attachmentId` | `task.evidence:attach`; `task.evidence:remove` (own unused item: `:attach`) | Task, reference or link; reason → Attachment |
| `downloadAttachment` | GET `/tasks/:id/attachments/:attachmentId/content` | `task.evidence:view` | ID → short-lived grant or stream |
| `updateTasks` | POST `/tasks/bulk` | Permission of the single operation | one of assign, schedule, priority or labels, cancel or archive for ≤100 Tasks → per-item results |
| `setReminders` | PUT `/tasks/:id/reminders` | `task.work:view`; own only | task ID, reminders → own reminders |
| `listViews` / `saveView` / `deleteView` | GET, POST `/views`; PUT, DELETE `/views/:id` | `task.work:view`; own only | context, view, revision → views |
| `listTasks` | GET `/tasks` | `task.work:view` | TaskQuery → Page of summaries |
| `getTask` | GET `/tasks/:id` | `task.work:view`; evidence and resources need their view permissions | ID → detail, conditions and permitted actions |
| `getTaskTree` / `getTaskGraph` | GET `/tasks/:id/tree`, `/dependencies` | `task.work:view` per node | ID, depth, cursor → permitted nodes and links |
| `listHistory` | GET `/tasks/:id/history` | `task.history:view` | ID, filters, cursor → Page of HistoryEntry |
| `getSummary` | GET `/summary` | `task.work:view`; group measures `task.reports:view` | context, period → measures (§3.6) |
| `listTemplates` / `getTemplate` | GET `/templates`, `/templates/:id` | `task.templates:view` | filters or ID → Template |
| `saveTemplate` / `retireTemplate` | POST `/templates`, PUT `/templates/:id`, POST `/templates/:id/retire` | `task.templates:manage` | definition and revision → Template |
| `createFromTemplate` | POST `/templates/:id/tasks` | `task.templates:view` and `task.work:create` | context, start, overrides → root Task |
| `repeatTask` | POST `/tasks/:id/repeat` | `task.templates:manage` and `task.work:create` | Task, rule → Series and next slots; a preview flag writes nothing |
| `previewSeries` / `setSeries` | POST `/templates/:id/series/preview`; PUT `/templates/:id/series` | `task.templates:manage` and `task.work:create` | rule, state → next ≤50 slots; Series |
| `exportTasks` / `getExport` | POST `/exports`; GET `/exports/:id` | `task.data:export` | TaskQuery, format, fields → job; file |
| `previewImport` / `importTasks` | POST `/imports/preview`, `/imports` | `task.data:import` and `task.work:create` | format, data, mapping, preview digest → per-row results |
| `getOperation` | GET `/operations/:id` | Original caller, currently authorised, or `task.operations:view` | ID → receipt |
| `getSettings` / `changeSettings` | GET `/settings`; POST `/settings/changes` | `task.settings:view`; `task.settings:manage` | context, values, revision → effective values; Configuration receipt |
| `manageRetention` | POST `/retention` | `task.retention:manage` | list, preview or commit; selection, hold or disposal authority → holds or qualified result |
| `getHealth` / `reconcileTasks` | GET `/health`; POST `/reconcile` | `task.operations:view`; `task.operations:manage` | scope, cursor or bounded selection → status, unresolved operations and external conflicts; job |
| `resolveExternalConflict` | POST `/external-conflicts/:id/resolve` | `task.operations:manage` and `task.work:edit` | conflict revision, keep Task value or apply remote value → Task and mapping |

`createTask` also needs `task.work:assign` to name another person or a queue and `task.structure:change` to set a parent. A title-only `createTask` with `publish` and self-assignment is the quick path for a personal to-do and needs only `task.work:create`.

**Server-only operations** have no HTTP route because they require a registered workload, never browser authority.

| Typed operation | Authority | Input → output |
|---|---|---|
| `getSourceTask`, `reviseSourceTask`, `confirmSourceTask`, `withdrawSourceTask` | The task's bound source workload | source reference, revision, keys → outcome projection or result |
| `applyOwnerFact` | Bound owner of the fact | prerequisite, resource, evidence or assessment fact with revision → applied, duplicate, stale or gap |
| `applyLifecycleChange` | Bound Identity or Authorisation source | change reference and checkpoint → affected assignments |
| `applyExternalTask` | Bound Integrations connection | mapping, remote revision, permitted fields → applied or conflict |
| `runTaskMaintenance`, `relayTaskOutbox` | Scoped worker identity | handler, limit, checkpoint → counts and continuation |
| `exportPrincipalData`, `erasePrincipal`, `disposeContext` | Privacy or Identity instruction with rights authority | subject or context, instruction → export or per-category results |
| `readReportSource`, `readDiscoverySource` | Registered Reporting or Search consumer | scope, watermark, cursor → approved projection and changes |

### 3.4 Queries and exchange

`TaskQuery` requires a context or `mine` (across the caller's authorised contexts in the active tenant; never across tenants). `view` is mine, offered, verifying, claimable, created, requested, following, team or all. Filters are state, condition, priority, label, accountable, source owner, parent, series, due range and a title substring of 2–100 characters. Sort is due, priority, updated or created, with ID as tie-breaker; missing due times sort last.

A saved view keeps a person's name for a set of filters, sort order, columns and layout in one context, up to 50 per context. It is private, grants nothing and is applied under current access.

Export formats are CSV, JSON and iCalendar. CSV is UTF-8 and protected against formula injection. JSON is a versioned document with units, references and a manifest of scope, filters, snapshot time, digest and omissions. Exports contain no file bytes; history and work entries need `task.history:view`. Downloads expire after 24 hours and recheck access.

iCalendar export and import use `VTODO` under [RFC 5545](../../../RESOURCES.md#ietf-rfc-5545), with [RFC 10051](../../../RESOURCES.md#rfc-10051) status and estimate properties and [RFC 9253](../../../RESOURCES.md#rfc-9253) relationships where supported. Properties that cannot be preserved are listed; assignment, verification and evidence are never inferred from imported data.

Import accepts JSON, CSV with an explicit column mapping or iCalendar, up to 500 tasks and 5 MiB. Preview writes nothing and reports each row. Commit binds to the preview digest and creates drafts or open tasks under current authority, never completed or verified ones. Each row reports created, skipped as already imported, rejected or unknown.

External task systems connect only through Integrations (TASK-04A). Task stays authoritative: each mapping records direction per field, remote identifier and revision and cursor. Inbound completion becomes a progress note for a person to act on. Conflicting changes are held for resolution. Making an external system primary needs a separate design approval.

### 3.5 Errors

Codes are `task.<suffix>`; each is also its `messageKey`. Error Normalisation shapes public and diagnostic views. Errors disclose only safe field names, limits, permitted revisions and a correlation token. A concealed record is reported as `task.not-found`.

| Suffix | Category; meaning | Outcome and retry | HTTP |
|---|---|---|---|
| `invalid-input`, `invalid-time`, `invalid-recurrence`, `unsupported-format` | invalid; correct the named field | rejected; no | 400 |
| `unauthenticated` | unauthenticated; no trusted caller | rejected; after sign-in | 401 |
| `access-denied`, `assurance-required` | forbidden; authority or assurance missing | rejected; after it is obtained | 403 |
| `not-found` | not_found; absent or concealed | rejected; no | 404 |
| `invalid-state`, `revision-conflict`, `idempotency-conflict` | conflict; reload or use the original request | rejected; after reload | 409 |
| `participant-ineligible` | forbidden; person or queue cannot hold this role | rejected; after eligibility changes | 409 |
| `completion-incomplete`, `dependency-unmet`, `verifier-not-independent` | conflict; a completion or ordering rule is unmet; visible items listed | rejected; after it is met | 409 |
| `cycle`, `relationship-refused` | conflict; hierarchy or dependency rule | rejected; no | 409 |
| `source-confirmation-required`, `procedure-required` | conflict; current source or procedural evidence needed | rejected; conditional | 409 |
| `evidence-ineligible` | invalid; file or reference cannot be used | rejected; after replacement | 409 |
| `retention-held` | forbidden; a hold or duty blocks disposal | rejected; no | 409 |
| `limit-exceeded`, `rate-limited` | invalid; throttled | rejected; no; after stated delay | 413; 429 |
| `dependency-unavailable`, `feature-unavailable` | unavailable; required provider absent or mode not selected | rejected before commitment; conditional | 503 |
| `outcome-unknown` | unavailable; effect cannot be established | unknown; query the operation | 503 |
| `internal` | internal; unexpected or malformed failure | unknown unless proven not committed; reconcile | 500 |

Unrecognised provider errors become `dependency-unavailable` or `internal` without their text. A business result such as a returned completion or rejected file is state, not an error.

### 3.6 Events and measures

Committed events use the common envelope, with source `task`, type `task.<name>`, version, event ID, scope, task ID and revision, effective and recorded times, correlation and causation. Payloads carry state, qualification, changed-field names and opaque references; no titles, notes, files or names.

Names are `created`, `published`, `revised`, `assignment-offered`, `assignment-changed`, `started`, `progressed`, `blocked`, `unblocked`, `completion-reported`, `verified`, `completion-returned`, `completed`, `cancelled`, `reopened`, `archived`, `restored`, `transferred`, `schedule-changed`, `structure-changed`, `resources-changed`, `evidence-changed`, `source-disposition-changed`, `series-changed` and `disposed`. `completed` is emitted once per work cycle, with its qualification.

The outbox delivers at least once through Message Queue when composed. Order is by task revision, not arrival; consumers deduplicate by event ID and query the task to fill gaps. Replay republishes retained events without repeating work. Without a transport, events are retained and queries remain authoritative.

`getSummary` and the report source give, for an authorised context and period: counts by state and priority; created, completed and cancelled counts; current overdue, blocked and unassigned counts; on-time completion (completed by due ÷ completed with a due time); median lead time (publication to completion) and cycle time (first start to completion, where known); returned-verification rate; estimated and reported effort; and resource requirements by type and unit. Each states period, zone, numerator, denominator, exclusions, `asOf` and coverage. A zero denominator gives no value. Self-reported and verified completions are separate. Task produces no ranking or score of individuals; measures grouped by person are available only to that person or to a `task.reports:view` holder with a recorded purpose.

## 4. Roles, permissions and data protection

### 4.1 Permission vocabulary

Task registers these definitions with Authorisation. Organisations decide which roles hold them.

| Permission | Allows | Risk |
|---|---|---|
| `task.work:view` | See tasks, lists, trees and graphs | low, view |
| `task.work:create` | Create tasks in a context | low |
| `task.work:edit` | Change definition, publish, delete drafts, transfer | low |
| `task.work:assign` | Assign, offer and manage participants | medium |
| `task.work:claim` | Claim and release queue work | low |
| `task.work:perform` | Do work, answer own offer and report completion | low |
| `task.work:verify` | Accept or return completion | medium |
| `task.work:schedule` | Set dates and estimates | low |
| `task.work:cancel` | Cancel and reopen | medium |
| `task.work:archive` | Archive and restore | low |
| `task.work:override` | Override a dependency or required child | high |
| `task.restricted:view` | See restricted tasks without participating | high, view |
| `task.structure:change` | Change parents and dependencies | low |
| `task.evidence:view`, `:attach`, `:remove` | Read, add or withdraw evidence | medium view; low; medium |
| `task.resources:view`, `:manage` | Read or declare resources and costs | medium view; low |
| `task.history:view` | Read history and others' work entries | medium, view |
| `task.templates:view`, `:manage` | Use or control templates and series | low view; medium |
| `task.data:export`, `:import` | Bulk export or import | high; medium |
| `task.reports:view` | Group and tenant measures | medium, view |
| `task.settings:view`, `:manage` | Read or change Task settings | medium view; high |
| `task.retention:manage` | Holds and disposal | critical |
| `task.operations:view`, `:manage` | Health, receipts and reconciliation | medium view; high |

For each decision Task supplies verified facts: state, visibility, context kind, verification mode, source owner and whether the caller is creator, requester, accountable, offeree, queue member, contributor or verifier. Roles may condition permits on them, for example allowing `task.work:perform` only to the accountable person or a contributor. Regardless of roles, Task enforces as source constraints: an offer is answered only by its offeree; recall only by the reporter or a holder of `task.work:assign`; verification independence; restricted visibility; and floors set by a source or policy.

Personal-context bundles include `task.templates:manage` so that people can repeat their own tasks. Suggested bundles are Requester (create, view), Worker (view, claim, perform, evidence), Coordinator (assign, schedule, cancel, reports), Verifier (view, evidence view, verify) and Task administrator (templates, settings). They are guidance, not predefined roles. A team takes requests from outside it by granting a role that permits creation in its context and viewing only where the caller is the requester, so requesters see none of its other work. Permissions never include record content for installation operators merely because they operate the service.

### 4.2 Identity, assurance and isolation

- The host's IAM composition supplies the verified caller and current access decision. Lists and counts use authorised scope before selecting records; detail and side effects are rechecked per record. Authorisation is rechecked before commitment, delivery and download.
- Required assurance follows the Authorisation risk defaults. Disposal and holds additionally require authentication within five minutes. Stricter policy applies.
- Service workloads have scoped identities and only the server operations they are bound to. They cannot verify on a person's behalf. A service identity may be a contributor or accountable only for work that needs no human verification, and never a verifier.
- Delegation, sharing and emergency access are Authorisation's. Task has no access list of its own. Emergency access cannot bypass verification, holds or isolation.
- Missing, ambiguous or unavailable identity, context or decision refuses the operation. There is no default tenant.
- Cross-tenant links, assignments, queries and roll-ups are refused. An explicit Authorisation cross-tenant grant may allow an external person to view or contribute to one exact task; it cannot make them accountable or verifier, and reveals no related record.
- Persistence, search, reports, events, exports, idempotency and cursors are keyed by scope; knowing an identifier reveals nothing.

### 4.3 Security, privacy and compliance

Treat text, filenames, links, imports and provider facts as untrusted. Render text escaped. Protect browser commands against cross-site request forgery. Encrypt connections and backups; keep secrets out of records, events and logs. Task stores no credentials; transfer grants are short-lived and single-purpose. Rate, size and graph limits resist exhaustion. Responses carrying task data are private and not stored by shared caches.

Where a tenant's data region applies, it covers records, files, derived data and backups, and Task refuses to store what it cannot keep there.

Collect only what coordinating work needs. Free-text fields warn against unnecessary sensitive data. Task is not a monitoring tool: it records no presence, location or keystrokes. Apply UK GDPR and the Data Protection Act 2018 as amended by the Data (Use and Access) Act 2025 where applicable, and qualified duties for other jurisdictions. Access and portability use export or `exportPrincipalData`; correction appends. Erasure removes or replaces personal references and eligible text across tasks, history, evidence, contributions and pending notices, retaining only what a lawful duty or hold requires, and reports retained categories. Task declares store and browser use in its storage register.

Apply [OWASP ASVS 5.0.0](../../../RESOURCES.md#owasp-asvs-500) Level 2, and Level 3 controls for disposal and cross-tenant paths. [ISO 15489-1](../../../RESOURCES.md#iso-15489-12016-2) informs history and records handling. Project-management standards such as [ISO 21502](../../../RESOURCES.md#iso-215022020) are optional organisational guidance. None of these establishes certification or legal compliance.

### 4.4 Accountability and diagnostics

**History** is Task's own record for users. **Audit** is independent evidence. Each committed change, and each significant denial, export, restricted read by a non-participant, override, settings change, hold and disposal, is submitted to Audit from a durable intent, with actor, assurance, action `task.<operation>`, scope, resource and revision, outcome, reason reference, time and correlation. No instructions, notes or file content are included.

| Events | Capture tier |
|---|---|
| Ordinary work changes | standard |
| Verification, override, source-work cancellation, restricted access, export, import, settings, transfer, erasure | controlled |
| Disposal and hold release | critical: refuse or remain pending until custody is established |

A protected baseline or policy may raise a tier. When the required guarantee cannot be met, the affected action is held or refused; ordinary work continues.

**Diagnostics** use the Logging input with these codes:

| Code | Severity |
|---|---|
| `task.request.rejected`, `task.access.denied` | warn, rate-limited |
| `task.operation.failed`, `task.provider.unavailable`, `task.job.failed`, `task.delivery.failed` | error |
| `task.reconciliation.required`, `task.capacity.exceeded`, `task.outbox.delayed` | warn |
| `task.integrity.failed` | fatal |
| `task.service.ready`, `task.provider.recovered` | info |

Context is limited to operation, safe error code, duration, counts, provider contract and correlation; no titles, text, filenames, links or personal identifiers. Logging failure never changes a task outcome and is not logged recursively; bounded local counters remain.

## 5. Dependencies and composition

Apply ADR-0001–0003, ADR-0005, ADR-0006, ADR-0008, ADR-0009, ADR-0011, ADR-0012, ADR-0016–0019, ADR-0021 and ADR-0022 with the governing standards. Providers are consumed only through public contracts. No provider may need Task in order to answer a request that Task makes of it; composition rejects a selection of optional modes that would create such a loop.

### 5.1 Required

| Provider and interface | Needed for | If missing or failing |
|---|---|---|
| IAM Integration: `caller-resolution`, `access-decision-port` | Caller, assurance, decisions, permission registration | Refuse protected operations |
| Authorisation: `access-scope-query` | Scoped lists, eligibility of participants | Refuse the affected query or assignment |
| Identity: `directory-query`, `standing-query` | Groups, queues, membership and standing | Refuse affected assignment and context changes |
| Clock: `current-time`, `temporal-arithmetic`, `temporal-validation`, `time-zone-interpretation` | Times, overdue, recurrence | Refuse changes; do not guess conditions |
| Configuration: `effective-settings` | Effective settings | Use no invented values; refuse affected operations |
| Audit: `evidence-intake` | §4.4 | Retain intent; hold controlled and critical actions as their tier requires |
| UUID Generator: `generate-uuid`; Cryptographic: `content-digests`, `authenticated-encryption` | Identifiers, request digests, cursors | Refuse the affected operation |
| Error Normalisation: `normalise-error` | Safe errors | Fixed generic safe error |
| Host: compatible PostgreSQL-class store and scheduler | Owned records, outbox and handlers | Not ready; never fall back to temporary storage |

### 5.2 Optional

| Provider and interface | Feature | Absent or failing |
|---|---|---|
| Storage: `staged-transfer`, `file-delivery`, `file-deletion` | File evidence | Uploads and downloads unavailable; references remain; disposal stays pending |
| Content Security: `assessment-request`, `eligibility` | File eligibility | Uploads unavailable; unassessed files stay ineligible |
| Notifications: `notice-intake` | Notices | Lists and conditions still work; retry unexpired intents |
| Message Queue: `message-handoff` | Event delivery and subscribed changes | Retain outbox; reconcile by checkpoint |
| Scheduler: `schedule-registration`, `occurrence-dispatch` | Durable execution of handlers | Host scheduler runs the same handlers |
| Policy: `policy-evaluation` | Governed verification, override, cancellation or disposal rules | Unbound: ordinary rules apply. Bound but unavailable: refuse governed actions |
| Workflow: `approval-outcome` | Procedure a bound policy requires | Refuse the governed action |
| Privacy: `disclosure-constraint`, `retention-coordination` | Coordinated rights and restrictions | Unbound: Task's own operations apply. Bound but unknown: hold disclosure or disposal |
| Legal Compliance: `qualified-constraint` | Legal holds and duties | Unknown applicable constraint blocks disposal |
| Search: `source-registration` | Shared discovery | Native filters remain |
| Integrations: `synchronisation` | External task systems | Native work continues; sync shows delayed |
| Logging: `diagnostic-intake`; Observability: `signal-intake` | Operations | Bounded local counters |
| Theme Manager: `effective-theme`; UI: `component-library` | Workspace | Workspace not mounted |

Task declares to Policy only typed facts (action, context, verification mode, source owner, priority) and admits permit, refuse, require stricter verification or require procedure. A policy can tighten Task's rules, never relax them.

Project, Process, Workflow, Todo, Office, Organisation Console, Logistics and other consumers depend on Task's public interfaces; Task does not depend on them. Process receives task outcomes through `getSourceTask` and events and re-reads before using them. Project links authorised evidence, history and progress references and alone accepts milestones. Workflow may request work; its approvals remain separate. Reporting, Help and Localisation consume declared contributions without becoming runtime requirements.

Task needs no shared cache: authority is never cached and derived counts are computed from owned records.

### 5.3 Data, composition and operation

Task owns a logical `task` schema, its migrations, row-level containment where available and transactional outbox. Cross-owner references are not foreign keys. There is no published database read interface. Task declares one PostgreSQL requirement in `infrastructure-requirements.json`: its own owner, separate migration and runtime roles, explicit grants and row-level security. In the catalogued Docker Desktop development environment this is `application-postgresql` with gate `DB-01`; other environments need their own catalogued contract. Files and timed execution are provisioned by their owning providers, not by Task. Migrations are versioned, compatible with the previous release during rollout and preserve identifiers, history and unresolved operations; incompatible state blocks writes. Recovery targets are at most 15 minutes of data loss and four hours to restore, tightened by installation objectives. After restore, reconcile outbox, Storage, source and external checkpoints and reapply revocations and erasures before admitting work.

One documented composition operation binds store, caller, access, clock, settings and selected providers, registers permissions, settings, handlers, events, help and messages and returns typed operations and optional routes, within ADR-0012's 50-line host budget. A headless consumer can do the same without Nuxt.

Readiness verifies schema, required providers, registrations and recovery; optional-provider failure degrades only its feature. Shutdown stops admission, completes or releases claimed work and keeps receipts. Handlers are: due and offer expiry and recurrence (every minute), outbox and provider retry (every minute), upload and source reconciliation (every five minutes), eligibility sweep, archive and retention (daily). Each is bounded, resumable, fenced against overlap and fair between tenants. Retries back off for up to 24 hours, then raise an operator exception.

Health reports readiness, backlog, oldest due work, unresolved operations, provider status and limits by authorised scope. Operational signals cover latency, failures, conflicts, queue age and reconciliation without tenant content.

### 5.4 Configuration

Configuration owns storage, inheritance, change control and history; Task declares and validates these settings. Scope resolves installation, then tenant, then group. A lower scope may tighten but not loosen a setting marked floor. Changes apply prospectively from their effective time. Invalid values are refused; an unavailable effective value refuses the operations that depend on it. There are no Task secrets.

| Setting | Type and default | Scope and limits |
|---|---|---|
| `task.assignment.acceptanceRequired` | boolean, false | tenant, group; floor |
| `task.assignment.individualRequiredToStart` | boolean, true | tenant, group |
| `task.verification.minimumMode` | none, review, independent; none | installation, tenant, group; floor |
| `task.hierarchy.maxDepth` | integer, 8 | tenant; 1–32 |
| `task.due.soonHours` | integer, 24 | tenant, group; 1–336 |
| `task.files.maxBytes` | integer, 26,214,400 | installation, tenant; ≤104,857,600; floor |
| `task.files.mediaTypes` | list, PDF, plain text, CSV, PNG, JPEG, WebP, Office Open XML and OpenDocument | installation, tenant; floor |
| `task.notices.enabled` | boolean, true | tenant, group |
| `task.notices.includeTitle` | boolean, false | tenant; floor |
| `task.recurrence.maxCatchUp` | integer, 1 | tenant; 0–31 |
| `task.archive.afterDays` | integer or off, 90 | tenant; 30–3,650 |
| `task.drafts.purgeAfterDays` | integer, 90 | tenant; 7–365 |
| `task.retention.days` | integer or unset, unset (no automatic disposal) | installation, tenant; 30–36,500 |

### 5.5 Compatibility and library guidance

Published types, errors, events, permissions and export formats are versioned. Additive optional fields are compatible; changed meaning, removed values or new mandatory input need a new major version with a migration and overlap period. Consumers must treat unknown states and events safely. Deprecations name the replacement and removal release. Upgrades need no unchanged consumer to alter its code.

Preferred open-source candidates, not selected dependencies: [Zod](../../../RESOURCES.md#zod) for validation; the platform [PostgreSQL](../../../RESOURCES.md#postgresql) and [`pg`](../../../RESOURCES.md#node-postgres--pg); [Kysely](../../../RESOURCES.md#kysely) or, instead, [Drizzle ORM](../../../RESOURCES.md#drizzle-orm) if an abstraction is needed; [Graphlib](../../../RESOURCES.md#dagrejsgraphlib) or [Graphology](../../../RESOURCES.md#graphology) only if database recursion is insufficient; [TanStack Table](../../../RESOURCES.md#tanstack-table), [Frappe Gantt](../../../RESOURCES.md#frappe-gantt), [Vue Flow](../../../RESOURCES.md#vue-flow) or [Cytoscape.js](../../../RESOURCES.md#cytoscapejs), and [SortableJS](../../../RESOURCES.md#sortablejs) for optional views. Require complete public source and a permissive licence, with no paid or gated core feature, and verify versions, transitive licences and advisories before use. No graph database, separate search engine or co-editing library is justified.

## 6. Presentation, help and internationalisation

### 6.1 Workspace

The workspace is optional; every function remains available headless. The host mounts it, normally at **Capabilities → Tasks**, with an optional administration card. It should feel like a tidy personal list that grows only as far as the work needs: adding and finishing a simple task takes no training, and planning, proof and administration stay out of the way until wanted (TASK-07).

It follows these rules:

- Each screen answers one question and offers one primary action.
- Show what needs attention first and reveal detail on request. An empty optional section is an “Add” control, not an empty panel.
- Use everyday words. Internal terms never appear on screen.
- Never make a person understand templates, revisions, contexts or permissions to do ordinary work.
- Say why something cannot be done and what would allow it, without disclosing anything hidden.

#### Plain language

| Concept | Words on screen |
|---|---|
| `draft`, `open`, `in-progress`, `blocked` | Draft, To do, In progress, Blocked |
| `awaiting-verification` | Waiting for check |
| `completed`: self-reported; verified | Done; Done and checked |
| `cancelled`, `archived` | Cancelled, Archived |
| Owning context | “Just me” or the team or organisation name |
| Accountable; contributor; verifier; follower | Assigned to; Helpers; Checker; Following |
| Offer, claim, release | Offered to you, Take it, Give back |
| Report completion; verify; return | Mark done or Send for checking; Approve; Send back |
| Evidence requirement; dependency; override | Proof needed; Waits for; Go ahead anyway |
| Child task; series; `restricted` | Step; Repeats; Private |

#### Navigation and screens

Section navigation has **My tasks**, **Team** and **Overview**, with a **More** menu for Templates and repeats, Import and export, Settings and Operations. Only destinations the person may use appear; Team needs at least one visible team. **New task** is available on every list screen. Routes are host-changeable defaults.

| Screen and route | Wide layout, top to bottom | Narrow layout |
|---|---|---|
| My tasks `/tasks` | Quick add; offers and checks awaiting the person; tabs **To do**, **Asked for**, **Following**, **Done**; To do grouped Overdue, Today, Next 7 days, Later, No date | Same order in one column; rows wrap to two or three lines |
| Team `/tasks/team` | Team selector, including “All my teams”; filters **Needs attention**, **Up for grabs**, **All open**, **Done**; search, further filters and saved views; list, or table with chosen columns; bulk bar appears once rows are selected | Selector and filters wrap; further filters open in a sheet; list only, with a “Select” control for bulk changes |
| Task `/tasks/:id` | Header; main column of content; side column of facts, as below | One column: header, facts, content; primary action stays reachable at the foot of the screen |
| Create or edit `/tasks/new`, `/tasks/:id/edit` | **Title**, **Assigned to** and **Due**; “More options” reveals instructions, priority, labels, proof, checking, privacy and reminders | The same as a full screen with Save and Cancel always reachable |
| Plan `/tasks/:id/plan` | Reached from Steps: step outline beside timeline; “Waits for” view; each has an equivalent table | Outline first; timeline and links open as tables |
| Templates `/tasks/templates` | Repeating work with next dates, then templates; preview, pause, retire | Cards in one column |
| Overview `/tasks/overview` | Period and team; open, overdue, blocked and done counts; measures with definition and coverage; each opens its permitted list | Counts two to a row, then measures |
| Import and export `/tasks/transfer` | Choose direction; map and preview; results by row | Steps in one column |
| Settings `/tasks/settings` | Grouped settings with effective value, origin and floor; holds and disposal with preview | Grouped one-column list |
| Operations `/tasks/operations` | Readiness, then delayed, unknown and conflicting work with its next action | One card for each item |

The task list and detail may sit side by side where the container allows, keeping the list position. Back returns to the same tab, filters and place.

#### Task row

A row reads in this order: completion control; title, up to two lines; then due, team or “Just me”, assignee and, where present, checklist and step counts. State appears as a labelled marker except plain To do. Priority appears only when High or Urgent.

A row shows **one** attention marker, with “+n” for others, chosen in this order: Overdue, Blocked, Needs someone, Proof unavailable, Something it waited for changed, Waiting, Waiting for source, At risk, Due soon. Private is a separate lock with that word. Markers are passive: opening the row explains them. A restricted queued task not yet taken shows only what §2.1 permits.

Markers combine an icon, words and a semantic colour token: danger for Overdue and Proof unavailable; warning for Blocked, Needs someone, At risk and Due soon; information for waiting; success for Done and checked; neutral for the rest. Due reads “Today”, “Tomorrow” or a weekday within seven days, otherwise a date; the full date, time and zone are available on the task.

The completion control completes a task in one action when nothing else is required. Otherwise it opens the task at what is missing. The confirmation offers **Reopen** where permitted, which calls `reopenTask` with the reason “Marked done by mistake”.

#### Task detail

1. **Header:** title, state and attention markers, the primary action and a **More** menu.
2. **Explanation:** one line when something needs attention or the expected action is unavailable.
3. **Content:** instructions, checklist, proof, steps, what it waits for, latest progress note, then activity, newest first.
4. **Facts:** assigned to, due, team, priority, repeats and reminders; then helpers, checker, following, time spent and resources when used or added.

| Situation, where permitted | Primary action | Other visible action |
|---|---|---|
| Draft | Publish | Delete draft |
| Offered to you | Accept | Decline |
| In a team queue | Take it | |
| To do, yours, nothing required | Mark done | Start |
| To do, yours, with requirements | Start | |
| In progress | Mark done, or Send for checking | Blocked? |
| Blocked | Unblock | |
| Waiting for check: checker; reporter | Approve; Withdraw | Send back; none |
| Done or cancelled | none | Reopen |
| Archived | Restore | |

Where no primary action applies to the person, none is invented. Everything else permitted is in **More**, with destructive actions last.

#### Appearance

Use the shared UI and Theme Manager tokens and the operational-workspace composition of the [Presentation Standard §2.2](../../standards/presentation-standard.md#22-shared-visual-language); Task defines no palette or type scale of its own. A rounded workspace holds a consistent heading, section navigation, toolbar and list. Rows are separated by space and a light divider, not nested cards. Titles carry the strongest text, facts are secondary, and colour is reserved for attention and the primary action. Density is comfortable by default and follows the person's theme preference. Touch targets are at least 44 by 44 pixels. Motion only shows cause and effect and respects reduced-motion preferences. Lists keep their layout while loading.

#### Entry, repetition and help in place

- **Quick add:** typing a title and pressing Enter publishes a task assigned to the person in “Just me”; optional Due and team controls sit beside the field. On Team it adds to that team's queue where permitted. Focus stays for the next entry. A failed or unknown result keeps the text and says so.
- **Ask a team:** choose the team in New task. It then appears under **Asked for** with its progress and result.
- **Repeat:** choose Never, Daily, Weekly, Monthly, Yearly or Custom and see the next three dates before saving. `repeatTask` does the rest. **Stop repeating** ends future copies and keeps existing ones. The control is offered only to those who may set a series.
- **First use:** there is no tour. Empty states and short field hints teach the screen, and the Help entry opens the matching topic.

| Empty or exceptional case | Message and next action |
|---|---|
| No personal tasks | “Nothing to do yet. Type a task above and press Enter.” |
| All done | “You're all caught up.” — View done |
| Empty team | “No open tasks for this team.” — New task |
| No match | “No tasks match these filters.” — Clear filters |
| Cannot create here | “You can view these tasks but not add to them.” |
| Access ended or not found | “This task isn't available.” — Back to My tasks |
| Result unknown | “We couldn't confirm that this was saved.” — Check again |

Confirmations name the effect on the button, for example **Cancel task and 3 steps** or **Keep task**.

#### Components, input and feedback

Task exports embeddable `TaskList`, `TaskDetail`, `TaskSummary` and `MyWork` components that take a context and use public operations. They adapt to their container and use the same rows, words and actions; `TaskSummary` shows title, state, due and assignee.

| Journey | What the person does |
|---|---|
| Personal | Type and Enter → tick when done |
| Team request | New task → choose team → follow under Asked for |
| Worker | Team → Take it → add proof → Send for checking |
| Checker | Open from My tasks → review proof → Approve, or Send back with a reason |
| Exception | Needs attention → open → reassign, reschedule, unblock or cancel |
| Repeat | Open or create a task → Repeat → check next dates → Save |

Every actionable control calls the matching operation in §3.3 with its permission; hiding a control is never enforcement. Person and group choosers are host-bound components from the IAM owners, returning references that Task validates.

States cover loading, empty, no filter matches, partial or stale, access lost, unavailable feature and failure with safe retry. Success is shown only for committed results; accepted and unknown results show their status and how to check. Conflicts keep the person's input and show what changed. Validation appears beside the field with a focused summary. Completion with unmet requirements lists them beside their controls. Cancel, disposal, override, bulk change and removal require confirmation; routine actions do not. Leaving unsaved changes prompts first. Changing tenant or account clears cached data, selections and drafts.

Meet [WCAG 2.2 AA](../../../RESOURCES.md#w3c-wcag-22) under the [Presentation Standard](../../standards/presentation-standard.md): keyboard and touch operation, visible and logical focus, announced status changes, no colour-only meaning, reduced motion and reflow from 320 pixels with equal function. Enter submits quick add, Ctrl or Command with Enter saves a form and Escape closes a sheet without losing input; there are no single-character shortcuts. Drag and drop, timeline and links always have non-drag, textual equivalents. Titles of restricted tasks do not appear in browser titles or addresses.

### 6.2 Help and developer documentation

Task owns native help under `help/`, contributed to Help under ADR-0011, filtered by permission and matched to the release. Essential instructions remain on screen if Help is unavailable.

| Topic | Audience and screens |
|---|---|
| `task.overview`, `task.my-work`, `task.reminders`, `task.states` | All users: meaning of states, qualification and conditions |
| `task.assigning`, `task.completing`, `task.evidence` | Workers, coordinators, verifiers |
| `task.planning`, `task.recurrence` | Planners: subtasks, dependencies, time, resources, templates |
| `task.access` | Contexts, restricted tasks, sharing and lost access |
| `task.exchange` | Holders of export or import permission |
| `task.administration`, `task.operations` | Settings, retention, recovery; restricted to those permissions |
| `task.errors` | One entry per error with corrective action |

The root `CONTRACT.md` documents composition, operations, schemas, permissions, events, errors, source cooperation and failure behaviour with a headless and a source-workload example, sufficient without private source. Task owns and versions both with each release.

### 6.3 Internationalisation

Task owns the `task` message namespace under `i18n/`, complete initially in en-GB, with validated host overrides and deterministic fallback from the requested locale to its language and then en-GB. Key families are `task.nav`, `.screen`, `.field`, `.action`, `.state`, `.condition`, `.qualification`, `.status`, `.confirm`, `.notice`, `.measure`, `.permission`, `.empty` and `.hint`; error keys are the codes in §3.5. Parameters are named and typed; plurals, dates, numbers, quantities, currencies, lists and sorting use locale-aware platform formatting, and dates show their zone where it matters. Support right-to-left layouts.

Titles, instructions, notes and other user content are shown as written and are not automatically translated. Localisation may manage interface translation from the contribution; it is not a runtime requirement. Regional and jurisdictional differences in retention come from settings and qualified duties, not from locale.

## 7. Acceptance criteria

G2 requires the complete design above, a reconciled root contract, public definitions, permission, setting and error declarations, storage register, help, messages and prepared verification. G3 uses an independent consumer and real required providers. G4 uses the composed host and selected optional providers.

| Gate | Outcome | Condition |
|---|---|---|
| G3 | Standalone use (§1, §2.3) | A headless consumer creates, assigns, performs, verifies, reopens and exports work within the composition budget using only `CONTRACT.md` |
| G3 | Mapping (§3.3, §4.1) | Every operation, route, permission and screen action corresponds as specified; direct calls enforce the same rules; server operations are unreachable over HTTP |
| G3 | Lifecycle and assignment (§2.3–2.6) | Every listed transition succeeds and every other is refused; concurrent claims and stale revisions commit once; ineligible participants and self-verification are refused |
| G3 | Isolation (§2.1, §4.2) | Two tenants, parent and child groups, personal and installation contexts, multiple memberships and accounts show no disclosure, inference or inherited privilege through lists, counts, trees, graphs, search, events, exports, cursors, retries or errors |
| G3 | Revocation | Ended or suspended membership stops access at once and returns accountability; history is unchanged |
| G3 | Structure and planning (§2.7–2.10) | Cycles, including concurrent ones, limits and ancestor dependencies are refused; all four dependency types with lag, unknown prerequisites and overrides behave as stated |
| G3 | Time and recurrence (§2.9, §2.13) | Date-only and instant due times, zone changes, daylight-saving gaps and repeats, month ends and downtime produce the stated results with no duplicate occurrence |
| G3 | Evidence (§2.11) | Unassessed, rejected, withdrawn or unverified items cannot satisfy mandatory requirements or be downloaded by the unauthorised |
| G3 | Source work (§2.12) | Repeated requests return one task; floors cannot be lowered; missing confirmation holds verification; withdrawal preserves completed evidence |
| G3 | Reliability (§2.15, §5.3) | Lost responses, duplicate and reordered facts, crashes between commit and delivery, restore and each provider outage cause no lost, duplicated or falsely reported outcome |
| G3 | Exchange (§3.4) | Exports respect field access and neutralise formulae; import preview matches commit; iCalendar omissions are reported; no import creates verified work; reminders and saved views stay private and grant nothing |
| G3 | Privacy and accountability (§2.16, §4) | Holds block disposal; erasure reaches all stores and reports exceptions; audit tiers hold or continue as stated; logs and events contain no task content |
| G3 | Performance (§2.17) | Targets hold at the reference workload and limits refuse safely without affecting other tenants |
| G3 | Ease of use (§6.1) | At least five first-time users, on phone and desktop and without help, add a personal task, finish it, ask a team, take and submit a team task, approve one, make a task repeat and explain Done against Done and checked; at least four succeed at each and every serious confusion is fixed. Adding and finishing a simple task take one submission and one action |
| G3 | Visual quality (§6.1) | The owner approves My tasks, Team, task detail and create screens at 390, 1024 and 1440 pixels in light and dark modes, with long titles, several markers and empty states, before the workspace is accepted |
| G3 | Workspace (§6) | Every journey and state works by keyboard, touch and screen reader across the Presentation Standard widths and modes, with help, no missing messages and the words, actions and states of §6.1 |
| G4 | Cooperation (§5) | Representative Process, Project and Todo journeys, notices, file evidence, reporting and search exercise real providers; none lets task completion stand in for another owner's decision; optional-provider removal matches §5.2 |

No material conceptual decision or relationship remains unresolved. Implemented interfaces, provider configuration and verification evidence belong to the implementation and acceptance records.
