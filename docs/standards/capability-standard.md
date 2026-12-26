# Capability Standard

**Status:** Normative

> **Summary:** Capabilities own clear responsibilities and publish contracts. Nuxt Layers and framework-independent packages are ways to implement them. Consumers use published interfaces, never private code.

This standard covers capability ownership, public contracts, repository rules, integration and testing. ADR-0001, ADR-0002, ADR-0008, ADR-0009, ADR-0011, ADR-0012, ADR-0015, ADR-0016, ADR-0019 and ADR-0022 govern its requirements.

## 1. Responsibility, implementation and deployment

A **capability** owns a cohesive responsibility and its business or platform rules. It need not be a Nuxt Layer or have a separate repository. A feature, component, endpoint or operation alone does not justify a new capability.

Choose independently:

| Decision | Meaning |
|---|---|
| Responsibility | What the capability does and owns |
| Implementation | How its functions are packaged and exposed |
| Deployment | Where its functions run |

The default deployment is a **modular monolith**. Separate services require an operational, scaling, security or ownership justification (ADR-0001).

### Classification

| Class | Responsibility |
|---|---|
| Foundation | Shared cross-cutting capabilities |
| Platform | Reusable platform services |
| Domain | Business-specific functionality |
| Presentation | Reusable user-facing presentation or composition; no business-state ownership |
| Technical | Reusable technical processing, integration or transport |
| Governance | Software with an explicitly approved governance responsibility; no separate artefact is implied |

These classifications follow the common descriptor schema. They describe responsibility, not artefact type, technology or deployment. The governance classification does not classify governing architecture documents as software.

### Implementation types

| Type | Requirements |
|---|---|
| Nuxt capability layer | Headless core and optional separable presentation under ADR-0009 |
| Framework-independent capability | Business or platform rules and public contracts without a Nuxt runtime requirement; may have a Nuxt adapter |
| Stateless library | Stateless reusable core without owned stores or provider lifecycle; justified optional presentation follows ADR-0009 |
| Infrastructure integration library | External infrastructure SDK and lifecycle integration, not business ownership (ADR-0015) |
| External application connector | Provider-specific integration behind an owning capability's documented interface |
| Application composition | Selects capabilities, supplies infrastructure and owns application routes and branding |

These forms are not mutually exclusive implementation components, but **not every library is a capability**. A capability may use a TypeScript library internally and expose its functions through a Nuxt Layer. Provider packages and external connectors do not acquire the consuming capability's ownership.

## 2. Ownership, dependencies and contracts

