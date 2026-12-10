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
| General discovery across sources; optional wider discovery of eligible help | Search |
| Trusted identity, session and access decisions | Identity, Authentication and Authorisation |
| Settings and personal preferences; the host resolves the effective locale | Configuration and Profile |
| Optional translation workflow; the source approves its own translations | Localisation |
| Shared controls, effective theme and safe formatted content | UI, Theme Manager and Rich Text |

Help owns resource checks, derived registry, topic resolution, help-only discovery and reusable presentation.

A source can work without Help. Help can work without Publisher or Search. Native help needs no database, queue or scheduler. Each owner keeps its own rules, data and public contract.

### Governing standards

Use the engineering, composition, security, privacy, TypeScript and Nuxt standards. Use the following design references; they do not certify compliance.

| Reference | Use |
|---|---|
| ISO/IEC/IEEE 26514, 26531 and 26513 | Design, life cycle and review of user help |
| ISO 9241-110 and ISO 24495-1 | Interaction and plain language |
| DITA | Topic design; XML is not required |
| WCAG 2.2 AA and criterion 3.3.5 | Access and context-sensitive help |
| WAI-ARIA | Use native semantics first |
| BCP 47, CLDR and ECMA-402 | Language and locale |
| OWASP ASVS 5 and applicable privacy rules | Safe use and data protection |

## 2. Functional design and lifecycle

### Architecture

Help is one presentation artefact. It has three parts.

| Part | Role |
|---|---|
| Compiler | Finds and checks help files. Builds a safe set of topics and links (the corpus). |
| Help Engine | Finds the right topic. Checks its release, language and access. Provides browse and search. |
| Help System | Shows the help to the user. Owns all Help screens and controls. |

The compiler and engine use TypeScript and work without Nuxt. The Help System is an optional Nuxt layer. The host (the app that joins the parts) composes Help once. It does not need to write Help code.

### Files and keys

A source ships its help with its release. Put user help in root `help/`, developer notes in `docs/` and screen messages in `i18n/`. Never use developer notes as live help. Keep Markdown topics in `help/<locale>/`. A manifest lists the source and its contexts. The source owns all reviews and fixes.

The file declaration gives the source name, release, schema version, default language, supported languages, context list and file location. It uses the public contract. The exact file schema and export names belong to the build specification.

| Field | Type | Contents |
|---|---|---|
| Topic ID | stable key | Stable source-scoped key shared by all language variants |
| Context ID | stable key | Stable source-scoped key for a page, field, action, error or task; independent of filenames, routes, labels and private code |
| Context declaration | structured declaration | Meaning, feature, access intent, applicable release range and approved topic/fallback links |
| Topic variant | structured record | Language, title, short summary, type, safe body, revision and applicable releases |
| Navigation | structured metadata | Stable category and section keys, order, related topic IDs and valid anchors |
| Visibility | access metadata | Public or protected; explicit audience, risk, permitted app area and source-approved access checks |
| Provenance | structured metadata | Source, release, resource revision and, for translations, the source revision reviewed |
| Assets | reference list | Approved references, alt text or decorative intent, and safe links |

Keys have a source prefix (namespace). A source states which topic goes with each context. It lists approved backup links in order. One topic can serve many contexts. Each context has at most one main topic for a given release and scope. An alias can keep an old key working, but cannot widen access. Do not reuse retired keys for a new purpose. Do not guess keys from routes or selectors.

### Topic types and coverage

Each topic needs all the facts in the table above. It also needs the fields for its type.

| Type | Required content |
|---|---|
| Concept | Meaning, purpose and when it applies |
| Task | Goal, prerequisites, steps, expected result and recovery |
| Reference | Defined terms or values, their meaning and limits |
| Troubleshooting | Symptoms, known causes, safe checks, approved corrections and when to seek support |
| Tutorial | Learning goal, prerequisites, worked steps and a way to check learning |
| Glossary | Term, definition and any approved alternative terms |

Keep topics short enough to stand alone. Put warnings before the risky step. Use plain words for terms. Help must not replace labels, vital instructions or error messages.

Each source must supply:

- An overview and a guide to getting started.
- A guide for each supported user task.
- Help for fields and actions that are not clear on their own.
- Help for errors that need more than the usual fix message.
- A list of contexts that need help, including tasks that need special rights.

A source may mark a context as not needed and say why. Each required context must have an approved topic in the default language. The source must check its steps against the release before it ships. Help checks for gaps; it cannot prove the advice is true.

### Links, groups and media

Groups form an ordered tree of stable keys. Each label can be translated. A topic can be in several groups but has one main ID. Link to a shared guide by its ID rather than copying it. A required link must work in the selected release. Omit optional links to absent sources. Check for loops in groups and backup links. Flag topics with no links unless they are meant for direct links or context help only.

The source owns its images, charts and media rights. Ship approved local files with the release or use an approved provider link. Check file type, size, path, links, access and language. Give images alt text or mark them as purely decorative. Supply captions, transcripts and text versions where needed. No media may play on its own or run code. Use only media that the safe content contract allows. Offer other media as safe links with access checks, not as embeds.

A translation keeps its topic ID and the source revision it was checked against. A new source revision makes it stale unless the owner checks and approves it again. Apply the same rule to text in media.

### Building the help corpus

### Finding the files

The Composition Standard owns the common file declaration rules. They define data, not a new package or service. Each source lists its files through its root public contract and public package exports or release manifest. Help owns the schema for help files and checks it. A source need not install Help or Nuxt Content.

The host selects the parts of the app and their releases once. Its build supplies that same list to Help. The Nuxt layer reads the public declarations of selected layers and independent packages. These packages need not contain a Nuxt layer.

Read each file from the exact package instance in use, even when linked or managed by a package manager. Do not search private code, the working folder or node_modules for guessed paths. Do not scan all dependencies. A dependency of a selected part may supply help only if the host selects its resource use through the public composition data. Count the same source and release once. Reject two active releases with the same source prefix unless an approved scheme keeps them apart.

