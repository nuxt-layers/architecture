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

**Encryption and decryption.** Encrypt is a complete envelope operation, not a bare cipher call. The caller supplies the content, expected context and approved key-protection mode and applicable recipient, wrapping or direct data-key references. The library establishes a fresh temporary data-encryption key by default, protects the content and produces all key-recovery material needed for subsequent decryption. It supports the following modes through reviewed interoperable profiles:

| Key-protection mode | Creation and later recovery |
|---|---|
| Symmetric envelope | Generate a fresh data key and wrap it under the authorised durable wrapping key. Recover it by authenticated unwrapping with the matching key version. |
| Recipient envelope | Generate a fresh data key. For each authorised recipient, encapsulate to its approved public key, derive a purpose-separated wrapping key and protect the data key using the profile. Recover the data key through the matching recipient private-key operation, derivation and authenticated unwrapping. |
| Direct key | Use an explicitly authorised durable data-key version without wrapping, only where current policy and the profile permit it. Recover through the matching durable data-key operation. This is not the default or a fallback for unavailable envelope protection. |

The library owns the whole sequence, including temporary key creation or derivation, encryption, key protection and finalisation. A successful envelope is complete and recoverable using its published representation, compatible profile, independently authorised key access and expected context after all original temporary handles and process state have gone. Success does not establish the future availability or possession of a recipient's key. For multiple recipients, validate the entire authorised recipient set and protect the same data key for every required recipient; no silent omission, substitution or partial success. Every permitted recovery path must satisfy current protection requirements, including any mandatory post-quantum or hybrid protection. No weaker parallel recovery path may defeat them.

Decrypt resolves the profile and recorded key-protection mode, validates the envelope against the independently supplied expected context and authorised recovery selection, recovers or accesses the correct data key, authenticates the content and returns only authenticated plaintext. The library performs these steps; the caller never reconstructs the cryptographic workflow. Envelope metadata cannot select or authorise arbitrary provider operations. Unavailable, revoked or mismatched required keys, failed recovery and incomplete or unauthentic envelopes produce no successful plaintext result.

The library owns safe nonce selection and enforcement for every nonce-based protection operation. A key/nonce pair must not be reused, including after cancellation, failure, concurrent execution or restart. Direct key use or any other permitted reuse across envelopes requires a conforming provider's durable, concurrency-safe nonce and usage reservation for the actual key, including aliases; spent or uncertain reservations cannot be reclaimed. Within an envelope, enforce the selected profile's nonce and invocation limits. Refuse operation if the guarantees cannot be established. Authenticate content, its expected context and all security-relevant fields, including the association between content and its authorised recovery material, using the profile's reviewed protection format. The consumer owns replay prevention and freshness.

**Streams.** Apply the same complete protection and recovery operations to bounded streams using a reviewed interoperable streaming profile that authenticates framing, order and completion. Alternatively, use a reviewed whole-message profile with protected staging and bounded working memory. Encryption, decryption and migration receive a conforming caller-owned staging destination whenever output cannot be returned atomically. Provisional output, including individually verified plaintext portions, must remain isolated from authoritative or externally visible destinations until whole-message completion succeeds. Where whole-message authentication has not yet been established, any necessary unverified plaintext may exist only within protected internal working material or explicitly isolated staging, never as a readable consumer result. Reject missing, duplicated, reordered or extra frames, length mismatches and failed final authentication. Finalisation returns a completed authenticated result or invalidates the provisional output. On failure, timeout or cancellation, the staging owner discards or quarantines incomplete work and prevents publication; the library reports any uncertain cleanup. A partial stream is never a valid envelope or successful plaintext result.

**Key establishment and protection.** The library also exposes bounded constituent operations for consumers requiring key-envelope functionality independently. Generate a fresh temporary data key within the permitted custody boundary. Encapsulation establishes a fresh shared secret for an approved recipient key and returns its encapsulation and an opaque handle for the profile-defined derived key; decapsulation obtains the corresponding handle using the authorised recipient private-key operation. Neither exports the raw shared secret nor establishes sender identity, recipient possession or successful decryption. Follow the profile's rejection semantics and confirm protection through its authenticated mechanism without revealing decapsulation validity through an oracle. Wrap accepts a permitted data-key handle and an authorised durable wrapping key or a compatible derived wrapping-key handle; unwrap uses the corresponding key and authenticated expected profile, recipient, purpose and context to return a temporary data-key handle. Wrapped key material is portable independently of the original handle. Use reviewed profile-defined key derivation and wrapping, not consumer-written protocols. Refuse incompatible custody boundaries unless a conforming protected key operation or transfer preserves the required non-exportability.

