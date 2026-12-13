# Rich Text

Rich Text provides one restricted Markdown format for consistently validating formatted fields and producing safe, portable content trees.

## 1. Purpose and ownership

Rich Text is a framework-independent stateless library under [ADR-0011](../../decisions/ADR-0011-content-rich-text-help-and-internationalisation.md). It owns format rules, profiles, normalisation, source validation, schema discovery, reference extraction, tree conversion and tree validation. Plain names, titles, labels and settings remain ordinary bounded strings.

Source owners, including Publisher, Profile and Configuration where they adopt formatted fields, own field declarations, content, access, revisions, storage, publication, disclosure and evidence. Content Editor owns editing; UI owns semantic browser, server and non-page rendering; Export owns document conversion. Page Builder supplies field context and preserves accessibility under PB-01–16 and STD-PB-01–07 in its [design](../../presentation/page-builder/presentation-record.md). Document and asset owners control reference resolution. Content Security and Moderation own additional safety assessments and decisions. Rich Text never renders HTML, grants access, retrieves resources or certifies content or destinations.

Apply ADR-0008, ADR-0011, ADR-0012, ADR-0016, ADR-0019 and ADR-0022, the [Engineering](../../standards/engineering-standard.md), [TypeScript Package](../../standards/typescript-package-standard.md), [Security](../../standards/security-standard.md) and [Privacy](../../standards/privacy-standard.md) standards and [Information architecture](../../architecture/information.md#canonical-public-contracts). Public rules and definitions are authoritative within this boundary.

## 2. Functional design and lifecycle

### Format and profiles

Use CommonMark with GFM tables and double-tilde strikethrough only. Text is always allowed. Each formatted field declares exactly one profile and a maximum source length.

| Profile | Permitted constructs |
|---|---|
| inline | At most one paragraph; emphasis, strong, ordinary links and line breaks. |
| block | Inline constructs, paragraphs, headings, lists and block quotes. |
| document | Block constructs, strikethrough, inline/block code, tables, horizontal rules, document links and asset images. |

Empty source is valid in all profiles and produces an empty tree; field requiredness belongs to its owner. Normalise to Unicode NFC and LF (CRLF and CR become LF). Do not trim, translate or change ordinary content. Reject control characters other than tab and LF, private-use code points and unpaired surrogates in normalised source and derived values, including decoded Markdown escapes/entities. Preserve valid Unicode scalar values. HTML is literal text; unsupported extensions are ordinary text, never executable constructs. Reference definitions follow CommonMark, with first definition winning and unused definitions producing no nodes or resource references.

| Destination | Rule |
|---|---|
| Ordinary link | Absolute HTTPS with a non-empty host and no user information; mailto with one non-empty address containing a single @ and non-empty local/domain parts, no raw whitespace, angle brackets or quotes; site-relative path beginning with exactly one slash, never a backslash or authority; existing asset link form below. |
| Document link | doc: followed by canonical lowercase UUIDv7, including RFC variant bits; document profile only. |
| Asset reference | asset: followed by 1–200 ASCII alphanumeric characters, dots, underscores or hyphens, beginning alphanumeric. Images require this target and non-blank alt text; document profile only. Ordinary asset links remain supported in all profiles. |

Check destinations as actually interpreted by the receiving context. Reject controls, whitespace, backslashes, malformed percent escapes, disguised schemes or authorities, and encodings which become forbidden controls or an authority under the consumer's URL interpretation. Never decode or reinterpret a destination into a new active scheme. No HTTP, protocol-relative, data, executable or unknown schemes. Return false for unsupported ordinary destinations. Asset and document references are opaque identifiers, never native navigation URLs: resolve through the authorised owner, or present inert content. Do not make requests, perform reputation checks or infer reference existence. Unsafe ordinary destinations become their label, not a save error solely for their scheme. A malformed doc: destination is inert; a syntactically valid doc: construct outside its profile is a validation problem. Invalid images cannot pass document-profile validation.

### Processing

**Save check.** A direct check requires an already normalised source; reject non-normalised source (CR remains an unsafe-character problem). The reusable field validator first normalises, then checks. Determine profile violations from source syntax before tolerant tree conversion, including nested constructs and image/reference forms. For inline, refuse multiple paragraph/block occurrences. Raw HTML is text rather than a prohibited formatting construct. Check all supported syntax, image constraints, characters, reference and tree limits. Return unique problems and outside constructs in published order; collect unique valid profile-permitted doc/asset identifiers in first source occurrence order (assetIds includes ordinary asset links as well as valid images). Exclude unreferenced definitions and disallowed constructs. Image-specific problems apply only in the document profile: an invalid target takes precedence over missing alt text; otherwise report the image construct violation. A completed rejected check may supply valid references for diagnostics only. A failed check supplies no inventory and must never be accepted. Only the source owner authorises and commits a save, after applicable policy, reference, revision and access checks, regardless of input channel.

**Read.** Normalise bounded source, then convert permitted constructs to semantic nodes. For a disallowed wrapper retain its visible children under the permitted profile; replace unsupported code with literal value, images with alt text, tables with row text separated by spaces and line breaks, rules with no node, and unsupported destinations with their label. Replace unsafe characters in tolerant reads with U+FFFD; never activate a destination altered by replacement. Inline output is phrasing only, separating successive non-empty blocks by a break. Preserve literal HTML as text. Flatten over-depth constructs to visible text only if bounded safe extraction is possible. Report degradation whenever semantics are discarded, characters replaced, or depth fallback used; otherwise complete. Empty or whitespace-only source with no visible content produces an empty tree. Invalid type/profile/version, exhausted work, or an unexpected parser failure returns failure, not an apparently complete fallback. Never interpret a read as save approval. No silent truncation.

**External trees.** Validate the complete supplied tree/node against the same canonical profile, shape, destination, character and resource limits before rendering or export. Reject, rather than repair, malformed trees, unknown kinds/properties, cycles and invalid nesting. A validated tree asserts format safety only. Renderers escape literal values for the output context, withhold unresolved or revoked references and apply independent authorisation.

**Field discovery.** Accept the compatible public Zod field schema or its equivalent bounded input JSON Schema representation. Traverse named object properties, homogeneous array items, local root/definition references and anyOf/oneOf/allOf alternatives. Recognise x-rich-text and maxLength together on string fields; ordinary strings are not formatted fields. Optional or nullable wrappers retain the same declaration on the non-null branch. Merge identical declarations at a path, including identical alternatives; conflicting profiles/maxima or plain-versus-formatted alternatives at one path are ambiguous. Refuse unsupported features which prevent complete enumeration, including remote or unresolved refs, recursive paths, tuple/pattern/dynamic properties and ambiguous field names containing path separators (dot, square brackets or empty name). No schema-supplied callback, network lookup or silent omission. Root formatted string uses the empty root path; arrays use [] and named properties use dot separators. Return lexically sorted unique paths, or a failure with no field inventory. Discovery is not authority to save.

### Bounds and isolation

Every operation is synchronous, deterministic, independent of time, tenant, network and mutable state; it does not mutate inputs. Accept strings and plain data values, dense arrays and trusted schema instances through the documented compatibility boundary; no coercion, getters, executable objects or arbitrary proxy traversal. Callers supply deserialised plain data rather than hostile live objects; schema conversion is permitted only for trusted compatible schemas. Bound work before parser/schema conversion and throughout traversal, including fallback. Reject excessive, cyclic or malformed inputs while the runtime remains able to execute. No result or diagnostic may exceed its applicable bounds.

| Resource | Maximum |
|---|---|
| Raw and normalised source; field maximum | 1,000,000 UTF-16 code units each; field max integer 1–1,000,000 |
| Tree/syntax/schema depth | 64 semantic nesting levels; count root node as 1, each child edge as 1; table row/cell wrappers do not add semantic depth; schema and syntax traversals count each traversed nesting edge |
| Collections | 10,000 entries per array/object, references/field paths included; table 100 columns and 10,000 rows |
| Whole operation | 100,000 visited/produced nodes or entries, 1,000,000 aggregate string code units per input or output representation; shared references count per expansion; 10,000,000 bounded logical work units including parsing, traversal and conversion (a consumed source code unit, visited/produced syntax or data entry, reference expansion or equivalent bounded parser/validation action each consumes work; repeated work counts again) |
| Destination, alternative text, field path | 2,048, 2,000, 2,048 code units respectively; document/asset identifiers have stricter format bounds |
| Diagnostics | One occurrence per problem code and degradation reason; parameter bounds in §3 |
| Runtime budget | At most 128 MiB incremental peak memory per maximum-sized call; representative four independent concurrent calls within 512 MiB incremental peak; no global queue, worker or retained cache |

Measure resource and latency targets under §7. Reject source over the raw ceiling before normalisation. Enforce field max before syntax processing of a save. A smaller field limit does not restrict independent reads; all reads obey the format ceiling. Preflight container shape, depth and budget before recursive validation; stop on budget exhaustion even during degradation. Fixed logical budgets, not wall-clock time, determine deterministic results. No owned state survives a call. No retries of identical deterministic failures; caller may correct input or resolve a fault. Concurrent independent calls cannot affect each other.

**Not Applicable —** persistence, records, transactions, retention, backup, asynchronous work, outbox, caching, search/indexing, reporting and recovery jobs: no owned information or durable processing.

## 3. Public interfaces

### Canonical definitions and models

Publish immutable package-root types, runtime schemas, rules and catalogue. The following names identify intended public contracts, not prescribed implementation symbols. All fields are required unless specified otherwise; objects are closed and arrays dense. Values are transient and caller-owned, except the library-owned format and catalogue. There are no record identifiers, timestamps or tenant fields. Results derive solely from input and selected version; resource IDs retain source ownership.

| Type | Fields and constraints |
|---|---|
| Version | Positive safe integer; initially 1. Identifies the complete source dialect, profiles, tree, declaration and diagnostic semantics, independent of package release version. |
| Profile | inline, block or document. Construct is one of paragraph, emphasis, strong, link, break, heading, list, blockquote, delete, code, document-link, image, table, rule. |
| Field | profile: Profile; max: bounded integer under §2. Canonical metadata x-rich-text: Profile; maxLength: max. |
| FieldPath | path: schema-relative string defined in §2; profile and max as Field. |
| Rules | supportedVersions: non-empty ascending Version list; profiles and constructs: unique ordered Profile and Construct lists; profileConstructs: mapping from each Profile to ordered allowed Construct list; extensions: ordered gfm-table, gfm-strikethrough (double tilde); schemes: ordered https:, mailto:, doc:, asset:; relativePathAllowed: true; destinationRules and characterRules: immutable typed rule definitions for §2 predicates; limits: Limits. Orders are those specified in §2 and the Profile row. |
| Limits | Positive safe integers: maxSourceLength, maxDepth, maxCollectionEntries, maxTableColumns, maxTableRows, maxEntries, maxAggregateStringLength, maxWork, maxDestinationLength, maxAltLength, maxPathLength, maxMemoryBytes, maxConcurrentCallsForAcceptance and maxConcurrentMemoryBytes, with the values in §2; minFieldLength 1, maxFieldLength equal to maxSourceLength. Memory and concurrency values are acceptance budgets, not caller options. |
| CheckValue | problems: unique ProblemCode list in catalogue order; outside: unique Construct list in Rules order; documentIds: unique UUIDv7 list; assetIds: unique asset-ID list. References ordered by first occurrence. |
| ReadValue | tree: Tree; degradation: unique ordered Reason list. Reason order: profile, destination, image, character, depth. Complete iff degradation empty; degraded otherwise. |
| FieldInventory | fields: FieldPath list, unique and sorted by path. |
| SourceExchange | version: Version; profile: Profile; source: normalised string. |
| TreeExchange | version: Version; profile: Profile; nodes: Tree. |
| FailureFact | catalogue schemaVersion 1, source rich-text, catalogue revision 1, inputCode: ProblemCode, code, category, messageKey, retry from catalogue; outcome: rejected or failed. Optional approved parameters only, as below. |
| Result<V> | version: Version of this result contract; status: success with value V, or failure with one FailureFact and no value. |
| CheckResult | version; status accepted or rejected with CheckValue (accepted iff problems empty), or failed with one FailureFact and no CheckValue. Each rejected problem has its catalogue definition and outcome rejected. |
| ReadResult | version; status complete or degraded with ReadValue, or failed with one FailureFact and no value. |
| FieldValidationResult | version; status accepted with normalised source, rejected with non-empty ordered ProblemCode list and no source, or failed with one FailureFact and no source. Each rejection has the catalogue facts and outcome rejected. |
| FieldValidator | Callable accepting an unknown value and returning FieldValidationResult; immutable Field and Version bound at construction, no caller-controlled code or mutable state. |

Tree is an ordered sequence of Node values. Every node has a literal kind discriminant and precisely the associated fields below. Text and code carry literal values, not markup instructions.

| Node kind | Additional fields |
|---|---|
| text | value: string |
| paragraph, emphasis, strong, delete, blockquote, list-item | children: Node[] |
| heading | depth: integer 1–6; children: phrasing sequence |
| list | ordered: boolean; start: integer 0–999,999,999 if ordered, otherwise null; children: non-empty list-item sequence |
| code | value: string; inline: boolean |
| link | href: permitted ordinary destination; children: phrasing sequence |
| document-link | documentId: canonical UUIDv7; children: phrasing sequence |
| image | assetId: valid asset ID; alt: non-blank string |
| table | align: non-empty sequence of left, right, center or null; rows: non-empty ordered sequence of rows, each exactly align.length cells; cells are phrasing sequences; first row is header |
| break, rule | No additional fields |

Phrasing is text, emphasis, strong, delete, inline code, ordinary/document links, image and break subject to profile. Paragraph, heading, emphasis, strong and delete children are phrasing only. Links cannot contain another link anywhere below them. Blocks are paragraph, heading, list, blockquote, block code, table and rule. Block quotes contain blocks or literal fallback text; list items may contain blocks or phrasing (including tight-list text). A list item occurs only directly under a list. Block/document roots allow blocks and literal fallback text; inline roots allow phrasing only. Single-node validation applies the same rules to its subtree; list-item is valid alone only with an explicit list-parent context. Empty child sequences are valid except lists, tables and required rows/columns. Unknown or disallowed kinds, unsafe strings and structurally invalid children are rejected. Output must conform to these same constraints.

### Typed operations

All versioned operations use a supported Version, explicit except for contract discovery; no IAM permission is needed for supplied values. Inputs are validated at runtime regardless of static types. Each input below is the complete conceptual input; no hidden settings or authority. An invalid or unsupported version returns a failure encoded in the library's supported result version.

| Public interface ID | Input → result |
|---|---|
| format-definitions | None → Result of Rules. |
| normalise-rich-text | Version, source string → Result of normalised string. |
| validate-field-declaration | Version, untrusted Field → Result of Field. |
| field-validator | Version, Field → Result of FieldValidator. |
| validate-rich-text | Version, normalised source string, Field → CheckResult. |
| safe-content-tree | Version, source string, Profile → ReadResult. |
| validate-content-tree | Version, untrusted tree, Profile → Result of Tree. |
| validate-content-node | Version, untrusted node, Profile, parent context root/phrasing/block/list/table-cell → Result of Node. |
| discover-rich-text-fields | Version, compatible schema → Result of FieldInventory. |
| validate-link-destination | Version, candidate string → Result of boolean (false is a complete negative syntax check, not failure). |
| rich-text-exchange | SourceExchange or TreeExchange → Result of same validated representation; distinguish source from tree by its mutually exclusive required fields. Source exchange checks normalisation and source format using the supplied profile and global source ceiling as field maximum; recipient checks its own field max separately. A rejected check maps its first ordered problem to the failure fact. |
| rich-text-errors | None → Result of immutable canonical Error Normalisation Catalogue. |

Preserve compatible root exports from the [implemented contract](../../../RESOURCES.md#rich-text--contractmd): normaliseRichText, checkRichText, parseRichText, richTextFieldSchema, richTextSchema, richTextFields, richTextNodeSchema, richTextTreeSchema, safeHref, all public profile, construct, scheme, extension, limit and pattern constants and types. Map their existing unversioned shapes to explicit version 1 through documented compatibility adapters where safe. Legacy check never reports empty problems on failed processing; legacy parse returns an empty tree on failure and is read-only, never evidence of completeness; legacy safeHref returns false on failure. Legacy schema/normalise/discovery operations that cannot express failure return a documented safe typed failure through their existing validation/exception channel, never an apparently complete result. Legacy schemas enforce the same global structural rules; when no profile is supplied they validate document-profile shape only, requiring a profile-aware check before consuming a restricted field. Existing metadata and path notation remain supported. Consumer code using old contracts requires compatibility review before tightened behaviour is adopted. Do not invent an alternate parser or duplicate provider logic.

### Source-owned error catalogue

Conform to the [Error Normalisation information model](../error-normalisation/stateless-library-record.md#information-model) and public contract. Publish a canonical immutable machine-readable Catalogue: schemaVersion 1, source rich-text, revision 1. Each row specifies inputCode, category and retry; stable code and messageKey both equal rich-text.<inputCode>. ProblemCode is exactly the input-code column, including the six existing unprefixed problem tokens. Optional severity, field and correction key omitted initially. Use the canonical token/enum constraints. Outcome is an occurrence fact, not a catalogue field.

| Input code | Category | Retry | Meaning |
|---|---|---|---|
| too-long | invalid | no | Raw/normalised source or field max exceeded. |
| unsafe-characters | invalid | no | Forbidden source or derived characters. |
| not-in-profile | invalid | no | Disallowed construct; outside identifies it. |
| more-than-one-paragraph | invalid | no | Inline source contains multiple paragraph/block occurrences. |
| image-without-alt | invalid | no | Required image alternative text absent or blank. |
| image-not-asset | invalid | no | Image target missing or not a valid asset ID. |
| invalid-declaration | invalid | no | Invalid profile, max or metadata combination. |
| invalid-input | invalid | no | Wrong input type, non-normalised direct-check input or malformed exchange/context. |
| invalid-tree | invalid | no | Invalid node kind, fields, child placement, profile or destination. |
| unsupported-schema | invalid | no | Cannot completely enumerate supplied schema. |
| ambiguous-field | invalid | no | Conflicting declarations or ambiguous path. |
| unsupported-version | invalid | no | Well-formed but unsupported version. |
| limit-exceeded | invalid | no | Structural, aggregate or work limit exceeded. |
| processing-failed | internal | unknown | Unexpected processing fault or invariant failure. |

For validation refusals use outcome rejected; unexpected faults use failed when established. A budget exhausted during processing also yields failed; no result implies an external commitment or rollback. No automatic retry. Corrected input/version may be submitted anew; internal failure requires independent resolution. No source content, raw exception, identifier, path, destination, correlation or stack in errors. Approved optional parameters are max (safe integer), profile (Profile), construct (Construct); only approved token/integer values, at most three distinct entries. No dynamic message keys or source fragments. Consumers map source facts via the shared Error Normalisation contract at their application boundary with explicit disclosure; the library supplies the canonical catalogue without a runtime dependency on the normaliser. If mapping fails, the caller uses its generic safe fallback without recursive handling. Degradation reasons are read metadata, not failures or new error codes.

Error precedence: validate version (malformed → invalid-input), input shape, declaration/profile, then size and processing bounds, before interpreting content. Retain the first terminal failure in this order; an unexpected exception becomes processing-failed, with no partial success. A non-normalised direct-check input fails before syntax processing: carriage return yields unsafe-characters, otherwise invalid-input. Raw/normalised global length or field max excess fails early with too-long. A completed source check accumulates the remaining source validation problems in catalogue order (unsafe-characters, not-in-profile, more-than-one-paragraph, image-without-alt, image-not-asset). A terminal failure has no reference/construct inventory and uses outcome rejected if refused before work, failed if processing cannot complete. Field validators preserve all completed rejection codes; a failed check maps to failed, never to an accepted string. For all operations the common version/input/limit/internal failures apply where relevant; additional mapping follows.

| Operation | Additional diagnostic mapping |
|---|---|
| Definitions, catalogue | No caller input; invariant fault → processing-failed. |
| Normalise | too-long; normalisation is not character validation. |
| Field declaration / validator | invalid-declaration; validator also all source-check failures and rejection codes. |
| Check | invalid-declaration, too-long, unsafe-characters, not-in-profile, more-than-one-paragraph, image-without-alt, image-not-asset; invalid-input for non-normalised source. |
| Parse | invalid-declaration for profile, too-long; represent safely degradable syntax with reasons, otherwise processing-failed or limit-exceeded. |
| Tree/node validation | invalid-declaration for profile; invalid-tree for unsafe or inconsistent structure; unsafe-characters for forbidden strings. |
| Field discovery | invalid-declaration, unsupported-schema, ambiguous-field. |
| Destination | false for malformed/unsafe string; invalid-input for non-string. |
| Exchange | Corresponding source-check or tree-validation failures; no partial representation. |

### Version compatibility

Version 1 is the initial explicit contract, not a claim that the existing unversioned package already implements it. Producer and recipient select a mutually supported version before exchange; unknown/missing version is refused except within the explicitly documented legacy adapter, which binds it to the selected accepted version. Same-version consumers agree on semantics, bounds and stable diagnostic meanings. Publish supported versions and their canonical definitions; future versions require an explicit compatible reader or owner-directed validated migration. No automatic downgrade, reinterpretation, or widening. Preserve existing content and verify migration with source owners before adopting tightened limits or semantics. Widening permitted syntax or profiles requires a new ADR; tightening is breaking under ADR-0011/ADR-0008. Select immutable accepted package revisions and document supported Node/browser and Zod versions in the implemented contract; compatible upgrades do not require consumer source changes.

**Not Applicable —** HTTP/external protocol, events, scheduled work, file import/export, durable receipts and reporting: direct typed value exchange only; business and document delivery belong to consumers.

## 4. Roles, permissions and data protection

Treat source, trees and schema data as hostile and potentially sensitive. Apply §2 bounds and §3 canonical checks at every public boundary. Do not execute content, invoke untrusted callbacks, retrieve remote resources, perform I/O or expose source through diagnostics. No persistent data, tracking, logs, cryptographic keys or credentials; a storage register is unnecessary. Source owners enforce current access, tenant isolation, reference disclosure, policy, assurance, privacy, legal holds and retention. Renderer must not activate an unresolved or unauthorised reference or treat any node string as markup. Apply context-specific escaping, accessible presentation and destination handling even after validation. Source owners record required evidence and diagnostics, using approved catalogue facts and bounded counts only; no recursive diagnostic emission.

**Not Applicable —** IAM roles, grants, authentication, tenant-owned access decisions, entitlement/approval evaluation, privacy actions on records and accountable event custody: no such authority or resource is owned.

## 5. Dependencies and composition

Direct package imports in compatible server, browser and build-time consumers; no Nuxt, Vue, ports, infrastructure, settings, registration or runtime services. Field schema integration uses compatible Zod public contracts; parsing and validation packages are library-owned dependencies. Absent/incompatible required packages prevent consumption, never trigger an alternative dialect. No mandatory or optional platform artefact dependency in any operating mode; Error Normalisation catalogue compatibility is a public data definition, not a call or runtime binding. Consumers requiring formatted-field editing, rendering, help or export depend on Rich Text's appropriate public definitions/operations in their selected mode. Their absence never prevents independent library use; the consumer must disable or fail the affected feature. Reference resolution is caller-owned; no reverse dependency or provider lifecycle. Host selects compatible package versions under ADR-0008.

**Not Applicable —** infrastructure deployment, configuration, composition call/budget, initialisation, readiness and shutdown: a direct-use stateless package, no resource bindings or owned settings. No reusable discovery/index contribution beyond the public definitions.

## 6. Presentation, help and internationalisation

**Not Applicable — presentation and navigation:** no independent GUI, routes, screens, controls or embedding interface. Content Editor limits controls to the declared profile; a standard textarea remains valid. UI renders safe trees with semantic headings, lists, tables, links and alternative text, applying the [Presentation Standard](../../standards/presentation-standard.md), WCAG 2.2 AA, theme and responsive requirements. Page Builder and Export preserve accessible structure.

**Not Applicable — native help:** no owned user workflow. Developer documentation explains the root contract; editing/rendering help belongs to the presenting or source owner.

**Not Applicable — internationalisation resources:** no user-facing copy or locale-dependent processing. Presenters own translations, approved locale/fallback, accessible wording and parameters for the canonical message references. Source content is not translated by Rich Text.

## 7. Acceptance criteria

| Ref | Gate and observable outcome |
|---|---|
| RT-01 | G2/G3: every public operation, type, schema, version, limit, catalogue entry and legacy export is traceable to the root contract and implementation; independently validate all successful and failure result variants. |
| RT-02 | G3: exact profile/construct matrix, empty and normalised source, literal HTML, unsupported syntax, nested violations, inline multiplicity, image and link rules, reference-style definitions and extraction order, source/field maxima. Compare normalise, direct check and field validator, including failed parser and rejected save. |
| RT-03 | G3: complete/degraded/failed read results and all five degradation reasons; deterministic valid trees for each profile; validate every emitted tree against the canonical validator. Reject forged fields, kinds, depth, child placement, nested links, table shape, invalid UUID/asset/destination and character encodings; no executable markup or retrieval. |
| RT-04 | G3: discover identical nested, optional, array, root, reference and alternative declarations; reject conflicting paths, unsupported/recursive schemas, unsafe live values and resource excess without partial inventory. Validate all rule inspection and destination outcomes. |
| RT-05 | G3: every bound at limit and one beyond, including adversarial deep/cyclic input, large repeated references, fallback and parser/schema conversion; no premature false acceptance or unbounded work. For each operation on a documented reference Node and browser runtime, valid representative inputs of 10,000 code units/entries where supported have p95 latency ≤100 ms; maximum permitted workloads have p95 latency ≤5 s or defined deterministic budget failure for over-budget work. Measure p95 over 30 warmed calls, peak incremental memory ≤128 MiB per call, four independent concurrent maximum workloads ≤512 MiB aggregate, no retained state or cross-call effects. Document machine/runtime, fixtures, limits and results; no claim of universal timing. |
| RT-06 | G2/G3: validate catalogue against Error Normalisation schema; exercise every code, precedence, outcome, retry, approved parameter and absent disclosure. No source/exception leakage; prove safe generic fallback via consumer normalisation. |
| RT-07 | G3: clean server and browser consumer uses root contract alone, without Nuxt/Vue, providers, I/O, retained state or artificial setup. Verify version 1 exchange round-trip, unknown/missing version refusal and legacy adapter semantics; unchanged consumer source across compatible upgrades; owner-approved migration before tightened behaviour. |
| RT-08 | G4: actual source owner refuses invalid/unauthorised saves despite editor bypass; accepted source yields only authorised trees; references resolve through owners and revoked/missing references are withheld. Verify plain fields, actual editor/renderer/export/help modes where selected, absent optional features, semantic accessibility, localisation and real-provider journeys where those consumers require them. No Rich Text infrastructure dependency. |

Outstanding relationships outside this design: Publisher's documented formatted-content dependency is absent from its descriptor; UI's intended renderer dependency and public contract need reconciliation; Content Editor, Help, Export, Page Builder and Media require owner-confirmed public contracts for integrated acceptance. These are downstream prerequisites, not missing Rich Text functionality. Do not activate unaccepted consumer integrations. No unresolved Rich Text scope decision beyond owner acceptance of this candidate, including explicit result/version contracts, tightened safety limits, reference enumeration and measurable budgets. G2–G4 remain separate from G1.
