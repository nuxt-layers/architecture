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

### Topic rules and coverage

All topics need the identity, language, title, summary, type, body, revision, access and release facts above. Each type also needs the following content.

| Type | Required content |
|---|---|
| Concept | Meaning, purpose and when it applies |
| Task | Goal, prerequisites, steps, expected result and recovery |
| Reference | Defined terms or values, their meaning and limits |
| Troubleshooting | Symptoms, known causes, safe checks, approved corrections and when to seek support |
| Tutorial | Learning goal, prerequisites, worked steps and a way to check learning |
| Glossary | Term, definition and any approved alternative terms |

Sources supply an overview, getting started guide, guidance for each supported user task, explanations of non-obvious fields and actions, and help for errors that need more than the normal correction message. A source declares the contexts that need help, including privileged tasks. It may mark a context as not applicable with a reason. Required contexts must have approved topics in the default language. Sources review the actual steps against their release before shipping. Help checks coverage; it cannot certify that advice is true.

Categories form an ordered tree of stable keys with translated labels. A topic may appear in several categories but has one canonical ID. A topic may link to a shared explanation owned by another source. Resolve that link by ID, not by copying text. A required link must resolve in the selected release; optional links to absent sources may be omitted. Check cycles in category and fallback trees, and report orphan topics unless they are declared direct-link or context-only resources.

Sources own their images, diagrams and media rights. Distribute approved local assets with the release, or use an approved provider reference. Check type, size, path, links, access and language. Supply alt text, captions, transcripts and accessible text equivalents as applicable. Media must not autoplay or execute code. Use only media types permitted by the governing safe rendering contract; other media may be offered as safe authorised links, not arbitrary embeds. A translation uses the source revision it was reviewed against. A changed source revision invalidates it unless the owner explicitly reviews and confirms it still applies. Apply the same rule to translated asset text.

### Contribution ownership and discovery

The Composition Standard owns the common resource declaration convention. It is a versioned data format, not a new runtime artefact or package that contributors must import. Each source publishes its declaration and resource location through its root public contract and package exports or equivalent public distribution manifest. Help owns the help-specific schema and its validation. A contributor may supply conforming data without linking Help.

The host's composition machinery supplies the resolved contribution inventory. This is the same selection that determines which artefacts and versions the application uses. The Nuxt integration reads public declarations of selected layers and explicitly selected independent packages, including packages that have no Nuxt layer. Resolve resources relative to the resolved package instance, including linked and package-manager-managed installations. Do not scan private source, all dependencies, the working directory or node_modules for guessed paths. Transitive dependencies contribute only when the host composition explicitly selects their resource participation through documented composition metadata. Deduplicate the same source and release; reject conflicting active releases in the same namespace unless an approved public isolation scheme exists. No separate per-topic or per-source Help registration is required in host code.

The framework-independent compiler accepts the same inventory as data through a public TypeScript interface and a bounded resource reader. It does not import Nuxt or assume its directory discovery rules. The Nuxt adapter obtains the inventory from the application build and calls the compiler. A non-Nuxt consumer supplies its existing composition inventory once. Resource readers resolve only declared roots and reject traversal, symlink escape and undeclared network access. The source declares help independently of its message catalogue. The common convention permits discovery of either resource kind without the other.

The application composition owns selection and orchestration of internationalisation resources. Its reusable framework integration aggregates approved message catalogues, using the same public declaration convention. It is not a new capability or a responsibility of Help, UI, Configuration, Profile or Localisation. Source owners retain messages; host policy sets locale and override precedence; the chosen i18n library performs catalogue assembly and formatting. Localisation may produce translation candidates and hand them back to the source. Neither Help nor Localisation is required for ordinary multilingual rendering. Consumers must not write catalogue merging logic.

## Build and release

Help discovers only declared resources of composed artefacts and the host. Use the resolved package release, not a remote branch or arbitrary installed package. The host selects its parts; Help handles all reusable collection and processing. A contributor need not install Help or Nuxt Content.

Check schema, provenance, namespace ownership, unique keys and variants, supported releases, language tags, required fields, safe resource paths, links, anchors, access declarations and fallback loops. Reject ambiguous mappings, unsafe content, stale required translations and invalid required references. Missing optional translations or cross-links to an absent optional source are reported and omitted safely. A declared required resource that is missing fails the Help build; an artefact with no help contribution is not an error.

