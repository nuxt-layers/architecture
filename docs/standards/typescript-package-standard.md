# TypeScript Package Standard

**Status:** Normative under ADR-0019.

Framework-independent packages expose explicitly documented public exports, types, supported runtimes, failure behaviour, dependencies and a self-contained contract. No artificial Nuxt host or dependency is required. If an artefact provides optional Nuxt integration or presentation under ADR-0009, retain independent compiled exports and supported runtime compatibility, with optional framework and UI dependencies and explicit Nuxt entry points. Prove a clean headless consumer installs and executes without Nuxt, Nitro or Vue; verify the optional Nuxt contribution separately under the Nuxt Layer Standard. The presence of standard Nuxt directories does not alter the core classification. Apply the Capability Standard when the package owns capability behaviour.

## Package dependency ownership and composition versions

Apply ADR-0008 and ADR-0013. Declare private runtime implementation packages as dependencies; do not shift them to hosts merely for deduplication. Use peer dependencies for genuinely host-supplied imported packages and shared runtime singletons where compatibility requires one selected instance; declare compatible ranges. Optional peers must be genuinely optional for the selected mode and use the package manager's optional-peer metadata where applicable. Development-only build and verification packages belong to development dependencies. Independently verify the required peers with a compatible consumer or development environment.

A public port injected by composition does not itself require an imported provider package; declare the actual functional contract and supported versions separately. Use public canonical contract exports or focused contract packages under the Information architecture; do not introduce implementation imports solely to obtain types. Host applications resolve the selected artefacts and shared packages, record exact resolution in a genuine package-manager lockfile and verify peer constraints, actual public contracts, runtime compatibility and selected operating modes. Overrides require justification and verification; they must not conceal incompatible peers or unsupported public contracts. Private dependency versions remain the owning package's responsibility. Verify upgrades and affected consumers under ADR-0008; do not introduce blanket peer conversion or forced uniform versions.

Apply the [Engineering Standard](engineering-standard.md#engineering) and ADR-0009 for source directories. Preserve explicit compiled exports and independent Node/browser consumption where supported.

| Subtype | Requirements |
|---|---|
| Capability service | One composition entry point, owned invariants and persistence where needed, independent consumer and integration acceptance; 50-line capability-specific integration ceiling |
| Stateless library | Direct exports, no owned durable records or provider lifecycle, deterministic behaviour where applicable, unit and independent consumer tests |
| Infrastructure integration library or adapter | Explicit configuration, provider lifecycle and behaviour on failure, acceptance using real providers, and no transfer of domain authority |

Apply the root resource directory requirements of [ADR-0011 §9](../decisions/ADR-0011-content-rich-text-help-and-internationalisation.md#9-resource-directories-and-composition) and [Capability Standard §3](capability-standard.md#3-repository-and-documentation) to applicable help and internationalisation resources, even for packages without Nuxt. Distribute applicable resources through documented public contributions; keep headless execution independent of resource presentation. Apply ADR-0015 to the appropriate subtype. Separate deployment requires justification; a TypeScript service need not be a microservice. Document security, supported Node/browser runtimes and compatibility as applicable.
