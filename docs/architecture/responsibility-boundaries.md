# Responsibility boundaries

**Status:** Approved responsibility boundaries FAC-D01–08 and EMP-02/03. No new implementation repository or package is authorised by this specification.

## FAC-02 — Party

**FAC-D01:** Party owns tenant-scoped references to real-world counterparties, including people without accounts. Identity owns principals, groups and tenants. Profile owns descriptive personal facts. Verification owns qualified attestations and trust findings. Legal registries remain authoritative for external registered facts.

Party owns local identity, qualified legal form/name/identifier and address/contact references. It records provenance, effective dates, tenant/principal/profile links, duplicate/merge/split/correction lifecycle, permitted representation evidence and disclosure. A Party record is not proof of legal existence, authority, tax status or access.

Account linkage is optional and independently authorised. Prohibit global person matching and cross-tenant disclosure. Reference existing Profile facts. Party may retain necessary, minimised contact facts for non-account parties only where no existing owner supplies them, subject to privacy and legal obligations. Source domains own buyer, seller, employer, payer and beneficiary roles. Party supplies scoped directory labels, never grants those roles.

## FAC-03 — Payroll

**FAC-D02 / EMP-02.** Payroll owns versioned pay-run calculation and approval, gross/net earnings, qualified deductions/contributions, employer liabilities, adjustments, pay statements, filing and disbursement instructions and qualified receipts/reconciliation. Employment owns engagement, approved contractual pay/leave facts; Time & Attendance owns approved actual hours; Legal Compliance supplies qualified jurisdiction rules; Accounting owns ledger and settlement recognition; external disbursement/provider authority remains separate. No generic bank transfer is presumed supported by Payment Gateway. Support native calculation only for explicitly verified jurisdiction/rule coverage; an external payroll authority may be selected per employer/pay regime and effective period. Unsupported tax/legal regimes fail closed, not approximate. Native manual evidence intake may preserve meaningful operation without claiming statutory calculation.

## FAC-04 — Workforce Scheduling

**FAC-D03 / EMP-03.** Workforce Scheduling owns planned shifts, published rosters, assignment offers/acceptance, availability declarations for rostering, coverage, conflicts, revisions, approved changes and withdrawal. Employment owns engagement, contractual working patterns and leave entitlement; Time & Attendance owns actual observations and approved statements; Qualification/Verification supply evidence; Facility/Booking own spaces/capacity/reservations; Scheduler executes technical triggers only. Do not infer attendance, pay, assignment authority or legal compliance from a published shift. Support manual rostering first, optional bounded optimisation later, with explainable constraints and human approval. No separate calendar master.

## FAC-05 — Budget and establishment

**FAC-D04:** Accounting owns financial budget baselines and governed allocation/commitment-control evidence for its book/legal-entity scope, without owning source orders or employment. Project retains its project plan/target and may request a separate approved financial allocation. Distinguish planned, approved, reserved, committed, recognised and settled; do not claim a reservation without authoritative confirmation. Employment owns approved workforce establishment allocations by employer, organisational scope, position definition/version, capacity unit (headcount/FTE), effective period and approved financial mandate reference. Job owns reusable position definitions; Recruitment owns approved recruitment openings and selection; Employment owns actual occupancy. Staffing authorisation does not create employment or reserve money. Reserve/release capacity atomically at its owner; external authoritative finance/HR provider modes are qualified. No separate Finance or establishment capability initially. These are approved conceptual extensions to existing owners, not implemented interfaces.

## FAC-07 — Commercial agreements and procurement

**FAC-D05:** Order owns sales/purchase commitments, approved purchase requests that mature into orders, amendments and fulfilment/return obligations; do not invent an all-purpose procurement owner. Subscription owns recurring service/entitlement agreements; Employment and Membership retain their specialist agreements. Publisher owns document versions and publication, not executable contractual obligations. Party owns counterparty identity, not agreements. Billing owns rating and charging arrangements; Accounting owns financial recognition. Apply FAC-D06 below for framework terms and other agreements. Use qualified external references and versioned accepted term snapshots from the responsible owner; never infer assent. No automatic new Procurement, CRM or Contracts artefact.

<a id="decision-and-acceptance-gate"></a>

## Canonical specifications and acceptance

Canonical specifications: [Party](../capabilities/party/capability-record.md), [Payroll](../capabilities/payroll/capability-record.md), [Workforce Scheduling](../capabilities/workforce-scheduling/capability-record.md). Accounting and Employment retain the approved additional boundaries. No new Contracts artefact is approved. Implementation, packaging and deployment-specific legal qualification remain independent.