Use the governing Rich Text document profile. Validate Markdown before it enters the corpus; readers receive safe trees. Refuse arbitrary markup, executable components and unsafe links. Only approved assets enter the build. Do not fetch undeclared remote sources. Use the same validation for host and optional published content.

Create a derived registry and navigation and search data. Keep source identity, release and revision on each entry. The output is part of the host build; never copy or change source folders. Separate public and protected content before making client bundles or indexes. The package distribution boundary comes before the application build boundary. Publicly obtainable packages may contain only content approved for public distribution, even if the application chooses to restrict its display. A public package must not contain confidential instructions, restricted titles, assets or metadata on the assumption that server rendering will hide them. Genuinely confidential native help is distributed through an authorised private release channel or a host-supplied access-controlled resource provider; its public declaration contains no confidential identifiers or hints. Its compatibility and provenance remain source-owned. Use a server-only corpus and index, isolated from client output, static export, source maps, public package artefacts and public search. If an installation cannot guarantee that boundary, refuse the protected contribution. Static public-only deployments cannot offer confidential help. A new build replaces the active corpus as a whole. Failed validation must not activate a partial or stale mixed-release corpus. Rollback restores the matching application and corpus together. No database is required for this data.

### Corrections, withdrawal and specialisation

Native corrections ship in a source-approved compatible release, including an authorised patch release when needed. The application rebuilds and activates matching resources atomically. Do not edit installed packages, hot-patch content in Help, or introduce a separate native editorial lifecycle. For urgent safety or legal issues, the host may suppress a declared source, topic or affected variant through trusted server policy until a corrected release is deployed. Suppression denies delivery and discovery; it does not change source content or authorise a different topic. Public material already distributed cannot be recalled by Help. Never promise erasure of public packages or copies outside the host's control. For confidential resources, invalidate derived caches and recheck current provider availability and access. A suppressed or withdrawn topic is never resurrected by rollback, fallback or a stale index; keep the current host safety policy outside the release-specific corpus.

Under ADR-0016, a host may add its own topics, categories, navigation labels and mappings for host-owned contexts. It may link approved native topics, filter their placement or suppress them. A host must not silently override source-owned instructions, context identities, access rules or compatibility claims. A source may publish an explicit extension point defining allowed supplementary mappings or presentation changes; validate scope, precedence and access at composition. A host-specific alternative remains a separate host-owned topic with visible provenance and an explicit source-approved mapping. Conflicting primary mappings fail validation. Host message overrides allowed by ADR-0011 do not imply authority to replace native articles. Publisher articles remain supplementary and independently owned.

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

### Optional context and presentation binding

A source declares its context keys and target anchors through a small framework-neutral data contract. In Nuxt, use a documented shared UI context marker and optional Help slot or equivalent public binding that works with no Help provider. The marker carries a stable key, not content, a DOM selector, a permission or user data. Help supplies the provider and renders the optional control. Without it the marker is inert and the slot renders no Help control. Do not require source imports of Help, consumer adapters, a global event bus or per-screen host wiring. UI owns the generic marker/slot mechanism; Help owns its behaviour. Any necessary UI extension must be made through its public contract and accepted before integration.

The public context interface registers a context with its parent and lifecycle scope, updates its active state, and releases it when the scope ends. It also exposes current context resolution and an optional open-help action. The provider manages this state per application view, not as a global server singleton. The headless engine accepts explicit keys and needs no view registration.

### Dependency direction and operating profiles

Dependencies flow from the selected composition to public interfaces, never from a source back to Help. Help consumes Rich Text and Error Normalisation as independent libraries. Its Nuxt presentation consumes UI and Theme Manager. UI exposes generic optional slots and local lifecycle markers; it never imports Help, resolves topics or queries Help's server. A source supplies stable keys using those existing UI primitives or equivalent declarative data. Help registers the optional provider once and owns its controls. No reverse runtime dependency, shared private store or mandatory event bus is allowed.

