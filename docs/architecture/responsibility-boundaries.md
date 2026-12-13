# Responsibility boundaries

**Status:** Approved cross-artefact responsibility allocations (FAC-D01–08, EMP-02/03 and ORG-01–06). No new implementation repository or package is authorised by this specification.

This model establishes cross-owner responsibility allocations and retained decision constraints. Named artefacts are identified only to establish approved ownership and indispensable cross-artefact boundaries under ADR-0004. The responsible artefact specification owns its individual functionality, information lifecycle, interfaces and acceptance. Accepted ADRs retain precedence; the following allocations do not introduce new artefacts, ownership or mandatory dependencies.

## Installation and shared service authorities

The [Installation Architecture](installation-architecture.md) defines the generic operating boundaries. The existing designated owners retain the following approved allocations, subject to ADR-0005, ADR-0011, ADR-0012, ADR-0017, ADR-0018, ADR-0019 and ADR-0022.

| Authority | Retained responsibility |
|---|---|
| Infrastructure | Exclusive environment provision, Domain 1 administration, scoped resources, deployment and qualified recovery |
| Site Hosting | Verified hostname/site binding and ingress readiness with limitations, not infrastructure deployment or digital ownership |
| IAM Integration | Reusable IAM composition and administrative activation, delegation and recovery coordination; host owns overall installation orchestration |
| Identity, Authentication, Authorisation and Profile | Digital standing and membership; credentials, sessions and assurance; resource access decisions; descriptive personal information respectively |
| Configuration and Policy | Effective technical settings; governed policy management and evaluation respectively. Neither owns another authority's lifecycle state |
| Workflow | Durable procedural execution and completion; no transfer of operation authority or circular bootstrap dependency |
| Notifications and Mailer | Applicable invitation and lifecycle delivery; no account activation authority |
| Audit, Logging and Observability | Accountable evidence custody; diagnostics; qualified health, metrics and traces respectively |
| Federation | Peer trust and controlled inter-installation exchange; no shared internal authority |

## Shared information and consumption authorities

Apply [Information architecture](information.md) for common semantic and lifecycle rules. These allocations identify existing authorities, not additional mandatory dependencies.

| Subject | Designated authority |
|---|---|
| Native guidance, interface messages and translation | Help owns reusable resource handling, contextual resolution and presentation; source owns content and release-compatible messages; designated message assembly is independent; Localisation owns translation workflow. Apply ADR-0011 |
| Reusable information discovery | Search owns reusable full-text, multilingual, semantic and cross-domain retrieval and its approved projection contract and derived indexes under ADR-0022. Source owners retain authoritative queries, disclosure and detail/actions |
| Shared vocabulary and metadata | Metadata owns shared vocabulary contracts; the source owns its assignments |
| Committed events and transport | Originating owner owns events and outbox; Message Queue owns transport envelope and delivery, not source outcomes |
| Asset references and byte/media operations | Record owner owns the business reference; Storage and Media retain their published interfaces |
| Safe error projection and temporal interpretation | Error Normalisation owns common advisory error shapes; Clock owns temporal interpretation contracts. Neither determines a source's business outcome |
| FAC-06 — consumption evidence | Resource owners (including Storage, Inventory, Warehouse, Booking and Logistics where applicable) own actual measurements and corrections. Subscription owns contractual allowances and seat allocation; Billing owns rating, assessed charges and charge adjustments; Reporting owns derived analytical views. No independent Usage capability or duplicate metering ledger |

## FAC-02 — Party

**FAC-D01:** Party owns tenant-scoped references to real-world counterparties, including people without accounts. Identity owns principals, groups and tenants. Profile owns descriptive personal facts. Verification owns attestations and trust findings with their evidence and limitations. Legal registries remain authoritative for external registered facts.

Party owns qualified local party references and representation evidence, not proof of legal existence, authority, tax status or access. Prohibit global person matching and unauthorised cross-tenant disclosure. Source domains own buyer, seller, employer, payer and beneficiary roles. Apply the [Party specification](../capabilities/party/capability-record.md).

## FAC-03 — Payroll

**FAC-D02 / EMP-02.** Payroll owns versioned pay-run calculations and approval, gross and net earnings, deductions and contributions (including their basis and limitations), employer liabilities, adjustments and pay statements. It issues filing and disbursement instructions and records confirmed receipts and outstanding reconciliation.

