# Contributing

Nuxt Layers is an experimental, AI-driven, specification-led open-source engineering initiative. AI performs engineering under human direction; the project owner retains authority for scope, architectural decisions, risk acceptance, merges and releases. Human and AI contributions meet the same standards. Multiple assistants do not, by themselves, constitute independent verification.

This protocol applies to maintained artefacts and independent consumer and integration repositories adopting the architecture. It describes development process, not a new source of architectural authority. Follow the document hierarchy in [README.md](README.md), accepted ADRs and applicable standards.

Before any machine-assisted development, retrieve and apply [ADR-0021 — Outcome-directed machine-assisted development](docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md). It governs objective persistence, execution, drift correction and justified termination alongside this protocol. Follow the root [machine-facing instructions](AGENTS.md).

## Development request

A task may be initiated with:

> Working architecture repository: `nuxt-layers/architecture`
>
> Target artefact: `scheduler`
>
> Task: Implement the approved conceptual design.
>
> Apply the governing development protocol, retrieve the applicable architectural context and public contracts, establish the current implementation baseline and proceed within the approved architectural boundaries.

The artefact ID selects the approved design, not a package, deployment or permission. The task determines the authorised change scope. An implementation request invokes the whole protocol, including applicable verification preparation, documentation, acceptance and integration; the owner need not repeat these obligations in the prompt. It does not authorise merges or architectural changes.

## Development protocol

### Four acceptance gates

Apply the following cumulative gates to every artefact and its applicable operating modes. They distinguish deliverables and evidence, not mandatory separate interactions. The owner determines the authorised scope and accepts the applicable gates; an earlier gate is not evidence of a later one.