**Temporary keys.** An opaque handle represents transient key access, not key bytes or authority. Bind it to its issuing provider, approved operation or bounded protection session, key purpose, profile, scope and expiry. Prevent serialisation, cross-session substitution and use after release, expiry or revocation. Internal temporary keys and intermediate material are released on every terminal path; a successful constituent operation may transfer a bounded handle to the authorised caller, who must release it when finished. The library enforces lifetime and refusal after release or expiry, including on provider failure; use trusted monotonic elapsed-time limits for local lifetimes and provider-enforced expiry for provider handles, not caller-supplied wall-clock claims. The provider disposes of its temporary material; enforce bounded active handles and expiry even if a caller abandons one. Unsuccessful or uncertain remote cleanup is not confirmed release. No raw shared secrets, private keys or data keys leave the public interface. No durable key generation, import, export or administration is provided.

**Signatures.** Sign bounded content or a profile-defined digest representation with its expected context and approved signing key. Verify the same representation against the independently trusted verification key, profile and context. A negative cryptographic check is an invalid verification, not an infrastructure failure. Neither a valid signature nor a digest establishes identity, current trust, legal validity or trusted signing time.

**Migration.** Authenticate the original envelope and recover or access its data key using an authorised source recovery path under the current or permitted historical profile. Validate the complete destination protection requirements, including the authorised recipient set. Rewrap only for an existing wrapped data key when the original content protection and context remain acceptable and the reviewed format permits replacing key-protection material without invalidating content authentication or reusing an unsafe nonce; otherwise decrypt and re-encrypt with fresh protection. A changed protected context requires re-encryption. Return a complete, independently recoverable destination envelope, with no unauthorised retained recovery paths; do not alter the original. Reuse the complete encryption, decryption and staging semantics above. The consumer commits the replacement, reconciles interrupted work and decides when the old key may be retired. Historical verification and decryption remain subject to current policy and key availability. Revocation, compromise and recovery are governed by the owner and custodian; removing a recipient from a replacement or rewrapping cannot revoke access to previously obtained envelopes or repair earlier disclosure.

**Failure and capacity.** Validate all required inputs, authority and limits before expensive or irreversible work. An invocation ends in success, a negative verification, refusal, failure, cancellation or timeout; an external provider's effect can remain unknown. Never publish a partial result or accept a late success after cancellation or timeout. Release local resources promptly and invalidate affected temporary handles; do not claim remote work stopped unless confirmed. Do not automatically repeat an uncertain provider operation. The caller reconciles it before further use; a safe restart uses new protection material and does not reuse uncertain nonce or key-use reservations. Do not mutate caller inputs or interfere with independent operations.

Publish finite per-profile limits on content, metadata, recipients, frames, memory, simultaneous operations, temporary-handle count and lifetime, deadlines and per-key usage. Callers may request tighter limits, never relax security bounds. Reject over-limit work without unbounded allocation or waiting. Support incremental processing with bounded buffering independent of total stream length. Randomised operations need not be deterministic. Minimise the lifetime and exposure of working material without claiming guaranteed erasure in a managed runtime. Not Applicable — owned persistence, transactions and durable background jobs: the library retains no durable information; any protected staging, durable key custody or nonce reservation belongs to the supplied facility.

Initial local acceptance must support at least four simultaneous operations. On a documented representative local development runtime with a conforming in-process provider, the 95th-percentile completion time for 1 MiB authenticated encryption or decryption and for signing or verifying a 1 KiB message and for fresh temporary data-key generation, encapsulation, decapsulation, wrapping or unwrapping a profile-supported key must not exceed 250 ms per operation at that concurrency. Four simultaneous 64 MiB streams must each sustain at least 4 MiB/s of payload throughput, with at most 16 MiB of additional library-owned working memory per stream, excluding caller-owned input, output and staging storage. Measure complete stream finalisation. These are minimum supported workloads, not maximum input sizes. Publish separate finite deadlines and capacity targets for each additional provider mode; remote delays are not part of the local benchmark. Do not weaken protection to meet a target.

