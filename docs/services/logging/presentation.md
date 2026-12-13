# Logging — Presentation

**Summary:** Defines the optional workspace, six public screen components and their authorised interactions (LOG-07).

### Embeddable presentation

Under [ADR-0009](../../decisions/ADR-0009-headless-capability-layers.md), publish the complete Logging workspace and each of its six screens as independently consumable public Vue components through the optional Nuxt presentation entry point. A host may render the workspace, render a single screen in an existing page or panel, or use the supplied default routes. Default pages compose the same public screen components; do not maintain a second implementation. Allow default page registration to be disabled independently of component availability, and disable the entire presentation part independently of the headless service and explicitly enabled API.

Once Logging is composed, ordinary component invocation must be sufficient to render a functioning screen. Logging owns its typed client, data loading, enforcement of supplied access decisions, screen state, validation, commands, navigation intent, error handling and cleanup. The host supplies its existing authenticated context, permitted scope, effective theme and locale through documented composition inputs; screen inputs select context but never confer authority. Use documented component inputs and emitted navigation or selection events, with configurable destination resolution, so embedded screens do not assume the default route hierarchy or take over the host router, layout, global navigation, theme or application shell. Resolve cross-screen navigation within the host's configured placement; when a destination is not available, omit or disable its link without disabling unrelated functions. Preserve accessibility, focus, container reflow and equivalent authorised functionality when embedded; support independent instances without leaking state or authority between scopes, and cancel instance-owned work on removal. No iframe, separate application, consumer-written Logging wrapper, store or API adapter is required.

Document public component entry points, inputs, emitted events, context and navigation configuration, page registration, disabling and minimal workspace and single-screen composition examples in root `CONTRACT.md`. Ordinary component invocation is consumption, not composition, under ADR-0012; required host wiring still counts towards the 50-line ceiling.

### Common workspace behaviour

Design intuitive, visually appealing and readily understandable screens: purpose, information hierarchy, available actions and navigation must be visually evident without reliance on colour or icons alone. Use a responsive operational workspace with consistent icon-led, labelled section navigation, clear headings, semantic status indicators, grouped filters and controls, and accessible record views. Prioritise task completion, legibility, discoverability and predictable interactions across devices and input methods; avoid unnecessary complexity. Use UI Library components and Theme Manager's semantic tokens under the [Presentation Standard](../../standards/presentation-standard.md), including conformance to the governing published WCAG Level AA baseline (currently WCAG 2.2), keyboard and touch operation, assistive technology, localised messages and formatting, light/dark modes and container-aware reflow. Review the published standard at release; adopt successor requirements through the governing Presentation Standard, never treat a working draft as a conformance standard. Preserve equivalent authorised functionality at desktop, tablet and mobile widths. The host controls route placement, navigation and branding and may disable the workspace without disabling the core.

All data and commands use the [public HTTP mappings](http-api.md) through Logging's typed client. `getAccess` projects decisions from Authorisation using trusted Identity and Authentication context; Logging exposes permission-addressable navigation, routes, panels, fields and controls. The host uses the access result for its navigation entry. Re-evaluate on scope or session change and revocation; unavailable decisions fail closed, clear previously visible protected state and cancel obsolete requests. Direct navigation and each API operation remain server-authorised. A workspace grant alone exposes no diagnostic data. Open the first permitted screen if Overview is unavailable; omit navigation and refuse access if none is permitted.

Each screen presents its permitted scope, observation time, coverage and freshness where applicable. Use bounded server-side queries, stable cursor pagination, debounced filters and bounded refresh; cancel superseded requests and do not fetch hidden data. Preserve permitted filter context on navigation without putting sensitive data in URLs. Distinguish loading, empty, partial, stale, restricted, unavailable, degraded and unknown results; never present missing data as zero or success. Show actionable localised errors and retry only where safe.