A capability owns its state, business rules and lifecycle. Apply the [Architecture Standard](architecture-standard.md#2-invariants) and ADR-0022 to all artefact types. Repositories are separate only when ownership, reuse, testing, security or independent development warrant it.

A capability exposes deliberate public interfaces and keeps private implementation replaceable. Consumers must not import another capability's internal files, persistence adapters or private database schemas. Explicitly published read-only data interfaces follow [Persistence](../architecture/persistence.md#published-database-read-interfaces).

Declare all required and optional dependencies, including Nuxt inheritance, and identify which artefact depends on which. Dependencies must not form cycles. Document behaviour when optional dependencies are unavailable. Refuse affected operations when a required dependency is unavailable. Apply [ADR-0012 DEP-01–08](../decisions/ADR-0012-trivial-composition.md#mandatory-dependencies-and-provider-neutrality-29-november-2026). Use persistent storage whenever the artefact's responsibilities require durable data, including justified derived runtime stores. Operation without a GUI does not remove this requirement. Apply [Information architecture](../architecture/information.md), including shared discovery, to eligible information and resource contributions. Nuxt inheritance grants no ownership or access to private implementation (ADR-0016).

A public contract may offer:

| Interface | Meaning |
|---|---|
| Service, command or query | Supported operations and reads |
| Data | Stable values and schemas crossing boundaries, including explicitly published read-only database interfaces under ADR-0022 |
| Event | A fact published after an owned change, through the capability's outbox |
| Port | A dependency supplied through documented composition |
| Configuration | Validated settings and published extension points |
| HTTP API or typed client | Supported server or client integration |
| Presentation | Optional public screens, components and message catalogues |
| Errors | Stable codes and `messageKey` values, not display wording |

Contracts use domain language and documented export maps or entry points such as `/contracts`. Apply the [canonical public contract requirements](../architecture/information.md#canonical-public-contracts) for recurring information and interface definitions. They must not expose replaceable provider SDK types unless an accepted decision makes the provider part of the contract.

Validate untrusted inputs at runtime. Removing a public member, changing its meaning or shape, or narrowing its accepted inputs is breaking; additions also need compatibility review.

<a id="native-interrogation-and-data-export-owner-approved-5-december-2026"></a>

### Native interrogation and data export

Applicable data-owning artefacts MUST provide authorised queries and native CSV and JSON export of supported owned-data projections, without requiring the cross-domain reporting service for native interrogation or export. Justify exceptions in the public contract (for example, stateless libraries, secrets or non-disclosable data).

- Bound queries and make them deterministic. Enforce tenant, purpose, resource and field scope, privacy classification, retention, legal constraints and independent export authority. Apply risk-appropriate durable accountable evidence requirements before disclosure.
- Do not infer export authority from view permission or disclose private payloads or credentials merely because they are stored.
- State scope, filters, limits, freshness, completeness, snapshot consistency, when the information was observed, its source and any limitations. Refuse excessive requests or state explicitly when results are partial; never silently truncate.
- Protect CSV consumers against formula injection. JSON preserves authorised structured values.

Provide a headless contract and equivalent controls in applicable optional operational screens. Do not share private stores or duplicate cross-domain reporting responsibilities. Source owners retain native query and disclosure decisions; apply [Responsibility boundaries](../architecture/responsibility-boundaries.md#native-interrogation-and-cross-domain-reporting) for the approved ownership allocation.

## 3. Repository and documentation

Apply the [Engineering Standard](engineering-standard.md#engineering) and ADR-0009 for source directory placement. Use only the necessary directories and files; Nuxt contributions also follow the Nuxt Layer Standard. An applicable repository may include:

```text
app/                      client-specific functions, services and presentation
server/                   server-only implementation and optional Nuxt adapters
shared/                   browser-safe, environment-independent services and contracts
tests/
docs/                     developer and maintainer documentation
help/                     native user help, metadata and language variants
i18n/                     interface message catalogues and translations
examples/minimal-host/
nuxt.config.ts
capability.json
```

Follow [ADR-0011 §9](../decisions/ADR-0011-content-rich-text-help-and-internationalisation.md#9-resource-directories-and-composition). Artefacts supplying native help MUST use root `help/`; those owning interface messages MUST use root `i18n/`. User-facing presentation requires both applicable resource sets, including screen help and translatable interface and error messages.

Apply these rules independently of Nuxt, including applicable headless resources. Do not create empty directories or invent functionality. Developer documentation belongs in `docs/`. Distribute resources through the public contribution interfaces under the Composition and Presentation Standards; apply the Nuxt Layer Standard where relevant.

A purely framework-independent capability or library requires neither Nuxt files nor an artificial Nuxt host. An optional Nuxt contribution may coexist with its compiled headless exports in the same repository and package; the core remains independent and the optional contribution does not change its responsibility classification. The illustrated capability manifest is applicable only where already required; an infrastructure integration library does not acquire a capability.json requirement merely by providing optional Nuxt integration.

Independently developed packages retain applicable root documents:

| File | Purpose |
|---|---|
| `CONTRACT.md` | Concise, complete, independently usable public integration contract |
| `README.md` | Purpose and basic usage |
| `RESOURCES.md` | Verified external architectural references |
| `CHANGELOG.md` | Major changes |
| `PLAN.md` | Planned work while needed |
| `STORAGE-REGISTER.md` | Storage created or caused, when applicable |
| `AGENTS.md` | Machine-assisted development instructions: the shared Development Tools template, then only genuine repository-specific requirements (ADR-0021) |
| `toolchain.json` | Development toolchain snapshot generated from the Development Tools catalogue for repositories with a package toolchain (ADR-0013) |

Detailed implementation specifications and threat models belong under the owning implementation repository's `docs/`. Approved conceptual designs belong in the architecture repository and follow the [Artefact Definition](../artefact-definition.md#conceptual-design-specification), including its [mandatory completeness criteria](../artefact-definition.md#conceptual-design-completeness-criteria). Security-critical packages maintain the required threat model and control evidence. Documentation follows ADR-0004 and ADR-0010.

### Canonical capability documentation

**Each capability has one current conceptual design document.** Follow the [Artefact Definition](../artefact-definition.md#conceptual-design-specification) for its canonical record. Apply ADR-0004 and ADR-0010: integrate operative requirements into their authoritative sections; keep historical reasoning and review evidence in Git and pull requests.

Apply the [Artefact Definition](../artefact-definition.md#conceptual-design-specification) and its design completeness criteria under ADR-0010. Preserve accepted decisions and ensure implementation specifications respect the approved design boundaries. Keep unresolved proposals explicit and preserve other active reviews' unmerged work.

<a id="canonical-stateless-library-records-in-the-working-blueprint"></a>

### Canonical stateless library specifications

The architecture repository records a genuine stateless library at `docs/libraries/<library-name>/stateless-library-record.md` using its established catalogue name. Apply the common conceptual specification format and completeness gate. Specify structured inputs and results even without owned persistence. A candidate remains a candidate; a record does not establish an implemented or published package.

Classify by **responsibility**, not by whether code uses a database or Nuxt. A service owning business or platform capability rules remains a capability even without durable storage. An artefact with a bounded technical responsibility may instead be a service or adapter under ADR-0019. A stateless library instead supplies reusable transformations, validation or generation without its own business-state authority, durable stores or owned infrastructure/provider lifecycle. Its core does not require screens; a justified optional presentation contribution may be supplied separately from that core under ADR-0009. Inputs such as authorised data, resource bytes or optional adapters may be supplied by callers without transferring ownership to the library. Infrastructure integration libraries and connectors retain their distinct classifications.

The canonical approved record governs intended boundaries; the owning implementation repository publishes its actual public contract and separate acceptance evidence. This path convention applies to the architecture repository, not implementation repositories.

Packages use the `@nuxt-layers/` scope where applicable and declare every imported dependency. Public entry points and compatibility requirements must be explicit. The repository's default branch is protected; material changes use pull requests.

## 4. Manifest and discoverability

Every independently developed **Nuxt capability layer** retains `capability.json` describing what it provides and requires:

```json
{
  "schemaVersion": "1",
  "name": "@nuxt-layers/example",
  "version": "0.0.0",
  "classification": "foundation",
  "provides": [{ "capability": "ExampleService", "contractVersion": "1" }],
  "requires": [{ "capability": "IdentityService", "contractVersion": "^1", "optional": false }]
}
```

`capability.json` validates against the [capability manifest schema](../../schemas/capability.schema.json); the example above is its required core. Optional `publicExports` and `ports` must restate `CONTRACT.md` exactly and add no other meaning. The `requires` entries are contract dependencies, not Nuxt inheritance. Direct `extends` edges are declared separately as ADR-0016 requires. Metadata agrees with `CONTRACT.md` and package metadata but cannot replace or override them.

For a target contract under ADR-0012, declare `status: "target-contract"` and keep the manifest consistent with the target contract. Use `provides[].interfaces` and `requires[].interfaces` for applicable conceptual interface identifiers. Where a required provider has no published contract, declare `contractVersion: null` and `contractStatus: "unpublished"`; this records an unresolved dependency, not compatibility or operational availability. Remove the target status when implementation is accepted and reconcile the declarations with the implemented contract. Existing manifest forms retain compatibility until the next change to their declarations; reconcile the presentation-specific UI manifest when its declarations next change.

A framework-independent capability declares its provided contracts, dependencies and entry points in `CONTRACT.md` and package exports. Apply the public implementation declaration rules in [Artefact Definition](../artefact-definition.md#implementation-profiles) for automated composition; reuse existing metadata and preserve approved manifest compatibility. No new universal manifest or runtime registry is implied. Infrastructure integration libraries remain governed by ADR-0015 and do not need `capability.json`.

Artefacts requiring infrastructure publish a root `infrastructure-requirements.json` conforming to the [infrastructure requirements schema](../../schemas/infrastructure-requirements.schema.json). This separate resource declaration complements existing capability/artefact descriptors without migrating them; infrastructure is not a software artefact or a node in the software dependency graph. Requirements name provider-independent resource types, required interfaces and compatibility constraints, not environment-specific endpoints or secrets. Keep the declaration consistent with `CONTRACT.md` and the selected mode; host composition resolves it against the canonical infrastructure catalogue and verifies readiness.

Manifest and contract versions describe interface compatibility and do not require release pins during development (ADR-0008).

## 5. Self-contained consumer contracts

Every independently developed capability has a root `CONTRACT.md` sufficient for independent consumption without reading internal source or other documents. Apply ADR-0012 §6 for target and implemented contracts; only an implemented and accepted contract establishes supported operational consumption.

It records installation, settings, host-supplied services, public client and server functions, inputs, outputs, failure codes, permissions, applicable screens, headless presentation duties and relevant operational constraints. Mark non-applicable presentation sections accordingly; never hide essential configuration.

A Nuxt capability follows ADR-0012's shared structural port shapes for database, caller, access, mail, events, scheduled work, clock and files. Capability-specific port semantics belong to the owning `CONTRACT.md`; the standard does not invent replacements. Caller assurance, tenant isolation and failed-access behaviour must be preserved.

A contract change updates `CONTRACT.md` in the same change. Consumers receive only that contract as their integration handover.

## 6. Composition and specialisation

Apply [ADR-0012](../decisions/ADR-0012-trivial-composition.md) for composition entry points, host-supplied inputs and the complete 50-line artefact-specific ceiling, including applicable optional Nuxt contributions. Follow the [Composition Standard](composition-standard.md) for declarative assembly; directly consumed libraries need no artificial initialisation.

A framework-independent capability provides one documented entry point and a minimal independent consumer example. That example reports integration cost and proves the contract without requiring Nuxt. The same 50-line capability-specific integration ceiling applies under ADR-0012 and ADR-0019.

The host does not implement a capability's stores, fakes, relays or business adapters. Each capability supplies its own stores where needed and test-only fakes, as ADR-0012 requires.

Declarative specialisation may use validated, published extension points without depending on Nuxt. Nuxt `extends` is permitted only for documented public framework contributions, with declared merge and override rules and the combined acyclic dependency graph (ADR-0016). Neither form changes ownership or weakens security requirements.

## 7. Testing

Apply the [Common Engineering Standard's contract-led development, test specification and verification requirements](engineering-standard.md#test-specification-and-verification). Prepare the capability's contract, codebase, test suite and applicable mock dataset as a coherent Phase 1 candidate before local verification. This section defines capability-specific acceptance evidence.

Apply the [four acceptance gates](../../CONTRIBUTING.md#four-acceptance-gates). G2 requires a complete implementation and prepared verification, not a test pass inferred from code. G3 requires independent evidence of the implemented contract, owned rules, security boundaries, dependency integration and public consumption. A reference or operational host consumes independently accepted artefacts at G4 under the Composition Standard. Isolated candidate verification under the development protocol does not establish either gate in advance.

Tests are appropriate to the implementation:

| Evidence | Proves |
|---|---|
| Contract and unit tests | Public behaviour and owned rules |
| Integration and compatibility tests | Dependencies, adapters and supported consumers |
| Security tests | Trust boundaries, permissions and fail-closed behaviour |
| Minimal consumer | Independent composition from `CONTRACT.md` |
| Nuxt minimal host | The 50-line budget, Nuxt integration and presentation controls |
| Application acceptance (G4) | Correct operation when capabilities are combined; see the [Composition Standard](composition-standard.md#acceptance) |

Functional acceptance of infrastructure-dependent artefacts uses conforming real providers, including disposable services in CI where appropriate. Test fixtures are not acceptance substitutes. Exercise mandatory provider absence, readiness and compatibility, durable restart/recovery where applicable, and GUI reads/commands against real services via public interfaces. Report fixture-only and real-provider evidence separately.

Nuxt capability layers retain `examples/minimal-host` and CI smoke testing under ADR-0012. A framework-independent capability without a Nuxt adapter uses an independent consumer instead. Intentional Nuxt `extends` requires tests of inherited behaviour, precedence, disabling, duplicate registration and dependency cycles under ADR-0016.

## 8. Development integration and change

Check the [Capability Catalogue](../catalogue.md) before building overlapping functionality. Read a dependency's root `CONTRACT.md`; do not inspect or copy its private implementation to integrate it.

During active development and acceptance, use the latest accepted revision of each project dependency under ADR-0008. Workspaces may help locally; acceptance records exact resolved revisions and compatibility. Review affected consumers and adopt compatible updates without forced immediate propagation.

Apply ADR-0008 for owner-approved releases, versioning, compatibility, migration and recovery. Contract changes are documented and verified, including breaking changes. Completed capabilities are not repackaged or migrated solely because another implementation form is now permitted.

## 9. Policy ownership, commercial scope and digital governance (ADR-0017/ADR-0018)

A capability's public contract MUST distinguish authority, governed policies, procedural conditions, domain invariants, applicable legal/privacy constraints and accountable evidence under ADR-0018. Technical settings, governing instruments and published policy documents are distinct.

The owner validates and enforces its business and security rules. Declare supported policy definitions, typed facts, admissible outcomes, applicability and constraints; consume applicable governed policies and evaluation through the designated public contract under ADR-0018, not duplicated policy engines, hard-coded approval rules or ordinary technical settings. Document policy version, provenance, validity, failure and lifecycle interactions.

### Procedural conditions and execution

Where no procedure is required, execute authorised operations without introducing a procedural approval state, artificial delay or Workflow dependency. Distinguish confirmed absence of a requirement from unknown or unavailable required policy. Where a procedure is required, its execution uses the designated procedure owner's public contract. The operation owner MUST establish that the applicable conditions are fulfilled before committing the affected operation, including direct typed and HTTP invocations. Do not accept client assertions, a workflow status alone or an unrelated approval as sufficient evidence.

Bind completion evidence to the intended operation, scope, relevant participants, request identity or consequential inputs, applicable policy and procedure revisions, and the relevant domain revision or preconditions. Verify provenance, applicability, current validity and protection against replay or substitution. Apply the governing policy's in-flight change rules and the current domain preconditions at execution. Preserve idempotency and distinguish procedural completion from the committed domain outcome. The procedure owner retains pending state; the domain owner retains its own requests, records and execution results where needed without duplicating the procedure lifecycle.

Declare only the policy and procedure dependencies actually required. Where the procedure or policy owner itself requires the operation owner's services, use independently verifiable, current policy and completion evidence through public interfaces rather than a reciprocal runtime dependency. Establish the actual acyclic boundary under ADR-0016; a host adapter cannot conceal a mutual dependency. No mandated procedure may be bypassed because its provider is unavailable. Demonstrate both direct authorised execution when no procedure is required and refusal of absent, invalid, stale or replayed completion evidence where one is required.

Publication proves neither legal compliance nor enforcement. The designated legal authority supplies evidence of applicable legal duties and constraints, including limitations; domain owners perform their actions. Policy provides the approved bounded policy-management and evaluation capability; it is not a general legal, access or domain authority. Apply [ADR-0018](../decisions/ADR-0018-policy-governance-and-commercial-entitlements.md).

Distinguish installation, tenant and organisational ownership, payer, service entitlement, provisioning, enablement and individual authorisation. Paid self-service provisioning is host orchestration through source contracts, not a universal Business capability.

Separate tenant and group trees under the designated identity authority; tenant parentage grants no child-data access. Apply [ADR-0017](../decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md) for verified human tenant governance. Commercial, resource and governance contracts MUST distinguish source-state success from pending or unverifiable provider results. Critical unknowns fail safely. Apply ADR-0012's budget and ADR-0016's acyclic graph. Information exchange grants no private access or shared persistence.
