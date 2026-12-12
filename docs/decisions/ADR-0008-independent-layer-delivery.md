# ADR-0008 — Continuous Development and Layer Integration

**Status:** Accepted  

> **Summary:** Until formal releases begin, use each capability's latest accepted `master` revision. Integrate and verify changes across affected consumers. Resolve incompatibilities through further reviewed changes.

## The decision

During pre-release development:

1. **Current development source.** Every maintained software artefact and application consumes the latest accepted `master` of its dependencies. Superseded development revisions are not compatibility targets.
2. **Immediate propagation.** A provider change merged into `master` triggers refresh and acceptance testing in affected consuming artefacts, integration repositories and applications. Adoption begins immediately; it is complete only when the affected consumers have resolved their dependencies to the current provider `master` and passed their required checks. Failures remain visible until corrected.
3. **Fix forward.** Breaking changes found in integration are repaired in affected consumers or, where the provider is defective, in the provider. Do not hold consumers on older development revisions merely to avoid integration work.
4. **No formal development releases.** New release packages, release tags and release-based dependency pins are suspended until the project owner explicitly approves a release lifecycle. 
5. **Independent ownership.** Changes remain focused in the repository that owns them, delivered through protected-branch pull requests. Public contracts, ports and capability boundaries remain mandatory.
6. **Reproducible execution, not frozen development.** Dependency tooling may record commit resolutions internally and CI may use frozen lockfiles. These records must be refreshed as part of propagation and must not be treated as reasons to defer adopting the latest `master`.
7. **Cost discipline.** Affected consumers, rather than every unrelated repository, are tested. Pull requests are not continuously polled or monitored by AI agents by default; merge-triggered automation may perform the required refresh and checks.
8. **Security and design.** Design decisions remain subject to human acceptance, and security, quality and contract verification remain required throughout development.

### Artefact upgrade independence

An internal or backward-compatible change MUST work without changing an existing consumer's application implementation. Preserve public contracts, behaviour, security and supported extension points. Compatible upgrades may update dependencies and lockfiles, rebuild, restart, run migrations and verify behaviour. They must not require consumer-written replacement capability logic.

Optional features, changed host policy or deliberately changed contracts/prerequisites may require explicit consumer changes. Classify and justify the change, assess affected consumers and apply approval and fix-forward rules. Never describe a breaking contract change as compatible.

Verify a representative existing consumer using the candidate package and unchanged application implementation and supported composition. Record its baseline, resolved dependencies, absence of application-source changes, migrations and checks. Tests may be extended separately; they do not conceal application changes.

Verify affected consumers against accepted master. If no compatible baseline exists, establish one through independent consumption; mark upgrade comparison not yet applicable. Report insufficient evidence as unverified. This does not freeze contracts or establish a release lifecycle.

When formal releases are approved, a separate accepted decision will define versioning, release compatibility, publishing and migration requirements.

## Adopting it

Update dependency declarations, workflows, contracts and consumer harnesses to follow and test current `master`. Automate propagation where practical, with failures reported for correction rather than silently tolerated.

## Guardrails

- A passing provider CI run does not itself prove consumer compatibility. Acceptance reports identify each affected consumer, its check result and any outstanding integration failure. Execution evidence and progress remain outside the architecture repository under ADR-0004 and ADR-0010.
- No automatic forced pushes, unreviewed merges or weakening of protected branches.
- Lockfile or tool-generated commit identifiers do not constitute a formal pinning policy.
- Reviewed architectural references in `RESOURCES.md` remain revision-specific under ADR-0004 and ADR-0010.