The Nuxt adapter passes the list to the compiler. Other hosts pass their existing list once through the public TypeScript interface. The compiler reads files through a bounded reader. It does not use Nuxt's file rules. Stay inside declared roots. Reject path traversal, links that escape a root and undeclared network reads.

The host need not register each source or topic again. The same declaration rules work for help files and message files, either alone or together.

### Message files and language

App composition owns the choice and assembly of message files. Its reusable framework integration finds and checks the files. The chosen i18n tool joins them and formats messages. The host sets locale and override rules. Sources own their words. Localisation can help translate them, then hands the results back to the source for approval.

Help owns only its own screen messages. It does not join message files for other artefacts. UI, Configuration, Profile and Localisation do not own this task either. No new service is needed. Neither Help nor Localisation is needed to show approved text in more than one language. Hosts must not write their own message merging code.

### Checks and safe output

Check the file schema and source history (provenance). Check unique keys, source prefixes, versions, language tags and required fields. Check file paths, links, anchors, access rules and backup link loops. Reject unclear mappings, unsafe text, stale required translations and bad required links. Report missing optional translations and links to absent optional sources. A missing required file fails the build. It is not an error if a source offers no help at all.

Use the Rich Text document profile. Check Markdown before use. Give readers safe trees. Reject raw HTML, code that can run and unsafe links. Use only approved assets. Do not fetch undeclared remote files. Check host and Publisher content in the same way.

Build a list of topics and links, with search data. Keep the source, release and revision on each entry. Place the result in the app build, not in a source folder. Never copy or change source folders. The new build replaces the old corpus as a whole. Do not activate a part-built or mixed-release corpus after a failed check. A rollback restores the matching app and corpus. No database is needed.

### Public and private files

Check how a file ships before checking how the app shows it. Public packages may contain only data approved for public release. This includes titles, keys, media and metadata. Hiding text in a server view does not hide it from someone who can get the package.

Ship truly private help through an approved private release channel or a protected resource provider set by the host. Keep private keys and hints out of public declarations. The source still owns the content, its history and its version rules.

Build a server-only corpus and index for private files. Keep them out of client bundles, static exports, source maps, public packages and public search. Refuse protected files if the host cannot keep them safe. A static public-only app cannot offer private help.

### Content changes and host extensions

Ship native fixes in an approved source release. Use a patch release when needed. Rebuild the matching app and corpus and switch to them as a whole. Do not edit installed files or patch articles inside Help. Do not add a new native publishing process.

The host may block a source, topic or language for urgent safety or legal reasons. Use trusted server policy until a fix ships. This blocks reading and search; it does not change the text or approve another topic. Keep this policy outside the release's corpus. A rollback, backup link or stale index must not bring blocked or withdrawn help back. Clear private caches and check the provider and access again. Help cannot recall public copies already sent out or promise to erase copies beyond the host's control.

Under ADR-0016 the host may add topics, groups, labels and links for its own contexts. It may link to, filter or block native help. It must not change a source's instructions, keys, access or release claims without authority.

A source may define an extension point. It states which extra links or view changes are allowed. Check scope, order and access during composition. A host-specific guide has its own key and visible owner. A link to it from a source context needs that source's approval. Reject conflicting main links. The right to override interface messages under ADR-0011 does not include the right to rewrite a source's help.

### Help Engine

### Active context

Sources can give keys to an app, artefact, workspace, screen, section, field, action, error or task. State the parent key. Do not infer parents from dots in a name. Each active screen registers its scope. Focus or a source-declared active section updates the state. Drop old keys on navigation, unmount, session change or feature disablement.

A local Help control asks for its own context key. The global Help button first uses the last valid focused field, action or error in the source workspace. Capture that context before focus moves to the toolbar button. Focus within Help itself must not replace the source context. Then it tries the deepest active section, screen, workspace, artefact or app, in that order. If two keys are at the same level, use the last valid activation, then key order. Ignore hidden, disabled or inactive targets. Use only approved backup links. If no topic fits, open the permitted Help Centre. Do not reveal hidden context facts.

Cancel old requests on navigation, language change, sign-in, sign-out, session expiry, tenant change or a change in rights. A panel that follows context updates to the new key. A panel opened on a chosen article stays there until the user changes it. Recheck its release and access. Closing Help must not reset the task.

The host may set a key shortcut for global Help. It must not take over browser, OS or assistive tool shortcuts. Always give users a labelled control as well.

### IAM and app context

The active app area sets the upper limit on what Help may show. In a public area, show only low-risk help approved for everyone, even if the visitor has signed in. In a protected area, show public help plus the topics allowed by the current IAM decision and the source's area rules. A signed-in user may search all help they are allowed to read in that area, not just the topic for the current task. Do not let the current context grant rights or reveal a hidden feature.

On sign-in or a change of area, rebuild the permitted menu, search scope and current topic. On sign-out, expiry, loss of rights, tenant switch or an unknown IAM state, clear protected text, links, counts, results, history and cached views. Cancel outstanding reads. Recheck access before showing any new reply. If the open topic is no longer allowed, return to public help or a safe empty view. Do not name the hidden topic in that view.

Use current trusted IAM facts on the server before reading protected content or building search results. Follow source access rules and IAM decisions for every topic, including fallback links, translations, assets, print, deep links, suggestions and guided steps. The host may further restrict access, but cannot widen the source's rules. If IAM is absent or fails, serve only approved low-risk public help within the app area. Do not treat a failed check as an allow decision.

### Finding the right topic

For each request:

1. Check input limits and trusted scope. Check the feature is on and its release is known.
2. Find the key in the active list. Use only links and topics that fit the release and scope.
3. Check source and topic access before sharing facts. For protected help, unknown or refused access looks the same as a missing topic.
4. Try the exact topic. Then follow only the approved backup links. Check access and version at each step. Stop on refusal, a clash or a loop. Do not reveal hidden features through fallback.
5. Pick an approved current language using the host's locale and fallback rules. Give the actual language. Never use a stale translation or wrong-release guide just to give a result.
6. Return a safe topic or clear state. Use the same checks for links, related topics, search, previews and guided steps.