## 3. Public interfaces

These are intended typed operations, not implementation signatures. Every applicable operation receives independently trusted profile selection, expected context, current authority, limits and cancellation/deadline constraints; a conforming provider binding is required for key access. Streaming output uses the staging contract in §2. The library supplies complete high-level protection operations as well as constituent key operations; the latter are not prerequisites the consumer must orchestrate for encryption, decryption or migration.

| Typed operation | Input → output |
|---|---|
| Discover profiles | Operation or supported version filter → supported immutable profile descriptions and limits |
| Construct in-process binding | Trusted scoped key access, compatible runtime and applicable reservation facilities → validated provider binding |
| Validate profile | Profile, intended operation, current policy and provider capabilities → supported and eligible, or qualified failure |
| Validate envelope | Bounded envelope, expected context and profile → structurally valid or qualified failure; structural validity is not authentication |
| Encrypt | Bounded plaintext or stream, approved key-protection mode and all required authorised key references, staging for streaming output → complete recoverable envelope or completed envelope staging result |
| Decrypt | Complete envelope or stream, independently expected context and authorised recovery key selection, protected staging for streaming output → authenticated plaintext or completed authenticated staging result |
| Generate temporary data key | Approved profile, key purpose, scope and compatible custody binding → fresh temporary data-key handle |
| Encapsulate | Authorised recipient public-key reference → encapsulation and temporary derived-key handle |
| Decapsulate | Encapsulation and authorised matching recipient private-key operation → temporary derived-key handle under the profile's semantics |
| Wrap | Permitted data-key handle and authorised durable wrapping key reference or derived wrapping-key handle → authenticated wrapped key material |
| Unwrap | Wrapped key material and corresponding authorised wrapping key reference or derived handle → temporary data-key handle |
| Release temporary handle | Handle bound to the current caller/session → confirmed release or qualified failure; unusable locally thereafter |
| Sign | Bounded content or supported digest representation and authorised signing key reference → versioned signature |
| Verify | Content or supported digest, signature and trusted expected verification key reference → valid, invalid or indeterminate |
| Migrate | Existing envelope or stream, expected source context, approved source profile and authorised recovery selection, complete destination protection selection and context, protected staging where required → recoverable replacement envelope or completed envelope staging result, and qualified migration result |

| Public value | Type and constraints |
|---|---|
| Profile | Immutable versioned definition of algorithms, operation eligibility, key purpose, representations, interoperability and limits. Caller policy can restrict its use. |
| Key reference | Stable logical key identifier and version within a trusted custody namespace, with explicit role (durable data, wrapping, recipient or signature key), purpose and scope. Trusted provider binding resolves the reference and actual key status; the identifier alone grants no authority. Portable references identify the same key material or an authorised compatible recovery operation, not a process handle. |
| Protection selection | Approved profile and mode, complete permitted recipient/wrapping key references or direct data-key reference, expected context and applicable policy/limits. Recovery selection identifies an independently authorised matching path. |
| Temporary handle | Non-serialisable opaque capability for temporary key operations, bound to provider, session, scope, profile, allowed use and expiry. No raw key exposure. |
| Context | Canonical bounded caller-supplied binding of protection purpose and resource, installation, tenant and group scope where applicable. Associated data is authenticated, not confidential. |
| Encapsulation / wrapped key | Distinct profile-defined versioned representations: encapsulation bytes for the recipient key version and authenticated wrapped data-key bytes for the wrapping mechanism. Include or bind the applicable recipient/wrapping reference, purpose and context. Neither contains a raw secret or proves authority. |
| Envelope | Versioned format, content and key-protection profile identifiers, mode, protected content, required nonce/framing and authentication data. Symmetric mode carries the wrapping-key reference/version and wrapped data key; recipient mode carries the complete profile-defined recipient entries, each with recipient key reference/version, encapsulation and wrapped data key; direct mode carries the durable data-key reference/version. Include all required derivation and decoding parameters. Bind the applicable recovery material and metadata to the protected content; reject incomplete, inconsistent, duplicate or ambiguous representations. No temporary handle, raw key or private process state is required for later recovery. |
| Signature | Versioned profile, key reference/version, representation and signature bytes. Claims are untrusted until independently verified. |
| Stream result | Qualified completion, output kind, bounded length/framing information and the caller's opaque staging reference. Usable only after successful whole-message completion; no partial success or assertion of durable publication. |
| Migration result | Complete replacement or completed staging result, source/destination protection profiles and relevant key references/versions, actual rewrap or re-encryption outcome; no claim of consumer commitment or key retirement. |

