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

The host selects artefacts once. [Discovery](artefact-discovery.md) derives the inventory and validated composition plan. Reusable tooling binds providers, registers enabled public contributions and coordinates the lifecycle under ADR-0012 and the [Composition Standard](../standards/composition-standard.md#declarative-artefact-composition). The host controls routes and navigation. Register only explicitly enabled, authorised contributions; no separate navigation registry or global authorisation flag is required. Source owners retain domain behaviour.

## Conceptual acceptance

Apply the [Composition Standard](../standards/composition-standard.md#acceptance), including independent public-contract consumption, complete integration accounting under ADR-0012, scoped access, partial failures and headless operation.

<a id="approved-and-proposed-reciprocal-assembly-requirements"></a>

## Host and source composition boundaries

Host assembly selects public contributions, routes and presentation. The owning artefact specifies its functional UI, routes or descriptors, public contracts, access requirements and operating behaviour. Apply the [Presentation Standard](../standards/presentation-standard.md) for shared visual requirements and [Information architecture](information.md) for common semantic contracts and usage evidence.

### Tenancy, policy and commercial onboarding

The host owns onboarding navigation, service selection, paywall, context selection and cross-owner coordination; TEN/COM/OWN and detailed policy proposals retain their provisional scope. Apply ADR-0017 and ADR-0018: the host neither defines governed organisational policy nor owns reusable procedural state. An installation is not a tenant; the operator business tenant separately pays for or receives platform transactions. Apply [Installation Architecture](installation-architecture.md).

<a id="classification-reconciliation--reusable-organisational-administration-presentation-17-november-2026"></a>

<a id="reciprocal-conceptual-note--organisation-console-22-november-2026"></a>

### Organisational administration

Reuse [Organisation Console](../compositions/organisation-console/compositions-record.md) for common organisational composition. Configuration owns effective selections; Identity and Authorisation retain security boundaries; source owners retain actual business facts and permissions. See [Responsibility boundaries](responsibility-boundaries.md#organisational-positions-appointments-and-reporting-relationships). No independent administration domain, menu registry or shadow hierarchy.

<a id="reciprocal-conceptual-note--help-review-18-november-2026"></a>

## Help

The host composes the global Help toolbar entry and contextual access through the [Help specification](../presentation/help/presentation-record.md) and ADR-0011. Help owns the reusable controls, context resolution and corpus. Full-text discovery requires the [Search contract](../services/search/services-record.md) under ADR-0022; exact and contextual retrieval and browsing do not. Help's approved projection is independently available data, not a required reverse service call. Compile and expose the selected release contribution independently of Search; Search ingests it before query readiness. Assess all actual contract edges under ADR-0016, not merely startup order. Neither the host nor source artefacts implement Help's reusable viewer, context mapping or access logic. Detailed activation, failure and interface requirements belong to the Help and Search specifications.

Native help and routine message resolution do not require each other. The designated message integration assembles approved catalogues and formats messages; Localisation owns translation workflows, not runtime catalogue assembly. UI supplies generic slots and markers. Apply ADR-0011 and the [Presentation Standard](../standards/presentation-standard.md). Compile and cache static messages; use persistent representations only where justified, not a database query per label. Source contribution does not imply reverse Help or Localisation runtime dependency.

Logging contributes native help and context identifiers without requiring Help. Help may use the independent diagnostic contract; ordinary Help operations do not depend on Logging delivery. Required access or accountable evidence remains mandatory where applicable. See the [Help composition specification](../presentation/help/composition.md).

<a id="installation-initialisation-29-november-2026"></a>

## Installation initialisation

Apply [Installation Architecture](installation-architecture.md#4-installation-initialisation-and-lifecycle) and the Composition Standard for the host-owned first-start lifecycle and recovery. Source owners retain their authoritative operations and records.

<a id="cross-capability-note--capability-dashboard-navigation-15-november-2026"></a>

<a id="process-optional-gui--approved-reciprocal-composition-22-november-2026"></a>

<a id="reciprocal-shop-hostpresentation-composition--23-november-2026"></a>

<a id="subscription-dashboard-navigation--reciprocal-conceptual-integration-23-november-2026"></a>

<a id="page-builder"></a>
<a id="audit-navigation"></a>
<a id="organisation-console"></a>
<a id="process-presentation"></a>
<a id="shop-presentation"></a>
<a id="subscription-navigation"></a>
<a id="architectural-relationships"></a>
<a id="cross-capability-note--tenancy-policy-and-commercial-onboarding-16-november-2026"></a>

## Specification references

Individual integration requirements are owned by [Page Builder](../presentation/page-builder/presentation-record.md), [Audit](../capabilities/audit/capability-record.md), [Organisation Console](../compositions/organisation-console/compositions-record.md), [Process](../capabilities/process/capability-record.md), [Shop](../compositions/shop/compositions-record.md) and [Subscription](../capabilities/subscription/capability-record.md). Apply the source specification and governing standards cumulatively.

