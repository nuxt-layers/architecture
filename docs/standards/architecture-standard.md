# Architecture Standard

> **Summary:** Artefacts own defined responsibilities and publish contracts. Applications compose them with their declared prerequisites, without access to private implementation. Dependencies remain acyclic, security stays on the server, and the default is a modular monolith.

**Status:** Normative. This standard defines the rules that apply across the platform. Detailed operating models are in [architectural models](../../README.md#documents); mandatory specialist requirements remain with the applicable standards and accepted ADRs.

## 1. The model

The six software artefact types are defined in [Artefact definition](../artefact-definition.md#conceptual-profile). The following roles and implementation forms are not an alternative classification.

| Part | Does |
|---|---|
| **Capabilities** | Own bounded responsibilities, state and rules through published contracts; implementation and deployment are separate decisions (ADR-0001). Responsibility classification follows the [Capability Standard](capability-standard.md#classification) |
| **Nuxt Layers** | Integrate public artefact contracts into Nuxt; optional screens remain separable from headless functionality (ADR-0009) |
| **Presentation artefacts** | Own reusable presentation behaviour and applicable presentation-specific state, not another artefact's domain data (ADR-0019) |
| **Technical services and adapters** | Own bounded technical processing or integration, exposed through public contracts (ADR-0019) |
| **Framework-independent capabilities** | Implement public business or platform contracts without requiring Nuxt; may expose a Nuxt adapter (ADR-0001, ADR-0012) |
| **Stateless libraries** | Provide reusable stateless functionality without owning a capability (ADR-0011) |
| **Infrastructure integration libraries** | Framework-independent packages for shared external-system integration; not Nuxt capability cores or business capabilities; optional co-maintained Nuxt presentation is permitted under ADR-0009 ([ADR-0015](../decisions/ADR-0015-infrastructure-integration-libraries.md)) |
| **Suites** | Related capabilities wired once through a dedicated composition contract ([ADR-0005](../decisions/ADR-0005-iam-suite.md), [ADR-0012](../decisions/ADR-0012-trivial-composition.md)) |
| **Applications** | Composition roots: select compatible accepted revisions under ADR-0008, pass connections, secrets, configuration and application decisions, set routes and branding, and deploy. Domain behaviour never defaults to the application |

## 2. Invariants

Apply [ADR-0022](../decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md). High cohesion keeps related functionality, information, rules and lifecycle with their responsible owner. Loose coupling limits dependencies to stable public contracts rather than private implementation. Domain encapsulation protects ownership and authority; domain constraint prevents assuming another owner's responsibilities. Independent consumption requires declared prerequisites, not self-sufficiency.

1. A capability is defined by its bounded responsibility and public contract, not by its framework, repository or deployment. Stateless libraries and infrastructure integration libraries remain distinct (ADR-0001, ADR-0011, ADR-0015).
2. Capabilities interact only through declared public contracts, ports and events, never another capability's private code, storage or schema. Approved read-only data interfaces are public contracts under ADR-0022.
3. Dependencies form a directed acyclic graph, counting both public-contract dependencies and direct Nuxt extension edges. Resolve any circular functional requirement at the ownership or public contract boundary; an event, host port or different startup order does not by itself remove a dependency. Apply ADR-0016 and the [dependency assessment](../architecture/artefact-discovery.md#fac-10--conceptual-dependency-evidence-and-validation).
4. A dependency targets a published contract, not the provider's private implementation or deployment. Apply the applicable shared port shapes in ADR-0012.
5. Prefer contract-based composition to inheritance. A layer MAY deliberately specialise a published extension surface or use Nuxt `extends` for documented configuration/presentation/composition reuse under [ADR-0016](../decisions/ADR-0016-controlled-layer-specialisation-and-composition.md). This never grants access to private capability internals or transfers domain ownership. The host still composes capability ports within ADR-0012's budget.
6. Keep distinct security responsibilities and authoritative information boundaries separate even when composed together. Apply the [Identity and Access Standard](identity-and-access-standard.md) for the specific identity, membership and access model.
7. Access is decided on the server. Client-side checks are for the experience only.
8. Every persistent resource needing isolation has explicit ownership and access rules.
9. Functional and infrastructure dependencies required by an artefact's responsibilities are mandatory for the selected mode; their implementation is replaceable through conforming ports within the accepted compatibility boundary. Do not introduce artificial fallback modes or substitute implementations to avoid prerequisites. Capabilities depend on their own stores, not a hosting vendor's API. Apply [ADR-0012 DEP-01–08](../decisions/ADR-0012-trivial-composition.md#mandatory-dependencies-and-provider-neutrality-29-november-2026); independent reuse never implies dependency-free operation. Apply [Persistence](../architecture/persistence.md) for data ownership, published database reads and recovery; datastore controls never replace application authorisation.
10. Security, privacy, accessibility and internationalisation are designed in from the start, never added late.
11. A capability declares what it provides and requires, with optional dependencies marked and behaviour without them documented. Apply the [Artefact Definition](../artefact-definition.md#implementation-profiles) and [Capability Standard §4](capability-standard.md#4-manifest-and-discoverability) for actual public declarations and manifest compatibility. Deliberate Nuxt extension edges are separately declared and tested under ADR-0016. Failures are documented codes; internal exceptions never cross a boundary.

12. Every artefact owns only functionality arising from its stated purpose. Where another artefact already owns a required function, consume its public contract. The consumer owns only the integration, its own domain rules and application of the returned outcome, never a duplicate implementation of the provider's responsibility. Apply this to all six artefact types and verify it when approving the design and accepting the implementation.
13. Prefer shared infrastructure within an installation when beneficial, with owner-controlled logical isolation. Apply [Information architecture](../architecture/information.md) for common models, resource contributions and shared discovery, and [Persistence](../architecture/persistence.md) for controlled public data interfaces. No shared private business schema or indiscriminate persistence.
14. Select efficient interactions, including direct typed calls, published read interfaces, and justified asynchronous delivery. Avoid unnecessary network boundaries, copying, transformations and fallback implementations. Verify functional completeness, security and representative operational performance.
15. Keep authority, policy, procedure, execution and accountability under their distinct responsible owners. Apply [ADR-0018](../decisions/ADR-0018-policy-governance-and-commercial-entitlements.md#separation-of-authority-policy-procedure-execution-and-accountability) and the Capability Standard §9. No additional procedural requirement arises solely from risk classification.
16. Preserve human-approved conceptual boundaries and traceable implementation scopes independently of package and deployment choices under ADR-0021. Consume canonical public contract definitions under the Information architecture; verify semantic as well as structural compatibility.

## 3. Deployment

The default is an asynchronous, event-enabled modular monolith: capability separation is logical and contractual, not network distribution. Apply the Composition Standard for runtime interaction and Persistence for durable coordination and resource isolation. A capability becomes a separate service only when operations, scale, security or ownership justify the cost of distribution.

## 4. Routes and presentation

An artefact's HTTP APIs and protocol endpoints use its documented namespace or required protocol location. The host may disable optional endpoints; endpoints required by an enabled operating mode remain mandatory. An artefact's optional reusable presentation pages can be moved or switched off; product-specific and cross-artefact application pages belong to the application, which may separate public pages from administration, for example on different hosts. Presentation ownership and the core's implementation classification are independent under ADR-0009; the host retains route placement and authorised composition.

Apply the [Presentation Standard](presentation-standard.md) for the mandatory WCAG 2.2 AA baseline, internationalisation, semantic HTML, the designated presentation vocabulary, applicable structured data and accessible user preferences.

## 5. Security and privacy

Apply the [Security Standard](security-standard.md) for assurance floors, the security programme, layered controls, secure development, digital identity and risk treatment. Cost must not silently weaken a required control.

Privacy follows data protection by design: storage and access technologies, telemetry and third-party integrations are classified by purpose, never introduced implicitly ([Privacy Standard](privacy-standard.md)).

## 6. Change

A change to an invariant, the contract model, a dependency rule or an ecosystem-wide standard needs an ADR or a revision of the governing document. Compatibility and migration are always explicit; consumers adopt compatible accepted baselines and controlled upgrades under ADR-0008.

## Installation independence

Apply the [Installation Architecture](../architecture/installation-architecture.md) for exclusive environments, independent operational and security authority, federation and the controlled non-operational development exception.
