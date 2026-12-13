# Search — Service Record

**Artefact classification:** Technical service (CLS-09, approved 24 November 2026). **Prior governing/review classification:** Platform capability candidate in the governing catalogue; **Platform responsibility owner-approved conceptually** (SEARCH-01–07, 23 November 2026).  
**Authority:** SEARCH-01–07 and [ADR-0022](../../decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md). Apply the [Information architecture](../../architecture/information.md#shared-discovery-and-derived-retrieval), [Persistence](../../architecture/persistence.md), Security, Composition and other applicable governing standards. This specification defines intended behaviour, not an implemented public contract or evidence of acceptance. The complete current G1 design assessment remains required under the Artefact Definition.

## Purpose, authority and lifecycle

Search provides **permission-safe reusable full-text, multilingual and cross-domain discovery** through versioned, replaceable, derived indexes. It owns source registrations, approved projection mappings and validation, ingestion/indexing/reconciliation/checkpoints, lexical relevance/ranking, bounded query/filter/facet/suggestion services, optional semantic and hybrid enrichment and retrieval, locally applied suppression, index generation/recovery, application receipts, operational status and its own committed outbox. It owns its derived datastore and indexes.

**It does not own** original publications, posts, products, venue listings, prices, inventory, bookings, rights, permissions, Metadata's vocabularies or inferred truth, Moderation decisions, source transactional outboxes, provider secrets, Logging's diagnostics, Audit's accountable evidence, Reporting's analysis or SEO's public metadata. Results are **candidates**, not permission grants or guarantees of current source detail, price, availability or business action. Domain owners retain authoritative queries, current details, actions and domain-specific operational filtering. Specialist diagnostic, evidence and other operational owners retain their own query semantics; private contents are never automatically included in general discovery.

**Native operation:** validate explicitly selected registration, schema, field allowlist, source authority, access and lifecycle; load bounded consistent snapshots with checkpoints and reconcile release resources against selected package generations. Changes during snapshot ingestion must not be lost. For mutable sources consume committed change notices through approved transport or replay interfaces; retrieve the latest authorised projection where necessary. Do not transmit protected record bodies in events contrary to Security Standard §16.5. Apply revisioned, idempotent updates and tombstones or reject/quarantine them; persist checkpoints consistently with applied state. Distinguish queued, applied, rejected and uncertain outcomes, reconcile gaps and prioritise withdrawal, correction and erasure. Build replacement generations from authoritative projections, validate access, coverage and compatibility, activate atomically for the applicable release/scope and retire old generations. Restore or rollback cannot revive prohibited information. Source-native reads remain usable during Search outages.

Search-owned derived persistence is the default for efficient cross-domain retrieval, relevance and pagination. Apply one index lifecycle to common discovery; the physical number of tables, partitions, collections and indexes remains an implementation decision. Domain-scoped authoritative queries remain separate. Do not synchronously fan out over all sources for every global query. Justified scoped live reads or provider alternatives must preserve security, ranking semantics, freshness and bounded cost.

Local search requires neither Federation, a Hub, external providers, AI nor a GUI. Required persistent resources and selected source contracts remain mandatory for the operating mode. **Optional Federation** supplies verified permitted envelopes and peer withdrawal evidence; Search controls local admission and indexing. A Hub is host composition, not a required central authority. Remote metadata is untrusted and may be stale. Semantic/vector/AI enrichment is optional, purpose-limited and must never expand access or turn relevance into source fact.

## Contract-governed eligible sources

Search indexes only **explicitly authorised fields and records through the actual record owner's published root `CONTRACT.md`**, or through an approved adapter to that documented public interface. Register explicitly selected sources with source-owner approval and host policy. A source may supply an approved published SQL read interface under [Persistence](../../architecture/persistence.md#published-database-read-interfaces), a typed service, HTTP contract or resource contribution. Prefer efficient bounded bulk exchange; do not require per-record network calls, SQL for every source or one datastore. The source contract and host policy determine permissible visibility and reuse, not the name of a capability, a visible webpage or an accessible feed.

Source registration checks the owner, root-contract reference/version, approved schema and the following logical projection. Search owns the exact versioned public schema and registration contract; source owners define approved fields and semantics. Apply the canonical public contract requirements of the Information architecture.

| Element | Meaning |
|---|---|
| Source, collection, resource type and stable ID | Unique owner-scoped canonical identity; distinguish locale and section variants |
| Source revision, release applicability and provenance | Source-supported ordering/comparison, source version and canonical reference |
| Title, summary and searchable text | Approved discovery fields only; the original remains authoritative |
| Locale | Actual BCP 47 language of each variant |
| Typed attributes | Registered domain filtering/sorting/faceting fields with declared types, bounds and disclosure rules |
| Access and isolation | Actual installation or tenant/group scope, site/venue where applicable, item/field policy, assurance and audience; no invented scope or index-derived grant |
| Eligibility, expiry and withdrawal | Current publication/moderation/suppression state; revisioned removal and erasure instructions |
| Rights and retention | Applicable reuse, purpose, licence, jurisdiction/region and lifecycle constraints |

Missing approved read/change/disclosure surfaces mean **no indexing** until the source owner establishes them. Exclude affected protected scopes if their current permission semantics cannot be enforced within candidate retrieval. No unknown permission, ambiguous identity, unsupported schema, private table imports or unauthorised crawling.

| Example | Eligible public information and owner | Verified state |
|---|---|---|
| **Publisher** articles, pages and news | Published site/type/locale/path, current revision, permitted summary, feeds and withdrawal events | [Publisher root `CONTRACT.md`](../../../RESOURCES.md#publisher--contractmd) offers published document/list/feed/sitemap/address reads and committed outbox; a dedicated Search adapter is **not** verified |
| **Shop, Product, Marketplace** | Shop storefront context; Product owns canonical definitions; Marketplace approved public seller/venue listings and withdrawal; Pricing and Inventory/Booking own price/availability | Shop/Marketplace conceptual records reviewed; root runtime contracts not verified. Shop is composition, not a second product/listing master |
| **Forums, comments, public news feeds** | Owner-approved, moderated public posts/comments or permitted RSS/Atom, canonical attribution, revisions and removals | Owning forum/comment root contract unverified. External feeds require authorised Integrations/Federation/host adapter, terms and reuse rights; public visibility alone grants none |
| **Help, Booking, Recruitment, Billing and others** | Only source-owned, authorised, minimised discovery projections, with current owner detail/action rechecks | Each source's actual public contract and policy control admission |

## Idealised inbound public contract

The identifiers are **conceptual surfaces, not implemented export names**. Use trusted server-resolved caller, tenant, resource owner, assurance, policy revision, source version/time, opaque correlation and idempotency where applicable; user input never establishes permission.

| ID | Input and cooperating owner | Required meaning |
|---|---|---|
| **SRC-01** | **Register source** — authorised host/source | Contract version, schema, allowlisted fields, effective visibility, licensing, retention, reconciliation and withdrawal paths; reject unsafe/incomplete registrations |
| **SRC-02** | **Source snapshot, change and retraction** — Publisher, Marketplace, Product, other owner | Stable source ID, tenant/owner scope, source-issued revision, published state, permissible data/locale, provenance and committed correction/withdrawal; authenticate, minimise, deduplicate and apply revision order |
| **SRC-03** | **Current access/disclosure** — Identity/Authentication/Authorisation, source | Trusted actor/group and item/field permission. Unknown or outdated protected access fails closed |
| **SRC-04** | **Query** — authorised user/host/domain | Bounded terms, permitted sources, locale, filters, sort, safe fields and scope-bound cursor; validate DSL/cost/rates |
| **SRC-05** | **Correct, suppress, erase or reconcile** — source, Privacy, Moderation, authorised operators | Versioned resource, scope, accountable instruction/effective time; validate authority, prioritise retractions and distinguish local from source deletion |
| **SRC-06** | **Federated descriptor** — optional Federation | Verified origin, collection, peer/rights, revision, expiry and withdrawal; reject private/untrusted/incompatible records |
| **SRC-07** | **Enrichment** — optional Metadata, Localisation, Location | Approved terms, language, geo and provenance-qualified taxonomy/ontology relationships; no inferred permission |
| **SRC-08** | **Effective policy and maintenance** — Configuration/Clock/host/operator | Source allowlist, relevance, quotas, retention, provider settings, pause, rebuild, reconcile and retire; cannot weaken security floors |

## Idealised outbound public contract

| ID | Output and consumer | Meaning / limit |
|---|---|---|
| **SRCH-01** | **Search response** — host/user/domains | Ranked authorised candidate IDs and canonical owner links, safe titles/excerpts/highlights, pagination, source revision/provenance, qualified freshness/completeness; never definitive business truth |
| **SRCH-02** | **Contextual discovery** — Shop, Marketplace, Publisher, Help, domains | Related items, safe suggestions, possible duplicates and exact reference lookup; owner rechecks current detail/action permission |
| **SRCH-03** | **Facets/counts** — authorised UI | Values derived **inside** caller's permission scope, with suppression where small-group/existence inference is possible; not business reporting |
| **SRCH-04** | **Index application receipt** — source, Federation, Privacy, Moderation | Accepted/queued, applied, rejected or uncertain; checkpoint, source revision and generation; never proof of origin or remote erasure |
| **SRCH-05** | **Index and source health** — authorised operator/Observability/Reporting | Coverage, index age, gap/rebuild status, failures, provider degradation and cost where relevant; not source authority |
| **SRCH-06** | **Search-owned committed events** — approved bus consumers | Registration, index generation, local suppression and configuration state changes; own durable outbox when needed, not reissued domain events |
| **SRCH-07** | **Restricted index export** — privileged operator | Index definitions, mappings, checkpoints and permitted derived snapshots; scope, source rights and data minimisation enforced |

**Interaction semantics:** all commands require current authority and return explicit accepted/applied/refused/unknown outcomes; every result cursor binds to scope, filters and generation; events are at-least-once and require deduplication/replay reconciliation. Source reads and actions must re-authorise at the source. No distributed exactly-once or instantaneous remote erasure guarantee.

## Cross-capability inputs and outputs

| Cooperating owner | Information supplied to Search | Search returns / ownership boundary |
|---|---|---|
| IAM (Identity, Authentication, Authorisation) | Trusted caller/tenant/group, assurance and permission decisions | Authorised discovery only; IAM owns access grants |
| Publisher and domain owners | Owner-approved published versioned projections, correction, retraction and current owner reads | Candidates, freshness, index application; domain remains final truth |
| Metadata, Localisation, Location | Optional terms/synonyms, locale, qualified ontology and geo metadata | Permission-safe matching and facets; no new canonical metadata |
| Federation | Verified public peer descriptors and withdrawal | Local index status; Federation retains peer trust and transport |
| Moderation, Content Security, Privacy, Legal Compliance | Safety/restriction, erasure and applicable rights/retention rules | Local suppression and application receipts; no adjudication or statutory guarantee |
| Configuration, Clock | Settings precedence, provider/source policy and canonical instants | Qualified indexed-at, expiry and active settings; no security override |
| Message Queue, Scheduler, Workflow, Temporal Gateway | Host-composed event transport and optional recovery/scheduling services | Search-owned handlers and checkpoints; no imported source outboxes |
| Caching, SEO, UI/Theme Manager, Help | Scoped cache and optional host presentation; SEO's public metadata | Safe candidate links and invalidation; not a second SEO/presentation owner |

All relationships use declared public contracts or independently available data contributions, not mandatory cross-package imports. Consumers requiring reusable free-text discovery declare Search's query contract for the selected mode; contextual lookup, exact reference resolution and native browsing need not require it. Do not duplicate search functionality to achieve artificial independence. Register and ingest approved contributions independently of source operations that consume the Search query contract, including Help under its [composition specification](../../presentation/help/presentation-record.md#design-composition-dependency-direction-and-cycle-prevention) and the [general contribution boundary](../../architecture/application-composition.md#declarative-contributions-and-activation). Source registration by declaration alone creates no mandatory dependency on a particular source provider. Actual required provider behaviour counts as a dependency; validate bootstrap, calls and event feedback under ADR-0016, the Composition Standard and [Discovery](../../architecture/artefact-discovery.md#fac-10--conceptual-dependency-evidence-and-validation). Resolve actual cycles at the public boundary. Keep ADR-0012's applicable one-operation/50-line composition budget.

### Errors, Logging, Audit and Reporting

| Partner | Search supplies | Partner supplies | Boundary |
|---|---|---|---|
| [Error Normalisation](../../libraries/error-normalisation/stateless-library-record.md#conceptual-public-contract-inputs-and-outputs) | Search-owned versioned error definitions, known/uncertain query/index outcome, mapping and safe disclosure/correlation | Pure normalised code/category/message key, restricted projections and **advisory** retry qualifier | Library owns no state, retries, logs, audit records or source outcome |
| [Logging](../logging/services-record.md) | Sanitised structured query, ingestion, provider/rebuild diagnostics and opaque correlation | Accepted/rejected/unknown diagnostic receipt, scoped lookup and sink health | No raw private queries, records, snippets, credentials; log receipt not index completion |
| [Audit](../../capabilities/audit/capability-record.md) | Risk-selected attributable security/privileged source changes, export, suppression and access decisions with actual outcome | Evidence intake/integrity status and authorised review | Routine queries not automatically audited; critical required evidence uses fail-closed or approved recovery |
| [Reporting](../../capabilities/reporting/capability-record.md) | Permitted aggregated Search-owned source coverage, lag, throughput, failure/latency, cut-off and completeness | Authorised reports, execution/export status, KPIs, provenance and gaps | Hits are not orders, bookings or verified publications; no private query history by default |

A timeout may mean the index outcome is **unknown**. Error Normalisation makes that safe to explain; Logging gets separate technical evidence; Audit receives risk-selected accountable facts; Reporting receives qualified aggregates. None changes Search's actual state or proves another system's success. Logging/Reporting outages normally do not block Search; mandatory Audit protections remain risk-enforced. The normaliser is an approved conceptual **stateless library**, not a verified runtime package.

## Security, privacy and recovery

- **Inside-query enforcement:** apply [Security Standard §16.3](../../standards/security-standard.md#163-authorisation-and-isolation) to lexical/vector/geospatial candidate selection, ranking, suggestions, counts, facets, highlights, pagination and exports. Resolve trusted caller, area, purpose, tenant/group, assurance and current Authorisation decisions; enforce source eligibility and current revocation independently of asynchronous index updates. Apply the standard's pre-selection, inference, approximate recall, isolated-index/exact-subset, current access and fail-closed requirements. Recheck before disclosure; bind cursors to query, scope, generation, language and policy. Return provenance, qualified freshness and completeness, distinguishing valid empty, stale, partial and unavailable.
- Protect query parsing, stored and remote text, highlighting, embeddings and feeds against injection/prompt manipulation; bound cost, rate, sizes and traversal. Scope cache entries and invalidate on revocation. Owner-authoritative detail/action always rechecks access.
- Apply source corrections, erasure, withdrawal, expiry and Moderation restrictions to serving **and rebuilding generations** and optional vector/cache copies under documented bounds. Preserve tombstones across replay and switch generation only after security/completeness checks. Third-party and backup erasure have their own documented evidence/bounds; legal holds do not authorise disclosure.
- Inventory every index, vector/provider store, cache and backup in `STORAGE-REGISTER.md`: owner, tenant, fields, classification, purpose, region, retention, erasure and recovery. Minimise stored projections; disable private query-history, profiling and personal analytics by default absent approved lawful basis/policy.
- Apply OWASP ASVS 5 Level 2 (risk-based L3), governing isolation, WCAG 2.2 AA and applicable privacy/UK GDPR/sector obligations through responsible owners. Do not claim certification or compliance without assessment.
- Provider-neutral engine and rollback; health covers source gaps, checkpoints, index generations, lag and qualified unavailable/stale status. Missing source data must not appear as a definitive zero-results answer. Host manages credentials and infrastructure.

## Multilingual and semantic search

Support Unicode, BCP 47, locale-aware normalisation, segmentation and appropriate linguistic analysis. Retain original content; use compatible processing at indexing and query time, configure accent handling by language, preserve meaningful distinctions and use appropriate locale-aware sorting. Full ICU and Node.js `Intl.Segmenter` are the initial segmentation foundation, not proof of linguistic completeness. Assess representative scripts including CJK, Arabic, Indic and Thai; adopt justified permissive specialist analysers if needed.

Support lexical relevance (BM25), fuzzy matching, structured filters and facets. Support optional semantic and hybrid retrieval, including multilingual embeddings and cross-language discovery for approved use cases. Separate embedding model/version, dimension, preprocessing, provenance and access boundaries; rebuild on incompatible changes. Embedding creation is not supplied by pgvector. Evaluate model and execution-provider licences, locality, privacy, security, quality, resource cost and recovery before adoption; no external transfer by default and no model is mandated. Semantic similarity neither grants access nor establishes factual authority.

## Optional GUI and test-host presentation

**Headless is the default**. The host may expose a Search dashboard, embedded search bar or restricted operator screens. The representative [application test template](../../../RESOURCES.md#application-test-template) documents homepage `/`, test/admin entry `/admin`, collapsible sidebar/mobile overlay and Theme Manager at `/theme-manager`. A **derived** test app can add sidebar **Search** → illustrative `/search`; route, menu and security remain host-owned. The template's unauthenticated Theme Manager **test mode cannot be used as production authorisation**.

| Optional screen | Purpose and consuming public interfaces |
|---|---|
| **Search dashboard/results** | Public/authenticated query, allowed source filters, snippets and links, source/freshness and qualified result status: SRC-04 → SRCH-01/02/03 |
| **Contextual search** | Shop, Marketplace, Publisher, forums, Help, Booking: host passes trusted scope and reopens owner detail via its public contract |
| **Sources and index overview** | Restricted index registration, revision, coverage, lag, failure and generation from SRCH-05 |
| **Source administration** | Restricted source approval, fields, visibility, licensing, enable/pause/retire: SRC-01/08 → SRCH-04/05 |
| **Index operations/recovery** | Restricted reconcile/rebuild, generation activation and clear queued-versus-applied feedback: SRC-05/08 → SRCH-04/05 |
| **Suppression/withdrawal status** | Restricted scoped removal receipts, pending/unknown status and links to owner-held cases: SRC-05 → SRCH-04/05 |

Menus never confer authority: production management requires server-side IAM, tenant/resource scope, role and risk-appropriate assurance even on direct URL/API access. Use Theme Manager tokens, WCAG 2.2 AA, keyboard/focus and screen-reader status support, responsive mobile navigation, BCP 47/CLDR/RTL, safe query URLs, and distinct loading/empty/partial/stale/unavailable/unauthorised states. No screen is required for a headless host.

## Approved standards and permissive open-source foundations

**Required governing baseline:** accepted ADRs, OWASP ASVS 5 L2 (risk-based L3), W3C WCAG 2.2 AA, BCP 47 and in-query security; applicable UK GDPR/data-protection and jurisdiction-specific law. Standards guide engineering, not automatic legal compliance or purchased certifications.

**Approved design references:** ISO/IEC 25010:2023 (quality/performance), ISO/IEC 27001:2022 and 27002:2022 with NIST SP 800-53 (security), ISO/IEC 27701:2025 and UK ICO (privacy), W3C SKOS and ISO 25964 (Metadata-owned vocabularies), W3C PROV-O (origin/lineage), Unicode UAX #29 / UTS #10 (multilingual word boundaries/collation), ISO 9241-210:2019 (usability) and HTTP RFC 9110/9111 (transport/cache). **Conditional only:** RFC 9309 robots controls for authorised crawling (**not** reuse permission), RFC 4287/5005 Atom/news feeds, W3C DCAT 3 for catalogue exchange, W3C SPARQL or NISO SRU/CQL for specialist interoperability and ISO/IEC 42001:2023 for deployed AI governance. None forces a search backend or new capability.

**Owner's strict technology rule:** select active, mature, fully publicly sourced flagship functionality under commercially permissive PostgreSQL, Apache-2.0, MIT or BSD licences, including required plugins/dependencies. Avoid deliberately limited or delayed open-core editions.

| Role | Recommended technology | Boundary |
|---|---|---|
| **Standard provision** | ICU-capable PostgreSQL native full-text search, pg_textsearch (BM25), pg_trgm, unaccent, pgvector and full-ICU Node.js under ADR-0022 and [Persistence](../../architecture/../infrastructure/infrastructure/infrastructure-record.md#standard-search-facilities) | Operationally qualify compatible versions; create indexes and use embeddings only when justified and authorised; benchmark relevance, security and workload isolation |
| **Conditional specialist engine** | [Apache OpenSearch](../../../RESOURCES.md#opensearch) or [Apache Solr](../../../RESOURCES.md#apache-solr), Apache-2.0 | Only when measured scale, language or retrieval needs warrant an extra service; verify plugins and in-query filters |
| **Optional custom-library engine** | [Apache Lucene](../../../RESOURCES.md#apache-lucene), Apache-2.0; [Tantivy](../../../RESOURCES.md#tantivy), MIT | Dedicated Java/Rust integration only with proven need |
| **Local public subset / NLP only** | [MiniSearch](../../../RESOURCES.md#minisearch), MIT; [FlexSearch](../../../RESOURCES.md#flexsearch), Apache-2.0; [winkNLP](../../../RESOURCES.md#winknlp), MIT | Browser search cannot enforce protected server permissions |

**Excluded without separate architectural approval:** `pg_search`, PGroonga and other specialist engines outside the approved infrastructure provision under ADR-0022. The permissive-licence policy excludes non-permissive distributions and dependencies; retain licence, source completeness, security, exact-version and compatibility assessment before provider adoption. Prefer the shared installation database with Search-owned schemas, scoped connections and workload isolation. Scale workers or separate the backend only where measured demand justifies it. The listed alternatives are conditional candidates, not approved provisioning or verified provider acceptance.

## Conceptual acceptance scenarios (not executed)

1. Published Publisher revision indexes and links with provenance; revision/withdrawal erases protected visibility in live and rebuilt generations.
2. Cross-tenant/group access, revoked membership and private fields do not leak through hits, vector top-N, excerpts, facets, counts, suggestions, timing or caches.
3. Out-of-order/duplicated committed changes are idempotent and missing revisions reconcile without resurrecting retracted records.
4. Shop/Marketplace result remains a candidate: Product/Pricing/Inventory/Booking/Order owners check current details/actions; moderated forum/feed and source licence restrictions apply.
5. Provider outage or stale source yields honest incomplete status, not fabricated zero matches, and source-native fallback.
6. Invalid/untrusted remote descriptors, unsafe source registration and unauthorised index commands/export are refused and risk-selected events audited.
7. Error Normalisation returns safe outcomes, Logging gets only minimised diagnostics, Audit gets attributable evidence and Reporting gets versioned scoped aggregates with uncertainty.
8. User and operator GUI: authorised sidebar route, safe direct URL, accessible keyboard/mobile/themed/i18n results, scoped operator controls and explicit accepted-versus-applied progress.
9. Headless native service works with Federation, AI, specialist engines and Reporting absent; host wiring respects ADR-0012; source owner contracts remain independent.
10. Define measurable coverage, freshness, latency, throughput, relevance, multilingual quality, revocation, erasure, index rebuild, workload isolation and recovery targets; demonstrate with real representative datasets and IAM including restricted fields and negative cases. Verify normal and failed snapshots, concurrent changes, mixed releases, restore and approved semantic modes, including approximate recall separately from access leakage. Integrated acceptance demonstrates release-bound and dynamic source contributions while preserving specialist diagnostic and accountable evidence query boundaries. Verify actual provider compatibility, retention and rollback under applicable governing standards.

## Decisions and delivery status

**Owner-approved conceptual decisions (23 November 2026):**
- **SEARCH-01:** independent Platform indexing/retrieval responsibility, not a domain master, Hub or stateless library.
- **SEARCH-02:** Standard search infrastructure under ADR-0022, replaceable provider interface within the accepted compatibility boundary, evidence-led specialist engines subject to separate approval.
- **SEARCH-03:** source-contract-governed versioned minimal projections, committed owner changes, replay, reconciliation and candidate-only results.
- **SEARCH-04:** permission inside query/top-N/facets, safe caches, protected revocation and suppression, fail-closed uncertainty.
- **SEARCH-05:** optional Federation, vector and AI; local search independent.
- **SEARCH-06:** headless core with six optional, authorised user/context/admin screens following derived test-host sidebar conventions.
- **SEARCH-07:** public acyclic ports and separate domain, IAM, Metadata, Privacy, Moderation, Error Normalisation, Logging, Audit and Reporting authority.

**Further approved:** public `CONTRACT.md` governs source scope (Shop, Marketplace, published content, forums, news feeds); international/specialist design standards; strict complete, active, commercially permissive OSS selection; normalisation/diagnostic/evidence/analytics contracts and GUI presentation.

**Unresolved design matters:** concrete supported contract and schema versions, source/provider bindings and acyclic modes, selected specialist analysers and optional embedding models, and justified quantitative operating targets require the complete human-directed conceptual review and subsequent contract/implementation acceptance. This specification retains the approved functional requirements; it does not establish a completed current 38-criterion G1 review.

## SEO versus application Search — 23 November 2026 (draft PR #133)

**Proposed reciprocal boundary, not a published integration.** [SEO conceptual specification](../seo/services-record.md). Search owns internal discovery indexes, ranking, permitted snippets/facets and tenant-scoped authorised results; SEO's recommended initial scope owns external crawler-facing head, sitemap and robots projections from verified public source facts, **not** a custom redirect handler; Publisher retains its document redirects and SEO-05 is owner-approved (23 November 2026): no SEO custom redirect authoring/serving in its initial release. SEO can expose revisioned public search-presentation hints and change notifications but cannot confer access or guarantee search-engine indexing. Search may use public-safe metadata where suitable, yet must independently validate source-owner permissions and freshness; neither capability should require the other's package or adopt a second source master. External search-engine operator guidelines are conditional guidance, not authority for Search to override resource-owner permission, source freshness or the IETF/HTML public interoperability rules.
