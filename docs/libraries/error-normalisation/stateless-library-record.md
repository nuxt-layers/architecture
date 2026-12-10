# Error Normalisation

**Summary:** Error Normalisation turns source-owned error facts into consistent, safe public and diagnostic results without taking over source decisions.

## 1. Purpose and ownership

Errors can take many forms. This library gives them a common shape. It helps callers show safe messages and prepare useful details for diagnosis.

A caller is the code that uses the library. A source is the owner of the work that failed. The source knows what the error means and what took place. It gives the library the facts it knows. The library checks those facts and returns a safe result.

The library holds no state. It runs as part of the caller's code. It owns no records, stores or services. It has no GUI. It needs no runtime dependencies, settings, startup calls or permissions.

The library owns common error shapes, checks, classification, safe views, retry advice, framework-independent formatting and bounded message and correlation references.

| Responsibility outside the artefact | Owner |
|---|---|
| Source codes and their meaning, approved mappings, access and disclosure decisions | Source |
| HTTP status selection, route handling, message wording and framework response construction | Source or host |
| Trusted identity, tenant scope, time, outcome, recovery, idempotency and reconciliation | Source or host |

The library does not retry work, undo changes, send messages or create logs, audit evidence, reports, metrics or events. It does not manage incidents, look up secrets or decide if a change took effect. It does not translate text. No other artefact or infrastructure resource is required.

### Governing standards

Every implementation must comply with the accepted architectural decisions and all applicable requirements of the [Architecture](../../standards/architecture-standard.md), [Engineering](../../standards/engineering-standard.md), [Security](../../standards/security-standard.md), [Privacy](../../standards/privacy-standard.md), [Composition](../../standards/composition-standard.md) and [TypeScript Package](../../standards/typescript-package-standard.md) Standards. Shared requirements of the [Capability Standard](../../standards/capability-standard.md) apply where relevant to a stateless library.

