# Capability Standard

**Status:** Normative

> **Summary:** Capabilities own clear responsibilities and publish contracts. Nuxt Layers and framework-independent packages are ways to implement them. Consumers use published interfaces, never private code.

This standard covers capability ownership, public contracts, repository rules, integration and testing. ADR-0001, ADR-0002, ADR-0008, ADR-0009, ADR-0011, ADR-0012, ADR-0015 and ADR-0016 govern its requirements.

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

| Class | Responsibility | Examples |
|---|---|---|
| Foundation | Shared cross-cutting capabilities | Identity, Authentication, Authorisation |
| Platform | Reusable platform services | Publisher, Notifications |
| Domain | Business-specific functionality | Inventory, Bookings |
| Presentation | Screens and components consuming published contracts; no business-state ownership | `ui`, `content-editor`, `gallery` |

Classification describes responsibility, not technology. Presentation is a distinct classification of contribution, not a type of business-state owner.

### Implementation types

| Type | Requirements |
|---|---|
| Nuxt capability layer | Headless core and optional separable presentation under ADR-0009 |
| Framework-independent capability | Business or platform rules and public contracts without a Nuxt runtime requirement; may have a Nuxt adapter |
| Stateless library | Stateless reusable functions without stores, ports or screens (ADR-0011) |
| Infrastructure integration library | External infrastructure SDK and lifecycle integration, not business ownership (ADR-0015) |
| External application connector | Provider-specific integration behind an owning capability's documented interface |
| Application composition | Selects capabilities, supplies infrastructure and owns application routes and branding |

These forms are not mutually exclusive implementation components, but **not every library is a capability**. A capability may use a TypeScript library internally and expose its functions through a Nuxt Layer. Provider packages and external connectors do not acquire the consuming capability's ownership.

## 2. Ownership, dependencies and contracts

A capability owns its state, business rules and lifecycle. Repositories are separate only when ownership, reuse, testing, security or independent development warrant it.

A capability exposes deliberate public interfaces and keeps private implementation replaceable. Consumers must not import another capability's internal files, persistence adapters or database schemas.

