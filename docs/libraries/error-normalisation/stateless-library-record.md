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

The library does not inspect exceptions, perform recovery, dispatch events or determine business outcomes. It neither stores information nor creates or requires infrastructure resources. Callers use its public contract rather than reproduce common validation or projection rules. A source can use it to classify an expected validation failure, return the same public denial for missing and inaccessible resources, represent an uncertain provider or transaction outcome without promising a retry, and prepare a safe HTTP problem or diagnostic record from the same source facts. Browser consumers can present approved message references; they must not receive private catalogues or diagnostic context to do so.

Apply the [Information architecture](../../architecture/information.md#canonical-public-contracts), [Architecture](../../standards/architecture-standard.md), [Engineering](../../standards/engineering-standard.md), [Security](../../standards/security-standard.md), [Privacy](../../standards/privacy-standard.md), [Composition](../../standards/composition-standard.md) and [TypeScript Package](../../standards/typescript-package-standard.md) Standards and applicable shared requirements of the [Capability Standard](../../standards/capability-standard.md). Problem Details conforms to [RFC 9457](../../../RESOURCES.md#rfc-9457) and [RFC 9110](../../../RESOURCES.md#rfc-9110); apply relevant [OWASP ASVS V16](../../../RESOURCES.md#owasp-asvs-500-v16) controls at the assurance level required by the Security Standard.

## 2. Functional design and lifecycle

Every operation is a synchronous, deterministic, bounded transformation of caller-supplied data. It returns an independent result without mutating inputs, retaining state, invoking caller code, performing I/O, consulting a clock or relying on another operation to complete. Independent concurrent calls cannot affect one another.

Validate the complete catalogue before resolving a code. A source may reuse an immutable catalogue across calls. Each call must establish that the selected complete catalogue is valid; no global registry, retained cache, lookup against a previous revision or reliance on a caller's claim of validation is permitted. Work and output size must remain bounded by the following limits and a fixed set of supported fields; validation must not enumerate arbitrary object graphs.

| Input | Maximum or constraint |
|---|---|
| Catalogue | 256 definitions; dense list, including an empty list |
| Token | 96 ASCII characters, at least one; starts alphanumeric, followed only by alphanumeric characters, underscore, dot, colon or hyphen |
| Message parameters | 16 distinct named entries, each name and token value within the token limit |
| Result size | One definition and at most two independent views per normalisation; a normalised result serialised as UTF-8 JSON is at most 16 KiB, a Problem Details body at most 64 KiB |
| Problem Details | Title: 256 UTF-16 code units; detail and each URI reference: 2,048 code units; fixed allowlist of bounded extensions |

Preserve schema version 1 bounds and compatible behaviour. Publish all limits in the root contract and public definitions. Reject oversized inputs before performing unbounded work. Read only own data properties of trusted data; do not coerce values, invoke accessors, traverse prototypes or inspect arbitrary raw errors, including proxies, cyclic values, causes and aggregates. Catalogue, context, disclosure and formatting facts must be trusted, caller-created plain data records and dense arrays, not arbitrary objects from a request or provider; proxies and executable objects are outside that trust boundary because JavaScript cannot inspect them safely in general. An adapter may supply an untrusted primitive code for matching, but no other raw provider value enters a trusted record without source approval. Treat inherited properties as absent. A required accessor or supplied accessor in a definition is invalid; an optional context or disclosure accessor cannot grant authority or establish a fact. Optional data fields with value undefined are absent, except an explicitly supplied reference disclosure choice denies the legacy approval as stated in §3. Inspect only named properties and bounded list entries; ignore unknown fields without copying or enumerating them. Reject sparse lists and invalid entries, including a list with a missing own entry. Do not use supplied names as object-property paths or executable keys.

On invalid or unsupported input, return the specified safe result without exposing protected information or recursively invoking error handling. A failed projection cannot change the underlying operation or its known outcome. The library has no persistent or shared mutable state. **Persistence, transactions, information retention, expiry, migration of stored data, scheduling, asynchronous work, authoritative time, cache and operational lifecycle — Not Applicable:** each call completes when its result is returned and owns no resource to retain, cancel, recover or reconcile. The source alone reconciles the operation whose error is represented. Repeated calls with the same accepted inputs return equivalent values, not evidence that the source repeated or completed work. No caller may mutate a returned object to affect another call.

The supported workload is one source error at a time, including high-frequency failure paths and independent concurrent consumers. Work and temporary allocation must grow at most linearly with the number of bounded definitions and parameters, plus the bounded lengths of selected strings; no quadratic catalogue comparisons, unbounded recursion or input-dependent provider calls. A maximum-size valid catalogue and parameter list must normalise within a warmed p95 of 10 ms and p99 of 25 ms on each accepted reference Node and browser environment (see §7). These are reference acceptance targets, not a guarantee for a suspended or resource-starved process. The library never waits on another artefact. Callers own request-rate and aggregate batch limits.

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
| Context: message parameters | List of named values | Optional; unique token names; values are tokens, safe integers or booleans; list order retained, never interpreted as property paths |
| Disclosure | Optional boolean choices | `publicCode`, `publicField`, `publicCorrection`, `publicParameters`, `publicSource`, `publicOutcome`; `diagnostic`, `diagnosticField`, `diagnosticCorrection`, `diagnosticParameters`, `diagnosticCorrelation`, `diagnosticCause`; legacy `correlation`. All default to denied, subject to the legacy rule below. |
| Resolution | Lookup state | Required; recognised lookup alone includes validated definition, source and revision |
| Classification | Resolution, outcome, retry | Required; resolved definition provides category and optional severity |
| Normalised result | Lookup state, public view, diagnostic view | All required; full result restricted to trusted source code |
| Public view | Schema version, code, category, message key, retry | Required; optional field, correction key, parameters, source and outcome only under respective approvals. Source is a public artefact identifier, never a tenant or private provider identifier. |
| Diagnostic view | Schema version, code, category, message key, retry, outcome | Required; optional source, revision, severity, field, correction key, parameters, correlation and cause subject to diagnostic disclosure; public approvals do not grant diagnostic disclosure |
| Message reference | Key; optional field, correction key and parameters | Validated message references only, not translated text |
| Response facts | Status, title; optional type, detail and instance | Approved HTTP response facts as defined below; not an HTTP request or response object |
| Format result | Discriminated result, Problem Details body | `state: formatted` with `body`, or `state: fallback` with the fixed generic `body` and source-side `reason` |

Each token and list follows §2. The public contract names the fields `schemaVersion`, `source`, `revision`, `definitions`, `inputCode`, `code`, `category`, `messageKey`, `retry`, `severity`, `field`, `correctionMessageKey`, `outcome`, `retrySafe`, `correlation`, `cause`, `parameters` (entries `name` and `value`), `resolution`, `public`, `diagnostic` and message-reference `key`. Required fields are present in every applicable variant; absent optional fields are omitted, not set to null. Missing context or disclosure is permitted. Invalid optional context values do not establish facts or grant disclosure. No identifier, timestamp, identity or outcome is generated or inferred. Public results are safe only for their approved audience; diagnostic and resolution results are restricted source-side information. No raw exception or private catalogue is part of either projection.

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
| `failed` | Work failed; rollback is not established and partial effects may be known |
| `cancelled` | Work cancelled; rollback is not established |
| `timed_out` | Time limit elapsed; final effect may be unknown |
| `uncertain` | Effect explicitly in doubt |
| `unknown` | No reliable outcome supplied |
| `not_committed` | Proof that the relevant change did not take effect |
| `committed` | Proof that the relevant change took effect |

### Operations

The following seven identifiers describe the complete intended public callable interfaces. Each call is synchronous, has no side effects and requires trusted source facts or an already approved view as stated. Only trusted callers may use full results; there are no library-owned IAM permissions. Publish the existing camel-case root functions and constants for compatible consumption, and the new intended operations through the same root package.

| Typed operation | Input → Output |
|---|---|
| `resolve-definition` | Selected code and catalogue → resolution |
| `classify-error` | Selected code, catalogue and optional context → classification |
| `normalise-error` | One request record containing catalogue, optional inputCode, context and disclosure → normalised result, including sanitisation |
| `sanitise-error` | Same facts and disclosure → equivalent safe projections, including internal diagnostic correlation and cause preservation; compatible legacy call returns the same result as normalisation |
| `prepare-message-reference` | Approved key, optional field, parameters and optional correction message key → safe message reference |
| `qualify-retry-advice` | Source definition and optional context → qualified retry hint; validate the definition against the same field rules before using it |
| `format-standard-error` | Approved public view and trusted response facts → discriminated format result with bounded RFC 9457 Problem Details body |

The preferred normalisation and sanitisation calls accept a single request record and no raw error. Retain the existing positional signatures accepting an opaque raw argument, selected code, catalogue, optional context and optional disclosure. Distinguish the forms by their argument count, never by inspecting raw input. Preserve the existing message-reference call with key, optional field and optional parameters; the correction key is an additional optional argument. Standalone operations apply the same validation, disclosure and fallback rules as normalisation; callers must not need to repeat those rules. Resolve and classify expose a discriminated recognised variant with source, revision and an independent validated definition, or a non-recognised variant containing only the lookup state (and, for classification, outcome and retry). Invalid inputs never return partially validated definitions.

### Definition validation and classification

Check schema version before interpreting definitions. A missing or malformed version is invalid; a valid but unsupported version is incompatible. For a supported version validate all required and supplied optional definition fields, catalogue bounds and dense entries. Reject duplicate input codes and aliases that map to the same stable code but disagree on any other definition field, including correction key. The source owns stable meanings across revisions.

| Lookup state | Meaning |
|---|---|
| `recognised` | Valid catalogue and matching valid code |
| `unknown` | Valid catalogue but no match, or code omitted/undefined; null and other malformed codes are invalid |
| `invalid` | Malformed code or catalogue, excessive input or conflicting definitions |
| `incompatible` | Well-formed unsupported schema version |

Return matched details only for recognised lookups. Check version, then complete catalogue, then selected code; an unsupported valid version takes precedence over other catalogue or code defects. Lookup certainty and outcome certainty are independent; an unknown mapping does not erase a known outcome. The generic tuple below is the library-owned failure representation, not a replacement for source-owned codes. Unknown, invalid and incompatible lookup states distinguish absent mappings, malformed input and unsupported versions for source-side correction. The source may correct its code/catalogue or select a compatible revision and repeat the pure transformation; none of these states warrants repeating a domain operation.

### Normalisation and disclosure

Every view carries the supported schema version. The generic projection has code and category `unclassified`, message key `error.unclassified` and retry `unknown`, with no optional or mapped fields. The diagnostic view also retains the valid supplied outcome, or `unknown`.

Default to generic projections. For a recognised mapping, `publicCode: true` permits mapped code, category, message key and qualified retry together. Field, correction and parameters each require their named further public approval. Public source and outcome are separately opt-in under `publicCode`; public source is the validated catalogue source and public outcome is the validated source outcome or `unknown`. Independent `diagnostic: true` permits mapped code, category, source, revision, message key, severity and qualified retry, together with outcome; field, correction and parameters each require their named further diagnostic approval. Correlation and cause each require diagnostic approval and their own explicit permission; never include them in the public view. For legacy callers, combined `correlation: true` applies to each reference only when its separate choice is absent as an own property; any supplied non-true value or accessor denies that reference. Correlation and cause preservation is internal behaviour of normalisation and sanitisation, not a separate public operation. Validate each token independently and include approved references only in the diagnostic view of a recognised mapping; never generate an identity or reference, perform a lookup solely for correlation, or grant disclosure.

Only an own boolean true grants an approval. Withhold optional details if the enclosing approval is absent. Choices must be evaluated independently for each intended audience; no approval is inherited from another audience, account, role, tenant or previous call. The source must authorise the complete public envelope, including any originating artefact or outcome context it carries outside the projection. Where the Information architecture requires provenance and outcome knowledge for an authorised exchange, include the approved source and outcome in the recognised public view or the enclosing source-owned contract. Where disclosure is prohibited, use the generic view and withhold the protected facts; do not infer them from code or status. On unrecognised, invalid or incompatible mappings return generic views with the actual resolution and valid outcome. On projection failure return safe generic views and an invalid resolution without losing a validated outcome. Invalid optional field, correction or reference values are omitted; a malformed definition is invalid as a whole. No unexpected failure is passed back through normalisation recursively. The source may deliberately use identical generic public views for forbidden and not-found cases.

Validate every parameter before including any; an invalid, absent or empty list is omitted. For standalone message reference preparation an invalid main key returns only the generic message key; omit invalid optional field and correction keys independently. Preserve only approved corrections and parameters, never invent wording or corrective actions.

### Retry qualification

Retain the definition's `no`, `conditional` or `unknown` advice. Retain `yes` only when the source explicitly confirms retry safety and the outcome is rejected, failed or not committed; otherwise reduce it to conditional. Unrecognised or invalid definitions give unknown advice. Timeout, cancellation, uncertainty or status alone never proves commitment, rollback or retry safety. The source decides whether to retry, investigate or compensate. A failed outcome can coexist with committed partial effects; the source must establish that repeating the action is safe even in that case before asserting retrySafe. A pending operation or known partial result remains in the owning command/result contract; normalisation must not replace it or claim complete rollback, full commitment or unknown knowledge contrary to that contract. Backoff, Retry-After, idempotency keys, deadlines, retry counters and reconciliation receipts are source or transport responsibilities, not inferred from the hint.

### Problem Details

Format only approved public information and trusted, caller-selected response facts. Do not infer HTTP status or business outcome from classification. The representation contains:

| Field | Rule |
|---|---|
| `type` | Approved URI reference; defaults to `about:blank` |
| `status` | Required integer in the HTTP error range 400–599 |
| `title` | Required safe short problem title; for `about:blank`, use the recommended status phrase or approved translation where defined |
| `detail` | Optional approved plain text for this occurrence |
| `instance` | Optional approved URI reference that reveals no protected information |
| Extensions | Only the approved public view's schema version, code, category, message key, retry, optional field, correction key, parameters, source and outcome; omit unapproved or absent values. No arbitrary extensions |

Validate the complete approved public view against its supported schema and fixed fields, not a diagnostic or arbitrary exception shape. Reject known diagnostic-only fields (revision, severity, correlation and cause), whether valid or invalid, rather than stripping them and accidentally accepting a diagnostic result. The absence of these fields does not prove that a view has been approved for publication: the source must pass the public projection, not a diagnostic projection or whole result, and must establish current disclosure authority before formatting. Do not copy unknown fields. Validate all supplied response facts, length limits and URI syntax without fetching resources. Titles must be non-empty; title and detail are plain Unicode text with no unpaired surrogates or C0/C1 control characters (including DEL). Non-empty URI references use RFC 9457's URI-reference syntax, including valid percent escapes; permit HTTP(S), URN and relative references, plus `about:blank` for type only. Reject active or unsupported schemes, network-path references, embedded credentials and raw or percent-encoded control characters. Relative references require an unambiguous response base chosen by the transport owner; the library neither resolves nor dereferences them. Sources must not include private identifiers or secrets in URI paths, queries or fragments. The caller approves the disclosure and semantic correctness of every value, including response text and status; syntactic validation cannot establish either. An approved problem type identifies a stable problem meaning, not an individual failure or internal implementation. For a successful formatting call return `formatted` and the body. Return `fallback` with a source-side reason (`invalid-public-view`, `invalid-response-facts` or `projection-failed`, in that validation order) and a body containing only `type: about:blank`, `status: 500` and `title: Internal Server Error` on failure. Never disclose the reason as an extension. The transport owner sends the body's actual status with `application/problem+json`, honours its own access and cache controls and must not treat formatting success or fallback as source outcome evidence. Context-appropriate output encoding remains with the presenter; no HTML, executable markup or raw provider response is generated.

**HTTP endpoints, external transport and system integrations, events and messaging, stored-data queries, import/export and discovery/reporting — Not Applicable:** these are direct transformations of supplied values, not services or data ownership. RFC 9457 formatting is the supported interchange representation, not a library HTTP endpoint or provider adapter. No filter, sort, pagination, bulk operation or API gateway procedure applies; the source enforces identical authority and procedural constraints on every route and typed operation, including direct invocation.

## 4. Roles, permissions and data protection

The caller establishes identity, assurance, tenant and resource scope and authorises disclosure before using any result. The library enforces supplied choices but does not authenticate users, evaluate entitlements, grant access or establish cross-tenant linkage. A reference proves neither authority nor custody. Every call belongs to its source operation and authorised audience, whether public, accountless, personal, organisational, tenant or platform-wide. The source must select the correct catalogue, context and audience decisions for that operation from trusted scope and current authority; do not obtain disclosure from request flags, membership names or unverified client claims. Tenant and group hierarchies, organisation, subscription, account ownership and platform administration confer no implicit disclosure or cross-tenant linkage. Re-evaluate authority at each disclosure, including when a prior result is reused; do not reuse another scope's diagnostic result or authorisation. If scope, identity, assurance or permission cannot be established, return only the appropriate generic public view; the source must also align status, response body, headers, references and observable behaviour where existence must be concealed. No library-owned identity, permission, role, tenancy, entitlement or approval vocabulary applies.

Keep secrets, personal data, raw messages, stacks and provider payloads out of catalogues, parameters, references and results. Syntactic validity cannot establish disclosure safety. Only the authorised public view may cross the relevant trust boundary; diagnostic views, classification and resolution remain restricted to authorised recipients. The source also controls response status and text to avoid existence disclosure. The library must not log or recursively report its own failures, manufacture accountable evidence or infer identity, time or outcome.

No library-owned records, retention, storage register, permissions, regulatory decisions or approval workflows apply. **Logging, auditing and operational telemetry — Not Applicable as library-owned emissions:** lookup state, formatter reason and separately approved diagnostic view provide bounded source-side diagnostic facts, not a log event, audit assertion or trace. The responsible source decides whether to emit a diagnostic or evidence event through its own public contracts, including trusted scope, actor, time, event type and source outcome where required; the library neither supplies fabricated values nor calls those services. If a sink fails, preserve the source outcome and mandatory evidence rules; do not recursively normalise a diagnostic delivery failure or treat error projection as evidence custody. Source owners remain responsible for their legal, privacy, evidence and recovery obligations. Diagnostic projections are advisory information, not evidence of successful delivery or the underlying operation.

## 5. Dependencies and composition

**Artefact dependencies, infrastructure provisioning, managed configuration and startup/shutdown — Not Applicable:** no required or optional artefact contracts, infrastructure resources, runtime dependencies, persistent configuration, registration or startup/shutdown services apply in any supported mode, including Problem Details and legacy calls. Neither Configuration, Clock, IAM, Cryptographic, Help, Logging, Audit, Reporting, Caching nor Message Queue is a runtime dependency. Source-side use of their contracts remains the source owner's responsibility. Catalogues and disclosure choices are per-call inputs, not shared settings. There is no provider to bind or initialise and no reverse dependency on consumers, including Help, Logging and Audit.

Consume directly through the public TypeScript package. The environment-independent source follows the governing source-directory convention; generated ESM and declarations are independently consumable through root exports without consumer compilation, install scripts or Nuxt. The root `CONTRACT.md` defines supported runtimes, all public types and operations, limits, compatibility and safe failure behaviour. Publish authoritative, versioned public definitions and ensure their semantic conformity with validation, generated output and documentation; consumers use those definitions rather than maintain divergent copies.

Preserve compatible public values, calls, result fields and default behaviour, including legacy sanitisation and correlation approval. Unsupported schema versions remain distinguishable from invalid input. Compatible changes must not require consumer rewrites. Apply ADR-0008 and ADR-0016; the capability composition ceiling does not justify artificial setup for a directly consumed library.

## 6. Presentation, help and internationalisation

**Presentation — Not Applicable:** no screens, routes, rendering or embedding. Consumers own accessible error presentation under the [Presentation Standard](../../standards/presentation-standard.md) and [WCAG 2.2](../../../RESOURCES.md#wcag-22), including applicable Level A and AA error identification (3.3.1), suggestions (3.3.3), prevention (3.3.4) and status announcements (4.1.3).

**Native help — Not Applicable:** no user-facing operation or help contribution. Developer integration guidance belongs in the root public contract and applicable developer documentation.

**Internationalisation resources — Not Applicable:** the library owns message reference semantics, not displayed wording or translations. Source and presenting owners supply source messages, safe generic fallback and approved corrections under ADR-0011. Approved field and parameter references support accessible localised presentation without disclosure of protected data. The presenter selects the locale, applies its normal language fallback and formatting, uses a generic localised error when an approved key is missing, and never displays a raw key, unapproved parameter or exception to the user as fallback. The source or presenter provides an accessible correction only if it is known and approved; the library does not invent corrective actions. Document catalogue construction and revisioning, approved parameter semantics, denial defaults, safe boundary handling, retry/outcome distinctions, legacy and current calls, Problem Details and all failure variants in the developer contract.

## 7. Acceptance criteria

| Gate | Outcome / requirement reference | Acceptance condition |
|---|---|---|
| G2 | Complete public contract (§§2–5) | Every intended interface and supported mode is implemented; versioned types, limits, validation, documentation, generated output and governing source layout agree; no consumer reimplementation or placeholders |
| G3 | Independent consumption and compatibility (§§2, 5) | Independent Node and browser consumers use root CONTRACT.md alone and the canonical exports, without runtime dependencies, framework, setup or copied rules; compatible legacy and current calls preserve semantics |
| G3 | Catalogue, classification and message correctness (§3) | Boundary inputs, schema versions, duplicates, alias consistency, optional values, message references and all lookup states produce specified results |
| G3 | Disclosure and privacy (§§3–4) | Default denial, independent approvals, invalid parameters, legacy denial precedence, unknown mappings and forbidden/not-found concealment produce only permitted views; raw errors remain unread |
| G3 | Outcome, retry and correlation integrity (§3) | Every defined retry/outcome combination and reference approval preserves source authority, uncertainty and independent controls |
| G3 | Bounded reliability (§2) | At empty, typical, maximum and oversized input sizes, verify declared output size limits, linear work and temporary allocation, deterministic results and independence across parallel consumers. Include sparse lists, inherited values, accessors, cyclic raw values, hostile raw proxies, extra fields, malformed tokens and unsupported versions. No mutation, unsafe reads, external calls or recursive failure handling. On each documented accepted reference Node and browser environment, measure at least 10,000 warmed calls of a 256-definition catalogue (last-entry match, 16 parameters, both projections enabled), reporting p95 ≤10 ms and p99 ≤25 ms, environment, sample size, peak temporary allocation and any variance. Repeat unknown and oversized rejection paths; verify bounded output and no retained per-call state across 10,000 repeated calls. |
| G3 | Standard error formatting (§3) | Exercise every supported body field, optional-field absence, all format result variants, status limits, malformed/active URI references, text and length boundaries, diagnostic-only fields and forged extra fields; generic fallback contains precisely three fixed members and the source-side reason never crosses the wire. No inferred status, private text or arbitrary extensions. |
| G3 | Scope and provenance (§§3–4) | Use distinct catalogues and different approvals for public, personal, tenant, cross-tenant and platform cases, including identical codes in different catalogues; demonstrate per-call isolation, separate source/outcome approval and absence of private references. A valid known source outcome survives unknown mappings in the diagnostic result and remains unchanged by formatting failure; no view establishes identity, entitlement or commitment. |
| G4 | Actual source and host consumption (§§1, 3–6) | Exercise representative real source paths: denied or missing protected resource with indistinguishable approved response, field validation with approved correction and localised accessible presentation, unknown dependency/commit outcome with no automatic retry, and an approved HTTP Problem Details response. Demonstrate canonical contract use without duplicated common rules, preserved source outcomes and access boundaries, separate diagnostic/evidence custody and unchanged compatible legacy consumers; direct invocation cannot bypass source authority. |

No real provider, persistence, native GUI or independent operational service acceptance is required. Telemetry consumers apply the applicable [OpenTelemetry error conventions](../../../RESOURCES.md#opentelemetry-error-recording); error projection does not replace diagnostic or accountable evidence acceptance.
