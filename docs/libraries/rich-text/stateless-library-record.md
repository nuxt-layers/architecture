# Rich Text — Conceptual design

Rich Text provides the platform's single restricted Markdown format. It lets source owners accept formatted text consistently and lets authorised consumers present it safely without interpreting executable markup.

## 1. Purpose and ownership

Rich Text is a framework-independent stateless library under [ADR-0011](../../decisions/ADR-0011-content-rich-text-help-and-internationalisation.md). It owns the dialect, profiles, normalisation, validation, field discovery, reference extraction and safe tree semantics. Plain names, titles, labels and settings remain ordinary length-bounded strings.

Source owners, including Publisher, Profile and Configuration where they support formatted fields, own the source, field declarations, authorisation, revision, storage, publication and disclosure. Content Editor owns editing; UI owns rendering, including browser, server and applicable non-page presentation; Export owns document conversion. Page Builder supplies field context and preserves accessibility information in accordance with PB-01–16 and STD-PB-01–07 in its [design](../../presentation/page-builder/presentation-record.md). Media and document owners resolve their references. Content Security and Moderation own additional safety assessment and decisions. Rich Text neither duplicates these responsibilities nor certifies content, destinations, reference existence or permission. It never emits HTML.

## 2. Functional design and lifecycle

### Format

Use CommonMark with GFM tables and double-tilde strikethrough only, subject to these profiles. Text is always allowed. Each formatted field declares exactly one profile and a maximum length.

| Profile | Permitted constructs |
|---|---|
| `inline` | One paragraph with emphasis, strong emphasis, ordinary links and line breaks; read as phrasing without a paragraph wrapper. |
| `block` | Inline constructs, multiple paragraphs, headings, lists and block quotes. |
| `document` | Block constructs, strikethrough, inline and block code, tables, horizontal rules, document links and asset images. |

Normalise to Unicode NFC and LF line endings before validating or saving. Preserve text and semantic formatting; do not translate, trim or reinterpret ordinary content. Reject control characters other than tab and LF, private-use characters and unpaired surrogates at validation. Raw HTML is literal text, never executable markup. Unsupported link destinations are inert label text, not active links; this is not a destination safety assessment.

Allow credential-free HTTPS, syntactically valid mailto addresses, site-relative paths with one leading slash and no whitespace or backslash, and the existing `asset:<id>` link form. Reject activation of HTTP, protocol-relative, executable, data and other unsupported destinations. Resolve CommonMark reference-style links using their definitions. A document link is `doc:<uuid>` with a canonical lowercase UUIDv7; an image requires `asset:<id>` and non-blank alternative text. Asset identifiers contain 1–200 ASCII letters, digits, dots, underscores or hyphens, beginning with a letter or digit. Reference identifiers are opaque to the library. Neither parsing nor rendering initiates retrieval.

### Processing

- **Save:** the owner selects its authoritative field declaration and normalises and validates every proposed value on the server, irrespective of input channel. Rich Text checks original syntax before any tolerant conversion, reports disallowed constructs and deduplicates references. A failed or incomplete check never permits saving. The owner separately checks access, referenced resources, applicable content policy and revision preconditions before committing.
- **Read:** convert source into the profile's safe tree. Preserve permitted semantics; degrade unsupported, invalid-link and over-depth constructs to inert text where representable, with explicit degradation status. Never activate a rejected destination or treat tolerant reading as evidence of save validity. If a safe bounded result cannot be produced, report failure and return no renderable content. Validate external trees against the same structural, profile and safety invariants before use.
- **Discovery:** derive formatted-field paths and declarations from the supplied public schema, including nested objects, arrays and supported schema references and alternatives. Exclude plain strings. Conflicting declarations, unsupported schema features or incomplete traversal must be explicit failures or qualified incomplete results, never an apparently complete field inventory. Consumers must not infer save authority from discovery.

### Bounds and compatibility

