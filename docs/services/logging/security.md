# Logging — Security and permissions

**Summary:** Defines trusted context, permissions, disclosure, preservation, protection and independent evidence requirements.

Apply the [Security](../../standards/security-standard.md), [Privacy](../../standards/privacy-standard.md) and [Identity and Access](../../standards/identity-and-access-standard.md) standards.

### Roles and permissions

Logging declares the following source-owned action permissions to Authorisation's permission catalogue and enforces the decisions it receives. Identity owns principal registration and standing; Authentication verifies caller and producer identity; Authorisation owns permission policy, roles, grants and access decisions. Logging does not implement authentication, role management, permission evaluation or independent access decisions. Installation alone grants no permission.

| Permission | Purpose / action | Resource and scope | Authority / constraints |
|---|---|---|---|
| `logging.submit` | Submit and read own receipt | Verified registered source and permitted scope | Trusted producer; no general read |
| `logging.read` | Query/read diagnostics and permitted summaries | Authorised scope, source, record and field | Read only; independent decisions for protected projections |
| `logging.health.read` | Read diagnostic health | Permitted operational scope | No implied record read |
| `logging.delivery.read` | Read destinations and attempts | Permitted destination, source and record scope | No delivery mutation |
| `logging.policy.read` | Read effective policy | Permitted settings scope and fields | No secrets or policy change |
| `logging.policy.change` | Request approved policy change | Permitted settings and expected revision | Current approval/assurance and approved policy owner |
| `logging.delivery.retry` | Retry delivery | Permitted record and destination | Eligible known effect, no blind retry |
| `logging.delivery.reconcile` | Reconcile delivery | Permitted record and destination | Qualified evidence, current authority |
| `logging.export` | Request and retrieve export | Permitted scope, purpose, fields and export | Independent disclosure, preservation and Audit gate |
| `logging.import` | Import archive | Permitted destination scope and archive | Verified authority, integrity and required approval/evidence |
| `logging.import.read` | Read import status | Permitted import and result | No general diagnostic access |
| `logging.retention.run` | Run retention or temporary archive cleanup | Approved scoped batch | Current preservation decision and qualified time |
| `logging.restrict` | Restrict record | Permitted record and scope | Current policy, required approval and preservation |
| `logging.erase` | Erase record | Permitted record and scope | Current preservation, required approval and evidence |
| `logging.provider.rights` | Request provider rights action | Permitted record/destination | Qualified provider evidence and current authority |
| `logging.operations.read` | Read operation status/history | Underlying authorised operation/result | No broader grant from status |
| `logging.presentation.read` | Access Logging workspace | Permitted workspace context | No diagnostic access without operation grants |
| `logging.events.relay` | Claim, acknowledge and reconcile events | Registered relay and permitted scope | Current disclosure and qualified custody evidence |
| `logging.recovery.run` | Run diagnostic recovery | Registered execution identity and approved scope | Least privilege, original authority revalidated |
| `logging.protection.rotate` | Run protection migration | Approved key/profile references, revision and scope | No arbitrary key operations; key custody and approvals remain external |

The two task-specific permissions do not grant general diagnostic access, arbitrary key operations or bypass underlying requirements. Source discovery requires the underlying operation grant, not a new permission.

