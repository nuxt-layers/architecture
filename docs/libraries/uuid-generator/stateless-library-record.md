# UUID Generator

Generate and interpret interoperable UUIDs without owning the entities they identify.

## 1. Purpose and ownership

The stateless technical library owns UUID encoding, generation, validation and conversion under [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562.html). It is directly consumable by artefacts and applications.

| Responsibility outside the artefact | Owner |
|---|---|
| Entity allocation, uniqueness constraints, collision reconciliation and identifier lifecycle | Record-owning artefact or application |
| Trusted time, temporal interpretation and chronology | Clock and the responsible consumer |
| Credentials, keys, encryption and application-level cryptographic protection | Credential owner and Cryptographic |
| Authentication, authorisation and disclosure | IAM and the responsible consumer |
| Error presentation, diagnostics and accountable evidence | Calling artefact, using the designated shared contracts |

A UUID is an opaque identifier, not a reservation, proof of existence, permission, secret or evidence of identity.

## 2. Functional design and lifecycle

- Generate UUIDv7 by default for time-sortable identifiers; support UUIDv4 explicitly where timestamp disclosure is undesirable. Both use the RFC variant (binary 10). UUIDv4 uses 122 secure random bits; UUIDv7 contains the unsigned 48-bit Unix millisecond timestamp and 74 secure random bits. Neither generation mode guarantees uniqueness.
- UUIDv7 uses the runtime's observed wall-clock time, without claiming synchronisation or trust. Reject unavailable, non-integral, negative or out-of-range timestamps rather than inventing or clamping them. Equal timestamps and clock regression are permitted; use fresh entropy for every generation. No monotonic sequencing, waiting for a clock tick or automatic version fallback. Consumers requiring authoritative time or ordering use Clock and their own ordering rules.
- Parse, validate and convert UUIDv4 and UUIDv7 without changing their bits. Accept upper-, lower- or mixed-case hexadecimal in the 36-character hyphenated form, or exactly 16 octets in network byte order. Reject whitespace, prefixes, braces, unhyphenated text, invalid characters and incorrect lengths. Return lowercase canonical text. Reject other versions, variants, Nil and Max rather than treating them as supported entity identifiers. An expected-version constraint must match the decoded version. Validation establishes structural conformity only, not generation provenance, entropy quality or existence.
- Operations are synchronous and bounded to one identifier per call. Inspect only the fixed-size supported representation; reject excess length before processing. No network, storage, cross-caller lock, unbounded retry or accumulating state. Concurrent callers and independent processes use independent secure draws; no global sequence is promised. Failed calls return no UUID; a new generation attempt is independent, not idempotent. Callers enforce uniqueness atomically where allocation matters and bound any collision retries.

**Not Applicable (CDC-05, 07, 10, 38):** no owned entities, durable lifecycle, persistence, events, asynchronous work, discovery, caching, reporting or derived views.

## 3. Public interfaces

The following named conceptual types and operations define the intended public contract, not existing exports. All values are transient, caller-owned and restricted to the calling trust boundary.

| Type | Fields or values |
|---|---|
| `UuidVersion` | Numeric literal 4 or 7 |
| `UuidInput` | Primitive string or Uint8Array; exactly the representations in §2. No shared-memory-backed, detached or otherwise unreadable byte views |
| `UuidValue` | Required fields: text (canonical string), bytes (independent 16-octet Uint8Array), version (UuidVersion), variant (numeric literal 2, representing RFC variant bits 10) |
| `UuidErrorCode` | Closed union of the eight full codes below |
| `UuidFailure` | Required source (literal uuid-generator), revision (catalogue revision token), inputCode (UuidErrorCode), outcome (rejected or failed); the catalogue supplies category, stable code, messageKey, severity and retry |
| `UuidResult<T>` | Discriminated union: success { ok: true, value: T }; failure { ok: false, error: UuidFailure }. No other fields or partial values |
| `Catalogue` | Authoritative schema-1 type published by Error Normalisation |

All operations are synchronous. An omitted or undefined optional version selects the default or no constraint, as appropriate. No options objects, coercion, numeric strings, null, or unsupported argument types. A numeric integer other than 4 or 7 returns unsupported-version; other invalid version arguments return invalid-input. Reject missing input, unsupported representation types and unsafe byte views as invalid-input; incorrect lengths or text grammar as malformed. Do not invoke caller-supplied conversion methods, inspect arbitrary object graphs or read from shared mutable memory. Copy accepted bytes without modifying the input; every returned byte sequence is independent.

