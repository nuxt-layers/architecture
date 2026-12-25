# Task — capability conceptual specification

Task is a headless service, with an optional workspace, for accountable work: what must be done, who answers for it, when it is due, what happened and what proves it. It serves a person's own list, a team's queue, work requested across an organisation and work raised by another artefact.

## 1. Purpose and ownership

### Problems, users and outcomes

Work tracked in messages and private lists has no clear owner, loses its history, cannot show whether "done" was ever checked and leaks between teams. Task gives each piece of work one accountable party, an explicit lifecycle, qualified completion and an attributable history, inside a strict ownership scope.

| User or consumer | Outcome |
|---|---|
| Individual | Capture, plan, repeat and finish personal work |
| Worker and team | Take work from a queue, see what is ready, blocked or overdue, and record progress and effort |
| Requester | Ask another team for work and follow its outcome without seeing that team's other work |
| Manager and verifier | Assign, rebalance and independently check work |
| Source artefact (Project, Process, Workflow or domain) | Request work idempotently and read a qualified outcome |
| Administrator and operator | Set scope policy, templates and retention; recover held or failed processing |

Task is complete and useful without Project, Process, Workflow, Scheduler, any external provider or a GUI.

| Ref | Requirement |
|---|---|
| TASK-01 | Durable, accountable work that operates independently of any originating domain |
| TASK-02, 02A | Completion states exactly what it rests on; verification is independent where required |
| TASK-03, 03A, 03B | Versioned lifecycle; one accountable party with optional contributors; withdrawal never erases evidence |
| TASK-04, 04A | Trusted identity, access and persistence are essential; the native record is authoritative and external systems optional |
| TASK-05, 06 | Bounded public ports and source-owned events; separate diagnostics, evidence, errors and reports |
| TASK-07, 08 | Optional GUI; a source or provider outage never produces invented authority or outcomes |
| TASK-09–14 | Attachments, subtasks, time, dependencies, resource needs and task history (§2) |
| TASK-15 | Templates and recurring work |
| TASK-16 | Personal reminders, following, saved views and bounded bulk change |
| TASK-17 | Requests between teams and portable import and export |
| TASK-18 | Safe operation for many accounts, tenants, organisations, groups and concurrent users in one installation, through every membership and account change |

### Boundary

Task owns task records and their lifecycle, assignment offers and acceptance, participants, subtask and dependency structure, planned and actual task dates, task effort, checklists, progress, blockers, completion assertions, verification results, evidence associations, resource needs, templates, recurrence rules, personal task reminders and saved views, and the history, events and outbox for all of these.

| Responsibility outside the artefact | Owner |
|---|---|
| Accounts, people, tenants, groups, memberships, sign-in and sessions | IAM suite |
| Permissions, roles, grants, sharing and access decisions | Authorisation |
| Display names and personal attributes | Profile |
| Organisational policy and routed approvals | Policy and Workflow |
| Business processes and stages; project plans and milestone acceptance | Process; Project |
| Background jobs and timed dispatch | Scheduler |
| Actual worked time, attendance and pay | [Time & Attendance](../time-attendance/capability-record.md) and Payroll |
| Availability, booking, stock, assets, purchasing and money | Booking, Inventory, Asset, Order, Accounting and their owners |
| File bytes, safety scanning and published documents | Storage, Content Security and Publisher |
| Discussion threads, message delivery, search indexes and derived reports | Comments Engine, Notifications, Search and Reporting |
| Lightweight checklists and collections | [Todo](../../compositions/todo/compositions-record.md) |
| Routes, navigation, branding and provider selection | Host |

A completed or verified task is evidence, not a Project milestone acceptance, [Workflow](../workflow/capability-record.md) decision, Process stage, attendance record or financial transaction. ADR-0012 scheduled `tasks` are not Task records. Consumers use only the public interfaces in §3; no consumer reads Task storage, and the host implements no Task rules.

## 2. Functional design and lifecycle

### 2.1 Scope, ownership and isolation

Every task, template, series, view and receipt belongs to one installation and exactly one scope:

| Scope | Owned by | Access baseline |
|---|---|---|
| Personal | A person's permanent personal group | That person only; it cannot be shared, delegated or administered by anyone else |
| Group | One group in one tenant: organisation, department, team or club | A current IAM decision for that group |
| Tenant-wide | The group named by `task.tenantWorkGroup` | As a group scope. Unset means no tenant-wide work; changing it moves no task |
| Installation | Platform operations (Domain 2) | Explicit installation assignments only; never tenant roles |

There is no public, anonymous, guest-link or accountless access. Publishing task information is a separate owner's act on an authorised, redacted export. Infrastructure (Domain 1) and emergency accounts receive no Task access.

