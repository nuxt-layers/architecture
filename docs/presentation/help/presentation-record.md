# Help

## Purpose and ownership

Help lets people learn how to use an application and find advice while they work. It brings together the help supplied by the parts of the application. People can browse, search or ask for help with the task in front of them.

Help is a presentation artefact with a framework-independent TypeScript engine and a reusable Nuxt interface. It runs in the application, not as a separate service. It has no authoritative content store, publication workflow or durable mapping registry.

[ADR-0011](../../decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) governs content ownership and resource composition. The following boundaries apply.

| Owner | Responsibility |
|---|---|
| Source artefact | Native help, translations, stable context keys, correct instructions, access intent and release compatibility |
| Host | Application help, selected artefacts, trusted release and caller context, feature enablement, locale policy, routes and branding |
| Help | Resource checks, derived registry, topic resolution, help-only discovery and reusable presentation |
| Publisher | Optional independently managed help: content, revisions, publication, withdrawal, addresses and visibility |
| Content Editor | Generic editing of Publisher content |
| Search | General discovery across sources; optional wider discovery of eligible help |
| Identity, Authentication and Authorisation | Trusted identity, session and access decisions |
| Configuration and Profile | Settings and personal preferences; the host resolves the effective locale |
| Localisation | Optional translation workflow; the source approves its own translations |
| UI, Theme Manager and Rich Text | Shared controls, effective theme and safe formatted content |

Help does not perform business actions, infer rights, translate content automatically, manage tickets, generate AI answers or track individual reading habits. No source requires Help to run. No application needs Publisher, Search, a database, a queue or a scheduler merely to offer native help.

## Resource contract

Each source places user help in its root `help/` directory. Its developer notes stay in `docs/`. Interface messages stay in `i18n/`. Help never reads developer notes as user help. The source ships help with its release and owns its review and correction.

A source exposes a versioned resource contribution through its public contract. The contribution identifies its namespace, installed release, schema version, default language, supported languages, context declarations and resource location. The resource layout is `help/<locale>/` with structured Markdown topics and a manifest of the source and contexts. The exact file schema and public export names belong to the implementation contract, not this design.

| Information | Required meaning |
|---|---|
| Topic ID | Stable source-scoped key shared by all language variants |
| Context ID | Stable source-scoped key for a page, field, action, error or task; independent of filenames, routes, labels and private code |
| Context declaration | Meaning, feature, access intent, applicable release range and approved topic/fallback links |
| Topic variant | Language, title, short summary, type, safe body, revision and applicable releases |
| Navigation | Stable category and section keys, order, related topic IDs and valid anchors |
| Visibility | Public or protected; protected resources declare the required source-approved access check |
| Provenance | Source, release, resource revision and, for translations, the source revision reviewed |
| Assets | Approved references, alt text or decorative intent, and safe links |

A topic type is a concept, task, reference, troubleshooting guide, tutorial or glossary entry. Use short topics that can stand alone. A task gives its purpose, prerequisites, steps, expected result and relevant recovery advice. A warning states the risk before the step. A glossary defines terms in plain words. Do not use help as a substitute for labels, required instructions or error messages.

The source declares the approved context mappings and ordered fallback links. A topic can serve many contexts. One context has at most one applicable primary topic for a given release and scope. An explicit alias may preserve an old key; it must not widen access. Retire keys without reusing them for a different meaning. Never guess a key from a selector or a route.

## Build and release

Help discovers only declared resources of composed artefacts and the host. Use the resolved package release, not a remote branch or arbitrary installed package. The host selects its parts; Help handles all reusable collection and processing. A contributor need not install Help or Nuxt Content.

Check schema, provenance, namespace ownership, unique keys and variants, supported releases, language tags, required fields, safe resource paths, links, anchors, access declarations and fallback loops. Reject ambiguous mappings, unsafe content, stale required translations and invalid required references. Missing optional translations or cross-links to an absent optional source are reported and omitted safely. A declared required resource that is missing fails the Help build; an artefact with no help contribution is not an error.

Use the governing Rich Text document profile. Validate Markdown before it enters the corpus; readers receive safe trees. Refuse arbitrary markup, executable components and unsafe links. Only approved assets enter the build. Do not fetch undeclared remote sources. Use the same validation for host and optional published content.

