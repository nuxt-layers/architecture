# Application composition — architectural specification

**Classification:** Architecture (CLS-12). Defines the application assembly model, not a separately installed application, navigation service or domain owner. Apply the [Composition Standard](../standards/composition-standard.md) for mandatory assembly and acceptance requirements.

## Purpose and ownership

A host explicitly selects reusable capabilities, services, libraries, adapters and optional presentation to form an application or suite. The host owns assembly, routes, branding, navigation, trusted context, deployment choices and authorised feature selection. Source owners retain authoritative state, policy decisions, transactions and outboxes. Prefer a modular monolith, provider-neutral public ports and independently consumable headless cores with their declared prerequisites.

## Composition contract and lifecycle

| Input | Host responsibility / output |
|---|---|
| Selected artefact identities, versions, documented public contracts and required/optional ports | Validate compatibility, declared directed dependencies and combined acyclicity; reject missing mandatory providers |
| Trusted installation, tenant, caller, assurance, configuration and locale/theme context | Supply only the context each public interface needs; refuse protected operations if required context or permission is missing |
| Optional screen descriptors, approved route declarations and feature availability | Assemble explicit navigation and accessible shell; no automatic exposure or entitlement inference |
| Provider connections and confirmed readiness, including limitations | Initialise selected artefacts through documented composition operations; distinguish configured, operational, enabled and authorised |
| Source results and partial failures | Report results from the responsible artefact, including uncertainty. Direct recovery to that artefact; never invent a successful business outcome. |

