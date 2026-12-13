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

**Profiles.** Each immutable profile version defines permitted operations, algorithms, parameters, key purposes, encodings, context binding and usage limits. The library publishes supported profiles and their compatibility. Creation requires a currently approved profile; historical-only profiles permit authorised reading, verification and migration, not new protection. Disabled profiles are refused. The caller supplies current policy and the library enforces its security floor; unknown eligibility or unavailable mandatory mechanisms block the operation. Use AES-256-GCM for initial authenticated encryption, appropriate hash and key derivation mechanisms, and operating-system-backed cryptographic randomness. Adopt ML-KEM (FIPS 203) for applicable post-quantum key establishment and ML-DSA (FIPS 204) for applicable long-lived signatures from initial release. Assess SLH-DSA and reviewed hybrid profiles according to risk and interoperability. Every required hybrid component must succeed. Use reviewed standardised mechanisms; no custom primitives, handshakes or silent downgrade.

**Encryption and decryption.** Use scoped data keys to protect bounded bytes or streams. The library owns safe nonce selection and enforcement: a key/nonce pair must not be reused, including after cancellation, failure, concurrent execution or restart. Use a fresh data key for each new envelope by default. Reuse of a key across envelopes requires a conforming provider's durable, concurrency-safe nonce and usage reservation; spent or uncertain reservations cannot be reclaimed. Within an envelope, apply the selected reviewed profile's nonce and invocation limits. Refuse protection if these guarantees cannot be established. Authenticate security-relevant metadata and the expected context supplied independently by the caller. Reject tampering, substitution, truncation and context mismatch. The consumer owns replay prevention and freshness.

**Streams.** Use a reviewed interoperable streaming profile that authenticates framing, order and completion, or stage a complete authenticated message before release. For decryption, verified portions may enter a protected caller-supplied staging destination, never an authoritative or externally visible destination before successful whole-stream authentication. Encryption output is likewise provisional until successful finalisation. Reject missing, duplicated, reordered or extra frames and failed final authentication. Report success only after the entire declared stream has been processed and authenticated as applicable. On failure or cancellation, invalidate the provisional result; the staging owner discards it and prevents publication. A partial stream is never a valid envelope or successful plaintext result.

**Key establishment and protection.** Encapsulation establishes a fresh shared secret for an approved recipient key and returns its encapsulation and a protected temporary handle. Decapsulation accepts the matching encapsulation and authorised recipient key; follow the profile's rejection semantics without revealing validity through an oracle. A derived secret or handle does not itself prove sender identity, recipient possession or successful decryption; confirm protection through the selected authenticated protocol. Derive purpose-separated keys through the profile. Wrap a permitted data-key handle under an authorised wrapping key and return protected key material; unwrap only with the expected profile, recipient, scope and authorised wrapping key. Bind these facts to the wrapped key. Never export raw shared secrets, private keys or data keys through the public interface.

**Temporary keys.** An opaque handle represents transient key access, not key bytes or authority. Bind it to its issuing provider, approved operation or bounded protection session, key purpose, profile, scope and expiry. Prevent serialisation, cross-session substitution and use after release, expiry or revocation. The library releases its temporary material on all terminal paths; where a caller holds a temporary handle across calls, the caller must explicitly release it when finished and the library must enforce expiry and refuse subsequent use. A provider retains custody and disposes of its own temporary material. No durable key generation, import, export or administration is provided.

**Signatures.** Sign bounded content or a profile-defined digest representation with its expected context and approved signing key. Verify the same representation against the independently trusted verification key, profile and context. A negative cryptographic check is an invalid verification, not an infrastructure failure. Neither a valid signature nor a digest establishes identity, current trust, legal validity or trusted signing time.

**Migration.** Authenticate the existing envelope under its authorised historical or current profile. Rewrap only if the content protection remains acceptable and the profile permits independently authenticated replacement of wrapping material; otherwise re-encrypt with fresh protection. Preserve the required context, or bind an explicitly authorised replacement context during re-encryption. Return a complete validated replacement without changing the original. The consumer commits the replacement, reconciles interrupted work and decides when the old key may be retired. Historical verification and decryption remain subject to current policy and key availability. Revocation, compromise and recovery are governed by the owner and custodian; rewrapping cannot repair previous disclosure.

