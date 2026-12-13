# Privacy Standard

> **Summary:** Design data protection into the software. Collect only necessary information, classify storage and tracking, and obtain consent before processing that requires it. Support access, export, correction, deletion and retention without manual searching.

**Status:** Normative

## 1. Principle

Privacy and data protection are part of the architecture rules. Compliance MUST NOT depend only on a cookie banner or privacy-policy page.

## 2. Scope

The architecture governs cookies, browser storage and similar technologies, telemetry, analytics and third-party integrations. It covers personal data collection and purpose, applicable consent and preferences, retention, access, export and deletion. Record people's privacy choices.

## 3. Data minimisation

Capabilities MUST collect and retain only data justified by their documented purposes. Optional telemetry SHOULD be absent by default in the initial platform unless a defined need justifies it.

## 4. Classifying storage and tracking

Client storage and access mechanisms MUST be inventoried and classified by purpose and necessity. Mechanisms requiring consent MUST NOT be activated before valid consent.

Technically necessary mechanisms MUST still be documented transparently.

## 5. Storage register

Every software artefact or host application creating or causing persistent storage MUST maintain root `STORAGE-REGISTER.md` in its owning repository. Include server stores, cookies, browser storage, caches and third-party storage.

For each mechanism record:

- Name, owner, purpose, exact data/fields, personal-data classification and technology.
- Scope, isolation, retention/expiry, deletion, access and security controls.
- Technical necessity for core operation, justification, behaviour when unavailable and consent-relevant purpose and necessity.
- For cookies: domain, path, first-/third-party status and applicable `Secure`, `HttpOnly` and `SameSite` attributes.

Technical necessity does not establish a legal consent exemption. Distinguish implemented storage from proposals and mark unknown properties unverified.

The artefact or host owns the factual inventory and keeps it in step with implementation. An independently consumable artefact's standalone `CONTRACT.md` includes the storage information and host obligations needed for correct integration without requiring the consumer to read the register. The consuming application determines jurisdiction-specific notices, exemptions, consent and withdrawal. The register does not itself establish legal compliance; storage that requires consent MUST remain inactive until valid consent has been obtained.

A genuinely stateless library that neither creates nor causes persistent storage does not need a register; its contract states that it persists no data.

## 6. Jurisdiction

Reusable capability contracts SHOULD avoid hard-coding the rules of one jurisdiction. Applications MAY provide policies or adapters for the jurisdictions they need to support.

The first applications are designed for UK data-protection and electronic-communications law, keeping room for other jurisdictions. UK law governs their data wherever it is stored; it may be hosted or stored outside the UK under [ADR-0014](../decisions/ADR-0014-hosting-and-storage-providers.md).

## 7. User rights and lifecycle

The architecture SHOULD support access and export, correction, erasure, retention rules and account closure, without anyone having to search for a person's data by hand.

## 8. Security relationship

Privacy and security overlap, but they are not the same. Authorisation controls who can access data. Privacy also asks whether the data should be collected, processed, retained, disclosed or transferred at all.

## 9. Governance evidence and policy documents (ADR-0017/ADR-0018)

Data about directors, shareholders, controllers, administrators, disputed owner claims or recovery approvals is personal data where it relates to identifiable individuals. Every affected owner SHALL purpose-limit, minimise, protect, retain and disclose that evidence according to verified lawful grounds and applicable holds. A claimant's company role alone is not a grant to disclose another subject's identity or company resources; independent recovery and portable export MUST respect affected individuals' rights and applicable third-party restrictions.

Legal/privacy **obligations**, applicable **operational controls**, consent and preference decisions, and published **privacy/cookie notices** are distinct. The designated publication and editing owners may manage authorised notice versions; publication is not evidence that tracking consent was obtained or that a lawful retention/disposal decision was enforced. The designated privacy authority supplies specialist consent, retention and data-subject constraints through published contracts; each data-owning artefact enforces the applicable constraints. Jurisdictional/legal uncertainty must be surfaced for review rather than falsely marked compliant. See [ADR-0018](../decisions/ADR-0018-policy-governance-and-commercial-entitlements.md) and [ADR-0017](../decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md).
