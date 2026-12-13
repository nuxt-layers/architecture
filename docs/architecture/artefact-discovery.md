# Artefact discovery and composition inventory

**Status:** Approved architectural model (ARCH-01–24). Apply accepted ADRs and standards; the conceptual inventory does not establish implemented interfaces.

## Authority and inventory

The [catalogue](../catalogue.md) and [architecture index](../architecture-index.json) provide conceptual discovery, not runtime authority. Keep stable identifiers, purpose, ownership, classification, intended interfaces and relationships distinct from actual implementation, deployment, operational status and verification evidence. Actual evidence remains with its owner. Unknown evidence is not proof of absence. Changes require bounded rationale, compatibility, security and consumer impact under accepted governing rules.

## Machine-readable definition

The [Artefact Definition](../artefact-definition.md) owns descriptor profiles, compatibility and the distinction between conceptual and implemented metadata. The descriptor identifies the canonical main record; follow its specification contents to discover authoritative companion documents without a separate manifest. Contract IDs/versions, required/optional providers, stable identities and separate inheritance edges support discovery and validation, not installation or access.

## Application discovery (CD-01–08)

At build or composition time, generate a read-only, application-owned inventory. Use explicitly selected trusted package instances, versioned public metadata and validated host declarations. Apply [ADR-0012 §2b](../decisions/ADR-0012-trivial-composition.md#2b-declarative-composition) and the [Composition Standard](../standards/composition-standard.md#declarative-artefact-composition).

Check identifiers, unique contributions, supported versions, required providers and how optional dependencies behave when unavailable. Check that the combined dependency graph has no cycles (ADR-0016). Record runtime contract dependencies separately from framework inheritance, including Nuxt extension edges where applicable. Include any actual dependencies introduced by specialisation. Exchanging events or resources, or assembling an application, does not itself create a dependency on the recipient or host. Actual package imports count in the package dependency graph; required runtime contracts count in the contract dependency graph even without package imports. Do not add a persistent registry, repository scanner or package installer.

Record these states independently: defined, available, installed, selected/composed, configured/initialised, operational, enabled and authorised. Public or restricted resource publication is a separate dimension. Establish readiness from the scoped owner's confirmed prerequisites and observed health, with observation time and limitations; installation alone does not.

Evaluate permissions for each actor, action, tenant, resource and assurance at request time. Do not use a global authorised flag. Resource and configuration owners retain activation and publication authority; registration never implies tenant connection or permission.

Discovery reads and validates metadata. It cannot install code, execute untrusted declarations, expose secrets/private exports or grant access. Reusable composition tooling may register explicitly enabled public contributions after validation. The host controls navigation and placement; server-side permission checks remain mandatory.

Restrict authenticated diagnostics to redacted scoped metadata. Generate and hash the inventory once per build/deployment where possible; invalidate it on deployment change. Reuse authorised request-scoped feature queries and SSR hydration. Do not use global user state or repeated menu network calls. Support framework-independent and headless inventory consumption. Inventory inspection may work offline; runtime operations still require their declared providers. No new discovery service is required.

### Assembly inventory

Derive a checked composition plan from the inventory. Include selected instances/releases, public contract versions and entry points, required and optional bindings, enabled features, scoped resource references, contribution IDs and lifecycle order. Record unresolved requirements and optional absence explicitly. Do not publish secrets, protected resource contents or per-user decisions.

The plan drives reusable assembly; actual readiness and runtime authorisation remain distinct. Discover versioned source and resource contributions under [Information architecture](information.md), including its shared discovery requirements. Register declared, authorised read interfaces and stage resource availability separately from dependent query readiness. Domain and provider behaviour belongs to the owners. Resource contribution and host assembly create no reverse dependency by themselves. Validate actual contract and extension dependencies under ADR-0016.

## FAC-10 — Conceptual dependency evidence and validation

The catalogue and generated index identify the current conceptual graph; use the owning descriptors and public contracts. Direction is consumer → provider. Conceptual relationships are not an implementation dependency lockfile or proof of an acyclic selected host. Validate the actual selected contract, package and extension graph under ADR-0016 and the Composition Standard.

### Host-bound operation dependencies

Declare the actual providers needed for each supported operation and selected mode. Apply the responsible conceptual specifications, [Information architecture](information.md) and [Responsibility boundaries](responsibility-boundaries.md); the catalogue and generated architecture index derive the declared graph from descriptors. Protected state changes require trusted scope and access and any mandatory persistence, policy, timing and evidence providers. Refuse affected operations if required information or authority is unavailable. A host-supplied port is a dependency when its behaviour is required; independent information contribution does not create one.

### Runtime cycles and acceptance

Initial authority establishment uses separately authorised bootstrap operations; it cannot require a normal session that depends on the authority being established. Revocation and evidence receipt must not synchronously depend on their own source change; use source-owned committed events and bounded reconciliation where applicable. Distinguish mandatory durable evidence capture from independent evidence custody acknowledgement; prohibit recursive evidence or diagnostic invocation. Procedural completion and source transitions use version-bound outcomes rather than each waiting for the other's commit. Independently verifiable policy and procedural evidence may be supplied as data under the Capability Standard §9; an actual required callback to its provider counts as a dependency. Cross-owner acknowledgements and lifecycle action results are asynchronous or independently read back; deduplicate by source revision and operation identity. Event feedback loops require explicit causation, consumer-effect deduplication, bounded retries and termination conditions.

At G1, assess the intended dependencies for every supported operating mode, including dependencies conditional on enabled features. Reciprocal conceptual contract requirements require investigation: determine whether they are actual dependencies, supplied independent interfaces or information exchanges. Independent calls by a host to separate public endpoints do not themselves create dependencies between the providers. A call made by one artefact to another through a host-supplied interface is still a contract dependency when it requires the other artefact's behaviour; using HTTP or indirect routing does not remove it. Establish a feasible acyclic dependency design and safe initialisation and invocation order. An independently available data contribution does not by itself require a source service; a selected read interface that requires that service's behaviour must still be assessed as a dependency. Separate readiness ordering from contract dependency direction. Assess package imports, required runtime/initialisation dependencies, blocking wait chains and reciprocal information flows distinctly. Reciprocal business relationships and bounded asynchronous feedback do not constitute a prohibited dependency when operations are independently available and there is no actual cyclic required behaviour. Queuing or indirection alone does not resolve a cycle; establish durable ownership and termination under Persistence and the Composition Standard. Staging initialisation, supplying a host port or declaring an optional binding does not legitimise a prohibited cycle. Record unresolved material conflicts; do not approve a design that relies on a prohibited cycle, or remove a real requirement to make the graph appear acyclic.

At G2, prepare the actual contract, package and extension declarations and verification. At G3, validate the selected independent consumer (or minimal host where applicable), including actual bindings, required and optional contract versions, package imports and Nuxt inheritance. At G4, repeat the applicable checks for the selected integrated host. Reject missing mandatory providers, incompatible versions and combined dependency cycles. Check initialisation, blocking calls and event feedback separately; verify selected canonical contract versions and exact composition baseline under ADR-0008. The conceptual index alone cannot establish these results.

## Acceptance

Apply the [Composition Standard](../standards/composition-standard.md#acceptance) and the four acceptance gates in [Contributing](../../CONTRIBUTING.md). In particular demonstrate a validated, reproducible inventory and plan, provider and version resolution, distinct readiness and authorisation, safe optional absence, no duplicate registration, and independent headless consumption. Do not interpret discovery as runtime verification.

## Architectural relationships

[Application Composition](application-composition.md) consumes the validated inventory and plan. [Information architecture](information.md) governs information discovery and resource contribution. The catalogue and generated index identify software artefacts; their individual design and public contracts own specific dependency and information relationships. No manually maintained parallel relationship register is authoritative.
