# Help — Data model

**Summary:** Defines logical values, identities, ownership, validation and lifecycle. Help owns no authoritative article database.

## File and resource model

### Files and keys

A source ships its help with its release. Put user help in root `help/`, developer notes in `docs/` and screen messages in `i18n/`. Never use developer notes as live help. Keep Markdown topics in `help/<locale>/`. A manifest lists the source and its contexts. The source owns all reviews and fixes.

The file declaration gives the source name, release, schema version, default language, supported languages, context list and file location. It uses the public contract. The exact file schema and export names belong to the build specification.

Keys have a source prefix (namespace). A source states which topic goes with each context. It lists approved backup links in order. One topic can serve many contexts. Each context has at most one main topic for a given release and scope. An alias can keep an old key working, but cannot widen access. Do not reuse retired keys for a new purpose. Do not guess keys from routes or selectors.

The source owns the declaration and content; Help owns checked projections only. Use BCP 47 locale tags, stable source-scoped identifiers and declared versions. Required values are singular unless a list or optional value is stated. Reject unknown required schema versions and unknown access semantics. Limits are in [operational requirements](operational-requirements.md).

### Resource contribution

| Field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| source | namespace | 1 | Stable owner prefix; unique in selected composition |
| release | release reference | 1 | Resolved installed source version, not caller assertion |
| schemaVersion | version | 1 | Supported declaration format |
| defaultLocale | language tag | 1 | Source-approved initial language |
| locales | language tag list | 1..n | Unique; includes default |
| resourceLocation | public declared location | 1..n | Within allowed root or approved protected provider |
| accessClassification | public/protected | 1 per location | Public distribution only when explicitly approved |
| contexts | ContextDeclaration list | 0..n | Unique keys in source; required contexts cannot lack a default-language topic |

### Context declaration

| Field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| id | source-scoped key | 1 | Stable; never repurposed after retirement |
| kind | context kind | 1 | App, artefact, workspace, screen, section, field, action, error or task |
| parent | context ID | 0..1 | Explicit parent; no loops |
| meaning / feature | text / feature reference | 1 each | Source describes purpose and enabled feature |
| applicability | release and scope rule | 1 | Source-approved matching range and scope |
| access | AccessIntent | 1 | Applies to mappings as well as content |
| primaryTopic | topic ID | 0..1 per scope/release | No ambiguity; absent only with justified optional or not-needed context |
| fallbackTopics / aliases | ordered topic IDs / stable keys | 0..n | Bounded fallback, no loops or broader access |
| required / reason | boolean / text | 1 / conditional | Reason needed for not-needed context |

### Topic variant

A topic ID is common to its translations. Each variant is uniquely identified by source, topic ID, language, release applicability and revision; reject conflicting applicable variants.

| Field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| topicId / source | stable key / namespace | 1 each | Source-owned identity |
| locale | language tag | 1 | Actual content language |
| title / summary | text | 1 each | Safe, localised, access-controlled |
| type | topic kind | 1 | One of the types in functional design |
| body | approved Markdown; derived safe tree | 1 | Rich Text profile, bounded; never executable |
| revision / applicableReleases | opaque revision / range | 1 each | Source provenance and compatibility |
| reviewedSourceRevision | revision | required for translation | Must match reviewed source or explicit reconfirmation |
| access | AccessIntent | 1 | Source-approved audience/risk/area/scope |
| categoryIds / sectionAnchors | stable key lists | 0..n | Valid links and unique anchors in topic |
| relatedTopicIds / keywords / synonyms | lists | 0..n | Approved terms and links; bounds apply |
| assetRefs | asset ID list | 0..n | Valid approved assets, compatible and permitted |
| publicationRef | Publisher ID and confirmed revision | 0..1 | Required for supplementary articles only |

### Access intent, categories and assets

| Model / field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| AccessIntent.audience / risk / area | declared audience, risk, permitted area | 1 each | Source authority; explicitly approved low-risk public or protected |
| AccessIntent.permission / resourceScope / assurance | IAM permission, scope and applicable requirements | conditional | Required for protected; current IAM decides, no inferred grant |
| Category.id / parent / order / labels | stable key, optional parent, order, locale labels | 1 / 0..1 / 1 / 1..n | Source-owned ordered tree, no loops; permitted topics only in view |
| Asset.id / location / mediaType / size | stable key, safe reference, media type, byte count | 1 each | Source owns content and rights; no path escape; validated limits |
| Asset.access / locale | AccessIntent / locale or neutral | 1 each | Cannot widen parent topic or guide access |
| Asset.alt / decorative / caption / transcript | text or flag | as applicable | Accessible alternative; approved language and revision |
| Asset.revision | revision | 1 | Checked against source; stale assets and translations rejected or omitted safely |

### Guided assistance