Return distinct states: exact, fallback (approved alternative), not documented, unsupported version, withdrawn or unavailable. Show details only when allowed. Hidden or refused help must look like missing help to those without rights. Return a safe error for a bad request. A result neither grants rights nor proves a task is done.

A version picker can show only approved versions that fit the installed source. It cannot change the installed version. If a translation is missing, use an approved source language when allowed. Mark the actual language and direction in the page. If no valid version exists, say so. Refresh the view on a locale change and cancel old results. Help can run in one host-supplied language with no translation service. Internationalisation works without Help.

### Search and browse

Search only the active help corpus. No other artefact is needed for native search. Use the title, summary, approved keywords and body text. Rank matches in this order:

1. Exact key.
2. Exact title.
3. Words in the title.
4. Approved keywords and synonyms.
5. Words in the summary.
6. Words in the body.

Within each rank, prefer the requested language and current permitted context, then use topic ID order. The context boosts rank but does not hide other results. Use language-aware case folding, word splitting and stemming where supported. Keep scripts that need other word rules intact. Allow bounded spelling tolerance only after exact and normal matches. Use approved terms and permitted words. Do not send queries to an outside spelling service by default.

Offer search across the app, by source or group. Filter by topic type. Use bounded pages and safe match highlights. State the actual search language. If no match is found, suggest approved terms or groups and allow filter clearing. Check access for all results and suggestions. Do not search forbidden data or reveal hidden titles, counts or snippets. Recheck access when a topic opens.

Keep group browsing, contents, section links, related topics and stable direct links working when search fails. Show a failed or partial search as such, not as zero results.

### General Search

Help does not run a general index service. It does not crawl, register arbitrary data sources, keep a durable index, own a record lifecycle or rank across business domains. Search owns those tasks.

If the host selects wider discovery, Help supplies an approved projection: the stable source and topic IDs, release, revision, language, allowed fields, visibility and withdrawal and rebuild rules. Source rights and access set what can be indexed. Do not put protected help in a public projection. Search can return candidates. Help checks the real source, version and current scope before showing them. Search does not own the text or grant rights. Mark the sources and completeness if native and wider hits are shown together. A wider outage does not block native help.

### Publisher

Publisher is optional. Help provides a reusable help document type through the Publisher public registration contract. Publisher owns each article, revision, approval, address, access and withdrawal. Content Editor supplies the normal editor and history tools. Help links to them and does not add another editor.

Accept only approved articles with source, version and language facts that fit. Use explicit links to native topics where needed. Label this as extra guidance. It must not silently replace native instructions.

Check current publication and access on each read, including search hits and direct links. Withdrawal or loss of rights blocks further reads. Change notices can clear old references but do not prove rights. If Publisher is down, native help still works. Show the extra source as unavailable. Never serve stale protected articles. Use a neutral read port for publication and access facts and a separate optional port for wider search candidates. Keep adapters inside Help.

### Limits and performance

These are initial acceptance targets for native help, not measured results. Use a documented test host and corpus. Report warm and cold results apart.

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

Publish limits and bounded host settings in the contract. Reject bad limits and excess input. Do not cut off instructions to meet a limit. Record hardware, corpus size, concurrent requests and how results were measured. A change to a target needs owner approval and evidence. Limit request rates and cancel work; do not let queues grow without bounds.

### Logs, evidence and reports

Send safe, bounded codes, provider state and correlation to Logging when selected. A log failure cannot change a valid lookup. Use Logging's record severity levels below. These differ from Error Normalisation severity.

| Level | Use |
|---|---|
| debug | Routine technical detail |
| info | Corpus goes live or recovers |
| warn | Optional gaps or degraded providers |
| error | Bad required files, failed work or missing required providers |
| fatal | Confirmed severe security or availability incident only |

Limit repeated reports. Do not log normal no-match queries, raw queries or protected keys. Use Clock's public time contract when time is needed. Distinguish qualified time from missing time. Reporting may receive scoped total quality counts, not a personal click trail.

Host and source owners send evidence of their own accountable actions to Audit. Help sends evidence for privileged coverage reads and sensitive access refusals when the Security Standard requires it. Use trusted actor, scope, outcome, qualified time and correlation. Never send article bodies or raw queries. Use the Audit public intake. Tell accepted evidence apart from pending or failed delivery. Refuse a privileged action if required evidence cannot be supplied. Normal public reading is not audited.

Help has no durable map commands, outbox or publication events. Do not copy Publisher's audit records. Use events or scheduled checks only for a justified provider link. Always trust current source reads over change notices.

## 3. Public interfaces

### Primary typed service and transport mapping

Expose a framework-independent TypeScript `HelpService` through composition. Bind trusted caller facts and scope on each call. Never keep one user's rights in a shared service. All reads return promises of typed results, including safe absence and failure states. Asset reads may return a bounded stream. The names below define the planned contract, not shipped APIs.

The optional HTTP API uses the same service. Paths in the table are relative to `/api/help`. Help owns the routes, schemas, checks and adapters. The host may turn off HTTP when no remote or browser client needs it. The standard GUI needs a safe server read path for protected help. Do not expose the server corpus to the browser as a substitute for that path.

| Typed operation | HTTP method and path | Permission | Input → Output |
|---|---|---|---|
| resolveContext | GET /context | Topic access | ContextQuery → ContextResult: exact, fallback or safe absence |
| listTopics | GET /topics | Topic access for each result | TopicQuery → Page of TopicSummary |
| getTopic | GET /topics/:id | Topic access | TopicRequest → TopicView or safe absence |
| listCategories | GET /categories | Topic access for each result | CategoryQuery → Page of CategoryView |
| searchHelp | GET /search | Topic access for each result | SearchQuery → SearchPage with match and completeness state |
| getGuide | GET /guides/:id | Topic and step access | GuideRequest → GuideView or safe absence |
| getAsset | GET /assets/:id | Topic and asset access | AssetRequest → permitted AssetContent or safe absence |
| getCoverage | GET /coverage | help.coverage.read | CoverageQuery → CoveragePage with scoped gaps and counts |
| getStatus | GET /status | help.status.read | StatusQuery → StatusView with scoped readiness and provider state |
| getAccess | GET /access | Public or current IAM scope; no extra grant | AccessQuery → AccessView for permitted Help surfaces |

