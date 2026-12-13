# Artefact discovery and composition inventory

**Summary:** Artefact discovery helps a host application determine which artefacts it can use, what they need in order to operate and whether they can work together. It provides the information needed to assemble an application. It does not install software, start services or grant access.

This model applies ARCH-01–24, CD-01–08, FAC-10, ADR-0012 and ADR-0016.

## Authority and inventory

The [catalogue](../catalogue.md) and [architecture index](../architecture-index.json) describe the approved design of the platform. They identify its artefacts, explain their responsibilities and show how they relate to one another.

Each implementation publishes its own contracts and supporting information. These describe what the application can actually use.

Whether an artefact is running and ready to use must be established from the deployed application. An approved design is not proof that its functionality has been implemented. Equally, a lack of evidence does not prove that the functionality is absent.

## Machine-readable definition

The [Artefact Definition](../artefact-definition.md) explains how artefacts describe themselves in a machine-readable descriptor. It defines separate formats for conceptual designs and implementations.

The conceptual descriptor identifies the main design document, from which the rest of the specification can be found.

Artefacts, public contracts and contributions must have stable identifiers so they can be recognised reliably. Record contract versions, dependencies and framework inheritance separately so that each can be checked.

The inventory is assembled from these published descriptions. It does not create or amend the contracts it describes.

## Application discovery (CD-01–08)

The host chooses which artefacts to include in its application. During the build or assembly of the application, discovery reads the public declarations of the exact package instances the host has selected and trusts.

These declarations describe what each artefact provides, the contracts and versions it supports, the services it needs and any resources it requires. They also identify optional services and contributions.

Include an identical contribution only once. Reject conflicting identifiers, incompatible contributions, unsupported versions and unsafe declarations. Where more than one provider could satisfy a requirement and the choice is ambiguous, the host must choose explicitly.

Discovery must not search unrelated packages, execute untrusted declarations or install software. It does not require a separate persistent registry or discovery service.

The resulting inventory belongs to the application and is read-only. Reuse it throughout the selected release and discard it when the deployment changes. It must be possible to inspect the inventory without running the application or using its graphical interface, and without a network connection where practicable.

Keep secrets and protected declarations out of public inventories. Make diagnostic information and queries about available features accessible only to appropriately authorised callers. Reuse the inventory rather than repeating discovery for every request or menu item.

<a id="assembly-inventory"></a>

### The composition plan

Once the declarations have been checked, discovery prepares a plan that explains how the application is to be assembled. The plan identifies:

- the selected artefact instances and releases;
- the public entry points and contract versions the application will use;
- which providers will fulfil each dependency;
- the selected features, contributions and resource references, including their permitted scope;
- the order in which artefacts must be prepared, started and stopped;
- any outstanding requirements or optional providers that are unavailable.

