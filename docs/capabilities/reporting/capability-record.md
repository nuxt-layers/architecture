# Reporting

Reporting enables authorised people and services to define, run, view, refresh, export and distribute qualified analytical reports without transferring ownership of the information being reported.

## 1. Purpose and ownership

Reporting is a platform capability with a framework-independent core and optional Nuxt presentation. It owns report definitions and revisions, approved measures and templates, source bindings, executions, derived results and snapshots, analytical provenance, schedules and distribution plans, recipient-specific delivery attempts, generated report references and its committed events. Authors turn approved facts into repeatable measures; viewers compare periods and investigate results; managers distribute authorised outputs; operators investigate execution, capacity and source availability. Consumers may embed reports without implementing analytical logic or gaining source authority. The host supplies composition, infrastructure, policy and navigation; Reporting owns the reusable reporting journey.

The source owner retains authoritative facts, corrections, native queries, native CSV/JSON exports and disclosure decisions. Reporting neither changes source transactions nor establishes their success, approves or certifies outcomes, decides entitlement, assesses charges or produces authoritative accounting statements. Accounting owns financial reporting on its approved accounting basis; Reporting may analyse authorised Accounting facts without redefining recognition, valuation or reconciliation. Audit owns accountable evidence; Logging owns diagnostics; Observability owns measurements and traces; Search owns reusable discovery. Storage holds bytes; Export renders documents; Scheduler executes registered tasks; Workflow owns procedures; delivery providers own transport. Reporting retains its own results and decisions, not copies of these authorities' state machines.

Apply the [Architecture Standard](../../standards/architecture-standard.md), [Capability Standard](../../standards/capability-standard.md), [Information](../../architecture/information.md), [Persistence](../../architecture/persistence.md) and [responsibility boundaries](../../architecture/responsibility-boundaries.md). No private cross-owner access, shared business schema, host-owned reporting logic or mandatory reverse dependency from a source to Reporting is permitted.

## 2. Functional design and lifecycle

<a id="2-native-service-release-scope-and-lifecycle"></a>

**REP-01 — initial release.** Provide authorised on-demand, single-source reports and curated built-in templates, with safe, parameterised counts, totals, grouped measures, trends, tables and charts. Support manual definition, execution, retrieval and refresh headlessly. The selected source, durable Reporting store and security authorities are prerequisites, not optional substitutes. Deferred execution, scheduled distribution, retained exports, formatted documents, external BI and GUI are separately enabled modes. Arbitrary SQL, unrestricted formulas, user-authored joins and cross-tenant benchmarking are excluded. Cross-source reconciliation and cross-tenant benchmarking are outside the approved scope. A dashboard may display independently executed reports from different sources without combining their facts or implying a common population.

### Definitions and execution

A trusted source publishes a versioned projection declaration with approved purposes, fields, dimensions, measures, populations and retrieval semantics. Reporting validates registration and runtime availability. Supply curated platform templates when their source contracts are available and tenant templates derived from authorised definitions. Editors create or clone a draft, validate, preview, revise and publish. A template never grants data access. A preview is transient, subject to the same authority, suppression and interactive limits; it cannot publish, export or retain a result. Publishing requires a validated revision and current source/schema/policy compatibility. Published revisions are immutable; changes create a new draft revision. New runs use the current revision unless an eligible historical revision is explicitly selected. Withdrawal stops new runs and pauses bound plans; retirement is terminal. Delete unpublished drafts only; published history follows lawful disposition.

Definitions specify approved named parameters, measures, dimensions, filters, period and display. Reject unknown keys, implicit coercion, incompatible operators, invalid date ranges, unsafe combinations and unbounded requests. Supported filters are source-declared equality, inequality, ordered comparison, range, membership and null tests with bounded conjunction/disjunction. No arbitrary expressions, SQL, unrestricted formulas, user code or unapproved field paths. Apply source row/field eligibility before aggregation, not post-filtering an unrestricted population.

| Measure | Calculation |
|---|---|
| Count | Count eligible facts at declared grain; distinct count requires an approved stable identity. Deduplicate identity/revision; missing identities are not distinct facts. Complete empty population = zero. |
| Sum, minimum, maximum | Exact compatible values, separately by currency/unit. Missing values excluded and counted as missing. Empty sum is zero only with complete coverage and source-defined additive zero; empty extrema undefined. |
| Average, ratio, weighted average/rate | Average = sum / known eligible values. Ratio uses qualified numerator and denominator of same declared grain, period and population; zero/unknown denominator gives undefined. Weighted measure requires source-defined weights. Never average averages. |
| Trends and period comparison | Compare like-for-like metric, grain, population and unit, preserving cutoff/coverage. Absolute change and percentage change only when comparable; percentage undefined at zero baseline. Calendar buckets day, ISO Monday week, month, quarter and year in selected zone; label incomplete buckets. |
| Groups, rank, totals | Group only declared dimensions; explicit unknown/null bucket. Compute non-additive totals from eligible base facts, never sum distinct counts or ratios. Top-N ranks after authorised grouping and suppression; disclose omitted groups and totals coverage. Stable sort with dimension key tie-break. |

Measure declarations fix grain, units, scale, rounding, null/correction and additive semantics. Exact decimal arithmetic; round final values half-even to declared scale unless source requires a specific rule. Conversion only with approved source-provided rates/basis; Reporting does not supply exchange rates or determine recognition. Distinguish counters, resets, deltas, durations and snapshots. Charts consume the same values as tables (table, bar or line); no hidden calculation.

A run binds published revision, typed parameters, caller/delegation, purpose, source, period, applicable policy/settings and disclosure scope. Read one consistent snapshot or bounded batches at a watermark. Reject conflicting identity/revision or incompatible generation. Immediate runs commit before returning; deferred runs commit queued acceptance before returning a reference. Partial results require explicit allowed-partial intent, safe meaningful remaining coverage and disclosed omissions. Distinguish empty, zero, undefined, missing, stale, incomplete, suppressed, unavailable and unknown.

| Transition | Rule |
|---|---|
| requested → queued/running | Validate, authorise and durably admit one logical run. |
| queued → running | Exclusive bounded claim with fencing revision; recheck current authority. |
| running → completed/partial | Commit at most one eligible result atomically with state/event; cancellation or stale claim prevents publication. |
| queued/running → cancelled/failed | Cancellation fences publication; known failure records safe reason, no result. Unknown commitment enters uncertain. |
| uncertain → known | Inspect durable state/source/provider receipt using same logical request; retry only proven safe, or remain uncertain. |
| completed/partial → stale/invalidated/restricted/expired/withdrawn result | Separate historical run outcome from current eligibility. Stale explicitly labelled only if current disclosure permits; restricted/expired/withdrawn inaccessible. |

Refresh creates a linked new run; explicit retry of a known failed run creates a new linked request. Automatic retries retain same run and fence obsolete workers. Identical request replay returns the same outcome after reauthorisation; different intent conflicts. Coalesce work only for matching inputs and disclosure partition. Corrections/restrictions/withdrawals invalidate affected derived records and checkpoints on receipt; verify current source revision and access before every release even if events are delayed. Rebuild from consistent snapshot on unresolved gap. Preserve lawful as-observed history separately from corrected results; no fabricated history.

Viewers pin reports and save personal parameter/filter/display choices without changing definitions or grants. A dashboard shows independent report cards, latest eligible result, time, quality and refresh action. Drill-down is a new source-authorised bounded read using selected group, original filters and approved detail fields; require distinct permission, current consistency and non-inference. Saved views and pins are scoped; inaccessible references become unavailable without leaking names.

### Analytical information model and persistence

