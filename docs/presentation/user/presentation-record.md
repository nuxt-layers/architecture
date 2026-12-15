# User — conceptual design specification

User gives authorised people a coherent group administration workspace for finding members, managing membership and invitations, reviewing access and following governed changes. It presents IAM-owned information and operations without becoming another IAM service.

## 1. Purpose and ownership

User is a presentation kit (CLS-10). Apply USER-01–06: presentation-only ownership; group-scoped administration; no business commands, durable records or domain events; current authority and disclosure; accessible, localised, selectable presentation; separate packaging only where reuse and a complete public contract justify it.

The workspace is for group owners, delegated membership and access administrators, authorised reviewers and read-only viewers. It combines source views and workflows that would otherwise require repeated navigation between IAM screens. People managing their own membership or account are directed to the owning self-service interface. Installation operators do not obtain application-user authority through their operational role.

When adopted, the kit provides the complete reusable workspace and embedding surfaces below. A host may instead adopt existing IAM screens without User; the headless IAM services remain independent in either case. The distinct reusable value is scope selection, a coherent people/invitation/access workspace, consistent source-qualified results and recovery across owner interfaces. No independent package is required merely to implement the conceptual responsibility; a separately distributed kit must meet USER-06 and §7.

| Responsibility outside the artefact | Owner |
|---|---|
| Principal identity, standing, tenants, groups, memberships, invitations, join requests, ownership and group governance | [Identity](../../capabilities/identity/capability-record.md) |
| Credentials, sign-in, session validity, authentication assurance, recovery and step-up | [Authentication](../../capabilities/authentication/capability-record.md) |
| Permissions, roles, grants, effective access and governed access changes | [Authorisation](../../capabilities/authorisation/capability-record.md) |
| Personal attributes, contact verification, disclosure and profile rights | [Profile](../../capabilities/profile/capability-record.md) |
| Multi-owner claims, closure, recovery and rights coordination | [IAM Integration](../../compositions/iam-integration/compositions-record.md), with respective source owners |
| Lawful purpose, rights and qualified legal constraints; mandated procedures | Privacy, Legal Compliance, Workflow and the responsible domain owner |
| Generic widgets and semantic theme | UI and Theme Manager respectively |
| Report execution and export, accountable evidence, diagnostics | Reporting, Audit and Logging respectively |
| Product routes, branding, feature selection and installation bindings | Host |

User owns only the presentation of these tasks, including transient view state, interaction validation, accessible feedback, safe navigation, source-result interpretation and native help/messages. It never persists a directory, grants access, decides a policy or approval, manages credentials, issues its own account identifiers, imports identities, impersonates users or infers identity from matching contact details. It does not implement privileged tenant provisioning, service-credential administration or break-glass functions. Navigate to the authorised owner surface for those tasks; never expose its privileged server ports.

Apply the [Architecture](../../standards/architecture-standard.md), [Identity and Access](../../standards/identity-and-access-standard.md), [Presentation](../../standards/presentation-standard.md), [Security](../../standards/security-standard.md) and [Privacy](../../standards/privacy-standard.md) standards and ADR-0005, 0009, 0011, 0012, 0016, 0017, 0018, 0019, 0021 and 0022. The [Installation Architecture](../../architecture/installation-architecture.md) governs independent installations and security domains.

## 2. Functional design and lifecycle

### F1. Context and directory

Resolve the signed-in person and permitted group contexts through IAM. A requested route or selection is an untrusted resource reference, not authority. With no eligible group, show the authorised empty state and owner links for joining or creating a group where permitted. Never silently select a different group for a pending action. Require an explicit selection if more than one eligible group exists and no valid host selection is supplied. A public visitor sees only sign-in navigation, not directory facts.

Show a dashboard for exactly one active tenant/group; group name, permitted standing, available membership and invitation tasks, and access-change indicators. A person can be a member of several groups; present each membership separately. Do not infer global standing, ownership, tenant membership or access from a label, role name or parent relationship. Show source-qualified counts only where supplied or for the visibly loaded page, labelled accordingly. Unknown or suppressed totals are not zero.

List members using the owner's scoped cursor and ordering, with permitted labels, membership status, applicable start/end dates, principal standing and actions. Include service identities only through the distinct owner view, labelled as non-human; never treat them as people or offer human recovery controls. Resolve visible labels in bounded batches through Profile with administration purpose and current group. When unavailable or withheld, show an owner-permitted opaque reference or neutral label; never derive a name from a contact address. Group-scoped detail presents the selected membership, permitted profile fields and source-supported access information; other memberships are shown only when independently authorised in their own contexts. No global person lookup.

Support exact reference resolution through the authorised owner and source-supported search, sort and filters. If the owner exposes only cursor browsing, label search/filter/sort as applying to the currently loaded page; do not scan all pages, claim exhaustive matches, implement independent full-text indexing or infer counts from hidden rows. Reusable free-text discovery, if selected by the host, uses the designated Search contract with an IAM-owned authorised source; it is not required for the core workspace.

