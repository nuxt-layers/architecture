# Responsibility boundaries

**Status:** Approved responsibility boundaries FAC-D01–08 and EMP-02/03. No new implementation repository or package is authorised by this specification.

This model establishes cross-owner responsibility allocations and retained decision constraints. Individual functional lists, lifecycle and operating details below are binding within their accepted scope until reconciled into the responsible artefact specifications under ADR-0004; they do not constitute separate artefact designs. Retain the allocations here and relocate the Party, Payroll, Workforce Scheduling, Accounting and other owner-specific detail in their respective conceptual reviews.

## FAC-02 — Party

**FAC-D01:** Party owns tenant-scoped references to real-world counterparties, including people without accounts. Identity owns principals, groups and tenants. Profile owns descriptive personal facts. Verification owns attestations and trust findings with their evidence and limitations. Legal registries remain authoritative for external registered facts.

Party owns local identity, legal form, name, identifier, address and contact references, with evidence and limitations. It records provenance, effective dates, tenant/principal/profile links, duplicate/merge/split/correction lifecycle, permitted representation evidence and disclosure. A Party record is not proof of legal existence, authority, tax status or access.

Account linkage is optional and independently authorised. Prohibit global person matching and cross-tenant disclosure. Reference existing Profile facts. Party may retain necessary, minimised contact facts for non-account parties only where no existing owner supplies them, subject to privacy and legal obligations. Source domains own buyer, seller, employer, payer and beneficiary roles. Party supplies scoped directory labels, never grants those roles.

## FAC-03 — Payroll

**FAC-D02 / EMP-02.** Payroll owns versioned pay-run calculations and approval, gross and net earnings, deductions and contributions (including their basis and limitations), employer liabilities, adjustments and pay statements. It issues filing and disbursement instructions and records confirmed receipts and outstanding reconciliation.

Employment owns engagements and approved contractual pay and leave information. Time & Attendance owns approved actual hours; Legal Compliance supplies applicable jurisdictional rules and their limitations. Accounting owns ledger and settlement recognition. External payment authorities retain their responsibility. Do not assume Payment Gateway supports generic bank transfers.

Calculate statutory pay only for verified jurisdictions and rules. Select an external payroll authority by employer, pay regime and effective period where needed. Refuse unsupported tax or legal calculations rather than approximate them. Manual evidence intake may support operation without claiming statutory calculation.

## FAC-04 — Workforce Scheduling

**FAC-D03 / EMP-03.** Workforce Scheduling owns planned shifts, published rosters, assignment offers/acceptance, availability declarations for rostering, coverage, conflicts, revisions, approved changes and withdrawal. Employment owns engagement, contractual working patterns and leave entitlement; Time & Attendance owns actual observations and approved statements; Qualification/Verification supply evidence; Facility/Booking own spaces/capacity/reservations; Scheduler executes technical triggers only. Do not infer attendance, pay, assignment authority or legal compliance from a published shift. Support manual rostering first, optional bounded optimisation later, with explainable constraints and human approval. No separate calendar master.

## FAC-05 — Budget and establishment

**FAC-D04:** Accounting owns financial budget baselines and evidence of approved allocations and commitment controls for each book and legal entity. It does not own orders or employment. Project owns its plans and targets and may request approved financial allocations. Distinguish planned, approved, reserved, committed, recognised and settled amounts. Do not report a reservation without confirmation from the responsible owner.

Employment owns approved workforce establishment allocations: employer, organisational scope, position and version, capacity unit (headcount or FTE), effective period and approved financial mandate reference. Job owns reusable position definitions; Recruitment owns approved vacancies and selection; Employment owns actual occupancy. Staffing approval neither creates employment nor reserves money. The responsible artefact reserves and releases capacity atomically. State the authority and limitations of external finance or HR providers. No separate Finance or establishment capability is currently approved. These responsibilities are approved design requirements, not implemented interfaces.

## FAC-07 — Commercial agreements and procurement

