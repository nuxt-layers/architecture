# ADR-0023 — Pre-implementation contracts and repository declarations

**Status:** Accepted

## Context

Artefact repositories are being prepared before implementation: the public contract is published first so that providers, consumers and test doubles can be reconciled before code exists. Three accepted rules do not accommodate this:

1. [ADR-0010](ADR-0010-documentation-style.md) defines `CONTRACT.md` as the *implemented* public contract and prohibits status in `README.md`. A repository with only a contract cannot state truthfully what it holds without one of these being breached or misread as implemented.
2. The [Capability Standard](../standards/capability-standard.md) requires `capability.json`, and [schema guidance](../../schemas/README.md) keeps that requirement "unchanged", but no schema defines it. Repositories use a de facto shape (`schemaVersion` `"1"`, `name`, `version`, `classification`, `provides`, `requires`, optional `publicExports`, `ports`, `integration`) that does not validate against [artefact.schema.json](../../schemas/artefact.schema.json) in any profile, and provider fields (`interfaces`, unpublished provider contracts) vary.
3. `toolchain.json` is required by [ADR-0013](ADR-0013-development-toolchain-baseline.md) but has no architecture schema; its shape is defined only by Development Tools' implementation, and sync cannot run before a package manifest exists.

## Decision

1. **Target contracts.** A repository may publish `CONTRACT.md` before implementation as a *target contract*. It must state, in its opening status table only, that no implementation, release or verified behaviour exists, and use a pre-release contract version (for example `1.0.0-target`). All other ADR-0010 and ADR-0012 §6 rules apply unchanged. The status line becomes the implemented contract version when the implementation is accepted.
2. **README status exception.** While the contract is a target contract, `README.md` carries one sentence stating that the repository holds the contract and declarations only, with no implementation or release. No other status, version or plan is permitted; the sentence is removed when the implementation is accepted.
3. **capability.json schema.** Architecture publishes [`schemas/capability.schema.json`](../../schemas/capability.schema.json) codifying the de facto shape, with: `provides[].interfaces` (conceptual interface IDs from the artefact descriptor); `requires[].interfaces`; `requires[].contractVersion` allowed to be `null` with `contractStatus: "unpublished"` when the provider has no published contract; and optional `status: "target-contract"`. Existing Nuxt capability layer manifests remain valid. The UI repository's file uses a different, presentation-specific shape and is reconciled when UI next changes its declarations.
4. **toolchain.json schema.** Architecture publishes [`schemas/toolchain.schema.json`](../../schemas/toolchain.schema.json) matching the record produced by Development Tools' sync (`schemaVersion`, `node`, `corepack`, `pnpm`, `dependencies`, `devDependencies`, `frameworkManaged`, `profile`, `source`). Development Tools remains the version authority; the schema governs shape only. The legacy flat `toolchain-baseline.json` record is outside this schema and migrates when next synchronised. Before a package manifest exists, the record may be prepared from the catalogue at a pinned revision for the intended profile and is superseded by the first authorised sync.

## Consequences

- This decision amends ADR-0010 and ADR-0012 §6 only as stated in points 1 and 2; all their other rules remain in force.
- Repository preparation can complete truthfully without implying implementation.
- Declarations become validatable under the [schema guidance](../../schemas/README.md) checks.
- No existing artefact is migrated; a repository adopts the schemas when it next changes its declarations.