**Failure and capacity.** Validate all required inputs, authority and limits before expensive or irreversible work. An invocation ends in success, a negative verification, refusal, failure, cancellation or timeout; an external provider's effect can remain unknown. Never publish a partial result or accept a late success after cancellation or timeout. Release local resources promptly and invalidate affected temporary handles; do not claim remote work stopped unless confirmed. Do not automatically repeat an uncertain provider operation. The caller reconciles it before further use; a safe restart uses new protection material and does not reuse uncertain nonce or key-use reservations. Do not mutate caller inputs or interfere with independent operations.

Publish finite per-profile limits on content, metadata, recipients, frames, memory, simultaneous operations, temporary-handle lifetime, deadlines and per-key usage. Callers may request tighter limits, never relax security bounds. Reject over-limit work without unbounded allocation or waiting. Support incremental processing with bounded buffering independent of total stream length. Randomised operations need not be deterministic. Minimise the lifetime and exposure of working material without claiming guaranteed erasure in a managed runtime. There are no owned stores, transactions, durable jobs or background lifecycle.

Initial local acceptance must support at least four simultaneous operations. On a documented representative local development runtime with a conforming in-process provider, the 95th-percentile completion time for 1 MiB authenticated encryption or decryption and for signing or verifying a 1 KiB message and for encapsulation, decapsulation, wrapping or unwrapping a profile-supported key must not exceed 250 ms per operation at that concurrency. Four simultaneous 64 MiB streams must each sustain at least 4 MiB/s of payload throughput, with at most 16 MiB of additional library-owned working memory per stream, excluding caller-owned input, output and staging storage. Measure complete stream finalisation. These are minimum supported workloads, not maximum input sizes. Publish separate finite deadlines and capacity targets for each additional provider mode; remote delays are not part of the local benchmark. Do not weaken protection to meet a target.

## 3. Public interfaces

These are intended typed operations, not implementation signatures. All protection operations receive a trusted approved profile selection, expected context, applicable authority and limits; provider binding is required where key access is needed.

| Typed operation | Input → output |
|---|---|
| Discover profiles | Operation or supported version filter → supported immutable profile descriptions and limits |
| Validate profile | Profile, intended operation, current policy and provider capabilities → supported and eligible, unsupported, invalid, refused or unavailable |
| Validate envelope | Bounded envelope, expected context and profile → structurally valid or qualified failure; structural validity is not authentication |
| Encrypt | Bounded plaintext or stream, authorised key reference or data-key handle → complete protected envelope |
| Decrypt | Envelope, expected context, authorised key reference or handle, protected staging for streams → authenticated plaintext or completed authenticated staging result |
| Encapsulate | Authorised recipient key reference → encapsulation and temporary derived-key handle |
| Decapsulate | Encapsulation and authorised recipient key reference → temporary derived-key handle under the profile's semantics |
| Wrap | Permitted data-key handle and authorised wrapping key reference → wrapped key |
| Unwrap | Wrapped key and authorised wrapping key reference → temporary data-key handle |
| Release temporary handle | Handle bound to the current caller/session → confirmed release or qualified failure; unusable locally thereafter |
| Sign | Bounded content or supported digest representation and authorised signing key reference → versioned signature |
| Verify | Content or supported digest, signature and trusted expected verification key reference → valid, invalid or indeterminate |
| Migrate | Existing envelope, expected context, approved source and destination profiles, key references and authorised destination context → complete replacement envelope and qualified migration result |

