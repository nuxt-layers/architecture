# Artefact definition

The [common schema](../schemas/artefact.schema.json) uses JSON Schema Draft 2020-12 and schema version 1. See [schema guidance](../schemas/README.md). The conceptual profile is adopted for this repository; legacy compatibility is preserved. Implementation descriptor migration remains separately gated.

## Conceptual profile

Each approved conceptual artefact has a stable lowercase kebab-case ID, kind, classification, design record, intended public interface identifiers, contract requirements, relationships, governing decisions and unresolved relationships. Kind, responsibility classification, ownership, implementation and deployment are distinct. The six software artefact kinds are capability, composition, library, presentation, service and adapter (ADR-0019). Governing architecture and infrastructure specifications are not software artefacts and do not have artefact descriptors. A required contract can be fulfilled through a host port; optional requirements identify absence behaviour. Information exchange, specialisation and composition do not establish actual package or runtime dependencies. Interface identifiers are discovery labels, not shipped symbols. Distinguish actual contract requirements from source-owned resource contributions, event publication, subscriptions and host-composed presentation. Record information exchange as such where no artefact-level contract requirement exists; do not reclassify a real dependency to avoid a cycle (ADR-0016). No progress, release, operational status or verification evidence belongs in conceptual descriptors.

The [generated index](architecture-index.json) supports selective retrieval and reverse discovery. Validate unique IDs and interfaces, known relationship targets, design paths and applicable accepted ADRs. Missing declared edges do not prove independence.

## Conceptual design specification

Every software artefact has one authoritative conceptual specification set in its existing artefact directory, alongside `artefact.json`. The existing kind-specific `*-record.md` is the canonical entry point and owns purpose, objectives, responsibility, exclusions and the specification contents. Related requirements may reside in that record or in the standard companion documents below. This normative format applies to all six software artefact kinds (ADR-0019). Follow ADR-0004 for placement and ADR-0010 for style.

