# Warehouse — capability conceptual specification

Warehouse directs and records physical work in places where goods are kept: what must be received, put away, moved, picked, packed, counted and handed over, who is doing it, what they actually found and where the goods' containers now are. It serves a single stockroom, a multi-site organisation or an operator holding goods for clients, as a headless service with an optional workspace.

## 1. Purpose and ownership

### Problems, users and outcomes

Without a warehouse record, work is passed on paper or from memory, goods are put wherever there is room, short picks are found only by the recipient, nobody can show who handed what to whom, and stock figures are "corrected" without evidence of what was seen. Warehouse gives each job clear instructions, attributable confirmations, visible exceptions and an honest distinction between what was physically done and what another owner has accepted.

| User or consumer | Outcome |
|---|---|
| Operator | One clear next step on a handheld, by scan or keyboard, including short connection losses |
| Supervisor | A prioritised queue, assignment, batches, blocked work and exceptions |
| Site administrator | Areas, bins, handling rules, clients and settings |
| Custody client | Requests goods in or out and follows only their own work and packages |
| Source artefact (Order, Logistics, Manufacturing or another) | Requests physical work idempotently and reads a qualified outcome |
| Installation operator | Readiness, held work, outstanding stock postings and recovery |

| Operating mode | What works |
|---|---|
| Standalone | Sites, bins, work, handling packages, custody, handover, checks and discrepancies; line descriptions and units are entered by hand. No stock quantity is claimed. |
| With Inventory | Stock receipts, issues, moves, returns, counts and simple kitting, committed by Inventory |
| With Product | Verified item identity, units, packaging, tracking and handling classes |
| External operator | Work at a site run by a third party, sent and reported through Integrations |

The optional workspace, files, Facility checks, approvals, notices and event delivery add to any mode and none is needed for the standalone journey.

### Requirements

The owner-approved principles are retained.

| Ref | Principle |
|---|---|
| WHE-01 | Warehouse owns physical work; Inventory owns stock |
| WHE-02 | Operational bins are distinct from Facility geometry |
| WHE-03 | Material handling is distinct from Manufacturing |
| WHE-04 | Custody evidence is distinct from legal title and transport decisions |
| WHE-05 | Native headless operation with an optional, permission-aware GUI |
| WHE-06 | Public commands, queries and events, an owner outbox and explicit outcomes |
| WHE-07 | Occupancy and cost drivers without Accounting or Billing authority |
| WHE-08 | Attributable corrections, offline and provider reconciliation and protected assurance |

### Boundary

Warehouse owns sites, areas, bins and their handling rules; custody clients of a site; work, work lines, batches, assignments and confirmations; handling packages, their contents as packed and their placement; handovers; physical counts and inspections; discrepancies; evidence associations; requests to Inventory for the stock effect of its work and their results as received; occupancy and handling measures; and the history, events and outbox for all of these.

| Responsibility outside the artefact | Owner |
|---|---|
| Stock accounts, quantities, positions, reservations, lot and serial genealogy, holds, stock tags and handling units, stock counts, variances and adjustments | Inventory |
| Items, units, packaging, bills of materials and kit definitions | Product |
| Purchase, sale and return obligations | Order |
| Production orders, routing, work in progress and production quality | Manufacturing |
| Shipments, carriers, routes, transport custody and proof of delivery | Logistics |
| Site, floor and zone geometry, circulation safety and closures; place records | Facility; Location |
| Managed equipment and time-based reservations | Asset; Booking |
| Quality inspection plans and dispositions | Quality |
| Accounts, tenants, groups, memberships, sessions, permissions and sharing | IAM suite |
| Tariffs, charges, invoices, valuation and journals | Billing, Invoice, Accounting |
| General tasks, approvals, timed dispatch and notice delivery | Task, Workflow, Scheduler, Notifications |
| File bytes and safety scanning; search indexes and reports | Storage, Content Security; Search, Reporting |
| Routes, navigation, branding and provider selection | Host |

A Warehouse record never posts stock, accepts an order, releases production, proves delivery, transfers title or certifies safety. Consumers use only the interfaces in §3; no consumer reads Warehouse storage and the host implements no Warehouse rules. The core needs no web framework; Nuxt is used only by the optional adapters.

## 2. Functional design and lifecycle

### 2.1 Scope, ownership and isolation

Every record belongs to one installation and one **site**. A site belongs to exactly one scope:

| Scope | Owned by | Access baseline |
|---|---|---|
| Personal | A person's personal group | That person, unless they share it through IAM |
| Group | One group in a tenant | Current access to that group; no parent or child group inherits it |
| Tenant-wide | The group the tenant designates | As a group scope |

Installation operators have redacted health and recovery access only, never business content. There is no anonymous or public access. Creating a site, holding goods, scanning a label, being assigned work or paying for the service grants nothing.

- A request acts in one tenant context or the caller's personal context. No list, count, suggestion, scan result, batch, export or event combines tenants. Work, packages and bins never link across sites of different owning scopes.
- **Custody clients.** A site may hold goods for others. A client record names a client of that site and may carry an IAM group or Party reference. Work and packages may name one client; a package holds only one client's goods. A principal granted `warehouse.client:view` or `:request` on that client, including one from another tenant expressly granted by the site's tenant, sees only that client's requests, work status, packages, handovers and measures: never bins, workers, other clients or internal notes. The request acts in the site's tenant and no cross-tenant query exists.
- Knowing an identifier or code reveals nothing. Absent and unauthorised resources are indistinguishable, and a scan of another scope's code is "not recognised".
- A transfer of goods between sites is two pieces of work, out at one and in at the other, each separately authorised, linked by a shared reference that grants no access.
- `transferSite` moves a site between groups of one tenant, or from personal scope into a group after explicit confirmation, with authority at both ends and no open work or pending posting. Clients, history and measures move with it; grants are not copied. Cross-tenant moves are refused; export and import create a new site.

### 2.2 Sites, areas, bins and rules

A **site** has a name, IANA time zone, optional Location and Facility references, operator mode (`own` or `external`), stock mode (`none` or `inventory`, with the Inventory account references and default location it uses; a bin may name a more specific location) and status `active`, `closing` (no new work) or `retired`. Retirement requires no open work, held package, open discrepancy or unresolved posting.

An **area** groups bins by purpose: receiving, storage, pick, packing, staging, dock, quarantine or returns. A **bin** is the smallest addressable handling place, with a code unique within its site.

| Bin status | Effect |
|---|---|
| active | Usable within its rules |
| restricted | Goods may leave; nothing new may be placed |
| blocked | No movement into or out, for safety or investigation |
| retired | Read-only; allowed only when nothing is recorded there and no open work uses it |

Rules per bin: permitted handling classes, maximum weight, volume and package count, pick sequence, fixed items, an optional Inventory location reference and replenishment minimum and maximum per item. A site defines its handling classes (for example chilled, flammable) and which pairs may not share a bin or area. `createBins` creates up to 1,000 bins from aisle, bay and level ranges, all or none.

Capacity uses only known figures. A bin whose contents lack weight or volume is shown with **unknown** use, never zero.

### 2.3 Work and its lifecycle

**Work** is one physical job at one site. It has a type, lines, priority (low, normal, high, urgent), optional due instant and release time, client, counterparty label, source reference, stock effect (§2.9), verification requirement and at most one claimant. A line names an item (Product reference or description), expected quantity and unit where known, source and destination bin or package as applicable, required lot, serial or expiry capture, handling class and reservation reference.

| State | Meaning | Leaves by |
|---|---|---|
| draft | Being prepared, or a client request awaiting acceptance | release → released; delete; cancel |
| released | Available to claim | first start or confirmation → inProgress; hold; cancel |
| inProgress | Being performed | complete → completed or awaitingCheck; hold; cancel |
| held | Stopped for a stated reason | resume → former state; cancel |
| awaitingCheck | Performed, awaiting an independent check | accept → completed; reject → inProgress |
| completed | Physically completed | final; corrections are appended |
| cancelled | The remainder will not be done | final |

Completion states an **outcome** (`asRequested`, `short`, `over` or `withExceptions`) and a **basis** (`confirmed` by a worker here or `reported` by an external operator). The **stock status** is separate and never alters the physical state: `notApplicable`, `pendingOwner`, `partial`, `confirmedByOwner`, `rejectedByOwner`, `unknownReconcile` or `settledElsewhere`.

- **Release** checks that the site, bins and required references are usable. Draft work with a release time is released then, or when an operator releases it.
- **Claim** gives one eligible person the work; concurrent claims have one winner. Claiming is permitted only where the person may perform that work. A claim is released by its holder or a supervisor, leaving the work's state and confirmations unchanged; an idle claim with no confirmation expires after `warehouse.claimIdleMinutes`.
- **Assignment** reserves released work for one person, who alone may claim it until reassigned or unassigned. It gives no authority: that person must already qualify.
- **Cancel** needs a reason, and may carry a separate message for the client. Confirmed quantities remain fact. Goods already picked or removed from a bin get linked put-back work in the same commit; a receipt with goods already counted cannot be cancelled and is completed short.
- **Hold** records who, why and when to review. Unsafe conditions, unknown mandatory clearance, source change and failed checks hold work automatically.

### 2.4 Confirming work

A **confirmation** is an immutable record of what one person actually did or saw on one line: quantity and unit, bins or package, lot, serial, expiry, condition (good, damaged, suspect), capture method (scan, keyboard, external), device time, recorded time and actor.