| Public value | Type and constraints |
|---|---|
| Profile | Immutable versioned definition of algorithms, operation eligibility, key purpose, representations, interoperability and limits. Caller policy can restrict its use. |
| Key reference | Opaque provider-scoped identifier and key version with required purpose and scope. Trusted binding supplies actual permissions and status; the identifier alone grants none. |
| Temporary handle | Non-serialisable opaque capability for temporary key operations, bound to provider, session, scope, profile, allowed use and expiry. No raw key exposure. |
| Context | Canonical bounded caller-supplied binding of protection purpose and resource, installation, tenant and group scope where applicable. Associated data is authenticated, not confidential. |
| Encapsulation / wrapped key | Versioned protected bytes with applicable profile, recipient or wrapping key reference/version and context binding; not a plaintext secret or proof of authority. |
| Envelope | Versioned format and profile, key reference/version, required nonce/framing and authentication data, protected content and applicable wrapped or encapsulated keys. Authenticate security-relevant fields; reject ambiguous representations. |
| Signature | Versioned profile, key reference/version, representation and signature bytes. Claims are untrusted until independently verified. |
| Stream result | Qualified completion and bounded length/framing information; plaintext or ciphertext is usable only after successful completion. No partial success. |
| Migration result | Complete replacement, source and destination profile/key versions and actual rewrap or re-encryption outcome; no claim of consumer commitment or key retirement. |

Validate untrusted data against canonical versioned public definitions. Reject malformed, oversized, ambiguous and unsupported representations; never interpret untrusted metadata as authority. The library owns serialisable schemas and typed operation and provider contracts, independently of provider SDKs. Compatible consumers share those definitions rather than recreate them.

### Results and errors

Every operation returns a typed outcome. Successful results contain only the defined output; validation reports structural compatibility or eligibility, not proof of cryptographic validity or access. Signature verification returns `valid` or `invalid` only after a completed check; a refusal, failure, cancellation, timeout or unavailable check returns `indeterminate` with the applicable failure. Failed ciphertext or key-envelope authentication returns no plaintext or usable handle. A failure includes a stable source code, category, message reference, retry hint and known outcome. Provider effect is separately qualified as confirmed, absent, unknown or not applicable; a timeout never proves rollback. No result implies consumer persistence, delivery, identity or authority.

| Code | Meaning / category | Outcome and retry |
|---|---|---|
| INVALID_INPUT | Malformed or out-of-bounds input / invalid | Rejected; no |
| UNSUPPORTED_PROFILE | Unsupported version, profile or mandatory mechanism / invalid | Rejected; no |
| PROTECTION_REFUSED | Policy, scope or key-use constraints unsatisfied / forbidden | Rejected; no |
| VERIFICATION_FAILED | Completed negative integrity or authenticity check / invalid | Failed; no |
| RESOURCE_LIMIT | Capacity or key-use limit reached / throttled | Rejected; conditional |
| PROVIDER_UNAVAILABLE | Required provider operation or entropy unavailable / unavailable | Rejected or failed as known; conditional |
| CANCELLED | Operation cancelled / conflict | Cancelled; conditional |
| TIMEOUT | Deadline exceeded / unavailable | Timed out; conditional on reconciliation |
| PROVIDER_OUTCOME_UNKNOWN | Required provider effect cannot be established / unavailable | Uncertain; unknown |
| INTERNAL_FAILURE | Unexpected runtime or cryptographic fault / internal | Failed or unknown as known; unknown |

Message references use `cryptographic.<lowercase-code>` with underscores preserved, without parameters. Consumers use Error Normalisation for authorised public and diagnostic projections; no direct dependency or recursive reporting. Source results are for trusted callers only. Collapse sensitive failure distinctions at untrusted boundaries to prevent key-existence, decapsulation, authentication and padding oracles. Never include secret material, provider messages or arbitrary inputs in errors. Retry hints are advisory; the conditions in §2 apply.

Not Applicable — HTTP endpoints, events, owned queries and record export: the library has no transport or owned records. Portable envelopes and signatures require compatible profiles and authorised key providers.

## 4. Roles, permissions and data protection

Trusted callers establish identity, assurance, purpose, scope and current authority. The library validates required context, profile and key-use constraints; the provider enforces the actual permitted key operations. Missing or unknown mandatory authority blocks use. No library-owned IAM roles or permission grants apply.

Protect plaintext, secrets and sensitive metadata in memory and across the provider boundary. Assess side channels, timing, entropy, dependency assurance and resource-exhaustion threats. Keep sensitive material out of public client configuration, errors and diagnostics. Do not retain it beyond the operation or bounded protection session. Consumers and custodians own inventory, legal holds, erasure, compromise handling and attributable audit evidence. Safe source outcomes support that evidence without inventing commitment or invoking Logging, Audit or Observability.

