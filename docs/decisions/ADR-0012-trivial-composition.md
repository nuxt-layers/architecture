# ADR-0012 — Trivial Composition

**Status:** Accepted  

> **Summary:** Compose a capability through one public operation and no more than 50 lines of capability-specific host wiring. The host supplies its own resources and policy; the capability owns reusable integration logic. Independently verify the public contract and actual host composition.

## The decision

### 1. A composition budget

Composing a **Nuxt capability layer** into a Nuxt host takes:

- one package install, using the compatible accepted baseline under ADR-0008;
- one documented composition call, invoked directly or by reusable composition tooling, passing only what the host already owns;
- no more than **50 lines** of capability-specific host composition code, measured as defined below.

A framework-independent capability MUST expose one documented composition entry point with declared inputs. The consumer must not write stores, relays or adapters for its rules. Its independent example MUST meet the same 50-line ceiling, report integration size and require no Nitro plugin.

For a Nuxt adapter, count the entire capability-specific integration, including adapter setup. Optional Nuxt integration or reusable presentation from a non-capability artefact follows the same 50-line ceiling and one operation. Direct-use libraries require no artificial initialisation or capability manifest. Exceptions need a separate accepted decision.

Measure the complete capability-specific composition, not just the composition call. Count dependency and layer declarations, configuration, registration, provider bindings, capability-specific wrappers, route and middleware wiring, client/HTTP adapters, store or lifecycle wiring, and all other setup required to make the capability available.

**Composition is not consumption.** Exclude ordinary use of public functions, APIs, queries, commands, event interfaces and presentation components. Exclude genuinely consumer-owned business operations, screens, content and data.

Count all required integration and reusable capability-specific interaction logic, even inside consumer-owned files or public API wrappers. Count the relevant portions of shared files and attribute shared wiring. Report file paths, counted lines, total and justified exclusions. Generated lockfiles and independent test assertions do not count.

Never compress or relocate code to evade the limit. An exception requires an accepted decision; fixtures or renamed files do not waive it. Reuse genuinely common host providers. The ceiling is per artefact, not per application.

The host supplies only its own shared services (§2), connections, secrets, configuration and application decisions. The owner supplies defaults and reusable implementation where applicable. Required providers cannot be replaced by invented defaults (DEP-01–08).

### 2. The same shapes everywhere

