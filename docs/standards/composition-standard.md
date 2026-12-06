# Composition Standard

**Status:** Normative under ADR-0019.

A suite, application or deployment composition selects and connects documented public components. It may be headless, Nuxt-based or declarative. It owns application decisions, route placement and branding where relevant, and justified configuration or technical coordination state, not another capability's domain facts.

Declare required and optional components, provider selection, compatibility, trusted caller context, configuration, dependency edges, entry points, readiness, failure and recovery. Required prerequisites fail closed; optional ones have an explicit absence mode. Bind each declared infrastructure requirement to a scoped, compatible, verified resource using the canonical infrastructure catalogue and the owning consumer contract. Under [ADR-0012 DEP-01–08](../decisions/ADR-0012-trivial-composition.md#mandatory-dependencies-and-provider-neutrality-29-november-2026), a host cannot satisfy a mandatory data port with a test fake in operational or functional acceptance configuration. Keep source-owned authorisation, persistence and business outcomes intact. Cross-capability orchestration must not duplicate authoritative state.

An artefact's optional reusable Nuxt presentation is composed through its documented public entry point, with explicit enablement/absence, trusted host context and route placement. Do not require a host to redraw standard artefact screens solely because the core is framework-independent. The host may replace or omit those screens without affecting headless behaviour. Apply the Nuxt Layer Standard's composition limit and independent verification to that contribution.

Reusable suites expose one documented composition operation; complete applications measure integration complexity. Do not conceal capability-specific wiring or evade ADR-0012. Acceptance proves complete journeys, partial failures, tenant isolation, accessibility where relevant and independent composition from the public contract. Deployment compositions additionally prove operational configuration and recovery.

Operational host compositions own reusable first-start installation orchestration and durable technical lifecycle coordination under [Installation Architecture](../architecture/installation-architecture.md) SEC-10/20. Source owners retain authoritative identity, access, settings and business state. Require safe resumption, closed bootstrap, fail-closed readiness and no circular initialisation dependency. Apply ADR-0012's applicable capability-specific integration ceiling.
