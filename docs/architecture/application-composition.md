# Application composition — architectural specification

**Classification:** Architecture (CLS-12). Defines the application assembly model, not a separately installed application, navigation service or domain owner. Apply the [Composition Standard](../standards/composition-standard.md) for mandatory assembly and acceptance requirements.

## Purpose and ownership

A host explicitly selects reusable capabilities, services, libraries, adapters and optional presentation to form an application or suite. The host owns assembly, routes, branding, navigation, trusted context, deployment choices and authorised feature selection. Source owners retain authoritative state, policy decisions, transactions and outboxes. Prefer a modular monolith, provider-neutral public ports and independently usable headless cores.

## Composition contract and lifecycle

| Input | Host responsibility / output |
|---|---|
| Selected artefact identities, versions, documented public contracts and required/optional ports | Validate compatibility, declared directed dependencies and combined acyclicity; reject missing mandatory providers |
| Trusted installation, tenant, caller, assurance, configuration and locale/theme context | Supply bounded context to each public surface; absence or denial fails closed for protected operations |
| Optional screen descriptors, approved route declarations and feature availability | Assemble explicit navigation and accessible shell; no automatic exposure or entitlement inference |
| Provider connections and qualified readiness | Initialise selected artefacts through documented composition operations; distinguish configured, operational, enabled and authorised |
| Source results and partial failures | Present source-qualified outcomes, uncertainty and owner-routed recovery; never invent business success |