Validate untrusted data against canonical versioned public definitions. Reject malformed, oversized, ambiguous and unsupported representations; never interpret untrusted metadata as authority. The library owns serialisable schemas and typed operation and provider contracts, independently of provider SDKs. Compatible consumers share those definitions rather than recreate them.

### Common typed contracts

The public package exposes immutable versioned contract definitions, supported limits and the source error catalogue. Each operation has typed inputs and a closed result type. Publish canonical schemas for serialisable values and public types for callable interfaces, not provider SDK types. Pure discovery and structural validation are synchronous; operations involving streams or providers may be asynchronous. Contain exceptions and rejected promises as typed failures where the runtime remains able to execute.

| Common value | Required meaning |
|---|---|
| Operation context | Trusted authority, current policy and eligibility revision, expected context, selected profile/mode and scoped key access, as applicable. |
| Execution controls | Published finite default limits on bytes, recipients, frames, work, concurrency, active handles, duration and provider deadlines; optional tighter caller limits and cancellation. Use elapsed time for deadlines. |
| Content | Bounded bytes or byte stream with declared length or profile-defined bounded completion; signature input is bounded bytes or an explicitly profile-identified digest. |
| Provider binding | Version, custody namespace, supported operations, key resolution and guarantees including freshness, non-exportability, reservation, expiry and actual effect reporting. |
| Staging binding | Versioned protected source/destination with scoped session, byte limit, provisional access, finalisation and invalidation guarantees. |
| Contract definitions | Supported versions, operation/value schemas, profiles, limits and source-owned error catalogue. |

The in-process binding constructor validates authorised caller-supplied key access and applicable reservations without provisioning durable keys or stores. Supplied ports are public contracts. Every potentially blocking port receives applicable execution controls. Their complete intended operation groups are:

| Port operation | Input → successful output |
|---|---|
| Capabilities and key resolution | Expected namespace, key reference/version, purpose, scope and operation → supported capabilities and resolved authorised key access/status |
| Temporary key generation/derivation | Profile, purpose, scope and compatible source material where required → scoped handle with use and lifetime constraints |
| Reserve key usage | Actual key identity, operation and bounded nonce/use requirement → confirmed non-reusable reservation and permitted allocation |
| Encapsulate/decapsulate | Authorised recipient key access, profile, context, encapsulation for decapsulation → encapsulation and derived handle / derived handle |
| Wrap/unwrap | Authorised wrapping access, profile, expected context and data-key handle or wrapped material → authenticated wrapped material / recovered data-key handle |
| Encrypt/decrypt | Authorised key access, profile, expected context, bounded content and applicable reservation → profile-defined protected content / authenticated plaintext; provisional stream output stays isolated |
| Sign/verify | Authorised key access, profile, context and representation, signature for verification → signature / completed valid or invalid check |
| Release temporary key | Scoped handle and authority → confirmed release |
| Reconcile provider operation | Opaque operation reference and authority → confirmed, absent or unknown effect; no recovered secret or retry authorisation |
| Staging begin/read/write | Scoped bounded input/output session, permitted offset/order and byte data where applicable → session reference, bounded bytes or provisional-write acknowledgement |
| Staging finalise | Session and verified whole-message completion facts supplied by Cryptographic → confirmed completed staging reference and length; not consumer commitment |
| Staging invalidate/reconcile | Session or operation reference and authority → confirmed invalidation/disposal or actual known/unknown cleanup state; never usable incomplete output |