### Permissions and shared types

Topic access means the source's public audience rule or its declared IAM permission for that topic and scope. It is not a new blanket read grant. Check guide steps and assets against their own rules as well. A list, count or search must not expose a topic the caller cannot read. Filter before ranking, counting and paging. Apply the same rules to direct calls and HTTP calls.

Help declares `help.coverage.read` for coverage and `help.status.read` for operational status. These grants do not give access to all sources or private topics. Check the relevant source scope and any mandatory Audit evidence before disclosure. Developer and operator topics still need their own source-declared IAM grants. The access view gives only the allowed Help surfaces and actions, not hidden topic IDs, raw policy or a copy of the user's roles. It does not grant rights to later reads.

| Type | Meaning |
|---|---|
| ContextQuery | Context key and optional language |
| TopicQuery | Optional source, category, type and language; page size and cursor |
| TopicRequest | Stable source-scoped topic ID; optional section and language |
| CategoryQuery | Optional parent or source and language; page size and cursor |
| SearchQuery | Bounded text, optional source, category, type and language; page size and cursor |
| GuideRequest | Stable guide ID and optional language |
| AssetRequest | Stable asset ID and its topic or guide ID; optional language |
| CoverageQuery | Requested scope, source, release, language and gap filters; page size and cursor |
| StatusQuery | Requested scope and optional source |
| AccessQuery | Requested app area and workspace scope, subject to trusted server facts |
| Page | Permitted items, bounded next cursor and completeness state |
| TopicView | Safe tree, permitted links and assets, title, summary, language and release facts |
| GuideView | Permitted guide steps, text alternative, safe links and current step access state |
| AssetContent | Safe media type, bounded bytes or stream; no private file path |
| AccessView | Current permitted Help modes and controls; no hidden resources |

A requested scope, area or language is a hint. The server checks it against the trusted context. Bind page cursors to the query, release and authorised scope. Use stable order and reject stale or mismatched cursors. Never put raw search text in logs, analytics or shared cache keys. Protect query strings at the host and proxy as well. Protected responses use private, no-store caching rules. Recheck rights before sending each result or asset.

Use HTTP 200 for a valid read, including an empty list or a normal context miss; 400 for bad input; 401 for missing sign-in on a known protected operation; 403 for a denied known operation; 404 when a missing or denied resource must look the same; 409 for a disclosed version conflict; 429 for rate limits; 503 for an unavailable required provider; and 500 for an internal fault. Never use a status or body that reveals a hidden topic. Use Help's safe error codes and Error Normalisation's RFC 9457 formatter for error responses. Normal absence and approved fallback remain typed result states. The caller owns no new error handling rules.

### Other public interfaces

The following operations are not general HTTP endpoints. Build work, host composition and view state do not need remote calls. Native Help has no create, edit, delete or publish endpoints.

| Typed operation | HTTP method and path | Permission | Input → Output |
|---|---|---|---|
| composeHelp | None — host composition | Trusted host | CompositionInput → HelpService or readiness failure |
| compileResources | None — build or trusted host | Trusted build or host | ResourceInventory and reader → checked corpus or findings |
| validateResources | None — build or trusted host | Trusted build or host | ResourceInventory → bounded validation findings |
| registerContext / updateContext / releaseContext | None — local view state | Current view; no access grant | Context key, parent and scope → local state |
| resolveActiveContext / openHelp | None — local view state | Same topic access on read | Current or explicit key → Help view or safe absence |
| getIndexProjection | None — trusted provider port | Approved Search registration and source access | Scoped request → permitted index fields and revision or withdrawal facts |
| getErrorDefinitions | None — public TypeScript export | Trusted source use | Version → Help error catalogue |
| getHelpDocumentType | None — trusted Publisher port | Approved host composition | Version → reusable help document type |
| presentHelp | None — public presentation interface | Same topic or diagnostic access | View configuration → shared Help components |

Source resource declarations remain public package data, not a remote registration command. The root `CONTRACT.md` must define the exact exported types, signatures, wire schemas, bounds, stable error codes and compatibility rules. All these interfaces share the same checks and core logic. Do not add host-specific API handlers.

A result names the source, topic, installed release, valid version, content revision, requested and actual language, match type and safe link. For a published article, include its Publisher ID and confirmed revision. Do not expose private paths, hidden facts or raw errors.

The host supplies trusted facts about the caller, session, tenant, site, app area, assurance, enabled features and installed release. Help uses the public IAM caller and access decision ports. Use IAM Integration when the host has composed it, or the equivalent public Authentication, Identity and Authorisation contracts through the host. Use the shared shapes in ADR-0012. Help does not own roles, grants, sign-in or session state. It never reads IAM stores.

For each protected topic, ask for the source-declared permission against the trusted resource and scope. Enforce the current decision and any assurance or recency rule. Do not infer access from a role name, a client flag, a route or a signed-in state. Unknown or denied rights fail closed. Public help does not need IAM, but must meet the public audience rule.

### Errors

Help owns the meaning of its errors. Use Error Normalisation with stable codes and message keys. Approve correction links at the source. Select the input code and supply the versioned catalogue, known outcome and separate disclosure choices. Do not pass raw errors for the library to interpret. Approve correlation, cause, field, correction key and message values independently. Keep private causes out of public views.

| Code | Category | Meaning and correction |
|---|---|---|
| help.invalid-request | invalid | Invalid key, language or query; check the request |
| help.invalid-resource | invalid | A source resource fails validation; correct its declaration |
| help.not-found | not_found | No permitted result; browse available help |
| help.incompatible | conflict | No compatible topic; use documentation for the installed release |
| help.unavailable | unavailable | Required input or provider is not ready; try again if safe |
| help.limit-exceeded | throttled | Work exceeds a declared limit; narrow the request |
| help.internal | internal | Unexpected fault; use the safe support reference if supplied |

