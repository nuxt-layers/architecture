# Export

Export converts authorised Rich Text content into safe, portable documents. It supplies rendering to document, reporting and other source owners without assuming authority over their information or its disclosure.

## 1. Purpose and ownership

Export is a framework-independent stateless TypeScript library. It owns document conversion, format and profile discovery, validation of rendering options, safe rendering, output verification and qualified technical results (EXP-01–03, EXP-05, EXP-09). Its initial formats are PDF and DOCX. It never queries source data, stores generated files, grants access, dispatches messages or manages durable work.

| Responsibility outside the artefact | Owner |
|---|---|
| Safe content syntax, profiles, tree schema and validation | Rich Text |
| Original content, revisions, selections, calculations, redaction and source authority | Publisher, Reporting or relevant source owner |
| Templates and editing | Template Engine and Content Editor respectively; source owner approves final tree |
| Source, recipient, bulk and retained-file access, assurance, policy and legal constraints | Requesting owner with IAM, Privacy and Legal Compliance |
| Export jobs, snapshots, manifests, recipients, expiry, holds, distribution and recovery | Requesting domain or Reporting; reuse Workflow, Scheduler and other services where applicable |
| Saved bytes and delivery transport | Storage and applicable delivery provider; requesting owner controls access and business outcome |
| Accountable evidence and operational diagnostics | Audit and Logging/Observability respectively; requesting owner submits approved facts |

A rendered invoice, credential, report or evidence document is a representation, not proof of issuance, award, accuracy, disclosure or legal conformity. Native structured CSV/JSON data export belongs to the source owner; Reporting is not a prerequisite. CSV/XLSX, ODT, ZIP and other additional formats remain outside the initial scope; structured-data or packaging extensions require separately approved contracts. Do not create another orchestration service.

