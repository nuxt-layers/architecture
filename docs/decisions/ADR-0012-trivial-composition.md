# ADR-0012 — Trivial Composition

**Status:** Accepted  
**Amended:** 2026-11-25: reconcile with ADR-0004, ADR-0010 and ADR-0019.  
**Amended:** 2026-11-25: ADR-0019 extends the 50-line integration ceiling to framework-independent capability consumers.  
**Amended (owner-approved design):** 2026-12-06: apply minimal composition to optional Nuxt contributions irrespective of core classification.
**Amended (owner-approved direction):** 2026-12-07: make complete integration accounting and ownership verification explicit.  
**Amended (owner-approved):** 2026-12-09: distinguish composition from ordinary public-interface consumption.  
**Proposed amendment:** 2026-12-12: declarative discovery and automated composition of explicitly selected artefacts; subject to approval and merge.  
**Date:** 2026-10-24  
**Revised:** 2026-10-25: screens follow the amended ADR-0009; every capability has a one-page host contract  
**Accepted:** 2026-10-25, with the host contract's limit raised from 150 to 200 lines  
**Amended:** 2026-10-31: replace the line ceiling with a concise, complete, independently usable consumer contract  
**Amended:** 2026-11-05: files join the shared shapes, filled by `storage`  
**Amended:** 2026-11-08: clarified provider-neutral composition and ownership boundaries  
**Amended:** 2026-11-12: ADR-0016-controlled extension remains subject to the composition budget  
**Amended:** 2026-11-13: capability responsibility is separate from implementation and deployment

> **Summary:** composing a capability into an application must be trivial and measured. A host installs it, makes one call with what it already has (a database connection, the mail sender, the access decision) and writes no adapters of its own. Every capability fills its own ports by default, every capability asks for the same few things in the same shapes, and its tests prove a minimal host composes it within a fixed budget.

## Why

Applications should remain lightweight composition roots. Without a common contract for ports and composition, each application repeats store configuration, caller resolution, access-decision wiring and operational tasks. This makes capabilities harder to integrate and verify independently.

The cost is both code and coupling: consumers should compose a capability from its public contract without reading private implementation details.

## The decision

### 1. A composition budget

Composing a **Nuxt capability layer** into a Nuxt host takes:

- one package install, following current accepted `master` during development;
- one documented composition call, invoked directly or by reusable composition tooling, passing only what the host already owns;
- no more than **50 lines** of capability-specific host composition code, measured as defined below.

A framework-independent capability MUST offer one documented composition entry point using declared inputs, with no consumer-written stores, relays or adapters for its own rules. Its independent consumer example MUST meet the same 50-line capability-specific integration ceiling, report integration code size and require no Nitro plugin. Where that capability is integrated through a Nuxt adapter, the **same 50-line budget** applies to the complete capability-specific host integration, including its adapter setup. Any exception to the common ceiling requires a separate accepted decision. Where a non-capability artefact supplies optional Nuxt integration or reusable presentation under ADR-0009, apply the same 50-line artefact-specific ceiling and one documented composition operation to its Nuxt contribution. This does not impose artificial initialisation or a capability manifest on an independently consumed library.

Measure the complete capability-specific composition, not just the composition call. Count dependency and layer declarations, configuration, registration, provider bindings, capability-specific wrappers, route and middleware wiring, client/HTTP adapters, store or lifecycle wiring, and all other setup required to make the capability available.

**Composition is not consumption.** Ordinary invocation of documented public functions, HTTP APIs, queries, commands, event interfaces and published presentation components is consumption and does not count towards the ceiling. Genuine consumer-owned business operations, screens, content and data are also excluded. Required integration wiring and reusable capability-specific interaction logic remain counted wherever they appear, including inside consumer-owned screens or services. Calling a public API does not exempt a wrapper or other required integration code. Count composition-specific portions of shared files and attribute shared composition code without concealing required wiring. Report paths, counted lines, the total and justified exclusions. Distinguish ordinary consumption from required runtime setup; generated lockfiles and independent test assertions do not count. Do not compress or relocate code to evade the ceiling. Exceeding it requires a separately accepted exception, not a passing fixture or a renamed file. Reuse genuinely common host providers; the limit is not a universal 50-line ceiling on an entire application.

What the host passes is limited to: services in the shared shapes of decision 2, connections and secrets ([ADR-0002](ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md)), configuration values, and decisions that belong to the application, such as which document types it registers. Everything else has a default.

