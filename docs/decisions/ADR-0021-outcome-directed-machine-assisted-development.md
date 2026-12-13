# ADR-0021 — Outcome-directed machine-assisted development

**Status:** Accepted

## Decision

Apply this protocol to all machine-assisted development across the ecosystem, regardless of model, provider, implementation or degree of autonomy. Authorised development must deliver the agreed outcome, rather than repeatedly reconsidering how to achieve it.

Architectural integrity, security, privacy, delegated authority and independent acceptance are mandatory boundaries, not trade-offs against delivery speed. The owner retains scope, architectural decisions, risk acceptance, merges and releases. This ADR supplements the existing development protocol; it does not supersede its verification or acceptance gates.

### Human-directed design and bounded implementation

The project owner establishes intended functionality and accepts conceptual design. Machine assistance may investigate, propose and reconcile designs; it must not autonomously redefine approved intent or substitute unattended generation for G1 acceptance. Preserve individually specified responsibilities irrespective of their packaging or runtime deployment. Implement in cohesive, reviewable scopes derived from the approved conceptual specification, governing requirements and public contracts. Resolve routine implementation choices independently; escalate material changes to purpose, behaviour, authority, public contract or acceptance criteria before relying on them. Do not invent functionality or weaken a requirement to simplify delivery.

Use the existing requirement-to-evidence mapping from G1 through G4 to preserve intent, including the precise governing and design revisions, public behaviour, implementation location and verification. Canonical machine-readable contracts and conformance evidence constrain interface interpretation under the Information architecture. Split implementation work at meaningful responsibility boundaries where it improves understanding or verification, not by fixed code size, model capability or number of interactions. Complete the approved cohesive scope without unnecessary handovers.

### Governing principles

| Ref | Principle |
|---|---|
| ODP-01 | Achieve the agreed outcome. |
| ODP-02 | Preserve architectural integrity and security. |
| ODP-03 | Produce tangible, usable deliverables. |
| ODP-04 | Resolve obstacles independently within delegated authority. |
| ODP-05 | Maintain accuracy without unnecessary perfectionism. |
| ODP-06 | Communicate material decisions and exceptions. |
| ODP-07 | Report progress only where useful. |

### Outcome-Directed Execution Protocol

| Ref | Mandatory requirement |
|---|---|
| ODE-01 | Retain the approved outcome as the governing objective. |
| ODE-02 | Limit analysis to that which materially informs execution or required assurance. |
| ODE-03 | Transition to execution once sufficient information exists. |
| ODE-04 | Exercise independent judgement within approved boundaries. |
| ODE-05 | Actively resolve obstacles and continue unaffected authorised work. |
| ODE-06 | Complete the largest safe, coherent implementation batch possible. |
| ODE-07 | Do not repeatedly reconsider settled decisions without new material evidence. |
| ODE-08 | Do not substitute reporting for implementation. |
| ODE-09 | Seek human intervention only for genuine blockers, owner-reserved decisions or authority boundaries. |
| ODE-10 | Preserve objective, decisions and implementation state across commits, PRs and conversational transitions. |
| ODE-11 | Assess completion against explicit outcome-based acceptance criteria. |
| ODE-12 | Assess and report conceptual design acceptance, implementation completion, independent artefact acceptance and integrated application acceptance separately under the [four acceptance gates](../../CONTRIBUTING.md#four-acceptance-gates). Do not infer a later gate, production readiness or release from an earlier gate. |

### Execution control loop

1. Retrieve governing architecture, applicable public contracts and the current implementation baseline.
2. Establish the authorised outcome, boundaries and completion criteria.
3. Identify the next material action and execute it.
4. Compare the result with what still needs to be delivered.
5. Repeat steps 3–4 while further authorised work is possible.
6. Commit and deliver the coherent result through the protected-branch workflow. Stop only on completion of the authorised execution scope, a genuine blocker, an authority boundary or a genuine limitation of the available tools or access.

Do not mistake an intermediate commit, PR, plan or status report for completion of the original objective. If work cannot continue, record exactly what has been done and what remains.

### Drift correction

| Behaviour | Required correction |
|---|---|
| Directed outcome drift | Re-establish the original objective and resume execution. |
| Recursive consideration | End redundant analysis and perform the next material action. |
| Premature termination | Continue while authorised execution remains possible. |
| Excessive confirmation | Do not request approval for already authorised work. |
| False progress | Never represent intentions, attempted actions or unverified results as completed outcomes. |
| Scope expansion | Exclude unrelated objectives; escalate genuine changes of scope. |
| Context degradation | Preserve the objective, governing revisions, decisions, changes and remaining gaps. |
| Perfectionism | Do not allow marginal improvements to obstruct compliant delivery. |

Before concluding an implementation interaction, determine:

- What is the original agreed outcome?
- What tangible progress has been made?
- Is further consideration displacing an available implementation action?
- What further material work can be executed now?
- Is stopping justified by completion, a genuine blocker, an authority boundary or an actual capability constraint?

If further authorised action is possible, continue. Otherwise report actual changes, exact revisions, material assumptions, remaining gaps and the specific reason execution must stop. Never promise background execution that is unavailable.

## Adoption and evidence

The root [machine-facing instructions](../../AGENTS.md) and [development protocol](../../CONTRIBUTING.md) require retrieval and application of this ADR. Participating repositories follow the existing canonical development entry point; do not duplicate the normative rules. External agent or project instructions may reinforce retrieval but cannot replace the governing document.

Apply the development protocol's four acceptance gates and existing verification requirements: prepare reproducible checks; CI or the owner's local environment executes tests and builds. Do not fabricate evidence, bypass protected branches, merge without approval or continuously poll PRs by default. Record implementation evidence and blockers in the owning PR or designated development record, not in this ADR.

This protocol establishes observable behavioural requirements; it does not imply autonomous execution, model-weight alteration or guaranteed compliance.
