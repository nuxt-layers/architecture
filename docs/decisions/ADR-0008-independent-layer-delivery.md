# ADR-0008 — Continuous Development and Layer Integration

**Status:** Accepted  

> **Summary:** Develop independently against controlled accepted dependencies; verify exact composition baselines and release compatible, reproducible artefact versions. Hosts own selection of their resolved dependency graph.

## The decision

1. **Development.** Retrieve current accepted governing architecture and provider contracts before changes. Always use the latest accepted revision of each project artefact; no repository pins a version or release of one. Evaluate newly accepted provider revisions for impact. Acceptance and release evidence records what was verified, and is not a pin. Track outstanding incompatible, security-critical and superseded dependencies with an owner and resolution plan. Do not indefinitely defer necessary adoption.
2. **Acceptance.** Each G3 or G4 assessment identifies exact accepted provider/package revisions, lockfile, contract versions, applicable migrations, infrastructure and configuration compatibility. Candidate revisions may be used in isolated verification but not represented as accepted releases. Reuse evidence only within its valid scope; re-evaluate affected consumers on changed contracts, behaviours or dependencies.
3. **Compatibility.** Classify internal, backward-compatible and breaking changes against the supported public contract and operational semantics. Coordinate breaking changes and data migrations with affected consumers before adoption. Fix defects at their owning source; neither force incompatible updates nor maintain indefinite compatibility layers without a justified support boundary.
4. **Release.** Use immutable, uniquely versioned packages or deployable artefacts produced from an accepted revision, with semantic versioning for public package contracts. Record exact source, dependency resolution, contract/schema compatibility, applicable migrations, verification and supply-chain evidence. No mutable release tags or replacement contents at an existing version. The owner approves each release and its supported upgrade/migration and security-maintenance scope; no release is authorised solely by this decision. Operational hosts select accepted compatible releases and controlled upgrades, not moving branches. Before publication tooling is ready, development may use accepted commit resolutions; these are not operational releases.
5. **Independent ownership.** Changes remain focused in the repository that owns them, delivered through protected-branch pull requests. Public contracts, ports and capability boundaries remain mandatory.
6. **Host-controlled composition.** The host selects compatible artefacts and genuinely shared runtime packages, resolves declared package and contract constraints and records the exact dependency graph. Apply the TypeScript Package Standard for peer and private dependencies. Do not override incompatible contracts merely to obtain a single version. Validate the resolved graph and selected operating modes before activation.
7. **Cost discipline.** Assess and verify affected consumers, not every unrelated repository. Use reviewed, automated impact detection and candidate integration where practical. Pull requests are not continuously polled or monitored by AI agents by default. Security-sensitive updates receive prompt risk-based treatment; unsafe baselines must not remain operational.
8. **Security and design.** Design decisions remain subject to human acceptance, and security, quality and contract verification remain required throughout development.

### Artefact upgrade independence

An internal or backward-compatible change MUST work without changing an existing consumer's application implementation. Preserve public contracts, behaviour, security and supported extension points. Compatible upgrades may update dependencies and lockfiles, rebuild, restart, run migrations and verify behaviour. They must not require consumer-written replacement capability logic.

Optional features, changed host policy or deliberately changed contracts/prerequisites may require explicit consumer changes. Classify and justify the change, assess affected consumers and apply approval and fix-forward rules. Never describe a breaking contract change as compatible.

Verify a representative existing consumer using the candidate package and unchanged application implementation and supported composition. Record its baseline, resolved dependencies, absence of application-source changes, migrations and checks. Tests may be extended separately; they do not conceal application changes.

Verify affected consumers against the proposed exact compatible baseline. If no compatible baseline exists, establish one through independent consumption; mark upgrade comparison not yet applicable. Report insufficient evidence as unverified. Version public contracts separately where their compatibility lifecycle differs from package versions.

## Adopting it

Update dependency declarations, workflows, contracts and consumer harnesses through reviewed compatible baseline changes. Validate upgrade, migration and recovery paths before operational adoption. Do not assume a package rollback reverses an incompatible database migration or external effect. Record supported rollback or forward-recovery procedures. Publication and migration tooling are implemented and accepted separately.

## Guardrails

- A passing provider CI run does not itself prove consumer compatibility. Acceptance reports identify each affected consumer, its check result and any outstanding integration failure. Execution evidence and progress remain outside the architecture repository under ADR-0004 and ADR-0010.
- No automatic forced pushes, unreviewed merges or weakening of protected branches.
- A lockfile records an exact resolution; it does not by itself prove compatibility or acceptance. Deployment uses the accepted release and resolved baseline.
- Reviewed external references in `RESOURCES.md` identify their revision or edition; project artefacts are followed at their latest accepted revision (ADR-0004, ADR-0010).