Start the main record with the artefact title and a concise purpose summary. Retain the seven numbered coverage sections below, in order; each section may contain its requirements directly or link to the authoritative companion section(s). Keep Section 1 substantive in the record. Apply the [completeness criteria](#conceptual-design-completeness-criteria) to the entire specification set; state Not Applicable with a reason rather than inventing functionality. Section 6 assesses presentation, help and internationalisation independently, including when optional. The seven sections are logical coverage, not seven mandatory files.

| Section | Required coverage |
|---|---|
| 1. Purpose and ownership | Purpose, owned responsibilities, explicit exclusions and responsible owners, encapsulation and trust boundaries. |
| 2. Functional design and lifecycle | Complete intended behaviour, business or technical rules, state transitions, data lifecycle, performance, capacity, concurrency, failure isolation, recovery and operational limits where applicable. |
| 3. Public interfaces | Intended typed operations, information models, validation, inputs, outputs, permissions, qualified outcomes, transport mappings, stable error definitions and Error Normalisation integration, events, queries, export and other public interactions where applicable. |
| 4. Roles, permissions and data protection | Applicable IAM responsibilities, authentication, authorisation, tenant and resource isolation, privacy, integrity, confidentiality, retention and regulatory constraints. |
| 5. Dependencies and composition | Required and optional public contracts, absence and failure behaviour, provider-neutral resources, configuration ownership and validation, applicable public composition contributions, initialisation, readiness, shutdown and host selection/binding requirements under the Composition Standard. |
| 6. Presentation, help and internationalisation | Applicable presentation and embedding, navigation, routes, screen behaviour, permissions and accessibility. Independently define applicable native help and interface message resources, ownership and contribution under ADR-0011. State non-applicability separately for presentation, help and internationalisation. |
| 7. Acceptance criteria | Observable functional, architectural, contractual, security, operational and presentation outcomes, including independent consumption and applicable real-provider and host composition requirements. |

Identify applicable governing standards and accepted ADRs where they inform requirements. Preserve existing approved requirement identifiers and decision references. Use the governing hierarchy to resolve conflicts; do not silently discard requirements or change accepted decisions. Record genuine unresolved decisions explicitly.

### Modular specification documents

Use the following standard names, responsibilities and coverage. Every applicable area must be specified, but separate physical files only where the subject is sufficiently cohesive and independently maintained to justify separation. Simple artefacts may retain a single record. No empty documents, artificial responsibilities, arbitrary file count or duplicate information-model document. Where an area is split, use its standard filename in the same artefact directory. Keep `artefact.json` and its existing `designRecord` path unchanged unless actual descriptor facts change. The descriptor's link identifies the main record, which identifies the full set; do not add a second manifest or replicate the catalogue.

| Document | Owns | Required shape and applicable content | Section |
|---|---|---|---|
| Existing `*-record.md` (mandatory) | Purpose, objectives, scope, responsibility and specification navigation | Summary; owned responsibilities and exclusions/owners; encapsulation and trust boundary; governing references; specification contents; explicit unresolved decisions/relationships and non-applicability. Retain inline coverage where not split. | 1; links/inline 2–7 |
| `functional-design.md` | Intended functions, domain/technical rules and state transitions | Functional groups; each function's purpose, trigger, inputs, preconditions, behaviour, outcomes and invariants; lifecycle states/transitions, correction, cancellation, expiry; owner-qualified effects and failure semantics. | 2 |
| `data-model.md` | Conceptual information and persistence semantics | Entity/value/message models, fields, identifiers, relationships, ownership, provenance, validation, classification, scope, integrity, lifecycle, retention and consistency requirements; distinguish persistent, derived, transient and externally owned information. See model shape below. | 2, 3, 4, 5 |
| `public-interfaces.md` | Transport-independent public contract semantics | Public operations, types, inputs/outputs, permissions, errors, limits, validation, outcomes and compatibility; applicable queries, commands, public resource/presentation entry points, events, outbox/relay, scheduled handlers, import/export and integration interfaces. Reference data model, security, error catalogue and functional rules. | 3 |
| `http-api.md` | HTTP and other exposed protocol mappings | Method/path or protocol operation, reference to canonical public operation, transport-specific inputs/encoding, response/status mapping, applicable authentication/authorisation, error mapping, idempotency and version constraints. No duplicated domain behaviour. | 3 |
| `error-catalogue.md` | Source-owned error definitions and Error Normalisation integration | Stable code, category, meaning, qualified outcome, retry, message key, safe parameters and disclosure/diagnostic rules; mapping and safe fallback. Do not reimplement normalisation. | 3 |
| `security.md` | Artefact-specific authority, access, privacy and protection requirements | Trust boundaries, roles/permission catalogue, identity/assurance inputs, scope, enforcement, delegation/revocation, data protection, legal/retention/hold constraints, evidence and threat controls; reference data model and provider contracts. | 4 |
| `composition.md` | Required/optional contracts, resource bindings and public composition contributions | Dependency direction, contract IDs and required/optional scope, provider responsibilities, absence/failure modes, host-supplied context/resources, declarative discovery and registration, composition entry points and lifecycle coordination; no private access or artificial reverse dependencies. | 5 |
| `configuration.md` | Artefact-owned configuration model | Settings, types, defaults, required/optional status, scope, constraints, authority, sensitivity, version/effective value, activation, migration and failure behaviour. No actual secret values or environment-specific connection settings. | 5 |
| `operational-requirements.md` | Non-functional requirements and runtime operation | Performance, capacity, resource and workload limits, scaling, availability/degradation, readiness, startup/recovery/shutdown, failure isolation, concurrency, maintenance, recovery targets and observability. Reference functional, persistence and composition semantics. | 2, 5 |
| `presentation.md` | User-facing behaviour and reusable presentation | Workspace and screen inventory; public embedding and default routes; per-screen purpose, content, states, controls, interaction, operations and permissions; navigation, accessibility, theme, responsive rendering and applicable help/message references. | 6 |
| `help.md` | Native help requirements | Topic and contextual identifiers, audience/visibility, coverage of screens/actions/errors/workflows, required language variants, content safety, compatibility and public contribution. Source owns content; Help owns resolution/presentation. Not actual help articles. | 6 |
| `internationalisation.md` | Source-owned interface message requirements | Namespace, stable keys or defined key families, coverage, approved parameter types, initial locale and variants, formatting, fallback, overrides, accessible wording, direction, validation and contribution. Not actual translation catalogues. | 6 |
| `acceptance-criteria.md` | Artefact-specific acceptance conditions for G2–G4 | Observable outcome, applicable gate, referenced requirement(s), acceptance condition and applicable evidence kind; independent consumption, integration, real providers and negative paths as required. No execution results, test scripts or review history. | 7 |

Each companion begins with `# <Artefact name> — <Subject>`, states its scope and then presents the applicable requirements in the shape above. Use meaningful headings, prose and the standard tables below; omit inapplicable columns only when justified. Where further detail is genuinely needed, use a cohesive subsection rather than a new arbitrary document type. The main record's specification contents use `Area | Authoritative location or Not Applicable — reason`: include all areas above, linking to the actual relative file or inline heading. A location is not a completeness claim. No missing, empty, unlisted or competing companion documents. No placeholder documents for non-applicable areas. Preserve stable requirement, model, operation, permission, error, screen, help-context and message identifiers and reference their authoritative definitions. Where legacy heading anchors move, reconcile affected links in the same change; the substantive main record is not a pointer file.

A subject has one authoritative location, whether inline or separate. For example, the error catalogue owns code meaning, security owns permission meaning, data model owns field meaning, public interfaces own operation semantics, and HTTP maps those operations. Presentation references operation, permission, help-context and message identifiers rather than duplicating their definitions. Help and internationalisation own the coverage of their respective contributions; they do not redefine screen behaviour. Configuration owns setting definitions; composition and operations refer to effective settings. Acceptance conditions reference requirements rather than restate them. A change to one subject changes other documents only where it genuinely changes their requirements, references or applicability; no routine revision bumps, duplicated inventories or cross-document status updates.

#### Conceptual data model and schema

The common descriptor schema (`schemas/artefact.schema.json`) validates `artefact.json`; it is not the artefact's data schema. The conceptual model describes required information semantics independently of physical implementation. Every artefact that owns or processes structured information, including stateless libraries, specifies its applicable models. A separate `data-model.md` is proportionate to the number and complexity of models; storage ownership is not a prerequisite. In particular, identify public inputs/results, persisted records, derived views, events and external references where applicable; distinguish their authority and exposure. Do not infer owned persistence from a typed value or input.

Define model identity, purpose, owner/source, lifecycle and visibility. For every relevant field, specify its name, conceptual type, cardinality/requiredness, meaning, authority, validation and applicable default, immutability, sensitivity and provenance. Specify identifier uniqueness and scope, relationships and their cardinality/optional nature, invariants, valid state/temporal/version semantics, reference integrity and applicable correction, retention, restriction, erasure and preservation. Stateful artefacts additionally define required atomicity, consistency, idempotency, concurrency, migration compatibility, outbox/data ownership and recovery constraints. Reference security for disclosure/authority and operational requirements for recovery/performance targets. Use tables below, and diagrams only when they improve understanding.

Actual SQL/DDL, indexes, schema migrations, ORM definitions, runtime validation schemas, OpenAPI definitions and implemented types remain in the owning implementation repository. Conceptual model shapes may identify required logical entities, keys, relationships and integrity rules without prescribing private tables or storage technology unnecessarily. The data owner remains responsible for schema, migrations, transactions and storage under ADR-0002, ADR-0006 and [Persistence](architecture/persistence.md); no cross-owner joins, shared business schemas or private-store contracts are implied. The root implemented `CONTRACT.md` remains independently sufficient for consumers; modular conceptual documents do not replace it.

### Specification-set review and change control

For G1 creation or substantive review, retrieve the main record, all listed applicable companion documents at the same accepted/candidate revision, descriptor, relevant governing requirements and available implementation/consumer evidence. Assess CDC-01–38 against the entire set, including references, consistent ownership, absence modes, completeness, and the effect of any changed requirements on related specifications. In the PR cite file and section for each criterion; explicit Not Applicable reasons live in the main record's contents table or the authoritative relevant section. A focused subsequent change may retrieve only the affected subjects and their actual dependencies after establishing the complete set and checking impact. Reuse still-valid evidence under the four acceptance gates; do not declare a whole-set G1 pass without accounting for all criteria. Do not reread or rewrite unrelated areas just to modify a standalone subject.

Adopt this format for new specifications and progressively during each artefact's next substantive design review. First establish the existing record and implementation baseline, identify which subjects merit separation, move requirements without losing their substance or approval status, reconcile any actual deficiencies and update all affected references. Record intentional conceptual changes separately from relocation in the review evidence; verify no requirements, exclusions, unresolved matters or acceptance conditions disappear during refactoring. Keep the main record and descriptor paths stable, reconcile descriptor/index only where projection or declared facts change, and submit the coherent set in one architecture PR for G1 acceptance. No immediate bulk migration, runtime changes, new common schema or separate approval for each companion file.

### Conceptual design completeness criteria

The following is the single mandatory coverage and conceptual acceptance gate (G1 in the [four acceptance gates](../CONTRIBUTING.md#four-acceptance-gates)) for the entire specification set of **all six software artefact kinds**. Apply every criterion to each intended operating mode. Use the seven-section design structure above; the criteria are review dimensions, not extra mandatory headings or a demand for duplicate prose. The approved purpose and governing requirements determine applicability, not the current implementation, artefact kind or convenient omissions.

| ID | Criterion | Required design coverage | Section |
|---|---|---|---|
| CDC-01 | Purpose and objectives | Problem, value, users/consumers, intended outcomes and scope. | 1 |
| CDC-02 | Ownership and exclusions | Owned responsibilities and information, explicit exclusions and responsible owners. | 1 |
| CDC-03 | Architectural encapsulation | Private/public boundaries; no duplicated provider behaviour, private cross-artefact access or host-owned reusable artefact logic. | 1, 5 |
| CDC-04 | Functional completeness | Each required function: what it does, why it exists, how it operates, business/technical invariants and supported modes. | 2 |
| CDC-05 | Functional and data lifecycle | Applicable state transitions, preconditions, ownership, commitment, cancellation, correction, expiry and disposal; qualify pending or uncertain outcomes. | 2 |
| CDC-06 | Information model and provenance | Inputs, outputs, canonical meaning, types, identity, source, scope, version, validation, trust, timestamps, Clock/identifier contract use and lineage where relevant. | 2, 3 |
| CDC-07 | Persistence and data management | Owned schemas/stores, transaction boundaries, migrations, concurrency, retention, erasure, backup/restoration and reconciliation; explicitly distinguish stateless/derived data. | 2, 4, 5 |
| CDC-08 | Public typed interfaces | Complete intended functions, commands, queries, data/resource contracts and public presentation entry points; inputs, outputs, validation, permissions, outcomes, limits and compatibility. | 3 |
| CDC-09 | HTTP and external protocols | Applicable endpoint methods/paths, protocol mappings, authentication, validation, status/error semantics and equivalent behaviour; no artificial transport for direct-use libraries. | 3 |
| CDC-10 | Events, messaging and asynchronous work | Applicable source-owned events/outbox, subscriptions, schema/version, transport custody, deduplication, retries, uncertainty and task/schedule boundaries. | 2, 3, 5 |
| CDC-11 | Data exchange and portability | Applicable import/export, integration, external authority, mappings, qualified receipts, reconciliation and version-compatible data portability. | 3 |
| CDC-12 | Error definitions | Stable source-owned codes, meaning, category, message references, qualified outcomes, retry and disclosure rules; consume Error Normalisation where applicable without recursion or duplicated semantics. | 3 |
| CDC-13 | Identity, authentication and assurance | Trusted caller/service identity, principal standing, tenant context, session/assurance requirements and failure behaviour; identify caller-owned trust boundaries. | 4 |
| CDC-14 | Authorisation and isolation | Permission declarations, resource scope, roles/grants ownership, server-side decisions, delegation, revocation, tenant isolation and protected operation enforcement. | 4 |
| CDC-15 | Security and integrity | Threat/trust boundaries, input and output safety, secrets, cryptographic protection, abuse resistance, applicable assurance, supply-chain and secure development requirements and fail-safe behaviour. | 4 |
| CDC-16 | Privacy and legal constraints | Data minimisation, purpose, disclosure, storage/retention, applicable rights and holds, legal/policy authority and qualified disposition; no invented legal conclusions. | 4 |
| CDC-17 | Accountable evidence and diagnostics | Applicable Audit evidence, Logging diagnostics and Observability signals; source ownership, safe payloads, distinct receipts, mandatory evidence gates and non-recursive failure handling. | 2, 4, 5 |
| CDC-18 | Policy, commercial and approval controls | Applicable policy authority, entitlements, limits, approval, governance and qualified outcomes; no implicit access or duplicated authority. | 4, 5 |
| CDC-19 | Dependencies and integration | Required/optional public contracts, actual dependency direction, provider ownership, compatibility, absence/failure behaviour and resource/event exchanges distinct from dependency edges. | 5 |
| CDC-20 | Infrastructure and deployment | Applicable scoped resource kinds, constraints, supported deployment/operating modes and provider neutrality; no unverified provisioning or readiness claims. | 5 |
| CDC-21 | Configuration and settings | Owned schema, defaults, limits, scope, effective revisions, responsible authority, validation, activation, compatibility and safe changes. | 5 |
| CDC-22 | Composition and discovery | Public contribution/entry-point requirements, selected host binding and automatic registration where applicable; independent consumption and applicable composition budget. | 5 |
| CDC-23 | Initialisation and shutdown | Applicable startup, migrations, readiness, safe recovery, orderly stopping and resource release; no artificial lifecycle for pure functions. | 2, 5 |
| CDC-24 | Framework independence | Core responsibility, appropriate implementation/deployment boundary and separable optional framework/presentation integration; no needless framework requirement. | 1, 5, 6 |
| CDC-25 | Performance and capacity | Applicable latency, throughput, bounded inputs/work, resource budgets, contention, capacity and measurable acceptance targets proportionate to the purpose. | 2, 7 |
| CDC-26 | Reliability and recovery | Failure isolation, availability/degradation, retry/reconciliation, idempotency, concurrency, recovery and truthful uncertainty as applicable. | 2, 5 |
| CDC-27 | Scalability and compatibility | Applicable scaling, workload isolation, versioning, supported upgrades, mixed-version behaviour and migration without consumer breakage. | 2, 3, 5 |
| CDC-28 | GUI and embedding | Every applicable screen/workspace, purpose, information, controls, interactions, states, public operations, permissions, routes and independently consumable components; core separation and host placement. | 6 |
| CDC-29 | Navigation and interaction | Applicable navigation, global/local access points, context and focus, state cleanup, error/recovery flows and responsive task completion. | 6 |
| CDC-30 | Accessibility and presentation | Applicable Presentation Standard, UI and Theme Manager contracts, safe content rendering, WCAG, keyboard/touch/assistive technology, adaptive layout and visual acceptance. | 6 |
| CDC-31 | Native help resources | Applicable source-owned help topics, context identifiers, language variants, visibility, version compatibility and public resource contribution; Help owns discovery/resolution/presentation. | 6 |
| CDC-32 | Internationalisation resources | Applicable complete initial message catalogue, stable message keys, approved parameters, translations, locale/fallback, formatting, direction and accessible wording; no hard-coded user-facing interface text. | 6 |
| CDC-33 | Governing compliance | Identify and apply relevant ADRs, standards, external references and accepted owner decisions; identify contradictions or necessary deviations explicitly. | All |
| CDC-34 | Acceptance criteria | Observable functional, security, architectural, contractual, performance, failure and presentation outcomes for all applicable requirements; independent consumer and real-provider acceptance where required. | 7 |
| CDC-35 | Descriptor and architecture index | Canonical design and `artefact.json` agree; validate references, declared interfaces/dependencies and governing ADRs; reconcile the derived index. | Review |
| CDC-36 | Unresolved decisions and relationships | State material unresolved scope, decisions, interfaces and relationships, authority needed and consequences; explicitly state none where none remain. | Review |
| CDC-37 | Existing design and implementation reconciliation | Retrieve current canonical design, actual implementation and public contract, relevant consumer integrations and applicable governing requirements. Preserve valid improvements and identify omissions, nonconformance and ownership leakage; distinguish absent implementation from missing evidence. | Review |
| CDC-38 | Discovery, derived views and reporting | Applicable search, indexing, caching, aggregation, read models, reports, notifications and source-qualified projections; define ownership, provenance, freshness, coverage, access, invalidation and absence behaviour. | 2, 3, 5 |

**Applicability and completion.** For each ID use one of three dispositions in the conceptual review: **Complete** (the applicable design requirements are fully and consistently specified), **Not Applicable** (the responsibility/feature genuinely does not apply, with an explicit reason), or **Incomplete** (a requirement, decision or relationship remains deficient or unresolved). Do not mark an optional but supported feature Not Applicable; specify its enabled and absent modes. Assess GUI, help, internationalisation, HTTP, persistence and lifecycle independently. Where a criterion is partly applicable, identify its inapplicable aspects explicitly and cover the remainder; do not mark the entire criterion Not Applicable. For example, a stateless library can have no persistence, HTTP or screens yet still expose typed results, safe failure semantics, bounded work and applicable message references. Absence from an implementation is not evidence of non-applicability.

Record explicit **Not Applicable — reason** statements in the main record's specification contents or relevant authoritative design sections; group closely related IDs with the same reason where this improves readability. Keep the criterion-by-criterion review matrix in the PR, using `Criterion ID | Disposition | Specification file and section or reason`. Include all 38 identifiers; no blank or omitted dispositions. Do not copy the full criteria list or review history into every specification. For CDC-35 cite the reconciled descriptor/index or the evidenced no-change conclusion; for CDC-36 identify any unresolved item and disposition; for CDC-37 identify the reviewed source revisions and reconciliation outcome (or establish that no implementation exists). Purpose, ownership, encapsulation, functional completeness, public contract coverage, governing compliance, acceptance criteria, descriptor/index, unresolved-item assessment and current-baseline reconciliation always apply. No omission or unapproved material gap is a pass.

A conceptual specification is complete only when every criterion is Complete or justified Not Applicable, governing requirements and existing valid functionality are reconciled, the descriptor and index agree, and no unresolved material decision prevents implementation of the agreed scope. Owner approval remains necessary. Clearly distinguish deferred, separately authorised scope from functionality missing within the agreed scope. A conceptual pass does not assert implemented functionality, passing tests, operational readiness or release approval. Section 7 (inline or in `acceptance-criteria.md`) states the artefact-specific acceptance conditions for implementation completion (G2), independent artefact acceptance (G3) and applicable integrated application acceptance (G4). Identify the applicable gate for each condition, using grouped rows or a gate column where useful. The conceptual review checks that those conditions are sufficient, not that tests have been executed. The development protocol owns gate progression and evidence requirements.

### Mandatory descriptor reconciliation

A conceptual design review is incomplete until the canonical specification set and its `artefact.json` agree. In the same pull request, review and reconcile identity, kind, classification, ownership, design path, public interface identifiers (including applicable native help and internationalisation contributions), required and optional contracts and absence modes, relationships, governing decisions, unresolved relationships, implementation and deployment classifications, and presentation applicability. Preserve existing compatible discovery identifiers; do not add artificial interfaces, resources or dependencies. If no descriptor change is needed, record that conclusion and its basis in the pull request.

Validate the descriptor against the adopted conceptual schema and the governing catalogue, including referenced accepted ADRs and interface owners. Regenerate the architecture index using `scripts/architecture-index.mjs --write` (invoked with Node.js) when its projection changes; verify the generated index and descriptor consistency through the repository checks. Submit the design, applicable descriptor and derived index changes together for owner approval. Keep review evidence in the pull request, not in the conceptual descriptor. This is a conceptual completion condition, not implementation or operational acceptance.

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
| Field name | Conceptual value type | Required, optional or repeated | Semantics, validation, default, scope and applicable classification |

| Relationship | Target model / owner | Cardinality | Integrity and lifecycle rule |
|---|---|---|---|
| Named reference | Model or external authority | Multiplicity and optionality | Reference validation, consistency and correction/deletion behaviour |

For simple public values, the compact `Field | Type | Contents` table is sufficient if it conveys all applicable constraints. For stateful models additionally specify relevant lifecycle transitions and cross-record invariants; do not create empty entity or relationship tables for value-only libraries.

**Functional design**

| Function / state transition | Trigger and preconditions | Behaviour and invariants | Qualified outcome |
|---|---|---|---|
| Stable function or transition | Required inputs and current state | Owned rules and effects | Result or failure |

Use a coherent prose description instead of a table where rules are clearer in prose.

**Public operations**

| Typed operation | Permission | Input → Output |
|---|---|---|
| Intended operation | Permission reference or Not Applicable | Model references and qualified result |

For inline specifications only, a combined `Typed operation | HTTP method and path | Permission | Input → Output` table is permitted where concise. Omit columns where wholly inapplicable. For pure in-process functions without artefact-owned permissions, use `Typed operation | Input → Output`. Caller-owned trust and disclosure constraints remain explicit. When HTTP is split, the public operation is specified once and mapped in the transport table:

| Method and path / protocol operation | Public operation | Transport input / response | Security and failure mapping |
|---|---|---|---|
| Intended mapping | Operation reference | Protocol-specific encoding and status | Permission, error and applicable transport constraints |

**Error definitions**

| Code | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| Stable source code | Defined semantics and normalised category | Qualified outcome, applicable retry advice | Message key, parameters and disclosure rules |

Include source-specific validation/normalisation behaviour, applicable severity and fallback outside the table where shared. Never infer business outcome from an HTTP status or error code alone.

**Security and composition**

| Permission | Purpose / action | Resource and scope | Authority / constraints |
|---|---|---|---|
| Stable permission identifier | Meaning and effect | Permitted resource and tenant scope | Required assurance, approval or other rule |

| Dependency or contribution | Public contract / resource | Required or optional / applicability | Inputs, outputs and absence / failure behaviour |
|---|---|---|---|
| Owner and direction | Interface or declaration reference | Operating mode and condition | Trust, binding and qualified behaviour |

Distinguish data contributions from actual contract requirements; identify scoped infrastructure resources separately from software dependencies.

**Configuration and operational requirements**

| Setting | Type / default | Scope / constraints | Authority and activation |
|---|---|---|---|
| Stable setting identifier | Value type, requirement and default | Valid range, sensitivity, applicability | Who changes it, validation and effective revision |

| Operational concern | Requirement / limit | Failure and recovery behaviour |
|---|---|---|
| Capacity, latency, readiness or other applicable concern | Observable bound or qualified target | Safe degradation, refusal or recovery |

Define shared lifecycle and non-functional conditions once; refer to them in the affected functions.

Include all intended public operations; do not imply HTTP support or IAM grants where they are not required. Describe scope, validation, outcome and failure semantics alongside the table. Conceptual identifiers and types do not establish shipped exports or exact implemented signatures.

**GUI screen definitions**

| Aspect | Requirement |
|---|---|
| Purpose | User task and intended outcome |
| Presentation | Information, controls and qualified states |
| Interaction and behaviour | Workflows, navigation, validation and failure behaviour |
| Public operations | Intended public interfaces used by the screen |
| Permissions | Required access for the screen, fields and actions |
| Help resources | Context/topic references and applicable access constraints |
| Internationalisation resources | Message namespace/key-family references and applicable coverage |

Identify each applicable screen and its default route or embedding surface. Define applicable native help and interface messages even when no GUI is supplied. Apply the Presentation Standard, ADR-0011 and the root resource directory requirements in [Capability Standard §3](standards/capability-standard.md#3-repository-and-documentation). The artefact owns its native help and interface messages; Help owns help discovery and presentation. Keep common workspace requirements in one place.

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

Group conditions by gate where clearer. Legacy inline `Outcome | Acceptance condition` tables remain valid where their gate is made explicit by the surrounding heading or text.

Define conditions rather than test scripts or execution results. Require independent consumption from the owner's root CONTRACT.md, applicable composition limits and real operational providers where required by governing standards. Use proportionate evidence and retain execution results in the designated implementation or acceptance repository.

### Readability and completeness

- Use plain British English, precise domain terminology, short coherent sections and tables where they clarify comparisons or structured requirements. State each requirement once; avoid historical narrative, repetition and speculative features.
- Make ownership and encapsulation explicit: distinguish artefact-owned behaviour from host policy, supplied resources and other owners' public responsibilities. Specify required behaviour and constraints without imposing private implementation detail.
- Cover all applicable approved requirements and reconcile relevant existing implementation functionality during design review. Preserve valid functionality; identify conflicts or unauthorised behaviour for explicit resolution rather than legitimising them by copying code. Implementation may fall short of the approved design, but no gap may be concealed.
- Keep conceptual design, implemented public contracts, detailed technical specifications and verification evidence distinct. Do not copy live contracts or claim implemented behaviour. Maintain consistency with the conceptual descriptor and governing decisions.
- Apply the specification-set review and change control above; no bulk migration, descriptor schema change or implementation migration is required solely by the format.

## Implementation profiles

For automated composition, applicable implementation artefacts expose documented versioned public declarations of their actual contracts, dependencies, entry points, lifecycle requirements and enabled contributions under ADR-0012 §2b and the [Composition Standard](standards/composition-standard.md). Record the actual version and public export or resource location, applicable feature/mode, required context and absence behaviour where relevant. Reuse the existing implementation profile, capability manifests, package exports, infrastructure requirements and common resource contribution envelope wherever they can express the requirement. Supplementary public declarations must be documented and versioned; changes to shared schemas and migration of existing manifests remain separately approved. Do not populate conceptual descriptors with shipped symbols, runtime settings, secret values or deployment state. Stateless direct-use libraries remain exempt from artificial registration and lifecycle.

Legacy and explicit implementation profiles describe actual public contracts, versions, provider requirements and separate Nuxt extends edges. Independently consumable artefacts publish root CONTRACT.md; package metadata remains authoritative for installation dependencies. Check version compatibility, known required dependencies, optional absence behaviour, repository and contract presence, and the combined acyclic actual dependency graph. Schema validation alone does not establish runtime facts.

Infrastructure-dependent implementation artefacts publish a separate root `infrastructure-requirements.json` conforming to the [resource requirements schema](../schemas/infrastructure-requirements.schema.json), in addition to their existing metadata and public contract. This declares required/optional resource kinds, port identifiers, compatibility and failure behaviour without adding infrastructure nodes to the artefact graph or changing existing descriptor profiles. Conceptual designs identify required data semantics independently of providers; implementation declarations establish the actual supported resource contract. Apply ADR-0012 DEP-01–08. Validate requirements against the selected host environment and real readiness evidence; a descriptor is not a provisioning request or acceptance result.

Existing capability.json and published identifiers remain in force until separately approved compatibility migration and independent consumer verification. Preserve UUID-generator as a legacy published identifier with canonical descriptor ID uuid-generator. Governing architecture and infrastructure documents are retrieved separately from the software artefact index. Discovery never grants access, installs components or proves readiness. Defined, available, installed, configured, operational, enabled and authorised are distinct observations; evidence stays with its owner.