The host selects artefacts once. [Discovery](discovery.md) derives the inventory and validated composition plan. Reusable tooling binds providers, registers enabled public contributions and coordinates the lifecycle under ADR-0012 and the [Composition Standard](../standards/composition-standard.md#declarative-artefact-composition). The host controls routes and navigation. Register only explicitly enabled, authorised contributions; no separate navigation registry or global authorisation flag is required. Source owners retain domain behaviour.

## Conceptual acceptance

Apply the [Composition Standard](../standards/composition-standard.md#acceptance), including independent public-contract consumption, complete integration accounting under ADR-0012, scoped access, partial failures and headless operation.

<a id="approved-and-proposed-reciprocal-assembly-requirements"></a>

The following reciprocal assembly requirements define host/source boundaries. Artefact-specific screen inventories, route examples, presentation and operating detail retained here remain applicable only within their existing approved or provisional scope until incorporated into the responsible conceptual specification under ADR-0004; they are not a parallel design authority. Reconcile Page Builder, Audit, Help, Organisation Console, Process, Shop and Subscription during their individual reviews without changing the cross-cutting composition requirements.

## Reference presentation evidence

For adaptive presentation, use the accepted Configuration interface as the reference. For operational workspaces, use the accepted Logging interface as the primary reference, supported by Configuration, Clock and Message Queue. Apply the general Presentation Standard and the [shared UI presentation patterns](../presentation/ui/presentation-record.md#shared-visual-language-owner-approved-6-december-2026). Inspect actual accepted presentation rather than isolated shared controls. These references are visual acceptance guidance, not runtime dependencies, fixed templates or grounds to reopen unrelated screens solely for conformity.

## Page Builder

**[Page Builder](../presentation/page-builder/presentation-record.md) (PB-01–37, STD-PB-01–07):** The host supplies trusted site/caller context, routes, sidebar, component registrations, public Publisher/Theme Manager/UI/Template Engine and applicable policy ports through documented composition. Page Builder supplies optional dashboard/editor/preview and separate production rendering. The representative independent consumer includes an accessible Page Builder navigation entry and dashboard card (illustratively `/page-builder`). Separate authorised authoring from public delivery; exclude authoring from public runtime bundles. Prove independent authoring and delivery against applicable ATAG/WCAG and performance requirements. Public navigation may use Publisher-owned menus, optional Metadata discovery and approved host routes; administrative navigation remains host-owned. No new business state or generic navigation API.

<a id="cross-capability-note--capability-dashboard-navigation-15-november-2026"></a>

## Audit navigation

**Audit (proposed host placement):** [Audit presentation](../capabilities/audit/capability-record.md#presentation-and-application-navigation-concept-15-november-2026) may be included in the host's Capabilities navigation and dashboard when selected. Host placement and branding are independent of the headless core. Separate tenant review and privileged platform operations. Apply the common presentation, access and composition requirements; no dedicated navigation service or shared test-template change is implied.

<a id="cross-capability-note--tenancy-policy-and-commercial-onboarding-16-november-2026"></a>

## Tenancy, policy and commercial onboarding

ORG-01–ORG-08 establish the approved organisation boundaries. Host composition owns onboarding navigation, service selection, paywall, context selection and cross-owner orchestration; TEN/COM/OWN and detailed policy proposals retain their provisional scope. Apply the responsibility allocation in ADR-0018: the host neither defines organisational policies nor owns reusable procedural state. An installation is not a tenant; the operator business tenant separately pays for or receives platform transactions. Apply [Installation Architecture](installation-architecture.md), ADR-0017 and ADR-0018.

<a id="classification-reconciliation--reusable-organisational-administration-presentation-17-november-2026"></a>

## Organisational administration

**Organisational administration:** An authorised shared shell may provide a context selector and dashboard. Present tenant/group governance, owners, invitations, subscriptions, tariffs, licensed seats, quotas, usage, approved policies, pending decisions, permitted reports and business capabilities through their public contracts. Do not store domain records, duplicate hierarchy, infer ownership from labels or grant access from route visibility.

**Classification direction:** Generic host/application composition and optional capability-specific presentation are preferred to a company-only business-state service. Host owns sidebar/navigation, audience/context resolution, route placement, branding and capability assembly; IAM retains account, tenant and group security boundaries and authority; accounts and organisations govern their policy data through Policy; domain owners retain its business meaning, Workflow retains procedure state, commercial domains retain subscription/billing/usage and Publisher owns policy document publication. Reuse `ui`, Theme Manager and optional presentations, respecting ADR-0009, ADR-0012 and ADR-0016. A separate reusable organisational administration *presentation kit* would require independent reuse/ownership evidence and must not gain authoritative persistence. No independent runtime layer is implied.

**GUI acceptance:** Users select independently authorised organisation or tenant contexts. Administrators see permitted owner and service management pages. Limited members see only authorised activities. Platform operators do not inherit private child-tenant data access. Host navigation does not enforce server-side permission. Verify accessibility and internationalisation in a representative host.

<a id="reciprocal-conceptual-note--help-review-18-november-2026"></a>

## Help

Apply ADR-0011, ADR-0022, the [Information architecture](information.md#shared-discovery-and-derived-retrieval), [Search conceptual specification](../services/search/services-record.md) and the [Help conceptual design](../presentation/help/presentation-record.md) subject to those governing requirements. The host composes Help's global top-right toolbar button and applicable contextual access points with the trusted site, caller, installed release, locale and active context. The host retains routes, branding and enablement. No Help viewer, mapping registry or access-decision logic belongs to the host or source artefact.

The full-text help feature requires Search's public query contract; contextual lookup, exact topic retrieval and browsing need not. Help may maintain a durable compiled corpus with indexed topic/context mappings, without becoming an editorial authority. The compiler and published corpus projection initialise independently of Search query readiness. Search registers and ingests the approved corpus before enabling free-text retrieval; it must not call a Help operation requiring Search during registration or retrieval. Declare actual dependencies and preserve the acyclic contract boundary. In particular, the source may publish an independently consumable, authorised corpus contribution or snapshot as data. If Search instead requires an operation or read contract from Help, assess that actual dependency under ADR-0016, including optional bindings. Startup sequencing alone cannot resolve a prohibited dependency cycle; select a conforming contribution boundary or reconcile the design before G1 acceptance. These integration requirements remain binding until incorporated into the affected conceptual specifications; retain this model's cross-artefact boundary.

Native help and routine message resolution do not require each other. Compose interface message resources through the designated i18n integration; it assembles approved catalogues and formats messages. Localisation owns translation workflows, not routine catalogue assembly. UI supplies generic slots and lifecycle markers; Help owns its own messages. Compile and cache static messages for rendering; persist runtime catalogues only where lifecycle or operational requirements justify it, not to query a database for each label. No mandatory Help or Localisation service is introduced merely to assemble messages.

Logging may contribute native help and context identifiers without invoking Help. Help may emit diagnostic facts through the approved diagnostic contract without requiring Logging delivery for ordinary Help operations. A required access decision or accountable evidence receipt remains mandatory where policy requires it. Preserve these integration boundaries during the affected artefact design reconciliations.

<a id="reciprocal-conceptual-note--organisation-console-22-november-2026"></a>

## Organisation Console

**[Organisation Console](../compositions/organisation-console/compositions-record.md) (OC-01):** The host supplies a shared shell, trusted organisation context, routes, owner adapters, locale and theme. Console supplies reusable organisational composition, release-versioned declarative archetypes and validation, non-authoritative overview, contextual navigation, section/dashboard descriptors and source-directed operations. Configuration owns effective selections and settings. Organisational specialisations reuse the Console public composition contract for common functionality; the [organisational responsibility allocations](responsibility-boundaries.md#organisational-positions-appointments-and-reporting-relationships) govern actual positions, appointments and reporting relationships.

Preserve tenant isolation during context changes. Source owners enforce access, step-up and business decisions. No new host business API, authoritative event stream, menu registry or data service is implied. Independent composition packaging follows OC-01 and the applicable acceptance gates; no separate service or domain datastore. Provide an authorised Capabilities link and optional dashboard card in a representative host (for example, `/organisation-console`). Local unauthenticated fixtures cannot prove protected acceptance or be deployed publicly.

Apply the Presentation and Security Standards and applicable UK public-sector accessibility obligations. See the [Console standards mapping](../compositions/organisation-console/compositions-record.md#standards-and-complete-source-open-source-libraries) and [library selection](../compositions/organisation-console/compositions-record.md#standards-and-complete-source-open-source-libraries). Prefer shared UI and Theme Manager. Other libraries must not own source state or duplicate component systems.

<a id="process-optional-gui--approved-reciprocal-composition-22-november-2026"></a>

## Process presentation

**[Process](../capabilities/process/capability-record.md#optional-gui-and-headless-presentation):** Process supplies optional public-contract-backed management screens. The host may mount a permitted Capabilities link and dashboard card (illustratively `/process`), providing trusted context, routes, theme and authentication. Preserve independent headless consumption. Local unauthenticated fixtures cannot establish protected acceptance.

<a id="reciprocal-shop-hostpresentation-composition--23-november-2026"></a>

## Shop presentation

**[Shop](../compositions/shop/compositions-record.md#5-gui-and-representative-application-test-host) (SHOP-01–05):** Shop composes public Product, Pricing, Shopping Basket, Order, Marketplace, Reporting and other owner interfaces; no Shop data-owning service. Proposed presentation separates protected management (illustratively `/admin/shop`) from public storefront (`/shop`); dashboard sections cover overview, storefront, commerce/product/pricing/basket/order, optional sellers, insights and settings. Host supplies trusted context, routing, branding, ports and approved navigation; source owners enforce access and business decisions. Preserve headless and single-seller operation. Require responsive, accessible and localised presentation, checkout results that distinguish partial completion from uncertainty and server protection. Local unauthenticated fixtures cannot establish protected acceptance.

<a id="subscription-dashboard-navigation--reciprocal-conceptual-integration-23-november-2026"></a>

## Subscription navigation

**[Subscription](../capabilities/subscription/capability-record.md#presentation-and-host-integration):** The host may mount a permitted Subscriptions entry and dashboard card (illustratively `/subscriptions`) through documented composition. Subscription owns its headless agreement/entitlement state and optional subscriber, administrator and exception screens. Separate tenant-commercial and operator permissions/assurance; public enrolment and cancellation may form customer-facing journeys. No duplicate subscription records or universal route strings.

## Shared conceptual interoperability and usage evidence (FAC-06, FAC-11)

These are shared semantic requirements, not a universal request type, implementation SDK or new service. The public interface structures defined in ADR-0012 take priority; implementation-specific schemas belong in each owner's independently published contract.

| Semantic concern | Required interoperability |
|---|---|
| Caller, authority and scope | Host-supplied trusted caller and current resource-aware access decision; distinguish initiating actor, executing service, delegation, assurance and recency; preserve tenant/group/resource scope; never trust client-supplied authority |
| Identity and reference | Opaque owner-issued ID, owner/contract identity, type where necessary, scope, source revision and permitted disclosure; Party, Identity and Profile identities are not interchangeable |
| Money and quantities | Exact decimal representation, explicit currency/unit, scale and rounding rule/version; never infer unit conversion or financial recognition from quantity or payment status |
| Time | Distinguish instant, local date, zone, effective interval, observation and recording time; Clock defines how time values are interpreted; use explicit interval boundary conventions and ambiguous/non-existent local time handling |
| Commands and outcomes | Stable operation/idempotency reference, expected revision and request digest where consequential; distinguish accepted, rejected, pending, committed, partial and unknown; reconcile original operation before retry; transport receipts never prove source commit |
| Events and evidence | Event ID, type and version assigned by the originating artefact, source scope/revision, effective/recorded time, correlation/causation and minimised evidence; source transaction and outbox atomic where durable mutation requires an event; transport custody and consumer effect independently acknowledged |
| Errors | Error code and category identifying the originating artefact, safe message and explicit outcome certainty; Error Normalisation provides advisory projection only; no automatic retry or rollback |
| Provenance and disclosure | Source authority, observation/validity, completeness, policy/effective version, purpose and audience; redact independently, propagate stale/unknown; no evidence or rights transfer by reference alone |

### FAC-06 — Consumption evidence

Resource owners (including Storage, Inventory, Warehouse, Booking, Logistics and other metered services where applicable) own actual measurement, its quality and corrections. Subscription owns contractual allowance/seat allocation; Billing owns rating and assessed charges; Reporting owns derived analytical views. No central Usage capability or duplicated metering ledger.

| Logical field | Semantics |
|---|---|
| Source owner, resource and measurement ID | Stable scoped identity, no inferred customer or party |
| Metric/definition version, quantity and unit | Exact quantity; distinguish cumulative counter, delta, duration and snapshot; documented conversion, rounding and reset rules |
| Period and timestamps | Explicit effective interval (prefer start-inclusive/end-exclusive), zone where required, observed/recorded instant |
| Scope and attribution | Trusted tenant, eligible resource, attributable beneficiary/allocation reference and authorised purpose |
| Quality and lineage | Measurement source, revision, evidence, coverage, provisional/confirmed/unknown status; supersedes or corrects exact prior revision |
| Receipt and correction | Consumer acknowledges exact evidence revision as accepted/held/rejected/unknown; no implied charge or entitlement; reconcile duplicates, late arrival, resets, corrections and missing coverage |

Resource owner validates measurement and applies its own atomic capacity control where required. Subscription supplies allowance and allocation policy/revision; a measurement is not a capacity reservation. Billing validates applicability, rating period and duplicate evidence, then owns charge adjustment; Reporting states how complete and current its results are. Never silently turn missing usage into zero. Avoid personal activity detail unless separately justified. No common physical meter store is mandated.

Acceptance verifies that duplicate delivery never charges twice. Late corrections affect only the appropriate subsequent owner revision. Reject incompatible units, identify counter resets and qualify missing coverage as unknown. Stale allowances do not authorise allocation. Tenant switching never exposes another tenant's usage. Each consumer qualifies its receipt independently. These conditions describe intended behaviour, not verified implementation.

### Interface reconciliation cases

| Exchange | Producer truth | Consumer decision / boundary |
|---|---|---|
| Party → Order/Invoice/Employment | Party details as at a stated revision, with scope, evidence and limitations | Domain role, immutable transaction snapshot or engagement, independently authorised |
| Employment/Time & Attendance → Payroll | Terms, leave, exact approved actual-time revision | Pay calculation and correction; never automatic entitlement from shift |
| Workforce Scheduling → Time & Attendance | Planned shift and revision | Actual presence and work evidence assessed independently |
| Order → Billing → Invoice → Accounting | Commitment, charge, issued document, respectively | Independently accepted owner outcome; no implied ledger recognition |
| Payment Gateway → Checkout/Accounting | Provider execution evidence | Checkout coordination / Accounting settlement recognition |
| Source outbox → Message Queue → consumer | Committed event, transport custody | Independent effect/deduplication; no business completion from delivery |
| Attendance → Training → Qualification → Credentials | Presence, learning finding, formal award | Independent specialist decision and issuance; no automatic award/revocation |
| Content Security → Moderation → source owner | Assessment evidence, case finding | Source enforcement; no independent publication authority |
| Policy → operation owner / Workflow | Applicable governed rule or evaluation, scope, effective revision and procedural conditions | Apply the result without assuming access or domain success; domain owner supplies supported facts and semantics |
| Workflow → operation owner | Applicable procedural completion, including limitations, bound to the intended operation and revisions | Operation owner validates completion and independently commits under the Capability Standard §9 |
| Legal Compliance/Privacy → source owners | Applicable duties, constraints, rights and legal-hold instructions, with their limitations | The responsible artefact applies the instruction and reports the actual result, including uncertainty; an unknown result does not establish completion |

The table defines how exchanging artefacts must interpret information consistently. It does not prove compatibility of their implemented TypeScript or API schemas. Validate all declared contract versions and required inputs at implementation acceptance, using the discovery graph and independent consumer fixtures.

## Architectural relationships

- [page-builder](../presentation/page-builder/presentation-record.md): Host supplies trusted context and routes; Page Builder supplies optional authoring and rendering.
- [organisation-console](../compositions/organisation-console/compositions-record.md): Host supplies shell and trusted context; Console validates declarative archetypes and composes owner-routed actions.
- [publisher](../capabilities/publisher/capability-record.md): The host can use menu definitions supplied by the responsible artefact and optional discovery.
- [metadata](../capabilities/metadata/capability-record.md): The host can use menu definitions supplied by the responsible artefact and optional discovery.
- [discovery](discovery.md): Host validates selected artefacts and declared relationships without inferring readiness or permissions.
- [information](information.md): Compose common resource contributions and owner-managed runtime representations.
- [persistence](persistence.md): Host supplies provider connections; source owners retain persistence responsibility and publish approved data interfaces where justified.
- [search](../services/search/services-record.md): Compose registered source projections and Search-owned retrieval without duplicating domain logic.

### Unresolved matters

- Audit-specific host placement remains a proposed integration choice; use the accepted Audit design and actual public contract. Help placement and contribution follow the current Help design and ADR-0011.

<a id="installation-initialisation-29-november-2026"></a>

## Installation initialisation

The host owns initialisation, persistent technical state needed to coordinate the installation lifecycle and Domain 3 onboarding under [Installation Architecture](installation-architecture.md). Reuse public capability contracts; do not duplicate facts owned by other artefacts or depend on an already initialised workflow service. Domain 2 owner activation and invitation-only delegation remain distinct from self-service onboarding. Installation state survives redeployment and recovery; no automatic reopening of bootstrap.
