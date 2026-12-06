# Nuxt Layer Standard

**Status:** Normative under ADR-0019.

Apply to any public Nuxt framework contribution in addition to the applicable responsibility standard.

Use standard Nuxt `app/`, `server/` and `shared/` directories where applicable, as defined in ADR-0009. Keep browser-safe shared contracts separate from server-only SDKs, credentials and privileged operations. An optional Nuxt contribution to a framework-independent artefact MUST be explicitly consumable without changing the core entry points or requiring framework dependencies for headless consumption. One repository and package is the default; justify separate packaging.

Preserve ADR-0009, ADR-0012 and ADR-0016: headless capability behaviour remains independent of optional presentation; server-side security remains authoritative. Document exported routes, plugins, composables, configuration, registration, precedence, disabling and controlled extends edges where applicable. Hosts own route placement and branding. Never expose private schemas or bypass source authority through Nuxt merging.

A Nuxt capability and any Nuxt adapter for a capability retain the 50-line complete capability-specific host integration ceiling, one composition operation and independent minimal-host CI acceptance. Document framework compatibility and test inherited behaviour, duplicate registrations, optional presentation and absence modes. For optional Nuxt contributions to other artefacts, apply the same 50-line artefact-specific integration ceiling, one documented composition operation and independent minimal-host verification. Existing capability.json remains required for Nuxt capabilities until a migration is formally adopted; an optional Nuxt contribution does not impose that manifest on an infrastructure integration library or adapter governed by ADR-0015.
