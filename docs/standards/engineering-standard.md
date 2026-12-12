# Common Engineering Standard

**Status:** Normative under ADR-0019.

All maintained artefacts declare their purpose, public boundary, dependencies, compatibility, applicable security and privacy obligations, and evidence of correct behaviour. Apply the specialised standards cumulatively. Existing accepted ADRs remain authoritative until reconciliation.

## Documentation

Keep one current canonical specification per responsibility. Integrate approved changes into that specification; remove obsolete wording, repeated review notes, superseded proposals and duplicate status narratives. Preserve current constraints, unresolved decisions and required evidence. Use Git commits and pull requests for history, not archive directories or pointer files. Keep active implementation plans only while needed, outside the architecture repository. Documentation ownership and evidence placement follow ADR-0004 and ADR-0010. Do not confuse conceptual approval with implemented or verified behaviour. Retain applicable legal, security, operational and audit records; this is a source documentation rule, not a retention override.

Use plain British English, short sections and concise contracts. Independently consumable artefacts publish a root CONTRACT.md in their owning implementation repository and a validated artefact.json after descriptor migration is approved. A contract is sufficient for consumption without private source. Package metadata is authoritative for installation dependencies; the artefact descriptor declares architectural relationships.

All six software artefact kinds MUST follow the canonical conceptual specification-set format in the [Artefact Definition](../artefact-definition.md#conceptual-design-specification), including its [mandatory completeness criteria](../artefact-definition.md#conceptual-design-completeness-criteria), under ADR-0010. Implementation repositories MUST follow the applicable root resource directory requirements in [ADR-0011 §9](../decisions/ADR-0011-content-rich-text-help-and-internationalisation.md#9-resource-directories-and-composition) and the [Capability Standard §3](capability-standard.md#3-repository-and-documentation), regardless of framework or artefact kind. Do not create empty resource directories or impose presentation dependencies on headless code.

## Engineering

All software artefacts MUST use the standard `app/`, `server/` and `shared/` source directory convention where applicable, including standalone TypeScript libraries. Use `app/` for client-specific functions, services, components and presentation; `server/` for server-only TypeScript libraries, services, adapters and endpoints; and `shared/` for environment-independent, browser-safe services, utilities, contracts, schemas and types. Do not use a parallel or alternative `src/` source tree. Use only necessary directories. Generated distributable output may occupy a separate directory. This convention does not require Nuxt dependencies, configuration or an artificial host. Apply ADR-0009 and the applicable specialised standards.

Declare public dependencies and prevent cycles. Use supported toolchains, protected branches, pull requests, reproducible CI and current accepted development revisions under ADR-0008 and ADR-0013. Test public behaviour, independent consumption, compatibility, security and operational failure modes proportionate to risk. Prefer permissively licensed maintained dependencies; avoid unnecessary repositories and frameworks. Apply existing Security, Privacy and Presentation standards where relevant. Document performance requirements and verify them at appropriate boundaries.
