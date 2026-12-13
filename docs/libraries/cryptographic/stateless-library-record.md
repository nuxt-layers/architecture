# Cryptographic

> **Summary:** Cryptographic provides reusable application-level confidentiality, integrity and digital signatures without transferring ownership of information or keys.

## 1. Purpose and ownership

`@nuxt-layers/cryptographic` is a framework-independent stateless library. It owns protection profiles, versioned envelopes, cryptographic operations, validation and safe results. Consumers use its public contract rather than implement cryptographic mechanisms themselves.

| Responsibility outside the library | Owner |
|---|---|
| Protection purpose, classification, access, key selection, data lifecycle and accountable evidence | Consuming artefact |
| Durable key custody, permitted key operations, rotation, revocation and recovery material | Trusted key provider under the responsible owner's authority |
| Network protocols, deployment secrets and provider-level protection | Infrastructure or the responsible protocol provider |
| Identity, trust assertions, credential lifecycle and authorisation | Respective identity, authentication and authorisation owners |

Apply [ADR-0020](../../decisions/ADR-0020-cryptographic-agility-and-long-term-security.md), [Security Standard §8](../../standards/security-standard.md#8-secrets-and-cryptography) and the applicable [Engineering](../../standards/engineering-standard.md), [Privacy](../../standards/privacy-standard.md) and [TypeScript Package](../../standards/typescript-package-standard.md) Standards.

## 2. Functional design and lifecycle

**Protection profiles.** Each immutable profile version defines the permitted algorithms, parameters, key purposes, encodings, context binding, interoperability rules and usage limits. Use reviewed authenticated encryption (AES-256-GCM as the initial profile), appropriate hash and key derivation mechanisms, and operating-system-backed cryptographic randomness. Adopt ML-KEM (FIPS 203) for applicable post-quantum key establishment and ML-DSA (FIPS 204) for applicable long-lived signatures from initial release. Assess SLH-DSA and reviewed hybrid profiles according to risk and interoperability. A hybrid profile must satisfy all its required components. Never negotiate a weaker profile, introduce a custom primitive or handshake, or treat the presence of one algorithm as proof of end-to-end protection.

**Encryption and envelopes.** Encrypt bounded bytes or streams using scoped envelope keys. The library ensures nonce uniqueness for each encryption key, including concurrent calls, retries and restarts; where this requires provider guarantees, refuse operation without them. Authenticate the protected content and security-relevant metadata against the caller's expected context. Reject changed context, tampering, truncation, reordering or substitution. For streams, use reviewed framing and enforce declared completion and ordering; no unauthenticated plaintext or incomplete stream may be released as a successful result. Use caller-owned protected staging where whole-message verification requires it. Context binding does not prevent replay within the same context; the consumer enforces freshness and replay policy.

**Key protection.** Encapsulate and decapsulate shared secrets through an approved recipient profile; use the established secret through the profile's key derivation and protection mechanisms, not as a public result. Wrap and unwrap data keys under authorised key references; bind recipient, purpose and applicable context to the protected key. Key encapsulation alone does not authenticate a sender. Do not export durable private or secret keys.

**Signatures.** Sign the supplied content or explicitly supported digest representation and bound context. Verify against the trusted expected key, profile and content representation. Distinguish a valid cryptographic signature from an assertion of identity, current trust, legal validity or trusted signing time. These remain the consumer's responsibility.

**Migration.** Use explicitly authorised source and destination profiles and key versions. Verify existing protection before producing a replacement; rewrap only when the existing content protection remains acceptable, otherwise re-encrypt. Authenticate the resulting envelope and preserve required context. Do not alter the original or retire a key on the consumer's behalf. Preserve supported historical decoding and verification subject to current security and legal authority; historical-only profiles cannot create new protection. The consumer commits replacements, reconciles interrupted migrations and manages revocation, compromise recovery and disposal. Rewrapping cannot remedy exposure of previously compromised content or keys.

Publish finite profile and operation limits for bytes, metadata, recipients, stream framing, concurrent work, memory, provider deadlines and per-key use. Reject work outside those limits, support cancellation of long-running work, and isolate failures. Randomised operations need not be deterministic. Each invocation owns only transient working material; minimise its lifetime and release it on completion or failure without claiming guaranteed erasure in a managed runtime. There are no owned stores, transactions, background jobs or durable lifecycle.

## 3. Public interfaces

The library exposes typed, direct package operations. The following are conceptual interfaces, not exact exported symbols.

| Typed operation | Input → output |
|---|---|
| Validate profile and protection envelope | Profile, envelope where applicable, provider capabilities and approved constraints → supported, unsupported, invalid, refused or unavailable |
| Encrypt / decrypt | Bounded content or envelope, approved profile, scoped key reference and expected context → protected envelope / authenticated content |
| Encapsulate / decapsulate; wrap / unwrap | Approved profile, authorised recipient or wrapping key reference, context and applicable protected key material → encapsulation or wrapped key and/or operation-scoped key handle |
| Sign / verify | Content or approved digest representation, expected context, profile and scoped key reference; signature for verification → versioned signature / valid, invalid or indeterminate verification |
| Migrate protection | Existing envelope, expected context, authorised source and destination profiles and key references → validated replacement envelope or safe failure |

| Public value | Contents and constraints |
|---|---|
| Profile | Stable identifier and version; operation, algorithms, key and encoding requirements, supported use and limits. |
| Key reference | Opaque provider-scoped identity and version, permitted operation and usage scope; a reference is not authority. |
| Context | Canonical, unambiguous caller-supplied binding of protection purpose and resource/installation/tenant scope where applicable; include group or other isolation dimensions when required. Associated data is authenticated, not confidential. |
| Envelope | Format and profile versions, key reference/version, required nonce and authentication data, protected content and applicable recipient/key-encapsulation material. Bind security-relevant metadata; reject malformed, conflicting or unsupported representations. |
| Signature | Versioned profile, signer key reference/version, representation and signature bytes. Verify against independently supplied expected values, not untrusted claims. |
| Result | Qualified success, invalid verification or safe failure; distinguish refusal, cancellation, timeout and unknown provider outcome. Success establishes only the completed cryptographic operation, not persistence, delivery, identity or authority. |

Use the following stable source codes for failures; return bounded structured facts, not provider messages, plaintext or key material. Consumers use Error Normalisation for authorised public and diagnostic projections. The corresponding message reference is `cryptographic.<lowercase-code>` with underscores preserved; no parameters are required.

| Code | Meaning / category | Outcome and retry |
|---|---|---|
| INVALID_INPUT | Malformed or out-of-bounds input / invalid | Rejected; correct input |
| UNSUPPORTED_PROFILE | Unsupported version, profile or required mechanism / invalid | Rejected; no automatic fallback |
| PROTECTION_REFUSED | Scope, key use or protection constraints not satisfied / forbidden | Rejected; obtain valid authority or configuration |
| VERIFICATION_FAILED | Authentication, signature or envelope integrity check failed / invalid | Failed; no output or automatic retry |
| RESOURCE_LIMIT | Capacity or key-use limit reached / throttled | Rejected; retry only within safe limits |
| PROVIDER_UNAVAILABLE | Required key operation or entropy unavailable / unavailable | Failed or rejected; conditional retry |
| CANCELLED | Operation cancelled / conflict | Cancelled; conditional on safe restart |
| TIMEOUT | Deadline exceeded / unavailable | Timed out; provider effect may be uncertain |
| PROVIDER_OUTCOME_UNKNOWN | Provider effect cannot be established / unavailable | Uncertain; reconcile before retry |
| INTERNAL_FAILURE | Unexpected cryptographic or runtime failure / internal | Failed or unknown; no automatic retry |

Do not return usable partial results or disclose distinctions that create a decryption, key-existence or padding oracle. Retry advice never establishes safety by itself. Repeat encryption only with safe fresh nonce/key usage. No HTTP endpoints, event transport, owned queries or data export apply; this is a direct-use library, not a data service. Versioned envelopes and signatures are portable only across compatible profiles and authorised key providers.

## 4. Roles, permissions and data protection

The library has no IAM roles or permission grants. Trusted callers establish identity, assurance, purpose, scope and current authority before supplying operations and key references. The library validates required context and profile constraints; the provider enforces permitted key operations. A cryptographic check cannot substitute for authorisation. Unknown or missing mandatory constraints prevent the affected operation.

Protect secrets, plaintext and sensitive metadata in memory and across the provider boundary. Assess side channels, timing, entropy and dependency assurance. Do not retain or log sensitive inputs, intermediate material or provider faults. Key inventory, protection policy, legal holds, erasure, compromise handling and audit records remain with responsible consumers and custodians. The library returns safe evidence of its operation to the caller; it does not invoke Logging, Audit or Observability or create recursive diagnostics.

## 5. Dependencies and composition

Consumers install and call the public package without a Nuxt host, service initialisation or library-owned configuration. The library defines and validates profile and provider compatibility; callers supply trusted approved profile selection, scope, applicable current key policy and operation-specific provider operations or handles. A provider must support the exact required key version, purpose, permitted operations, protection guarantees and safe failure reporting. No provider access, key generation or retry may occur outside the authorised operation.

The host or consuming owner binds its own conforming provider and supplies the runtime facilities. Local in-process use must be supported without a mandatory remote KMS; remote or non-exportable key custody is conditional on the selected provider. Do not create a provider lifecycle or a new infrastructure integration requirement. If mandatory entropy, runtime capability, key material or provider operation is unavailable, refuse the affected operation without substituting weaker protection. Assess infrastructure support using the [cryptographic technology inventory](../../infrastructure/infrastructure/infrastructure-record.md#cryptographic-technology-and-implementation-candidates).

The root `CONTRACT.md` defines supported runtimes, profiles and encodings, exact typed exports, provider inputs and guarantees, finite limits, error mappings and interoperability, with working independent consumption examples. Select maintained reviewed dependencies under the governing standards; no required peer artefact or dedicated infrastructure service, persistent configuration, startup, readiness or shutdown interface is needed. Compatible upgrades preserve documented callers and protected formats; discontinued security profiles require explicit controlled migration, not silent fallback.

No unresolved conceptual scope decision or named artefact dependency is identified. Exact reviewed profiles, provider compatibility and safe operating limits require implementation and acceptance evidence.

## 6. Presentation, help and internationalisation

Not Applicable — no user interface, navigation or rendering; no native user help for a direct-use technical library; no translated interface messages because consumers own presentation of safe message references. Developer integration guidance belongs in the public contract. No artificial UI or resources.

## 7. Acceptance criteria

| Gate | Observable outcome |
|---|---|
| G2 | Complete all declared operations, initial applicable lattice-based profiles, versioned models, limits, safe source codes and independent public contract; document reviewed dependencies, trust boundaries and supported runtimes/provider guarantees. |
| G3 | Demonstrate known-answer and independent interoperability evidence for every supported profile and encoding, including applicable ML-KEM/ML-DSA and hybrid modes; reject tampering, wrong context, wrong key, downgrade, truncated/reordered streams and unsafe partial output. |
| G3 | Establish nonce and key-use safety under concurrency, restart and retry; verify scoped and non-exportable key handling where supported, provider failure and uncertainty, cancellation, bounded workloads, side-channel assessment and absence of secret disclosure. |
| G3 | Demonstrate authorised rotation, rewrapping/re-encryption, historical verification, revocation and compromise recovery with conforming providers; verify compatible upgrades and independent headless consumption from CONTRACT.md alone. |
| G4 | Logging consumes the public contract directly for diagnostic protection and archive authenticity. Verify actual configured protection, rotation, historical archive verification and safe refusal when mandatory protection is unavailable, without copied cryptography or recursive diagnostic dependencies. |

No test-only provider establishes operational custody assurance. Apply the governing production-representative and production-specific security acceptance requirements.
