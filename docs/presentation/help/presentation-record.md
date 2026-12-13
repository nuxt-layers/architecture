# Help

**Summary:** Help discovers, validates and presents source-owned guidance through a uniform, context- and IAM-aware engine and user interface.

## 1. Purpose and ownership

Help shows people how to use an app. It brings guides from the parts of the app into one place. People can search for a guide or ask for help with the task at hand.

A source is the artefact or app that owns a feature. Native help is the help that ships with that source. A topic is a short guide or article. A context is the task, screen or control that a person needs help with. Each has a stable key: a name that stays the same across releases and languages.

Help has no content store of its own. It does not publish articles or run business tasks. It does not grant rights, translate text, manage support tickets or use AI to answer questions. It does not track what each person reads.

[ADR-0011](../../decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) sets the rules for content and its use in apps.

| Responsibility outside the artefact | Owner |
|---|---|
| Native help, translations, stable context keys, correct instructions, access intent and release compatibility | Source artefact |
| Application help, selected artefacts, trusted release and caller context, feature enablement, locale policy, routes and branding | Host |
| Optional independently managed help: content, revisions, publication, withdrawal, addresses and visibility | Publisher |
| Generic editing of Publisher content | Content Editor |
| Full-text help discovery and wider discovery of eligible help | Search |
| Trusted identity, session and access decisions | Identity, Authentication and Authorisation |
| Settings and personal preferences; the host resolves the effective locale | Configuration and Profile |
| Optional translation workflow; the source approves its own translations | Localisation |
| Shared controls, effective theme and safe formatted content | UI, Theme Manager and Rich Text |

Help owns resource checks, the derived registry and index, topic resolution, help-only discovery, guided assistance, safe delivery and reusable presentation. It owns its own native help and interface messages, not those of other sources. Its goal is to give every permitted user the right guidance without disrupting the task. Consumers include hosts, source artefacts, readers and authorised maintainers.

A source can work without Help. Help's contextual lookup, exact retrieval and browse work without Publisher or Search. Full-text help discovery requires Search; supplementary help requires Publisher. Basic native compilation and lookup need no mandatory database, queue or scheduler. Each owner keeps its own rules, data and public contract.

### Governing standards

Apply the [Architecture](../../standards/architecture-standard.md), [Capability](../../standards/capability-standard.md), [Engineering](../../standards/engineering-standard.md), [Composition](../../standards/composition-standard.md), [Security](../../standards/security-standard.md), [Privacy](../../standards/privacy-standard.md), [Identity and Access](../../standards/identity-and-access-standard.md), [Presentation](../../standards/presentation-standard.md), [TypeScript](../../standards/typescript-package-standard.md) and applicable [Nuxt Layer](../../standards/nuxt-layer-standard.md) standards. Apply ADR-0001, ADR-0004, ADR-0008–0012, ADR-0016, ADR-0019 and the current development protocol. Use the external reference register in [RESOURCES.md](../../../RESOURCES.md). The following existing design references guide the design; references not yet registered at verified revisions need review before they can be treated as external authority. Use the following design references; they do not certify compliance.

| Reference | Use |
|---|---|
| ISO/IEC/IEEE 26514, 26531 and 26513 | Design, life cycle and review of user help |
| ISO 9241-110 and ISO 24495-1 | Interaction and plain language |
| DITA | Topic design; XML is not required |
| WCAG 2.2 AA and criterion 3.3.5 | Access and context-sensitive help |
| WAI-ARIA | Use native semantics first |
| BCP 47, CLDR and ECMA-402 | Language and locale |
| OWASP ASVS 5 and applicable privacy rules | Safe use and data protection |

### Encapsulation and scope

Help is one presentation artefact. It has three parts.

| Part | Role |
|---|---|
| Compiler | Finds and checks help files. Builds a safe set of topics and links (the corpus). |
| Help Engine | Finds the right topic. Checks its release, language and access. Provides browse and source-qualified search through Search when selected. |
| Help System | Shows the help to the user. Owns all Help screens and controls. |

The compiler and engine use TypeScript and work without Nuxt. The Help System is an optional Nuxt layer. The host (the app that joins the parts) composes Help once. It does not need to write Help code.

The compiler and engine own their private processing and use public contracts only. The host owns selection, trusted bindings and app-specific placement. Browser input is untrusted. Help checks current rights before protected disclosure. See [Security](security.md) and [Composition](composition.md).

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

No Help-owned authoritative article database, business records, publishing workflow, durable mapping commands, outbox, scheduled work, generic import/export, consent store or independent provider lifecycle is required. Help owns derived and transient information; its model and cleanup still apply. Printing and links are permitted article presentation, not unrestricted data export. Source owners retain authoritative correction, retention, preservation and erasure. Optional provider change notices are not a mandatory event or scheduler dependency.

There is no outstanding choice of core framework or mandatory hosted provider. Tool selection and exact implemented signatures belong to implementation. Logging's help contribution is information exchange, not a reverse dependency on Help. Help's optional diagnostic submission uses the independent binding and invocation order in [Composition](composition.md#dependency-direction-and-cycle-prevention); the design does not authorise a recursive call or a change to Logging's accepted scope.

## 2. Functional design and lifecycle

[Functional design](functional-design.md) defines owned behaviour. [Data model](data-model.md) defines information and lifecycle. [Operational requirements](operational-requirements.md) defines bounds, readiness and failure recovery.

## 3. Public interfaces

[Public interfaces](public-interfaces.md), [HTTP API](http-api.md) and [error catalogue](error-catalogue.md) specify the public contract. The implemented root CONTRACT.md belongs in the owning package.

## 4. Roles, permissions and data protection

[Security](security.md) owns the access and protection requirements.

## 5. Dependencies and composition

[Composition](composition.md), [configuration](configuration.md) and [operational requirements](operational-requirements.md) govern binding, settings and lifecycle.

## 6. Presentation, help and internationalisation

[Presentation](presentation.md), [native help](help.md) and [internationalisation](internationalisation.md) apply independently. Presentation is optional; Help still supports headless resource processing. Native help and message resources remain independent of GUI enablement.

## 7. Acceptance criteria

[Acceptance criteria](acceptance-criteria.md) defines the conditions for G2, G3 and applicable G4 under the [development protocol](../../../CONTRIBUTING.md#four-acceptance-gates). The canonical specification and [descriptor](artefact.json) define intended behaviour, not implementation or verification status.
