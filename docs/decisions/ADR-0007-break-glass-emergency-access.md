# ADR-0007 — Break-Glass Emergency Access

**Status:** Accepted  

> **Summary:** A single-operator platform may use passkey-only emergency accounts with no standing privileges. These accounts may perform only the defined suspension and orphaned-group ownership operations. Every use alerts affected owners and operators and requires independent review.

## The decision

This constrained emergency path is the accepted risk treatment for deployments with insufficient independent operators for immediate incident containment.
1. **Break-glass accounts exist only as a constrained emergency path.** A host MAY provision break-glass accounts. Where a deployment has fewer than two platform operators, it SHOULD provision at least one.
2. **They hold no standing privileges.** A break-glass account is an ordinary identity with no roles until it is used. It acts under its own identity, never as another person (ADR-0005 §2.2 is unchanged).
3. **Passkeys only.** Break-glass accounts authenticate with phishing-resistant passkeys held offline, never used for day-to-day work, and never with passwords or recovery codes.
4. **They do two things only:**
   - suspend an identity or membership;
   - appoint an owner to an orphaned group (the recovery process).

   They cannot change roles, grants, policy, group structure or data, and cannot read any group's information.
5. **The second operator's approval is replaced by after-the-fact review.** A break-glass action takes effect at once. Every use:
   - raises an alert to every platform operator and every owner of the affected group or tenant;
   - is recorded with a reason code and a correlation identifier;
   - opens a mandatory review that must be closed by a person other than the user of the account.
6. **The account is spent after use.** After every use, its passkey is rotated and the account returns to no privileges.

## Guardrails

- Adding any capability to break-glass accounts beyond §4 requires a new ADR.
- Conceptual emergency process requirements belong to the governing architecture; the implemented process is specified in `nuxt-layers/iam-integration` (approvals, pausing and suspension, recovery), following ADR-0004.
- Hosts provision, securely hold and periodically test break-glass passkeys. Authentication enforces passkey-only access; Identity and Authorisation expose the two allowed actions and review record.
- Break-glass use is a test case in each affected capability's security tests: allowed for the two actions, refused for everything else.
