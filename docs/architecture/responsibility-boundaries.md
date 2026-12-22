# Responsibility boundaries

**Summary:** Identifies the approved owners of responsibilities that meet across artefacts. Each owner's specification defines its functionality and interfaces. These allocations do not create new artefacts or mandatory dependencies.

Apply FAC-D01–08, EMP-02/03, ORG-01–06 and the accepted ADRs.

## Installation and shared service authorities

The [Installation Architecture](installation-architecture.md) defines the generic operating boundaries. The following allocations apply under ADR-0005, ADR-0011, ADR-0012, ADR-0017, ADR-0018, ADR-0019 and ADR-0022.

| Authority | Retained responsibility |
|---|---|
| Infrastructure | Exclusive environment provision, Domain 1 administration, scoped resources, deployment and qualified recovery |
| Site Hosting | Minimal hosted-site routing records, verified hostname/site bindings, trusted host resolution and ingress readiness with limitations; not site content or settings, infrastructure deployment or digital ownership |
| IAM Integration | Reusable IAM composition and administrative activation, delegation and recovery coordination; host owns overall installation orchestration |
| Identity, Authentication, Authorisation and Profile | Digital standing and membership; credentials, sessions and assurance; resource access decisions; descriptive personal information respectively |
| Configuration and Policy | Effective technical settings; governed policy management and evaluation respectively. Neither owns another authority's lifecycle state |
| Workflow | Durable procedural execution and completion; no transfer of operation authority or circular bootstrap dependency |
| Notifications and Mailer | Applicable invitation and lifecycle delivery; no account activation authority |
| Audit, Logging and Observability | Accountable evidence custody; diagnostics; qualified health, metrics and traces respectively |
| Federation | Peer trust and controlled inter-installation exchange; no shared internal authority |

## Shared information and consumption authorities

Apply [Information architecture](information.md) for common information and lifecycle rules.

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

**FAC-D01:** [Party](../capabilities/party/capability-record.md) owns tenant-scoped references to real-world counterparties, including people without accounts. Identity owns principals, groups and tenants; Profile owns descriptive personal information. Verification owns attestations and their limitations. Legal registries remain authoritative for registered facts.

A party reference or representation record does not prove legal existence, authority, tax status or access. Do not match people globally or disclose information across tenants without authority. The relevant business owner determines buyer, seller, employer, payer and beneficiary roles.

## FAC-03 — Payroll

**FAC-D02 / EMP-02:** [Payroll](../capabilities/payroll/capability-record.md) owns pay calculations and approval, pay statements, liabilities, adjustments, filing and disbursement instructions and their confirmed or outstanding results. It holds only the payee pay destinations and statutory pay particulars needed for those purposes, and its own qualified pay rules.

Employment owns engagements, contractual pay and leave. Time & Attendance owns approved actual hours. Legal Compliance qualifies applicable jurisdictional rules. Accounting owns ledger and settlement recognition; external payment authorities retain their responsibility. Do not assume Payment Gateway supports generic bank transfers.

## FAC-04 — Workforce Scheduling

**FAC-D03 / EMP-03:** [Workforce Scheduling](../capabilities/workforce-scheduling/capability-record.md) owns planned shifts, rosters, rostering availability, assignment offers and acceptance, coverage, conflicts and revisions.

Employment owns engagement, contractual working patterns and leave. Time & Attendance owns actual work observations and approved statements. Qualification and Verification supply evidence; Facility and Booking own spaces, capacity and reservations. Scheduler executes technical triggers, not workforce plans.

A planned shift does not prove attendance, pay entitlement, assignment authority or legal compliance. No independent calendar master is authorised.

## FAC-05 — Budget and establishment

**FAC-D04:** [Accounting](../capabilities/accounting/capability-record.md) owns financial budgets, approved allocations and commitment controls for each book and legal entity. Project owns its plans and targets and may request financial allocations. Distinguish planned, approved, reserved, committed, recognised and settled amounts; report a reservation only when the responsible owner confirms it.

[Employment](../capabilities/employment/capability-record.md) owns approved establishment capacity and actual occupancy. Accounting owns the financial mandate. Job owns position definitions; Recruitment owns approved vacancies and selection.

Staffing approval neither creates employment nor reserves money. Each capacity owner controls its reservations. No independent Finance or establishment capability is approved.

## FAC-07 — Commercial agreements and procurement

**FAC-D05:** Order owns purchase and sale commitments, approved purchase requests that mature into orders, amendments, fulfilment and return obligations. Subscription, Employment and Membership own their specialist agreements. Billing owns charging and Accounting owns financial recognition.

Publisher owns documents and publication, not executable contractual obligations. Party owns counterparty references, not agreements. Use qualified external references and accepted versioned terms; never infer assent. No new Procurement, CRM or Contracts artefact is authorised.

<a id="decision-and-acceptance-gate"></a>

## Canonical specifications and acceptance