Every port returns its defined value or a bounded qualified failure. Negative cryptographic checks differ from operational failure. Provider failures report invalid input, unsupported capability, refused access, missing key, negative authentication, exhausted capacity, unavailable facility, cancellation, timeout, uncertain effect or fault. Staging failures report invalid input, refusal, capacity, unavailable facility, I/O or finalisation failure, cancellation, timeout or uncertain effect. Report actual effects and safe reconciliation references when applicable. Map these facts to the source catalogue below; contradictory or unmapped facts fail safely. Acknowledgements prove only their stated effect. Reconciliation is a supplied-facility operation under caller authority, not a library-owned service.

### Results and errors

Every callable package operation returns a discriminated result with the supported contract version and exactly one of these variants:

| Variant | Contents and meaning |
|---|---|
| Success | The operation-specific value. Verify returns valid; validation establishes eligibility or structural validity only. No error. |
| Invalid verification | Verify only: completed negative signature check, VERIFICATION_FAILED and known failure facts. |
| Failure | Primary source failure and bounded secondary failure facts if applicable; no usable operation output. Verify returns indeterminate, never a false invalid signature. |

Failed content or key authentication returns failure, not partial success. Decapsulation follows the reviewed profile's rejection semantics without exposing secret-dependent distinctions. Each error fact contains the catalogue identity/revision, inputCode, stable code, category, messageKey, retry and actual canonical outcome. Optional safe opaque correlation/cause references require caller authority. Bound external effect records by the operation limits: identify the affected facility and operation, effect (confirmed, absent, unknown or not applicable) and available opaque reconciliation reference. Qualify unavailable references and refuse unsafe reuse. A timeout or cancellation never proves rollback. No result establishes consumer persistence, delivery, identity or authority.

#### Source-owned error catalogue