### 2. The same shapes everywhere

Every capability asks for the shared needs in the same structural shapes, written here and copied verbatim into each contract. There is no shared runtime package: TypeScript's structural typing makes one provider fit every capability, and repository ownership does not couple to another ([ADR-0008](ADR-0008-independent-layer-delivery.md)).

| Need | Shape |
|---|---|
| Database | A `pg`-compatible pool, from which the capability opens its own connections and owns its schema (ADR-0002) |
| Caller | `resolveCaller(event) → { tenantId, subjectId \| null, assurance }` |
| Access | `decide(caller, action, resource) → { allowed, reason }`, failing closed |
| Mail | `send({ to, template, data })` |
| Events | The capability's outbox, drained by `relay()`; the host never reads its tables |
| Scheduled work | `tasks: { name, every, run }[]`, run by the host's one scheduler |
| Clock | `now()`, defaulting to the system clock |
| Files | The `StorageService` of `storage`'s contract: the host passes `storageFor('<consumer>')`; the consumer keeps each item's record and storage only the bytes. The consumer never imports `storage` |

### 2a. Provider-neutral security and operational composition

Shared shapes are **composition boundaries**, not ownership of another capability's detailed interface or implementation. A capability declares the services it needs, and the composition root connects providers through documented public contracts. Neither side imports another capability's private code, schema or infrastructure implementation.

Caller and access-decision providers must establish trustworthy server-side context and preserve the requesting capability's applicable assurance, tenant isolation and security requirements. No adapter may fabricate identity, elevate assurance, assume resource ownership or convert a missing, failed or ambiguous decision into permission. Domain invariants and any required independent approvals remain the responsibility of the capability that owns the operation.

A capability owns its business events, durable outbox and scheduled task handlers. Independently composable transport and execution capabilities may deliver published messages or run registered tasks through public interfaces, but never take ownership of the originating capability's business rules or persistence. A host must not reimplement those operations merely to compose capabilities.

The detailed meaning of caller fields, resource and decision types, task schedule syntax, execution coordination, message acknowledgements and delivery policies belongs to the responsible capability's `CONTRACT.md` and its own design. Where two capabilities must interoperate, their published contracts must be reconciled without introducing circular dependencies. Shared shapes change through an explicit architectural review under ADR-0008, with affected-consumer acceptance before integration is considered complete.

### 2b. Declarative composition

The host selects trusted artefacts, enabled features, versions, infrastructure resources, provider choices and application policy. It selects each artefact once. Reusable composition tooling discovers the selected packages' declared public contributions, checks compatibility and dependencies, binds approved providers and invokes their public composition entry points. It aggregates resources and registers enabled contributions without consumer-written capability-specific plumbing. Follow the [Composition Standard](../standards/composition-standard.md), [Artefact definition](../artefact-definition.md) and [Artefact discovery](../architecture/discovery.md).

Applicable implemented artefacts publish machine-readable composition declarations alongside their public contracts and package metadata. Reuse existing compatible declarations and the common resource envelope; standardise only missing public metadata through the approved schema process. Conceptual descriptors are not runtime configuration. A directly consumed stateless library needs no artificial initialisation, service registration or capability manifest; it may declare applicable resources independently.

Validate the complete selected composition before activating affected functionality. Missing or ambiguous mandatory bindings, incompatible contracts, undeclared contributions and cycles fail safely; optional absence follows the source contract. Initialise providers before dependent operations, manage readiness and shutdown through documented lifecycle entry points, and preserve independent direct consumption. The host retains explicit decisions about trust, resources, security, settings, routes and subscriptions; discovery does not grant authority or install packages.

Keep the modular monolith as the default. Use direct typed contracts for immediate operations and Message Queue for asynchronous recoverable transport of committed source-owned outbox messages where justified. Do not introduce a universal broker, unrestricted service locator, runtime package discovery or dynamic plugin installation/unloading. Composition is setup, not a runtime relay. Source owners retain all domain logic, persistence, security decisions within their responsibility, presentation and qualified outcomes.

The 50-line per-artefact composition ceiling and complete integration accounting remain unchanged. Reuse genuine common tooling; do not move required artefact-specific wiring into a generic registry to evade the budget.

### 3. Capabilities fill their own ports

Each capability ships, in its own package:

