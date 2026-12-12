# Nuxt Layer Standard

**Status:** Normative under ADR-0019.

Apply to any public Nuxt framework contribution in addition to the applicable responsibility standard.

Apply the [Engineering Standard](engineering-standard.md#engineering) and ADR-0009 for source directories. Keep browser-safe contracts separate from server-only SDKs, credentials and privileged code. A framework-independent core with optional Nuxt integration MUST retain explicit standalone exports and supported headless consumption without framework dependencies. One repository and package is the default; justify any separation. Verify standalone compilation and headless consumption. Directory names do not prove independence. Check Nuxt discovery and client bundles for server-internal leakage.

Preserve ADR-0009, ADR-0012 and ADR-0016: headless capability behaviour remains independent of optional presentation; server-side security remains authoritative. Document exported routes, plugins, composables, configuration, registration, precedence, disabling and controlled extends edges where applicable. Hosts own route placement and branding. Never expose private schemas or bypass source authority through Nuxt merging.

Apply [ADR-0012](../decisions/ADR-0012-trivial-composition.md) to all applicable Nuxt contributions for public composition, the complete integration ceiling and independent minimal-host acceptance. Document framework compatibility and verify inherited behaviour, duplicate registrations, optional presentation and absence modes. Apply the [Composition Standard](composition-standard.md) for declarative discovery and registration and ADR-0008 for compatible upgrades. Standard reusable screens, interaction logic and applicable API adapters remain artefact-owned. Existing capability.json remains required for Nuxt capabilities until a migration is formally adopted; an optional Nuxt contribution does not impose that manifest on an infrastructure integration library or adapter governed by ADR-0015.

Apply ADR-0011, [Capability Standard §3](capability-standard.md#3-repository-and-documentation), the [Composition Standard](composition-standard.md#public-resource-contributions) and [Presentation Standard §3.1](presentation-standard.md#31-resource-composition) for resource ownership, contribution and language resolution. Verify Nuxt-specific package discovery, namespace isolation, override precedence and exclusion of protected resources from client bundles. Do not impose Help or a particular content or translation module on contributors.