Protected commands show target scope, purpose, consequences, applicable preservation constraints, required assurance and approval before submission. Use explicit confirmation for consequential changes, stable request identity and revision checks. Show pending, completed, refused, blocked, unavailable and uncertain outcomes; track authorised results with bounded refresh and allow safe reconciliation rather than blind resubmission. Recheck access before displaying results or downloading data.

### Screen definitions

The following routes are defaults under the protected administration namespace. All screens require `logging.presentation.read` plus the applicable operation permissions in [Public interfaces](public-interfaces.md); the permission column identifies the additional grants. Partial grants expose only the relevant permitted panels and actions.

#### Overview — `/admin/logging`

| Aspect | Requirement |
|---|---|
| Purpose | Assess operational diagnostic health and identify issues requiring investigation. |
| Presentation | Scoped diagnostic totals and severity distribution, recent errors and fatal diagnostics, diagnostic submission loss and throttling, backlog age, destination health and observation coverage. Use summary indicators, an accessible severity chart or equivalent table, and recent-record links. Distinguish diagnostic severity from service health. |
| Interaction and behaviour | Select permitted source and bounded time range, refresh or use bounded automatic refresh, and drill down to the explorer or delivery screen with applicable filters. Disable unavailable drill-downs. |
| Public operations | `getSources`, `getSummary`, `queryRecords`, `getHealth`, `getSinks`. |
| Permissions | `logging.read` for diagnostic totals and recent records; `logging.health.read` for health; `logging.delivery.read` for destination information. Source discovery uses the applicable panel's permission and purpose. |
| Help resources | Context `logging.overview`; see [native help](help.md). |
| Internationalisation resources | Message family `logging.overview.*`; see [internationalisation](internationalisation.md). |

#### Diagnostic explorer — `/admin/logging/records`

| Aspect | Requirement |
|---|---|
| Purpose | Find and compare relevant diagnostic records within authorised scope. |
| Presentation | Paginated records with permitted occurrence time, severity, source, code, category, operation, live/imported origin and qualified lifecycle and delivery state. Provide a readable table or equivalent responsive record layout. |
| Interaction and behaviour | Structured search by supported code, operation, reference and correlation ID; filters for source, date range, severity, category and origin. Use supported stable server-side ordering and cursor navigation. Open detail and follow permitted correlation and resource references without exposing inaccessible associations. |
| Public operations | `getSources`, `queryRecords`, `getRecord`. |
| Permissions | `logging.read`; delivery and policy details require their corresponding read permissions where applicable. |
| Help resources | Context `logging.explorer`; see [native help](help.md). |
| Internationalisation resources | Message family `logging.explorer.*`; see [internationalisation](internationalisation.md). |

#### Record detail — `/admin/logging/records/:id`

| Aspect | Requirement |
|---|---|
| Purpose | Understand a diagnostic's origin, meaning, handling and qualified outcome. |
| Presentation | Permitted structured diagnostic fields, producer provenance, references, occurrence/receipt/commit times and time quality, policy references, persistence, destination attempts, lifecycle and import provenance. Use labelled detail groups and chronological permitted lifecycle and delivery history; identify gaps and transformations. |
| Interaction and behaviour | Return to the preserved explorer context, navigate to related permitted records, inspect destination and policy projections, and open applicable data-management or delivery actions with the record selected. Restricted or erased content is not reconstructed. |
| Public operations | `getRecord`, `queryRecords`, `queryDelivery`, `getPolicy`; lifecycle history through the permitted record projection. |
| Permissions | `logging.read`; `logging.delivery.read` and `logging.policy.read` for protected delivery and policy projections; relevant command grants for linked actions. |
| Help resources | Context `logging.record`; see [native help](help.md). |
| Internationalisation resources | Message family `logging.record.*`; see [internationalisation](internationalisation.md). |

#### Delivery and destinations — `/admin/logging/delivery`