Normal absence and approved fallback are result states, not faults. Mask refused or withdrawn help as not found when details are private. Never show raw errors or private causes. Use approved translated words and checked message values. Retry advice does not grant rights.

## 4. Roles, permissions and data protection

### Who may read a topic

The source declares who may read each topic and the risk of sharing it. Use the following audience rules. They are not a new set of IAM roles.

| Audience | Rule |
|---|---|
| Everyone | The source has approved the topic for public use. It has low security risk and needs no sign-in. |
| Signed-in users | The user has a valid session and the rights needed for the topic and its scope. |
| Staff or administrators | The user has the specific IAM permissions for the task, group or tenant. |
| Developers and operators | The user has the explicit developer or operator permission for the topic and its scope. A staff or admin role alone is not enough. |

A topic with no clear audience or risk decision must not be shown. Only low-risk, explicitly public topics may appear in the public area. A higher-risk topic must never be made public by a host override. Sign-in alone does not grant access to protected help. Developer help in the app is a source-approved resource in `help/`. Private developer notes in `docs/` do not enter Help. The same rules apply to titles, tags, links, media, translations and search data.

Check all requests and provider replies. Limit input and work. Give safe output and safe links. Use least privilege and server-side access checks. Keep private bodies, titles, keys, counts, media and indexes out of public bundles and source maps.

Check current rights before each read. Never trust a cached grant. Separate cached results by release, scope, language and access policy. Clear them on changes to any of these or to publication. Set time and size limits. Rebuild from the real source after a fault. Never restore stale protected help. Do not store private reading history or raw search terms.

Help must not disrupt the task. A slow or failed provider gives a clear unavailable state. Cancel old work and ignore late replies. A missing topic leaves the source screen and its normal guidance intact. A search fault leaves browse and exact lookup working. A missing theme stops the GUI, not the core.

## 5. Dependencies and composition

### Operating profiles

| Profile | Required prerequisites | Safe absence |
|---|---|---|
| Disabled | None | No Help provider, routes, controls or resource processing |
| Headless native | Valid source inventory and safe corpus, Rich Text, Error Normalisation, trusted release and effective locale policy | No Nuxt, UI, Theme Manager, Publisher, Search or Localisation required |
| Graphical native | Headless prerequisites plus Nuxt, UI and effective Theme Manager contract | Missing graphical prerequisite disables the GUI; no unstyled mode |
| Protected | Selected native profile plus trusted caller, valid session, scope, assurance, current IAM access decisions and secure server delivery; Audit when required | Deny affected reads; only approved low-risk public help remains available |
| Supplementary | Selected native profile plus Publisher's current publication and access contract; protected prerequisites for restricted articles | Native help remains available, supplementary status is unavailable |
| Wider discovery | Selected native profile plus approved Search contract and source registration | Native search and direct navigation remain available |

These modes can be used together. They are not separate services. Logging, Clock, Reporting, Content Editor and Localisation are optional. If a selected feature needs a port, it must fail safely when that port is missing.

### Replaceable parts

Keep the compiler, engine and Nuxt layer in one artefact. Give each a public entry point. The compiler reads the source files and makes a corpus in a common format. The engine reads that format through typed interfaces. It must not depend on a Nuxt database schema.

Keep file readers, content tools, search methods and the data layout private. They can change without breaking the contract. The public contract keeps stable keys, safe trees, revisions, access rules and result states. A safe tree is the checked form of text that UI can draw without raw HTML.

Give the file schema and public interfaces a version. Check and convert supported old schemas in the compiler. Reject unknown required versions with a clear error. New fields and topic types need stated defaults or a clear unsupported result. Never ignore new safety or access rules. Keep keys stable. A compatible upgrade must not need changes to the app's source code.

Use clear, bounded extension points for new providers and views. Test each on its own. Do not add a general plugin system or run code from help files. Keep provider adapters inside Help, not in the host.

Nuxt Content is a choice, not a rule. It may process files or adapt them to the corpus. It must pass the safe tree and private content checks. It must not set the engine's contract, data model or runtime needs. A different tool or a small custom tool is also valid. Nuxt i18n is a choice for app message assembly, not the Help core. Use TypeScript, the agreed toolchain and licence and supply chain checks. Do not add a second rich text renderer or require a hosted service.

Publish a complete root CONTRACT.md at implementation. Provide one composition operation and public TypeScript entry points. The core runs without Nuxt, browser APIs or Theme Manager. Use standard `app/`, `server/` and `shared/` source directories according to runtime responsibility, including the independent compiler and engine. Keep server-only readers and protected delivery in `server/`, browser-safe independent contracts and utilities in `shared/`, and client-specific state and views in `app/`. Follow the Capability Standard §3 without imposing Nuxt on the core. Meet the 50-line full composition ceiling in ADR-0012. Normal public calls count as use, not composition. The host chooses routes and may turn off the views. Help owns all reusable bindings, query code and controls. The host must not write Help adapters, maps or screens.

### Optional controls and dependency direction

UI owns generic slots and lifecycle markers. A marker carries a stable context key. It carries no content, selector, permission or user data. Use the public UI marker, or the same neutral data contract in other hosts. Help installs its provider once. It draws the global toolbar button in the host slot and optional local Help controls through shared UI slots. With no provider the markers do nothing and no Help controls appear. The source screen still works.