Logical schema and private PostgreSQL ownership namespace: `reporting`. Physical identifiers use lower-case snake_case; public fields lower camel case; public namespaces `reporting.*`. No physical table layout mandated. Use opaque owner-issued IDs unique in owner namespace, canonical typed external references and positive revisions; no consumer parses IDs. Decimal values up to 38 significant digits, scale 0–18 or tighter source limit; overflow refuses, not truncates. Use canonical Clock kinds. ID = opaque non-empty token; Ref = owner/type/id/scope/revision as applicable; Instant = UTC instant; scope = installation/security domain/tenant/owning group as applicable; Rev = positive integer; ? = optional; [] = bounded list (minimum zero unless stated). Every durable mutable aggregate has id, scope, revision, state, creator/service Ref, createdAt, updatedAt. Scope immutable except authorised new copy. References resolve within scope; no external foreign keys or implied permission. Classify metadata as sensitive where it reveals protected facts.

| Model | Required additional fields and integrity |
|---|---|
| SourceBinding (Reporting, source contribution) | sourceId, projectionId, contractVersion token, schemaRevision Rev, purposes token[1..], eligibilityRule Ref, fieldDefinitions Field[1..], measureDefinitions Measure[1..], permittedDetailFields ID[], snapshot/watermark semantics, freshnessLimit duration, correction/withdrawal support, availability ready/degraded/unavailable/incompatible. Unique source+projection+version; no credentials/code. |
| Field / Measure (source) | Field: id, type boolean/integer/decimal/text/token/instant/date/unit/currency/ref, nullable bool, classification, permitted operators, groupable/sortable bool, allowedValues? or range?. Measure: id, operator count/distinct/sum/min/max/average/ratio/weighted-average, grain, valueField?, denominatorField?, weightField?, unit/currency?, precision/scale, rounding, additive bool, null/correction semantics, eligible group IDs[]. Required fields depend on operator; versioned. |
| Template / Definition | kind platform-template/tenant-template/report, templateRef?, title 1–160 chars, description 0–2,000, binding Ref, currentRevision?, ownerGroup Ref, draft/validated/published/withdrawn/retired; 0..n revisions, ≤1 current. No tenant facts in platform template. |
| DefinitionRevision | definition ID + Rev unique, binding Ref, measure IDs[1..], group IDs[], typed parameter declarations (id/type/required/default?/range?/allowed values?/cardinality), filter tree, fixed/relative period (bounds or duration, zone, bucket?), sort[], table/bar/line display, purpose, eligible audience Ref[], retention/policy Ref?, validation issues/state, createdAt. Draft edit creates revision; validated/published content immutable. |
| SavedView | subject Ref, definition/revision Ref, name 1–160 chars, typed parameters, permitted filter/sort/display overrides, pinned bool, position integer ≥0. Private to subject; one default per subject/definition; no grant. |
| SourceSnapshot / SourceFact (external) | snapshot/watermark ID, contract/revision, qualified effective/observed/recorded time, facts[], nextCursor?, complete/partial/unknown, safe omissions; each fact source Ref/revision, grain ID, eligible typed values, measure version, unit/denominator?, correctionOf? Ref, confirmed/provisional/unknown/withdrawn quality. Consistent generation; transient by default. |
| Run | definitionRevision Ref, requestId ID, input fingerprint, params, caller/delegation Ref, purpose, policy/settings Ref, requested/admitted/started/endedAt (latter optional), deadline, attempt integer, claimRevision?, sourceSnapshot Ref?, priorRun? Ref, status/certainty, safe error?, resultId?. Unique scope+actor+operation+requestId; ≤1 result. |
| Result (derived) | runId unique, definition/binding Ref, cutoff/observation Instant, validUntil, watermark Ref, coverage/quality/completeness, eligible/known/missing counts where permitted, suppression reasons, columns[1..] (id/type/unit/scale), rows[] (dimension keys, exact value or typed absence, denominator?, permitted lineage), chart?, eligibility current/stale/invalidated/restricted/expired/withdrawn, correction lineage and digest where needed. Immutable values, separately revisioned eligibility. |
| Export | result Ref, csv/json/pdf/docx, stream/retained, mediaType, size?/digest?/storageRef?, requestedAt/expiresAt, requested/rendering/available/failed/unknown/revoked/expired/erased, retention/hold Ref?, grant refs, receipt?. Retained availability requires qualified bytes/digest. |
| Plan | compute/distribute-once/distribute-recurring, definition/revision Ref, params/purpose, recurrence? (frequency/interval/local time/day/zone/effective interval), runAt? for once, recipient rule? (IDs or authorised group Ref), channel? in-app/email/approved-integration, format?, expiry, policy/procedure/completion Ref?, settings revision, registrationRef?, status. One active revision; compute has no recipients/channel. |
| Occurrence | plan+revision+scheduledInstant unique, scheduled/started/ended times, runRef?, recipientResolutionRef?, due/running/completed/partial/failed/skipped/cancelled/unknown, reason. |
| Delivery | occurrence+recipient+channel unique, recipient Ref, result/export Ref, current decision/grant expiry, queued/accepted/sent/failed/unknown/delivered/revoked; attempt records (number, start/deadline, providerRef?/receipt?/nextEligibleAt?, certainty). No raw addresses in status. |
| Disposition / reconciliation | operation/request ID, target Ref, action reconcile/invalidate/revoke/expire/hold/release/erase, authority/expected revision, requested/held/completed/partial/failed/unknown, safe counts, custody refs, time/cause. Restriction commits before release of disposition receipt. |
| Outbox / checkpoint / idempotency | event ID, schemaVersion=1, type/source revision/scope, occurrence/recorded time, cause/correlation?, safe payload, handoff/receipt; checkpoint unique binding+scope, watermark, verified time, gap state; idempotency binds fingerprint to original operation/outcome. |

Definitions, plans, saved views, run and delivery state, qualified metadata, dispositions and outbox are durable authoritative Reporting records; source facts, results and caches are derived. Commit local changes, idempotency and outbox atomically; reconcile external effects separately. Enforce referential integrity, unique claims, monotonic checkpoints and expected revision. No raw source replica. Disposal retains only lawful minimal tombstones, identifies missing history and removes/restricts bytes and grants. Corruption quarantines affected generation, stops disclosure and rebuilds only from eligible source/verified backup. Recover consistent database, bytes, work/checkpoints and current restrictions; no rollback claim for another owner. Owner-controlled compatible migrations, recoverable upgrades and explicit contract version changes preserve independent consumers.

### Scheduled work and distribution (REP-02)

<a id="5-scheduled-distribution-and-sensitive-disclosure--rep-02-approved"></a>

Support computation-only, one-off and recurring distribution plans. Draft → validated → active only after current source, recipient, policy, required procedure and registration checks → paused/expired/revoked/retired. Uncertain registration is not active; reconcile same plan revision. Changes create inactive revision, fence old triggers and revoke old grants. Workflow owns pending procedure and completion; Reporting supplies review facts and verifies completion, never implements approval.

Use Clock and Scheduler recurrence: once, daily, weekly or monthly, interval 1–12, explicit zone and local time, weekdays or monthly day 1–28/last day. Additional approved schedules minimum one hour; no arbitrary cron. Skip non-existent local time and record reason; ambiguous time uses earlier instant once. Occurrence identity = plan revision + resolved instant. One in-flight occurrence per plan; skip overlap. Catch up at most latest missed occurrence within 24 hours; older/excess occurrences marked skipped. One-off past deadline fails without dispatch. No retrospective burst or historical backfill sends. Scheduler owns trigger execution, Reporting run/occurrence/delivery results.

Computation-only resolves no recipient and sends nothing. Distribution revalidates revision/authority and generates fresh eligible result; default complete current coverage, partial only if explicitly governed and safe. Resolve current membership, intersect approved rule and source/result access for each recipient. Changed scope, definition/source contract, purpose, channel, sensitivity or expired approval pauses affected delivery. Dynamic group changes within approved rule require current membership and disclosure checks; broadening rule requires new review. No inherited recipient authority from sender or trigger.

