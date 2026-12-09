# Cryptographic — Stateless Library Record

## Purpose and ownership

`@nuxt-layers/cryptographic` supplies reusable, framework-independent application-level cryptographic protection under [ADR-0020](../../decisions/ADR-0020-cryptographic-agility-and-long-term-security.md) and the [Security Standard](../../standards/security-standard.md#8-secrets-and-cryptography).

Use maintained, reviewed implementations of standardised algorithms and protocols. Own cryptographic operation contracts, versioned profiles and envelopes, validation and safe failure semantics; no custom primitives or handshakes. No database, GUI, HTTP service, durable key custody or domain authority. Consumers retain protection purpose, classification, access and lifecycle; trusted providers retain key custody. Infrastructure retains network protocol and provider-level protection.

## Public boundary

| Operation | Input | Output |
|---|---|---|
| Authenticated encryption/decryption | Bounded data or stream, approved profile, scoped key reference, authenticated context | Versioned protected envelope or authenticated plaintext; safe refusal |
| Key encapsulation and envelope protection | Approved recipient/provider key references, profile and context | Qualified encapsulated or wrapped key material or protected key handle |
| Sign and verify | Bounded content or approved digest representation, key reference, profile and context | Signature or qualified verification result |
| Profile and envelope validation | Versioned profile, envelope and provider capabilities | Supported, unsupported, invalid or unavailable |
| Rotation and migration support | Authorised source and destination key references and existing protected envelope | Rewrapped or re-encrypted envelope with qualified result |

Use AES-256-GCM or another approved reviewed authenticated-encryption profile, OS-backed cryptographic randomness, safe nonce management and scoped envelope keys. Apply ML-KEM (FIPS 203) for applicable post-quantum key establishment and ML-DSA (FIPS 204) for applicable long-lived signatures from initial release. Use reviewed interoperable hybrid protocols where required. No silent downgrade. Preserve historical decoding and verification subject to current security and legal authority.

The caller supplies authorised scoped key-provider operations or handles and approved profile selection; the library does not decide who may decrypt or retain information. Exact exported types, provider contracts, interoperability profiles, limits, error codes and supported versions belong in root CONTRACT.md. Keep dependencies compatible with lightweight in-process deployment; no mandatory remote key service. Do not log sensitive material or depend on Logging or Audit.

## Acceptance

Prove reviewed primitive and protocol interoperability, authenticated-context isolation, nonce safety, rejection of tampering and downgrade, scoped key use, rotation and historical verification, provider failure and bounded resource use. Verify compatible upgrades without unsafe legacy behaviour. Logging consumes the public contract directly; no consumer-written cryptographic implementation.
