# Organisation Console — Composition Record

Organisation Console composes organisational administration, declarative organisational archetypes and source-directed user journeys. Type: composition; subtype: application; classification: presentation; domain information ownership: none. OC-01 and OM-D01–06 apply as reconciled below under ADR-0016, ADR-0018, ADR-0019 and ADR-0022. No separate Organisation Model artefact, durable definition catalogue or implemented contract is approved.

## 1. Purpose and ownership

Provide one accessible, role-aware organisational dashboard and authorised journeys for companies, charities, clubs, sole traders, councils and other supported organisation types. A person may manage multiple independent groups or tenants, but their information and authority must remain separate. `organisation-console` supersedes the narrower `company-console` label.

**Owns:** release-versioned declarative archetype composition definitions, structural validation and compatibility, reusable application composition logic, the presentation contract; optional section and action descriptors; arrangement of source-owned views; explanatory labels/message keys; navigation intentions; loading, partial, denied and error states; and disposable screen state (such as an open tab or filter).

**Does not own:** business records or decisions concerning tenants, groups, identities, governance owners, permissions, effective organisation-specific archetype selections or overrides, actual appointments or reporting chains, billing, subscriptions, payments, quotas, documents, compliance, tasks, audit evidence or reports. No authoritative business datastore, event stream, policy engine, report engine, provider connector, platform-operator console, or general workflow orchestrator is justified. The host owns routes, sidebar, application shell, branding, session integration and assembled capability availability. Domains own their operations, durable events/outboxes and evidence. A menu item is never an entitlement or permission grant.

**Critical distinctions:** installation ≠ tenant ≠ group ≠ real-world organisation ≠ payer; organisational parentage gives no implicit access; payment ≠ entitlement ≠ technical enablement ≠ authorisation; a published legal notice does not prove applicable compliance. Routine platform-operator authority is not permission to browse customer data.

### Applicability and unresolved matters

No Console-owned durable domain records or independent domain HTTP API; host and source contracts provide applicable transport. Exact composition transport and export signatures remain for design reconciliation. Source errors retain source ownership; Console-owned validation and presentation error definitions require completion during G1. Effective settings are owned by Configuration. Quantitative operational targets require G1 reconciliation.

