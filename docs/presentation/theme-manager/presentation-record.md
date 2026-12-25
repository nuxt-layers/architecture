# Theme Manager

Theme Manager is the foundation presentation artefact and sole authority for theme definitions, the semantic presentation vocabulary and effective-theme application. It supplies a bundled default, reusable styling and a theme library and editor. Its canonical functional scope is the accepted [Theme Manager repository](https://github.com/nuxt-layers/theme-manager/tree/0decbacb1c8566ab4e1f9d0b784a27bf4c47115e). The owner's instruction to preserve that implementation governs this record, with one owner-directed correction: selection restoration during server rendering (§2), where the design states required behaviour that the linked revision does not meet. No additional API, storage mechanism or provider is specified by this reconciliation.

## 1. Purpose and ownership

Applications and reusable screens consume the same visual language without defining their own themes. Visitors can render the bundled default; users can select a readable managed theme; editors can prepare, preview, save and delete themes where management is available. Hosts control composition, shell, navigation, initial colour mode and exposure of management. Infrastructure operators maintain the installation, not its theme policy.

Theme Manager owns the definition format, system theme, vocabulary, runtime conversion, selection and preview state, validation, fallback, managed-theme rules, library and editor. The stored definition remains the single theme record. No consumer edits the record directly or reimplements its validation or application.

The host owns the current storage adapter, policy binding, request context, site branding decisions, route protection, first paint and light/dark/system preference. Under [ADR-0005](../../decisions/ADR-0005-iam-suite.md), the IAM suite owns identities, account security, tenant and group isolation, membership, ownership authority, authentication, assurance and access decisions. Theme Manager owns only the theme resource, its presentation-specific ownership references, and enforcement of its own operation rules and the supplied access decision. It does not maintain an IAM directory, tenant hierarchy, account state, roles or permissions assignments. Profile may own a person's preference reference; Configuration may own an application default reference. Neither supplies a Theme Manager-native preference integration. Media and Storage own actual asset bytes; UI owns its general controls; Page Builder and other presentation owners consume semantic styling without owning the theme. The artefact does not own policy definitions, entitlements, legal decisions, reports, durable workflows or general-purpose content.

Apply [ADR-0009](../../decisions/ADR-0009-headless-capability-layers.md), [ADR-0012](../../decisions/ADR-0012-trivial-composition.md), [ADR-0016](../../decisions/ADR-0016-controlled-layer-specialisation-and-composition.md), [ADR-0019](../../decisions/ADR-0019-framework-independent-software-architecture.md) and the [Presentation Standard](../../standards/presentation-standard.md). TM-01 retains the theme authority and separable runtime/management responsibilities; TM-06 retains host-controlled navigation and the existing library/editor. TM-02–TM-05 are reconciled in §§2–6: their previous enforcement, preference, revision and sharing aspirations do not enlarge the canonical implementation. The platform's governing requirements remain applicable to the integrated installation. Sections 4–5 allocate those responsibilities to the appropriate owners; §7 separates conceptual acceptance from operational verification.

## 2. Functional design and lifecycle

### Operating modes

| Mode | Behaviour and boundary |
|---|---|
| Bundled default | Public rendering requires no database, IAM, network theme lookup or management screen. The default is part of the package and is not a mutable stored theme. |
| Managed, mode `iam` | Theme CRUD requires the repository and trusted request actor and access providers. Without storage the management API returns 503; absent access providers fail closed. The typed dependency boundary is defined in §§3–5. Current public registration availability is an integration acceptance matter, not a different conceptual operating mode. |
| Local development, mode `test` | Process-local store seeded with `theme-test-template`, synthetic actor `theme-test-admin` allowed every action; no IAM or database, and registered providers are ignored. System-theme and ownership rules still apply, so creation requires the synthetic user as owner. Restart resets data. With `NODE_ENV=production`, requests that check the mode fail; never expose this fixture publicly or use operational data. |

### Semantic presentation

The default theme is `theme-manager-default`. The public semantic CSS vocabulary v1 distinguishes Fill, Pen and Edge, plus effects. Roles are floor, base, primary, secondary, tertiary, accent, muted, input, link, success, info, warning, error and notification. Required interaction states are default, hover, active, selected, visited and disabled; the vocabulary also expresses focus, pressed, on, error, loading and shadow where applicable. Consumers use meaning-based classes (for example `bg-fill-primary-default`, `text-pen-primary-default`, `border-edge-primary-default`), not colour names, raw variable names or private stylesheets. The paired surface channels normally share the role and state. Focus layers over the winning state, disabled takes precedence over interactive states, error can override the edge, and persistent selection must remain distinguishable without colour alone.

The theme defines both light and dark colour modes, type families and scales, spacing, radii, borders and focus widths, shadows, effects, responsive values, motion and asset references. The current complete vocabulary has a cardinality of 1,240: 490 colour token names, each with a light and a dark value, and 750 presentation values. Edge tokens have no shadow state. Its exact token names, defaults and value shapes come from the canonical public vocabulary and stylesheet, not a parallel catalogue in this record. The base spacing unit and breakpoints are not editable in the editor. Responsive breakpoint utilities use compiled literal breakpoints; changing a runtime variable does not rebuild Tailwind media queries. The host sets `html.dark`; Theme Manager supplies the light and dark values and does not implement a separate colour-mode preference service. The published stylesheet marks its utilities `!important`. It ships no reduced-motion or forced-colour media rules; each consuming screen applies that treatment under the Presentation Standard.

### Selection, preview and editing

- Without a selected reference, use the bundled stylesheet. A selected reference is the browser's `active-theme-id` cookie. Resolve a fresh reference by loading a readable stored theme, parsing and converting it to runtime values. A global route middleware and the client plugin perform this resolution. Only the client applies the values to its document, removing previously applied values when clearing or replacing them, so server-rendered HTML carries the bundled values. Restoration follows these rules:
  - A server-side load acts with the authority of the current request's visitor, never more and never another visitor's; resolved state is per request. Where that authority cannot be carried, resolution is left to the client.
  - A server-side failure renders the bundled default, sets no error and keeps the persisted selection for the client to resolve. A server has not established that the person cannot read the theme.
  - A failed client restoration or application, made with the person's own credentials, clears the selection and returns to the default; the runtime can expose a safe fallback message.

  A previously resolved matching ID can be reused during navigation; there is no continuous reauthorisation or revocation subscription. With no selection, each navigation selects the default again, which also clears any preview and error.
- Effective state is whole-application preview, then active runtime theme, then bundled default. A preview is transient and separate from persisted selection; stop it to restore the active theme. Activating a theme writes its ID and clears the preview and errors. Choosing the default clears the cookie, active state and preview. Selecting from the library first loads the definition; failure displays a safe selection error and does not establish a new selection. The host may supply a preference ID, but there is no built-in personal/site/tenant precedence or automatic preference synchronisation.
- The editor copies a readable configured template for a new theme, generates a `theme-<uuid>` ID, keeps the template's other content (including its description), sets name Untitled Theme, version 1.0.0, created/updated client timestamps, configured owner, private visibility and draft lifecycle. Test mode supplies a synthetic default for each omitted creation setting. This is the editor's workflow, not a prerequisite imposed by the HTTP create operation.
- A local working copy supports typed fields and raw JSON. Changes debounce validation and preview by 150 ms; save validates immediately. Invalid drafts retain the last valid preview; invalid raw input or validation errors prevent editor save. Preview specimens can show either mode or both; whole-application preview is opt-in. Neither preview persists a record nor changes its ownership. Leaving with changes requires discard confirmation; successful save/delete or confirmed departure stops preview. The new-theme editor requires a complete vocabulary, checked by token counts, on save; server save completes omissions that parsing permits. Contrast findings are advisory and do not determine structural validity.
- Management operates on complete definitions. Create validates and stamps the vocabulary, prohibits system themes, checks create and actual ownership plus any publication/sharing permissions, then refuses an existing ID or saves the record. Update loads the existing record, checks edit, protects system records and unchanged ID/ownership, checks publish when moving into published and share when changing visibility, then saves. Delete loads the record, rejects system themes and checks delete before removing it. Successful deletion clears the current browser selection if it matches; other browsers are not notified.
- Draft, published and archived are stored lifecycle values, independent of visibility. They are not an immutable revision history or a separate state-machine API. Any valid lifecycle may be submitted in a permitted create/update; entry into published has the additional permission above. Reading an archived or draft theme is a policy decision, not an automatic lifecycle denial. Public publication is not an access grant. The raw editor can express valid lifecycle and visibility metadata; the normal CRUD endpoints enforce the same server checks irrespective of GUI.

### Integrity, persistence and operating limits

Managed themes are canonical JSON keyed by ID in the host-supplied repository. Read validates the stored definition, then completes missing vocabulary tokens from the bundled default; completion does not repair a record that fails validation, such as one without a required group, mode or role state. Invalid records or a newer/unreadable vocabulary fail the read; one invalid record may fail the entire list. Save stamps the current vocabulary version 2 without changing the submitted theme version. The default/system theme version follows the package release. Upgrade completion is derived on read and only persisted by save. Older packages may reject newer records; preserve backups before upgrade or rollback.

No database schema, tenant key, migration runner, retention service, revision history, optimistic lock, idempotency key or transactional compare-and-set is owned by this implementation. The repository supplies find, list, save and delete; it does not decide theme validity. Duplicate create detection is a read followed by save, not an atomic uniqueness guarantee. Concurrent updates may overwrite one another; list/read and mutation do not guarantee a common snapshot. Repeated deletion of a missing ID fails; repeated create may conflict. A lost response does not establish whether a write committed; re-read under current authority before retrying. No automatic merge, rollback, replay or restoration API exists. Backup, recovery, erasure, holds and physical storage isolation use the host/provider's applicable contracts and policies. Theme Manager determines the meaning of its records and permitted mutations, not those providers' implementation. The host verifies durability, isolation and recovery before operational use.

The HTTP body limit is 256 KiB; definition limits are in §3. The list retrieves all repository records and evaluates read permissions individually; no server pagination, search, sort, bulk operation or independent throughput guarantee is defined. The workload is installation-scoped theme administration, not high-volume business transactions. Default rendering is independent of store availability; draft work is browser-local and no central worker or queue is needed. Host capacity assessment must account for full-list processing and payload size. No unverified latency, concurrency, availability or recovery SLA is asserted.

**Not Applicable:** durable scheduled work, external event publication and consumption, a separate clock service, distributed cache, search index, reporting/export service and messaging outbox are outside the canonical scope. The editor uses client clock timestamps, not authoritative audit time; no expiry calculation other than the cookie duration is owned. The authorised list is the available management view, not a reporting contribution. There is no dedicated cache invalidation or cross-session synchronisation. No independent import/export workflow exists; raw JSON editing and public value serialisation are not such workflows.

## 3. Public interfaces

The package root is the Nuxt layer; `/contracts` exports TypeScript models and synchronous value/runtime functions; `/capability` exposes package declarations; `/presentation.css` exposes the styling vocabulary. The owning [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/a5f55beb575c4c155052efc065603e61cbfae266/CONTRACT.md) and exported definitions own exact signatures. The published contract defines consumer integration. Private server registration utilities are not integration entry points. The following inventory identifies the complete direction and ownership of the conceptual interface; the operation tables define the corresponding behaviour.

### What Theme Manager provides and exports

| Public surface | Consumer and purpose |
|---|---|
| Package root (`@nuxt-layers/theme-manager`) | Nuxt host: layer composition, bundled default, runtime initialisation and native screens. |
| `/presentation.css`; SemanticPresentationTheme v1 | Host, UI, Page Builder and all styled artefacts: the sole semantic styling vocabulary, bundled light/dark defaults and effective presentation. |
| `/contracts` | TypeScript consumers: theme/summary/runtime models, repository and access-provider types, parsing, serialisation, canonical definition/vocabulary, runtime conversion and style application functions/constants; operations below. |
| `/capability` | Host tooling: package capability declarations, ThemeManagement and SemanticPresentationTheme; it declares no required capability. |
| Runtime, management and capability composables | Host Appearance control and native screens: effective selection, preview, fallback, management operations and availability. |
| HTTP management and capability discovery | Authorised clients: definition queries and mutations, storage/test availability and safe error responses. |
| Native library/editor routes and logo | Host navigation and users: reusable theme management workspace and presentation asset. |

No public composition-registration operation, direct database interface, event feed, report, identity service, translation catalogue or native Help resource contribution is exported by this canonical implementation.

The existing read-only effective-theme runtime contribution is the compatibility-1 conceptual projection for Qualification presentation: useThemeRuntime() exposes reactive effectiveTheme; null is the known selected bundled default, not an unavailable provider. The registered contribution owns token application and hydration, and is selected alongside UI's registered interaction primitives. Hosts and consuming artefacts do not supply a substitute theme service or duplicate styling; when required presentation bindings are unavailable, disable that presentation mode while retaining headless service. This is a target compatibility designation for this projection only, not a new export or release claim; existing theme APIs remain unchanged.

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
| assertCompleteThemeVocabulary, themeVocabularyCardinality, CANONICAL_THEME_CARDINALITY | Definition → the same definition if every group count reaches the canonical count, otherwise exception (token names and values are not checked) / token counts, with colour counted from the light mode; the constant holds the canonical counts. |
| themeDefinitionToRuntime, legacyColourThemeToRuntime | Definition / legacy colours object → validated runtime value or exception; legacy conversion does not import stored records. |
| assertRuntimeTheme, runtimePresentationVariables, runtimeVariableName | Runtime value / presentation / role, state, mode → validation assertion / CSS name-value entries / variable name, or exception. |
| createThemeApplication | Style target with setProperty/removeProperty → application with apply, clear and appliedVariables. Applying validates runtime, replaces tracked overrides; clearing removes tracked variables. Direct calls may throw; the client runtime handles fallback. |
| THEME_MODES, THEME_INTERACTION_STATES | Read-only vocabulary constants for light/dark and required interaction states. |
| useThemeRuntime | Reactive activeTheme, previewTheme, effectiveTheme, hasActiveTheme, activeThemeName, selectedThemeId and error. activate(RuntimeTheme), preview(RuntimeTheme), clearPreview(), useDefault(), failToDefault(reason?) perform synchronous browser/app state changes described in §2. Null effective theme means stylesheet default. No independent IAM decision occurs in these client calls. |
| useThemeManagement.previewTheme, stopPreview | Definition → transient runtime preview / clear; synchronous, no store mutation. |

The parse, serialise and summarise functions validate structure only: they neither complete missing tokens, reject a newer vocabulary nor stamp the current one. Managed reads apply completion and vocabulary checks, and managed saves also stamp.

### HTTP operations

All management requests are asynchronous. Read responses carry the indicated model; successful writes return `{ success: true, id: string }` (the typed client write resolves void). The HTTP path ID is URL-encoded by the client. Create/update accept JSON only within the size limit in §2. There are no separate publish, share, assign, import, export or selection endpoints.

| Typed operation | HTTP method and path | Permission | Input → Output |
|---|---|---|---|
| useThemeCapabilities | GET /api/theme-manager/capabilities | None | No input → storage and testMode booleans, both false if unreadable; storage indicates provider presence or test mode, not verified readiness. |
| listThemes() | GET /api/themes | theme.read per record | No filter → permitted ThemeSummary[]; denied entries omitted. |
| loadTheme(id) | GET /api/themes/:id | theme.read | ID → validated, vocabulary-completed ThemeDefinition; absent or refused 404. |
| createTheme(theme) | POST /api/themes | theme.create; ownership; conditional theme.publish/share | Definition → success ID; duplicate 409. |
| updateTheme(theme) | PUT /api/themes/:id | theme.edit; conditional theme.publish/share | ID and complete definition → success ID; ID mismatch 404, changed ownership/system 403. |
| deleteTheme(id) | DELETE /api/themes/:id | theme.delete | ID, no body → success ID; absent 404, system 403. |

Direct HTTP access enforces the same server-side CRUD rules, but does not require the editor's template workflow, explicit delete confirmation, contrast review or a separate procedural completion receipt. Update/delete look up records before mutation permission is checked; unlike read, refusal is 403 rather than the absent-record 404. The server does not expose a separate transactional outcome or idempotency receipt. A successful response means the repository call returned; it is not proof of durable commit by an arbitrary adapter.

### Errors

Theme Manager owns the following catalogue. Error Normalisation supplies the bounded public and diagnostic projections; it does not determine the business result. Message keys are `theme-manager.error.<suffix>`; the public data contains schemaVersion, code, category, messageKey and retry, with a fixed safe status message. No raw stack, exception string, private resource ID or inferred transaction outcome is returned. Severity is warning for 4xx, error for 5xx. Only server 5xx failures write the normalised diagnostic projection to console; no dedicated Logging contract or source log event catalogue is implemented.

| Code (prefix theme.) | Category / HTTP status | Meaning and recovery |
|---|---|---|
| invalid | invalid / 400 | Invalid definition, stored record or vocabulary, or request JSON; correct input or record, no retry unchanged. |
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
| select-failed, fallback | internal / 500 classification | Safe client display for failed selection/restoration; default fallback on restoration/application failure; a server-side failure sets no message (§2). |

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

### Account, tenant and organisational isolation

IAM establishes the trusted principal, active account and tenant context, active group/organisation memberships, standing and applicable assurance. Authorisation evaluates the theme resource, action and trusted request context, including resource and tenant isolation, delegated authority and revocation. The host binds these decisions to the existing actor and authorisation provider contracts. Its repository binding must preserve the same isolation boundary. Theme Manager applies the supplied decision before protected operations and enforces its theme-specific ownership and immutability rules; it does not implement a parallel tenant or account model.

| Context | Theme Manager behaviour and external authority |
|---|---|
| Public / installation-wide | Bundled default is public; a stored public theme is readable only when the supplied policy permits the request, including visitors. Installation administration alone grants no private theme access. |
| Personal | User-owned theme uses an opaque owner reference; IAM establishes identity and authority. A personal preference, if retained across accounts/devices, belongs to Profile or the host's applicable preference contract, not the browser cookie alone. |
| Group / organisation | Theme Manager records the owner reference and visibility. IAM establishes active membership, resource rights and any authorised delegation; membership or hierarchy alone never grants access. |
| Tenant | IAM establishes tenant context and authorisation; the host supplies a correspondingly isolated repository and policy. Theme Manager has no independent tenant entity or tenant-switching interface. Cross-tenant access requires an explicit authorised decision; no automatic inheritance. |
| Separate installations | Host and Infrastructure isolate service instances, storage, runtime state and credentials; Theme Manager owns no cross-installation synchronisation. |

The existing actor/resource shapes do not carry separate tenant, assurance or lifecycle fields; a policy that depends on lifecycle must look up the theme by resource ID. They must be interpreted within the trusted request context of the supplied policy, not augmented with untrusted client assertions. The selected cookie and already-resolved presentation state are browser-origin scoped, not account credentials. The host owns account/tenant transition coordination: discard previous-context selection and preview using the existing runtime reset operation, then resolve only an authorised reference for the new context. Existing runtime behaviour does not provide automatic revocation or identity-change subscriptions. A host must not assume it does; verify the actual composition, including context transitions and revocation, before operational acceptance.

The host applies request authentication, transport security, appropriate rate/body limits, anti-framing (`X-Frame-Options: DENY` and CSP `frame-ancestors 'none'`) and no-store headers for management. Theme Manager does not set these headers, provide CSRF or arbitrary CSS sanitisation guarantees, verify asset access or perform independent identity resolution. Restrict theme authors and review permitted definitions before use. No secrets belong in definitions, public creation settings or diagnostics. The governing security floor is not waived by the absence of a native control.

The client-readable first-party cookie `active-theme-id` stores the opaque ID only, maxAge 31536000 seconds, path /, SameSite=Lax, host-only by default, with Secure and HttpOnly not explicitly set. Activation writes it; choosing default or failed client restoration clears it; a server-side failure does not. It is not necessary for core rendering. There is no native consent switch, retention/erasure interface, user-account binding or storage-policy negotiation. Apply the [Privacy Standard](../../standards/privacy-standard.md); the host determines applicable notice, consent or exemption, withdrawal and retention and must not enable activation requiring consent until valid consent exists. If the existing public controls cannot satisfy mandatory policy, do not enable that mode. The source [storage register](https://github.com/nuxt-layers/theme-manager/blob/0decbacb1c8566ab4e1f9d0b784a27bf4c47115e/STORAGE-REGISTER.md) defines the storage inventory. Host/provider controls govern protected records, backup, restoration and erasure; no theme-level legal hold or data-rights receipt is implemented.

No native Audit event vocabulary, evidence receipt or Logging integration is provided. Ordinary previews and theme switches do not produce durable events. Mandatory audit, privacy, high-risk approval and procedural evidence requirements continue to apply to any operational composition that enables managed actions; no successful theme response proves that evidence or procedure exists. Operational acceptance of the composed controls is assessed independently of this design. Neither a supplied access decision nor a successful theme response is evidence that an external approval or audit requirement has been fulfilled.

## 5. Dependencies and composition

### What Theme Manager consumes

The following are the complete dependency and information boundaries. A required provider is required only for its stated operating mode. A host-supplied port is not a direct package import, nor permission to access private provider internals.

| Dependency / contribution | Applicability and behaviour |
|---|---|
| Nuxt, Vue and Tailwind presentation pipeline | Nuxt layer and browser runtime; host extends the package. Semantic stylesheet supplied once before other presentation consumers; no competing theme. Public value functions do not require Nuxt runtime or a network service. |
| Error Normalisation | Required package peer (0.1.0 at the accepted source pin); host declares the peer directly. Uses synchronous normaliseError with the source catalogue and safe disclosure flags. |
| ThemeRepository | Required for stored management only; exchanges JSON via asynchronous findById(id) → JSON/null, list() → JSON[], save(JSON) and delete(id) → void. No store means 503 and bundled rendering remains. The types are exported; registration is private. |
| IAM suite through host-supplied actor and authorisation providers | Required for IAM-mode management: trusted request identity, account/tenant scope, group/organisation membership, assurance and resource-action decision (§4). Existing typed boundary: getActorContext() → actor; isAllowed({actor, action, resource}) → boolean. Missing integration or failed provider fails closed. No direct IAM package import; types are public, registration is not. |
| Host configuration and appearance | Required for Nuxt composition; supplies creation settings when applicable, shell, routes, colour-mode/first-paint handling and context-transition coordination. |
| Profile / Configuration | Optional personal or site-default reference supplied by the host when it chooses that feature; no direct dependency or native binding. Missing reference means the normal bundled default unless a valid browser selection exists. |
| UI, Page Builder and other presentation artefacts | Downstream consumers of Theme Manager's exports, not dependencies of Theme Manager. |
| Privacy, Legal Compliance, Audit, Logging, Help and Localisation | Platform owners of their respective services and policies. No native Theme Manager service binding is exported. Where applicable the host coordinates the authorised composition and the owning artefacts verify their requirements; the actual Theme Manager diagnostic, help and message surfaces remain as specified in §§3–4,6. |
| Assets | Optional opaque asset reference; host or responsible media owner supplies actual files. No asset provider API, import/export exchange or external system synchronisation exists. |

### Composition boundary

The host selects the compatible accepted package, uses the root CONTRACT.md and composes the Nuxt layer. The bundled default requires no PostgreSQL, S3, Temporal, Valkey, messaging, clock, external connectors or dedicated service. Managed operation consumes a repository, trusted actor and access policy with the semantics in the dependency table; the composition root coordinates the applicable IAM and infrastructure contracts. The [Infrastructure contract](https://github.com/nuxt-layers/infrastructure/blob/a6836cea3c0758c5b3fa8cbea5988d2f83549fa1/CONTRACT.md) and [Persistence architecture](../../architecture/persistence.md) govern the provision and protection of operational resources.

The current public contract explicitly identifies that the existing provider registration is private and that no owner-provided PostgreSQL store or public single-call composition is supplied. This is an implementation/integration conformance fact under ADR-0012, not an undefined dependency or a requirement to invent another Theme Manager API. For independent or integrated managed-mode acceptance, establish the approved public binding, applicable composition ceiling, storage and policy guarantees at the responsible boundaries. Do not import private utilities, substitute the test store or assert that a provider is available merely because its conceptual contract is defined.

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
| Presentation | Name and description; colours with role/channel/state and light/dark controls, typography, spacing, radii, borders, shadows, effects, motion, responsive, assets and raw JSON tabs. The responsive tab shows the compiled breakpoints read-only. The assets tab only explains that asset references are edited in raw JSON; there is no asset picker. |
| Interaction | Side-by-side/light/dark preview; contrast badges on the colours tab for the chosen role and edited mode; specimen controls linking to the relevant colour role; optional whole-app preview. Save flushes validation; pending save and invalid input prevent save. Cancel/route departure prompts for unsaved changes. Delete requires explicit editor confirmation. Successful save/delete returns to library. Missing store or system theme is read-only; loading and errors are visible. |
| Operations / permissions | Load template/definition, createTheme/updateTheme/deleteTheme, previewTheme/stopPreview; same server permissions as §4. No separate publish/share/restore UI or privileged operation discovery. |

The semantic vocabulary supports accessible focus, contrast, responsive layouts and OS preferences. In composed screens the governing WCAG 2.2 AA baseline applies; target 4.5:1 normal text (3:1 large), 3:1 meaningful edges and focus, with applicable disabled exceptions. Editor contrast badges report pairings; a low-contrast but structurally valid theme can be saved. No claim is made that every custom theme or preview is accessible. Consumers retain semantic HTML, keyboard and assistive technology behaviour; apply the [Presentation Standard](../../standards/presentation-standard.md) for reflow, focus, forced colours and reduced motion. Source tabs support arrow keys, Home/End and focus management. Accept actual screen behaviour only on representative composed layouts.

**Help:** existing developer contract and source documentation explain integration, persistence, vocabulary/states, test mode and editor operation. Native contextual Help contribution and discoverable help topics are not supplied. **Internationalisation:** current UI and safe messages are English; no native message catalogue, locale selection, translation contribution or localisation dependency is present. Error message keys exist, but are not a translated catalogue. Theme names, descriptions and tokens are user data, not automatically translated. The source documentation covers choosing and restoring themes, creating from a template, editing tokens, interpreting contrast findings, previewing, saving, deleting, storage and safe error recovery. This is the artefact-owned knowledge supplied by the current scope. The host and the designated Help/Localisation owners retain platform discovery, language and resource-composition responsibilities under [ADR-0011](../../decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) and the Presentation Standard. Actual native resource availability and translated presentation are assessed during implementation/integrated acceptance; no new Theme Manager resource export is implied. No separate localisation of temporal/currency/numeric business data is needed for this artefact.

## 7. Acceptance criteria

The following are observable conditions for the canonical scope. No execution or new operational acceptance follows from this design.

| Gate | Acceptance condition |
|---|---|
| G2/G3 | A default-only Nuxt consumer using the root contract renders the bundled vocabulary without storage or IAM; consumers use the public stylesheet/classes, and no private integration path is needed for default rendering. |
| G2/G3 | Public value functions round-trip a valid definition, preserve its ID/ownership/version, reject invalid structure and complete missing vocabulary; managed reads reject incompatible stored vocabulary and complete supported older vocabulary; managed saves stamp the current vocabulary; the complete canonical vocabulary matches the exported cardinality. |
| G2/G3 | Both modes apply and clear tracked CSS values; default, selection and preview precedence, invalid restoration fallback, local draft validation and preview cleanup match §§2–3. No persistence occurs from preview. |
| G3/G4 | With server rendering and a policy that refuses visitors, a signed-in person's selected private theme survives a full page load; a server-side failure keeps the selection; a client refusal clears it; no visitor receives another's resolved theme. |
| G2/G3 | Synthetic management lists, creates, edits and deletes with the defined request/result shapes; duplicate ID, changed ownership, system modification, malformed body and oversized request produce specified errors. Restart resets the fixture; production rejects test mode. |
| G2/G3 | Where the existing IAM provider path is exercised in authorised owner-side verification, absent providers fail closed, denied reads are hidden/404, ownership and conditional publish/share checks are enforced; verify current concurrency and uncertainty limitations rather than asserting atomicity. |
| G2/G3 | Errors follow the source catalogue and safe public projections; server diagnostics exclude private exception text. Verify body limit and model cardinality bounds; measure full-list latency and memory at representative installation theme counts without inventing an SLA. |
| G3/G4 | Independent host default/selection integration uses documented entry points only. Verify the actual browser cookie and clearing behaviour, host-controlled mode and first paint, current route exposure and no competing styling authority. |
| G3/G4 | Exercise library and editor from load through draft, valid/invalid save, preview, cancel and confirmed deletion; verify keyboard, assistive technology, responsive layouts and light/dark/forced-colour/motion behaviour. Verify default and reviewed custom theme contrast, without misrepresenting warning badges as enforcement. |

### Independent and integrated acceptance

| Gate | Acceptance condition and responsible boundary |
|---|---|
| G3 | Verify independent consumption using the actual public contract and declared peer, without private imports. Assess managed provider availability, the applicable composition ceiling, real-store persistence, concurrent writes, recovery and compatible upgrade under ADR-0012 and the Persistence architecture. Record the actual guarantees and any unmet conditions; default-only or synthetic evidence cannot prove managed operation. |
| G4 | IAM and host composition establish account, tenant, group and resource scope; deny untrusted, missing, revoked or cross-context authority and prevent disclosure during reads, mutations and context transitions. Exercise authorised public and personal/organisational use, explicit cross-context grants where permitted, and failed provider decisions through the actual Theme Manager operations. |
| G4 | Host, provider and applicable policy owners demonstrate lawful cookie use, consent/withdrawal where required, retention and erasure, appropriate approval and audit evidence, safe storage and isolation. Verify the theme response independently from evidence receipts. |
| G3/G4 | Verify the composed presentation meets the mandatory accessibility baseline, including permitted custom themes, and applicable Help and internationalisation requirements. Assess actual available resources, contrast warnings and screen behaviour; do not infer enforcement or translations that the implementation does not supply. |

The design is complete for the owner's expressly defined canonical Theme Manager scope: its purpose, ownership, consumed contracts, provided/exported interfaces, operating behaviour, limitations and acceptance conditions are specified. No unresolved artefact-specific functional choice remains. The design does not create new Theme Manager functionality or override an accepted governing requirement. Provider readiness, public integration availability, implementation conformance and operational evidence are evaluated at their respective implementation and independent/integrated acceptance gates, not treated as missing conceptual design. In particular, conceptual acceptance of this specification is not acceptance of a managed production composition, a waiver of mandatory architecture, or authorisation to change the canonical implementation. The restoration rules in §2 are the exception to current behaviour; meeting them is assessed at the implementation gate.