| Field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| guideId / source / locale / release / revision | stable ID, namespace, locale, release, revision | 1 each | Source-approved guide, compatible with current release |
| prerequisites / textAlternative | safe text / topic or safe tree | 1 each | Full accessible fallback |
| steps | ordered GuideStep list | 1..n | Stable unique step IDs, source-declared order |
| step.id / instruction | stable key / safe text | 1 each | Source-owned instruction |
| step.anchor / condition / expectedState | declared anchor / typed condition / source fact | 0..1 each | No arbitrary code; use approved source facts only |
| step.waitLimit / links | finite duration / approved references | conditional / 0..n | Bound any wait; next or exit links |
| step.access | AccessIntent | 1 | Current access in addition to guide access |
| progress | local state and step ID | 0..1 per active guide/view | Transient; never a business outcome |

### Derived corpus and views

| Model / field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| Corpus.release / generation / schema | release set, opaque generation, format version | 1 each | Help-derived matching build, atomically activated |
| Corpus.topics / mappings / categories / index | checked projections | 0..n | Rebuild from source, maintain provenance, separate public and protected |
| ContextRegistration | key, parent, view scope, active state, activation order | 1 each except parent | Transient per view; release on unmount or scope change |
| HelpSession | current topic, mode, scroll target, query, filters, history and guide progress | optional per view | Transient, bounded; clear on access loss, sign-out or exit as applicable |
| CacheEntry | derived result, generation, scope, locale, access policy, expiry | 1 each | Bounded; never an access grant; invalidate on relevant source/policy change |
| CoverageFinding | source, release, locale, context or topic, issue kind, required/optional, safe reason | applicable fields | Derived, scoped; not factual certification |
| ReadinessObservation | function/provider, state, qualified observation time if available, safe reason | 1 each except time | Derived; no fabricated time or provider readiness |
| SearchProjection | source/topic/revision, release, locale, allowed fields, scope and withdrawal state | 1 each | Derived approved projection independent of Search query readiness, not source authority or an independently owned Help index |
| Suppression | source/topic/variant target, policy revision and active restriction | 1 each | Trusted host policy, external to release corpus; no Help-owned editorial record |

### Public request and result models

The [public interfaces](public-interfaces.md) define operations. Requests are transient values, not owned records. The host binds trusted caller facts independently of requested filters. Supply the required identity or search text for the chosen operation. Filters and language are optional unless the operation requires them. Page size defaults to the documented limit; the cursor is absent for the first page. Scope and area inputs are requested hints, not trusted authority.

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

| Result type | Contents and certainty |
|---|---|
| ContextResult | Match state (exact, fallback, not documented, unsupported version, withdrawn, unavailable or safe absence), permitted TopicView when available; detailed reasons only if allowed |
| TopicSummary | Permitted topic ID, source, title, summary, compatible release, revision, actual language and safe link |
| CategoryView | Permitted stable category ID, label, parent/path, order and safe navigation |
| SearchPage | Page of ranked permitted summaries with safe snippets, match class, actual language, source and completeness |
| CoveragePage | Page of permitted findings and scoped counts; required/optional distinction and coverage |
| StatusView | Per-function readiness and qualified provider observations, active release and permitted scope |
| CompositionInput | Selected inventory, verified provider bindings, effective settings, trusted host context resolver and optional presentation placement |
| ResourceInventory | Selected versioned resource contributions, reader and schema/version facts |
| Error catalogue | Source, schema and mapping revision; definitions in [error catalogue](error-catalogue.md) |

A topic result names source, topic ID, installed release, valid version, content revision, requested and actual language, match type and safe navigation reference. Published articles include Publisher ID and confirmed revision. No hidden metadata or raw private paths.

### Relationships and integrity

| Relationship | Target model / owner | Cardinality | Integrity and lifecycle rule |
|---|---|---|---|
| contribution → contexts and variants | Source | 1 → 0..n | Same namespace; selected release and checked schema |
| context → primary and fallback topic | Topic variant / source | 0..1 primary; 0..n fallback | Compatible release/scope, current access, no loops |
| topic → language variants | Source | 1 → 1..n | Same stable ID; revision-bound translation |
| topic → categories, related topics, assets | Source or approved other source | 0..n | Required links resolve, optional absent links omitted; no access widening |
| guide → steps and text alternative | Source | 1 → 1..n steps; 1 fallback | Stable ordered IDs and approved state/anchor facts |
| corpus → source records | Source / Publisher | 1 → 0..n | Derived only; current source facts and suppression prevail |
| caller scope → result | IAM / host | 1 per invocation | Server authority, no retained cross-caller grant |
| cache / session → corpus | Help | 0..n → 1 active generation | Invalidate on generation, scope, locale or policy change |

### Storage and lifecycle

There are no Help-owned durable business records, migrations, database transactions, outbox or independent content backups. Build artefacts are reproducible and replaced atomically with the matching app release. Protected derived files stay in the server boundary. Keep caches and sessions bounded and discard them on invalidation or shutdown; no persistent reading trail. Source owners correct or withdraw articles. Source rights, holds and erasure remain with those owners; Help invalidates affected derived copies and does not promise to recall public copies. If implementation creates or causes storage, inventory it in the owning repository's STORAGE-REGISTER.md under the Privacy Standard. Never turn a cache into a source of truth. See [security](security.md), [functional design](functional-design.md) and [operational requirements](operational-requirements.md).