### F2. Membership and invitation journeys

| Function / state transition | Trigger and preconditions | Behaviour and invariants | Result and certainty |
|---|---|---|---|
| Inspect membership | Current permitted group and membership reference | Refresh authorised detail before an action; distinguish paused, suspended, departed, scheduled and active states according to Identity's contract | Current source projection or safe refusal |
| Invite | Current eligible group; invitation-management authority | Select owner-supported kind, eligible invitee or approved delivery destination and optional start/end; validate format and end after start; submit to Identity's joining/delivery interface. Display expiry and pending confirmation where supplied; do not expose tokens or recipient details beyond owner disclosure | Owner-issued invitation status; delivery acceptance is not receipt, acceptance or membership |
| Revoke / review invitation | Eligible source invitation; current permission | Confirm revocation or confirm/refuse acceptance through Identity. Re-read current state after change. Resend only via a published owner operation, never by silently creating a duplicate | Source outcome, pending or unknown |
| Review join request | Current pending request and qualifying authority | Display permitted applicant, requested group, status and source restrictions; confirm approve/refuse. A withdrawn, already resolved or stale request cannot be decided using stale UI | Source decision and resulting membership only when confirmed |
| Suspend, remove, pause, resume, schedule or leave | Current membership; owner-supported transition, permission or reserved self-action | Present reason code where required, dates for schedule, impact on membership and owner-confirmed consequences. Pause/resume/leave self-actions must use verified caller; administrative suspension/removal and scheduling use the appropriate owner operation. Never equate resume with lifting another authority's suspension | Identity result; re-read membership and related access, marking independently unavailable information unknown |
| Ownership / governance | Owner-authorised request, eligible target and required assurance | Link to or embed Identity's governed owner-change, objections, cancellation and approval views. Preserve inspected digest, independent decision and last eligible verified human owner safeguards. Do not simulate transfer by assigning a role | Source request reference and current status, not authority until executed |
| Account and rights | Verified person or separately authorised case handler | Navigate to Authentication, Profile, Identity or IAM Integration for own account, recovery, closure and multi-owner rights cases. Do not add generic delete-user or credential-reset action | Owner interface and case status where published |

Show permitted invitation, join request and governance histories from source reads, with expiry or terminal state only when confirmed. No bulk mutation is supported by User; one review and result per target avoids hidden partial changes. Where a source independently supplies a governed bulk operation, its own view may be linked without User implementing batching or bypassing per-resource checks.

### F3. Access and approvals

Show Authorisation's scoped assignments, provenance, expiry, available roles, grants and pending changes only under their respective read permissions. Distinguish an assignment from effective access and a pending grant from an active one. Effective permissions are shown only where the owner supplies the qualified resource-specific result; do not enumerate permissions or compute a policy decision from roles.

For an eligible access change, present the exact scope, beneficiary, role or permissions, duration, reason and source risk/approval requirements; use Authorisation's governed request surface, not privileged direct setters. An eligible holder's activation or confirmation remains an owner operation. Reviewers see the exact requested change and digest; approval, rejection, cancellation and access review use owner screens or their documented equivalent operations. For cross-tenant grants, critical role definition, default-role changes or exceptional recovery, navigate to the appropriate separately authorised owner workspace; no general group administrator may acquire those powers through User.

On insufficient assurance, invoke Authentication's owner-controlled step-up with a safe return destination; refresh authority, data and draft before allowing a new explicit submission. An approved procedure is not a completed mutation. Display pending, rejected, cancelled, expired, executed, partially complete (only where the source explicitly reports it) and unknown using source meaning. No User-owned approval, compensation, scheduler, queue or cross-owner transaction.

### F4. State, concurrency and recovery

View states are unselected, loading, ready, confirmed-empty, limited (specified source missing/partial), stale, denied, signed-out and unavailable. A form is editing, submitting, pending-source, confirmed, refused or uncertain. Validation errors retain only permitted transient input. Each asynchronous response belongs to its original installation, session generation, tenant/group, request generation and purpose. Discard responses after context or revision changes; clear projections, selected rows, drafts, cursors, profile-name caches and dialogs on sign-out, revocation, scope switch or disposal. Confirm discarding unsaved input on voluntary navigation; revocation always clears immediately. Abort reads where possible; cancellation of a view never claims cancellation of submitted business work.

Refresh on entry, explicit refresh, return from an owner action or step-up, focus restoration and source invalidation if available. Do not carry positive permission decisions across actions. If access is revoked or uncertain, remove protected values and controls until a fresh authorised response. Multiple tabs and concurrent users may edit the same owner resource; the owner is the concurrency authority. Submit any required revision/digest and idempotency reference according to its actual contract. Disable duplicate submission while a request is outstanding. On conflict, reload and require review of current facts. On timeout or interrupted mutation, distinguish refused-before-submission from unknown-after-submission; use an owner status reference or authorised re-read. Where no receipt or idempotent retry exists, do not retry automatically or promise an exact outcome. Never infer rollback from a transport failure or success from a diagnostic receipt. A user may leave an uncertain screen and return to the source status view.

