# File Library

File Library defines the common attachment contract and pure validation functions used by artefacts that attach files to their own resources. It supports documents, spreadsheets, media and other explicitly permitted formats without becoming a file management service.

## 1. Purpose and ownership

The framework-independent library owns the public attachment value schemas, metadata normalisation, technical eligibility, reference validation and upload/claim consistency rules. An attachment is a source-owned association with file bytes; it is not a Storage object or a grant of access. Every artefact supporting attachments uses the common contract while retaining its own domain rules.

| Responsibility outside the artefact | Owner |
|---|---|
| Byte custody, streaming, verified byte size and SHA-256, object placement, scoped transfer and delivery, technical deletion and recovery | Storage |
| Attachment identity, parent association, revisions, permissions, classification, accepted upload, quota policy, retention, holds, reconciliation, disposal and outbox | Originating artefact (for example Location, Asset, Project or Invoice) |
| Threat detection, format inspection and assessment evidence | Content Security; the originating owner enforces eligibility and quarantine |
| Editorial documents and publication; media assets, renditions and their lifecycle | Publisher; Media respectively |
| Upload controls, file lists, previews and accessible download interaction | UI or responsible presentation owner; Gallery and Content Editor where applicable |

No universal file catalogue, document management, storage, byte processing, network, provider ports, credentials, access decisions, scheduled work or application routes. The library exposes only public values and synchronous functions; all data is transient and caller-owned. It neither imports nor replicates another artefact's private behaviour.

## 2. Functional design and lifecycle

### Metadata and eligibility

Validate explicit, effective file rules before accepting candidate metadata. An empty or absent allow-list never permits a file. Each rule identifies an exact MIME type, permitted filename suffixes and byte range; no implicit formats, wildcard MIME types, universal quota or fallback. Support PDF, XLSX and media through the caller's rules, without treating them as intrinsically safe.

- Names are display names, not paths: normalise valid Unicode to NFC; reject empty names, leading or trailing whitespace/dots, control or bidirectional formatting characters, unpaired surrogates, path separators, Windows-reserved characters and device names (including with extensions), and dot segments. Do not silently repair a rejected name. Preserve case; use the final suffix (ASCII case-insensitive) for rule matching, or the explicit extensionless rule. Names never determine object keys or executable content.
- MIME values are bare ASCII type/subtype tokens with letters, digits and `!#$&^_.+-`, canonicalised to lowercase. Reject parameters, wildcard and whitespace; no inference from a name. The suffix must be permitted for the selected MIME. Validate byte size as a non-negative safe integer within the selected inclusive range; zero requires an explicit minimum of zero. SHA-256 is exactly 64 hexadecimal characters, canonicalised to lowercase. No hashing, parsing, decoding, archive expansion or type detection is performed. A declared MIME, valid suffix and well-formed digest do not establish actual file type, byte integrity or content safety.
- Compare independently obtained technical facts with the normalised expected size, digest and MIME. A verified byte receipt must establish actual size and digest; a claimed MIME is not detected format. Where the source's rules require independent format evidence, absent, inconclusive or unsupported inspection is not eligibility. A detected mismatch is refused. Threat clearance, quota admission, legal permission and domain acceptance remain separate decisions.
- Validate references structurally and, where supplied, against the exact expected owner, scope, parent and revision. No lookup, existence, permission, cross-tenant sharing or revocation determination. For a versioned source, an unpinned reference denotes the current eligible revision, not an immutable snapshot; for an unversioned source, it denotes the unversioned record. A pinned revision must not silently resolve to another revision. Optional metadata is source-supplied and disclosure-approved; recipients recheck source authority before use.

### Transfer consistency