Create a derived registry and navigation and search data. Keep source identity, release and revision on each entry. The output is part of the host build; never copy or change source folders. Separate public and protected content before making client bundles or indexes. A new build replaces the active corpus as a whole. Failed validation must not activate a partial or stale mixed-release corpus. Rollback restores the matching application and corpus together. No database is required for this data.

## Public contract

The public contract is small and complete. The following names identify conceptual interfaces, not shipped API symbols.

| Interface | Input and purpose | Result |
|---|---|---|
| Resource contribution | Source manifest, context and topic data; discover and check a release | Validated corpus or bounded validation findings |
| Compose Help | Selected contributions, trusted host context, locale and policy, optional providers and presentation placement | Ready service or explicit readiness failure |
| Resolve context | Stable context key, trusted installed release and effective request scope | Exact or approved fallback topic; otherwise safe absence or failure |
| Retrieve topic | Topic ID and optional section/language choice | Authorised safe tree, title, links and provenance or safe absence |
| Browse topics | Scoped category, page and language | Permitted categories, topics, breadcrumbs and bounded next page |
| Search help | Bounded query, language, filters and page | Ranked permitted hits, safe snippets, source and completeness state |
| Read coverage and status | Authorised diagnostic request | Scoped missing contexts, broken links, language coverage, active release and provider health |
| Present Help | Public components and entry points | Help Centre, article, contextual panel, inline and guided help, and coverage view |

A result states its source, topic ID, installed release, applicable version, content revision, requested and actual language, match type and safe navigation reference. Published results also carry Publisher identity and confirmed publication revision. Do not expose raw internal errors, private paths or hidden metadata.

The host supplies trusted caller, tenant/site, assurance and feature facts and access decisions for protected help. Use the shared shapes in ADR-0012. Client keys and locale requests are hints, not proof of authority or installed versions. The host may select routes and disable presentation. Help owns the reusable bindings, query logic and controls. A source can declare a help key on its screen without a required Help import. An absent Help service leaves the screen fully usable and omits its optional controls.

Publish a self-contained root CONTRACT.md during implementation. Provide a single composition operation and explicit public TypeScript entry points. The core runs without Nuxt, browser APIs or Theme Manager. The optional Nuxt contribution uses app, server and shared directories and meets the full 50-line composition ceiling. Ordinary public calls are consumption under ADR-0012. Hosts must not write Help-specific adapters, mapping rules or screens.

## Help Engine

For each request:

1. Check input limits and trusted scope. Check that the feature is enabled and its source release is known.
2. Resolve the stable key against the active registry. Select only mappings and topics compatible with the installed release and scope.
3. Check source and topic access before disclosing any facts. A refusal or unknown protected access returns the same public absence as a missing topic.
4. Try the exact context, then only its declared fallback links. Check access and compatibility at every step. Stop on refusal, ambiguity or a loop; never use fallback to reveal a hidden feature.
5. Choose an approved current language variant using the host's effective locale and fallback policy. Return the actual language. Never choose a stale translation or an incompatible guide just to return a result.
6. Return a safe topic or a clear result state. Direct links, related topics, search, previews and guided steps use the same checks.

The result distinguishes exact, fallback, not documented, unsupported version, withdrawn and unavailable. Detailed reasons are visible only where authorised. A protected missing or refused topic is indistinguishable to an unauthorised caller. A malformed request is a safe validation error. No result proves a business action succeeded or grants permission.

Native help is tied to the installed release. A version selector may show only approved compatible variants; it cannot change the actual installed version. A translation shares its topic ID and records the revision it translates. A missing translation may fall back to an approved source language; mark that language on the article, including its language and direction in markup. If no valid variant exists, show a clear absence. Help owns its interface catalogue but not language preferences. A locale change refreshes the view and cancels stale results. Internationalisation works without Help; Help can run in a single host-supplied language without a translation service.

### Search and navigation

