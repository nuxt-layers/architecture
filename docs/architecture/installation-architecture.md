# Installation Architecture, Security Domains and Operational Governance

**Status:** Owner-approved installation architecture.  
**Scope:** All operational host application installations, including standalone, multi-user, multi-tenant and federated deployments.  
**Authority:** [Architecture](../standards/architecture-standard.md), [Security](../standards/security-standard.md), [Identity and Access](../standards/identity-and-access-standard.md) and accepted ADRs. This is a governing architectural specification, not a software artefact or an implementation claim.

## 1. Installation model

An installation is an independently provisioned instance of a host application and its supporting services, with its own operational and security authority. A tenant is an isolation boundary within an installation, not an installation or necessarily a group.

One operational installation MUST have one exclusive physical or virtual infrastructure environment, or an exclusive set of environments for capacity, resilience or availability. No such environment may support two independent operational installations. Dedicated virtual hardware qualifies where provider isolation is appropriate; shared underlying cloud-provider physical hardware is permitted. Separate containers on one VPS do not qualify as separate exclusive environments.

Each installation controls its own runtime, deployment, database, messaging, workflow, storage, ingress, credentials and configuration. Its identity, authorisation, operational state, monitoring, backup and recovery are independent.

Independent installations MUST NOT share internal service instances or application storage. External provider facilities require isolated installation-scoped resources and credentials. Apply provider assurance, region and privacy requirements. Each installation MUST support independent provisioning, upgrade, migration, recovery and decommissioning.

Non-operational development and capability acceptance environments may support multiple test applications using isolated resources and scoped credentials. This exception does not permit operational installations to share infrastructure.

## 2. Three security domains

These are levels of operational abstraction, not inherited privilege levels.

| Domain | Authority | Responsibilities | Interface |
|---|---|---|---|
| 1 — Infrastructure | Infrastructure administrator | Provision, deploy, maintain and recover infrastructure and deployed applications at the technical level; OS, containers, databases, networking, certificates, storage, backup, monitoring and capacity | OS, CLI and infrastructure administration interfaces |
| 2 — Installation | Installation owner and appointed administrators | Permanently operate, configure, manage and support the host application; application health, operational policy, capability management, administrative appointments, tenant oversight, recovery and user support | Authorised application administration interfaces |
| 3 — Application | Account holders, tenant administrators, guests and anonymous visitors | Use application services within authorised tenant or public scope; self-service onboarding and account management | Application interfaces |

Authority does not flow between domains. Domain 1 privileges grant no Domain 2 or 3 authority. Domain 2 grants neither infrastructure access nor unrestricted tenant data access. Restrict, monitor and audit infrastructure operators' technical access to underlying data. Technical access is not business permission.

Domain 3 administrators act only within authorised tenant scope. One person may hold roles in several domains, but each context MUST be separately authorised. Support independent duties for ownership, delegation, security, operations and read-only oversight as needed.

Domain 3 escalates application problems to Domain 2. Domain 2 MUST have sufficient application-level tooling for routine resolution without infrastructure privileges. Escalate provider, deployment, container, network and TLS faults to Domain 1. Domain 2 handles application configuration, workflow and installation-wide access faults. Authorised Domain 3 actors handle tenant permissions and business operations.

## 3. Identity authorities and infrastructure provisioning

Domain 1 is independent of application IAM. OS-managed accounts are the primary infrastructure identity authority; infrastructure management interfaces may use separately managed infrastructure accounts or an integrated infrastructure identity provider where OS integration is unavailable. Infrastructure access and recovery remain available when the application or its IAM fails.

Provision the OS and initial authorised administrator. Configure groups, secure authentication and controlled elevation. Provision infrastructure services and management interfaces. Establish scoped service identities, credentials, audit, monitoring and emergency recovery before enabling authorised application deployment. Assign additional infrastructure administrators administratively, never through self-service.

Domain 2 and Domain 3 may share application IAM services but MUST retain separate provisioning pathways, authorisation contexts, privilege and assurance rules. Workloads, services, workers, jobs and automation have independent scoped non-human identities, not a fourth human domain; never reuse human administrator credentials.

## 4. Installation initialisation and lifecycle

The host application composition owns overall initialisation and durable technical coordination state, orchestrating existing capabilities through their public contracts. Source owners retain their authoritative facts, decisions, transactions and outboxes. Use reusable orchestration behind documented public contracts, not duplicated per-host workflows, private access or a new capability without demonstrated need. Preserve ADR-0012's applicable capability-specific integration budget; do not require an already initialised workflow service to bootstrap itself.

