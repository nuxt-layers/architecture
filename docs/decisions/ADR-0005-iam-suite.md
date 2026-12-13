# ADR-0005 — Identity and Access Management Suite

**Status:** Accepted  

> **Summary:** Authentication, Identity, Profile, Authorisation and IAM Integration form the identity and access management (IAM) suite. They interact only through public contracts and supplied interfaces. All members follow the rules below.

## The decision

### 1. Members

The Identity and Access Management (IAM) suite has five members. The four foundational capabilities remain independently owned and do not import one another; `iam-integration` composes their public contracts.

| Member | Owns | Never owns |
|---|---|---|
| `authentication` | Credentials, sign-in identifiers, authenticated sessions, step-up and reauthentication | Groups, access decisions and general personal profiles; purpose-specific personal data follows ADR-0006 §6 |
| `identity` | Opaque identity identifiers and their lifecycle; personal groups; groups, the single-parent hierarchy and tenants; memberships and their states; account, group and tenant standing, ownership and hierarchy | Names, contact details or general personal profile attributes; credentials; access decisions. Purpose-specific exceptions follow ADR-0006 §6 |
| `profile` | The personal data that describes a person, keyed by an opaque Identity identifier; what each context may see; the person's access, correction, export and erasure requests; unlinking and verified anonymisation where possible | Credentials, sign-in identifiers, memberships, access decisions |
| `authorisation` | Roles, assignments, grants and server-side access decisions | Groups, memberships, general personal profile attributes, organisational policies and procedural approval state |
| `iam-integration` | The suite's implemented composition, its cross-capability implementation processes, and the adapters and single composition call that wire the members ([ADR-0012](ADR-0012-trivial-composition.md) §3) | Any of the above data, organisational policy or procedural approval state |

Members meet only through public contracts and host-supplied ports. `iam-integration` is distinct from the general-purpose `integrations` hub.

### 2. Suite-wide invariants

1. **Self-sovereignty.** A person controls their own personal group and account. No other principal, including a tenant or platform administrator, can act inside a personal group except through a separately authorised and audited recovery process.
2. **No "act as".** No member provides impersonation. Support access is a scoped, time-limited grant to the supporter's own identity, recorded as such.
3. **Founding owner.** Creating a group makes the creator its first owner. A group always has at least one owner; removing the last owner is refused.
4. **Security boundary.** IAM owns identity, account security, tenant and group isolation, membership, ownership and access authority. It does not own organisational governance policies, approval procedures, procedural separation of duties or waiting periods. Apply [ADR-0018](ADR-0018-policy-governance-and-commercial-entitlements.md) for policy, Workflow and execution boundaries.
5. **Membership states.** `active`; `paused` (chosen by the member); `suspended` (imposed by others); `ended`. Only `active` memberships confer membership-derived access. Roles held under a paused or suspended membership are kept but inactive; ended memberships confer no effective assignments. Suspension remains subject to applicable independent access restrictions.
6. **Pausing.** A member may pause one membership or their whole account. A paused membership confers no access, including read access through its retained roles. A separately valid, independently authorised grant may still confer access, subject to account standing, tenant isolation and applicable restrictions; it must not depend on the paused membership. A paused member is hidden from other members and receives no group notifications or assignments through that membership. A group may restrict pausing within the group; it cannot prevent a person pausing their whole account.
7. **Departure.** On leaving a group, all access derived from that membership ends ([Identity and Access](../standards/identity-and-access-standard.md)). Each group sets what happens to the leaver's attribution in its information: keep the name, pseudonymise or anonymise. The leaver may always require anonymisation, within the law.
8. **Anonymisation by unlinking.** Members other than Profile use opaque references to personal data, subject to the documented purpose-specific exceptions in [ADR-0006 §6](ADR-0006-polyglot-persistence-and-data-store-security.md). Unlinking removes the link from an identifier to Profile's record. It does not by itself establish anonymisation or remove personal data held elsewhere. Verify whether identification remains reasonably possible and apply the applicable erasure, retention and hold requirements in ADR-0006 and Security Standard §16.6.
9. **Revocation reaches sessions.** Suspending, pausing an account or closing an identity revokes its sessions in Authentication. Membership changes reach Authorisation within its directory consistency bound.
10. **Durable events.** Lifecycle changes that other members must act on are published through a transactional outbox, carrying opaque identifiers and correlation identifiers only.

### 3. Where the detail lives

Following [ADR-0004](ADR-0004-documentation-placement.md), the approved conceptual suite architecture belongs in the governing architecture repository. Implemented state models and cross-capability processes (provisioning, joining and leaving, pausing, suspension, account closure with applicable lifecycle periods, data-subject requests, recovery) belong in `nuxt-layers/iam-integration`. Each member's own contract documents its part. Suite-level processes must be established from those independently owned public contracts; foundational members do not depend on the integration repository's internal documentation.

## Guardrails

- Verify that authorised IAM operations without applicable procedural requirements proceed without Workflow involvement. Workflow owns pending procedural approval state; IAM owns actual account, membership, ownership and grant state. Verify that paused and suspended memberships confer no membership-derived access.
- A foundational member fails review if it imports another IAM member or retains personal data outside Profile beyond the authorised purpose and safeguards in ADR-0006 §6. IAM Integration composes public contracts; it does not acquire their data ownership.
- Changes to these invariants require an explicitly accepted architectural decision or amendment to this ADR.
- Tenant records and digital ownership remain Identity-owned; the host securely coordinates authorised provisioning. [ADR-0017](ADR-0017-tenant-hierarchy-and-accountable-digital-control.md) establishes a distinct tenant tree and rules requiring accountable human tenant owners without an independently approved `tenancy-service`. The founding **group** owner requirement in §2 remains unchanged and must not be treated as proof of legal-company authority or automatic tenant-wide permissions.

<a id="installation-architecture-supplement-29-november-2026"></a>

## Installation architecture

Apply [Installation Architecture](../architecture/installation-architecture.md). Domain 1 identity is managed independently at infrastructure level. Domain 2 initial owner activation and invitation-only delegation are separate from Domain 3 self-service, with independent authorisation contexts even where the same principal participates. The host owns initialisation; IAM Integration coordinates the independently owned IAM services. Installation ownership is distinct from tenant ownership. Existing member boundaries and invariants remain unchanged.
