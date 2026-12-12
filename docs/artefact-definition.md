# Artefact definition

The [common schema](../schemas/artefact.schema.json) uses JSON Schema Draft 2020-12 and schema version 1. See [schema guidance](../schemas/README.md). The conceptual profile is adopted for this repository; legacy compatibility is preserved. Implementation descriptor migration remains separately gated.

## Conceptual profile

Each approved conceptual artefact has a stable lowercase kebab-case ID, kind, classification, design record, intended public interface identifiers, contract requirements, relationships, governing decisions and unresolved relationships. Kind, responsibility classification, ownership, implementation and deployment are distinct. The six software artefact kinds are capability, composition, library, presentation, service and adapter (ADR-0019). Governing architecture and infrastructure specifications are not software artefacts and do not have artefact descriptors. A required contract can be fulfilled through a host port; optional requirements identify absence behaviour. Information exchange, specialisation and composition do not establish actual package or runtime dependencies. Interface identifiers are discovery labels, not shipped symbols. Distinguish actual contract requirements from source-owned resource contributions, event publication, subscriptions and host-composed presentation. Record information exchange as such where no artefact-level contract requirement exists; do not reclassify a real dependency to avoid a cycle (ADR-0016). No progress, release, operational status or verification evidence belongs in conceptual descriptors.

The [generated index](architecture-index.json) supports selective retrieval and reverse discovery. Validate unique IDs and interfaces, known relationship targets, design paths and applicable accepted ADRs. Missing declared edges do not prove independence.

## Conceptual design specification

Every software artefact has one canonical conceptual design record alongside its conceptual descriptor. This normative format applies to capabilities, compositions, libraries, presentation artefacts, services and adapters (ADR-0019). Follow ADR-0004 for placement and ADR-0010 for style. The [Logging service record](services/logging/services-record.md) is the reference example, not a source of requirements for other artefacts.

Start with the artefact title and a concise summary of its purpose. Use the seven numbered sections below, in order. Subsections may be tailored to the artefact. Consider every requirement; state why a section or material requirement does not apply rather than introducing artificial functionality. Section 2 may use a more specific functional heading, as in Logging. Section 6 covers presentation where applicable, whether optional or intrinsic to the artefact's purpose, and considers help and internationalisation independently of each other and of presentation.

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

### Mandatory descriptor reconciliation

A conceptual design review is incomplete until the canonical record and its `artefact.json` agree. In the same pull request, review and reconcile identity, kind, classification, ownership, design path, public interface identifiers (including applicable native help and internationalisation contributions), required and optional contracts and absence modes, relationships, governing decisions, unresolved relationships, implementation and deployment classifications, and presentation applicability. Preserve existing compatible discovery identifiers; do not add artificial interfaces, resources or dependencies. If no descriptor change is needed, record that conclusion and its basis in the pull request.

Validate the descriptor against the adopted conceptual schema and the governing catalogue, including referenced accepted ADRs and interface owners. Regenerate the architecture index using `scripts/architecture-index.mjs --write` (invoked with Node.js) when its projection changes; verify the generated index and descriptor consistency through the repository checks. Submit the design, applicable descriptor and derived index changes together for owner approval. Keep review evidence in the pull request, not in the conceptual descriptor. This is a conceptual completion condition, not implementation or operational acceptance.

### Standard tables

Use the following column headings where the corresponding information applies. Introduce supporting types and shared rules once and refer to them from the tables.

**Responsibility boundaries**

| Responsibility outside the artefact | Owner |
|---|---|
| Excluded responsibility | Responsible artefact or host |

**Public information models**

| Field | Type | Contents |
|---|---|---|
| Field name | Intended value type | Meaning, authority and applicable constraints |

**Public operations**

| Typed operation | HTTP method and path | Permission | Input → Output |
|---|---|---|---|
| Intended operation | Mapping or not applicable | Required authority or not applicable | Intended input and qualified output |

For an artefact whose public operations are entirely in-process and have no artefact-owned permission requirements, use the simplified table below. Omit the HTTP column when no HTTP interface exists and the Permission column when no artefact-owned permission applies. Retain applicable columns for mixed interfaces; mark individual inapplicable cells only where needed. Caller-owned trust and disclosure constraints remain explicit in the operation inputs or accompanying rules.

| Typed operation | Input → Output |
|---|---|
| Intended operation | Intended input and qualified output |