| Stage | Responsible authority and result |
|---|---|
| 1 | Domain 1 provisions exclusive environment, required services, scoped credentials, ingress, durable storage, monitoring and recovery; deploys application |
| 2 | Domain 1 nominates the initial owner and initiates secure activation |
| 3 | Host reads persistent installation state; if uninitialised, enters restricted initialisation mode and denies ordinary access |
| 4 | Nominated owner accepts identity-bound, single-use, expiring activation |
| 5 | Identity establishes persistent identity and required personal group; Authentication establishes credentials and privileged assurance |
| 6 | Applicable source owners establish installation ownership and explicitly scoped Domain 2 authority through authorised contracts; Profile owns personal data |
| 7 | Configuration establishes initial operational settings and policies, subject to security floors |
| 8 | Host validates required providers, ownership, authority and configuration; Audit durably records establishment |
| 9 | Host closes bootstrap, revokes temporary credentials and transitions to operational status only after required outcomes are confirmed |
| 10 | Domain 2 assumes ongoing operations; Domain 3 onboarding becomes available according to policy |

The initial administrator is assigned to the host application owner and primary user. This is a persistent operational role, not a temporary bootstrap account. No default password or permanent public administrator creation mechanism.

Initialisation MUST resume safely, be idempotent and handle concurrent requests. Fail closed when prerequisites are absent, outcomes unknown or operations interrupted. Prevent duplicate owners and replay. Reconcile partial completion through owner public contracts, not cross-owner transactions or private schemas. Record attributable evidence without exposing activation secrets. Protect activation and bootstrap closure against races and retries.

| Durable lifecycle state | Meaning |
|---|---|
| Uninitialised | Owner not established; ordinary access restricted |
| Initialising | Owner activation and configuration in progress |
| Operational | Required initialisation confirmed; normal operation allowed by policy |
| Maintenance | Controlled operational restrictions |
| Recovery | Authorised restricted recovery |
| Decommissioned | Operation permanently ceased |

Store installation lifecycle state through documented persistence interfaces, outside temporary process or container filesystems. Do not duplicate identity or authorisation information owned by other artefacts. Restarts, upgrades, redeployment and restores MUST NOT reopen bootstrap or recreate ownership. Missing or inconsistent state on an existing installation requires restricted recovery, not automatic fresh initialisation.

## 5. Ongoing installation administration

Installation ownership is distinct from delegated authority and from tenant ownership. The owner may appoint other administrators by invitation and assignment; delegation must be explicitly authorised and bounded. No public or self-service pathway into Domain 2 and no self-elevation from Domain 3.

Appointment: authorised administrator selects recipient and bounded privileges; issue identity-bound, single-use, expiring, revocable invitation; recipient accepts and establishes/verifies identity and privileged authentication assurance; activate assigned authority only after checks; durably audit appointment. Support suspension, revocation, reassignment, transfer and succession.

Retain at least one active, recoverable Installation Administrator in ordinary operation; refuse normal removal of the last valid administrator. Exceptional loss enters restricted recovery with independently evidenced legitimate ownership, anti-fraud checks, step-up assurance, notification and audit. Where a claim requires adjudication, establish authority through the appropriate competent authority. Applicable procedural requirements follow ADR-0018. Recovery and emergency access must be controlled and must not create permanent authentication bypasses. Tenant ownership rules remain separately governed by ADR-0017.

## 6. Application user lifecycle and tenant isolation

Domain 3 users create accounts through policy-driven host onboarding. The host coordinates eligibility, verification, credentials, membership, permission, consent, activation, suspension, recovery and closure. Identity owns identities and membership; Authentication owns credentials and sessions; Authorisation owns decisions; Profile owns personal data; Audit records security-relevant activity.

Account creation does not grant membership or protected access. Guests and anonymous visitors need neither an account nor tenant membership. They may access only explicitly permitted resources.

Tenant isolation applies to identities, memberships, access decisions, data, storage, search, messaging, background work, configuration, logs, audit and integrations, including publicly published tenant-owned resources. Explicit, scoped, risk-appropriate, attributable cross-tenant administration is permitted only under governing policy; no implicit access from ownership, parentage or administrative title. If independent infrastructure, ownership and security authority are required, provision a separate installation rather than another tenant.

## 7. Privileged controls and accountability

Apply the Security and Identity standards, including phishing-resistant MFA for privileged access, authentication recency, least privilege, temporary elevation where appropriate, server-side enforcement, revocation, independent duties and controlled break-glass access. Record privileged account creation, invitation, assignment, revocation, elevation, ownership transfer, initialisation, recovery, policy changes and authorised cross-tenant access. Distinguish Audit evidence from diagnostic Logging and Observability; exclude credentials and unnecessary personal data. Monitor privileged actions proportionately to risk.

## 8. Federation

Federation is optional collaboration between independently owned and operated installations via explicitly established, authenticated, authorised, scoped and revocable trust and public contracts. Each installation retains its own infrastructure, identity, authority, policies, data, credentials and lifecycle. No implicit cross-installation privileges, shared sessions, internal databases, direct internal infrastructure access or uncontrolled data/permission propagation. A Hub remains an independent installation role, not a mandatory central authority; local operations must remain independent of federation availability.