| Profile | Required prerequisites | Safe absence |
|---|---|---|
| Disabled | None | No Help provider, routes, controls or resource processing |
| Headless native | Valid source inventory and safe corpus, Rich Text, Error Normalisation, trusted release and effective locale policy | No Nuxt, UI, Theme Manager, Publisher, Search or Localisation required |
| Graphical native | Headless prerequisites plus Nuxt, UI and effective Theme Manager contract | Missing graphical prerequisite disables the GUI; no unstyled mode |
| Protected | Selected native profile plus trusted caller and scope, Authorisation and secure server resource delivery; Audit when evidence is mandatory | Deny affected reads or privileged operations; public help remains independently available |
| Supplementary | Selected native profile plus Publisher's current publication and access contract; protected prerequisites for restricted articles | Native help remains available, supplementary status is unavailable |
| Wider discovery | Selected native profile plus approved Search contract and source registration | Native search and direct navigation remain available |

Optional Logging, Clock, Reporting, Content Editor and Localisation integrations do not create mandatory core dependencies. A selected feature with a mandatory port must fail closed if that port is missing. Hosts supply public ports or documented composition configuration only; all reusable bindings live in their owning artefact. The modes are cumulative, not separate deployments.

## Help Engine

### Active context

A source declares application, artefact, workspace, screen, section, field, action, error and task keys as needed. Parent links are explicit; do not infer a hierarchy from dots in a key. Each active screen registers its scope. Focus or a source-declared active section updates the context. Navigation, unmount, session change and feature disablement release obsolete registrations.

An explicit Help control always requests its own key. A global Help action selects the active focused field, action or error context, then the deepest active section, screen, workspace, artefact or application context in that order. For equally specific active contexts use the most recent valid activation, then stable key order. Do not select a hidden, disabled or inactive target. Follow only source-approved fallback links; if no contextual topic is available, open the permitted Help Centre without revealing hidden context facts.

Cancel stale requests on navigation or locale change. A panel opened in follow-context mode refreshes to the new active context. A panel opened on an explicit article stays on that article until the user chooses another topic, subject to current access and release checks. Closing Help does not reset the source task. An optional host-configured keyboard shortcut invokes the global action; it must not override browser, OS or assistive technology shortcuts. Provide an ordinary labelled control as well.


For each request:

1. Check input limits and trusted scope. Check that the feature is enabled and its source release is known.
2. Resolve the stable key against the active registry. Select only mappings and topics compatible with the installed release and scope.
3. Check source and topic access before disclosing any facts. A refusal or unknown protected access returns the same public absence as a missing topic.
4. Try the exact context, then only its declared fallback links. Check access and compatibility at every step. Stop on refusal, ambiguity or a loop; never use fallback to reveal a hidden feature.
5. Choose an approved current language variant using the host's effective locale and fallback policy. Return the actual language. Never choose a stale translation or an incompatible guide just to return a result.
6. Return a safe topic or a clear result state. Direct links, related topics, search, previews and guided steps use the same checks.

The result distinguishes exact, fallback, not documented, unsupported version, withdrawn and unavailable. Detailed reasons are visible only where authorised. A protected missing or refused topic is indistinguishable to an unauthorised caller. A malformed request is a safe validation error. No result proves a business action succeeded or grants permission.

Native help is tied to the installed release. A version selector may show only approved compatible variants; it cannot change the actual installed version. A translation shares its topic ID and records the revision it translates. A missing translation may fall back to an approved source language; mark that language on the article, including its language and direction in markup. If no valid variant exists, show a clear absence. Help owns its interface catalogue but not language preferences or aggregation of other artefacts' message catalogues. A locale change refreshes the view and cancels stale results. Internationalisation works without Help; Help can run in a single host-supplied language without a translation service.

### Search and navigation

Help provides native search of its own bounded corpus without needing the general Search artefact. This is a derived help-only lookup, not a general indexing service. Match titles, summaries, approved keywords and body text with locale-aware tokenisation and ranking. Exact keys and title matches rank ahead of weaker matches. Use stable tie-breaking, bounded pages and permitted source/category/type filters. Highlight matches safely. Do not search forbidden data, show hidden hit counts, offer hidden suggestions or expose snippets from restricted topics. Recheck access on retrieval.

