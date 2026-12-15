# Theme Manager

Theme Manager is the foundation presentation artefact and sole authority for theme definitions, the semantic presentation vocabulary and effective-theme application. It supplies a bundled default, reusable styling and a theme library and editor. Its canonical functional scope is the accepted [Theme Manager repository](https://github.com/nuxt-layers/theme-manager/tree/0decbacb1c8566ab4e1f9d0b784a27bf4c47115e). The owner's instruction to preserve that implementation governs this record. No additional implementation, API, storage mechanism or provider is specified by this reconciliation.

## 1. Purpose and ownership

Applications and reusable screens consume the same visual language without defining their own themes. Visitors can render the bundled default; users can select a readable managed theme; editors can prepare, preview, save and delete themes where management is available. Hosts control composition, shell, navigation, initial colour mode and exposure of management. Infrastructure operators maintain the installation, not its theme policy.

Theme Manager owns the definition format, system theme, vocabulary, runtime conversion, selection and preview state, validation, fallback, managed-theme rules, library and editor. The stored definition remains the single theme record. No consumer edits the record directly or reimplements its validation or application.

The host owns the current storage adapter, policy binding, request context, site branding decisions, route protection, first paint and light/dark/system preference. IAM owns principals, membership, authentication, authorisation and assurance. Profile may own a person's preference reference; Configuration may own an application default reference. Neither supplies a Theme Manager-native preference integration. Media and Storage own actual asset bytes; UI owns its general controls; Page Builder and other presentation owners consume semantic styling without owning the theme. The artefact does not own policy definitions, entitlements, legal decisions, reports, durable workflows or general-purpose content.

Apply [ADR-0009](../../decisions/ADR-0009-headless-capability-layers.md), [ADR-0012](../../decisions/ADR-0012-trivial-composition.md), [ADR-0016](../../decisions/ADR-0016-controlled-layer-specialisation-and-composition.md), [ADR-0019](../../decisions/ADR-0019-framework-independent-software-architecture.md) and the [Presentation Standard](../../standards/presentation-standard.md). TM-01 retains the theme authority and separable runtime/management responsibilities; TM-06 retains host-controlled navigation and the existing library/editor. TM-02–TM-05 are reconciled in §§2–6: their previous enforcement, preference, revision and sharing aspirations do not enlarge the canonical implementation. Mandatory platform requirements remain in force; discrepancies and their consequences are explicit in §7.

## 2. Functional design and lifecycle

### Operating modes

| Mode | Behaviour and boundary |
|---|---|
| Bundled default | Public rendering requires no database, IAM, network theme lookup or management screen. The default is part of the package and is not a mutable stored theme. |
| Managed, mode `iam` | Theme CRUD requires the repository and trusted request actor and access providers. Without storage the management API returns 503; absent access providers fail closed. The current registration functions are private, so this mode is not available as an independently supported production host composition (§5). |
| Local development, mode `test` | Process-local store seeded with `theme-test-template`, unrestricted synthetic actor `theme-test-admin`; no IAM or database. Restart resets data. Reject test mode with `NODE_ENV=production`; never expose this fixture publicly or use operational data. |

### Semantic presentation

The default theme is `theme-manager-default`. The public semantic CSS vocabulary v1 distinguishes Fill, Pen and Edge, plus effects. Roles are floor, base, primary, secondary, tertiary, accent, muted, input, link, success, info, warning, error and notification. Required interaction states are default, hover, active, selected, visited and disabled; the vocabulary also expresses focus, pressed, on, error, loading and shadow where applicable. Consumers use meaning-based classes (for example `bg-fill-primary-default`, `text-pen-primary-default`, `border-edge-primary-default`), not colour names, raw variable names or private stylesheets. The paired surface channels normally share the role and state. Focus layers over the winning state, disabled takes precedence over interactive states, error can override the edge, and persistent selection must remain distinguishable without colour alone.

The theme defines both light and dark colour modes, type families and scales, spacing, radii, borders and focus widths, shadows, effects, responsive values, motion and asset references. The current complete vocabulary contains 1,240 editable token values; its exact cardinality, token names, defaults and value shapes come from the canonical public vocabulary and stylesheet, not a parallel catalogue in this record. The base spacing unit is not editable. Responsive breakpoint utilities use compiled literal breakpoints; changing a runtime variable does not rebuild Tailwind media queries. The host sets `html.dark`; Theme Manager supplies the light and dark values and does not implement a separate colour-mode preference service. Forced-colour and reduced-motion treatment follow the source presentation vocabulary and the Presentation Standard.

### Selection, preview and editing

- Without a selected reference, use the bundled stylesheet. A selected reference is the browser's `active-theme-id` cookie. Resolve a fresh reference by loading a readable stored theme, parsing and converting it to runtime values. The client applies the values to its document and removes previously applied values when clearing or replacing them. A failed restoration or application clears the selection and returns to the default; the runtime can expose a safe fallback message. A previously resolved matching ID can be reused during navigation; there is no continuous reauthorisation or revocation subscription.
- Effective state is whole-application preview, then active runtime theme, then bundled default. A preview is transient and separate from persisted selection; stop it to restore the active theme. Activating a theme writes its ID and clears the preview and errors. Choosing the default clears the cookie, active state and preview. Selecting from the library first loads the definition; failure displays a safe selection error and does not establish a new selection. The host may supply a preference ID, but there is no built-in personal/site/tenant precedence or automatic preference synchronisation.
- The editor copies a readable configured template for a new theme, generates a `theme-<uuid>` ID, sets name Untitled Theme, version 1.0.0, created/updated client timestamps, configured owner, private visibility and draft lifecycle. Test mode supplies synthetic creation defaults when omitted. This is the editor's workflow, not a prerequisite imposed by the HTTP create operation.
- A local working copy supports typed fields and raw JSON. Changes debounce validation and preview by 150 ms; save validates immediately. Invalid drafts retain the last valid preview; invalid raw input or validation errors prevent editor save. Preview specimens can show either mode or both; whole-application preview is opt-in. Neither preview persists a record nor changes its ownership. Leaving with changes requires discard confirmation; successful save/delete or confirmed departure stops preview. The new-theme editor requires a complete vocabulary on save; server save completes supported omissions. Contrast findings are advisory and do not determine structural validity.
- Management operates on complete definitions. Create validates and stamps the vocabulary, prohibits system themes, checks create and actual ownership plus any publication/sharing permissions, then refuses an existing ID or saves the record. Update loads the existing record, checks edit, protects system records and unchanged ID/ownership, checks publish when moving into published and share when changing visibility, then saves. Delete loads the record, rejects system themes and checks delete before removing it. Successful deletion clears the current browser selection if it matches; other browsers are not notified.
- Draft, published and archived are stored lifecycle values, independent of visibility. They are not an immutable revision history or a separate state-machine API. Any valid lifecycle may be submitted in a permitted create/update; entry into published has the additional permission above. Reading an archived or draft theme is a policy decision, not an automatic lifecycle denial. Public publication is not an access grant. The raw editor can express valid lifecycle and visibility metadata; the normal CRUD endpoints enforce the same server checks irrespective of GUI.

### Integrity, persistence and operating limits

Managed themes are canonical JSON keyed by ID in the host-supplied repository. Read validates the stored definition and completes missing vocabulary tokens from the bundled default. Invalid records or a newer/unreadable vocabulary fail the read; one invalid record may fail the entire list. Save stamps the current vocabulary version 2 without changing the submitted theme version. The default/system theme version follows the package release. Upgrade completion is derived on read and only persisted by save. Older packages may reject newer records; preserve backups before upgrade or rollback.

No database schema, tenant key, migration runner, retention service, revision history, optimistic lock, idempotency key or transactional compare-and-set is owned by this implementation. The repository supplies find, list, save and delete; it does not decide theme validity. Duplicate create detection is a read followed by save, not an atomic uniqueness guarantee. Concurrent updates may overwrite one another; list/read and mutation do not guarantee a common snapshot. Repeated deletion of a missing ID fails; repeated create may conflict. A lost response does not establish whether a write committed; re-read under current authority before retrying. No automatic merge, rollback, replay or restoration API exists. Backup, recovery, erasure, holds and storage isolation are host/provider obligations; a missing mandatory control prevents operational use rather than authorising an invented adapter.

The HTTP body limit is 256 KiB; definition limits are in §3. The list retrieves all repository records and evaluates read permissions individually; no server pagination, search, sort, bulk operation or independent throughput guarantee is defined. The workload is installation-scoped theme administration, not high-volume business transactions. Default rendering is independent of store availability; draft work is browser-local and no central worker or queue is needed. Host capacity assessment must account for full-list processing and payload size. No unverified latency, concurrency, availability or recovery SLA is asserted.

**Not Applicable:** durable scheduled work, external event publication and consumption, a separate clock service, distributed cache, search index, reporting/export service and messaging outbox are outside the canonical scope. The editor uses client clock timestamps, not authoritative audit time; no expiry calculation other than the cookie duration is owned. The authorised list is the available management view, not a reporting contribution. There is no dedicated cache invalidation or cross-session synchronisation. No independent import/export workflow exists; raw JSON editing and public value serialisation are not such workflows.

## 3. Public interfaces

The package root is the Nuxt layer; `/contracts` exports TypeScript models and synchronous value/runtime functions; `/capability` exposes package declarations; `/presentation.css` exposes the styling vocabulary. The owning [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/0decbacb1c8566ab4e1f9d0b784a27bf4c47115e/CONTRACT.md) and exported definitions own exact signatures. The public contract documents current limitations; private server registration utilities are not integration entry points.

### Information model

| Field | Type and constraints |
|---|---|
| ThemeDefinition.id | Required string, 1–64 characters matching `^[a-z0-9-]{1,64}$`; identity within repository. |
| name, description | Non-empty name ≤128 characters; optional non-empty description ≤2,048 characters. Display text, not trusted markup. |
| version, schemaVersion | Required non-empty strings ≤64 characters; version describes the theme, not a concurrency token. Stored schemaVersion is a numeric vocabulary string readable up to the current version. |
| created, updated | Optional non-empty strings ≤128 characters; editor supplies ISO timestamps, server validation does not establish authoritative time or chronological ordering. |
| ownership | Required ownerType system/user/group/organisation; opaque ownerId required for non-system, ≤256 characters. Identity references, potentially personal data. Ownership cannot be changed by update. |
| visibility | Required private/group/organisation/shared/public/system; interpretation belongs to policy. |
| lifecycle | Required draft/published/archived. |
| presentation | Required object groups colour, typography, spacing, radii, effects, responsive and assets; optional borders and motion. Typography includes families, sizes, weights, optional tracking/leading; effects includes shadow, insetShadow, dropShadow, textShadow and optional blur/perspective/tilt/aspect; responsive includes breakpoints and containers. Borders includes widths, focusRing width/offset and ring width; motion includes ease, duration and animate. Token values are non-empty CSS strings with safe key segments; the runtime validates group shapes. Asset bindings are named references with assetId and optional mediaType, not media bytes. |
| modes | Required map of modes to role/state/value maps; at most 8 modes, each at most 512 roles. Light and dark required; each present runtime role contains the six required states with non-empty string values. Runtime application uses light and dark only. |
| ThemeSummary | id, name, optional description, version, ownership, visibility and lifecycle; no full token definition. |
| RuntimeTheme | id, name, light/dark role/state strings and optional runtime presentation (typography, spacing, radii, effects, responsive, optional borders/motion); derived visual value, not an access credential or stored authority. |
| ThemeActorContext | actorId string or null, groupIds and organisationIds read-only string arrays. No explicit tenant or assurance field. |
| ThemeResourceRef | resourceType theme, resourceId; optional ownership and visibility. Authorisation request combines actor, action and resource. No explicit lifecycle or tenant field in the request. |

The exact supported keys and defaults are the exported canonical vocabulary, with grouping above. Parsing is structural/runtime validation, not proof that every CSS string, asset binding or combination is safe, accessible or permitted by policy. The producer of a runtime value remains responsible for using a trusted source. Never pass arbitrary server exception details or private theme definitions to another caller.

### Direct operations and runtime

| Typed operation | Input → Output |
|---|---|
| parseThemeDefinition, parsePersistedTheme | Unknown definition / JSON value → parsed ThemeDefinition or validation exception; no storage. |
| serializeThemeDefinition, summarizeTheme | Definition → validated JSON / summary projection; no write. |
| createCanonicalThemeDefinition, completeThemeVocabulary | Canonical creation inputs / definition → definition populated with bundled vocabulary; no record creation. |
| assertCompleteThemeVocabulary, themeVocabularyCardinality, CANONICAL_THEME_CARDINALITY | Definition → validated complete definition or exception / token counts; constant describes current complete vocabulary. |
| themeDefinitionToRuntime, legacyColourThemeToRuntime | Definition / legacy colours object → validated runtime value or exception; legacy conversion does not import stored records. |
| assertRuntimeTheme, runtimePresentationVariables, runtimeVariableName | Runtime value / presentation / role, state, mode → validation assertion / CSS name-value entries / variable name, or exception. |
| createThemeApplication | Style target with setProperty/removeProperty → application with apply, clear and appliedVariables. Applying validates runtime, replaces tracked overrides; clearing removes tracked variables. Direct calls may throw; the client runtime handles fallback. |
| THEME_MODES, THEME_INTERACTION_STATES | Read-only vocabulary constants for light/dark and required interaction states. |
| useThemeRuntime | Reactive activeTheme, previewTheme, effectiveTheme, hasActiveTheme, activeThemeName, selectedThemeId and error. activate(RuntimeTheme), preview(RuntimeTheme), clearPreview(), useDefault(), failToDefault(reason?) perform synchronous browser/app state changes described in §2. Null effective theme means stylesheet default. No independent IAM decision occurs in these client calls. |
| useThemeManagement.previewTheme, stopPreview | Definition → transient runtime preview / clear; synchronous, no store mutation. |

### HTTP operations

All management requests are asynchronous. Read responses carry the indicated model; successful writes return `{ success: true, id: string }` (the typed client write resolves void). The HTTP path ID is URL-encoded by the client. Create/update accept JSON only within the size limit in §2. There are no separate publish, share, assign, import, export or selection endpoints.

| Typed operation | HTTP method and path | Permission | Input → Output |
|---|---|---|---|
| useThemeCapabilities | GET /api/theme-manager/capabilities | None | No input → storage and testMode booleans; storage indicates provider presence, not verified readiness. |
| listThemes() | GET /api/themes | theme.read per record | No filter → permitted ThemeSummary[]; denied entries omitted. |
| loadTheme(id) | GET /api/themes/:id | theme.read | ID → validated, vocabulary-completed ThemeDefinition; absent or refused 404. |
| createTheme(theme) | POST /api/themes | theme.create; ownership; conditional theme.publish/share | Definition → success ID; duplicate 409. |
| updateTheme(theme) | PUT /api/themes/:id | theme.edit; conditional theme.publish/share | ID and complete definition → success ID; ID mismatch 404, changed ownership/system 403. |
| deleteTheme(id) | DELETE /api/themes/:id | theme.delete | ID, no body → success ID; absent 404, system 403. |

Direct HTTP access enforces the same server-side CRUD rules, but does not require the editor's template workflow, explicit delete confirmation, contrast review or a separate procedural completion receipt. Update/delete look up records before mutation permission is checked; unlike read, refusal may be 403 rather than the absent-record 404. The server does not expose a separate transactional outcome or idempotency receipt. A successful response means the repository call returned; it is not proof of durable commit by an arbitrary adapter.

### Errors

Theme Manager owns the following catalogue. Error Normalisation supplies the bounded public and diagnostic projections; it does not determine the business result. Message keys are `theme-manager.error.<suffix>`; the public data contains schemaVersion, code, category, messageKey and retry, with a fixed safe status message. No raw stack, exception string, private resource ID or inferred transaction outcome is returned. Severity is warning for 4xx, error for 5xx. Only server 5xx failures write the normalised diagnostic projection to console; no dedicated Logging contract or source log event catalogue is implemented.

| Code (prefix theme.) | Category / HTTP status | Meaning and recovery |
|---|---|---|
| invalid | invalid / 400 | Invalid definition, stored vocabulary or request JSON; correct input, no retry unchanged. |
| id-required | invalid / 400 | Missing ID; supply ID; rejected. |
| forbidden | forbidden / 403 | Access denied; no retry without authority change. |
| protected | forbidden / 403 | System theme or prohibited ownership change; no retry unchanged. |
| not-found | not_found / 404 | Absent, unreadable on read, or update ID mismatch; no retry unchanged. |
| conflict | conflict / 409 | ID already exists; check existing record, choose another ID if appropriate; conditional retry. |
| body-too-large | invalid / 413 | Above 256 KiB; reduce input; rejected. |
| storage-unavailable | unavailable / 503 | Store not configured; retry only after restoration. |
| internal | internal / 500 | Unknown server/provider failure, including missing access integration; retry unknown. |
| load-failed, list-failed | internal / 500 classification | Safe client display for failed read/list. |
| save-failed, delete-failed | internal / 500 classification | Safe client display for failed write; re-read before repetition. |
| select-failed, fallback | internal / 500 classification | Safe client display for failed selection/restoration; default fallback on restoration/application failure. |

Except explicit rejected outcomes for id-required and body-too-large, the source catalogue supplies unknown outcome; 5xx client codes and internal failure have unknown retry advice, storage-unavailable/conflict conditional, other 4xx no. Hostile or unrecognised errors map to generic safe failure. The raw editor may present its own local validation details for the user's draft. No new error code is implied.

## 4. Roles, permissions and data protection

The default is public presentation data. For stored themes the server obtains current actor context and calls the policy with the theme resource; it denies a negative decision, fails if a provider throws, and does not infer privileges from a selected ID. Visitors have actorId null. Role assignment, membership validity, delegated administration, policy, authentication recency and phishing-resistant assurance belong to IAM and the host. There is no fixed application administrator role, role inheritance rule or Theme Manager-owned session. The host must enforce the applicable [Identity and Access](../../standards/identity-and-access-standard.md), [Security](../../standards/security-standard.md) and [Installation Architecture](../../architecture/installation-architecture.md) controls.

| Permission | Resource and effect |
|---|---|
| theme.read | Stored theme; each list item, read and fresh selection resolution. |
| theme.create | Proposed theme; actor must match user owner or be a member of the named group/organisation. Membership alone is insufficient without policy permission. |
| theme.edit | Existing theme; owner cannot change. |
| theme.delete | Existing non-system theme; deletion affects the shared record. |
| theme.publish | Proposed theme when created published or entering published on update. |
| theme.share | Proposed theme when created non-private or visibility changes on update. |
| theme.use, theme.assign, theme.import, theme.export | Declared action vocabulary only; not asked by current implementation. They do not confer an operation or an access guarantee. |

The policy receives no explicit tenant, assurance or lifecycle field; a host would need trusted external context and an isolated repository to implement applicable decisions. The current owner model has no tenant/account key, no tenant switching or cross-tenant grant interface. An installation-wide public theme can be permitted by policy; shared, group or organisation visibility is not a grant by itself. Never interpret platform, tenant, organisational or infrastructure administration as automatic theme access. The browser cookie is shared across accounts using that browser origin; previously resolved in-memory state is not automatically cleared on identity/context change. Do not treat it as an account preference or use a selected ID as authorisation. No native account- or tenant-isolation guarantee is established. Stored-theme production use remains blocked by §7; independent installations must not share operational state or credentials.

The host applies request authentication, transport security, appropriate rate/body limits, anti-framing (`X-Frame-Options: DENY` and CSP `frame-ancestors 'none'`) and no-store headers for management. Theme Manager does not set these headers, provide CSRF or arbitrary CSS sanitisation guarantees, verify asset access or perform independent identity resolution. Restrict theme authors and review permitted definitions before use. No secrets belong in definitions, public creation settings or diagnostics. The governing security floor is not waived by the absence of a native control.

The client-readable first-party cookie `active-theme-id` stores the opaque ID only, maxAge 31536000 seconds, path /, SameSite=Lax, host-only by default, with Secure and HttpOnly not explicitly set. Activation writes it; choosing default or failed restoration clears it. It is not necessary for core rendering. There is no native consent switch, retention/erasure interface, user-account binding or storage-policy negotiation. Apply the [Privacy Standard](../../standards/privacy-standard.md); the host determines applicable notice, consent or exemption, withdrawal and retention and must not enable activation requiring consent until valid consent exists. If the existing public controls cannot satisfy mandatory policy, do not enable that mode. The source [storage register](https://github.com/nuxt-layers/theme-manager/blob/0decbacb1c8566ab4e1f9d0b784a27bf4c47115e/STORAGE-REGISTER.md) defines the storage inventory. Host/provider controls govern protected records, backup, restoration and erasure; no theme-level legal hold or data-rights receipt is implemented.

No native Audit event vocabulary, evidence receipt or Logging integration is provided. Ordinary previews and theme switches do not produce durable events. Mandatory audit, privacy, high-risk approval and procedural evidence requirements continue to apply to any operational composition that enables managed actions; no successful theme response proves that evidence or procedure exists. No unsupported production use is authorised by this record.

## 5. Dependencies and composition

| Dependency / contribution | Applicability and behaviour |
|---|---|
| Nuxt, Vue and Tailwind presentation pipeline | Nuxt layer and browser runtime; host extends the package. Semantic stylesheet supplied once before other presentation consumers; no competing theme. Public value functions do not require Nuxt runtime or a network service. |
| Error Normalisation | Required package peer (0.1.0 at the accepted source pin); host declares the peer directly. Uses synchronous normaliseError with the source catalogue and safe disclosure flags. |
| ThemeRepository | Required for stored management only; exchanges JSON via asynchronous findById(id) → JSON/null, list() → JSON[], save(JSON) and delete(id) → void. No store means 503 and bundled rendering remains. The types are exported; registration is private. |
| Actor and authorisation providers | Required for IAM-mode management. getActorContext() → actor; isAllowed({actor, action, resource}) → boolean; missing integration or failed provider fails closed. The types are public, registration is not. |
| Profile, Configuration, UI, Page Builder and other consumers | Public semantic vocabulary and value/reference cooperation through host composition; no reverse package dependency or native Profile/Configuration integration. UI and Page Builder consume the theme, not the converse. |
| Assets | Optional opaque asset reference; host or responsible media owner supplies actual files. No asset provider API, import/export exchange or external system synchronisation exists. |

The host integrates the published package at its accepted compatible revision, using the root CONTRACT.md. The default layer does not require PostgreSQL, S3, Temporal, Valkey, messaging, clock, external connectors or a dedicated service. For managed persistence the source provides neither an owner-owned PostgreSQL schema nor a public pool/resolveCaller/decide composition operation. The [Infrastructure contract](https://github.com/nuxt-layers/infrastructure/blob/a6836cea3c0758c5b3fa8cbea5988d2f83549fa1/CONTRACT.md) and [Persistence architecture](../../architecture/persistence.md) do not make that private adapter a supported provider binding. No private imports, host implementation workaround or test store substitution is authorised for operational deployment.

### Configuration

| Setting | Type / default | Scope and effect |
|---|---|---|
| runtimeConfig.themeManager.mode | iam (default) or test | Server-only installation setting; test rejected in production. Values other than test use the ordinary provider path. |
| runtimeConfig.public.themeManager.creationTemplateId | string / empty | Installation-wide editor template ID; must be readable; unset prevents ordinary UI creation. |
| runtimeConfig.public.themeManager.creationOwnerType | user/group/organisation / empty | Installation-wide editor owner type; unset prevents ordinary UI creation. |
| runtimeConfig.public.themeManager.creationOwnerId | opaque string / empty | Installation-wide editor owner ID; must match trusted actor membership for creation. Public, not a secret; unset prevents ordinary UI creation. |

Nuxt public runtime config exposes the three creation values, including through their documented environment overrides. The host sets these at deployment/composition; no runtime tenant-specific setting inheritance, native Configuration UI, setting revision or hot-update service exists. Test fallback values apply only in the synthetic mode. Missing/invalid owner or template prevents successful creation; server validates submitted definitions independently of the public settings. The cookie and preview are selection state, not configuration settings.

Initialisation consists of layer composition, bundled CSS, request/navigation restoration and client application. Capability discovery indicates store presence and test mode, not successful policy or store health. There is no Theme Manager migration, worker, readiness endpoint, health registry or shutdown procedure beyond the host and local in-memory state. No dedicated service credentials or provider SDK are needed. Host owns deployment, compatibility, persistence recovery and infrastructure observability. Do not treat a working default as evidence of managed-mode readiness.

## 6. Presentation, help and internationalisation

The library and editor are native Nuxt routes. The host controls navigation and may guard or remove pages with documented Nuxt composition; there is no published page-disable or `presentation: false` setting. Disabling page exposure does not disable the management API. The decorative logo is available as `/theme-manager-logo.png`; use an empty alt beside the accessible Theme Manager label. The host may embed an Appearance control through public runtime operations; the host owns mode switching and first paint. A second theme editor or store is not required.

| Aspect | Theme Library — /theme-manager |
|---|---|
| Purpose | View the bundled default and readable managed themes, select a theme, open creation/editing. |
| Presentation | Theme cards with names, descriptions, metadata and current selection; default/system read-only. Show loading, unavailable store, empty list or safe error. |
| Interaction | Use loads then activates; default clears selection. Create opens /theme-manager/new; edit opens the ID route. Delete is confirmed in the editor. No dedicated search/filter/pagination or bulk actions. |
| Operations / permissions | Capabilities, listThemes, loadTheme, runtime activate/useDefault. Storage availability gates management affordances; server policy remains authoritative. UI does not provide complete per-action permission discovery. |

| Aspect | Theme Editor — /theme-manager/new, /theme-manager/:id |
|---|---|
| Purpose | Create from a readable template, edit a managed definition and inspect its visual effect. |
| Presentation | Name and description; colours with role/channel/state and light/dark controls, typography, spacing, radii, borders, shadows, effects, motion, responsive, assets and raw JSON tabs. Asset references can be edited in raw JSON; no separate asset picker. |
| Interaction | Side-by-side/light/dark preview, contrast badges, specimen controls linking to the relevant colour role, optional whole-app preview. Save flushes validation; pending save and invalid input prevent save. Cancel/route departure prompts for unsaved changes. Delete requires explicit editor confirmation. Successful save/delete returns to library. Missing store or system theme is read-only; loading and errors are visible. |
| Operations / permissions | Load template/definition, createTheme/updateTheme/deleteTheme, previewTheme/stopPreview; same server permissions as §4. No separate publish/share/restore UI or privileged operation discovery. |

The semantic vocabulary supports accessible focus, contrast, responsive layouts and OS preferences. In composed screens the governing WCAG 2.2 AA baseline applies; target 4.5:1 normal text (3:1 large), 3:1 meaningful edges and focus, with applicable disabled exceptions. Editor contrast badges report pairings; a low-contrast but structurally valid theme can be saved. No claim is made that every custom theme or preview is accessible. Consumers retain semantic HTML, keyboard and assistive technology behaviour; apply the [Presentation Standard](../../standards/presentation-standard.md) for reflow, focus, forced colours and reduced motion. Source tabs support arrow keys, Home/End and focus management. Accept actual screen behaviour only on representative composed layouts.

**Help:** existing developer contract and source documentation explain integration, persistence, vocabulary/states, test mode and editor operation. Native contextual Help contribution and discoverable help topics are not supplied. **Internationalisation:** current UI and safe messages are English; no native message catalogue, locale selection, translation contribution or localisation dependency is present. Error message keys exist, but are not a translated catalogue. Theme names, descriptions and tokens are user data, not automatically translated. These are limitations against applicable [ADR-0011](../../decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) and the Presentation Standard, not instructions to add resources or alter the accepted implementation. No separate localisation of temporal/currency/numeric business data is needed for this artefact.

## 7. Acceptance criteria

The following are observable conditions for the canonical scope. No execution or new operational acceptance follows from this design.

| Gate | Acceptance condition |
|---|---|
| G2/G3 | A default-only Nuxt consumer using the root contract renders the bundled vocabulary without storage or IAM; consumers use the public stylesheet/classes, and no private integration path is needed for default rendering. |
| G2/G3 | Public value functions round-trip a valid definition, preserve its ID/ownership/version, reject invalid structure and incompatible stored vocabulary, complete supported older vocabulary and stamp current saves; the complete canonical vocabulary matches the exported cardinality. |
| G2/G3 | Both modes apply and clear tracked CSS values; default, selection and preview precedence, invalid restoration fallback, local draft validation and preview cleanup match §§2–3. No persistence occurs from preview. |
| G2/G3 | Synthetic management lists, creates, edits and deletes with the defined request/result shapes; duplicate ID, changed ownership, system modification, malformed body and oversized request produce specified errors. Restart resets the fixture; production rejects test mode. |
| G2/G3 | Where the existing IAM provider path is exercised in authorised owner-side verification, absent providers fail closed, denied reads are hidden/404, ownership and conditional publish/share checks are enforced; verify current concurrency and uncertainty limitations rather than asserting atomicity. |
| G2/G3 | Errors follow the source catalogue and safe public projections; server diagnostics exclude private exception text. Verify body limit and model cardinality bounds; measure full-list latency and memory at representative installation theme counts without inventing an SLA. |
| G3/G4 | Independent host default/selection integration uses documented entry points only. Verify the actual browser cookie and clearing behaviour, host-controlled mode and first paint, current route exposure and no competing styling authority. |
| G3/G4 | Exercise library and editor from load through draft, valid/invalid save, preview, cancel and confirmed deletion; verify keyboard, assistive technology, responsive layouts and light/dark/forced-colour/motion behaviour. Verify default and reviewed custom theme contrast, without misrepresenting warning badges as enforcement. |

### Governing conformance boundary

The implementation is canonical as directed by the owner. This does not itself amend accepted platform ADRs or standards, confer a new supported production mode, or authorise a change to Theme Manager. The following material conflicts prevent unconditional G1 closure and operational acceptance under the unchanged governing architecture:

- **Composition and persistence (TM-01/TM-04):** ADR-0012 and the Persistence architecture require independent public composition and owner-controlled persistence for managed functionality. The current contract expressly identifies the missing public binding, store and minimal host; conflict/idempotency, audit and retention guarantees are absent.
- **Accessibility (TM-02):** the Presentation Standard requires customisation not to break mandatory accessibility. Structural validation and advisory contrast warnings do not establish enforced accessible save or application.
- **Preferences and privacy (TM-03):** browser-origin selection does not provide account/tenant preference isolation or native site/default resolution. The host must establish lawful storage and scope; consent withdrawal and revocation are not independently guaranteed.
- **Authority and accountability (TM-05):** current actor/resource models omit tenant and assurance, and direct APIs have no procedural/evidence gate. Existing policy checks alone do not establish tenant isolation, high-risk approval, mandatory auditing or lifecycle recovery.
- **Native resources (TM-06):** existing English UI and absence of native Help/i18n contributions conflict with applicable resource and localisation requirements. The current public route composition does not supply a native disable setting.

These are explicit conformance limitations, not deferred functionality, new design requirements or approval of exceptions. The accepted implementation is unchanged. The project owner retains authority to resolve conflicts at the governing architectural level; until then do not claim complete G1, independent production consumption or integrated acceptance of managed mode. The bounded default and development modes remain described without implying that a fixture meets operational security requirements.
