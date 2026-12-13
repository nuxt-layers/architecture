# Application composition

**Summary:** An application combines independently consumable artefacts into a coherent product. The host connects them; each artefact remains responsible for its own work.

The [Composition Standard](../standards/composition-standard.md) defines mandatory integration requirements. Apply ADR-0001, ADR-0008, ADR-0009, ADR-0012, ADR-0016, ADR-0019 and ADR-0022.

## Purpose and ownership

The host owns the application. It selects artefacts and providers, supplies resources and trusted context, chooses the presentation and coordinates application-specific tasks.

An artefact owns the functionality defined by its purpose. It supplies its public interfaces, reusable integration, settings validation, security, data and lifecycle management. The host must not implement these on its behalf.

Use the modular monolith by default. Separate deployment is justified by operational needs, not by the number of artefacts. Framework-independent components need not be independent of required providers.

## Selection and public contract consumption

The host selects compatible artefacts and their supported operating modes. [Artefact discovery](artefact-discovery.md) identifies the required providers and prepares the composition plan.

Connect artefacts through their published contracts. A host may supply a compatible provider, but may not assume that all providers are interchangeable. A required function must not be replaced with a weaker substitute.

Composition is the work needed to make an artefact available. Consumption is the subsequent use of its public interfaces. Apply the one-operation and integration-size requirements in ADR-0012. Reusable integration belongs to its responsible owner; direct-use libraries need no artificial initialisation.

## Dependency direction and specialisation

An artefact may consume another artefact or specialise a documented extension surface. Prefer contract consumption to inheritance. A specialisation may change only what the public contract permits; it cannot change the source owner's security, information or responsibilities.

Apply the dependency assessment in [Artefact discovery](artefact-discovery.md#fac-10--conceptual-dependency-evidence-and-validation). A host interface is not a means of hiding a dependency.

## Declarative contributions and activation

An artefact may supply resources, events or presentation declarations without calling the artefact that uses them. This allows both to remain independently consumable.

The host selects contributions. The source owns their meaning, release compatibility and disclosure. The consumer owns the resulting representation. [Information architecture](information.md#resource-contributions-and-activation) defines how resources are validated and activated.

Prepare required contributions before enabling dependent features. Preparation must not require a query or presentation operation that itself depends on the contribution being prepared.

Independent resource types need not depend on each other. Presentation slots and context markers carry neutral, documented data. An absent optional consumer must not prevent the source from operating. Apply ADR-0011 for the approved resource conventions.

## Initialisation, readiness and shutdown

Assembly follows a deliberate sequence: select, discover, validate, bind, prepare, initialise, enable, operate and stop. The [Composition Standard](../standards/composition-standard.md#declarative-artefact-composition) defines the requirements at each stage.

Readiness means the selected operation has its required providers, compatible resources and completed preparation. It is not established by installing a package or registering a contribution.

An unavailable required provider prevents the affected operation. Unaffected functions may continue if their own prerequisites remain satisfied. Stop or recover through the owners' public lifecycle interfaces.

Secure first-start activation and recovery of an installation follow [Installation Architecture](installation-architecture.md#4-installation-initialisation-and-lifecycle).

## Application context and presentation assembly

The host provides trusted installation, tenant, caller, assurance, locale and other context required by each operation. The responsible artefact enforces current access at its server boundary. Registration, menu visibility, commercial entitlement and feature selection do not grant access.

The host controls routes, navigation, branding and the application shell. Artefacts own reusable screens and actions. Apply the [Presentation Standard](../standards/presentation-standard.md). Optional presentation may be omitted without disabling independent headless functionality.

When the context changes, discard restricted views, cached information and late responses that no longer belong to the current scope.

## Cross-owner coordination and failure isolation

The host coordinates application-specific journeys, including onboarding and service selection. It must use existing public contracts for reusable operations and procedures. The authoritative owner retains the business decision and its result.

Distinguish technical settings, governed policy, procedural completion, entitlement, provisioning, enablement and personal authorisation. Apply ADR-0017 and ADR-0018. The operation owner must enforce required procedures even when invoked directly.

Use the simplest interaction that satisfies the operation. An immediate decision may require a direct call. Independent reads may run concurrently. Work that must survive interruption requires durable acceptance and recovery. The [Composition Standard](../standards/composition-standard.md#runtime-interaction-and-failure-isolation) governs interaction choice; [Persistence](persistence.md#durable-multi-owner-execution) governs durable outcomes.

A failure in optional presentation, diagnostics or derived information must not invalidate an independent committed result. Required access, procedure and evidence conditions must still be enforced. Report uncertainty and partial completion rather than inventing success.

## Architectural acceptance

Use the applicable acceptance gates in the [development protocol](../../CONTRIBUTING.md#four-acceptance-gates) and the [Composition Standard](../standards/composition-standard.md#acceptance). Demonstrate that the application achieves its purpose through independently consumable artefacts, preserves their authority and handles unavailable dependencies and recovery correctly.