REP-02 requires independent authorised review for sensitive/external distribution. Under ADR-0018 legitimate governed policy establishes independent reviewer, procedure and completion conditions; confirmed absence of procedure permits other authorised actions directly. Sensitive/external release cannot be enabled without approved safeguard. Unknown/contradictory required policy or completion refuses. Sensitive = personal/confidential/restricted/small-cohort or unknown classification; unknown classification cannot be released. External = outside authorised tenant-controlled in-app boundary. No self-review/service impersonation. Default channel recipient-bound in-app link; external/attachment disabled unless expressly permitted by governing policy, source and legal constraints. Bind approval to plan revision, recipient rule, purpose, parameters, source/definition revision, channel and expiry; maximum approval age 30 days, shorter governing limit wins. Plan maximum 90 days, renewable only by revalidation.

Immediately before send recheck time, delegation, recipient standing, source disclosure, privacy/hold/erasure, suppression, policy and mandatory evidence. Grant expires in 15 minutes by default, at most 60 minutes and never beyond result/plan validity; link alone not authority. Attachment requires explicit non-recallable release permission. Stable delivery ID + attempt number. Known not-accepted transient failure retries after 1 then 5 minutes, max three attempts including first, within validity. Unknown custody reconcile via provider query or same idempotent request only if guaranteed duplicate-safe; otherwise hold for authorised investigation. Provider acceptance not delivered/read. Mixed recipient outcomes remain separate and qualified partial/unknown. Revocation fences new dispatch/grants, cancels controllable queued work and requests permitted provider withdrawal; released copies cannot be recalled.

### Retention, external BI and templates

**REP-03.** Separate definition history, derived caches, snapshots, export bytes and independent Audit custody. Minimise their lifetimes by purpose and source/privacy/legal constraints. Expiry or erasure removes or restricts derived content and revokes access; lawful holds permit only the required restricted preservation. Retain minimal permitted references and qualified lifecycle evidence where necessary. Do not retain personal payloads indefinitely to reproduce reports.

**REP-04.** Native reporting works without an external BI platform. External BI or warehouse integration is off by default and enabled only for a separately authorised tenant/purpose, through Integrations or the applicable public provider contract. Minimise datasets and credentials; establish permitted transfer, locality, processor terms, cost, compatible mapping and deletion/withdrawal evidence. External results remain source-qualified and do not replace the authoritative source.

**REP-05.** Curated platform templates may be reused by tenants without exposing tenant data. Tenant editing, tenant-wide publication, viewing, administration and independent distribution approval are distinct authorities. No cross-tenant benchmarking in the initial release. Any later benchmarking requires separate approval of purpose, participating-tenant permissions, aggregation/non-inference and source/privacy/legal safeguards.

### Capacity, time, cache and recovery

Apply finite §5 limits and tenant-fair admission. Interactive deadline ten seconds; only when authorised and ready, durably defer instead of holding open request. Deferred deadline 15 minutes after start; queue wait max 30 minutes then qualified timeout. Worker claim 30 seconds, renew every 10 seconds with current fencing revision. Reconcile committed result and external effects before reclaim. Read-only transient source failure at most two retries (250 ms and 1 s) within deadline; no nested retry amplification. Push approved aggregation to source where equivalent; protect transactional workload. Page committed results without recomputation; reject excess rather than silently truncate.

Use Clock's verified UTC reading and separate Infrastructure assurance for protected release, plan activation, expiry, recency and accountable capture: evidence observed within 60 seconds, stated absolute error ≤1 second, stricter applicable policy/provider limit wins. Missing/stale/degraded time refuses affected protected effect; pure calculations and qualified non-protected diagnostics remain available. Preserve precision and canonical encodings; distinguish effective/observed/recorded/receipt times. Calendar boundaries start-inclusive/end-exclusive unless source declares otherwise. Reject ambiguous user-entered instants unless explicitly resolved. Elapsed deadlines use monotonic duration independent of wall-clock adjustment; a future or regressing clock cannot prove occurrence.

Durable Reporting results are not a shared cache. Optional Caching accelerates only eligible non-restricted derived results and public template metadata in namespace `reporting`. Key binds installation/tenant/group, subject or equivalent verified disclosure partition, purpose, definition/source revision, watermark, canonical parameters, settings/policy and eligible visibility, locale only for rendered values. TTL default 60 seconds, maximum five minutes or shorter source validity. Never cache raw facts, authority decisions, secrets, sensitive rows or recipient links. Revalidate current source revision/access before release; invalidate on source/policy/definition/authority change, withdrawal/expiry and fence stale in-flight fills. Cache outage bypasses to eligible durable result or authorised bounded recomputation, not weaker access. No cache required for correctness.

Preserve acknowledged local commitment within durable-store guarantee; isolate source/queue/diagnostic failures and report degraded state, lag, queue age and recovery progress. Restore target four hours from conforming provider availability; installation backup RPO 15 minutes, RTO four hours, reconcile restore gaps against source/outbox before release. Do not claim zero disaster loss. Re-establish authority, trusted time, compatible providers and restrictions before resuming protected work.

## 3. Public interfaces

<a id="3-idealised-public-input-contract"></a>
<a id="4-idealised-public-output-contract"></a>

The typed operations are canonical; the selected server adapter maps them to HTTP under `/api/reporting/v1` (all paths relative to that prefix). Use designated canonical caller, scope, quantity, time, event, paging and error definitions. Resolve trusted identity, active scope, authority and provider bindings server-side in both surfaces. Consumers supply intent, validated arguments and request identity, never their own access/assurance decision. Direct invocation cannot bypass mandatory policy, procedure, evidence or domain conditions.

Common query input: scoped reference, optional state/type/source/date filters, allowlisted sort with ID tie-break, pageSize default 50/max 200 and opaque cursor bound to scope, filters, result generation and current permission version, expiring after 15 minutes. Reject unknown fields/sorts; free-text catalogue discovery uses Search, not raw source queries. Page<T> returns items, nextCursor?, qualified coverage and observation time; disclose counts only if permitted. Queries are immediate bounded reads; no state change except required accountability. Command input: requestId (HTTP Idempotency-Key), expected revision for mutation, typed arguments, explicit confirmation of irreversible actions and applicable authority/procedure references. Outcome<T> returns operationId, state accepted/completed/partial/rejected/failed/cancelled/unknown/held, certainty, committed revision?, value?, safe error?, permitted evidence refs?, next action?. Accepted means durable admission; deferred work has a queryable reference. Identical replay retrieves established outcome after current access; different intent conflicts. No generic bulk mutation; batch run submits at most 20 independently authorised run requests with individual keys and outcomes.