Include all intended public operations; do not imply HTTP support or IAM grants where they are not required. Describe scope, validation, outcome and failure semantics alongside the table. Conceptual identifiers and types do not establish shipped exports or exact implemented signatures.

**GUI screen definitions**

| Aspect | Requirement |
|---|---|
| Purpose | User task and intended outcome |
| Presentation | Information, controls and qualified states |
| Interaction and behaviour | Workflows, navigation, validation and failure behaviour |
| Public operations | Intended public interfaces used by the screen |
| Permissions | Required access for the screen, fields and actions |
| Help resources | Stable contextual identifiers, topics and applicable access constraints |
| Internationalisation resources | Message namespaces, coverage and accessible wording |

Identify each applicable screen and its default route or embedding surface. Define applicable native help and interface messages even when no GUI is supplied. Apply the Presentation Standard, ADR-0011 and the root resource directory requirements in [Capability Standard §3](standards/capability-standard.md#3-repository-and-documentation). The artefact owns its native help and interface messages; Help owns help discovery and presentation. Keep common workspace requirements in one place.

**Acceptance criteria**

| Outcome | Acceptance condition |
|---|---|
| Required outcome | Observable condition demonstrating the requirement |

Define conditions rather than test scripts or execution results. Require independent consumption from the owner's root CONTRACT.md, applicable composition limits and real operational providers where required by governing standards. Use proportionate evidence and retain execution results in the designated implementation or acceptance repository.

### Readability and completeness

- Use plain British English, precise domain terminology, short coherent sections and tables where they clarify comparisons or structured requirements. State each requirement once; avoid historical narrative, repetition and speculative features.
- Make ownership and encapsulation explicit: distinguish artefact-owned behaviour from host policy, supplied resources and other owners' public responsibilities. Specify required behaviour and constraints without imposing private implementation detail.
- Cover all applicable approved requirements and reconcile relevant existing implementation functionality during design review. Preserve valid functionality; identify conflicts or unauthorised behaviour for explicit resolution rather than legitimising them by copying code. Implementation may fall short of the approved design, but no gap may be concealed.
- Keep conceptual design, implemented public contracts, detailed technical specifications and verification evidence distinct. Do not copy live contracts or claim implemented behaviour. Maintain consistency with the conceptual descriptor and governing decisions.
- Apply the format to new designs and progressively to existing designs during substantive review. No bulk migration, descriptor schema change or implementation migration is required solely by this format.

## Implementation profiles

For automated composition, applicable implementation artefacts expose documented versioned public declarations of their actual contracts, dependencies, entry points, lifecycle requirements and enabled contributions under ADR-0012 §2b and the [Composition Standard](standards/composition-standard.md). Record the actual version and public export or resource location, applicable feature/mode, required context and absence behaviour where relevant. Reuse the existing implementation profile, capability manifests, package exports, infrastructure requirements and common resource contribution envelope wherever they can express the requirement. Supplementary public declarations must be documented and versioned; changes to shared schemas and migration of existing manifests remain separately approved. Do not populate conceptual descriptors with shipped symbols, runtime settings, secret values or deployment state. Stateless direct-use libraries remain exempt from artificial registration and lifecycle.

Legacy and explicit implementation profiles describe actual public contracts, versions, provider requirements and separate Nuxt extends edges. Independently consumable artefacts publish root CONTRACT.md; package metadata remains authoritative for installation dependencies. Check version compatibility, known required dependencies, optional absence behaviour, repository and contract presence, and the combined acyclic actual dependency graph. Schema validation alone does not establish runtime facts.

Infrastructure-dependent implementation artefacts publish a separate root `infrastructure-requirements.json` conforming to the [resource requirements schema](../schemas/infrastructure-requirements.schema.json), in addition to their existing metadata and public contract. This declares required/optional resource kinds, port identifiers, compatibility and failure behaviour without adding infrastructure nodes to the artefact graph or changing existing descriptor profiles. Conceptual designs identify required data semantics independently of providers; implementation declarations establish the actual supported resource contract. Apply ADR-0012 DEP-01–08. Validate requirements against the selected host environment and real readiness evidence; a descriptor is not a provisioning request or acceptance result.

Existing capability.json and published identifiers remain in force until separately approved compatibility migration and independent consumer verification. Preserve UUID-generator as a legacy published identifier with canonical descriptor ID uuid-generator. Governing architecture and infrastructure documents are retrieved separately from the software artefact index. Discovery never grants access, installs components or proves readiness. Defined, available, installed, configured, operational, enabled and authorised are distinct observations; evidence stays with its owner.
