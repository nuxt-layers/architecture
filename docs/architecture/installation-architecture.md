# Installation architecture, security domains and operational governance

**Summary:** Each operational installation has independent infrastructure and security authority. Its three security domains separate infrastructure administration, application administration and use of application services.

Apply the Architecture, Security and Identity and Access Standards and accepted ADRs.

## 1. Installation model

An installation is an independently provisioned application and its supporting services. A tenant is an isolation boundary within an installation; it is not a separate installation or necessarily a group.

Each operational installation uses one exclusive physical or virtual environment, or an exclusive set of environments for capacity and resilience. No such environment may serve two independent operational installations. Appropriately isolated virtual hardware qualifies even on shared cloud-provider hardware. Separate containers on one VPS do not qualify.

Each installation controls its own runtime, deployment, services, databases, messaging, durable execution, files, ingress, credentials, configuration, security and operational state. Independent installations must not share internal service instances or application storage. External providers must supply isolated installation-scoped resources and credentials under applicable region, privacy and assurance requirements.

Provision, upgrade, migrate, recover and retire installations independently. Non-operational development and acceptance may share an environment using isolated resources and scoped credentials; this exception does not apply to operational installations.

## 2. Three security domains

| Domain | Responsible authority | Purpose and interfaces |
|---|---|---|
| 1 — Infrastructure | Infrastructure administrators | Technical provision, deployment, maintenance and recovery through OS, CLI and infrastructure interfaces |
| 2 — Installation | Installation owner and appointed administrators | Ongoing application operation, settings, policy, capability management, appointments, tenant oversight, application recovery and user support through authorised administration interfaces |
| 3 — Application | Account holders, tenant administrators, guests and visitors | Application services within permitted public or tenant scope, including self-service account management |

These are separate authority boundaries, not inherited privilege levels. Domain 1 technical access grants no business rights. Domain 2 grants neither infrastructure control nor unrestricted tenant information. Domain 3 administration remains within authorised tenant scope.

A person may hold authority in more than one domain, but each context must be separately authorised. Restrict and audit technical access to underlying data. Support independent duties for ownership, delegation, security, operations and oversight where needed.

Domain 3 escalates application faults to Domain 2. Domain 2 has application-level tools for routine resolution without infrastructure access. Escalate technical provider, deployment, container, network and certificate faults to Domain 1. Tenant permissions and business decisions remain with their authorised owners.

## 3. Identity authorities and infrastructure provisioning

Domain 1 operates independently of application identity services. OS-managed accounts are its primary identity authority; separately managed infrastructure accounts or an infrastructure identity provider may be used where OS integration is unavailable. Recovery must remain available when the application or its identity services fail.

Provision the OS, authorised administrator, secure authentication, groups, controlled elevation, scoped service identities, credentials, evidence, monitoring and emergency recovery before deployment. Additional infrastructure administrators are appointed, never self-registered.

Domains 2 and 3 may share application identity services, but use separate provisioning, access and assurance contexts. Workloads and automation have independent scoped non-human identities; never reuse human administrator credentials.

## 4. Installation initialisation and lifecycle

The host owns overall installation initialisation and durable technical coordination. It orchestrates source authorities through public contracts. Reuse the initialisation workflow rather than implementing it separately in each application. It must not require an already initialised workflow service or normal user session in order to establish the first authority.

| Stage | Required result |
|---|---|
| 1 | Domain 1 provisions the exclusive environment, scoped credentials, required services, ingress, storage, monitoring and recovery, and deploys the application. |
| 2 | Domain 1 nominates the initial application owner and initiates secure activation. |
| 3 | The host reads durable lifecycle state; an uninitialised installation denies ordinary access. |
| 4 | The nominated owner accepts an identity-bound, single-use, expiring activation. |
| 5 | The identity and authentication authorities establish persistent identity, required personal group, credentials and privileged assurance. |
| 6 | The responsible authorities establish installation ownership and explicitly scoped Domain 2 authority; the personal information owner retains descriptive facts. |
| 7 | The technical settings and governed policy authorities establish the applicable initial settings and policies, subject to security floors and authorised approval. |
| 8 | The host confirms providers, ownership, authority and configuration; the accountable evidence authority durably records establishment. |
| 9 | The host revokes temporary credentials, closes bootstrap and enables operation only after required results are confirmed. |
| 10 | Domain 2 assumes ongoing operation; Domain 3 onboarding is enabled according to policy. |