## 5. Dependencies and composition

Use direct package exports without Nuxt, service initialisation or library-owned settings. The caller supplies approved policy, scope, limits and a conforming provider binding. The library owns the provider-neutral contract and validation; no consumer-written cryptographic mechanism or provider-specific type is needed.

| Required facility for selected operation | Responsibility and failure behaviour |
|---|---|
| Local cryptographic runtime | Reviewed primitives and secure entropy; refuse if required capabilities or randomness are unavailable. |
| Key provider | Resolve trusted scoped key references, versions, current usage eligibility and supported operations. Supply authorised signing, verification, encryption, decryption, key establishment or wrapping operations/handles as required. Enforce non-exportability where required, temporary-key release, key-use limits and durable nonce reservation when keys are reused across envelopes. Refuse missing or incompatible guarantees. |
| Protected stream staging | Caller-owned bounded destination for provisional output; isolate it until successful finalisation, report failures and discard/invalidate incomplete work. Refuse a stream requiring staging if a conforming destination is unavailable. |

The in-process mode is mandatory; remote or non-exportable custody is supported through compatible provider operations where selected, without a mandatory remote KMS. Never fall back to exportable keys or weaker protection. Provider calls obey authorised scope and deadlines; unavailable or uncertain operations fail safely. The library owns no provider provisioning or lifecycle. Assess environment support against the [cryptographic technology inventory](../../infrastructure/infrastructure/infrastructure-record.md#cryptographic-technology-and-implementation-candidates).

The root `CONTRACT.md` and public definitions specify exact exports, supported runtimes, profiles, encodings, provider guarantees, limits, error mappings, interoperability and independent consumption examples. No named peer artefact, dedicated infrastructure service, persistent settings, startup, readiness service or shutdown interface is required. No discovery, search, reporting or derived information contribution applies beyond package declarations. Compatible upgrades preserve supported calls and protected formats; unsupported or unsafe profiles require controlled migration.

No unresolved conceptual scope or named artefact relationship remains within this specification. Exact reviewed interoperable formats, dependency versions, provider implementations and supported limits meeting the stated floor belong to implementation and acceptance. Unsupported mandatory protection blocks the affected operation.

## 6. Presentation, help and internationalisation

Not Applicable — presentation and navigation: no user interface or rendering. Native user help: no user-facing operation; developer guidance belongs in the public contract. Translated interface messages: consumers own presentation and translation of the stable message references in §3. No artificial UI or resource directories.

## 7. Acceptance criteria

| Gate | Observable outcome |
|---|---|
| G2 | All §3 operations, typed values, outcome/error semantics and initial applicable lattice-based profiles are implemented; canonical definitions, provider contracts, security limits, threat assessment and self-contained public contract agree. |
| G3 | Independently consume the package from its contract alone. Establish known-answer and independent interoperability evidence for each supported profile, encoding and provider mode, including applicable ML-KEM/ML-DSA and hybrid profiles. Verify profile eligibility, signature result distinctions, context/key substitution, tampering, malformed data and downgrade refusal. |
| G3 | Establish nonce and key-use safety across concurrency, retry, cancellation and restart; verify temporary-handle isolation, expiry and release, non-exportability where required, and absence of secret disclosure or observable failure oracles within the assessed threat model. Verify complete stream authentication and rejection of missing, duplicated, reordered, extra or corrupt frames; no publication on failure. |
| G3 | Exercise provider outage, incompatible capabilities, uncertain effects, timeouts, cancellation, late results, staging failure and safe restart. Verify rotation, authorised rewrapping/re-encryption, historical verification, revocation, compromise recovery and compatible upgrades with conforming providers. |
| G3 | Meet the §2 local workload, latency, throughput and memory targets and documented additional-mode limits; measure on recorded runtime/provider revisions, including concurrent work, over-limit rejection, bounded buffering and resource release. |
| G4 | Logging consumes the public contract directly for diagnostic protection and archive authenticity. Verify actual configured protection, rotation, historical archive verification, failure isolation and safe refusal of unavailable mandatory protection, without copied cryptography or recursive dependencies. |

No test-only provider establishes operational custody assurance. Apply the governing production-representative and production-specific security acceptance requirements.
