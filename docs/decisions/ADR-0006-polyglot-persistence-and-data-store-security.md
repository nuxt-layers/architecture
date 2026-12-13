# ADR-0006 — Polyglot Persistence and Data-Store Security

**Status:** Accepted  

> **Summary:** Access data stores through documented interfaces. Each item of information has one owner and one authoritative store. Enforce server-side access and isolation. Keep personal profile data in Profile; other personal data needs a documented purpose and erasure path.

## The decision

1. **Other stores are allowed, behind ports.** A capability MAY use a non-relational store when the way it accesses data justifies one. It declares a port for it, as ADR-0002 requires for PostgreSQL; the host supplies the client. ADR-0002's rules on ownership, failing closed, provider SDKs and credentials apply to every type of store. Published read-only database interfaces are permitted solely under [ADR-0022](ADR-0022-cohesive-domain-architecture-and-shared-information.md) and the [Persistence rules](../architecture/persistence.md#published-database-read-interfaces).
2. **One owner, one system of record.** Each item of authoritative data has exactly one responsible owner (an artefact or host for its own state) and one authoritative store. Other stores hold derived copies (projections, indexes, caches). Each derived-store owner must be able to rebuild and erase its copies and verify consistency with source corrections, revocation and erasure. The authoritative owner supplies the applicable source lifecycle facts and disclosure constraints.
3. **Authorise before querying.** Browsers never query server-side stores directly; the narrowly scoped pre-signed object access exception is governed by Security Standard §16.3. Store access controls do not replace server-side authorisation. If a store cannot evaluate platform policy, narrow the query to the caller's visible tenant and group scopes. Obtain these from Authorisation for the permission in question. Check each result where the permission requires it.
4. **Tenant isolation is enforced in every store.** Tenant-owned records carry their tenant identifier and owning group identifier. Filter tenant-scoped queries in the owner’s data-access code, never from untrusted caller authority. For installation-scoped records, apply explicit installation ownership and access under the Installation Architecture; do not invent tenant or group identities.
5. **Defence in depth on PostgreSQL.** Where a capability holds tenant- or group-isolated rows, it SHOULD enable row-level security. Set tenant and scopes with `SET LOCAL` inside the transaction. Use a role that neither owns the table nor bypasses row security.
6. **Personal data ownership.** Under [ADR-0005](ADR-0005-iam-suite.md), stores outside Profile use opaque identifiers rather than copying descriptive personal profile data. Opaque identifiers and associated records remain personal data where linkable to an identifiable individual. Any other personal data requires a documented owner-specific purpose, applicable lawful processing and an erasure procedure covering every store it uses. The sign-in identifier is an explicit exception:
   - **Sign-in identifiers stay in Authentication.** An email address or other identifier used to sign in is a credential identifier, owned and verified by Authentication, so that signing in never depends on Profile being available. Authentication uses it only for signing in, account recovery and security notices.
   - **Contact details stay in Profile.** Profile may hold the same address as a contact detail for a different purpose. The two copies are independent: changing one does not change the other unless the person asks for both to change.
   - **Erasure covers both.** Account closure and erasure requests reach the sign-in identifier in Authentication as well as Profile's record; conceptual process requirements follow ADR-0004; the implemented process is specified in `iam-integration`.
7. **Data region follows the tenant.** A tenant's data region, once set, applies to every store holding that tenant's data, including derived copies and backups.

The concrete controls are in [Security](../standards/security-standard.md) §16.

## Guardrails

- An owner that adds a store documents it in its public contract or host specification and threat model, with the store's interface, what it holds, its system of record and its erasure path.
- Isolation tests ([Security](../standards/security-standard.md) §6) cover every applicable store an owner uses, not only PostgreSQL.
- Changes to these rules require a new ADR.

<a id="installation-architecture-supplement-29-november-2026"></a>

## Installation architecture

Apply [Installation Architecture](../architecture/installation-architecture.md). Installation isolation supplements tenant and capability isolation: operational installations do not share internal data-store instances or application storage resources. Scoped credentials and all existing data-store rules remain binding; the controlled development/acceptance exception is non-operational only.