Calls are synchronous, deterministic and independent of time, identity, network and mutable shared state. Equivalent inputs and compatible format rules yield equivalent results. Bound work before parsing or recursively validating untrusted input; enforce limits during processing, including failure and text fallback. Apply limits to raw and normalised source (1,000,000 UTF-16 code units), field maximum (1–1,000,000), structural depth (64 nested node levels), each collection (10,000 entries), table columns (100), link destinations (2,048 code units) and image alternative text (2,000 code units). A complete tree or schema traversal may contain at most 100,000 nodes and 1,000,000 aggregate string code units; reject cyclic input and over-budget work. Table rows must agree with the declared columns, and all output must satisfy the same canonical validation contract. Do not silently truncate and represent the result as complete. These limits apply to valid, invalid and adversarial inputs, not just successful outputs.

No state survives a call. There are no owned records, transactions, caches, background work, retention, recovery jobs or migration routines. Callers may repeat a failed operation with corrected input; identical deterministic failures are not retryable. Source owners coordinate document compatibility and migration. Widening the dialect or loosening a profile requires a new ADR; tightening is a breaking change under ADR-0011 and ADR-0008. Version the public format, profile, tree, declarations and diagnostics together; reject unsupported versions at exchange boundaries rather than silently reinterpreting stored content.

## 3. Public interfaces

