# Machine-assisted development instructions

The governing architecture is the accepted master revision of `nuxt-layers/architecture`. Before performing an authorised development task, retrieve and apply:

- [Architecture authority and document hierarchy](README.md).
- [ADR-0021 — Outcome-directed machine-assisted development](docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md).
- [Governing development protocol](CONTRIBUTING.md).

Apply the relevant accepted ADRs, standards, approved design and actual public contracts identified by the development protocol. The ADR is the canonical source of outcome-directed behavioural requirements. Do not substitute a summary for retrieval of the governing text.

These instructions do not grant additional authority or override platform, security, verification or owner acceptance requirements. When working in a participating implementation repository, use its existing link to the canonical development protocol and retrieve the current governing revision.

## Infrastructure-dependent development

Retrieve and apply [ADR-0012 DEP-01–08](docs/decisions/ADR-0012-trivial-composition.md#mandatory-dependencies-and-provider-neutrality-29-november-2026). Do not interpret independent reuse, headless operation or provider neutrality as permission to omit a required data layer. Declare required resources, consume the provisioned backend in integrated development, and distinguish isolated fixtures from real-provider acceptance. For a required missing or unsafe dependency, fail affected operations safely and report the gap; do not silently substitute an ephemeral store or invent data for a GUI.

When an authorised artefact development task requires infrastructure resources, retrieve the [canonical infrastructure catalogue](https://github.com/nuxt-layers/infrastructure/blob/master/infrastructure.json) from the accepted infrastructure revision, together with its [catalogue schema](https://github.com/nuxt-layers/infrastructure/blob/master/infrastructure.schema.json). Resolve the intended environment and retrieve its referenced discovery manifest, connection schemas, public contract and applicable acceptance gates at that same revision.

Use these resource descriptors to inform the artefact's declared infrastructure requirements and host composition. Do not infer connection settings for uncatalogued environments, treat declared availability as verified readiness, or retrieve live secrets into development prompts, source control or diagnostics. Infrastructure provisioning remains an authorised host/operator responsibility; artefacts consume scoped host-supplied connections through their public provider-neutral contracts.

If the required catalogue, resource or applicable contract is missing, superseded or incompatible, identify the specific gap and continue independent authorised development where possible. Do not silently invent a provider contract or modify infrastructure solely to bypass an acceptance gate.

The accepted [Docker Desktop development-readiness milestone](docs/infrastructure/infrastructure/infrastructure-record.md#docker-desktop-development-readiness-29-november-2026) distinguishes infrastructure availability from artefact integration and installation acceptance. For every declared required resource, retrieve its applicable gate IDs from the selected environment's acceptance register, assign them to the responsible owner and carry them into the artefact's implementation and independent consumer acceptance. Include applicable installation-wide gates during host composition. Deferred means not yet accepted, not optional or waived; do not create permanent consumers, configure application backup profiles or onboard deployment tooling before the relevant authorised integration requires them. Reuse applicable accepted infrastructure evidence, but verify current readiness and real-provider behaviour for the artefact. Do not infer production readiness from the local milestone.