| Aspect | Requirement |
|---|---|
| Purpose | Diagnose destination failures and manage safe delivery recovery. |
| Presentation | Permitted destination status, backlog, attempts, acknowledgement evidence, failure and uncertainty codes, retry eligibility and observation coverage. Distinguish stored diagnostics from delivered diagnostics. |
| Interaction and behaviour | Filter by permitted destination, source, time range and supported record filters; inspect individual attempts and follow permitted record links. Request retry only when eligible; reconcile uncertain effects before retry. Show operation status and qualified provider outcomes; never imply successful delivery from command acceptance. |
| Public operations | `getSinks`, `queryDelivery`, `getHealth` where authorised, `getRecord`, `retryDelivery`, `reconcileDelivery`, `getOperation`. |
| Permissions | `logging.delivery.read`; `logging.health.read` for health queries; `logging.read` for record links; `logging.delivery.retry`, `logging.delivery.reconcile` for commands; `logging.operations.read` and underlying authority for command status. |
| Help resources | Context `logging.delivery`; see [native help](help.md). |
| Internationalisation resources | Message family `logging.delivery.*`; see [internationalisation](internationalisation.md). |

#### Settings — `/admin/logging/settings`

| Aspect | Requirement |
|---|---|
| Purpose | Understand and request authorised changes to effective Logging settings. |
| Presentation | The eight [configuration areas](configuration.md), permitted effective and inherited values, scope, authority, revision, constraints and activation status. Distinguish read-only settings, dynamic changes and restart/migration requirements. Never display secrets or private key material. |
| Interaction and behaviour | Select permitted configuration scope, edit eligible values, validate against published configuration definitions, review changes and submit with expected revision and required approval. Reflect responsible policy-owner outcomes, validation failures and conflicts; retain the current effective revision until activation is confirmed. Host-owned settings are read-only or managed through the host's authorised configuration surface. |
| Public operations | `getPolicy`, `updatePolicy`, `getOperation`. |
| Permissions | `logging.policy.read`; `logging.policy.change` for eligible changes; `logging.operations.read` and underlying authority for command status. |
| Help resources | Context `logging.settings`; see [native help](help.md). |
| Internationalisation resources | Message family `logging.settings.*`; see [internationalisation](internationalisation.md). |

#### Data management — `/admin/logging/data-management`

| Aspect | Requirement |
|---|---|
| Purpose | Perform governed data portability and lifecycle operations. |
| Presentation | Permitted export criteria and formats, archive selection and validation results, import counts and provenance, retention and preservation status, restriction and erasure outcomes, provider-rights actions and scoped operation history. |
| Interaction and behaviour | Request bounded exports by permitted scope, query and purpose; monitor readiness and retrieve authorised content before expiry. Submit supported archives through bounded upload with purpose and required approval; show validation and import outcomes, duplicates and refusals. Inspect permitted records and applicable preservation constraints before restriction, erasure or provider-rights commands. Run bounded retention batches and follow authorised command progress. Do not treat an accepted command as completed disposal or import. |
| Public operations | `queryRecords`, `getRecord`, `getPolicy`, `exportRecords`, `getExport`, `importArchive`, `getImport`, `runRetention`, `restrictRecord`, `eraseRecord`, `applyProviderRights`, `queryOperations`, `getOperation`. |
| Permissions | At least one applicable data-management permission; expose each operation only with its [public operation grant](public-interfaces.md). `logging.read` and `logging.policy.read` govern record and policy projections. `logging.operations.read` and underlying authority govern operation history and status. |
| Help resources | Context `logging.data-management`; see [native help](help.md). |
| Internationalisation resources | Message family `logging.data-management.*`; see [internationalisation](internationalisation.md). |

## Contextual presentation and host placement

Publish the same stable context identifiers on default and embedded screens through public UI markers/slots. The host independently composes Help's single global top-right toolbar entry and optional local context controls. Logging neither invokes Help nor maintains its viewer or context resolver. Without Help, omit the controls; all labels, corrections and Logging workflows remain usable. Apply [help](help.md) and [internationalisation](internationalisation.md) independently of optional GUI enablement.