The initial administrator is the host application owner and primary user, a persistent role rather than a temporary bootstrap account. No default password or permanent public administrator creation mechanism.

Make initialisation safe to resume, repeat and run concurrently without duplicate ownership or replay. Restrict access on missing prerequisites, interrupted or unknown outcomes. Reconcile through source contracts, not private storage or cross-owner transactions. Record evidence without activation secrets.

| Durable state | Meaning |
|---|---|
| Uninitialised | Owner not established; ordinary access restricted |
| Initialising | Activation and configuration in progress |
| Operational | Required initialisation confirmed; operation permitted by policy |
| Maintenance | Controlled operational restrictions |
| Recovery | Authorised restricted recovery |
| Decommissioned | Operation permanently ceased |

Persist lifecycle state outside temporary process or container storage. Do not copy authoritative identity or access state. Restart, upgrade and restore must not reopen bootstrap. Missing or inconsistent state on an existing installation requires restricted recovery, not fresh initialisation.

## 5. Ongoing installation administration

Installation ownership, delegated authority and tenant ownership are distinct. Additional Domain 2 administrators enter only through invitation and explicit assignment, never self-service or self-elevation.

An authorised administrator selects the recipient and bounded privileges. Issue an identity-bound, single-use, expiring, revocable invitation. Verify acceptance, identity and privileged assurance before activating authority. Record accountable evidence. Support suspension, revocation, reassignment, transfer and succession.

Retain an active, recoverable administrator in ordinary operation; refuse ordinary removal of the last valid administrator. Exceptional loss requires restricted recovery, evidence of legitimate ownership, anti-fraud checks, step-up assurance, notification and audit. Refer disputed claims to the competent authority. Apply ADR-0018 for required procedures, ADR-0007 for emergency access and ADR-0017 for tenant ownership. No permanent bypass.

## 6. Application user lifecycle and tenant isolation

The host coordinates policy-driven self-service eligibility, verification, credentials, membership, permission, consent, activation, suspension, recovery and closure. The designated authorities retain source facts and decisions.

Account creation grants neither membership nor protected access. Guests and anonymous visitors need no account or membership to use explicitly permitted public resources.

Apply tenant isolation to all information, services and operational work, including public tenant-owned resources. Cross-tenant administration requires explicit scoped, risk-appropriate and attributable authority; ownership, parentage and titles alone grant none. Where independent infrastructure and security authority are required, establish a separate installation rather than another tenant.

## 7. Privileged controls and accountability

Apply the Security and Identity and Access Standards: phishing-resistant MFA, recency, least privilege, controlled elevation, server-side enforcement, revocation, independent duties and emergency controls.

Record privileged account creation, appointment, revocation, elevation, ownership transfer, initialisation, recovery, policy change and authorised cross-tenant access. Distinguish accountable evidence from diagnostics and telemetry. Exclude credentials and unnecessary personal information. Monitor according to risk.

## 8. Federation

Independent installations may collaborate through explicit authenticated, authorised, scoped and revocable trust and public contracts.

Retain independent identity, policies, authority, infrastructure, data, credentials and lifecycle. No shared internal databases, sessions, privileges or uncontrolled information propagation. A hub is an independent installation role, not a mandatory central authority. Local operation must not require federation availability.

<a id="9-consolidated-normative-requirements"></a>

## 9. Requirement references

SEC-01–20 identify the operative requirements above; the references are not a second statement of them.

