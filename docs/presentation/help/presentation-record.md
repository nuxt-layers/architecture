# Help

## 1. Purpose

Help shows people how to use an app. It brings guides from the parts of the app into one place. People can search for a guide or ask for help with the task at hand.

A source is the artefact or app that owns a feature. Native help is the help that ships with that source. A topic is a short guide or article. A context is the task, screen or control that a person needs help with. Each has a stable key: a name that stays the same across releases and languages.

Help has no content store of its own. It does not publish articles or run business tasks. It does not grant rights, translate text, manage support tickets or use AI to answer questions. It does not track what each person reads.

## 2. Ownership

[ADR-0011](../../decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) sets the rules for content and its use in apps.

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

A source can work without Help. Help can work without Publisher or Search. Native help needs no database, queue or scheduler. Each owner keeps its own rules, data and public contract.

## 3. Architecture

Help is one presentation artefact. It has three parts.

| Part | Role |
|---|---|
| Compiler | Finds and checks help files. Builds a safe set of topics and links (the corpus). |
| Help Engine | Finds the right topic. Checks its release, language and access. Provides browse and search. |
| Help System | Shows the help to the user. Owns all Help screens and controls. |

The compiler and engine use TypeScript and work without Nuxt. The Help System is an optional Nuxt layer. The host (the app that joins the parts) composes Help once. It does not need to write Help code.

### Operating profiles

| Profile | Required prerequisites | Safe absence |
|---|---|---|
| Disabled | None | No Help provider, routes, controls or resource processing |
| Headless native | Valid source inventory and safe corpus, Rich Text, Error Normalisation, trusted release and effective locale policy | No Nuxt, UI, Theme Manager, Publisher, Search or Localisation required |
| Graphical native | Headless prerequisites plus Nuxt, UI and effective Theme Manager contract | Missing graphical prerequisite disables the GUI; no unstyled mode |
| Protected | Selected native profile plus trusted caller and scope, Authorisation and secure server resource delivery; Audit when evidence is mandatory | Deny affected reads or privileged operations; public help remains independently available |
| Supplementary | Selected native profile plus Publisher's current publication and access contract; protected prerequisites for restricted articles | Native help remains available, supplementary status is unavailable |
| Wider discovery | Selected native profile plus approved Search contract and source registration | Native search and direct navigation remain available |

These modes can be used together. They are not separate services. Logging, Clock, Reporting, Content Editor and Localisation are optional. If a selected feature needs a port, it must fail safely when that port is missing.

### Replaceable parts

Keep the compiler, engine and Nuxt layer in one artefact. Give each a public entry point. The compiler reads the source files and makes a corpus in a common format. The engine reads that format through typed interfaces. It must not depend on a Nuxt database schema.

Keep file readers, content tools, search methods and the data layout private. They can change without breaking the contract. The public contract keeps stable keys, safe trees, revisions, access rules and result states. A safe tree is the checked form of text that UI can draw without raw HTML.

Give the file schema and public interfaces a version. Check and convert supported old schemas in the compiler. Reject unknown required versions with a clear error. New fields and topic types need stated defaults or a clear unsupported result. Never ignore new safety or access rules. Keep keys stable. A compatible upgrade must not need changes to the app's source code.

Use clear, bounded extension points for new providers and views. Test each on its own. Do not add a general plugin system or run code from help files. Keep provider adapters inside Help, not in the host.

Nuxt Content is a choice, not a rule. It may process files or adapt them to the corpus. It must pass the safe tree and private content checks. It must not set the engine's contract, data model or runtime needs. A different tool or a small custom tool is also valid. Nuxt i18n is a choice for app message assembly, not the Help core. Use TypeScript, the agreed toolchain and licence and supply chain checks. Do not add a second rich text renderer or require a hosted service.

## 4. Help content

### Files and keys

A source ships its help with its release. Put user help in root `help/`, developer notes in `docs/` and screen messages in `i18n/`. Never use developer notes as live help. Keep Markdown topics in `help/<locale>/`. A manifest lists the source and its contexts. The source owns all reviews and fixes.

The file declaration gives the source name, release, schema version, default language, supported languages, context list and file location. It uses the public contract. The exact file schema and export names belong to the build specification.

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

## 5. How the app builds Help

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

## 6. Content changes and host extensions

Ship native fixes in an approved source release. Use a patch release when needed. Rebuild the matching app and corpus and switch to them as a whole. Do not edit installed files or patch articles inside Help. Do not add a new native publishing process.

The host may block a source, topic or language for urgent safety or legal reasons. Use trusted server policy until a fix ships. This blocks reading and search; it does not change the text or approve another topic. Keep this policy outside the release's corpus. A rollback, backup link or stale index must not bring blocked or withdrawn help back. Clear private caches and check the provider and access again. Help cannot recall public copies already sent out or promise to erase copies beyond the host's control.

