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

Conceptual types and operations below define the intended contract, not implemented signatures. Values are transient, caller-owned and visible only to the caller. There are no entity relationships.

| Field | Type | Contents |
|---|---|---|
| UUID input | Text or byte sequence | One UUID in the accepted representation defined in §2 |
| Version | 4 or 7 | Supported generation or expected validation version |
| UUID value | Structured value | Required canonical text, independent copy of 16 octets, decoded version and RFC variant; no trusted timestamp claim |
| Result | Discriminated success or failure | Exactly one successful value or typed failure; never a partial value |

| Typed operation | Input → Output |
|---|---|
| Generate UUID (`generate-uuid`) | Optional version (default 7) → Result of UUID value |
| Validate UUID (`validate-uuid`) | UUID input, optional expected version → Result of UUID value |
| Parse UUID | UUID input, optional expected version → Result of UUID value; same validation rules |
| Format UUID | UUID input, optional expected version → Result of canonical text |
| Convert UUID to bytes | UUID input, optional expected version → Result of independent byte sequence |

Parse, format and conversion are projections of the validate interface, not separately registered services. Reject invalid argument types without coercion; neither modify input bytes nor expose shared mutable output buffers. Omitted options alone select defaults. Validation order is argument shape, representation, variant/sentinel, supported version, expected-version match; generation validates options before consulting time or entropy.

### Errors

Each failure supplies a stable source code, category, message key, severity and outcome. Source is `uuid-generator`; message key equals code. No message parameters or raw values. Retry advice never authorises execution.

| Code | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| uuid-generator.invalid-input | Wrong argument type or option shape / invalid | rejected; no | Same as code; safe classification only |
| uuid-generator.malformed | Invalid text or bytes / invalid | rejected; no | Same |
| uuid-generator.unsupported-variant | Unsupported variant or Nil/Max / invalid | rejected; no | Same |
| uuid-generator.unsupported-version | Requested or decoded unsupported version / invalid | rejected; no | Same |
| uuid-generator.version-mismatch | Expected supported version differs / invalid | rejected; no | Same |
| uuid-generator.clock-unavailable | Clock absent, failing or outside representable range / unavailable | failed; conditional on valid time | Same |
| uuid-generator.entropy-unavailable | Secure randomness unavailable or failing / unavailable | failed; conditional on restored secure source | Same |
| uuid-generator.internal | Unexpected operation failure / internal | failed; conditional on correction | Same |

Invalid categories use warning severity; other failures use error severity. Unknown failures map to internal without exposing causes. Publish a versioned source-owned error catalogue compatible with the Error Normalisation public contract; the caller supplies trusted outcome and disclosure context when normalising or presenting failures. No implicit normalisation, logging or raw exception propagation. A failure code does not describe the caller's business transaction.

**Not Applicable (CDC-09, 11):** no HTTP or external service protocol, bulk import/export or exchange receipt; interoperable text and binary conversion is covered above.

## 4. Roles, permissions and data protection

No artefact-owned principals, grants or tenant scope. Consumers authorise their own operations and treat supplied UUIDs as untrusted. Use reviewed open-source implementations with permissive licences or secure runtime primitives; no custom cryptography, weak random fallback, predictable test provider in production, or generation using personal identifiers or device addresses.

UUIDv7 exposes approximate generation time; choose UUIDv4 when that disclosure is inappropriate. Both may become personal data when linked to records. Consumers own lawful processing, disclosure and retention. The library retains no input or output and emits no per-call telemetry; consumers may record minimised failure classifications without identifier payloads. No storage register is required.

**Not Applicable (CDC-18):** no commercial, entitlement or procedural policy authority.

## 5. Dependencies and composition

Direct framework-independent TypeScript package with compiled public exports for supported Node and browser runtimes. No required or optional artefact service, infrastructure connection, configuration, registration or Nuxt inheritance. Generation requires the runtime's cryptographically secure entropy; v7 additionally requires an ordinary representable wall-clock reading. These are native primitives, not application-level protection or trusted-time services. Missing primitives fail only the affected operation; parsing and conversion remain available, and v4 does not require time. No implicit provider substitution.

Error Normalisation is a caller-side consumer of the published catalogue, not a runtime dependency. Clock and Cryptographic retain their own responsibilities; no duplicate temporal interpretation or protection functions are exposed. Deterministic clock/entropy fixtures may be used in isolated verification only, with no production-configurable test source.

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
| G2 | Complete public contract (§§2–5) | All operations, types, codes, limits, supported runtimes and catalogue are implemented and documented in root CONTRACT.md; no private imports or unimplemented required behaviour. |
| G3 | RFC interoperability (§§2–3) | RFC examples and independent decoder agree on bits, versions, timestamp encoding, variant and byte order; round trips preserve all bits; malformed, unsupported and mismatched inputs return the specified failures. |
| G3 | Security and recovery (§§2–5) | Reviewed secure entropy source; controlled failure, same-millisecond and clock-regression cases preserve the stated semantics; missing time affects only v7, missing entropy affects only generation; no weak fallback, leaked values or mutable aliasing. |
| G3 | Bounded work and independence (§§2, 5) | Independent Node and browser consumers use root CONTRACT.md alone without Nuxt, storage or network. Each operation processes at most 36 text characters or 16 octets after length checks, makes at most one clock observation and one bounded secure entropy request where applicable, and neither waits for a tick nor accumulates per-call state. Record latency and throughput under representative concurrent load. |
| G4 | Consumer ownership (§§1–4) | A representative integrated record owner handles an actual forced collision under its uniqueness constraint, rejects invalid identifiers and enforces access independently of UUID validity; no library-owned allocation or business event. |

No material unresolved conceptual relationship is identified. Exact package version, implementation mechanism and supported runtime versions are established at G2; no implementation or operational acceptance is implied.
