# Installation Architecture, Security Domains and Operational Governance

**Status:** Owner-approved installation architecture.  
**Scope:** All operational host application installations, including standalone, multi-user, multi-tenant and federated deployments.  
**Authority:** [Architecture](../standards/architecture-standard.md), [Security](../standards/security-standard.md), [Identity and Access](../standards/identity-and-access-standard.md) and accepted ADRs. This is a governing architectural specification, not a software artefact or an implementation claim.

## 1. Installation model

An installation is an independently provisioned instance of a host application and its supporting services, with its own operational and security authority. A tenant is an isolation boundary within an installation, not an installation or necessarily a group.

One operational installation MUST have one exclusive physical or virtual infrastructure environment, or an exclusive set of environments for capacity, resilience or availability. No such environment may support two independent operational installations. Dedicated virtual hardware qualifies where provider isolation is appropriate; shared underlying cloud-provider physical hardware is permitted. Separate containers on one VPS do not qualify as separate exclusive environments.

Each installation independently controls its runtime, deployment management, database, messaging, workflow, storage, ingress, credentials, configuration, identity and authorisation authority, operational state, monitoring, backup and recovery. Independent installations MUST NOT share internal service instances, including database, workflow and deployment-management instances, or application storage resources. External provider facilities may be consumed through isolated installation-scoped resources and credentials, subject to applicable provider assurance, region and privacy requirements. Provisioning, upgrade, migration, recovery and decommissioning MUST be independently possible. The costs are increased infrastructure resources and operational overhead.

Non-operational development and capability acceptance environments may support multiple test applications using isolated resources and scoped credentials. This exception does not permit operational installations to share infrastructure.

## 2. Three security domains

These are levels of operational abstraction, not inherited privilege levels.

| Domain | Authority | Responsibilities | Interface |
|---|---|---|---|
| 1 — Infrastructure | Infrastructure administrator | Provision, deploy, maintain and recover infrastructure and deployed applications at the technical level; OS, containers, databases, networking, certificates, storage, backup, monitoring and capacity | OS, CLI and infrastructure administration interfaces |
| 2 — Installation | Installation owner and appointed administrators | Permanently operate, configure, manage and support the host application; application health, operational policy, capability management, administrative appointments, tenant oversight, recovery and user support | Authorised application administration interfaces |
| 3 — Application | Account holders, tenant administrators, guests and anonymous visitors | Use application services within authorised tenant or public scope; self-service onboarding and account management | Application interfaces |

Domain 1 privileges do not imply Domain 2 or 3 authority. Domain 2 does not imply infrastructure access or unrestricted tenant business-data access. Technical ability of a privileged infrastructure operator to inspect underlying data is not business permission; restrict, monitor and audit such access. Domain 3 tenant administrators have only authorised tenant scope. One person may occupy several domains but administrative and business contexts MUST be separately authorised. Support independent assignment of duties, including owner, delegated administrator, security, operations and read-only oversight where needed.

Domain 3 escalates application problems to Domain 2; Domain 2 resolves application-level problems and escalates infrastructure issues to Domain 1. Domain 2 MUST have sufficient application-level operational tooling for routine resolution without infrastructure privileges. Provider outages, deployment, container, networking and TLS faults belong to Domain 1; application configuration, workflow and installation-wide access faults belong to Domain 2; tenant-scoped permission management and business operations belong to authorised Domain 3 actors.

## 3. Identity authorities and infrastructure provisioning

Domain 1 is independent of application IAM. OS-managed accounts are the primary infrastructure identity authority; infrastructure management interfaces may use separately managed infrastructure accounts or an integrated infrastructure identity provider where OS integration is unavailable. Infrastructure access and recovery remain available when the application or its IAM fails.

Provision the OS and initial authorised administrator; configure administrative groups, secure authentication and controlled elevation; provision infrastructure services and management interfaces; establish scoped service identities, credentials, auditing, monitoring and emergency recovery; then enable authorised application deployment. Additional infrastructure administrators are administratively assigned, never self-service.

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

Initialisation MUST be resumable, idempotent, concurrency-safe and fail closed on missing prerequisites, unknown outcomes or interrupted operations. Protect against duplicate owners and replay. Coordinate capability-owned transactions through their public contracts and reconcile partial completion; no cross-owner transaction or private schema access. Record attributable evidence and never expose activation secrets. Bootstrap closure and operational activation must be guarded against races and retries.

| Durable lifecycle state | Meaning |
|---|---|
| Uninitialised | Owner not established; ordinary access restricted |
| Initialising | Owner activation and configuration in progress |
| Operational | Required initialisation confirmed; normal operation allowed by policy |
| Maintenance | Controlled operational restrictions |
| Recovery | Authorised restricted recovery |
| Decommissioned | Operation permanently ceased |

Persist lifecycle state outside ephemeral process/container filesystems through appropriate public persistence ports; it must not duplicate source-owned identity or authorisation state. Restarts, upgrades, redeployment and restores MUST NOT reopen bootstrap or recreate ownership. Missing or inconsistent state on an existing installation requires restricted recovery, not automatic fresh initialisation.

## 5. Ongoing installation administration

