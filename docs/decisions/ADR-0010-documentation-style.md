# ADR-0010 — Documentation Style

**Status:** Accepted  

> **Summary:** Write concise, clear documentation that remains accurate as the software evolves. Keep changing versions, status and reviewed external references in their designated files.

## The decision

Every document in the ecosystem follows these rules:

| Rule | In practice |
|---|---|
| **Summary first** | Begin substantial documents with a brief **Summary** stating their purpose or main conclusion; omit it when the document is already sufficiently short |
| **Brevity** | Cut every word that does not change the meaning |
| **Plain language** | Use natural British English. Explain necessary specialist terms where they first appear; avoid invented jargon and compressed phrases that obscure meaning |
| **Say it once** | Every rule a reader needs is stated once, in one place; elsewhere, link to it |
| **Principles first** | State general requirements in terms of responsibilities; use named artefacts only within the exceptions in [ADR-0004 §4](ADR-0004-documentation-placement.md#the-decision). Examples must not create unstated dependencies or duplicate specifications |
| **Short sections** | One subject under each heading; one principal requirement per paragraph. State the principle before its constraints. |
| **Tables for comparisons** | Options, owners, gains and costs side by side |
| **Lists for steps and sets** | Numbered for order, bullets otherwise |
| **Bold for key terms** | Sparingly, so the eye can scan |
| **British spelling** | Throughout |

An ADR states its current accepted decision, applicable constraints, necessary adoption or compatibility requirements and unresolved choices. Use a brief summary where useful. Keep historical rationale, rejected alternatives, amendment histories and review evidence in Git and pull requests. Apply ADR-0004 document responsibilities; put detailed mandatory requirements in the owning standard and reference them from the decision. Preserve all still-operative risk treatments, constraints and unresolved scope.

### Documents that stay true

Keeping versions, pins and status up to date across many files costs time and tokens and does nothing for the product. So each repository keeps changing facts in a few files at its root, each with one job; other documentation lives under `docs/` unless ADR-0004 or the applicable standard assigns another location. Schemas, generated indexes, tooling and repository configuration use their designated paths:

| File | Holds | Never holds |
|---|---|---|
| `README.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md` | What the repository is and how to work with it, in general terms. Links only to the repository's own documents | Version numbers, release names, pinned commits, status, plans or links outside the repository, except the single factual target-contract notice described below |
| `RESOURCES.md` | Every accessible external architectural document relied on, one row each, identifying the verified revision or edition reviewed. Project artefacts are linked at their default branch, with no tag, commit or release. Existing imported citations awaiting review remain explicitly unapproved until verified or removed during the relevant design review. Live software dependencies follow ADR-0008. This is the only place external architectural links and verified revisions appear; software dependency resolution follows ADR-0008. In an application, also each hosting and storage provider's region, assurance evidence and date checked ([ADR-0014](ADR-0014-hosting-and-storage-providers.md)) | Anything else |
| `PLAN.md` | Owner-specific implementation work while needed; programme-level progress and sequencing belong in the separate development register and GitHub | Architecture repository plans or status; decision reasoning |
| `CHANGELOG.md` (implementation repositories where applicable) | Major changes, newest first, with dates; formal release versions resume when the release lifecycle is approved | Plans, status, reasoning or links |
| `STORAGE-REGISTER.md` | Actual storage mechanisms owned or caused by the capability, including cookies, browser storage and server stores: purpose, contents, operational essentiality and fallback, retention, scope, controls and consent-relevant facts. Required when storage exists (Privacy §5) | Plans, proposed storage presented as implemented, or jurisdiction-specific legal conclusions |
| `CONTRACT.md` | An independently consumable artefact's concise, self-contained public integration contract, either target or implemented in its owning repository ([ADR-0012](ADR-0012-trivial-composition.md) §6); a suite describes the members it composes without release pins during development | Development plans or duplicated progress tracking; other repositories' release pins, plans or external document links; declare required contract IDs, supported interface versions and compatibility as necessary for consumption; reviewed external references belong in `RESOURCES.md` |
| Conceptual specification and `artefact.json` | Approved intended responsibility, boundaries and relationships in one canonical record; descriptor follows the adopted common schema | Actual development progress, release or operational status, implementation verification evidence or copied live contracts |
| Common schema and generated architecture index | Shared validation vocabulary and derived discovery; schema may define development-status vocabulary for external use | Actual progress values or independent architectural claims in generated views |
| Implementation descriptor | Declared public metadata, distinguishing target from implemented contracts, in the owning implementation repository, subject to approved schema migration | Competing conceptual authority or verification claims unsupported by evidence |

The architecture repository does not maintain a changelog. Git history and pull requests retain its changes and approval evidence. Implementation repository changelogs remain subject to the applicable standards and release policy.

Architectural acceptance criteria and approval status are not implementation verification evidence or development progress. Keep execution evidence in CI and designated acceptance environments. Preserve required legal, security and audit records in their owning systems.

Every other document refers to an external document by its entry in `RESOURCES.md`, with a short note on why, never by its own link. During development, `CONTRACT.md` describes current composition without release pins (ADR-0008). Structured repository identifiers and relative contract or design paths used for discovery are not external reviewed-reference pins; see ADR-0004.

A repository publishing a target contract under ADR-0012 states in `README.md`, in one sentence, that it contains the contract and declarations only, without implementation or release, where that is the actual repository state. Remove the notice when it ceases to be true; `CONTRACT.md` remains the authority for contract status. Do not add implementation plans or progress reporting to the README.

## Conceptual artefact designs

All six artefact types follow the [Artefact Definition](../artefact-definition.md#conceptual-design-specification) and its [completeness criteria](../artefact-definition.md#conceptual-design-completeness-criteria). Cover the seven required subjects in one canonical design record, using proportionate subsections. Do not duplicate definitions or invent functionality.

State Not Applicable with a reason. Optional functionality is not automatically inapplicable. Preserve accepted requirements and distinguish conceptual intent from implemented contracts. Ensure the descriptors and generated index agree with the design before owner approval.

## Adopting it

New documents follow it from the start. Existing conceptual artefact designs adopt the format during their next substantive design review. Review governing documentation as a coherent set when requirements change. Each substantive requirement must have an identifiable purpose, reason, responsible owner, applicable constraints and means of acceptance. These need not be five separate fields or repeated statements; remove unnecessary requirements and challenge material unresolved ones through the appropriate approval process. Rewrite a section as a coherent whole when accumulated amendments obstruct understanding. Read the prose and tables for clarity, precision, natural language, consistent terminology and concision. Check that requirements agree and references are valid. Readability scores and sentence length are supporting evidence, not substitutes for editorial judgement. Keep verification evidence in the reviewing PR, not in the governing documents.