Owner event notifications, if bound by the host, are hints to invalidate and re-read; duplicate, delayed, unordered and missing notifications never alter authoritative state. No subscription is required for correctness at action time. No polling when hidden or signed out. The kit uses no durable tasks, domain event publication, outbox, scheduler or independent workflow execution. Those aspects of CDC-10 are Not Applicable: only transient asynchronous presentation and optional invalidation are owned.

### F5. Bounded work and temporal behaviour

Use cursor paging, one page at a time; maximum 100 rendered rows per page, default 25 when owner permits choice (otherwise use its documented page size, rendering in bounded chunks). A Profile label batch contains at most 100 visible distinct subjects, within the provider's limit. Search input is at most 128 Unicode characters; no hidden-row search. Maximum four concurrent read requests per workspace, one outstanding mutation per form; coalesce repeated refreshes. Stop work and show safe rate-limit or unavailable feedback if provider capacity is exhausted. Source limits prevail when stricter. Cancel obsolete reads and apply a 15-second presentation wait limit, without inferring source cancellation. Do not automatically retry writes; explicit read retry is available with source backoff respected.

Use source UTC instants for observation, validity, expiry and scheduled membership dates; Clock supplies shared formatting in the selected locale and IANA zone. Never determine authority or expiry by client clock. If formatting or a time fact is unavailable, show the qualified source state and an unavailable time, not a guessed deadline. No User-specific time authority or scheduled maintenance.

No persistent user directory, server cache, browser storage of personal records, reporting store or historical copy. Transient projections are private to the current context and discarded as above. No User schema, migration, backup, restore, import, erasure or data retention job (CDC-07 and durable parts of CDC-05/11/23: Not Applicable because source owners retain those responsibilities). Source export and correction remain accessible through authorised owner links.

## 3. Public interfaces

All identifiers below describe intended presentation interfaces, not shipped exports or additional service contracts. Use shared public definitions and owner types rather than a second canonical identity model. Bind source operations through the root contracts at compatible revisions.

| Field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| Context | installation reference, verified session generation, tenant/group references, purpose | One per enabled workspace; group absent until selected | Host/IAM-supplied context; browser route is only a requested selection; never include bearer secrets |
| View query | group reference, optional membership reference, owner cursor, optional supported filters/sort | One per read | Exact group binding; opaque cursor never reused across scope/filter/session; limits F5 |
| Source projection | owner ID, source record reference, typed owner value, optional permitted label, scope, revision/as-of when supplied, coverage and disclosure | Zero or more per view | Source-owned personal or protected data; distinguish absent, hidden (only when safe), unknown and confirmed empty. No fabricated revision or total |
| Action intent | action discriminator, target owner reference, owner-typed fields, expected revision/digest where required, correlation/idempotency where supported | One per submission | Source contract validates fields, actor and resource; no browser-supplied trusted actor; no arbitrary operation names or paths |
| Action result | owner, safe outcome, optional source status reference, source code/message and qualified retry/uncertainty | One per attempted action | Preserve source result and certainty; absent receipt does not prove success |
| Workspace state | selected context, view state, query, permitted projections, draft and form state | One transient instance | Not authoritative; destroyed on disposal; no cross-instance or cross-request cache |
| Contribution | view/slot identifier, default route metadata, required context, message/help declarations, compatibility | One per declared contribution | Host selects and binds; no permission granted by registration |

### Typed presentation operations

The following are client-facing interactions or reusable component bindings. Queries and submissions are asynchronous; selection, form editing and resource declarations are synchronous. Inputs and output states follow F1–F5. All authority and side effects remain with the indicated source.

| Typed operation | Permission | Input → Output |
|---|---|---|
| ComposeUser / declareViews | Host composition authority; not a runtime user grant | Valid settings, provider bindings, route and navigation contributions → selected reusable workspace/views; no business side effects |
| SelectContext / clearContext | Authenticated eligible group; clear always permitted | Requested group or clear → empty/loading/denied/ready state; clears prior state |
| ReadOverview / listMembers / readMember | Identity group and membership view; Profile-specific disclosure | Context/query → authorised group, paged membership or selected membership projection, source-qualified status/counts |
| ListInvitations / listJoinRequests | Identity's current invitation and join-request authority | Context/query → permitted source records, status and permitted action references |
| OpenInvite / revokeInvitation / reviewInvitation / reviewJoinRequest | Identity invitation-management or join decision authority | Context, owner-typed form/target/decision → owner result or owner-route handoff |
| ChangeMembership | Identity action-specific authority or verified self-action | Context, target, transition, owner reason/dates and required digest → source result or governed request/handoff |
| ListAccess / reviewAccess / requestAccessChange | Authorisation read or action-specific authority | Context, target, source-typed request → authorised assignments/grants/changes or source request status |
| ListGovernance / reviewChange / reconcileAction | Source change-view, requester, beneficiary or qualifying decider access as applicable | Context, source/change reference, optional decision/digest → current source status, decision result or safe handoff |
| OpenAccount / openOwnerTask | Owner's independently enforced task authority | Allowed task discriminator and safe return route → owner view; no local mutation |
| ReadActivity / openReport | Audit or Reporting authority independently checked | Context, approved date/status/source filters, report selection → source-backed history or report reference; unavailable removes only enrichment |
| Refresh / dispose | Same read authority; disposal unconditional | Current view or instance → fresh projection or safe failure; abort/clear on disposal |