Rank exact key matches first, then exact title, title terms, approved keywords and synonyms, summary and body matches in that order. Within a match class, prefer the requested language and current permitted context, then stable topic ID. Context is a boost, not a hidden filter. Support application-wide, source and category scopes. Use language-aware case folding, tokenisation and stemming where supported; preserve scripts that need different segmentation. Apply bounded spelling tolerance only after exact and normal term matches; use approved synonyms and permitted vocabulary. Never send queries to an external spelling service by default. Suggest approved terms or categories on no matches, and allow clearing filters. Suggestions use the same access checks as results. Show the actual search language; never imply a translation exists when it does not.

Provide category browsing, contents and section links, related topics, and stable direct links even if search fails. An optional Search integration may discover wider authorised content or provide search candidates; recheck source visibility and compatibility. Report incomplete search truthfully. Do not present a failed search as zero matches.

### Boundary with general Search

Native Help lookup covers only its active, derived help corpus. It has no generic source registration, remote crawling, durable indexing service, independent record lifecycle or cross-domain ranking. Search owns those functions. For wider discovery, Help exposes an authorised projection of eligible topics with stable source, topic, release, revision, language, approved indexable fields, visibility and withdrawal/rebuild semantics. Source rights and access intent determine eligibility. The host selects the Search integration through the published contracts; Search may return candidates but Help rechecks the actual source and current scope before showing any result. Do not index protected help through a public projection. Search is never the authority for article text or permission. Native and wider discovery may be combined with explicit source labels and completeness state; wider failure does not impair native search.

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

### Shared interaction

Use a short inline disclosure for simple explanations, a non-modal popover for short contextual content, a side panel for longer help, a dialog when space requires it, and a full page for sustained reading. Help chooses a mode by content and available space; the user can open the full article or close the view. On wide layouts allow docking and resizing within safe bounds; on narrow layouts use the full available space. Keep the current topic, scroll target and search state across mode changes. Provide back and forward within the Help session and copy a stable permitted link without private query data. Print only authorised content with readable layout and actual language. Clear protected session state on sign-out or loss of access. Do not persist panel or reading history by default.

Search supports keyboard selection, accessible announcements, cancellation and safe highlighting. Show a distinct loading, empty, partial or failed result. Return focus to the search field when a query is cleared; preserve the query and filters when returning from a result.

### Guided assistance

A tutorial is an article. A guided task adds a list of user-controlled steps. An interactive walkthrough can also point to source-declared anchors and observe explicit source state. Each guide declares a stable ID, release and language, prerequisites, ordered steps, optional conditions, text alternative, expected source state and next or exit links. Each step has a stable ID, instruction, optional anchor and a bounded wait for a declared state. Conditions use only approved typed source facts, never arbitrary expressions or private state inspection.

The user starts, pauses, resumes, moves back or next, or exits. Navigation between screens is a user action through an approved route. Do not click, submit, fill fields or grant rights on the user's behalf. Wait for the source to confirm a required state; if it cannot, offer the text guide or stop. Skip a conditional step only when its approved condition is known false. Missing, hidden or removed anchors must not block the source screen. Recheck access on each step. A completed guide means its instructions have been traversed, not that the business task succeeded. Progress lasts only for the active session and clears on sign-out, release change or exit.

### Content quality

The coverage view reports required contexts without topics, missing and stale translations, orphan topics, broken links, unsafe assets and incompatible resources. Separate required failures from optional gaps. The build fails on required failures; optional gaps remain visible to authorised maintainers. Sources own factual review, translation approval and fixes. Use plain language with a Flesch Reading Ease target of at least 70 for English explanatory prose, recording justified exceptions for specialist terms and using suitable language-specific measures for other locales. Help reports findings, not a claim of factual accuracy. Optional user feedback may be passed to a separately authorised host feedback facility with the topic ID and explicit consent where required; no raw reading history, mandatory storage or new feedback service.

## Security, privacy and failure

Validate all untrusted requests and provider responses. Use least privilege, bounded input, safe output, controlled link targets and server-side authorisation. Keep protected bodies, titles, identifiers, counts, assets and indexes out of public bundles and source maps. Partition any derived cache by release, scope, locale and applicable access policy. Recheck current access before disclosure; do not rely on cached grants. Do not persist private browsing history or raw search terms.