- **Ownership.** The owning scope controls the task. Creator and requester are provenance, not owners. The accountable party is one person or the owning group's queue. Service identities act only as registered sources or operators; they are never accountable, contributors or verifiers. Task's own timed work acts on personal tasks only to carry out the owner's settings and lawful instructions.
- **Context.** Trusted caller resolution supplies installation, authority domain, principal and active tenant. A requested scope only selects among scopes the caller may use and is verified; nothing is taken from hostnames, headers or bodies. Missing, ambiguous or unauthorised context refuses. Personal work needs no tenant.
- **Isolation.** No query, count, suggestion, graph, export or event combines tenants. "My work" may show the active tenant beside the caller's personal tasks as separately authorised reads, labelled and counted apart. The only cross-tenant route is a time-limited support grant under Authorisation's exceptional cross-tenant rules; it acts wholly in the target tenant and each use is audited. Tenant parentage, group ancestry, ownership of a tenant or payment confer nothing; a group-and-descendants assignment applies only because Authorisation explicitly grants it.
- **No side channels.** Task numbers, command and request keys, cursors, quotas, projections, health figures and errors are bound to their context. A command ID reused in another context never returns the other context's receipt. Installation health shows totals without tenant, group or personal labels.
- **Links.** Parent, child and dependency links stay within one tenant, one person's personal scope or the installation scope. Creating a link authorises both ends; it confers no access, and a later viewer of one end learns only whether a prerequisite is satisfied.
- **Visibility** is `scope` or `restricted`. A restricted task also requires the caller to be its creator, requester, accountable person, offeree, contributor, verifier or watcher, to hold a grant naming that task, or to hold `task.restricted:view`. A named verifier group's members count as verifiers. The creator of a request is its requester only: asking a team gives request status, never the creator's rights. Relations only narrow an IAM permit.
- **Eligibility.** A person may be made accountable, contributor, verifier or watcher only if Authorisation confirms they qualify to view and, where relevant, perform or verify. Otherwise the action is refused. Task never grants access.
- **Moving.** `moveTask` transfers a task and its same-scope descendants between groups of one tenant, or from the caller's personal scope into a group after confirmation that content and history become the group's. It needs authority at both ends (for one's own personal task, `task.tasks:create` at the target suffices) and must break no link rule. The queue and number become the target's (earlier numbers stay in history), participants must still qualify, offers are withdrawn and grants tied to the old group lapse. Group-to-personal and cross-tenant moves are refused; export and import create a new, unlinked record.

#### Sharing and resource facts

Group tasks are shared through Authorisation's grants on the resource type `task.task`; Task's screens open the IAM sharing component. A grant covers one task with its checklist, attachments, effort and history, never its parent, subtasks or linked tasks, and ends by IAM's expiry and revocation rules, on a move or on disposal. Recipients without access to the group find shared tasks under "Shared with me". A participant relation gives nothing once IAM stops permitting that person.

`describeTaskResource` gives Authorisation and the host the trusted resource descriptor: type, ID, installation, tenant and owning group or personal group, creator, revision, visibility, state and, for the subject being decided, its relations and whether it has worked on the current cycle. It discloses no task content and is bound as a host port, so Authorisation does not depend on Task.

### 2.2 Lifecycle

| State | Meaning | Leaves by |
|---|---|---|
| draft | Being prepared; visible only to its creator and holders of `task.tasks:manage` | publish → open; delete; cancel |
| open | Ready to be worked | start → inProgress; blocker → blocked; assert; cancel |
| inProgress | Being worked | blocker → blocked; assert; cancel |
| blocked | At least one unresolved blocker | last blocker resolved → former state; cancel |
| awaitingVerification | Completion asserted, not yet verified | accept → completed; reject → inProgress; withdraw → former state; cancel |
| completed | Finished, with a stated qualification | reopen → open; archive |
| cancelled | Will not be done | reopen → open; archive |
| archived | Read-only history | unarchive → former state |

Completion **qualification** is `none`, `asserted` (awaiting verification), `selfCertified` or `verified`. It is shown wherever completion is shown.

Publishing requires a title and an accountable party, as does reopening. A new task's accountable party defaults to the creator in a personal scope and to the queue otherwise. Reopening needs a reason, starts a new **work cycle**, clears qualification, actual finish and required checklist ticks, and preserves earlier cycles.

Readiness is derived separately from state: `ready`, `waiting` (an unmet blocking prerequisite) or `unknown` (a prerequisite cannot be established). Overdue is also derived, never stored as a state.

### 2.3 Functions

All commands validate input, current access, expected revision and command identity, and write the change, history entry, receipt and events atomically.

| Function | Rules and invariants | Result |
|---|---|---|
| Create and edit | Title, instructions, priority, labels, visibility, dates, verification and evidence requirements, references. Creating from a template copies values; later template edits do not alter tasks. | New revision |
| Assign | `assignTask` names an eligible person or the queue. Assigning yourself takes effect at once. For another person it creates an offer when acceptance is required, otherwise takes effect at once. Policy may require a named, accepted person before work starts. While an offer is pending, the previous accountable party remains accountable. One offer at a time. | Assigned or offered |
| Respond to offer | Only the offeree may accept or decline; eligibility is rechecked on acceptance. Declined, withdrawn or expired offers change nothing else and notify the offerer. | Offer closed |
| Claim and release | An eligible person claims a queued task; concurrent claims have one winner. The accountable person releases it back to the queue with a reason. | Assigned or conflict |
| Participants | Up to 50 contributors, who may work on the task but do not answer for it; up to 200 watchers, who receive notices. Anyone who may view a task may follow or unfollow it. | New revision |
| Start | Requires no unmet start prerequisite. Records actual start. Waiting or unknown readiness is refused unless overridden. | inProgress |
| Block and unblock | A blocker has a reason, category and optional expected date. Blockers are added or resolved, never deleted. | State per §2.2 |
| Progress and checklist | Up to 100 checklist items, each required or optional, with who and when ticked. Manual progress is 0–10000 basis points with a note. A required item cannot be removed from a source-bound requirement. | New revision |
| Assert completion | By the accountable person or a contributor, or a manager on their behalf, recorded as such. Requires all completion gates (§2.4). An optional outcome note is shown to the requester, as is one given on cancellation. | completed (`selfCertified`) or awaitingVerification |
| Verify | Accept, or reject with reasons. The verifier must not have been accountable, a contributor, an effort logger or the asserter in the current cycle. Gates are rechecked on acceptance. | completed (`verified`) or inProgress |
| Cancel | Reason required. Each visible open subtask is named for cancellation or detachment; the action is refused if a chosen cancellation is beyond the caller's authority. Subtasks the caller cannot cancel or see are detached, unchanged otherwise, and flagged for their owners; the caller is told this may happen, without a count. | cancelled |
| Override | A holder of `task.tasks:override` may pass an unmet or unknown dependency, or an incomplete required subtask, with a reason. Never overrides access, verification independence, evidence safety, holds or policy. | Recorded on the task and history |

### 2.4 Completion gates and verification

Completion requires: no unresolved blocker; every required checklist item ticked; every evidence requirement met by available evidence; every required subtask completed; and every blocking finish dependency met. A task never started must also satisfy its start dependencies. A subtask is required unless marked otherwise, and a cancelled subtask does not satisfy a required one. Children never complete their parent, nor the reverse.

Verification is required when the creator, the scope default, the template or the source says so. It is unavailable for personal tasks, which only their owner can see. Independence is between accounts: Task does not guess that two Identity principals are one person. The verifier is anyone holding `task.tasks:verify`, or a named person or group that also holds it. Removing or weakening a requirement needs `task.tasks:manage` from someone who has not worked on the current cycle; a source's requirement can be changed only by that source. If no independent verifier exists, the task stays in awaitingVerification and is flagged.

### 2.5 Subtasks (TASK-10)

A task has at most one parent. Creating a subtask needs `task.tasks:create` and either a working relation to the parent or `task.tasks:manage`. Self-parenting and cycles are refused. Depth is limited by `task.maxDepth`, children to 500 and a tree to 5,000 tasks. Each subtask has its own accountability, access, state and evidence. A parent shows a qualified projection: counts of visible children by state, and progress weighted by effort estimate where every counted child has one, otherwise equally. Cancelled children are excluded; children without a known figure reduce stated coverage. Hidden children are never counted or named; the projection says it is partial.

### 2.6 Dependencies (TASK-12)

| Type | Successor rule |
|---|---|
| finish-to-start (default) | Cannot start until the predecessor has finished |
| start-to-start | Cannot start until the predecessor has started |
| finish-to-finish | Cannot finish until the predecessor has finished |
| start-to-finish | Cannot finish until the predecessor has started |

Each dependency is `blocking` or `advisory`, with a lag in elapsed minutes (negative for lead, range ±527,040). "Started" means an actual start or completion; "finished" means completed, and verified where the predecessor requires it. Cancelled, deleted, inaccessible or reopened predecessors do not satisfy a block; if a predecessor reopens after its successor has progressed, the successor keeps its history and is flagged for review. Blocking dependencies, combined with parent-waits-for-child, must be acyclic; changes to one tenant's graph are serialised. A diagnostic never names a hidden task.

An external prerequisite names a source owner, reference, required condition and version. Only a trusted observation from that owner satisfies it; otherwise readiness is `unknown`.

### 2.7 Time, effort and derived figures (TASK-11)

A task date is either a calendar date with an IANA time zone or an instant. Planned start, planned finish and due are optional; finish may not precede start. A date-only due date passes at the start of the next local day. Actual start and finish come from the commands above, not from client input, except that a holder of `task.tasks:manage` may correct them with a reason. Overdue means past due in an unfinished state.

Estimated effort is whole minutes. Work log entries record person, date, minutes (1–1440) and note; a person logs their own, a manager may log for another, and a correction supersedes rather than edits. Task effort is not worked time: exchange with Time & Attendance is by scoped reference, and discrepancies are shown, not reconciled by copying either ledger.

Progress is reported by one stated method: manual entry, required-checklist proportion, or the subtask projection. Unknown is never shown as zero. A completed task is 10000.

Timeline and critical-path views are derived planning aids using known planned durations and blocking links; they are marked incomplete when information is missing and give no Project authority.

### 2.8 Attachments and evidence (TASK-09)

A task holds up to `task.maxAttachments` items of these kinds: file, published document, HTTPS link, record reference or note; each marked as attachment, evidence or output. Task stores the association, title, attribution, source revision and digest where known, not the bytes.

A file is available only after the storage provider confirms its integrity and Content Security reports it eligible; until then, and if later withdrawn, it cannot be downloaded or satisfy a gate. Links are never fetched by Task and only satisfy a requirement that names link evidence. Removing an association retains its history. Removal or source withdrawal of evidence after completion flags the task for review and does not rewrite its qualification. A holder of `task.tasks:manage` closes any review flag with `resolveReview`, giving a reason; reopening or cancelling remains a separate decision.

### 2.9 Resource needs (TASK-13)

A need names a kind (person or skill, equipment, material, service, facility), description, quantity and unit, period, role, estimated effort or cost and optional source reference. Reported usage is separate. A need never reserves, allocates, buys or pays; it is shown as `declared` unless the resource owner has supplied a qualified confirmation. Cost figures are disclosed only to holders of `task.tasks:manage`.

### 2.10 Templates and recurrence (TASK-15)

A template belongs to a scope and holds title, instructions, checklist, priority, labels, visibility, effort estimate, requirements, relative due offset and up to 50 direct subtasks, which cannot themselves have subtasks. Instantiation creates the whole set or nothing.

`repeatTask` makes an existing task repeat in one step: atomically it saves the task's definition and direct subtasks, with checklists unticked, as a template and starts a series in the same scope, with that task as the first occurrence and its accountable party as the series default. It copies no progress, evidence, dependencies or history, and refuses a task already in a series or with deeper subtasks. A preview returns the next three dates and writes nothing.

A series combines a template with a rule in an IANA zone: daily, weekly, monthly or yearly with interval, weekdays or month day, a start date, a local time (default 00:00) and an optional end date or count; or a fixed interval after the previous occurrence completes or is cancelled. Each occurrence is created at its slot, assigned to the series default (a person or the queue) and due at its occurrence date plus the template's offset. Changing a series or template affects only later occurrences. Ending or retiring is final; a paused series resumes from its next future slot. A month day beyond a month's end uses its last day; Clock resolves skipped and repeated local times. Each scheduled occurrence has one identity and creates at most one task. After an outage, a series creates only the latest missed occurrence, or all up to 12 when set to `all`, and records what it skipped. A series pauses if its template is retired, its owning scope closes, its default person no longer qualifies (that occurrence goes to the queue and the series owner is told) or its owner no longer qualifies to create those tasks. The maintenance workload creates occurrences only after rechecking the series owner's current qualification.

### 2.11 Requests between teams and sources (TASK-17)

- **Person to team:** `listRequestTargets` names the groups that accept requests and in which the caller may ask; no other group facts are disclosed. Where a group in the active tenant accepts requests, a permitted person submits one into its queue. The requester receives only request status (state, qualification, due date and the team's outcome note) unless IAM permits fuller access, and may withdraw the request before work starts. `listRequests` returns the caller's own requests, even where they cannot view the team's tasks.
- **Artefact to Task:** a trusted source workload calls `requestWork` for a group or installation scope, never a personal one, with its owner identity, subject reference and revision, request key and requirements. The same key returns the same task; different content under it is refused. The source may update or withdraw unfinished work and read a qualified outcome, only for its own requests.
- **Withdrawal:** unfinished work is cancelled as `withdrawn`; completed work keeps its record and gains a withdrawal disposition.
- A source outage does not stop work. Outcomes already recorded remain; anything requiring the source is pending or unknown. A source reference typed by a user is an informational link and carries no authority.

### 2.12 Reminders, views and bulk change (TASK-16)

Each user may set up to five reminders on a task they can view; reminders and saved views are private to their author and scope. A view saves a name, filters, sort, columns and layout (up to 50 per scope), and grants nothing. Bulk change applies assignment, priority, due date, labels, publish, cancel or archive to up to 100 named tasks; each is authorised and committed separately and reports its own result.

Due reminders go to the accountable person and watchers at the configured offsets before due and then at the overdue interval until the task leaves an unfinished state or ten notices have been sent. Every notice is rechecked against the current task and the recipient's access immediately before sending, and carries only the reference, title (generic for restricted tasks), due date and link. Delivery changes no task state.

Notices also tell the affected person of an offer, its outcome, an assignment or release, a verification awaiting them, a rejection, a new blocker, a source withdrawal, a review flag and, for requesters, a status change. The actor is not notified of their own action.

Task contributes these notice definitions for authorised publication in Notifications: `task.notice.offer`, `offerClosed`, `assignment`, `due`, `verification`, `rejected`, `blocked`, `withdrawn`, `review`, `requestStatus` and `seriesAttention`. Parameters are reference, title, due date and link only. The idempotency key combines definition, task or series, revision or occurrence, and recipient. All respect recipient preferences; none claims a mandatory exception. Notices use the owning group's tenant (for a personal task, the personal group's, addressed to its owner alone).

### 2.13 Deletion, archive, retention and access changes

- Drafts may be deleted by their creator or a manager. Personal tasks may be permanently deleted by their owner when not held or source-bound. Other tasks are cancelled or archived, not deleted, and disposed only under retention.
- Completed and cancelled tasks archive automatically after `task.autoArchiveDays`; archived tasks become eligible for disposal after `task.retentionDays`, and abandoned drafts after `task.draftRetentionDays`. Holds and qualified instructions prevail.
- Disposal removes content, attachment associations and history, and keeps a minimal tombstone (ID, scope, dates, reason). It asks the file provider to delete Task-held files that nothing else cites, and reports confirmed, pending and held items.

IAM remains the authority for standing: access stops through its decisions whether or not Task has processed a change. The host delivers Identity's committed changes to `applyAccessLifecycle`, and reconciliation at least daily recovers missed or reordered ones by rechecking current standing. Task applies only newer source revisions.

| Change | Effect on Task |
|---|---|
| Membership or account paused or suspended | No notices or new assignments through it. Open work stays assigned, flagged for managers to reassign; the person is shown as "Unavailable person" except to those managing that work. Resuming clears the flag |
| Membership ended | If the person no longer qualifies: open tasks return to the queue, offers expire, their reminders, saved views and series in that scope are removed or paused, and affected verifications are flagged |
| Account closure requested | As paused; nothing is disposed while closure can be cancelled |
| Account closed or erased | As ended in every scope; personal tasks are disposed and retained organisational references pseudonymised as qualified instructions require |
| Accounts consolidated | On the instruction, personal tasks move to the surviving person's personal scope. The retired account's assignments return to their queues; history is not rewritten and no access is combined |
| Group or tenant restricted, archived or closing | The scope is read-only apart from export and recovery; timed creation, offers and reminders stop. Restoration resumes them without backfilling notices |
| Group or tenant closed | Under the closure instruction, work to be kept is moved or exported first, then the rest disposed. Task returns an inventory and disposition receipt, which Identity needs before deletion |
| Group reparented or renamed; home tenant changed | No ownership change. Personal data moves region only through a coordinated migration; otherwise it is held |

Display of a departed person's name follows Profile's disclosure and the group's attribution rule. Task stores only opaque references.

### 2.14 Consistency, concurrency and recovery

Import, export and bulk change run as **operations**: `accepted` → `running` → `completed`, `completedWithIssues`, `cancelled` or `failed`. Cancelling stops items not yet committed and never reverses committed ones. Each item is committed once from a checkpoint, under the initiating caller's current authority; losing that authority fails the remaining items. A bulk change of up to 100 items may return its final result directly.

Changes to a task's definition, state, assignment or structure require its expected revision; a stale revision changes nothing. So that people working together do not collide, checklist ticks and blocker resolution instead require that item's revision, and adding effort, blockers, attachments, usage, watchers and reminders requires none; each still advances the task revision and rechecks state. Commands on one task, and on one tenant's or person's link graph, commit in turn. A command ID repeated with the same content returns the original receipt; with different content it conflicts. A lost response is `uncertain` until `getCommand` answers; it is never proof of failure. No transaction spans an external call. Files, policy evidence and audit custody are obtained before the effect or recorded as obligations, and access and revision are rechecked at commitment.

Timed work is durable, claimed with leases, idempotent and resumable. Each occurrence has a stable identity; overlapping runs do not duplicate effects; missed reminders collapse to one current notice. Failures back off from 5 seconds to 15 minutes; after 24 hours they are surfaced to an operator, who can retry them with `retryOperation`, and remain recorded. Scheduler may dispatch this work; without it an operator or host runner calls `runMaintenance`. Access, overdue and expiry are always evaluated at use and never wait for a job.

| Handler | Runs at least | Effect of one run |
|---|---|---|
| `task.offers.expire` | Every 5 minutes | Close expired offers |
| `task.reminders.dispatch` | Every minute | Submit due notices |
| `task.series.generate` | Every minute | Create due occurrences |
| `task.operations.run` | On acceptance, then every minute | Progress imports, exports and bulk changes |
| `task.outbox.relay` | Every minute | Publish pending events and evidence |
| `task.lifecycle.apply` | Daily | Archive, dispose and reconcile membership, files and sources |

Each run processes at most 500 items per scope, takes scopes in turn, holds a renewable 60-second lease and stops after 5 minutes at a checkpoint. All handlers are safe to replay and may be cancelled between items. These declarations are what Task registers with Scheduler.

After restore, reapply erasures, holds and current access, reconcile receipts, outbox, series occurrences and file references, and hold affected writes until done. Target recovery within four hours with at most 15 minutes of data loss, subject to the host's backup policy.

### 2.15 Performance and capacity

| Concern | Requirement |
|---|---|
| Reference workload | 4 vCPU, 16 GiB host with separate database; 1,000,000 tasks and 10,000,000 history entries per tenant; 500 concurrent users; 100 reads and 20 writes a second |
| Latency (p95, excluding external providers) | List or detail 500 ms; command 750 ms; 5,000-task tree or 500-node graph 2 s; interactive screen within 2 s on a typical desktop connection |
| Limits | Request 1 MiB; page 1–200 (default 50); bulk 100; import 10,000 rows or 10 MiB; export 100,000 rows; 500 direct dependencies per task; graph response 500 nodes; blocking-cycle check 50,000 edges |
| Quotas | `task.maxOpenTasks` per tenant or personal scope; 500 templates and 500 series per scope; each caller 600 reads and 120 writes a minute, each source workload 1,200 writes, each bulk or import item counting once; 2 running imports or exports per caller and 5 per tenant |
| Fairness and timeouts | Rate, concurrency and background quotas per caller, workload and tenant; timed work rotates between tenants; background work cannot exhaust interactive capacity; a required provider call fails closed after 5 seconds, a file transfer excepted |
| At a limit | Refuse before any change with `task.limit.exceeded` and safe retry advice; never truncate authoritative results silently |

List pages decide items in batches of 100; the host sizes Authorisation's decision capacity for this workload. Scale by adding stateless instances and workers over shared storage. No cross-request cache of decisions or task content is used or required; request-scoped reuse only. Offline editing is not supported.

### 2.16 Logical information model

Task owns the logical schema `task` in host-supplied PostgreSQL-compatible storage, with its migrations. No published database read interface and no cross-owner joins or foreign keys. Every record carries installation, scope (with tenant and owning group, or personal group), UUID, revision, created and updated instants, actor reference and correlation. IAM and source identifiers are opaque. Text is plain, without active content.

**Task** — authoritative; confidential, may contain personal data.

| Field | Type | Required | Meaning and constraints |
|---|---|---|---|
| number | integer | yes | Unique, never reused, per scope; human reference |
| title; instructions | text | title yes | 1–200; 0–20,000 characters |
| state; priorState | enum | state yes | §2.2; prior while blocked, awaiting or archived |
| qualification; cycle | enum; integer | yes | §2.2; cycle starts at 1 |
| visibility | scope or restricted | yes | Default `scope` |
| priority | low, normal, high, urgent | yes | Default normal |
| labels | text set | no | 20 of 1–48 characters |
| accountable | person ref or queue | from publish | Exactly one |
| verification | required flag; any, person or group | yes | §2.4; records who imposed it |
| plannedStart, plannedFinish, due | TaskDate | no | §2.7 |
| actualStart, actualFinish | instant | no | §2.7 |
| estimateMinutes | integer | no | 0–5,256,000 |
| manualProgress | basis points and note | no | §2.7 |
| parentId; requiredForParent | UUID; boolean | no; default true | §2.5 |
| creatorRef, requesterRef | actor refs | creator yes | Provenance |
| outcomeNote | text | no | 0–2,000; the only work text a requester sees |
| source | SourceBinding | no | Set only by a trusted source |
| references | source-typed links | no | 20; informational |
| disposition | withdrawn, review required, awaiting reassignment, held | no | Reasoned flags |

| Model | Key fields | Cardinality and integrity |
|---|---|---|
| SourceBinding | owner, subject type and ID, revision, request key, imposed requirements | At most one per task; unique owner, scope and request key |
| Participant | principal or group, role contributor, watcher or verifier | Unique per task and role |
| Offer | offeree, offerer, expiry, status pending, accepted, declined, withdrawn, expired | One pending per task |
| ChecklistItem | text 1–500, order, required, done by and at, revision | 100 per task |
| Blocker | category, reason, expected date, resolved by and at, revision | Append and resolve |
| Dependency | successor, predecessor task or external prerequisite, type, strength, lag | No duplicate or self link |
| EvidenceRequirement | description, permitted kinds, minimum 1–20 | 20 per task |
| Attachment | kind, purpose, title, provider or source ref, revision, digest, size, media type, status pending, available, rejected, unavailable, withdrawn, requirement ref | §2.8 |
| Assertion | cycle, asserter, on-behalf-of, note, instant, outcome, verifier, reasons, override refs | Immutable; one open per task |
| WorkLog | person, local date, minutes, note, supersedes | Append only |
| ResourceNeed | kind, description 1–500, quantity (positive decimal, 3 places) and unit 1–32, period, role, estimated minutes or cost (decimal with ISO 4217 currency), source ref, confirmation and asOf | 100 per task |
| Usage | need, quantity, date, recorder, note, supersedes | Append only |
| Template | name 1–100, task definition (limits as Task), due offset 0–5,256,000 minutes, up to 50 subtask definitions, state active or retired | Versioned; retired templates create nothing |
| Series | template and revision, rule (§2.10; interval 1–999), zone, start date, local time, end date or count 1–10,000, catch-up latest or all, default assignee, owner, state active, paused (with reason) or ended, next slot | One template; unique series and slot |
| Occurrence | series, slot, task, outcome created or skipped, reason | Unique per series and slot; kept with the series |
| Reminder | author, task, instant or offset 0–525,600 minutes before due | Up to 5 per author and task; offsets follow a changed due date |
| SavedView | author, scope, name 1–100, filters, sort, columns, layout | Private to author |
| HistoryEntry | task, sequence, action, actor, service, assurance, effective and recorded instants, changed values, reason, source and policy revisions, evidence refs | Immutable in meaning; correction is a new entry (TASK-14) |
| Operation; CommandReceipt | kind (import, export, bulk or held work), command ID, caller, scope, input digest, state (§2.14), checkpoint, per-item results, expiry (operations 7 days; receipts 90 days) | Unique per caller and command ID |
| Outbox; Obligation; Checkpoint | event, delivery or evidence state, attempts, next attempt, position | Transactional with the source change |

Readiness, overdue, projections, counts and graph layout are derived. Names, membership, permissions, resource availability, file safety and source facts are external and never become Task's authority.

## 3. Public interfaces

### 3.1 Common semantics

Operations are typed, asynchronous server operations under ADR-0012's caller and access shapes and the [Information architecture](../../architecture/information.md). Trusted caller context never comes from request bodies. Inputs are validated strictly; unknown fields are refused. Commands carry `commandId`, plus the task or item revision that §2.14 requires, and return a **Receipt**: command ID, outcome `committed`, `unchanged`, `refused`, `pending` or `uncertain`, resource reference and revision when known, safe error and correlation ID. `pending` means accepted but not yet effective.

Queries return authorised projections with `asOf`, coverage and an opaque cursor bound to caller, scope, filters and sort, expiring after 15 minutes. Each page is reauthorised. Candidates are restricted to authorised scopes and relations before selection, sorting and counting. Unauthorised and absent resources are indistinguishable.

A **task summary**, returned by every list, carries number, title, state, qualification, readiness, overdue, due, accountable reference and whether that person is unavailable, scope and its condition (active or read-only), restriction, shared-with-caller, priority, dispositions, checklist and subtask counts, parent reference where visible, revision and the caller's permitted actions. Detail adds the same facts for every section. Permitted actions guide presentation only.

Every query and command is bound to the resolved context of §2.1. List filters: scope, state, qualification, readiness, overdue, priority, labels, accountable (me, queue, person), my relation, due and planned ranges, updated since, parent, source owner and reference, series, visibility, disposition, linked reference, parent (including none), exact number. Sorts: due, priority, updated, created, number, title; ties by ID and unknown dates last. Free-text search is Search's (§5).

### 3.2 Operations and HTTP mapping

HTTP base is `/api/task/v1`; T is `/tasks/{id}`. Permission names omit the `task.` prefix. A dash means server-only. "Relation" means the permission applies to a caller holding the stated relation. Every command on an existing task also requires view access to it, except for requests, source and server-only operations or where noted.

| Typed operation | HTTP method and path | Permission | Input → Output |
|---|---|---|---|
| listTasks | GET /tasks | tasks:view | Scope, filters, sort, cursor → summary page |
| listMyWork | GET /me/work | tasks:view | Bucket (assigned, offered, contributing, verifying, following, requested, shared), filters → page, each assigned item with its due group (overdue, today, this week, later, none) in the viewer's zone |
| getTask | GET T | tasks:view | ID → detail, readiness, gates, permitted actions |
| getTaskSummaries | POST /tasks/lookup | tasks:view | Up to 100 IDs → visible summaries; others omitted as unavailable |
| getTaskTree | GET T/tree | tasks:view | Depth, cursor → visible tree and projection |
| getDependencyGraph | GET T/dependencies | tasks:view | Direction, depth → bounded visible graph |
| listHistory | GET T/history | tasks:view | Cycle, type, cursor → history page |
| createTask | POST /tasks | tasks:create; subtasks per §2.5 | Scope, definition (including checklist and evidence requirements), draft flag, optional parent → Receipt |
| publishTask | POST T/publish | tasks:edit | → Receipt |
| updateTask | PATCH T | tasks:edit; verification weakening or actual-date correction tasks:manage | Changed definition fields → Receipt |
| deleteTask | DELETE T | tasks:manage, or relation creator for own draft or personal task | Confirmation → Receipt |
| moveTask | POST T/move | tasks:manage at both scopes | Target scope, confirmation → Receipt |
| assignTask | PUT T/assignment | tasks:assign | Person or queue, offer expiry → Receipt |
| respondToOffer | POST T/offer/response | work:perform, relation offeree | Accept or decline, reason → Receipt |
| withdrawOffer | DELETE T/offer | tasks:assign | → Receipt |
| claimTask | POST T/claim | queue:claim | → Receipt |
| releaseTask | POST T/release | work:perform, relation accountable | Reason → Receipt |
| setContributors | PUT T/contributors | tasks:assign | People → Receipt |
| setWatch | PUT T/watchers/{principalRef} | tasks:view for self; tasks:assign for others | Follow flag → Receipt |
| startTask | POST T/start | work:perform, relation accountable or contributor | Optional override → Receipt |
| addBlocker; resolveBlocker | POST T/blockers; POST T/blockers/{blockerId}/resolve | work:perform by relation, or tasks:manage | Blocker, or resolution and item revision → Receipt |
| recordProgress | PUT T/progress | work:perform by relation | Basis points, note → Receipt |
| setChecklist; setChecklistItem | PUT T/checklist; PATCH T/checklist/{itemId} | tasks:edit; work:perform by relation | Items, or tick and item revision → Receipt |
| logEffort | POST T/effort | work:perform by relation; tasks:manage for others | Entry, optional superseded ID → Receipt |
| assertCompletion | POST T/completion | work:perform by relation, or tasks:manage | Note, optional override → Receipt |
| withdrawAssertion | DELETE T/completion | work:perform, relation asserter | Reason → Receipt |
| verifyTask | POST T/verification | tasks:verify | Accept or reject, reasons → Receipt |
| cancelTask | POST T/cancel | tasks:manage, or relation creator of a personal task | Reason, outcome note, subtask choices → Receipt |
| reopenTask; archiveTask; unarchiveTask | POST T/reopen; T/archive; T/unarchive | tasks:manage | Reason → Receipt |
| setParent | PUT T/parent | tasks:manage at both | Parent or none, required flag → Receipt |
| addDependency; removeDependency | POST T/dependencies; DELETE T/dependencies/{dependencyId} | tasks:manage on successor; tasks:view on predecessor | Definition → Receipt |
| beginUpload; addAttachment | POST T/uploads; POST T/attachments | tasks:edit, or work:perform by relation | Declared file → upload handle; kind and reference → Receipt |
| getAttachmentContent | GET T/attachments/{attachmentId}/content | tasks:view | → Short-lived authorised delivery |
| removeAttachment | DELETE T/attachments/{attachmentId} | tasks:edit, or relation attacher | Reason → Receipt |
| setResourceNeeds; recordUsage | PUT T/resources; POST T/resources/usage | tasks:edit; work:perform by relation | Needs or usage → Receipt |
| setReminders | PUT T/reminders | tasks:view, own | Instants or offsets → Receipt |
| bulkChange | POST /tasks/bulk | Per action above | Change and up to 100 ID/revision pairs → per-item Receipts |
| listViews; saveView; deleteView | GET /views; PUT and DELETE /views/{id} | tasks:view, own | View definition → page or Receipt |
| listRequestTargets | GET /request-targets | tasks:request | Name filter, cursor → group references and display names supplied by IAM |
| listRequests | GET /requests | tasks:request, relation requester | State, cursor → own request statuses |
| resolveReview | POST T/review | tasks:manage | Reason → Receipt |
| listTemplates; saveTemplate; retireTemplate | GET /templates; PUT /templates/{id}; POST /templates/{id}/retire | tasks:view; templates:manage | Scope, template → page or Receipt |
| instantiateTemplate | POST /templates/{id}/instances | tasks:create | Scope, dates, overrides → Receipt with task tree |
| listSeries; saveSeries; setSeriesState | GET /series; PUT /series/{id}; POST /series/{id}/state | tasks:view; templates:manage | Rule, preview flag, state → page with next three dates and skipped occurrences; next dates or Receipt |
| repeatTask | POST T/repeat | templates:manage and tasks:create | Rule, preview flag → next dates; Series and Receipt |
| createRequest | POST /requests | tasks:request on target; no view needed | Group, title, instructions, due → Receipt |
| getRequestStatus | GET /requests/{id} | tasks:request, relation requester | → minimal request status |
| withdrawRequest | POST /requests/{id}/withdraw | tasks:request, relation requester | Reason → Receipt |
| previewImport; commitImport | POST /imports/preview; POST /imports | data:import and tasks:create | Format, scope, mapping, content → Operation with paged findings and digest; previewed digest → Operation |
| requestExport; getExport | POST /exports; GET /exports/{id}/content | data:export | Scope, filters, format → Operation; authorised download |
| getCommand | GET /commands/{commandId} | Own command | → current Receipt |
| getOperation; cancelOperation | GET /operations/{id}; POST /operations/{id}/cancel | Own operation; operations:view reads counts only; operations:reconcile to cancel another's | → progress and, for the owner, per-item results |
| getSummary | GET /summary | tasks:view | Scope, period, source or linked reference → counts, including by state, due group and bucket, with coverage, and the caller's effective presentation settings |
| getReportSource | GET /report-source | report:view | Scope, period, group, filters → source rows and measures |
| listOperations | GET /operations | Own operations; others' held work needs operations:view | Kind, state, cursor → page; held work shows ID, kind, age and safe reason only |
| retryOperation | POST /operations/{id}/retry | operations:reconcile | Held operation → Receipt; rechecks authority and state |
| getHealth | GET /health | operations:view | → readiness, backlog ages, held work counts |
| requestWork; updateWorkRequest; withdrawWork | — | source:request | Source request → Receipt with task reference |
| getWorkOutcome | — | source:request, own source | Task or request key → state, qualification, cycle, progress, dates, permitted evidence refs, revision, asOf |
| ingestObservation | — | source:ingest | Prerequisite, resource, file or external-task observation → Receipt |
| describeTaskResource | — | Registered Authorisation or host port | Task ID, subject → resource descriptor (§2.1) or unavailable |
| applyAccessLifecycle | — | source:ingest | Identity change with source revision → Receipt (§2.13) |
| applyDisposition | — | data:dispose, or a registered instruction producer | Qualified privacy, legal or IAM instruction: inventory, subject access, export, restrict, erase, hold, release, consolidation or closure → Receipt with per-item disposition |
| runMaintenance; reconcile; relayOutbox | — | operations:reconcile | Bounded scope and checkpoint → counts and receipts |
| composeTask | — | Trusted host startup | Ports, resources, selected contributions → service, readiness, lifecycle |

HTTP uses JSON; `Idempotency-Key` equals `commandId` and `If-Match` carries the expected revision where one is required. Status is 200 or 201 for results, 202 for pending or uncertain, 400 invalid, 401 unauthenticated, 403 or 404 per disclosure, 409 conflict, 413, 422 rule violation, 429, 500 and 503. The Receipt, not the status code, states certainty. GET changes nothing. Every transport and direct call applies the same rules. Server-only operations have no route.

### 3.3 Exchange and portability

- **Export:** versioned Task JSON (tasks, structure, checklist, dates, history if permitted, attachment metadata), CSV with formula injection neutralised, and iCalendar `VTODO`. Redacted and omitted fields are stated; files are not embedded. Downloads are reauthorised and expire after 24 hours.
- **Import:** Task JSON, CSV with declared column mapping, and `VTODO`. Preview validates everything and lists unsupported or lossy fields. Commit creates new drafts or open tasks in one target scope, idempotently by source identity within it; it never imports access, verification, completion qualification or history as fact (these are kept as labelled provenance). Invalid rows are rejected individually and reported.
- **iCalendar profile:** [RFC 5545](../../../RESOURCES.md#ietf-rfc-5545) `VTODO` with relationships from [RFC 9253](../../../RESOURCES.md#rfc-9253) and applicable [RFC 10051](../../../RESOURCES.md#rfc-10051) task extensions. Unmapped properties are reported, not silently lost.
- **Synchronisation:** optional through Integrations, with explicit mapping, field direction, cursor, external revision and conflicts. The native task remains authoritative; external-primary operation is not supported. Integrations owns mappings, external identifiers, checkpoints and reconciliation items. A bound synchronisation workload reports values with `ingestObservation`; Task applies a mapped inbound field as an ordinary update under the configuring user's current authority, only if the task is unchanged since the last synchronised revision. Otherwise it refuses with `task.source.conflict`, and the item remains in Integrations for a person to resolve.

### 3.4 Events

Committed changes publish through Task's outbox: `TaskCreated`, `TaskPublished`, `TaskUpdated`, `TaskAssigned`, `TaskOffered`, `TaskOfferClosed`, `TaskReleased`, `TaskStarted`, `TaskProgressed`, `TaskBlocked`, `TaskUnblocked`, `TaskReportedComplete`, `TaskVerified`, `TaskRejected`, `TaskCompleted`, `TaskCancelled`, `TaskWithdrawn`, `TaskReopened`, `TaskArchived`, `TaskRestored`, `TaskMoved`, `TaskStructureChanged`, `TaskAttachmentChanged`, `TaskResourcesChanged`, `TaskReviewRequired`, `TaskReviewResolved` and `TaskDisposed`.

Each carries event ID, type and version, installation and scope, task ID, revision, instant, correlation and causation, and changed-field classes: no titles, text, names or file details. `TaskCompleted` states the qualification. Delivery is at least once and may be reordered; order is by task revision. Consumers deduplicate, then reread through authorised queries. `relayOutbox` supports replay from a position within retention; a gap is recovered by snapshot queries. Each consumer is a service identity subscribed only to authorised scopes. A move sends `TaskMoved` to each side with only that side's scope. Task ignores events it caused.

### 3.5 Errors

Task supplies Error Normalisation an immutable schema-1 catalogue: source `task`, revision `1`, `inputCode` equal to `code`, the category and retry below, and message key `task.errors.<subject>.<reason>` matching the code. Only safe field, limit, retry-after and correlation parameters are disclosed; unknown or malformed failures use the library's generic view. Severity is `error` for `internal`, otherwise `warning`. A refusal has no effect.

| Code (`task.`) | Meaning | Category; retry | Outcome and action |
|---|---|---|---|
| request.invalid | Malformed input | invalid; no | Refused; correct the named field |
| caller.unknown | No trusted identity | unauthenticated; conditional | Refused; sign in |
| assurance.required | Stronger or fresher sign-in needed | forbidden; conditional | Refused; step up and resubmit |
| access.denied | Not permitted | forbidden; no | Refused; disclosed only where existence already is |
| resource.missing | Absent, concealed or expired | not_found; no | Refused |
| scope.invalid | Missing or mismatched scope, or cross-scope link | invalid; no | Refused |
| scope.readonly | Scope restricted, archived, closing or closed | conflict; conditional | Refused; disclosed only to those with access |
| request.unaccepted | Team does not accept requests | forbidden; no | Refused; choose another route |
| revision.conflict | Stale revision or lost claim | conflict; conditional | Refused; reload |
| command.conflict | Command ID reused differently | conflict; no | Refused |
| state.invalid | Transition not allowed | conflict; no | Refused |
| assignee.ineligible | Person does not qualify | conflict; conditional | Refused; arrange access or choose another |
| verification.independence | Verifier worked on this cycle | forbidden; no | Refused; another verifier |
| completion.unmet | A completion gate is open | conflict; conditional | Refused; lists visible gates |
| dependency.unmet | Prerequisite unmet or unknown | conflict; conditional | Refused; resolve or override |
| graph.invalid | Cycle, depth or contradictory link | invalid; no | Refused; correct |
| import.invalid | Unreadable file, mapping or changed preview | invalid; no | Refused; preview again |
| attachment.unavailable | File unsafe, unscanned, withdrawn or provider absent | unavailable; conditional | Refused; retry after eligibility |
| source.conflict | Source revision or request key mismatch, or source-controlled change | conflict; conditional | Refused; reconcile at source |
| policy.unmet | Required policy or approval absent or unknown | forbidden; conditional | Refused or pending |
| retention.held | Hold or retention prevents disposal | conflict; conditional | Refused |
| limit.exceeded | Structural or size bound | invalid; no | Refused; reduce |
| rate.limited | Rate or quota | throttled; conditional | Refused; retry later |
| evidence.unavailable | Required Audit custody not obtained | unavailable; conditional | Refused or pending; retry |
| provider.unavailable | Provider, storage or settings unavailable | unavailable; conditional | Refused; retry |
| operation.uncertain | Outcome unknown | unavailable; unknown | Uncertain; call `getCommand` |
| operation.failed | Unexpected failure | internal; unknown | Refused if known, else uncertain; no internal detail |

### 3.6 Audit, diagnostics and reporting

**Audit.** Task registers these version-1 event definitions (producer `task`, purpose `work accountability`, sensitivity confidential, retention class `task-accountability`, actors person or service, outcomes committed, refused or uncertain). Critical events do not take effect until Audit accepts custody; controlled events stay visibly pending and escalate after 24 hours; standard events are retried while work continues.

| Event type (`task.`) | Family; tier |
|---|---|
| lifecycle.applied (access change) | Identity governance (3); standard |
| support.accessed (cross-tenant grant) | Data access (7); controlled |
| assignment.changed; completion.asserted; verification.accepted; verification.rejected; record.cancelled; record.reopened; bulk.applied | Business decision (5); standard |
| record.moved; record.deleted; import.committed | Information lifecycle (8); standard |
| visibility.changed | Data access (7); standard |
| access.denied (significant denials only) | Privileges (2); standard |
| template.changed; series.changed | Administration (4); standard |
| verification.weakened | Administration (4); controlled |
| maintenance.intervened | Operational control (13); controlled |
| disposition.applied | Privacy (9) or legal (10); controlled |
| override.used | Business decision (5); critical |
| restricted.read (through `task.restricted:view`); export.created; export.downloaded | Data access (7); critical |
| record.disposed | Information lifecycle (8); critical |

Each event gives actor, executing service, assurance, scope, task and revision, reason code, policy and evidence references, correlation and time, without content. The change and its evidence obligation commit together. Task history is not Audit evidence.

**Diagnostics.** Task registers these with Logging (definition version 1, classification internal, purpose operations). Attributes are only enumerated operation, outcome, error code and dependency, and bounded duration, count and age; correlation travels in the envelope. There are no titles, text, names, file references or credentials.

| Code (`task.`) | Severity; category | Trigger |
|---|---|---|
| lifecycle.ready; lifecycle.stopped | info; lifecycle | Readiness or orderly stop |
| request.rejected; revision.conflicted | info; request | Validation or concurrency refusal |
| access.refused | warn; security | Authority refusal |
| capacity.limited | warn; request | Limit or quota reached |
| provider.unavailable | warn; dependency | Provider call failed |
| evidence.pending; outbox.delayed; job.held | warn; processing | Work older than its bound |
| recovery.required; operation.failed | error; processing | Reconciliation needed or unexpected failure |

Logging failure reverses nothing and is not logged recursively. Metrics cover latency, error class, queue age, pending evidence, held jobs and readiness, without tenant or personal labels.

**Reporting source:** counts by scope, state, qualification, priority and label; throughput; lead time (publish to completion) and cycle time (start to completion); overdue and on-time completion by due period; verification rejection and reopen rates; blocked time by category; estimated against logged effort; declared resource demand by kind and unit. Each result states period, time zone, asOf, coverage and omissions. Measures are per scope and permission-filtered; per-person measures require `task.report:view` for that scope; restricted tasks are excluded unless the caller may view them. Cancelled work is never counted as completed. Native `getSummary` works without Reporting.

### Composition read facet

An additive, server-only, read-only projection of listMyWork and listTasks for authorised compositions such as Office. It adds no permission, HTTP route, event, stored state or dependency, and changes no existing operation. Task publishes it from its composition and keeps all authority: the actor comes from the trusted event, never from input; tasks:view and every disclosure rule apply exactly as for the underlying operation; refused, unavailable and unknown are never returned as empty. listMyWork covers the caller's assigned work in the scope; listTasks covers the group work the caller may view.

```ts
type ReadCall<E> = { event: E; scope: { installationId: string; tenantId: string; groupId: string }
  correlationId: string; deadline: string; signal?: AbortSignal }
type ReadPage<T> =
  | { status: 'verified'; items: readonly T[]; nextCursor?: string; asOf: string; revision: string; coverage: 'complete' | 'partial' | 'unknown' }
  | { status: 'refused' | 'unavailable' | 'unknown'; code: string }
type PageInput = { cursor?: string; limit: number /* 1–100 */ }
type ReadItem = { id: string; label: string; status?: string; due?: string; permittedActions: readonly string[] }
type WorkFilter = PageInput & { status?: readonly string[]; dueFrom?: string; dueTo?: string; sort?: 'due' | 'updated' | 'title'; direction?: 'asc' | 'desc' }
interface TaskReadFacet<E> {
  listMyWork(c: ReadCall<E>, i: WorkFilter): Promise<ReadPage<ReadItem>>
  listTasks(c: ReadCall<E>, i: WorkFilter): Promise<ReadPage<ReadItem>>
}
```

## 4. Roles, permissions and data protection

### Identity and enforcement

IAM supplies the caller, tenant context, assurance, membership and decisions. Task registers its permissions with Authorisation and enforces each decision server-side for every operation, record, field, list, count, file, export, job and event. Candidates come from Authorisation's visible scopes and granted resources and each result is decided again; no decision is cached across requests. Missing, unknown or failed identity or authority refuses.

The declared resource type is `task.task`, with the typed facts of `describeTaskResource` for use in rules. No permission is public or guest-eligible. Only `task.tasks:view`, `task.tasks:edit`, `task.work:perform` and `task.tasks:verify` may be granted on a single group task, and are declared delegable and owner-delegable; no grant reaches a personal task. Permissions ending in `view`, and `task.data:export`, have view effect; the rest change.

Task defines no roles. The protected owner of a personal group holds every permission that personal work needs: view, create, edit, perform, manage, templates, import and export. Hosts and tenants assign the rest; a useful default lets members view and create in their group, claim and perform their own work, and submit requests, while managers assign, verify and manage.

| Permission | Purpose | Risk; constraints |
|---|---|---|
| task.tasks:view | Read tasks, history, trees and summaries | low |
| task.tasks:create | Create work | low |
| task.tasks:request | Submit a request to a group's queue | low; group accepts requests |
| task.tasks:edit | Change definitions and content | low |
| task.work:perform | Work on tasks related to the caller | low; relation required |
| task.queue:claim | Take queued work | low |
| task.tasks:assign | Assign and set participants | medium |
| task.tasks:verify | Independently verify | medium; independence enforced |
| task.tasks:manage | Lifecycle corrections, structure, move, costs | medium |
| task.templates:manage | Templates and series | medium; always held in one's own personal scope |
| task.tasks:override | Pass dependency or subtask gates | high; recent authentication |
| task.restricted:view | View restricted tasks without a relation | high |
| task.data:import | Import tasks | medium |
| task.data:export | Export tasks | high; recent authentication |
| task.report:view | Report source and per-person measures | medium |
| task.operations:view | Health and backlog | medium; no task content |
| task.operations:reconcile | Jobs and reconciliation | high; scoped workload or operator |
| task.data:dispose | Apply qualified disposal and restriction | critical; a person, on a verified instruction. Machine instructions use individually registered producer trust, not this permission |
| task.source:request | Source workload's own requests | medium; bound owner and scope |
| task.source:ingest | Trusted observations and lifecycle changes | medium; registered producer |

Each declaration also states its scope kinds: group (including personal) and tenant-wide group, plus installation for all except `tasks:request`. `tasks:request` is not granted per task. The rule facts are `scopeKind`, `visibility`, `state`, `sourceBound` and the caller's relation flags.

High and critical permissions require at least AAL2 (critical also phishing-resistant), no more than 15 minutes old for override, export and human disposition. Service identities cannot verify or assert completion for people, and hold no critical permission: Privacy, Legal Compliance and IAM workloads deliver instructions through a separately bound producer port that accepts only the registered source, scope and instruction kind.

Where policy integration is composed, Task supplies operation, scope, task revision and facts before assignment, completion, verification, cancel, reopen, override, move and export; required conditions and Workflow completion must be current and bound to that exact action. Unknown results refuse or hold it. Without policy integration, no organisational condition applies, and a source-bound requirement for one is refused.

Task applies no commercial entitlement of its own; a host may set `task.maxOpenTasks` to reflect one.

### Security and privacy

Principal risks are cross-tenant, cross-group or personal disclosure through IDs, numbers, receipts, cursors, lists, counts, trees, graphs, notifications or exports; authority surviving a membership change; access gained through assignment or linking; self-verification; forged source or completion claims; malicious files, links and import content; and resource exhaustion. §§2–3 give the controls. In addition: row-level containment in storage; CSRF, output encoding and content security for browser use; no server-side fetching of user URLs; rate limits; signed, short-lived, single-object file delivery; secrets held only by their owners; TLS and protected storage and backups; no custom cryptography (ADR-0020). If a required control cannot be satisfied, the operation is refused.

A tenant's data region applies to records, files, derived data and backups, and a person's home-tenant region to their personal tasks; Task refuses to store what it cannot keep there.

Task content and activity are personal data. Collect only what work needs; notices, events and logs are minimised; no location tracking, ranking of individuals or automated decisions about people. Per-person effort and performance figures need explicit permission. Instructions and notes are not a place for special-category data, and the interface says so; a host processing such data must assess it first. Access, correction, export, restriction, erasure and holds follow qualified Privacy and Legal Compliance instructions, with confirmed, held and unknown outcomes reported. UK data-protection law is the baseline; no legal conclusion is inferred. Apply [OWASP ASVS 5.0.0](../../../RESOURCES.md#owasp-asvs-500) Level 2, with applicable Level 3 controls.

History and evidence practice is informed by [ISO 15489-1](../../../RESOURCES.md#iso-15489-12016-2), and work planning by [ISO 21502](../../../RESOURCES.md#iso-215022020); neither is a certification claim or an imposed methodology.

## 5. Dependencies and composition

Apply ADR-0001, 0002, 0003, 0005, 0006, 0007, 0009, 0011, 0012, 0016, 0017, 0018, 0019, 0020 and 0022. All providers are host-bound through published contracts. No required provider depends on Task.

| Dependency | Interface | Required or optional | Use; when unavailable |
|---|---|---|---|
| iam-integration | caller-resolution, access-decision-port, rights-manifest | Required | Identity, decisions, permission declaration; refuse |
| authorisation | access-decision, access-scope-query | Required | Eligibility of named people; authorised scopes and granted resources for queries; refuse the affected operation |
| clock | current-time, temporal-validation, temporal-arithmetic, calendar-periods | Required | Time, zones, recurrence; refuse time-dependent changes, overdue shown unknown |
| uuid-generator | generate-uuid | Required | Identifiers; refuse creation |
| configuration | setting-declaration, effective-settings | Required | Settings; refuse affected changes |
| error-normalisation | normalise-error | Required | Safe errors; generic fallback |
| audit | evidence-intake | Required | Accountability; §3.6 holds and retries |
| policy; workflow | policy-evaluation; approval-outcome, procedure-requirement-evidence | Optional; workflow where policy requires approval | Binding conditions; hold the governed action |
| storage; content-security | staged-transfer, file-delivery, file-deletion; assessment-request, eligibility | Optional, both for files | File attachments; other kinds remain |
| comments-engine | comment-lifecycle, thread-query | Optional | Discussion; history and notes remain |
| notifications | notice-intake | Optional | Notices; in-app due and offer lists remain |
| scheduler | schedule-registration, execution-reconciliation | Optional | Timed dispatch; operator or host runner |
| message-queue | message-handoff | Optional | Event delivery; outbox retained |
| search | search-query | Optional | Free-text discovery; structured filters remain |
| integrations | provider-operation, synchronisation, callback-intake | Optional | External tasks; native operation continues |
| privacy; legal-compliance | disclosure-constraint, retention-coordination; qualified-constraint, hold-instruction | Optional where obligations apply | Unknown mandatory constraint holds disclosure or disposal |
| logging; observability | diagnostic-intake; signal-intake | Optional | Diagnostics and metrics; no business effect |
| ui; theme-manager | component-library; effective-theme | Required for the GUI only | Headless unaffected |
| Persistence | PostgreSQL-compatible store | Required | Records and outbox; never substitute memory or browser storage |

The store follows the infrastructure catalogue and gate DB-01: separate migration and runtime roles, row security the runtime role cannot bypass, context set per transaction so pooled connections carry nothing between requests, and proven tenant, personal and cross-owner denial. Diagnostic access has its own identity. Implementation declares the store, and trusted UTC through Clock, in `infrastructure-requirements.json`; file bytes are Storage's resources. In the Docker Desktop environment UTC-01 (Infrastructure) and APP-02–04 (host composition) also apply, and file gates remain with Storage. Other environments are not yet catalogued, so no readiness is claimed for them.

Contributions that create no runtime dependency: discovery projections to Search (number, title, labels, permitted text, scope, access constraints, revision and withdrawals; restricted tasks carry their restrictions and hits are reauthorised); report source to Reporting; help and messages to Help. Project, [Process](../process/capability-record.md), Logistics, Office, Organisation Console and Todo consume Task; Task never calls them. Todo may promote a native item with `createTask` using an idempotent command and reads links with `getTaskSummaries`; Task does not depend on Todo, and an outage never downgrades a linked task.

### Configuration

Task declares its settings to Configuration, which owns values, revisions, authorised editing and the editing interface. Organisational settings resolve group → tenant → installation → default, without inheritance from parent groups or tenants. Personal settings are separate account settings that affect only that person's tasks and reminders. Hard limits and policy prevail. No setting holds secrets. A change applies to later actions, leaving existing offers, dates and tasks as they are. Invalid or unavailable settings refuse the changes that depend on them; nothing falls back to a weaker rule.

In the table, I is installation, T tenant, G group and P personal.

| Setting | Type / default | Scopes; constraints |
|---|---|---|
| task.tenantWorkGroup | group reference / unset | T; an active group of that tenant |
| task.defaultZone | IANA zone / UTC | I T G P; new dates without a zone |
| task.requireAcceptance | boolean / false | T G; offers rather than direct assignment |
| task.offerExpiryHours | integer / 168 | T G; 1–720 |
| task.acceptRequests | boolean / false | G |
| task.defaultVerification | none or independent / none | T G; new tasks |
| task.reminderOffsetsMinutes | list / 1440, 0 | I T G P; up to 5, each 0–43,200 before due |
| task.keyboardShortcuts | boolean / true | P; single-key shortcuts in the workspace |
| task.overdueNoticeHours | integer / 24 | I T G P; 0 disables; 1–720 |
| task.autoArchiveDays | integer / 90 | I T G P; 0 disables; up to 3650 |
| task.retentionDays | integer / 2555 | I T; 1–36500; reduction applies prospectively |
| task.draftRetentionDays | integer / 90 | I T; 1–3650 |
| task.maxDepth | integer / 10 | I T; 1–32 |
| task.maxAttachments; task.maxAttachmentBytes | 50; 26,214,400 | I T; up to 200; up to 1 GiB within provider limits |
| task.allowedMediaTypes | list / common documents and images | I T; executable content never allowed |
| task.maxOpenTasks | integer / 100,000 | I T; quota per tenant or personal scope; lowering removes nothing |

### Composition and operation

One documented composition call supplies ports, storage and selected contributions, within ADR-0012's 50-line integration budget. A framework-independent core has optional Nuxt API and presentation adapters. Task publishes its operations, events, errors, permissions, settings, timed-work descriptors, help, messages and optional components, and a root `CONTRACT.md` sufficient for independent use, with a `STORAGE-REGISTER.md`.

Startup validates settings, providers, schema version and permission registration before admitting work. Readiness is reported per operation group as ready, degraded or unavailable. Shutdown stops admission, finishes or checkpoints claimed work and releases connections. Upgrades use additive contracts and checkpointed, verified migrations; incompatible major versions are refused; events and export formats are versioned; deprecated operations remain for one major version with documented migration. Preferred libraries, subject to version and licence review, are [Zod](../../../RESOURCES.md#zod), [`pg`](../../../RESOURCES.md#node-postgres--pg) with [PostgreSQL](../../../RESOURCES.md#postgresql), and only if needed [Kysely](../../../RESOURCES.md#kysely) or [Graphlib](../../../RESOURCES.md#dagrejsgraphlib). The GUI may use [TanStack Table](../../../RESOURCES.md#tanstack-table), [Frappe Gantt](../../../RESOURCES.md#frappe-gantt), [Cytoscape.js](../../../RESOURCES.md#cytoscapejs), [Vue Flow](../../../RESOURCES.md#vue-flow) or [SortableJS](../../../RESOURCES.md#sortablejs), choosing one graph editor. Concurrent co-editing is not supported. Task adds no graph database, cache server, search engine or paid component.

## 6. Presentation, help and internationalisation

The workspace is optional, reusable and built only on §3. It follows the [Presentation Standard](../../standards/presentation-standard.md) and uses shared UI and Theme Manager. The host mounts routes (default `/tasks`), navigation, identity and tenant switching; names, sharing and pickers for people and groups come from IAM-owned components supplied by the host. The current tenant and scope are always named, and a read-only or restricted scope says so and offers only export.

### Experience principles

- **Next step first.** Each screen and task shows what needs attention and offers one visually primary action.
- **Simple until needed.** A title is enough to capture work. Other fields, empty sections and team features appear when wanted or relevant.
- **Say it plainly.** Controls name their effect ("Mark done", "Send for verification", "Claim"); internal terms such as revision, cycle or receipt are not shown as labels. An unavailable expected action says why and what would allow it.
- **Calm by default.** Colour and badges mark exceptions, not ordinary work.

### Screens

| Screen / route | Purpose | Operations |
|---|---|---|
| My work `/tasks` | Capture and act on what concerns me | listMyWork, getSummary, listTasks, createTask, assignTask, respondToOffer, startTask, assertCompletion |
| All work `/tasks/browse` | Find, triage and rebalance work; queues | listTasks, getTaskTree, claimTask, assignTask, updateTask, bulkChange, view operations, lifecycle operations for board moves |
| New task or request `/tasks/new` | Define work or ask another team | createTask, assignTask, listTemplates, instantiateTemplate, listRequestTargets, createRequest, getRequestStatus |
| Task `/tasks/{id}` | Understand, do and check one task | getTask and task-level operations in §3.2, including resolveReview |
| My requests `/tasks/requests` | Follow what I asked teams for | listRequests, getRequestStatus, withdrawRequest |
| Plan `/tasks/{id}/plan` | Arrange subtasks and dependencies | getTaskTree, getDependencyGraph, createTask, updateTask, setParent, dependency operations |
| Templates `/tasks/templates` | Reuse and repeat work | template and series operations |
| Import and export `/tasks/transfer` | Move tasks in and out | import, export and operation operations |
| Operations `/tasks/operations` | Keep processing healthy; no task content | getHealth, listOperations, getOperation, retryOperation, cancelOperation |

Settings are edited in Configuration's workspace, sharing in IAM's and reports in Reporting's. A representative host derived from `nuxt-layers-test/application-test-template` places a **Capabilities → Tasks** sidebar entry and may add a dashboard card; its unauthenticated test mode is never a production configuration.

### Layout and visual language

The workspace follows the Presentation Standard's [shared visual language](../../standards/presentation-standard.md#22-shared-visual-language) and takes the accepted Logging interface as its [primary reference](../../standards/presentation-standard.md#reference-presentation-evidence): a rounded workspace, a page heading with the current scope and primary action, labelled icon-led section navigation (My work, All work and My requests, with Templates, Import and export and Operations under More, each only where permitted), then a toolbar and results. Colour, type, spacing, density and radius come only from the effective theme. Titles carry the strongest emphasis in a row; supporting facts are quieter. Lists are the default layout; rows align their facts in consistent positions, long titles wrap and whitespace separates groups in preference to borders.

#### Visual character

The workspace looks calm, open and orderly: the work is the most prominent thing on the screen and controls stay close to what they change. It uses few surfaces, one primary button, generous space between groups and tight space within them. It uses no decorative imagery, gradients of its own, nested cards or ornamental motion.

| Element | Treatment, using only the effective theme's roles and scales |
|---|---|
| Surfaces | Page on `floor`; one rounded workspace on `base`; side panel and board columns on `muted`. Cards only for board items, offers and narrow-width records. Shadow only on overlays and a dragged item |
| Type | Four levels: page heading (largest); section or group heading; task title and body; supporting facts, one step smaller in the quieter pen. Weight, not colour, separates levels. Numbers and dates use tabular figures; prose measures at most 80 characters |
| Space | Theme spacing scale only: smallest steps within a row or field group, medium between rows and fields, largest between sections. Content aligns to one left edge; row facts align in columns |
| Actions | One `primary` filled button per view; other actions are `secondary` or text buttons with words; destructive actions use `error` only in the menu entry and confirmation |
| State colour | Neutral badges use `muted`; other tones use the `info`, `notification`, `success`, `warning` and `error` roles. Selection is a neutral fill with an indicator bar, never colour alone |
| Icons | One consistent line set from shared UI, beside words: circle (not done), tick (self-certified), tick in shield (verified), clock (overdue), pause (blocked), eye (verification), lock (restricted), person or group (accountable), link (source). Icon-only controls are limited to the completion circle, menu and close, each with an accessible name and tooltip |
| Motion | Theme duration and easing for menus, sheets, disclosure and a completed row leaving its group; nothing moves otherwise, and reduced motion removes it |
| Interaction states | Hover, active, selected, visited, disabled, loading, error and visible focus from the theme. Targets are at least 44 by 44 CSS pixels |

Loading shows quiet placeholders in the shape of the rows or fields to come, without shifting the layout. Empty states are a short sentence and one action, centred in the space they fill. Success is shown by the changed item itself, with a brief message only when it has moved out of view. Errors sit beside what failed. Light and dark modes, increased-contrast preferences and forced colours keep the same hierarchy, edges and state words.

#### Page anatomy

The wireframes fix arrangement and order; the theme fixes appearance. Widths are those of the workspace container, not the device: narrow below 640, medium 640 to 1023 and wide from 1024 CSS pixels. Wide content stops growing at a comfortable reading width; Plan and board layouts may use it all.

My work, wide:

```text
My work · Personal and Acme tenant                              [+ New task]
[My work]  All work  My requests  More ▾
┌───────────────────────────────────────────────────────────────────────────┐
│ + Add a task…                                      Personal ▾   Due ▾     │
└───────────────────────────────────────────────────────────────────────────┘
Offers (1)
  Review supplier list        from Operations · due Fri      [Accept] Decline
Overdue (1)
  ○ Renew fire certificate    12 Dec    You        ⏱ Overdue             ⋯
Today (2)
  ○ Send board pack           Today     You        ↑ High    3 of 5      ⋯
  ○ Order badges              Today     Events     ⏸ Blocked +1          ⋯
This week ▸   Later ▸   No date ▸   To verify (2) ▸
```

Offers, Overdue and Today open expanded; later groups open collapsed with their counts and keep the person's choice for the session.

Task, wide (main column about two thirds):

```text
‹ My work
Send board pack                                                   [Mark done]  ⋯
TASK-142 · In progress · Due today · You · 🔒 Restricted
┌─ Main ─────────────────────────────────────┐ ┌─ Details ──────────────────┐
│ Instructions                               │ │ Accountable   You          │
│ Checklist  3 of 5  ▓▓▓▓▓▓░░░░              │ │ Due           Today        │
│   ☑ Agenda   ☑ Minutes   ☐ Accounts        │ │ Priority      High         │
│ Attachments and evidence        [Add]      │ │ People        AB, CD  Share│
│ Subtasks                        [Add]      │ │ Waiting on    TASK-139     │
│ ▸ Effort   ▸ Resource needs   ▸ Activity   │ │ Reminders     Add          │
└────────────────────────────────────────────┘ └────────────────────────────┘
```

Narrow (task shown; My work keeps the same order in one column):

```text
‹ My work                                  ⋯
Send board pack
In progress · Due today · You
Instructions
Checklist  3 of 5
  ☑ Agenda
  ☐ Accounts
Attachments and evidence                [Add]
▸ Subtasks  ▸ Details  ▸ People  ▸ Activity
────────────────────────────────────────────
[              Mark done                   ]
```

Other screens share the heading, navigation and toolbar; the sections below define each in detail:

| View | Arrangement |
|---|---|
| All work, list | Toolbar: scope, filters as removable chips, sort, saved view, layout switch. Rows as on My work, with a header naming the columns; selecting rows replaces the toolbar with the bulk actions and the count |
| All work, board | Equal columns headed by state and count; cards show title, due, accountable party and one marker |
| All work, calendar and tree | Month or week grid showing titles on due dates, an agenda list when narrow; an indented outline with disclosure controls |
| New task or request | One column: a "New task / Ask a team" choice, large title field, description, then Due, Priority and Assign; remaining fields under More details; actions at the foot, primary first |
| My requests | Rows of title, team, state badge and due date, expanding to the outcome note and Withdraw |
| Plan | Outline on the left, timeline aligned row by row on the right; a switch shows the dependency graph; either has a table equivalent |
| Templates; Import and export; Operations | A simple list with New; a numbered stepper (Choose file, Map, Check, Run) with findings in a table; labelled status tiles above the held-work list |

Embeddable components use the same rows, badges and states, without page heading or navigation, and adapt to the container the host gives them.

#### Self-explanation

Every screen names where the person is, whose work is shown and what to do next. Fields keep visible labels; a hint appears beside a choice whose consequence is not obvious (visibility, verification, moving to a team, repeat). Dates read relatively ("Today", "Fri") with the full date and zone available. No action needs a keyboard shortcut, gesture, hover or prior training.

#### State and priority

| Shown | Words and badge tone |
|---|---|
| open | Unmarked in lists; "Open" (neutral) on the task |
| draft; cancelled; archived | "Draft", "Cancelled", "Archived" (neutral) |
| inProgress | "In progress" (info) |
| blocked; waiting; unknown readiness | "Blocked", "Waiting", "Prerequisite unknown" (warning) |
| awaitingVerification; review required | "Awaiting verification", "Review needed" (notification) |
| completed | "Done, self-certified" or "Done, verified" (success), with different icons |
| overdue | "Overdue" with the date (error) |
| priority | Low and normal unmarked; "High" (neutral) and "Urgent" (warning) with icons |
| awaiting reassignment | "Needs reassignment" (warning), shown to those who may assign |
| held; withdrawn | "On hold" (warning); "Withdrawn" (neutral) |
| restricted; source-bound; shared | "Restricted" with a lock; source name; "Shared with you" (neutral) |
| read-only scope | "Read-only" (neutral) beside the scope |
| pending; uncertain | "Saving" (info); "Not yet confirmed" (warning) with a check-again action |

Every badge has words; tone and icon never carry meaning alone. An accountable person appears by name, with their Profile picture where disclosed; a queue shows its team name and icon; a paused person shows "Unavailable person".

**Task row and card**, in order: a completion control where permitted; title; due date; accountable person or queue; then one attention marker, with "+n" for any others, chosen in this order: overdue, blocked, needs reassignment, review needed, awaiting verification, prerequisite unknown, waiting, on hold; then restriction, high or urgent priority and checklist or subtask progress. Opening the task shows every marker. The number and, in mixed lists, the scope are secondary text. Selecting the row opens the task. The completion control is absent where completion needs verification or has unmet gates.

#### My work

Groups, sketched above, keep the order Offers, Overdue, Today, This week, Later, No date, To verify, Blocked, Following, Requested and Shared with me; empty groups are hidden and each has a count and can be collapsed, opening as described above. Blocked repeats assigned tasks that are blocked, and they keep their due-date place. A dashboard card shows overdue, due today and to verify, each linking here.

#### All work

```text
All work                                        Acme / Facilities  [New task]
[Open] [Unassigned] [Needs reassignment] [Overdue] [Done]   Saved views v
Scope v  Filters v  Sort: Due v  Layout: List|Board|Calendar|Tree  [Select]
  Title                       Due      Accountable     State        Priority
  o Replace filter            3 Mar    Facilities      [Claim]
  o Audit keys                5 Mar    Priya           In progress  High
  -- when rows are selected, the toolbar becomes: --
  2 selected: [Assign] [Due] [Priority] [Labels] [More v]   [Clear]
```

- **Views.** Built-in presets are Open (default), Unassigned, Needs reassignment (those who may assign), Blocked, Overdue, Review needed and Done; presets that do not fit sit in Saved views. Active filters show as removable chips with Clear all. Filters cover those of §3.1.
- **List.** Columns are title, due, accountable, state and priority; readiness, qualification, labels, number, requester, updated and estimate can be added and saved in a view. Headings sort where §3.1 allows. Results load by page with "Show more" and a shown-of-total count where coverage is known.
- **Bulk.** Select marks rows, Shift extends the range and "Select all" covers only loaded rows, up to 100. The bar offers only actions of `bulkChange` permitted for at least one selection. A confirmation states how many will change; results list successes and each failure with its reason, keeping failures selected.
- **Board.** Columns are Open, In progress, Blocked, Awaiting verification and Done (most recently updated first), each with a count and its own paging; drafts have a column only when some are visible. Cards use the row content. A move asks for required input and offers only targets in the table; other columns are shown as unavailable during the move.

| Move | Operation |
|---|---|
| Draft → Open | publishTask |
| Open → In progress | startTask |
| Open or In progress → Blocked | addBlocker |
| Blocked → its former column | resolveBlocker on every blocker, one confirmed at a time |
| Open or In progress → Awaiting verification or Done | assertCompletion |
| Awaiting verification → Done or In progress | verifyTask; the asserter returns it with withdrawAssertion |
| Done → Open | reopenTask |

- **Calendar.** Month (wide) or week (medium) by due date in the viewer's zone, with an agenda list when narrow and a "No date" tray. A day shows three tasks then "+n more". Dragging a task changes its due date through `updateTask`; creating on a day prefills it.
- **Tree.** Top-level tasks expand to subtasks on demand, indented, with disclosure controls, progress and the same columns. A partial tree says so without naming or counting what is hidden.

#### New task or request

```text
New task                                        [Task | Ask a team]
Title*        [                                              ]
Instructions  [                                              ]
Due           [Today] [Tomorrow] [Next week] [Choose...]   Priority [Normal v]
Where         [Acme / Facilities v]     Assign to [Team queue v]
> Checklist   > Checking and evidence   > Planning   > Labels and visibility
                                   [Create]  [Save draft]  [Cancel]
```

Start from a template sits above the title when templates exist. Checking and evidence holds verification and evidence requirements; Planning holds planned dates, estimate and links. Due dates are dates unless "Add a time" is chosen, which also shows the zone. Ask a team shows only team, title, what is needed and due, with a note of what the requester will see. Where assigning is a second step and fails, the form confirms the task was created, says it is not assigned and offers Assign again.

#### Task

The side panel moves below the main column when medium or narrow. A header banner, one at a time, explains a blocker (with reason and Resolve), an offer, a rejection with its reason, a needed review, a source withdrawal, a hold or a read-only scope. Unmet completion gates list beside the primary action and link to their section. Activity interleaves history and discussion, newest first, filterable by type and work cycle. A shared task shows only what the grant covers; linked work appears as "Waiting" or "Ready" without names.

Dialogues ask only what the operation needs: assign (eligible person or queue, offer expiry), reject, release and reopen (reason), cancel (reason, outcome note, subtask choices and, where relevant, that hidden subtasks will be detached), block (category, reason, expected date), add effort (date, minutes, note), add evidence (kind, file or link, requirement met), add dependency (task by number or picker, type, strength, lag), resource need, reminder, move (team and what moves with it) and override (what is being passed and why). Where recent authentication is required, the host's sign-in confirmation appears and input is kept.

**Repeat** asks frequency (daily, weekly, monthly, yearly or a while after completion), interval, weekdays or month day, start date, time, end (never, date or count), zone, who each copy is assigned to and whether missed dates create the latest or all; it shows the next three dates before saving.

#### Task actions

| Situation | Primary action |
|---|---|
| Draft | Publish |
| Offered to the caller | Accept, beside Decline |
| Queued and claimable | Claim |
| Open, caller accountable | Start; "Mark done" remains beside it |
| In progress | Mark done, or Send for verification |
| Blocked | Resolve blocker |
| Awaiting the caller's verification | Accept, beside Reject |
| Needs reassignment, caller may assign | Assign |
| Completed, cancelled, archived or read-only | None; Reopen or Unarchive is in the menu where allowed |

Other actions sit in a labelled menu, with destructive ones last and separated. **Editing** happens in place, one field or section at a time, with explicit save and cancel for text. Every drag has a menu equivalent.

#### Plan, templates, transfer and operations

```text
Plan: Office move                              [Outline | Timeline | Links]
  Task                 Accountable  Due     |  Mar ----- Apr -----
  v Office move        Sam          30 Apr  |  [==================]
      Book movers      Priya        1 Mar   |  [==]
      Pack archive     Queue        -       |  no dates
  [+ Add subtask]
```

- **Plan.** The outline is the editing surface: add, rename, sort by due date or title, indent or outdent (`setParent`) and set due and accountable. Timeline shows planned bars, due markers and blocking links, zoomed by week or month; undated work is labelled and the view marked incomplete. Links shows the dependency graph with a table of predecessor, type, strength, lag and whether satisfied; adding or removing a link uses either.
- **Templates.** Two tabs. *Templates* lists title, scope, subtask count and last change, with Use, Edit, Retire and New; the editor uses the task form plus a relative due offset and one level of subtasks, and Use asks scope and start date and previews what will be created. *Repeating* lists title, rule in words, next date and state, with next three dates, skipped occurrences and why, Pause, Resume, Edit and Stop.
- **Import and export.** Import is a stepped flow: choose team and file; map columns (CSV only, with suggested matches and sample values); review counts of ready, lossy and rejected rows with reasons by row; confirm "Import n tasks"; follow progress and results. Export chooses scope, filters, format and whether to include history, states what will be omitted, then offers the download until it expires. Recent own operations are listed, so leaving the page loses nothing.
- **Operations.** Status tiles for readiness, backlog age and held work, then a table of held items (kind, age, reason) with Retry and Cancel where permitted.

### Embedded components

Each component takes opaque references and fixed filters, which are never authority; uses §3 operations as the current viewer; emits events instead of navigating; adapts to its container; needs no Task route; and shows loading, empty, unavailable and denied states.

| Component | Content and behaviour | Inputs → events |
|---|---|---|
| Quick add | One line with due and priority choices | Scope, optional parent and linked reference → created |
| Task list | Rows with their permitted actions, paging and an empty message | Fixed filters, columns → selected, changed |
| Task detail | The Task screen's header, checklist, evidence and primary action; full detail through the host | Task ID → changed, open requested |
| Task picker | Searchable choice over visible tasks by scope, filters and exact number, with title search when Search is composed; shows number, title, state and team; single or multiple | Scope, filters, excluded IDs → selected IDs and revisions |
| Work for this record | Counts by state and a task list for one record, with Add task prefilled | Source or linked reference, default scope → selected, created |

### Keyboard shortcuts

Shortcuts act only while focus is within the workspace and not in a text field, can be turned off with `task.keyboardShortcuts`, never override browser or assistive-technology keys and are listed by `?`. No single key completes, cancels or deletes.

| Key | Action |
|---|---|
| n | New task in quick add |
| / | Filters |
| j, k or arrows | Move between rows |
| Enter; Esc | Open; close or go back |
| x | Select row |
| c; s; a | Claim; start; assign |
| e | Edit title |
| p | Focus the primary action |
| Ctrl or ⌘ + Enter | Save or submit the current form |

### Narrow layouts

| Screen | On narrow widths |
|---|---|
| My work | One column in the same order; row facts wrap beneath the title; quick-add choices open in a sheet |
| All work | Presets scroll in a labelled row; filters open in a sheet; board shows one column at a time with a column switcher and a Move menu; tables become rows; bulk actions stay in reach |
| New task or request | Full screen, with Create and Cancel always reachable |
| Task | Header, main column, then side panel; primary action stays at the foot without covering content or focus |
| Plan | Outline first; timeline and links open as their equivalent tables |
| My requests; Templates; Import and export; Operations | One card or step at a time in one column |

### Core journeys

| Journey | Steps the user sees |
|---|---|
| Capture | Type a title in quick add and press Enter. The task appears in place, open, with focus back in the field. Due date, priority and queue are optional one-touch choices; "More details" opens the full form without losing input. |
| Repeat | On a task, choose Repeat, pick how often, check the next three dates and save. Stop repeating ends future copies and keeps existing ones. Offered only to those who may set a series. |
| Triage | Offers sit at the top of My work with Accept and Decline. A queue lists unclaimed work by due date and priority with Claim on each row. |
| Do and finish | Open the task, Start, tick the checklist, add evidence, then Mark done. Unmet gates are listed beside the action, each linking to what is needed. |
| Verify | "To verify" in My work opens the task showing the outcome note, checklist and evidence together. Accept, or Reject with a reason that the worker sees. |
| Rebalance | Open Needs reassignment, select the tasks, Assign, and check the results. |
| Share | On a group task, choose Share; the IAM sharing component shows who, what they may do and until when. It appears only to those who may share. Personal tasks offer "Move to a team" instead. |
| Request from another team | Choose "Ask a team", the team, a title, what is needed and when. Confirmation explains what the requester will be able to see; "Requested" then shows status and the team's outcome note. |

### Ease of use

- **Quick add** creates in the current scope, shown beside the field; on My work it is personal unless changed. Ownership defaults follow §2.2.
- **First use** shows a short sentence about what appears here and a focused quick add. Empty queues and filtered results say why they are empty and offer the next step. There is no mandatory tour.
- **Personal use** hides the scope selector, queues, assignment, requests and verification while the person has no group scope and no task involving others.
- **Undo** is offered briefly after a change only where a permitted public operation reverses it without loss: claim (release, recording that the claim was undone), field and due-date edits, checklist ticks, follow and archive. It is an ordinary new command and can be refused. Completion, cancellation and deletion are not presented as undoable; Reopen explains that it starts a new cycle.
- **Low friction.** No confirmation for reversible, single-item actions. Filters and sort are visible, removable and saveable as views; returning from a task restores the list position within the session.
- **Remembered choices.** Layout and collapsed groups last for the session; saved views keep a layout for longer.

### Messages

| Case | Message and next step |
|---|---|
| No personal work yet | "Nothing to do yet. Type a task above and press Enter." |
| All finished | "You're all caught up." with View done |
| No requests yet | "You haven't asked a team for anything yet." with Ask a team |
| Empty queue | "No unclaimed work for this team." with New task |
| No match | "No tasks match these filters." with Clear filters |
| May view but not add | "You can view these tasks but not add to them." |
| Missing or no longer accessible | "This task isn't available." with Back to My work |
| Read-only scope | "This team's tasks are read-only." with Export where permitted |
| Person unavailable | "The person responsible is unavailable." with Assign where permitted |
| Claimed first by someone else | "Someone else claimed this first." with Refresh |
| Uncertain result | "We couldn't confirm that this was saved." with Check again |

A confirming button names its effect, such as "Cancel task and 3 subtasks", beside "Keep task".

### Behaviour

- Refresh on return to a view; if someone else has changed an open task, say "This task has changed" and keep unsaved input.
- Show only permitted actions, with the reason an otherwise expected action is unavailable where safe; the server decides regardless.
- Keep state, qualification, readiness, overdue, restricted, source and pending markers distinct, in words as well as colour. Never show asserted work as verified.
- Every view has distinct loading, empty, filtered-empty, partial, stale, unavailable, denied, pending, uncertain and success states. Loading keeps the layout's shape; partial counts are labelled; unknown is not zero.
- Validation appears beside fields with a focused summary; a conflict shows current values and keeps the user's input for deliberate reapplication. Cancel, override, delete, move, bulk and import show their effect and ask for confirmation.
- Changing account or scope discards cached content, selections and drafts, and ignores late responses. Unsaved edits prompt before navigation. No task content is kept in browser storage.
- The host mounts routes (default `/tasks`), navigation, identity and tenant switching; names, sharing and pickers for people and groups come from IAM-owned components supplied by the host. The current tenant and scope are always named.
- Meet WCAG 2.2 AA in light and dark modes: full keyboard and touch use; every drag (board, checklist order, timeline, dependency) has an equivalent control; charts and graphs have table or tree equivalents; announced status changes, visible focus, reduced motion, forced colours, right-to-left and reflow at 320 CSS pixels. Touch targets are at least 44 × 44 CSS pixels.

### Help

Task supplies native en-GB help under ADR-0011, shown through the host's single help entry and filtered by access. Context IDs are `task.myWork`, `task.browse`, `task.new`, `task.detail`, `task.myRequests`, `task.plan`, `task.templates`, `task.transfer` and `task.operations` for the screens, plus `task.assignment`, `task.completion`, `task.verification`, `task.dependencies`, `task.attachments`, `task.recurrence`, `task.requests`, `task.restricted`, `task.scopes`, `task.sharing`, `task.shortcuts` and `task.errors`. Topics cover capture and planning, offers and queues, states and qualification, evidence and independence, subtasks and dependencies, recurrence and missed occurrences, personal, team and tenant-wide work, visibility and sharing, what happens when people pause or leave, deletion and retention, uncertain outcomes, and administrator and operator recovery. Essential labels and correction guidance remain without Help. Developer documentation in `CONTRACT.md` covers scopes, operations, idempotency, source requests, events, composition and failure behaviour.

### Internationalisation

Task owns message key families `task.screen.*`, `task.action.*`, `task.state.*`, `task.field.*`, `task.status.*`, `task.validation.*`, `task.errors.*`, `task.notice.*`, `task.chart.*`, `task.accessibility.*`, `task.shortcut.*`, `task.component.*` and `task.empty.*`, covering all visible and announced text, with typed parameters (count, date, instant, limit, visible title, field, correlation) and plural forms. en-GB is complete and the fallback; host locale selection and overrides apply. Dates, numbers, durations and currencies use CLDR and ECMA-402 through Clock-qualified zones; week start follows locale; layouts support right-to-left and text expansion. User content stays in its original language; Task does not translate it and needs no Localisation service.

## 7. Acceptance criteria

| Gate | Outcome / requirement | Acceptance condition |
|---|---|---|
| G2 | TASK-01–03, §§2.2–2.4 | Every state transition and gate behaves as specified; invalid ones change nothing; standalone create-to-verified-completion, reopen and history work with no optional provider |
| G2 | §2.1 isolation | Across tenants, groups, personal scopes, parent groups and installation scope, direct IDs, lists, counts, trees, graphs, files, notices, events and exports disclose nothing unauthorised; restricted tasks need both permission and relation; assignment and links grant nothing |
| G2 | §2.3 concurrency | Concurrent claims, offers, edits and graph changes yield one consistent result; replayed commands and requests create no duplicate |
| G2 | §§2.5–2.9 | Cycles, depth and cross-scope links refused; all four dependency types and lag honoured; unknown prerequisites block; unsafe or unscanned files never downloadable or counted; needs never shown as reserved |
| G2 | §§2.10–2.12 | Recurrence across month ends and clock changes creates each occurrence once and reports misses; requester sees only request status; a source reads and withdraws only its own work; reminders recheck access |
| G2 | §2.13 | Every access change in the table, erasure, holds, archive and disposal produce the stated results, in any delivery order and after missed delivery, without losing retained evidence |
| G2 | TASK-18, §2.1 sharing and context | No route lets anyone but the owner reach a personal task; a grant reaches only its task, works for restricted tasks and ends on expiry, revocation or move; reused command IDs and cursors disclose nothing across contexts; cancelling a parent with hidden subtasks succeeds without naming them |
| G2 | §2.14 | Two contributors ticking different items, adding effort and adding blockers all succeed; conflicting state changes yield one result |
| G2 | §3 | Every operation and route maps to its permission and behaves identically when called directly; all errors and uncertain outcomes are reachable as defined; import and export round-trip supported fields and report losses |
| G2 | §6 | All screens and journeys work by keyboard, touch and pointer with every specified state; messages and help are complete; the core runs without GUI packages |
| G2 | §§2.10–2.11, 2.14 | A series creates tasks with the specified assignee and due date; request targets and own requests disclose nothing further; operations resume, cancel and lose authority as specified |
| G2 | §§3.5–3.6, §4, §5 | Error, audit, diagnostic, permission, notice and setting declarations are accepted by their owners' contracts; critical events cannot take effect without custody; no service holds a critical permission |
| G2 | §6 composition | Wide, medium and narrow layouts keep the sketched hierarchy and order; every status marker, dialogue, board move and banner appears as specified; no control lacks an operation or owner component |
| G2 | §6 embedded components and shortcuts | Each component works in a host without Task routes, discloses nothing beyond the viewer's access and reports the stated events; shortcuts act only within the workspace, can be turned off and never complete, cancel or delete |
| G3 | Independent consumption | A consumer integrates from `CONTRACT.md` alone within the composition budget, against real PostgreSQL and required providers, exercising each optional provider present and absent |
| G3 | §§2.14–2.15 | Targets met at the reference workload with real Authorisation and one tenant saturating its quota; limits refuse safely; interrupted jobs, lost responses, provider outages and restore reconcile without duplicate or lost committed work |
| G3 | Usability and visual quality | At least five representative users for each of individual, worker, requester, verifier and manager complete their core journeys without help, with 90% of attempts successful. A titled personal task takes one field and Enter; completing an ungated task or claiming one takes one action from a list; accepting a verification takes at most three from My work. Managers reassign several flagged tasks in one pass. Participants who may repeat work make a task repeat without help. Every participant tells self-certified from verified work. Shown My work for ten seconds, at least 80% of participants name what needs attention first. At least 80% rate ease of use and visual clarity 4 or 5 out of 5; lower ratings are investigated and material defects corrected and retested. Recorded owner visual approval covers desktop, tablet and mobile in light and dark modes |
| G3 | §6 visual design | Screenshots of every screen and embeddable component, with empty, loading, error, denied and busy examples, at 320, 390, 768, 1024, 1440 and 1920 CSS pixels in light and dark modes, with increased contrast and forced colours, match the §6 arrangement, order, hierarchy and state roles; only effective-theme values are used; one primary action per view; no clipping, overlap or page-level sideways scrolling |
| G3 | Security and accessibility | Negative-path, direct-invocation and ASVS evidence; WCAG 2.2 AA with manual assistive-technology and visual review at 320–1920 pixels |
| G3 | Traceability | Requirement↔operation, route↔operation, operation↔permission, GUI action↔operation and dependency↔contract mappings verified in both directions |
| G4 | Composed journeys | In a multi-tenant host: request between teams, offer and verify; Process or Project requests work and reads a qualified outcome without treating it as its own decision; Todo promotes an item once; one person working in two tenants sees neither from the other; membership pause, removal and tenant closure behave as §2.13 states; policy, audit and source outages behave as specified |

No material conceptual decision remains open.