Expose typed root-package operations and canonical reusable schemas and types; consumers do not duplicate them. The [implemented contract](../../../RESOURCES.md#rich-text--contractmd) documents actual exports. The following specifies intended semantic behaviour, not an implementation signature.

| Operation | Input | Result |
|---|---|---|
| Normalise | Source string | Canonical source, or explicit invalid-input/limit failure. |
| Validate declaration / construct field schema | Field declaration | Validated declaration or reusable string validator that normalises then checks; invalid declaration fails. |
| Check | Normalised source and declaration | Complete format check, diagnostics, disallowed constructs and unique document/asset references; explicitly distinguish rejection from incomplete processing. |
| Parse | Source and profile | Bounded safe tree with complete, degraded or failed status; preserve the existing tree-only read contract through compatibility review, without using it as a save check. |
| Validate tree / node | Untrusted structured value and applicable profile | Canonical validated tree/node or explicit rejection; reject unknown fields, invalid child placement, unsafe destinations and exceeded budgets. |
| Discover fields | Public field schema | Unique field descriptors with completeness status; no silent omission or conflicting path declaration. |
| Inspect format / check destination | Published profile, construct, scheme and limit definitions; candidate destination | Immutable rules and deterministic permitted-destination result, without authorising retrieval. |

### Information models

All values are transient and caller-owned except the library-owned format definitions. They have no independent record identity, tenant, timestamp or persistence. Inputs are untrusted; outputs derive solely from supplied values and the compatible format version. Reference targets retain their source owner's identity. Unless marked optional, fields are required; lists may be empty unless constrained below.

| Model | Fields, meaning and validation |
|---|---|
| Source | String, normalised as in §2; field owner supplies its declared maximum. |
| Field declaration | `profile`: one supported profile; `max`: integer in the stated range. Metadata identifies rich-text fields under the canonical `x-rich-text` key. |
| Field descriptor | `path`: unique schema-relative field path (object segments and `[]` array segments, e.g. `blocks[].body`); `profile`, `max`: declaration values. Ambiguous paths or conflicting alternatives cannot be asserted as complete. |
| Check | `problems`: unique stable codes; `outside`: unique disallowed constructs; `documentIds`, `assetIds`: unique syntactically valid referenced identifiers allowed by the profile; explicit completeness/result status. A complete check without problems confirms format acceptance only. Partial references are not authoritative. |
| Read result | Status (complete, degraded, failed), tree and applicable safe diagnostic codes; a failed result has no usable tree. |
| Safe tree | Ordered sequence of discriminated nodes, whose required fields and child rules follow below; no markup, executable properties or unknown kinds. |

| Node kind | Fields in addition to kind |
|---|---|
| Text | `value`: literal string. |
| Paragraph, emphasis, strong, delete, blockquote, list-item | `children`: ordered node sequence. |
| Heading | `depth`: integer 1–6; `children`: phrasing sequence. |
| List | `ordered`: boolean; `start`: integer 0–999,999,999 for ordered lists, null otherwise; `children`: list items. |
| Code | `value`: literal string; `inline`: boolean. |
| Link | `href`: permitted ordinary destination; `children`: phrasing, without nested links. |
| Document link | `documentId`: canonical UUIDv7; `children`: phrasing, without nested links. |
| Image | `assetId`: valid asset identifier; `alt`: non-blank literal string. |
| Table | `align`: one left/right/centre/null value per column (canonical centre token `center`); `rows`: ordered rows of equally sized arrays of phrasing sequences; at least one header row. |
| Break, rule | No additional fields. |

Phrasing comprises text, emphasis, strong, permitted deletion, inline code, links, images and breaks within profile constraints. Paragraphs and phrasing containers accept phrasing only; list items and block quotes accept permitted block content (tight list items may contain phrasing directly). A list item cannot occur outside a list. Inline output is phrasing only. Block and document trees preserve valid semantic block structure, allowing literal text for safe degradation. Tree validation also applies the character, destination, cardinality and aggregate limits; the renderer still escapes every literal value in its output context.

### Diagnostics

Preserve the existing stable problem codes. Extend the public diagnostic contract where necessary to distinguish invalid inputs and processing failure. Codes are scoped to the library; no rejected content, raw destination, exception, identifiers or stack trace belongs in a diagnostic message. Safe parameters are limited to declared bounds, profile and construct identifiers. Presentation owners map codes to localised keys, for example `rich-text.too-long`. All rejections below are definite failures of the requested operation, with no external side effect; retry only after input, declaration or version correction unless an unexpected processing failure is independently resolved.

| Code | Category and meaning |
|---|---|
| `too-long` | Validation: field/source length exceeded. |
| `unsafe-characters` | Validation: forbidden characters. |
| `not-in-profile` | Validation: disallowed construct(s). |
| `more-than-one-paragraph` | Validation: inline source has multiple paragraphs/blocks. |
| `image-without-alt` | Validation: missing non-blank alternative text. |
| `image-not-asset` | Validation: invalid image target. |
| `invalid-declaration`, `invalid-input`, `invalid-tree` | Validation: malformed declaration, source/input or tree. |
| `unsupported-schema`, `ambiguous-field`, `unsupported-version` | Compatibility/validation: unsupported or conflicting public definitions. |
| `limit-exceeded` | Validation: structural or aggregate work budget exceeded. |
| `processing-failed` | Internal failure: no complete check or safe result established; fail closed. |

Tolerant read degradation is explicitly distinguishable from success and rejection. Ordinary disallowed destinations remain inert, not a new save-time error solely for their scheme. The caller maps library diagnostics to its own operation errors through the designated Error Normalisation contract at its application boundary; Rich Text neither emits transport errors nor requires a normalisation provider for local validation. No HTTP API, events, scheduled work, file import/export, durable receipt or reporting interface is justified. Source and tree exchange use the canonical versioned value contracts; document and file conversion belongs to the relevant owner.

## 4. Roles, permissions and data protection

Rich Text has no roles, grants, credentials, tenant context or authority to read or modify external resources. It operates on values the caller supplies. Source owners enforce current authentication, authorisation, tenant isolation, applicable assurance, approvals, entitlements, privacy, legal holds and retention at their boundaries. Successful validation grants none of these. Renderers resolve only authorised references and withhold unresolved, withdrawn or inaccessible targets; they escape literal values, apply context-appropriate URL and output handling and never fetch an arbitrary destination on the library's behalf.

Treat source, schema and trees as potentially hostile and sensitive. Reject unsafe shapes and bound resource use, including deep, cyclic and oversized input. Never interpret HTML, execute content, retrieve remote resources or disclose input through errors. The library neither stores, logs, transmits nor tracks content and has no storage register, encryption keys or audit events. Owners retain responsibility for privacy actions and operational evidence; only safe diagnostic categories and bounded counts may be recorded by callers. Apply the applicable [Security](../../standards/security-standard.md) and [Privacy](../../standards/privacy-standard.md) standards, including dependency integrity.

## 5. Dependencies and composition

All operations use direct public package imports in supported server and browser runtimes, without Nuxt, Vue, configuration, registration, provider ports, infrastructure, initialisation, readiness handshake or shutdown. The field-schema integration uses the documented compatible Zod contract; parser and validation implementation dependencies belong to the library package. No platform artefact is required in any mode. Missing or incompatible package prerequisites prevent consumption; there is no alternative dialect or unsafe fallback.

Source owners, Content Editor, UI, Page Builder, Help and Export consume Rich Text or its canonical definitions where their selected features require them; none is required by Rich Text. Media/document resolution, content safety, access control, evidence, localisation and discovery remain outside the library and are not reverse dependencies. When a consumer's optional editor, renderer or export feature is unavailable, the library's direct operations remain available; the consumer must disable or fail the affected feature according to its own contract. Host composition is direct use, not a capability composition call. The host selects compatible accepted package versions and records actual resolution; compatible upgrades require no consumer implementation changes (ADR-0008). The [TypeScript Package Standard](../../standards/typescript-package-standard.md), ADR-0012, ADR-0016 and ADR-0019 apply.

## 6. Presentation, help and internationalisation

**Presentation:** no independent UI, workspace, routes, navigation or embedding entry point. Content Editor restricts formatting controls to the declared profile; a standard textarea remains valid. UI/host presents authorised trees with semantic headings, lists, tables, links and alternative text; accessible keyboard, screen-reader, responsive and theme behaviour belongs to the presenting owner under the [Presentation Standard](../../standards/presentation-standard.md). Export and Page Builder preserve accessible structure and alternative text.

**Native help:** not applicable; no end-user interface or workflow is owned by the library. Its developer contract explains format, profiles and diagnostics. Editing and rendering help belongs to the respective presentation and source owners.

**Internationalisation:** no user-facing messages or locale-dependent processing are owned by Rich Text. Stable diagnostic codes and typed safe parameters enable consumers to localise the message, with their approved language variants, fallback and accessible wording under ADR-0011. Do not translate source content or require Help, Localisation or a message catalogue in the headless library.

## 7. Acceptance criteria

G2 establishes complete implementation and contract traceability; G3 verifies independently installed root-package consumption and all behaviours below with reproducible evidence; G4 verifies applicable consuming journeys against exact accepted revisions. These are requirements, not execution results.

| Ref | Observable outcome and evidence |
|---|---|
| RT-01 | Each profile permits exactly its stated constructs, rejects out-of-profile saves, keeps plain fields plain, normalises equivalent Unicode/line endings, and produces deterministic profile-conforming trees; contract and positive/negative behaviour checks (G2–G3). |
| RT-02 | Raw HTML and unsafe destinations are inert; malformed images, references, forged trees, unknown fields and invalid nesting are handled as specified. Parser and externally supplied trees agree on canonical safety; adversarial and structural contract checks (G2–G3). |
| RT-03 | All input, depth, collection and aggregate budgets are enforced before excessive work or recursion; malformed, cyclic, oversized and failed processing never produces false acceptance. On the accepted reference runtime, measure typical 10,000-code-unit and maximum permitted inputs: normalise/check/parse each complete within 100 ms and 5 s respectively, or return a defined safe limit result for over-budget input; record measured latency and peak memory under representative concurrent load (G3). |
| RT-04 | Valid declarations are discoverable through supported nested, referenced and alternative schemas; ambiguity and incomplete discovery are explicit; every failure has its documented stable safe diagnostic. Contract and negative checks (G2–G3). |
| RT-05 | A clean server and browser consumer installs compatible packages and uses only the root contract, with no framework, provider, settings, I/O or retained state. Repeated/concurrent calls are isolated; compatible upgrades require no consumer source changes. Independent consumer and dependency evidence (G3). |
| RT-06 | An actual source owner rejects invalid or unauthorised saves even through a bypassed editor; accepted source yields authorised safe trees; revoked or missing references remain withheld; plain fields remain plain. Independently verify the relevant owner and renderer/export journeys, localisation, accessible presentation and optional-feature absence (G4). |
| RT-07 | Contract versions, canonical schema/type semantics, public diagnostics and consumer compatibility agree; breaking changes and stored-source migrations are approved before adoption. No unapproved format widening or duplicate rules (G2–G4). |

No unresolved decision within the proposed Rich Text responsibility boundary; new or tightened safety limits and explicit result semantics require owner acceptance of this design before implementation. Neighbouring consumer contracts and their dependency declarations must be reconciled by their owners before claiming integrated acceptance.