- Quantities are exact decimals, at most 18 significant digits and 6 decimal places, never negative; no silent rounding. A serial line is quantity one per serial. Units must equal the line's unit or convert exactly using Product.
- Required tracking values must be present. A wrong item, lot or bin is refused with the expected kind of value, without revealing hidden records.
- Confirmed quantity may not exceed expected except on receipt and count lines where `warehouse.allowOverReceipt` permits, or by override.
- A shortfall needs a reason: not found, damaged, insufficient, wrong item, unsafe or other. It opens a discrepancy. The worker may leave the line open for another source bin or close it short.
- A correction supersedes a confirmation with a reason. The claimant may correct their own while the work is in progress; otherwise `warehouse.work:correct` is required. Where a stock effect has been confirmed, correction creates reversing work and a matching Inventory reversal request; it never rewrites either record.
- **Completion** requires every line confirmed or closed with a reason, every required capture and evidence item present and no active hold.
- **Independent check:** where required by the site, work type or source, the checker must hold `warehouse.work:verify` and must not have claimed or confirmed any line. Rejection needs reasons and returns the work.

**Scanning** resolves a code within the caller's site and current step: Warehouse resolves its own bin, package and work codes; Product resolves item identifiers; Inventory resolves stock tags. GS1 element strings are parsed for GTIN, SSCC, batch, serial and expiry. Ambiguous or unrecognised codes are reported, never guessed. Camera, keyboard-wedge scanner and manual entry are equivalent. A scan is input, not authority or proof of completion.

### 2.5 Work types

| Type | Purpose and completion rules | Stock effect |
|---|---|---|
| receive | Count arrivals against expected lines, or blind; record condition and tracking; place in a receiving bin. Returns use purpose `return`. Unexpected items are added as lines and flagged. | receive or return |
| putaway | Move received goods to storage, quarantine for non-good condition | transfer |
| move | Bin-to-bin movement of goods or packages, including staging. `moveNow` creates and completes a single movement in one step. | transfer |
| replenish | Refill a pick bin from reserve | transfer |
| pick | Take goods from source bins to a tote, package or staging bin; follow reservation and lot selection | issue or reservation consumption |
| pack | Build packages from picked goods with contents, measurements, seal and label | none or carrier membership |
| handover | Release packages or goods to a counterparty, or accept them (§2.7) | issue, where posting is at handover |
| count | Observe what is in named bins (§2.8) | count |
| inspect | Record condition of goods or packages; non-good results direct them to quarantine. This is handling inspection, not a Quality disposition. | none |
| kit | Assemble or disassemble a stock-only kit from the Product definition, confirming inputs consumed and outputs made | conversion |

A move whose source and destination map to the same Inventory location has no stock effect.

**Follow-on work** is created in the same commit as completion, once: receipt creates put-away (or staging for a cross-dock destination named on the line); pick creates pack or handover where the request calls for it. A follow-on inherits scope, client, priority and source reference.

### 2.6 Directing work

- **Put-away suggestions** consider active bins whose classes, incompatibilities and capacity permit the goods, preferring fixed bins, then bins already holding the same item (from Inventory), then empty bins, ordered by pick sequence and bin code. Each states its reasons and unknowns. A worker may choose any permitted bin, recording why.
- **Pick suggestions** use the reservation's allocated positions; otherwise Inventory's eligible positions, earliest expiry then oldest receipt. Without Inventory the named source bin or package is used. Suggestions reserve nothing.
- **Queues** order by priority, due time, creation time and number.
- **Batches** group up to 50 pick works for one person, walking bins in pick sequence and naming the destination tote or package for each. Each work keeps its own state and outcome.
- **Replenishment** work is proposed as a draft when eligible quantity in a pick bin falls below its minimum, on a short pick there or on request; at most one open proposal per bin and item.

### 2.7 Packages, custody and handover

A **package** is a carton, pallet, tote or other container that Warehouse tracks, with a site-unique code (an SSCC where `warehouse.ssccPrefix` is set), client, dimensions in millimetres, weight in grams, seal, contents as packed and nesting of at most three levels without cycles. Warehouse is authoritative for where it is: `inBin`, `withWorker`, `handedOver` or `unpacked`. Every change of placement is appended. Where goods belong to an Inventory handling unit, the package references its tag; membership changes only through Inventory.

Labels are provided as printable documents with a barcode and readable text, and as data for the host's own printer.

A **handover** records direction (in or out), packages or lines, counterparty, carrier or vehicle reference, place, time, the person releasing or accepting, and optional signature image or photograph.

| State | Meaning |
|---|---|
| prepared | Packages staged and listed; custody unchanged |
| released or accepted | Attributable by the site's worker; custody changes |
| acknowledged | The counterparty, or their owner's qualified evidence, confirms |
| disputed | Quantity, identity or condition is contested; a discrepancy is open |

A handover may perform handover work: committing it records that work's confirmations and completes it. Saving a prepared handover with no items cancels it. A release or acceptance is never edited; a return is a new handover. A disputed handover becomes acknowledged when its discrepancy is resolved and the counterparty's position recorded. Acknowledgement never proves delivery or title. A handover lists each package once; a package cannot be in two active handovers.

### 2.8 Counts and discrepancies

Count work is **blind** by default: no expected item or quantity is shown, announced or present in the data sent to the counter.

- With Inventory, releasing the work starts an Inventory count; each confirmation is recorded to it and completion submits it, using the durable postings of §2.9. Inventory alone computes variances, approves recounts and adjusts stock. A requested recount is new work, for a different person where `warehouse.independentRecount` is set.
- Without Inventory, the count verifies the packages recorded in the bins. Missing and unexpected packages open discrepancies; resolving one may correct placement with a reason.

A **discrepancy** records type (shortage, overage, damage, wrong item, wrong location, unsafe bin, posting rejected, custody disputed, source changed, other), subjects, expected and observed facts, evidence and assignee. It is `open`, `investigating` or `resolved` with a resolution (corrected, recounted, accepted, referred, no fault) and reason; it may be reopened. Resolving it never changes another owner's record.

### 2.9 Stock effects

Each work states its stock effect: the operation, Inventory account, **who posts it** (`warehouse` or `source`) and **when** (at completion or at handover). This is fixed once work starts, so the same physical movement cannot be posted twice.

- Where `source` posts, or the site has no Inventory, Warehouse publishes evidence only; status is `pendingOwner` until a qualified observation, or `notApplicable`.
- Where `warehouse` posts, the event that triggers posting (completion, which follows any required check, handover commit or, for a count, each confirmation) and a durable posting intent commit together. Cancelling work also posts the confirmed quantities, unless put-back work is returning them. Warehouse then calls Inventory as a registered service for the initiating person, with a stable idempotency key per posting. Both the person's and the service's current authority are checked; Inventory makes its own decision.
- A transfer is dispatched and acknowledged as separate Inventory steps. A posting covers only confirmed quantities.
- **Rejected:** the physical record stands, a discrepancy opens and the status is `rejectedByOwner`. An authorised person corrects the cause and retries, reverses the physical work, or records it as settled elsewhere with Inventory's reference; the last is never shown as confirmed.
- **Unknown:** Warehouse reads the original Inventory action before any retry and never reissues it under a new key. Affected packages cannot be handed over while their issue is unknown.
- An Inventory hold, expired reservation or insufficient stock found before confirmation stops the step and says so.

### 2.10 Requests from other artefacts and clients

A trusted source workload calls `requestWork` with its owner identity, subject reference and revision, request key, type, lines, due time, requirements and posting arrangement. The same key returns the same work; different content under it is refused. The source may amend or withdraw lines not yet started and reads only its own outcomes. A change to started work holds it and opens a `source changed` discrepancy. A source outage does not stop work already accepted. A reference typed by a person is informational and carries no authority.

Qualified facts from other owners arrive through `ingestObservation`: closures, quality dispositions, transport evidence, stock results, equipment restrictions and dock bookings. An observation may hold work, block a bin or record a result. It never grants access or confirms physical work.

A client submits an arrival announcement or a dispatch request, which stays `draft` until a site user releases or declines it with a reason and, optionally, a message for the client. The client may withdraw it before work starts. A client reference and note are stored as untrusted text.

### 2.11 External operators

For an `external` site, released work is sent through an Integrations provider with a stable key. The operator's authenticated reports are recorded with basis `reported`, their own identifiers and times. Duplicate, late and out-of-order reports are reconciled by revision; contradictions open a discrepancy. A timeout after possible acceptance is `unknownReconcile`, followed by a status read before any resend. External operation is offered only where the provider supports stable keys and status read-back. Changing operator mode requires no open work.

### 2.12 Offline capture

A device may keep the caller's claimed work and queue confirmations for up to `warehouse.offlineMaxMinutes` without connection. Queued entries are shown as **waiting to sync, not recorded**. Claims, completion checks, handovers, overrides and stock postings need a connection. On reconnection each entry is revalidated in order for identity, access, claim, revision and rules, with its original command ID. A refused entry is kept for the person to review and may be raised as a discrepancy; it is never silently dropped or applied to different work. The queue is cleared on sign-out, context change or expiry, and is not offered where the device cannot protect it.

### 2.13 Occupancy and handling measures