An upload intent binds the source's operation ID, scope, parent, effective policy revision and expected metadata. Compare a corresponding owner-supplied observation against that intent; preserve pending, failed, cancelled, expired and uncertain results. Only a matching confirmed byte receipt qualifies as technically verified. No inference from a URL, ETag, filename, client assertion, provider acknowledgement or absent response. Validate the intent and observation against the original effective rules, identified by the intent's policy revision. Before commitment, revalidate a verified observation against the current effective rules using the original intent, original rules and observation unchanged. Apply the same metadata eligibility and technical consistency rules under both policies. Current policy may require new independently obtained format evidence; it must refer to the same operation, parent, size and digest. A historical receipt remains valid evidence of the original technical outcome even if current eligibility is refused. Never rewrite its policy revision, metadata or facts. A successful revalidation identifies the effective policy revision assessed, not authority, freshness, clearance or commitment; the source must ensure that revision remains effective when committing.

The common transfer observation states are pending, uncertain, verified, failed, cancelled and expired. From pending an observation may remain pending or become any other state; from uncertain it may remain uncertain or become pending or a terminal state only when the caller explicitly supplies reconciled = true on the basis of authoritative reconciliation. Terminal states repeat only with identical binding and outcome facts; conflicting observations are refused for owner reconciliation. The library checks a proposed transition, not its provenance, durability, timeliness or atomicity. A verified technical outcome does not prove that the source committed its attachment. A repeated matching receipt does not allocate another attachment; the originating owner enforces idempotency and concurrency. Expiry, cancellation, cleanup and retries belong to the source and Storage; do not invent a terminal outcome from timeout.

### Source-owner lifecycle

Every attachment-owning domain exposes equivalent operations through its own public contract (not File Library exports):

| Operation | Required source-owned behaviour |
|---|---|
| Request upload | Authorise scope, parent, purpose and admission; validate rules, reserve quota where required and obtain scoped staged transfer from Storage. |
| Confirm upload | Verify claim and technical facts, current policy and applicable scanning; commit a stable source ID only when eligible. Reconcile duplicate, stale, partial and uncertain outcomes; release reservations or clean orphan bytes safely. |
| List / get attachments | Authorised, bounded parent-scoped retrieval with current eligibility and disclosure-safe references. |
| Request preview / download | Resolve current source access, safety and the exact attachment identity. For versioned attachments resolve the precise eligible revision (including when the original reference was unpinned); for unversioned attachments explicitly require absence of a revision. Validate the description against the trusted source constraint before issuing an authorised short-lived delivery or explicit refusal. Offer download instead of preview only when independently authorised. |
| Detach / delete | Distinguish removing an association from erasing bytes. Respect other references, holds, retention, privacy and rights; invalidate obsolete references and coordinate deletion/recovery evidence. |
| Replace / list revisions (where needed) | Source-controlled immutable revision history, current revision, eligibility and concurrency; revalidate changed content. |

Location owns files uploaded solely for its annotations. Otherwise it stores only an opaque typed source reference and its own pin/geometry association; no Storage key or signed URL in a pin. Removal of a pin does not erase the source file. Source deletion, restriction or revocation must prevent new authorised resolution; already-issued grants may remain usable until provider expiry or proven revocation. Media and Publisher retain their own content and rights.

Source owners bind their policy, actor, scope, timestamps, revision, digest and actual outcome to applicable committed outbox events and accountable evidence; Storage and Content Security supply their own qualified receipts. File Library neither emits events nor manages jobs. Technical consistency does not replace server-side permissions, scanning or source transactions.

### Bounds and reliability

Each operation processes at most one intent, two observations, one reference/description and one supplemental format observation as applicable, plus at most two rule sets (original and current), each containing at most 128 rules with at most 16 suffixes per rule. No file bytes, arbitrary object graphs, streaming, I/O, clock reads, provider callbacks, shared mutable state, unbounded retries or background work. Work and memory scale only with these limits, not file size or number of stored attachments; independent concurrent calls cannot interfere. Reject excess input before processing; successful outputs are independent values and failure returns no partial accepted value. The same inputs produce the same result.

**Not Applicable (CDC-07, 10, 38):** no owned persistent records, stores, transactions, events, asynchronous execution, indexing, discovery, caching or reports. Transfer and attachment lifecycle rules above concern caller-owned facts; no library-owned lifecycle exists.

## 3. Public interfaces