Under ADR-0016 the host may add topics, groups, labels and links for its own contexts. It may link to, filter or block native help. It must not change a source's instructions, keys, access or release claims without authority.

A source may define an extension point. It states which extra links or view changes are allowed. Check scope, order and access during composition. A host-specific guide has its own key and visible owner. A link to it from a source context needs that source's approval. Reject conflicting main links. The right to override interface messages under ADR-0011 does not include the right to rewrite a source's help.

## 7. Public contract and integration

The following are planned interfaces, not claims of shipped APIs.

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

| Additional interface | Input | Result |
|---|---|---|
| Active context | Key, parent, scope and lifecycle change | Register, update or release context; open Help or resolve the current key |
| Compiler | Declared files, reader and schema version | Checked corpus or bounded findings |
| Search projection | Trusted scope and eligible source facts | Approved index fields, revision, access and withdrawal facts |
| Error definitions | Source-owned error facts | Stable code, safe message and approved correction reference |
| Publisher document type | Help topic fields and rules | Reusable document type for the public Publisher registration contract |

A result names the source, topic, installed release, valid version, content revision, requested and actual language, match type and safe link. For a published article, include its Publisher ID and confirmed revision. Do not expose private paths, hidden facts or raw errors.

The host supplies trusted facts about the caller, tenant, site, assurance, enabled features and installed release. It supplies access decisions for protected help. Use the shared shapes in ADR-0012. A key or language sent by a browser is not proof of rights or version.

Publish a complete root CONTRACT.md at implementation. Provide one composition operation and public TypeScript entry points. The core runs without Nuxt, browser APIs or Theme Manager. The Nuxt layer uses app, server and shared folders. Meet the 50-line full composition ceiling in ADR-0012. Normal public calls count as use, not composition. The host chooses routes and may turn off the views. Help owns all reusable bindings, query code and controls. The host must not write Help adapters, maps or screens.

### Optional controls and dependency direction

UI owns generic slots and lifecycle markers. A marker carries a stable context key. It carries no content, selector, permission or user data. Use the public UI marker and slot, or the same neutral data contract in other hosts. Help installs its provider once and draws the optional control. With no provider the marker does nothing and no control appears. The source screen still works.

