# Composition Standard

**Status:** Normative under ADR-0019.

A suite, application or deployment composition selects and connects documented public components. It may be headless, Nuxt-based or declarative. It owns application decisions, route placement and branding where relevant, and justified configuration or technical coordination state, not another capability's domain facts.

Declare required and optional components, selected providers, compatibility, trusted caller context, settings, dependencies, public entry points, readiness, failure and recovery. Refuse affected operations if a required dependency is missing. Document behaviour when an optional dependency is unavailable. Use the infrastructure catalogue and the consuming artefact's contract to connect each infrastructure requirement to a compatible, verified resource with the correct scope. Under [ADR-0012 DEP-01–08](../decisions/ADR-0012-trivial-composition.md#mandatory-dependencies-and-provider-neutrality-29-november-2026), test substitutes cannot fulfil mandatory data requirements for operation or functional acceptance. Preserve each artefact's authority over access, persistence and business results. Coordination must not duplicate authoritative state.

Compose optional reusable Nuxt presentation through its public entry point. Supply explicit enablement or absence, trusted context and route placement. Hosts may replace or omit screens without affecting headless behaviour. Do not require hosts to redraw standard screens because the core is framework-independent.

Reusable capability-specific presentation, query/command wiring and domain behaviour belong to the responsible artefact. The host owns application-specific orchestration, branding and provider bindings. Correct functionality implemented outside its responsible artefact without transferring authority over its data and decisions or unnecessarily refactoring conforming artefacts. Apply the Nuxt Layer Standard and ADR-0012.

Bind applicable policy and procedural services through documented public contracts under ADR-0018 and the Capability Standard §9. The host selects and connects providers, not organisational approval logic or reusable procedure state. Declare actual operating-mode prerequisites; do not make Workflow a universal intermediary.