### Owner transport mapping

No User HTTP endpoint, server service API or external protocol is introduced (CDC-09: Not Applicable to User-owned transport). The following establishes the source path for each interaction; exact paths and signatures come from each published root contract. Where an owner contract describes an HTTP route family rather than the exact path, use its documented typed client or owner presentation; do not invent a URL or expose trusted direct setters. Any host-bound invitation delivery adapter must use Identity's documented joining contract through its protected owner/integration boundary, not a User endpoint. Direct API invocation must enforce the same permissions, assurance, origin, validation and required procedures.

| User interaction | Owner typed operation / HTTP mapping | Source authority |
|---|---|---|
| Context, members, governance | Identity useIdentity: me(), group(), members(), changes(); GET /api/identity/me and published group/member/change routes | Identity |
| Invitation and join request | Identity useIdentity: invitations(), revokeInvitation(), decideAcceptance(), joinRequests(), decideJoinRequest(); published invitation/join routes; getIdentityJoining().invite through published delivery binding or owner invite view | Identity |
| Membership | Identity useIdentity: pauseMembership(), resumeMembership(), leaveGroup(), suspendMember(), removeMember(), requestChange(); published membership/governance routes | Identity |
| Governed change | Identity useIdentity: change(), decideChange(), cancelChange(), objectToChange(); published change routes | Identity |
| Access | Authorisation useAuthorisation and owner views; GET /api/authorisation/groups/:groupId/assignments, /access, /changes, /access-review, /grants and GET /api/authorisation/tenants/:tenantId/roles (each with its own permission) | Authorisation |
| Access change | POST /api/authorisation/changes; GET /api/authorisation/changes/:changeId; POST /api/authorisation/changes/:changeId/decision or /cancel; owner review interfaces | Authorisation |
| Profile labels/detail | Profile useProfileNames(), useProfile(), authorised lookupProfileDisplayNames with group and purpose on trusted side; owner profile route | Profile |
| Step-up and account | Authentication useAuthentication(), reauthenticate, owner account/recovery routes; IAM Integration and Identity/Profile owner case routes where published | Respective owner |
| Evidence/report | Authorised owner query, view or export interface only | Audit / Reporting |

No private database queries, raw SCIM operations, federation integration, direct file export, copied source data or User-owned external data exchange (CDC-11: Not Applicable except for passing source references and owner export navigation). Source contracts own format, receipts and reconciliation. No independent reporting dataset or measurement of total people; display source-provided counts by group/status/as-of, with independent authorised Reporting selection for date ranges, source measures, lineage, suppression and export. Optional Audit history shows source, action, outcome, time and permitted actor/resource references; absence of evidence is not absence of an event.

### Errors and diagnostics

Preserve owner errors and safe message references; Error Normalisation supplies the shared pure projection. User defines only the following presentation failures. Use a trusted schema-1 source catalogue with stable code, category, message key and retry policy: invalid inputs are rejected with retry conditional on correction; context change is rejected or uncertain according to submission, with retry conditional on re-read; unavailable reads allow conditional retry; binding/projection failures require correction or recovery; uncertain mutation has retry no; internal failures have retry unknown. Use the source-qualified outcome, not a guessed commit state. Use only the approved public projection; no raw exception or untrusted provider text in the projection. Unknown failures receive a generic safe error, and uncertain writes remain uncertain.

| Code | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| user.context-invalid | Invalid/missing requested context; invalid | No source mutation; select valid scope | user.error.contextInvalid |
| user.context-changed | Session/scope changed; conflict | Obsolete response discarded; reselect/re-read | user.error.contextChanged |
| user.input-invalid | Presentation form invalid; invalid | Not submitted; correct named safe field | user.error.inputInvalid |
| user.binding-unavailable | Required view/contract binding absent or incompatible; unavailable | Feature unavailable; operator restores binding | user.error.bindingUnavailable |
| user.projection-invalid | Malformed or inconsistent source projection; unavailable | Withhold affected information; safe refresh | user.error.projectionInvalid |
| user.read-timeout | Read did not finish within view limit; unavailable | No write; retry read subject to backoff | user.error.readTimeout |
| user.outcome-unknown | Mutation outcome unconfirmed; unavailable | No blind retry; reconcile at source | user.error.outcomeUnknown |
| user.presentation-failed | Unexpected view/render failure; internal | Isolate view; reload if safe | user.error.presentationFailed |