HTTP Problem Details must conform to [RFC 9457](../../../RESOURCES.md#rfc-9457) and [RFC 9110](../../../RESOURCES.md#rfc-9110). Apply the relevant error-handling controls in [OWASP ASVS V16](../../../RESOURCES.md#owasp-asvs-500-v16), including the applicable assurance level under the Security Standard. Consumers must follow the [Presentation Standard](../../standards/presentation-standard.md) and [WCAG 2.2](../../../RESOURCES.md#wcag-22), including the applicable Level A and AA requirements for error identification (3.3.1), error suggestion (3.3.3), error prevention (3.3.4) and status messages (4.1.3). The library provides safe message and field references, approved parameters and known correction references to support accessible error handling. Consumers own accessible text, announcements and safeguards for submissions. Any telemetry consumer must follow the applicable [OpenTelemetry error conventions](../../../RESOURCES.md#opentelemetry-error-recording). Other applicable external standards and guidance are maintained in [RESOURCES.md](../../../RESOURCES.md).

## 2. Functional design and lifecycle

All calls must be synchronous. They return values, not promises. Do not start jobs, call services, read files or use a clock. Do not change inputs or shared state.

The same inputs must give the same result. One call must not affect the next. Do not run code passed in by a caller. Do not read any raw error, even when it has a complex form.

Set limits on the work done and the size of each result. Publish the limits in the public contract and through the package root. Preserve the current supported bounds for schema version 1.

| Input | Bound or rule |
|---|---|
| Catalogue | Up to 256 definitions in a dense list, including an empty list. |
| Tokens | 1–96 ASCII characters; start with a letter or digit; then letters, digits, underscore, dot, colon or hyphen. |
| Token use | Source, revision, codes, message and correction keys, field and opaque references, parameter names and string values. |
| Message parameters | Up to 16 distinct named entries; each value is a token, safe integer or boolean. |
| HTTP response text and URI references | Explicit finite limits in the public contract; no arbitrary data or nested extensions. |

Reject values that fall outside the limits. Do not coerce input types. Read only own data properties. Do not execute getters, traverse prototypes or serialise without bounds. Never inspect raw errors, even proxies, cyclic objects, nested causes or aggregate errors. Trusted policy must be plain data; proxies are outside that trust boundary. Return new bounded data rather than pass through caller objects.

Do not repeat work for no good reason. A checked list of rules may be used again if it cannot change. Do not add a shared store, hidden state or a need for outside code. Use the simplest way to keep work within the limits.

Keep codes and their meaning stable. Detect versions that are not supported. The public contract defines all supported calls, inputs, results, limits, runtimes and compatibility rules. Keep the existing bounded catalogue, token and parameter checks. Changes to limits must preserve safe use and compatible callers. The library supports Node and browser use without a framework. A safe change inside the library must not force callers to change their code or data. Preserve existing public values, result fields and compatible calls; new optional fields must not change default results.

There is no persistent state, background lifecycle, provider recovery or data retention within the library.

## 3. Public interfaces

### Information model

A catalogue is a list of error rules from one source. It has a schema version, source name and mapping revision. Each rule links an input code to a stable code, category, message key and retry hint. These fields are required. Severity, field and correction message key are optional. A source owns the meaning of its codes and chooses the mapping revision. A stable code is scoped to its source.

| Field | Type | Contents |
|---|---|---|
| Input code | token | A code that the source has selected from a trusted definition or approved provider mapping. |
| Stable code | token | A name for the error whose meaning must not change within a compatible contract. |
| Category | enum | A common class of error. |
| Message key | token | A reference to text that the caller may translate. |
| Severity | optional enum | Optional indication of importance: info, warning, error or critical. |
| Field | optional token | Optional safe reference to a field that needs attention. |
| Correction message key | optional token | Optional reference to a known, source-approved way to correct the error. |
| Outcome | enum | What the source knows about the work. |
| Retry hint | enum | Advice only: yes, no, conditional or unknown. |
| Correlation and cause | optional opaque tokens | Optional opaque references supplied by the source. They do not grant access. |

The public types use the following stable values.

| Category | Meaning |
|---|---|
| `invalid` | Input or request does not meet the source's rules. |
| `unauthenticated` | Proof of identity is missing or invalid. |
| `forbidden` | Access or an action is not allowed. |
| `not_found` | The requested item was not found, or the source chooses not to reveal it. |
| `conflict` | The request clashes with known state or another rule. |
| `throttled` | A rate or usage limit was reached. |
| `unavailable` | A needed resource or service is not available. |
| `internal` | The source has identified an internal fault. |
| `unclassified` | No safe, known class can be given. |

| Outcome | Meaning |
|---|---|
| `rejected` | The source refused the request. |
| `failed` | The source knows the work failed; this alone need not prove rollback. |
| `cancelled` | The source knows the work was cancelled; this alone need not prove rollback. |
| `timed_out` | A time limit passed; the final effect may not be known. |
| `uncertain` | The source knows that the effect is in doubt. |
| `unknown` | No reliable outcome was supplied. |
| `not_committed` | The source has proof that the relevant change did not take effect. |
| `committed` | The source has proof that the relevant change took effect. |

A timeout or a status code cannot prove that a change took effect. Nor can it prove that it did not. Only the source can make such a claim. If a source needs more detail, it retains that detail in its own contract.

### Public operations

The caller uses the public package. Each call returns its result at once. There is no need to set up a service or start a job.

The operation labels describe intended functions, not exact exported TypeScript symbols. All calls are local and synchronous; permission decisions remain with the trusted caller.

| Typed operation | HTTP method and path | Permission | Input → Output |
|---|---|---|---|
| Validate and resolve definitions | Not applicable | Trusted caller | Catalogue, selected code → lookup state and checked rule, source and revision on match |
| Classify | Not applicable | Trusted caller | Selected code, catalogue, known facts → lookup result, category and optional severity on match, qualified retry advice and outcome |
| Normalise | Not applicable | Trusted caller; explicit disclosure per view | Selected code, catalogue, known facts and disclosure choices → versioned lookup result and separate sanitised public and diagnostic views |
| Sanitise and project | Not applicable | Trusted caller; explicit disclosure per view | Known fields and approved disclosure choices → safe public and diagnostic projections; generic result when disclosure is not allowed |
| Prepare message references | Not applicable | Trusted caller; approved reference values | Message key, optional field, correction key and parameters → safe reference or generic key; omit invalid values |
| Qualify retry advice | Not applicable | Trusted caller; no retry authority granted | Definition and explicit source facts → qualified retry hint |
| Preserve correlation | Not applicable | Trusted caller; separate correlation and cause approvals | Opaque references and disclosure choices → permitted diagnostic references only |
| Format standard errors | Not applicable; caller owns HTTP | Trusted caller; approved public view and response facts | Public view and explicit response facts → bounded framework-neutral error data, optionally RFC 9457 Problem Details |

Normalisation includes sanitisation. One call must return both safe views. Keep the set of calls small. Keep old calls working until a new contract version allows their removal. The old sanitise call must give the same result as the old normalise call. Callers must not repeat the checks or build the same error shapes. The public contract must expose the supported schema version, limits and types.

### Definition checks and lookup

The library supports schema version 1. A version must be a positive safe integer. A well-formed but unsupported version is incompatible. A malformed version is invalid. Check the whole catalogue, even if a match is found early.

Reject missing or invalid required fields, invalid optional values, duplicate input codes and missing entries in the list. More than one input code may map to the same stable code only if all other rule fields agree, including the correction message key. Do not silently coerce values or use inherited fields.

| Lookup state | Meaning |
|---|---|
| `recognised` | A checked rule matches the input code. |
| `unknown` | The checked catalogue has no match, or the input code is absent. |
| `invalid` | The input code or catalogue is malformed, exceeds a limit or has conflicting rules. |
| `incompatible` | The catalogue uses a well-formed but unsupported schema version. |

Only a recognised lookup returns the matched rule, source and revision. These are trusted caller data, not a public view.

### Inputs and trust

The preferred call takes a code, its list of rules, known facts and choices about what to show. It does not take a raw error. Old calls may still pass the raw error. Do not read it. Do not read its fields, follow its causes or parse text from a provider. The source picks the code where it knows what the error means. The library owns the shared rules for mapping codes. The source adapter knows the provider.

The caller must supply plain, trusted data for its rules, facts and disclosure choices. These are read-only inputs. Missing context and missing disclosure choices are valid. They must not grant access or imply retry safety. Keep secrets and personal data out of codes, keys, parameters and references. A value can have the right shape and still be unsafe to share.

### Results and disclosure

Each normalised result has a lookup state and two views. Both views carry the supported schema version. The public view hides details by default. The generic view uses code and category `unclassified`, message key `error.unclassified` and retry hint `unknown`. It has no optional fields or mapped details.

An explicit approval may show the mapped code, category, message key and retry hint together. A field, correction key or message parameter also needs its own approval. Do not show these optional values when mapped details are hidden. The source may use the same generic result for forbidden and not found. This helps hide the fact that a private item exists.

Keep the diagnostic view apart from the public view. It contains the generic view and the supplied outcome by default. Use `unknown` if no valid outcome was supplied. An explicit diagnostic approval may reveal the mapped details listed below. The public approval does not grant diagnostic approval, or the reverse.

| Diagnostic fields |
|---|
| Mapped code, category, source, mapping revision, optional severity, message key and retry hint; supplied outcome; separately approved field, correction key, message parameters, correlation and cause references. |

Only trusted source code may use the full result. Send only the approved public view to a client. A message reference can hold approved values, a field hint and a correction message key. It does not contain translated text. Preserve a known correction only when the source supplies it and permits its disclosure. Never invent a correction or reveal details that would weaken security or privacy.

The source may supply message parameters as part of its facts. Each parameter has a unique token name and a token, safe integer or boolean value. Check the whole list. If one entry is invalid, omit the list. Each view needs its own approval to include the list. Never take values from raw errors.

Message reference preparation must also work on its own for trusted callers. If the main key is invalid, return only the generic message key. Omit invalid optional field and correction references. If parameters are missing, empty or invalid, keep the valid key and other valid references without a parameter list.

Correlation and cause each need their own disclosure choice. Both require diagnostic approval as well. Neither may appear in the public view. Preserve the old combined approval only for legacy calls; an explicit denial must take precedence. Read approval flags as true only when explicitly set to the boolean true.

### Retry advice and safe fallback

Do not assume a retry is safe just because a call timed out, threw an error or returned a status. A provider or payment timeout must preserve uncertainty when the effect is not known. Say yes only if the definition permits it, the source confirms it is safe and the outcome is rejected, failed or not committed. Otherwise reduce yes to conditional. Preserve no and unknown. The rules below apply. Failure alone does not prove it is safe to try again. If in doubt, use conditional or unknown. The source alone decides if it should retry, check or undo the work.

| Outcome constraint |
|---|
| Committed, cancelled, uncertain, timed out and unknown must never yield yes. |

If a code is not known, a rule is not valid or a version is not supported, return the actual lookup state and generic views. Keep the state of the error lookup separate from the known outcome of the work. A missing code does not erase a known outcome. An unknown or invalid rule gives unknown retry advice. Do not expose source, revision, references or other mapped details in a fallback. If validation or projection fails, return a safe result rather than throw for bad input. Do not call the normaliser again to deal with its own failure.

### Standard HTTP error data

A caller may ask for an RFC 9457 Problem Details object. The library uses only an approved public view and trusted response facts. The caller chooses the HTTP error status and safe text. The library must not infer a status from an error category or outcome.

| Problem field | Rule |
|---|---|
| `type` | Approved URI reference for the problem type; defaults to `about:blank`. |
| `status` | Integer HTTP error status in the 400–599 range. |
| `title` | Short safe title for the problem type. For `about:blank`, use the recommended status phrase or its approved translation. |
| `detail` | Optional safe text for this occurrence. Never raw error text. |
| `instance` | Optional approved URI reference for this occurrence. It must not disclose private data. |
| Extensions | Only a documented, bounded set of validated public error fields. No arbitrary extension objects. |

Check types, lengths and URI syntax without fetching any resource. Treat text as plain text and reject unsafe control characters. The caller must approve the meaning and disclosure of every value. Bad formatting inputs yield only a generic problem with type `about:blank`, status 500 and title `Internal Server Error`. The host sends the response using the returned status and `application/problem+json` content type. The library performs no HTTP transport.

## 4. Roles, permissions and data protection

Never copy raw error text, stacks, provider data, secrets or private data into a result. Hide the fact that a private item exists by default. Check who may see each field, value or reference. A reference does not give access or grant the right to link data across tenants.

The caller checks access and tenant scope. The library must not make up who acted, when, what took place or who has rights. It does not store personal data or look up secrets. The source may give it a time. The library does not tell the time.

No library-owned roles or permissions apply. Disclosure is explicit caller-supplied policy; the library does not authenticate or authorise users.

## 5. Dependencies and composition

The package's root `CONTRACT.md` must be sufficient for independent use. Install the package and use its documented root exports. Give it the source's error code, rules and trusted facts. Use only the view that the source has approved. There is no need to set up a Nuxt module, plugin, service or store. Use `shared/` for environment-independent, browser-safe TypeScript source under the Capability Standard §3; use `server/` or `app/` only for applicable runtime-specific responsibilities. Do not use an alternative `src/` source tree. The library must be written entirely in TypeScript. TypeScript is the authoritative source for all library logic and public types. Publish compiled ESM package exports and generated TypeScript declarations at the package root. All compiled files must come from the TypeScript source. Callers must not need to build the library or run package-specific install scripts.

Keep all shared error rules and tasks in the library. The source keeps its own rules, provider knowledge and rights to make decisions. The host owns its framework and app rules. A host must not copy library rules into its own code. The same calls must work on their own and in a real app.

The capability-specific 50-line ceiling in [ADR-0012](../../decisions/ADR-0012-trivial-composition.md) does not require artificial setup for this headless library.

All results go back to the caller. The library has no knowledge of its consumers and does not send results to other systems. The caller decides how to use each approved view and retains responsibility for its own records, actions and obligations.

No runtime dependencies, infrastructure resources, configuration, initialisation, readiness service or shutdown operation are required.

## 6. Presentation, help and internationalisation

Presentation is not applicable: the library has no screens, controls or rendering responsibility. Native user help is not applicable to this headless transformation library; developer integration guidance belongs in root `CONTRACT.md` and `docs/`. Interface message catalogues are not applicable because the library returns message keys and approved references rather than owning user-facing wording. Sources and their presentation owners supply applicable help and message resources, including safe translations for generic fallback and source-approved corrections under ADR-0011. No empty resource directories or presentation dependencies are required.

## 7. Acceptance criteria

| Outcome | Acceptance condition |
|---|---|
| Independent consumption | Independent Node and browser consumers use the documented root exports and types from CONTRACT.md alone, without Nuxt, setup calls, runtime dependencies or copied error rules. TypeScript source and generated output conform to the governing directory standard. |
| Definition and lookup correctness | Whole-catalogue validation, supported versions, duplicates, missing or conflicting rules, limits and recognised, unknown, invalid and incompatible outcomes behave as specified. |
| Normalisation and disclosure | One preferred call without raw error returns both bounded safe views. Default denial, separate public and diagnostic approvals, optional field, correction, parameters, correlation and cause controls and generic fallbacks preserve the stated trust boundary. |
| Retry and outcome integrity | All defined outcome and retry combinations preserve source authority and uncertainty; no unsafe retry, rollback or committed-effect claim is inferred. |
| Bounded deterministic operation | Calls are synchronous, deterministic, non-mutating and bounded; malformed inputs and raw errors do not trigger unsafe reads, getters, traversal, external calls or recursive normalisation. |
| HTTP formatting | Approved RFC 9457 data and status are returned without transport; invalid formatting inputs yield the defined generic response, with no private text or arbitrary extensions. |
| Compatibility | Existing compatible calls, values, limits and result fields remain supported, including legacy sanitisation and combined disclosure handling. Unsupported schema versions remain distinguishable. |
| Accessible downstream use | Approved message keys, parameters, field and correction references support consumer-owned accessible localised error presentation without exposing protected data or requiring the library to translate or render text. |

Acceptance uses proportionate evidence in the owning implementation and independent consumer repositories. It does not require a GUI, HTTP listener or operational data provider.
