# Template Engine — Stateless Library Record

**Summary:** Parse, validate and expand reusable templates against explicit authorised data, producing deterministic, bounded output without executing arbitrary code.

## 1. Purpose and ownership

Template Engine owns a restricted, versioned Liquid-compatible language, its schema-aware validation, evaluation, escaping, supported filters, diagnostics and capability descriptions. Page Builder, Publisher, Configuration and other callers use the same engine rather than implement competing interpreters. The library is independently consumable in Node and browser environments.

| Responsibility outside the artefact | Owner |
|---|---|
| Template definitions, revisions, approvals, persistence, authorised bindings and publication | Originating capability, including Publisher or Configuration |
| Expression editor, preview interaction and page composition | Page Builder (PB-06, PB-11–16, PB-25, STD-PB-07); other consuming presentation owners |
| Safe rich-text trees and their validation | Rich Text |
| Document encoding, delivery, attachment contracts and bytes | Export, source owner, File Library and Storage respectively |
| Business calculations, data retrieval, access decisions, workflow, notifications and audit | Respective source and authority owners |

No live data lookup, arbitrary code, business-state mutation, filesystem, network, credentials, provider access or stored template catalogue. A successful expansion is not an approval or permission to publish.

## 2. Functional design and lifecycle

### Language profile

The initial profile `liquid-restricted-v1` supports the following closed feature set. Publish the complete grammar, precedence, whitespace rules, filter signatures and compatibility examples in the public contract; unsupported constructs fail, never silently disappear. No claim of full Liquid or Shopify compatibility.

| Feature | Behaviour |
|---|---|
| Literal text and whitespace | Preserve literal text; support Liquid whitespace trimming and comments; comments produce no output. |
| Substitution | Double-brace expressions resolve explicitly declared named bindings, own record fields and zero-based list indices only; no implicit globals or coercion. |
| Expressions | String, boolean, null and finite safe numeric literals; field/index access, comparisons, and/or, contains for strings/lists; strict compatible operand types; Liquid precedence (right-to-left logical operators, no grouping parentheses); only false and null are false in conditions. Missing is distinct from null. |
| Conditions | if/elsif/else, unless and case/when; evaluate only the selected branch; short-circuit logical expressions. |
| Iteration | for over supplied ordered lists, with else, limit, offset, reversed, break and continue; bounded loop metadata (index, index0, first, last, length, rindex, rindex0). No generated ranges or iteration over arbitrary objects. |
| Local bindings | assign and capture within evaluation scope; no mutation of supplied values, reserved names or loop metadata; capture produces ordinary untrusted text. |
| Reusable fragments | render by literal name from explicitly supplied fragment map, with named bindings and isolated local scope; validate all reachable references; reject cycles, dynamic names and external includes. |
| Filters | Typed pipeline: default (null, false or empty string/list, with explicit allow_false), append, prepend, strip, upcase, downcase, replace, split, join, size, first, last, slice, sort, plus, minus, times, divided_by, modulo, round, escape, url_encode, format_number and format_date. Reject unknown filters, wrong arity/types, invalid indices, division by zero, overflow or non-finite results. Stable sort of homogeneous scalar lists; ordinal comparison, no implicit locale collation. Escape/url_encode produce tagged context-specific values, not universal safety claims; no raw/safe bypass. |

Use declared filter semantics, finite numbers within the safe integer magnitude, explicit rounding and a versioned locale-formatting profile; never rely on ambient locale, time zone or clock. Date formatting accepts explicit ISO 8601 instants and explicit supported time zone (UTC baseline); no 'now' or relative dates. Formatting supports en-GB initially and explicitly declared compatible locale data versions; unsupported locale, zone or format fails rather than silently falling back. A profile query exposes filter argument/result types, supported locale/zone/format options and context restrictions. Hosts cannot register executable helpers or extend grammar at runtime.

### Processing

Parse source and supplied fragments into an opaque immutable representation tied to the exact profile; report bounded structural diagnostics with source spans. Validate the complete reachable representation against the declared schema, fragment signatures, output context and limits before evaluation; reject unknown paths, incompatible types, unsafe interpolation positions and unsupported constructs even in unselected branches. Optional fields may be absent only where explicitly handled by default or by comparison with null; these two operations treat absence like null, while all other uses of an absent value reject with missing-binding. Required fields must be present. Validate actual supplied data before evaluation; undeclared fields, accessors, cycles and executable values are rejected. Expand only validated compatible input; recheck schema, profile and policy compatibility rather than trust a forged or stale representation. Return complete output or a typed failure with no partial output. Single-expression evaluation returns a typed data value for Page Builder; it uses the same language and validation, not a second interpreter.