Help must not interrupt the task it describes. Provider timeouts and failed queries produce clear unavailable states; cancellation and newer requests suppress stale results. A missing topic leaves the source screen and its normal instructions intact. A failed search preserves browse and exact resolution. A failed theme prerequisite blocks the GUI, not the core.

The public contract declares limits and checks them before work starts. The following initial acceptance targets apply to native help. Measure on a documented reference host and corpus, with warm and cold results reported separately. These are design targets, not measured performance.

| Measure | Initial limit or target |
|---|---|
| Corpus | At least 10,000 topic variants across 100 sources; default maximum 50,000 variants |
| Topic body | 256 KiB UTF-8; reject larger topics rather than truncate instructions |
| Metadata and assets | 32 KiB metadata per topic; 10 MiB per local asset, 1 GiB total source assets per build |
| Search | 256 Unicode code points per query, 20 results by default, 100 maximum per page |
| Resolution | 8 fallback links, 32 related links per topic |
| Native latency | Warm p95 context resolution at most 100 ms and search at most 250 ms, excluding network and browser rendering |
| Presentation | Warm p95 visible native result at most 500 ms on the reference host and browser |
| Build | At most 60 seconds added processing for 10,000 variants, excluding dependency install and media transfer; at most 1 GiB additional peak memory |
| Runtime | At most 256 MiB additional memory for reference corpus; 32 concurrent queries per instance by default |
| Provider reads | Default deadline 2 seconds; total request deadline 5 seconds, including optional providers |

Publish limits and bounded host settings; reject invalid limits and excessive input. Do not silently truncate help. Document reference hardware, corpus size, concurrency and measurement method. Any revised acceptance target needs owner approval with evidence. Apply rate controls and cancellation without unbounded queues.

Readiness is disabled when Help is not selected, available when all selected required functions work, degraded when an optional provider or search fails, and unavailable when the native corpus or required trust checks cannot be used. Protected requests fail closed even if public help is available. Report per-function state; do not mark a missing required provider healthy. Cache only derived results within the current build and policy scope; evict on release, locale, scope, permission or publication changes, use bounded expiry and memory, and rebuild from authoritative resources after failure. Never restore stale protected content from a cache.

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

Send bounded, redacted diagnostic codes, provider state and correlation to Logging where composed. Use debug for routine diagnostic detail, info for corpus activation and recovery, warning for optional coverage gaps or degraded providers, error for invalid required resources, failed operations or unavailable required providers, and critical only for confirmed severe security or availability incidents under the Logging contract. Rate-limit repeated reports. Do not log normal no-match queries or protected topic identifiers. A logging failure cannot change a valid lookup. Use Clock's public time contract if operational time is required; distinguish qualified time from unavailable time. Expose scoped aggregate quality counts to Reporting where enabled; no personal clickstream. Audit receives evidence for applicable accountable host or source administrative actions through the responsible owner. Help itself sends accountable evidence for privileged coverage access and security-sensitive Help access refusals where the governing Security Standard requires it, using trusted actor, scope, outcome, qualified time and correlation without article bodies or raw queries. Use the public Audit intake; distinguish accepted evidence from pending or failed delivery. When mandatory evidence cannot be supplied, refuse the affected privileged operation rather than claim it was recorded. Normal public reading is not an audited activity. Help has no durable mapping commands, outbox or publication events and does not duplicate Publisher audit records. Events or scheduled reconciliation are optional only for a justified provider integration; current source reads remain authoritative.

## Standards and acceptance

Apply the governing engineering, composition, security, privacy, TypeScript and Nuxt standards. Use ISO/IEC/IEEE 26514 for user information design, ISO/IEC/IEEE 26531 for content lifecycle, ISO/IEC/IEEE 26513 for content review, ISO 9241-110 for interaction and ISO 24495-1 for plain language. Use DITA topic principles without requiring XML. Apply WCAG 2.2 AA and additionally criterion 3.3.5 (context-sensitive help), BCP 47, CLDR and ECMA-402. Use WAI-ARIA guidance with native semantics first. Apply OWASP ASVS 5 and applicable privacy rules. These are design references, not a certification claim.