| Typed operation | Input → Output | Possible error suffixes (see catalogue) |
|---|---|---|
| `generate-uuid` | Optional UuidVersion (default 7) → UuidResult<UuidValue> | invalid-input, unsupported-version, clock-unavailable (v7 only), entropy-unavailable, internal |
| `validate-uuid` | UuidInput, optional expected UuidVersion → UuidResult<true> | invalid-input, malformed, unsupported-variant, unsupported-version, version-mismatch, internal |
| `parse-uuid` | UuidInput, optional expected UuidVersion → UuidResult<UuidValue> | Same as validate-uuid |
| `format-uuid` | UuidInput, optional expected UuidVersion → UuidResult<string> | Same as validate-uuid |
| `uuid-to-bytes` | UuidInput, optional expected UuidVersion → UuidResult<Uint8Array> | Same as validate-uuid |
| `uuid-error-catalogue` | No input; public immutable Catalogue value | None; static, always available on supported runtimes |

Validation confirms conformity without returning decoded information; parsing returns the structured value. Formatting and binary conversion return only the requested representation. The four interpretation operations share the same validation rules and failure meanings. They are facets of the existing validate-uuid discovery interface; the catalogue is supporting contract metadata, not a service.

Check input type and expected-version argument type first, then unsupported expected version, representation length and grammar, variant (including Nil/Max), decoded supported version and expected-version match, in that order. Generation checks version argument type and support before reading time (v7 only), then entropy. Map failures at the responsible boundary; return internal only for unexpected faults not covered by a specific definition. No raw provider exceptions escape the supported operations. No UUID, partial result or fallback version is returned on failure.

### Errors