Installation ownership is distinct from delegated authority and from tenant ownership. The owner may appoint other administrators by invitation and assignment; delegation must be explicitly authorised and bounded. No public or self-service pathway into Domain 2 and no self-elevation from Domain 3.

Appointment: authorised administrator selects recipient and bounded privileges; issue identity-bound, single-use, expiring, revocable invitation; recipient accepts and establishes/verifies identity and privileged authentication assurance; activate assigned authority only after checks; durably audit appointment. Support suspension, revocation, reassignment, transfer and succession.

Retain at least one active, recoverable Installation Administrator in ordinary operation; refuse normal removal of the last valid administrator. Exceptional loss enters restricted, independently reviewed recovery with legitimate ownership evidence, anti-fraud checks, suitable independent approval, step-up assurance, notification and audit. Recovery and emergency access must be controlled and must not create permanent authentication bypasses. Tenant ownership rules remain separately governed by ADR-0017.

## 6. Application user lifecycle and tenant isolation

Domain 3 users create their own accounts through host-provided self-service onboarding, governed by host operational policies. The host coordinates registration eligibility, identity verification, credentials, tenant membership, permissions, consent, activation, suspension, recovery and closure. Identity owns identities and memberships; Authentication owns credentials and sessions; Authorisation owns decisions; Profile owns personal data; Audit records security-relevant activity. Account creation grants neither tenant membership nor protected access automatically. Guests and anonymous visitors need not have accounts or tenant membership and may access only explicitly permitted resources.

Tenant isolation applies to identities, memberships, access decisions, data, storage, search, messaging, background work, configuration, logs, audit and integrations, including publicly published tenant-owned resources. Explicit, scoped, risk-appropriate, attributable cross-tenant administration is permitted only under governing policy; no implicit access from ownership, parentage or administrative title. If independent infrastructure, ownership and security authority are required, provision a separate installation rather than another tenant.

## 7. Privileged controls and accountability

Apply the Security and Identity standards, including phishing-resistant MFA for privileged access, authentication recency, least privilege, temporary elevation where appropriate, server-side enforcement, revocation, independent duties and controlled break-glass access. Record privileged account creation, invitation, assignment, revocation, elevation, ownership transfer, initialisation, recovery, policy changes and authorised cross-tenant access. Distinguish Audit evidence from diagnostic Logging and Observability; exclude credentials and unnecessary personal data. Monitor privileged actions proportionately to risk.

## 8. Federation

Federation is optional collaboration between independently owned and operated installations via explicitly established, authenticated, authorised, scoped and revocable trust and public contracts. Each installation retains its own infrastructure, identity, authority, policies, data, credentials and lifecycle. No implicit cross-installation privileges, shared sessions, internal databases, direct internal infrastructure access or uncontrolled data/permission propagation. A Hub remains an independent installation role, not a mandatory central authority; local operations must remain independent of federation availability.

## 9. Consolidated normative requirements

| Ref | Requirement | Rule |
|---|---|---|
| SEC-01 | Security domain separation | Three domains; no implicit privilege inheritance |
| SEC-02 | Separation of duties | Independently assignable administrative responsibilities |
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

Previous SD-01–05 are superseded respectively by SEC-05, SEC-11, SEC-12, SEC-13 and SEC-08.

## 10. Capability responsibilities

| Owner | Responsibility |
|---|---|
| Infrastructure | Exclusive environment, Domain 1 administration, deployment and scoped resources |
| Site Hosting | Verified hostname/site binding and qualified ingress readiness; not infrastructure deployment or identity ownership |
| Host composition | Initialisation, lifecycle coordination, operational interfaces, onboarding and escalation |
| Identity / Authentication / Authorisation | Source-owned identity/membership, credentials/assurance and access decisions respectively |
| IAM Integration | Reusable IAM composition and administrative activation/delegation/recovery coordination |
| Configuration | Approved settings and policy values; not ownership or applied lifecycle state |
| Profile | Personal information |
| Workflow | Applicable durable execution without circular bootstrap dependency |
| Notifications / Mailer | Applicable invitation and lifecycle delivery; no authority to activate accounts |
| Audit / Logging / Observability | Accountability, diagnostics and qualified health respectively |
| Federation | Peer trust and controlled inter-installation exchange |

Public contracts and conceptual designs must conform; no new implemented API is asserted.

## 11. Approved decision register

The approved decision identifiers below map to the installation model and consolidated SEC requirements. The operative requirements remain in sections 1–10; the identifiers preserve traceability.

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

Approved refinements: virtual hardware eligibility, development exception, decommissioned lifecycle state and host-owned durable coordination state.

## 12. Conformance

Demonstrate exclusive infrastructure and scoped credentials; independent Domain 1 recovery; secure initialisation, replay/concurrency refusal, partial-failure recovery, restart/restore safety and bootstrap closure; invitation-only administration, last-admin protection, revocation and ownership recovery; self-service onboarding and guest/public policy; negative cross-domain and cross-tenant access tests; independent workload identities, audit and escalation; independent upgrade, restoration and retirement; and federated trust/revocation and standalone operation where applicable. Verify public-contract consumption, accessibility and applicable integration budget. Record actual evidence and unknowns; this specification does not establish implementation readiness or production assurance.
