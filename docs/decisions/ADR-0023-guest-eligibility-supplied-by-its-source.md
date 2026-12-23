# ADR-0023 — Guest eligibility supplied by its source

**Status:** Accepted

> **Summary:** The owner of guest eligibility supplies it to Authentication and withdraws it. Authentication stops reading it back, so Attendance depends on Authentication and Authentication does not depend on Attendance. This resolves that pair only, not the wider optional dependency graph.

## The problem

`attendance` requires `authentication` (`authentication-assertion`, mandatory). `authentication` requires `attendance` (`participation-eligibility`, optional, accountless mode), and its design requires current source eligibility at issue and at each protected use. Selecting accountless mode selects both edges. [FAC-10](../architecture/artefact-discovery.md#circular-dependencies) and [ADR-0016](ADR-0016-controlled-layer-specialisation-and-composition.md) prohibit this, and state that a host interface or optional marking does not remove a dependency.

## Decision

1. A guest source passes the eligibility facts **with** its request for a challenge: eligibility reference, revision and sequence, installation, tenant, owning group, purpose, resource reference, permitted operations and expiry.
2. Authentication stores them in its guest grant and judges issue, redemption and each guest resolution against that grant. It never calls the source.
3. The source withdraws a grant through Authentication's revocation operation, giving the reference and a sequence. A supply with a sequence at or below a recorded withdrawal is refused, so a delayed request cannot restore access.
4. The source records the withdrawal obligation in the same commit as its own change, and retries until Authentication acknowledges it.
5. **The source checks its own current eligibility on every guest operation.** A guest permission reaches only operations of the source that issued it. A guest session is never sufficient authority by itself.
6. Grant expiry never exceeds the supplied eligibility's expiry or Authentication's guest lifetime limit.
7. Account linking takes the source's approval as an argument, as it does now.

The dependency then runs one way, from source to Authentication. Authentication receives facts from its callers and needs no particular source to perform its own work.

## What this changes in approved intent

The Authentication design (ATT-09/10) previously required Authentication to confirm source eligibility on each protected use. The source now performs that check, and Authentication relies on the grant.

**Residual risk:** between a source's withdrawal and Authentication's acknowledgement, a guest session can still exist. It can reach no information or action, because the source refuses it under point 5. A source that omits that check would be unsafe, so it is an acceptance condition of every guest source.

## Alternatives

| Option | Why not chosen |
|---|---|
| Authentication declares a generic guest-source port and drops the named edge | Authentication still calls the source to do its work, so FAC-10 still counts the dependency |
| Split an eligibility source out of Attendance that needs no Authentication | Divides one owner's participation facts, and the new artefact would still need trusted callers to change them |
| Record an exception for this independent, non-recursive read | Weakens an accepted rule for one security-sensitive path; the wider graph below is the better place to consider the rule |

## Changes

| Owner | Change |
|---|---|
| Authentication design and descriptor | Remove the `attendance` requirement; restate ATT-09/10 and guest grant behaviour as above; add the sequence to the grant model |
| Attendance design and descriptor | Attendance supplies and withdraws eligibility, and optionally requires `guest-authentication` for accountless mode; the eligibility model gains a sequence |
| Authentication contract | Remove the guest source port and `guestSources`; extend `issueGuestChallenge` and `revokeGuestGrant` |
| Attendance contract | Remove `guestSource`; extend the `guestAccess` port; close its open reconciliation item on the cycle |
| Architecture index | Regenerate |

Neither capability is implemented in the affected respect, so no data or compatibility migration is needed.

This does not settle how Attendance's opaque recipient reference becomes the delivery target Authentication needs, what claim binding Attendance receives, or how Authorisation decides for a guest.

## The wider graph is a separate decision

Measured over the `requires` entries of the conceptual descriptors when this was drafted:

| Edges considered | Artefacts on a cycle | Directly mutual pairs |
|---|---|---|
| Required and optional | 64 of 96 | 47 |
| Required only | 0 | 0 |

Removing this one edge leaves `attendance` on another optional cycle: `attendance` → `subscription` → `checkout` → `booking` → `attendance`. FAC-10 counts optional features, so these are open conflicts with the accepted rule, or the rule does not say what is intended: for example, that each supported operating mode must be acyclic. That choice affects most of the inventory and should be made on its own evidence. This decision neither depends on it nor decides it.
