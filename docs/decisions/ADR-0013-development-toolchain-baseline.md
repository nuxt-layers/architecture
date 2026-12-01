# ADR-0013 — Development Toolchain Baseline

**Status:** Accepted  
**Date:** 2026-10-31  
**Amended:** 2026-12-01 — rolling baseline and host-owned toolchain

> **In short:** the canonical application template defines the rolling stable shared toolchain; host applications own framework resolution, and artefacts declare compatibility and own their specific dependencies. Keep tested versions reproducible without freezing them in architecture.

## Why

A common, maintained toolchain simplifies integration, reduces security exposure and prevents avoidable compatibility drift. Toolchain versions are implementation choices, not architectural invariants. A capability's development environment is not necessarily the minimum runtime it imposes on a host.

## The decision

1. **Rolling baseline.** Target the latest supported Node.js LTS release, Corepack and pnpm stable releases, and the latest stable mutually compatible versions of Nuxt, Vue, Nitro, Vite, TypeScript, type declarations and supporting libraries where used. Review and adopt compatible major, minor and patch releases; no architectural amendment is needed for routine upgrades. Exclude alpha, beta, release candidate and nightly builds from the default baseline. Where a newer version is incompatible with required tooling, use the newest supported compatible version.
2. **Compatibility, not indiscriminate installation.** Treat the Nuxt/Vue/Nitro/Vite and TypeScript/type-checking stacks as compatibility sets. Honour supported peer and runtime requirements, upstream compatibility guidance and supply-chain/security policy. Let the framework resolve its transitive dependencies; do not force unrelated major versions via overrides or add framework dependencies to framework-independent packages. Prefer bundled type declarations where available; choose compatible external type packages otherwise.
3. **Reproducible implementation.** Declare the actual development Node version and package-manager version in repository tooling and CI, and compatible dependency ranges or exact versions as appropriate. Commit generated lockfiles and use frozen installs for CI. Maintain dependency declarations, lockfiles and build/test setup together. Record actual tested versions and temporary compatibility exceptions in the owning repository or PR, not in this ADR. Keep shared development templates aligned with the accepted baseline.
4. **Continuous maintenance.** Review available stable releases during active development and through automated dependency-update proposals where practical. Promptly address applicable security updates and prevent unnecessary divergence between maintained repositories. Upgrade coherent compatibility sets on focused branches; verify the affected contracts, type checks, builds, tests and consumer integration proportionate to the change. Preserve applicable independent acceptance and security gates; reuse still-valid evidence instead of repeating unaffected checks. A green upgrade in one repository does not certify every consumer. Report concrete incompatibilities, the retained version and a condition for revisiting the exception; a temporary blocker must not become a permanent architectural constraint.
5. **Scope.** Apply the policy to maintained software repositories, nested packages, shared templates, independent test harnesses and consumers according to their actual dependencies. Documentation-only or conceptual repositories need no artificial package manager or application framework. Consumer minimum runtime requirements follow actual supported dependencies and declared compatibility; do not raise them solely to match a development toolchain.
6. **Governance.** ADR-0008 continues to govern internal accepted development revisions. Existing protected-branch, owner approval, security and supply-chain requirements remain in force. CI must honour organisation Actions restrictions, including full SHA pins for permitted actions. Never weaken verification or bypass security controls merely to adopt a newer version.

7. **Canonical baseline authority.** The maintained `nuxt-layers-test/application-test-template` repository is the reference application toolchain. Its machine-readable baseline identifies the selected Node.js, Corepack, pnpm, Nuxt, Vue, TypeScript and associated tooling versions, and the framework-managed Nitro and Vite resolutions verified by its lockfile. Version selection is maintained there, not independently prescribed by every artefact or by architecture. Its accepted revision is the source for synchronising applicable development templates, test hosts and consuming applications. A template is a source of configuration, not an additional runtime dependency.
8. **Host-owned framework.** Each composed Nuxt host owns its application runtime, framework installation and build toolchain. Nuxt, Vue and Vue Router are supplied by the host as applicable; Nitro and Vite follow the compatible framework resolution. A layer declares the framework packages it directly requires through supported peer compatibility ranges, with development-only installations where needed for its own checks. Do not bundle a separate framework runtime or independently select competing framework versions. A host records its actual resolved graph in its own lockfile. Where a layer directly imports a framework API or subpackage, declare that dependency explicitly using the appropriate supported mechanism; do not rely on accidental hoisting or undeclared access to host packages.
9. **Artefact-owned dependencies.** Each artefact declares its own direct capability-specific runtime libraries, optional integrations, supported runtime engines and required development dependencies. Do not move arbitrary runtime dependencies to the host solely to deduplicate versions. Use peer dependencies for genuinely shared host-supplied packages, including framework singletons where required. Independent unit, type, build and contract tests remain possible; use a baseline-aligned development environment or independent consumer host as appropriate. Framework-independent libraries do not depend on a Nuxt application or template at runtime and consume only the applicable Node/TypeScript/package-manager baseline.
10. **Propagation.** The artefact template defines packaging conventions and consumes applicable baseline values; independent acceptance hosts and application templates adopt the canonical baseline. Provide lightweight machine-readable synchronisation and drift verification, using an identified accepted baseline revision and the repository's real dependency declarations. Update manifests, development setup, CI and generated lockfiles together, in dependency order. Do not assume GitHub template creation automatically propagates changes. An approved baseline upgrade does not prove compatibility of untested consumers; record any concrete compatibility exception and revisit it when resolved.

## Adopting it

Identify actual toolchains and package manifests in maintained repositories, including workspaces, examples and test applications. Establish a compatible current development set using authoritative upstream release and compatibility information, record it in the reference application template, then synchronise and verify the artefact template, active providers and affected consumer hosts in dependency order. Continue normal capability development and resolve unrelated upgrades separately when appropriate. Refresh toolchain records and lockfiles as part of maintenance, not through edits to this ADR.

## What follows

| Gains | Costs |
|---|---|
| Supported, consistent and current development tooling | Compatibility needs verification as releases evolve |
| Fewer obsolete dependencies and avoidable integration conflicts | Maintenance across multiple repositories |
| Architecture remains independent of transient version numbers | Temporary exceptions must be visible and revisited |

## Guardrails

- Do not weaken security or change public contracts silently to complete a tooling migration.
- Maintain consumer compatibility only where explicitly declared and tested.
- Do not equate a latest release tag or permissive peer range with demonstrated compatibility.
- Do not upgrade an unsupported prerelease or invent a lockfile to satisfy this policy.