For each site, client and local day Warehouse measures package-days by kind, volume-days where known, lines and packages handled by work type, and elapsed handling minutes, following [FAC-06](../../architecture/information.md#fac-06--measuring-and-accounting-for-resource-use): exact value, unit, half-open period, coverage, revision and `provisional` or `confirmed` status (confirmed 24 hours after the day ends). A correction supersedes the earlier revision. Unknown dimensions reduce coverage and are never zero. Measures are never attributed to a person. They are cost drivers, not charges.

### 2.14 Safety and holds

Handling classes, incompatibilities, bin status and known weight limits are enforced when work is confirmed; volume and count limits may be overridden with `warehouse.work:override` and a reason. An override never passes a weight limit, incompatibility, blocked bin, closure, missing tracking, access rule, check independence, legal hold or policy.

Where Facility is composed, work into or out of a bin with a linked zone checks current eligibility; refusal or unknown holds it. Without Facility, site staff block affected bins or areas. Where an offline or external report contradicts these rules, Warehouse keeps it as an observation and opens an `unsafe bin` discrepancy for action on site.

Permissions can be limited by declared facts (site, area purpose, handling class, work type, client), so a host can restrict hazardous or high-value handling to suitably qualified people. Warehouse does not itself judge competence or certify equipment.

### 2.15 Deletion, retention and departure

- Draft work, unused bins and unused areas may be deleted. Everything else is cancelled or retired and disposed only under retention.
- Completed records become eligible for disposal after `warehouse.retentionDays`, evidence files after `warehouse.evidenceRetentionDays`. Holds, open discrepancies, unresolved postings and qualified instructions prevail.
- Disposal removes content and evidence associations, keeps a minimal tombstone and any non-reusable command identity needed to prevent repeats, and reports confirmed, pending and held items.
- When a person loses access, access stops through IAM at once; reconciliation releases their claims and assignments. History keeps an opaque reference, pseudonymised on qualified erasure.
- Group or tenant closure stops new work, then exports or disposes under the closure instruction after postings are resolved.

### 2.16 Consistency, concurrency and recovery

Every command validates input, current access, expected revision and command identity, then writes the change, history, receipt, placement, posting intent, follow-on work and events atomically, or nothing. A repeated command ID with the same content returns the original receipt; with different content it conflicts. Concurrent confirmations on one line or bin are serialised so that expected quantities and capacity hold. A lost response is `uncertain` until `getCommand` answers. No transaction spans another artefact.

Timed work (release, claim expiry, posting dispatch and reconciliation, measures, retention, membership reconciliation and outbox relay) is durable, leased, idempotent and resumable, with one identity per occurrence. Failures retry from 5 seconds to 15 minutes; after 24 hours they are surfaced to an operator and retained. Scheduler may dispatch it; otherwise a host worker calls `runMaintenance`. Access, due state and expiry are evaluated at use. Missed releases run once on recovery.

After restore, reapply access, erasures and holds; reconcile postings, external work, files and outbox before reopening affected sites. Physical reality may differ from a restored record: affected bins are offered for count. Target recovery within four hours with at most 15 minutes of data loss, subject to the host's backup policy. An inconsistency blocks the affected site or bin, not other tenants.

### 2.17 Performance and capacity

| Concern | Requirement |
|---|---|
| Reference workload | 4 vCPU, 16 GiB host with separate database; per tenant 100 sites, 100,000 bins, 10 million confirmations; 500 concurrent operators, 30 confirmations and 100 reads a second |
| Latency (p95, excluding other owners) | Scan resolution 300 ms; confirmation and queue 500 ms; suggestions 1 s; interactive screen within 2 s on a typical handheld connection |
| Posting | Immediate attempt after commit; 99% dispatched within 60 s while Inventory is available |
| Limits | 1,000 lines per work; 50 works per batch; 1,000 bins per bulk create; page 1–200 (default 50); 500 offline entries; request 1 MiB; import 10,000 rows or 10 MiB; export 100,000 rows |
| Quotas | `warehouse.maxOpenWork` per site; per-caller and per-workload rate limits; background work cannot exhaust interactive capacity |
| At a limit | Refuse before any change with `warehouse.limit.exceeded` and retry advice; never truncate authoritative results silently |

Scale with stateless instances and workers over shared storage. No cross-request cache of access decisions or operational records is used or required.

### 2.18 Logical information model

Warehouse owns the logical schema `warehouse` in host-supplied PostgreSQL-compatible storage, with its migrations. There is no published database read interface and no cross-owner join or foreign key. Every record carries installation, tenant and owning group, site, UUID, revision, created and updated instants, actor reference and correlation. Instants come from Clock; device times are observations. External identifiers are opaque. Text is plain: names to 200 characters, notes to 2,000.

| Model | Fields (required unless marked ?) | Cardinality and integrity |
|---|---|---|
| Site | name, scope, zone, locationRef?, facilityRef?, operatorMode, providerBindingRef?, stockMode, accountRefs, defaultStockLocationRef?, status | Unique name per scope |
| Area | name, purpose, facilityZoneRef?, status | Unique name per site |
| Bin | areaId, code 1–32, status, classes, maxWeightGrams?, maxVolumeMillilitres?, maxPackages?, pickSequence, fixedItemRefs, stockLocationRef? | Unique code per site |
| HandlingRule; ReplenishmentRule | class code, incompatible classes; binId, itemRef, minimum, maximum, unit | Symmetric incompatibility; minimum ≤ maximum |
| Client | label, groupRef? or partyRef?, status | Unique label per site |
| Work | §2.3 fields, number, type, state, priorState?, clientReference?, clientNote?, clientMessage?, outcome?, basis?, stockStatus, checkRequired, assigneeRef?, claimantRef?, holdReason?, parentWorkId?, batchId? | Number unique per site; one claimant |
| WorkLine | itemRef? or description, expected?, unit?, sourceRef?, destinationRef?, captureRequired, handlingClass?, reservationRef?, closeReason? | 1–1,000 per released work; receive and count may start empty |
| Confirmation | lineId, §2.4 fields, supersedesId?, reason? | Immutable; one current leaf per chain |
| SourceBinding | owner, subjectType, subjectId, revision, requestKey, requirements | At most one per work; unique owner, site and key |
| Batch | claimantRef?, work IDs, destinations | Work in at most one open batch |
| Package; Placement | §2.7 fields; packageId, state, binId?, workId, instant | One current placement; append-only history |
| Handover | direction, items, counterparty label, carrierRef?, state, evidence, acknowledgement? | Package in one active handover |
| StockPosting | workId, operation, accountRef, postingBy, when, lines, key, state, ownerActionRef?, safe result, attempts | One per work effect and leg; key immutable |
| Discrepancy | §2.8 fields | Subjects within one site |
| Evidence | kind (photo, signature, document, note), subjectRef, fileRef?, digest?, status pending, available, rejected, withdrawn | At most 20 per subject |
| Observation | source, type, subjectRef, sourceRevision, effective and observed instants, facts | Deduplicated by source and revision |
| Measure | clientId?, kind, value, unit, period, coverage, status, supersedesId? | One current per key and period |
| HistoryEntry | subject, sequence, action, actor, service, assurance, instants, changed values, reason, evidence refs | Append only |
| CommandReceipt; Operation | command ID, caller, input digest, outcome, expiry; kind, state, per-item results | Unique per caller and command ID |
| Outbox; Checkpoint | event, attempts, delivery state; position | Committed with the source change |

Names of people, items, groups and places, stock quantities and access decisions are read from their owners and never become Warehouse authority. Queue positions, capacity use, suggestions and summaries are derived. Worker references, signatures and photographs are personal data; client and counterparty content is confidential.

## 3. Public interfaces

### 3.1 Common semantics

Operations are typed, asynchronous server operations using ADR-0012 caller and access shapes and the [Information architecture](../../architecture/information.md). Trusted caller context never comes from a request body. Inputs are validated strictly and unknown fields refused. Commands carry `commandId` and, for existing records, `expectedRevision`. `confirmLine` is instead checked against the caller's claim and the line's current confirmations, so that successive scans, including queued ones, do not conflict with each other. Commands return a **Receipt**: command ID, outcome `committed`, `unchanged`, `refused`, `pending` or `uncertain`, resource and revision when known, stock status where relevant, safe error and correlation ID.

Queries return authorised projections with `asOf`, coverage and an opaque cursor bound to caller, site, filters and sort, expiring after 15 minutes. Authorisation restricts candidates before selection, sorting and counting, and each page is reauthorised. Work filters: site, type, state, stock status, priority, client, claimant (me, unclaimed, person), bin, item, source reference, due and completed ranges, exact number. Sorts: queue order, due, updated, number; ties by ID.

### 3.2 Operations and HTTP mapping

HTTP base is `/api/warehouse/v1`; S is `/sites/{siteId}`, W is `/work/{id}`. Permissions omit the `warehouse.` prefix. A dash means server-only. "Claim" means the caller must hold the work's claim.

| Typed operation | HTTP method and path | Permission | Input → Output |
|---|---|---|---|
| listSites; getSite | GET /sites; GET S | layout:view | Filters → sites, readiness and setup counts |
| createSite; updateSite; setSiteStatus | POST /sites; PATCH S; POST S/status | layout:manage | Definition, status → Receipt |
| transferSite | POST S/transfer | layout:manage at both | Target scope, confirmation → Receipt |
| saveArea; deleteArea | PUT, DELETE S/areas/{id} | layout:manage | Area → Receipt |
| listBins; getBin | GET S/bins; GET S/bins/{id} | layout:view | Filters → bins, known use, coverage |
| createBins; updateBin; setBinStatus; deleteBin | POST S/bins; PATCH, DELETE S/bins/{id}; POST S/bins/{id}/status | layout:manage | Ranges, rules, status, reason → Receipt |
| setHandlingRules; setReplenishmentRules | PUT S/handling-rules; PUT S/replenishment-rules | layout:manage | Rules → Receipt |
| getLabels | POST S/labels | layout:view or work:view per subject | Up to 200 bin or package IDs → label documents and data |
| listClients; saveClient | GET S/clients; PUT S/clients/{id} | clients:manage | Client → page or Receipt |
| listMyClients | GET /clients | client:view | → clients granted to the caller in the current tenant context, with site names |
| listWork; getWork | GET S/work; GET W | work:view | Filters → page; detail, instructions, permitted actions |
| createWork; updateWork; deleteWork | POST S/work; PATCH, DELETE W | work:create for create; work:manage | Definition → Receipt |
| releaseWork; holdWork; resumeWork; cancelWork | POST W/release, /hold, /resume, /cancel | work:manage; hold also claim with work:perform | Reason; on cancel, optional client message → Receipt |
| claimWork; releaseClaim | POST W/claim; DELETE W/claim | work:perform; work:assign for another's claim | → Receipt |
| assignWork | PUT W/assignment | work:assign | Person or none → Receipt |
| startWork | POST W/start | work:perform, claim | → Receipt |
| confirmLine | POST W/lines/{lineId}/confirmations | work:perform, claim | Confirmation, close reason? → Receipt |
| correctConfirmation | POST W/confirmations/{id}/correction | work:perform, claim, own; else work:correct | Replacement, reason → Receipt |
| completeWork | POST W/completion | work:perform, claim | Override refs? → Receipt, follow-on refs |
| verifyWork | POST W/check | work:verify | Accept or reject, reasons → Receipt |
| overrideRule | POST W/override | work:override | Line, rule, reason → Receipt |
| moveNow | POST S/moves | work:create and work:perform | Item or package, from, to, quantity, reason → Receipt |
| createBatch; getBatch; releaseBatch | POST S/batches; GET S/batches/{id}; DELETE S/batches/{id}/claim | work:perform; work:assign for others | Work IDs → Receipt; walk list |
| getSuggestions | GET W/suggestions | work:view | Line → ranked bins or sources with reasons |
| resolveScan | POST S/scans | work:perform or work:view | Code, step context → permitted match, ambiguity or not recognised |
| listPackages; getPackage | GET S/packages; GET S/packages/{id} | work:view | → packages, placement history |
| savePackage; setPackageContents | PUT S/packages/{id}; PUT S/packages/{id}/contents | work:perform, claim | Package, contents, workId → Receipt |
| listHandovers; getHandover | GET S/handovers; GET S/handovers/{id} | work:view | → handovers |
| saveHandover; commitHandover | PUT S/handovers/{id}; POST S/handovers/{id}/commit | handovers:record | Items, counterparty, evidence → Receipt |
| acknowledgeHandover; disputeHandover | POST S/handovers/{id}/acknowledgement, /dispute | handovers:record | Evidence or reason → Receipt |
| listPostings; getPosting | GET S/postings; GET S/postings/{id} | postings:view | → states and safe results |
| retryPosting; settlePosting | POST S/postings/{id}/retry, /settlement | postings:manage | Reason, owner reference → Receipt |
| listDiscrepancies; getDiscrepancy | GET S/discrepancies; GET S/discrepancies/{id} | discrepancies:view | → cases |
| openDiscrepancy | POST S/discrepancies | discrepancies:raise | Type, subjects, facts → Receipt |
| updateDiscrepancy; resolveDiscrepancy; reopenDiscrepancy | PATCH S/discrepancies/{id}; POST …/resolve, …/reopen | discrepancies:resolve; placement correction also work:correct | Assignment, resolution, reason → Receipt |
| beginUpload; addEvidence | POST S/uploads; POST S/evidence | Permission for the subject's change | Declared file → handle; association → Receipt |
| getEvidenceContent; removeEvidence | GET, DELETE S/evidence/{id} | View of subject; removal work:manage or attacher | → short-lived delivery; reason → Receipt |
| listHistory | GET S/history | work:view | Subject → history |
| getSummary | GET S/summary | work:view | → due, blocked, exceptions, pending postings |
| getMeasures | GET S/measures | report:view | Client, period → measures, coverage |
| createClientRequest; withdrawClientRequest | POST /clients/{id}/requests; POST /clients/{id}/requests/{requestId}/withdraw | client:request | Arrival or dispatch → Receipt |
| listClientWork; listClientPackages; listClientMeasures | GET /clients/{id}/work, /packages, /measures | client:view | → client projections |
| getClientWork | GET /clients/{id}/work/{workId} | client:view | → one request with progress, quantities, packages, handovers and client message |
| previewImport; commitImport | POST S/imports/preview; POST S/imports | data:import | Kind, content → findings; previewed digest → Operation |
| requestExport; getExport | POST S/exports; GET S/exports/{id}/content | data:export | Dataset, filters, format → Operation; download |
| getCommand | GET /commands/{commandId} | Own command | → Receipt |
| getOperation; cancelOperation | GET /operations/{id}; POST /operations/{id}/cancel | Own, or operations:view or :reconcile | → progress and per-item results |
| getReportSource | GET S/report-source | report:view | Period, grouping, filters → rows and measures |
| getHealth | GET /health | operations:view | → readiness, backlog ages, held items |
| requestWork; updateWorkRequest; withdrawWorkRequest | — | source:request | Source request → Receipt with work reference |
| getWorkOutcome | — | source:request, own source | Work or key → state, outcome, basis, stock status, confirmed quantities, permitted evidence refs, revision, asOf |
| ingestObservation | — | source:ingest | Qualified fact or external-operator report → Receipt |
| applyDisposition | — | data:dispose | Privacy, legal or IAM instruction → per-item disposition |
| runMaintenance; reconcile; relayOutbox | — | operations:reconcile | Bounded scope, checkpoint → counts |
| composeWarehouse | — | Trusted host startup | Ports, resources, contributions → service, readiness, lifecycle |

Every command on a site record also needs view access to that record, except client, source and server-only operations. HTTP uses JSON; `Idempotency-Key` equals `commandId` and `If-Match` carries the revision. Status is 200 or 201 for results, 202 pending or uncertain, 400, 401, 403 or 404 per disclosure, 409, 413, 422 rule violation, 429 and 503. The Receipt, not the status, states certainty. GET changes nothing. Direct and HTTP calls apply the same rules.

### 3.3 Import, export and interchange

- **Import:** versioned Warehouse JSON or CSV with declared columns for areas, bins, rules, expected arrivals and pick demand. Preview validates everything and reports duplicates; commit creates through the ordinary rules, idempotently by external key, with per-row results. History, confirmations, completion and access are never imported as fact.
- **Export:** JSON or CSV (formula injection neutralised) for layout, work, confirmations, packages, handovers, discrepancies and measures, with filters, `asOf` and stated redactions. Downloads are reauthorised and expire after 24 hours.
- **GS1 EPCIS 2.0:** confirmed receiving, packing and handover events may be exported where identifiers support it; incoming events are observations only.
- **External systems:** only through Integrations, with explicit mapping and field direction. Warehouse stays authoritative for its own sites' work.

### 3.4 Events

The outbox publishes `WarehouseSiteChanged`, `WarehouseBinChanged`, `WarehouseWorkCreated`, `WarehouseWorkAssigned`, `WarehouseWorkHeld`, `WarehouseWorkResumed`, `WarehouseWorkCancelled`, `WarehouseWorkClosed` (physical completion, with outcome and basis), `HandlingObserved`, `ReceivingInspected`, `PutAwayCompleted`, `PickCompleted`, `PackCompleted`, `HandoffAcknowledged`, `CountEvidenceSubmitted`, `WarehouseDiscrepancyRaised`, `WarehouseDiscrepancyResolved`, `WarehouseWorkCorrected`, `WarehousePackageMoved`, `WarehouseStockPostingChanged`, `OccupancyRecorded` and `WarehouseDataDisposed`.

Each carries event ID, type and schema version, installation, tenant and owning group, site, client where applicable, aggregate ID and revision, effective and recorded instants, correlation and causation, source reference and changed-field classes: no names, notes, images or worker identity. Delivery is at least once and may be reordered; order is by aggregate revision. Consumers deduplicate and reread through authorised queries. `relayOutbox` replays from a position within retention; gaps are recovered by snapshot queries. A consumer subscribes only within its authorised scope. Warehouse ignores events it caused.

### 3.5 Errors

Stable codes are both input and published code, with message key `warehouse.errors.<subject>.<reason>`, in an [Error Normalisation](../../libraries/error-normalisation/stateless-library-record.md) catalogue (source `warehouse`). Parameters are limited to safe field, limit, expected kind, retry delay and correlation. A refusal has no effect. Severity is `warning` unless stated.

| Code `warehouse.` | Meaning and recovery | Category; retry |
|---|---|---|
| request.invalid | Malformed input; correct the field | invalid; no |
| caller.unknown | No trusted identity or assurance; sign in or step up | unauthenticated; conditional |
| access.denied | Not permitted | forbidden; no |
| resource.missing | Absent or concealed | not_found; no |
| scope.invalid | Missing, mismatched, closed or cross-scope context | invalid; no |
| revision.conflict | Stale revision or lost claim; reload | conflict; conditional |
| command.conflict | Command ID reused differently | conflict; no |
| state.invalid | Action not allowed in this state | conflict; no |
| code.unrecognised | Unknown or ambiguous scan; enter or choose | not_found; conditional |
| item.mismatch | Wrong item, lot, serial, bin or package | conflict; conditional |
| quantity.invalid | Bad quantity, unit, precision or excess | invalid; no |
| capture.required | Lot, serial, expiry, reason or evidence missing | invalid; no |
| bin.unavailable | Restricted, blocked, retired or closed; choose another | conflict; conditional |
| handling.incompatible | Class or incompatibility rule; choose another | conflict; no |
| capacity.exceeded | Known limit exceeded | conflict; conditional |
| completion.unmet | Lines, evidence or hold outstanding | conflict; conditional |
| check.independence | Checker performed the work | forbidden; no |
| offline.stale | Queued entry expired or superseded; review | conflict; no |
| stock.refused | Inventory refused or found a hold or shortage | conflict; conditional |
| source.conflict | Source revision or request key mismatch | conflict; no |
| policy.unmet | Policy or approval absent or unknown | forbidden; conditional |
| evidence.unavailable | File unscanned, unsafe, withdrawn or provider absent | unavailable; conditional |
| retention.held | Hold prevents disposal | conflict; no |
| limit.exceeded | Bound, quota or rate | throttled; conditional |
| provider.unavailable | Required dependency unavailable; severity error | unavailable; yes |
| time.untrusted | Required time unavailable; severity error | unavailable; yes |
| operation.uncertain | Effect unknown; call `getCommand` or read the posting; severity error | unavailable; unknown |
| operation.failed | Unexpected or malformed failure; severity error, no internal detail | internal; unknown |

Another owner's code is mapped to the Warehouse code for the step, keeping a permitted cause reference; raw provider text is never shown.

### 3.6 Accountability and diagnostics

**Audit** events (source `warehouse`, version 1) give actor, executing service, assurance, scope, subject and revision, outcome committed, refused or uncertain, reason code, policy and evidence references, correlation and time, without content.

| Event types `warehouse.` | Risk; capture |
|---|---|
| access.denied; client.request | medium; standard |
| layout.changed; work.cancelled; work.held; discrepancy.resolved; handover.committed; handover.disputed; import.committed | medium; standard |
| work.corrected; work.overridden; check.decided; posting.retried; posting.settled; site.transferred; recovery.acted | high; controlled |
| export.requested; export.downloaded; evidence.disclosed (signature or photograph) | high; controlled |
| data.disposed | critical; critical |

Each definition declares accountability as its purpose, confidential classification and a retention class under Audit's governing policy. The change and its evidence obligation commit together. Override, settlement, site transfer, export, sensitive disclosure and disposal take effect only after Audit accepts custody; other events are retried while work continues. Warehouse history is not Audit evidence, and Audit's permissions govern its retrieval.

**Diagnostic** codes, version 1: `warehouse.lifecycle.ready`, `warehouse.lifecycle.stopped` (info); `warehouse.request.rejected` (info); `warehouse.access.refused`, `warehouse.revision.conflicted` (info); `warehouse.provider.unavailable`, `warehouse.posting.delayed`, `warehouse.external.delayed`, `warehouse.offline.refused`, `warehouse.outbox.delayed`, `warehouse.job.held`, `warehouse.capacity.limited`, `warehouse.evidence.pending` (warn); `warehouse.posting.uncertain`, `warehouse.integrity.failed`, `warehouse.recovery.required`, `warehouse.operation.failed` (error). Attributes are operation, work type, duration, outcome, attempt, count, dependency class and correlation: no codes scanned, names, descriptions, files or credentials. Logging failure reverses nothing and is not logged recursively.

### 3.7 Reporting and discovery

Native `getSummary`, `getMeasures` and filtered queries work alone. The reporting source provides: work by type, state, outcome and priority; lines and quantities (compatible units only); queue age, time to complete and on-time completion; short, over and correction rates; count coverage; discrepancies by type and age; posting status and age; bin use with stated unknowns; and §2.13 measures. Grouping is by site, area purpose, client, work type and day, week or month in the site zone, with `asOf`, coverage and omissions. Per-worker figures are not provided. Access needs `warehouse.report:view` per site.

Search may receive bin codes, work and package numbers, item descriptions and source references with their site and client restrictions, revisions and withdrawals. Results are reauthorised on opening. Exact code lookup needs no Search.

## 4. Roles, permissions and data protection

IAM supplies caller, tenant context, assurance, membership and decisions. Warehouse declares permissions and resource facts and enforces every decision server-side for each operation, field, list, count, scan, file, export, job and event consumption. Missing or unknown identity or authority refuses the request, and access is rechecked for every queued, offline and background effect. Each permission declares its description, risk, view or change effect and permitted scopes (personal, group, tenant; installation only for operations); none is public or guest eligible, and only `client:view` and `client:request` are intended for external grant. Warehouse defines no roles. Typical assignments are operator (layout and work view, perform, raise discrepancies, record handovers), supervisor (create, assign, manage, verify, resolve), site administrator (layout, clients) and client.

| Permission `warehouse.` | Purpose | Risk; constraints |
|---|---|---|
| layout:view; layout:manage | Read; change sites, areas, bins and rules | low; medium |
| clients:manage | Client records | medium |
| work:view; work:create | Read; create work | low |
| work:perform | Claim and perform work | low; claim for changes |
| work:assign; work:manage | Assign; release, hold, cancel, amend | medium |
| work:verify | Independent check | medium |
| work:correct | Correct others' or completed confirmations | high |
| work:override | Pass overridable rules | high |
| handovers:record | Release, accept and acknowledge custody | medium |
| discrepancies:view; discrepancies:raise | Read; raise cases | low |
| discrepancies:resolve | Investigate and resolve | medium |
| postings:view; postings:manage | Read; retry or settle stock postings | low; high |
| client:view; client:request | Own client's projection; requests | medium; bound to client |
| data:import; data:export | Exchange | medium; high |
| report:view | Measures and report source | medium |
| operations:view; operations:reconcile | Health; jobs and reconciliation | medium, no content; high |
| data:dispose | Apply qualified disposal and restriction | critical; verified instruction |
| source:request; source:ingest | Source workloads; trusted producers | medium; bound owner and site |

High permissions require at least AAL2 no more than 15 minutes old for override, correction, settlement, export and site transfer; critical also phishing-resistant. Service identities cannot claim or check work as a person.

Where policy integration is composed, Warehouse supplies operation, scope, revision and facts before release, override, correction, handover, settlement and export; required conditions and Workflow completion must be current and bound to that action, else it is refused or held. Without it no organisational condition applies, and a source-required condition is refused. Warehouse applies no commercial entitlement of its own.

### Security and privacy

Principal risks are cross-tenant or cross-client disclosure through codes, scans, lists, measures or exports; forged or replayed scans, offline entries and external reports; unrecorded diversion of goods; insider correction or settlement; double or false stock posting; malicious labels, files and import content; lost handheld devices; and resource exhaustion. §§2–3 give the controls. In addition: row-level containment in storage; CSRF, output encoding and content security; no fetching of URLs found in scans; authenticated, replay-protected provider input; short-lived sessions and revocation for handhelds; signed, single-object file delivery; TLS and protected storage and backups; secrets held by their owners; no custom cryptography (ADR-0020). If a required control cannot be satisfied the operation is refused.

The tenant's data region applies to records, files, offline data where controllable and backups. Worker activity is personal data: collect only what accountability needs, do not track device location, rank people or make automated decisions about them, and show no per-person performance figures. Counterparty names and signatures are optional unless site policy requires them. Access, correction, restriction, erasure and holds follow qualified Privacy and Legal Compliance instructions and report confirmed, held and unknown results. UK data protection law is the baseline. Apply [OWASP ASVS 5.0.0](../../../RESOURCES.md#owasp-asvs-500) Level 2 with applicable Level 3 controls.

### Standards and compliance

These informed requirements are not certification claims; the operator remains responsible for legal duties.

| Ref | Reference and consequence |
|---|---|
| WSTD-01 identification | [GS1 General Specifications](../../../RESOURCES.md#gs1-general-specifications): GTIN, GLN, SSCC and element strings accepted and produced where configured; GS1 membership is never required for native use |
| WSTD-02 events | [ISO/IEC 19987:2024 (EPCIS 2.0)](../../../RESOURCES.md#isoiec-199872024) for partner exchange; imports carry no authority |
| WSTD-03 quality | ISO 9001 principles: checks, discrepancies, corrective evidence and attributable history |
| WSTD-04 safe handling | [HSE HSG76](../../../RESOURCES.md#hse-hsg76), [HSG136](../../../RESOURCES.md#uk-hse-hsg136), [BS EN 15635:2008](../../../RESOURCES.md#bs-en-15635) for racking damage and inspection, [ISO 45001](../../../RESOURCES.md#iso-450012018) and work equipment, lifting and manual handling duties; Facility, Asset and qualified people keep their decisions |
| WSTD-05 conditional sectors | Food, medicines, hazardous and temperature-controlled goods need qualified rules (for example HACCP, GDP, COSHH) through Legal Compliance before the affected handling is enabled |
| WSTD-06 secure and private | OWASP ASVS, ISO/IEC 27001 and 27701 practice and ICO guidance on monitoring at work |
| WSTD-07 accessible | [WCAG 2.2](../../../RESOURCES.md#wcag-22) AA, BCP 47, CLDR and ECMA-402; manual alternative to every scan |
| WSTD-08 resilient | Continuity and supply-chain security principles (ISO 22301, ISO 28000), exact units and verifiable recovery |

## 5. Dependencies and composition

Apply ADR-0001, 0002, 0003, 0005, 0006, 0009, 0011, 0012, 0016, 0017, 0018, 0019, 0020, 0021 and 0022. Providers are host-bound through published contracts. No artefact that Warehouse calls requires Warehouse; Logistics, Manufacturing and other consumers call Warehouse, never the reverse.

| Dependency | Interface | Required or optional | Use; when unavailable |
|---|---|---|---|
| iam-integration | caller-resolution, access-decision-port, rights-manifest, background-task-registration | Required | Identity, decisions, permissions, delegated background work; refuse |
| authorisation | access-decision, access-scope-query | Required | Eligibility of named people, authorised sites and clients; refuse affected operation |
| clock | current-time, temporal-validation, time-zone-interpretation | Required | Time, days and expiry; refuse time-dependent changes |
| uuid-generator | generate-uuid | Required | Identifiers; refuse creation |
| configuration | setting-declaration, effective-settings | Required | Settings; refuse affected changes |
| error-normalisation | normalise-error | Required | Safe errors; generic fallback |
| audit | evidence-intake | Required | Accountability; §3.6 holds and retries |
| inventory | stock-position, stock-reservation, stock-movement, stock-reconciliation, stock-operations | Optional; required for `inventory` stock mode | Positions, postings, counts, stock tags, carriers, conversion. Outage: record physical work, keep postings pending, refuse steps needing a current stock answer |
| product | product-query | Optional | Item identity, units, packaging, tracking, handling class and kit definition; otherwise manual lines. Product-bound work holds if its item cannot be verified |
| facility | passage-eligibility | Optional | Zone eligibility; unknown holds linked work |
| integrations | provider-operation, callback-intake | Optional; required for external sites | Send and reconcile external work; external site pauses |
| storage; content-security | staged-transfer, file-delivery, file-deletion; assessment-request, eligibility | Optional, both for files | Photographs, signatures, documents; notes remain and required file evidence blocks completion |
| policy; workflow | policy-evaluation; approval-outcome, procedure-requirement-evidence | Optional; workflow where policy needs approval | Hold the governed action |
| notifications | notice-intake | Optional | Assignment, hold, rejected posting, discrepancy and client status notices carrying only reference, type and link, rechecked for access before sending; screens show the same |
| scheduler | schedule-registration, execution-reconciliation | Optional | Timed dispatch; host worker |
| message-queue | message-handoff | Optional | Event delivery; outbox retained |
| privacy; legal-compliance | disclosure-constraint, retention-coordination; qualified-constraint, hold-instruction | Optional where obligations apply | Unknown mandatory constraint holds affected handling, disclosure or disposal |
| logging; observability | diagnostic-intake; signal-intake | Optional | Diagnostics and metrics; no business effect |
| ui; theme-manager | component-library; effective-theme | Required for the GUI only | Headless unaffected |
| Persistence | PostgreSQL-compatible store | Required | Records and outbox; never substitute memory or browser storage |

Search, Reporting and Help receive contributions without a runtime dependency. Order, Logistics, Manufacturing, Quality, Asset, Booking and Location exchange information through `requestWork`, `ingestObservation`, events and references. Billing and Accounting read measures. None is called by Warehouse.

### Configuration

Settings resolve installation → tenant → group → site, the more specific permitted value applying; hard limits, safety rules and policy prevail. Configuration owns values, revisions, authorised editing and its interface; `warehouse.layout:manage` and Configuration's permission govern site values. Changes apply prospectively to new work. No setting holds a secret; provider settings hold binding references. Invalid or unavailable settings refuse dependent changes and never fall back to a weaker rule.

| Setting `warehouse.` | Type / default | Constraints |
|---|---|---|
| defaultZone | IANA zone / UTC | New sites |
| claimIdleMinutes | integer / 240 | 15–1,440 |
| offlineMaxMinutes | integer / 60 | 0 disables; up to 480 |
| checkRequired | set of work types / empty | Adds to source requirements |
| blindCount; independentRecount | boolean / true; true | Per site |
| allowOverReceipt | boolean / false | Per site |
| stockPostingBy; stockPostingWhen | warehouse or source / warehouse; completion or handover / completion | Default for new work |
| autoFollowOn | boolean / true | Per site |
| handoverEvidence | none, name, signature or photograph / name | Required for outward handover |
| ssccPrefix | digits / absent | Valid licensed GS1 company prefix; check digit generated, serials never reused |
| retentionDays | integer / 2,190 | 1–36,500; reductions apply prospectively |
| evidenceRetentionDays | integer / 365 | 1–36,500 |
| maxAttachmentBytes; allowedMediaTypes | 10,485,760; images and PDF | Up to provider limit; no executable content |
| maxOpenWork | integer / 100,000 | Per site; lowering removes nothing |

### Composition and operation

One documented composition call supplies ports, storage and selected contributions within ADR-0012's 50-line host budget, including the Nuxt adapter. Warehouse publishes operations, events, errors, permissions, settings, timed-work descriptors, help, messages and optional components, a root `CONTRACT.md` sufficient for independent use, infrastructure requirements under ADR-0012 and a `STORAGE-REGISTER.md`.

The host supplies a scoped database with separate migration and runtime identities and the workers for timed jobs; files and message delivery come through their owners. Startup validates settings, providers, schema version and permission registration before admitting work. Readiness is reported per operation group and site mode as ready, degraded or unavailable, with backlog age for postings, external work and outbox. Shutdown stops admission, finishes or checkpoints claimed jobs and releases connections. Operators retry and reconcile through public operations, never by editing storage. Upgrades use additive contracts and checkpointed, verified migrations; open work survives upgrade, incompatible versions are refused, events and exchange formats are versioned and deprecated operations remain for one major version with a documented migration.

**Technology policy (WLIB-01–05):** maintained, commercially permissive public-source dependencies, reviewed for each release and its transitive licences and security; platform facilities reused rather than duplicated; vendor detail behind replaceable ports; no open-core or proprietary mandatory component; no extra cache, search, graph or warehouse system as a required authority. Preferred, subject to that review: [PostgreSQL](../../../RESOURCES.md#postgresql) with [`pg`](../../../RESOURCES.md#node-postgres--pg) and, if needed, [Kysely](../../../RESOURCES.md#kysely); [Zod](../../../RESOURCES.md#zod); [bwip-js](../../../RESOURCES.md#bwip-js) for labels; [`@zxing/browser`](../../../RESOURCES.md#zxingbrowser) for camera decoding.

### Quality cooperation

Supply qualified receiving work, line confirmation, actual counted quantity/condition and committed custody, with Inventory receipt separately attributed when present. Accept a qualified Quality finding/disposition through existing source observation handling; never treat it as a physical work or stock confirmation. The canonical minimum exchange shape, source mapping, failure semantics and independent acceptance obligations are in [Quality — qualified cross-owner exchange](../quality/capability-record.md#qualified-cross-owner-exchange-compatibility-1). This is conditional information exchange under the existing ownership and public interface families, not a required runtime dependency, new permission or change to an existing consumer contract.

## 6. Presentation, help and internationalisation

The workspace is optional, reusable and built only on §3, following the [Presentation Standard](../../standards/presentation-standard.md), shared UI and Theme Manager. The host mounts routes (default `/warehouse`), navigation and identity and supplies people and group pickers from IAM-owned components. Settings are edited in Configuration's workspace, sharing in IAM's and reports in Reporting's.

### Screens

| Screen / route | Content and interaction | Operations |
|---|---|---|
| Overview `/warehouse` | Site selector; first-time setup; due, unclaimed, held and exception counts; pending and rejected postings | listSites, getSite, getSummary |
| My work `/warehouse/me` | Claimed and assigned work, scan to start, one step at a time, waiting-to-sync list | listWork, resolveScan, claimWork, startWork, confirmLine, completeWork |
| Queue `/warehouse/work` | Filters by type including receiving, picking and counting; new work; assign, batch, release, hold | listWork, createWork, moveNow, work and batch operations |
| Work `/warehouse/work/{id}` | Header with type, number, state, outcome and stock status; lines with expected and confirmed; suggestions; evidence; history; check | getWork, getSuggestions, listHistory and work operations |
| Packages and handover `/warehouse/dispatch` | Staged packages, contents, labels, handover with evidence and acknowledgement or dispute | package, label and handover operations |
| Locations `/warehouse/locations` | Site setup, status and transfer; area and bin tree and table, status, rules, known use, bulk create, labels | site, layout and label operations |
| Exceptions `/warehouse/exceptions` | Discrepancies and postings with observed facts, owner result and permitted next step | discrepancy and posting operations |
| Clients `/warehouse/clients` | Client records and incoming requests to accept or decline | listClients, saveClient, listWork, releaseWork, cancelWork |
| My goods `/warehouse/client` | For clients: request arrival or dispatch, follow status, packages, handovers and measures | listMyClients, getClientWork and other client operations |
| Data `/warehouse/data` | Import preview and results, export, measures | import, export, operation and measure operations |
| Operations `/warehouse/operations` | Readiness, held jobs and backlog; no business content | getHealth, getOperation, cancelOperation |

Embeddable components are "work for this record", work detail, package status and the client view, each independently authorised. "Work for this record" is a compact list of number, type, state and stock status that opens the work detail. A representative host adds **Capabilities → Warehouse**; its unauthenticated test mode is never a production configuration.

### Navigation and adaptation

Layout follows the width of the workspace's container, not the device: **narrow** below 768 CSS pixels, **medium** 768–1,199 and **wide** 1,200 or more. Every authorised function is available at every width.

- Medium and wide: the heading (screen name, site selector, primary action) sits above one row of labelled, icon-led section links with the current one marked. **Scan** sits beside the site selector.
- Narrow: a bottom bar holds **My work**, **Queue**, **Scan** and **More**; More lists the remaining sections. While a work step is open the bar gives way to the step's actions, with a visible Back.
- Only permitted sections appear. A person with only client access sees only My goods. A person opens on My work if they may perform work, otherwise Overview. The chosen site, filters and sort are remembered for the signed-in session and discarded on sign-out or a change of account or tenant.
- **Scan** resolves any code for the site and opens what it identifies; it changes nothing by itself.

| Section (icon meaning) | Primary action | Narrow | Medium | Wide |
|---|---|---|---|---|
| Overview (dashboard) | Continue setup, then Open queue | Stacked counts | Two columns | Four counts, then two panels |
| My work (ticked clipboard) | Resume, or Claim next | One card per work | Cards beside the open step | List, open step beside it |
| Queue (list) | New work | Cards | Table with fewer columns | Full table, detail panel on selection |
| Packages and handover (box) | Start handover | Cards, scan-led | List beside the handover | Three columns: staged, handover, evidence |
| Locations (grid) | Add bins | Area list, then bins, then bin | Tree beside table | Tree, table and bin panel |
| Exceptions (warning triangle) | Resolve, on an open case | Cards, then case | List beside case | Table beside case |
| Clients (building) | Add client; Accept on a request | Requests, then clients | List beside record | Requests and clients side by side |
| My goods (box with person) | New request | Cards | List beside request | Table beside request |
| Data (arrows in and out) | Import | Stacked | Stacked | Import and export beside measures |
| Operations (pulse line) | Refresh | Stacked | Stacked | Table |

Work has no section of its own: it opens from the list that led to it and Back returns there with filters and position kept. Its primary action follows its state: Release, Claim, Start, Confirm, Complete or Accept. Narrow shows lines first, with details, evidence and history below; medium and wide put lines on the left and facts, suggestions, evidence and history in a side panel.

### Lists and defaults

| List | Columns, in order | Default filter and order | Other controls |
|---|---|---|---|
| Queue | Number, type, state, stock, priority, due, lines done of total, claimant, client | Released, in progress, held and awaiting check; queue order (§2.6) | Drafts and Finished views; filters of §3.1; sort by due, updated or number; select to assign, batch, release or hold |
| My work | Number, type, next place, lines done, due | Held by me, then assigned to me; queue order | Claim next takes the first permitted released work |
| Bins | Code, area, status, classes, known use, contents count | Not retired; code | Filter by area, status, class |
| Staged packages | Code, client, destination, weight, place | Not handed over; oldest first | Filter by client, place |
| Exceptions | Type, subject, raised, age, assignee, status | Open and investigating, rejected and unknown postings; oldest first | Filter by type, assignee |
| Client requests | Number, kind, their reference, wanted date, status | Not finished; wanted date | Finished view; search by number or reference |

A card shows the first four columns as title and labels, then the rest as label and value. Column headings and filters use the same words as the detail view. The Client column and filter appear only where the site has clients. Lists load more on request and keep position.

### Visual design

Warehouse uses the [shared visual language](../../standards/presentation-standard.md#22-shared-visual-language) and only Theme Manager's published colour, type, spacing and radius roles; it defines no palette or font. Within them:

- Hierarchy is screen heading, then record title, then values, then labels. On a work step the bin code and quantity are the largest text on screen, in tabular figures, with the unit beside the quantity.
- Records sit in a rounded workspace with even spacing; comfortable density is the default, with compact tables available at wide widths. Passive badges are pills; actions are buttons.
- Empty states show the section icon, one sentence and the action that fills it. Loading keeps the layout's shape. No decorative imagery or motion that delays input.

| Tone | Used for, always with words and an icon |
|---|---|
| Neutral | Draft, cancelled, prepared, retired, settled elsewhere, active bin |
| Info | Released, in progress, pending owner, released or accepted custody, investigating |
| Success | Completed as requested, stock confirmed, acknowledged, resolved, correct scan |
| Warning | Held, short, over, with exceptions, partial or unknown stock, restricted bin, urgent, open discrepancy, waiting to sync |
| Error | Rejected posting, blocked bin, disputed handover, refused scan or command |
| Notification | Awaiting check, client request awaiting acceptance |

### Handheld work and journeys

Handheld work shows where to go, what to handle, how much and the single next action in thumb reach, with 48 × 48 CSS pixel targets, a persistent site and connection indicator and scan focus that does not take over manual entry. A correct scan gives immediate recognition; a wrong one says what was expected and allows retry, manual entry or raising a problem without losing the step. Quantities are entered, never silently repeated from the previous line. "Short" and "Problem" are always reachable. Sound or vibration only supplements visible feedback.

| Journey | What the user does |
|---|---|
| Receive | Choose an arrival or start blind, scan or enter each item, count and condition, review differences, complete; put-away appears |
| Put away | Scan goods, see the suggested bin and why, scan the bin, confirm |
| Pick and pack | Claim, follow bins in order, confirm or report short, pack, weigh, print label, stage |
| Hand over | Scan packages against the list, record counterparty and required evidence, confirm |
| Count | Walk the bins, scan and enter what is there, submit |
| Resolve | Open the exception, compare instruction, observation and owner result, act with a reason |

After completing work the next permitted step is offered: follow-on work, the next claimed work, or My work. Each step says what to do in one line ("Go to A-03-2, then scan the bin"), so no training is needed to find the next action.

Lists become single columns on narrow widths; tables scroll only inside labelled regions. Every view distinguishes loading, empty (saying why and what next), filtered-empty, partial, stale, offline, denied, unavailable, pending, uncertain, conflict and success. Validation appears beside fields with a focused summary; a conflict shows current values and keeps input for deliberate reapplication. Cancel, override, settle, retire, transfer and import show their effect and ask for confirmation; routine confirmations do not. Show only permitted actions, with safe reasons for an expected unavailable one; the server decides regardless. Changing account, tenant or site discards cached content, selections and late responses. Meet WCAG 2.2 AA in light, dark and high-contrast modes with keyboard, touch and screen reader, announced scan results, reduced motion, right-to-left and reflow at 320 CSS pixels.

### First-time setup

With no site, a person with `warehouse.layout:manage` sees **Set up your warehouse**; others see "No warehouse is shared with you yet" and who to ask in general terms. The checklist is derived from records, so it can be left and resumed, and can be hidden:

1. Create a site: name, time zone, ownership scope. Own operation and no stock posting are preselected.
2. Add areas; receiving and storage are suggested.
3. Add bins from aisle, bay and level ranges, with a preview of the codes.
4. Print bin labels (optional).
5. Share the site with people, in IAM's workspace (optional).
6. Connect Inventory accounts, where Inventory is composed (optional).
7. Create the first arrival.

`getSite` supplies the area, bin and work counts and stock mode that readiness needs.

### Client view

A client chooses one of their clients at a site (the choice is hidden when there is only one) and sees their requests. **New request** asks for arrival or dispatch, items with description, quantity and unit, wanted date, their reference and a note; a review step shows what will be sent. A request shows a dated progress line, expected and confirmed quantities, packages and handovers, and nothing about bins or workers. Clients can withdraw a request until work starts and cannot acknowledge handovers.

| Work state | Client wording |
|---|---|
| draft | Requested — awaiting acceptance |
| released | Accepted |
| inProgress, awaitingCheck | In progress |
| held | On hold |
| completed | Completed, with "short", "over" or "with exceptions" where applicable |
| cancelled | Declined (never accepted), withdrawn or cancelled, with any message written for the client |

### Wireframes

The wireframes fix content, order and grouping, not pixel sizes, colours or wording. `[ ]` is a button, `( )` a choice and `< >` an input. Section links and Scan appear on every wide screen as in the Overview and are not redrawn.

My work and a pick step, narrow:

```text
+--------------------------------+  +--------------------------------+
| My work          North site v  |  | < Back   Pick W-1042     2 of 5|
| Online                         |  | North site · Online            |
|                                |  |                                |
| [ Resume W-1042              ] |  | Go to                          |
|                                |  |   A-03-2                       |
| W-1042  Pick      Due 14:00    |  | Blue widget 40 mm              |
| Next: A-03-2      1 of 5 lines |  |   6  each                      |
|                                |  |                                |
| W-1050  Put away               |  | < Scan or type bin           > |
| Next: REC-01      0 of 2 lines |  | < Quantity picked            > |
|                                |  |                                |
| [ Claim next ]                 |  | [ Confirm                    ] |
|--------------------------------|  | [ Short ]          [ Problem ] |
| My work  Queue  Scan  More     |  +--------------------------------+
+--------------------------------+
```

A wrong scan, a blind count and a queued confirmation, narrow:

```text
+--------------------------------+  +--------------------------------+
| (!) That is bin A-03-1.        |  | Count W-1077 · bin B-01-1      |
|     Expected A-03-2.           |  | Offline — 2 waiting to sync    |
|                                |  |                                |
| < Scan or type bin           > |  | < Scan or type item          > |
| [ Problem ]                    |  | < How many are there?        > |
|                                |  | Condition (good)( )( )         |
| Step and entries are kept.     |  |                                |
|                                |  | [ Add ]                        |
|                                |  | Added: Blue widget  12         |
|                                |  |   Waiting — not recorded       |
|                                |  | [ Submit count: needs signal ] |
+--------------------------------+  +--------------------------------+
```

Overview before and after setup, wide:

```text
+----------------------------------------------------------------------+
| Set up your warehouse                              [ Continue setup ]|
| (done) Create site   (done) Add areas   (next) Add bins              |
| Print labels · Share · Connect stock · First arrival       [ Hide ]  |
+----------------------------------------------------------------------+
+----------------------------------------------------------------------+
| Overview          North site v   [ Scan ]             [ Open queue ] |
| Overview  My work  Queue  Packages  Locations  Exceptions  More      |
|----------------------------------------------------------------------|
| [ Due today 14 ] [ Unclaimed 6 ] [ Held 2 ] [ Exceptions 3 ]         |
|                                                                      |
| Needs attention                   | Stock postings                   |
| W-1031 held: bin blocked          | 4 pending                        |
| Shortage on W-1038                | 1 rejected  [ View ]             |
+----------------------------------------------------------------------+
```

Queue, wide, with a selected row:

```text
+----------------------------------------------------------------------+
| Queue             North site v   [ Scan ]               [ New work ] |
| (Active) Drafts  Finished   < Type > < State > < Claimant > < More > |
|--------------------------------------------------+-------------------|
|   Number  Type   State       Stock     Pri  Due  | W-1042  Pick      |
| x W-1042  Pick   In progress Pending   High 14:00| In progress       |
| x W-1043  Pick   Released    Pending   High 15:00| 1 of 5 lines      |
|   W-1050  Put    Released    Pending   Norm  --  | Lines, history    |
|   W-1031  Move   Held        Pending   Norm  --  | [ Open ]          |
|--------------------------------------------------+-------------------|
| 2 selected   [ Assign ] [ Batch ] [ Release ] [ Hold ]               |
+----------------------------------------------------------------------+
```

Work detail, wide:

```text
+----------------------------------------------------------------------+
| < Queue   Receive W-1060                                  [ Accept ] |
| Awaiting check · Short · Stock not yet confirmed        [ Reject ]   |
|----------------------------------------------+-----------------------|
| Item           Expected  Confirmed  Place    | Client  Acme          |
| Blue widget    22 each   20 each    REC-01   | Due     22 Dec 14:00  |
|   Short 2: not found          [ Exception ]  | Evidence  1 photo     |
| Red widget      5 each    5 each    REC-01   | History               |
|                                              | 13:40 counted         |
+----------------------------------------------+-----------------------+
```

Packages and handover, and locations, wide:

```text
+----------------------------------------------------------------------+
| Packages and handover   North site v               [ Start handover ]|
|----------------------+---------------------------+-------------------|
| Staged               | Out to: <counterparty>    | Evidence          |
| P-0007  Acme  12 kg  | < Scan package          > | < Name          > |
| P-0008  Acme   4 kg  | (ok) P-0007               | [ Add photo ]     |
|                      | (--) P-0008 not yet       | [ Release 1 ]     |
+----------------------+---------------------------+-------------------+
+----------------------------------------------------------------------+
| Locations               North site v   [ Print labels ] [ Add bins ] |
|------------------+-------------------------------+-------------------|
| v Storage        | Code    Status   Use          | A-03-2            |
|     Aisle A      | A-03-1  Active   40% weight   | Active            |
|     Aisle B      | A-03-2  Active   Unknown      | Rules, contents   |
| > Receiving      | A-03-3  Blocked  --           | [ Change status ] |
+------------------+-------------------------------+-------------------+
```

Exceptions and clients, wide:

```text
+----------------------------------------------------------------------+
| Exceptions              North site v   < Type > < Assignee >         |
|----------------------------------+-----------------------------------|
| Shortage   W-1060   1 h   Open   | Instructed  22 each               |
| Rejected   W-1038   2 d   Open   | Observed    20 each               |
| Damage     P-0004   3 d   Invest.| Stock owner: not yet confirmed    |
|                                  | < Resolution v >  < Reason      > |
|                                  | [ Resolve ]                       |
+----------------------------------+-----------------------------------+
+----------------------------------------------------------------------+
| Clients                 North site v                   [ Add client ]|
|------------------------------------+---------------------------------|
| Requests awaiting acceptance       | Clients                         |
| W-1090  Acme  Dispatch  23 Dec     | Acme      3 open                |
| [ Accept ]  [ Decline ]            | Borough   0 open                |
+------------------------------------+---------------------------------+
```

My goods, narrow:

```text
+--------------------------------+  +--------------------------------+
| My goods           Acme v      |  | < Back   New request           |
|                                |  | (Arrival)  ( ) Dispatch        |
| [ New request                ] |  | < Item                       > |
|                                |  | < Quantity >  < Unit         > |
| W-1090 Dispatch   23 Dec       |  | [ Add another item ]           |
| Requested — awaiting           |  | < Wanted date                > |
| acceptance        [ Withdraw ] |  | < Your reference             > |
|                                |  | < Note                       > |
| W-1071 Arrival    20 Dec       |  |                                |
| Completed, short               |  | [ Review request             ] |
+--------------------------------+  +--------------------------------+
```

Data and operations, wide:

```text
+----------------------------------------------------------------------+
| Data                    North site v                       [ Import ]|
|------------------------------------+---------------------------------|
| < Kind v >  < Choose file >        | Measures  < Period v >          |
| Preview: 48 ready, 2 with errors   | Completed on time   92%         |
| Row 7: unknown bin  [ Import 48 ]  | Short lines          3          |
| Export < Dataset v > < Format v >  | Coverage: 1 bin unknown         |
|                       [ Export ]   |                                 |
+------------------------------------+---------------------------------+
+----------------------------------------------------------------------+
| Operations                                                [ Refresh ]|
| Stock posting    Degraded   oldest 12 min   4 waiting                |
| Outbox           Ready      --              0 waiting                |
| Import job 31    Running    40 of 200                     [ Cancel ] |
+----------------------------------------------------------------------+
```

Once a file is previewed, **Import N** is the screen's primary action. Widths not drawn follow the adaptation table.

### Help

Warehouse supplies native en-GB help under ADR-0011 through the host's single help entry, filtered by access. Context IDs are `warehouse.overview`, `.setup`, `.myWork`, `.queue`, `.work`, `.dispatch`, `.locations`, `.exceptions`, `.clients`, `.clientGoods`, `.data` and `.operations` for screens, and `.scanning`, `.receiving`, `.picking`, `.counting`, `.handover`, `.stockStatus`, `.offline`, `.safety`, `.external` and `.errors` for topics. Cover each journey, state and stock status, short and damaged goods, blind counting, offline and uncertain results, handling rules, client access, retention and recovery. Client topics exclude internal procedures. Essential instructions remain without Help. Developer documentation in `CONTRACT.md` covers modes, operations, idempotency, source requests, posting arrangements, events, composition and failure behaviour.

### Internationalisation

Warehouse owns message families `warehouse.screen.*`, `.action.*`, `.field.*`, `.state.*`, `.stock.*`, `.reason.*`, `.status.*`, `.validation.*`, `.errors.*`, `.notice.*`, `.label.*`, `.accessibility.*` and `.empty.*`, covering all visible, printed and announced wording with typed parameters (count, quantity, unit, date, instant, permitted code or number, correlation) and plural forms. en-GB is complete and the fallback; host locale selection and overrides apply. Dates, numbers and units use CLDR and ECMA-402 in the site's zone, with the zone shown where it differs from the viewer's. Stored codes, quantities and user-entered or item content are not translated; Warehouse needs no Localisation service.

## 7. Acceptance criteria

| Gate | Outcome / requirement | Acceptance condition |
|---|---|---|
| G2 | Standalone use, §§1, 2.2–2.5 | With no optional provider: create a site and bins, receive, put away, pick, pack, hand over, count and resolve a discrepancy; no stock is claimed |
| G2 | §2.1 isolation | Across tenants, groups, personal and parent scopes, sites and clients, direct IDs, codes, scans, lists, counts, measures, events, files and exports disclose nothing unauthorised; assignment and labels grant nothing |
| G2 | §§2.3–2.4, 2.16 | Every transition and rule behaves as specified; 20 of 22 received records 20 and a shortage; concurrent claims and confirmations give one consistent result; replay changes nothing; cancelled picks produce put-back work |
| G2 | §§2.6–2.8, 2.14 | Suggestions are deterministic and respect rules; unknown capacity is not zero; blind counts leak no expected figure through any interface; incompatibility, weight and blocked bins cannot be overridden; a package cannot be in two places or handovers |
| G2 | §2.9 | No physical event is posted twice; rejected, unknown, partial and settled-elsewhere postings stay distinct from physical completion; source-posted work causes no Warehouse posting |
| G2 | §§2.10–2.13 | Request keys are idempotent; a source and a client see only their own; late and contradictory external reports and stale offline entries are not silently applied; measures reconcile with placement history and corrections |
| G2 | §2.15 | Departure, erasure, holds, closure and disposal produce the stated results without losing retained evidence or enabling repeats |
| G2 | §§3–4 | Every operation and route maps to its permission and behaves identically when called directly; each error and uncertain outcome is reachable; import and export round-trip supported fields and report losses |
| G2 | §6 | Screens match the wireframes' content, order and grouping and the list defaults at narrow, medium and wide widths; setup can be completed from an empty installation without Help; client wording and tones match their tables |
| G2 | §6 | Every screen and journey works by keyboard, touch, pointer and scanner with all states; messages and help are complete; the core runs without GUI packages |
| G3 | Independent consumption | A consumer integrates from `CONTRACT.md` alone within the composition budget against real PostgreSQL and required providers, with each optional provider present and absent |
| G3 | §§2.16–2.17 | Targets met at the reference workload; limits refuse safely; crash before and after commit, provider and Audit outages, lost responses and restore leave no lost or duplicated work or postings |
| G3 | Security and accessibility | Negative-path, direct-invocation, cross-client, lost-device and ASVS evidence; WCAG 2.2 AA with manual assistive-technology and visual review at 320–1920 pixels |
| G3 | Traceability | Requirement↔operation, route↔operation, operation↔permission, GUI action↔operation and dependency↔contract verified in both directions |
| G3 | Usability and visual quality | At least five representative operators, five supervisors and five clients complete their journeys after a brief introduction with 90% of attempts successful; a routine confirmation takes one scan and at most one action; everyone distinguishes picked from stock-confirmed and queued from recorded. Recorded owner visual approval covers handheld, tablet and desktop in light and dark modes |
| G4 | Stock journeys | With real Inventory and Product: receipt, put-away, reserved pick, issue at handover, transfer, return, blind count with Inventory adjustment and simple kitting; rejection, hold and timeout reconcile without double posting |
| G4 | Composed journeys | Logistics and Manufacturing request work and read qualified outcomes without treating them as delivery or production; Facility closure holds work; an external operator site reconciles; membership removal stops access and frees claims |

No material conceptual decision remains open. Operator-specific legal qualification, sector rules, providers and devices are selections the host makes before enabling the affected operations; until then they are refused as specified.
