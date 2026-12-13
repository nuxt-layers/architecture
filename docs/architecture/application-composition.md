# Application composition

**Summary:** A host assembles independently consumable artefacts through declared public contracts. The host owns application-specific assembly and coordination; the artefacts own their reusable behaviour, authoritative information and enforcement.

Apply ADR-0001, ADR-0008, ADR-0009, ADR-0012, ADR-0016, ADR-0019 and ADR-0022 and the [Composition Standard](../standards/composition-standard.md). This is an architectural model, not a software artefact, runtime registry or universal integration API.

## Purpose and ownership

The application is a coherent product formed from selected compatible artefacts and application-specific functionality. Prefer a modular monolith; distribute execution only where justified by operational requirements. Framework-independent cores remain independent of presentation and framework adapters, not of genuinely required functional providers.

| Host responsibility | Artefact responsibility |
|---|---|
| Select supported artefacts, operating modes, versions and provider bindings | Publish complete public contracts, prerequisites, supported modes and reusable composition logic |
| Supply scoped infrastructure resources, secrets, effective technical settings and trusted context | Own domain semantics, validation, access enforcement, persistence, lifecycle and business outcomes |
| Choose application routes, navigation, branding, locale, presentation placement and feature selection | Supply reusable presentation and contributions, with their access and lifecycle requirements |
| Coordinate application-specific journeys and installation lifecycle | Own reusable domain operations, integration adapters, events, procedural responsibilities and recovery of owned state |

The host may own information and functionality genuinely specific to the application, including its durable technical lifecycle coordination. It must not reproduce an existing reusable responsibility, bypass a source owner or become a mandatory relay for ordinary contract calls. Apply [Responsibility boundaries](responsibility-boundaries.md) for accepted ownership allocations.

## Selection and public contract consumption

Select trusted artefacts once through compatible public declarations. [Artefact discovery](artefact-discovery.md) derives the inventory and validated composition plan. Bind declared providers using public interfaces; validate instance identity, versions, scope, required resource compatibility, declared modes, contribution conflicts and lifecycle order before admitting affected operations. Do not execute untrusted declarations, scan arbitrary packages or install providers implicitly.

Use direct typed interfaces by default. HTTP, asynchronous delivery and explicitly approved read interfaces are valid where their workload or deployment justifies them; they do not change ownership or conceal dependencies. Preserve the canonical contract shapes and compatibility rules under [Information architecture](information.md). A conforming provider is replaceable within the accepted compatibility boundary, not necessarily independent of the selected infrastructure technology.

Apply ADR-0012's one-operation and 50-line integration ceiling where applicable. Count the complete artefact-specific wiring, including adapter setup, bindings, registration, routes and lifecycle code. Ordinary public contract consumption and genuinely application-specific functionality are not composition wiring. Direct-use libraries do not require artificial initialisation. Reusable integration belongs to the owner or justified reusable composition, not each host.

## Dependency direction and specialisation