| Typed operation | HTTP method and path | Permission | Input → output / effect |
|---|---|---|---|
| listSources | GET /sources | report.view | scope, query → eligible bindings, measures/fields and status |
| listTemplates | GET /templates | report.view | query → authorised platform/tenant templates |
| listDefinitions | GET /reports | report.view | query → permitted catalogue |
| getDefinition | GET /reports/:id | report.view | id, revision? → definition, validation/status/actions |
| createDefinition | POST /reports | report.define | draft or authorised template/definition reference + overrides → draft |
| reviseDefinition | PATCH /reports/:id | report.define | expected revision, validated changes → new draft |
| validateDefinition | POST /reports/:id/validate | report.define | revision → safe field issues/qualified validation |
| previewDefinition | POST /reports/:id/preview | report.define + report.run | draft revision, params → transient qualified result |
| publishDefinition | POST /reports/:id/publish | report.publish | validated revision, required evidence → immutable published revision |
| withdrawDefinition | POST /reports/:id/withdraw | report.publish | revision, reason → withdraw/pause bound plans |
| retireDefinition | POST /reports/:id/retire | report.publish | revision, confirmation → retired |
| deleteDraft | DELETE /reports/:id/drafts/:revision | report.define | expected revision → delete unpublished draft |
| listViews | GET /views | report.view | query → own eligible views and pins |
| saveView | PUT /views/:id | report.view | definition, preferences, revision → own saved view; create with unique request ID |
| deleteView | DELETE /views/:id | report.view | expected revision → remove own view |
| runReport | POST /reports/:id/runs | report.run | revision, params, allowPartial/allowDeferred → result or durable run |
| runReports | POST /runs/batch | report.run per item | up to 20 run requests → separate qualified outcomes |
| refreshReport | POST /runs/:id/refresh | report.run | prior run, compatible params → new linked run |
| listRuns | GET /runs | report.view | query → authorised summaries |
| getRun | GET /runs/:id | report.view | id → progress, state, result ref?, actions |
| getResult | GET /runs/:id/result | report.view | id, page/sort → qualified permitted rows/metadata |
| drillDown | POST /runs/:id/drill-down | report.drill-down + report.view | group key, allowed fields, page/sort → bounded source-authorised detail |
| cancelRun | POST /runs/:id/cancel | report.cancel | revision → cancelled or established competing outcome |
| createExport | POST /runs/:id/exports | report.export | result, format, mode, expiry → stream or durable export reference |
| listExports | GET /exports | report.export | query → permitted export metadata |
| getExport | GET /exports/:id | report.export | id → status, custody, expiry/actions |
| retrieveExport | GET /exports/:id/content | report.export or recipient-bound report.view grant | id → authorised bytes/stream; recheck release |
| revokeExport | POST /exports/:id/revoke | report.revoke | revision → revoke grant, qualified disposition |
| listPlans | GET /plans | report.schedule or report.distribute as applicable | query → scoped compute/delivery plans |
| getPlan | GET /plans/:id | same as listPlans | id → revision, eligibility, actions |
| createPlan | POST /plans | report.schedule for compute, report.distribute for delivery | typed plan → validated draft |
| revisePlan | PATCH /plans/:id | same as createPlan | revision, changes → inactive revision |
| activatePlan | POST /plans/:id/activate | same as createPlan | revision, required completion → active or qualified registration |
| pausePlan | POST /plans/:id/pause | same as createPlan | revision → pause/fence triggers |
| revokePlan | POST /plans/:id/revoke | report.revoke + applicable plan authority | revision/confirmation → revoke grants and future dispatch |
| retirePlan | POST /plans/:id/retire | same as createPlan | revision → terminal plan |
| getReviewContext | GET /plans/:id/review | report.approve-distribution | id → authorised risk/policy facts and Workflow ref |
| recordProcedureReference | POST /plans/:id/procedure-reference | report.approve-distribution | revision, evidence Ref → verified binding/refusal; not an approval engine |
| listOccurrences | GET /plans/:id/occurrences | applicable plan authority | query → occurrence states and run refs |
| listDeliveries | GET /plans/:id/deliveries | report.distribute | query → scoped recipient/attempt history |
| reconcileDelivery | POST /deliveries/:id/reconcile | report.reconcile | revision, reason → provider reconciliation, no blind resend |
| getStatus | GET /status | report.admin | scope → readiness, health, queue, coverage and settings revision |
| reconcileSource | POST /sources/:id/reconcile | report.reconcile | checkpoint/reason → bounded reconciliation job |
| listDispositions | GET /dispositions | report.disposition | query → scoped disposition states |
| applyDisposition | POST /dispositions | report.disposition | target/action, authority/hold, revision → qualified outcome |
| getOperationalSummary | GET /operations/summary | report.operations.view | period/group/filter → qualified operational measures |
| exportOperationalSummary | POST /operations/summary/exports | report.operations.view + report.export | period/filter, csv/json → bounded qualified stream |
| getSettings | GET /settings | report.settings.view | scope → effective non-secret values/provenance and Configuration link |

Use authenticated server-side caller resolution, origin/CSRF protection for cookie-based mutations, bounded typed bodies, allowlisted query encoding and no credentials or private data in URLs. HTTP 200 known results, 201 established creation, 202 durable accepted/held work with status reference, 204 deletion only if no qualified result required, 400 malformed/invalid, 401 unauthenticated, 403 denied/insufficient assurance, 404 concealed/absent, 409 revision/state/idempotency conflict, 413 body too large, 429 quota, 503 unavailable required provider, 504 confirmed deadline without established result. Unknown effect remains qualified with operation identity when known, never a generic retry instruction. RFC 9457 safe problem details contain public code, message key, status and advisory retry, no diagnostic projection. Protected responses no-store; permitted downloads use approved media type and safe filename. No browser route for trusted source intake, workers or relay. Publish version-compatible typed schemas, mappings and validation in the eventual root contract.

### Source exchange, portability and events

Register trusted source declarations through composition. `declareSource(binding)` validates ownership, schema and compatible authorised read contract; `readSnapshot(binding, purpose, trustedContext, params, deadline)` returns qualified snapshot ID, cutoff, coverage, bounded facts and cursor; `readBatch(snapshot, cursor, deadline)` returns same generation and qualified page; `verifyCurrent(binding, scope, watermark, purpose)` establishes current source revision, withdrawal/disclosure and correction status. Source owners enforce their authority. Validate source-pushed aggregate equivalence and coverage. `sourceChanged(event)` accepts only committed, versioned correction/restriction/withdrawal/erasure/change notices from verified origin; reconcile gaps from snapshot/watermark. These are intended service ports, not claims of implemented source exports. Typed calls default; explicitly published read-only versioned database interfaces permitted under ADR-0022 and Persistence only. No private tables/writes. Search receives only approved definition catalogue metadata and current disclosure constraints, not report rows, private filters or source facts; current source access rechecked on detail.

Derived CSV is UTF-8 with stable header, RFC 4180 escaping, canonical decimals, explicit absence and companion qualified metadata (JSON, packaged with retained CSV); neutralise executable spreadsheet text including leading formula characters/control whitespace and distinguish transformed CSV display from typed JSON. JSON versioned envelope carries result/definition refs, column schema, typed values, units, lineage, cutoff, coverage and suppression. PDF/DOCX use Export's approved safe document representation, accessible table alternative and visible provenance/quality. Storage required for retained bytes with digest/size/custody checks, not streaming. Reauthorise before retrieval/stream and stop on detected revocation. No foreign authoritative transaction or executable definition import; clone eligible definitions within authorised scope. External BI through Integrations requires approved mapping/destination, authenticated provider, minimised dataset, schema version, transfer authority and qualified accepted/rejected/partial/unknown receipt. Reconcile withdrawal/deletion by provider contract; identify irretrievable copies. No uncontrolled connector or onward release.

**Committed Reporting events:** namespace `reporting`, schema version 1, event ID, type/version, trusted scope, aggregate ID/type/revision, qualified effective/recorded times, origin/correlation/causation, minimal permitted status/reason. State and outbox commit atomically, no rows, params, addresses or secrets. `relay(limit, deadline)` publishes immutable claims, checkpoints only established transport custody. `handleOccurrence(planRef, occurrenceId, scheduledInstant)`, `handleRun(runId, claimRevision)`, `handleExport(exportId)`, `handleMaintenance(taskId, cutoff)` are trusted scoped service handlers, recheck current authority and fence stale claims.

| Event type | Trigger and minimal facts |
|---|---|
| definition.changed | Committed create/revise/validate/publish/withdraw/retire/delete; definition/revision/action/state |
| run.requested / run.started | Durable admission/claim; run/definition ref and state |
| run.completed / run.partial / run.failed / run.cancelled / run.uncertain | Committed transition; run ref, state, eligible result ref?, safe quality/reason |
| run.invalidated | Result no longer current following verified change; run/result ref, reason/revision |
| artifact.available / artifact.revoked / artifact.expired / artifact.erased | Qualified retained export lifecycle, reference and custody/disposition |
| plan.changed | Validated/activated/paused/revoked/expired/retired revision and state |
| occurrence.changed | Due/claimed/completed/skipped/cancelled/unknown occurrence and plan refs |
| distribution.status-changed | Logical delivery/attempt reference and qualified disposition |
| disposition.changed | Restriction/hold/release/erasure/reconciliation target/action/status |
| source.reconciled | Source checkpoint, gap or incompatibility and qualified coverage |