UI never imports Help, finds topics or calls the Help server. Sources need not import Help. A conceptual reference to optional Help presentation (such as Logging's contextual-help requirement) is not a package import. The shared UI slot supplies the binding. Help uses Rich Text and Error Normalisation in the core. Its Nuxt layer uses UI and Theme Manager. No reverse dependency, shared private store, mandatory event bus, host adapter or per-screen host wiring is allowed.

A context interface registers a key with its parent and scope, updates it and releases it at the end. It can resolve the active context and offer an open-help action. Keep this state per view, not in a shared server singleton. Headless callers pass keys directly. Any new UI primitive must be part of UI's public contract and pass acceptance before use.

## 8. Help Engine

### Active context

Sources can give keys to an app, artefact, workspace, screen, section, field, action, error or task. State the parent key. Do not infer parents from dots in a name. Each active screen registers its scope. Focus or a source-declared active section updates the state. Drop old keys on navigation, unmount, session change or feature disablement.

A Help control asks for its own key. A global Help action first uses the focused field, action or error. Then it tries the deepest active section, screen, workspace, artefact or app, in that order. If two keys are at the same level, use the last valid activation, then key order. Ignore hidden, disabled or inactive targets. Use only approved backup links. If no topic fits, open the permitted Help Centre. Do not reveal hidden context facts.

Cancel old requests on navigation or a language change. A panel that follows context updates to the new key. A panel opened on a chosen article stays there until the user changes it. Recheck its release and access. Closing Help must not reset the task.

The host may set a key shortcut for global Help. It must not take over browser, OS or assistive tool shortcuts. Always give users a labelled control as well.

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

## 9. Help System

The host chooses where Help appears, for example under /help. Help owns the screens and controls. Use UI and the effective theme from Theme Manager. No unthemed view is allowed. Follow the [Presentation Standard](../../standards/presentation-standard.md). Support narrow and wide views, light and dark modes, keyboard, touch and right-to-left text.

| Screen or control | Purpose, information and behaviour |
|---|---|
| Help Centre | Search, source/category browsing, getting started, related guides and accessible empty, loading, partial and failure states. Show only enabled and permitted content. |
| Article viewer | Title, body, contents, breadcrumbs, source release, actual language, related links and stable section links. Show fallback and supplementary source labels. Back navigation preserves the previous search or browse state. |
| Contextual panel | Open the exact or approved fallback topic beside the task. A labelled control is keyboard and touch accessible. Keep unsaved work; close restores focus. On narrow screens use an accessible dialog or full view. |
| Inline help | Short optional explanation for a field or action. Use a disclosure for interactive content; no hover-only or icon-only help. Do not hide essential instructions here. |
| Error assistance | Offer an approved troubleshooting reference beside a safe error message. Keep immediate correction instructions visible even when Help is absent. Do not interpret raw exceptions. |
| Guided assistance | User-controlled steps with prerequisites, current step, back, next, exit and full text alternative. Bind only to explicit stable source anchors. Missing or inaccessible targets stop or switch to the approved text guide. No automatic business actions, focus traps or claim of task success. Progress is transient. |
| Coverage view | Authorised read-only inspection of active sources, unresolved contexts, broken references, language and compatibility coverage and provider state. Filter and navigate to the relevant source or optional Publisher editor. No native editing or persistent mapping changes. |

The host sets workspace access and routes. Help checks protected reads. With Help off, show no live Help routes or controls. Clear protected views on sign-out, loss of rights or navigation. Use clear names, consistent placement, focus return and status announcements. Keep the same permitted functions at each supported width. Use Logging as the visual guide for the coverage view, without importing its UI.

### Shared controls

Use a short inline disclosure for a simple note. Use a non-modal popover for brief help. Use a side panel for longer text, a dialog when space is tight and a full page for longer reading. Choose the mode by the space and content. Let users open the full article or close the view.

On wide screens, allow safe docking and resizing. On small screens, use the space available. Keep the topic, scroll target and search state when modes change. Offer back and forward within the Help session. Copy a stable permitted link with no private query data. Print only permitted text in a clear layout with its actual language. Do not store panel or reading history by default.

Search supports keyboard choice, status announcements, cancellation and safe highlights. Distinguish loading, empty, partial and failed states. Return focus to the search box when the user clears it. Keep the query and filters when returning from a result.

### Guided help

A tutorial is an article. A guided task adds steps that the user controls. A walkthrough may point to a declared screen anchor or wait for a state reported by the source.

Each guide needs a stable ID, release, language, prerequisites, steps in order, optional conditions, a text version, expected source state and next or exit links. Each step has a stable ID, instruction, optional anchor and a time limit for a state check. Use only typed facts approved by the source. Do not run expressions or inspect private state.

The user can start, pause, resume, go back, go next or exit. The user moves between screens through approved routes. Help must not click, submit, fill fields or grant rights. If a state is needed, wait for the source to confirm it. If it cannot, offer the text guide or stop. Skip a step only when its approved condition is known to be false. Missing or hidden anchors must not block the task. Check access at each step.

Finishing a guide means the user went through its steps. It does not mean the business task worked. Do not trap focus. Keep progress only for the active session. Clear it on sign-out, release change or exit.

### Quality and feedback

The read-only coverage view shows missing required topics, missing or stale translations, orphan topics, broken links, unsafe assets and wrong-release files. Distinguish required faults from optional gaps. Fail the build for required faults. Show optional gaps only to permitted maintainers. Owners review facts, approve translations and fix their files.

Aim for Flesch Reading Ease of 70 or more for English prose. Record justified exceptions for specialist terms. Use suitable measures for other languages. Help reports findings, not proof of accuracy.

A host may offer a separate approved feedback tool. Pass the topic ID with the user's consent where needed. Do not add a feedback store or track reading habits.

## 10. Security, privacy and failure

Check all requests and provider replies. Limit input and work. Give safe output and safe links. Use least privilege and server-side access checks. Keep private bodies, titles, keys, counts, media and indexes out of public bundles and source maps.

Check current rights before each read. Never trust a cached grant. Separate cached results by release, scope, language and access policy. Clear them on changes to any of these or to publication. Set time and size limits. Rebuild from the real source after a fault. Never restore stale protected help. Do not store private reading history or raw search terms.

Help must not disrupt the task. A slow or failed provider gives a clear unavailable state. Cancel old work and ignore late replies. A missing topic leaves the source screen and its normal guidance intact. A search fault leaves browse and exact lookup working. A missing theme stops the GUI, not the core.

## 11. Operations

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

### Readiness

| State | Meaning |
|---|---|
| Disabled | Help is not selected. |
| Available | All selected required functions work. |
| Degraded | An optional provider or search fails. |
| Unavailable | The native corpus or a required trust check cannot be used. |

Show status for each function. Do not mark a missing required provider as healthy. Refuse protected requests when a required check fails, even if public help still works.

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

## 12. Standards and acceptance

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

Prove the core builds and runs with no Nuxt installed. Check compilation, lookup, search and protected reads. Prove the Nuxt layer apart. Check that packages supply files on their own and that the app stays within its composition budget. Check the safe trees, private files, and compatible upgrades. Obtain owner visual approval in the actual host after independent acceptance. Choose a content tool only when it passes these checks.