| Role profile | Permissions needed |
|---|---|
| Contributing artefact | logging.submit for its registered source, permitted scope and own submission receipts |
| Diagnostic consumer (human or service) | logging.read; logging.health.read and logging.delivery.read only as needed |
| Workspace user | logging.presentation.read plus the permissions for each visible operation |
| Delivery operator (human or service) | logging.delivery.read, logging.delivery.retry and/or logging.delivery.reconcile as assigned |
| Policy operator | logging.policy.read and logging.policy.change |
| Data management operator (human or service) | Individual grants for logging.export, logging.import, logging.import.read, logging.retention.run, logging.restrict, logging.erase and logging.provider.rights |
| Operation-status consumer | logging.operations.read plus authority to view the underlying operation or its permitted result |
| Lifecycle relay service | logging.events.relay for permitted lifecycle events |
| Scheduled execution service | Applicable task-specific grants in [Public interfaces](public-interfaces.md#scheduled-operations), limited to its registered scope and work |

These profiles guide IAM role composition; they are not Logging-owned roles or automatic bundles. A service principal needs no human session or GUI permission. Scheduled and background operations use least-privilege execution identities or qualified delegated authority, never an implicit administrator identity. Bind delegation to the original principal, permitted purpose, scope and validity period; execution identities must not widen delegated authority. Event relay and other public headless tasks require the corresponding scoped action grant.

At each diagnostic submission, query, command and protected page, request Authorisation for the trusted actor, action, resource and context. Proceed only on explicit permission. Check the requested scope before lookup; resolve resource metadata within that scope and obtain the resource decision before disclosure or change. Revalidate current authority and delegation before protected effects, including retries and recovery after restart. IAM decisions and policy resolutions may use bounded, scope- and revision-aware caches only under the owning provider's freshness and revocation guarantees; missing, stale or uncertain authority fails closed. Resolve receipt and operation status, export retrieval and source discovery against their underlying scope. Protected writes need applicable assurance and independent approval; no read grant implies mutation or export.

Apply [ADR-0017](../../decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md): explicit descendant read grants only; no upward or sibling access by implication. Independent roles in other tenants require separate decisions. Preserve installation, infrastructure, tenant and group isolation. Infrastructure logs require explicit operator authority.

### Data protection

- Never log credentials, secrets, session tokens, private keys or payment instruments. Exclude raw requests, responses, documents, free text, private policy data and personal identifiers by default.
- Allow linkable opaque identifiers only where necessary, lawful and expressly governed; treat them as personal data where applicable. Do not include personal details, secrets or query text containing them in event or diagnostic payloads. Numeric and boolean attributes must not encode forbidden data.
- Validate source-prepared diagnostics against Logging's schema and allowlists. Apply contract-defined sanitisation, safe encoding, anti-forgery controls, payload and rate limits. Reject unsafe input; treat failed redaction as a restricted incident.
- Retain the diagnostic submission policy references, revisions and provenance. Apply subsequent authoritative policy changes and current preservation decisions, including legal holds, data-region constraints and backup expiry. Block disposal if preservation authority is unknown. Distinguish local deletion or restriction from confirmed provider action.
- Apply [Security Standard §8](../../standards/security-standard.md#8-secrets-and-cryptography) and the cryptographic agility principles in [ADR-0020](../../decisions/ADR-0020-cryptographic-agility-and-long-term-security.md). Use the public contract of [Cryptographic](../../libraries/cryptographic/stateless-library-record.md) (`@nuxt-layers/cryptographic`) for application-level encryption, integrity, signatures and key-envelope operations. Protect confidential diagnostics, staging, exports, backups and remote transport in transit and at rest according to classification. Use reviewed authenticated encryption (AES-256-GCM initial profile), safe nonce management, envelope encryption and scoped keys. Adopt standardised lattice-based post-quantum protection from initial release: ML-KEM (FIPS 203) for applicable key establishment or recipient key encapsulation and ML-DSA (FIPS 204) for archive authenticity and applicable long-lived signatures; use reviewed hybrid profiles where appropriate. Do not invent protocols, silently downgrade or claim post-quantum protection for unsupported transports. Block operations requiring unavailable mandatory protection. Perform cryptographic processing outside routine business request paths.
- Logging owns protection purpose, key references and data lifecycle; trusted key providers own key custody and cryptographic key operations within their declared boundary. Version algorithms, envelopes and key identifiers. Support controlled rotation, rewrapping or re-encryption, historical verification, revocation and compromise recovery without exposing key material. Preserve authorised historical readability and legal holds; retire keys only when permitted and recovery dependencies are resolved. Do not retain data or keys beyond lawful requirements.
- Settings must not weaken mandatory security or legal rules ([ADR-0018](../../decisions/ADR-0018-policy-governance-and-commercial-entitlements.md)).

## Accountable evidence and operational protection

Apply Security Standard §9 and the applicable ASVS baseline, including relevant Level 3 controls for privileged administration, protected data and cryptographic operations. Logging supplies independently attributable, minimised evidence for its own policy changes, privileged access and commands, export/import, restriction, erasure, retention, protection changes and integrity/security incidents according to approved capture policy. Record actual actor or supported unknown status, source, operation, scope, applicable assurance and policy revision, time evidence, qualified outcome and safe opaque correlation. Mandatory Audit receipt or approved durable pending/hold is independent of diagnostic submission; refuse protected effects or release when required evidence cannot be established. Do not create Audit-of-Audit or recursive Logging processing. Observability receives only approved redacted operational signals; independent Logging health remains available when it fails.

Implement threat modelling, dependency and supply-chain controls, storage register, secure development and applicable verification under the governing standards. Scope provider credentials and protect server-only bindings; never expose protected help, records, settings, counts, metadata or evidence through public client output. The host and Infrastructure own infrastructure backup and restoration; Logging validates restored state against current retention, preservation, access, protection and data integrity before enabling affected operations.
