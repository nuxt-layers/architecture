# ADR-0013 — Development Toolchain Baseline

**Status:** Proposed amendment to the accepted decision; owner approval required  
**Date:** 2026-10-31  
**Proposed amendment:** 2026-12-01

> **In short:** use the latest stable, supported and mutually compatible toolchain and libraries. Keep exact tested versions reproducible in each repository; do not freeze version numbers in architecture.

## Why

A common, maintained toolchain simplifies integration, reduces security exposure and prevents avoidable compatibility drift. Toolchain versions are implementation choices, not architectural invariants. A capability's development environment is not necessarily the minimum runtime it imposes on a host.

## The decision

1. **Rolling baseline.** Target the latest supported Node.js LTS release, Corepack and pnpm stable releases, and the latest stable mutually compatible versions of Nuxt, Vue, Nitro, Vite, TypeScript, type declarations and supporting libraries where used. Review and adopt compatible major, minor and patch releases; no architectural amendment is needed for routine upgrades. Exclude alpha, beta, release candidate and nightly builds from the default baseline. Where a newer version is incompatible with required tooling, use the newest supported compatible version.
2. **Compatibility, not indiscriminate installation.** Treat the Nuxt/Vue/Nitro/Vite and TypeScript/type-checking stacks as compatibility sets. Honour supported peer and runtime requirements, upstream compatibility guidance and supply-chain/security policy. Let the framework resolve its transitive dependencies; do not force unrelated major versions via overrides or add framework dependencies to framework-independent packages. Prefer bundled type declarations where available; choose compatible external type packages otherwise.
3. **Reproducible implementation.** Declare the actual development Node version and package-manager version in repository tooling and CI, and compatible dependency ranges or exact versions as appropriate. Commit generated lockfiles and use frozen installs for CI. Maintain dependency declarations, lockfiles and build/test setup together. Record actual tested versions and temporary compatibility exceptions in the owning repository or PR, not in this ADR. Keep shared development templates aligned with the accepted baseline.
4. **Continuous maintenance.** Review available stable releases during active development and through automated dependency-update proposals where practical. Promptly address applicable security updates and prevent unnecessary divergence between maintained repositories. Upgrade coherent compatibility sets on focused branches; verify the affected contracts, type checks, builds, tests and consumer integration proportionate to the change. Preserve applicable independent acceptance and security gates; reuse still-valid evidence instead of repeating unaffected checks. A green upgrade in one repository does not certify every consumer. Report concrete incompatibilities, the retained version and a condition for revisiting the exception; a temporary blocker must not become a permanent architectural constraint.
5. **Scope.** Apply the policy to maintained software repositories, nested packages, shared templates, independent test harnesses and consumers according to their actual dependencies. Documentation-only or conceptual repositories need no artificial package manager or application framework. Consumer minimum runtime requirements follow actual supported dependencies and declared compatibility; do not raise them solely to match a development toolchain.
6. **Governance.** ADR-0008 continues to govern internal accepted development revisions. Existing protected-branch, owner approval, security and supply-chain requirements remain in force. CI must honour organisation Actions restrictions, including full SHA pins for permitted actions. Never weaken verification or bypass security controls merely to adopt a newer version.

## Adopting it

Identify actual toolchains and package manifests in maintained repositories, including workspaces, examples and test applications. Establish a compatible current development set using authoritative upstream release and compatibility information, then update and verify shared templates, active providers and affected consumers in dependency order. Continue normal capability development and resolve unrelated upgrades separately when appropriate. Refresh toolchain records and lockfiles as part of maintenance, not through edits to this ADR.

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