| Gate | Entry condition | Required outcome and evidence | Progression |
|---|---|---|---|
| G1 — Conceptual design acceptance | Current governing requirements, intended scope and available design/implementation evidence established. | Complete the [Artefact Definition completeness criteria](docs/artefact-definition.md#conceptual-design-completeness-criteria) (CDC-01–38); reconcile the canonical design, descriptor and index; resolve material design decisions; obtain owner acceptance through the protected architecture PR. | Accepted design authorises build-out within the agreed scope. |
| G2 — Implementation completion | G1 accepted; current implementation, public contracts, dependencies and applicable resources established. | Implement all agreed behaviour, including applicable presentation, help, messages, configuration, permissions, errors, persistence and lifecycle. Preserve encapsulation and required dependencies. Reconcile actual public contracts, package declarations, technical specifications, storage register and required distributable outputs with the code. Map every applicable requirement to implementation and prepared verification; no placeholders, unauthorised deviations or unfinished required functionality. | Complete implementation candidate is eligible for independent verification; code inspection alone does not establish functional compliance. |
| G3 — Independent artefact acceptance | G2 complete for the candidate and conforming required providers available. | Execute and assess applicable build, type, static, unit, contract, security, functional, real-provider, failure/recovery, performance and presentation checks. Demonstrate independent consumption from root CONTRACT.md alone, supported modes, applicable composition ceiling and visual acceptance. Use a dedicated independent consumer/minimal host where applicable, or direct public consumption for a library. Record exact candidate and provider revisions, measured evidence, coverage and owner acceptance. | Independently accepted artefact is eligible for integration into consuming host applications. |
| G4 — Integrated application acceptance | G3 accepted for the artefact and its applicable dependencies; target host scope and accepted provider revisions established. | Integrate through published contracts; verify actual provider bindings, declarative contributions, applicable IAM, Audit, Logging, Help, internationalisation, cross-artefact events and complete user journeys, including negative paths, tenant isolation, recovery, accessibility and upgrade independence. Exercise real source operations rather than fixtures alone; measure actual composition cost. Record exact host/dependency revisions, results and owner acceptance under the [Composition Standard](docs/standards/composition-standard.md#acceptance). | Integrated acceptance applies only to the verified host composition and operating modes. Production readiness and release remain separate. |

Verification preparation and isolated candidate integration experiments may proceed in parallel where authorised, but do not substitute for independent acceptance or prematurely activate an unaccepted artefact in the reference or operational host. A candidate pin is permitted only under §5; final affected-host acceptance uses accepted upstream revisions under ADR-0008. Existing accepted evidence may be reused when its scope, revision, dependencies and conditions remain valid; re-evaluate affected gates when those inputs change. Do not require unnecessary repeated tests or approvals for unchanged evidence.

Use the existing requirement-to-evidence mapping and owning PRs or designated acceptance records, not a new progress register. For each applicable gate record the agreed scope, exact revision(s), criterion, evidence reference, disposition and outstanding action/owner. For G1 use the Artefact Definition dispositions. For G2 distinguish Complete, Incomplete and Not Applicable. For G3 and G4 distinguish Passed, Failed, Pending, Not Run and Not Applicable. Justify every Not Applicable disposition; missing functionality, unavailable required providers or unexecuted verification are not non-applicability. A gate is accepted only when all required conditions are satisfied and owner acceptance is recorded; partial delivery does not waive outstanding conditions. A gate may be Not Applicable only where the agreed artefact purpose and scope genuinely exclude that stage (for example, no intended host integration); record the reason, not a pass. No scope limitation removes mandatory governing requirements.

The existing development protocol below governs execution within these gates. Tests and builds are executed by CI or the project owner's local environment under §5; the gates do not authorise AI execution or a protected merge.

### Coordinated execution stages

Target six coherent stages, not six separate interactions:

1. Establish the accepted architecture, contract, repository and dependency baselines (§§1–3).
2. Consolidate implementation, affected consumer changes and verification preparation (§4).
3. Establish remote dependency readiness and applicable quality evidence (§5).
4. Undertake one consolidated local acceptance pass for checks requiring the owner's environment, including manual presentation approval where applicable (§5).
5. Complete protected-branch review and merge in dependency order; reconcile canonical dependency revisions and verify affected consumers (§6).
6. Complete repository housekeeping and confirm the completion gate (§6).

This is a productivity target, not a fixed interaction limit or permission to omit checks. Prepare related stages together and reuse valid evidence; do not require a separate handover for each stage. Apply §7 whenever evidence requires an architectural correction. Complete the largest safe, coherent batch per interaction; do not stop after planning when authorised implementation can proceed. Ask for a decision only when a genuine blocker, scope change or owner-reserved decision requires it. Continue unaffected work and report actual changes, evidence and remaining blockers rather than repeatedly listing intentions.

For conceptual design creation or substantive review, apply G1 and its referenced completeness criteria. Preserve the full criterion assessment in the architecture PR; no implementation verification claim follows from conceptual acceptance.

### 1. Establish current baselines

- Retrieve and record the current accepted architecture `master` commit. Resolve the target in [the architecture index](docs/architecture-index.json); check its canonical ID, kind, classification, descriptor and design record. Resolve ambiguity before making ownership or implementation assumptions.
- Identify the owning implementation repository, if one exists; verify its current accepted `master`, relevant open work, branch policies, existing public contract, implementation metadata, technical specifications, tests and CI configuration. If no implementation exists, record that fact and follow the applicable repository provisioning and owner acceptance process.
- Establish the actual implementation and dependency baseline from repository evidence. Do not infer available packages, exports, configuration, dependencies or operational readiness from conceptual descriptors. Preserve unrelated work. Record exact revisions and material assumptions in the implementation PR or owner-specific plan, not the architecture repository. Establish the accepted canonical toolchain from `nuxt-layers-test/development-tools` under ADR-0013, using the application-test-template as the reference integration consumer; distinguish accepted compatible releases from merely latest published releases. Verify the effective branch protection and exact required check contexts where accessible. Identify superseded or overlapping PRs before starting new branches; preserve their outstanding work.

### 2. Retrieve relevant architectural context

- Read the target `artefact.json` and canonical design record. Use the index's required contracts and outgoing/incoming relationships to identify relevant neighbouring owners and affected consumers. Follow referenced accepted ADRs and applicable standards; retrieve additional records only where needed to resolve an actual boundary or integration question.
- Treat conceptual interface identifiers as discovery labels, not shipped APIs. Information exchange, composition and specialisation do not imply direct imports; distinguish required contracts, optional absence behaviour and actual runtime/build/extension dependencies. Missing graph edges do not prove independence. Check unresolved relationships relevant to the task.
- Retrieve current published root `CONTRACT.md` files from relevant implementation owners at their accepted revisions. Use those contracts for consumption; do not ingest their private source or entire repositories unless wider inspection is expressly authorised. Inspect the target repository's own relevant files, symbols and tests selectively.
- If a required contract is missing, insufficient or inconsistent, identify the gap and affected work. Do not invent exports, bypass ownership, fabricate providers or claim integration. Implement independent portions or use documented host ports and test-only fakes where valid; escalate a genuinely blocking gap.

### 3. Define the implementation specification

Apply [ADR-0012 DEP-01–08](docs/decisions/ADR-0012-trivial-composition.md#mandatory-dependencies-and-provider-neutrality-29-november-2026). For infrastructure-dependent work, declare resource requirements in `infrastructure-requirements.json`, retrieve the selected environment's canonical infrastructure consumer contract, and use its provisioned compatible services in integrated development. Document specific missing dependencies, not artificial substitutes. Resolve the environment via the canonical catalogue in [AGENTS.md](AGENTS.md) and trace applicable acceptance-register gate IDs into the owning artefact's implementation and acceptance evidence. The [development-readiness milestone](docs/infrastructure/infrastructure/infrastructure-record.md#docker-desktop-development-readiness-29-november-2026) does not discharge real-provider integration or installation-wide gates. Host composition coordinates the applicable installation gates; do not defer a mandatory dependency beyond the point at which it is needed for functional acceptance.

Derive a bounded implementation specification and acceptance criteria from the approved design, applicable ADRs, actual public contracts and baseline. Cover responsibility, exclusions, public inputs/outputs and failure semantics, owned state and lifecycle where applicable, required and optional ports, configuration, security/privacy risks, presentation where relevant, performance and affected consumers. Trace requirements to their governing source. Reuse existing specifications when sufficient; do not create duplicate plans or documents.

Use a compact requirement-to-evidence mapping in the owning PR or existing implementation specification: governing decision, required behaviour, implementation location, applicable verification and unresolved gap. Include repository ownership and directory convention, complete host composition cost, public-contract compatibility, and operational journeys that exercise the approved purpose. Identify the applicable source-owned diagnostic and accountable event coverage and workspace access policies. Do not invent additional scope merely to satisfy an inapplicable gate. Reuse it through acceptance; a design review is not behavioural proof.

Keep actual technical specifications, root consumer contract, storage register where applicable, implementation progress and execution evidence in their designated owning repositories or development register under [ADR-0004](docs/decisions/ADR-0004-documentation-placement.md) and [ADR-0010](docs/decisions/ADR-0010-documentation-style.md).

### 4. Implement within approved boundaries

Apply the [Common Engineering Standard](docs/standards/engineering-standard.md) and the applicable [Capability](docs/standards/capability-standard.md), [Nuxt Layer](docs/standards/nuxt-layer-standard.md), [Composition](docs/standards/composition-standard.md) and [TypeScript Package](docs/standards/typescript-package-standard.md) standards cumulatively. Follow the [Security](docs/standards/security-standard.md), [Privacy](docs/standards/privacy-standard.md), [Identity and Access](docs/standards/identity-and-access-standard.md) and [Presentation, Internationalisation and Accessibility](docs/standards/presentation-standard.md) baselines as applicable. Use the accepted toolchain in [ADR-0013](docs/decisions/ADR-0013-development-toolchain-baseline.md).

Implement the smallest coherent solution that meets the specification. Preserve explicit ownership, public boundaries, provider neutrality, fail-closed security and acyclic dependencies. Do not introduce unnecessary frameworks, packages, repositories or infrastructure. Retain existing descriptor compatibility until migration is approved. Keep changes on a focused branch; implement regression tests, actual public contracts, affected technical documentation and storage-register changes alongside the corresponding behaviour. Prepare independent consumer tests and affected application integration changes in parallel where practical. Where authorised and tooling permits, make focused changes directly in GitHub; do not delegate edits to the owner that can be completed safely through available repository tools. For operational GUI work, inspect the approved reference composition in the [Presentation Standard §2.2](docs/standards/presentation-standard.md#22-shared-visual-language) before developing; verify whole-workspace consistency as well as component reuse. Preserve the presenting owner's semantics and security boundaries. Extend shared UI only for genuine reusable needs; do not change Theme Manager solely to align an artefact's screen. Consolidate known defects into coherent fixes rather than one interaction per defect; distinguish a genuine external dependency gap from an unfinished local implementation.

### 5. Prepare independent verification

Define and maintain reproducible checks proportionate to risk: static analysis, type checking, unit and contract tests, integration and end-to-end tests, security, privacy, accessibility, internationalisation and performance checks where applicable. Include negative paths, absent or failing providers, and relevant recovery and isolation cases.

Prove independent consumption from the root `CONTRACT.md` alone, without private source or undocumented setup. Apply [ADR-0012](docs/decisions/ADR-0012-trivial-composition.md): one documented composition operation and the applicable 50-line capability-specific integration ceiling, including relevant adapters; use the required minimal consumer or host and report measured integration cost. Do not impose artificial initialisation on libraries or a universal application-wide ceiling on complete compositions. Verify affected public interfaces and integrated consumer behaviour against current accepted dependency revisions. Before a provider merge, an isolated acceptance branch may temporarily resolve the exact proposed provider commit to test the packaged candidate; this is a test input, not a new development pinning policy. Verify the lockfile resolution, use supported public entry points, and record fixture versus real-provider evidence. For applicable mandatory data dependencies, exercise real-provider persistence, restart/recovery, missing or failing provider behaviour and GUI query/command journeys. A fixture-only result cannot satisfy functional acceptance. For each compatible upgrade, prepare an unchanged-application-source consumer comparison under ADR-0008; record the baseline and candidate, resolved package/lockfile, source diff and relevant checks. Measure the actual host integration as well as the minimal consumer under ADR-0012, including capability-specific wrappers and runtime setup wherever located. Verify source-owned real operational event production and authorised retrieval (not fixture-only intake), qualified history and correlation where applicable, protected workspace navigation and independent API/resource enforcement. Explicitly report missing instrumentation, coverage limits and unavailable required providers; do not repeatedly re-audit unaffected conforming artefacts.

Do not merge an acceptance branch with a temporary candidate pin. After provider merge, restore the accepted dependency declaration, regenerate its lockfile, verify the resolved provider master revision and rerun affected acceptance against that revision under ADR-0008.

### Remote dependency and quality preflight

Prefer isolated GitHub Actions preflight for dependency resolution, genuine package-manager-generated lockfiles, frozen installation, supply-chain verification, applicable toolchain checks, typechecking, tests and builds before local acceptance. Synchronise manifests, workspace settings, examples and lockfiles as applicable. Use accepted compatible versions and current accepted artefact revisions under ADR-0008 and ADR-0013; preserve supported minimum runtime profiles. Do not introduce unrelated upgrades to remedy a resolution failure.

Where dependency changes require lockfile regeneration, preserve the existing graph where compatible. If stale resolution metadata prevents compliant resolution, regenerate in an isolated checkout with the same security policies, review the resulting graph and verify the canonical toolchain before acceptance. Publish the genuinely generated lockfile for the exact candidate and record its source revision and CI evidence if it cannot be committed directly. Consume that verified output instead of repeating speculative local resolution. The final committed lockfile must pass frozen installation and required checks; preflight output is not a substitute for the committed graph. Never invent integrity records or bypass supply-chain controls.

Maintain a stable required GitHub Actions check named `quality` in participating implementation and consumer repositories using that quality gate. When a workflow has multiple jobs, preserve the required context with a fail-closed aggregate job that runs even when prerequisites fail, checks every applicable prerequisite result, and accepts a skipped result only where explicitly non-applicable. A cancelled or failed prerequisite must not produce a successful required gate. Verify that actual check names match the effective branch rules; do not weaken rulesets to accommodate renamed jobs. Keep other required security and review gates intact.

Resolve identifiable remote failures before handing over local verification. Record genuine limitations when the execution environment cannot perform a required check. CI preflight does not replace independent real-provider or manual acceptance.

### Verification handover

Provide one correctly ordered command batch per repository and verification phase, using its actual scripts and the accepted toolchain. Explicitly label the repository terminal tab, active branch, expected candidate revision and prerequisites. Use repository-aware reusable blocks where appropriate; avoid unnecessary directory navigation or recreating existing local branches. For PowerShell use self-contained fail-fast blocks (including native command exit handling); use separate command lines, not `&&` concatenation or continuation. Distinguish the service terminal from the acceptance terminal. Check branch and dependency identity before execution; do not assume a successful install resolved the intended revision. Start required local services before dependent HTTP or browser tests, identify the separate terminal and readiness condition, and stop them before changing the shared checkout or dependencies. Use an explicit preflight or fail-fast check where practical. Do not request repeated successful checks unless a changed input or final integration gate invalidates the earlier evidence. Reserve owner-local checks primarily for actual infrastructure, provider behaviour, integrated workflows and manual visual approval; consolidate those checks rather than issuing speculative one-command troubleshooting rounds. For presentation work, obtain explicit owner visual approval against the reference composition, separately from automated accessibility and functional results.

Cover the applicable static/type, unit, integration, contract, composition, independent headless, HTTP and browser checks, including accessibility and supported presentation modes. Do not introduce a GUI, server or test framework for an artefact that does not need one. Record coverage limitations: passing tests prove only exercised behaviour; automated accessibility checks do not establish full WCAG conformance. Verify generated tracked outputs are reproducible and commit required distribution files and tool-generated lockfiles; never fabricate dependency integrity values or test results.

CI or the project owner's local environment executes tests and builds. AI prepares checks, reviews available results and identifies failures; it does not claim to have executed them. For architecture changes, arrange the applicable Markdown, schema and generated index checks described in [schema guidance](schemas/README.md). Do not claim a check passed without evidence.

### 6. Review and accept

Open a focused PR against the protected default branch. Record the target and governing/implementation revisions, scope, relevant requirements and contracts, decisions, affected consumers, acceptance criteria, available verification evidence and unresolved risks. Inspect the actual diff, confirm the branch baseline and applicable CI status, and resolve defects before requesting acceptance. Distinguish passed, failed, pending, not run and not applicable checks; a green provider CI alone does not prove independent consumption, security or integrated readiness.

### Repository housekeeping

After owner-approved merges, reconcile superseded PRs with the accepted work and close only those no longer needed. Confirm that no unmerged requirements or unpushed local changes will be lost. Prune remote-tracking references, switch to the canonical local `master`, fast-forward from `origin/master` and verify exact revision equality and a clean working tree. Use the corresponding protected default branch where a repository has an approved exception.

Remove local and remote development branches only after confirming their actual work is merged or explicitly superseded. A missing remote branch, clean working tree or squash-merge ancestry alone is not proof that local commits are disposable. Force-delete a local branch after squash merging only after checking its tip against the accepted or explicitly superseded work; retain divergent or uncertain branches for review. Do not reset divergent history, discard changes or force-push to perform housekeeping. Provide a repository-independent guarded command sequence where useful and record unresolved branches rather than claiming complete cleanup.

### Completion gate

Assess the authorised scope against the [four acceptance gates](#four-acceptance-gates). Report each gate separately, including any gate not yet reached, and do not claim overall acceptance from an earlier gate. The applicable architecture and implementation requirements, independent consumption and actual host verification belong to G1–G4 respectively; use their evidence rather than duplicate assessments.

Retain the following cross-cutting completion conditions:

| Condition | Required evidence |
|---|---|
| Architectural conformance | Ownership, directory and dependency boundaries, contracts, applicable composition ceiling and approved exceptions established across the applicable gates. |
| Upgrade independence | Compatible changes demonstrate unchanged consumer application implementation under ADR-0008; necessary contract/policy changes or non-applicability explicitly justified. |
| Operational purpose | Real source paths exercise the approved purpose, access controls, required diagnostic/evidence production, persistence and failure behaviour; fixture-only evidence does not mask gaps. |
| Repository completion | Required CI and branch protection satisfied for the actual merge candidate; owner-approved protected merges, verified generated outputs and lockfiles, canonical dependency reconciliation and repository housekeeping. Report outstanding housekeeping explicitly; never discard unrelated changes. Provider changes precede final affected-consumer acceptance against current master. |
| Production readiness | Separate applicable operational, infrastructure, security/privacy, deployment and owner assurance gates satisfied for the target environment. Neither local nor integrated acceptance alone establishes production readiness. |

Record revisions, results, exceptions and unresolved risks in the owning PR or designated acceptance record. A qualified standalone completion does not close outstanding ecosystem integration or production assurance obligations. Formal release remains a separate lifecycle decision.

The project owner accepts changes through the protected-branch workflow. Use squash merges under repository policy; never bypass protection, force-push accepted history or treat AI output as approval. Do not continuously poll PRs by default. Follow [ADR-0008](docs/decisions/ADR-0008-independent-layer-delivery.md) for immediate affected-consumer propagation, acceptance testing and fixing forward. Formal releases require a separately accepted lifecycle.

### 7. Correct architecture only on evidence

If implementation exposes a genuine conceptual deficiency or incompatible governing requirement, document the concrete conflict, evidence, affected owners/consumers, consequences and smallest proposed correction. Do not silently alter ownership, security requirements, accepted ADRs or approved designs to fit code. Continue unaffected work where possible; obtain owner acceptance of the architectural correction through an architecture PR before relying on it. Update canonical records, descriptors, applicable ADRs and derived index together; then resume implementation against the accepted revision. Routine implementation choices within approved boundaries do not require new architectural decisions.

## Accountability and notices

Treat AI-generated code as untrusted until reviewed and verified. Do not claim audits, conformance, production readiness or independent review without evidence. Report limitations and known risks; never expose credentials or sensitive data to AI tools or commit them to source control. Follow [SECURITY.md](SECURITY.md).

Participating repositories display a concise AI-driven development notice near the top of their README, linking to this development protocol (`nuxt-layers/architecture`, root `CONTRIBUTING.md`). Identify independent test harnesses as consumer verification projects. This methodology does not change licence or contributor obligations.

The objective is secure, maintainable, standards-compliant software demonstrated through reproducible implementation and acceptance evidence, not through the development method alone.
