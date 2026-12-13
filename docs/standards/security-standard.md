# Security Standard

> **Summary:** Defines the minimum application security requirements (OWASP ASVS 5.0 Level 2, with applicable Level 3 controls for critical operations), security responsibilities and controls for artefacts and data stores. Apply ADR-0006 for data-store security.

**Status:** Normative

## 1. Assurance baseline

Security is part of the architecture and an ongoing engineering responsibility.

The platform SHALL use **OWASP ASVS 5.0 Level 2** as its minimum application-security target. Verification records MUST state the exact ASVS release and SHOULD use version-qualified requirement identifiers.

Security-sensitive capabilities and operations SHALL also apply relevant ASVS Level 3 requirements where they are technically and operationally appropriate. This includes authentication, authorisation, privileged administration, session management, tenant and resource isolation, secrets and key management, and highly sensitive data handling.

A consuming application MAY impose stronger requirements but MUST NOT silently weaken this baseline.

## 2. Security programme

The platform uses one coordinated security-control programme rather than treating each standard as a separate compliance project:

- NIST Cybersecurity Framework 2.0 provides the overarching Govern, Identify, Protect, Detect, Respond and Recover structure;
- NIST SP 800-218 Secure Software Development Framework informs secure-development practice;
- OWASP ASVS 5.0 provides the application-security verification baseline;
- NIST SP 800-63-4 provides digital-identity assurance guidance;
- NIST SP 800-53, ABAC and Zero Trust guidance MAY be used as design and control references;
- ISO/IEC 27001:2022, Cyber Essentials, NHS DSPT/DTAC and HITRUST MAY be mapped as assurance or future compliance frameworks when applicable.

Reference to a framework MUST NOT be represented as certification, formal compliance or regulatory applicability unless that status has actually been established.

## 3. Principles

- secure by default;
- least privilege;
- deny by default for protected resources;
- server-side authorisation;
- defence in depth;
- explicit trust boundaries;
- minimal attack surface;
- strong tenant and resource isolation;
- dependency and supply-chain hygiene;
- secrets never committed to repositories;
- auditable sensitive operations;
- safe failure without disclosure of sensitive internals;
- explicit risk treatment for deferred controls.

## 4. Digital identity

Systems with authenticated users SHOULD be designed toward NIST SP 800-63-4 AAL2 when the application's risk and identity model make that assurance level appropriate. If an application claims AAL2, it MUST meet all applicable AAL2 requirements rather than selecting only convenient controls.

Phishing-resistant authentication MUST be available for elevated-risk accounts and SHALL be required for privileged platform-administration access unless a documented risk treatment establishes an equivalent or stronger control.

The platform does not claim AAL3 merely because individual AAL3-style controls are adopted.

## 5. Web and session controls

Applications MUST implement applicable ASVS baseline controls. Support applicable secure cookies, CSRF protection, input validation, context-appropriate output encoding, CSP and security headers. Apply abuse controls and current password protection where passwords are supported. Enforce expiry, rotation and server-side revocation. Require reauthentication or step-up for sensitive operations. Prevent account enumeration and credential abuse.

Client-side access controls are user-experience mechanisms only and MUST NOT constitute the authoritative security boundary.

Hosts MUST enforce public, authenticated and privileged workspace policies before disclosing protected content, including initial server rendering and client navigation. Redirect unauthenticated users to the public or designated sign-in entry. Give authenticated but unauthorised principals a safe denial or permitted destination.

Resolve the current trusted session and access decision. Do not trust remembered URLs, browser state or client-provided roles. Enforce expiry, revocation, sign-out and restart semantics on navigation and server operations. Never disclose cached protected content to an unauthorised principal. Verify APIs and resources independently. Isolated synthetic presentation fixtures cannot prove security acceptance.

## 6. Authorisation and isolation