**FAC-D05:** Order owns sales/purchase commitments, approved purchase requests that mature into orders, amendments and fulfilment/return obligations; do not invent an all-purpose procurement owner. Subscription owns recurring service/entitlement agreements; Employment and Membership retain their specialist agreements. Publisher owns document versions and publication, not executable contractual obligations. Party owns counterparty identity, not agreements. Billing owns rating and charging arrangements; Accounting owns financial recognition. Apply FAC-D06 below for framework terms and other agreements. Use external references with their authority and limitations stated and versioned accepted term snapshots from the responsible owner; never infer assent. No automatic new Procurement, CRM or Contracts artefact.

<a id="decision-and-acceptance-gate"></a>

## Canonical specifications and acceptance

Canonical specifications: [Party](../capabilities/party/capability-record.md), [Payroll](../capabilities/payroll/capability-record.md), [Workforce Scheduling](../capabilities/workforce-scheduling/capability-record.md). Accounting and Employment retain the approved additional boundaries. No new Contracts artefact is approved. Implementation, packaging and deployment-specific legal qualification remain independent.

<a id="residual-agreement-assessment--fac-d05"></a>

## General agreements — FAC-D06

Order owns purchase/sale framework terms tied to its commercial commitments: versioned counterparties, approved price/quantity/validity, call-off limits, amendment, cancellation and resulting orders. Subscription, Employment and Membership retain their specialist agreements.

Other agreements, including leases, licences, service levels, financing, partnerships and settlements, retain their designated authority. Source owners may consume evidenced terms without acquiring general agreement authority. Publisher owns documents, Workflow owns procedural approval outcomes, Audit owns accountable evidence custody and Party owns counterparty evidence. None proves contractual assent.

**FAC-D06:** No independent general Contracts capability is approved. Outside Order's framework terms, retain external agreement references with their authority and limitations stated until a justified cross-domain native lifecycle is approved. Require explicit authority, accepted immutable term revisions, parties and representation, scope, effective period, provenance, amendments and expiry/withdrawal. Never invent a local agreement master. Fail closed on unsupported native operations or use the designated external authority. Reassess only when actual multi-domain obligation management, lease, licensing or financing needs justify it.

<a id="resolved-owner-decisions-fac-09"></a>

## Attendance, accounting and workflow (FAC-09)

**FAC-D07 — Attendance:** Apply ATT-01–07 and ATT-09–11; ATT-08 governs implementation acceptance. Attendance owns activity participation and generic presence evidence/corrections, not Booking reservations, Enrolment admission, work hours or learning achievement. Training owns educational interpretation and verified learning-participation determinations; may reference immutable Attendance evidence or collect specialist evidence independently, without a duplicate generic roster. Standards mapping is guidance subject to minimum mandatory requirements and the law applicable to the deployment.

**FAC-D08 — Accounting:** The minimum functionality is opening balances, balanced journals, corrections, accounts receivable and payable, reconciliation, period close, financial reports and exports (with their basis and limitations), and approved budgets and allocations.

Accounting owns recognition, capitalisation and expense, revenue timing, valuation and cost allocation under the entity's approved reporting basis. Inventory and Manufacturing supply operational quantities and costs; Payroll supplies approved liabilities; Party supplies counterparty information with evidence and limitations. Do not assume universal accounting or tax rules. Accounting does not calculate payroll or duplicate an external ledger.

Identify the authoritative owner for each entity, book, fact and period. Control migration between authorities, resolve uncertain results through reconciliation, and state the applicable reporting basis and limitations. Refuse unsupported regimes. Verify jurisdiction, provider capabilities and conformance before deployment. Reconcile CW-10 against these boundaries.

FAC-12: Workflow cannot independently waive a binding procedural condition. Apply ADR-0018 for policy, procedure and execution boundaries and ADR-0007 for the explicitly constrained emergency authority. The canonical Order, Attendance, Training and Accounting conceptual specifications must reflect these boundaries; this is not an implementation claim.

## Organisational positions, appointments and reporting relationships

**ORG-01–06:** [Organisation Console](../compositions/organisation-console/compositions-record.md) owns declarative archetypes, common validation and composition, not authoritative organisational business records. Office and other organisational specialisations reuse that public composition contract for common functionality. Configuration owns effective selections and overrides. No independent Organisation Model capability or datastore is authorised.

[Job](../capabilities/job/capability-record.md) owns reusable, versioned organisational position definitions, including employed, voluntary, elected, appointed and unpaid positions. Employment owns employment-specific appointments, engagements, assignments and occupancy. A position definition is not an appointment, legal mandate, permission or employment agreement.

