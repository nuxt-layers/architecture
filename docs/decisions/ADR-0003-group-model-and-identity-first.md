# ADR-0003 — Group Model Invariants

**Status:** Accepted  

> **Summary:** All capabilities that use identities, groups and memberships must follow these rules.

## The decision

1. The group model is **accepted as normative architecture**. Its invariants and acceptance criteria ([Identity and Access](../standards/identity-and-access-standard.md) §3 to §11) apply to Identity, Authorisation and any capability that associates domain entities with groups.
2. Identity owns the group and membership model; other capabilities consume the public contract and must not duplicate Identity's authority.
3. Development sequencing belongs to the separate development register and owner-specific implementation plans, not this ADR (ADR-0004).

## Guardrails

- Changes to the group model's invariants require a new ADR.
- Tenant records, provenance and digital ownership are owned by Identity; the host coordinates secure provisioning through documented public interfaces. [ADR-0017](ADR-0017-tenant-hierarchy-and-accountable-digital-control.md) adds a separately scoped tenant hierarchy and verified human ownership of tenants, **not** a second group forest or an independently approved `tenancy-service`. The accepted group founding-owner, hierarchy and membership invariants remain unchanged.