Every protected operation MUST receive authoritative server-side authorisation. Account standing, authentication assurance, tenant and group isolation, delegated scope, revocation and prevention of unauthorised privilege escalation are intrinsic security controls. They cannot be waived by policy or procedure. Apply ADR-0018 for the separate procedural responsibility; risk classification alone does not mandate human approval or delay.

Multi-user and multi-tenant resources MUST clearly define ownership, tenancy and access rules. A tenant or resource identifier supplied by the client MUST NOT, by itself, grant access.

Database row-level security SHOULD be used where appropriate as an additional containment boundary, particularly for tenant or owner-isolated relational data, but MUST NOT replace application authorisation policy.

Isolation controls MUST have negative tests demonstrating that one principal or tenant cannot access another's protected resources.

## 7. Trust boundaries and threat modelling

Threat modelling MUST consider applicable boundaries: browsers and untrusted input, Nuxt/Nitro, persistence, identity providers and third parties. Include CI/CD, source control, package supply chain, deployment, administrators and tenants.

Security-critical capabilities MUST maintain a threat model proportionate to their risk.

## 8. Secrets and cryptography

Secrets MUST be supplied through appropriate deployment or runtime secret management and MUST NOT be exposed through public client runtime configuration.

Cryptographic design MUST use contemporary, reviewed mechanisms and provider and platform primitives where suitable. Custom cryptographic algorithms or protocols MUST NOT be introduced.

Key ownership, rotation, revocation and recovery requirements MUST be explicit where application-managed cryptographic keys exist.

Apply the cryptographic resilience policy in [ADR-0020](../decisions/ADR-0020-cryptographic-agility-and-long-term-security.md). Use the designated reusable application-level protection contract under that decision; infrastructure protocol protection remains provider-owned.

- Owners MUST inventory cryptographic uses, key ownership, data lifetimes, protocol/dependency versions, provider constraints and migration deadlines. Version algorithm identifiers and key envelopes; document controlled rotation, revocation, re-encryption, historical verification and compromise recovery.
- Prefer maintained platform/provider primitives and standardised protocols. Adopt ML-KEM (FIPS 203) and ML-DSA (FIPS 204) for applicable new application-level long-lived confidentiality and signatures from initial release. Assess SLH-DSA (FIPS 205) and reviewed hybrid profiles according to risk and interoperability; existing systems require risk-prioritised migration. Use reviewed authenticated encryption, safe nonce management, appropriate hash/KDF profiles and OS-backed CSPRNG. No custom algorithms or handshakes, silent downgrade or indefinite legacy exceptions.
- Assess actual negotiated protocols across trust boundaries (TLS, SSH, databases, object storage, execution services, federation, credentials, signed artefacts, integrations and backups). Native crypto API availability does not prove network protocol support. Record unsupported/unknown outcomes, explicit risk acceptance and migration dates.
- Threshold key recovery MAY use independently held shares, authenticated share transport, controlled reconstruction and verified loss/compromise recovery. Secret sharing does not make underlying computational encryption information-theoretically secure. P versus NP remains unresolved; no P=NP-proof claim or one-time-pad platform cipher. CSPRNG output is not proof of true independent randomness; XOR alone does not authenticate.
- Assess side channels, timing, entropy, memory exposure and custody. Neither JS/JIT, WASM nor hardware-backed custody guarantees constant-time execution. Review exact dependency versions, licences, provenance, audits and interoperability; hardware purchase is not a local prerequisite.
- Verify known-answer tests, interoperability, negotiation and downgrade refusal, key rotation/recovery, compromise drills, resource budgets, dependency integrity, automated abuse and negative isolation. Mandatory local security failure blocks release; local success never waives production-specific verification. Infrastructure supplies facilities and evidence of their capabilities and limitations; owners retain cryptographic purpose, access and lifecycle authority.

## 9. Logging and audit

Security-relevant events MUST be auditable at a level proportionate to risk without logging credentials, session secrets, unnecessary personal data or other prohibited sensitive values.