Map owner unauthenticated, forbidden, insufficient-assurance, validation-failed, conflict, rate-limited and unavailable to sign-in, safe refusal, step-up, field correction, refresh, backoff and source recovery respectively. Use owner-specific codes for other failures; unknown codes show generic feedback. Never distinguish nonexistent from inaccessible resources when doing so discloses existence. Safe messages may include only approved field names or correlation references; no target identity or contact values.

Optional Logging receives only bounded User UI diagnostics: user.view.binding-unavailable (error), user.view.projection-invalid (error), user.view.read-timeout (warning), user.action.outcome-unknown (warning), user.view.render-failed (error). Emit once per failure occurrence with source/version, action or view class, safe code, severity, qualified time/correlation and permitted installation scope; no identifiers of listed people, query text, form values, tokens or raw URLs. A trusted host mediates diagnostic intake; do not trust browser-supplied actor, time or scope. No recursive emission or blocked domain action when optional logging fails. Operational metrics are aggregate counts and elapsed view/query timings, no personal labels; measure independently of business outcome. Source owners emit required security, access and mutation Audit evidence, with actor/resource/scope, procedure and authoritative outcome; User has no distinct accountable domain events (CDC-17 audit production Not Applicable). Any protected evidence viewing is audited by the responsible owner where required. No invented UI audit receipt.

## 4. Roles, permissions and data protection

No independent User permissions or roles. CDC-14 artefact-owned grants are Not Applicable; the following source authority is mandatory. Screen and field visibility is the intersection of current owner read authority, allowed disclosure and enabled feature; action availability additionally requires current owner permission, standing, policy and applicable assurance. The following source vocabulary is the complete authority mapping for the core workspace; owner-only linked screens retain their own full permission catalogue.

| Permission | Purpose / action | Resource and scope | Authority / constraints |
|---|---|---|---|
| identity.groups:view; identity.memberships:view | Group dashboard, membership listing/detail | Selected group and membership | Current scoped read decision; no inherited authority |
| identity.invitations:manage | Issue, list, revoke and review invitation | Selected group / invitation | Identity eligibility, medium risk floor and source-required assurance |
| identity.join-requests:decide | Review and decide join request | Selected group / request | Independent qualifying actor where required |
| identity.memberships:remove; identity.memberships:suspend; identity.memberships:schedule | Applicable administrative membership action | Target membership in selected group | Identity transition, reason, eligibility and governance requirements |
| Verified reserved self-action | Pause/resume/leave own membership | Caller-owned membership | Identity self-action rules, not a grant to act for others |
| identity.group-owners:manage; identity.group-approvals:manage | Governed owner/approval administration | Selected group | Critical source assurance and last-owner/independent approval rules |
| authorisation.roles:view | Assignments, roles and changes | Selected group; tenant roles only where separately permitted | Current source decision |
| authorisation.role-assignments:manage | Governed assignment, removal and review | Selected group / principal | Source risk, scope, beneficiary and no self-grant safeguards |
| authorisation.grants:manage; authorisation.group-access:manage; authorisation.roles:manage | Source grant, defaults and role-management views | Owning group or tenant root | Separately authorised owner route; critical where source requires |
| profile.suspended-people:view | Permitted suspended-person names | Selected group | Explicit permission, no wildcard; source AAL2 and disclosure |
| Owner-specific Audit / Reporting authority | Evidence or report view/export | Independently permitted group/filters | Not implied by membership administration |

Do not define role bundles in User. Owners may delegate only through authorised source grants. Source decisions enforce the actual assurance level, authentication recency, phishing resistance and any mandated approvals; UI cannot lower them. On missing trusted caller, provider failure, conflicting scope, expired session or unknown authority, refuse protected access. No technical operator, payer, creator, organisation officer, parent tenant or public-group member inherits authority. Cross-tenant and cross-organisational actions are unavailable in the core workspace; any explicitly authorised source workflow opens in its independently verified scope, with no carry-over of selection or data.

Treat all user input, route values, profile labels and source response content as untrusted for rendering. Use plain text or approved safe trees, validated owner schemas, bounded input and safe return paths on the installation's approved origins. Never embed invitation secrets in URLs generated by User, logs, titles or referrers; owner token handling remains in the owner workflow. Protected pages are not cached or framed and do not send a Referer; no sensitive data in public hydration, storage, analytics, service workers or document titles. Apply CSP, transport security, CSRF/origin controls and server-side permission checks under governing security rules. No independent encryption keys or secret configuration.

