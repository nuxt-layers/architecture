# Common artefact schema

The conceptual descriptor follows the adopted common schema. Existing implementation and legacy profiles remain supported until a separately approved compatibility migration. The existing `capability.json` requirement is unchanged; its shape is defined below.

Only the six software artefact types have conceptual descriptors. Architecture and infrastructure specifications remain outside the descriptor inventory. See the [Artefact Definition](../docs/artefact-definition.md) for descriptor meaning, design requirements and the distinction between conceptual and actual dependencies. The generated [architecture index](../docs/architecture-index.json) is derived from descriptors; do not edit it manually.

## Repository checks

These checks establish different properties. Arrange execution in CI or the project owner's environment under the [development protocol](../CONTRIBUTING.md#5-prepare-independent-verification).

| Check | What it establishes |
|---|---|
| JSON Schema | Validate each changed descriptor against [artefact.schema.json](artefact.schema.json) using a validator supporting Draft 2020-12. For changes to the common schema, validate the affected descriptor inventory and supported examples/profiles. |
| Index and relationships | The index checker validates catalogue consistency, identifiers, design paths, interface references, accepted ADR references, selected relationship constraints and the generated output. It is not a complete JSON Schema validator or proof of actual runtime acyclicity. |
| Markdown | Check Markdown headings, local file targets and the external-link policy using the repository script. Inspect changed section links and document references as well; the script does not verify link fragments or external source availability. |

Use the accepted development Node.js version under ADR-0013 and Python 3 for the Markdown script. From the repository root, regenerate the index when its contents change:

```text
node scripts/architecture-index.mjs --write
```

Then check the applicable repository state:

```text
node scripts/architecture-index.mjs --check
python scripts/check_markdown.py
```

The index checker uses the local governing ADR directory by default. Supply `--governing-root <path>` only when explicitly using another checkout of the governing repository. The [legacy example](artefact.example.json) and [conceptual descriptor example](../docs/libraries/rich-text/artefact.json) illustrate the supported profiles. Record the schema validator and its result separately; no new universal package toolchain is required for conceptual discovery. Implementation compatibility and actual dependency checks remain separate.

## Capability manifest and toolchain record

Under the [Capability Standard](../docs/standards/capability-standard.md#4-manifest-and-discoverability), a Nuxt capability layer's root `capability.json` validates against the [capability manifest schema](capability.schema.json). Under [ADR-0013](../docs/decisions/ADR-0013-development-toolchain-baseline.md), a root `toolchain.json` validates against the [toolchain record schema](toolchain.schema.json). The capability manifest is distinct from the conceptual descriptor in `artefact.schema.json`. Development Tools remains the toolchain version authority; the schema checks shape only. A repository adopts these schemas when it next changes the declaration; existing files are not migrated in bulk.

## Infrastructure resource requirements

Applicable implementation repositories publish a root `infrastructure-requirements.json` against the [requirements schema](infrastructure-requirements.schema.json); see the [example](infrastructure-requirements.example.json). An artefact that requires no infrastructure need not publish the file; where it does, for example to state this to tools, `requirements` is an empty list. This does not migrate existing descriptor profiles. Use a unique requirement ID per artefact, provider-independent resource type, documented port in the public contract, compatibility constraints, required or optional status and safe failure behaviour. Explain behaviour when an optional resource is unavailable. Check unique IDs and consistency with the actual contract. A resource essential to a selected feature is required for that operating mode. Hosts resolve requirements against the selected environment in the canonical infrastructure catalogue. Do not put credentials, concrete endpoints or readiness claims in the requirements file. Apply ADR-0012 DEP-01–08.
