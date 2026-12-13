# Information architecture

**Summary:** Every piece of authoritative information has one owner. Artefacts can share information by agreeing on what it means, how it is exchanged and how it may be used, without taking over each other's responsibilities.

Apply ADR-0022, [Persistence](persistence.md) and the Security and Privacy Standards.

## Ownership and common models

The artefact that owns a piece of information is responsible for its accuracy and meaning. It decides how the information is validated, approved, accessed, corrected, retained and withdrawn.

Other artefacts may keep copies of that information for their own authorised purposes, such as searching or reporting. These are derived copies, not alternative sources of truth. It must be possible to identify their source, rebuild them or erase them without changing the original information or its ownership.

When several artefacts need to exchange the same kind of information, they must use a common definition. This allows them to understand each other without having to store their information in the same way.

The designated owner defines the meaning and structure of the information exchanged. [Responsibility boundaries](responsibility-boundaries.md#shared-information-and-consumption-authorities) identifies the approved owners.

The following table describes the information that artefacts need to understand in common. It does not prescribe database tables or particular field names.

| Information | What the shared definition needs to convey |
|---|---|
| Native guidance and interface messages | Which artefact supplies the resource, its stable topic, context or message key, release, language and locale, revision, safe content and intended access. Messages also define the types of any parameters they accept. |
| Information supplied for discovery | The source and resource identifiers, revision, fields permitted for discovery, access restrictions, language, origin and rules for updating or withdrawing the information. |
| Metadata | The vocabulary and its version, the identity of the term used, its attribution and the scope in which it applies. |
| Events | Which artefact issued the event, its identity and type, the committed source revision, its relationship to the originating activity and the approved facts being communicated. |
| Assets | A stable reference, ownership, media type, classification and scope. |
| Errors | The originating artefact's error code and category, message key, what may safely be disclosed and whether the operation's outcome is known. |
| Diagnostics, evidence and telemetry | Technical diagnostic records, accountable evidence of activity, measurements and traces of execution. These serve different purposes and must remain distinct. |
| Caller and access | The trusted identity making a request, the service performing the work, applicable scope, any delegated authority, identity assurance, the access decision and its validity. |
| Time | The instant, local date, time zone, applicable period and the origin of the time information, as appropriate. |
| Policy and procedure | The relevant rule and procedure revisions, scope, facts, conditions, completion and validity. These do not themselves confer authority or establish that the business operation has taken place. |
| Operation results, paging and quantities | The identity and certainty of an operation's result, how to obtain further results in bounded batches, whether the results are complete, and explicit units and precision for quantities. |

The owner's public contract defines the precise fields, their types, how many values are permitted, validation rules and limits. Common definitions must not become a universal data package, a shared business database schema or a central service for creating, reading, updating and deleting records.

## Shared interoperability semantics (FAC-06, FAC-11)

Artefacts must agree not only on the structure of the information they exchange, but also on what it means and how it should be interpreted. The applicable public interface definitions in ADR-0012 take precedence.

### Identity and authority

Distinguish the person or service that initiates an operation from the service that carries it out. Retain any delegated authority, the level of identity assurance established and how recently it was established.

Use identifiers issued by the responsible owner. Treat them as opaque: their meaning must not be inferred from their format. Include the relevant type, scope, revision and disclosure restrictions when exchanging references.

A reference to a real-world person or organisation, a digital identity and a personal profile are not interchangeable. Never accept an assertion of authority from an untrusted client as proof of permission.

### Money and quantities

Represent money and measured quantities exactly using decimal values, with an explicit currency or unit. Define the precision, number of decimal places and applicable rounding rule and version.

A quantity does not establish how it should be converted, charged or recognised in the accounts. Nor does payment status establish entitlement. These decisions remain with their responsible owners.

### Time

Distinguish a particular instant from a local calendar date and its time zone. Also distinguish when a fact applies, when it was observed and when it was recorded.

Define whether the start and end of a time interval are included. Use the designated time contract to interpret ambiguous or non-existent local times, such as those arising when the clocks change.

### Commands and their results

Give each operation a stable reference. Where repeating an operation could have consequences, use an idempotency reference so that a repeated request cannot accidentally perform the same action twice. Record the expected revision and a digest of the request where these are needed to establish what was requested.

Distinguish between a request being accepted, rejected or pending, and an operation being committed, partially completed or having an unknown outcome.

If the outcome of an operation is uncertain, establish what happened to the original operation before repeating an action that could have a further effect.

### Events

An event identifies its originating artefact, its type and version, applicable scope and source revision. Record when the event took effect, when it was recorded, which activity it belongs to, what caused it and the minimum evidence needed by its recipients.

When a change must be communicated reliably to other artefacts, apply the Security Standard's transactional outbox rules. The source records the event and the corresponding change together so that the event is not lost if delivery is interrupted.

Distinguish confirmation that a message has been accepted for delivery from confirmation that the receiving artefact has acted on it. Neither should be mistaken for the other's outcome.

### Errors

An error identifies the artefact that produced it and provides a safe error code, category, message and indication of whether the operation's outcome is known.

A common error representation helps callers interpret the error. It does not decide whether an operation should be retried or reversed, or whether the underlying business operation succeeded.

### Origin, validity and disclosure

Information must retain enough detail to establish where it came from, which authority supplied it, when it was observed, whether it is still valid and how complete it is. Retain the applicable policy revision, purpose and intended audience.

Identify stale or unknown information as such. A recipient must apply the relevant disclosure restrictions rather than assume that receiving a reference also conveys permission or authority.

<a id="fac-06--consumption-evidence"></a>

### FAC-06 — Measuring and accounting for resource use

The owner of a resource measures its use and is responsible for correcting those measurements. The entitlement owner defines allowances, the charging owner assesses charges and the reporting owner produces analytical results. Their approved responsibilities are set out in [Responsibility boundaries](responsibility-boundaries.md#shared-information-and-consumption-authorities).

A measurement must identify the resource, its source and the measurement itself. It must state what is being measured, the version of that definition, the exact quantity and its unit.

Different kinds of measurement must not be confused. A counter records a running total, a delta records a change, a duration records elapsed time and a snapshot records a value at a particular point. Define how measurements are converted and rounded, and how resets are recognised.

Record the period to which the measurement applies, normally including its start and excluding its end. Include the relevant time zone, observation and recording times, tenant, beneficiary or allocation reference, and authorised purpose.

Identify the supporting evidence, the extent of the measurement's coverage and whether it is provisional, confirmed or unknown. A correction must identify the exact earlier revision being corrected.

A recipient records whether it has received a particular revision of the measurement, separately from any business decision based on it. It must handle duplicate measurements, late arrivals, counter resets, gaps in coverage and corrections.

Recording usage neither reserves capacity nor establishes a charge. The resource owner controls any applicable capacity restrictions. An outdated allowance must not be used to authorise a new allocation.

Missing measurements must not be treated as zero usage. Avoid retaining unnecessary details of an individual's activity.

Acceptance must demonstrate that repeated delivery cannot cause a duplicate charge, that corrections preserve the history of earlier measurements, that incompatible units are rejected and that tenant boundaries are respected.

There is no need for a central metering service or a duplicate usage ledger.

<a id="cross-owner-exchange-semantics"></a>

### Using information supplied by another owner

Information provided by one artefact may inform another artefact's decision, but it does not make that decision on its behalf.

For example, a planned assignment does not prove that a person attended. Evidence of a payment does not determine how it is recognised in the accounts. Approval of a procedure does not mean that the approved business operation has been carried out.

Each recipient applies its own authorised rules and preserves the source revision and any limitations on the information received. Evidence alone must not be treated as proof of membership, contractual agreement, an award, permission to publish, access rights or automatic revocation.

Each owner applies relevant legal duties, rights, restrictions and legal holds to the information and operations for which it is responsible. Report whether the action has completed, is blocked, is partially complete or has an unknown outcome.

Verify that the artefacts interpret exchanged information consistently, and that their public contracts work together, at the applicable acceptance gates.

<a id="canonical-public-contracts"></a>

## Common public contract definitions

When several artefacts use the same information or public interface, there must be one authoritative definition. Agree what the contract means, the conditions that must always hold, what constitutes valid input, how versions remain compatible and what happens when an operation fails before implementing it.

Publish a versioned, machine-readable definition where applicable. Use schemas for data that can be serialised, public types and function signatures for callable interfaces, and protocol definitions for external communication. Choose a suitable form for the contract rather than requiring every contract to use the same schema language.

Where the format supports it, generate types, runtime validation, documentation and verification fixtures from the authoritative definition in a repeatable way. Where generation is not possible, verify that the separate representations agree.

Retain a self-contained public contract that a person can read, together with public exports that consumers can use independently.

Declare the versions supported and the rules governing their meaning. Two implementations are not necessarily compatible simply because their types or schemas match. Demonstrate correct behaviour between independent providers and consumers, including valid requests, invalid requests, version compatibility and failure cases.

Prevent separately maintained copies of the same definition from becoming incompatible.

A small public contract package may be used where it offers a clear benefit. Its definitions must not depend on a provider's private state or software development kit. Avoid importing an implementation merely to obtain its types. Apply ADR-0008 and ADR-0016 to version selection and dependencies.

A universal shared runtime package or service registry is not required.

## Resource contributions and activation

Artefacts may provide resources for use elsewhere in the application, such as their own user help and interface messages. The source artefact retains ownership of these files. The host may contribute its own resources in the same way.

Select resources from the exact package releases in use or from approved providers that protect access to them. Follow ADR-0011 and the [Composition Standard](../standards/composition-standard.md#public-resource-contributions).

The artefact that consumes the resources validates their structure, identity, origin, language, access restrictions and compatibility. Use stable identifiers and revisions to recognise what has been added, changed or removed.

Prepare and validate the complete set of resources for the selected release before making it available. A failed or incomplete replacement must not displace a valid set.

Keep each compiled or stored representation associated with the application release to which it belongs. Returning to an earlier release must not restore access that has since been revoked or resources that have since been suppressed or withdrawn.

Protected resources must not be included in public distributions, browser bundles or public caches.

A consumer may compile or store its own representation of the resources where the need is justified. This does not give it editorial authority over the originals. For resources that change infrequently, use caching where beneficial rather than querying a store for every static label.

Independently managed publications and translation workflows remain with their designated owners. Apply [Application composition](application-composition.md#declarative-contributions-and-activation) to determine whether the arrangement creates a dependency between artefacts.

<a id="published-information-exchange"></a>

## Exchanging information through public contracts

By default, artefacts exchange information through public typed interfaces. HTTP, approved read-only database interfaces and asynchronous message delivery may also be used where appropriate. Database access must follow [Persistence](persistence.md#published-database-read-interfaces).

A published information contract must explain:

- who owns the information, the contract version and the structure of the data;
- which fields may be supplied, for what purpose and within which scope;
- the applicable access and usage rights;
- how a recipient obtains a consistent snapshot and learns about later changes or withdrawals;
- how readiness is established and what happens if the interface fails.

Access to a connection or knowledge of a public declaration does not itself confer permission to read or disclose information.

Where information changes over time and a recipient needs to keep its own copy up to date, the source must provide consistent snapshots in bounded batches. It must also identify the point up to which changes have been committed, so that the recipient can continue from that point without losing updates.

Publish required changes through the source owner's transactional outbox in accordance with Security Standard §16.5. For resources distributed as part of a release, reconcile the resources when the application is deployed rather than generating an unnecessary event for every file.

Each recipient is responsible for recording its progress, retrying failed work, handling repeated deliveries and recovering after interruption. The host must not implement owner-specific domain mappings. A central ingestion service is not required.

<a id="shared-discovery-and-derived-retrieval"></a>

## Shared search and discovery

Source artefacts retain responsibility for authoritative queries, operational filtering and deciding which information may be disclosed. They also decide whether a caller may retrieve the full details of a record or perform an action on it.

The designated shared discovery owner under ADR-0022 provides the reusable discovery contract. It defines how source artefacts supply approved information for searching and how consumers request and receive search results.

An artefact that requires reusable free-text search in its selected operating mode must use this public contract. Finding an exact known record, resolving a contextual reference or browsing a source's own information may work independently. Do not build another general-purpose search implementation merely to avoid a dependency.

A source supplies only the information approved for discovery. This is a projection: a deliberately limited representation of the source information. It includes the source identity and revision, searchable fields and attributes, language, access restrictions, rights and the rules for handling changes and withdrawal.

Prefer transferring information in bounded batches and maintaining derived search indexes where justified, rather than querying every source each time someone searches. Do not automatically make specialist diagnostic records, accountable evidence or other private records available for general discovery.

Apply Security Standard §16.3 before selecting search candidates or disclosing results. When a caller opens the source record or requests an action, recheck the appropriate permissions through its responsible owner.

Explain how current and complete the results are, where they came from and any uncertainty. An unavailable source does not mean that the source contains no matching information.

The designated owner's specification defines how information is ingested, how results are ranked and what performance is required.

<a id="cross-owner-information-lifecycle"></a>

## Keeping shared information up to date

An owner publishes applicable changes when information is created, corrected, superseded, restricted, withdrawn or erased. Recipients must update their own copies within documented time limits, preserving the source, revision and history required by their responsibilities.

A reference to another owner's record is not permission to delete that record. Each owner applies retention requirements, legal holds and erasure obligations to the information it holds.

Where required, track actions that have not completed or whose outcome remains uncertain. Delivery of an instruction does not prove that the recipient has carried it out.

After a restore, reapply current access restrictions and information lifecycle obligations before using restored information.

## Acceptance

Demonstrate that independent providers and consumers can exchange approved information through compatible public definitions and interpret it consistently.

Verify that selected resources are activated correctly, that current access restrictions are enforced and that corrections, withdrawal and erasure are handled correctly. Demonstrate safe behaviour when operations fail and when services or information are recovered.

Measure the cost of receiving and processing information, resource consumption and response times against justified targets.

Apply the relevant acceptance gates. Approval of the information architecture does not establish that a particular schema or implementation is complete.
