# ADR-0006 — Polyglot Persistence and Data-Store Security

**Status:** Accepted  

> **Summary:** Use stores behind owner-defined ports. Each fact has one owner and authoritative store. Enforce server-side access and isolation. Keep personal profile data in Profile; other personal data needs a documented purpose and erasure path.

## The decision

1. **Other stores are allowed, behind ports.** A capability MAY use a non-relational store when its access pattern justifies one. It declares a port for it, as ADR-0002 requires for PostgreSQL; the host supplies the client. ADR-0002's rules on ownership, failing closed, provider SDKs and credentials apply unchanged to every kind of store.
2. **One owner, one system of record.** Each piece of data has exactly one owning capability and one authoritative store. Other stores hold derived copies (projections, indexes, caches). The owner must be able to rebuild and erase them and verify consistency with revocation and erasure.
3. **Authorisation is decided before the store is queried.** No store is queried directly from the browser, and no store's built-in access model replaces server-side authorisation. A capability querying a store that cannot evaluate the platform's policy narrows the query with the caller's **visible scopes**: the set of groups and tenant whose information the caller may read, obtained from Authorisation's scopes query for that permission. Results are still checked per item where the permission requires it.
4. **Tenant isolation is enforced in every store.** Tenant-owned records carry their tenant identifier and owning group identifier. Filter tenant-scoped queries in the owner’s data-access code, never from untrusted caller authority. For installation-scoped records, apply explicit installation ownership and access under the Installation Architecture; do not invent tenant or group identities.
5. **Defence in depth on PostgreSQL.** Where a capability holds tenant- or group-isolated rows, it SHOULD enable row-level security, set the request's tenant and scopes with `SET LOCAL` inside the transaction, and connect with a role that is not the table owner and cannot bypass row-level security.
6. **Personal data ownership.** Under [ADR-0005](ADR-0005-iam-suite.md), stores outside Profile hold opaque identifiers, never personal data, unless a capability's documented purpose requires it and its erasure procedure covers every store it uses. The sign-in identifier is an explicit exception:
   - **Sign-in identifiers stay in Authentication.** An email address or other identifier used to sign in is a credential identifier, owned and verified by Authentication, so that signing in never depends on Profile being available. Authentication uses it only for signing in, account recovery and security notices.
   - **Contact details stay in Profile.** Profile may hold the same address as a contact detail for a different purpose. The two copies are independent: changing one does not change the other unless the person asks for both to change.
   - **Erasure covers both.** Account closure and erasure requests reach the sign-in identifier in Authentication as well as Profile's record; conceptual process requirements follow ADR-0004; the implemented process is specified in `iam-integration`.
7. **Data region follows the tenant.** A tenant's data region, once set, applies to every store holding that tenant's data, including derived copies and backups.

The concrete controls are in [Security](../standards/security-standard.md) §16.

## Guardrails

- A capability that adds a store documents it in its `CONTRACT.md` and threat model, with the store's port, what it holds, its system of record and its erasure path.
- Isolation tests ([Security](../standards/security-standard.md) §6) cover every store a capability uses, not only PostgreSQL.
- Changes to these rules require a new ADR.

<a id="installation-architecture-supplement-29-november-2026"></a>

## Installation architecture

Apply [Installation Architecture](../architecture/installation-architecture.md). Installation isolation supplements tenant and capability isolation: operational installations do not share internal data-store instances or application storage resources. Scoped credentials and all existing data-store rules remain binding; the controlled development/acceptance exception is non-operational only.
