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

**Resolve.** Resolve only references present in the tree and approved fonts selected by the caller. A per-call trusted resolver or supplied bounded asset values are the only source of resource bytes and resolved destinations. Validate reference identity, type, decoded size, dimensions, safe destination and permission-qualified availability; do not treat references as paths or URLs to fetch. Ordinary absolute HTTPS and mail links are inert during conversion, and may be represented as safe links; site-relative, document and asset links require an approved destination or remain inert text. Never embed credentials or retrieve arbitrary remote/local content. Missing or blocked resources cause rejection unless the caller expressly selected the documented degraded policy; then use safe visible alternatives, including image alt text, with a qualified diagnostic. Invalid or unsafe resources always fail.

**Render and verify.** Preserve text, Unicode, headings, lists and numbering, emphasis, strikethrough, code, quotations, line breaks, rules, table headers/cells/alignment, links, images/alternative text and logical reading order according to the canonical tree and selected format. Preserve all content without silent clipping, truncation, hidden redactions or substitution of meaning. Apply validated layout, locale and direction, with appropriate glyph coverage and pagination. No automatic translation or financial/date recalculation. Strict rendering fails when a required semantic or visual feature cannot be represented. Explicit font substitution must preserve all characters and reading order and use an approved licensed font. Explicit degraded mode may omit only declared non-essential features with a safe substitute and warning; it cannot weaken safety, requested conformance or source redaction.

| Format/profile | Required behaviour |
|---|---|
| PDF, standard | Valid PDF conforming to ISO 32000-2 supported subset; readable pages, semantic structure, safe links and embedded permitted resources. |
| DOCX, standard | Valid ECMA-376/ISO/IEC 29500 WordprocessingML package; editable semantic content, document relationships and styles; no macro, executable or remote-fetching parts. |
| PDF/A-4, PDF/UA-2 or other strict conformance profile | Advertise only if implemented and independently validated against ISO 19005-4, ISO 14289-2 or the named standard respectively; otherwise refuse. Do not infer archival/accessibility certification from a normal file or tagged content. |

Check the selected format, structure, output size, required profile constraints, forbidden active content and expected semantic coverage before confirming completion. Technical metadata identifies the renderer/backend version, effective profile, supported source version, MIME type, extension and known size; return a versioned digest with algorithm when computable. A technical digest is not a signature or evidence of business truth. If used for security protection, the owner applies ADR-0020 and Cryptographic's approved public contract. Repeated equivalent requests with pinned renderer, assets, fonts and options must preserve semantic/layout results; byte reproducibility is claimed only for profiles that prove it. No hidden current time, random source or mutable environment-dependent defaults. EXP-07 governs format, font, reproducibility and conformance investigation; select implementation dependencies at G2.

**Complete or fail.** Each call progresses from validation to resolution, conversion and verification, then a terminal completed, degraded, rejected, failed, cancelled, timed-out or uncertain result. No durable acceptance or job identifier. In byte mode release only verified bytes. In stream mode chunks are provisional until the terminal completion result confirms the full output and integrity checks; early close, consumer abort, backend failure or failed verification never means completion. Caller discards partial output and may not publish it. Cancellation is checked before and during bounded processing and asset/backend operations; release resources on all exits. Timeout or unavailable backend does not trigger automatic fallback or retry. Retry a corrected request or an explicitly safe transient failure; the surrounding owner decides whether any external effect must be reconciled. Optional preview uses the same rendering contract and safety rules, without granting publication or disclosure.

**Bounds and isolation.** Apply Rich Text's canonical bounds as well as the following initial proposed upper ceilings. Per-call limits may only tighten them. Reject before allocation where possible; account for decoding, decompression, fonts, repeated references, expansion, layout, verification and output. Bound individual and aggregate work and do not retain a shared content cache or global queue.

| Resource | Ceiling |
|---|---|
| Input tree | 100,000 visited nodes/entries, 1,000,000 aggregate UTF-16 code units, depth 64, canonical stricter limits apply |
| Resources | 256 distinct references, 8 MiB encoded per resource, 32 MiB aggregate encoded, 16 megapixels per image, 64 MiB aggregate decoded resource bytes |
| Document/output | 500 pages where pagination applies; 64 MiB output including all archive entries; at most 2,048 diagnostic entries including bounded deduplication |
| Work | 30 s elapsed per conversion including supplied resolver/backend; 256 MiB incremental peak memory per call; cooperative or isolated interruption so non-responsive work cannot block indefinitely |