Authentication events, authorisation-policy changes, privileged actions and security-control changes SHOULD produce structured audit records. For operational compositions, declare and verify required coverage: successful and failed authentication; session establishment and termination (including detected expiry/revocation); significant access denials; and risk-selected privileged actions, protected access and state changes.

Record the observed outcome, source, actor (or explicitly identified unknown or anonymous status), safe session/resource references, time and applicable assurance. Never invent events or identities retrospectively. The originating artefact's evidence capture guarantee and risk policy determine whether absent required accountable evidence causes refusal, a hold or an approved durable pending/reconciliation path.

The source artefact owns versioned diagnostic and accountable event definitions, facts, emission and applicable outbox. The evidence owner preserves durable, attributable and integrity-protected accountable records, including applicable authority decisions, policy revisions, procedural outcomes and actual operation results. An approval or diagnostic receipt does not prove execution. The host owns only its own lifecycle, request and application-specific events, provider bindings and scope/policy decisions.

Connect producers to the designated diagnostic and accountable evidence owners through public contracts with trusted producer context. Approved system/background producers need not have a signed-in human. Never infer tenancy or identity from untrusted data or manufacture human assurance. Use authorised installation/system scope or explicitly identified unknown actor status where supported.

Use bounded, minimised opaque correlation and causation references. Do not share private stores, credentials, bearer tokens or unrestricted session identifiers. Authorise each query independently.

