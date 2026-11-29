# ADR-0005 — Identity and Access Management Suite

**Status:** Accepted  
**Date:** 2026-10-09  
**Amended:** 2026-10-23: suite documentation allocated to `iam-integration` (§3)  
**Amended:** 2026-10-31: removed unavailable external document references  
**Supplemented:** 2026-11-16: ADR-0017 adds distinct tenant governance, without altering group ownership or the IAM member boundaries  
**Amended:** 2026-11-25: conceptual suite architecture placement follows ADR-0004; implementation ownership is unchanged.  
**Amended:** IAM-R01: paused membership confers no access; independently authorised grants remain subject to applicable restrictions.

> **In short:** five artefacts form the IAM suite, meeting only through contracts and ports: Authentication, Identity, Profile, Authorisation and `iam-integration`. Ten suite-wide invariants, from self-sovereignty to durable events, bind them all.

## Why

The capabilities that together answer "who is this, what are they a member of, and what may they do?" need agreed boundaries, one place for cross-capability processes, and suite-wide invariants that no single member can enforce alone.

The earlier catalogue placed "baseline identity/profile information" in Identity. That would put personal data beside the membership graph that every decision reads, widening the data most capabilities must handle.

## The decision

### 1. Members

The Identity and Access Management (IAM) suite has five members. The four foundational capabilities remain independently owned and do not import one another; `iam-integration` composes their public contracts.

| Member | Owns | Never owns |
|---|---|---|
| `authentication` | Credentials, sign-in identifiers, authenticated sessions, step-up and reauthentication | Groups, personal data other than sign-in identifiers ([ADR-0006](ADR-0006-polyglot-persistence-and-data-store-security.md) §6), access decisions |
| `identity` | Opaque identity identifiers and their lifecycle; personal groups; groups, the single-parent hierarchy and tenants; memberships and their states; group governance settings | Names, contact details or any other personal data; credentials; access decisions |
| `profile` | The personal data that describes a person, keyed by an opaque Identity identifier; what each context may see; the person's access, correction, export and erasure requests; anonymisation by unlinking | Credentials, sign-in identifiers, memberships, access decisions |
| `authorisation` | Roles, assignments, grants and server-side access decisions | Groups, memberships, personal data |
| `iam-integration` | The suite's implemented composition, its cross-capability implementation processes, and the adapters and single composition call that wire the members ([ADR-0012](ADR-0012-trivial-composition.md) §3) | Any of the above data |

Members meet only through public contracts and host-supplied ports. `iam-integration` is distinct from the general-purpose `integrations` hub.

### 2. Suite-wide invariants

1. **Self-sovereignty.** A person controls their own personal group and account. No other principal, including a tenant or platform administrator, can act inside a personal group except through a separately authorised and audited recovery process.
2. **No "act as".** No member provides impersonation. Support access is a scoped, time-limited grant to the supporter's own identity, recorded as such.
3. **Founding owner.** Creating a group makes the creator its first owner. A group always has at least one owner; removing the last owner is refused.
4. **Two-person rule by risk.** A `high` or `critical` change to roles, ownership or governance requires approval by a principal other than the requester. A group may raise this requirement, never lower it. Where a group has one owner, approval comes from an owner of the parent group or tenant, or from a published time delay the owner cannot shorten.
5. **Membership states.** `active`; `paused` (chosen by the member); `suspended` (imposed by others); `ended`. Only `active` memberships confer membership-derived access. Roles held under a paused or suspended membership are kept but inactive; ended memberships confer no effective assignments. Suspension remains subject to applicable independent access restrictions.
6. **Pausing.** A member may pause one membership or their whole account. A paused membership confers no access, including read access through its retained roles. A separately valid, independently authorised grant may still confer access, subject to account standing, tenant isolation and applicable restrictions; it must not depend on the paused membership. A paused member is hidden from other members and receives no group notifications or assignments through that membership. A group may restrict pausing within the group; it cannot prevent a person pausing their whole account.
7. **Departure.** On leaving a group, all access derived from that membership ends ([Identity and Access](../standards/identity-and-access-standard.md)). Each group sets what happens to the leaver's attribution in its information: keep the name, pseudonymise or anonymise. The leaver may always require anonymisation, within the law.
8. **Anonymisation by unlinking.** Members store opaque identifiers, never personal data. Anonymisation removes the link from an identifier to Profile's record; it does not rewrite other capabilities' data.
9. **Revocation reaches sessions.** Suspending, pausing an account or closing an identity revokes its sessions in Authentication. Membership changes reach Authorisation within its directory consistency bound.
10. **Durable events.** Lifecycle changes that other members must act on are published through a transactional outbox, carrying opaque identifiers and correlation identifiers only.

### 3. Where the detail lives

Following [ADR-0004](ADR-0004-documentation-placement.md), the approved conceptual suite architecture belongs in the governing architecture repository after migration. Implemented state models and cross-capability processes (provisioning, joining and leaving, pausing, suspension, approval, account closure with a grace period, data-subject requests, recovery) belong in `nuxt-layers/iam-integration`. Each member's own contract documents its part. Suite-level processes must be established from those independently owned public contracts; foundational members do not depend on the integration repository's internal documentation.

## What follows

| Gains | Costs |
|---|---|
| Identity stays small: it holds a graph of opaque identifiers, which most capabilities can read without handling personal data | One more capability (`profile`) and one more repository (`iam-integration`) |
| Erasure and anonymisation have one owner (Profile) and one mechanism (unlinking) | Identity and Authorisation must reconcile their public contracts and prove that paused and suspended memberships confer no membership-derived access |
| Suite-wide rules are written once and enforced by each member against its own data | Approval flows need durable pending state, owned by Identity for governance changes and by Authorisation for role and grant changes |
|  | Displaying a member's name requires a Profile lookup, subject to Profile's disclosure rules |

## Guardrails

- A member that stores personal data outside Profile, or imports another member, fails review.
- Changes to these invariants require a new ADR.
- Tenant records and governance remain Identity-owned; the composition root securely orchestrates authorised provisioning. [ADR-0017](ADR-0017-tenant-hierarchy-and-accountable-digital-control.md) establishes a distinct tenant tree and accountable human tenant-owner invariants without an independently approved `tenancy-service`. The founding **group** owner requirement in §2 remains unchanged and must not be treated as proof of legal-company authority or automatic tenant-wide permissions.

## Installation architecture supplement (29 November 2026)

Owner-approved direction, subject to governing adoption of this change. Apply [Installation Architecture](../architecture/installation-architecture.md). Domain 1 identity is independently infrastructure-managed. Domain 2 initial owner activation and invitation-only delegation are separate from Domain 3 self-service, with independent authorisation contexts even where the same principal participates. The host owns initialisation; IAM Integration coordinates source-owned services. Installation ownership is distinct from tenant ownership. Existing member boundaries and invariants remain unchanged.