Output contexts are explicit: plain text (no safety guarantee for embedding elsewhere), HTML text/quoted attribute interpolation (context-sensitive escaping; reject dynamic tag/attribute names, unquoted attributes, event handlers, script/style and other executable contexts; literal markup remains caller-controlled and requires downstream sanitisation), URL component (percent-encode UTF-8; not whole-URL approval), and structured JSON-compatible value (single expression with type preservation, no raw JSON concatenation; caller serialises). Reject unsupported contexts, conflicting escape tags and interpolation into URL-bearing HTML attributes. Callers construct and validate whole URLs separately before safe embedding. Encoded values are accepted only in their matching context; escaping does not grant content or URL authority. Rich Text and consuming owners revalidate their respective output formats. No Markdown, PDF, DOCX or other format safety implied by text expansion.

### Limits and isolation

Per-call ceilings below are proposed initial profile requirements. Callers may lower, never raise them. Validate limits before work; a later validation or expansion may only retain or lower earlier limits, never increase them. Count all reachable fragments, filter intermediate values and evaluation work cumulatively. Do not truncate a successful result.

| Resource | Maximum |
|---|---|
| Combined UTF-8 template and fragment source | 128 KiB; 64 fragments; 32 nesting levels |
| Schema and bindings | 1 MiB UTF-8 canonical data each; 32 levels; 16,384 aggregate nodes each |
| Parsed representation | 16,384 nodes; 16 nested fragment calls |
| Iteration and evaluation | 10,000 cumulative loop iterations; 100,000 evaluation steps including filter element processing |
| Output and intermediate data | 1 MiB UTF-8 output; 4 MiB aggregate live intermediate values, including encoded text |
| Diagnostics | 32 entries; indicate additional diagnostics omitted |

Charge input validation, parsing, comparisons, sorting, string scans, encoding and formatting against bounded work proportional to processed elements/bytes; publish precise accounting, including a maximum cumulative 32 MiB processed UTF-8 bytes. Reject before exceeding a limit. No unbounded allocation, blocking I/O, wall-clock-dependent success or automatic retry. For representative 10 KiB templates, 100 KiB bindings and 1,000 loop iterations, target p95 parse+validate+expand ≤100 ms on documented reference Node and browser environments, measured after warm-up over at least 100 independent calls; report hardware, runtime, concurrency and peak memory. Independent concurrent calls must not share mutable evaluation state; callers bound aggregate concurrency. No internal persistent or cross-call cache: callers may retain immutable parsed/validated values and must revalidate when inputs or profile change.

**Not Applicable (CDC-07, 10, 38):** no stored records, transactions, migrations, retention, backup, asynchronous jobs, events, outbox, search, reporting or derived information services. Values are transient or explicitly retained by callers; discard failed intermediates. No separate cancellation lifecycle for synchronous bounded calls.

## 3. Public interfaces

All values are caller-owned inputs or derived immutable results, with no generated identity, timestamp or permission. Versioned portable source, schema and data use schema version 1; parsed and validated handles are opaque, runtime-local and not portable. A consumer may exchange the original versioned values and reparse them. Unknown versions fail explicitly.

| Model / field | Type | Contents |
|---|---|---|
| Profile | Stable token | Exact supported language revision; descriptor exposes grammar/features, filter signatures, contexts, locale/format data version and hard ceilings. |
| Source | Version, profile, mode, text, fragments | Mode template or expression; UTF-8 text; map of unique literal fragment names to text and typed named parameter schema; empty map allowed; no external references. |
| Schema | Version, root fields, expected result type | Closed records with unique names, required/optional fields and explicit nullability; recursive value types: string, boolean, finite number, null, ordered homogeneous list, closed record; bounded lengths/ranges; no executable validators or recursive schema references. |
| Bindings | Version, record | Explicit schema-conforming data snapshot; no undefined, prototypes, accessors, functions, proxies or cyclic structures. Caller supplies authorised provenance and time values if needed. |
| Options | Context, locale, zone, limits | Required context; locale defaults en-GB and zone UTC; limit overrides optional positive integers no higher than §2 ceilings. Exact profile and formatting data revision govern interpretation. |
| Parsed / validated representation | Opaque immutable handle | Tied to source/profile; validated handle additionally tied to schema/context/effective limits; no authority or portable serialisation. |
| Output | Context, profile, value | Complete text or typed JSON-compatible value; validated expected type; independent of mutable inputs. |
| Diagnostic | Code, optional source location | Stable source code, optional caller-local source/fragment reference and UTF-16 half-open offsets; bounded, no raw source or binding values; omission flag for capped lists. |
| Result<T> | Discriminated success or failure | Success contains T; failure contains primary code and bounded diagnostics, no T; outcome rejected for invalid/policy inputs, failed for internal malfunction. |
| Error catalogue | Canonical schema-1 Catalogue | Immutable source definitions below. |

