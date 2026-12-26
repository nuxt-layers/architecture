# Artefact definition

> **Summary:** Defines what every software artefact's design and descriptor must contain, how the design is organised, and how to establish whether it is complete.

The [common schema](../schemas/artefact.schema.json) uses JSON Schema Draft 2020-12 (schema version 1). See [schema guidance](../schemas/README.md). The conceptual profile applies here; implementation descriptors follow the applicable implementation profile and approved compatibility rules.

## Conceptual profile

Each approved software artefact has a descriptor (`artefact.json`). It records a stable lowercase, hyphen-separated identifier, the artefact type, responsibility classification, design document, intended public interfaces, required contracts, relationships, applicable decisions and unresolved relationships. The schema also supports ownership, implementation, deployment and presentation fields; specify the applicable design requirements even where a descriptor field is optional.

There are six types of software artefact: capability, composition, library, presentation, service and adapter (ADR-0019). The descriptor records the type in its `kind` field. The descriptor distinguishes five aspects of an artefact:

| Aspect | Meaning |
|---|---|
| Type (`kind`) | Whether it is a capability, composition, library, presentation, service or adapter. |
| Responsibility classification | The area of the platform in which its responsibility belongs. |
| Ownership | The nature of the information or state it owns, if any. |
| Implementation | How the software is built, for example as a TypeScript package or Nuxt Layer. |
| Deployment | How the software runs, for example within the host process or in a worker. |

Architecture and infrastructure specifications are not software artefacts and do not require an `artefact.json` file.

Identify which public interfaces an artefact needs to operate. The host may supply access to a required interface through a port (a documented interface through which a provider is supplied). Explain how each optional dependency affects operation when unavailable.

Exchanging information, specialising another artefact, assembling an application, publishing events, subscribing to events or contributing help, translations and presentation components does not by itself establish a package or runtime dependency. Declare every actual contract requirement and dependency, including those introduced by inheritance or composition. Do not disguise a dependency to avoid a cycle (ADR-0016).

Interface identifiers name the public interfaces an artefact is intended to provide. They do not identify implemented functions or package exports. Do not record development progress, release or operational status, or implementation verification evidence in conceptual descriptors.

The [generated index](architecture-index.json) helps developers and tools find artefacts, their designs, interfaces and relationships, including which artefacts depend on a given artefact. Check that artefact identifiers (including aliases) are unique across the inventory, interface identifiers are unique within their owning artefact, relationship targets and design paths exist, and referenced architectural decisions are accepted and applicable. An omitted dependency does not prove independence.

## Conceptual design specification