| Acceptance area | Required evidence |
|---|---|
| Resource ownership | A Nuxt layer, an independent TypeScript package and host help combine through the same public declaration without reverse dependencies; two independently packaged sources and host help combine without copies, manual topic registration or cross-source namespace replacement. Developer files and unrelated packages never enter the corpus. |
| Build validation | Invalid metadata, unsafe markup, duplicate keys, path escapes, bad links, cyclic fallback and missing required resources fail safely. Valid optional absence is reported. |
| Release compatibility | A compatible upgrade changes the corpus with no consumer source edits; rollback matches the application release. Old and incompatible topics never silently resolve. |
| Context and language | Exact and approved fallback, direct links, aliases, missing contexts, stale translations and locale changes behave as specified. |
| Discovery | Native search, ranked matches, synonyms, spelling tolerance, scope, safe suggestions, navigation and pagination operate without Publisher or Search; provider failure is clear and does not block native help. |
| Security | Public package inspection excludes confidential resources; private source delivery and public-only static mode fail safely. Public bundle inspection and real protected reads prove tenant isolation, no hidden result metadata, current access checks and safe withdrawal; test direct links, caches, session expiry and revocation. |
| Presentation | All declared facilities work in the reference widths, themes, RTL, keyboard and touch; mode changes retain the topic, navigation and task state. Manual review checks visual quality, screen reader semantics, focus, preserved task state and consistent help. |
| Active context | Explicit and global actions resolve correctly across focus, navigation, multiple registrations and removal; optional controls vanish without Help and stale responses never reopen a view. |
| Content quality | Required topic structures, minimum coverage, translated revision checks, assets, orphan and broken references are checked; optional feedback has no mandatory storage. |
| Guided and error help | No automatic business action; missing targets recover to text or stop; normal error guidance remains usable without Help. |
| Operations | Diagnostic failure is isolated, coverage and readiness are accurate, sensitive content is not logged, required Audit evidence is handled safely and numeric limits hold for representative load. |
| Specialisation and lifecycle | Approved host extensions retain provenance; unauthorised overrides fail; emergency suppression survives fallback and rollback; source patch releases replace the corpus atomically. |
| Replaceability | Supported old schemas convert safely, unsupported safety fields fail closed, and an alternative processor supplies the same engine without framework dependencies. |
| Independent integration | Public contract alone supports headless and Nuxt consumers; the full composition fits 50 lines. Independent acceptance precedes actual application integration and owner visual approval. |

## Replaceable implementation boundaries

Use one Help artefact with explicit public entry points for compilation, the independent engine and optional Nuxt integration. The compiler validates declared resources and produces a versioned, provider-neutral corpus. The engine consumes that corpus through its own typed interfaces, not a framework database schema. Safe trees, source identities, revisions, access decisions and result states are stable contract concepts. Keep the search algorithm, file readers, processor and storage layout private and replaceable. A provider-neutral supplementary read port exposes publication and access facts; an optional wider discovery port exposes candidates. Adapters translate these ports inside Help, not in consumer applications.

Version the resource schema and public interfaces. Accept supported older schemas through explicit validation and conversion inside the compiler; reject unknown or incompatible required versions with a clear diagnostic. Add optional fields and topic types only with documented defaults or explicit unsupported behaviour. Never ignore unknown access or safety semantics. Stable identifiers and compatible upgrades must preserve consumers' source code. New provider types or presentation facilities use explicit, bounded public extensions and independent acceptance; no general plugin framework or runtime code execution from documents.

Nuxt Content may be used only as a replaceable processor or adapter if it meets the safe-tree and confidential-resource rules. It must not define the independent engine's API, corpus semantics or runtime dependency. A custom processor or another library is equally valid. Nuxt i18n or equivalent belongs to application message composition, not the Help core. Demonstrate core compilation, resolution, search and protected access without Nuxt installed, then separately prove the Nuxt contribution and compatible upgrades.

The implementation must use TypeScript. Nuxt Content and Nuxt i18n are candidates, not mandated dependencies. Select a solution only after proving package discovery, headless compatibility, safe-tree rendering, protected content isolation and the composition budget. Do not introduce a second rich-text renderer or a mandatory hosted provider. Use the accepted toolchain and review licences and supply-chain risks. 