The [Composition Standard](../standards/composition-standard.md#declarative-artefact-composition) governs how the host uses this plan. Discovery prepares the plan but does not connect providers or activate resources.

### Availability, readiness and access

An artefact can exist without being installed, be installed without being ready to use, or be ready to use without being accessible to a particular person. These are different conditions and must be recorded separately.

| State | Meaning |
|---|---|
| Defined | A conceptual specification exists. |
| Available | An implementation can be obtained or selected. |
| Installed | The implementation is present. |
| Selected | The host has chosen an instance and the way it will be used. |
| Configured and initialised | Its settings have been applied and its required initialisation has been completed. |
| Operational | Its required providers and preparations have been verified. |
| Enabled | The host has permitted the feature to operate. |
| Authorised | The current caller has permission to perform a particular operation. |

Readiness must be established from evidence supplied by the responsible owner. Record when that evidence was obtained and any limitations it has.

Whether a resource may be made public or must remain restricted is a separate decision. Authorisation must be determined for the current caller, action, resource, tenant and level of identity assurance. It cannot be represented by a single permission flag for the whole inventory.

<a id="fac-10--conceptual-dependency-evidence-and-validation"></a>

## Dependencies (FAC-10)

<a id="host-bound-operation-dependencies"></a>

### Identifying dependencies

An artefact depends on another artefact when it needs that artefact to perform part of its work. The dependency exists whether the two communicate directly, through an interface supplied by the host or over a network.

Declare every such dependency, including the direction in which it operates. For example, if A requires a service from B, A depends on B.

A provider is mandatory whenever the functionality selected by the host cannot work as specified without it. An optional provider is one whose absence does not prevent the selected functionality from meeting its mandatory requirements. Document what remains available without each optional provider.

A dependency must not be omitted or described as optional merely to make an artefact appear independent.

### Information exchange

Artefacts can exchange information without depending on each other's functionality.

For example, if A publishes a set of records and B reads them, A does not necessarily need B in order to publish those records. If B can read the published records independently, it does not necessarily need A to be running either.

However, if B must call A to obtain the information or ask it to perform an operation, B depends on A. The fact that the host supplies the interface through which B makes the call does not remove that dependency.

Similarly, if the host calls two artefacts independently, neither artefact depends on the other merely because the host uses both.

### Circular dependencies

A circular dependency exists when an artefact requires another artefact that, directly or through a chain of other artefacts, requires the first. For example, if A requires B and B requires C, C must not also require A.

ADR-0016 prohibits circular dependencies. Consider package imports, public contract dependencies and framework inheritance together. Include dependencies introduced by any selected optional feature.

Changing the way artefacts communicate does not remove the underlying dependency. Introducing a queue or a host interface, changing the start-up order or marking a requirement as optional cannot make a circular dependency acceptable.

### How dependencies affect the running application

A valid list of dependencies is necessary, but it does not by itself establish that the application will operate correctly. Consider three further questions:

- Can each artefact complete its initialisation using the services that are available at that point? Establish an order in which the necessary providers are ready before their consumers need them.
- When an artefact calls another artefact and waits for a result, can both complete their work without waiting indefinitely for each other?
- If an artefact responds to an event by publishing another event, could the resulting sequence repeat indefinitely or cause the same business action to be performed more than once?

Artefacts may exchange information in both directions, including through events, as long as they do not introduce a circular dependency. Each operation must be able to complete without relying on another operation that is waiting for it.

The detailed operating requirements belong to the relevant governing documents. Apply [Persistence](persistence.md#durable-multi-owner-execution) to recoverable work, repeated delivery, retries and event sequences; [Installation Architecture](installation-architecture.md#4-installation-initialisation-and-lifecycle) to establishing the first installation authority; the Security Standard to required evidence; and ADR-0018 to required procedures. Discovery identifies and checks the dependencies that arise from these requirements.

<a id="runtime-cycles-and-acceptance"></a>

### Assessing dependencies throughout development

The dependency assessment becomes more specific as the artefact moves from design to implementation and integration. Apply it to every supported way of using the artefact, including its selected optional features.

| Gate | What must be established |
|---|---|
| G1 — Conceptual design acceptance | Identify the intended dependencies and establish that the artefacts can be assembled and started without circular requirements. Where two artefacts appear to depend on each other, determine whether they actually require each other's functionality or merely exchange information. |
| G2 — Implementation completion | Identify the actual package imports, public contracts, framework extensions and required providers. Define how these will be verified. |
| G3 — Independent artefact acceptance | Verify the actual provider connections, contract versions, package imports and framework extensions in the independent consumer or minimal host, as applicable. |
| G4 — Integrated application acceptance | Repeat the applicable checks in the assembled application. Verify initialisation, calls that wait for results and event sequences. Confirm that the application uses compatible contract versions and the accepted combination of dependency revisions under ADR-0008. |

Reject missing mandatory providers, incompatible contracts and circular dependencies. Record material conflicts that remain unresolved. Do not approve a design until these conflicts have been resolved.

## Acceptance

Apply the [Composition Standard](../standards/composition-standard.md#acceptance) and the [four acceptance gates](../../CONTRIBUTING.md#four-acceptance-gates).

Demonstrate that discovery produces the same inventory and composition plan from the same declarations, identifies the correct providers and refuses conflicting or incompatible declarations. Show that unavailable optional providers are handled as documented and that the inventory can be inspected independently.

The conceptual architecture index helps identify the intended relationships. It does not prove that those relationships work in an implemented application.