Declare actual package, contract and framework-extension edges, including those introduced by selected optional features. Dependency direction is consumer to provider; host-supplied ports and indirect routing do not remove required provider behaviour. Validate the combined graph, initialisation, blocking calls and event feedback under [Artefact discovery](artefact-discovery.md#fac-10--conceptual-dependency-evidence-and-validation) and ADR-0016.

A feature requiring a provider must refuse affected operations when that provider is absent, incompatible or unsafe. A dependency is optional only when its absence preserves the mandatory behaviour of the selected mode. Independent modes may continue; do not invent substitutes for required functionality or persistence.

Prefer public contracts and validated declarative specialisation to inheritance. If framework inheritance is justified, publish the inherited surface, precedence, registration, route ownership, override and disabling rules. A specialisation cannot gain private access, weaken security, alter source invariants or silently introduce providers. Reuse common composition functionality through its public contract.

## Declarative contributions and activation

Separate source contributions from runtime calls. An independently consumable resource, event, context marker or projection may be supplied to a consuming artefact without the source importing or invoking that consumer. Host assembly selects contributions through public declarations; neither a contribution nor independent host calls establish a reverse service dependency.

The source owns content, meaning, disclosure, revision and withdrawal. The responsible consumer owns validation, compilation or ingestion and its derived representation. Apply [Information architecture](information.md#resource-contributions-and-activation) for resource identity, generation, activation, version matching, suppression and lifecycle. A required contribution must be ready before the dependent feature is enabled. Resource preparation must be independent of any query or presentation behaviour that consumes the prepared representation; do not introduce a reverse required callback. Startup sequencing alone cannot resolve a prohibited dependency cycle.

Independent resource types may be assembled separately or together. Do not make one resource processor a prerequisite of another merely because their results appear in the same interface. Generic presentation slots and context markers carry only their documented neutral data; they neither acquire content or authority nor require an optional consumer to be installed. Apply ADR-0011 for the specific approved resource conventions.

## Initialisation, readiness and shutdown

| Stage | Required behaviour |
|---|---|
| Select and validate | Resolve public contracts, bindings, scope, compatibility, dependencies and declared operating modes; refuse unresolved mandatory requirements |
| Prepare | Provision and verify scoped resources; validate configuration and activate required contributions; perform owner-required migration and recovery |
| Initialise | Invoke documented composition operations once per instance and applicable scope in dependency-safe order |
| Enable | Confirm required readiness before exposing affected operations; distinguish availability, configuration, initialisation, technical enablement and actual authorisation |
| Operate | Enforce current authority and source invariants; qualify failure, uncertainty and partial availability; revalidate changed prerequisites |
| Stop or recover | Drain or suspend work safely, preserve accepted durable obligations, stop in dependency-safe order and reconcile before resuming |

Do not infer readiness from installation, successful registration, deployment or a generated inventory. Missing required resources prevent affected operation; explicitly isolated test fixtures cannot satisfy operational or real-provider acceptance under ADR-0012. No arbitrary runtime package loading or undeclared lifecycle hooks. Apply [Installation Architecture](installation-architecture.md#4-installation-initialisation-and-lifecycle) to secure first-start activation and durable installation state.

## Application context and presentation assembly

The host supplies trusted installation, tenant, caller, assurance, effective locale and other applicable context through documented contracts. Limit scope to what each operation needs. Validate and authorise protected operations at the responsible server boundary; presentation state, menu visibility, installed features, resource registration and commercial entitlement are not grants. Revalidate context when switching scope or restoring state; cancel or disregard stale in-flight responses and clear restricted views and caches.

The host owns application shell, navigation, routes and branding. Compose only explicitly enabled and permitted presentation contributions; source artefacts own reusable views, actions, context resolution and their public descriptors. Use shared presentation conventions under the [Presentation Standard](../standards/presentation-standard.md). Disabling presentation must leave applicable headless operations independent. Do not introduce a separate navigation registry or a global user authorisation flag.

## Cross-owner coordination and failure isolation

The host coordinates application-specific onboarding, context selection, service selection and other cross-owner journeys without taking ownership of reusable domain or procedure state. Keep technical settings, governed policy, procedural completion, commercial entitlement, provisioning, enablement, personal authorisation and actual business commitment distinct under ADR-0017 and ADR-0018. Do not allow direct public invocation to bypass required procedures; the operation owner validates applicable current evidence and independently commits the outcome.

Use a bounded direct call for necessary immediate decisions, bounded parallel aggregation for independent reads and durable deferred execution when completion or delivery must survive interruption. Apply the [Composition Standard](../standards/composition-standard.md) and [Persistence](persistence.md#durable-multi-owner-execution) for the chosen interaction. Preserve source provenance, distinguish confirmed empty from unavailable, and report partial or unknown outcomes without manufacturing success.

Isolate optional diagnostic, presentation and derived-result failures from independent operations. A mandatory access decision, procedural outcome or accountable evidence guarantee is not optional; enforce its required failure semantics. Do not recursively emit diagnostics or undo another owner's committed transaction because independent delivery fails. Recovery belongs to the owner of the affected state; host coordination uses public status and recovery contracts.

## Architectural acceptance

Apply the [Composition Standard](../standards/composition-standard.md#acceptance), [Artefact Definition](../artefact-definition.md) and the applicable acceptance gates. Establish independent consumption and full composition accounting; prove selected contract compatibility, required and optional absence, acyclic binding and initialisation, declared contribution activation, scoped presentation and server enforcement, headless behaviour, partial failure, safe shutdown and recovery where applicable. The architectural model and conceptual index do not establish implementation or operational acceptance.