Every software artefact has one authoritative conceptual design document, alongside its `artefact.json`. Keep the existing `*-record.md` for its type as the complete specification. State all artefact-specific conceptual requirements in that document; do not split them into companion files. Interface detail belongs elsewhere, as [Design and contract](#design-and-contract) sets out. This format applies to all six artefact types (ADR-0019). Follow ADR-0004 for document placement and ADR-0010 for style.

Start with the artefact title and brief purpose. Keep the seven numbered coverage sections below, in order. Use proportionate subsections within each section and apply the [completeness criteria](#conceptual-design-completeness-criteria) to the whole design. State Not Applicable with a reason. Assess presentation, help and internationalisation separately, including optional features.

| Section | Required coverage |
|---|---|
| 1. Purpose and ownership | Purpose, owned responsibilities, explicit exclusions and responsible owners, encapsulation and trust boundaries. |
| 2. Functional design and lifecycle | Complete intended behaviour, business or technical rules, state transitions, data lifecycle, performance, capacity, concurrency, failure isolation, recovery and operational limits where applicable. |
| 3. Public interfaces | Public operations and the information they exchange: purpose, permissions, meaning of inputs and outcomes, certainty of results, failure conditions, events, queries, export and other public interactions where applicable. |
| 4. Roles, permissions and data protection | Applicable IAM responsibilities, authentication, authorisation, tenant and resource isolation, privacy, integrity, confidentiality, retention and regulatory constraints. |
| 5. Dependencies and composition | Required and optional public contracts, behaviour when dependencies are unavailable or fail, provider-neutral resources, configuration ownership and validation, applicable public composition contributions, initialisation, readiness, shutdown and host selection/binding requirements under the Composition Standard. |
| 6. Presentation, help and internationalisation | Applicable presentation and embedding, navigation, screen behaviour, permissions and accessibility. Independently define applicable native help and interface message resources, ownership and contribution under ADR-0011. State reasons a requirement does not apply separately for presentation, help and internationalisation. |
| 7. Acceptance criteria | Observable functional, architectural, contractual, security, operational and presentation outcomes, including independent consumption and applicable real-provider and host composition requirements. |

Identify applicable governing standards and accepted ADRs where they inform requirements. Preserve existing approved requirement identifiers and decision references. Use the governing hierarchy to resolve conflicts; do not silently discard requirements or change accepted decisions. Record genuine unresolved decisions explicitly.

<a id="design-and-contract"></a>

### Design and contract

The design says **what** the artefact does, **why**, **who owns it** and where it meets others. The root `CONTRACT.md` says **how to call it** ([ADR-0012 §6](decisions/ADR-0012-trivial-composition.md#6-a-self-contained-consumer-contract)).

| Subject | Conceptual design | Target and implemented contract |
|---|---|---|
| Purpose and boundaries | Purpose, ownership, exclusions, trust boundaries | One short statement of what a consumer gets |
| Behaviour | Rules, invariants, states, recovery, required limits and targets | Behaviour a caller observes, and enforced values |
| Operations | Names, purpose, permission, meaning of inputs and outcomes, certainty | Signatures and types |
| Information | Meaning, identity, owner, relationships, classification, lifecycle | Public fields, types, cardinality, constraints |
| Protocols | Which operations remote callers may use | Methods, paths, encodings, status mapping, versions |
| Failures | Conditions, what is certain, recovery and disclosure rules | Error codes, categories, retry, message keys |
| Configuration | What may be decided, by whom, within which bounds | Setting names, types and defaults |
| Presentation | Screens and embeddable views, journeys, states, accessibility | Components, properties, events, slots, routes |
| Help and internationalisation | Required coverage, audiences, initial languages | Topic identifiers and message keys |
| Dependencies | What is needed from which owner, and behaviour without it | Contract versions, imports, supplied ports, examples |

Keep permission identifiers in the design because they set authority. Private detail belongs in the owning implementation specification, as does interface detail for an artefact that publishes no consumer contract.

The contract must not add a responsibility, permission or dependency that the design lacks. It restates only what a consumer needs, and never the design's rationale or acceptance criteria.

### Detailed subject coverage

Use the following guidance within the seven sections where applicable. Keep requirements together where they are best understood; no separate document or navigation inventory is required.

| Subject | Responsibility | Applicable coverage | Section |
|---|---|---|---|
| Functional design | Intended functions, domain/technical rules and state transitions | Functional groups; each function's purpose, trigger, inputs, preconditions, behaviour, outcomes and invariants; lifecycle states/transitions, correction, cancellation, expiry; effects confirmed by the responsible artefact and behaviour on failure. | 2 |
| Data model | Meaning of information and requirements for its storage | Entities, values and messages: identity, relationships, ownership, provenance, classification, scope, integrity, lifecycle, retention and consistency; distinguish persistent, derived, transient and externally owned information. See model shape below. | 2, 3, 4, 5 |
| Public interfaces | Public operations independent of transport | Operations, meaning of inputs and outcomes, permissions, limits, validation rules and compatibility; applicable queries, commands, public resource and presentation entry points, events, outbox/relay, scheduled handlers, import/export and integration interfaces. | 3 |
| External protocols | Which operations remote callers may use | Operations exposed to remote callers and those deliberately headless or server-only; authentication, authorisation and invariants enforced on every invocation path; idempotency and compatibility requirements. | 3 |
| Failures | Failure conditions of the originating artefact | Condition, meaning, result and its certainty, recovery, disclosure and diagnostic rules, and safe fallback; conformity with shared error normalisation without reimplementing it. | 3 |
| Security | Artefact-specific authority, access, privacy and protection requirements | Trust boundaries, roles/permission catalogue, identity/assurance inputs, scope, enforcement, delegation/revocation, data protection, legal/retention/hold constraints, evidence and threat controls; reference data model and provider contracts. | 4 |
| Composition | Required/optional contracts, resource bindings and public composition contributions | Dependency direction, contract IDs and required/optional scope, provider responsibilities, behaviour when unavailable or failing, host-supplied context/resources, declarative discovery and registration, composition entry points and lifecycle coordination; no private access or artificial reverse dependencies. | 5 |
| Configuration | What the artefact lets others decide | Choices, scope, bounds, authority, sensitivity, activation, migration and failure behaviour. No secret values or environment-specific connection settings. | 5 |
| Operational requirements | Non-functional requirements and runtime operation | Performance, capacity, resource and workload limits, scaling, availability/degradation, readiness, startup/recovery/shutdown, failure isolation, concurrency, maintenance, recovery targets and observability. Refer to the functional design, storage requirements and composition rules. | 2, 5 |
| Presentation | User-facing behaviour and reusable presentation | Screen and embeddable view inventory; per-view purpose, content, states, controls, interaction, operations and permissions; navigation, accessibility, theme and responsive rendering. | 6 |
| Help | Native help requirements | Audience and visibility; coverage of screens, actions, failures and workflows; language variants; content safety and compatibility. Source owns content; consume the designated resolution/presentation contract where applicable under ADR-0011. Not help articles. | 6 |
| Internationalisation | Interface message requirements owned by the artefact | Coverage, parameter safety, initial locale and variants, formatting, fallback, overrides, accessible wording and direction. Not translation catalogues. | 6 |
| Acceptance criteria | Artefact-specific acceptance conditions for G2–G4 | Observable outcome, applicable gate, referenced requirement(s), acceptance condition and applicable type of evidence; independent consumption, integration, real providers and negative paths as required. No execution results, test scripts or review history. | 7 |

Preserve stable requirement, model, operation, permission, error, screen, help-context and message identifiers. State each requirement once and update affected references when headings move.

### Conceptual data model and schema

The common descriptor schema (`schemas/artefact.schema.json`) validates `artefact.json`. It does not define the artefact's own data. A conceptual data model describes what information means, not how it is physically stored. Every artefact processing structured information, including stateless libraries, specifies the relevant models. Use proportionate subsections for complex models, even without persistent storage. Identify public inputs and results, stored records, derived views, events and external references where applicable. Explain who owns them and who may access them. A typed value or input does not imply persistent storage.

For each model define identity, purpose, owner/source, lifecycle and visibility. Name a field only where its meaning, authority, sensitivity or an invariant depends on it.

Define where identifiers must be unique, how many related records are permitted, whether relationships are optional, rules that must always hold, the meaning of states, times and versions, and how reference integrity is maintained. Specify applicable correction, retention, restriction, erasure and preservation.

For stateful artefacts, define atomicity, consistency, idempotency, concurrency, migration compatibility, outbox/data ownership and recovery. Refer to security for disclosure and authority, and operational requirements for recovery and performance targets. Use the tables below; add diagrams only when useful.

Actual SQL/DDL, indexes, schema migrations, ORM definitions, runtime validation schemas, OpenAPI definitions and implemented types remain in the owning implementation repository. Conceptual model shapes may identify required logical entities, keys, relationships and integrity rules without prescribing private tables or storage technology unnecessarily. The data owner remains responsible for schema, migrations, transactions and storage under ADR-0002, ADR-0006 and [Persistence](architecture/persistence.md); no private cross-owner joins, shared business schemas or private-store contracts are implied. Approved read-only public data interfaces follow ADR-0022 and [Persistence](architecture/persistence.md#published-database-read-interfaces). The root `CONTRACT.md` remains independently sufficient for consumers; the conceptual specification does not replace it.

### Specification review and change control

For G1, retrieve the complete design record and descriptor at the same accepted or candidate revision. Retrieve governing requirements and available implementation and consumer evidence. Use CDC-01–38 to develop and enhance the specification, then assess the complete candidate, including references, ownership, dependency failure and effects on related specifications. Resolve deficiencies directly in the canonical record and reassess affected criteria before delivery. Apply independent judgement within the authorised scope; submit material changes of approved intent for owner acceptance under ADR-0021. An assessment is evidence of the work, not a substitute for it. Apply the [conceptual dependency assessment](architecture/artefact-discovery.md#fac-10--conceptual-dependency-evidence-and-validation) to each supported operating mode. Record the assessment in the PR.

For a focused change, establish the complete design and assess impact on affected subjects and their actual dependencies. Reuse valid evidence under the four acceptance gates. G1 still requires accounting for every criterion.

Apply the format to new specifications and each substantive design review. Establish the design and implementation baseline. Keep cohesive subjects within the record, preserve approved requirements, exclusions, unresolved matters and acceptance conditions, and update affected references. Distinguish relocation from intentional design changes in the PR evidence.

Keep canonical record and descriptor paths stable. Update the descriptor and generated index when the recorded facts or generated content change. Submit the coherent specification in one architecture PR for G1 acceptance. Format changes alone do not require runtime or common schema changes.

### Conceptual design completeness criteria

Apply ADR-0022 and the [Information](architecture/information.md) and [Persistence](architecture/persistence.md) architectural models as applicable, including shared discovery and derived retrieval under Information. Verify common information contracts, efficient authorised contributions and legitimate prerequisites; no additional acceptance criteria are created.

The criteria below define the mandatory conditions for approval of the conceptual design (G1 in the [four acceptance gates](../CONTRIBUTING.md#four-acceptance-gates)). Apply them to the complete specification for every artefact type and intended operating mode. Use the seven-section format; the criteria do not require extra headings or repeated text. Applicability follows the intended purpose, authorised scope, practical needs of consumers and governing requirements, not the current implementation or artefact type. Neither the criteria nor the existing implementation limit justified functional enhancement within that scope. The design must be useful in realistic operation, not merely contain a description of each subject.

| ID | Criterion | Required design coverage | Section |
|---|---|---|---|
| CDC-01 | Purpose and objectives | Problem, value, users/consumers, intended outcomes and scope. Identify representative consumer, user, administrative and operational outcomes where applicable, and the useful scope of each supported mode. | 1 |
| CDC-02 | Ownership and exclusions | Owned responsibilities and information, explicit exclusions and responsible owners. Account for the complete set of responsibilities needed to achieve those outcomes, including their boundaries with the host and other owners. | 1 |
| CDC-03 | Architectural encapsulation | High cohesion, domain constraints, loose coupling and private/public boundaries; preserve human-approved conceptual responsibility independently of package, runtime or deployment choices. Assign each operation and authoritative fact to exactly one responsible artefact; distinguish owner operations from composition, transport, presentation and host orchestration. No duplicated provider behaviour, arbitrary proxy/relay, artificial independence, private cross-artefact access or host-owned reusable artefact logic. Reconcile ownership in public interfaces, source operations and user journeys; any cross-owner coordination must have an explicitly justified owner. | 1, 3, 5 |
| CDC-04 | Functional completeness | Each required function: what it does, why it exists, how it operates, business/technical invariants and supported modes. Establish the complete set of capabilities needed for practical use within scope, including justified enhancements, supported variations, triggers, rules, preconditions, normal and exceptional behaviour, observable effects and completion conditions. Every externally usable required function must be reachable through an appropriate documented public interface, directly or through an identified source-owned interface; internal-only functions must be clearly distinguished. Establish coverage against representative end-to-end use cases rather than the existing feature inventory alone. | 2, 3 |
| CDC-05 | Functional and data lifecycle | Applicable state transitions, preconditions, ownership, commitment, cancellation, correction, expiry and disposal; qualify pending or uncertain outcomes. Define authorised actions in each state and the handling of interrupted, repeated, conflicting and incomplete operations. | 2 |
| CDC-06 | Information model and provenance | Inputs, outputs, canonical meaning, identity, source, scope, version, trust, timestamps, applicable time/identifier contract use and lineage where relevant. Define every applicable model so that its meaning, ownership, relationships, invariants and sensitive information classification cannot be read two ways. | 2, 3 |
| CDC-07 | Persistence and data management | Justified owned schemas/stores, transaction boundaries, migrations, concurrency, retention, erasure, backup/restoration and reconciliation; distinguish authoritative, stateless and derived data and applicable published data interfaces. Define logical schema identity/naming and required storage characteristics where applicable; specify integrity and recovery guarantees without requiring private physical storage details. | 2, 4, 5 |
| CDC-08 | Public typed interfaces | Complete intended functions, commands, queries, data/resource contracts and public presentation entry points; inputs, outputs, validation, permissions, outcomes, limits and compatibility; identify applicable canonical public definitions and semantic conformance. Specify each intended operation with sufficient semantic precision to derive its contract signature without a new behavioural decision, including all kinds of result, side effects, state changes and synchronous/asynchronous behaviour. Map every externally usable functional requirement to an explicitly identified public typed operation, data/resource contract, event or presentation entry point (owned here or by the named responsible provider); identify justified internal-only behaviour. Conversely, account for every declared public operation with an owned purpose and functional requirement. A public surface must be independently consumable; do not invent an HTTP endpoint for pure or server-only operations. | 2, 3 |
| CDC-09 | External protocols and invocation paths | State which operations remote callers may use and which are deliberately headless, pure, internal-to-host or server-only. No artificial transport for direct-use libraries or duplicated business operation. Every invocation path, direct or remote, enforces the same authoritative invariants, permissions, procedures and outcome guarantees; UI or gateway checks alone never suffice. | 3 |
| CDC-10 | Events, messaging and asynchronous work | Applicable events and outbox owned by the originating artefact, subscriptions, schema/version, durable work acceptance, transport versus domain outcomes, deduplication, retries, uncertainty and task/schedule boundaries. Define triggers, schedules, recurrence, cancellation, missed/overlapping execution and completion/failure handling for supported asynchronous activities. | 2, 3, 5 |
| CDC-11 | Data exchange and portability | Applicable import/export, integration, external authority, mappings, receipts stating what was accepted, rejected or remains uncertain, reconciliation and version-compatible data portability. Define supported formats, validation and outcomes for each exchange; define behaviour when an external system is unavailable or supplies inconsistent information. | 3 |
| CDC-12 | Failure conditions | Foreseeable domain, validation, authority, dependency and operational failures, including unknown failures and safe fallback: meaning, result and its certainty, retry and disclosure rules. Consume the designated error-normalisation contract where applicable without recursion or duplicating the meaning of errors. | 3 |
| CDC-13 | Identity, authentication and assurance | Trusted caller/service identity, principal standing, tenant context, session/assurance requirements and failure behaviour; identify caller-owned trust boundaries. | 4 |
| CDC-14 | Authorisation and isolation | Declare the complete artefact-owned permission vocabulary in the governing Authorisation contract's required syntax, with resource scope, effect/risk and enforcement responsibility. Map every protected operation and GUI action to its exact declared permission(s), qualified source-owner permission(s), authentication/assurance and any additional mandatory gates. Conversely, map each declared permission to the operations/surfaces it actually protects or justify a reserved non-operational declaration. Specify roles/grants ownership, server-side decisions, delegation, revocation, tenant isolation, denial and dependency failure; no undeclared, orphaned, implicit or UI-only authority, or direct-access bypass. Do not duplicate permissions owned by a consumed artefact. | 3, 4, 6 |
| CDC-15 | Security and integrity | Threat/trust boundaries, input and output safety, secrets, cryptographic protection, abuse resistance, applicable assurance, supply-chain and secure development requirements and fail-safe behaviour. | 4 |
| CDC-16 | Privacy and legal constraints | Data minimisation, purpose, disclosure, storage/retention, applicable rights and holds, legal/policy authority and explicit results of privacy and legal actions; no invented legal conclusions. | 4 |
| CDC-17 | Accountable evidence and diagnostics | Applicable accountable evidence, technical diagnostics, metrics and traces under the Security Standard; source ownership, safe payloads, distinct receipts, mandatory evidence gates and non-recursive failure handling. Define source event/code vocabularies, triggers, severity or classification as applicable, required contextual fields and correlation, schema conformity, disclosure/access and behaviour when evidence or diagnostic services fail. Distinguish audit obligations from logging. | 2, 4, 5 |
| CDC-18 | Policy, commercial and approval controls | Applicable policy authority and lifecycle, supported policy definitions and facts, evaluation and provenance, entitlements, limits, procedural conditions and verified completion, governance, execution and outcomes with their certainty stated. Apply ADR-0018 and Capability Standard §9; no implicit access, misplaced procedural state or duplicated authority. | 4, 5 |
| CDC-19 | Dependencies and integration | For every required or optional dependency identify the responsible provider, exact public interface(s) consumed, functional requirement/operation/feature requiring it, supported mode, contract compatibility, direction, and behaviour when missing, incompatible or failing. Conversely, reconcile every referenced provider interface, source-owned operation and necessary external authority with the declared dependency or explicitly explain why the relationship is only a contribution, navigation destination or information exchange, not a runtime dependency. Justify optionality and demonstrate that selected consumer journeys are feasible without hidden responsibilities, invented providers, duplicated logic, prohibited cycles or unsafe fallback. | 2, 3, 5 |
| CDC-20 | Infrastructure and deployment | Applicable scoped resource types, constraints, supported deployment/operating modes and provider neutrality; no unverified provisioning or readiness claims. | 5 |
| CDC-21 | Configuration and settings | What may be configured, bounds, scope, inheritance and precedence, responsible authority, validation, activation, compatibility, safe changes and behaviour on missing, invalid or unavailable settings; establish authorised management operations where needed. | 5 |
| CDC-22 | Composition and discovery | Public contribution/entry-point requirements, selected host binding and automatic registration where applicable; independent consumption and applicable composition budget. | 5 |
| CDC-23 | Initialisation and shutdown | Applicable startup, migrations, readiness, safe recovery, orderly stopping and resource release; no artificial lifecycle for pure functions. | 2, 5 |
| CDC-24 | Framework independence | Core responsibility, appropriate implementation/deployment boundary and separable optional framework/presentation integration; no needless framework requirement or inference of database/service independence. | 1, 5, 6 |
| CDC-25 | Performance and capacity | Applicable latency, throughput, bounded inputs/work and concurrency, blocking dependencies, aggregation/batching, resource budgets, contention, capacity and measurable end-to-end acceptance targets proportionate to the purpose. Define representative workloads, measurable targets and safe behaviour at limits; do not leave material operating limits or acceptance targets to implementation. | 2, 7 |
| CDC-26 | Reliability and recovery | Failure isolation, availability/degradation, retry/reconciliation, idempotency, concurrency, multi-owner reservations/partial outcomes/compensation, coordinated recovery and truthful uncertainty as applicable. Cover foreseeable partial failure, interruption, inconsistent state, dependency outage and recovery, including the guarantees and limits consumers can rely on. | 2, 5 |
| CDC-27 | Scalability and compatibility | Applicable scaling, workload isolation, contract and package versioning, compatible composition baselines, supported upgrades, mixed-version behaviour and migration/recovery without unplanned consumer breakage. | 2, 3, 5 |
| CDC-28 | GUI and embedding | Every applicable screen/workspace, purpose, information, controls, interactions, states, public operations, permissions and independently consumable views; core separation and host placement. Every actionable GUI control, including contextual actions, forms, navigation causing protected disclosure, exports, approvals and retries, must map to an identified authorised public operation (or explicitly named owner-provided component/route invoking its operation), with applicable permissions, validation, lifecycle, outcomes and error handling. Conversely, identify the GUI journey for each operation intended to be user-facing, or justify its headless/administrative-only status. Define mandatory and optional presentation and complete user/administrative journeys, including accessible feedback, loading/empty states and unavailable/failed actions; hidden controls never replace server enforcement. | 3, 4, 6 |
| CDC-29 | Navigation and interaction | Applicable navigation, global/local access points, context and focus, state cleanup, error/recovery flows and responsive task completion. | 6 |
| CDC-30 | Accessibility and presentation | Applicable Presentation Standard and designated reusable presentation and theme contracts, safe content rendering, WCAG, keyboard/touch/assistive technology, adaptive layout and visual acceptance. | 6 |
| CDC-31 | Native help resources | Applicable help coverage supplied by the responsible artefact, language variants, visibility, version compatibility and public resource contribution; apply the designated resource and discovery contracts under ADR-0011 and ADR-0022. Cover applicable operational and administrative guidance, contextual assistance and access constraints; define consumer/developer documentation requirements even where native help is not applicable. | 6 |
| CDC-32 | Internationalisation resources | Applicable message coverage, parameter safety, translations, locale/fallback, formatting, direction and accessible wording; no hard-coded user-facing interface text. Define the boundary between interface messages and content translation; specify applicable locale selection, regional formats, content ownership and translation behaviour. | 6 |
| CDC-33 | Compliance with governing requirements | Identify and apply relevant ADRs, standards, external references and accepted owner decisions; identify contradictions or necessary deviations explicitly. Resolve applicable domain-specific regulatory, interoperability and accessibility requirements and identify evidence or authority needed for unresolved conflicts. | All |
| CDC-34 | Acceptance criteria | Observable functional, security, architectural, contractual, performance, failure and presentation outcomes for all applicable requirements; independent consumer and real-provider acceptance where required. Cover each required capability and supported operating mode, representative complete consumer and user journeys, boundary conditions and negative paths, with measurable conditions, requirement references and the applicable later gate. Explicitly require later-gate verification of functional requirement ↔ public interface, protected operation/route/control ↔ permission, GUI action ↔ authorised operation, operation ↔ responsible owner and dependency ↔ consumed contract/justified function, including negative direct-invocation and isolation cases. Ensure the criteria demonstrate useful outcomes, not only existence of interfaces or documents. | 7 |
| CDC-35 | Descriptor and architecture index | Canonical design and `artefact.json` agree; validate references, declared interfaces/dependencies and governing ADRs; check the generated index against the descriptor. | Review |
| CDC-36 | Unresolved decisions and relationships | State material unresolved scope, decisions, interfaces and relationships, authority needed and consequences; explicitly state none where none remain. No material functional, contractual, operational or ownership decision needed for the agreed implementation scope may remain open; distinguish owner approval of a fully specified candidate and later technical choices from missing conceptual requirements. | Review |
| CDC-37 | Comparison of existing design and implementation | Retrieve current canonical design, actual implementation and public contract, relevant consumer integrations and applicable governing requirements. Preserve valid improvements and identify omissions, nonconformance and functionality implemented outside its responsible artefact; distinguish absent implementation from missing evidence. Use the comparison to incorporate justified improvements and resolve deficiencies within scope; neither existing code nor absent implementation determines the extent of required functionality. | Review |
| CDC-38 | Discovery, derived views and reporting | Applicable search, indexing, caching, aggregation, read models, reports, notifications and derived information; apply common source contribution and published read contracts where relevant. Define ownership, provenance, freshness, coverage, access, invalidation and behaviour when unavailable. Distinguish authoritative queries from reusable discovery under ADR-0022. Define applicable source contributions, measures, dimensions, filtering, aggregation, authorised report/query access, export and cache validity; establish freshness and invalidation guarantees. | 2, 3, 5 |

### Mandatory bidirectional traceability and reconciliation

G1 acceptance requires a coherent, reviewable chain across the existing seven sections, not a new document or duplicated matrix in every specification. Reconcile the complete applicable inventories in both directions: **functional requirements ↔ owned or consumed public interfaces; protected operations ↔ declared permissions and resource/assurance conditions; actionable GUI controls and journeys ↔ authorised operations (including delegated owner components); operations and authoritative information ↔ responsible artefacts; dependencies ↔ specifically consumed public contracts and justified functions**. Include non-HTTP protocols, headless interfaces, public data/resources, commands, queries, imports/exports, lifecycle actions and optional operating modes where applicable. Distinguish internally invoked functions, pure operations, server-only functions and source-owned journeys; do not manufacture routes, permissions or dependencies just to fill a mapping.

The canonical specification must make these relationships unambiguous through operation names and cross-references in the existing functional, interface, permission, GUI and dependency catalogues. A consolidated mapping table is optional when existing tables provide complete traceability. Name the responsible owner and consumed interface wherever functionality is delegated; a navigation link, resource contribution or composition relationship is not necessarily a runtime dependency. Preserve mandatory checks on the authoritative operation so a direct HTTP or typed call cannot bypass authorisation, invariants, policy, approval or required evidence. Verify that no required item is omitted, no declared item lacks purpose or ownership, no permission has an unexplained orphaned use, and no source-owned behaviour has been replicated by a consumer or host.

In the G1 PR, summarise reconciliation evidence and discrepancies under the affected CDC-03/04/08/09/14/19/28/34 dispositions. Identify any Not Applicable interfaces with reasons; a missing feature cannot be labelled Not Applicable because its implementation or provider is unfinished. **Any unexplained mismatch, missing mapping, unresolved ownership boundary or unjustified dependency makes the relevant criterion Incomplete and prevents G1 acceptance**. Correct the canonical design and descriptor where necessary; do not waive the discrepancy through a favourable summary or create an additional progress register. Apply the same rule proportionately when reviewing an already approved design; material changes of approved responsibility still require owner acceptance.

**Applicability and completion.** Record one of the following assessment results for each criterion:

| Assessment result | Meaning |
|---|---|
| Complete | Applicable requirements are fully, precisely and consistently specified, with a sufficient basis for implementation and observable acceptance. A heading, intention, partial definition or unsupported assumption is not sufficient. |
| Not Applicable | The feature or responsibility genuinely does not apply, with an explicit reason. |
| Incomplete | A requirement, decision, relationship or necessary design evidence is deficient or unresolved; correct it within authorised scope before reassessment. |

Supported optional features require both enabled and absent modes; they are not automatically inapplicable. Assess GUI, help, internationalisation, HTTP, persistence and lifecycle separately. For a partly applicable criterion, explain inapplicable aspects and cover the rest. A stateless library may have no persistence, HTTP or screens, yet still require typed results, safe failures, bounded work and message references. Missing implementation does not make a requirement inapplicable.

Record **Not Applicable — reason** in the relevant section of the canonical record. Group related IDs with a common reason where useful. In the PR use `Criterion ID | Disposition | Specification section or reason`. Account for all 38 IDs, with no blank results. Do not copy criteria or review history into individual specifications.

For CDC-35, cite the matching descriptor and index, or explain why no change is necessary. For CDC-36, record unresolved matters and how they are handled. For CDC-37, identify the revisions reviewed and explain how design and implementation differences were addressed, or establish that no implementation exists.

Purpose, ownership, encapsulation, functional completeness, public contracts, compliance with governing requirements, acceptance criteria, descriptor/index, unresolved-item assessment and comparison with the current design and implementation always apply. Omission or an unapproved material gap cannot pass.

Before submitting for G1 acceptance, establish implementation readiness from the complete specification and its governing requirements. An independent implementation agent must be able to derive the target contract and then build a functionally complete, independently consumable, practically useful artefact for the agreed scope without discovering missing functionality, choosing material domain behaviour or seeking routine conceptual clarification. Choosing signatures, names and encodings for the contract is not a conceptual clarification. Trace representative end-to-end scenarios through the specified rules, information, operations, dependencies, authority, user interaction where applicable, outcomes and failure handling; resolve any material gaps. This is a documentary assessment, not execution of software or an assertion of operational conformance.

G1 is complete only when every criterion is Complete or justified Not Applicable, the implementation-readiness condition is satisfied, the governing requirements and valid existing functionality agree, descriptor and index match, and no material unresolved decision blocks the agreed implementation scope. Owner approval is necessary. Distinguish separately authorised deferred scope from missing required functionality; mandatory requirements cannot be waived by deferral. A fully specified design may have implementation work or provider delivery outstanding; state such prerequisites accurately and do not claim availability, integration or later-gate acceptance. A missing or incompatible required contract that prevents establishing a feasible conceptual boundary remains a G1 blocker.

Section 7 states artefact-specific conditions for G2 implementation completion, G3 independent artefact acceptance and applicable G4 integrated application acceptance. Identify the gate for each condition. G1 assesses sufficiency of those conditions, not executed tests, actual functionality, operational readiness or release approval. The development protocol owns gate progression and evidence.

<a id="target-contract-acceptance"></a>

### Target contract acceptance

For an independently consumable artefact, derive the initial target `CONTRACT.md` from the G1-accepted conceptual design before implementation. Routine contract derivation within the explicitly authorised design and scope may proceed with code, tests and mock data in one coherent Phase 1 assignment. The project owner accepts the target contract before G2 completion; this does not require a separate pre-implementation approval interaction for routine details. Material changes to public behaviour, compatibility, responsibilities, dependencies or design require owner resolution before the implementation relies on them. A previously accepted contract remains authoritative unless an approved change supersedes it. Apply the [development protocol](../CONTRIBUTING.md#four-acceptance-gates). Check that:

1. every public operation in the design has a signature, and every signature traces to a design operation;
2. every remotely usable operation has its method and path or protocol mapping, and no other route exists;
3. every failure condition maps to a code, and every setting, component and dependency traces to the design;
4. the contract meets [ADR-0012 §6](decisions/ADR-0012-trivial-composition.md#6-a-self-contained-consumer-contract) and the [split above](#design-and-contract).

A gap in intended behaviour or ownership is corrected in the design, not settled in the contract.

<a id="mandatory-descriptor-reconciliation"></a>

### Keeping the descriptor consistent with the design

The design and `artefact.json` must agree. In the same PR check the identifier, type, responsibility classification, ownership, design path and intended interfaces (including help and internationalisation). Check required and optional contracts, behaviour when dependencies are unavailable, relationships, governing decisions, unresolved relationships, implementation, deployment and applicability of presentation.

Preserve compatible discovery identifiers. Do not add artificial interfaces, resources or dependencies. If the descriptor does not need to change, explain the evidence in the PR.

Validate the descriptor against the adopted conceptual schema and check consistency with the governing catalogue, including referenced accepted ADRs and interface owners. Regenerate the architecture index when its generated contents change. Apply the separate schema, index and Markdown checks described in [schema guidance](../schemas/README.md). Submit the design, applicable descriptor and derived index changes together for owner approval. Keep review evidence in the pull request, not in the conceptual descriptor. This is a conceptual completion condition, not implementation or operational acceptance.

### Standard tables

Use the following column headings where the corresponding information applies. Introduce supporting types and shared rules once and refer to them from the tables.

**Responsibility boundaries**

| Responsibility outside the artefact | Owner |
|---|---|
| Excluded responsibility | Responsible artefact or host |

**Conceptual data models**

For each model, identify its role, ownership, provenance and visibility in a heading or introductory paragraph.

| Model | Meaning and identity | Owner | Invariants, classification and lifecycle |
|---|---|---|---|
| Model name | What it represents and how it is identified | Responsible artefact or host | Rules that must always hold, sensitivity and disposal |

| Relationship | Target model / owner | Cardinality | Integrity and lifecycle rule |
|---|---|---|---|
| Named reference | Model or external authority | Multiplicity and optionality | Reference validation, consistency and correction/deletion behaviour |

For stateful models additionally specify relevant lifecycle transitions and cross-record invariants; do not create empty entity or relationship tables for value-only libraries.

**Functional design**

| Function / state transition | Trigger and preconditions | Behaviour and invariants | Result and certainty |
|---|---|---|---|
| Stable function or transition | Required inputs and current state | Owned rules and effects | Result or failure |

Use a coherent prose description instead of a table where rules are clearer in prose.

**Public operations**

| Operation | Permission | Input → Output |
|---|---|---|
| Intended operation | Permission reference or Not Applicable | Meaning of inputs and result, with its certainty stated |

For pure in-process functions without artefact-owned permissions, use `Operation | Input → Output`. Caller-owned trust and disclosure constraints remain explicit.

**Failure conditions**

| Condition | Meaning | Outcome and recovery | Disclosure |
|---|---|---|---|
| Foreseeable failure | What has and has not happened | Result, its certainty and whether to retry | What may be revealed and to whom |

Include source-specific validation behaviour and fallback outside the table where shared. Never infer business outcome from a transport status or code alone.

**Security and composition**

| Permission | Purpose / action | Resource and scope | Authority / constraints |
|---|---|---|---|
| Stable permission identifier | Meaning and effect | Permitted resource and tenant scope | Required assurance, approval or other rule |

| Dependency or contribution | Public contract / resource | Required or optional / applicability | Inputs, outputs and behaviour when unavailable or failing |
|---|---|---|---|
| Owner and direction | Interface or declaration reference | Operating mode and condition | Trust, binding and behaviour and its limitations |

Distinguish data contributions from actual contract requirements; identify scoped infrastructure resources separately from software dependencies.

**Configuration and operational requirements**

| Choice | Bounds and scope | Authority | Activation and failure |
|---|---|---|---|
| What may be configured | Permitted range, sensitivity, applicability | Who decides it | When it takes effect and what happens if invalid |

| Operational concern | Requirement / limit | Failure and recovery behaviour |
|---|---|---|
| Capacity, latency, readiness or other applicable concern | Observable bound or target with its conditions stated | Safe degradation, refusal or recovery |

Define shared lifecycle and non-functional conditions once; refer to them in the affected functions.

Include all intended public operations; do not imply HTTP support or IAM grants where they are not required. Describe scope, validation, expected results and behaviour on failure alongside the table. Conceptual names do not establish implemented exports or signatures.

**GUI screen definitions**

| Aspect | Requirement |
|---|---|
| Purpose | User task and intended outcome |
| Presentation | Information, controls and states, including uncertainty |
| Interaction and behaviour | Workflows, navigation, validation and failure behaviour |
| Public operations | Intended public interfaces used by the screen |
| Permissions | Required access for the screen, fields and actions |
| Help resources | Required assistance and applicable access constraints |
| Internationalisation resources | Required message coverage |

Identify each applicable screen or embeddable view and where a host may place it. Define applicable native help and interface messages even when no GUI is supplied. Apply the Presentation Standard, ADR-0011 and the root resource directory requirements in [Capability Standard §3](standards/capability-standard.md#3-repository-and-documentation). The artefact owns its native help and interface messages; apply ADR-0011 and ADR-0022 for the designated resource and discovery responsibilities. Keep common workspace requirements in one place.

**Help and internationalisation**

| Subject | Audience and access | Required coverage | Locale constraints |
|---|---|---|---|
| Screen, action, failure or workflow | Intended user and authorised visibility | Help and messages needed | Applicable languages, formatting and safety rules |

Identifiers, message keys and catalogues belong to the contract and the source implementation.

**Acceptance criteria**

| Gate | Outcome / requirement reference | Acceptance condition |
|---|---|---|
| G2, G3 or G4 | Required outcome and reference | Observable condition demonstrating compliance |

Group conditions by gate where clearer. Inline `Outcome | Acceptance condition` tables are valid where the heading or text identifies the applicable gate.

Define conditions rather than test scripts or execution results. Require independent consumption from the owner's root CONTRACT.md, applicable composition limits and real operational providers where required by governing standards. Use proportionate evidence and retain execution results in the designated implementation or acceptance repository.

### Readability and completeness

- Apply [ADR-0010](decisions/ADR-0010-documentation-style.md): use plain British English, precise domain terms, short coherent sections and tables where useful. State each current requirement once; keep rationale and review history in Git and pull requests.
- Make ownership and encapsulation explicit: distinguish the artefact's own behaviour from host policy, supplied resources and other artefacts' responsibilities. Specify required behaviour and constraints without imposing private implementation detail.
- Cover all applicable approved requirements and compare the design with relevant existing functionality during design review. Preserve valid functionality; identify conflicts or unauthorised behaviour for explicit resolution rather than legitimising them by copying code. Implementation may fall short of the approved design, but no gap may be concealed.
- Keep conceptual design, implemented public contracts, detailed technical specifications and verification evidence distinct. Do not copy live contracts or claim implemented behaviour. Maintain consistency with the conceptual descriptor and governing decisions.
- Apply the specification review and change control above; no descriptor schema or implementation migration is required solely by the format.

## Adopting the design and contract split

New designs follow [Design and contract](#design-and-contract). An existing design adopts it at its next substantive review; until then its interface detail stays authoritative. Move detail only when the target contract that carries it is accepted, so no approved requirement is lost.

## Implementation profiles

To support automatic assembly, applicable implementations publish versioned declarations of their actual public contracts, dependencies, entry points, lifecycle and enabled contributions (ADR-0012 §2b and the [Composition Standard](standards/composition-standard.md)). Record the version, public export or resource location, applicable feature or operating mode, required context and behaviour when unavailable. Reuse existing implementation descriptors, capability manifests, package exports, infrastructure requirements and the common resource contribution declaration where possible. Document and version additional public declarations. Changes to common schemas and migration of existing manifests require separate approval. Conceptual descriptors do not contain implemented exports, runtime settings, secrets or deployment state. Direct-use stateless libraries need no artificial registration or lifecycle.

Implementation descriptors describe actual public contracts, versions, provider requirements and separate Nuxt inheritance dependencies. Independently consumable artefacts publish root `CONTRACT.md`. Package metadata defines installation dependencies. Check compatible versions, known required dependencies, behaviour when optional dependencies are unavailable, repository and contract existence, and the combined dependency graph for cycles. Schema validation alone does not prove actual runtime behaviour.

Infrastructure-dependent implementation artefacts publish a separate root `infrastructure-requirements.json` conforming to the [resource requirements schema](../schemas/infrastructure-requirements.schema.json), in addition to their existing metadata and public contract. This declares required/optional resource types, port identifiers, compatibility and failure behaviour without adding infrastructure nodes to the artefact graph or changing existing descriptor profiles. Conceptual designs identify required meaning of the data independently of providers; implementation declarations establish the actual supported resource contract. Apply ADR-0012 DEP-01–08. Validate requirements against the selected host environment and real readiness evidence; a descriptor is not a provisioning request or acceptance result.

Existing `capability.json` manifests and published compatibility identifiers remain supported until a separately approved migration and independent consumer verification. The owning descriptors identify current aliases. Governing architecture and infrastructure documents are retrieved separately from the software artefact index. Discovery never grants access, installs components or proves readiness. Defined, available, installed, configured, operational, enabled and authorised are distinct observations; evidence stays with its owner.