Deduplicate immutable identities and enforce source revision monotonicity. Conflicting reuse refused; delayed/replayed events never resurrect restricted content or double count. Retry within bounded budget; retain durable pending/quarantine on exhaustion, expose backlog and replay same identity under authority. Source contribution alone does not imply reverse dependency. Explicit refresh and current-source verification remain available without optional Message Queue, but no guaranteed external event relay then. Exactly-once distributed delivery is not promised.

### Error definitions

Use canonical Error Normalisation catalogue schema 1, source `reporting`, revision `1`, inputCode = stable code `reporting.<suffix>`, same messageKey, category and retry classification. Optional severity/field uses canonical types. Explicitly extract trusted codes; preserve another owner's permitted cause reference without redefining its code. Source asserts only established rejected, failed, cancelled, timed_out, uncertain, unknown, not_committed or committed outcomes. Retry no or conditional as below; no blind repeat. Unknown/malformed/unmapped errors use generic unclassified fallback. Approve token, safe integer or boolean parameters within library bounds; independently authorise field/correlation/cause and diagnostic disclosure. No raw provider text, stack, payload, credentials or complete normalisation result in public output. Expected empty/partial/suppressed statuses are not themselves errors.

| Code suffix | Category | Condition and corrective action (retry no unless conditional specified) |
|---|---|---|
| invalid-input | invalid | Malformed body, unknown field/type; correct |
| invalid-parameter | invalid | Missing/invalid parameter, filter, cardinality or range |
| invalid-measure | invalid | Unsupported measure/dimension/grain, unsafe formula/join |
| incompatible-quantity | invalid | Incompatible units/currencies/precision, unapproved conversion |
| invalid-period | invalid | Invalid bounds, zone, recurrence or unresolved civil time |
| invalid-format | invalid | Unsupported/unsafe export or channel mapping |
| invalid-cursor | invalid | Malformed, stale, expired or wrong-scope cursor; conditional restart query |
| unauthenticated | unauthenticated | Missing/invalid trusted identity; conditional authenticate |
| insufficient-assurance | forbidden | Recency, phishing resistance or service authority insufficient; conditional step-up |
| not-authorised | forbidden | Scope/action/resource denied |
| source-denied | forbidden | Source access/disclosure denied |
| recipient-denied | forbidden | Recipient standing/access/entitlement denied |
| policy-required | forbidden | Required policy missing, invalid or contradictory; conditional valid policy |
| procedure-required | forbidden | Missing, stale, replayed, mismatched or self-approved completion |
| evidence-required | unavailable | Mandatory custody unavailable; conditional verified evidence |
| result-restricted | forbidden | Revoked/suppressed/invalidated for current use/expired/held/erased |
| disclosure-unsafe | forbidden | Inference, unsafe attachment or impermissible transfer |
| entitlement-unavailable | unavailable | Required entitlement unknown; conditional established authority |
| not-found | not_found | Absent or concealed reference |
| conflict | conflict | Stale revision/claim or competing operation; conditional re-read |
| idempotency-conflict | conflict | Same request identity, different canonical intent |
| invalid-state | conflict | Operation incompatible with lifecycle; conditional re-read |
| source-incompatible | unavailable | Undeclared/incompatible projection; conditional compatible contract |
| source-unavailable | unavailable | Source/provider unavailable; conditional recovery |
| source-incomplete | unavailable | Inadequate coverage or unresolved gap, partial not permitted; conditional reconcile |
| source-conflict | conflict | Conflicting source revision/grain/fact; conditional reconcile |
| time-unverified | unavailable | Trusted time/assurance missing or degraded; conditional verified time |
| settings-unavailable | unavailable | Mandatory settings invalid/unavailable; conditional valid snapshot |
| store-unavailable | unavailable | Durable store/migration/readiness failed; conditional recover and inspect commit |
| data-integrity | internal | Corruption/digest mismatch; quarantine, conditional verified repair |
| limit-exceeded | throttled | Request/population/bytes/queue/quota/concurrency limit; conditional reduce demand |
| feature-unavailable | unavailable | Disabled/incompatible selected provider; conditional conforming mode |
| timeout | unavailable | Deadline; timed_out only when established, otherwise uncertain; reconcile |
| cancelled | conflict | Cancellation won; cancelled, no automatic retry |
| export-failed | internal | Known render/byte custody failure; conditional safe recovery |
| delivery-failed | unavailable | Known non-acceptance/refusal; conditional transient verified no effect |
| outcome-unknown | unavailable | Uncertain commit/registration/dispatch/disposition; reconcile first |
| internal | internal | Unexpected local failure or unestablished outcome; conditional only after reconciliation |

Use §3 safe HTTP mappings; 409 state/idempotency/cancellation, 503 evidence/time/source/store unavailable. Source-specific errors remain qualified; never assert rollback, successful delivery or safe retry without evidence. Logging outage is separate operational degradation, not recursively logged.

## 4. Roles, permissions and data protection

<a id="6-other-approved-policies"></a>

Authentication establishes principal/session/service identity and assurance; Identity supplies current standing and group/tenant relationships; Authorisation decides declared actions on scoped resources. Reporting validates trusted context, current access, source permissions and its own domain restrictions for every operation, row/group, drill-down, saved result, export and recipient. Tenant parentage, administrator status, a template, a signed URL and past approval confer no blanket access. Background work uses an authorised service identity and explicit delegated authority; do not invent a human caller.

| Permission | Exact resource/action (role assignment remains with IAM) |
|---|---|
| report.view | Authorised catalogue/definition/run/result and own saved views; viewer |
| report.run | Preview/run/refresh/batch on permitted definition/source; analyst |
| report.define | Create/clone/edit/validate/delete eligible draft; editor |
| report.publish | Publish/withdraw/retire owned definition revision; publisher |
| report.drill-down | Independently permitted source detail for eligible group/result; analyst |
| report.cancel | Scoped run cancellation; runner/operator |
| report.export | Create/list/retrieve permitted export; exporter; recipient grant separately requires report.view and source access |
| report.schedule | Manage computation plans/occurrences; schedule manager |
| report.distribute | Manage delivery plans and permitted recipient/attempt metadata; distribution manager |
| report.approve-distribution | Review and bind independently verified completion; reviewer, no self-approval |
| report.revoke | Scoped release/plan revocation with applicable resource authority |
| report.admin | Safe health/admin workspace; no implicit data access |
| report.reconcile | Scoped source/delivery reconciliation |
| report.disposition | Authorised hold/release/erasure/restriction |
| report.operations.view | Scoped operational metrics |
| report.settings.view | Non-secret effective settings/provenance; changes through Configuration's permissions |
| report.source.contribute / report.task.execute / report.event.relay | Verified source registration/change, designated workers/maintenance, relay; service-only, no browser route |

Resolve active tenant/group through trusted host context and verify standing/delegation; missing/ambiguous context denies, never falls through to another tenant or platform. Parentage, administration, creation, payment, template and links confer no implicit data authority. Platform operators see safe installation health only unless independently scoped. Shared templates contain no tenant facts. Authorised definition copy to another group within tenant requires rights at both ends, removes grants, results and plans and revalidates binding. No cross-tenant analytical exchange/benchmark. Services use verified scoped identity and time-bounded delegated authority, never simulated human assurance.

Privileged publication, sensitive export, sensitive/external plan activation, procedure binding, protected drill-down, external-effect reconciliation, revocation/disposition require human AAL2-equivalent phishing-resistant authentication within ten minutes; stricter applicable requirements win. Background execution validates current service delegation and plan/recipient authority, not a claimed human session. Other protected reads/runs use applicable host assurance. Step-up independently verified by Authentication; not access. Sensitive actions require explicit confirmation, expected revision and applicable independent evidence.

