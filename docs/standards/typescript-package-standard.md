# TypeScript Package Standard

**Status:** Normative under ADR-0019.

Framework-independent packages expose deliberate public exports, types, supported runtimes, failure behaviour, dependencies and a self-contained contract. No artificial Nuxt host or dependency is required. If an artefact provides optional Nuxt integration or presentation under ADR-0009, retain independent compiled exports and supported runtime compatibility, with optional framework and UI dependencies and explicit Nuxt entry points. Prove a clean headless consumer installs and executes without Nuxt, Nitro or Vue; verify the optional Nuxt contribution separately under the Nuxt Layer Standard. The presence of standard Nuxt directories does not alter the core classification. Apply the Capability Standard when the package owns capability behaviour.

All software artefacts MUST use the standard `app/`, `server/` and `shared/` source directory convention where applicable, including standalone TypeScript libraries. Use `app/` for client-specific functions, services, components and presentation; `server/` for server-only TypeScript libraries, services, adapters and endpoints; and `shared/` for environment-independent, browser-safe services, utilities, contracts, schemas and types. Do not use a parallel or alternative `src/` source tree. Use only necessary directories. Generated distributable output may occupy a separate directory. This convention does not require Nuxt dependencies, configuration or an artificial host. Apply ADR-0009 to source placement. Preserve explicit compiled exports and independent Node/browser consumption where supported.

| Subtype | Requirements |
|---|---|
| Capability service | One composition entry point, owned invariants and persistence where needed, independent consumer and integration acceptance; 50-line capability-specific integration ceiling |
| Stateless library | Direct exports, no owned durable records or provider lifecycle, deterministic behaviour where applicable, unit and independent consumer tests |
| Infrastructure integration library or adapter | Explicit configuration, provider lifecycle and failure semantics, real-provider acceptance, no transferred domain authority |

Apply the root resource directory requirements of [ADR-0011 §9](../decisions/ADR-0011-content-rich-text-help-and-internationalisation.md#9-resource-directories-and-composition) and [Capability Standard §3](capability-standard.md#3-repository-and-documentation) to applicable help and internationalisation resources, even for packages without Nuxt. Distribute applicable resources through documented public contributions; keep headless execution independent of resource presentation. Apply ADR-0015 to the appropriate subtype. Separate deployment requires justification; a TypeScript service need not be a microservice. Document security, supported Node/browser runtimes and compatibility as applicable.