- for capabilities that own PostgreSQL-persisted state, an implementation of their own stores, used when given a pool (stateless capabilities do not need a database);
- fakes of every port for tests, refused outside test configuration (ADR-0002, decision 2);
- a recording mail sender and caller resolver for tests and demonstrations.

Where capabilities belong together, one package wires them once and returns the shared shapes. `iam-integration` becomes that package for the IAM suite: given a pool and a mail sender, it returns `resolveCaller`, `decide` and `tasks`, ready for any capability, IAM or not.

### 4. Proven, not promised

Every **Nuxt capability layer** carries `examples/minimal-host`: a Nuxt application that composes it, and nothing else, within the 50-line budget. CI builds it, runs a smoke test and fails when its composition code exceeds the budget. A framework-independent capability instead carries a minimal independent consumer that proves its documented entry point, required inputs, contract sufficiency and failure behaviour, without pulling in Nuxt. CI also enforces its 50-line integration ceiling. If a Nuxt adapter is published, it also proves Nuxt composition within the 50-line budget. The platform test harness proves composed applications against the latest accepted development revisions. Acceptance results report the measured integration cost. Measure both the independent minimal consumer and the capability-specific wiring in affected actual host compositions. Prove that the standard optional presentation is usable without consumer-written reusable capability behaviour. A compatible upgrade must satisfy the independence evidence in ADR-0008; passing minimal-host CI alone is insufficient to establish operational integration in an actual host.

### 5. Screens

[ADR-0009](ADR-0009-headless-capability-layers.md), as amended on 2026-10-25, lets an artefact ship its own reusable screens as an optional presentation part. Using them costs the host only configuration: their paths, wording overrides, or `presentation: false`. That configuration counts against the budget; the screens themselves do not.

### 6. A self-contained consumer contract

Every capability, whether Nuxt-based or framework-independent, has a root `CONTRACT.md` containing the **shortest complete description of its public integration surface**. A consuming person or agent MUST be able to install, configure, compose and use the capability from that document alone, without reading other documentation or private source. There is no fixed line limit: omit repetition, internal design and implementation history, but never omit information required for correct use. Its sections, in this order (mark presentation-specific sections not applicable for packages without screens):

| Section | Holds |
|---|---|
| Install | The current development dependency and one configuration example, within the budget |
| Settings | Each environment variable or configuration value, its default, and what it does |
| Host passes | What the host must supply, in the shared shapes of decision 2, and nothing with a default |
| Client and server functions | Those screens and other capabilities call, with inputs, outputs and error codes |
| Permissions | Each permission it asks about, with its risk and effect |
| Screens | Its presentation part, if any: pages, paths, message keys, and how to switch it off |
| Headless surface | What any screen must still do (ADR-0009) |
| You will hit this | Rules a host would otherwise discover by failing: identifier formats, name patterns, what needs a second person or step-up |

Detailed internal specifications stay under `docs/` for maintainers and do not define a competing consumer interface. The public contract contains precise available imports, required port shapes, callable signatures, inputs, outputs, failure codes and relevant operational requirements; examples must not conceal required configuration or undefined dependencies. If the public contract, internal specification or implementation disagree, reconcile them against the accepted ADRs and approved conceptual artefact design before acceptance. Implementation is evidence, not architectural authority. A handover to compose a capability names its `CONTRACT.md` and nothing else of the capability's.

### 7. Controlled specialisation does not bypass composition

[ADR-0016](ADR-0016-controlled-layer-specialisation-and-composition.md) permits documented public Nuxt extension surfaces and declarative archetypes. These are separate from capability-service port dependencies. A consumer that extends a presentation or composition layer still accounts for all host code needed to initialise its capabilities within the 50-line-per-capability budget, declares direct extension edges, and validates required providers, configuration and registration. No transitive inheritance silently satisfies a required service port, imports private code or transfers ownership. Existing completed layers require no migration solely because extension is permitted.

## Adopting it

Each capability implements the common contract and composition requirements in its own repository. Adopt declarative composition progressively during substantive artefact review; preserve existing supported direct composition and manifests until a compatible migration is approved. Establish the actual gaps in existing tooling and validate a representative composition before introducing a new package or universal schema. The separate development register and owner-specific plans determine implementation order; consumers adopt the accepted public surface through protected pull requests and verify integration against current development dependencies (ADR-0008).