These conceptual names describe required types and operations, not existing exports. The library publishes a versioned machine-readable definition of serialisable values and typed root exports. All fields are required unless stated optional; reject unsupported schema versions, unknown fields, invalid types, coercion, accessors, sparse arrays and malformed values. Accept plain data values constructed by trusted caller code after transport decoding, not proxies or executable objects. Do not traverse unknown nested fields. Optional fields may be omitted; null is not omission except where explicitly specified.

| Type | Fields and constraints |
|---|---|
| `OpaqueId` | Non-empty valid Unicode string, at most 128 UTF-8 bytes, no whitespace, control or bidirectional formatting characters or unpaired surrogates; exact case-sensitive comparison; assigned by the authoritative owner, not generated by this library. |
| `Scope` | Discriminated tenant scope (kind tenant, tenantId and groupId: OpaqueId) or installation scope (kind installation, installationId: OpaqueId); no invented tenant for genuine installation-owned resources. |
| `ResourceRef` | owner: canonical lowercase hyphenated artefact ID (1–64 ASCII characters, begins with a letter); resourceType: same token grammar; resourceId: OpaqueId; scope: Scope. |
| `FileMetadata` | name: valid display name, at most 255 UTF-8 bytes both before and after normalisation; contentType: valid MIME, at most 127 ASCII characters; size: non-negative safe integer, bytes; sha256: canonical lowercase 64 hex characters. Candidate metadata has the same fields but may require normalisation. |
| `FileRule` | contentType; suffixes: a dense list of 1–16 distinct entries, each an ASCII alphanumeric suffix of 1–16 characters or null for extensionless; normalise suffixes to lowercase; minBytes, maxBytes: non-negative safe integers, minBytes ≤ maxBytes; requireDetectedType: boolean. No wildcard or duplicate suffix after normalisation. |
| `FileRules` | revision: OpaqueId; rules: 1–128 FileRule entries, unique canonical MIME types. No default or inferred policy. |
| `AttachmentRef` | schemaVersion: 1; parent: ResourceRef; attachmentId: OpaqueId (unique within the issuing owner's scope); revision: optional OpaqueId; metadata: optional FileMetadata. Parent.owner identifies the attachment issuer. No Storage key, URL, actor or authority claim. |
| `ReferenceConstraint` | Expected parent: ResourceRef; optional attachmentId and revision: OpaqueId; each supplied field must match exactly, including scope and specified revision. |
| `UploadIntent` | schemaVersion: 1; operationId: OpaqueId; parent: ResourceRef; policyRevision: OpaqueId; expected: FileMetadata. Operation identity and policy are assigned by the owner. |
| `TechnicalFacts` | size and sha256 as FileMetadata; contentType: bare MIME from technical transfer metadata; detectedType: optional bare MIME from independently obtained format evidence. |
| `TransferObservation` | schemaVersion: 1; operationId, parent and policyRevision as UploadIntent; state: pending / uncertain / verified / failed / cancelled / expired; facts: TechnicalFacts required for verified and absent otherwise. An owner supplies these facts after verifying the provenance of the Storage outcome; the library cannot attest them. |
| `FormatEvidence` | operationId: OpaqueId; parent: ResourceRef; size, sha256 and detectedType as TechnicalFacts (all required). Independently obtained format observation supplied by the trusted owner and bound to the verified bytes; no raw scan report or authority assertion. |
| `RevalidationReceipt` | schemaVersion: 1; operationId, parent as UploadIntent; originalPolicyRevision, evaluatedPolicyRevision: OpaqueId; metadata: canonical FileMetadata; facts: canonical TechnicalFacts (including the accepted detected type if known). A transient technical match under the supplied current rules, not a modified TransferObservation or domain acceptance. |
| `DeliveryDescription` | schemaVersion: 1; attachment: AttachmentRef; mode: preview or download; metadata: FileMetadata; no address, credentials or expiry grant. Describes an intended authorised presentation, not permission. |
| `DeliveryConstraint` | parent: ResourceRef; attachmentId: OpaqueId; revisionMode: discriminated value { kind: pinned, revision: OpaqueId } or { kind: unversioned }; mode: preview or download. Required trusted source context, not derived from the candidate description. Pinned requires exactly the resolved revision; unversioned forbids a revision. |
| `FileFailure` | source: literal file-library; revision: catalogue revision token; inputCode: one of the full codes below; outcome: rejected or failed, describing this pure operation only. |
| `FileResult<T>` | Discriminated success (ok: true, value: T) or failure (ok: false, error: FileFailure); no partial value. |
| `Catalogue` | Canonical schema-1 public type owned by Error Normalisation. |

Scope and opaque IDs retain their original meaning; schema validation does not establish source registration, identity or scope authority. Consumers translate the common value shape into their own public Storage or domain contract without copying internal schemas. No library-owned time or identifier generation; the owner supplies expiry/observed time and identifiers through its own applicable contracts.

| Typed operation | Input → Output | Possible error suffixes |
|---|---|---|
| `validate-file-rules` | FileRules → FileResult of canonical FileRules | invalid-input, invalid-rules, limit-exceeded, internal |
| `normalise-metadata` | Candidate metadata → FileResult of FileMetadata | invalid-input, invalid-name, invalid-type, invalid-size, invalid-checksum, limit-exceeded, internal |
| `validate-attachment` | Candidate metadata, FileRules → FileResult of FileMetadata | All preceding metadata/rule errors; type-not-allowed, suffix-not-allowed, size-not-allowed, internal |
| `validate-attachment-reference` | AttachmentRef, optional ReferenceConstraint → FileResult of canonical AttachmentRef | invalid-input, unsupported-version, invalid-reference, reference-mismatch, metadata errors, internal |
| `validate-upload-intent` | UploadIntent, FileRules → FileResult of canonical UploadIntent | invalid-input, unsupported-version, invalid-reference, invalid-rules, policy-mismatch, metadata and eligibility errors, internal |
| `validate-transfer-observation` | UploadIntent, TransferObservation, FileRules → FileResult of canonical TransferObservation (state preserved) | Intent errors, invalid-observation, reference-mismatch, byte-mismatch, format-unverified, format-mismatch, internal |
| `check-transfer-transition` | UploadIntent, previous and next TransferObservation, FileRules, reconciled: boolean (default false; supplied by the trusted owner) → FileResult of canonical next observation | Observation errors, invalid-transition, internal |
| `revalidate-verified-upload` | UploadIntent, verified TransferObservation, original FileRules, current FileRules, optional FormatEvidence → FileResult of RevalidationReceipt | Observation errors, invalid-rules, policy-mismatch, observation-not-verified, invalid-observation, reference-mismatch, byte-mismatch, format-unverified, format-mismatch, eligibility errors, internal |
| `validate-delivery-description` | DeliveryDescription, required DeliveryConstraint → FileResult of canonical DeliveryDescription | Reference and metadata errors, invalid-delivery, internal |
| `file-error-catalogue` | No input → immutable Catalogue value | None on supported runtimes |

Metadata errors mean invalid-input/name/type/size/checksum, limit-exceeded; eligibility errors add type-not-allowed, suffix-not-allowed, size-not-allowed. All metadata-bearing values apply the same normalisation. A delivery's metadata must equal any metadata supplied in its reference. Validate the required DeliveryConstraint independently, then match parent, attachmentId and mode exactly. Pinned requires the attachment revision to be present and equal; unversioned requires it to be absent. A missing or malformed constraint returns invalid-input; an invalid delivery mode returns invalid-delivery; mismatched identity or revision returns reference-mismatch, mode mismatch returns invalid-delivery. No default revision mode, lookup or inference from the candidate. A transfer observation must match the intent's operation, parent and policy revision; verified observations must match expected size and digest, MIME and any required detected format. Missing required independent detection returns format-unverified. A provided detected type must match even when detection is optional. Failed, cancelled, expired, uncertain and pending observations are valid non-verifying results, not proof of a successful upload. Validate both observations before evaluating a transition; reject a supplied non-boolean reconciled value as invalid-input. The flag attests to caller reconciliation only and never establishes authority itself. A verified repeat requires identical normalised facts, including detection evidence; other terminal repeats require identical state and binding.

Revalidation first validates the original intent and observation using the original rule set, including its policy revision; reject a valid non-verified observation as observation-not-verified. Validate the current rules independently. If both revisions are identical, the normalised rules must have identical meanings (rule/suffix ordering is immaterial); otherwise return policy-mismatch. Reapply metadata eligibility to the original expected metadata under the current rules and compare verified size, digest and transfer MIME using the common technical rules. Validate any supplied supplemental evidence, match operation and parent (reference-mismatch), size and digest (byte-mismatch), and detected type (format-mismatch); it must agree with any existing detected type. A matching historical detected type or matching supplemental evidence satisfies the technical format requirement, subject to the owner's independent determination of evidence currency. If current rules require detection and neither provides it, return format-unverified. No fresh detection is performed. Return the separate RevalidationReceipt only on success, preserving original policy identity and identifying current policy revision; failures leave original evidence unchanged. No synthetic verified observation or assumption that the current rule revision is authoritative.

Validate the outer shape and supported version, bounded lengths/counts, rules and intent (where applicable), references/binding, then candidate metadata in name/type/size/checksum order, policy eligibility in type/suffix/size order, then technical evidence and transition or delivery consistency. Revalidation follows the explicit original-then-current sequence above. Within rule lists inspect entries in input order. Invalid rule entries (including malformed MIME, suffixes or byte ranges) return invalid-rules, except over-limit values return limit-exceeded. Malformed technical facts or supplemental evidence return invalid-observation; a well-formed conflicting observation returns the applicable mismatch code. Malformed delivery mode or conflicting delivery metadata returns invalid-delivery. An invalid or missing mandatory field fails; an explicitly unsupported integer schema version is unsupported-version. Unknown fields or malformed shapes fail invalid-input; malformed reference fields fail invalid-reference. Reject over-limit supported data as limit-exceeded. Map any unexpected fault to internal. No raw exceptions or provider errors cross the public function boundary.

### Errors

Use the canonical [Error Normalisation design](../error-normalisation/stateless-library-record.md) and its owning repository's root public contract. Publish an immutable schemaVersion 1 catalogue, source file-library, initial revision 1. Each definition includes inputCode, code, category, messageKey, retry and severity. InputCode, code and messageKey are the identical full tokens below; no optional field, correction key or parameters. Outcomes are source-attested occurrence context, not catalogue definition fields.

| Code | Meaning / category | Outcome and retry | Severity |
|---|---|---|---|
| file-library.invalid-input | Malformed argument or unsupported value shape / invalid | rejected; no | warning |
| file-library.unsupported-version | Unsupported value schema version / invalid | rejected; no | warning |
| file-library.limit-exceeded | Value or list exceeds library bound / invalid | rejected; no | warning |
| file-library.invalid-rules | Absent, inconsistent or ambiguous effective rules / invalid | rejected; no | warning |
| file-library.invalid-name | Unsafe or malformed display name / invalid | rejected; no | warning |
| file-library.invalid-type | Malformed MIME / invalid | rejected; no | warning |
| file-library.invalid-size | Size not a non-negative safe integer / invalid | rejected; no | warning |
| file-library.invalid-checksum | SHA-256 representation malformed / invalid | rejected; no | warning |
| file-library.type-not-allowed | MIME not in effective rules / invalid | rejected; no | warning |
| file-library.suffix-not-allowed | Filename suffix inconsistent with rule / invalid | rejected; no | warning |
| file-library.size-not-allowed | Size outside rule bounds / invalid | rejected; no | warning |
| file-library.invalid-reference | Malformed owner, identity, scope or parent reference / invalid | rejected; no | warning |
| file-library.reference-mismatch | Valid reference or intent binding differs / conflict | rejected; no | warning |
| file-library.policy-mismatch | Original rule revision differs from intent or identical revisions have inconsistent rule meanings / conflict | rejected; no | warning |
| file-library.invalid-observation | Invalid state, malformed supplemental evidence or missing/contradictory technical facts / invalid | rejected; no | warning |
| file-library.byte-mismatch | Verified size or digest differs from expectation / conflict | rejected; no | warning |
| file-library.format-unverified | Required independent type evidence absent / conflict | rejected; conditional on verified evidence | warning |
| file-library.format-mismatch | Transfer or detected MIME differs / conflict | rejected; no | warning |
| file-library.observation-not-verified | Observation is valid but not verified / conflict | rejected; conditional on a verified observation | warning |
| file-library.invalid-transition | Proposed observation transition conflicts with stated rules / conflict | rejected; no | warning |
| file-library.invalid-delivery | Invalid mode, mode mismatch or inconsistent description / invalid | rejected; no | warning |
| file-library.internal | Unexpected local operation failure / internal | failed; conditional on correction | error |

Use the canonical catalogue type and semantics, not a copied common schema. Consumers pass the code, matching catalogue and occurrence context to Error Normalisation. Default public and diagnostic disclosure is generic; explicit approvals enable the appropriate safe projection. Never disclose raw names, IDs, digests, policy inputs, provider text, exceptions or URLs in errors. Unknown mappings use the shared fallback. Retry advice is advisory; a library rejection or success says nothing about a remote write, attachment commitment or permission to retry. No implicit logging or duplicate normalisation.

**Not Applicable (CDC-09):** no HTTP or external protocols. Versioned serialisable attachment values provide portability (CDC-11); no bulk import/export, remote exchange or durable receipts owned by the library.

## 4. Roles, permissions and data protection

No library-owned principal, session, permissions, grants or tenant authority. Callers authenticate and authorise protected actions on the server, bind scope and parent to trusted owner context, enforce current policy, reject forged/stale references and recheck access on preview/download. Browser validation is only advisory. Cross-scope sharing requires source-authorised disclosure; a syntactically valid reference, digest, successful claim or existing URL grants nothing.

Treat user names, MIME declarations, bytes, metadata, EXIF and imported location information as untrusted. Source owners and Content Security apply appropriate format/active-content inspection, malware checks, isolated bounded decoding, archive/decompression limits, quarantine and safe rendering before exposure. Storage verifies actual byte integrity. No custom cryptography, checksum substitution, filesystem interpretation or arbitrary content execution in File Library. Present names as escaped text, never concatenate them into paths, commands or response headers.

Names, references and digests may be personal or sensitive; minimise optional metadata and do not expose private identifiers, coordinates, rights or object grants unnecessarily. The library retains no data or telemetry; no storage register. Callers own purpose, lawful processing, retention, holds, erasure, restoration reconciliation, applicable licences and evidence/diagnostics. No technical eligibility result establishes legal compliance. Consumers may log minimised approved classifications, not raw payloads; accountable evidence belongs to the source of the actual operation.

File rules express caller-supplied technical limits only. Entitlements, commercial quotas, approvals, policy governance and procedural completion remain with their designated authorities. The library cannot attest policy authority, freshness or satisfaction of procedural conditions.

## 5. Dependencies and composition

Direct compiled TypeScript package for supported Node and browser runtimes. No Nuxt, network, provisioned infrastructure, host port, initialisation or shutdown. No owned settings: every effective rule set and revision is explicit per call, with no permissive defaults, hidden cache or global mutation. Invalid or absent required rules refuse affected operations.

| Dependency or contribution | Applicability and behaviour |
|---|---|
| Error Normalisation | Required canonical public catalogue contract (design/type only); no runtime projection dependency. Source code and catalogue definitions remain File Library's; callers choose authorised projection. |
| Attachment-owning artefacts | Consume the public attachment-validation and attachment-reference interfaces directly. Storage, Content Security, IAM and applicable policy dependencies belong to the source-owning mode, not File Library. If required evidence or authority is missing, the owner fails closed; the library does not supply a fallback. |

Consumers use the documented package root without framework installation, registration, composition adapters or private imports. Preserve accepted value meanings, schema compatibility, validation and error codes across compatible releases under ADR-0008; incompatible changes require explicit migration and affected-consumer acceptance. Use maintained, commercially permissively licensed open-source dependencies only where necessary. No provider-specific value schema.

**Not Applicable (CDC-20, 23):** no infrastructure resource, deployment service, migrations, startup, readiness, recovery or shutdown. The infrastructure contract applies to source-owned Storage usage, not these pure calls.

## 6. Presentation, help and internationalisation

- **Not Applicable (CDC-28–30):** no presentation, routes, embedding, navigation or user interaction. The presenting owner provides accessible upload, validation, preview/download and error states; a preview unavailable for the selected format is not a permission to download.
- **Not Applicable (CDC-31):** no native user help. Developer integration guidance belongs in root CONTRACT.md; owner-specific help belongs to that owner.
- **Not Applicable (CDC-32):** no rendered interface messages or locale-dependent formatting. Stable error message keys in §3 are presentation references under ADR-0011; presenting owners supply localised accessible wording, with no translated text returned by the library.

## 7. Acceptance criteria

Apply the [Architecture](../../standards/architecture-standard.md), [Capability](../../standards/capability-standard.md), [Engineering](../../standards/engineering-standard.md), [TypeScript Package](../../standards/typescript-package-standard.md), [Security](../../standards/security-standard.md) and [Privacy](../../standards/privacy-standard.md) standards, including ADR-0001, ADR-0004, ADR-0008, ADR-0009, ADR-0010, ADR-0011, ADR-0012, ADR-0016, ADR-0019 and ADR-0022.

| Gate | Outcome | Acceptance condition |
|---|---|---|
| G2 | Complete public contract | Every §3 operation, value schema, bound, failure, catalogue definition and supported runtime is implemented and documented in root CONTRACT.md; no private imports, unimplemented mandatory function, owned persistence or framework dependency. |
| G3 | Metadata, rules and references | Valid PDF, XLSX, media and extensionless/zero-byte examples pass only under explicit rules. Boundary/over-limit, Unicode/path/device-name, MIME/suffix, malformed size/digest, duplicate rules, unknown versions, forged parent/scope/revision, missing delivery constraints, omitted or mismatched pinned revisions, unexpected revision in unversioned mode, mode mismatch and inconsistent delivery cases fail with defined codes. Valid pinned and unversioned delivery cases succeed only with explicit matching owner constraints. Round-trip serialisation preserves canonical values, source identity and meaning. |
| G3 | Technical consistency and recovery | Verified size/digest/type matches, required detection, missing or conflicting evidence, each state and transition, exact terminal repeats, stale policy, mismatched binding and uncertainty behave as specified. Revalidation covers unchanged and changed rule revisions, narrowed or widened permissions, stricter size/suffix bounds, new detection requirements with missing/matching/conflicting evidence, wrong operation/parent/digest, same-revision inconsistent rules and non-verified observations. A successful receipt identifies both rule revisions and preserves the original observation; rejection never changes historical evidence. No technical result represents domain commit or scanning clearance. |
| G3 | Error and security contract | Every reachable failure resolves to its defined canonical catalogue entry, category, severity, message key, outcome and retry; default/approved projections and generic fallback conform to Error Normalisation. No raw payload, secret, key or grant leaks; no implicit I/O or weak substitute. |
| G3 | Independent consumption and capacity | Clean Node and browser consumers use only root CONTRACT.md and compiled exports, without Nuxt or providers. At maximum supported bounds, record elapsed time and peak memory for 10,000 sequential calls and concurrent independent calls on each supported runtime. Compare minimum and maximum declared file sizes: processing must remain independent of file size, with no I/O, cumulative retained per-call state or cross-call contamination. Results are deterministic and inputs unchanged. Verify compatible upgrade without consumer source changes. |
| G4 | Two distinct attachment owners | Location and at least one other actual source owner consume the same public definitions. Verify authorised upload/claim and parent retrieval with real Storage, applicable scan evidence, stale/duplicate/uncertain confirmation, policy changed between claim and commit, exact versioned/unversioned delivery, quota concurrency where required, cross-tenant isolation, preview refusal, revocation, detach versus deletion, legal hold, orphan cleanup and recovery; Location pin contains only permitted source reference. Each owner proves its own access, lifecycle, evidence and composition requirements. No fixture-only or library-only test substitutes for real owner integration. |

G4 applies when these owners are implemented and integrated; neither this specification nor G3 establishes their operational acceptance.