Apply [Identity and Access](../../standards/identity-and-access-standard.md), [Security](../../standards/security-standard.md) and [Privacy](../../standards/privacy-standard.md). Authorise before querying, computing, storing, releasing or dispatching sensitive data; minimise fields and result retention. Protect against injection, abusive filters, inference through small cohorts and repeated differencing, export formulas, unsafe rich content, malicious provider data and unbounded workload. Suppression protects across related queries, charts, drill-downs and exports; aggregation alone is not anonymisation. Validate and constrain delivery grants, avoid private data in URLs, client caches or diagnostics, and enforce applicable assurance and protected access at retrieval. Encryption, secrets and scoped store access use designated provider controls. Use legal/privacy authority for lawful purpose, consent where applicable, retention, erasure, holds and transfers; Reporting enforces qualified decisions and reports completed, blocked, partial or unknown dispositions. It does not self-certify compliance.

Under ADR-0017/0018, publish supported Reporting policy facts and admissible outcomes: sensitivity and purpose, source/recipient scope, eligible channels, cohort suppression, access/assurance, maximum plan/approval lifetime, permitted attachment, retention/hold, cost and retry bounds, and whether a procedure is required. Legitimate governing authorities own policy records; Configuration owns registered technical settings, not policy. Use versioned, valid, authoritative policy evaluation or independently verifiable policy evidence. When a procedure is required, verify Workflow completion bound to operation, scope, participants, consequential inputs, plan/source/definition revision, policy/procedure revision, effective validity and replay protection; recheck current preconditions. An unrelated approval or Workflow status is insufficient. Commercial entitlements, where applicable, come from their designated owner and never confer individual access. Deny unknown required authority or policy; distinguish confirmed absence from unavailable policy.

### Logging, Audit and operational reporting

Logging owns diagnostic custody and query. Reporting emits versioned source-owned records with namespace `reporting`, eventId, stable code, category, severity (debug/info/warn/error/fatal), qualified occurrence time, operation and safe execution context, trusted installation/domain/tenant/group, classification, purpose, optional opaque correlation/causation. Prefix all codes below with `reporting.`; actual severity depends on observed consequence, not Error Normalisation severity. No report values, parameters, query text, recipient contact, credentials, session data or raw provider message. Logging independently authorises queries; Reporting links only permitted references.

| Diagnostic suffix | Category / default severity; trigger |
|---|---|
| readiness.changed | lifecycle / info or warn; start/stop or readiness transition |
| source.read.failed | dependency / warn/error; failed or conflicting read |
| source.reconciliation.gap | integrity / warn; missing watermark or restore gap |
| run.accepted / run.completed | execution / info; durable admission/qualified success, sampled where permitted |
| run.partial / run.cancelled | execution / warn/info; partial/cancelled |
| run.failed / run.unknown | execution / error; failure/unresolved commitment |
| capacity.throttled | capacity / warn; limits/backpressure |
| export.failed / export.integrity.failed | export / error; rendering/bytes/digest failure |
| delivery.failed / delivery.unknown | distribution / error/warn; qualified outcome |
| schedule.skipped / schedule.registration.failed | scheduling / warn; missed/overlap/registration |
| authority.denied / disclosure.blocked | security / warn; significant denial/inference |
| evidence.unavailable | accountability / error; mandatory custody unavailable |
| time.unverified / settings.invalid | dependency / error; protected time/settings invalid |
| cache.degraded | dependency / warn; optional cache bypass/invalidation failure |
| recovery.started / recovery.completed / recovery.failed | lifecycle / info/error; restart/repair |
| integrity.quarantined | integrity / error/fatal; corruption or unsafe commitment |

Do not log per-row reads/calculations. Bound diagnostic handoff, expose loss/backpressure and coverage via independent safe health; no recursive emission on same-chain failure or rollback of committed business result. Observability receives bounded duration, throughput, failure, utilisation and readiness signals; no personal/high-cardinality identifiers as metric labels.

Audit receives versioned source evidence definitions/assertions: namespace `reporting`, event ID/type/action/version, trusted scope, actor/service/delegation and verified assurance, target ref/revision, decision/policy/procedure refs, qualified occurrence/observation time, actual outcome, classification, purpose, retention class, correlation. Supply expected capture/checkpoint and omission information for independent coverage. No rows or sensitive payload. Audit owns custody, integrity and review. Standard capture commits durable source outbox, reconciles independent receipt; controlled capture requires durable attributable decision and outcome; critical release requires independently accepted authorised intent before irreversible effect and recoverable outcome assertion after. No false prior assertion of success.

| Audit event type | Capture and fact |
|---|---|
| reporting.definition.published / withdrawn / retired | Standard; revision, binding, authority, transition |
| reporting.template.published | Standard; owner/scope/revision |
| reporting.access.denied | Standard for significant protected denials; actor/verified unknown, action/reason |
| reporting.result.accessed / drilled-down | Controlled for sensitive/privileged reads; reference and actual release decision |
| reporting.export.requested / released / revoked | Controlled; format, authority, custody/access outcome; critical sensitive/external release |
| reporting.plan.activated / paused / revoked / retired | Controlled; revision, policy/procedure; critical sensitive/external activation |
| reporting.procedure.verified / refused | Controlled; revision and verified completion/refusal |
| reporting.distribution.authorised / attempted / outcome | Critical sensitive/external send; opaque recipient ref, prior intent and qualified actual outcome |
| reporting.disposition.held / released / erased / restricted | Controlled; authority/revision/disposition; critical irreversible erasure or hold release when mandated |
| reporting.reconciliation.performed | Controlled; source/delivery, actor, safe before/after and uncertainty |
| reporting.settings.applied | Standard/controlled according to sensitivity; effective revision and authority |

Mandatory pre-effect custody unavailable means refuse/hold before release. Where approved capture allows durable pending, commit assertion with state, expose pending, retry stable identity until receipt or authorised reconciliation. Missing mandatory local capture prevents affected commitment. Never silently lose evidence or recurse on Audit failure. Audit queries/exports use Audit's own access; Reporting supplies scoped references and qualified custody only.

Reporting reports on its own authoritative operations by direct owner-local reads, not a dependency on itself. Operational summary measures: admitted/terminal/uncertain run counts, queue depth/oldest age, admission/execution duration p50/p95 from known timings, completion/partial/failure/cancel/unknown rates, source readiness/coverage/invalidation lag, exports by format/status, due/missed/skipped occurrences, logical deliveries versus attempts, accepted versus confirmed delivered, reconciliation/retention work and evidence backlog. Each has declared owner record, period, unit, population and denominator (eligible admitted runs or logical deliveries as appropriate); exclude unknown duration from percentile and state coverage; unknown is not zero. Dimensions tenant/group, permitted definition/source, format, channel/state; apply source/recipient disclosure and suppression. Native bounded operational summary and CSV/JSON export are available headlessly. An approved owner-local operational projection can feed native reports without recursive report execution. No diagnostic count or Audit receipt establishes business success.

## 5. Dependencies and composition

<a id="7-cross-capability-public-relationships"></a>

Compose through one documented entry point, provider-neutral public contracts, declared contributions and scoped host-supplied resources under ADR-0012, ADR-0016, ADR-0019 and ADR-0022. A provider listed for an enabled feature is mandatory for that feature; only the disabled feature may be omitted. No private access, hidden host adapter, dependency cycle or fabricated substitute.