Help provides native search of its own bounded corpus without needing the general Search artefact. This is a derived help-only lookup, not a general indexing service. Match titles, summaries, approved keywords and body text with locale-aware tokenisation and ranking. Exact keys and title matches rank ahead of weaker matches. Use stable tie-breaking, bounded pages and permitted source/category/type filters. Highlight matches safely. Do not search forbidden data, show hidden hit counts, offer hidden suggestions or expose snippets from restricted topics. Recheck access on retrieval.

Provide category browsing, contents and section links, related topics, and stable direct links even if search fails. An optional Search integration may discover wider authorised content or provide search candidates; recheck source visibility and compatibility. Report incomplete search truthfully. Do not present a failed search as zero matches.

### Supplementary publications

Publisher is optional. When enabled, Help supplies a reusable help document type definition through Publisher's public registration interface. Publisher owns its articles, approval, revisions, access and addresses. Help accepts only approved help documents with compatible source and language metadata and explicit links to native topics where applicable. Distinguish supplementary guidance from native instructions; it cannot silently replace them.

Confirm current publication and access at read time, including for search candidates and direct links. Withdrawal or loss of access prevents subsequent disclosure. Optional change notifications may invalidate derived references but never prove permission. If Publisher is down, native help still works; show the supplementary provider as unavailable. Do not serve stale protected content. Authoring, history and publication use Content Editor and Publisher; Help provides links, not another editor.

## Help System

The host chooses where Help appears. Help owns the reusable screens. Use shared UI controls and Theme Manager semantic tokens. There is no unthemed GUI mode. Follow the [Presentation Standard](../../standards/presentation-standard.md), including responsive layouts, light and dark modes, keyboard and touch use, and right-to-left languages.

| Screen or control | Purpose, information and behaviour |
|---|---|
| Help Centre | Search, source/category browsing, getting started, related guides and accessible empty, loading, partial and failure states. Show only enabled and permitted content. |
| Article viewer | Title, body, contents, breadcrumbs, source release, actual language, related links and stable section links. Show fallback and supplementary source labels. Back navigation preserves the previous search or browse state. |
| Contextual panel | Open the exact or approved fallback topic beside the task. A labelled control is keyboard and touch accessible. Keep unsaved work; close restores focus. On narrow screens use an accessible dialog or full view. |
| Inline help | Short optional explanation for a field or action. Use a disclosure for interactive content; no hover-only or icon-only help. Do not hide essential instructions here. |
| Error assistance | Offer an approved troubleshooting reference beside a safe error message. Keep immediate correction instructions visible even when Help is absent. Do not interpret raw exceptions. |
| Guided assistance | User-controlled steps with prerequisites, current step, back, next, exit and full text alternative. Bind only to explicit stable source anchors. Missing or inaccessible targets stop or switch to the approved text guide. No automatic business actions, focus traps or claim of task success. Progress is transient. |
| Coverage view | Authorised read-only inspection of active sources, unresolved contexts, broken references, language and compatibility coverage and provider state. Filter and navigate to the relevant source or optional Publisher editor. No native editing or persistent mapping changes. |

Help may be placed under a host-selected route such as /help; topic and administration routes are likewise host decisions. The host owns workspace access and navigation; Help enforces resource access on every protected read. Disabled Help exposes no active routes or controls. Session loss, permission changes and navigation must clear protected views. Provide consistent help placement, accessible names, focus restoration, status announcements and equivalent authorised functionality at every supported width. Use Logging as the operational visual reference for the coverage view, without importing Logging's UI.

## Security, privacy and failure

Validate all untrusted requests and provider responses. Use least privilege, bounded input, safe output, controlled link targets and server-side authorisation. Keep protected bodies, titles, identifiers, counts, assets and indexes out of public bundles and source maps. Partition any derived cache by release, scope, locale and applicable access policy. Recheck current access before disclosure; do not rely on cached grants. Do not persist private browsing history or raw search terms.

Help must not interrupt the task it describes. Provider timeouts and failed queries produce clear unavailable states; cancellation and newer requests suppress stale results. A missing topic leaves the source screen and its normal instructions intact. A failed search preserves browse and exact resolution. A failed theme prerequisite blocks the GUI, not the core.

The public contract declares finite limits for topic size, resource count, query length, result/page size, fallback depth, processing time, concurrency, memory and provider deadlines. Refuse excessive inputs and bound work rather than truncate instructions silently. Implementation acceptance sets and records numeric limits and latency budgets against a declared representative corpus before release. No performance claim is made by this design alone.