<a id="residual-agreement-assessment--fac-d05"></a>

## General agreements — FAC-D06

Order owns purchase/sale framework terms tied to its commercial commitments: versioned counterparties, approved price/quantity/validity, call-off limits, amendment, cancellation and resulting orders. Subscription, Employment and Membership retain their specialist agreements.

Other agreements, including leases, licences, service levels, financing, partnerships and settlements, retain their designated authority. Source owners may consume evidenced terms without acquiring general agreement authority. Publisher owns documents, Workflow owns approval evidence and Party owns counterparty evidence. None proves contractual assent.

**FAC-D06:** No independent general Contracts capability is approved. Outside Order's framework terms, retain qualified external agreement references until a justified cross-domain native lifecycle is approved. Require explicit authority, accepted immutable term revisions, parties and representation, scope, effective period, provenance, amendments and expiry/withdrawal. Never invent a local agreement master. Fail closed on unsupported native operations or use the designated external authority. Reassess only when actual multi-domain obligation management, lease, licensing or financing needs justify it.

<a id="resolved-owner-decisions-fac-09"></a>

## Attendance, accounting and workflow (FAC-09)

**FAC-D07 — Attendance:** Apply ATT-01–07 and ATT-09–11; ATT-08 governs implementation acceptance. Attendance owns activity participation and generic presence evidence/corrections, not Booking reservations, Enrolment admission, work hours or learning achievement. Training owns educational interpretation and verified learning-participation determinations; may reference immutable Attendance evidence or collect specialist evidence independently, without a duplicate generic roster. Standards mapping is guidance subject to governing floors and qualified deployment-specific legal applicability.

**FAC-D08 — Accounting:** native minimum is opening balances, balanced journals, corrections, AR/AP, reconciliation, period close, qualified financial reports/export and approved budgets/allocations. Accounting owns recognition, capitalisation/expense, revenue timing, valuation and cost allocation according to the entity's approved applicable reporting basis; Inventory/Manufacturing supply operational quantity and cost evidence, Payroll supplies approved liabilities, Party supplies qualified counterparties. No universal accounting/tax rules, payroll calculation, or duplicate external ledger. Explicit per-entity/book/fact/period authority, controlled cutover, unknown reconciliation and qualified reporting basis are mandatory; unsupported regimes fail closed. Exact jurisdiction, technical provider capabilities and conformance are deployment gates. Reconcile CW-10 against these boundaries.

FAC-12: Workflow permits no independent emergency bypass of mandatory approvals. The canonical Order, Attendance, Training and Accounting conceptual specifications must reflect these boundaries; this is not an implementation claim.

## Architectural relationships

- [party](../capabilities/party/capability-record.md): Owns scoped counterparty references, not digital identity or legal attestations.
- [identity](../capabilities/identity/capability-record.md): Retain digital standing, descriptive personal facts and qualified evidence respectively.
- [profile](../capabilities/profile/capability-record.md): Retain digital standing, descriptive personal facts and qualified evidence respectively.
- [verification](../capabilities/verification/capability-record.md): Retain digital standing, descriptive personal facts and qualified evidence respectively.
- [payroll](../capabilities/payroll/capability-record.md): Owns approved pay-run calculation and qualified filing/disbursement evidence.
- [employment](../capabilities/employment/capability-record.md): Owns engagement, contractual terms and establishment occupancy.
- [time-attendance](../capabilities/time-attendance/capability-record.md): Owns actual work observations and approved statements.
- [workforce-scheduling](../capabilities/workforce-scheduling/capability-record.md): Owns planned shifts and rosters, not actual attendance.
- [scheduler](../services/scheduler/services-record.md): Executes technical triggers, not workforce planning.
- [accounting](../capabilities/accounting/capability-record.md): Owns ledger recognition, budgets, allocations and qualified valuation.
- [inventory](../capabilities/inventory/capability-record.md): Supply operational quantity and cost evidence to Accounting.
- [manufacturing](../capabilities/manufacturing/capability-record.md): Supply operational quantity and cost evidence to Accounting.
- [order](../capabilities/order/capability-record.md): Owns purchase and sale framework agreements.
- [attendance](../capabilities/attendance/capability-record.md): Owns generic participation and presence evidence.
- [training](../capabilities/training/capability-record.md): Owns specialist educational determination.
- [workflow](../capabilities/workflow/capability-record.md): Cannot bypass mandatory approvals.

### Unresolved matters

- Independent native general agreement owner: Current scope retains qualified external authority outside Order framework agreements; reassess only when justified.
