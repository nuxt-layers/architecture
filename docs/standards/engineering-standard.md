# Common Engineering Standard

**Status:** Normative under ADR-0019.

All maintained artefacts declare their purpose, public interfaces and boundaries, dependencies, compatibility, applicable security and privacy obligations, and evidence of correct behaviour. Apply all relevant specialist standards together. Accepted ADRs take precedence where requirements conflict.

## Documentation

Keep one current specification per responsibility. Apply ADR-0004 and ADR-0010 for authority, current-state documentation and evidence placement. Keep active implementation plans outside the architecture repository. Distinguish conceptual approval from implemented and verified behaviour. Retain required legal, security, operational and audit records; the documentation rule does not override retention.

Use plain British English, short sections and concise contracts. Independently consumable artefacts publish a root CONTRACT.md in their owning implementation repository and a validated artefact.json after descriptor migration is approved. A contract is sufficient for consumption without private source. Package metadata is authoritative for installation dependencies; the artefact descriptor declares architectural relationships.

All six software artefact types MUST follow the required conceptual design format in the [Artefact Definition](../artefact-definition.md#conceptual-design-specification), including its [mandatory completeness criteria](../artefact-definition.md#conceptual-design-completeness-criteria), under ADR-0010. Implementation repositories MUST follow the applicable root resource directory requirements in [ADR-0011 §9](../decisions/ADR-0011-content-rich-text-help-and-internationalisation.md#9-resource-directories-and-composition) and the [Capability Standard §3](capability-standard.md#3-repository-and-documentation), regardless of framework or artefact type. Do not create empty resource directories or impose presentation dependencies on headless code.

## Engineering

All software artefacts MUST use the applicable source directories, including standalone TypeScript libraries:

| Directory | Responsibility |
|---|---|
| `app/` | Client-specific functions, services, components and presentation |
| `server/` | Server-only libraries, services, adapters and endpoints |
| `shared/` | Environment-independent, browser-safe services, utilities, contracts, schemas and types |

Use only necessary directories. No alternative or parallel `src/` source tree. Generated distribution output may use a separate directory. The convention does not require Nuxt, framework configuration or an artificial host. Apply ADR-0009 and the specialist standards.

Declare public dependencies and prevent cycles. Use supported toolchains, protected branches, pull requests, reproducible CI and compatible accepted development baselines under ADR-0008 and ADR-0013. Test public behaviour, independent consumption, compatibility, security and operational failure modes proportionate to risk. Prefer permissively licensed maintained dependencies; avoid unnecessary repositories and frameworks. Apply existing Security, Privacy and Presentation standards where relevant. Document performance requirements and verify them at appropriate boundaries.