## 9. Consolidated normative requirements

| Ref | Requirement | Rule |
|---|---|---|
| SEC-01 | Security domain separation | Three domains; no implicit privilege inheritance |
| SEC-02 | Administrative responsibility boundaries | Independently assignable administrative responsibilities; procedural separation of duties is defined by applicable policy |
| SEC-03 | Workload identities | Independent scoped non-human identities |
| SEC-04 | Emergency access | Controlled break-glass infrastructure and installation recovery |
| SEC-05 | Administrative continuity and recovery | Active recoverable installation administration; no permanent bypass |
| SEC-06 | Tenant isolation | No unauthorised cross-tenant or installation administration |
| SEC-07 | Privileged access controls | Phishing-resistant MFA, recency, least privilege and controlled elevation |
| SEC-08 | Administrative accountability | Attributable, audited and monitored privileged actions and lifecycle events |
| SEC-09 | Infrastructure identity provisioning | Independently governed OS/infrastructure identities |
| SEC-10 | Installation administrator provisioning | Secure first-start assignment to nominated owner |
| SEC-11 | Administrator delegation | Invitation and explicit assignment only; identity-bound, single-use, expiring, revocable |
| SEC-12 | Installation ownership | Distinct from delegated authority; controlled transfer and succession |
| SEC-13 | Authorisation context isolation | Separate administrative and business contexts |
| SEC-14 | Application user provisioning | Host-driven self-service lifecycle under operational policy |
| SEC-15 | Operational escalation | Domain 3 to Domain 2 to Domain 1 |
| SEC-16 | Infrastructure exclusivity | One operational installation per exclusive environment |
| SEC-17 | Installation independence | Independent identity, configuration, data, state and credentials |
| SEC-18 | Federated trust | Explicit authorised inter-installation contracts and trust |
| SEC-19 | Independent lifecycle | Independent provisioning, operation, upgrade, migration, recovery and retirement |
| SEC-20 | Initialisation ownership | Host composition orchestrates existing public contracts |

## 10. Capability responsibilities

| Owner | Responsibility |
|---|---|
| Infrastructure | Exclusive environment, Domain 1 administration, deployment and scoped resources |
| Site Hosting | Verified hostname/site binding and ingress readiness and its limitations; not infrastructure deployment or identity ownership |
| Host composition | Initialisation, lifecycle coordination, operational interfaces, onboarding and escalation |
| Identity / Authentication / Authorisation | Account, tenant and group security boundaries and authority under ADR-0005 |
| IAM Integration | Reusable IAM composition and administrative activation/delegation/recovery coordination |
| Configuration | Approved technical settings; not organisational policy, ownership or applied lifecycle state |
| Policy | Governed account/organisational policy management and evaluation under ADR-0018; not account authority or procedural execution |
| Profile | Personal information |
| Workflow | Applicable durable procedures and completion under ADR-0018 without circular bootstrap dependency |
| Notifications / Mailer | Applicable invitation and lifecycle delivery; no authority to activate accounts |
| Audit / Logging / Observability | Audit owns accountability evidence; Logging owns diagnostics; Observability reports health and its limitations |
| Federation | Peer trust and controlled inter-installation exchange |

Public contracts and conceptual designs must conform; no new implemented API is asserted.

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

Apply the [Persistence architecture](persistence.md#shared-capacity-and-coordinated-recovery) for allocation, workload isolation, recovery objectives, fencing, coordinated restore and reconciliation. The installation operator supplies and monitors sufficient compatible resources; host composition validates requirements and readiness; artefacts manage their own resource use and authoritative recovery. Independently scale workload execution or separate services only where operational requirements justify it. No individual component's health or successful backup alone establishes installation readiness.

## 12. Conformance

Demonstrate the following in the applicable acceptance environment:

- Exclusive infrastructure, scoped credentials and independent Domain 1 recovery.
- Secure initialisation, concurrency and replay refusal, partial-failure recovery, restart/restore safety and bootstrap closure.
- Invitation-only administration, last-administrator protection, revocation and ownership recovery.
- Self-service onboarding, guest/public access policy, and refusal of unauthorised cross-domain and cross-tenant access.
- Independent workload identities, audit and escalation; independent upgrade, restoration and retirement. Demonstrate controlled shared-resource contention, coordinated recovery, prevention of stale authority and repeated external effects, and applicable end-to-end recovery objectives.
- Where applicable, federated trust, revocation and standalone operation.

Verify public-contract consumption, accessibility and the applicable integration budget. Record evidence and unknowns under the development protocol. Architecture approval is not operational or production acceptance.