Employment owns engagements and approved contractual pay and leave information. Time & Attendance owns approved actual hours; Legal Compliance supplies applicable jurisdictional rules and their limitations. Accounting owns ledger and settlement recognition. External payment authorities retain their responsibility. Do not assume Payment Gateway supports generic bank transfers.

Apply [Payroll](../capabilities/payroll/capability-record.md) for qualified native or designated external calculation, correction and reconciliation.

## FAC-04 — Workforce Scheduling

**FAC-D03 / EMP-03.** Workforce Scheduling owns planned shifts, published rosters, assignment offers/acceptance, availability declarations for rostering, coverage, conflicts, revisions, approved changes and withdrawal. Employment owns engagement, contractual working patterns and leave entitlement; Time & Attendance owns actual observations and approved statements; Qualification/Verification supply evidence; Facility/Booking own spaces/capacity/reservations; Scheduler executes technical triggers only. Do not infer attendance, pay, assignment authority or legal compliance from a published shift. No separate calendar master. Apply [Workforce Scheduling](../capabilities/workforce-scheduling/capability-record.md).

## FAC-05 — Budget and establishment

**FAC-D04:** Accounting owns financial budget baselines and evidence of approved allocations and commitment controls for each book and legal entity. It does not own orders or employment. Project owns its plans and targets and may request approved financial allocations. Distinguish planned, approved, reserved, committed, recognised and settled amounts. Do not report a reservation without confirmation from the responsible owner.

Employment owns approved workforce establishment allocations and actual occupancy; Accounting owns the financial mandate. Job owns reusable position definitions; Recruitment owns approved vacancies and selection. Staffing approval neither creates employment nor reserves money. The responsible artefact controls capacity reservations; apply [Employment](../capabilities/employment/capability-record.md) and [Accounting](../capabilities/accounting/capability-record.md). No separate Finance or establishment capability is currently approved. These responsibilities are approved design requirements, not implemented interfaces.

## FAC-07 — Commercial agreements and procurement

**FAC-D05:** Order owns sales/purchase commitments, approved purchase requests that mature into orders, amendments and fulfilment/return obligations; do not invent an all-purpose procurement owner. Subscription owns recurring service/entitlement agreements; Employment and Membership retain their specialist agreements. Publisher owns document versions and publication, not executable contractual obligations. Party owns counterparty identity, not agreements. Billing owns rating and charging arrangements; Accounting owns financial recognition. Apply FAC-D06 below for framework terms and other agreements. Use external references with their authority and limitations stated and versioned accepted term snapshots from the responsible owner; never infer assent. No automatic new Procurement, CRM or Contracts artefact.

<a id="decision-and-acceptance-gate"></a>

## Canonical specifications and acceptance

Each named authority owns its conceptual specification and implemented public contract. Discover them through the [catalogue](../catalogue.md). Implementation, packaging and deployment-specific legal qualification remain independent.

<a id="residual-agreement-assessment--fac-d05"></a>

## General agreements — FAC-D06

Order owns purchase/sale framework terms tied to its commercial commitments: versioned counterparties, approved price/quantity/validity, call-off limits, amendment, cancellation and resulting orders. Subscription, Employment and Membership retain their specialist agreements.

Other agreements, including leases, licences, service levels, financing, partnerships and settlements, retain their designated authority. Source owners may consume evidenced terms without acquiring general agreement authority. Publisher owns documents, Workflow owns procedural approval outcomes, Audit owns accountable evidence custody and Party owns counterparty evidence. None proves contractual assent.

**FAC-D06:** No independent general Contracts capability is approved. Outside Order's framework terms, retain external agreement references with their authority and limitations stated until a justified cross-domain native lifecycle is approved. Require explicit authority, accepted immutable term revisions, parties and representation, scope, effective period, provenance, amendments and expiry/withdrawal. Never invent a local agreement master. Fail closed on unsupported native operations or use the designated external authority. Reassess only when actual multi-domain obligation management, lease, licensing or financing needs justify it.

<a id="resolved-owner-decisions-fac-09"></a>

## Attendance, accounting and workflow (FAC-09)

**FAC-D07 — Attendance:** Apply ATT-01–07 and ATT-09–11; ATT-08 governs implementation acceptance. Attendance owns activity participation and generic presence evidence/corrections, not Booking reservations, Enrolment admission, work hours or learning achievement. Training owns educational interpretation and verified learning-participation determinations; may reference immutable Attendance evidence or collect specialist evidence independently, without a duplicate generic roster. Standards mapping is guidance subject to minimum mandatory requirements and the law applicable to the deployment.

