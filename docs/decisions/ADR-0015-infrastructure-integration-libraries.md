# ADR-0015 — Infrastructure Integration Libraries

**Status:** Accepted

> **Summary:** A framework-independent library may provide reusable client and worker integration with an external infrastructure system. It need not be a Nuxt Layer, business capability or separate network service. Consumers retain their own rules, state and provider interfaces.

## The decision

1. **Distinct integration responsibility.** An **infrastructure integration library** is a framework-independent package that encapsulates technical integration with one external infrastructure system. It is neither a Nuxt Layer nor the stateless-format library defined by ADR-0011. It may manage client connections, SDK adaptation, operational diagnostics and worker lifecycle, but must not own business policies, domain state or business persistence.
2. **Explicit boundaries.** Capabilities retain their public contracts, business decisions, event outboxes, scheduled task handlers and any capability-owned persistence. A gateway does not create a cross-capability business registry, orchestrate business processes, provide generic service routes or become an application-level network gateway.
3. **Composition and dependencies.** Hosts or trusted server-side composition code provide infrastructure configuration and credentials. Capabilities can use a shared integration library behind their published interfaces without requiring consumers to import the library. Dependency direction remains acyclic; an integration library never imports a consuming capability's implementation. Provider-neutral structural ports from ADR-0012 remain unchanged and do not become mandatory imports.
4. **Package contract.** The library exposes deliberate compiled package exports and a standalone root `CONTRACT.md` sufficient for an independent Node.js consumer. It documents configuration, lifecycle and ownership, public functions and errors, compatibility, security and worker deployment where applicable. Independent headless consumption must not require Nuxt, Nitro, Vue, a Nuxt configuration or a `capability.json`. Its own package metadata and contract define its integration surface; it does not claim a Foundation, Platform or Domain capability classification. An optional artefact-owned Nuxt integration or presentation may coexist in the same repository and, by default, the same package under ADR-0009. Use standard Nuxt directories where applicable and an explicit optional Nuxt export, without a reverse dependency into the core. A Nuxt configuration is permitted for that contribution, not required by headless consumers. This does not create a capability manifest requirement for the integration library.
5. **Security and operations.** Validate untrusted configuration at runtime. Use trusted credentials and explicit infrastructure scopes; do not infer tenant authorisation from namespaces, task queues or other infrastructure identifiers. Keep credentials and confidential payloads out of diagnostics. The host owns provider selection, deployment and infrastructure persistence; a library may expose health and readiness but does not become the platform's logging or observability authority.
6. **Evidence and development.** Use the current accepted development `master` under ADR-0008, protected-branch pull requests and independent Node.js contract/integration/security tests. Test real provider operations and documented runtime compatibility where applicable. Record created or caused persistent storage in `STORAGE-REGISTER.md` when required by Privacy §5; a library with no storage of its own must not present the external provider's database as its own schema.

7. **Optional technical presentation.** Where justified by reuse, the artefact may supply its own read-oriented technical operations screens, typed presentation contracts and narrowly scoped optional server adapters under ADR-0009. The host supplies trusted context, authorisation, provider configuration, navigation and policy decisions; the server enforces permissions and scope. No generic network service, business action authority, private provider storage access or unredacted credentials follow from owning a screen. Host-specific views may remain host-owned. Prove independent framework-free consumption and independent optional Nuxt composition, including absence/disable behaviour, before integration.

## Adopting it

The Capability Standard and Architecture overview distinguish infrastructure integration libraries from Nuxt capability layers and ADR-0011 stateless libraries. The catalogue distinguishes infrastructure integration from domain capabilities. Under ADR-0019, an infrastructure integration package may be classified as an adapter or library according to its responsibility; its packaging and deployment remain independent. Temporal Gateway's approved conceptual adapter classification does not require repackaging. Temporal Gateway's owning `CONTRACT.md` defines its implemented Temporal integration API.

## Guardrails

- No capability may delegate its business rules, authorisation or owned persistence to an infrastructure integration library.
- A library's own API is not an amendment to ADR-0012 and does not redefine its shared structural ports.
- The ADR-0011 stateless-library category remains unchanged.
- The library is not a separately deployed service by default; workers and the external infrastructure may be deployed separately.
- Additional infrastructure libraries need a specific reuse and ownership justification, not merely convenience or a new SDK wrapper.