Apply the [organisational responsibility allocations](../../architecture/responsibility-boundaries.md#organisational-positions-appointments-and-reporting-relationships). Job supplies position definitions for employed and non-employed contexts. Console resolves actual appointments and reporting relationships through designated source authorities, showing provenance, effective dates and limitations. Where no existing owner or external authority supports the requested lifecycle, refuse native creation or amendment; do not substitute a Console or IAM record. Office and other organisational specialisations reuse the public composition contract for common functionality. Exact provider contracts, schema versions, error definitions, performance targets and composition packaging require the complete individual conceptual design review. This consolidation does not certify G1 or any implementation gate.

## 2. Functional design and lifecycle

### Archetype composition

OM-D01–06 and OC-01: Console owns reusable release-versioned declarative composition definitions and their framework-independent validation. No separately installed model service, arbitrary executable definition code, tenant-authored durable publication catalogue, second dashboard, shadow IAM graph or independent database is introduced. Office and other organisational specialisations reuse common validation and workspace assembly through the published composition contract and may contribute their own definitions; the host selects compatible contributions. An organisation may choose and override permitted settings through Configuration; no template grants access, entitlement, actual appointment, legal status or enablement.

| Model | Meaning and lifecycle |
|---|---|
| ArchetypeDefinition | Namespaced stable ID, release/version, schema/dialect, label/message references, typed structural fields and constraints, optional position and relationship types, requested role/feature profiles, proposed defaults, provenance and compatibility. Source contribution owns its content; Console owns common composition shape and validation. |
| DefinitionRevision | Immutable release-bound version/digest, source, applicability/effective interval if declared, withdrawal/retirement and compatibility. Retain authorised provenance; no runtime publication state or separate durable master. |
| PositionType and RelationshipType | Declarative names, allowed endpoint types, direction and structural constraints only; no actual position assignment, reporting relation or access inheritance. Use Job for authoritative organisational position definitions, including employed and non-employed positions; archetype types are not position records. |
| SelectionProposal | Definition/version, applicable target scope, proposed modules/defaults, unmet prerequisites and warnings; transient, never applied state. |
| MigrationPreview | Old/new version, compatibility, affected setting/reference categories, required owner actions, conflicts and limitations; transient, no automatic mutation. |
| EffectiveSelection | Configuration-owned selected definition reference/version and approved overrides, scope and revision; Console reads through public contract. |

Validate schema, types, references, contribution identity, duplicate/conflicting declarations, permitted modules, compatibility and bounded complexity. Reject untrusted code, unsafe remote references, prototype pollution, recursive/excessive structures and unsupported dialects. Resolve selected release definitions deterministically; missing, withdrawn or incompatible definitions give explicit unavailable/conflict status and do not silently replace an applied version. Use canonical public schema and typed definitions under Information architecture. JSON Schema 2020-12 and permissively licensed Ajv are candidate validation foundations; preserve licence/security qualification. No external provider or datastore is essential for pure validation.

Preview proposed composition and distinguish requested capability, entitled, installed, provisioned, enabled, ready and authorised states using applicable source evidence. Unknown is not enabled. Role and position hints remain suggestions. Host selects and binds actual compatible providers; no duplicate owner rules. Apply effective selections only through Configuration's authorised operation with expected revision and idempotency. Recheck applicable policy/procedural conditions and domain preconditions at the responsible owner. Migration requires impact preview, authorised owner actions, explicit compatible version selection and recoverable outcomes. No silent changes, cross-owner writes or rollback assumptions. Configuration owns its own committed events and evidence; Console may produce accountable evidence for its own protected access or composition action, not fabricated publication events. Source owners retain original authoritative facts.

Use bounded batching and concurrent independent reads, minimise sensitive disclosure and distinguish pending, accepted, completed, refused and unknown outcomes. No optional section, Logging or Reporting outage blocks unrelated operations; required authority or policy evidence fails closed. Clear scope-bound presentation state on context change and reject late responses. Preserve historical version references where lawful and qualify missing source evidence. Apply governing lifecycle, dependency and security requirements.

### Workspace lifecycle

1. The host supplies a trusted **candidate** organisation/tenant/group context and supported public adapters. Identity and Authorisation supply **permitted** context choices and access decisions; the console never derives them from a raw login or a client-provided identifier.
2. Selecting a context clears earlier scoped view models, forms, caches, cursors, action tokens and in-flight results. Late responses must not repaint the new context. Restored context is revalidated.
3. The console displays only configured and authorised sections using source-provenanced reads. Distinguish disabled, not enabled, not entitled, not authorised, unavailable, pending, restricted and unknown when the source can substantiate the distinction. Missing required rights fail closed; an unavailable optional section does not disable unrelated work.
4. A confirmed user action is forwarded **to the owning capability**, with the necessary trusted identity/scope, resource, revision, assurance, operation/correlation and idempotency references. The owning service reauthorises and determines the result; a client form or visual control cannot enforce a business rule.
5. Display the source's `accepted`, `pending`, `completed`, `rejected` or `unknown/uncertain` result, with safe recovery guidance and owner status lookup. Timeouts, duplicate requests and remote-provider ambiguity do not establish success or failure.

Presentation views may be `loading`, `available`, `empty`, `partial`, `denied` or `error`. This is **disposable UI state**, not a second business lifecycle. Host/console failure cannot roll back or complete an owner transaction.

## 3. Public interfaces

### Archetype public interfaces

Conceptual operations, not implemented export names. Retained OM identifiers describe applicable semantics; durable Model-only operations are explicitly excluded.

| ID | Operation / information | Result and constraints |
|---|---|---|
| OM-I01 / OM-O02 | Validate definition or proposed contribution | Bounded structural and compatibility results, safe field diagnostics; no live provider needed for pure validation. |
| OM-O01 / OM-O04 / OM-O07 | Resolve, list or export selected release definitions and type vocabulary | Version/digest, provenance, scope, applicability and compatibility; no actual group or appointment records. Protect non-public contribution disclosure. |
| OM-I03 / OM-I04 | Resolve trusted organisation context and effective selection | Identity owns actual context; Configuration owns selected version and overrides. Unknown protected context refuses affected operation. |
| OM-I05 / OM-I06 / OM-O03 | Preview role/feature/default proposals | Authorisation, Subscription, host and source facts independently qualify suggestions; no grant or provisioning. |
| OM-I07 | Obtain applicable legal/privacy/verification constraints where required | Qualified owner evidence only; no independent legal decision. |
| OM-I08 / OM-O05 | Preview migration and forward authorised selection/change intent | Configuration or relevant owner validates and commits; preserve pending/unknown and status reference. |
| OM-I02 / OM-O06 | Definition publication and committed lifecycle events | No Console-owned durable publication operation or outbox. Release contribution activation follows host release selection; effective setting events belong to Configuration. |

Pure validation must be independently consumable without GUI or IAM; protected workspace, applied configuration and selected features require their actual contracts. No arbitrary universal request envelope. Use stable revision and operation identity, authorised scope and provenance where applicable. Source owner validates direct commands, not Console presentation.

The [archetype public interfaces](#archetype-public-interfaces) complement the workspace interfaces below. No independent durable definition publication API is provided.

### Workspace inputs

These are **approved conceptual information surfaces**, not deployed endpoints or exact exported signatures.

| Source (need) | Input to console | Validation/absence |
|---|---|---|
| **Host/Application Compositions** (essential) | Application/audience, trusted candidate context, installed capability adapters, navigation/shell choices, theme/locale and feature selection | Host owns assembly; absent adapter hides or links its section; no fabricated permissions |
| **Authentication, Identity, Authorisation/IAM Integration** (essential for protected views) | Verified session/assurance/recency, allowed tenant/group/resource contexts, current governance/recovery state and server-checked operations | Deny stale/absent rights; apply required owner-side assurance and any applicable policy-defined procedure |
| **Configuration** (conditional) | Effective selected archetype/version, labels, features and permitted settings | Console validates release definitions; Configuration owns applied choices; archetype does not grant membership, legal authority or entitlements |
| **Subscription, Pricing, Billing, Invoice, Payment Gateway and provisioning owners** (conditional) | Versioned plans/prices, payer, seats, entitlement, settlement, invoices, provisioning and grace/restriction status | Preserve separate source truths and provider uncertainty |
| **Storage and resource owners** (optional) | Quota policy, actual enforcement and measured use, with scope and as-of time | Measured use is not an admission or allocation decision |
| **Workflow, Task, Notifications** (optional) | Scoped pending approvals, tasks and notices | Source owns queue, delivery and state changes |
| **Publisher, Privacy, Legal Compliance** (conditional) | Approved documents, publication and separately qualified disclosure, retention, hold and jurisdiction restrictions | A document's publication is not legal certification or operative access policy |
| **Audit, Reporting** (optional) | Independently authorised evidence and report projections, freshness, coverage, export and review status | Partial/unavailable feeds remain labelled; the console never infers empty success |
| **Other domain screens** (optional) | Published permitted read models, actions and optional view descriptors | No private database/schema imports or undeclared business operations |

All source views carry the **applicable** tenant/resource scope, provenance, source version/revision, effective or observed time, completeness and disclosure qualifications. Do not mandate one universal request object; validate user-supplied context, resource IDs and form inputs as untrusted.

### Workspace outputs

| Recipient | Output and meaning |
|---|---|
| **Host and sidebar** | Optional landing/section descriptors, supported navigation intents, locale/message keys, presentation and availability information; the host alone places routes and menus |
| **Authorised user** | Context-labelled dashboard, permitted actions and read models showing source, freshness, incompleteness, denial or uncertainty |
| **Owning domain/API adapter** | **User intent**, not authoritative command completion: target, parameters, selected scope, expected revision, assurance and idempotency/correlation where needed; owner may reject or require approval |
| **User and host** | Source-preserving operation reference, accepted/pending/completed/rejected/unknown state, safe error/message key, recovery/status lookup and next permitted step |
| **Logging/Observability, Audit** (conditional) | Minimised technical diagnostics and separately accountable **console-originated** actions through trusted host/owner interfaces; domains produce evidence for their own business decisions |
| **Reporting/exports** (optional) | Authorised report, refresh, preview or export **requests** to the Reporting owner; not independent analytics, files or retention |

**Five presentation responsibilities:** (1) describe available sections, (2) render an authorised dashboard, (3) request a context change, (4) forward an action intent to its owner and (5) display the owner's result. Suggested labels `describeSections`, `renderDashboard`, `requestContextSelection`, `submitOwnerIntent`, `mapOwnerResult` are **illustrative**, not a published API.

There is **no console-owned authoritative business command/query API or committed business event**. Domain outbox consumers tolerate duplicates, late delivery and replay; a notification may prompt a scoped authorised refresh but cannot grant access. No exactly-once or implicit transaction guarantee is promised.

### Reciprocal information and ownership

Cooperation is at **public contracts through host composition**, not a mandatory package import or dependency cycle.

| Cooperating responsibility | Console receives | Console sends; retained owner |
|---|---|---|
| Host, `ui`, Theme Manager | Routes/shell, semantic tokens, responsive/accessibility primitives, locale | Dashboard/section descriptors and navigation intentions; host owns routes/appearance |
| Authentication, Identity, Authorisation | Caller, allowed contexts, governance/assurance/decisions | Scoped read, context-change and governance intents; IAM owns identities, access and transfer |
| Configuration | Effective selections, settings and provenance | Validated release definition and permitted selection/edit intents; Configuration retains applied values |
| Commercial and resource capabilities | Subscription/billing/payment/provisioning/usage facts | Authorised service/change requests; source owns amounts, settlement and enforcement |
| Workflow, Task, Notifications | Work/decision/notice states | Approved intents/acknowledgements; owners retain queues and deliveries |
| Publisher, Privacy, Legal Compliance | Approved documents and restrictions | Document/navigation/approval intents; owners retain policy and applicable legal assessments |
| Error Normalisation, Logging, Audit, Reporting | Safe errors, diagnostics, authorised evidence and derived reports | See the precise exchange and non-substitution rules below |

<a id="error-normalisation-diagnostics-accountability-and-reporting--approved-cooperation"></a>

### Error Normalisation, Logging, Audit and Reporting

| Neighbour | Information sent **to** it | Information received **from** it | Boundary |
|---|---|---|---|
| [`error-normalisation`](../../libraries/error-normalisation/stateless-library-record.md#conceptual-public-contract-inputs-and-outputs) | Source error/code and approved versioned mapping, trusted correlation and public/technical disclosure profile | Pure safe standard code, optional category, `messageKey`, field/recovery hint and explicit uncertainty | Stateless library; cannot infer commitment, authorise retries, log or audit |
| [Logging](../../services/logging/services-record.md) | Trusted host/server technical failures: dashboard/adapter/load errors with minimal code, severity, source/scope and correlation | Intake `accepted/rejected/throttled/unavailable/uncertain`, authorised diagnostic records and qualified sink health | Technical diagnostics, not proof of business completion, sink delivery or Audit receipt; browser telemetry requires protected adapter |
| [Audit](../../capabilities/audit/capability-record.md) | Selected, independently authorised **console-originated** sensitive access/export/admin attempt evidence with verified actor, scope, source and actual outcome | Scoped, redacted timelines, integrity/coverage/review and accepted/pending/rejected/uncertain evidence receipt | **Domain owner** submits evidence of domain decisions; a click, log line or Audit receipt never proves a business transaction committed |
| [Reporting](../../capabilities/reporting/capability-record.md) | Authorised report selection, scoped parameters, preview/generation/refresh/export request | Derived report, reference, execution/export status, source cut-off, freshness, completeness and provenance | Reporting owns analysis; sources own business facts, Audit owns evidence; unavailable reporting does not block core administration |

A normalised error is a **safe description**; a log is a **technical diagnostic**; an Audit record is **accountable evidence**; a report is **derived analysis**. None substitutes for another. A Logging outage normally cannot invalidate an otherwise valid operation. If risk policy mandates Audit capture, the **owning** service determines the safe blocking/recovery behaviour. Correlation references do not grant access.

## 4. Roles, permissions and data protection

- **Authorise at execution:** server-side and per resource, tenant, subject, action and purpose; check again after revocation, context change or assurance expiry. A visible button is only a UI affordance. Separate roles, entitlements, effective configuration and technical availability.
- **Privileged governance:** support verified human owners, phishing-resistant/recency assurance where required, applicable policy-defined procedures, last-owner safeguards, disputes and safe recovery. The console cannot self-authorise ownership changes.
- **Privacy:** minimise fields, prevent cross-tenant/small-group inference, redact confidential data and sensitive errors, avoid secrets/personal data in URLs, browser persistence, analytics and logs; obey qualified legal holds/retention and disclosure limits. Clear scoped state on logout or context change; avoid SSR/hydration leakage.
## 5. Dependencies and composition

Pure archetype validation and preview do not require live IAM, Configuration or a database. Protected workspace operations require the declared IAM contracts; applied archetype selection requires Configuration. Policy, Workflow and other domain contracts are required only for the selected operations that depend on them. Missing mandatory results prevent affected operations; optional sections degrade independently. Host supplies resolved compatible releases, trusted context, bindings, routes and theme; Console provides reusable composition and validates contributions without private imports. Apply the Composition Standard and ADR-0012; no universal application-wide line ceiling. OC-01 permits reusable composition packaging subject to independent contract and acceptance; no separate runtime deployment is required.

- **Configuration:** use approved labels, optional sections, presentation preferences and safe defaults. No tenant setting can weaken governing security/privacy requirements. The host owns enabled capability selection.
- **Providers and infrastructure:** no separate database, external provider, search engine, queue or service is needed for native UI composition. External payment/identity/storage systems remain behind their owner adapters. Display effective/reconciled timestamps and uncertainty. Underlying headless owner capabilities operate when the console is disabled.
- **Performance:** avoid N+1 dashboard reads and unbounded sensitive data fetches. Bound, defer and paginate optional sections; isolate failures; ensure useful initial render, safe caching and accessible live status without sacrificing authorisation, freshness or SEO/UX requirements.

### Host composition — architectural integration

The representative host supplies an authorised capability link and optional dashboard card. Host controls routes, branding and shell; Console contributes reusable workspace and archetype composition through its public contract. Preserve tenant isolation on context change and source-side assurance, access and business decisions. Local unauthenticated fixtures cannot establish protected acceptance.

Apply [Application Composition](../../architecture/application-composition.md).

## 6. Presentation, help and internationalisation

**A GUI is the primary deliverable.** Read-only inspection of [`nuxt-layers-test/application-test-template`](../../../RESOURCES.md#application-test-template) `master` tree `8b7b142b84b5ec2379d4e2e727914fe344187d64`: `/` is the public-style homepage, `/admin` is a host-owned capability test dashboard, and the collapsible sidebar's **Capabilities → Theme Manager** link opens `/theme-manager` in the same shell. The host supplies branding, mobile overlay, Theme Manager-backed Appearance and an explicit **Not signed in** status.

**Recommended composition:** a host-owned sibling **Capabilities → Organisation Console** entry and optional `/admin` card, opening a console dashboard in the shared shell. `/organisation-console` is an **illustrative host route**, not a contract endpoint. Host retains route placement, context integration and branding; optional management pages are source-owned. The reference test host runs **local, unauthenticated Theme Manager test mode** and is **not** evidence of safe production IAM. Protected console screens require separate authenticated fixtures and owner contracts.

| Optional screen | Primary content; owned capability |
|---|---|
| **Archetype preview and selection** | Compare release definitions, permitted module suggestions, compatibility and effective Configuration selection; show proposed versus applied settings and owner-directed change outcome. No independent definition editor or publication dashboard. |
| **Overview** (initial landing) | Selected permitted context, source-verified statuses/alerts, dashboard cards and links |
| **Context switcher** | Independently authorised organisation/tenant/group choices, visible role/boundary and state invalidation; Identity/Authorisation |
| **People and governance** | Members/invitations, owners, delegation, transfer/recovery actions and applicable procedures; Identity/IAM/Workflow |
| **Subscriptions and billing** | Plans, seats, entitlements, payment/provisioning, invoices; Subscription/Pricing/Billing/Invoice/Payment |
| **Resources and operations** | Enforced quota versus measured usage and source service-health links; Storage/domain owners |
| **Policies and documents** | Approved settings, publications, legal applicability qualified separately; Configuration/Publisher/Privacy/Legal Compliance |
| **Work and approvals** | Assigned work, pending approvals, notifications; Workflow/Task/Notifications |
| **Reports and evidence** | Authorised views/exports, provenance and coverage; Reporting/Audit |

**Minimum useful first composition:** Overview + authorised context selection + links to capability-owned screens. Add other screens only with actual public owner contracts, need and permissions. Use one accessible responsive shell, keyboard/focus/dialog semantics, screen-reader announcements, no sensitive flash on SSR, theme tokens and internationalisation. A no-GUI host still uses the domain capabilities directly.

Native help and interface messages are owned by Organisation Console. Domain screens retain their own resources.

### Native help

Supply release-versioned native help for overview, context switching, archetype preview and selection, compatibility and migration, source-directed actions, permissions, pending and uncertain outcomes, and applicable workspace sections. Stable context identifiers follow the Console namespace and selected screen/action. Public help contains only approved public material; protected organisational and administrative help is scoped to authorised audiences. Domain-specific help remains with source owners. Contribute through ADR-0011; applicable contextual and global Help entry points use host composition. Free-text discovery uses the designated Search contract when enabled. Initial en-GB content; supported locale variants follow release and audience declarations.

### Internationalisation

Own release-versioned `organisation-console` message keys for navigation, section labels, archetype labels and compatibility diagnostics, context switching, proposed/effective states, source outcome and recovery wording, loading/empty/denied/partial/stale/unavailable states, accessible labels and confirmation messages. Use approved typed parameters for names, counts, dates and revisions; no secrets or raw private errors. Initial en-GB; validate selected locale variants, fallback, formatting, pluralisation and RTL under ADR-0011 and the Presentation Standard. Domain messages remain source-owned; no duplicated translations or mandatory translation-service call per render.

### Standards and complete-source open-source libraries

**Mandatory governing floors:** [W3C WCAG 2.2 AA](../../../RESOURCES.md#w3c-wcag-22) (also ISO/IEC 40500:2025); [OWASP ASVS 5 Level 2](../../../RESOURCES.md#owasp-asvs-500) and relevant Level 3 requirements for sensitive administration; accepted ADRs, security/privacy and presentation rules. Follow WAI-ARIA 1.2 for appropriate custom widgets; [ARIA Authoring Practices](../../../RESOURCES.md#aria-apg) are guidance, not an additional mandatory certification.

**Recommended design references:** ISO 9241-210:2019 (human-centred journeys); ISO/IEC 25010:2023 (quality); ISO/IEC 27001/27002:2022 and 27701:2025 (security/privacy management); NIST SP 800-63-4 and UK NCSC design guidance (assurance/recovery); IETF BCP 47, Unicode CLDR and ECMA-402 (locale, dates, numbers/currency). Existing Clock/Localisation owners retain time and translation rules.

**Conditional legal/procurement requirements:** UK GDPR/Data Protection Act 2018, Equality Act 2010, UK Public Sector Bodies Accessibility Regulations 2018 and EN 301 549 where the deployed application and audience are in scope. Privacy and Legal Compliance determine qualified jurisdiction, effective rules and DPIA needs. A referenced standard or published notice is **not** proof of certification or legal compliance.

**Library gate:** only complete, community-available source under commercially permissive terms for required functionality—prefer MIT, BSD or Apache-2.0. No paid-only core functionality, delayed public source, restricted source-available editions or mandatory external hosted service.

| Candidate | Licence | When justified |
|---|---|---|
| [Nuxt UI v4](../../../RESOURCES.md#nuxt-ui-v4) **or** [Reka UI](../../../RESOURCES.md#reka-ui) | MIT / MIT | Accessible styled components **or** unstyled primitives through the **existing** `ui`/Theme Manager contract, not two competing UI systems |
| [TanStack Table](../../../RESOURCES.md#tanstack-table) | MIT | Complex, source-scoped member/invoice/approval tables |
| [TanStack Query](../../../RESOURCES.md#tanstack-query) | MIT | Optional read coordination if existing Nuxt fetch/caching is insufficient; partition and clear sensitive caches |
| [vee-validate](../../../RESOURCES.md#veevalidate), [Zod](../../../RESOURCES.md#zod) | MIT / MIT | Complex forms and schema feedback; owner still validates server-side |
| [VueUse](../../../RESOURCES.md#vueuse), [Pinia](../../../RESOURCES.md#pinia), [Vue I18n](../../../RESOURCES.md#vue-i18n) | MIT | Selective interaction, disposable UI state or localisation only when host contracts lack it |
| [Chart.js](../../../RESOURCES.md#chartjs) **or** [Apache ECharts](../../../RESOURCES.md#apache-echarts) | MIT / Apache-2.0 | Optional accessible reporting/usage charts, preferably with tabular alternatives |
| [Vitest](../../../RESOURCES.md#vitest), [Playwright](../../../RESOURCES.md#playwright) | MIT / Apache-2.0 | CI-based unit, integration and browser accessibility verification; not runtime dependencies |

**Before adoption:** verify the particular release, current maintenance and security, complete public source and feature availability, transitive licences/notices/assets, Nuxt/Vue/Node/TypeScript and SSR compatibility, performance/bundle impact and replacement path. These are **candidate libraries**, not installed/approved package versions. Reuse what the platform already supplies; avoid an independent UI framework or storage service for this composition.

## 7. Acceptance criteria

The complete current G1 assessment remains subject to all 38 criteria.

### Archetype acceptance conditions

Demonstrate valid/invalid bounded definitions, hostile schema refusal, deterministic release resolution, compatibility and migration preview, missing/withdrawn versions, no silent replacement or unauthorised scope disclosure, independently usable validation, Office contribution without duplicate organisational dashboard logic, and Configuration-owned selection with actual version and outcome. Verify suggested roles/features never confer grants or entitlements; actual domain appointments and records remain outside Console. Verify direct owner command enforcement, stale revisions, idempotent retry, uncertainty, optional-section failure and no fabricated publication events. G3 verifies reusable composition contract and applicable dependencies; G4 verifies representative authorised host, selected archetype, source-backed actions, context switching, accessibility and end-to-end performance under governing requirements. No operational acceptance is asserted.

### Workspace acceptance conditions

| Scenario | Required behaviour and authority |
|---|---|
| Two unrelated tenant memberships; switching or revocation mid-request | Show only separately authorised contexts; clear old caches/actions; reject late SSR/client results. IAM/host own security context |
| Restricted user follows a privileged direct link or tampers with an ID | No confidential view or action; authoritative server denial. Authorisation/domain owners |
| Parent pays for a child organisation | May see approved payer facts, **not** private child data without explicit grant. Commercial/Authorisation owners |
| Owner transfer, disputed governance or independent recovery | Require verified governance, current assurance and applicable policy-defined procedures; preserve pending/blocked state. IAM/Workflow |
| Subscription requested, payment uncertain or provisioner delayed | Display requested/settled/entitled/enabled/authorised **separately**; never fabricate completion. Commercial owners |
| Measured storage usage disagrees with upload refusal | Report source discrepancy; do not override source quota enforcement. Storage |
| Form has stale revision, unavailable access check or unknown owner error | Fail closed for protected action, show safe message and recovery route; no leaked details. Owner + error-normalisation |
| Retry/duplicate submit or delayed event | Preserve idempotency/operation reference and refresh source; do not double-execute or assume success. Domain owner |
| Logging or optional Reporting unavailable | Show safe degraded technical/reporting view; unrelated authorised screens work. Logging/Reporting/host |
| Audit required for high-risk action; evidence service fails | No fabricated audit receipt; authoritative owner applies its required evidence policy. Audit/owner |
| Published notice or export request | Do not assert legal compliance, completed report or delivered export merely from publication/acceptance. Publisher/Reporting/Legal Compliance |
| Console disabled; unsupported section; mobile/keyboard/locale modes | Underlying domain APIs still work; no fake functionality; accessible WCAG 2.2 AA responsive themed and localised screen. Host and owners |

These are **conceptual tests**, not assertions that implementation or CI has passed.