Conceptual identifiers name intended public interfaces, not existing exports. No artefact-owned permissions; caller controls every invocation and disclosure.

| Typed operation | Input → Output |
|---|---|
| `describe-profile` | Profile → Result<Profile descriptor>; supported profile and limits/filter/context discovery |
| `parse-template` | Source, optional lower limits → Result<Parsed representation> |
| `validate-template` | Parsed representation, Schema, Options → Result<Validated representation> |
| `expand-template` | Validated template, Bindings → Result<Output>; validates actual bindings and effective limits; refuses expression-mode handles |
| `evaluate-expression` | Validated expression, Bindings → Result<typed value>; refuses template-mode handles; structured context only |
| `template-error-catalogue` | No input → immutable Catalogue; always available |

All operations validate the applicable models and reject malformed, oversized or incompatible inputs. Parse may return syntax, feature, fragment, limit or version failures; validate adds schema, reference, type, context and option failures; expansion/evaluation add binding, filter-domain, escaping and execution-limit failures. Profile discovery rejects unsupported versions; every fallible operation has safe internal fallback. No implicit I/O, public HTTP endpoint, protocol service, bulk import/export or durable receipt (**CDC-09 Not Applicable**). Versioned value exchange above covers portability.

### Error definitions

Use [Error Normalisation](../error-normalisation/stateless-library-record.md#3-public-interfaces); consume its published root CONTRACT.md. Publish schemaVersion 1, source template-engine, revision initially 1; inputCode, code and messageKey are identical full tokens prefixed `template-engine.` in the table. Every definition has severity error, retry no, except internal (severity error, retry unknown). No optional field, correction or parameters; source spans are separate restricted diagnostics. Invalid and limit failures are rejected; internal failure is failed; no output on either. Callers use canonical projection/disclosure, never expose raw errors; unknown mappings use shared fallback.

| Code suffix | Meaning / category |
|---|---|
| invalid-input | Malformed public value / invalid |
| unsupported-version | Unsupported schema or profile / invalid |
| invalid-syntax | Malformed grammar / invalid |
| unsupported-feature | Unsupported construct or mode / invalid |
| unknown-filter | Filter outside profile / invalid |
| invalid-filter-arguments | Incorrect filter arity or types / invalid |
| filter-domain | Invalid arithmetic, index or formatting value / invalid |
| invalid-schema | Malformed or inconsistent schema / invalid |
| unknown-binding | Undeclared binding or path / invalid |
| missing-binding | Required value absent or unhandled optional absence / invalid |
| invalid-binding | Supplied value violates schema / invalid |
| type-mismatch | Incompatible expression or result type / invalid |
| unknown-fragment | Missing fragment or undeclared parameter / invalid |
| fragment-cycle | Recursive fragment graph / invalid |
| incompatible-handle | Wrong mode, profile, schema or invalid handle / invalid |
| invalid-options | Invalid limit or option / invalid |
| unsupported-locale | Unsupported locale, zone or formatting profile / invalid |
| unsafe-context | Unsafe interpolation, escaping or output context / invalid |
| unsafe-value | Executable, cyclic or unsafe data shape / invalid |
| limit-exceeded | Any deterministic work, depth, memory or size ceiling exceeded / invalid |
| internal | Unexpected engine failure / internal |

Use canonical shared catalogue types, not duplicate definitions. No retry with unchanged rejected input; callers may correct input or lower workload. Failure classification never infers business outcome.

## 4. Roles, permissions and data protection

No library principal, role, permission, session or tenant authority. Source owners authorise template selection, every disclosed binding, execution and output use, including previews and rechecks after revocation; the engine cannot recover withheld data. Treat templates and values as untrusted serialisable data; callers must not pass live proxies, getters or executable objects across the trust boundary. Reject reserved prototype keys (including constructor, prototype and __proto__), prototype traversal and dangerous constructs; never invoke supplied code or implicit coercion. Use only own data properties; no dynamic evaluation, ambient globals or external access. Caller controls literal markup, URL eligibility and downstream sanitisation.

Process only necessary data; no retention, telemetry, raw diagnostics, secrets or personal values in errors. Caller owns lawful purpose, tenant isolation, privacy, disclosure, retention and accountable evidence of business operations. Technical diagnostics may be submitted by caller through approved Logging/Audit boundaries without exposing template text or binding values. Library success proves only a transformation. Source owns policy, entitlement, approval, quotas and publication decisions; caller-supplied limits cannot weaken engine ceilings. Review permissively licensed dependencies and applicable ASVS controls under the Security Standard.

## 5. Dependencies and composition

Direct framework-independent TypeScript package with compiled public exports for supported Node and browser runtimes. No service, Nuxt inheritance, provider, network or infrastructure connection. Error Normalisation is a required design/type-only contract for source errors; callers select runtime projection independently. No runtime dependency on Configuration, Publisher, Page Builder, File Library, Rich Text or Localisation; data and locale are explicit values. Page Builder requires this engine for expression-enabled pages; visual authoring without expressions remains independent. Missing or incompatible engine disables expression-enabled behaviour or rejects rendering; no competing interpreter or unsafe fallback.

Per-call options (§3) are validated against the selected profile; no owned settings store, secret, registration, service readiness, migration or shutdown. Direct consumption from root CONTRACT.md alone; no artificial composition operation. Compatible releases preserve accepted syntax, types, outputs, error meanings and bounds; incompatible changes require a distinct profile or major contract revision, explicit caller selection and consumer acceptance. No silent migration or reinterpretation of stored source. Publish supported runtime and formatting data versions. **Not Applicable (CDC-20, 23):** no provisioned resources or service lifecycle.

## 6. Presentation, help and internationalisation

**Not Applicable (CDC-28–29):** no GUI, routes, navigation or embedding component. Page Builder and other consumers own authoring, preview, accessible interaction and permission controls. Safe output context semantics in §2 apply to presentation (CDC-30); consumers enforce WCAG and safe rendering.

The profile descriptor supplies authoritative grammar, variable/filter guidance and typed signatures to consuming expression editors. **Not Applicable (CDC-31):** no standalone user-help journey or Help runtime contribution; developer guidance belongs in root CONTRACT.md and consuming owners provide contextual help from the profile.

Locale-sensitive formatting follows §2. Source message references in §3 cover every error; presenting owners provide accessible localised wording, approved fallback and translations under ADR-0011, without rendering source values. No library-owned UI catalogue or translated operation result.

## 7. Acceptance criteria

Apply the [Architecture](../../standards/architecture-standard.md), [Capability](../../standards/capability-standard.md), [Engineering](../../standards/engineering-standard.md), [TypeScript Package](../../standards/typescript-package-standard.md), [Security](../../standards/security-standard.md), [Privacy](../../standards/privacy-standard.md) and [Information architecture](../../architecture/information.md#canonical-public-contracts) requirements, ADR-0001, ADR-0012, ADR-0016, ADR-0019 and applicable ADR-0011 resource requirements. Preserve approved Page Builder PB-06, PB-11–16, PB-25 and STD-PB-07; Liquid is a compatibility profile, not full language parity.

| Gate | Outcome / requirement reference | Acceptance condition |
|---|---|---|
| G2 | Complete contract (§§2–5) | All six operations, versioned models, full grammar/filter semantics, locale profile, contexts, bounds, errors and runtime compatibility implemented and documented in root CONTRACT.md; canonical error type conformity; no placeholders or private dependencies. |
| G3 | Functional completeness (§2) | Positive and negative cases for every construct/filter, nested fragments, optional/null/missing values, strict types, conditions, ordered loops, whitespace, scope, portable values and typed expression outputs; identical inputs/profile/format revision yield equivalent output across supported runtimes. |
| G3 | Security and disclosure (§§2–4) | Hostile syntax, prototype/accessor inputs, forbidden contexts, injection, malformed data, recursive fragments, stale/forged handles, oversized inputs and intermediate expansion fail safely; no external access, mutation, partial result or sensitive diagnostic leakage. |
| G3 | Error contract (§3) | Every reachable failure resolves to a declared catalogue code, known outcome, correct category and retry; canonical default/approved projections and fallback verified; every code has a message reference. |
| G3 | Independence and capacity (§§2,5) | Independent Node/browser consumers integrate from CONTRACT.md alone; boundary and over-limit cases for every ceiling; measured reference latency, memory and concurrent isolation; no hidden state or infrastructure. |
| G3 | Compatibility (§§2–5) | Versioned portable sources round trip; incompatible profiles/handles/options reject; unchanged consumers retain compatible behaviour, including locale and escaping semantics. |
| G4 | Actual consumer integration (§§1,4–6) | Page Builder uses this engine for expression validation, editor guidance, preview and rendering, including denied bindings and unavailable engine; visual-only mode remains usable. A second source owner expands an authorised template and owns persistence/publication and error disclosure; no duplicate interpreter, cross-tenant leakage or assumed safe rich text. |

No combination with File Library or architectural restructuring is required. Exact package selection, formal grammar notation and supported runtime versions are implementation decisions within the specified profile; proposed profile features, numeric ceilings and public operation coverage require owner G1 acceptance. No implementation or operational readiness is implied.