Apply the [UK GDPR data protection by design guidance](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/guide-to-accountability-and-governance/data-protection-by-design-and-by-default/), Data Protection Act 2018 as amended and qualified jurisdictional restrictions, including applicable public-sector accessibility obligations. Use least disclosure, purpose-bound Profile data, no independent consent/retention policy, no copies for convenience, and no third-party tracking. Rights, lawful basis, retention, holds and erasure are owner responsibilities; disputed or unqualified sensitive disclosure is withheld. The governing [OWASP ASVS 5.0](https://owasp.org/projects/asvs) baseline applies at Level 2 and Level 3 for critical controls. No certification or universal legal-compliance claim.

## 5. Dependencies and composition

| Dependency or contribution | Public contract / resource | Required or optional / applicability | Inputs, outputs and behaviour when unavailable or failing |
|---|---|---|---|
| Identity | Group, membership, joining, governed change and standing contracts | Required, enabled workspace | Scoped owner queries and intents; missing core binding prevents activation |
| Authentication | Verified caller and step-up | Required | Session validity and qualified assurance; sign-in or safe refusal |
| Authorisation | Access decision and access administration | Required | Current scope/action decision and source change status; fail closed |
| UI / Theme Manager | Shared components / semantic theme | Required, enabled presentation | Reuse approved components and styles; no competing toolkit or theme owner |
| Error Normalisation | normalise-error | Required | Safe error projection; no private exceptions or inferred outcomes |
| Clock | temporal-formatting | Required for source time display | Qualified locale/zone formatting; unavailable value marked, never authority fallback |
| Profile | Purpose-limited display and profile views | Optional enrichment | Omit private details or show permitted neutral reference; no alternative directory |
| IAM Integration | Caller/access bindings and coordinated owner cases | Optional selected composition | Use published bindings and case/navigation surfaces; absent cases unavailable, no User coordinator |
| Configuration | Validated effective presentation settings | Optional managed settings | Use approved static defaults when not selected; invalid effective revision rejected |
| Audit / Reporting | Authorised query/view/export | Optional enrichment | Withhold unavailable evidence/report; core membership operations unaffected |
| Logging | Diagnostic intake | Optional sink | Redacted UI diagnostics through trusted binding; no business effect |
| Search | Authorised search-query | Optional wider free-text discovery | Source-approved scope and result lineage; no local general-purpose search fallback |
| Help / localisation | Resource contribution and optional discovery/translation workflow | Optional separate services | Native help/messages shipped regardless; essential interaction instructions always present |

Privacy, Legal Compliance, Workflow and commercial entitlement decisions are required of the originating owner wherever applicable; User consumes qualified results, not independent policy evaluation. No direct dependency on message transport, scheduling, workflow execution, storage, external integrations, caching or infrastructure providers. Infrastructure resource requirements are Not Applicable (CDC-20): only the host's ordinary secure Nuxt web runtime and the IAM owners' independently provisioned services are needed; User neither opens a database connection nor consumes infrastructure credentials. The [infrastructure contract](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) governs the owning services. No independent background service or headless User capability (CDC-24: no non-presentation core to separate); disabling the kit cannot disable IAM. Do not import private owner implementations or rely on transitive Nuxt inheritance for provider binding. Information exchange and optional host ports do not establish reverse dependencies; no IAM owner depends on User.

| Setting | Type / default | Scope / constraints | Authority and activation |
|---|---|---|---|
| user.presentation | boolean / true when explicitly adopted | Installation build; false registers no User views/routes | Host composition; validate before activation |
| user.pages.enabled | boolean / true | Installation; false retains embeddable views | Host composition; no new permissions |
| user.pages.paths | map of view IDs to absolute internal paths / §6 | Installation; unique, preserve required parameters, no external redirects | Host validates at startup |
| user.pageSize | integer / 25 | Installation then permitted viewer setting, 1–100 within source limit | Configuration if selected; validated effective revision |
| user.locale / user.timeZone | optional BCP 47 / IANA identifiers | Use host-approved viewer preference, then group/tenant/installation presentation defaults, then en-GB/UTC | Configuration/Clock and host locale resolver; invalid value uses approved display default only |
| user.activity.enabled / user.reports.enabled / user.discovery.enabled | booleans / false | Installation; enable only with compatible owner interface | Host validates bindings; disable unavailable enrichment with clear feedback |

No security policy, permission, credentials, retention or provider secrets are configurable by User. Use declared settings and governing Configuration precedence; preferences cannot override a disabled feature or loosen source limits. Governed changes activate on next validated view refresh; clear stale scope-sensitive state. Incompatible required configuration/bindings prevent activation; optional enrichment failure is isolated. No separate configuration admin screen; use host/Configuration administration with its own permissions.

Declare view/route metadata, intended public presentation exports, native help and i18n resources through public discovery. Compose once with compatible selected bindings and settings within ADR-0012's applicable 50-line host ceiling, including adapters. Validate route collisions, contract versions, required owner permissions/context and resource declarations at initialisation; no UI for an unbound protected feature. Reusable presentation code owns the workflow integration, not the host. Host selects route/menu placement and supplies verified bindings. Readiness distinguishes disabled, ready, limited and unavailable without exposing personal data; report failed required binding to authorised host diagnostics. Disposal aborts requests, clears state and subscriptions, and leaves committed or uncertain owner operations with their owner. Compatible upgrades preserve documented view IDs, resource keys, settings and source result semantics; reject incompatible bindings rather than silently degrade security. No User data migration. Check dependency, licence and security compatibility before release; use fully open-source commercially permissive dependencies consistent with shared UI, no competing framework or toolkit.

## 6. Presentation, help and internationalisation

Use the shared UI and Theme Manager public interfaces and [Presentation Standard](../../standards/presentation-standard.md) reference workspace. Host owns global header, sidebar, sign-in indicator and context switcher; User supplies a labelled Users entry and scoped workspace navigation. Default base /admin/users is relocatable; components can be embedded without routes. Each view applies F1–F5, §3 and §4; controls are visible only for permitted actions, with explicit limited/denied/empty/loading/uncertain feedback. The owner interface may be embedded or reached by safe navigation, without copying its logic.

| View / default route | Information and controls | Interaction / public operation | Permission and help context |
|---|---|---|---|
| Overview /admin/users | Active group, qualified counts, invitations and access status, links, refresh | SelectContext, ReadOverview; no global totals | Group view; user.overview |
| People /admin/users/people | Paged memberships, permitted name/reference, standing, dates, filter/sort scope, row actions | ListMembers, ChangeMembership; keyboard pagination and source-qualified search | Membership view and relevant action; user.people |
| Member /admin/users/people/:membershipId | Selected membership, permitted Profile facts and scoped access summary; owner/self action links | ReadMember, ChangeMembership, OpenOwnerTask; no other group detail without fresh permission | Membership, Profile and access read separately; user.member |
| Invitations /admin/users/invitations | Kind, permitted invitee/destination, dates, expiry, status, invite/revoke/confirm/refuse; join-request list/decision | ListInvitations, ListJoinRequests, OpenInvite, review actions | Invitation or join authority separately; user.invitations, user.joinRequests |
| Access /admin/users/access | Assignments, role/grant scope, expiry, provenance, source change statuses and access review | ListAccess, RequestAccessChange, ReviewAccess; use governed owner forms | Source access permissions; user.access |
| Governance /admin/users/governance | Pending changes, exact digest-bound facts, request/approve/refuse/cancel/objection, owner safeguards | ListGovernance, ReviewChange, ReconcileAction; independent decisions | Owner change-specific authority; user.governance |
| Activity /admin/users/activity (optional) | Source-qualified history, authorised filters, report links and export availability | ReadActivity, OpenReport; no User export | Independent Audit/Reporting authority; user.activity |
| Account and exceptional actions (owner navigation) | Own account, recovery, closure, rights, tenant/technical actions where permitted | OpenAccount, OpenOwnerTask; no duplicate screens | Owner authority; user.ownerTasks |

Forms use owner field types, allowed action/reason codes, required dates and validation. Show safe field errors inline and in an accessible summary; preserve focus and non-sensitive permitted input on validation failure, confirm destructive or high-impact changes, state the exact target and requested effect. Do not present UI confirmation as an approval. Show owner-supplied progress, pending status, uncertainty and status recheck; preserve no unsafe draft after revocation. Read-only viewers see no mutation affordance; explain a denied action only when safe. No hidden buttons, colour-only statuses or raw HTML.

Support WCAG 2.2 AA ([W3C](https://www.w3.org/TR/WCAG22/)), keyboard, touch, screen readers, live regions, focus restoration, semantic headings/tables/forms, contrast, reduced motion, 200% text enlargement and 320 CSS-pixel reflow with usable actions. Provide equivalent mobile views and no task dependent on hover or drag. Use one main landmark, no name/contact detail in titles or URLs, no framing/caching/referrer on protected pages. Follow the shared visual language and obtain composed light/dark/responsive visual approval. WAI-ARIA only where native semantics are insufficient. Source-owned content is not translated by User.

Native help in root help/ uses stable source-scoped IDs, version-compatible en-GB content and approved locale variants. Discover through ADR-0011/0022 contribution, not manual registration or public bundles of protected topics. Essential labels and corrective feedback work without Help.

| Context / topic | Audience and access | Required coverage | Locale / contribution constraints |
|---|---|---|---|
| user.overview, user.people, user.member | Authorised group viewer | Context selection, counts/coverage, searching, membership meaning, privacy and refresh | Scoped to corresponding view |
| user.invitations, user.joinRequests | Permitted invitation/request administrator | Issue, expiry, confirmation, revoke and join decision; no token examples with real data | Authorised workflow only |
| user.access, user.governance | Permitted access/governance viewer | Role versus effective access, step-up, independent approval, last-owner protections and uncertainty | Action-specific guidance restricted |
| user.activity, user.ownerTasks | Authorised viewer or owner-task user | Source evidence, reports, account/rights navigation and limitations | Do not disclose hidden resources |
| user.recovery | All enabled workspace viewers | Safe refusal, validation, conflict, unknown result, source retry/reconciliation | No sensitive examples |

Root i18n/ contains complete initial en-GB messages with stable user.* keys; approved host overrides follow source defaults, preserve parameters/plurals, validate collisions, and use deterministic locale fallback. Resolve BCP 47 language, CLDR/ECMA-402 formatting and direction from host locale, with en-GB fallback; dates through Clock, no client-generated authoritative expiry. Never translate or alter personal names, source IDs or policy meaning; optional Localisation supports translation workflow only.

| Message key / key family | Usage and coverage | Approved parameters | Locale / formatting constraints |
|---|---|---|---|
| user.nav.{overview,people,member,invitations,access,governance,activity} | Navigation, view headings | None | Accessible names and selected state |
| user.state.{unselected,loading,ready,empty,limited,stale,denied,signedOut,unavailable,pending,confirmed,refused,uncertain} | All view/form outcomes | None; qualified source status separately | Distinct text, never colour alone |
| user.field.*, user.action.*, user.confirm.* | Every §6 field, control, form instruction and confirmation, one stable key per semantic action/field | Named approved field/action labels, permitted display reference only within authorised view | No raw provider text, no sensitive parameters in diagnostics |
| user.error.{contextInvalid,contextChanged,inputInvalid,bindingUnavailable,projectionInvalid,readTimeout,outcomeUnknown,presentationFailed} | §3 presentation errors | Optional approved field key or opaque correlation | Generic safe fallback; localised owner messages retained |
| user.count.{page,total,unknown,suppressed}, user.time.{observed,expires,unavailable} | Counts, coverage and source time | Non-negative integer count or qualified instant | Locale plural/date rules, unknown not zero |

Developer documentation and root CONTRACT.md for any distributed implementation specify installation, supported owner versions and bindings, composition, exports, route/settings schema, modes, permissions, resource contribution, error/state semantics, storage register (no personal persistence), lifecycle and minimal independent consumer. No consumer copies workflow code or relies on undocumented internals.

## 7. Acceptance criteria

G1 requires the complete specification, descriptor and index to agree, owner acceptance under the development protocol and feasible required contracts. The package decision is subject to USER-06; the design does not claim a shipped User package. The following conditions apply to any selected implementation of the reusable responsibility.

| Gate | Outcome / requirement reference | Acceptance condition |
|---|---|---|
| G2 | Encapsulation (§1, §5) | Complete supported views, typed presentation bindings, messages/help, settings, documented public contract if packaged; no User persistence, private owner imports, business APIs, credentials or duplicate IAM decisions |
| G2 | Directory and lifecycle (F1–F4) | All source projections, controls and outcomes defined; missing/withheld/empty/pending/unknown states distinct, source cursor and bounded work preserved |
| G3 | Independent consumption | Minimal host composes selected workspace from published contracts only, one composition operation and no more than 50 capability-specific lines including adapters; headless absence and embedded-only mode verified |
| G3 | Isolation (§4) | Two installations, two unrelated tenants, parent/child and multiple memberships, concurrent accounts/tabs; attempts at forged context, hidden-field access, direct owner API bypass and late response disclosure fail; sign-out/revocation clears all User-held personal state |
| G3 | Membership/invitation (F2) | Authorised invite, pending acceptance, revoke, join decision, suspension/removal and scheduled change through source; duplicate click, stale digest, denied action, last-owner removal and interrupted response never bypass source or fabricate result |
| G3 | Access/governance (F3) | Read-only versus administrator, eligible/insufficient assurance, independent approval, refusal, revocation and cross-tenant grant attempt; only source-confirmed execution appears complete; no privileged direct setter |
| G3 | Recovery (F4) | Switch group during read/mutation, provider timeout before/after commit, missing optional Profile/Audit/Reporting/Logging, malformed response and incompatible binding; no blind write retry, stale projection or silent success; source recheck remains available |
| G3 | Performance (F5) | At 25 concurrent workspace sessions with 1,000 members in a representative group and 25-row pages, at least 95% of permitted list/refresh interactions render within 2 seconds when owner reads finish within 1 second (development reference host, normal network); no more than four read requests at once per workspace, one mutation per form, no unbounded scan or retained obsolete results; 15-second view limit and safe overload feedback verified |
| G3 | Accessibility, help, localisation (§6) | All enabled screens and owner handoffs complete by keyboard/touch; no serious/critical automated accessibility findings in light/dark plus manual WCAG 2.2 AA and responsive review; 320px reflow, 200% text, missing-message detection, RTL and locale/time formatting; native restricted help never leaks |
| G3 | Data protection and evidence (§3–4) | Protected pages cannot be framed/cached/referred; no personal data in storage, diagnostics, titles or URLs; source evidence remains independent, with no duplicated events; report/export only through separately authorised owners |
| G4 | Integrated operating journeys | Real compatible IAM providers and selected optional providers demonstrate complete group selection, invitation, membership, governed access and reconciliation journeys; owner dependencies and infrastructure accepted separately; verify actual composition cost, resource discovery and upgrade without consumer-source changes |

No unresolved domain ownership decision within this candidate. Separate package adoption remains subject to owner acceptance of reusable value and a complete contract. Published owner contracts determine available runtime surfaces; optional missing providers do not imply implemented enrichment. No test, implementation, integration or operational acceptance follows from this specification.
