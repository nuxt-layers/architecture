# ADR-0017 — Tenant Hierarchy and Accountable Digital Control

**Status:** Accepted

## The decision

1. **Distinct scopes.** An installation is the deployment and composition, not a tenant. An Identity **tenant** is a security/data-isolation boundary. An Identity **group** is an organisational context with memberships. A real-world legal/business entity is a separate domain concept. None is automatically one-to-one with another. A person keeps one Identity principal/personal group and can have independently authorised memberships/roles across many tenants.
2. **Tenant tree.** Identity owns a separate, acyclic **tenant parent relationship**: at most one direct parent and any number of children, with explicit lifecycle/provenance. It is **not** the ADR-0003 group forest, cannot introduce a second parent to a group and cannot place a child tenant's data inside a parent's storage scope by implication. Any reparenting requires protected authorisation, compatibility/security checks and an attributable change. Root tenants have no parent.
3. **No implicit power.** Tenant parentage, platform-host ownership, group parentage, creator provenance, legal title, a subscription and a purchased entitlement grant **no automatic resource access, group membership, payer liability or cross-tenant rights**. Authorisation must decide each action/resource/context using authorised, scoped, expiring/revocable delegation where appropriate. Parent administration can cover tenant lifecycle and approved services without exposing child customers, accounts or personal records.
4. **Accountable digital control.** Every **active/operational** tenant SHALL have at least one active, verified human digital governance owner. Multiple human owners are supported; jointly governed actions follow applicable organisational policy. No non-human/AI identity counts towards this floor. Founding/transfer/departure are Identity-owned facts and delegation is Authorisation-owned, separate from creator, director, shareholder, real-world controlling party, employee, administrator and commercial payer. Creator attribution never becomes irrevocable control of business data. Group founding-owner and last-owner requirements under ADR-0005 remain unchanged.
5. **Recovery and succession.** Normal changes MUST prevent voluntary removal of a tenant's last verified human owner. If all such owners become unavailable (death, compromise or loss of standing), the tenant enters an explicitly restricted **recovery/exception state**, never an invented new verified owner; existing record retention and permitted continuity remain governed. Recovery, succession, contested transfers and legal-control challenges require independently evidenced legitimate authority, assessment by a suitably qualified authority where the claim requires adjudication, strong authentication with the required recency and authoritative access decisions. A disputed or unverified claim cannot establish digital ownership. Additional approvals or delays follow applicable policy and Workflow under ADR-0018. Invalid/uncertain authority is **held**, not assumed valid.
6. **Legal versus digital authority.** Identity owns the **digital control relationship and lifecycle**, but MUST NOT independently assert legal-company control solely from a role label, claimed directorship or shareholding. Verification of governing instruments, legal status and disputes belongs to a separately justified authority/Legal Compliance interface; its definitive data owner remains an explicit open design question. Verified evidence may authorise a digital-control change without contractor cooperation under a protected, auditable procedure, not unilateral platform impersonation.
7. **Digital ownership does not transfer source data.** Data-owning capabilities preserve organisational resource ownership, provenance, privacy, retention and export rules even when creator/administrator/tenant owner changes. Legitimately authorised, privacy-constrained export and migration MUST have a route not vetoable solely by the original creator or a delegated contractor. Export availability does not waive legal holds or third-party rights.
8. **Safe bootstrap and self-service.** Installation bootstraps a verified human platform administrator and a separately scoped operator business organisation/tenant. Routine permanent 'god-user' access or unrestricted customer-data reads are prohibited; exceptional operator recovery is attributable, constrained and independently auditable. Free personal provisioning and paid, policy-authorised organisational onboarding MAY be exposed via a secure host composition. Any privileged Identity tenant/root-group provisioning API remains operator-only; browser clients MUST NOT receive its migration credentials or invoke privileged internal provisioning.
9. **Policies and change evidence.** Mandatory security floors are established by accepted rules and enforced by owners, not tenant-editable switches. Organisational governance policies and procedures follow ADR-0018. Protected tenant/group/owner changes are attributable, publish authoritative events through capability-owned durable outboxes when required, and supply Audit evidence without reowning it.
10. **Independence and composition.** Identity owns tenant and group authoritative data, Authentication credentials/assurance, Authorisation decisions, Profile personal data and `iam-integration` suite coordination. Host/workflow orchestration MUST use public contracts and preserve ADR-0012's composition limits and ADR-0016's directed acyclic dependency graph; this ADR creates no standalone `tenancy`, `business` or legal-entity capability.

<a id="implementationcontract-handover-not-claimed-implemented"></a>

## Public contract requirements

Identity's public contract must document create/provision/request, describe, parent/reparent, owners/transfer, recovery/exception, revoke, close and export operations with trusted subject/tenant context, state/effective version, refusal codes and audit/outbox semantics. Cross-tenant delegated authority belongs to Authorisation's documented decision/grant boundary. The host resolves effective tenant from trusted context and never treats browser-submitted IDs as permissions. IAM integration coordinates verified handoffs without persisting duplicate principals, tenants or procedural state.

**Do not infer these APIs already exist.** Consult the owning implementation repository's root `CONTRACT.md` for the supported integration surface; record any implementation gap outside the architecture repository.

## Acceptance requirements

- Distinct group and tenant trees; reject cycles, illegal reparenting and unauthorised tenant creation.
- One person in several businesses/groups and independent tenants, no cross-tenant leakage or parent access by default.
- New active tenant has genuine verified human owner; removing last owner refused, exceptional loss becomes restricted recovery.
- An authorised single owner or multiple owners can execute permitted changes without an artificial approval requirement. Where policy requires a procedure, reject missing, stale, replayed or mismatched completion evidence and prevent unauthorised policy amendments or bypass of binding procedures.
- Fraudulent legal claimant refused/held; independently evidenced legitimate controller can contest hostile contractor without impersonation.
- Parent admin can administer permitted subscription/tenant facts without reading child private records; changing payer does not move data or ownership.
- Creator/contractor removed: no remaining privileged access, no veto on authorised export; audit preserved, legal holds enforced.
- Bootstrapping has no ordinary superuser bypass; provisioning failure and duplicate requests are safe.

## Consequences, compatibility and migration

Operationally advertise support only after the relevant Identity, Authorisation and `iam-integration` contracts and versions have been accepted. Existing tenants and groups MUST NOT be assigned invented verified human owners; any migration must check and resolve conflicting evidence and place uncertain cases in a reviewed exception state. Existing ACLs, membership and parent-group semantics do not silently change. ADR-0003/0005 group invariants remain binding. Implementation changes require separate reviewed work; this accepted decision does not establish implemented behaviour.

## Guardrails and unresolved decisions

- Identify who is authorised to verify or adjudicate claims about real-world controlling entities and governing instruments.
- Authority and duration for disputed-ownership holds, notifications and appeal.
- Tenant-parent consent and change of parent under business sale or termination.
- Minimal recovery service availability, data portability per domain and personal-data constraints.
- Concrete tenant-owner identifier and secure provisioning public contract without privilege escalation.

Resolve these in capability design and later approved contract changes; they do not justify inventing a universal legal-owner engine.

<a id="installation-architecture-supplement-29-november-2026"></a>

## Installation architecture

Apply [Installation Architecture](../architecture/installation-architecture.md). Installation ownership and Domain 2 administrative authority remain distinct from tenant ownership and Domain 3 business authority. No implicit access follows from any of them; installation recovery is separately controlled and preserves the existing tenant governance invariants.