| Ref | Governing section |
|---|---|
| SEC-01 | [Security domain separation](#2-three-security-domains) |
| SEC-02 | [Administrative responsibility boundaries](#2-three-security-domains) |
| SEC-03 | [Workload identities](#3-identity-authorities-and-infrastructure-provisioning) |
| SEC-04 | [Emergency access](#7-privileged-controls-and-accountability) |
| SEC-05 | [Administrative continuity and recovery](#5-ongoing-installation-administration) |
| SEC-06 | [Tenant isolation](#6-application-user-lifecycle-and-tenant-isolation) |
| SEC-07 | [Privileged access controls](#7-privileged-controls-and-accountability) |
| SEC-08 | [Administrative accountability](#7-privileged-controls-and-accountability) |
| SEC-09 | [Infrastructure identity provisioning](#3-identity-authorities-and-infrastructure-provisioning) |
| SEC-10 | [Installation administrator provisioning](#4-installation-initialisation-and-lifecycle) |
| SEC-11 | [Administrator delegation](#5-ongoing-installation-administration) |
| SEC-12 | [Installation ownership](#5-ongoing-installation-administration) |
| SEC-13 | [Authorisation context isolation](#2-three-security-domains) |
| SEC-14 | [Application user provisioning](#6-application-user-lifecycle-and-tenant-isolation) |
| SEC-15 | [Operational escalation](#5-ongoing-installation-administration) |
| SEC-16 | [Infrastructure exclusivity](#1-installation-model) |
| SEC-17 | [Installation independence](#1-installation-model) |
| SEC-18 | [Federated trust](#8-federation) |
| SEC-19 | [Independent lifecycle](#1-installation-model) |
| SEC-20 | [Initialisation ownership](#4-installation-initialisation-and-lifecycle) |

## 10. Responsibility boundaries

The infrastructure authority owns exclusive environment provision and recovery; the host owns installation coordination. Source owners retain their authoritative information, decisions and lifecycle. Invitation delivery does not activate authority; hostname or ingress readiness does not establish ownership or business readiness.

See the accepted [installation and shared service allocations](responsibility-boundaries.md#installation-and-shared-service-authorities).

<a id="11-approved-decision-register"></a>

## 11. Decision identifiers

The identifiers below refer to the current requirements in sections 1–10. They are not a second source of requirements.

| Ref | Decision |
|---|---|
| P_SEC-01 | Consolidated requirements |
| P_SEC-02 | Three platform-wide domains |
| P_SEC-03 | Independent infrastructure identity |
| P_SEC-04 | Mandatory reusable first-start workflow |
| P_SEC-05 | Durable lifecycle state |
| P_SEC-06 | Invitation-only additional administrators |
| P_SEC-07 | Policy-driven self-service users |
| P_SEC-08 | Shared IAM permitted with separate contexts |
| P_SEC-09 | Incorporate governing security requirements |
| P_SEC-10 | Reconcile affected designs and public contracts |
| P_SEC-11 | Host composition owns initialisation |
| P_SEC-12 | Exclusive environment per operational installation |
| P_SEC-13 | Appropriately isolated virtual hardware qualifies |
| P_SEC-14 | Multiple exclusive environments may support one installation |
| P_SEC-15 | Federation preserves installation independence |
| P_SEC-16 | Controlled non-operational development/acceptance exception |

## Shared capacity and installation recovery

Apply [Persistence](persistence.md#shared-capacity-and-coordinated-recovery) to capacity allocation, workload isolation, recovery objectives, fencing, restore and reconciliation. The operator provides and monitors resources, the host checks overall readiness and each owner verifies its own state. One component's health or backup is not installation recovery.

## 12. Conformance

Demonstrate exclusive environments, scoped resources and independent Domain 1 recovery; secure initialisation, concurrent activation and replay refusal, interruption recovery and bootstrap closure; invitation-only administration, revocation and last-administrator protection; self-service and public access without cross-domain or cross-tenant leakage; independent workload identities, evidence and escalation.

Verify upgrade, restoration and retirement independently. Demonstrate contention isolation, coordinated recovery, prevention of stale authority and repeated effects, recovery objectives and federation revocation where applicable. Apply public-contract, accessibility and integration-budget requirements through the applicable acceptance gates.