A suite's integration repository composes its members only after their independent public contracts are established. Capability-specific migration plans, metrics and implementation decisions stay with their owners.

## What follows

| Gains | Costs |
|---|---|
| Composing a capability is quick, cheap and predictable, for people and for agents | Stateful capabilities maintain their stores; every capability maintains appropriate test fakes and an example host |
| One access decision and one caller resolver serve every capability | The shared shapes must be agreed before the pilot, and changing one touches every contract |
| Applications hold product code, not plumbing | Consumer contracts require review for both completeness and unnecessary detail |
| Combinations proven in the harness carry straight into applications | Breaking changes require immediate consumer integration and corrections |

## Guardrails

- A capability's contract lists what a host must pass, and nothing in that list has a default the capability could supply itself.
- Every Nuxt capability layer's `examples/minimal-host` composes within the 50-line budget, or CI fails. A framework-independent capability must provide an independent consumer example within the same budget; CI fails if it exceeds that ceiling. Any Nuxt adapter must also meet that budget.
- No host writes a store, fake or relay for a capability that complies with this ADR; a review that finds one raises it against the capability.
- The shared shapes change only by amending this ADR.
- `CONTRACT.md` exists and keeps its required sections. Documentation checks validate structure and reference integrity, not an arbitrary line count.
- A minimal consumer integration or contract acceptance test MUST demonstrate that the contract is sufficient without reading the capability's other documents or private source; missing necessary information fails acceptance.
- Public API changes update `CONTRACT.md` in the same change. Consumers receive that document alone as their documentation handover.

## Installation architecture supplement (29 November 2026)

Owner-approved direction, subject to governing adoption of this change. Apply [Installation Architecture](../architecture/installation-architecture.md). Reusable first-start orchestration must use documented public contracts, retain the applicable capability-specific integration budget and avoid circular bootstrap dependencies. The host owns overall technical coordination, not other owners' authoritative state. No change to shared shapes or integration ceilings.

## Mandatory dependencies and provider neutrality (29 November 2026)

Owner-approved clarification, subject to adoption of this amendment. The following requirements apply to all applicable artefacts; they do not create a shared persistence capability or change the shared port shapes, schema ownership or composition budget.

| Ref | Normative requirement |
|---|---|
| DEP-01 | Declare every functional dependency required for the selected operating mode, including data persistence and other infrastructure resources. A dependency is optional only when its absence preserves the documented mandatory behaviour. |
| DEP-02 | Consume dependencies through published, version-compatible contracts. Declare infrastructure requirements in the applicable machine-readable [requirements manifest](../../schemas/infrastructure-requirements.schema.json) and document ports in the owning `CONTRACT.md`. |
| DEP-03 | Implementations are replaceable by conforming implementations within the accepted compatibility boundary. Provider-neutral does not mean database-engine-independent where an accepted contract requires PostgreSQL or a particular protocol. |
| DEP-04 | Use provisioned infrastructure for integrated development when available; resolve the environment via the canonical infrastructure catalogue and verify compatibility and readiness. |
| DEP-05 | Test fakes and fixtures are explicitly selected, isolated and refused in operational configuration. They cannot substitute for real-provider functional acceptance; disposable conforming services may be used in CI. |
| DEP-06 | Validate mandatory dependency configuration, compatibility and readiness before admitting affected operations. Fail safely and report unavailable/degraded/uncertain accurately; never silently replace mandatory persistence with ephemeral state or claim success without evidence. |
| DEP-07 | Where presentation is supplied, its data controls consume the artefact's real public query/command interfaces, backed by conforming data services. Fixture-only GUI evidence does not establish integrated acceptance. |
| DEP-08 | The host binds declared ports to scoped, compatible resources and owns infrastructure lifecycle; the artefact owns its stores, migrations, data semantics, authorisation and failure behaviour. |

Headless means no mandatory GUI, not no mandatory data layer. Independent reuse means independent composition through a contract, not operation without its prerequisites. Stateless libraries and genuinely stateless capabilities need not acquire artificial persistence. Optional external sinks and deployment tools remain optional unless a selected operating mode requires them.

Apply [ADR-0002](ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) for persistence. The explicit development/test fallback allowance in ADR-0002 is restricted to isolated fixture work; it is not a conforming operational mode or real-provider acceptance. A missing Logging store must not cause another owner's already committed transaction to be undone; report diagnostic failure independently.
