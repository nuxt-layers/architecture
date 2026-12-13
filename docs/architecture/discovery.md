# Artefact discovery and register

**Status:** Approved architectural model (ARCH-01–24). Apply accepted ADRs and standards; the conceptual inventory does not establish implemented interfaces.

## Authority and inventory

The [catalogue](../catalogue.md) and [architecture index](../architecture-index.json) provide conceptual discovery, not runtime authority. Keep stable identifiers, purpose, ownership, classification, intended interfaces and relationships distinct from actual implementation, deployment, operational status and verification evidence. Actual evidence remains with its owner. Unknown evidence is not proof of absence. Changes require bounded rationale, compatibility, security and consumer impact under accepted governing rules.

## Machine-readable definition

The [Artefact Definition](../artefact-definition.md) owns descriptor profiles, compatibility and the distinction between conceptual and implemented metadata. The descriptor identifies the canonical main record; follow its specification contents to discover authoritative companion documents without a separate manifest. Contract IDs/versions, required/optional providers, stable identities and separate inheritance edges support discovery and validation, not installation or access.

## Application discovery (CD-01–08)

At build or composition time, generate a read-only, application-owned inventory. Use explicitly selected trusted package instances, versioned public metadata and validated host declarations. Apply [ADR-0012 §2b](../decisions/ADR-0012-trivial-composition.md#2b-declarative-composition) and the [Composition Standard](../standards/composition-standard.md#declarative-artefact-composition).

Check identifiers, unique contributions, supported versions, required providers and how optional dependencies behave when unavailable. Check that the combined dependency graph has no cycles (ADR-0016). Record service dependencies separately from Nuxt inheritance. Include any actual dependencies introduced by specialisation. Exchanging events or resources, or assembling an application, does not itself create a dependency on the recipient or host. Actual package imports count in the package dependency graph; required runtime contracts count in the contract dependency graph even without package imports. Do not add a persistent registry, repository scanner or package installer.

Record these states independently: defined, available, installed, selected/composed, configured/initialised, operational, enabled and authorised. Public or restricted resource publication is a separate dimension. Scoped owner health with observation time establishes readiness; installation alone does not.

Evaluate permissions for each actor, action, tenant, resource and assurance at request time. Do not use a global authorised flag. Identity may operate in refusal-only mode when providers are absent. Publisher owns registered document types, schemas and allowed actions. Configuration owns declarations and effective values. Connector installation does not establish a tenant connection. Actual owners control archetype activation and publication.

Discovery reads and validates metadata. It cannot install code, execute untrusted declarations, expose secrets/private exports or grant access. Reusable composition tooling may register explicitly enabled public contributions after validation. The host controls navigation and placement; server-side permission checks remain mandatory.

Restrict authenticated diagnostics to redacted scoped metadata. Generate and hash the inventory once per build/deployment where possible; invalidate it on deployment change. Reuse authorised request-scoped feature queries and SSR hydration. Do not use global user state or repeated menu network calls. Support headless and non-Nuxt inventory consumption. Inventory inspection may work offline; runtime operations still require their declared providers. No new discovery service is required.

### Assembly inventory

Derive a checked composition plan from the inventory. Include selected instances/releases, public contract versions and entry points, required and optional bindings, enabled features, scoped resource references, contribution IDs and lifecycle order. Record unresolved requirements and optional absence explicitly. Do not publish secrets, protected resource contents or per-user decisions.

The plan drives reusable assembly; actual readiness and runtime authorisation remain distinct. Discover versioned source and resource contributions under [Information architecture](information.md), including its shared discovery requirements. Register declared, authorised read interfaces and stage resource availability separately from dependent query readiness. Domain and provider behaviour belongs to the owners. Resource contribution and host assembly create no reverse dependency by themselves. Validate actual contract and extension dependencies under ADR-0016.

## Acceptance

- Missing required provider or incompatible version/cycle fails validation; optional missing provider follows documented absence.
- Disabled presentation leaves core independent; no duplicate routes.
- Installed connector without account is unavailable for that tenant; absent Authorisation denies protected operations.
- Group switch, logout or revocation re-evaluates actions/navigation without cross-user cache leakage.
- Anonymous users see only owner-approved public content.
- Inventory reports contract provenance and uncertainty without claiming runtime verification.
- A representative selected composition is assembled through public declarations without manual per-resource registration, with explicit provider choices or unique approved bindings, predictable registration and readiness reported with limitations; the host remains independently consumable through direct public contracts.

Discovery requirements CD-01–08 apply in the approved scope; the adopted conceptual schema governs CD-02, and ADR-0016 governs CD-05. Potential independent model/metamodel definitions, procedure/case responsibilities and BPMN/DMN/CMMN/flowchart support require separate ownership evidence; do not infer new packages from discovery.

## FAC-10 — Conceptual dependency evidence and validation

The catalogue and generated index identify the current conceptual graph; use the owning descriptors and public contracts. Direction is consumer → provider. Conceptual relationships are not an implementation dependency lockfile or proof of an acyclic selected host. Validate the actual selected contract, package and extension graph under ADR-0016 and the Composition Standard.

### Host-bound operation dependencies

The host declares and validates the providers needed for each operation. Protected changes to persistent data require trusted caller and access information, and persistence. Use applicable legal and privacy constraints, Clock for time-dependent information, and source evidence for subsequent decisions. Block affected operations if required information is unavailable or uncertain. Document what happens when an optional provider is unavailable. A required provider interface does not necessarily require importing its package; the host may select the provider.

| Consumer group | Required or conditional source contracts / information flows |
|---|---|
| IAM members | Identity standing, Authentication assurance, Authorisation resource decisions, Profile disclosure; independently supplied ports; bootstrap restricted separately |
| Accounting, Billing, Invoice, Order, Checkout, Subscription, Payment Gateway | Party and source commitments, charge/document/payment/settlement evidence; each owner independently accepts and reconciles; external authority explicitly scoped |
| Employment, Recruitment, Job, Payroll, Workforce Scheduling, Time & Attendance | Party and engagement information with its source and limitations, budget/establishment, position, planned roster and approved actual-time facts; no imports in both directions |
| Course, Enrolment, Assessment, Attendance, Training, Qualification, Credentials | Versioned offering, admission, assessment/presence, learning finding, award and issued proof; optional source pathways explicitly supported |
| Asset, Product, Facility, Inventory, Warehouse, Logistics, Manufacturing, Quality | Source identity, resource and stock evidence, operational requests, independent quality decision, committed movement and Accounting valuation |
| Publisher, Media, Comments Engine, Moderation, Content Security, Search, SEO, Federation | Owner-authorised source revision and visibility; detection, case decision and source enforcement separate; derived indexing/publication transport |
| Process, Workflow, Task, Project, Scheduler, Message Queue | Source business decision, approval evidence, accountable work, timed attempt and transport acknowledgement; no completion inference |
| Privacy, Legal Compliance, Audit, Logging, Observability, Reporting | Applicable rules and rights, with limitations stated and independent evidence/diagnostics/analytics; no synchronous universal interception or private stores |
| Presentation and compositions | Host-selected source public contracts; no reverse mandatory dependency from headless owner to UI; no automatic privileged routes |
| Libraries and adapters | Direct stateless library contracts or declared provider-specific ports and lifecycle as applicable; no transfer of source domain authority or reverse mandatory imports |

### Runtime cycles and acceptance

IAM bootstrap must use separately authorised host operations, not require a normal authenticated session to establish the first principal. Revocation and evidence receipt must not synchronously depend on their own source change; use source outbox and bounded reconciliation. Audit capture rules distinguish required durable evidence from independent custody acknowledgement; no recursive Audit-of-Audit call chain. Workflow and source transitions use version-bound outcomes rather than each waiting for the other's commit. Independently verifiable policy and procedural evidence may be supplied as data under the Capability Standard §9; an actual required callback to its provider counts as a dependency. Billing/Invoice/Accounting acknowledgements and Privacy action results are asynchronous or independently read back; deduplicate by source revision and operation identity. Event feedback loops require explicit causation, consumer-effect deduplication, bounded retries and termination conditions.

At G1, assess the intended dependencies for every supported operating mode, including dependencies conditional on enabled features. Reciprocal conceptual contract requirements require investigation: determine whether they are actual dependencies, supplied independent interfaces or information exchanges. Independent calls by a host to separate public endpoints do not themselves create dependencies between the providers. A call made by one artefact to another through a host-supplied interface is still a contract dependency when it requires the other artefact's behaviour; using HTTP or indirect routing does not remove it. Establish a feasible acyclic dependency design and safe initialisation and invocation order. An independently available data contribution does not by itself require a source service; a selected read interface that requires that service's behaviour must still be assessed as a dependency. Separate readiness ordering from contract dependency direction. Assess package imports, required runtime/initialisation dependencies, blocking wait chains and reciprocal information flows distinctly. Reciprocal business relationships and bounded asynchronous feedback do not constitute a prohibited dependency when operations are independently available and there is no actual cyclic required behaviour. Queuing or indirection alone does not resolve a cycle; establish durable ownership and termination under Persistence and the Composition Standard. Staging initialisation, supplying a host port or declaring an optional binding does not legitimise a prohibited cycle. Record unresolved material conflicts; do not approve a design that relies on a prohibited cycle, or remove a real requirement to make the graph appear acyclic.

At G2, prepare the actual contract, package and extension declarations and verification. At G3, validate the selected independent consumer (or minimal host where applicable), including actual bindings, required and optional contract versions, package imports and Nuxt inheritance. At G4, repeat the applicable checks for the selected integrated host. Reject missing mandatory providers, incompatible versions and combined dependency cycles. Check initialisation, blocking calls and event feedback separately; verify selected canonical contract versions and exact composition baseline under ADR-0008. The conceptual index alone cannot establish these results.

## Architectural relationships

- [application-composition](application-composition.md): Host generates inventory from explicitly selected trusted artefacts.
- [identity](../capabilities/identity/capability-record.md): Discovery must distinguish refusal-only operation and trusted identity context.
- [authorisation](../capabilities/authorisation/capability-record.md): Per-operation permission remains independently evaluated.
- [publisher](../capabilities/publisher/capability-record.md): The originating artefact owns document-type registration.
- [configuration](../capabilities/configuration/capability-record.md): The originating artefact owns declarations and effective values.

### Unresolved matters

- Selected-host contract, package and extension graphs: Actual dependencies and compatibility require implemented contract and host evidence; conceptual information exchanges do not prove them.

## Software artefact references to governing and operational specifications

These are architectural relationships, not software dependencies.

- [accounting](../capabilities/accounting/capability-record.md) → [persistence](../architecture/persistence.md): Accounting owns its schema, transactions and outbox; host supplies resources.
- [api-gateway](../compositions/api-gateway/compositions-record.md) → [application-composition](../architecture/application-composition.md): Host-owned external API exposure composition.
- [api-gateway](../compositions/api-gateway/compositions-record.md) → [infrastructure](../infrastructure/infrastructure/infrastructure-record.md): Use the public interfaces described in the artefact's design.
- [audit](../capabilities/audit/capability-record.md) → [infrastructure](../infrastructure/infrastructure/infrastructure-record.md): Source outbox transport and provider custody are distinct from Audit acceptance; state the limits of the evidence and keep recovery responsibilities separate.
- [audit](../capabilities/audit/capability-record.md) → [persistence](../architecture/persistence.md): Source outbox transport and provider custody are distinct from Audit acceptance; state the limits of the evidence and keep recovery responsibilities separate.
- [audit](../capabilities/audit/capability-record.md) → [organisation-model](../architecture/organisation-model.md): The design describes evidence selected according to risk and access to evidence within an authorised scope. The originating artefact remains responsible for its facts. Confirm the operation and required evidence level.
- [audit](../capabilities/audit/capability-record.md) → [application-composition](../architecture/application-composition.md): Optional host-mounted Audit presentation remains separate from headless evidence custody.
- [caching](../services/caching/services-record.md) → [infrastructure](../infrastructure/infrastructure/infrastructure-record.md): Use the public interfaces described in the artefact's design.
- [clock](../services/clock/services-record.md) → [infrastructure](../infrastructure/infrastructure/infrastructure-record.md): Use the public interfaces described in the artefact's design.
- [configuration](../capabilities/configuration/capability-record.md) → [infrastructure](../infrastructure/infrastructure/infrastructure-record.md): Use the responsible artefact's public interfaces; see its design.
- [configuration](../capabilities/configuration/capability-record.md) → [organisation-model](../architecture/organisation-model.md): Use the responsible artefact's public interfaces; see its design.
- [gaming](../compositions/gaming/compositions-record.md) → [application-composition](../architecture/application-composition.md): Use the public interfaces described in the artefact's design.
- [iam-integration](../compositions/iam-integration/compositions-record.md) → [application-composition](../architecture/application-composition.md): Use the public interfaces described in the artefact's design.
- [message-queue](../services/message-queue/services-record.md) → [infrastructure](../infrastructure/infrastructure/infrastructure-record.md): Use the public interfaces described in the artefact's design.
- [observability](../services/observability/services-record.md) → [infrastructure](../infrastructure/infrastructure/infrastructure-record.md): Use the public interfaces described in the artefact's design.
- [office](../compositions/office/compositions-record.md) → [organisation-model](../architecture/organisation-model.md): Office is a selected organisational archetype.
- [organisation-console](../presentation/organisation-console/presentation-record.md) → [organisation-model](../architecture/organisation-model.md): Use the public interfaces described in the artefact's design.
- [organisation-console](../presentation/organisation-console/presentation-record.md) → [application-composition](../architecture/application-composition.md): Optional host-mounted organisational presentation.
- [page-builder](../presentation/page-builder/presentation-record.md) → [application-composition](../architecture/application-composition.md): Use the public interfaces described in the artefact's design.
- [scheduler](../services/scheduler/services-record.md) → [infrastructure](../infrastructure/infrastructure/infrastructure-record.md): Use the public interfaces described in the artefact's design.
- [site-hosting](../services/site-hosting/services-record.md) → [infrastructure](../infrastructure/infrastructure/infrastructure-record.md): Use the public interfaces described in the artefact's design.
- [storage](../services/storage/services-record.md) → [infrastructure](../infrastructure/infrastructure/infrastructure-record.md): Use the public interfaces described in the artefact's design.
- [temporal-gateway](../adapters/temporal-gateway/adapters-record.md) → [infrastructure](../infrastructure/infrastructure/infrastructure-record.md): Use the public interfaces described in the artefact's design.
- [theme-manager](../presentation/theme-manager/presentation-record.md) → [application-composition](../architecture/application-composition.md): Use the public interfaces described in the artefact's design.