Independent concurrent calls cannot share content, options or resources. Caller controls aggregate concurrency/admission; a selected backend must support bounded interruption and isolation or be unavailable. There are no durable records, persistence, migrations, transactions, recovery process, outbox, stored queries or reusable search/discovery index. Format discovery is a query of immutable technical capabilities, not domain discovery (CDC-07, CDC-38).

## 3. Public interfaces

The identifiers below describe intended root exports, not existing signatures. Models are transient, versioned public values; callers own supplied information, Export owns derived technical results. Inputs and bytes inherit source classification. No mutation of input or retention beyond the call.

| Model / field | Type | Meaning and constraints |
|---|---|---|
| Render request: tree, tree version, source profile | Canonical Rich Text exchange value | Required; compatible version, validated complete tree and profile |
| Request: format, format profile | Stable tokens | Format required; profile defaults to standard; must be advertised by discovery |
| Options: locale, direction | BCP 47 tag; auto/ltr/rtl | Defaults en-GB and auto; validate supported locale, explicit fallback only; source wording unchanged |
| Options: layout | Page size A4/A3/Letter; orientation portrait/landscape; four margins in mm | Defaults A4, portrait, 20 mm; finite non-negative margins leaving positive printable area; unsupported layout rejected |
| Options: feature policy, output mode | strict/degraded; bytes/stream | Defaults strict and bytes; selected mode/profile must be supported; degraded policy lists permitted feature substitutions, otherwise refuse |
| Options: typography | Optional approved font-family/style tokens and size in points | Default deterministic licensed bundled fonts, 11 pt body; finite size 6–72 pt, supported styles only; substitutions require explicit degraded permission, never replace characters |
| Resources | Bounded list of supplied resolution results or trusted per-call resolver | Optional unless needed for selected resources; unique reference keys, no conflicting entries; discover permitted media types and font formats; reject other encodings |
| Options: attribution | Optional bounded caller-approved source reference/revision and plain-text title/language metadata | Opaque versioned source reference; no access authority, implicit author, private path, timestamp or hidden source metadata; omit by default |
| Execution: limits, cancellation, backend | Optional tighter positive safe integer limits in §2 units, cancellation signal, selected compatible trusted backend | Defaults §2 ceilings, no cancellation signal, local bundled renderer; never select a different backend implicitly |
| Execution: progress | Optional trusted observer of stage and processed/total counts (total optional) | Only when advertised; stages validation, resolution, conversion and verification; bounded monotonic counts within stage, no document content or completed-file claim; observer failure cannot establish completion |
| Resolution request | Reference kind, opaque validated identifier or approved font family, remaining limits and cancellation | Only tree references or selected fonts; caller supplies trusted resolution |
| Resolution result | Available (matching id, media type, bounded bytes or approved link); missing, blocked, failed, timed-out or uncertain | Resolver asserts availability, not grants; reject malformed/mismatched/unsafe results; do not expose existence publicly by default |
| Format catalogue | Versioned entries (format, profile, tree versions/profiles, runtime/backend requirements, options, modes, MIME, extension, capabilities, limits, limitations, availability) | Required bounded immutable list, stable identifiers, versioned renderer and backend, explicit absent feature |
| Completion metadata | Format/profile, source profile/version, renderer/backend version, MIME, extension, actual byte length, optional digest/algorithm, conformance and reproducibility qualifiers | Required except optional digest; MIME application/pdf or application/vnd.openxmlformats-officedocument.wordprocessingml.document; extension pdf or docx respectively; no unsupported certification |
| Result | Discriminated completed/degraded with bytes or verified stream completion metadata and warnings; otherwise failure with safe error reference, outcome and no usable bytes | Completed has no semantic loss; degraded requires explicit policy and non-empty diagnostics; failure never claims completed output |
| Diagnostic | Stable warning code/message reference, optional approved safe construct/feature token, optional bounded count | No content, reference value, provider detail or personal identifiers; report coverage limitations without misleading success |

| Typed operation | Input → Output |
|---|---|
| `discover-formats` | Optional selected compatible backend → catalogue or typed failure |
| `render-document` | Render request and optional trusted per-call resolution → asynchronous terminal byte result, or provisional bounded stream plus terminal result |
| `render-pdf`, `render-docx` | Format-specific modes of render-document; same input/result rules with fixed format |
| `export-errors` | Read-only source catalogue → canonical error definitions for consumer normalisation |

