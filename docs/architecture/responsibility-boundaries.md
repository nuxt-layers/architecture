# Responsibility boundaries

**Status:** Approved responsibility boundaries FAC-D01–08 and EMP-02/03. No new implementation repository or package is authorised by this specification.

## FAC-02 — Party

**FAC-D01:** Party owns tenant-scoped real-world natural-person and organisational counterparty references, including parties without accounts. Identity owns principals/groups/tenants; Profile owns descriptive personal facts under its existing authority; Verification owns qualified attestations and trust findings; legal registries remain authoritative for external registered facts. Party owns local party identity, qualified legal form/name/identifier and address/contact references, source provenance, effective dates, relationship to tenant/principal/profile references, duplicate/merge/split/correction lifecycle, permitted representation evidence references and disclosure. A party record is not proof of legal existence, authority, tax status or access. No global person matching or cross-tenant disclosure; account linkage is optional and independently authorised. Existing Profile facts are referenced, not reowned. Where a non-account party's necessary contact data has no existing owner, Party may retain strictly minimised purpose-bound contact facts subject to Privacy and legal obligations. Domain roles (seller, buyer, employer, payer, beneficiary) remain source-owned relationship facts; Party may supply scoped directory labels but never grant those roles.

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

Order can own purchase/sale framework terms directly related to its commercial commitments: versioned supplier/buyer references, approved price/quantity/validity terms, call-off limits, amendment and cancellation, linkage to resulting orders. Subscription, Employment and Membership retain their specialist agreements. Other agreements (leases, licences, service-level undertakings, financing, partnership or settlement instruments) differ materially in authority and lifecycle; a common document is not a common executable obligation. Asset, Facility, Accounting, Legal Compliance and other source owners may consume independently evidenced terms but do not acquire general agreement authority by doing so. Publisher may retain the document, Workflow approval evidence, Party counterparty evidence; none proves contractual assent.

**FAC-D06:** Order owns only commercial purchase/sale framework terms and retain externally owned general agreements as qualified references until a demonstrated cross-domain native lifecycle warrants an independent Contracts capability. Require explicit authority designation, accepted immutable term revision, parties/representation, scope/effective period, provenance, amendments and expiry/withdrawal. No invented local agreement master. For unsupported native agreement management, fail closed or use the designated external authority; no silent transfer of obligations. This is a deliberate scope boundary, not a claim that every general agreement requirement has been implemented. Review again when lease/licensing/financing or multi-domain obligation-management requirements justify it.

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
