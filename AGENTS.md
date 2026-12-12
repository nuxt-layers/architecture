# Machine-assisted development instructions

Before working on Nuxt Layers, retrieve the current accepted `master` revision of `nuxt-layers/architecture` and apply:

- [README.md](README.md): architectural authority and document hierarchy.
- [ADR-0021](docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md): how to carry out authorised machine-assisted work.
- [CONTRIBUTING.md](CONTRIBUTING.md): the development process and four acceptance gates.

Follow the applicable accepted decisions, standards, approved conceptual design and actual public contracts. Retrieve the governing documents themselves; do not rely on summaries or previous conversations.

These instructions do not authorise additional scope, changes to accepted architecture, execution of tests or builds, or protected-branch merges. Participating implementation repositories use the canonical development process rather than duplicating it.

## Infrastructure-dependent development

Apply [ADR-0012 DEP-01–08](docs/decisions/ADR-0012-trivial-composition.md#mandatory-dependencies-and-provider-neutrality-29-november-2026) and the [infrastructure requirements in the development process](CONTRIBUTING.md#3-define-the-implementation-specification). Retrieve the current infrastructure catalogue, selected environment's public contract and applicable acceptance requirements as specified there. Do not omit required persistence or substitute test data or providers for operational functionality.

If a required provider, contract or resource is missing or unsafe, refuse affected operations, report the specific gap and continue independent authorised work where possible.