| Provider / intended interface | Required scope and behaviour if unavailable |
|---|---|
| Authentication, Identity, Authorisation | Core trusted caller/assurance, standing and access decision; refuse protected operations without current decisions. |
| Clock; Error Normalisation | Core temporal interpretation, provenance and source-owned safe error projection; refuse operations needing unverified time or incompatible required contracts. |
| Reporting source owner | At least one selected authorised projection contract for report execution; no source means no execution for that source. Registration and fact contribution alone create no reverse dependency. |
| Logging; Audit; Observability | Logging required for operational diagnostics composition; preserve committed outcomes on sink failure. Audit required for operations needing independent custody; refuse/hold or approved durable pending as §4. Observability required for selected operational measurement/tracing; qualify unavailable signals. |
| Privacy; Legal Compliance; Policy; Subscription | Required where their constraint, governed policy or entitlement applies. No unsafe disclosure or activation on unknown authority. Policy's canonical descriptor and public contract remain missing; §4 does not define a substitute. |
| Configuration | Required for selected governed runtime settings; otherwise validated host-supplied deployment settings only. Invalid mandatory settings disable affected operations. |
| Scheduler; Message Queue; Workflow | Scheduler required for enabled deferred/scheduled work; Message Queue required for selected durable cross-owner message transport, not simple direct reads; Workflow required where a governed procedure applies. No alternate report-owned scheduler, broker or procedure engine. |
| Export; Rich Text; Storage | Export and applicable safe content contract required for formatted documents; Storage required for retained bytes. Missing provider disables only the affected format/retention mode. Native derived CSV/JSON streaming uses no document renderer. |
| Notifications / Mailer / Integrations | Required for the selected distribution channel or external BI integration, according to its owning public contract. No fabricated transport success or uncontrolled attachments. |
| Search | Required when reusable full-text catalogue discovery is enabled; authorised exact lookup/structured filters remain available without it. Search operational reporting is a separate source binding. |
| UI; Theme Manager | Required for the selected GUI mode; headless typed operations remain available without it. Native help/message contribution creates no reverse dependency on Help; the host activates applicable help and resolution. |

### Source-specific boundaries

The source contract must qualify authority, scope, source revision, correction, effective/as-of time, units, denominator, freshness and coverage wherever relevant. The following preserve approved source-specific analytical boundaries; they are not mandatory package imports or assertions of shipped integrations. Other owners' records govern their precise source semantics.

| Source group | Permitted measures and critical distinction |
|---|---|
| IAM, Profile, Membership, governance, Privacy/Legal | Scoped membership, standing, policy and governance summaries; never identity proof, access grants, duplicated directory or legal certification. |
| Accounting, Billing, Invoice, Order, Pricing, Product, Payment Gateway, Marketplace, Subscription, Shop, Basket, Checkout | Separately qualified charges, ledger facts, invoices, orders, settlement, subscriptions/trial/grace/churn, entitlement and usage, basket/checkout/session/seller-group/attempt/conversion and recovery facts. No quote, basket, request, timeout, reservation or invoice proves sale, payment, revenue or fulfilment. Shop funnel metadata is non-authoritative; avoid raw clickstream and restricted shopping interests. Resource owner measures, Subscription owns allowances and Billing owns charges (FAC-06/FAC-11). |
| Booking, Events, Attendance, Course, Enrolment, Training, Assessment, Qualification, Credentials | Participation, capacity and outcomes with small-cohort protection. Booking/event is not attendance; course completion, qualification award and credential issue differ. |
| Inventory, Manufacturing, Quality, Facility, Asset, Logistics, Location, Warehouse | Quantities, movements, operational throughput, utilisation, custody, receiving/pick/pack and discrepancy metrics. Preserve units and correction evidence; warehouse work is not Inventory stock or Logistics finality. |
| Project, Task, Todo, Process, Job, Recruitment, Employment, Time & Attendance | Milestone/queue/overdue/blocker/lead-time/resource-demand, work intervals, actual hours/breaks and exceptions, hiring stages. Todo native checkbox is not verified Task completion or Project/Workflow finality; use Task's authoritative facts and deduplicate linked tasks. Distinguish submitted, approved, disputed and adjusted time; presence does not imply payable time. Job position, vacancy and occupancy differ; no pipeline-to-hiring or metric-to-employment/acceptance decisions. |
| Publisher, Media, Metadata, Localisation, Page Builder, Theme Manager, Comments Engine, Reviews, Help, Gaming, Content Security, Moderation | Content/version/coverage, composition/component compatibility, validation/accessibility, theme publication and safety/quality, review/rating/verification/reply/incentive/inclusion, game catalogue and qualified results. No private appreciation/popularity scoring, inferred purchase verification, raw drafts, visitor profiling, automatic accessibility claim or ownership of gameplay. |
| Search and SEO | Authorised minimised index/coverage, lag/rebuild, qualified query counts, SEO metadata/canonical/hreflang/sitemap coverage and submission state. Matches are candidates; submission is not external indexing, traffic or ranking. Exclude private query text and unsafe small cohorts. |
| Infrastructure, Storage, Caching, Observability, Site Hosting | Qualified technical health, byte/object usage, backup/recovery/deletion, scoped quota admission, cache/latency, site hostname claim/verification/activation/suspension, DNS/proxy/TLS and reconciliation. No inferred verified domain, successful deployment, quota entitlement, billing or transactional outcome; Storage's informational usage must not be treated as complete report-grade evidence. |
| Scheduler, Workflow, Message Queue, Temporal Gateway, Notifications, Mailer, Integrations, Federation | Authorised registrations, due/missed occurrences, unique executions versus attempts, readiness, latency, retry/failure/timeout/quarantine, approval and delivery dispositions. Technical acknowledgement/completion does not prove domain success; Scheduler owns execution and recovery, Workflow procedure, gateway technical integration, provider transport. |
| Logging, Audit | Qualified diagnostic summaries and accountable evidence coverage through independently authorised queries; no log-count-to-business-result inference or reporting substitute for custody. |
| UI, Theme Manager, User, Shop and other host workspaces | Authorised selection/filter/run/refresh/export intents and embedded Reporting results; presentation cannot supply authoritative IAM/domain data or decide disclosure. Source-specific console stays with its owner. |

<a id="fac-06fac-11--shared-consumption-evidence"></a>

### Resources, settings and lifecycle

The host supplies a scoped durable transactional database connection (application PostgreSQL baseline) with separate owner migration and runtime authority; Reporting owns its store and outbox. Where retained export bytes are enabled, use Storage's scoped file service; where scheduled/deferred or procedural execution and email are selected, consume their owning services rather than directly operating Temporal or SMTP. No additional analytical engine, warehouse or cache service is mandatory. Select compatible resources through the Infrastructure catalogue and DEP-01–08; declare resource requirements in the implementation's public manifest. For Desktop development, DB-01 applies to Reporting; ST-01/02, WF-01/02 and SEC-01, ML-01, UTC-01 and DB-SEARCH-01 apply through the relevant selected owners/modes and the host's scoped environment; installation gates remain with their accountable owners. Declared availability is not readiness. No in-memory fallback for required persistence.

Register source/feature configuration, mode enablement (external BI and distribution off until explicitly enabled), approved format and channel identifiers, locale/time zone, retention and suppression references, query/runtime/queue/concurrency/size budgets, schedule and retry limits and recovery objectives. Settings are typed, bounded, scope- and revision-aware, validated on activation and changed by authorised owners. Required limits have no unlimited default; invalid or unavailable settings prevent affected operations. Secrets are host-managed scoped references, not user definition data. Validate source/provider version compatibility and required readiness on start; apply owner-controlled migrations before admission. Publish safe readiness, lifecycle and declarative permission, route, handler, event, resource and settings contributions. On shutdown stop admitting new work, checkpoint or drain within limits, release resources and recover durable work without duplicate dispatch. Reconcile source corrections and restored state before access. Compatible changes do not require private consumer adaptation.

<a id="9-standards-and-open-source-dependencies"></a>

Retain the approved permissive-library policy: complete commercially permissive community functionality (MIT, Apache-2.0 or BSD-3-Clause), no mandatory open-core/delayed or closed-source component, SSPL/BSL or prohibited datastore. Preferred implementation candidates remain Apache ECharts and TanStack Table for accessible visualisations and tables, one Zod or Ajv validator; Vega-Lite, Arquero and Arrow JS only if justified, DuckDB deferred pending isolation/licence/performance assessment. Do not embed Superset or duplicate Export rendering (pdfmake/ExcelJS are Export-side candidates). No Redis, Elasticsearch or Neo4j. These are selection constraints and candidates, not package pins or a required internal design. Verify dependencies and transitive licences at implementation.