Non-employment appointments remain with the business domain or designated external authority competent to establish, amend and end them. Identity owns only digital governance appointments within its existing security scope; Party owns legal representation evidence within its existing scope, not the general appointment lifecycle. Membership owns scheme participation and must not infer office-holding from membership. Project and Task retain their own operational assignments. None acquires a generic appointment master by implication.

Actual reporting relationships remain with the authority that establishes them, separately from Identity hierarchy, security grants, legal representation and task delegation. Distinguish administrative, employment, functional and other reporting types; preserve direction, scope, effective interval, provenance and limitations. Do not infer a line manager from group parentage or a security role. The source authority validates applicable relationship constraints, including prohibited cycles where relevant to the relationship type.

An appointment or reporting projection must retain authoritative references, position revision where applicable, subject reference (including an authorised Party reference for a person without an account), scope, authority, status, effective period and provenance. Apply source-controlled disclosure and corrections. Console may compose these facts and forward authorised intents only to a published owner contract; unknown, disputed, unavailable and incomplete evidence remains qualified. Where no native owner or designated external authority supports the operation, refuse native management. Do not persist substitute records in Console, Configuration, IAM or Job.

Reassess a native cross-domain appointment or reporting lifecycle only when concrete requirements demonstrate that existing owners cannot accommodate it coherently. Any new owner or material expansion requires separate architectural approval.

## Authority, policy, procedure, execution and accountability

Apply [ADR-0018](../decisions/ADR-0018-policy-governance-and-commercial-entitlements.md#separation-of-authority-policy-procedure-execution-and-accountability) as the authoritative ownership allocation, including Policy's management and evaluation boundary. Keep business state transitions distinct from procedural approval: for example, an authorised payroll release or ownership transfer may require a policy-defined procedure, but the procedure result does not release payroll or change ownership. The operation owner retains the authoritative transition and result. No procedural state is transferred into the authority or business owner merely to integrate the procedure.

## Native interrogation and cross-domain reporting

Source owners retain authorised native interrogation, export, query semantics and disclosure decisions under the Capability Standard. Reporting owns derived analytical reports, report templates, reconciliation across sources, scheduling and distribution. Native interrogation does not require Reporting. Reporting consumes only approved source contracts; it does not acquire authoritative source data or duplicate native operational queries.

## Architectural relationships

- [party](../capabilities/party/capability-record.md): Owns scoped counterparty references, not digital identity or legal attestations.
- [identity](../capabilities/identity/capability-record.md): Owns digital identity and standing.
- [profile](../capabilities/profile/capability-record.md): Owns descriptive personal facts.
- [verification](../capabilities/verification/capability-record.md): Owns verification evidence and findings, including their limitations.
- [payroll](../capabilities/payroll/capability-record.md): Owns approved pay-run calculation and filing and disbursement evidence with its limitations.
- [employment](../capabilities/employment/capability-record.md): Owns engagement, contractual terms and establishment occupancy.
- [time-attendance](../capabilities/time-attendance/capability-record.md): Owns actual work observations and approved statements.
- [workforce-scheduling](../capabilities/workforce-scheduling/capability-record.md): Owns planned shifts and rosters, not actual attendance.
- [scheduler](../services/scheduler/services-record.md): Executes technical triggers, not workforce planning.
- [accounting](../capabilities/accounting/capability-record.md): Owns ledger recognition, budgets, allocations and valuation with its basis and limitations.
- [inventory](../capabilities/inventory/capability-record.md): Supply operational quantity and cost evidence to Accounting.
- [manufacturing](../capabilities/manufacturing/capability-record.md): Supply operational quantity and cost evidence to Accounting.
- [order](../capabilities/order/capability-record.md): Owns purchase and sale framework agreements.
- [attendance](../capabilities/attendance/capability-record.md): Owns generic participation and presence evidence.
- [training](../capabilities/training/capability-record.md): Owns specialist educational determination.
- [workflow](../capabilities/workflow/capability-record.md): Owns procedural execution and completion; cannot waive binding procedural conditions.

### Unresolved matters

- Independent native general agreement owner: Current scope retains the designated external authority, with evidence of that authority outside Order framework agreements; reassess only when justified.