Reusable suites expose one documented composition operation. Measure required composition wiring under [ADR-0012 §1](../decisions/ADR-0012-trivial-composition.md#1-a-composition-budget); exclude ordinary public consumption, never hide required wiring.

Verify complete journeys, partial failures, tenant isolation, applicable accessibility and independent consumption. Apply ADR-0008's upgrade independence. Demonstrate the operational purpose of each enabled capability through real source operations, including required diagnostics and accountable events. Synthetic intake proves only intake behaviour.

Record actual coverage, missing producer integrations, unavailable optional features, missing prerequisites and failures with their limitations stated. A working GUI or isolated test does not establish operational completion. Deployment compositions additionally prove configuration and recovery.

Hosts own application workspace access policy and enforcement, including public, authenticated and privileged routes, under the Security Standard. Resolve trusted session and authorisation before exposing protected content; retain authoritative server-side checks for every protected operation. Test initial navigation, direct URL, refresh, restored tabs, session expiry/revocation, sign-out and restart. Synthetic local identities are test adapters, not production IAM assurance; presentation-only demonstrations must be explicitly isolated and cannot count as protected workspace acceptance.

Operational host compositions own reusable first-start installation orchestration and durable technical lifecycle coordination under [Installation Architecture](../architecture/installation-architecture.md) SEC-10/20. Source owners retain authoritative identity, access, settings and business state. Require safe resumption, closed bootstrap, fail-closed readiness and no circular initialisation dependency. Apply ADR-0012's applicable capability-specific integration ceiling.

## Public resource contributions

Application composition owns resource selection and orchestration under ADR-0011. This standard defines the shared, versioned declaration format for contributed resources (the resource contribution envelope). It identifies resource type, source namespace, resolved release, declaration schema version, public resource location and access classification. Each owner documents its contribution in the root contract and public package/distribution metadata. The schema for each resource type remains with its owner. The declaration is data, not a package dependency.

Use the same convention for selected layers and independent packages. Resolve paths against the selected package instance. Deduplicate identical contributions; reject ambiguous releases, namespace collisions and unsafe paths. Discover resources from explicit selection without private-source scans or manual topic/message registration.

Public distributions contain only publicly distributable resources. Confidential resources require authorised private distribution or protected server delivery. Validate compatibility and access before aggregation. Resource contribution alone creates no reverse dependency; actual required or optional service dependencies must be declared under ADR-0016.

## Declarative artefact composition

Apply ADR-0012 §2b and ADR-0016. The host is the composition owner; common tooling performs mechanical assembly, not business operations. Use explicit build-time selection and deterministic startup, with equivalent framework-independent use where applicable. Do not scan repositories or unrelated installed packages, use an unrestricted global service locator, or implement a dynamic runtime plugin loader. Applicable public declarations follow the [Artefact Definition](../artefact-definition.md#implementation-profiles); select each artefact instance once and preserve direct independent consumption.

| Phase | Required behaviour |
|---|---|
| Select | Resolve explicitly selected trusted package instances and versions, operating modes, enabled features, public entry points and approved provider/resource choices. Do not auto-install packages or scan unrelated dependencies. |
| Discover | Read documented, versioned public implementation metadata and contributions; identify contract IDs and compatible versions, required and optional ports, dependencies, lifecycle entry points and declared resources. Deduplicate by stable identity and selected release; reject conflicting identities and declarations. |
| Validate | Check supported declaration versions, public exports, dependency and extension graphs, the permitted number of providers and their compatibility, settings, resource requirements, access classifications and registration conflicts. Reject unresolved mandatory requirements, ambiguous providers and unsafe declarations. Apply the documented behaviour when an optional feature is unavailable. |
| Bind and register | Bind only declared, compatible ports to host-approved providers; pass scoped resources and effective configuration. Register enabled public contributions through their owning interfaces. No host-specific domain adapters, hidden service lookup, implicit entitlement or implicit subscription. |
| Initialise | Invoke public composition operations once per documented instance/scope in validated dependency order. Complete owner-required migrations, recovery and readiness checks before enabling affected operations. Preserve closed bootstrap; partial failures isolate only independent unaffected functionality. |
| Operate and stop | Keep composition results and readiness separate from authorisation. Report health, its limitations and unavailable features; stop/drain through documented lifecycle hooks in dependency-safe order and preserve recoverable work. Revalidate changes on a new deployment; do not support arbitrary runtime loading or unloading. |

### Applicable public contributions

Declare only what an artefact actually provides or requires. The implementation declaration identifies the public entry point or resource location and supported contract/schema version, applicability, ownership, required context and behaviour on failure or when unavailable as applicable. Do not copy private implementation, schemas or secret values into the host inventory.

| Contribution | Composition responsibility |
|---|---|
| Services, libraries and ports | Resolve explicitly selected compatible providers; direct root exports remain independently consumable without a registry. |
| Configuration and infrastructure | Supply approved values, schema references and verified scoped resources; owners validate and apply their own settings and manage their stores. |
| Permissions and error definitions | Register declarations supplied by their responsible artefacts through the designated access-decision provider's interface; make error definitions available through their public exports. Registration grants no rights and does not introduce a central error authority. |
| Native resources | Discover and bind applicable resource declarations; the designated consumer validates and reconciles its runtime representation under [Information architecture](../architecture/information.md). Contribution alone creates no reverse dependency; declare actual required services. |
| Published data and derived discovery | Register approved source contracts, schema versions, access constraints and snapshot/change interfaces through the responsible consumer's public registration contract. Bind separately scoped read interfaces under [Persistence](../architecture/persistence.md#published-database-read-interfaces); no private-table grants or host-owned mappings. |
| Presentation and navigation | Mount enabled published components/routes and approved navigation descriptors under host placement and access policy. Reject collisions; resolve current permitted navigation without exposing protected routes or data. |
| Events and tasks | Register explicitly approved publisher/subscriber bindings and named handlers through the designated transport and scheduling contracts where enabled. Publishers retain their own outboxes; subscribers retain authority, effects and idempotency. No implicit subscription or scheduling authority. |
| Lifecycle | Use the owner's public composition, readiness, recovery and shutdown interfaces; do not invent lifecycle hooks for stateless packages. |

The host may select a unique compatible provider automatically only within its explicit approved selection and policy; ambiguity requires an explicit choice. Never infer trust, enablement, access or resource provisioning from package installation. Validate registrations before exposing affected functionality and use bounded, idempotent registration/recovery where retries are supported. Protected declarations and settings remain server-side or otherwise within approved access boundaries.

### Communication and dependency direction

Use direct typed calls; use approved published database read interfaces for justified efficient access, and HTTP where distribution is justified. Apply ADR-0022 and the Information architecture; do not introduce unnecessary network relays or duplicate provider implementations. Use the designated message transport for committed events from the originating artefact's outbox only where recoverable asynchronous delivery is justified. Composition sets bindings; it is not a runtime relay.

Information flow through resources, source events, subscriptions or host presentation assembly does not itself create reverse software dependencies. Declare actual required/optional contracts and extension edges under ADR-0016. Host ports do not conceal prerequisites or circular calls. Apply the [dependency assessment](../architecture/artefact-discovery.md#fac-10--conceptual-dependency-evidence-and-validation) at the applicable acceptance gate. Verify provider bindings, bootstrap, synchronous call chains and event feedback separately. Bound feedback with causation, deduplication and termination.

A source can contribute resources without calling the receiving artefact. Independently invoking public APIs through host composition does not create a mutual dependency between their providers. A diagnostic emission need not make the originating operation depend on diagnostic delivery unless its contract requires that outcome. If a selected feature requires another artefact's result, declare the dependency and validate the call chain. Do not introduce recursive diagnostic paths or host relays for reusable domain logic. Operations requiring an access decision, procedural completion or evidence receipt retain that dependency and fail closed when the required result cannot be established. Apply the [application composition model](../architecture/application-composition.md) for specific approved integration boundaries.

### Runtime interaction and failure isolation

Use the asynchronous, event-enabled modular monolith by default. Select the least costly interaction that satisfies the documented outcome and consistency requirement. Network distribution is not a prerequisite for concurrency, durable execution or independent ownership.

| Interaction | Required selection principle |
|---|---|
| Immediate authoritative decision or command | Direct typed call in process where co-located; await only required results and enforce authority and domain invariants. Use HTTP or other published protocols where distribution or external access is justified. |
| Composite read or user journey | Aggregate purpose-specific client requests server-side where beneficial; use bulk public queries, bounded batching and concurrent independent calls. Preserve per-source scope, limits, freshness, completeness and failure semantics. |
| Independent asynchronous work within a request | Use bounded concurrency with shared request deadlines, cancellation where supported and explicit dependency order. A Promise is not durable and does not imply parallel CPU execution. |
| Deferred reliable work | Durably accept work before acknowledging it where promised; use declared message transport or durable execution contracts when recovery is required. No untracked fire-and-forget effects. |
| Multi-stage business execution | Use owner-controlled transactions and, where justified, the designated workflow execution contract; preserve each owner's authoritative outcomes under Persistence. |

Only await immediate results that are necessary to establish the promised operation outcome. Distinguish required authority, policy, procedure and evidence from secondary diagnostic delivery, derived indexing, reporting and notification. Do not block primary operations on unrelated secondary work, nor defer a mandatory security, evidence or consistency condition. Define timeouts and bounded retry ownership, propagate deadlines where applicable, limit fan-out, prevent nested retry amplification, and isolate provider failures. Do not blindly repeat a command with an unknown outcome. Return explicit pending, partial, unavailable or unknown results where supported, never false success. Optional functionality may degrade only within its documented contract.

Application-specific aggregation belongs to the host; reusable domain or composition behaviour belongs to its responsible artefact. Do not introduce a generic runtime relay, mandatory query protocol, universal broker or microservice boundary. Avoid per-record network calls and unbounded Promise creation. Use independently available validated data where appropriate without weakening current security or actual dependency requirements. Measure full user journeys including client/server round trips, critical-path latency, concurrency, resource consumption and degraded behaviour against justified targets.

### Acceptance

Apply integrated application acceptance (G4) in the [four acceptance gates](../../CONTRIBUTING.md#four-acceptance-gates). Establish the independently accepted artefacts and applicable dependencies (G3), the target host scope, selected operating modes and exact accepted dependency revisions. Independent consumption is evidenced at G3; G4 verifies the actual composed host and its integration-specific requirements. Isolated candidate experiments may prepare integration evidence under the development protocol; final acceptance uses accepted upstream revisions. Record the actual host revision, resolved dependencies, applicable conditions, results, reasons requirements do not apply and owner acceptance in the owning host PR or designated acceptance record.

Demonstrate a representative multi-artefact host assembled from public declarations without per-artefact reusable host wiring. Demonstrate deterministic discovery and provider binding (including applicable published data and resource contributions), version incompatibility and ambiguity refusal, missing required/optional providers, lifecycle order and failure isolation, collision detection, contributions supplied by their responsible artefacts, authorised navigation, explicit subscriptions, and shutdown/recovery where applicable. Verify that selected artefacts retain their public contract and security semantics under automatic composition and compatible upgrades. Where policy-driven procedures are selected, demonstrate direct execution without an unnecessary procedure, policy-driven execution with verified completion, refusal of bypass, revocation or stale evidence, and independent reporting of procedural and domain outcomes. Demonstrate bounded aggregation and concurrency, required immediate decisions, durable deferred work where promised, partial outcomes, failure isolation and recovery; measure complete representative journeys. Measure actual composition-specific host wiring under ADR-0012. Do not claim operational readiness from a generated inventory, schema check or successful build alone.

Reuse existing compatible tooling and public metadata. New shared schema fields or a new reusable composition package require demonstrated need, compatibility review and separate approval; this standard neither creates a runtime registry nor mandates a new package.
