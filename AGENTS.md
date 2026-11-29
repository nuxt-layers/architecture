# Machine-assisted development instructions

The governing architecture is the accepted master revision of `nuxt-layers/architecture`. Before performing an authorised development task, retrieve and apply:

- [Architecture authority and document hierarchy](README.md).
- [ADR-0021 — Outcome-directed machine-assisted development](docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md).
- [Governing development protocol](CONTRIBUTING.md).

Apply the relevant accepted ADRs, standards, approved design and actual public contracts identified by the development protocol. The ADR is the canonical source of outcome-directed behavioural requirements. Do not substitute a summary for retrieval of the governing text.

These instructions do not grant additional authority or override platform, security, verification or owner acceptance requirements. When working in a participating implementation repository, use its existing link to the canonical development protocol and retrieve the current governing revision.

## Infrastructure-dependent development

When an authorised artefact development task requires infrastructure resources, retrieve the [canonical infrastructure catalogue](https://github.com/nuxt-layers/infrastructure/blob/master/infrastructure.json) from the accepted infrastructure revision, together with its [catalogue schema](https://github.com/nuxt-layers/infrastructure/blob/master/infrastructure.schema.json). Resolve the intended environment and retrieve its referenced discovery manifest, connection schemas, public contract and applicable acceptance gates at that same revision.

Use these resource descriptors to inform the artefact's declared infrastructure requirements and host composition. Do not infer connection settings for uncatalogued environments, treat declared availability as verified readiness, or retrieve live secrets into development prompts, source control or diagnostics. Infrastructure provisioning remains an authorised host/operator responsibility; artefacts consume scoped host-supplied connections through their public provider-neutral contracts.

If the required catalogue, resource or applicable contract is missing, superseded or incompatible, identify the specific gap and continue independent authorised development where possible. Do not silently invent a provider contract or modify infrastructure solely to bypass an acceptance gate.
