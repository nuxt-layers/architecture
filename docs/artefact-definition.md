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

Every software artefact has one authoritative design specification, alongside its `artefact.json`. The existing `*-record.md` for its type is the main document. It defines purpose, objectives, responsibilities, exclusions and the specification contents. Put related requirements there or in the standard companion documents below. This format applies to all six artefact types (ADR-0019). Follow ADR-0004 for document placement and ADR-0010 for style.

Start with the artefact title and brief purpose. Keep the seven numbered coverage sections below, in order. Put requirements directly in each section or link to the relevant authoritative companion. Keep the actual purpose and ownership requirements in section 1 of the main record. Apply the [completeness criteria](#conceptual-design-completeness-criteria) across the set. State Not Applicable with a reason. Assess presentation, help and internationalisation separately, including optional features. Seven logical sections do not require seven files.

| Section | Required coverage |
|---|---|
| 1. Purpose and ownership | Purpose, owned responsibilities, explicit exclusions and responsible owners, encapsulation and trust boundaries. |
| 2. Functional design and lifecycle | Complete intended behaviour, business or technical rules, state transitions, data lifecycle, performance, capacity, concurrency, failure isolation, recovery and operational limits where applicable. |
| 3. Public interfaces | Intended typed operations, information models, validation, inputs, outputs, permissions, results and their certainty, transport mappings, stable error definitions and applicable shared error-normalisation integration, events, queries, export and other public interactions where applicable. |
| 4. Roles, permissions and data protection | Applicable IAM responsibilities, authentication, authorisation, tenant and resource isolation, privacy, integrity, confidentiality, retention and regulatory constraints. |
| 5. Dependencies and composition | Required and optional public contracts, behaviour when dependencies are unavailable or fail, provider-neutral resources, configuration ownership and validation, applicable public composition contributions, initialisation, readiness, shutdown and host selection/binding requirements under the Composition Standard. |
| 6. Presentation, help and internationalisation | Applicable presentation and embedding, navigation, routes, screen behaviour, permissions and accessibility. Independently define applicable native help and interface message resources, ownership and contribution under ADR-0011. State reasons a requirement does not apply separately for presentation, help and internationalisation. |
| 7. Acceptance criteria | Observable functional, architectural, contractual, security, operational and presentation outcomes, including independent consumption and applicable real-provider and host composition requirements. |

Identify applicable governing standards and accepted ADRs where they inform requirements. Preserve existing approved requirement identifiers and decision references. Use the governing hierarchy to resolve conflicts; do not silently discard requirements or change accepted decisions. Record genuine unresolved decisions explicitly.

### Modular specification documents

Use the standard filenames and responsibilities below. Cover every applicable subject. Separate a subject into its own file only when it is cohesive and can usefully be maintained independently. Simple artefacts may use one record. Do not create empty files, invent responsibilities, require a fixed number of files or duplicate the data model. Companion documents belong in the same directory. Keep `artefact.json` and its `designRecord` path unchanged unless the recorded facts change. The main record identifies the entire specification; no second manifest or duplicate catalogue is needed.

| Document | Owns | Required shape and applicable content | Section |
|---|---|---|---|
| Existing `*-record.md` (mandatory) | Purpose, objectives, scope, responsibility and specification navigation | Summary; owned responsibilities and exclusions/owners; encapsulation and trust boundary; governing references; specification contents; explicit unresolved decisions/relationships and reasons a requirement does not apply. Retain inline coverage where not split. | 1; links/inline 2–7 |
| `functional-design.md` | Intended functions, domain/technical rules and state transitions | Functional groups; each function's purpose, trigger, inputs, preconditions, behaviour, outcomes and invariants; lifecycle states/transitions, correction, cancellation, expiry; effects confirmed by the responsible artefact and behaviour on failure. | 2 |
| `data-model.md` | Meaning of information and requirements for its storage | Entity/value/message models, fields, identifiers, relationships, ownership, provenance, validation, classification, scope, integrity, lifecycle, retention and consistency requirements; distinguish persistent, derived, transient and externally owned information. See model shape below. | 2, 3, 4, 5 |
| `public-interfaces.md` | Public interfaces independent of transport | Public operations, types, inputs/outputs, permissions, errors, limits, validation, outcomes and compatibility; applicable queries, commands, public resource/presentation entry points, events, outbox/relay, scheduled handlers, import/export and integration interfaces. Reference data model, security, error catalogue and functional rules. | 3 |
| `http-api.md` | HTTP and other exposed protocol mappings | Method/path or protocol operation, reference to canonical public operation, transport-specific inputs/encoding, response/status mapping, applicable authentication/authorisation, error mapping, idempotency and version constraints. No duplicated domain behaviour. | 3 |
| `error-catalogue.md` | Error definitions owned by the originating artefact and applicable shared normalisation integration | Stable code, category, meaning, result and its certainty, retry, message key, safe parameters and disclosure/diagnostic rules; mapping and safe fallback. Do not reimplement normalisation. | 3 |
| `security.md` | Artefact-specific authority, access, privacy and protection requirements | Trust boundaries, roles/permission catalogue, identity/assurance inputs, scope, enforcement, delegation/revocation, data protection, legal/retention/hold constraints, evidence and threat controls; reference data model and provider contracts. | 4 |
| `composition.md` | Required/optional contracts, resource bindings and public composition contributions | Dependency direction, contract IDs and required/optional scope, provider responsibilities, behaviour when unavailable or failing, host-supplied context/resources, declarative discovery and registration, composition entry points and lifecycle coordination; no private access or artificial reverse dependencies. | 5 |
| `configuration.md` | Artefact-owned configuration model | Settings, types, defaults, required/optional status, scope, constraints, authority, sensitivity, version/effective value, activation, migration and failure behaviour. No actual secret values or environment-specific connection settings. | 5 |
| `operational-requirements.md` | Non-functional requirements and runtime operation | Performance, capacity, resource and workload limits, scaling, availability/degradation, readiness, startup/recovery/shutdown, failure isolation, concurrency, maintenance, recovery targets and observability. Refer to the functional design, storage requirements and composition rules. | 2, 5 |
| `presentation.md` | User-facing behaviour and reusable presentation | Workspace and screen inventory; public embedding and default routes; per-screen purpose, content, states, controls, interaction, operations and permissions; navigation, accessibility, theme, responsive rendering and applicable help/message references. | 6 |
| `help.md` | Native help requirements | Topic and contextual identifiers, audience/visibility, coverage of screens/actions/errors/workflows, required language variants, content safety, compatibility and public contribution. Source owns content; consume the designated resolution/presentation contract where applicable under ADR-0011. Not actual help articles. | 6 |
| `internationalisation.md` | Interface message requirements owned by the artefact | Namespace, stable keys or defined key families, coverage, approved parameter types, initial locale and variants, formatting, fallback, overrides, accessible wording, direction, validation and contribution. Not actual translation catalogues. | 6 |
| `acceptance-criteria.md` | Artefact-specific acceptance conditions for G2–G4 | Observable outcome, applicable gate, referenced requirement(s), acceptance condition and applicable type of evidence; independent consumption, integration, real providers and negative paths as required. No execution results, test scripts or review history. | 7 |

Each companion begins with `# <Artefact name> — <Subject>`, states its scope and follows the applicable shape above. Use meaningful headings, prose and the standard tables below; omit inapplicable columns only when justified. Add cohesive subsections rather than arbitrary document types.

List every area above in the main record using `Area | Authoritative location or Not Applicable — reason`. Link to the actual relative file or inline heading. A link alone does not establish that the requirements are complete. Do not create empty, unlisted, conflicting or placeholder companion documents. Keep the purpose and responsibility requirements in the main record.

Preserve stable requirement, model, operation, permission, error, screen, help-context and message identifiers. Refer to authoritative definitions and update affected links when headings move.

Each subject has one authoritative location as defined in the table above. Reference its identifiers and requirements instead of restating them. Change other documents only when their requirements, references or applicability change. Do not maintain duplicate inventories, routine revision bumps or cross-document status updates.

#### Conceptual data model and schema

The common descriptor schema (`schemas/artefact.schema.json`) validates `artefact.json`. It does not define the artefact's own data. A conceptual data model describes what information means, not how it is physically stored. Every artefact processing structured information, including stateless libraries, specifies the relevant models. Use a separate `data-model.md` when their number or complexity warrants it, even without persistent storage. Identify public inputs and results, stored records, derived views, events and external references where applicable. Explain who owns them and who may access them. A typed value or input does not imply persistent storage.

For each model define identity, purpose, owner/source, lifecycle and visibility. For each field specify its name, conceptual type, cardinality, meaning, authority and validation, plus applicable default, immutability, sensitivity and provenance.

Define where identifiers must be unique, how many related records are permitted, whether relationships are optional, rules that must always hold, the meaning of states, times and versions, and how reference integrity is maintained. Specify applicable correction, retention, restriction, erasure and preservation.

For stateful artefacts, define atomicity, consistency, idempotency, concurrency, migration compatibility, outbox/data ownership and recovery. Refer to security for disclosure and authority, and operational requirements for recovery and performance targets. Use the tables below; add diagrams only when useful.

Actual SQL/DDL, indexes, schema migrations, ORM definitions, runtime validation schemas, OpenAPI definitions and implemented types remain in the owning implementation repository. Conceptual model shapes may identify required logical entities, keys, relationships and integrity rules without prescribing private tables or storage technology unnecessarily. The data owner remains responsible for schema, migrations, transactions and storage under ADR-0002, ADR-0006 and [Persistence](architecture/persistence.md); no private cross-owner joins, shared business schemas or private-store contracts are implied. Approved read-only public data interfaces follow ADR-0022 and [Persistence](architecture/persistence.md#published-database-read-interfaces). The root implemented `CONTRACT.md` remains independently sufficient for consumers; modular conceptual documents do not replace it.

### Specification-set review and change control

For G1, retrieve the main record, applicable companion documents and descriptor at the same accepted or candidate revision. Retrieve governing requirements and available implementation and consumer evidence. Assess all CDC-01–38 criteria across the specification, including references, ownership, behaviour when dependencies are unavailable, completeness and effects on related specifications. Apply the [conceptual dependency assessment](architecture/artefact-discovery.md#fac-10--conceptual-dependency-evidence-and-validation) to each supported operating mode. Record the assessment in the PR.

For a focused change, establish the complete set and assess impact; retrieve only affected subjects and their actual dependencies. Reuse valid evidence under the four acceptance gates. A whole-set G1 pass still requires accounting for every criterion.

Apply the format to new specifications and each substantive design review. Establish the design and implementation baseline. Separate cohesive subjects, preserve approved requirements, exclusions, unresolved matters and acceptance conditions, and update affected references. Distinguish relocation from intentional design changes in the PR evidence.

Keep main record and descriptor paths stable. Update the descriptor and generated index when the recorded facts or generated content change. Submit the coherent specification set in one architecture PR for G1 acceptance. Format changes alone do not require a bulk migration, runtime change, common schema change or separate approval for each companion.

### Conceptual design completeness criteria

Apply ADR-0022 and the [Information](architecture/information.md) and [Persistence](architecture/persistence.md) architectural models as applicable, including shared discovery and derived retrieval under Information. Verify common information contracts, efficient authorised contributions and legitimate prerequisites; no additional acceptance criteria are created.

The criteria below define the mandatory conditions for approval of the conceptual design (G1 in the [four acceptance gates](../CONTRIBUTING.md#four-acceptance-gates)). Apply them to the complete specification for every artefact type and intended operating mode. Use the seven-section format; the criteria do not require extra headings or repeated text. Applicability follows the approved purpose and governing requirements, not the current implementation or artefact type.

| ID | Criterion | Required design coverage | Section |
|---|---|---|---|
| CDC-01 | Purpose and objectives | Problem, value, users/consumers, intended outcomes and scope. | 1 |
| CDC-02 | Ownership and exclusions | Owned responsibilities and information, explicit exclusions and responsible owners. | 1 |
| CDC-03 | Architectural encapsulation | High cohesion, domain constraints, loose coupling and private/public boundaries; preserve human-approved conceptual responsibility independently of package, runtime or deployment choices. No duplicated provider behaviour, artificial independence, private cross-artefact access or host-owned reusable artefact logic. | 1, 5 |
| CDC-04 | Functional completeness | Each required function: what it does, why it exists, how it operates, business/technical invariants and supported modes. | 2 |
| CDC-05 | Functional and data lifecycle | Applicable state transitions, preconditions, ownership, commitment, cancellation, correction, expiry and disposal; qualify pending or uncertain outcomes. | 2 |
| CDC-06 | Information model and provenance | Inputs, outputs, canonical meaning, types, identity, source, scope, version, validation, trust, timestamps, applicable time/identifier contract use and lineage where relevant. | 2, 3 |
| CDC-07 | Persistence and data management | Justified owned schemas/stores, transaction boundaries, migrations, concurrency, retention, erasure, backup/restoration and reconciliation; distinguish authoritative, stateless and derived data and applicable published data interfaces. | 2, 4, 5 |
| CDC-08 | Public typed interfaces | Complete intended functions, commands, queries, data/resource contracts and public presentation entry points; inputs, outputs, validation, permissions, outcomes, limits and compatibility; identify applicable canonical public definitions and semantic conformance. | 3 |
| CDC-09 | HTTP and external protocols | Applicable endpoint methods/paths, protocol mappings, authentication, validation, status/error semantics and equivalent behaviour; no artificial transport for direct-use libraries. | 3 |
| CDC-10 | Events, messaging and asynchronous work | Applicable events and outbox owned by the originating artefact, subscriptions, schema/version, durable work acceptance, transport versus domain outcomes, deduplication, retries, uncertainty and task/schedule boundaries. | 2, 3, 5 |
| CDC-11 | Data exchange and portability | Applicable import/export, integration, external authority, mappings, receipts stating what was accepted, rejected or remains uncertain, reconciliation and version-compatible data portability. | 3 |
| CDC-12 | Error definitions | Stable codes defined by the originating artefact, meaning, category, message references, results and their certainty, retry and disclosure rules; consume the designated error-normalisation contract where applicable without recursion or duplicating the meaning of errors. | 3 |
| CDC-13 | Identity, authentication and assurance | Trusted caller/service identity, principal standing, tenant context, session/assurance requirements and failure behaviour; identify caller-owned trust boundaries. | 4 |
| CDC-14 | Authorisation and isolation | Permission declarations, resource scope, roles/grants ownership, server-side decisions, delegation, revocation, tenant isolation and protected operation enforcement. | 4 |
| CDC-15 | Security and integrity | Threat/trust boundaries, input and output safety, secrets, cryptographic protection, abuse resistance, applicable assurance, supply-chain and secure development requirements and fail-safe behaviour. | 4 |
| CDC-16 | Privacy and legal constraints | Data minimisation, purpose, disclosure, storage/retention, applicable rights and holds, legal/policy authority and explicit results of privacy and legal actions; no invented legal conclusions. | 4 |
| CDC-17 | Accountable evidence and diagnostics | Applicable accountable evidence, technical diagnostics, metrics and traces under the Security Standard; source ownership, safe payloads, distinct receipts, mandatory evidence gates and non-recursive failure handling. | 2, 4, 5 |
| CDC-18 | Policy, commercial and approval controls | Applicable policy authority and lifecycle, supported policy definitions and facts, evaluation and provenance, entitlements, limits, procedural conditions and verified completion, governance, execution and outcomes with their certainty stated. Apply ADR-0018 and Capability Standard §9; no implicit access, misplaced procedural state or duplicated authority. | 4, 5 |
| CDC-19 | Dependencies and integration | Genuine required/optional public contracts, actual dependency direction, provider ownership, compatibility, safe failure and resource/event exchanges distinguished from dependencies; no artificial optionality or fallback. | 5 |
| CDC-20 | Infrastructure and deployment | Applicable scoped resource types, constraints, supported deployment/operating modes and provider neutrality; no unverified provisioning or readiness claims. | 5 |
| CDC-21 | Configuration and settings | Owned schema, defaults, limits, scope, effective revisions, responsible authority, validation, activation, compatibility and safe changes. | 5 |
| CDC-22 | Composition and discovery | Public contribution/entry-point requirements, selected host binding and automatic registration where applicable; independent consumption and applicable composition budget. | 5 |
| CDC-23 | Initialisation and shutdown | Applicable startup, migrations, readiness, safe recovery, orderly stopping and resource release; no artificial lifecycle for pure functions. | 2, 5 |
| CDC-24 | Framework independence | Core responsibility, appropriate implementation/deployment boundary and separable optional framework/presentation integration; no needless framework requirement or inference of database/service independence. | 1, 5, 6 |
| CDC-25 | Performance and capacity | Applicable latency, throughput, bounded inputs/work and concurrency, blocking dependencies, aggregation/batching, resource budgets, contention, capacity and measurable end-to-end acceptance targets proportionate to the purpose. | 2, 7 |
| CDC-26 | Reliability and recovery | Failure isolation, availability/degradation, retry/reconciliation, idempotency, concurrency, multi-owner reservations/partial outcomes/compensation, coordinated recovery and truthful uncertainty as applicable. | 2, 5 |
| CDC-27 | Scalability and compatibility | Applicable scaling, workload isolation, contract and package versioning, compatible composition baselines, supported upgrades, mixed-version behaviour and migration/recovery without unplanned consumer breakage. | 2, 3, 5 |
| CDC-28 | GUI and embedding | Every applicable screen/workspace, purpose, information, controls, interactions, states, public operations, permissions, routes and independently consumable components; core separation and host placement. | 6 |
| CDC-29 | Navigation and interaction | Applicable navigation, global/local access points, context and focus, state cleanup, error/recovery flows and responsive task completion. | 6 |
| CDC-30 | Accessibility and presentation | Applicable Presentation Standard and designated reusable presentation and theme contracts, safe content rendering, WCAG, keyboard/touch/assistive technology, adaptive layout and visual acceptance. | 6 |
| CDC-31 | Native help resources | Applicable help topics supplied by the responsible artefact, context identifiers, language variants, visibility, version compatibility and public resource contribution; apply the designated resource and discovery contracts under ADR-0011 and ADR-0022. | 6 |
| CDC-32 | Internationalisation resources | Applicable complete initial message catalogue, stable message keys, approved parameters, translations, locale/fallback, formatting, direction and accessible wording; no hard-coded user-facing interface text. | 6 |
| CDC-33 | Compliance with governing requirements | Identify and apply relevant ADRs, standards, external references and accepted owner decisions; identify contradictions or necessary deviations explicitly. | All |
| CDC-34 | Acceptance criteria | Observable functional, security, architectural, contractual, performance, failure and presentation outcomes for all applicable requirements; independent consumer and real-provider acceptance where required. | 7 |
| CDC-35 | Descriptor and architecture index | Canonical design and `artefact.json` agree; validate references, declared interfaces/dependencies and governing ADRs; check the generated index against the descriptor. | Review |
| CDC-36 | Unresolved decisions and relationships | State material unresolved scope, decisions, interfaces and relationships, authority needed and consequences; explicitly state none where none remain. | Review |
| CDC-37 | Comparison of existing design and implementation | Retrieve current canonical design, actual implementation and public contract, relevant consumer integrations and applicable governing requirements. Preserve valid improvements and identify omissions, nonconformance and functionality implemented outside its responsible artefact; distinguish absent implementation from missing evidence. | Review |
| CDC-38 | Discovery, derived views and reporting | Applicable search, indexing, caching, aggregation, read models, reports, notifications and derived information; apply common source contribution and published read contracts where relevant. Define ownership, provenance, freshness, coverage, access, invalidation and behaviour when unavailable. Distinguish authoritative queries from reusable discovery under ADR-0022. | 2, 3, 5 |

**Applicability and completion.** Record one of the following assessment results for each criterion:

| Assessment result | Meaning |
|---|---|
| Complete | Applicable design requirements are fully and consistently specified. |
| Not Applicable | The feature or responsibility genuinely does not apply, with an explicit reason. |
| Incomplete | A requirement, decision or relationship is deficient or unresolved. |

Supported optional features require both enabled and absent modes; they are not automatically inapplicable. Assess GUI, help, internationalisation, HTTP, persistence and lifecycle separately. For a partly applicable criterion, explain inapplicable aspects and cover the rest. A stateless library may have no persistence, HTTP or screens, yet still require typed results, safe failures, bounded work and message references. Missing implementation does not make a requirement inapplicable.

Record **Not Applicable — reason** in the main record's contents or relevant authoritative section. Group related IDs with a common reason where useful. In the PR use `Criterion ID | Disposition | Specification file and section or reason`. Account for all 38 IDs, with no blank results. Do not copy criteria or review history into individual specifications.

For CDC-35, cite the matching descriptor and index, or explain why no change is necessary. For CDC-36, record unresolved matters and how they are handled. For CDC-37, identify the revisions reviewed and explain how design and implementation differences were addressed, or establish that no implementation exists.

Purpose, ownership, encapsulation, functional completeness, public contracts, compliance with governing requirements, acceptance criteria, descriptor/index, unresolved-item assessment and comparison with the current design and implementation always apply. Omission or an unapproved material gap cannot pass.

G1 is complete only when every criterion is Complete or justified Not Applicable, the governing requirements and valid existing functionality agree, descriptor and index match, and no material unresolved decision blocks the agreed implementation scope. Owner approval is necessary. Distinguish separately authorised deferred scope from missing required functionality.

Section 7 (inline or `acceptance-criteria.md`) states artefact-specific conditions for G2 implementation completion, G3 independent artefact acceptance and applicable G4 integrated application acceptance. Identify the gate for each condition. G1 assesses sufficiency of those conditions, not executed tests, actual functionality, operational readiness or release approval. The development protocol owns gate progression and evidence.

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

| Field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| Field name | Conceptual value type | Required, optional or repeated | Meaning, validation, default, scope and applicable classification |

| Relationship | Target model / owner | Cardinality | Integrity and lifecycle rule |
|---|---|---|---|
| Named reference | Model or external authority | Multiplicity and optionality | Reference validation, consistency and correction/deletion behaviour |

For simple public values, the compact `Field | Type | Contents` table is sufficient if it conveys all applicable constraints. For stateful models additionally specify relevant lifecycle transitions and cross-record invariants; do not create empty entity or relationship tables for value-only libraries.

**Functional design**

| Function / state transition | Trigger and preconditions | Behaviour and invariants | Result and certainty |
|---|---|---|---|
| Stable function or transition | Required inputs and current state | Owned rules and effects | Result or failure |

Use a coherent prose description instead of a table where rules are clearer in prose.

**Public operations**

| Typed operation | Permission | Input → Output |
|---|---|---|
| Intended operation | Permission reference or Not Applicable | Model references and result with its certainty stated |

For inline specifications only, a combined `Typed operation | HTTP method and path | Permission | Input → Output` table is permitted where concise. Omit columns where wholly inapplicable. For pure in-process functions without artefact-owned permissions, use `Typed operation | Input → Output`. Caller-owned trust and disclosure constraints remain explicit. When HTTP is split, the public operation is specified once and mapped in the transport table:

| Method and path / protocol operation | Public operation | Transport input / response | Security and failure mapping |
|---|---|---|---|
| Intended mapping | Operation reference | Protocol-specific encoding and status | Permission, error and applicable transport constraints |

**Error definitions**

| Code | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| Stable source code | Meaning and normalised category | Result and certainty, applicable retry advice | Message key, parameters and disclosure rules |

Include source-specific validation/normalisation behaviour, applicable severity and fallback outside the table where shared. Never infer business outcome from an HTTP status or error code alone.

**Security and composition**

| Permission | Purpose / action | Resource and scope | Authority / constraints |
|---|---|---|---|
| Stable permission identifier | Meaning and effect | Permitted resource and tenant scope | Required assurance, approval or other rule |

| Dependency or contribution | Public contract / resource | Required or optional / applicability | Inputs, outputs and behaviour when unavailable or failing |
|---|---|---|---|
| Owner and direction | Interface or declaration reference | Operating mode and condition | Trust, binding and behaviour and its limitations |

Distinguish data contributions from actual contract requirements; identify scoped infrastructure resources separately from software dependencies.

**Configuration and operational requirements**

| Setting | Type / default | Scope / constraints | Authority and activation |
|---|---|---|---|
| Stable setting identifier | Value type, requirement and default | Valid range, sensitivity, applicability | Who changes it, validation and effective revision |

| Operational concern | Requirement / limit | Failure and recovery behaviour |
|---|---|---|
| Capacity, latency, readiness or other applicable concern | Observable bound or target with its conditions stated | Safe degradation, refusal or recovery |

Define shared lifecycle and non-functional conditions once; refer to them in the affected functions.

Include all intended public operations; do not imply HTTP support or IAM grants where they are not required. Describe scope, validation, expected results and behaviour on failure alongside the table. Conceptual identifiers and types do not establish implemented exports or exact implemented signatures.

**GUI screen definitions**

| Aspect | Requirement |
|---|---|
| Purpose | User task and intended outcome |
| Presentation | Information, controls and states, including uncertainty |
| Interaction and behaviour | Workflows, navigation, validation and failure behaviour |
| Public operations | Intended public interfaces used by the screen |
| Permissions | Required access for the screen, fields and actions |
| Help resources | Context/topic references and applicable access constraints |
| Internationalisation resources | Message namespace/key-family references and applicable coverage |

Identify each applicable screen and its default route or embedding surface. Define applicable native help and interface messages even when no GUI is supplied. Apply the Presentation Standard, ADR-0011 and the root resource directory requirements in [Capability Standard §3](standards/capability-standard.md#3-repository-and-documentation). The artefact owns its native help and interface messages; apply ADR-0011 and ADR-0022 for the designated resource and discovery responsibilities. Keep common workspace requirements in one place.

**Help and internationalisation**

| Context / topic | Audience and access | Required coverage | Locale / contribution constraints |
|---|---|---|---|
| Stable source-scoped reference | Intended user and authorised visibility | Screen, action, error or workflow assistance | Applicable language, release and safety rules |

| Message key / key family | Usage and coverage | Approved parameters | Locale / formatting constraints |
|---|---|---|---|
| Stable namespaced reference | Interface or error wording requirement | Named typed parameters and validation | Variants, fallback, formatting and accessibility |

The conceptual requirements do not need to repeat every translated string; the source implementation provides the actual complete catalogues and content. Use key families only when they are defined unambiguously and full coverage is verifiable.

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
- Apply the specification-set review and change control above; no bulk migration, descriptor schema change or implementation migration is required solely by the format.

## Implementation profiles

To support automatic assembly, applicable implementations publish versioned declarations of their actual public contracts, dependencies, entry points, lifecycle and enabled contributions (ADR-0012 §2b and the [Composition Standard](standards/composition-standard.md)). Record the version, public export or resource location, applicable feature or operating mode, required context and behaviour when unavailable. Reuse existing implementation descriptors, capability manifests, package exports, infrastructure requirements and the common resource contribution declaration where possible. Document and version additional public declarations. Changes to common schemas and migration of existing manifests require separate approval. Conceptual descriptors do not contain implemented exports, runtime settings, secrets or deployment state. Direct-use stateless libraries need no artificial registration or lifecycle.

Implementation descriptors describe actual public contracts, versions, provider requirements and separate Nuxt inheritance dependencies. Independently consumable artefacts publish root `CONTRACT.md`. Package metadata defines installation dependencies. Check compatible versions, known required dependencies, behaviour when optional dependencies are unavailable, repository and contract existence, and the combined dependency graph for cycles. Schema validation alone does not prove actual runtime behaviour.

Infrastructure-dependent implementation artefacts publish a separate root `infrastructure-requirements.json` conforming to the [resource requirements schema](../schemas/infrastructure-requirements.schema.json), in addition to their existing metadata and public contract. This declares required/optional resource types, port identifiers, compatibility and failure behaviour without adding infrastructure nodes to the artefact graph or changing existing descriptor profiles. Conceptual designs identify required meaning of the data independently of providers; implementation declarations establish the actual supported resource contract. Apply ADR-0012 DEP-01–08. Validate requirements against the selected host environment and real readiness evidence; a descriptor is not a provisioning request or acceptance result.

Existing `capability.json` manifests and published compatibility identifiers remain supported until a separately approved migration and independent consumer verification. The owning descriptors identify current aliases. Governing architecture and infrastructure documents are retrieved separately from the software artefact index. Discovery never grants access, installs components or proves readiness. Defined, available, installed, configured, operational, enabled and authorised are distinct observations; evidence stays with its owner.
