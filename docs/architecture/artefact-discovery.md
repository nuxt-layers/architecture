# Artefact discovery and composition inventory

**Summary:** Discovery identifies what an application can compose, which providers it needs and whether the proposed dependencies are valid. It does not install software, grant access or establish operational readiness.

This model applies ARCH-01–24, CD-01–08, FAC-10, ADR-0012 and ADR-0016.

## Authority and inventory

The [catalogue](../catalogue.md) and [architecture index](../architecture-index.json) describe the approved conceptual architecture. They identify artefacts, their responsibilities and declared relationships.

The implementation's public metadata and contracts describe what can actually be consumed. Deployment and operational evidence establish what is available. Do not infer implementation or readiness from a conceptual descriptor, or absence from missing evidence.

## Machine-readable definition

The [Artefact Definition](../artefact-definition.md) defines the descriptor format and its conceptual and implementation profiles. Each descriptor identifies the main design record; its specification set contains the detailed requirements.

Use stable artefact, contract and contribution identifiers. Keep contract versions, dependencies and framework inheritance distinct. The inventory is derived from these declarations; it is not another source of authority.

## Application discovery (CD-01–08)

At build or composition time, read the public metadata of explicitly selected, trusted package instances. Include compatible contract versions, contributions, required and optional providers and declared resource needs.

Deduplicate identical contributions. Reject conflicting identities, incompatible contributions, unsupported versions and unsafe declarations. Resolve ambiguous providers through an explicit host choice. Do not scan unrelated packages, execute untrusted declarations or introduce a persistent discovery service.

The application owns the resulting read-only inventory. Reuse it for the selected release and invalidate it when deployment changes. Support independent, headless inspection, including offline inspection where possible.

Keep protected declarations and secrets out of public inventories. Scope diagnostic metadata and feature queries to the authorised caller. Avoid repeated discovery for each menu item or request.

### Assembly inventory

A validated composition plan identifies selected instances and releases, public entry points and versions, provider bindings, enabled features, scoped resource references, contribution identities and lifecycle order. Record unresolved requirements and optional absence.

The [Composition Standard](../standards/composition-standard.md#declarative-artefact-composition) governs how the host uses the plan. Discovery validates the declarations; it does not bind providers or activate resources itself.

Keep these states distinct:

| State | Meaning |
|---|---|
| Defined | A conceptual specification exists |
| Available | A candidate implementation can be obtained or selected |
| Installed | The implementation is present |
| Selected | The host has chosen the instance and operating mode |
| Configured and initialised | The declared settings and initialisation requirements have been applied |
| Operational | Required providers and preparation have been verified |
| Enabled | The host has permitted the feature to operate |
| Authorised | The current caller may perform a particular operation |

Public or restricted resource publication is a separate decision. Readiness must come from the responsible owner's evidence, including its observation time and limitations. Authorisation is evaluated for the current actor, action, resource, tenant and assurance; it is not a global inventory flag.

## FAC-10 — Conceptual dependency evidence and validation

### Host-bound operation dependencies

A functional dependency exists when an artefact needs another artefact's behaviour to fulfil an operation. Declare it whether the call is direct, through the host or over a network.

A dependency is required for a selected mode if that mode cannot fulfil its mandatory behaviour without it. Document what remains available when an optional provider is absent. Never remove a real dependency from the declaration to make the design appear independent.

### Information exchange

A source may publish information that another artefact consumes without requiring the consumer's functionality. Independent calls by a host to two providers do not make those providers depend on each other.

An independently available data contribution is not itself a service dependency. A read interface or callback that requires another provider's behaviour is a dependency and must be assessed as such.

### Circular dependencies

An artefact must not depend on another artefact that directly or indirectly depends on it. Apply ADR-0016 to the combined package, public contract and framework-extension graph, including selected optional dependencies.

Check initialisation order, blocking runtime calls and event feedback separately. A valid startup order does not establish a valid dependency graph. A queue, host interface or optional declaration cannot make a circular functional dependency acceptable.

Two-way business information exchange is permitted when each operation can run without a circular requirement. Apply [Persistence](persistence.md#durable-multi-owner-execution) for durable execution, duplicate effects, retries and termination. Apply [Installation Architecture](installation-architecture.md#4-installation-initialisation-and-lifecycle) for bootstrap, the Security Standard for evidence requirements and ADR-0018 for procedures. Discovery checks the resulting dependencies; those documents govern the behaviour itself.

### Runtime cycles and acceptance

Assess each supported mode and selected feature at the relevant gate:

| Gate | Evidence required |
|---|---|
| G1 | A feasible dependency model and initialisation order. Resolve reciprocal requirements as actual dependencies or independent information exchanges. |
| G2 | Actual package, contract and framework declarations, provider prerequisites and a verification specification. |
| G3 | Verify actual bindings, versions, imports and extensions in the independent consumer or minimal host. |
| G4 | Repeat applicable checks for the assembled application, including startup, blocking calls and event feedback. Verify the accepted composition baseline under ADR-0008. |

Reject missing required providers, incompatible contracts and prohibited cycles. Record unresolved material conflicts; do not approve a design that relies on them.

## Acceptance

Apply the [Composition Standard](../standards/composition-standard.md#acceptance) and the [four acceptance gates](../../CONTRIBUTING.md#four-acceptance-gates). Demonstrate reproducible inventory and plan generation, correct provider resolution, safe optional absence, conflict refusal and independent inspection. The conceptual index alone is not runtime verification.