Apply ADR-0008, ADR-0011, ADR-0012, ADR-0016, ADR-0017–0019 and ADR-0022, the [Engineering](../../standards/engineering-standard.md), [TypeScript Package](../../standards/typescript-package-standard.md), [Security](../../standards/security-standard.md) and [Privacy](../../standards/privacy-standard.md) standards and [Information architecture](../../architecture/information.md#canonical-public-contracts).

## 2. Functional design and lifecycle

**Discover.** Describe supported formats, compatible Rich Text versions and profiles, runtime requirements, media types, extensions, layout options, asset support, output modes, accessibility/archival capabilities, limitations and effective limits. Distinguish unsupported features from a supported format whose selected backend is unavailable. Advertise only validated capabilities of the selected implementation and backend.

**Validate.** Accept one versioned safe tree under its declared Rich Text profile. Use the canonical external-tree validator; do not repair malformed trees, reparse Markdown, accept HTML/templates or silently switch version/profile/format. Validate every option, reference, budget and backend before work; reject unknown properties and incompatible combinations. Accept plain data, not executable document objects, getters or cyclic inputs. Empty valid trees produce a valid empty document. The caller supplies already approved content and any source revision attribution; tree validation is not approval to disclose.

**Resolve.** Resolve only references in the validated tree and explicitly selected fonts. A trusted per-call resolver or supplied resource values are the only external resource sources; bundled fonts belong to Export. Match actual resource kind, identifier, media type, decoded content and bounds; do not trust MIME declarations or interpret identifiers as paths or fetchable URLs. Resolve each unique key once. Ordinary HTTPS and mailto links remain inert during conversion; emit only destinations permitted by Rich Text and the format. Site-relative, document and asset links require a caller-approved absolute HTTPS destination before activation. No credentials, executable URLs or implicit retrieval.

Both baseline formats support static PNG and JPEG and licensed embeddable Unicode OpenType/TrueType fonts (OTF/TTF, supported non-executable outlines). Preserve orientation, colour meaning and PNG transparency. Strip unnecessary metadata; reject malformed, animated, executable or unsafe resources. Additional encodings are optional only when advertised and verified. Missing or blocked images and links fail in strict mode; explicit degraded permission permits visible alt text or inert link labels respectively. Missing or unavailable fonts may be substituted only by an expressly approved licensed font covering every character. Unsafe resources always fail. Never fetch alternative resources or silently substitute fonts.

**Render.** Both standard formats support all canonical Rich Text inline, block and document constructs: empty content, Unicode, paragraphs, headings 1–6, emphasis, strong, strikethrough, nested ordered/unordered lists with specified starts, block quotes, inline/block code, breaks, rules, tables with first-row headers and alignment, safe links and images with original alt text. Preserve order, nesting, text, reading order and meaning. Treat text literally; preserve code whitespace, explicit line breaks and glyph shaping for advertised scripts, including mixed direction. No translation, recalculation, character replacement, clipping, overlap or silent omission.

Apply page size, orientation, margins, typography and direction. Fit images proportionately within printable width and height without cropping or enlargement by default. Wrap text and code at safe boundaries, including long unbroken runs without altering logical text. Keep headings with following content where feasible; continue lists without resetting numbering. Fit tables within printable width, wrap cells, preserve alignment and header association, repeat headers on continuation pages and split rows without loss. If required content cannot fit or a glyph cannot be represented, fail rather than truncate, shrink below readable bounds or change meaning.

| Format/profile | Mandatory behaviour |
|---|---|
| PDF, standard | Valid ISO 32000-2 supported subset; fixed pages with requested printable geometry, embedded licensed fonts and Unicode mapping, selectable/searchable text, safe link annotations, embedded images. Tagged headings, lists, table headers/cells, logical reading order, language and alt text; decorative rules marked appropriately. No scripts, launch actions, attachments, remote fetching or hidden source payload. |
| DOCX, standard | Valid ECMA-376/ISO/IEC 29500 WordprocessingML package; editable text, native paragraph/heading/character styles, numbering, tables, header rows, section geometry, language/direction, accessible images and links. Preserve native reflow, wrapping, table pagination and keep-with-next settings; reader-specific page count and pixel-identical rendering are not guaranteed. Embed images; use declared licensed font requirements or embedding where permitted. No macros, OLE, executable fields, external templates, remote-fetching resource relationships or hidden source payload. |
| PDF/A-4, PDF/UA-2 or other named conformance profile | Optional only when advertised and independently validated against ISO 19005-4, ISO 14289-2 or the named standard. Otherwise refuse; tagged output alone is not certification. |

Use readable deterministic defaults, contrasting text/background and never colour alone to convey meaning. Preserve meaningful link labels, language, direction and structural accessibility. Source owner supplies meaningful alt text and headings; do not invent missing semantic information. Degraded mode allows only the substitutions in §3 and cannot relax safety, required semantics, conformance or redaction.

**Verify.** Before successful completion verify the actual emitted sequence: correct signature/package and declared MIME, non-empty readable structure, required document parts, valid references, approved embedded resources, absence of prohibited active/hidden content, semantic coverage against the tree and declared substitutions, output bounds and requested conformance. Check PDF page bounds, tags, links and text mapping; check DOCX package integrity, native structure and reflow settings rather than reader-specific geometry. A backend success or file signature alone is insufficient; incomplete verification fails as output-invalid, or the applicable deadline, cancellation or budget failure. Measure actual byte length and, when advertised, SHA-256 over the exact emitted bytes (technical checksum, not a signature). Pinned inputs, options, fonts and versions preserve semantic/layout intent; byte reproducibility only when demonstrated. No hidden clock, randomness or mutable defaults affect document content; elapsed measurement uses a monotonic clock solely for budgets/diagnostics. Apply ADR-0020 and Cryptographic for security protection where applicable; EXP-07 governs implementation selection and conformance methods.

**Complete or fail.** Each render call progresses from validation to resolution, conversion and verification, then a terminal completed, degraded, rejected, failed, cancelled, timed-out or uncertain result. No durable acceptance or job identifier. In byte mode release only verified bytes. Both standard formats support byte and stream modes. Stream chunks are ordered and provisional until all chunks are consumed and the terminal result confirms their full sequence and verification. Backpressure bounds production; an abandoned stream expires within the call deadline. Early close, consumer abort, backend failure or failed verification never means completion. Exactly one terminal result settles even if no chunks are consumed. Caller discards partial output and may not publish it. Cancellation is checked before and during bounded processing and asset/backend operations; release resources on all exits. Timeout or unavailable backend does not trigger automatic fallback or retry. Retry a corrected request or an explicitly safe transient failure; the surrounding owner decides whether any external effect must be reconciled. Optional preview uses the same rendering contract and safety rules, without granting publication or disclosure.

**Bounds and isolation.** Apply Rich Text's canonical bounds as well as the following initial proposed upper ceilings. Per-call limits may only tighten them. Reject before allocation where possible; account for decoding, decompression, fonts, repeated references, expansion, layout, verification and output. Bound individual and aggregate work and do not retain a shared content cache or global queue.

| Resource | Ceiling |
|---|---|
| Input tree | 100,000 visited nodes/entries, 1,000,000 aggregate UTF-16 code units, depth 64, canonical stricter limits apply |
| Resources | 256 distinct references, 8 MiB encoded per resource, 32 MiB aggregate encoded, 16 megapixels per image, 64 MiB aggregate decoded resource bytes |
| Document/output | 500 fixed PDF pages; DOCX has no promised page count; 64 MiB emitted bytes and 64 MiB expanded package contents; 2,048 aggregated diagnostic entries |
| Work | 30 s elapsed from invocation to terminal result including resolution, backend, verification, observer and stream consumption; 256 MiB incremental peak memory; 10,000,000 logical work units (visited/produced entries, decoded bytes in 1 KiB blocks, layout and verification actions; repeated work counts again); cooperative or isolated interruption so non-responsive work cannot block indefinitely |

Independent calls cannot share mutable content, options or resource results; immutable bundled definitions may be shared. Caller controls aggregate concurrency/admission; a selected backend must support bounded interruption and isolation or be unavailable. There are no durable records, persistence, migrations, transactions, recovery process, outbox, stored queries or reusable search/discovery index. Format discovery is a query of immutable technical capabilities, not domain discovery (CDC-07, CDC-38).

## 3. Public interfaces

Publish immutable versioned root types, runtime schemas, capability declarations and catalogue. Names below identify conceptual contracts, not prescribed implementation signatures. Objects are closed, arrays dense, integers safe, no coercion. All fields required unless marked optional; trusted callables are explicit exceptions to plain data. Caller owns supplied values; Export owns transient derived results. Input and output inherit source classification.

### Values

| Type | Fields and constraints |
|---|---|
| Version, Token | Positive safe integer, initially 1 (contract, not package version); ASCII token 1–96 characters beginning alphanumeric, followed by letters/digits/dot/underscore/colon/hyphen. |
| Format, Profile | pdf or docx; standard default, other named profiles only when advertised. |
| RenderRequest | version; content: canonical Rich Text TreeExchange (version, profile, nodes); format; optional profile, options, execution, resources. Fixed-format operations omit format or accept only their fixed value. |
| Options | Optional locale (BCP 47, en-GB), direction (auto/ltr/rtl, auto), fallbackLocale (one approved tag, otherwise none), layout, typography, featurePolicy, outputMode, attribution. Reject unsupported locale unless explicit supported fallback; report actual locale; never translate content. |
| Layout | Optional pageSize A4/A3/Letter (A4), orientation portrait/landscape (portrait), margins {top,right,bottom,left} in mm (20 each); finite non-negative values leaving positive printable area. |
| Typography | Optional approved font family token, style normal/italic/bold/bold-italic, body size 6–72 points (11); default versioned bundled licensed fonts and normal style. Preserve semantic styles; discover supported families, scripts and defaults. |
| FeaturePolicy | strict (default), or degraded with non-empty unique allowedSubstitutions from image-alt, inert-link, font-substitute. No other content omission authorised. |
| OutputMode | bytes (default) or stream; both mandatory for standard formats. |
| Attribution | Optional sourceReference and sourceRevision (opaque tokens, together), title (plain Unicode ≤512 code units, no controls), language (BCP 47). Only approved supplied values enter metadata; omit otherwise. |
| Limits | Optional positive safe integers tightening §2: maxReferences, maxResourceBytes (per encoded resource), maxEncodedResourceBytes (aggregate), maxImagePixels, maxDecodedResourceBytes, maxPdfPages, maxOutputBytes, maxExpandedOutputBytes, maxDiagnostics, maxElapsedMs, maxMemoryBytes, maxWork. Canonical tree limits unchanged; defaults §2. |
| Execution | Optional limits, trusted cancellation signal, compatible backend, progress observer, approved opaque correlation token; absent uses local bundled backend with no observer or signal. |
| ResourceKey | Discriminated asset-image or asset-link (canonical asset ID), document-link (canonical UUIDv7), site-link (canonical relative destination), font (approved family/style). |
| AvailableResource | key; image/font: mediaType and non-empty bounded bytes; link: approved absolute HTTPS destination. Fields mutually exclusive by kind. Baseline types image/png, image/jpeg, font/otf, font/ttf; others only if advertised. |
| Resources | Optional unique list of AvailableResource and/or Resolver. Supplied entries take precedence; resolver called only for absent keys. Reject duplicate/conflicting/unreferenced entries. No resolver means missing. |
| ResolutionRequest | version, key, remaining limits, effective cancellation signal; no other content/identity. |
| ResolutionResult | version, matching key; status available with AvailableResource, or missing/blocked/failed/timed_out/uncertain without resource; no raw exception. |
| FormatCatalogue | version, rendererVersion, selectedBackendId/backendVersion, unique entries ordered by format/profile. Entry: format/profile, MIME, extension, supported tree versions/profiles, runtimes, options/defaults, resource types/fonts/scripts, output modes, substitutions, accessibility/conformance capabilities, progress/digest/reproducibility flags, effective limits, limitations, availability available/unavailable and safe reason if unavailable. Values follow published enums and bounds; unverified backend is not available. |
| Warning | code and messageKey below; optional approved substitution token and positive safe integer count. Aggregate identical code/substitution pairs in catalogue order; no source or provider details. |
| Metadata | version, format/profile, sourceVersion/sourceProfile, rendererVersion, backendId/backendVersion, effective locale/direction, MIME, extension, actual positive byteLength, optional digest {algorithm: sha-256, value: 64 lowercase hex characters}, conformance (standard or validated named profile), reproducibility (semantic or byte-identical). PDF application/pdf, pdf; DOCX application/vnd.openxmlformats-officedocument.wordprocessingml.document, docx. |
| FailureFact | version, catalogue schemaVersion 1, source export, catalogue revision, inputCode, code, category, messageKey, retry and occurrence outcome; optional approved correlation. No usable output or completion claim. |
| Diagnostics | elapsedMs, processed resource count, emitted byte count (non-negative safe integers bounded by applicable ceilings); optional approved correlation. Technical observations, including on failure. |
| TerminalResult | version, status completed/degraded with metadata, warnings and diagnostics (bytes only in byte mode); or rejected/failed/cancelled/timed_out/uncertain with FailureFact and diagnostics, no usable output. Completed has no substitutions; degraded has ≥1 approved substitution warning. |
| DiscoveryResult | version, success with FormatCatalogue or failure with FailureFact; no catalogue on failed discovery. |

### Callable contracts

| Callable / value | Input → output and constraints |
|---|---|
| Resolver | ResolutionRequest → ResolutionResult or asynchronous equivalent; honour limits and cancellation. Throw/rejection maps to resource-unavailable; ignore late responses; malformed response resource-invalid. |
| Cancellation | Trusted signal exposes current cancelled boolean and notification of one-way transition to cancelled. May already be cancelled; combine caller cancellation and deadline; release subscriptions at terminal result. No reset or job lookup. |
| ProgressObserver | Progress {version, stage, processed, optional total} → void or bounded asynchronous acknowledgement. Stage validation/resolution/conversion/verification in order; non-negative safe integer counts monotonic per stage, total if known ≥processed; ≤256 notifications per call. Only when advertised; observer failure progress-failed, deadline/cancellation take precedence. No completion notification before terminal result. |
| Backend | Trusted versioned value {version,id,backendVersion,discover,render}. discover({version, limits, effective cancellation}) → bounded FormatCatalogue or qualified failure, synchronously or asynchronously; render(BackendRequest) → BackendResult or asynchronous equivalent. No source queries, implicit network/files, external effects, fallback or durable jobs. |
| BackendRequest | version, validated content, format/profile, effective options, resolved approved resources, limits, effective cancellation, optional bounded progress receiver. No credentials or caller resolver. |
| BackendResult | version; rendered with provisional bytes or bounded ordered byte stream, declared actual features/substitutions and diagnostics; otherwise unavailable/failed/cancelled/timed_out/uncertain with safe category only. Export validates result and output; malformed response or mismatch output-invalid, unexpected rejection render-failed. Backend success is not verified completion. |
| RenderStream | version; ordered asynchronous pull of non-empty chunks ≤1 MiB, close/cancel, asynchronous terminal TerminalResult without bytes. No seek/replay/concurrent pulls; one unread chunk maximum; invalid/concurrent pulls stream-failed. A failed stream may emit no chunks. Terminal result settles once, including unread/abandoned streams; deadline applies throughout. |

| Typed operation | Input → Output |
|---|---|
| `discover-formats` | Optional {version (default 1), compatible Backend, cancellation} → bounded asynchronous DiscoveryResult; no asset retrieval or conversion. Apply §2 time/work/memory limits; verify catalogue identity/version, closed entry shapes and uniqueness before returning it. |
| `render-document` | RenderRequest → asynchronous TerminalResult in byte mode, or RenderStream in stream mode. Malformed requests use byte failure unless stream mode is validly selected; no chunks on preflight failure. |
| `render-pdf`, `render-docx` | Same contract with fixed format; conflicting explicit format invalid. |
| `export-errors` | No input → immutable canonical schema-1 error catalogue and separate warning definitions. |

All results use supported version even on unsupported input version. Unknown properties fail; optional absence uses documented defaults. Validate against Rich Text's canonical external-tree validator. Only trusted callers use full technical results and callable inputs. Preview is rendering an authorised tree, not publication. No separate cancellation/job endpoint. Exact signatures and compatibility mappings belong in root CONTRACT.md (EXP-08); incompatible revisions require explicit upgrade, never silent fallback.

### Errors and warnings

Export owns an immutable schema-1 [Error Normalisation](../error-normalisation/stateless-library-record.md#information-model) catalogue, source export, initial revision 1. Each row defines inputCode equal to stable code and messageKey; severity error unless stated. Category and retry are canonical catalogue fields; outcome is an occurrence fact. Callers normalise and sanitise via the designated public contract. Generic projection is code/category unclassified, messageKey error.unclassified, retry unknown; preserve source-attested outcome separately. Default public disclosure is generic; explicit approval permits mapped fields, independent diagnostic approval permits correlation. No raw exceptions, content, resource identifiers or provider details. Error message parameters, fields and correction keys absent initially.

| Code | Meaning / category | Outcome and retry |
|---|---|---|
| `export.invalid-request` | Malformed request, option, signal or conflicting keys / invalid | rejected; no |
| `export.invalid-tree` | Canonical validator refuses tree / invalid | rejected; no |
| `export.unsupported-version` | Well-formed unsupported contract/tree version / invalid | rejected; no |
| `export.unsupported-format` | Format unsupported / invalid | rejected; no |
| `export.unsupported-profile` | Unsupported profile, locale, layout or mode / invalid | rejected; no |
| `export.unsupported-feature` | Required construct or glyph cannot be represented / invalid | rejected in preflight, otherwise failed; no |
| `export.resource-missing` | Required resource missing / not_found | rejected; conditional |
| `export.resource-blocked` | Resolution refused / forbidden | rejected; no |
| `export.resource-invalid` | Unsafe, malformed or mismatched resource / invalid | rejected; no |
| `export.resource-unavailable` | Resolver failed or unavailable / unavailable | failed; conditional |
| `export.unsupported-resource` | Well-formed resource encoding unsupported / invalid | rejected; no |
| `export.backend-unavailable` | Selected compatible backend unavailable / unavailable | rejected in preflight, otherwise failed; conditional |
| `export.limit-exceeded` | Non-time resource/work/output budget exhausted / invalid | rejected in preflight, otherwise failed; no |
| `export.layout-overflow` | Required content cannot fit without loss / invalid | failed; no |
| `export.cancelled` | Caller cancellation, deliberate stream close or backend-confirmed cancellation / conflict | cancelled; conditional; info |
| `export.timed-out` | Deadline or reported resolver/backend timeout / unavailable | timed_out; conditional |
| `export.uncertain` | Resolver/backend outcome explicitly uncertain / unavailable | uncertain; unknown |
| `export.render-failed` | Unexpected discovery, validation dependency or conversion fault / internal | failed; conditional |
| `export.output-invalid` | Malformed backend response or failed output verification / internal | failed; no |
| `export.stream-failed` | Unexpected stream interruption or protocol violation / unavailable | failed; conditional |
| `export.progress-failed` | Progress observer throws/rejects / internal | failed; conditional |

Stop at first terminal fault in stage order: request shape/types, contract/tree version, canonical tree, format, profile/options, non-time limits, backend availability, resource resolution, conversion/layout, verification, stream completion. Within resolution check supplied list structure first, then resources in first tree occurrence order followed by selected fonts. Unsafe/malformed bytes take precedence over unsupported encoding; unsupported format differs from unavailable backend. Map resolver/backend timeout or uncertain outcome to the corresponding Export code, backend unavailable to backend-unavailable, backend failed to render-failed and backend cancelled to cancelled; malformed response as above; unexpected exceptions render-failed unless a more specific callable mapping applies. Caller cancellation or elapsed deadline observed before completion overrides contemporaneous faults (caller cancellation first when both observed together). Settled terminal result never changes. No automatic retry; retry advice cannot establish permission, rollback or safety.

Warnings are separate from the error catalogue. Message keys equal warning codes; severity warning; optional parameters substitution (approved FeaturePolicy token) and count (positive safe integer), validated together and independently approved for disclosure. No other parameters.

| Warning code | Permitted condition |
|---|---|
| `export.warning.resource-omitted` | Missing/blocked image replaced by original alt text under image-alt approval. |
| `export.warning.link-inert` | Missing/blocked destination replaced by visible label under inert-link approval. |
| `export.warning.feature-degraded` | Supplementary diagnostic for an explicitly approved substitution; include exact substitution token; never independent authority to omit content. |
| `export.warning.font-substituted` | Missing/unavailable selected font replaced by approved licensed full-coverage font under font-substitute approval. |

Aggregate identical warnings, preserve catalogue order and count occurrences. Every substitution yields degraded; strict mode cannot return substitution warnings. Diagnostic overflow fails limit-exceeded instead of suppressing required warnings. Failure may return safe diagnostics, never usable bytes.

**Not Applicable —** HTTP endpoints, external protocol serving, domain events, messaging and durable asynchronous acceptance: direct library calls only. The host owns downloads, RFC 6266 disposition, error transport mappings, evidence, delivery receipts, reconciliation and any file-import workflow. Export provides document-format exchange only.

## 4. Roles, permissions and data protection

No library-owned IAM permissions, user identity, tenant registry, policy store, entitlement or approval state. The source/requesting owner must enforce server-side subject, tenant, resource and action access, applicable assurance, purpose, commercial entitlements, redaction and required evidence before supplying protected data. Recheck recipient, destination, snapshot freshness and retained-file permissions independently at disclosure; revocation invalidates access, not previously disclosed copies. Unknown required authority fails closed. A preview or signed URL is not authority (EXP-06).

Treat source values as literal text and resources as untrusted bytes; prevent active content, command/injection attacks, unsafe link interpretation, path traversal, SSRF, malicious font/image parsing, archive bombs and resource exhaustion. Do not accept or retain secrets, fetch URLs, leak hidden content or copy original document metadata. Redaction must precede rendering and cover visible, accessible and embedded representations. Export must not add removed content. Isolate processing and clean transient buffers and temporary resources on success and failure; no persistent temporary files or hidden retention. Source owner controls lawful purpose, transfer, minimisation, rights, holds and disposal; never claim legal compliance from a successful conversion.

Alongside the document result, return only bounded technical diagnostics, elapsed/size counts and approved correlation to the caller; no direct Logging, Audit or Observability dispatch. The workflow owner records required risk-selected attributable evidence before disclosure and handles mandatory evidence failure, retry and recovery without recursion. Apply ASVS 5.0 L2 and relevant L3 controls; verify commercially permissive dependency/font licences, supply-chain safety and format interoperability. External conversion and transfer require separate approved backend, data-location, retention, secrecy and failure controls; none is required or enabled by default.

## 5. Dependencies and composition

| Dependency or contribution | Public contract / resource | Required or optional / applicability | Inputs, outputs and behaviour when unavailable or failing |
|---|---|---|---|
| Rich Text | Canonical safe-content-tree and external-tree validation | Required | Compatible schema/profile, validate input; missing/incompatible contract refuses rendering, never duplicate parser or validator |
| Error Normalisation | Canonical catalogue, category, outcome and message definitions | Required semantic conformance; no imported runtime required | Consumer may normalise exported catalogue; generic safe failure if mapping cannot be established |
| Caller-supplied resolution | Bounded per-call asset/font/reference data or resolver | Required for affected references unless explicitly permitted inert/degraded handling | Missing, blocked, invalid, unavailable or uncertain qualified result; no implicit retrieval |
| Local rendering backend | Versioned format adapter contract | Local PDF and DOCX required; optional additional compatible adapters only within approved format scope | Discovery identifies availability; refuse unavailable selected adapter, no silent switch |
| Source/Reporting and other consumers | Authorised safe tree and output consumption | Optional consumers, not Export dependencies | Source operation continues without renderer where independent; affected document feature unavailable |
| Storage, IAM, Audit, Logging, orchestration and translation services | Their owning workflow contracts | Not renderer dependencies | No hidden invocation or fallback; caller owns missing service behaviour |

Locale is explicit per-call data, not a translation job or dependency on Localisation. Source owner supplies translated content if required. Per-call values and hard ceilings are the only settings; no mutable artefact-owned configuration, credentials, host registration, composition call or provider lifecycle. Host selects compatible root package versions and execution environment. Initial supported mode is headless compatible Node server/in-process consumption; a browser/build-time mode may be advertised only after independent acceptance of that runtime and all its supported features. No Nuxt, Vue, Nitro, external SaaS or infrastructure connection required. Backend implementation dependencies belong to Export, not consumers. Prefer maintained OSI-approved commercially permissive libraries; evaluate PDFKit, docx and other suitable candidates under EXP-07 without prescribing a backend.

**Not Applicable —** owned infrastructure provisioning, persistent storage register, migration, start-up/shutdown service lifecycle, readiness endpoint and composition-line ceiling: no resource service or composition call. Per-call resource release and capability checks remain mandatory. Do not create an infrastructure-requirements declaration for this local library.

## 6. Presentation, help and internationalisation

**Not Applicable — presentation/navigation:** Export owns no GUI, routes, dashboard, sidebar, embedding component or user workflow (EXP-04). The presenting owner offers contextual Export/Download, permitted format, scope, locale, layout, accessibility options, preview, confirmation, progress, cancellation, recovery and safe download as applicable; durable jobs and history belong to that owner. Apply the Presentation Standard, WCAG 2.2 AA and approved theme/interaction contracts. Output document accessibility is governed by §2, independently of GUI accessibility. A host-owned acceptance harness may offer /export with non-sensitive sample content, options, preview, conversion and diagnostics; it is not a production Export screen.

**Not Applicable — native help:** no library-owned user journey or screen. Developer documentation and root contract explain formats, options, resources, limitations, cancellation and safe consumption. Presenting owner supplies contextual help for export and recovery, including accessibility and disclosure constraints.

**Not Applicable — standalone interface message resources:** no owned interface wording or translation workflow. Export owns the complete stable error/warning message references in §3 and their parameter definitions; presenting owner supplies approved en-GB wording and compatible locale variants/fallback through ADR-0011, including accessible errors, cancellation and degraded outcomes. Never translate supplied document content or display raw provider messages. Document locale/direction are rendering inputs, not UI preferences.

## 7. Acceptance criteria

| Ref | Gate and observable outcome |
|---|---|
| EXP-A01 | G2/G3: root contract, compiled exports, every versioned value, schema, default, bound, callable and result variant match §§2–5. Independently consume from CONTRACT.md alone in clean Node without framework or infrastructure; verify advertised optional runtimes equivalently. |
| EXP-A02 | G3: for each baseline format and all three profiles, validate empty and representative trees covering every canonical node, nested numbering/start, headings, code whitespace, table alignment/header association, links, image alt text, Unicode and mixed-direction text. Verify required PDF tags/text mapping and DOCX native editable structure in independent readers; validate each claimed strict conformance profile independently and refuse unadvertised profiles. |
| EXP-A03 | G3: exercise A4/A3/Letter, both orientations, custom/default margins, typography and supported scripts; long runs, page breaks, repeated table headers, tall rows, image aspect ratio, PNG transparency/JPEG orientation, fonts and readable contrast. Confirm PDF printable bounds and DOCX native reflow settings; impossible layout/glyph fails without clipping or loss. |
| EXP-A04 | G3: verify PNG/JPEG and OTF/TTF support, content/MIME mismatch, invalid/unsupported resource, duplicate/unreferenced keys, resolution order, missing/blocked resources, safe/inert links, licensed full-coverage font substitution, every strict/degraded combination. Validate all warnings and counts; no implicit retrieval, traversal, active content, metadata leak, injection or unsafe fallback. |
| EXP-A05 | G3: reject malformed/forged/cyclic trees, unsupported versions/options, unsafe bytes, archive expansion and malformed backend results. Verify emitted sequence signature/package, required parts, structural/semantic coverage, security, actual size/digest and all claimed conformance. Reject deliberately invalid/truncated/wrong-format or semantically incomplete output. Pinned inputs preserve declared reproducibility. |
| EXP-A06 | G3: every error code, category, occurrence outcome, retry, precedence, warning key/parameter, disclosure and generic projection conforms to the canonical catalogue. Exercise discovery faults, unavailable/incompatible backend, resolver throws/timeout/uncertainty, observer failure, cancellation at each stage, invalid/concurrent pulls, early close, unconsumed stream and interrupted/invalid output. Verify byte/stream equivalence of semantic result, exact emitted-byte metadata, backpressure, single terminal settlement, no partial usable result and cleanup. |
| EXP-A07 | G3: every §2 ceiling at and beyond boundary, including decoded/expanded bytes, work, memory, timeout, page count and diagnostics. On documented Node hardware, 30 warmed representative conversions per format (10,000 code units, ten PDF pages or equivalent DOCX content, two 1 MiB permitted images) have p95 ≤5 s; maximum workload completes or fails within 30 s and 256 MiB incremental peak. Four independent concurrent calls remain within 1 GiB incremental peak without leakage. Consume streams promptly for latency measurement; separately verify slow/unread stream deadline. Record fixtures/environment/results. |
| EXP-A08 | G2/G3: commercially permissive dependency/font licences, compatible backend/runtime, immutable discovery, local operation without optional services, unsupported/absent optional features, no fallback, compatible upgrade and explicit unsupported version rejection. |
| EXP-A09 | G4: selected source owner supplies canonical authorised tree, enforces scoped access/redaction before conversion and rechecks revocation/recipient/download; owns storage/delivery/retention/holds/evidence. Verify accessible contextual controls, help/localisation, absent renderer and independent source operations. Real providers and mandatory evidence verified by responsible owners; no renderer IAM/storage coupling. |

No unresolved renderer ownership or functional scope decision remains. The proposed numerical limits, baseline format/profile matrix and typed interfaces require owner acceptance of this revision. Exact backend/dependency choices, conformance methods and implemented version compatibility remain G2/G3 work under EXP-07/08. Rich Text's current public contract must support the accepted versioned validation semantics before G3; the source owners' contracts and integrations must be established before applicable G4. Additional formats, remote processing and a shared durable orchestration service are not approved by this design.
