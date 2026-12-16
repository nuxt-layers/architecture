# Nuxt Layers Architecture

> **Summary:** The authoritative platform architecture, governing rules and approved conceptual designs. Implementation repositories own their public contracts and technical specifications.

> **AI-driven development.** Nuxt Layers is an experimental open-source initiative that develops software with AI under human direction. The project owner decides requirements, governance, acceptance and releases. All contributions meet the same standards. See [Contributing](CONTRIBUTING.md).

Machine-assisted development follows [ADR-0021 — Outcome-directed machine-assisted development](docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md) and the root [machine-facing instructions](AGENTS.md).

## Principles

The [Architecture Standard](docs/standards/architecture-standard.md) defines the rules that apply across the platform. Apply the relevant [Security](docs/standards/security-standard.md), [Privacy](docs/standards/privacy-standard.md), [Identity and Access](docs/standards/identity-and-access-standard.md) and [Presentation](docs/standards/presentation-standard.md) requirements. Applications compose independently consumable artefacts through public contracts.

## Document responsibilities

| Location | Authoritative content |
|---|---|
| `docs/architecture/` | Current platform models, structural relationships, shared operating behaviour and explicit unresolved architectural choices. |
| `docs/decisions/` | Current accepted architectural choices, binding constraints, compatibility requirements, unresolved choices and references to the authoritative detailed requirements. |
| `docs/standards/` | Current mandatory, applicable and verifiable requirements. The Architecture Standard defines platform-wide rules. |
| [Artefact definition](docs/artefact-definition.md) | The common conceptual design format, completeness gate and descriptor requirements. |
| Conceptual artefact specifications | Artefact-specific purpose, functionality, boundaries and acceptance conditions in one canonical record per artefact. |

Each requirement has one authoritative document. Reference it elsewhere instead of restating it. Accepted decisions retain their authority; a provisional model or proposal does not become normative through relocation or wording changes. Git history and PRs preserve superseded text, rationale, alternatives and approval evidence. Current governing documents state the operative architecture only; they do not accumulate amendment histories, review notes or implementation-progress evidence.

## Which document wins

Where documents conflict, authority descends in this order:

1. an accepted Architecture Decision Record, for the decision it settles;
2. the [Architecture](docs/standards/architecture-standard.md) overview;
3. the [Capability Standard](docs/standards/capability-standard.md);
4. the applicable specialist standards, including identity, security, privacy, presentation, engineering, composition and implementation-specific requirements;
5. approved architectural models within their approved scope, subject to the governing decisions and standards;
6. approved conceptual artefact designs, for intended responsibilities and boundaries;
7. owner-maintained public contracts and technical specifications, for intended integration where explicitly marked as target, and supported integration and implementation detail where implemented;
8. implementation and verification evidence, for actual behaviour, not architectural authority.

Reconcile conflicts between conceptual intent and implemented contracts; consumers use the published public contract, distinguishing target interfaces from implemented and accepted behaviour under ADR-0012.

## Where things live

This repository holds governing architecture and approved conceptual designs. Each implementation repository owns its root `CONTRACT.md`, detailed technical specifications and implementation. Suite implementation processes stay with the integration owner. Only software artefacts have conceptual artefact descriptors; governing architecture and infrastructure specifications remain Markdown documents. Conceptual descriptors and generated indexes help developers and tools find the relevant designs ([ADR-0004](docs/decisions/ADR-0004-documentation-placement.md)). External references and their revision status are recorded in [Resources](RESOURCES.md). Only reviewed, accessible revisions may establish authority. Development plans, progress and implementation verification evidence remain outside this repository ([ADR-0010](docs/decisions/ADR-0010-documentation-style.md)).

## Documents

| Document | Covers |
|---|---|
| [Platform Charter](docs/platform-charter.md) | The platform's purpose, vision, principles and strategic objectives |
| [Architecture](docs/standards/architecture-standard.md) | The model, invariants, deployment, routes, security and privacy in brief |
| [Application Composition](docs/architecture/application-composition.md) | Host assembly and source-owner boundaries |
| [Artefact Discovery](docs/architecture/artefact-discovery.md) | Conceptual inventory, dependency resolution and composition planning |
| [Responsibility Boundaries](docs/architecture/responsibility-boundaries.md) | Cross-artefact ownership and authority allocations |
| [Installation Architecture](docs/architecture/installation-architecture.md) | Exclusive environments, security domains, provisioning and federation |
| [Information architecture](docs/architecture/information.md) | Common information models, contracts, resource contributions, shared discovery and runtime representations |
| [Persistence](docs/architecture/persistence.md) | Ownership, shared infrastructure and published database read interfaces |
| [Capability Standard](docs/standards/capability-standard.md) | Capabilities, implementations, repositories, contracts, manifests, testing and consumption |
| [Identity and Access](docs/standards/identity-and-access-standard.md) | Identity, groups, memberships, ownership and authorisation |
| [Security](docs/standards/security-standard.md) | The security baseline and data-store controls |
| [Privacy](docs/standards/privacy-standard.md) | Data protection by design |
| [Presentation, Internationalisation and Accessibility](docs/standards/presentation-standard.md) | Design tokens, languages, WCAG and the screen checklist |
| [Artefact Catalogue](docs/catalogue.md) | Software artefacts and separate governing/operational specifications |
| [Architecture index](docs/architecture-index.json) | Machine-readable list of artefacts and relationships |
| [Artefact definition](docs/artefact-definition.md) | Common schema, standard design document formats, conceptual/implementation boundaries and mandatory completeness criteria |
| [Common Engineering Standard](docs/standards/engineering-standard.md) | Cross-artefact engineering requirements |
| [Nuxt Layer Standard](docs/standards/nuxt-layer-standard.md) | Nuxt-specific requirements |
| [Composition Standard](docs/standards/composition-standard.md) | Host assembly requirements |
| [TypeScript Package Standard](docs/standards/typescript-package-standard.md) | Package-specific requirements |
| [Decisions](docs/decisions/) | Accepted architectural decisions and applicable constraints |
| [Resources](RESOURCES.md) | External references, including entries requiring review |

## Repository guidance

| Document | Purpose |
|---|---|
| [AGENTS.md](AGENTS.md) | Entry point for machine-assisted work |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Development, verification and acceptance process |
| [SECURITY.md](SECURITY.md) | Private reporting of security concerns |
| [LICENSE](LICENSE) | Licence terms |

See [ADR-0010](docs/decisions/ADR-0010-documentation-style.md) for documentation rules and change history.
