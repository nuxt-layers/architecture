# Logging — Service Record

**Summary:** Logging records technical diagnostics and tracks their delivery. It helps authorised users identify faults and assess service health.

## 1. Purpose and ownership (LOG-01, LOG-03)

Logging owns:

- Diagnostic records, submission, processing, destination selection, delivery, lifecycle execution and archive export and import.
- Data schemas, repositories, migrations and transactions.
- Initialisation, readiness, recovery and shutdown.
- Configuration schema, validation and application.
- Public contracts, declarations of required operation permissions and thin integrations with public provider contracts.
- Optional GUI, typed client, interaction logic and state.
- Native user help, stable help context identifiers, interface message catalogues, translations and version-compatible resource contributions.

All interactions use documented public interfaces or declared host-supplied ports. Neither Logging nor another artefact may access the other's private code, database schemas or internal state. Prohibit circular runtime and bootstrap dependencies; reciprocal public cooperation must not create recursive processing or mandatory mutual initialisation. The host supplies trusted resources, providers and application policy, not Logging-specific implementation.

Routine diagnostics must not make business operations wait for Logging persistence, remote communication, destination delivery or recovery. Logging failure or saturation must not block or undo an otherwise permitted business operation. Mandatory security and Audit controls retain their own independent guarantees.

| Responsibility outside the artefact | Owner |
|---|---|
| User and artefact identities, tenant hierarchy and registration | Identity; host composition |
| Trusted caller and producer identity | Authentication |
| Roles, grants, permission policy and resource access decisions | Authorisation |
| Message transport, custody, acknowledgement, redelivery, quarantine and transport recovery | Message Queue |
| Source operation, diagnostic data, associations, minimisation and applicable data-handling policy selection | Contributing artefact |
| Approved settings and policy revisions | Configuration and responsible policy owners |
| Applicable privacy, legal and preservation requirements | Privacy and Legal Compliance |
| Normalised error classification and safe error projection | Error Normalisation |
| Due-time scheduling and scheduled execution dispatch | Scheduler |
| Approval workflows and qualified approval outcomes | Workflow |
| Trusted time, applicable time validation and formatting | Clock |
| Cryptographic protection mechanisms | Cryptographic |
| Accountable evidence and custody | Audit |
| Metric histories, traces and alerts | Observability |
| Derived reports and indexes | Reporting and Search |
| Help discovery, validation, resolution, navigation and presentation | Help |
| Effective locale and approved fallback policy | Host application, using the applicable preference contracts |
| Infrastructure, credentials, deployment and database backup/restoration | Host and Infrastructure |

### Objectives and scope

Give authorised technical operators useful, accurate diagnostic information while protecting business-request latency and source authority. Support contributing artefacts, service operators, authorised investigators and independent downstream consumers. Logging is a technical service, not an authority for business outcomes, access grants, Audit evidence, metrics, traces or general reporting.

The framework-independent TypeScript service owns the complete diagnostic lifecycle; optional Nuxt presentation is independently consumable. The host selects and binds public providers and resources, not Logging-specific stores, adapters, screens or policies. Apply [Architecture](../../standards/architecture-standard.md), [Engineering](../../standards/engineering-standard.md), [Security](../../standards/security-standard.md), [Privacy](../../standards/privacy-standard.md), [Composition](../../standards/composition-standard.md), [Capability](../../standards/capability-standard.md), [TypeScript Package](../../standards/typescript-package-standard.md) and, when enabled, [Nuxt Layer](../../standards/nuxt-layer-standard.md) and [Presentation](../../standards/presentation-standard.md). The [descriptor](artefact.json) identifies the applicable accepted decisions.

### Specification contents

| Area | Authoritative location or Not Applicable — reason |
|---|---|
| Purpose and ownership | This record, section 1 |
| Functional design and lifecycle | [functional-design.md](functional-design.md) |
| Conceptual data model | [data-model.md](data-model.md) |
| Public typed interfaces | [public-interfaces.md](public-interfaces.md) |
| HTTP API | [http-api.md](http-api.md) |
| Error catalogue | [error-catalogue.md](error-catalogue.md) |
| Security and permissions | [security.md](security.md) |
| Composition and dependencies | [composition.md](composition.md) |
| Configuration | [configuration.md](configuration.md) |
| Operational requirements | [operational-requirements.md](operational-requirements.md) |
| Presentation | [presentation.md](presentation.md) |
| Native help | [help.md](help.md) |
| Internationalisation | [internationalisation.md](internationalisation.md) |
| Acceptance criteria | [acceptance-criteria.md](acceptance-criteria.md) |

### Applicability and unresolved matters

**Not Applicable — independent business-state ownership, business workflow, commercial entitlement or charging:** Logging owns technical diagnostics; sources and approved policy/approval authorities retain those responsibilities. Applicable policy restrictions and protected approvals still apply.

**Not Applicable — general search index, report engine, independent identity or permission service:** Logging owns scoped queries, summaries and diagnostic health; other artefacts own wider discovery, reporting and IAM.

**Not Applicable — mandatory Nuxt, remote HTTP, broker or external destination:** the minimum headless deployment uses direct typed calls and real persistence. Optional supported modes remain fully specified, not waived.

No outstanding conceptual scope decision or unresolved contract relationship is identified within the agreed Logging design. The independent host composition of Help resolves the previous reciprocal declaration; actual provider and package compatibility must be demonstrated at G2–G4. Exact shipped signatures, configuration values within approved limits, storage implementation and provider compatibility evidence belong to implementation and acceptance. This is an intended design, not an implementation status or G1 approval.

## 2. Diagnostic lifecycle (LOG-02, LOG-05, LOG-06)

[Functional design](functional-design.md), [data model](data-model.md) and [operational requirements](operational-requirements.md) define the lifecycle and its bounds.

## 3. Public interfaces (LOG-04, LOG-08)

[Public interfaces](public-interfaces.md), [HTTP API](http-api.md) and [error catalogue](error-catalogue.md) define the intended public contract.

## 4. Roles, permissions and data protection

[Security](security.md) defines authority and protection.

## 5. Dependencies and composition

[Composition](composition.md), [configuration](configuration.md) and [operational requirements](operational-requirements.md) define bindings, settings and lifecycle management.

## 6. Presentation, help and internationalisation (LOG-07)

[Presentation](presentation.md), [native help](help.md) and [internationalisation](internationalisation.md) are specified independently.

## 7. Acceptance criteria

[Acceptance criteria](acceptance-criteria.md) defines the conditions for G2, G3 and applicable G4 under the [development protocol](../../../CONTRIBUTING.md#four-acceptance-gates).