The host selects artefacts once. [Artefact discovery](discovery.md) derives the application inventory and validated composition plan. Common tooling binds providers, registers enabled public contributions and coordinates the lifecycle under the [Composition Standard](../standards/composition-standard.md#declarative-artefact-composition) and ADR-0012. Host ownership of routes and navigation is compatible with automatic registration of explicitly enabled, authorised public contributions; no separate navigation registry or global authorisation flag is required. Domain behaviour remains in the owners.

## Conceptual acceptance

Apply the [Composition Standard](../standards/composition-standard.md#acceptance), including independent public-contract consumption, complete integration accounting under ADR-0012, scoped access, partial failures and headless operation.

<a id="approved-and-proposed-reciprocal-assembly-requirements"></a>

## Page Builder

**[Page Builder](../presentation/page-builder/presentation-record.md) (PB-01–37, STD-PB-01–07):** The host supplies trusted site/caller context, routes, sidebar, component registrations, public Publisher/Theme Manager/UI/Template Engine and applicable policy ports through documented composition. Page Builder supplies optional dashboard/editor/preview and separate production rendering. The representative independent consumer includes an accessible Page Builder navigation entry and dashboard card (illustratively `/page-builder`). Separate authorised authoring from public delivery; exclude authoring from public runtime bundles. Prove independent authoring and delivery against applicable ATAG/WCAG and performance requirements. Public navigation may use Publisher-owned menus, optional Metadata discovery and approved host routes; administrative navigation remains host-owned. No new business state or generic navigation API.

<a id="cross-capability-note--capability-dashboard-navigation-15-november-2026"></a>

## Audit navigation

**Audit (proposed host placement):** [Audit presentation](../capabilities/audit/capability-record.md#presentation-and-application-navigation-concept-15-november-2026) may be included in the host's Capabilities navigation and dashboard when selected. Host placement and branding are independent of the headless core. Separate tenant review and privileged platform operations. Apply the common presentation, access and composition requirements; no dedicated navigation service or shared test-template change is implied.

<a id="cross-capability-note--tenancy-policy-and-commercial-onboarding-16-november-2026"></a>

## Tenancy, policy and commercial onboarding

ORG-01–ORG-08 establish the approved organisation boundaries. Host composition owns onboarding navigation, service selection, paywall, context selection and cross-owner orchestration; TEN/COM/OWN and detailed policy proposals retain their provisional scope. An installation is not a tenant; the operator business tenant separately pays for or receives platform transactions. Apply [Installation Architecture](installation-architecture.md), ADR-0017 and ADR-0018.

<a id="classification-reconciliation--reusable-organisational-administration-presentation-17-november-2026"></a>

## Organisational administration

**Organisational administration:** An authorised, shared-shell organisational context selector and dashboard may present tenant/group governance and owners, invitations, subscriptions and tariff tiers, licensed seats, purchased quotas and usage, approved policy documents and pending decisions, permitted reports, and owned business capabilities. These screens use the affected capability's documented public contracts. They do not store transactional/domain data, create a second hierarchy, derive owner standing from a menu label or grant resource access merely because a route is visible.

**Classification direction:** Generic host/application composition and optional capability-specific presentation are preferred to a company-only business-state service. Host owns sidebar/navigation, audience/context resolution, route placement, branding and capability assembly; Identity/Authorisation retain identity/governance/access decisions, commercial domains retain subscription/billing/usage, Publisher governs policy documents. Reuse `ui`, Theme Manager and optional presentations, respecting ADR-0009, ADR-0012 and ADR-0016. A separate reusable organisational administration *presentation kit* would require independent reuse/ownership evidence and must not gain authoritative persistence. No independent runtime layer is implied.

**GUI acceptance:** A person can choose among independently authorised organisation/tenant contexts; a permitted administrator sees relevant owner and service management pages, a limited member sees only their authorised activities, and a platform operator does not automatically see private child-tenant data. Host navigation controls are not server-side permission checks. Verify accessibility and internationalisation in a representative host.

<a id="reciprocal-conceptual-note--help-review-18-november-2026"></a>

## Help

Apply the current [Help conceptual design](../presentation/help/presentation-record.md) and ADR-0011. Sources own native help, translations and stable context identifiers; Publisher owns optional independently managed supplementary publications. The host composes Help's global top-right toolbar button and applicable contextual access points with the trusted site, caller, installed release, locale and active context. Help owns discovery, resolution and presentation; the source does not acquire a reverse dependency merely by contributing resources. The host retains routes, branding and enablement. No Help viewer, mapping registry or access-decision logic belongs to the host or source artefact.

<a id="reciprocal-conceptual-note--organisation-console-22-november-2026"></a>

## Organisation Console

**[Organisation Console](../presentation/organisation-console/presentation-record.md) (OC-01):** The host supplies shared shell, trusted organisation context, route placement, selected public owner adapters and locale/theme integration. Console supplies an authority-free organisational overview, contextual navigation, optional section/dashboard descriptors, context-switch intent, owner-directed commands and source-qualified results. Preserve tenant isolation on context changes and source-owned access, step-up and business decisions. No new host business API, authoritative event stream, generic menu registry or separate data service is introduced. A separate presentation package requires independent reuse evidence. A representative host provides a permitted sibling Capabilities link and optional dashboard card (illustratively `/organisation-console`); local unauthenticated fixtures cannot establish protected acceptance or be deployed publicly. Apply the governing Presentation and Security Standards, UK public-sector accessibility obligations where applicable, and the [Console standards mapping](../presentation/organisation-console/presentation-record.md#applicable-standards-and-design-evidence). Prefer existing UI and Theme Manager; other eligible presentation libraries must not own source state or duplicate component systems; see the [open-source selection](../presentation/organisation-console/presentation-record.md#open-source-library-selection-and-reuse).

<a id="process-optional-gui--approved-reciprocal-composition-22-november-2026"></a>

## Process presentation

**[Process](../capabilities/process/capability-record.md#optional-gui-and-headless-presentation--owner-approved-conceptual-design):** Process supplies optional public-contract-backed management screens. The host may mount a permitted Capabilities link and dashboard card (illustratively `/process`), providing trusted context, routes, theme and authentication. Preserve independent headless consumption. Local unauthenticated fixtures cannot establish protected acceptance.

<a id="reciprocal-shop-hostpresentation-composition--23-november-2026"></a>

## Shop presentation

**[Shop](../compositions/shop/compositions-record.md#5-gui-and-representative-application-test-host) (SHOP-01–05):** Shop composes public Product, Pricing, Shopping Basket, Order, Marketplace, Reporting and other owner interfaces; no Shop data-owning service. Proposed presentation separates protected management (illustratively `/admin/shop`) from public storefront (`/shop`); dashboard sections cover overview, storefront, commerce/product/pricing/basket/order, optional sellers, insights and settings. Host supplies trusted context, routing, branding, ports and approved navigation; source owners enforce access and business decisions. Preserve headless and single-seller operation. Require responsive, accessible and localised presentation, qualified partial/unknown checkout results and server protection. Local unauthenticated fixtures cannot establish protected acceptance.

<a id="subscription-dashboard-navigation--reciprocal-conceptual-integration-23-november-2026"></a>

## Subscription navigation

**[Subscription](../capabilities/subscription/capability-record.md#presentation-and-host-integration):** The host may mount a permitted Subscriptions entry and dashboard card (illustratively `/subscriptions`) through documented composition. Subscription owns its headless agreement/entitlement state and optional subscriber, administrator and exception screens. Separate tenant-commercial and operator permissions/assurance; public enrolment and cancellation may form customer-facing journeys. No duplicate subscription records or universal route strings.

## Shared conceptual interoperability and usage evidence (FAC-06, FAC-11)

These are shared semantic requirements, not a universal request type, implementation SDK or new service. Accepted ADR-0012 public shapes take priority; implementation-specific schemas belong in each owner's independently published contract.

| Semantic concern | Required interoperability |
|---|---|
| Caller, authority and scope | Host-supplied trusted caller and current resource-aware access decision; distinguish initiating actor, executing service, delegation, assurance and recency; preserve tenant/group/resource scope; never trust client-supplied authority |
| Identity and reference | Opaque owner-issued ID, owner/contract identity, type where necessary, scope, source revision and permitted disclosure; Party, Identity and Profile identities are not interchangeable |
| Money and quantities | Exact decimal representation, explicit currency/unit, scale and rounding rule/version; never infer unit conversion or financial recognition from quantity or payment status |
| Time | Distinguish instant, local date, zone, effective interval, observation and recording time; Clock interprets temporal semantics; use explicit interval boundary conventions and ambiguous/non-existent local time handling |
| Commands and outcomes | Stable operation/idempotency reference, expected revision and request digest where consequential; distinguish accepted, rejected, pending, committed, partial and unknown; reconcile original operation before retry; transport receipts never prove source commit |
| Events and evidence | Source-owned event ID/type/version, source scope/revision, effective/recorded time, correlation/causation and minimised evidence; source transaction and outbox atomic where durable mutation requires an event; transport custody and consumer effect independently acknowledged |
| Errors | Source-qualified error code/category, safe message and explicit outcome certainty; Error Normalisation provides advisory projection only; no automatic retry or rollback |
| Provenance and disclosure | Source authority, observation/validity, completeness, policy/effective version, purpose and audience; redact independently, propagate stale/unknown; no evidence or rights transfer by reference alone |

### FAC-06 — Consumption evidence

Resource owners (including Storage, Inventory, Warehouse, Booking, Logistics and other metered services where applicable) own actual measurement, its quality and corrections. Subscription owns contractual allowance/seat allocation; Billing owns rating and assessed charges; Reporting owns derived analytical views. No central Usage capability or duplicated metering ledger.

| Logical field | Semantics |
|---|---|
| Source owner, resource and measurement ID | Stable scoped identity, no inferred customer or party |
| Metric/definition version, quantity and unit | Exact quantity; distinguish cumulative counter, delta, duration and snapshot; declared conversion/rounding and reset semantics |
| Period and timestamps | Explicit effective interval (prefer start-inclusive/end-exclusive), zone where required, observed/recorded instant |
| Scope and attribution | Trusted tenant, eligible resource, attributable beneficiary/allocation reference and authorised purpose |
| Quality and lineage | Measurement source, revision, evidence, coverage, provisional/confirmed/unknown status; supersedes or corrects exact prior revision |
| Receipt and correction | Consumer acknowledges exact evidence revision as accepted/held/rejected/unknown; no implied charge or entitlement; reconcile duplicates, late arrival, resets, corrections and missing coverage |

Resource owner validates measurement and applies its own atomic capacity control where required. Subscription supplies allowance and allocation policy/revision; a measurement is not a capacity reservation. Billing validates applicability, rating period and duplicate evidence, then owns charge adjustment; Reporting exposes qualified completeness and freshness. Never silently turn missing usage into zero. Avoid personal activity detail unless separately justified. No common physical meter store is mandated.

Acceptance: duplicate delivery does not double charge, late correction changes only the appropriate subsequent owner revision, incompatible units are rejected, counter reset is explicit, missing coverage is unknown, stale allowance does not authorise allocation, tenant switching cannot expose another tenant's usage, and each consumer independently qualifies its receipt. These are conceptual acceptance requirements, not verified implementation conformance.

### Interface reconciliation cases

| Exchange | Producer truth | Consumer decision / boundary |
|---|---|---|
| Party → Order/Invoice/Employment | Qualified scoped party snapshot and evidence | Domain role, immutable transaction snapshot or engagement, independently authorised |
| Employment/Time & Attendance → Payroll | Terms, leave, exact approved actual-time revision | Pay calculation and correction; never automatic entitlement from shift |
| Workforce Scheduling → Time & Attendance | Planned shift and revision | Actual presence/work evidence independently qualified |
| Order → Billing → Invoice → Accounting | Commitment, charge, issued document, respectively | Independently accepted owner outcome; no implied ledger recognition |
| Payment Gateway → Checkout/Accounting | Provider execution evidence | Checkout coordination / Accounting settlement recognition |
| Source outbox → Message Queue → consumer | Committed event, transport custody | Independent effect/deduplication; no business completion from delivery |
| Attendance → Training → Qualification → Credentials | Presence, learning finding, formal award | Independent specialist decision and issuance; no automatic award/revocation |
| Content Security → Moderation → source owner | Assessment evidence, case finding | Source enforcement; no independent publication authority |
| Workflow → requesting owner | Qualified approval outcome tied to revision | Source owner validates current authority and commits; no emergency bypass |
| Legal Compliance/Privacy → source owners | Qualified duties, constraints, rights/hold instructions | Owner applies disposition and returns qualified receipt; unknown is not global completion |

The table establishes semantic compatibility requirements, not actual TypeScript or API schema compatibility. Validate all declared contract versions and required inputs at implementation acceptance, using the discovery graph and independent consumer fixtures.

## Architectural relationships

- [page-builder](../presentation/page-builder/presentation-record.md): Host supplies trusted context and routes; Page Builder supplies optional authoring and rendering.
- [organisation-console](../presentation/organisation-console/presentation-record.md): Host supplies shell and trusted context; Console presents owner-routed actions.
- [publisher](../capabilities/publisher/capability-record.md): Approved navigation composition uses source-owned menu definitions and optional discovery.
- [metadata](../capabilities/metadata/capability-record.md): Approved navigation composition uses source-owned menu definitions and optional discovery.
- [discovery](discovery.md): Host validates selected artefacts and declared relationships without inferring readiness or permissions.
- [persistence](persistence.md): Host supplies provider connections; source owners retain persistence responsibility.

### Unresolved matters

- Audit-specific host placement remains a proposed integration choice; use the accepted Audit design and actual public contract. Help placement and contribution follow the current Help design and ADR-0011.

<a id="installation-initialisation-29-november-2026"></a>

## Installation initialisation

The host owns initialisation, durable technical lifecycle coordination and Domain 3 onboarding under [Installation Architecture](installation-architecture.md). Reuse public capability contracts; do not duplicate source-owned facts or depend on an already initialised workflow service. Domain 2 owner activation and invitation-only delegation remain distinct from self-service onboarding. Installation state survives redeployment and recovery; no automatic reopening of bootstrap.