Cancellation uses the supplied signal and does not require a separate job or command endpoint. Preview is a caller-selected use of render-document; optional transient progress, if advertised, is a bounded stage/count indication, not durable job status or a completion promise. A backend contribution consumes only the validated request, resolved resources, limits and cancellation and returns qualified bytes/stream or failure; Export verifies the result and maps provider faults to its own codes. No arbitrary remote execution is inherent in this interface. Schema/version rules and exact signatures are published in the eventual root CONTRACT.md (EXP-08). Preserve compatible identifiers and reject unsupported versions; no silent fallback across breaking changes.

### Errors and warnings

Export owns a versioned catalogue conforming to the [Error Normalisation](../error-normalisation/stateless-library-record.md) public schema. Source is export, schema version 1, revision is the catalogue revision. Each input code equals its stable code; message key equals code; severity error unless noted. Use the canonical categories, outcomes and retry hints below. Callers normalise and sanitise using the public contract; the catalogue is not a runtime dependency or a duplicate normaliser. Only source-attested outcome facts are returned. Generic fallback uses error.unclassified, category unclassified and retry unknown; no provider text, stack or cause disclosure. Public codes/parameters require caller approval. No raw content in any message.

| Code | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| `export.invalid-request` | Malformed request or incompatible options / invalid | rejected; no | Same key; no parameters |
| `export.invalid-tree` | Canonical validation refused / invalid | rejected; no | Same key; no source details |
| `export.unsupported-version` | Incompatible tree or contract version / invalid | rejected; no | Same key |
| `export.unsupported-format` | Unknown or unavailable-in-catalogue format / invalid | rejected; no | Same key |
| `export.unsupported-profile` | Unsupported profile, locale, layout or mode / invalid | rejected; no | Same key |
| `export.unsupported-feature` | Required content feature cannot be faithfully rendered / invalid | rejected before work, otherwise failed; no | Same key |
| `export.resource-missing` | Required permitted asset/font/link unavailable as missing / not_found | rejected or failed; conditional | Same key; withhold existence unless approved |
| `export.resource-blocked` | Resolution or disclosure refused / forbidden | rejected or failed; no | Same key; generic publicly by default |
| `export.resource-invalid` | Unsafe, mismatched or malformed resource / invalid | rejected or failed; no | Same key |
| `export.resource-unavailable` | Resolver failed or unavailable / unavailable | failed; conditional | Same key |
| `export.backend-unavailable` | Selected supported backend unavailable / unavailable | rejected or failed; conditional | Same key |
| `export.limit-exceeded` | Input, expansion, output or execution budget exhausted / invalid | rejected or failed; no for unchanged request | Same key |
| `export.cancelled` | Caller cancelled or closed stream / conflict | cancelled; conditional; info | Same key |
| `export.timed-out` | Deadline elapsed / unavailable | timed_out; conditional | Same key |
| `export.uncertain` | Backend result or external effect cannot be established / unavailable | uncertain; unknown | Same key |
| `export.render-failed` | Conversion failed / internal | failed; conditional | Same key |
| `export.output-invalid` | Structure, semantics, safety or required conformance check failed / internal | failed; no | Same key |
| `export.stream-failed` | Stream interrupted other than deliberate cancellation / unavailable | failed; conditional | Same key |

For simultaneous faults select malformed request/version/tree/options first, then applicable limits, resource and backend faults, conversion and output faults; cancellation/deadline observed before verified completion terminates the call. Never return a success after a terminal failure. The warning vocabulary (severity warning, separate from errors) is export.warning.resource-omitted, export.warning.link-inert, export.warning.feature-degraded and export.warning.font-substituted. Message keys equal warning codes; only optional approved feature tokens and safe integer counts may be exposed. No warning permits unsafe content or unsupported claimed conformity. Safe correlation is caller-supplied and independently approved for diagnostics only.

**Not Applicable —** HTTP endpoints, external protocol serving, domain events, messaging and durable asynchronous acceptance: direct library calls only. The host owns downloads, RFC 6266 disposition, error transport mappings, evidence, delivery receipts, reconciliation and any file-import workflow. Export provides document-format exchange only.

## 4. Roles, permissions and data protection