Keep diagnostic delivery, accountable evidence custody, metrics/traces and safe error projection distinct under the [Information architecture](../architecture/information.md#ownership-and-common-models) and [Persistence](../architecture/persistence.md#error-normalisation-logging-audit-and-reporting). Diagnostic intake or transport acknowledgement proves neither evidence custody nor domain success. Routine diagnostic failure does not reverse committed business operations or recursively emit diagnostics. Preserve mandatory evidence guarantees.

Acceptance verifies actual source operations and failure paths, not just synthetic diagnostic or evidence intake, with authorised historical queries and applicable correlation, time provenance, persistence/restart and isolation. Declare coverage limits, missing producer integrations and retention; absence of records is not proof that no event occurred. Avoid indiscriminate user tracking; security and privacy obligations govern selection, retention and disclosure.

## 10. Secure development and supply chain

Repositories and delivery pipelines SHOULD implement proportionate controls:

- Protected branches and pull requests; dependency scanning, updates and vulnerability scanning.
- Secret scanning, static analysis and SBOM generation where useful.
- Security-header and configuration tests, appropriate dynamic web scanning, and automated authorisation and isolation tests.

Security verification MUST be part of normal development rather than a pre-release-only activity.

## 11. Control register and evidence

The ecosystem SHOULD maintain a unified security control register mapping implemented controls to applicable ASVS, NIST and other assurance-framework requirements. Each control SHOULD identify status, implementation and evidence, responsible capability, verification mechanism, known gaps and risk treatment.

## 12. Cost constraints and deferred controls

Cost may affect how or when a security control is implemented, but it MUST NOT silently weaken a required security standard.

A required control that cannot yet be implemented MUST be recorded as a known gap with its rationale, affected assets, data and capabilities, risk, compensating controls where available and intended treatment or acceptance decision.

Paid certification, commercial security products and external assurance are not baseline requirements unless required by risk, contract or law.

## 13. Conditional higher-assurance contexts

ISO/IEC 27001, Cyber Essentials, NHS DSPT/DTAC and HITRUST certification or controls, and other health-sector controls, are mandatory only where required by risk, classification, contract or law. The same condition applies to independent penetration testing, specialist SIEM and external KMS services.

This does not apply to hosting and storage providers, whose independent assurance is required before use ([ADR-0014](../decisions/ADR-0014-hosting-and-storage-providers.md)).

The architecture SHOULD avoid preventable design choices that would make later adoption of such controls disproportionately difficult.

Applications processing special-category, health, regulated or otherwise high-impact data MUST perform a separate applicability and risk assessment before such processing is introduced.

## 14. Incident response and recovery

Applications handling material user data SHOULD maintain proportionate incident-response and recovery procedures aligned with current NIST guidance.

Recovery requirements, backup strategy and restore testing MUST be explicit for persistent data whose loss would materially affect users or platform operation.

## 15. Verification

Security claims MUST be backed by evidence appropriate to the claim. Automated tests SHOULD be used wherever feasible and manual review MUST supplement automation where tooling cannot establish the required property.

Certification, penetration testing and external assurance MAY provide additional evidence but do not replace secure architecture and continuous verification.

## 16. Data stores

This section applies to every artefact and host application that owns or uses server-side data stores, including technical and installation-scoped state. Apply the relevant requirements to each store under the actual owner's public contract and responsibilities. Apply the [Privacy Standard](privacy-standard.md) to server and client storage.

### 16.1 Inventory

Each owner MUST document every server-side store it uses in its public contract where applicable, or its owning host specification:

| Field | Meaning |
|---|---|
| Type | Relational, graph, document, search, object, cache, time-series or other |
| Port | The provider function and the client type the host supplies |
| Holds | The data it holds, and whether it is the system of record or a derived copy |
| Classification | Whether it holds personal data (including linkable identifiers and derived copies), secrets or credentials; apply the purpose-specific ownership restrictions in ADR-0006 §6 |
| Isolation | How tenant and group isolation is enforced (§16.3) |
| Erasure | How erasure and anonymisation reach it (§16.6) |
| Rebuild | For a derived copy, how it is rebuilt from the system of record |

### 16.2 Connections and credentials

1. The host supplies scoped connections to consuming artefacts. A consuming artefact MUST NOT create its own connection from environment variables or embed credentials. Host-owned stores follow the same secret management and isolation rules.
2. Each owner SHOULD receive credentials limited to its own schema, keyspace, index, bucket or prefix. Runtime credentials MUST NOT permit access to another owner's private data. An explicitly approved published read interface MAY be accessed using a separately scoped server-side binding under ADR-0022 and [Persistence](../architecture/persistence.md#published-database-read-interfaces); no private-table or write entitlement is permitted.
3. Connections MUST use TLS outside a single trusted host, with certificate verification enabled.
4. Credentials MUST be rotatable without a software release.
5. Administrative credentials (migrations, index creation) SHOULD be separate from runtime credentials and unavailable to request handling.

### 16.3 Authorisation and isolation

1. Browsers must not access server-side data stores directly. Pre-signed object URLs are the only exception: they MUST be issued after server-side authorisation, scoped to one object and one operation, and expire within 15 minutes.
2. Every tenant-owned record, document, node, index entry and object key MUST carry its tenant identifier and owning group identifier. Genuinely installation-scoped records carry their actual installation ownership and access scope under the Installation Architecture, not invented tenant or group IDs.
3. Every tenant-scoped query MUST be filtered by the effective tenant scope resolved and authorised on the server for the request. Explicitly permitted cross-tenant operations under §17 enforce each approved target scope; never interpret hierarchy, operator standing or a client-supplied tenant identifier as permission. Installation-scoped queries MUST enforce their explicit installation access scope. Apply filters in owner data-access code; callers cannot bypass them.
4. If a store cannot evaluate platform policy, narrow the query to visible scopes obtained from the designated access-decision authority. The query MUST enforce those scopes. Each result MUST be checked for `high` or `critical` permissions.
5. On PostgreSQL, tables with tenant- or group-isolated rows SHOULD use row-level security:
   - policies read the tenant and scopes from transaction-local settings set with `SET LOCAL` (or `set_config(..., true)`), never session-level settings that a pooled connection could carry to another request;
   - runtime roles MUST NOT own the tables and MUST NOT have `BYPASSRLS`;
   - row-level security is containment only and never replaces application authorisation.
6. Graph traversals MUST be bounded in depth and MUST NOT cross a tenant boundary. A relationship between nodes of different tenants is refused on write.
7. Derived search and vector retrieval MUST resolve trusted caller, purpose, audience, assurance and current authorised installation/tenant/group, item and field scope before candidate selection. Constrain retrieval, ranking, counts, facets, suggestions, highlights and pagination to that scope, never by post-filtering an unrestricted top-N. Source eligibility, suppression and revocation must be enforced independently of asynchronous index updates; unknown protected authority fails closed. Exclude affected protected sources or fields if current disclosure constraints cannot be enforced. Verify against the threat model that shared statistics, approximate candidate selection, scores, timing, small counts, cursors and caches cannot expose protected facts. Measure approximate recall separately from security: approximate matching may miss relevant authorised results but must not search an unrestricted set and rely on post-filtering. Where a shared engine cannot enforce the boundary, use isolated indexes or an exact authorised subset. Qualify material retrieval limits. Bind cursors to scope, query, generation, language and effective policy as applicable. Apply §16.3.8 to authorisation caches, preserve current revocation and recheck current access before disclosure and at source detail/action retrieval.
8. Caches MUST key entries by tenant and by every input that affects the result, including the caller's scopes where results differ by caller. Authorisation decisions MUST NOT be cached beyond the consistency bound the access-decision contract allows.
9. Isolation tests MUST show, for each store, that no caller can read or infer another tenant's data outside its explicitly authorised scope, including through derived stores and caches.

### 16.4 Encryption and secrets

1. Stores SHOULD be encrypted at rest by the provider or the host.
2. Secrets and credentials MUST be stored only by their responsible owner, hashed or encrypted as its threat model requires, and never copied to derived stores.
3. Application-managed keys follow §8: owner, rotation, revocation and recovery stated.

### 16.5 Integrity and events

1. Writes that other artefacts must learn about MUST record their event in a transactional outbox atomically with the authoritative write. Select a store that supports this guarantee. Any alternative to the transactional outbox requirement needs a separately accepted architectural decision that preserves the same guarantee. A transport acknowledgement is not proof of commitment.
2. Derived copies MUST be idempotent under redelivery and tolerate out-of-order events, using a source-defined revision or other ordering mechanism with documented comparison semantics. A timestamp alone is insufficient unless the source guarantees the required ordering.
3. Event and diagnostic records carry opaque identifiers, bounded correlation references and the minimum approved non-personal structured facts needed for the documented contract (such as event type, revision, time, category and outcome). Never include personal details, secrets or query text containing them in these records. Treat linkable opaque identifiers as personal data wherever applicable; minimise, protect and retain them accordingly. Apply the stricter IAM lifecycle-event payload rule in ADR-0005 §2.10. Preserve the separate accountable evidence and diagnostic responsibilities in §9.

### 16.6 Privacy lifecycle

1. Erasure and anonymisation MUST reach every applicable store, including derived copies, caches and search indexes, within the owner's documented period, subject to lawful retention and holds. Backups age out on a documented schedule. Restore procedures must prevent erased or revoked information from becoming available again contrary to current obligations.
2. Apply unlinking under [ADR-0005](../decisions/ADR-0005-iam-suite.md) and the purpose-specific exceptions and erasure duties in ADR-0006 §6. Verify whether retained information remains identifiable through other facts or links; do not claim anonymisation solely because the Profile link was removed.
3. Retention periods MUST be documented per store and enforced by its responsible owner.
4. A tenant's data region MUST be honoured by every store holding that tenant's data, including derived copies and backups. A capability that cannot honour a region refuses to store that tenant's data rather than storing it elsewhere. Providers outside the UK follow [ADR-0014](../decisions/ADR-0014-hosting-and-storage-providers.md).

### 16.7 Verification

Each owner's threat model and control register MUST reference this standard and record, per store, the evidence for §16.2 to §16.6. Use isolated conforming instances for verification under ADR-0002 and ADR-0012 DEP-05; fixtures alone cannot establish real-provider acceptance.

## 17. Tenant governance, delegated administration and recovery (ADR-0017/ADR-0018)

Tenant parentage, application/platform administration, an organisational role, creation, payment and subscription rights MUST NOT silently confer access to another tenant's resources. Every authorised cross-tenant administrative action requires explicit scope, risk-appropriate assurance, expiry/revocation and attributable records. Routine platform operator access must not act as permanent unrestricted 'god-user' customer access; privileged bootstrap and break-glass procedures remain separate and protected.

Every active tenant requires at least one verified, active human digital governance owner. Refuse ordinary last-owner removal. Exceptional loss triggers restricted recovery, not an arbitrary new owner. Contested recovery requires independently evidenced legitimate authority, anti-fraud assessment, appropriate step-up, notifications and accountable evidence under ADR-0017. Procedural approvals and review follow ADR-0018.

Preserve actor and policy-version provenance. Apply ADR-0018 to authorised policy amendments, binding procedural conditions and in-flight changes; a policy change cannot confer authority or retrospectively validate an unfulfilled procedure. Domain-owned portable exports remain subject to privacy, security, legal holds and scope. Apply [ADR-0017](../decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md).

Security policy decisions MUST preserve non-configurable floors, source and effective versions, permitted changes, conflict/unknown states and owning enforcement. Pricing/Subscription entitlements and technical resource provision are distinct from Authorisation decisions and must not bypass access checks. Unknown payment/provisioning/required quota-policy outcomes MUST NOT be represented as successful or safe. See [ADR-0018](../decisions/ADR-0018-policy-governance-and-commercial-entitlements.md).

## 18. Installation security domains

Apply SEC-01–20 in [Installation Architecture](../architecture/installation-architecture.md). Infrastructure identity is independent of application IAM; installation administration is persistent and invitation-only after secure first-start provisioning; application users use policy-driven self-service. No implicit cross-domain privileges, unrestricted cross-tenant access or permanent bootstrap bypass. Installation exclusivity, scoped workload identities and independent recovery are mandatory.

## 19. Storage security, regulatory and continuity guidance

The following references guide **data-owning capabilities and host Infrastructure**, not a non-existent central Persistence service. These are approved standards-selection recommendations, not evidence of implementation conformity, certification or legal applicability. Apply them proportionately to processing purpose, jurisdiction, threat model and provider. Accepted Nuxt Layers ADR-0002/0006/0012, the Capability Standard, OWASP ASVS 5 L2 (L3 for critical operations) and WCAG 2.2 AA remain governing platform floors; an external standard does not silently override a binding ADR.

| Authority / reference | Use within this architecture | Owner / applicability |
|---|---|---|
| [ISO/IEC 27001:2022](../../RESOURCES.md#isoiec-270012022) and [ISO/IEC 27002:2022](../../RESOURCES.md#isoiec-270022022) | Risk-based management and security controls: privileged access, encryption, change control, supplier assurance, incident response | Host/security governance; each source owner implements relevant controls; certification is a **separate** undertaking |
| [ISO/IEC 27040:2024](../../RESOURCES.md#isoiec-270402024) | Specialist storage-security design: media, encryption/key protection, access isolation and lifecycle | Source-owner storage ports and Infrastructure/provider environment |
| [ISO/IEC 27701:2025](../../RESOURCES.md#isoiec-277012025) | Privacy information management, controller/processor responsibilities, information lifecycle | Privacy and Legal Compliance coordinate applicable policy; each source owner implements scoped processing |
| [ISO 22301:2019](../../RESOURCES.md#iso-223012019) | Continuity planning, service recovery objectives, exercises and evidence | Host/Infrastructure operates resilient services; data owners establish acceptable loss/restore and reconciliation objectives |
| [ISO/IEC 27017:2026](../../RESOURCES.md#isoiec-270172026) | Cloud security control guidance for hosted databases and providers | Host/operator and infrastructure supplier; avoid treating certification as an automatic requirement |
| [ISO/IEC 9075:2023](../../RESOURCES.md#isoiec-90752023) (SQL family) | Relational database semantics/portability reference; assess actual PostgreSQL features and documented deviations | Each relational source owner; not a ban on PostgreSQL-specific capabilities or non-SQL stores |
| [UK NCSC Cloud Security Principles](../../RESOURCES.md#uk-ncsc-cloud-security-principles) | Provider assessment, protected data at rest, separation, service resilience and secure disposal | Infrastructure/host and supplier assurance |
| [ICO Guide to Data Security](../../RESOURCES.md#ico-guide-to-data-security) / UK GDPR Articles 5(1)(f), 25 and 32 | Integrity/confidentiality, protection by design, appropriate security and recoverability; complementary retention, lawful erasure and residency obligations apply according to assessed circumstances | Privacy/Legal Compliance establish applicable duties; owning capabilities and host fulfil their assigned measures. Guidance notes pending legal updates, so recheck current law before use |
| [NIST SP 800-53 Rev. 5](../../RESOURCES.md#nist-sp-800-53-rev-5) | Supplementary control catalogue: AC, AU, CP, SC, SI and privacy controls | Security and audit risk-assessment crosswalk, not universally mandatory US federal certification |
| [NIST SP 800-88 Rev. 2](../../RESOURCES.md#nist-sp-800-88-rev-2) | Sanitisation/disposal of physical, virtual and cloud storage media; establish provider-supported verification and backup lifecycle | Infrastructure/provider disposal with source-owner deletion/hold decisions |
| [OWASP ASVS 5.0.0](../../RESOURCES.md#owasp-asvs-500) | Application/server-side access, data protection, input validation and defensible verification criteria | Each source-owner implementation and host-facing service; mandatory project baseline L2 and relevant L3 |
| [W3C WCAG 2.2](../../RESOURCES.md#w3c-wcag-22) Level AA | Accessibility of optional Infrastructure operator screens, not a storage-engine protocol | Infrastructure presentation; preserve existing WAI accessibility, i18n and Theme Manager requirements |
| [PCI DSS 4.0.1](../../RESOURCES.md#pci-dss-401) | Specific controls for stored cardholder data and any system in the payment-card data environment | **Conditional** on actual cardholder-data scope and contractual applicability, with Payment Gateway/owning domain and Legal Compliance determining boundaries |

### Design and acceptance implications

1. **Minimum risk-based baseline:** source owners must document their owned store, tenant/group filtering, RBAC/row security as appropriate, TLS/encryption/key custody, migration/backward-compatibility controls, retention/erasure across copies, outbox consistency and provider-failure behaviour. Infrastructure documents provider trust, least-privilege credentials, backups, restore drills and data region.
2. **Evidence instead of assumed compliance:** each owner defines verifiable security and recovery acceptance, with provenance, applied versions, tested restore outcomes and scoped Audit/Logging/Observability evidence. No ISO certification, PCI attestation, GDPR compliance or successful production recovery is inferred from adopting a reference.
3. **Conditional regulatory rules:** Legal Compliance and Privacy determine applicable UK/EU and sector obligations, jurisdiction, effective date, legal holds and contractual supplier conditions; source owners apply them. No generic Persistence policy engine or global data-deletion operation is created.
4. **Operator presentation:** any datastore health/admin screen is an Infrastructure function accessible only to explicitly authorised Domain 1 operators for infrastructure management under INF-02; separately authorised Domain 2 readiness views confer no infrastructure privilege, meeting WCAG 2.2 AA; it cannot expose domain tables or privileged generic SQL.
5. **Version governance:** track the published edition and later amendments at each implementation review; new standards are assessed for relevance instead of automatically becoming new mandatory package dependencies.