Use the canonical [Error Normalisation design](../error-normalisation/stateless-library-record.md#3-public-interfaces) and its [published root contract](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md). Publish one immutable catalogue with schemaVersion 1, source uuid-generator, revision a stable version token (initially 1), and exactly the definitions below. Each definition has inputCode, code, category, messageKey, retry and severity. InputCode, code and messageKey are identical full namespaced tokens. No optional field, correction or parameters are supplied. Use canonical public types, not locally maintained copies of the shared schema. A compatible type-only reference does not introduce a runtime provider.

| Code | Meaning / category | Outcome and retry | Severity |
|---|---|---|---|
| uuid-generator.invalid-input | Wrong argument type or unsafe input / invalid | rejected; no | warning |
| uuid-generator.malformed | Invalid representation length or grammar / invalid | rejected; no | warning |
| uuid-generator.unsupported-variant | Unsupported variant or Nil/Max / invalid | rejected; no | warning |
| uuid-generator.unsupported-version | Requested or decoded unsupported version / invalid | rejected; no | warning |
| uuid-generator.version-mismatch | Expected supported version differs / invalid | rejected; no | warning |
| uuid-generator.clock-unavailable | Clock absent, failing or outside representable range / unavailable | failed; conditional on valid time | error |
| uuid-generator.entropy-unavailable | Secure randomness unavailable or failing / unavailable | failed; conditional on restored secure source | error |
| uuid-generator.internal | Unexpected operation failure / internal | failed; conditional on correction | error |

Outcome is source-attested occurrence context, not a catalogue definition field. Consumers pass inputCode, the matching catalogue revision and outcome to Error Normalisation using its published contract. The caller authorises disclosure; only the approved public projection may cross the trust boundary. Default disclosure is generic, diagnostic projection is separately authorised, and invalid or unknown mappings use the shared generic fallback. Do not expose raw input, UUID values, provider text, stacks or causes. Retry advice is advisory and cannot establish caller transaction outcome or permission. No implicit logging or normalisation, and no duplicate projection rules.

**Not Applicable (CDC-09):** no HTTP or external service protocol. Interoperable text and binary conversion covers CDC-11; no bulk import/export or exchange receipt applies.

## 4. Roles, permissions and data protection

No artefact-owned principals, grants or tenant scope. Consumers authorise their own operations and treat supplied UUIDs as untrusted. Use reviewed open-source implementations with permissive licences or secure runtime primitives; no custom cryptography, weak random fallback, predictable test provider in production, or generation using personal identifiers or device addresses.

UUIDv7 exposes approximate generation time; choose UUIDv4 when that disclosure is inappropriate. Both may become personal data when linked to records. Consumers own lawful processing, disclosure and retention. The library retains no input or output and emits no per-call telemetry; consumers may record minimised failure classifications without identifier payloads. No storage register is required.

**Not Applicable (CDC-18):** no commercial, entitlement or procedural policy authority.

## 5. Dependencies and composition

Direct framework-independent TypeScript package with compiled public exports for supported Node and browser runtimes. No required or optional artefact service, infrastructure connection, configuration, registration or Nuxt inheritance. Generation requires the runtime's cryptographically secure entropy; v7 additionally requires an ordinary representable wall-clock reading. These are native primitives, not application-level protection or trusted-time services. Missing primitives fail only the affected operation; parsing and conversion remain available, and v4 does not require time. No implicit provider substitution.

Error Normalisation owns the canonical catalogue type and semantics; the UUID Generator publishes conforming definitions using that public type contract. This is a design-time contract dependency, not an execution dependency. Callers select and use Error Normalisation for projection; all UUID operations remain available without its runtime. Clock and Cryptographic retain their own responsibilities; no duplicate temporal interpretation or protection functions are exposed. Deterministic clock/entropy fixtures may be used in isolated verification only, with no production-configurable test source.

Independent consumers install and use documented root exports without additional composition. Preserve stable operation meanings, accepted encodings and error codes across compatible versions; incompatible changes follow the governing version and consumer-acceptance process.

**Not Applicable (CDC-20, 21, 23):** no provisioned resource, owned settings, initialisation, readiness service, migrations, shutdown or recovery lifecycle.

## 6. Presentation, help and internationalisation

- **Not Applicable (CDC-28–30):** no screens, embedding, navigation or presentation; consumers own accessible interaction.
- **Not Applicable (CDC-31):** no native user help; developer integration guidance belongs in the root public contract.
- **Not Applicable (CDC-32):** no rendered interface messages or locale-sensitive formatting; the stable error message keys in §3 are the consumer's presentation references under ADR-0011. No translated text in operation results.

## 7. Acceptance criteria

Apply the [Architecture](../../standards/architecture-standard.md), [Capability](../../standards/capability-standard.md), [Engineering](../../standards/engineering-standard.md), [TypeScript Package](../../standards/typescript-package-standard.md), [Security](../../standards/security-standard.md) and [Privacy](../../standards/privacy-standard.md) standards, including ADR-0001, ADR-0012, ADR-0016 and ADR-0019.

| Gate | Outcome / requirement reference | Acceptance condition |
|---|---|---|
| G2 | Complete public contract (§§2–5) | All six public interfaces, types, per-operation errors, limits, supported runtimes and immutable catalogue are implemented and documented in root CONTRACT.md; canonical schema/type conformity is demonstrated without copied shared definitions, private imports or unimplemented required behaviour. |
| G3 | RFC interoperability (§§2–3) | RFC examples and independent decoder agree on bits, versions, timestamp encoding, variant and byte order; round trips preserve all bits; malformed, unsupported and mismatched inputs return the specified failures. |
| G3 | Error contract (§3) | Every reachable failure maps to its declared code and outcome; catalogue resolves all eight codes using the accepted Error Normalisation contract, with correct categories, severity, message keys, retry and default/approved disclosure; unknown mappings use the shared fallback. Static catalogue access needs no time or entropy. |
| G3 | Security and recovery (§§2–5) | Reviewed secure entropy source; controlled failure, same-millisecond and clock-regression cases preserve the stated semantics; missing time affects only v7, missing entropy affects only generation; no weak fallback, leaked values or mutable aliasing. |
| G3 | Bounded work and independence (§§2, 5) | Independent Node and browser consumers use root CONTRACT.md alone without Nuxt, storage or network. Each operation processes at most 36 text characters or 16 octets after length checks, makes at most one clock observation and one bounded secure entropy request where applicable, and neither waits for a tick nor accumulates per-call state. Record latency and throughput under representative concurrent load. |
| G4 | Consumer ownership (§§1–4) | A representative integrated record owner handles an actual forced collision under its uniqueness constraint, rejects invalid identifiers and enforces access independently of UUID validity; no library-owned allocation or business event. |

No material unresolved conceptual relationship is identified. Exact package version, implementation mechanism and supported runtime versions are established at G2; no implementation or operational acceptance is implied.
