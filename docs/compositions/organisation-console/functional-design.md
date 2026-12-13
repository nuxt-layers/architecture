# Organisation Console — Functional design

## Archetype composition

OM-D01–06 and OC-01: Console owns reusable release-versioned declarative composition definitions and their framework-independent validation. No separately installed model service, arbitrary executable definition code, tenant-authored durable publication catalogue, second dashboard, shadow IAM graph or independent database is introduced. Office and other organisational specialisations reuse common validation and workspace assembly through the published composition contract and may contribute their own definitions; the host selects compatible contributions. An organisation may choose and override permitted settings through Configuration; no template grants access, entitlement, actual appointment, legal status or enablement.

| Model | Meaning and lifecycle |
|---|---|
| ArchetypeDefinition | Namespaced stable ID, release/version, schema/dialect, label/message references, typed structural fields and constraints, optional position and relationship types, requested role/feature profiles, proposed defaults, provenance and compatibility. Source contribution owns its content; Console owns common composition shape and validation. |
| DefinitionRevision | Immutable release-bound version/digest, source, applicability/effective interval if declared, withdrawal/retirement and compatibility. Retain authorised provenance; no runtime publication state or separate durable master. |
| PositionType and RelationshipType | Declarative names, allowed endpoint types, direction and structural constraints only; no actual position assignment, reporting relation or access inheritance. Use Job for authoritative organisational position definitions, including employed and non-employed positions; archetype types are not position records. |
| SelectionProposal | Definition/version, applicable target scope, proposed modules/defaults, unmet prerequisites and warnings; transient, never applied state. |
| MigrationPreview | Old/new version, compatibility, affected setting/reference categories, required owner actions, conflicts and limitations; transient, no automatic mutation. |
| EffectiveSelection | Configuration-owned selected definition reference/version and approved overrides, scope and revision; Console reads through public contract. |

Validate schema, types, references, contribution identity, duplicate/conflicting declarations, permitted modules, compatibility and bounded complexity. Reject untrusted code, unsafe remote references, prototype pollution, recursive/excessive structures and unsupported dialects. Resolve selected release definitions deterministically; missing, withdrawn or incompatible definitions give explicit unavailable/conflict status and do not silently replace an applied version. Use canonical public schema and typed definitions under Information architecture. JSON Schema 2020-12 and permissively licensed Ajv are candidate validation foundations; preserve licence/security qualification. No external provider or datastore is essential for pure validation.

Preview proposed composition and distinguish requested capability, entitled, installed, provisioned, enabled, ready and authorised states using applicable source evidence. Unknown is not enabled. Role and position hints remain suggestions. Host selects and binds actual compatible providers; no duplicate owner rules. Apply effective selections only through Configuration's authorised operation with expected revision and idempotency. Recheck applicable policy/procedural conditions and domain preconditions at the responsible owner. Migration requires impact preview, authorised owner actions, explicit compatible version selection and recoverable outcomes. No silent changes, cross-owner writes or rollback assumptions. Configuration owns its own committed events and evidence; Console may produce accountable evidence for its own protected access or composition action, not fabricated publication events. Source owners retain original authoritative facts.

Use bounded batching and concurrent independent reads, minimise sensitive disclosure and distinguish pending, accepted, completed, refused and unknown outcomes. No optional section, Logging or Reporting outage blocks unrelated operations; required authority or policy evidence fails closed. Clear scope-bound presentation state on context change and reject late responses. Preserve historical version references where lawful and qualify missing source evidence. Apply governing lifecycle, dependency and security requirements.

## Archetype public interfaces

Conceptual operations, not implemented export names. Retained OM identifiers describe applicable semantics; durable Model-only operations are explicitly excluded.

| ID | Operation / information | Result and constraints |
|---|---|---|
| OM-I01 / OM-O02 | Validate definition or proposed contribution | Bounded structural and compatibility results, safe field diagnostics; no live provider needed for pure validation. |
| OM-O01 / OM-O04 / OM-O07 | Resolve, list or export selected release definitions and type vocabulary | Version/digest, provenance, scope, applicability and compatibility; no actual group or appointment records. Protect non-public contribution disclosure. |
| OM-I03 / OM-I04 | Resolve trusted organisation context and effective selection | Identity owns actual context; Configuration owns selected version and overrides. Unknown protected context refuses affected operation. |
| OM-I05 / OM-I06 / OM-O03 | Preview role/feature/default proposals | Authorisation, Subscription, host and source facts independently qualify suggestions; no grant or provisioning. |
| OM-I07 | Obtain applicable legal/privacy/verification constraints where required | Qualified owner evidence only; no independent legal decision. |
| OM-I08 / OM-O05 | Preview migration and forward authorised selection/change intent | Configuration or relevant owner validates and commits; preserve pending/unknown and status reference. |
| OM-I02 / OM-O06 | Definition publication and committed lifecycle events | No Console-owned durable publication operation or outbox. Release contribution activation follows host release selection; effective setting events belong to Configuration. |

Pure validation must be independently consumable without GUI or IAM; protected workspace, applied configuration and selected features require their actual contracts. No arbitrary universal request envelope. Use stable revision and operation identity, authorised scope and provenance where applicable. Source owner validates direct commands, not Console presentation.

## Acceptance conditions

Demonstrate valid/invalid bounded definitions, hostile schema refusal, deterministic release resolution, compatibility and migration preview, missing/withdrawn versions, no silent replacement or unauthorised scope disclosure, independently usable validation, Office contribution without duplicate organisational dashboard logic, and Configuration-owned selection with actual version and outcome. Verify suggested roles/features never confer grants or entitlements; actual domain appointments and records remain outside Console. Verify direct owner command enforcement, stale revisions, idempotent retry, uncertainty, optional-section failure and no fabricated publication events. G3 verifies reusable composition contract and applicable dependencies; G4 verifies representative authorised host, selected archetype, source-backed actions, context switching, accessibility and end-to-end performance under governing requirements. No operational acceptance is asserted.