Required and optional dependencies, including Nuxt extension edges, must be explicit, directional and acyclic. Optional dependencies have a documented absence mode; required dependencies fail closed when unavailable. Apply [ADR-0012 DEP-01–08](../decisions/ADR-0012-trivial-composition.md#mandatory-dependencies-and-provider-neutrality-29-november-2026). Data persistence is required whenever owned responsibilities depend upon durable data; headless operation does not remove this requirement. A Nuxt extension does not grant ownership or private implementation access (ADR-0016).

A public contract may offer:

| Interface | Meaning |
|---|---|
| Service, command or query | Supported operations and reads |
| Data | Stable values crossing boundaries |
| Event | A fact published after an owned change, through the capability's outbox |
| Port | A dependency supplied through documented composition |
| Configuration | Validated settings and published extension points |
| HTTP API or typed client | Supported server or client integration |
| Presentation | Optional public screens, components and message catalogues |
| Errors | Stable codes and `messageKey` values, not display wording |

Contracts use domain language and documented export maps or entry points such as `/contracts`. They must not expose replaceable provider SDK types unless an accepted decision makes the provider part of the contract.

Validate untrusted inputs at runtime. Removing a public member, changing its meaning or shape, or narrowing its accepted inputs is breaking; additions also need compatibility review.

### Native interrogation and data export (owner-approved 5 December 2026)

Applicable data-owning artefacts MUST provide authorised interrogation and native CSV and JSON export of their supported owned-data projections, independently of Reporting. Exceptions (e.g. stateless libraries, secret-bearing or non-disclosable data) must be justified in the public contract. Provide bounded, deterministic queries; enforce explicit tenant, purpose, resource and field-level disclosure, applicable privacy/classification, retention and legal constraints, independent export authority, qualified observation and provenance, and risk-appropriate durable Audit accountability before release. Do not infer export authority from view permission. Never export private payloads or credentials merely because they exist in storage. Disclose scope, filters, limits, freshness, completeness and snapshot consistency; refuse oversized requests or explicitly identify partial results, never silently truncate. CSV must protect spreadsheet consumers against formula injection; JSON preserves authorised structured values. Do not introduce shared private stores or mandatory Reporting dependencies. Headless contracts are required; applicable optional operational GUI exposes equivalent export controls. Reporting owns derived analytical reports, templates, cross-source reconciliation, scheduling and distribution; any rendering uses its authorised public integrations. Source owners retain their source query and disclosure decisions.

## 3. Repository and documentation

Use only the directories and files the implementation needs. All software artefacts MUST use the standard `app/`, `server/` and `shared/` source directory convention where applicable, including standalone TypeScript libraries. Use `app/` for client-specific functions, services, components and presentation; `server/` for server-only TypeScript libraries, services, adapters and endpoints; and `shared/` for environment-independent, browser-safe services, utilities, contracts, schemas and types. Do not use a parallel or alternative `src/` source tree. Use only necessary directories. Generated distributable output may occupy a separate directory. This convention does not require Nuxt dependencies, configuration or an artificial host. Follow ADR-0009 and, for Nuxt contributions, the Nuxt Layer Standard. An applicable repository may include:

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

Under [ADR-0011 §9](../decisions/ADR-0011-content-rich-text-help-and-internationalisation.md#9-resource-directories-and-composition), every artefact that supplies native user help MUST maintain it in the repository-root `/help/` directory; every artefact that owns user-facing interface messages MUST maintain its message catalogues and translations in repository-root `/i18n/`. Artefacts with user-facing presentation MUST provide both applicable resource sets, including help for their screens and translatable interface and error messages. These requirements apply independently of Nuxt, including headless artefacts that contribute applicable resources. Do not create empty directories or invent user-facing functionality for artefacts with no applicable resources. Keep developer documentation in `/docs/`, separate from live help. Distribute and compose resources through the documented public contribution interfaces under ADR-0011 and the Presentation Standard; apply the Nuxt Layer Standard where relevant.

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

Detailed implementation specifications and threat models belong under the owning implementation repository's `docs/`. Approved conceptual designs belong in the architecture repository after blueprint reconciliation and migration. Security-critical packages maintain the required threat model and control evidence. Documentation follows ADR-0004 and ADR-0010.

### Canonical capability documentation

**Each capability record must present one coherent, current specification.** Relevant approved decisions, cross-capability interactions and use cases must be integrated into their appropriate sections. Superseded, contradictory, redundant and irrelevant material must be removed. Historical evolution is preserved through version control and decision records, not accumulated within the canonical capability specification.

Preserve the **substance and status** of accepted decisions; resolve contradictions against governing architecture instead of deleting valid authoritative requirements. Canonical conceptual records follow the seven-section format and applicable table and content requirements in the [Artefact Definition](../artefact-definition.md#conceptual-design-specification) under ADR-0010. Tailor subsections to the responsibility and explain non-applicability; do not remove required coverage or invent functionality to fill the format. Conceptual records govern intended design, while implementation specifications govern technical detail and must be reconciled with the approved design. This applies to blueprint capability records as well as maintained capability specifications; it does not authorise rewriting previously accepted ADRs or deleting another active review's unmerged work.

### Canonical stateless library records in the working blueprint

The working architecture blueprint records a genuine stateless library at `docs/libraries/<library-name>/stateless-library-record.md`, using its established catalogue name. The record states purpose, public inputs and outputs, validation, errors, security boundaries, consumers and outstanding evidence. Library candidates remain candidates; a record does not establish an implemented or published package.

Classify by **responsibility**, not by whether code uses a database or Nuxt. A service owning business rules, authoritative decisions or an independent lifecycle remains a capability even without durable storage. A stateless library instead supplies reusable transformations, validation or generation without its own business-state authority, durable stores, owned infrastructure/provider ports or screens. Inputs such as authorised data, resource bytes or optional adapters may be supplied by callers without transferring ownership to the library. Infrastructure integration libraries and connectors retain their distinct classifications.

The working blueprint record remains conceptual pending governing reconciliation and migration. Once adopted, the canonical conceptual record governs intended boundaries, not a package's implemented public integration contract. Independently developed packages continue to maintain applicable root documentation under this standard, including a usable `CONTRACT.md` where required. Implemented behaviour and acceptance evidence are verified separately. This path convention applies to the blueprint, **not** to implementation repositories.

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

The `requires` entries are contract dependencies, not Nuxt inheritance. Direct `extends` edges are declared separately as ADR-0016 requires. Metadata agrees with `CONTRACT.md` and package metadata but cannot replace or override them.

A framework-independent capability declares its provided contracts, dependencies and entry points in `CONTRACT.md` and package exports. **No new universal manifest schema is imposed here.** A future machine-readable capability registry needs separate schema approval; infrastructure integration libraries remain governed by ADR-0015 and do not need `capability.json`.

Artefacts requiring infrastructure publish a root `infrastructure-requirements.json` conforming to the [infrastructure requirements schema](../../schemas/infrastructure-requirements.schema.json). This separate resource declaration complements existing capability/artefact descriptors without migrating them; infrastructure is not an artefact graph node. Requirements name neutral resource kinds, contract ports and compatibility constraints, not environment-specific endpoints or secrets. Keep the declaration consistent with `CONTRACT.md` and the selected mode; host composition resolves it against the canonical infrastructure catalogue and verifies readiness.

Manifest and contract versions describe interface compatibility and do not require release pins during development (ADR-0008).

## 5. Self-contained consumer contracts

Every independently developed capability has a root `CONTRACT.md` sufficient for a human or agent to install, configure and use it without reading internal source or other documents (ADR-0012 §6).

It records installation, settings, host-supplied services, public client and server functions, inputs, outputs, failure codes, permissions, applicable screens, headless presentation duties and relevant operational constraints. Mark non-applicable presentation sections accordingly; never hide essential configuration.

A Nuxt capability follows ADR-0012's shared structural port shapes for database, caller, access, mail, events, scheduled work, clock and files. Capability-specific port semantics belong to the owning `CONTRACT.md`; the standard does not invent replacements. Caller assurance, tenant isolation and failed-access behaviour must be preserved.

A contract change updates `CONTRACT.md` in the same change. Consumers receive only that contract as their integration handover.

## 6. Composition and specialisation

A Nuxt capability must satisfy ADR-0012: one package installation, one composition call in a server plugin and **at most 50 lines of capability-specific host code**. Host-supplied values remain limited to documented shared services, connections, secrets, configuration and application decisions. A published Nuxt adapter for a framework-independent capability also meets that budget. Optional technical presentation for a non-capability artefact follows the same minimal-composition principle, with a 50-line artefact-specific Nuxt integration ceiling for its optional contribution; do not impose artificial initialisation on direct headless library consumption.

A framework-independent capability provides one documented entry point and a minimal independent consumer example. That example reports integration cost and proves the contract without requiring Nuxt. The same 50-line capability-specific integration ceiling applies under ADR-0012 and ADR-0019.

The host does not implement a capability's stores, fakes, relays or business adapters. Each capability supplies its own stores where needed and test-only fakes, as ADR-0012 requires.

Declarative specialisation may use validated, published extension points without depending on Nuxt. Nuxt `extends` is permitted only for documented public framework contributions, with declared merge and override rules and the combined acyclic dependency graph (ADR-0016). Neither form changes ownership or weakens security requirements.

## 7. Testing

A capability proves its published contract, business rules, dependency integration, security boundaries and consumption. Tests are appropriate to its implementation:

| Evidence | Proves |
|---|---|
| Contract and unit tests | Public behaviour and owned rules |
| Integration and compatibility tests | Dependencies, adapters and supported consumers |
| Security tests | Trust boundaries, permissions and fail-closed behaviour |
| Minimal consumer | Independent composition from `CONTRACT.md` |
| Nuxt minimal host | The 50-line budget, Nuxt integration and presentation controls |
| Application acceptance | Correct operation when capabilities are combined |

Functional acceptance of infrastructure-dependent artefacts uses conforming real providers, including disposable services in CI where appropriate. Test fixtures are not acceptance substitutes. Exercise mandatory provider absence, readiness and compatibility, durable restart/recovery where applicable, and GUI reads/commands against real services via public interfaces. Report fixture-only and real-provider evidence separately.

Nuxt capability layers retain `examples/minimal-host` and CI smoke testing under ADR-0012. A framework-independent capability without a Nuxt adapter uses an independent consumer instead. Intentional Nuxt `extends` requires tests of inherited behaviour, precedence, disabling, duplicate registration and dependency cycles under ADR-0016.

## 8. Development integration and change

Check the [Capability Catalogue](../catalogue.md) before building overlapping functionality. Read a dependency's root `CONTRACT.md`; do not inspect or copy its private implementation to integrate it.

During active development, dependencies use the latest accepted `master` under ADR-0008. Workspaces may help locally, but acceptance uses current upstream revisions. Committed lockfiles record tested resolution without freezing development to stale revisions. Consumers test compatibility and fix forward.

Package releases remain suspended pending the approved release lifecycle. Contract changes are documented and tested, including breaking changes. Completed capabilities are not repackaged or migrated solely because another implementation form is now permitted.


## 9. Policy ownership, commercial scope and digital governance (ADR-0017/ADR-0018)

A capability's public contract MUST distinguish immutable invariants, permitted configurable policies, applicable legal/Privacy constraints, governing instruments and merely published policy documents when they affect its operations. The owning capability MUST validate and enforce its own business and security rules; Configuration may manage scoped, approved settings and provenance but cannot override mandatory security floors or take over domain rule interpretation. A policy's effective version, authorised source/scope, approval, applicability, failure behaviour and auditable lifecycle MUST be documented proportionate to risk. Publisher publication does not establish either legal compliance or executable enforcement. Legal Compliance supplies legally qualified applicability/constraint evidence; affected domain owners perform their own actions. Do not invent a generic policy service merely for classification ([ADR-0018](../decisions/ADR-0018-policy-governance-and-commercial-entitlements.md)).

Host/tenant/organisational ownership, bill-to party, service entitlement, technical provisioning/enablement and person's authorisation are different concepts. Paid self-service provisioning is a host/application workflow consuming owned contracts, not a new universal Business capability. Parents in the Identity-owned tenant tree do not inherit child-data access. The tenant tree is distinct from Identity's group tree, and verified human tenant governance follows [ADR-0017](../decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md). Public contracts for commercial, resource or governance integrations MUST distinguish successful owner-state transitions from requested/pending or unverifiable provider outcomes; uncertain critical outcomes fail safely. ADR-0012's composition budget and ADR-0016's acyclic graph remain binding; no direct package import cycles or substitute shared persistence follow from reciprocal information flows.