## Errors and operational information

Help owns its error meanings. Use Error Normalisation with stable source codes and message keys; the source approves correction references. The following conceptual codes have distinct meanings.

| Code | Category | Meaning and correction |
|---|---|---|
| help.invalid-request | invalid | Invalid key, language or query; check the request |
| help.invalid-resource | invalid | A source resource fails validation; correct its declaration |
| help.not-found | not_found | No permitted result; browse available help |
| help.incompatible | conflict | No compatible topic; use documentation for the installed release |
| help.unavailable | unavailable | Required input or provider is not ready; try again if safe |
| help.limit-exceeded | throttled | Work exceeds a declared limit; narrow the request |
| help.internal | internal | Unexpected fault; use the safe support reference if supplied |

Normal absence and approved fallback are result states, not exceptions. Mask protected refusal and withdrawal as not-found where disclosure is not allowed. No raw error or private cause reaches the public view. Use approved localised wording and validated parameters; retry advice does not grant permission.

Send bounded, redacted diagnostic codes, provider state and correlation to Logging where composed. A logging failure cannot change a valid lookup. Use Clock's public time contract if operational time is required; distinguish qualified time from unavailable time. Expose scoped aggregate quality counts to Reporting where enabled; no personal clickstream. Audit receives evidence for applicable accountable host or source administrative actions through the responsible owner. Help has no durable mapping commands, outbox or publication events and does not duplicate Publisher audit records. Events or scheduled reconciliation are optional only for a justified provider integration; current source reads remain authoritative.

## Standards and acceptance

Apply the governing engineering, composition, security, privacy, TypeScript and Nuxt standards. Use ISO/IEC/IEEE 26514 for user information design, ISO/IEC/IEEE 26531 for content lifecycle, ISO/IEC/IEEE 26513 for content review, ISO 9241-110 for interaction and ISO 24495-1 for plain language. Use DITA topic principles without requiring XML. Apply WCAG 2.2 AA and additionally criterion 3.3.5 (context-sensitive help), BCP 47, CLDR and ECMA-402. Use WAI-ARIA guidance with native semantics first. Apply OWASP ASVS 5 and applicable privacy rules. These are design references, not a certification claim.

| Acceptance area | Required evidence |
|---|---|
| Resource ownership | Two independently packaged sources and host help combine without copies, manual topic registration or cross-source namespace replacement. Developer files and unrelated packages never enter the corpus. |
| Build validation | Invalid metadata, unsafe markup, duplicate keys, path escapes, bad links, cyclic fallback and missing required resources fail safely. Valid optional absence is reported. |
| Release compatibility | A compatible upgrade changes the corpus with no consumer source edits; rollback matches the application release. Old and incompatible topics never silently resolve. |
| Context and language | Exact and approved fallback, direct links, aliases, missing contexts, stale translations and locale changes behave as specified. |
| Discovery | Native search, relevance, navigation and pagination operate without Publisher or Search; provider failure is clear and does not block native help. |
| Security | Public bundle inspection and real protected reads prove tenant isolation, no hidden result metadata, current access checks and safe withdrawal; test direct links, caches, session expiry and revocation. |
| Presentation | All declared facilities work in the reference widths, themes, RTL, keyboard and touch. Manual review checks visual quality, screen reader semantics, focus, preserved task state and consistent help. |
| Guided and error help | No automatic business action; missing targets recover to text or stop; normal error guidance remains usable without Help. |
| Operations | Diagnostic failure is isolated, coverage is accurate, sensitive content is not logged and declared limits hold for representative load. |
| Independent integration | Public contract alone supports headless and Nuxt consumers; the full composition fits 50 lines. Independent acceptance precedes actual application integration and owner visual approval. |

The implementation must use TypeScript. Nuxt Content and Nuxt i18n are candidates, not mandated dependencies. Select a solution only after proving package discovery, headless compatibility, safe-tree rendering, protected content isolation and the composition budget. Do not introduce a second rich-text renderer or a mandatory hosted provider. Use the accepted toolchain and review licences and supply-chain risks. 