The [Resource references](../../../RESOURCES.md) cover ISO/IEC 25012 and 25024 (quality), PROV-O and Data on the Web Best Practices (provenance), DCAT/CSVW (where catalogue/interchange requires them), OpenAPI (HTTP), PDF/UA (accessible PDF) and PDF/A only for justified archiving; ISO 8601, ISO 4217 and applicable regulated-domain standards inform their respective semantics. Governing security, privacy and presentation baselines take precedence; source/legal authorities determine applicable domain regulation.

**Outstanding architecture and integration boundaries:** ADR-0018 approves Policy but the current catalogue has no Policy descriptor or public implementation contract; no Reporting-specific policy engine may fill that gap. Preserve independent review for sensitive/external distribution and obtain owner confirmation of the governed-policy interpretation in §2. Individual source projections and the selected host bindings require their owners' published contracts and acceptance; no source is presumed ready. Exact sensitivity thresholds, review delegation, maximum approval life, dynamic-group change criteria, attachment/channel policy, retry budget and operational limits belong to legitimate policy/settings authorities, not hard-coded Reporting rules. Do not activate an affected mode until resolved. The initial-release single-source scope does not authorise later reconciliation or benchmarking.

## 6. Presentation, help and internationalisation

<a id="8-gui-and-host-composition"></a>

Headless use is complete without screens. When enabled, Reporting supplies its own embeddable screens and accessible components; the host owns shell, navigation, branding and route placement. Default routes are configurable without altering authorisation. A Reporting item in the host's capability sidebar opens the workspace. The host's shared Help toolbar resolves Reporting's contextual contribution when selected.

| Screen / default route | Purpose, controls and access |
|---|---|
| Dashboard /reporting | Permitted recent runs, available reports, coverage/freshness and enabled actions (report.view). |
| Catalogue /reporting/reports | Accessible structured filters, selected free-text discovery, curated templates, create and permitted report selection (report.view/define). |
| Definition editor /reporting/reports/new and /reporting/reports/:id/edit | Approved source, measure, typed parameter and period controls, safe preview, validation, save and publication (report.define/publish). |
| Detail /reporting/reports/:id | Published revision, purpose, provenance, run/refresh and enabled schedule/export actions (report.view/run/schedule/export). |
| History and result /reporting/runs and /reporting/runs/:id | Queue/history, progress, cancellation, qualified tables/charts, paging, permitted drill-down, source lineage, partial/stale/suppressed/unknown states and export/revocation controls (report.view/cancel/export/revoke). |
| Plans and review /reporting/distribution and /reporting/approvals | Enabled schedule/recipient/channel/expiry controls, review context and external procedure status, activation, pause, revoke, occurrence and receipt reconciliation (report.schedule/distribute/approve-distribution). |
| Administration /reporting/administration | Scoped source readiness, settings/limits, templates, authority and retention references, delivery reconciliation and evidence diagnostics (report.admin). |

Initial GUI includes dashboard, catalogue, constrained editor, detail, results/history; other controls appear only for enabled and authorised modes. Disabled or denied, empty, loading, failed, stale, partial, cancelled, unknown and suppressed states are distinct; give safe correction/recovery actions. Use server-side access on every operation, not visibility alone. On scope/navigation change clear protected transient state and restore predictable focus. Provide responsive keyboard/touch interaction, semantic controls, accessible progress/errors and an equivalent data table for every chart; never rely on colour alone. Follow the [Presentation Standard](../../standards/presentation-standard.md), Theme Manager semantic tokens and shared UI. The independent reference host uses the approved application shell and real public interfaces.

Reporting owns native help in `help/` and contributes stable release-compatible context/topic IDs: `reporting.overview`, `reporting.catalogue`, `reporting.definition`, `reporting.result`, `reporting.export`, `reporting.schedule`, `reporting.distribution`, `reporting.approval`, `reporting.administration`, `reporting.errors` and `reporting.privacy`. Cover metric meaning, source limitations, controls, safe error recovery, accessibility, approval and disclosure; general user topics and protected operator/reviewer guidance have explicit visibility. Initial language en-GB; approved translations retain topic identity. Apply ADR-0011 resource discovery, validation, compatible fallback and safe rendering, without copying developer documentation or requiring Help merely to contribute. Essential labels and correction instructions work without Help.

Reporting independently owns `i18n/` messages in namespace `reporting`: screen titles, navigation, action labels, field/measure definitions, status/quality/uncertainty, policy/disclosure, help links, validation, errors (§3) and accessible chart/table/progress descriptions. Define stable key families and typed parameters (bounded labels, counts, quantities, timestamps, revisions and safe references); no secrets or unrestricted source values. Supply complete en-GB initial messages, approved host locale/overrides and deterministic fallback, BCP 47, CLDR/ECMA-402 formatting, plurals and language/direction metadata. Validate catalogue coverage and parameters; do not hard-code user-facing copy. Help and message contributions are independent.

## 7. Acceptance criteria

<a id="10-conceptual-acceptance-and-completion"></a>

Apply the four gates in [Contributing](../../../CONTRIBUTING.md). The following are artefact-specific required outcomes, not executed evidence.

| Gate | Observable acceptance condition |
|---|---|
| G2 | Complete initial-release functionality, public typed and selected HTTP contracts, source contribution/schema, store, outbox, permissions, source-owned errors, settings, help/messages and applicable presentation; all enabled-mode dependencies and unresolved authority conditions reconciled. No unsupported feature is advertised. |
| G3 | A minimal independent consumer using root CONTRACT.md alone composes the selected mode within ADR-0012's 50-line ceiling. Missing/incompatible required providers fail safely; optional absent modes remain explicit. Real scoped database and source contracts exercise owner-local commits, migration, restart, revocation and recovery without private cross-owner access. |
| G3 | Authorised single-source measures match known source facts, units, precision, population, period, revisions, lineage and coverage; real empty/zero differs from missing, stale, suppressed, partial or unknown. Invalid fields/formulas/units/windows and excessive work are refused without unsafe execution. Demonstrate the capacity target and configured bounds in §2, including source contention and overload. |
| G3 | Replayed, reordered, corrected, restricted and withdrawn source facts do not double count or regress checkpoints; refresh preserves qualified history, recovery reapplies current access and retention, cancelled runs cannot publish. Interrupted commits, lost responses and retry preserve truthful status. |
| G3 | Tenant/group/resource and source isolation, assurance, access changes, small-cohort and differencing protection, direct typed/HTTP parity, drill-down and file retrieval refusal, safe output and erasure/hold are demonstrated. Protected operations honour mandatory Audit custody; diagnostic outage cannot invent or reverse a result. |
| G3 | Enabled scheduling and delivery: valid plan, governed independent review where required, direct authorised execution without unnecessary procedure, invalid/stale/replayed evidence refusal, current recipient recheck, expiry/revocation, occurrence idempotency, lost transport response reconciliation and distinct accepted/delivered/read states. Retained export and external exchange use real accepted providers and qualified disposition evidence. |
| G3 | Enabled GUI uses actual public queries/commands; accessible chart/table equivalence, keyboard/focus, adaptive layout, theme, localisation, context help, safe statuses and complete user journeys demonstrated. Resource contribution and compatible upgrade require no copied host resources. |
| G4 | Representative host performs actual source operations and produces qualified reports through public composition, including source corrections, disclosure, optional provider failure, real diagnostics/accountable evidence, lifecycle and recovery. Source transactions continue without Reporting. Verify dependency direction, actual wiring cost, compatible upgrades, shared capacity and coordinated restore with selected provider revisions. |

