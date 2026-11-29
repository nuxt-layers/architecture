# Common artefact schema

Conceptual profile adopted under ADR-0019; implementation compatibility migration remains separately gated. Legacy and explicit implementation profiles retain their previous structure; existing capability.json remains unchanged.

Only the six software artefact kinds have artefact descriptors; governing architecture and infrastructure specifications are Markdown documents outside the descriptor inventory. Conceptual descriptors declare intended responsibilities, interface identifiers and public-contract requirements, not implemented package dependencies. A required contract may be supplied through a host port rather than a direct import. Optional requirements specify an absence mode and may be essential for a selected feature. Information exchange, composition and specialisation are distinct from actual implementation dependencies. Missing declared edges do not prove independence. Actual package, runtime/build, Nuxt extension and version compatibility validation belongs to implementation and host acceptance.

The generated [architecture index](../docs/architecture-index.json) is derived from conceptual descriptors. Retrieve the index and relevant descriptor/design record first, then accepted ADRs and actual published contracts as needed. Interface identifiers are conceptual discovery labels, not shipped symbols. Reverse edges are derived, not separately maintained. Unresolved details remain in individual descriptors. Do not edit the index manually.

From the repository root, use Node.js 26:

`node scripts/architecture-index.mjs --write`

`node scripts/architecture-index.mjs --check`

Supply `--governing-root <path>` to verify referenced accepted ADRs from a checkout of the governing repository (automatic after consolidation if docs/decisions exists). The existing [legacy example](artefact.example.json) and actual [conceptual descriptor](../docs/libraries/rich-text/artefact.json) illustrate the two boundaries. Formal JSON Schema conformance is required; implementation migration checks remain separate. No separate fixture directory or package toolchain is needed for conceptual discovery.

Implementation descriptor compatibility migration remains separately gated.

## Infrastructure resource requirements

Applicable implementation repositories publish a root `infrastructure-requirements.json` against the separate [requirements schema](infrastructure-requirements.schema.json); see the [illustrative example](infrastructure-requirements.example.json). This does not migrate legacy or conceptual artefact descriptors. Use a unique requirement ID per artefact, a neutral resource kind, a documented port in the root public contract, compatibility constraints, required/optional status and safe failure behaviour. Optional entries also describe normal absence. Check unique IDs and agreement with the actual port semantics in owner verification; schema validation alone is insufficient. Hosts resolve these requirements against the selected environment in the canonical infrastructure catalogue; never put credentials, concrete endpoints or readiness claims in the requirements file. A selected feature with a necessary resource must declare it as required for that mode. See ADR-0012 DEP-01–08.