Conform to the [Error Normalisation information model](../error-normalisation/stateless-library-record.md#information-model) and its public contract. Cryptographic exports one immutable machine-readable catalogue with schemaVersion 1, source `cryptographic`, revision `1`. Each row defines inputCode, code, category, messageKey and retry. Both code and messageKey are `cryptographic.<lowercase-inputCode>`, preserving underscores. Optional severity, field and correction key are omitted initially. Use the canonical token and enum constraints; preserve stable meanings across revisions. Outcome belongs to the occurrence, not the catalogue. Consumers use this catalogue directly, without reconstructing definitions.

| Input code | Category | Retry | Meaning and occurrence outcome |
|---|---|---|---|
| INVALID_INPUT | invalid | no | Malformed, contradictory or out-of-bounds representation, control or handle shape; rejected before work, failed if discovered during processing. |
| UNSUPPORTED_PROFILE | invalid | no | Unsupported profile, format, contract version, operation or mandatory mechanism; rejected or failed as observed. |
| PROTECTION_REFUSED | forbidden | no | Missing authority, policy/scope mismatch, disallowed profile or key use, revoked/expired/invalidated handle, incompatible custody guarantees or unsafe reservation; rejected or failed as observed. |
| KEY_UNAVAILABLE | unavailable | conditional | Required authorised key/version cannot be resolved or accessed; rejected or failed as observed. |
| VERIFICATION_FAILED | invalid | no | Completed negative cryptographic integrity or authenticity check; failed. |
| RESOURCE_LIMIT | throttled | conditional | Exhausted capacity, rate, active handles, work, usage or reservation budget; rejected or failed as observed. |
| PROVIDER_UNAVAILABLE | unavailable | conditional | Required provider, entropy, runtime facility or authorised operation unavailable; rejected or failed as observed. |
| STAGING_FAILED | unavailable | conditional | Required staging or stream source cannot be opened, read, written or finalised; rejected or failed as observed. |
| CLEANUP_UNCONFIRMED | unavailable | unknown | Required release, disposal or staging invalidation failed or cannot be confirmed; failed if known, uncertain if in doubt. |
| CANCELLED | conflict | conditional | Cancellation accepted before terminal success; cancelled. |
| TIMEOUT | unavailable | conditional | Deadline exceeded before terminal success; timed_out. |
| PROVIDER_OUTCOME_UNKNOWN | unavailable | unknown | Required external effect, including reservation or staging, is in doubt independently of cancellation or deadline expiry; uncertain. |
| INTERNAL_FAILURE | internal | unknown | Unmapped/contradictory provider result, unexpected runtime fault or internal invariant failure; failed if known, unknown otherwise. |

Use the canonical Error Normalisation outcome tokens exactly. Preserve external effect certainty separately. Before work, rejected describes refusal; after work starts, failed requires known failure. Do not infer not_committed or committed from acknowledgements. Retain the first established terminal cause, with subsequent cleanup failures and uncertain effects as secondary facts. Required cleanup or finalisation failure alone prevents success; if no reliable cause is established, return INTERNAL_FAILURE with unknown outcome. An accepted cancellation or deadline remains the primary reason even if a later effect is uncertain.

#### Complete error mapping

The following abbreviations denote catalogue input codes, not additional codes: I = INVALID_INPUT; U = UNSUPPORTED_PROFILE; P = PROTECTION_REFUSED; K = KEY_UNAVAILABLE; V = VERIFICATION_FAILED; R = RESOURCE_LIMIT; A = PROVIDER_UNAVAILABLE; S = STAGING_FAILED; L = CLEANUP_UNCONFIRMED; C = CANCELLED; T = TIMEOUT; Q = PROVIDER_OUTCOME_UNKNOWN; F = INTERNAL_FAILURE.

All callable operations can return I for malformed inputs, R for exhausted applicable budgets, F for unexpected faults; U applies to incompatible versions, P to applicable policy/authority refusal, C/T to cancellation/deadline-bound operations, Q to uncertain external effects and L to required cleanup not established. These common conditions apply only where the operation can encounter them. In addition:

| Operation | Specific failure conditions |
|---|---|
| Discover profiles | U for unsupported contract version; a valid filter without matches succeeds with an empty list. |
| Construct in-process binding | U for incompatible versions; P for insufficient custody/reservation guarantees; K for missing required authorised key access; A for unavailable facilities. |
| Validate profile | U for unsupported mechanism/version; P for ineligible policy or incompatible guarantees; A for unavailable required capability evidence. |
| Validate envelope | U for unsupported format/profile; I for malformed or incomplete structure; P for expected context mismatch. No V from structural inspection. |
| Encrypt | K/A for unavailable key/provider; P for disallowed mode, unsafe reservation or custody; U for unsupported profile; R for exhausted usage; S for staging/source failure. |
| Decrypt | K/A for unavailable recovery access; U for unsupported representation; P for disallowed recovery/context; V for negative key/content authentication; S for staging/source failure. |
| Generate temporary data key | P for incompatible custody/purpose; U for unsupported generation; A for unavailable entropy/provider. |
| Encapsulate | K/A for unavailable recipient/provider; P for disallowed key/purpose/custody; U for unsupported mechanism. |
| Decapsulate | K/A for unavailable recipient private-key access; P for disallowed key/context/custody; U for unsupported mechanism; V only for a profile-permitted completed negative authentication check; implicit rejection remains opaque. |
| Wrap | K/A for unavailable wrapping access; P for invalidated handle or forbidden key/custody use; U for unsupported wrapping; R for exhausted usage. |
| Unwrap | K/A for unavailable wrapping access; P for forbidden scope/handle; U for unsupported wrapping; V for negative wrapped-key authentication. |
| Release temporary handle | P for unauthorised or expired/invalidated handle; A for unavailable provider; L when required disposal fails or is uncertain. Repeated authorised release succeeds only if already confirmed by evidence. |
| Sign | K/A for unavailable signing access; P for disallowed purpose/representation or unsafe use; U for unsupported signature profile. |
| Verify | K/A for unavailable verification access; P for disallowed key/context; U for unsupported profile; I for malformed representation; V only for completed negative verification. Operational failure is indeterminate. |
| Migrate | All applicable Decrypt and Encrypt conditions, including V for source authentication, S for staging/source failure and P for unauthorised destination or unsafe rewrap. Original remains unchanged. |

Map supplied port facts deterministically: invalid input → I; unsupported capability → U; refusal → P; missing key → K; negative authentication → V; capacity → R; unavailable provider/entropy → A; staging/source availability or I/O failure → S; failed/unconfirmed required release or invalidation → L; cancellation/deadline → C/T; uncertain external effect → Q; contradictory/unmapped facts → F. Preserve the primary cause and secondary facts as above. Known policy/scope refusal takes P rather than K. Malformed or excessive declared input takes I; exhaustion of an otherwise valid operation's budget takes R. Ineligible policy takes P; unsupported implementation or version takes U. Unsafe reservation takes P, exhausted reservation R, unavailable facility A and uncertain reservation Q. An uncertain reservation is spent regardless of the result.

No automatic retry. Conditional advice requires the caller to establish authority, capacity, reconciliation and fresh protection material where required. Consumers pass the exported catalogue and actual source facts to Error Normalisation for approved public and diagnostic projections. Cryptographic neither duplicates normalisation nor imports its runtime. Full results are trusted source data only; default projections are generic. Public details, diagnostic details and opaque references require separate appropriate approval. Collapse distinctions that could reveal key existence or create authentication, decapsulation or padding oracles. Never return raw exceptions, provider text, secrets, plaintext or arbitrary input in error facts.

Not Applicable — HTTP endpoints, events, owned queries and record export: the library has no transport or owned records. Portable envelopes and signatures require compatible profiles and authorised key providers.

## 4. Roles, permissions and data protection

Trusted callers establish identity, assurance, purpose, scope and current authority. The library validates required context, profile and key-use constraints; the provider enforces the actual permitted key operations. Missing or unknown mandatory authority blocks use. No library-owned IAM roles or permission grants apply.

Protect plaintext, secrets and sensitive metadata in memory and across the provider boundary. Assess side channels, timing, entropy, dependency assurance and resource-exhaustion threats. Keep sensitive material out of public client configuration, errors and diagnostics. Do not retain it beyond the operation or bounded protection session. Consumers and custodians own inventory, legal holds, erasure, compromise handling and attributable audit evidence. Safe source outcomes support that evidence without inventing commitment or invoking Logging, Audit or Observability.

## 5. Dependencies and composition

Use direct package exports without Nuxt, service initialisation or library-owned settings. The caller supplies approved policy, scope, limits and conforming operation-specific key/custody bindings. The library owns the provider-neutral contract, complete envelope orchestration and validation; no consumer-written cryptographic mechanism or provider-specific type is needed. A facility is required when the selected operation needs it, not for unrelated operations.

| Required facility for selected operation | Responsibility and failure behaviour |
|---|---|
| Local cryptographic runtime | Reviewed primitives and secure entropy; refuse if required capabilities or randomness are unavailable. |
| Key provider | Resolve stable scoped key identities, versions, roles, current eligibility and compatible operations. Provide fresh temporary data-key generation or approved derivation within the required custody boundary; wrap, unwrap, encapsulate, decapsulate, encrypt, decrypt, sign and verify as needed by the selected mode. Supply durable key resolution for later recovery, protected temporary handles, release/expiry, key-use limits and durable nonce reservation for reused keys. Preserve non-exportability and approved custody during protected key operations. Report outcomes and reconciliation information; refuse missing or incompatible guarantees. |
| Protected stream staging | Caller-owned bounded, protected destination for provisional input/output as required; isolate it until successful whole-message finalisation, prevent premature publication, acknowledge completion or invalidate/discard incomplete work and report uncertain cleanup. Refuse affected streaming operations without conforming staging. |

The library supplies a conforming in-process key-operation binding for authorised caller-supplied key access and locally generated temporary keys, without storing durable keys. Remote or non-exportable custody is supported through compatible provider operations where selected, without a mandatory remote KMS. A provider may perform only part of the workflow; the library selects and validates the complete compatible operation path without exposing protected key material or requiring consumer cryptographic composition. Never fall back to exportable keys or weaker protection. Provider calls obey authorised scope and deadlines; unavailable or uncertain operations fail safely. The library owns no provider provisioning or lifecycle. Assess environment support against the [cryptographic technology inventory](../../infrastructure/infrastructure/infrastructure-record.md#cryptographic-technology-and-implementation-candidates).

The root `CONTRACT.md` and public definitions specify exact exports, supported runtimes, profiles, encodings, provider/staging signatures and guarantees, limits, the exported source-owned catalogue, error mappings, interoperability and independent consumption examples. Declare applicable selected-mode infrastructure requirements under ADR-0012 DEP-01–08; supplied runtime, custody and staging facilities do not in themselves imply a named peer artefact. No dedicated infrastructure service, persistent settings, startup, readiness service or shutdown interface is required. No discovery, search, reporting or derived information contribution applies beyond package declarations. Compatible upgrades preserve supported calls and protected formats; unsupported or unsafe profiles require controlled migration.

No unresolved conceptual scope or named artefact relationship remains within this specification. Exact reviewed interoperable formats, dependency versions, provider implementations and supported limits meeting the stated floor belong to implementation and acceptance. Unsupported mandatory protection blocks the affected operation.

## 6. Presentation, help and internationalisation

Not Applicable — presentation and navigation: no user interface or rendering. Native user help: no user-facing operation; developer guidance belongs in the public contract. Translated interface messages: consumers own presentation and translation of the stable message references in §3. No artificial UI or resource directories.

## 7. Acceptance criteria

| Gate | Observable outcome |
|---|---|
| G2 | All §3 operations, binding construction, typed values, result variants, provider/staging ports, source-owned catalogue and initial applicable lattice-based profiles are implemented; canonical definitions, security limits, threat assessment and self-contained public contract agree. |
| G3 | Validate the exported catalogue against the designated Error Normalisation schema and compatible public contract. Resolve every code without reconstructed mappings, duplicate/unknown definitions or invalid tokens. Exercise every applicable package and supplied-port success/failure condition, canonical occurrence outcomes, secondary/uncertain effects, retry advice, default and authorised disclosure, and safe fallback; no raw provider exception or exploitable error oracle. |
| G3 | Independently consume every public operation from the contract alone. Establish known-answer and independent interoperability evidence for each supported profile, encoding and provider mode, including applicable ML-KEM/ML-DSA and hybrid profiles. Verify profile discovery and eligibility, structural validation, signature result distinctions, context/key substitution, tampering, malformed data and downgrade refusal. |
| G3 | For symmetric, recipient and permitted direct-key protection, encrypt bytes and streams through the high-level operation and decrypt in a new invocation/process using only the persisted complete envelope, independently authorised recovery access and expected context. Verify every required recipient path, fresh-key generation, matching key roles/versions, independent constituent generate/encapsulate/decapsulate/wrap/unwrap/release operations, missing or altered recovery material, incompatible custody, and refusal of unauthorised, weaker or incomplete recovery paths. No original temporary handle, consumer cryptographic orchestration or raw key exposure is permitted. |
| G3 | Establish nonce and key-use safety across concurrency, retry, cancellation and restart; verify temporary-handle isolation, expiry and release, non-exportability where required, and absence of secret disclosure or exploitable failure oracles within the assessed threat model. Establish side-channel, entropy, dependency-integrity and abuse-resistance evidence under the Security Standard. Verify complete stream authentication and rejection of missing, duplicated, reordered, extra or corrupt frames; no publication on failure. |
| G3 | Exercise provider outage, incompatible capabilities, uncertain effects, timeouts, cancellation, late results, staging and cleanup failure and safe restart at each protection stage. Verify the original survives failed migration; successfully decrypt replacements independently using the authorised destination recovery paths. Verify authorised rewrapping/re-encryption, context and recipient changes, rotation, historical verification, revocation, compromise recovery and compatible upgrades with conforming providers. |
| G3 | Meet the §2 local workload, latency, throughput and memory targets and documented additional-mode limits; measure on recorded runtime/provider revisions, including concurrent work, over-limit rejection, bounded buffering and resource release. |
| G4 | Logging consumes the public contract directly for diagnostic protection and archive authenticity. Verify persistence and subsequent authorised recovery after process restart, archive verification, actual configured protection, rotation, migration, historical readability, failure isolation and safe refusal of unavailable mandatory protection, without copied cryptography or recursive dependencies. |

No test-only provider establishes operational custody assurance. Apply the governing production-representative and production-specific security acceptance requirements.