**FAC-D08 — Accounting:** Accounting owns ledger recognition, reconciliation, reporting and approved financial budgets and allocations; see [Accounting](../capabilities/accounting/capability-record.md).

Accounting owns recognition, capitalisation and expense, revenue timing, valuation and cost allocation under the entity's approved reporting basis. Inventory and Manufacturing supply operational quantities and costs; Payroll supplies approved liabilities; Party supplies counterparty information with evidence and limitations. Do not assume universal accounting or tax rules. Accounting does not calculate payroll or duplicate an external ledger.

Identify one authoritative owner for each entity, book, fact and period; apply the Accounting specification for external authority, migration, reconciliation, qualified reporting basis and unsupported regimes. Reconcile CW-10 against these boundaries.

FAC-12: Workflow cannot independently waive a binding procedural condition. Apply ADR-0018 for policy, procedure and execution boundaries and ADR-0007 for the explicitly constrained emergency authority. The canonical Order, Attendance, Training and Accounting conceptual specifications must reflect these boundaries; this is not an implementation claim.

## Organisational positions, appointments and reporting relationships

**ORG-01–06:** [Organisation Console](../compositions/organisation-console/compositions-record.md) owns declarative archetypes, common validation and composition, not authoritative organisational business records. Office and other organisational specialisations reuse that public composition contract for common functionality. Configuration owns effective selections and overrides. No independent Organisation Model capability or datastore is authorised.

[Job](../capabilities/job/capability-record.md) owns reusable, versioned organisational position definitions, including employed, voluntary, elected, appointed and unpaid positions. Employment owns employment-specific appointments, engagements, assignments and occupancy. A position definition is not an appointment, legal mandate, permission or employment agreement.

Non-employment appointments remain with the business domain or designated external authority competent to establish, amend and end them. Identity owns only digital governance appointments within its existing security scope; Party owns legal representation evidence within its existing scope, not the general appointment lifecycle. Membership owns scheme participation and must not infer office-holding from membership. Project and Task retain their own operational assignments. None acquires a generic appointment master by implication.

Actual reporting relationships remain with the authority that establishes them, separately from Identity hierarchy, security grants, legal representation and task delegation. Distinguish administrative, employment, functional and other reporting types; preserve direction, scope, effective interval, provenance and limitations. Do not infer a line manager from group parentage or a security role. The source authority validates applicable relationship constraints, including prohibited cycles where relevant to the relationship type.

An appointment or reporting projection must retain authoritative references, position revision where applicable, subject reference (including an authorised Party reference for a person without an account), scope, authority, status, effective period and provenance. Apply source-controlled disclosure and corrections. Console may compose these facts and forward authorised intents only to a published owner contract; unknown, disputed, unavailable and incomplete evidence remains qualified. Where no native owner or designated external authority supports the operation, refuse native management. Do not persist substitute records in Console, Configuration, IAM or Job.

Reassess a native cross-domain appointment or reporting lifecycle only when concrete requirements demonstrate that existing owners cannot accommodate it coherently. Any new owner or material expansion requires separate architectural approval.

## Authority, policy, procedure, execution and accountability

TEN/COM/OWN and detailed policy proposals retain their provisional scope. Host commercial onboarding coordinates service selection, paywall and context selection without acquiring governed policy or procedural state; the operator's business tenant is distinct from the installation and separately pays for or receives platform transactions under ADR-0018.

Apply [ADR-0018](../decisions/ADR-0018-policy-governance-and-commercial-entitlements.md#separation-of-authority-policy-procedure-execution-and-accountability) as the authoritative ownership allocation, including Policy's management and evaluation boundary. Keep business state transitions distinct from procedural approval: for example, an authorised payroll release or ownership transfer may require a policy-defined procedure, but the procedure result does not release payroll or change ownership. The operation owner retains the authoritative transition and result. No procedural state is transferred into the authority or business owner merely to integrate the procedure.

## Native interrogation and cross-domain reporting

Source owners retain authorised native interrogation, export, query semantics and disclosure decisions under the Capability Standard. Reporting owns derived analytical reports, report templates, reconciliation across sources, scheduling and distribution. Native interrogation does not require Reporting. Reporting consumes only approved source contracts; it does not acquire authoritative source data or duplicate native operational queries.

## Unresolved matters

<a id="architectural-relationships"></a>

- Independent native general agreement owner: Current scope retains the designated external authority, with evidence of that authority outside Order framework agreements; reassess only when justified.
