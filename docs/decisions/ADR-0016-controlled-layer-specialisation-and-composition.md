# ADR-0016 — Controlled Layer Specialisation and Composition

**Status:** Accepted

> **Summary:** Use public contracts by default. Reuse published configuration or Nuxt `extends` only when ownership, security and public boundaries are preserved and dependencies contain no cycles.

## The decision

1. **Contract consumption is the default.** A capability MAY require or optionally consume another capability's documented public service, port, event or data contract. The host supplies or selects the provider as required by ADR-0012. Existing dependency declarations, contract-only integration and independently owned persistence remain mandatory.
2. **Declarative specialisation is permitted.** Archetypes and technical configuration can specialise organisational types, presentation or application composition through explicit, validated extension points. Governed policies and procedure definitions establish organisational procedures under ADR-0018; technical configuration does not substitute for them. An archetype does not own Identity groups, grant permissions or substitute for an applicable domain capability.
3. **Controlled Nuxt inheritance is permitted.** A presentation layer, application composition, or another layer with a justified public extension surface MAY use Nuxt `extends` to reuse documented framework contributions. The extending layer MUST document which exported contributions it inherits and how precedence, overrides, route ownership, automatic registration and disabling behave. A Nuxt extension does not automatically make private files, database schemas, persistence adapters or undocumented configuration public.
4. **No ownership transfer.** An extending or specialising consumer MUST NOT override an authoritative capability's security checks, data invariants, persistence ownership, events/outbox ownership or access decisions. Headless cores remain independent of presentation (ADR-0009). Specialisation does not itself amend an existing public contract.
5. **Explicit graph and compatibility.** Declare every required and optional contract dependency and direct Nuxt extension edge with direction. Use the contract and manifest metadata; use a documented supplementary declaration if the schema lacks the extension field. Check the combined graph for cycles, including indirect cycles. Information flow alone is not a software dependency. Preserve actual contract requirements, including host-bound ones. Providers do not depend on consumers.
6. **Composition budget is preserved.** For each capability the ADR-0012 host budget and one-call composition obligation still apply. An extension cannot conceal extra host adapters, stores, undocumented setup or registrations. Count all host code that names the capability or is required solely to compose it. A reused presentation/application shell may expose one public composition entry point but may not silently install or initialise a capability whose prerequisites are unsatisfied.
7. **Testing and change propagation.** An extending consumer MUST prove the documented inherited behaviour, precedence, disabled-presentation mode where applicable, absence of duplicate routes/plugins, security boundaries and minimal-host composition. Integration follows the compatible baseline, change assessment and migration rules in ADR-0008. For every optional dependency, document behaviour when it is unavailable. Required dependencies must prevent affected operations when unavailable.
8. **Preserve the authority hierarchy.** A consumer cannot gain an undocumented right through Nuxt's merge semantics. Conflicting inherited definitions require explicit resolution in the consuming composition, with source capability contracts and accepted ADRs winning over convenient framework defaults.

9. **Declarative assembly is not inheritance or a reverse dependency.** A resource or event contribution does not by itself create a dependency on its consumer. Host-owned assembly may independently mount the source and the presentation consumer. Declare every actual contract requirement; do not relabel one as information exchange to conceal a cycle. Apply the [Composition Standard](../standards/composition-standard.md#communication-and-dependency-direction) for selected binding, bootstrap, synchronous call-chain and event-feedback validation.

## Mechanisms and intended uses

| Relationship | Typical use | Allowed dependency |
|---|---|---|
| Contract dependency | Warehouse consumes Inventory stock operations | Required or optional public contract, normally wired by host |
| Declarative specialisation | Greengrocer archetype specialises retail configuration | Schema-validated descriptions and published extension points |
| Nuxt `extends` | Retail application specialises a reusable presentation/composition shell | Deliberate framework inheritance with documented inherited surface |
| Integration adapter | Trustpilot connects to Reviews | Provider-neutral public interface; optional external provider |
| Resource contribution | Logging supplies native help and context identifiers to the composed Help system | Data contribution; no reverse dependency on Help merely to publish resources |
| Host-owned presentation assembly | Host mounts source screens and composed contextual Help | Host depends on selected public presentation contributions; source remains independently usable |
| Asynchronous event distribution | A subscriber receives approved committed source events | Declare actual transport/consumer contracts; publication does not require a particular subscriber |

Declarative specialisation is independent of implementation technology: published extension points MAY be evaluated by a framework-independent capability. Nuxt `extends` is available only to Nuxt implementations and does not make Nuxt a prerequisite for a capability. All specialisations retain their owner's validation, authorisation and business invariants.

Prefer composition and explicit public contracts to long inheritance chains. Nuxt `extends` is not the default mechanism for domain-to-domain integration.

## Adopting it

Controlled specialisation is optional. Do not change a completed artefact solely to introduce inheritance; independently justify and review each change.

Apply ADR-0001, ADR-0002, ADR-0008, ADR-0009, ADR-0012 and ADR-0015 alongside this decision. Preserve host composition, public-contract encapsulation, the modular-monolith default and the acyclic dependency graph.

## Guardrails

- No direct imports of another capability's private implementation.
- No hidden transitive or circular requirements.
- No bypass of server-side authorisation, assurance, tenant boundaries or privacy restrictions.
- No duplicate source-of-truth for state or lifecycle.
- A dependency required for a selected operating mode must be declared mandatory for that mode (ADR-0012 DEP-01).
- No new extension feature required of completed capabilities.
- A new extension surface is a public contract and must be documented and verified before consumers rely on it.
