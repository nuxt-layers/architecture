# Identity and Access Standard

> **Summary:** Identity owns identities, tenants, groups and memberships. Authentication owns sign-in and sessions. Profile owns personal data; Authorisation determines whether access is permitted. Each person has a personal group. Each group has at most one parent; groups cannot form cycles; no access follows from hierarchy alone. Apply ADR-0003, ADR-0005 and ADR-0017.

**Status:** Normative

## 1. Separate capabilities

| Capability | Owns |
|---|---|
| Authentication | Who has signed in, and the secure lifecycle of that session |
| Identity | Opaque identity identifiers, groups, the hierarchy, tenants and memberships with their states; not general personal profile attributes. Apply ADR-0006 §6 to identifiable records |
| Profile | The personal data describing a person, and what each context may see of it, under the person's control |
| Authorisation | Whether an actor may perform an action on a resource |

They stay distinct in concept and contract; with `iam-integration` they form the IAM suite (ADR-0005).

## 2. Terms

A **group** is an Identity-owned context for zero or more people, formed for a purpose such as an organisation, club, committee, event or department; it is not the domain entity it represents. A **membership** is a separately managed association between an identity and a group, never a single `groupId` on a person. **Resource ownership** names the person or group controlling a resource; **creator provenance** records who created it. A **tenant** is an isolation boundary, not a group.

## 3. Personal groups

Every human identity has exactly one system-managed personal group, created atomically with the identity: an incomplete identity never becomes active. Its one permanent member is that person. It is never reassigned, transferred, joined by anyone else or deleted apart from the identity; any delegation or recovery needs a separately authorised and audited contract. Non-human identities need their own lifecycle decision.

## 4. Hierarchy

Each group has zero or one parent and any number of children, so the groups form a forest of rooted trees. A group is never its own ancestor; reparenting rejects cycles, and a second parent is refused. Cross-organisation collaboration and other associations are explicit domain relationships or direct memberships, never a second parent. The hierarchy records organisational relationships only: no access, membership or ownership is inherited in either direction by default.

## 5. Memberships

A person may belong directly to any number of groups, in any trees, besides their personal group. Each membership has explicit references and a lifecycle status (active, paused, suspended or ended, with effective times where needed). Changes are authorised, attributable and audited, and ending one membership changes nothing else. Whether the hierarchy confers membership is an explicit, versioned policy, never inferred from parentage.

## 6. Ownership

Every domain resource has an explicit ownership and access model for its domain and isolation context. A resource may record an owning group and, separately, its creator; the creator's identifier never implies continuing access, so a company's report stays the company's when its author leaves. Capabilities own their data and refer to others by public identifiers, never by cross-schema keys ([ADR-0002](../decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md)).

## 7. Authorisation

The IAM responsibility boundary is defined in ADR-0005. Access decisions establish authority, not completion of organisational procedures (ADR-0018).

Authorisation considers the resource: `actor + action + resource + context → decision`, using active memberships, roles and permissions, explicit grants and applicable resource access rules. Global roles alone are never the only control where resources have owners or scopes, and membership alone grants nothing unrestricted. Any inheritance rule states its direction, scope, exceptions and revocation, with negative tests. Tenant and resource isolation are separate checks, and a client-supplied group or tenant identifier is never proof of authority.

Every protected operation is authorised on the server. Route middleware and hidden controls are for the experience only; row-level security is extra containment.

## 8. Departure and revocation

Pause, suspension or departure ends all membership-derived permissions, including inherited and delegated grants that depend on it. Paused and suspended memberships retain inactive roles; ended memberships confer no effective assignments (ADR-0005).

Document revocation bounds for cached decisions, session claims, long-lived tokens and asynchronous projections. Sensitive operations fail closed. An independent grant remains eligible only if account standing, tenant isolation and other restrictions permit it. Already exported data cannot be retracted. Retained records and audit provenance follow the owner's retention policy.

## 9. Sessions and administration

Sessions follow current secure-cookie practice, with rotation, revocation, expiry, reauthentication for sensitive operations and a view of active sessions, according to risk. Administrative privileges are scoped and least-privilege; application administration, platform administration and resource ownership are kept apart unless explicitly required.

## 10. Domain integration

Domain capabilities associate their entities with groups by public identifier. The domain owns its business meaning and lifecycle, Identity owns membership and hierarchy, and Authorisation owns decisions; no domain entity becomes a second source of truth for membership. Management screens are authorised views over these contracts and own no group state.

## 11. Acceptance

Verify:

- Atomic creation of exactly one personal group; multiple direct memberships; zero or one parent and many children; refusal of cycles and second parents.
- No implicit inheritance; tenant and company isolation; creator departure without ownership transfer.
- Revocation on pause, suspension and departure, including caches and sessions; inactive retained roles; no effective assignments after departure.
- Independent grants assessed without bypassing account or tenant restrictions; suppression of paused membership notifications and assignments.
- Refusal of unauthorised membership and hierarchy changes.

Apply the [Security Standard](security-standard.md).

Changing an invariant here needs an accepted ADR, with its migration and compatibility assessed first.

## 12. Tenant hierarchy and accountable digital control (ADR-0017)

**Normative under [ADR-0017](../decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md).** A tenant is an isolation boundary, independent from its groups and from the application's deployment, legal entity and subscription payer. Identity owns tenant parent relationships as an **acyclic, single-direct-parent tenant tree** separately from the §4 **group forest**; no parentage, creation or payment implies authorisation, membership, tenant-data disclosure or financial responsibility. Group hierarchy remains single-parent with no implicit inheritance.

An active tenant MUST have at least one verified, active human digital governance owner. Support joint owners and protected transfer. Creator provenance, digital ownership, the controlling organisation, its officers/shareholders, delegated administrators and payer are distinct.

Refuse ordinary removal of the last valid human owner. If all owners become unavailable, enter restricted and reviewed recovery. Never invent an owner or permit an ordinary operator bypass. Identity owns digital owner state. Establish real-world control through approved legal/governance evidence, not role labels.

Sensitive tenant creation, reparenting, delegation, ownership transfer and recovery MUST establish trusted authentication, appropriate assurance, authoritative access decisions, applicable legitimate ownership evidence and attributable provenance, with fail-closed uncertainty. Procedural requirements follow ADR-0018; IAM owns security and digital ownership state, not organisational approval procedures. Authorised corporate recovery and export MUST not depend upon a former contractor's cooperation, but fraudulent claims, data-subject rights and legal holds MUST remain protected. The application MAY provide paid self-service organisation requests only through a secure orchestration boundary, **not by exposing Identity's privileged tenant provisioning pool**. No new tenant-tree API is claimed to be present in current implementations.

## 13. Installation security domains

Apply [Installation Architecture](../architecture/installation-architecture.md) SEC-01–20. Domain 1 uses independent infrastructure identity. Domain 2 uses secure first-owner activation and subsequent invitation/assignment. Domain 3 uses policy-driven self-service. Shared IAM for Domains 2 and 3 requires distinct authorised contexts and provisioning paths. Installation and tenant ownership are distinct; neither grants business access. Preserve the personal-group, membership and revocation invariants above.
