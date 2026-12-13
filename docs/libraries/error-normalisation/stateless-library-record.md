# Error Normalisation

**Summary:** A stateless library that turns source-owned error facts into consistent, safe public and diagnostic results.

## 1. Purpose and ownership

Error Normalisation provides a common representation of errors for independent Node and browser consumers. It validates source definitions, classifies errors, controls disclosure, qualifies retry advice and prepares message references and standard error representations. It owns the shared error contract and transformation rules, not the underlying failure or its consequences.

| Responsibility outside the artefact | Owner |
|---|---|
| Error definitions, provider-specific mappings, actual outcome and recovery, including retry, reconciliation and compensation | Originating artefact |
| Identity, tenant scope, access, disclosure and correlation authority | Originating artefact or authorised host |
| Transport status, response delivery, message wording and accessible presentation | Originating artefact or presenting owner |
| Diagnostic delivery and custody, accountable evidence, metrics and traces | Originating artefact and designated Logging, Audit and Observability owners |

The library does not inspect exceptions, perform recovery, dispatch events or determine business outcomes. It neither stores information nor creates or requires infrastructure resources. Callers use its public contract rather than reproduce common validation or projection rules.

Apply the [Information architecture](../../architecture/information.md#canonical-public-contracts), [Architecture](../../standards/architecture-standard.md), [Engineering](../../standards/engineering-standard.md), [Security](../../standards/security-standard.md), [Privacy](../../standards/privacy-standard.md), [Composition](../../standards/composition-standard.md) and [TypeScript Package](../../standards/typescript-package-standard.md) Standards and applicable shared requirements of the [Capability Standard](../../standards/capability-standard.md). Problem Details conforms to [RFC 9457](../../../RESOURCES.md#rfc-9457) and [RFC 9110](../../../RESOURCES.md#rfc-9110); apply relevant [OWASP ASVS V16](../../../RESOURCES.md#owasp-asvs-500-v16) controls at the assurance level required by the Security Standard.

## 2. Functional design and lifecycle

Every operation is a synchronous, deterministic, bounded transformation of caller-supplied data. It returns an independent result without mutating inputs, retaining state, invoking caller code, performing I/O, consulting a clock or relying on another operation to complete. Independent concurrent calls cannot affect one another.

Validate the complete catalogue before resolving a code. A validated immutable catalogue may be reused without changing validation guarantees. Work and output size must remain bounded by the following limits and a fixed set of supported fields; validation must not enumerate arbitrary object graphs.

| Input | Maximum or constraint |
|---|---|
| Catalogue | 256 definitions; dense list, including an empty list |
| Token | 96 ASCII characters, at least one; starts alphanumeric, followed only by alphanumeric characters, underscore, dot, colon or hyphen |
| Message parameters | 16 distinct named entries |
| Problem Details | Title: 256 UTF-16 code units; detail and each URI reference: 2,048 code units; fixed allowlist of bounded extensions |

Preserve schema version 1 bounds and compatible behaviour. Publish all limits in the root contract and public definitions. Reject oversized inputs before performing unbounded work. Read only own data properties of trusted data; do not coerce values, invoke accessors, traverse prototypes or inspect arbitrary raw errors, including proxies, cyclic values, causes and aggregates. Caller policy objects must be plain trusted data; executable objects and proxies are outside that trust boundary.

On invalid or unsupported input, return the specified safe result without exposing protected information or recursively invoking error handling. A failed projection cannot change the underlying operation or its known outcome. The library has no persistent or shared mutable state, transaction, retention, expiry, asynchronous work, provider recovery or operational lifecycle.

## 3. Public interfaces

### Information model

All information is transient and supplied or derived during a call. The source owns the facts and catalogue revision; the library owns the common schema, validation and projections. Catalogue identity is the combination of source and revision; stable codes are scoped to the source. Consumers must preserve source context where a public projection omits it. Catalogue identity and codes are not access credentials.

| Model / field | Type | Meaning and constraints |
|---|---|---|
| Catalogue: schema version | Positive safe integer | Required; supported version is 1 |
| Catalogue: source, revision | Tokens | Both required; source identifies the originating authority, revision identifies its mapping |
| Catalogue: definitions | List of definitions | Required; within §2 limits; input codes unique within catalogue |
| Definition: input code, stable code | Tokens | Both required; source-selected mapping and stable meaning respectively |
| Definition: category, message key, retry | Category, token, retry hint | All required; classification, localisable message reference and source advice |
| Definition: severity, field, correction message key | Severity, token, token | Each optional; importance, safe field reference and approved correction reference |
| Context: outcome, retry safety | Outcome, boolean | Each optional; source-attested facts; defaults unknown and not confirmed |
| Context: correlation, cause | Opaque tokens | Each optional; source-provided diagnostic linkage only |
| Context: message parameters | List of named values | Optional; unique token names; values are tokens, safe integers or booleans |
| Disclosure | Optional boolean choices | Separate public and diagnostic approvals and their field, correction and parameter approvals; independent diagnostic correlation and cause approvals; absent or non-true choices deny |
| Resolution | Lookup state | Required; recognised lookup alone includes validated definition, source and revision |
| Classification | Resolution, outcome, retry | Required; resolved definition provides category and optional severity |
| Normalised result | Lookup state, public view, diagnostic view | All required; full result restricted to trusted source code |
| Public view | Schema version, code, category, message key, retry | Required; optional field, correction key and parameters only under respective approvals |
| Diagnostic view | Public view shape plus outcome | Required outcome; optional source, revision, severity, correlation and cause subject to diagnostic disclosure |
| Message reference | Key; optional field, correction key and parameters | Validated message references only, not translated text |

Each token and list follows §2. Missing context or policy is permitted. Invalid optional context values do not establish facts or grant disclosure. No identifier, timestamp, identity or outcome is generated or inferred.

| Category | Meaning |
|---|---|
| `invalid` | Request or input violates source rules |
| `unauthenticated` | Identity proof is absent or invalid |
| `forbidden` | Access or action is not allowed |
| `not_found` | Item not found or its existence withheld |
| `conflict` | Request conflicts with known state or rules |
| `throttled` | Rate or usage limit reached |
| `unavailable` | Required resource or service unavailable |
| `internal` | Source identifies an internal fault |
| `unclassified` | No safe, known classification |

Severity values are `info`, `warning`, `error` and `critical`. Retry values are `yes`, `no`, `conditional` and `unknown`; none grants permission to execute.

| Outcome | Source knowledge |
|---|---|
| `rejected` | Request refused |
| `failed` | Work failed; rollback is not established |
| `cancelled` | Work cancelled; rollback is not established |
| `timed_out` | Time limit elapsed; final effect may be unknown |
| `uncertain` | Effect explicitly in doubt |
| `unknown` | No reliable outcome supplied |
| `not_committed` | Proof that the relevant change did not take effect |
| `committed` | Proof that the relevant change took effect |

### Operations

The following identifiers describe intended public interfaces, not implementation symbols. Only trusted callers may use full results; there are no library-owned IAM permissions.

| Typed operation | Input → Output |
|---|---|
| `resolve-definition` | Catalogue and selected code → resolution |
| `classify-error` | Catalogue, selected code and optional context → classification |
| `normalise-error` | Catalogue, selected code, optional context and disclosure → normalised result, including sanitisation |
| `sanitise-error` | Same facts and disclosure → equivalent safe projections; compatible legacy call returns the same result as normalisation |
| `prepare-message-reference` | Approved key, optional field, correction key and parameters → safe message reference |
| `qualify-retry-advice` | Validated definition and optional context → qualified retry hint |
| `preserve-correlation` | Optional opaque references and disclosure → permitted diagnostic references only |
| `format-standard-error` | Approved public view and trusted response facts → bounded framework-neutral standard error data, including RFC 9457 Problem Details |

The preferred normalisation operation accepts no raw error. Retain compatible legacy calls that accept an opaque raw argument without reading it. Standalone operations apply the same validation, disclosure and fallback rules as normalisation; callers must not need to repeat those rules.

### Definition validation and classification

Check schema version before interpreting definitions. A missing or malformed version is invalid; a valid but unsupported version is incompatible. For a supported version validate all required and supplied optional definition fields, catalogue bounds and dense entries. Reject duplicate input codes and aliases that map to the same stable code but disagree on any other definition field, including correction key. The source owns stable meanings across revisions.

| Lookup state | Meaning |
|---|---|
| `recognised` | Valid catalogue and matching valid code |
| `unknown` | Valid catalogue but no match, or code absent |
| `invalid` | Malformed code or catalogue, excessive input or conflicting definitions |
| `incompatible` | Well-formed unsupported schema version |

Return matched details only for recognised lookups. Lookup certainty and outcome certainty are independent; an unknown mapping does not erase a known outcome.

### Normalisation and disclosure

Every view carries the supported schema version. The generic projection has code and category `unclassified`, message key `error.unclassified` and retry `unknown`, with no optional or mapped fields. The diagnostic view also retains the valid supplied outcome, or `unknown`.

Default to generic projections. For a recognised mapping, explicit public approval permits mapped code, category, message key and qualified retry together. Field, correction and parameters each require further public approval. Independent diagnostic approval permits mapped code, category, source, revision, message key, severity and qualified retry, together with outcome; field, correction and parameters each require further diagnostic approval. Correlation and cause each require diagnostic approval and their own explicit permission; never include them in the public view. For legacy callers, combined correlation approval applies to each reference only when its separate choice is absent; any explicit non-true choice denies that reference.

Only boolean true grants an approval. Withhold optional details if the enclosing approval is absent. On unrecognised, invalid or incompatible mappings return generic views with the actual resolution and valid outcome. On projection failure return safe generic views and an invalid resolution without losing a validated outcome. The source may deliberately use identical generic public views for forbidden and not-found cases.

Validate every parameter before including any; an invalid, absent or empty list is omitted. For standalone message reference preparation an invalid main key returns only the generic message key; omit invalid optional field and correction keys independently. Preserve only approved corrections and parameters, never invent wording or corrective actions.

### Retry qualification

Retain the definition's `no`, `conditional` or `unknown` advice. Retain `yes` only when the source explicitly confirms retry safety and the outcome is rejected, failed or not committed; otherwise reduce it to conditional. Unrecognised or invalid definitions give unknown advice. Timeout, cancellation, uncertainty or status alone never proves commitment, rollback or retry safety. The source decides whether to retry, investigate or compensate.

### Problem Details

Format only approved public information and trusted, caller-selected response facts. Do not infer HTTP status or business outcome from classification. The representation contains:

| Field | Rule |
|---|---|
| `type` | Approved URI reference; defaults to `about:blank` |
| `status` | Required integer in the HTTP error range 400–599 |
| `title` | Required safe short problem title; for `about:blank`, use the recommended status phrase or approved translation where defined |
| `detail` | Optional approved plain text for this occurrence |
| `instance` | Optional approved URI reference that reveals no protected information |
| Extensions | Only the approved public view's schema version, code, category, message key, retry, optional field, correction key and parameters; omit unapproved or absent values. No arbitrary extensions |

Validate types, published length limits, URI syntax and control characters without fetching resources. The source approves the disclosure and meaning of every value, including response text and status. Invalid formatting inputs return only `type: about:blank`, `status: 500` and `title: Internal Server Error`. The transport owner sends the returned status with `application/problem+json`; context-appropriate output encoding remains with the presenter.

HTTP endpoints, external transport, events, import/export, stored-data queries and discovery are not applicable: these are direct transformations of supplied values, not services or data ownership.

## 4. Roles, permissions and data protection

The caller establishes identity, assurance, tenant and resource scope and authorises disclosure before using any result. The library enforces supplied choices but does not authenticate users, evaluate entitlements, grant access or establish cross-tenant linkage. A reference proves neither authority nor custody.

Keep secrets, personal data, raw messages, stacks and provider payloads out of catalogues, parameters, references and results. Syntactic validity cannot establish disclosure safety. Only the authorised public view may cross the relevant trust boundary; diagnostic views, classification and resolution remain restricted to authorised recipients. The source also controls response status and text to avoid existence disclosure. The library must not log or recursively report its own failures, manufacture accountable evidence or infer identity, time or outcome.

No library-owned records, retention, storage register, permissions, regulatory decisions or approval workflows apply. Source owners remain responsible for their legal, privacy, evidence and recovery obligations. Diagnostic projections are advisory information, not evidence of successful delivery or the underlying operation.

## 5. Dependencies and composition

No required or optional artefact contracts, infrastructure resources, runtime dependencies, persistent configuration, registration or startup/shutdown services apply in any supported mode, including Problem Details and legacy calls. Catalogues and disclosure choices are per-call inputs, not shared settings. There is no provider to bind or initialise and no reverse dependency on consumers, including Help, Logging and Audit.

Consume directly through the public TypeScript package. The environment-independent source follows the governing source-directory convention; generated ESM and declarations are independently consumable through root exports without consumer compilation, install scripts or Nuxt. The root `CONTRACT.md` defines supported runtimes, all public types and operations, limits, compatibility and safe failure behaviour. Publish authoritative, versioned public definitions and ensure their semantic conformity with validation, generated output and documentation; consumers use those definitions rather than maintain divergent copies.

Preserve compatible public values, calls, result fields and default behaviour, including legacy sanitisation and correlation approval. Unsupported schema versions remain distinguishable from invalid input. Compatible changes must not require consumer rewrites. Apply ADR-0008 and ADR-0016; the capability composition ceiling does not justify artificial setup for a directly consumed library.

## 6. Presentation, help and internationalisation

**Presentation — Not Applicable:** no screens, routes, rendering or embedding. Consumers own accessible error presentation under the [Presentation Standard](../../standards/presentation-standard.md) and [WCAG 2.2](../../../RESOURCES.md#wcag-22), including applicable Level A and AA error identification (3.3.1), suggestions (3.3.3), prevention (3.3.4) and status announcements (4.1.3).

**Native help — Not Applicable:** no user-facing operation or help contribution. Developer integration guidance belongs in the root public contract and applicable developer documentation.

**Internationalisation resources — Not Applicable:** the library owns message reference semantics, not displayed wording or translations. Source and presenting owners supply source messages, safe generic fallback and approved corrections under ADR-0011. Approved field and parameter references support accessible localised presentation without disclosure of protected data.

## 7. Acceptance criteria

| Gate | Outcome / requirement reference | Acceptance condition |
|---|---|---|
| G2 | Complete public contract (§§2–5) | Every intended interface and supported mode is implemented; versioned types, limits, validation, documentation, generated output and governing source layout agree; no consumer reimplementation or placeholders |
| G3 | Independent consumption and compatibility (§§2, 5) | Independent Node and browser consumers use root CONTRACT.md alone and the canonical exports, without runtime dependencies, framework, setup or copied rules; compatible legacy and current calls preserve semantics |
| G3 | Catalogue, classification and message correctness (§3) | Boundary inputs, schema versions, duplicates, alias consistency, optional values, message references and all lookup states produce specified results |
| G3 | Disclosure and privacy (§§3–4) | Default denial, independent approvals, invalid parameters, legacy denial precedence, unknown mappings and forbidden/not-found concealment produce only permitted views; raw errors remain unread |
| G3 | Outcome, retry and correlation integrity (§3) | Every defined retry/outcome combination and reference approval preserves source authority, uncertainty and independent controls |
| G3 | Bounded reliability (§2) | At published maximum inputs and oversized or malformed inputs, demonstrate finite work and output, deterministic results, independent concurrent calls, no mutation, unsafe reads, external calls or recursive failure handling; measure time and memory against documented bounds |
| G3 | Standard error formatting (§3) | Valid bounded RFC 9457 representations and generic invalid-input fallback; no inferred status, private text or arbitrary extensions |
| G4 | Actual source and host consumption (§§1, 3–6) | Representative consuming artefacts and host paths use the canonical contract without duplicated rules, preserve source outcomes and access boundaries, and present approved localised errors accessibly; compatible upgrades do not require unrelated consumer changes |

No real provider, persistence, native GUI or independent operational service acceptance is required. Telemetry consumers apply the applicable [OpenTelemetry error conventions](../../../RESOURCES.md#opentelemetry-error-recording); error projection does not replace diagnostic or accountable evidence acceptance.