The [catalogue](../catalogue.md) identifies the responsible specifications. Implementation acceptance and jurisdiction-specific legal qualification remain separate.

<a id="residual-agreement-assessment--fac-d05"></a>

## General agreements — FAC-D06

Order owns purchase and sale framework terms tied to its commercial commitments, including counterparties, approved price and quantity, validity, call-off limits, changes, cancellation and resulting orders. Subscription, Employment and Membership retain their specialist agreements.

Leases, licences, service levels, financing, partnerships and settlements remain with their designated authority. Other owners may consume evidenced terms without acquiring general agreement authority. A published document, procedural approval, audit record or counterparty reference does not prove assent.

No independent general Contracts capability is approved. Outside Order's framework terms and existing specialist ownership, use qualified external references. Record authority, accepted immutable term revisions, parties and representation, scope, effective period, provenance, amendment and withdrawal. Refuse unsupported native operations.

<a id="resolved-owner-decisions-fac-09"></a>

## Attendance, accounting and workflow (FAC-09)

**FAC-D07 — Attendance:** Attendance owns participation and generic presence evidence, including corrections. Booking owns reservations; Enrolment owns admission. Work hours and educational outcomes have separate owners. Training owns learning interpretation and verified learning participation. It may use Attendance evidence or collect specialist evidence without duplicating a generic roster. Apply ATT-01–11, with ATT-08 governing implementation acceptance. Apply relevant law and mandatory standards; guidance is not proof of compliance.

**FAC-D08 — Accounting:** Accounting owns recognition, reconciliation, financial reports, approved budgets and allocations, capitalisation, expense, revenue timing, valuation and cost allocation. Inventory and Manufacturing supply operational quantities and costs; Payroll supplies approved liabilities; Party supplies qualified counterparty facts.

Identify one authority for each entity, book, fact and period. Preserve the approved reporting basis and limitations. Accounting owns neither payroll calculation nor a duplicate external ledger. Refuse unsupported regimes and reconcile CW-10 under these boundaries.

**FAC-12:** Workflow cannot waive a binding procedure. Apply ADR-0018 and the constrained emergency authority in ADR-0007. Order, Attendance, Training and Accounting must preserve this boundary.

## Organisational positions, appointments and reporting relationships

**ORG-01–06:** [Organisation Console](../compositions/organisation-console/compositions-record.md) owns reusable organisational archetypes, validation and composition, not authoritative business records. Office and other specialisations use its public composition contract. Configuration owns effective selections and overrides. No independent Organisation Model or datastore is authorised.

[Job](../capabilities/job/capability-record.md) owns reusable position definitions, including employed, voluntary, elected, appointed and unpaid positions. Employment owns employment appointments, engagements, assignments and occupancy. A position is not an appointment, legal mandate, permission or employment agreement.

Non-employment appointments remain with the domain or external authority competent to establish, amend and end them. Identity owns digital governance appointments within its security scope; Party owns representation evidence. Membership owns participation, not office-holding. Project and Task retain operational assignments. None owns a general appointment master.

The authority establishing a reporting relationship owns it. Distinguish administrative, employment and functional reporting from security hierarchy, legal representation and delegation. Record direction, scope, effective period, provenance and applicable constraints, including prohibited cycles. A group parent or role is not evidence of line management.

An appointment or reporting projection identifies its source, subject, applicable position revision, scope, authority, status, effective period and provenance. A person without an account may use an authorised Party reference. Apply current source disclosure and corrections.

Console presents these facts and forwards authorised requests through the owner's public contract. Qualify unknown, disputed, incomplete or unavailable facts. Refuse unsupported native management; do not create substitute records in Console, Configuration, IAM or Job.

Reassess cross-domain appointment or reporting ownership only when demonstrated needs cannot be met by existing owners. A new owner or material expansion requires approval.

## Authority, policy, procedure, execution and accountability

Apply [ADR-0018](../decisions/ADR-0018-policy-governance-and-commercial-entitlements.md#separation-of-authority-policy-procedure-execution-and-accountability). Policy owns governed rules and evaluation. Workflow owns procedural completion. The operation owner enforces the requirements and commits its own result. An approved payroll release procedure, for example, does not itself release payroll.

TEN/COM/OWN and detailed policy proposals retain their provisional scope. The host coordinates commercial onboarding, service selection, paywall and context selection without owning reusable policy or procedure state. The operator's business tenant is distinct from the installation and participates in commercial transactions separately.

## Native interrogation and cross-domain reporting

Source owners retain authorised native queries, exports and disclosure under the Capability Standard. Reporting owns derived analytical reports, templates, cross-source reconciliation, scheduling and distribution. Native queries do not require Reporting; Reporting uses approved public contracts rather than duplicating source queries or authoritative records.

## Unresolved matters

No general agreement owner is approved. Reassess only when concrete cross-domain obligation management, leasing, licensing or financing needs justify a native lifecycle.