No library-owned IAM permissions, user identity, tenant registry, policy store, entitlement or approval state. The source/requesting owner must enforce server-side subject, tenant, resource and action access, applicable assurance, purpose, commercial entitlements, redaction and required evidence before supplying protected data. Recheck recipient, destination, snapshot freshness and retained-file permissions independently at disclosure; revocation invalidates access, not previously disclosed copies. Unknown required authority fails closed. A preview or signed URL is not authority (EXP-06).

Treat source values as literal text and resources as untrusted bytes; prevent active content, command/injection attacks, unsafe link interpretation, path traversal, SSRF, malicious font/image parsing, archive bombs and resource exhaustion. Do not accept or retain secrets, fetch URLs, leak hidden content or copy original document metadata. Redaction must precede rendering and cover visible, accessible and embedded representations. Export must not add removed content. Isolate processing and clean transient buffers and temporary resources on success and failure; no persistent temporary files or hidden retention. Source owner controls lawful purpose, transfer, minimisation, rights, holds and disposal; never claim legal compliance from a successful conversion.

Return only bounded technical diagnostics, elapsed/size counts and approved correlation to the caller; no direct Logging, Audit or Observability dispatch. The workflow owner records required risk-selected attributable evidence before disclosure and handles mandatory evidence failure, retry and recovery without recursion. Apply ASVS 5.0 L2 and relevant L3 controls; verify commercially permissive dependency/font licences, supply-chain safety and format interoperability. External conversion and transfer require separate approved backend, data-location, retention, secrecy and failure controls; none is required or enabled by default.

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
| EXP-A01 | G2/G3: root contract, compiled public exports, models, schema/version compatibility, catalogue, every operation, default, limit and result variant match §§2–5; clean Node consumer uses contract alone without framework or infrastructure. Advertised optional runtimes pass equivalent independent checks. |
| EXP-A02 | G3: PDF and DOCX independently validate format structure and all supported Rich Text constructs, empty trees, Unicode/RTL, layout, page breaks, accessibility semantics, links and assets; no hidden content or clipping. Strict unsupported features fail; degraded output contains declared substitutes and warnings. Every claimed PDF/A or PDF/UA profile passes appropriate independent conformance assessment; unadvertised profiles refuse. |
| EXP-A03 | G3: reject incompatible, forged, cyclic, excessive or unsafe trees, options, assets, fonts and backend results; no implicit network/file retrieval, injection, active content, cross-call leakage or provider detail; approved redactions absent from metadata, embedded and accessible representations. Confirm all source codes, precedence, safe catalogue normalisation, warnings and generic disclosure fallback. |
| EXP-A04 | G3: missing/blocked resources, unavailable backend, cancellation at each stage, stream early close, timeout, malformed output and uncertain effects never yield completed files; release resources and discard partial output. Repeated pinned inputs preserve declared semantic/layout results; byte/digest reproducibility verified only when claimed. |
| EXP-A05 | G3: exercise every §2 limit at and beyond its boundary, including compressed resource expansion. On documented reference Node hardware, 30 warmed representative conversions (10,000 code units, ten pages, two permitted images of 1 MiB each) per format have p95 latency ≤5 s; maximum permitted workload completes or fails within 30 s and 256 MiB incremental peak. Four concurrent independent calls remain within 1 GiB incremental peak and preserve isolation; record fixtures, environment and measured results. No universal performance claim. |
| EXP-A06 | G2/G3: commercially permissive dependency and font licence review, supported backend/runtime compatibility, versioned discovery, local operation without optional services, no implicit fallback; verify safe adapter absence and failure and compatible consumer upgrade. |
| EXP-A07 | G4: selected source owner supplies canonical authorised tree, enforces scoped access/redaction before conversion and rechecks revocation/recipient/download, owns storage and delivery/retention/hold/evidence. Verify contextual controls, accessible feedback, help and localisation, optional-renderer absence and independent source operations. Actual providers and risk-selected evidence verified by responsible owners; no direct renderer IAM or storage coupling. |

No unresolved renderer ownership decision remains. The proposed numerical limits, baseline format/profile matrix and typed interfaces require owner acceptance of this revision. Exact backend/dependency choices, conformance methods and implemented version compatibility remain G2/G3 work under EXP-07/08. Rich Text's current public contract must support the accepted versioned validation semantics before G3; the source owners' contracts and integrations must be established before applicable G4. Additional formats, remote processing and a shared durable orchestration service are not approved by this design.
