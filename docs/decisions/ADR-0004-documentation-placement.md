# ADR-0004 — Documentation Placement

**Status:** Accepted  

> **Summary:** the architecture repository owns approved conceptual designs and governing rules. Implementation repositories own implemented contracts and technical detail. Development management and implementation verification evidence remain outside the architecture repository.

## The decision

A document lives with whoever is responsible for keeping it true.

| Location | Holds |
|---|---|
| `nuxt-layers/architecture` | Platform principles, standards, ADRs, governing architectural definitions, infrastructure specifications and approved conceptual designs for the six software artefact types, including intended public boundaries, relationships, descriptors and generated indexes of software artefacts. Architectural requirements and acceptance criteria, not execution results or implemented contracts |
| Owning implementation repository, `nuxt-layers/[ARTEFACT-NAME]` | Root `CONTRACT.md` for independently consumable artefacts, implemented descriptors subject to approved migration, implementation, detailed technical specifications, data models, threat models, storage registers and owner-specific processes |
| Owning artefact or application repository, root `docs/`, `help/` and `i18n/` | Developer and maintainer documentation, native user help and its language variants, and interface message catalogues and translations, respectively, where applicable under [ADR-0011 §9](ADR-0011-content-rich-text-help-and-internationalisation.md#9-resource-directories-and-composition). Native resources stay with their source, not in the central conceptual specification |
| Suite or application implementation repository | Implemented composition contracts, wiring, cross-capability implementation processes and deployment-specific specifications; conceptual suite and application architecture remains central |
| Implementation and designated test repositories; CI and acceptance environments | Tests, execution results, implementation verification evidence and acceptance reports |
| Development register, GitHub and implementation `PLAN.md` where needed | Development progress, plans, sequencing decisions and operational delivery management |

1. Accepted ADRs and applicable normative standards govern conceptual designs. Approved conceptual designs govern intended artefact boundaries; implemented public contracts describe actual supported integration. Identify and resolve differences explicitly. Neither a design nor an index proves that a feature is implemented or verified.
2. Each software artefact directory holds one authoritative conceptual specification set and an individual `artefact.json` validated against the common schema. Its existing canonical record is the discovery entry point and owns purpose and responsibility; cohesive companion documents may own distinct subjects under the [Artefact Definition](../artefact-definition.md#modular-specification-documents). The descriptor continues to identify the main record; no parallel specification authority or additional manifest is required. Governing architectural definitions and infrastructure specifications remain separately documented in Markdown without artefact descriptors. Generated software artefact indexes are derived, never independent authority.
3. Actual development status, plans, release and operational status and implementation verification evidence must not be recorded in conceptual descriptors or architecture indexes. A shared schema may define standardised vocabulary for use outside conceptual records.
4. Separate current architecture models, decisions and normative standards according to the [repository document responsibilities and authority hierarchy](../../README.md#document-responsibilities). Each rule has one authoritative document. ADRs record the current accepted architectural choice and any constraints imposed by that decision. Historical rationale, alternatives and amendments remain in Git and pull requests. Detailed mandatory requirements belong in the owning standard unless the decision itself must define them.

   Express general requirements independently of named artefacts wherever possible. Name an artefact only when necessary to establish an accepted ownership allocation, architectural boundary, platform-wide integration requirement or indispensable reference. Architectural models own cross-cutting relationships; the responsible conceptual specification owns artefact-specific functionality, dependencies, interfaces and operating behaviour. Link rather than duplicate.

   If an existing binding requirement cannot yet be relocated to its conceptual specification, retain it in the appropriate architectural model, explicitly identifying its scope, until the affected design is reconciled. Preserve the authority of accepted decisions and explicit unresolved choices; check that relocated requirements and affected references remain correct in the same PR. Follow [ADR-0010](ADR-0010-documentation-style.md).
5. Reviewed external architectural documents are recorded in `RESOURCES.md` at verified immutable revisions. Each implementation repository identifies applicable governing ADRs there. Live software dependencies follow the selected compatible accepted baseline under ADR-0008.
6. Structured discovery may identify repositories, design paths, contract paths and artefact relationships without claiming their availability or recording volatile implementation state. These identifiers are not reviewed external reference pins.
7. Ecosystem rules are not restated in implementation repositories. Moved or removed detail leaves no pointer files; update affected references and retain only accessible reviewed external references.
8. Retrieve the compact architecture index and target main record first, then the applicable specification documents, governing rules and relevant public contracts. For complete conceptual acceptance, account for the entire specification set at one revision. Inspect private implementation only for the target task or a separately justified investigation.

## Adopting it

The conceptual schema applies to this repository. Conceptual records are not implemented contracts. Implementation descriptor migration remains separately gated under ADR-0019.

## Guardrails

- External Markdown references remain restricted to `RESOURCES.md` and reviewed references must be revision-specific.
- The [group model](../standards/identity-and-access-standard.md) remains central under ADR-0003.
- Do not store `CONTRACT.md` files, duplicate implemented public contracts or import implementation evidence into the architecture repository. Implemented public contracts remain in their owning implementation repositories.
- The catalogue and generated architecture index are discovery views, not competing specifications.