UI never imports Help, finds topics or calls the Help server. Sources need not import Help. A conceptual reference to optional Help presentation (such as Logging's contextual-help requirement) is not a package import. The shared UI slot supplies the binding. Help uses Rich Text and Error Normalisation in the core. Its Nuxt layer uses UI and Theme Manager. No reverse dependency, shared private store, mandatory event bus, host adapter or per-screen host wiring is allowed.

A context interface registers a key with its parent and scope, updates it and releases it at the end. It can resolve the active context and offer an open-help action. Keep this state per view, not in a shared server singleton. Headless callers pass keys directly. Any new UI primitive must be part of UI's public contract and pass acceptance before use.

### Readiness

| State | Meaning |
|---|---|
| Disabled | Help is not selected. |
| Available | All selected required functions work. |
| Degraded | An optional provider or search fails. |
| Unavailable | The native corpus or a required trust check cannot be used. |

Show status for each function. Do not mark a missing required provider as healthy. Refuse protected requests when a required check fails, even if public help still works.

## 6. Presentation, help and internationalisation

Help has one look and feel across the app. A guide from Audit looks like a guide from Logging. The source supplies the words, facts and links. Help owns how people find, read and use them.

### Uniform visual design

Use the [Presentation Standard](../../standards/presentation-standard.md). Build the screens with UI Library controls and Theme Manager tokens. Use the same type, spacing, icons and states throughout Help. Do not make a second theme or a new set of controls. There is no unthemed mode.

Help owns the reading layout, the menus and all Help controls. A source must not ship its own Help templates, style sheets or rendering components. The host sets the brand, routes and place in the app shell. It does not build the Help screens.

Make the title, main task and next action clear at a glance. Keep reading widths and line spacing comfortable. Use space well, but do not crowd the page. Show the same meaning in light, dark and high-contrast modes. Do not rely on colour or icons alone.

### Global and contextual Help access

Place one global Help button at the top right of the top navigation bar. Use the same position and appearance in public and signed-in areas. The host supplies the toolbar slot through the one composition operation. Help owns the button and its action. Keep it easy to reach at all supported widths.

Keep optional local Help controls beside fields, actions, sections and errors. These give direct access to the topic for that context. Sources declare context keys and use shared UI slots; Help supplies the controls. Give each control a clear accessible name. Do not rely on hover alone. A key shortcut may invoke the global action.

The global button opens the best permitted guide for the current context. A local control opens the guide for its own key. Both use the same Help Engine, access checks, panel and article renderer. If no global topic fits, open the permitted Help Centre. Omit local controls for topics that cannot be shown, without revealing why. Search, browse and the full-page view are available from within Help. Approved article links and error correction references may also open a topic.

The global button stays in the same place as a user signs in or out. The set of allowed topics and local controls changes with the app area and current rights. With Help off, remove all Help controls and routes. Keep vital labels, task notes and error fixes in the source screen.

### Standard views and layouts

Use the following views in every host. The layout fits the space it has, not just the browser width. These are layout rules, not fixed pixel sizes.

| View | Layout and task |
|---|---|
| Help Centre | A clear page title and search box. A subject menu, getting started links and topic groups lead to the guides. Show only permitted content. |
| Search results | Show the query, scope and filters, then the ranked list. Each hit has a title, short extract, source and language when relevant. Provide page controls and a way to clear filters. |
| Article | Show the title, short summary, source, release and language. Place the body below these. Offer contents and section links, a back action and related guides. |
| Context panel | Open help beside the current task. Show a Help heading, close action, search box, topic path and article. Offer back and forward and a link to the full page. |
| Inline help | A short note or optional local disclosure beside a field or action. Use the shared Help renderer and link to the full guide. |
| Error help | An optional local Help control or approved link beside the safe error and immediate fix. Open the guide in the shared Help view. Do not read raw errors. |
| Guided help | Show the current step, progress, task note, target when present, back, next and exit. Offer the full text guide. |
| Coverage | A read-only workspace with source, release, language, gaps, broken links and provider state. Show summary counts and a filterable list. Link to the source or the permitted Publisher editor. |

The Help Centre builds its own menu and subject groups from the checked topic list. Use the source's approved labels and order. Do not ask the host to write a menu for each artefact. A topic path (breadcrumb) shows where the reader is and lets them go back to a group. Hide groups that have no permitted topics.

On wide views, place the subject menu beside the main reading area. Where useful, place the article contents beside the body. On small views, let the menu and contents fold away behind labelled controls. Do not hide any permitted task or link. The context panel may dock and resize on wide views. On small views it may become a dialog or a full page. Keep the source task in place.

Use a short disclosure for a simple note, a non-modal popover for brief help, a panel for more detail and a full page for long guides. Choose by content and space. The user can open the full article or close the view. Use Logging as the visual guide for the coverage workspace, but do not import its screens.

### One way to render content

Use the same article renderer in the Centre, the panel and any other Help view. It reads the safe tree from Rich Text. UI draws the allowed parts. Help sets the page layout and adds its own controls. Never draw source Markdown as raw HTML. Do not run document code or allow source styles to change the layout.

| Content | Rule |
|---|---|
| Headings and text | Use a clear heading order and semantic text. Keep lines easy to read. |
| Lists and steps | Use real lists and show step order. Keep nested lists clear. |
| Tables | Use headers and labels. Reflow when possible; allow a labelled scroll area for wide data tables. |
| Code examples | Use safe, escaped text and preserve spacing. Never run examples. |
| Notes and tips | Use clear localised labels and shared styles. |
| Warnings and cautions | State the risk before the step. Use a clear label as well as any icon or colour. |
| Images and diagrams | Fit the available width. Show approved alt text and captions. |
| Audio and video | Use only allowed media or safe links. Give captions, transcripts and text versions where needed. Never autoplay. |
| Links and references | Use clear link text. Resolve topic IDs and section anchors. Mark links to outside sites and apply safe link rules. |
| Search extracts | Use safe text and mark matched words without changing their meaning. |
| Source and language | Show the owner and valid release. State the actual language, any fallback and any supplementary source. |

Use only parts allowed by the Rich Text profile. If the profile lacks a construct, use an allowed form or a safe link. A new rich-text construct needs approval under ADR-0011. Do not add a second parser or renderer to bypass the profile.

Give each section a stable anchor. Build the article contents from its permitted headings. Show related guides from approved links, not guessed links. Keep the same topic ID and anchors across views. A link to a protected topic is not proof of access; check access again when the user opens it.

Print the permitted article body with its title, source, release, actual language and useful links. Leave app menus and panel controls out of the print view. Use readable page breaks and contrast. Never reveal text that is hidden from the reader.

### Navigation and interaction

Keep the topic, scroll target, search query and filters when the view changes. Keep back and forward history for the current Help session. When a reader goes back from a result, restore the search or browse state. Allow copying a stable permitted link with no private query data. Follow the active context and pinned article rules in Section 2.

Keep unsaved work in the app. Return focus to the control that opened Help when it closes, or to a safe nearby control if that one has gone. Non-modal views must not trap focus. Modal views use the shared accessible dialog rules. Keep the reading order clear. Provide keyboard and touch access to every action. Use accessible names and status announcements.

Search supports keyboard choice, cancellation and safe highlights. Return focus to the search box when the user clears it. Show loading, confirmed empty, partial, failed and unavailable states as distinct states. Show a way to retry or browse when allowed. Do not show hidden facts as part of an error or an empty state.

Support right-to-left text, long words, zoom, text size changes and reduced motion. Mark the true language and direction of each article. Do not persist panel or reading history by default. Clear protected views and state on sign-out, loss of rights or navigation. Help checks every protected read. The host keeps control of workspace access.

### Guided help

A tutorial is an article. A guided task adds steps that the user controls. A walkthrough may point to a declared screen anchor or wait for a state reported by the source.

Each guide needs a stable ID, release, language, prerequisites, steps in order, optional conditions, a text version, expected source state and next or exit links. Each step has a stable ID, instruction, optional anchor and a time limit for a state check. Use only typed facts approved by the source. Do not run expressions or inspect private state.

The user can start, pause, resume, go back, go next or exit. The user moves between screens through approved routes. Help must not click, submit, fill fields or grant rights. If a state is needed, wait for the source to confirm it. If it cannot, offer the text guide or stop. Skip a step only when its approved condition is known to be false. Missing or hidden anchors must not block the task. Check access at each step.

Finishing a guide means the user went through its steps. It does not mean the business task worked. Do not trap focus. Keep progress only for the active session. Clear it on sign-out, release change or exit.

### Quality and feedback

The read-only coverage view shows missing required topics, missing or stale translations, orphan topics, broken links, unsafe assets and wrong-release files. Distinguish required faults from optional gaps. Fail the build for required faults. Show optional gaps only to permitted maintainers. Owners review facts, approve translations and fix their files.

Aim for Flesch Reading Ease of 70 or more for English prose. Record justified exceptions for specialist terms. Use suitable measures for other languages. Help reports findings, not proof of accuracy.

A host may offer a separate approved feedback tool. Pass the topic ID with the user's consent where needed. Do not add a feedback store or track reading habits.

### Help's own resources

Help supplies its own native user guidance in root `help/` and interface message catalogues and translations in root `i18n/` under ADR-0011 and the Capability Standard §3. Developer and maintainer documentation remains in root `docs/`. Native topics cover finding guidance, navigating and searching, contextual and error assistance, guided tasks, language and access changes, and authorised coverage inspection. Use stable source-scoped contexts for all views and their applicable field, action and error help. Help resolves its own topics through the same engine and access rules, without recursive opening or a second Help provider. Essential labels and correction guidance remain usable independently of native topic resolution. Own namespaced interface messages for all standard views, controls, statuses, accessible announcements and Help error references; the host assembles them independently of Help. Use approved language variants and deterministic host fallback. No per-resource host registration is required.

### Screen definitions

Full-page route placement remains configurable by the host. Local surfaces are embedded through shared Help components. The stable contexts and message namespaces identify Help's own resources, not new service operations. Common layout, interaction and security requirements above apply to every surface.

#### Help Centre

| Aspect | Requirement |
|---|---|
| Purpose | Browse available guidance |
| Presentation | Full page with generated permitted subject menu and search |
| Interaction and behaviour | Browse categories, open topics, search |
| Public operations | listCategories, listTopics, getTopic, searchHelp, getAccess |
| Permissions | Topic access; public or current permitted area |
| Help resources | Context `help.centre`; Getting started, browse and navigation. |
| Internationalisation resources | `help.centre.*`; applicable labels, instructions, controls, states and accessible announcements. |

#### Search results

| Aspect | Requirement |
|---|---|
| Purpose | Find permitted guides |
| Presentation | Ranked results, scope, filters, completeness and paging |
| Interaction and behaviour | Search, clear filters, cancel, open result and restore query |
| Public operations | searchHelp, getTopic |
| Permissions | Topic access for every hit and suggestion |
| Help resources | Context `help.search`; Queries, filters, results and incomplete search. |
| Internationalisation resources | `help.search.*`; applicable labels, instructions, controls, states and accessible announcements. |

#### Article

| Aspect | Requirement |
|---|---|
| Purpose | Read a compatible guide |
| Presentation | Safe article, provenance, language, contents and related links |
| Interaction and behaviour | Navigate headings and links, copy permitted link, print |
| Public operations | getTopic, getAsset |
| Permissions | Topic and asset access |
| Help resources | Context `help.article`; Reading, language, provenance and links. |
| Internationalisation resources | `help.article.*`; applicable labels, instructions, controls, states and accessible announcements. |

#### Context panel

| Aspect | Requirement |
|---|---|
| Purpose | Get guidance without leaving a task |
| Presentation | Embedded panel, topic path, article, search and close controls |
| Interaction and behaviour | Follow active context or pin article; resize, navigate and close |
| Public operations | resolveContext, getTopic, getAsset, searchHelp |
| Permissions | Topic and asset access |
| Help resources | Context `help.context`; Context selection, pinned views and closing. |
| Internationalisation resources | `help.context.*`; applicable labels, instructions, controls, states and accessible announcements. |

#### Inline help

| Aspect | Requirement |
|---|---|
| Purpose | Understand a field or action |
| Presentation | Shared embedded short note or disclosure |
| Interaction and behaviour | Open declared context or full guide |
| Public operations | resolveContext, getTopic |
| Permissions | Topic access |
| Help resources | Context `help.inline`; Local guidance and full guide links. |
| Internationalisation resources | `help.inline.*`; applicable labels, instructions, controls, states and accessible announcements. |

#### Error help

| Aspect | Requirement |
|---|---|
| Purpose | Find approved correction guidance |
| Presentation | Local control beside safe error and immediate fix |
| Interaction and behaviour | Open approved context or link without reading raw errors |
| Public operations | resolveContext, getTopic |
| Permissions | Topic access |
| Help resources | Context `help.error`; Error guidance and safe correction links. |
| Internationalisation resources | `help.error.*`; applicable labels, instructions, controls, states and accessible announcements. |

#### Guided help

| Aspect | Requirement |
|---|---|
| Purpose | Follow user-controlled steps |
| Presentation | Step, progress, approved target, text alternative and exit |
| Interaction and behaviour | Start, pause, resume, back, next and exit; no business actions |
| Public operations | getGuide, getTopic, getAsset |
| Permissions | Topic, step and asset access |
| Help resources | Context `help.guide`; Guided steps, progress and fallback. |
| Internationalisation resources | `help.guide.*`; applicable labels, instructions, controls, states and accessible announcements. |

#### Coverage

| Aspect | Requirement |
|---|---|
| Purpose | Inspect authorised resource quality |
| Presentation | Read-only workspace with scoped counts, gaps and provider state |
| Interaction and behaviour | Filter, page, inspect and open permitted source/editor links |
| Public operations | getCoverage, getStatus |
| Permissions | help.coverage.read; help.status.read for status; source scope and mandatory Audit evidence |
| Help resources | Context `help.coverage`; Coverage, gaps, status and filters. |
| Internationalisation resources | `help.coverage.*`; applicable labels, instructions, controls, states and accessible announcements. |

## 7. Acceptance criteria

| Outcome | Acceptance condition |
|---|---|
| Resource ownership | A Nuxt layer, an independent TypeScript package and host help combine through the same public declaration without reverse dependencies; two independently packaged sources and host help combine without copies, manual topic registration or cross-source namespace replacement. Developer files and unrelated packages never enter the corpus. |
| Build validation | Invalid metadata, unsafe markup, duplicate keys, path escapes, bad links, cyclic fallback and missing required resources fail safely. Valid optional absence is reported. |
| Release compatibility | A compatible upgrade changes the corpus with no consumer source edits; rollback matches the application release. Old and incompatible topics never silently resolve. |
| Context and language | Exact and approved fallback, direct links, aliases, missing contexts, stale translations and locale changes behave as specified. |
| Discovery | Native search, ranked matches, synonyms, spelling tolerance, scope, safe suggestions, navigation and pagination operate without Publisher or Search; provider failure is clear and does not block native help. |
| Security | Public area exposes only approved low-risk help. Signed-in protected areas enforce current IAM rights, including explicit developer and operator permissions. Public package inspection excludes confidential resources; private source delivery and public-only static mode fail safely. Public bundle inspection and real protected reads prove tenant isolation, no hidden result metadata, current access checks and safe withdrawal; test direct links, caches, session expiry and revocation. |
| Presentation | Meet the visual and interaction acceptance conditions below. Use the same renderer, generated menus and controls for all sources. Prove the host needs no Help-specific screens or adapters. |
| Active context | The global toolbar button resolves the last valid source context. Local controls resolve their declared keys. Check focus, navigation and removal. All Help controls vanish without Help. Stale responses never reopen a view. |
| Content quality | Required topic structures, minimum coverage, translated revision checks, assets, orphan and broken references are checked; optional feedback has no mandatory storage. |
| Guided and error help | No automatic business action; missing targets recover to text or stop; normal error guidance remains usable without Help. |
| Operations | Diagnostic failure is isolated, coverage and readiness are accurate, sensitive content is not logged, required Audit evidence is handled safely and numeric limits hold for representative load. |
| Specialisation and lifecycle | Approved host extensions retain provenance; unauthorised overrides fail; emergency suppression survives fallback and rollback; source patch releases replace the corpus atomically. |
| Replaceability | Supported old schemas convert safely, unsupported safety fields fail closed, and an alternative processor supplies the same engine without framework dependencies. |
| API parity | Direct typed and HTTP reads return the same permitted data and safe outcomes. Check all routes, protected assets, permission scope, pagination, limits and private response caching. Disable HTTP without breaking headless use. |
| Independent integration | Public contract alone supports headless and Nuxt consumers; the full composition fits 50 lines. Independent acceptance precedes actual application integration and owner visual approval. |

Prove the core builds and runs with no Nuxt installed. Check compilation, lookup, search and protected reads. Prove the Nuxt layer apart. Check that packages supply files on their own and that the app stays within its composition budget. Check the safe trees, private files, and compatible upgrades. Obtain owner visual approval in the actual host after independent acceptance. Choose a content tool only when it passes these checks.

### Visual and interaction acceptance

Use at least two independently composed source artefacts and host help. Include the same kinds of content from each source. Prove that one renderer draws them in the same way without source templates or host adapters.

Check all the standard views at the widths set by the Presentation Standard, on desktop, tablet and mobile. Check light, dark and high contrast. Check keyboard, touch, zoom, screen reader use, reduced motion, long translations and right-to-left text. Verify WCAG 2.2 AA and criterion 3.3.5. A visual review alone does not prove access or safety.

Check one global Help button at the top right in public and signed-in areas. Check local field, action, section and error controls open the correct permitted topic through the same Help System. Check context capture before toolbar focus moves, generated menus, search, focus, back and forward, copied links and print. Resize an open panel and keep the topic and source task. Change context and language and ensure old replies do not reopen the view. Check the user can finish or leave guided help without the app doing the task for them. Check no Help control or route remains when Help is off. Check loss of access clears protected text, links and state. Test a visitor, signed-in user, staff member, admin, developer and operator using distinct IAM grants. Test both app areas, tenant switches, expiry, revoked rights, assurance changes and IAM outages. A public view must never show protected or higher-risk help, even for a signed-in developer. Search, counts, direct links, assets and late replies must not leak hidden topics.

Complete independent host acceptance first. Then review the same views in the application test template. Obtain owner approval of the visual quality, uniform look and interaction before release. No new host-specific Help screen or adapter may be used to pass acceptance.
