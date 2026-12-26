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

## Test specification and verification

Maintain a current, independently usable test specification in the owning implementation repository's `docs/` or as an identifiable section of its existing technical specification. Use one requirements-to-evidence mapping throughout development and acceptance; do not create a duplicate register. Derive required behaviour from the accepted governing architecture, conceptual design and public contract, not existing code or tests. Record the applicable source revisions and resolve material inconsistencies through the owner before relying on changed requirements. Existing implementation informs test design, not required functionality.

### Assertions and coverage

Specify what must be demonstrated before choosing how to test. For each test or parameterised group record a stable identifier, authoritative requirement reference, behaviour, preconditions, inputs or action, expected observable outcome, required and prohibited side effects, and objective pass/fail criteria. Identify the appropriate verification method and environment. Cover all applicable:

- Public operations, exports, typed and runtime contracts, configuration, input validation, boundaries, error semantics and owned rules.
- State, lifecycle, persistence, transactions, data integrity, concurrency, ordering, idempotency, cancellation, dependency failures, timeouts, recovery and resource cleanup.
- Security, privacy, permissions, tenant isolation and prevention of required procedure bypass.
- Performance, scalability and bounded execution and resource use against approved measurable requirements.
- Owned presentation, accessibility, SSR and hydration, localisation and help; infrastructure integration, logging, auditing, observability, supported environments and independent consumption.

Address every applicable mandatory requirement, declared public operation and behavioural guarantee with sufficient tests or suitable alternative acceptance evidence. Record and justify inapplicable areas, exclusions and evidence limitations; missing implementation or provider availability is not inapplicability. Identify gaps in measurable requirements for owner resolution rather than inventing thresholds. Use risk-based line, statement, branch and function coverage where applicable; use property-based, mutation and fuzz testing when justified. Code coverage does not establish functional completeness or acceptance.

Verify only the artefact's owned responsibilities and correct use of external public contracts; do not reproduce other artefacts' logic, inspect their private implementation or transfer integrated application acceptance into the artefact. Use structural inspection, static analysis, manual assessment or other evidence where tests cannot adequately demonstrate compliance.

### Classification and harness

Select the minimum appropriate environment and approved toolchain for contract, type-level, unit, functional acceptance, property-based, component, Nuxt runtime, HTTP/server, real-provider, security, concurrency, recovery, performance, accessibility, compatibility, independent consumer and end-to-end checks as applicable. Separate compile-time and runtime guarantees, isolated and real-provider checks, and public behaviour and internal unit tests. Do not introduce Nuxt, browser or infrastructure dependencies where unnecessary.

Specify suite organisation and naming, environment configuration, typed fixtures and factories, dependency doubles, independent consumer and real-provider fixtures, setup and teardown, state and resource isolation, time and randomness control, asynchronous coordination, failure simulation, cleanup, coverage reporting, execution commands and acceptance criteria. Use concise pseudo-code only where necessary to explain non-trivial arrangements.

Use real public interfaces where practicable. Mock only for isolation, determinism, independent development or controlled failure; doubles conform to published contracts and must not mock the functionality under test. Fixtures cannot replace required real-provider evidence. Make tests deterministic, isolated, repeatable and maintainable; avoid arbitrary delays, uncontrolled randomness, order dependence, shared mutable state, retries masking instability, brittle internal assertions and unnecessary abstractions. Generated cases must be reproducible on failure.

<a id="test-first-engineering"></a>

### Contract-led artefact development and test engineering

Follow the [Phase 1 sequence](../../CONTRIBUTING.md#phase-1-independent-artefact-development): derive the target contract and externally observable acceptance behaviour from the approved design, implement the codebase, prepare the test suite and supply its required mock dataset. Prepare all four deliverables as one coherent candidate where practicable. Earlier or concurrent test design and iterative test-driven development are permitted when beneficial; executable tests need not precede corresponding production code. The test specification remains derived verification material, not a competing source of functional or architectural requirements.

Derive test assertions, test inputs and expected outputs independently from the approved design and target public contract. Do not derive expected values from the implementation under test or weaken valid assertions to accommodate actual output. Preserve regression checks alongside behaviour changes. Prepare the specification and executable suite before candidate delivery for verification; where a required input or provider is unavailable, identify the resulting gap explicitly.

Mock datasets contain synthetic, deterministic representative and boundary cases, invalid inputs, failures and applicable security, isolation and lifecycle scenarios. Keep reusable fixtures and factories in the owning test tree, with stable case identities, independently determined expected results, controlled state and documented prerequisites. Use contract-conformant test-only doubles only for appropriate isolation and failure simulation; no production data, test doubles in operational package exports, mock of the functionality being tested, or fixture-only claim of required real-provider or integrated acceptance. A fixture-free check may be justified where data is genuinely unnecessary.

Deliver the code, tests, fixtures, corresponding documentation and reproducible commands together. The owner or CI executes the applicable local and independent checks, genuinely generates required distributables, records results against exact revisions and re-verifies affected behaviour after corrections. Phase 1 finishes with G3 acceptance; Phase 2 exercises actual host composition at G4. Neither a prepared test suite nor its local pass alone establishes integration acceptance.

The specification must enable independent test implementation without undocumented knowledge or speculative behaviour. Maintain it with approved design and contract changes. Apply the [development protocol](../../CONTRIBUTING.md#3-define-the-implementation-specification) and existing acceptance gates; a prepared specification or suite is not executed evidence.

## Owner-local database tooling

Use the accepted provider-neutral pool and public boundaries under ADR-0012 and the [Persistence architecture](../architecture/persistence.md). PostgreSQL 18 infrastructure provision belongs to Infrastructure. The following commercially permissive owner-local tools are approved candidates unless the governing decision specifies the default pool shape. No universal ORM, migration runner, shared database client SDK or schema registry is required. Verify exact selected versions and transitive licences and dependencies before acceptance.

| Project / upstream source | Licence | Intended role and choice | Boundary / evidence |
|---|---|---|---|
| [node-postgres / pg](../../RESOURCES.md#node-postgres--pg) | MIT | **Default Node/TypeScript driver** and ADR-0012 `pg`-compatible host pool | Host provides connection; each data-owning capability implements its own published store port |
| [Kysely](../../RESOURCES.md#kysely) | MIT | Preferred **optional** type-safe SQL query builder when a source owner needs one | Internal tool, not a platform-mandated runtime API, business policy engine or schema owner |
| [node-pg-migrate](../../RESOURCES.md#node-pg-migrate) | MIT | Preferred **optional** migration authoring/execution tool per source-owner schema | Capability ships and versions its own migrations; approved host/operator rollout executes them |
| [Postgres.js](../../RESOURCES.md#postgresjs) | Unlicense | Alternative driver; not the ADR-0012 default `pg`-compatible pool, so avoid imposing it on consumers  Internal owner choice; preserve public contracts. |
| [Drizzle ORM](../../RESOURCES.md#drizzle-orm) | Apache-2.0 | Alternative owner-local SQL/ORM tooling; choose it **instead of**, not automatically alongside, Kysely; assess tooling/dependency licences separately  Internal owner choice; preserve public contracts. |
| [libpg_query](../../RESOURCES.md#libpg_query) | BSD-3-Clause / PostgreSQL | Optional internal SQL parsing/analysis tools; not a normal query runtime requirement  Internal owner choice; preserve public contracts. |