Each capability uses the applicable shared structural shapes below and includes their required details in its self-contained contract. Apply the authoritative machine-readable definitions, semantic compatibility and conformance rules in the [Information architecture](../architecture/information.md#canonical-public-contracts). Consume owner-published public definitions or reproducibly generated representations; structural typing alone is not behavioural compatibility. Small focused contract packages or public contract exports are permitted when justified; no universal shared runtime package is required.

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

Shared interface structures define how the host supplies services. They do not transfer responsibility for another capability's interface or implementation. A capability declares the services it needs, and the host connects providers through documented public contracts. Neither side imports another capability's private code, schema or infrastructure implementation.

Caller and access-decision providers must establish trustworthy server-side context and preserve the requesting capability's applicable assurance, tenant isolation and security requirements. No adapter may fabricate identity, elevate assurance, assume resource ownership or convert a missing, failed or ambiguous decision into permission. The operation owner enforces domain invariants and validates applicable procedural completion under ADR-0018 and the Capability Standard §9; it does not own the approval procedure.

A capability owns its business events, durable outbox and scheduled task handlers. Independently composable transport and execution capabilities may deliver published messages or run registered tasks through public interfaces, but never take ownership of the originating capability's business rules or persistence. A host must not reimplement those operations merely to compose capabilities.

The detailed meaning of caller fields, resource and decision types, task schedule syntax, execution coordination, message acknowledgements and delivery policies belongs to the responsible capability's `CONTRACT.md` and its own design. Where two capabilities must interoperate, their published contracts must be reconciled without introducing circular dependencies. Shared shapes change through an explicit architectural review under ADR-0008, with affected-consumer acceptance before integration is considered complete.

### 2b. Declarative composition

Select trusted artefacts once and compose their documented public contributions automatically through reusable tooling. The host retains provider/resource selection, settings, policy, security and feature enablement; composition is setup, not a runtime relay. Retain the modular monolith, direct public contract calls and selective recoverable messaging of committed events from each originating artefact's outbox. Do not impose a universal broker, global service locator, dynamic plugin installation or artificial lifecycle on directly consumed libraries.

The [Composition Standard](../standards/composition-standard.md#declarative-artefact-composition) owns detailed assembly, validation, registration and lifecycle requirements. The [Artefact Definition](../artefact-definition.md#implementation-profiles) owns implementation declaration rules; [Artefact Discovery](../architecture/artefact-discovery.md) defines the inventory and composition plan. Retain independent public consumption, existing compatible declarations and the complete composition ceiling in §1; no new shared runtime registry or manifest migration is implied.

### 3. Capabilities fill their own ports

Each capability ships, in its own package:

- for capabilities that own PostgreSQL-persisted state, an implementation of their own stores, used when given a pool (stateless capabilities do not need a database);
- explicitly isolated test substitutes for the applicable ports, refused outside test configuration under DEP-05; reuse suitable fixtures rather than inventing unused ports;
- recording mail or caller fixtures only where those ports are required by the artefact's tests or demonstrations.

Where capabilities belong together, one package wires them once and returns the shared shapes. `iam-integration` is the composition package for the IAM suite: given a pool and a mail sender, it returns `resolveCaller`, `decide` and `tasks`, ready for any capability, IAM or not.

### 4. Proven, not promised

Every Nuxt capability layer includes `examples/minimal-host`, which composes it within 50 lines. CI builds it, runs a smoke test and rejects excess wiring. A framework-independent capability provides an independent consumer proving its public entry point, inputs, contract sufficiency and failure behaviour without Nuxt. CI enforces its ceiling. Any optional Nuxt adapter needs separate Nuxt acceptance within the same limit.

Verify actual composed applications against accepted development revisions. Measure integration cost in both minimal and affected real hosts. Prove standard optional presentation without consumer-written reusable capability behaviour. A compatible upgrade must meet ADR-0008's independence evidence. Minimal-host CI alone does not prove operational integration.

### 5. Screens

[ADR-0009](ADR-0009-headless-capability-layers.md) permits an artefact to ship its own reusable screens as an optional presentation part. Using them costs the host only configuration: their paths, wording overrides, or `presentation: false`. That configuration counts against the budget; the screens themselves do not.

### 6. A self-contained consumer contract

Every independently consumable artefact has a root `CONTRACT.md`, regardless of type or framework. It is the shortest complete public integration description. A consumer MUST be able to install, configure, compose and use the artefact from that document alone, without private source or other documents. No fixed line limit applies. Exclude repetition, private design and history, not information needed for correct use. It is derived from the conceptual design under [Design and contract](../artefact-definition.md#design-and-contract) and does not copy the design's purpose discussion, rationale or acceptance criteria.

Give concrete definitions a consumer can build against: signatures and types, a composition or usage example for each supported mode, and enough stated behaviour to write a conforming test substitute.

Publish the public contract before implementation where needed to enable independent provider and consumer development, composition design and contract-conformant test doubles. A target contract specifies intended public behaviour completely, without claiming that implementation, release or verified behaviour exists. Its opening status table identifies it as a target contract, uses a pre-release contract version (for example `1.0.0-target`) and states the absence of implementation, release and verification as applicable to the actual state. Keep lifecycle status in that table alone. A target contract is not an accepted operational dependency or evidence of compatibility. Reconcile it with the accepted implementation and record the implemented contract version when implementation is accepted. Do not invent provider interfaces where no published contract exists; identify unresolved dependencies explicitly.

Use these sections in order after any opening status table; mark a section not applicable where it does not apply:

| Section | Holds |
|---|---|
| Install | The current development dependency and one configuration example, within the budget |
| Settings | Each environment variable or configuration value, its default, and what it does |
| Host passes | What the host must supply, in the shared shapes of decision 2, and nothing with a default |
| Client and server functions | Those screens and other capabilities call, with inputs, outputs and error codes |
| Permissions | Each permission it asks about, with its risk and effect |
| Screens | Its presentation part, if any: pages, embeddable components with their properties, events and slots, paths, message keys, and how to switch it off |
| Headless surface | What any screen must still do (ADR-0009) |
| You will hit this | Rules a host would otherwise discover by failing: identifier formats, name patterns, what needs a second person or step-up |

Detailed internal specifications stay under `docs/` for maintainers and do not define a competing consumer interface. The public contract contains precise public imports (intended for a target contract, available for an implemented contract), required interfaces for supplied providers, callable signatures, inputs, outputs, failure codes and relevant operational requirements; examples must not conceal required configuration or undefined dependencies. If the public contract, internal specification or implementation disagree, resolve the differences against the accepted ADRs and approved conceptual design before acceptance. Implementation is evidence, not architectural authority. A handover to compose a capability names its `CONTRACT.md` and nothing else of the capability's.

### 7. Controlled specialisation does not bypass composition

[ADR-0016](ADR-0016-controlled-layer-specialisation-and-composition.md) permits documented public Nuxt extension surfaces and declarative archetypes. These are separate from capability-service port dependencies. A consumer that extends a presentation or composition layer still accounts for all host code needed to initialise its capabilities within the 50-line-per-capability budget, declares direct extension edges, and validates required providers, configuration and registration. No transitive inheritance silently satisfies a required service port, imports private code or transfers ownership. Existing completed layers require no migration solely because extension is permitted.

## Adopting it

Each capability implements the common contract and composition requirements in its own repository. Apply declarative composition where applicable. Preserve supported direct composition and manifests until a compatible migration is approved. Establish the actual gaps in existing tooling and validate a representative composition before introducing a new package or universal schema. The separate development register and owner-specific plans determine implementation order; consumers adopt the accepted public interfaces through protected pull requests and verify integration against the selected compatible baseline (ADR-0008).

A suite's integration repository composes its members only after their independent public contracts are established. Capability-specific migration plans, metrics and implementation decisions stay with their owners.

## Guardrails

- A capability's contract lists what a host must pass, and nothing in that list has a default the capability could supply itself.
- Every Nuxt capability layer's `examples/minimal-host` composes within the 50-line budget, or CI fails. A framework-independent capability must provide an independent consumer example within the same budget; CI fails if it exceeds that ceiling. Any Nuxt adapter must also meet that budget.
- No host writes a store, fake or relay for a capability that complies with this ADR; a review that finds one raises it against the capability.
- The shared shapes change only by amending this ADR.
- `CONTRACT.md` exists and keeps its required sections. Documentation checks validate structure and reference integrity, not an arbitrary line count.
- A minimal consumer integration or contract acceptance test MUST demonstrate that the contract is sufficient without reading the capability's other documents or private source; missing necessary information fails acceptance.
- Public API changes update `CONTRACT.md` in the same change. Consumers receive that document alone as their documentation handover.

<a id="installation-architecture-supplement-29-november-2026"></a>

## Installation architecture

Apply [Installation Architecture](../architecture/installation-architecture.md). Reusable first-start orchestration must use documented public contracts, retain the applicable capability-specific integration budget and avoid circular bootstrap dependencies. The host owns overall technical coordination, not other owners' authoritative state. No change to shared shapes or integration ceilings.

<a id="mandatory-dependencies-and-provider-neutrality-29-november-2026"></a>

## Mandatory dependencies and provider neutrality

The following requirements apply to all applicable artefacts; they do not create a shared persistence capability or change the shared port shapes, schema ownership or composition budget.

| Ref | Normative requirement |
|---|---|
| DEP-01 | Declare every functional dependency required for the selected operating mode, including data persistence and other infrastructure resources. A dependency is optional only when its absence preserves the documented mandatory behaviour. |
| DEP-02 | Consume dependencies through published, version-compatible contracts. Declare infrastructure requirements in the applicable machine-readable [requirements manifest](../../schemas/infrastructure-requirements.schema.json) and document ports in the owning `CONTRACT.md`. |
| DEP-03 | Implementations are replaceable by conforming implementations within the accepted compatibility boundary. Provider-neutral does not mean database-engine-independent where an accepted contract requires PostgreSQL or a particular protocol. |
| DEP-04 | Use provisioned infrastructure for integrated development when available; resolve the environment via the canonical infrastructure catalogue and verify compatibility and readiness. |
| DEP-05 | Test fakes and fixtures are explicitly selected, isolated and refused in operational configuration. They cannot substitute for real-provider functional acceptance; disposable conforming services may be used in CI. |
| DEP-06 | Validate mandatory dependency configuration, compatibility and readiness before admitting affected operations. Fail safely and report unavailable/degraded/uncertain accurately; never silently replace mandatory persistence with ephemeral state or claim success without evidence. |
| DEP-07 | Where presentation is supplied, its data controls consume the artefact's real public query/command interfaces, backed by conforming data services. Fixture-only GUI evidence does not establish integrated acceptance. |
| DEP-08 | The host binds declared ports to scoped, compatible resources and owns infrastructure lifecycle; the artefact owns its stores, migrations, meaning of its data, authorisation and behaviour on failure. |

Headless means no mandatory GUI, not no mandatory data layer. Independent reuse means independent composition through a contract, not operation without its prerequisites. Apply [ADR-0022](ADR-0022-cohesive-domain-architecture-and-shared-information.md): do not make necessary functional or infrastructure dependencies optional or reproduce another owner's functionality merely to demonstrate independence. Stateless libraries and genuinely stateless capabilities need not acquire artificial persistence. Optional external sinks and deployment tools remain optional unless a selected operating mode requires them.

Apply [ADR-0002](ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) for persistence. Isolated fixtures are governed by DEP-05 and do not constitute operational or real-provider acceptance. A missing Logging store must not cause another owner's already committed transaction to be undone; report diagnostic failure independently.
