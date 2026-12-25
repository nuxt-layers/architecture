# Site Hosting

Decide which hostname serves which site. People connect a domain, prove they control it and publish it safely; the application turns a trusted incoming hostname into one site and its owning scope.

## 1. Purpose and ownership

Site Hosting is the platform's technical service for hosted sites and their hostnames. It saves every application from building its own domain screens, proof checks, hostname-to-tenant lookup and proxy-header handling, and from the takeover and cross-tenant routing defects that follow when each does so differently. It is bound to no proxy, certificate authority, DNS provider, registrar or cloud.

| Who | Outcome |
|---|---|
| Visitors, including anonymous ones | Each hostname reaches only its own site, over a verified route, or nothing |
| Site owners and managers (personal or organisational) | Create a site, use a platform subdomain or their own domain, follow exact setup instructions, see what is blocking publication, and move or release names safely |
| Installation administrators (Domain 2) | Offer platform domains, reserve or block names, stop abuse, settle contested names and see health |
| Infrastructure operators and route providers (Domain 1) | A versioned desired-route plan to apply and a place to report what was applied |
| Consuming artefacts and developers | Trusted hostname resolution, verified site origins and change events without knowing how proof or routing works |

Site Hosting alone owns:

- **hosted sites**: the minimal routable record (identifier, owning scope, label, route profile and state) that hostnames point to;
- hostname rules, claims, exclusive reservations, control challenges, observations and verification decisions;
- platform domains and label allocation, reserved and blocked names, and installation holds;
- bindings, the primary hostname, alias behaviour, moves, transfers, contests and release;
- the desired route plan, recorded route and certificate observations, and trusted hostname resolution;
- its permissions, settings declarations, errors, events, history, HTTP routes, presentation, help and messages.

A hosted site carries no content, pages, branding or legal identity. Physical sites belong to Facility.

| Responsibility outside the artefact | Owner |
|---|---|
| Tenants, groups, memberships and principal standing; sign-in and sessions; access decisions | Identity; Authentication; Authorisation |
| Site names, branding, contacts and other effective settings | Configuration |
| Content, document addresses, document redirects and publication | Publisher and other content owners |
| Head metadata, sitemaps, robots rules and indexability | SEO |
| Proxy, ingress, TLS termination, certificate issuance and renewal, DNS zones, provider credentials and deployment | Infrastructure |
| Buying, registering and renewing domain names; editing DNS records | The domain holder and their registrar or DNS provider |
| Legal title, trade mark disputes, retention duties and holds | Legal Compliance and competent authorities; Privacy |
| Email domain authentication (SPF, DKIM, DMARC) | Mailer and Infrastructure |
| Peer trust between installations | Federation |
| Application assembly, session-to-site consistency and public error pages | Host composition |
| Evidence custody, diagnostic storage, telemetry, message transport, notice delivery, due-work triggering and analytical reports | Audit, Logging, Observability, Message Queue, Notifications, Scheduler and Reporting |

**Trust boundaries.** Request headers, hostnames, DNS answers, HTTP responses and browser input are untrusted. A successful proof shows control of DNS or a web origin at the time of observation, not legal title or a right of access. A resolved site is context, never a permission.

The core is framework-independent TypeScript. Nitro request handling, HTTP routes and Nuxt presentation are separable (ADR-0009, ADR-0019). Headless operation is complete.

**Exclusions.** Wildcard custom domains, IP-literal hosts, path-based site mapping, DNS zone or registrar automation, certificate operations, traffic balancing, content delivery and cross-installation name uniqueness are not provided. Unsupported requests are refused explicitly.

## 2. Functional design and lifecycle

### 2.1 Scopes and ownership

Every record belongs to exactly one installation and one scope.

| Scope | Sites and names | Who acts |
|---|---|---|
| Installation | Installation sites, host-declared hostnames, platform domains, name rules and holds | Explicit Domain 2 authority |
| Organisational | Sites owned by one group in one tenant; organisations, clubs and departments use their group | People and services with permission in that group |
| Personal | Sites owned by a person's personal group; disabled unless the installation enables them | That person only, apart from audited recovery |

A tenant is the isolation boundary; a site always has exactly one owning group within it. The creator is provenance only and keeps no access after leaving. Group or tenant parentage, payment, DNS control and administrator titles confer nothing. No record is shared between scopes: cooperation happens only through a transfer (§2.6). Public visitors see only the effect of an active binding.

Domain 2 may see and hold a hostname by exact name to stop abuse, but gains no tenant content, membership or general browsing of tenant records, and can never assign a custom domain without current proof from the recipient.

### 2.2 Hostname rules

One canonical form is used for storage, comparison, proof and resolution: lower-case IDNA2008 A-labels, without a port or trailing dot. Unicode input is mapped with non-transitional UTS #46 processing and every label must then be valid under IDNA2008. Show both forms for internationalised names and warn before accepting mixed-script labels.

Accept at most 253 characters and 63 per label. Refuse IP literals, single labels, wildcards, underscores, a public suffix itself (including private suffix entries), special-use names, reserved or blocked names, installation-declared hosts and, for custom claims, names under a platform domain. A development installation may allow named special-use suffixes; production refuses that setting. Matching is always exact: `example.com` and `www.example.com` are separate names, and holding one gives no right to another. Every refusal says which rule applied, without revealing who holds any name.

Three kinds of hostname exist:

| Kind | How control is established |
|---|---|
| `custom` | DNS proof, or the optional HTTP proof (§2.4) |
| `platform` | Allocation of one label under an installation-owned platform domain |
| `installation` | Declared by the host deployment for installation sites; cannot be created, changed or released through any user interface |

A platform domain's registrable domain must differ from that of every installation hostname, so tenant subdomains cannot interfere with administrative cookies. A deployment may permit a shared registrable domain only by also confirming that all session cookies are host-only. Released platform labels are quarantined before another scope may take them; the previous scope may reclaim them at once.

### 2.3 Sites and hostname lifecycle

A hosted site is `active`, `paused` or `archived`. Pausing stops resolution without losing bindings; only an explicit resume restores it. A site can be archived only when it holds no reserved hostname; its identifier is never reused. Each site has one **route profile**, chosen from values the host declares (for example a public website), which tells the route provider which application surface to target. No user can name an arbitrary target.

| Hostname state | Meaning | Leaves by |
|---|---|---|
| `pending-proof` | Claim recorded; nothing reserved | Proof → `verified` or `contested`; cancel → `released`; expiry → `expired` |
| `verified` | Control shown; name exclusively reserved; not live | Activate → `activating`; release |
| `activating` | Route requested; awaiting confirmation | Matching confirmation → `active`; release |
| `active` | Resolving | Release → `withdrawing` |
| `contested` | Control shown, but another claim holds the reservation | Promotion → `verified`; cancel or expiry |
| `withdrawing` | No longer resolving; awaiting route removal | Confirmation, or 72 hours → `released` |
| `released`, `expired` | Terminal; history only | Only a new claim |

`verified`, `activating`, `active` and `withdrawing` hold the reservation. **Suspension is not a separate state**: a claim carries a set of independent holds, and resolves only when it is `active`, its site is active and the set is empty.

| Hold | Placed and lifted by |
|---|---|
| `owner-paused` | The owning scope |
| `proof-lost`, `proof-stale` | Revalidation; lifted by a successful check |
| `scope-suspended` | Verified Identity lifecycle facts |
| `installation-hold` | Authorised Domain 2 decision; the owning scope cannot lift it |
| `recovery` | Restore recovery (§2.9) |

**SH-01 invariants.** Within one installation a hostname has at most one reservation. Unproven claims reserve nothing, so several scopes may hold pending claims for the same name, none learning of the others, and nobody can block a rightful holder by claiming first. One scope cannot hold two open claims for one name; repeating the request returns the existing claim. A verified name, its binding, routing readiness and certificate readiness are always reported separately.

### 2.4 Proof of control (SH-02)

Each claim receives its own challenge of at least 256 random bits. The default method is a DNS TXT record:

- name `_nl-challenge.<hostname>`;
- value `nl-site-verification=<token>`.

The token is published in public DNS and is therefore not a secret; its value lies in being bound to one claim. Show it only to people who may manage that claim. The record must remain published for as long as the name is held.

Query the deployment's configured validating resolvers. Do not follow a CNAME from the challenge name. Other TXT values may coexist; store only whether the expected value was present, its TTL and the observation facts. A check returns one of:

| Result | Meaning |
|---|---|
| `matched` | The expected value was present |
| `not-found`, `mismatch` | A definite negative answer |
| `indeterminate` | Timeout, server failure, failed DNSSEC validation, unreachable resolver or contradictory answers; proves nothing |

The optional HTTP method, disabled by default, fetches `https://<hostname>/.well-known/nl-site-verification/<claimId>` from the claimant's **own** server. It is refused when the name resolves to any installation ingress target, because the platform answering for itself would let anyone claim a dangling name; Site Hosting never serves claim tokens. Fetch over validated TLS only, follow no redirects, read at most 1 KiB, time out after five seconds and connect only to vetted public addresses, pinned against rebinding. HTTP proof is rechecked like DNS proof until the name points to the installation; the holder must publish the DNS record before activation.

Pending claims are checked automatically with increasing intervals (1, 2, 5, 15 minutes, then hourly) until proof or expiry, and on request no more than once every 30 seconds. A pending claim's token and expiry can be renewed; after expiry a new claim is needed.

**Setup instructions** give, for the chosen method, the exact records to create, each name both in full and relative to its registrable domain: the challenge, the address or alias records that point the name at the installation (from deployment-declared ingress targets, noting that an apex cannot use a CNAME), and any CAA entry needed for the certificate issuer. Each check also reports, as advice only, whether the name points at those targets and whether CAA would block issuance. A content delivery network or proxy in front can make these differ legitimately.

### 2.5 Activation, maintenance and routing (SH-03, SH-04)

Activation requires a `verified` claim, an active site, no holds and, for a custom name, a successful DNS proof within the last hour (checked then if older). A claimant may ask for automatic activation when making the claim; this needs publication permission then and again when it takes effect.

Activation adds the name to the **desired route plan**: hostname, site, route profile, claim revision and plan generation. The route provider applies it and reports an observation containing the revision applied, certificate state, certificate identity and expiry, and observation time. The claim becomes `active` only when a trusted observation confirms **that revision** and a currently valid certificate covering the exact name. A request accepted by a provider is not an applied route. Pending activation stays pending, is flagged after 24 hours and is never silently rolled back. Installation hostnames are the one exception: they resolve once declared, so that first start and single-site applications can work, because the declaring deployment is itself the route authority. Their route and certificate readiness is still observed and reported.

The provider may be automated or operator-mediated: an authorised operator workload applies the plan with infrastructure tools and reports the observation through the same interface.

While active:

- A later failed or missing route or certificate observation marks the binding `degraded` and alerts its managers and operators. It keeps resolving, so a late report cannot take sites offline.
- A name has one **primary** per site at most. The first name activated becomes primary. Changing it is atomic and needs an active target.
- Every other name on the site is an alias that either redirects to the primary (default; permanent, preserving path and query) or serves directly. While the primary cannot serve, aliases serve directly.
- Releasing or moving the primary requires choosing another active name or confirming that there will be none.
- A name may move between sites of the same scope without new proof. A move or route profile change takes effect in resolution at once and gets a new route revision; the name stays active and is flagged `degraded` if confirmation is overdue.

**Revalidation.** Recheck each held custom name daily, and at once after a contest, a transfer request, a hold being lifted or an operator request. A definite negative starts a grace period (72 hours by default) with warnings. If the record is still definitely absent after at least three checks across that period, place `proof-lost`. An indeterminate result never counts towards this. However, if no check has succeeded for the maximum proof age (30 days), place `proof-stale`. A successful check clears either hold. A claim under `proof-lost` for a further 30 days is released.

### 2.6 Transfers and contests

**Planned transfer between scopes.** The holder creates a single-use transfer code, valid for seven days, and passes it to the recipient outside the system. No interface searches for recipients. The recipient redeems it against one of their sites, which creates their own pending claim with a new challenge. The holder's binding continues until the recipient's proof succeeds; then, in one transaction, the old claim is released and the new one becomes `verified`, followed by activation if the recipient holds publication permission. A transferred active name stops resolving from commitment until the recipient's route is confirmed; both sides are told this before they act. The recipient's name rules and limits apply. Platform names need no DNS proof. Either side may abandon before commitment. An invalid, used or expired code gives the same refusal. Nothing else passes with the name: no site, history, settings or permissions.

**Contest.** When a second claim proves control of a reserved custom name, it becomes `contested` and the holder is rechecked immediately. Both sides are told that a contest exists, never who the other is.

- If the holder's proof is still present, the holder keeps the name. The contested claim waits until it expires, one claim-expiry period after the contest began; only a transfer, release or adjudication changes the outcome.
- If the holder's proof is definitely absent, place `proof-lost` at once, without the usual grace, after confirming with three checks over one hour. Unless the holder restores it within the contest window (72 hours by default), release the old claim and promote the earliest contested claim whose proof still succeeds.
- Domain 2 may adjudicate with recorded evidence: hold or release either claim. Promotion always requires current proof.

Whenever a reservation ends, the earliest contested claim whose proof still succeeds is promoted; a claim proven while the holder is withdrawing waits in the same way.

A name that was sold or lapsed therefore moves to its new holder without operator action, while a party that merely copies a token or claims first gains nothing.

### 2.7 Trusted hostname resolution

Resolution has two steps, both supplied by Site Hosting so hosts need not interpret proxy headers.

1. **Derive the authority.** From the connection's peer address, `Host` (or `:authority`), `Forwarded` or `X-Forwarded-*` values and the deployment's trusted proxy ranges, return one canonical authority. Honour forwarding values only from a trusted peer, walking the chain from the nearest hop. Conflicting, repeated or malformed values are `untrusted`.
2. **Resolve.** Return one of the outcomes below.

| Outcome | Meaning | Default request handling |
|---|---|---|
| `resolved` | Scope, site, route profile, canonical origin, binding revision, freshness and any redirect | Continue or redirect |
| `unknown` | No resolving binding; pending, released and never-claimed names are indistinguishable | 421 |
| `suspended` | Held or paused; no reason disclosed | 404 |
| `untrusted`, `invalid` | Authority cannot be trusted or parsed | 400 |
| `unavailable` | Current state cannot be established | 503 |

There is never a default site or tenant for an unrecognised name. Resolution needs no user session, IAM call, DNS query or per-request database read. Each instance holds an immutable snapshot of resolving bindings and refreshes it when the routing generation changes, checking at least every five seconds. A withdrawal or hold is therefore effective on every healthy instance within 30 seconds. If the store is unreachable, serve the last snapshot marked `stale` for no more than the outage grace (five minutes), then return `unavailable`. An instance with no snapshot returns `unavailable`.

The host must carry the resolved scope with the request, treat it as a restriction on any signed-in context and refuse a mismatch. Caches built by consumers must include the site and binding revision in their keys.

### 2.8 Commands, concurrency and lifecycle events (SH-06)

Every command carries a command identifier and, when changing a record, its expected revision. Repeating an identical command returns the original result; reuse with different input is refused. A one-time secret is never disclosed again: a repeated transfer offer returns the offer without its code, and the holder cancels and makes a new offer if the code was lost. Reservation uniqueness is enforced in the store, so of two concurrent proofs one reserves and the other contests. Checks and observations carry the claim revision and are discarded if stale. Each committed change updates the record, history, routing generation and outbox together. External calls never occur inside a transaction. An interrupted command is either committed or not; its result can be queried.

Identity lifecycle facts are applied idempotently: suspension, or archiving a group, places `scope-suspended`; restoration lifts it; tenant closure, group dissolution or account deletion stops resolution at once, then releases the scope's names and archives its sites. A group moved to another tenant is held until its sites are transferred. Because events can be lost, reconcile the standing of every scope with a resolving name at least every 15 minutes. During an Identity outage existing bindings keep resolving and changes are refused.

**Due work.** A trigger at least once a minute runs pending and revalidation checks, expiries, grace and contest deadlines, route and certificate follow-up, scope reconciliation, outbox delivery and retention. Items are leased, so overlapping runs are safe; missed runs are caught up oldest first. Each run is bounded by its deadline, leaves unfinished work due, and retries failures with increasing delay up to one hour. An operator can request earlier work but cannot skip a check or mark it successful. Cancelling a claim or offer cancels its pending work.

### 2.9 Retention, backup and recovery

Released, expired and superseded records become minimal history (hostname, scope, site, actor reference, action, reason, revisions and times), retained for 400 days by default and then erased, unless a qualified hold applies. Challenge tokens and transfer code digests are erased when their claim or offer ends. Do not store unrelated DNS values, raw responses or visitor requests.

Privacy disposition removes or minimises personal references while keeping the minimum needed to prevent immediate takeover, and reports anything retained and why. Account or tenant closure never leaves a resolving name.

Back up claims, sites, rules, history and outbox consistently. After restoring an earlier state, place `recovery` on every custom and platform binding: custom names lift it only after successful proof and standing checks; platform names after operator reconciliation against surviving history. Installation hostnames resume first. Then republish the complete desired plan.

### 2.10 Capacity and performance

Reference workload: one installation, 1,000 tenants, 10,000 sites, 50,000 held names, 5,000 resolutions per second per instance, 20 management requests per second and two instances.

| Concern | Requirement |
|---|---|
| Resolution | From a warm snapshot, p95 ≤2 ms and p99 ≤10 ms; unknown-name floods cause no store reads |
| Management | p95 ≤500 ms and p99 ≤2 s, excluding external checks |
| External checks | Five seconds per lookup, 15 seconds overall; 8 concurrent by default, at most 32, shared fairly between scopes |
| Revalidation | All due names checked within the interval plus one hour; restore recovery of the reference workload within 30 minutes with healthy resolvers |
| Snapshot | Reference workload within 256 MiB per instance; rebuild within 10 seconds |
| Input and pages | Request bodies ≤64 KiB (imports ≤1 MiB, 500 names); pages 50 by default, at most 200 |
| Abuse | Per scope: 10 sites, 50 held names, 10 pending claims and 20 new claims a day by default. Per actor: 10 transfer code attempts an hour |

At a limit, refuse new work with a specific error and keep existing bindings serving. Instances are stateless apart from rebuildable snapshots; due work uses fenced leases so instances can be added safely.

## 3. Public interfaces

### 3.1 Information models

Identifiers are opaque UUIDs. Instants are canonical UTC from Clock. Revisions are positive integers. All records carry installation and scope, and are restricted to that scope unless stated.

| Field | Type | Meaning and constraints |
|---|---|---|
| Scope | `installation`, or `organisational`/`personal` with tenant ID where Identity supplies one and owning group ID | Taken from verified context and stored records, never trusted from input alone |
| Site | siteId, scope, label (1–80), routeProfile, state, primaryClaimId?, createdBy, timestamps, revision | Label unique within its scope |
| Domain | claimId, siteId, hostname, unicodeName, kind, state, holds, status (derived headline, §6.3), method?, aliasBehaviour `redirect`/`serve`, autoActivate, expiresAt?, verifiedAt?, lastCheck?, nextCheckAt?, graceEndsAt?, readiness, revision | Personal or business-linked; hostname is public only while resolving |
| Readiness | proof, pointing, route (desired and applied revisions) and certificate, each with state, observedAt and source | States `ready`, `pending`, `failed`, `unknown`; never combined into one “healthy” value |
| Check | claimId, claim revision, result, reason, method, observedAt, resolver reference, TTL? | No other record content |
| RouteEntry | hostname, siteId, scope reference, routeProfile, claim revision, desired `present`/`absent`, generation | Contains no token, person or label |
| RouteObservation | hostname, revision applied, certificate state, certificate names and expiry?, observedAt, provider ID | Accepted only from the bound provider identity |
| PlatformDomain | baseName, audience (`organisational`, `personal`, both), enabled, label rules, revision | Installation scope; labels are 3–63 LDH characters |
| NameRule | name, match `exact`/`subtree`, effect `reserved`/`blocked`, reason code, revision | Installation scope; applies to new claims and reservations, never silently removes a binding |
| TransferOffer | offerId, claimId, code digest, state, expiresAt, revision | Code shown once; recipient identity revealed to the holder only as completed or not |
| Contest | contestId, hostname, competing claim IDs, state, deadline?, decision? | Domain 2 view includes scope references; each scope sees only its own claim |
| Hold | holdId, target hostname/claim/site, reason code, evidence reference, reviewDue, revision | Installation scope |
| CommandResult | commandId, `committed`/`unchanged`/`refused`/`conflict`/`uncertain`, record reference and revision?, error? | `uncertain` never asserts either outcome |
| Page | items, cursor?, asOf, completeness | Stable order with ID tie-break; cursor bound to caller, scope and filter and expiring after five minutes |

Lists filter by scope (authorised first), site, state, status, hold, kind, readiness and exact or prefix hostname, and sort by hostname, state or last change. There is no search across scopes.

### 3.2 Typed operations and HTTP mapping

HTTP base is `/api/site-hosting`. Permissions are prefixed `site-hosting.`. Changing operations take a commandId and applicable expected revision and return CommandResult with the named record. The same rules apply to HTTP, direct invocation and presentation. Queries are side-effect free.

| Typed operation | HTTP method and path | Permission | Input → Output |
|---|---|---|---|
| createSite | POST /sites | sites:manage | scope, label, routeProfile → Site |
| listSites | GET /sites | sites:view | filters, page → Page of Site with primary hostname, name counts and most urgent status |
| getSite | GET /sites/:siteId | sites:view | ID → Site with domain summary |
| updateSite | PATCH /sites/:siteId | sites:manage | label or routeProfile → Site; a profile change issues new route revisions and also needs domains:publish |
| pauseSite / resumeSite | POST /sites/:siteId/pause, /resume | domains:publish | ID → Site |
| archiveSite | POST /sites/:siteId/archive | domains:publish | ID → Site |
| getSiteOrigins | GET /sites/:siteId/origins | sites:view | ID → primary origin, aliases with behaviour, withdrawn names, revision, asOf |
| setPrimaryDomain | PUT /sites/:siteId/primary | domains:publish | claimId → Site |
| validateHostname | POST /hostnames/validate | domains:manage | name → canonical forms, warnings or rule refusal; says nothing about availability |
| claimDomain | POST /domains | domains:manage (autoActivate also domains:publish) | siteId, name, method, autoActivate → Domain and instructions |
| listPlatformDomains | GET /platform-domains | domains:manage | scope → domains open to that audience |
| allocatePlatformName | POST /platform-names | domains:manage | siteId, platform domain, label, autoActivate → Domain, or `name-unavailable` |
| listDomains | GET /domains | domains:view | filters, page → Page of Domain with counts by status for the authorised filter scope |
| getDomain | GET /domains/:claimId | domains:view | ID → Domain and permitted next actions |
| getSetupInstructions | GET /domains/:claimId/setup | domains:manage | ID → records including token |
| renewChallenge | POST /domains/:claimId/challenge | domains:manage | pending or contested claim → new token and expiry |
| checkDomain | POST /domains/:claimId/check | domains:manage | ID → Check and Domain |
| cancelClaim | POST /domains/:claimId/cancel | domains:manage | unreserved claim → released Domain |
| updateDomain | PATCH /domains/:claimId | domains:manage (autoActivate also domains:publish) | aliasBehaviour, autoActivate → Domain |
| activateDomain | POST /domains/:claimId/activate | domains:publish | ID → Domain `activating` or `active` |
| pauseDomain / resumeDomain | POST /domains/:claimId/pause, /resume | domains:publish | ID → Domain |
| moveDomain | POST /domains/:claimId/move | domains:publish | target siteId in same scope, primary choice → Domain |
| releaseDomain | POST /domains/:claimId/release | domains:publish | reserved claim, primary choice, confirmation → Domain `withdrawing` |
| listDomainHistory | GET /domains/:claimId/history | domains:view | page → Page of history |
| offerTransfer | POST /domains/:claimId/transfer | domains:transfer | ID → offer and one-time code |
| cancelTransfer | DELETE /domains/:claimId/transfer | domains:transfer | ID → offer closed |
| redeemTransfer | POST /transfers/redeem | domains:transfer | code, target siteId → new Domain and instructions |
| listTransfers | GET /transfers | domains:transfer | scope, page → own offers and redemptions |
| getCommandResult | GET /commands/:commandId | Original caller, or the view permission for the record | ID → CommandResult |
| importDomains | POST /imports | domains:manage | siteId, names, preview flag → per-name pending claim or refusal; never imports proof |
| exportDomains | POST /exports | data:export | scope, filters, format → versioned JSON or CSV (formula-injection safe) of sites, domains and history, with as-of time, completeness and limitations; no tokens or codes |
| getHostingSummary | GET /reports/summary | reports:view | scope, period → §3.5 measures |
| listPlatformDomainPolicy | GET /installation/platform-domains | platform-domains:manage | page → PlatformDomain records and allocation counts |
| savePlatformDomain | PUT /installation/platform-domains/:baseName | platform-domains:manage | PlatformDomain → record; disabling stops new allocations only |
| listNameRules | GET /installation/name-rules | name-rules:manage | page → NameRule records |
| saveNameRule / removeNameRule | PUT, DELETE /installation/name-rules/:name | name-rules:manage | rule → record; reports existing bindings affected |
| findHostname | GET /installation/hostnames | holds:manage | exact name, reason → claims with state, holds and scope reference |
| listHolds | GET /installation/holds | holds:manage | filters, page → Hold records |
| placeHold / liftHold | POST /installation/holds, DELETE /installation/holds/:holdId | holds:manage | target, reason, evidence, reviewDue → Hold |
| listContests | GET /installation/contests | holds:manage | filters, page → Contest records |
| adjudicateContest | POST /installation/contests/:contestId/decision | holds:manage | hold or release per claim, evidence → Contest |
| getHealth | GET /health | operations:view | → dependency, backlog, snapshot and provider status with times |
| listOperationalIssues | GET /operations/issues | operations:view | filters, page → degraded, overdue or uncertain work without labels or people |
| requestReconciliation | POST /operations/reconcile | operations:manage | name, claim or whole plan → accepted work reference |

Server-only operations have no browser route. Each is bound to a named workload identity or in-process port.

| Typed operation | Caller | Input → Output |
|---|---|---|
| declareInstallationHosting | Host composition at start | installation sites, hostnames, route profiles → validated and recorded, or start refused |
| deriveAuthority | Host request pipeline | §2.7 request facts → authority or `untrusted` |
| resolveHost | Host and trusted consumers | authority → resolution outcome |
| readSiteOrigins | Bound consumer (for example SEO, Publisher, Federation) | siteId within caller's scope → same output as getSiteOrigins |
| checkHostnameEligibility | Bound setting or provider owner | name, scope → valid, and whether held by that scope; never other holders |
| checkCertificateEligibility | Route provider | name → `eligible` only for a desired route, else `ineligible`/`unknown`; gates on-demand certificates |
| getDesiredRoutes | Route provider | after generation, page → RouteEntry changes, or full plan |
| reportRouteObservation | Route provider | RouteObservation → applied, duplicate, stale or refused |
| applyScopeLifecycle | Bound Identity source | event ID, revision, scope, standing → applied, duplicate or stale |
| runDueWork | Scheduler or host trigger | run ID, limit, deadline → processed, remaining and failures |
| applyDisposition | Bound Privacy owner | subject or tenant, instruction → per-category outcome |

Proxies that need certificate gating over HTTP use a host adapter on a private listener; it must not be publicly reachable.

### 3.3 Errors

Source `site-hosting`; message key is `siteHosting.error.<code>`; project through Error Normalisation. Return `not-found` for both absent and inaccessible records. Parameters are limited to the caller's own field, rule, limit and retry time.

| Code (prefix `site-hosting.`) | Category | Meaning; retry |
|---|---|---|
| invalid-input | invalid | Malformed or unknown fields; no |
| hostname-invalid | invalid | Not a valid canonical hostname; no |
| hostname-not-allowed | invalid | A §2.2 rule refuses the name; no |
| unauthenticated | unauthenticated | No valid caller; no |
| access-denied | forbidden | Permission or scope refused; no |
| step-up-required | forbidden | Stronger or fresher sign-in needed; conditional |
| not-found | not_found | Absent or not disclosed; no |
| already-exists | conflict | Duplicate site label or rule; no |
| name-unavailable | conflict | Platform label taken or quarantined; no |
| revision-conflict | conflict | Record changed; refresh, conditional |
| command-conflict | conflict | Command ID reused with different input; no |
| invalid-state | conflict | State or hold prevents the action; conditional |
| proof-required | conflict | No current successful proof; conditional |
| primary-choice-required | conflict | A replacement or explicit none is needed; conditional |
| procedure-required | conflict | Binding policy procedure incomplete; conditional |
| held | forbidden | Installation hold applies; no |
| transfer-code-invalid | invalid | Code wrong, used or expired; no |
| limit-reached | throttled | Quota reached; no |
| rate-limited | throttled | Too soon; yes after the stated time |
| dns-unavailable | unavailable | Resolver cannot be used; conditional |
| dependency-unavailable | unavailable | Required owner, store or trusted time unavailable; conditional |
| evidence-unavailable | unavailable | Mandatory accountable capture cannot be established; conditional |
| not-configured | unavailable | Required binding or setting absent or invalid; no |
| outcome-unknown | unclassified | Commitment uncertain; query the command, unknown |
| internal | internal | Unexpected fault; unknown |

Unrecognised provider or dependency failures use the Error Normalisation generic result. A failed proof is a successful check with a negative result, not an error.

### 3.4 Events, evidence and diagnostics

Committed changes enter the outbox and are delivered at least once, possibly out of order. Consumers deduplicate by event ID, order by record revision and reconcile through queries. An event grants nothing.

Event types (version 1, prefix `site-hosting.`): `site.changed`, `domain.verified`, `domain.activated`, `domain.degraded`, `domain.revalidation-required`, `domain.held`, `domain.resumed`, `domain.contested`, `domain.released`, `domain.transferred`, `primary.changed`. Each carries event ID, type and version, occurrence and recording times, installation, scope, siteId, claimId?, hostname?, record revision, reason code? and correlation. No token, code, label or person is included. Delivery is limited to consumers authorised for that scope.

**Audit** definitions use the same prefix:

| Events | Capture tier |
|---|---|
| Claim created, cancelled or expired; proof result changes; site created or changed; import; export | Standard |
| Activation, release, move, pause and resume, primary change, holds, exact-name lookups, name rules, platform domains, contests, denied privileged actions, restore recovery | Controlled |
| Transfer between scopes and Domain 2 adjudication | Critical |

Each supplies actor or workload, assurance reference, scope, action, record and revision, hostname, outcome, reason, correlation and time. Attempted, denied, committed and uncertain outcomes remain distinct.

**Logging** codes (prefix `site-hosting.`): `check.indeterminate` (warning), `check.blocked-target` (warning), `authority.untrusted` (warning, sampled and counted), `resolution.stale` (warning), `resolution.unavailable` (error), `route.apply-failed` (error), `route.observation-rejected` (warning), `certificate.attention` (warning), `work.overdue` (warning), `lifecycle.reconcile-failed` (error), `rate.limited` (info), `integrity.violation` (critical), `start.refused` (error). Include code, scope, claim and correlation references, attempt and duration; never tokens, codes, headers, credentials or response bodies. Logging failure never changes an outcome or recurses.

### 3.5 Measures and notices

Source measures: sites and names by state, kind and hold; time from claim to verification and to activation (median and p95); checks by result and reason; degraded and overdue counts. Dimensions are scope, site, kind and period. Results state cut-off, completeness and unknowns. Tenant readers see only their scope; installation aggregates carry no tenant breakdown without separate authority.

Notices are requested for: verification, activation, proof failing, certificate attention, hold placed or lifted, contest, transfer completed and release. Recipients are those who currently manage the scope. A notice carries a link, never a token or code, and its delivery never changes a state.

## 4. Roles, permissions and data protection

### 4.1 Permissions

Authorisation decides every protected operation against the stored record's scope, not a scope named by the caller. Roles and grants are configurable; no role name is assumed. Organisation permissions apply to the exact owning group.

| Permission (prefix `site-hosting.`) | Allows | Scope, risk and assurance |
|---|---|---|
| sites:view | Read sites and origins | Group; low |
| sites:manage | Create and edit sites | Group; medium |
| domains:view | Read names, readiness and history | Group; low |
| domains:manage | Claim, allocate, check, configure, cancel and import; see tokens | Group; medium |
| domains:publish | Activate, pause, move, choose primary, release, archive | Group; high |
| domains:transfer | Offer, cancel and redeem transfers | Group; critical |
| data:export | Export hosting data | Group; high |
| reports:view | Read hosting measures | Group or installation; medium |
| platform-domains:manage | Manage platform domains | Installation; critical |
| name-rules:manage | Reserve and block names | Installation; high |
| holds:manage | Look up exact names, hold and adjudicate | Installation; critical |
| operations:view | Read health and technical issues | Installation; high |
| operations:manage | Request reconciliation | Installation; high |

The same group permissions apply to installation sites under Domain 2 assignments, and to personal sites for the person alone. The protected group owner may delegate the group permissions. Guests, anonymous callers and services receive no management permission by default. Break-glass grants none. Authentication recency and assurance follow Authorisation's risk rules; a step-up repeats the whole decision. Recheck authority when deferred work commits: automatic activation whose authoriser has lost it leaves the name `verified`.

Policy may require a procedure for risk-selected actions; Site Hosting consumes verified completion for the exact command and keeps no approval state (ADR-0018). Missing authority or a required procedure refuses the change. A commercial arrangement may narrow limits or disable custom names through Configuration or Policy; its lapse blocks new use and never removes an existing name automatically.

### 4.2 Security

Apply OWASP ASVS 5.0.0 Level 2, with Level 3 controls for transfer, release, platform domains, holds and resolution. Maintain a threat model covering at least:

| Threat | Required control |
|---|---|
| Dangling DNS and subdomain takeover | Per-claim proof always required; platform never answers its own challenge; quarantine for platform labels; continuing revalidation |
| Claim squatting and name enumeration | Unproven claims reserve nothing; no availability answers for custom names; uniform refusals and rate limits |
| Spoofed or smuggled authority, host header poisoning | §2.7 derivation; build absolute addresses only from verified origins |
| Cross-tenant routing or stale routing | Single reservation, exact matching, revisioned observations, bounded snapshot age, no default tenant |
| SSRF and DNS rebinding | Public addresses only, address pinning, no redirects, bounded responses |
| Look-alike names | IDNA validation, both forms shown, mixed-script warning, reserved and blocked names |
| Confused deputy and direct access | Server-side checks at every operation; workload identities scoped to one port |
| Forged route evidence | Authenticated bound provider; revision and certificate name checks |
| Resource exhaustion | Quotas, fair bounded checking, snapshot-only unknown handling |

Protect HTTP commands against CSRF, send management responses with `no-store` and encode all names and reasons on output. Generate tokens and codes with the platform cryptographic random source; store transfer codes only as digests. Provider credentials stay with Infrastructure and the host. Encryption in transit and at rest, data region and provider assurance follow ADR-0014; key lifecycle follows ADR-0020. Unsatisfied controls refuse the affected operation; they are never downgraded.

### 4.3 Privacy

Domain names and the people who manage them can be personal data, especially in personal scope. Use opaque actor references; names are rendered only through an authorised Profile projection by the presenting host. Collect no visitor data. Apply §2.9, Privacy's rights and retention instructions and Legal Compliance's holds and jurisdictional constraints. Publishing a name in DNS or serving it publicly does not make its management record public. Exports contain only the authorised scope.

## 5. Dependencies and composition

### 5.1 Dependencies

All are public contracts or host-supplied ports; none permits private access. “Management” means every protected operation. Resolution-only operation serves existing bindings without IAM calls.

| Dependency | Interfaces | Use | When unavailable or absent |
|---|---|---|---|
| Clock | current-time, temporal-arithmetic | Required | Refuse changes; serve within snapshot bounds using monotonic elapsed time |
| Error Normalisation; UUID Generator; Cryptographic | normalise-error; generate-uuid; content-digests | Required | Refuse the affected operation |
| Authentication; Authorisation | authentication-assertion; access-decision | Required for management | Refuse management |
| Identity | standing-query, directory-query | Required for management and lifecycle | Refuse changes; keep existing bindings |
| Scheduler | schedule-registration | Optional; else a conforming host trigger | With neither, refuse new activations |
| Configuration | effective-settings | Optional | Validated deployment values and secure defaults; invalid selected values refuse affected changes |
| Audit | evidence-intake | Optional | Retain source events for later custody; refuse Critical actions |
| Logging; Observability | diagnostic-intake; signal-intake | Optional | Core behaviour unchanged |
| Message Queue | message-handoff | Optional | Outbox retained; queries remain authoritative |
| Notifications | notice-intake | Optional | State shown in the workspace only |
| Privacy; Legal Compliance | retention-coordination; qualified-constraint | Optional | Refuse affected disposition or action when a mandatory constraint is unknown |
| Policy; Workflow | policy-evaluation; approval-outcome | Optional | Confirmed absence of a binding rule permits action; an unknown or required one refuses |
| Theme Manager; UI | effective-theme; component-library | Optional presentation | Headless remains complete |

Search and Caching are not used: name lists are authoritative scoped queries and the resolution snapshot is owner-local.

SEO, Publisher, Federation, API Gateway, Page Builder, Reporting and Help consume Site Hosting or receive its contributions; Site Hosting does not depend on them. Configuration and Site Hosting exchange facts through separate host-wired ports, with no package cycle.

### 5.2 Infrastructure and host bindings

| Binding | Requirement | Failure |
|---|---|---|
| Database | Application PostgreSQL 18; owner schema `site_hosting`, separate migration and runtime roles, row-level containment and transactional outbox | Refuse changes; resolution follows outage grace |
| Route provider | Applies the desired plan and reports observations; automated or operator-mediated | Names stay pending or become degraded |
| DNS resolution | One or more validating resolvers with restricted egress | Checks are indeterminate |
| Trusted time | Assured UTC through Clock | As Clock above |

The deployment supplies installation hostnames and sites, route profiles, ingress targets, trusted proxy ranges, resolvers, permitted certificate issuers and workload identities. These are not tenant settings and contain no secret values in the settings store. Public suffix data ships as a versioned release input, updated through normal dependency releases. Infrastructure acceptance gates `SH-01` and `SEC-02` apply to the Docker Desktop profile; declared resources are not readiness.

Prefer Node's `dns`, `URL` and `crypto` facilities, with [tldts](../../../RESOURCES.md#tldts) for public suffixes and [tr46](../../../RESOURCES.md#tr46) where needed. Require no DNS daemon, cache server or particular proxy.

### 5.3 Configuration

Declare these settings under `site-hosting.`. The names below identify each setting's meaning; the public contract gives the registered keys in Configuration's key form. Installation values need Configuration authority at installation scope; where marked T, a tenant may only make them stricter. Effective values are captured when an operation starts; shorter periods and lower limits apply to later work and never silently delete bindings.

| Setting | Default and range | Scope |
|---|---|---|
| domains.custom-enabled | true | Installation, T |
| domains.personal-enabled | false | Installation |
| proof.http-enabled | false | Installation |
| proof.claim-expiry-days | 7; 1–30 | Installation, T |
| proof.recheck-hours | 24; 1–168 | Installation, T |
| proof.grace-hours | 72; 1–168 | Installation, T |
| proof.maximum-age-days | 30; 8–30, longer than the recheck interval | Installation, T |
| contest.window-hours | 72; 24–336 | Installation |
| platform.quarantine-days | 90; 30–365 | Installation |
| limits.sites-per-scope, domains-per-scope | 10, 50; 1–1,000 | Installation, T |
| limits.pending-per-scope, claims-per-day | 10, 20; 1–500 | Installation, T |
| history.retention-days | 400; 30–2,555 | Installation, subject to holds |
| resolution.refresh-seconds | 5; 1–15 | Deployment |
| resolution.outage-grace-seconds | 300; 0–900 | Deployment |
| domains.special-use-suffixes | empty | Deployment; development only |
| platform.shared-registrable-domain | false | Deployment |

### 5.4 Composition and operation

One documented composition operation registers the service, request handling, routes, permission, setting, event and error declarations, task handler and selected presentation, within ADR-0012's host integration limit. A headless switch omits presentation.

On start: validate bindings and declarations, check migration compatibility, record installation hosting, build the snapshot, then report ready separately for resolution and management. Refuse to start with duplicate or invalid installation hostnames. During first-start initialisation only installation hostnames resolve. On shutdown stop taking due work, finish or release leases and close connections; committed state needs no flush.

Migrations are versioned and compatible with the previous release during a rolling upgrade. Snapshot, route plan, events and exports carry schema versions. Additive changes are compatible; removing or changing meaning needs a new version and a migration period. Published identifiers `hostname-claim`, `domain-verification`, `site-binding` and `hostname-resolution` are retained. Health reports ready, degraded or unavailable with age and reason; a success is never inferred from an attempt.

No conceptual decision remains open. Operation still requires conforming published contracts from the selected dependencies and a route provider.

## 6. Presentation, help and internationalisation

### 6.1 Experience and workspace (SH-05)

The optional workspace sits in the host's shell and dashboard; the host owns menu placement. It uses only §3.2 operations, so controls reflect permission and the server decides. It is built from shared UI primitives and Theme Manager semantics and follows the [shared visual language](../../standards/presentation-standard.md#22-shared-visual-language). Colours, type, spacing, corner shape and motion belong to those owners; this section fixes structure, hierarchy, wording and behaviour. Infrastructure administration never appears: managers see only their own names' readiness.

Most people connect a domain rarely and know little about DNS. The design therefore:

- **answers "is my site reachable?" first**, then says what is wrong and what to do next, with at most one primary action on a screen;
- **explains in place**, in everyday words, without sending people elsewhere to finish a task;
- **lets people leave and return**, because DNS changes take time: progress is kept and checking continues without them;
- **never suggests more than is known**: proven, published and secure are shown separately.

A rounded workspace has a heading, the current scope (personal, group or installation) and icon-led section navigation: Sites, Domain names, Transfers and, where permitted, Installation and Operations. Changing scope clears lists, forms, tokens and codes.

### 6.2 Visual design

The workspace should feel calm and trustworthy: generous space, few borders, one strong action and colour kept for meaning. Theme Manager alone supplies colour values, type families and scales, spacing, radii, borders, shadows and motion, so every host theme, light or dark, applies unchanged. Site Hosting uses only its published semantic roles and adds no palette or raw values.

**Surfaces and emphasis**

| Element | Treatment |
|---|---|
| Page | `floor` surface; content centred, at most about 75rem wide, with forms and explanatory text at most about 40rem |
| Cards and panels | `base` surface, theme card radius, one edge; no shadow, and no card inside another card |
| Secondary material | `muted` surface for technical detail, examples and disclosures |
| Primary action | `primary` fill, one per screen; other actions secondary or quiet; destructive actions use the danger variant, set apart |
| Links | `link` role, underlined in running text |
| Focus | The theme focus ring, never removed or obscured |

**Typography**, using the theme's semantic scale in descending prominence: hostname on its own page (largest, semibold); page title; section heading; body; supporting text (check times, hints) in a subdued pen that still meets contrast. Sentence case throughout; no all-capitals or text set in images. Record names, values and codes use the theme's fixed-width family.

**Rhythm.** Use the theme spacing scale in three steps: tight within a field, medium between related items, wide between sections. Align content to one left edge. Default density is comfortable; the Domain names table also offers compact.

**Icons** come from the host's approved set, accompany words and never replace them: check (done), clock (waiting), exclamation (needs action), cross-circle (stopped), pause, lock (secure), question mark (not known), copy, external link and chevron (disclosure).

**Motion** is brief and uses theme durations: disclosure, dialog entry and a short “Copied” confirmation. A name that has become live shows a single success banner, without celebration effects. Reduced motion removes all of it.

**Width** follows the container, not the window:

| Container | Layout |
|---|---|
| Below 40rem | One column; section navigation wraps; tables become cards; tracker vertical; primary action full width; dialogs fill the view |
| 40–64rem | One column with wider rows; site cards two abreast; tracker horizontal |
| Above 64rem | Site cards up to three abreast; name page gains a side column for “Manage” and help |

**Components.** Compose the workspace from shared UI primitives:

| Part | Built from and anatomy |
|---|---|
| Frame | `UiWorkspace` and `UiNavigation`: heading, scope label, icon-led sections with the current one marked |
| Status badge | `UiBadge`: icon, headline words and the role in §6.3 |
| Next-step banner | `UiAlert` or `UiSurface`: one sentence on the situation, one on what to do, one action |
| Site card | `UiSurface`: label; main address as a link; badge; “3 names”; next action if any |
| Name row | `UiAdaptiveRow` or `UiTable`: hostname, site, badge, last checked, one action |
| DNS record card | `UiSurface`: purpose, “1 of 2”, labelled read-only values each with a copy button, result line. The record name is shown as most providers expect it (without the domain), with the full name below and a note that providers differ |
| Progress tracker | Ordered list: step number or state icon, step name, state words, time; joined by a line that is solid only up to the last finished step |
| Forms | `UiInput` and `UiSelectMenu`: label above, hint below, error beside the field with icon and words |
| Kind choice | Two large radio cards, each with a title, an example address and what the person will need |
| Confirmation | Modal dialog: question as title, consequences as short lines, typed name where required, Cancel then the named action |
| No records | `UiEmptyState`: plain illustration-free icon, what goes here and the first action |

Each component has default, hover, focus, pressed, disabled, loading, error and, where selectable, selected appearances from the theme's interaction states. Loading uses still or gently fading placeholders matching the final layout, so content does not jump.

### 6.3 Status, progress and wording

Every status uses the same words, icon and badge role wherever it appears. A name shows one headline, taken from the first row that applies; other conditions are listed below it. The server derives it so that lists, filters and pages agree.

| Headline | When | Role | Next-step banner and action |
|---|---|---|---|
| Blocked by an administrator | `installation-hold` | error | “An administrator has stopped this name. Contact your installation's support.” None |
| Stopped | `scope-suspended`, `recovery`, `proof-lost` or `proof-stale` | error | Says which: account or group suspended (no action), being restored (no action), or proof missing: “Put the DNS record back to restore your site.” Check now |
| Paused | `owner-paused` or paused site | neutral | “Visitors can't reach this name while it is paused.” Resume |
| Claimed by someone else | `contested`, or a contest on a held name | warning | Holder: “Someone else has proved control. Keep your DNS record in place.” Claimant: “This name is in use. We'll tell you if it becomes available.” Check now |
| Live, needs attention | `active` with degraded readiness or a proof grace period | warning | Names the failing step and any deadline: “The DNS record is missing. Restore it by 3 January.” Check now |
| Live | `active` with no such condition | success | “Your site is live at this address.” Visit site |
| Publishing | `activating` | info | “We're connecting your site. You can leave this page.” None |
| Ready to publish | `verified` | notification | “The domain is yours. Publish it when you're ready.” Publish |
| Waiting for your DNS record | `pending-proof`; “web file” for HTTP proof | notification | “Add the record below at your DNS provider.” Check now |
| Removing, Released, Expired | the matching state | neutral | Says what happened and when; offers “Add again” once ended |

An unchecked or unavailable readiness value reads “Not yet checked” or “Cannot check just now”, never as success or failure. People without the needed permission see the situation and “Ask someone who manages domain names”.

The **progress tracker** shows four steps: *Prove it's yours*, *Point it here*, *Connect*, *Secure*, corresponding to proof, pointing, route and certificate readiness. Each shows done, waiting, needs action or not known, with when it was checked and, if unfinished, why. Platform names omit the first two.

**Words.** Say “domain name”, “DNS provider”, “main address” and “publish”. Never show state identifiers or error codes as the message, and never blame the reader. Messages say what happened and what to do:

| Situation | Wording |
|---|---|
| Record not found | “We couldn't find the record yet. DNS changes can take up to 48 hours. We'll keep checking until 29 December.” |
| Different value | “There's a record with that name, but not with this value. Copy the value again and replace it.” |
| Lookup failed | “We couldn't reach your DNS provider just now. Nothing has changed; we'll try again.” |
| Refused name | The rule and a way forward: “Leave out ‘https://’ and any path”, “Wildcard names aren't supported: add each name you need” |
| Limit reached | “You've added 50 names, the most allowed here. Release one you no longer need.” |
| Uncertain outcome | “We don't know yet whether that worked. Check before trying again.” with a check action |
| Mixed scripts | “This name mixes alphabets and could be mistaken for another. Check it before continuing.” |

The record shows where checking has reached; it never displays other DNS values.

### 6.4 Screens

`getHostingSummary` has no screen: it is for Reporting and hosts. Settings are managed through Configuration's presentation. Embeddable components are the site domain panel, name setup panel and status badge, identical to those in the workspace and fitted to their container. For public visitors Site Hosting supplies only the outcome and a neutral message key; the host presents any error page.

**Sites** `/site-hosting` — names needing attention appear first, and only when there are any.

```text
Site Hosting · Riverside Rowing Club
[Sites] Domain names  Transfers

Sites                                             [Create site]
! join.riverside.example needs attention               [Fix]
┌ Club website ─────────────┐  ┌ Regatta ──────────────────┐
│ www.riverside.example  ↗  │  │ regatta.clubs.example  ↗  │
│ [✓ Live]        3 names   │  │ [◷ Publishing]   1 name   │
└───────────────────────────┘  └───────────────────────────┘
```

Empty: “A site is one website or app that visitors reach by a domain name. Create your first one.”

**Site** `/site-hosting/sites/:siteId` — main address and badge with Visit; “Domain names” listing each with its role (*Main address*, *Redirects to main*, *Also serves this site*) and *Add domain name*; then “Settings” (name and type of site) and, last and apart, “Pause or archive” saying what each does.

**Domain names** `/site-hosting/domains`

```text
Domain names                      [Add domain name]  [⋯]
[Search names…]  All 12 · Needs attention 1 · Waiting 2 · Live 9
Name                   Site     Status             Checked
join.riverside.example  Club    ! Needs attention   2 h    [Fix]
www.riverside.example   Club    ✓ Live              5 h    [View]
```

The overflow menu holds import, export and density. Rows sort by urgency by default. No matches offers to clear filters.

**Add a domain name** `/site-hosting/domains/new` — one page revealing each choice as the one before is made: *Which site?* (preselected if only one, or create one here), *Which kind?*, *What name?*, then **Add**.

```text
Add a domain name
Which site?   [Club website ▾]
(•) Use a free address          ( ) Use a domain you own
    yourname.clubs.example          www.yourclub.org
    Ready in minutes                You'll add a DNS record
Your address  [regatta______] .clubs.example
Visitors will use https://regatta.clubs.example
[✓] Publish as soon as it's ready          [Add domain name]
```

**Name** `/site-hosting/domains/:claimId`, wide:

```text
Domain names / www.riverside.example
www.riverside.example          [◷ Waiting for your DNS record]
Add the record below at your DNS provider.          [Check now]

(1) Prove it's yours ─ (2) Point it here ─ (3) Connect ─ (4) Secure

┌ 1 of 2 · Proves the domain is yours ────────┐  Manage
│ Type   TXT                           [Copy] │   Publish options
│ Name   _nl-challenge.www             [Copy] │   Move to another site
│ Value  nl-site-verification=3f9c…    [Copy] │   Release
│ Not found yet · checked 1 minute ago        │
└─────────────────────────────────────────────┘  Help
▸ 2 of 2 · Sends visitors here                    Where do I add this?
▸ History and technical detail                    It's not working
[Copy all instructions]
```

Values appear in full on screen. Below 40rem the same page reads:

```text
‹ Domain names
www.riverside.example
[◷ Waiting for your DNS record]
Add the record below at your DNS provider.
[          Check now          ]
● Prove it's yours   Waiting
○ Point it here      Not started
○ Connect            Not started
○ Secure             Not started
(record card, then Manage, then Help)
```

Once live, the records collapse under “DNS records (keep these)” and the banner gives way to the address and Visit.

**Transfers** `/site-hosting/transfers` — two lists, *Handing over* and *Receiving*, each with name, state and expiry. “Receive a name” takes a code and a site. A new code appears once, large and copyable: “Give this to the new owner privately. It works once, until 29 December, and won't be shown again.”

**Installation** `/site-hosting/installation` — tabs *Platform domains*, *Name rules*, *Find a name*, *Holds*, *Contests*. Tables with one add action; contests sort by deadline and show what evidence a decision needs. Empty tabs say there is nothing to decide.

**Operations** `/site-hosting/operations` — health cards by function with check time; then overdue and degraded work, oldest first; *Reconcile* per row and for the whole plan.

### 6.5 Journeys and ergonomics

| Journey | Path, finish and effort |
|---|---|
| Free address | Choose it, type the label, Add. From an existing single site: two entries, no DNS; finishes on the tracker |
| Own domain | Type or paste the name, Add, copy the records to the provider, leave or wait. A notice says when it is ready or live |
| First site | Empty Sites → create → continue straight into Add a domain name |
| Publish | Preselected “Publish as soon as it's ready” when the person may publish and the site has no live name; otherwise one Publish action. Finishes “Your site is live” with Visit |
| Fix a problem | From a notice or list, one step to the name page, open at the failing step with the correction |
| Change the main address | Choose a live name, see where visitors will land and what will redirect, confirm |
| Hand a name over | Holder creates a code → recipient enters it and follows the own-domain path |

- **Reduce typing.** A pasted web address becomes its hostname, shown before use. Trim spaces and accept capitals. Focus the first field; Enter submits; drafts survive a failed request.
- **Explain at the point of need.** “Where do I add this?” describes a provider's DNS settings in general terms; “It's not working” lists the likely causes: doubled domain in the name field, extra quotes, wrong record type, old record still cached. Terms such as CNAME and CAA are introduced only beside the record that needs them.
- **Suggest the obvious next step.** After an apex or `www` name, offer once to add the other as an alias.
- **Waiting.** Refresh at a bounded interval without moving focus, show when checking last ran and will run next, and say the page may be closed. After Check now, disable it until another check is allowed and say when.
- **Actions.** Label by outcome (“Release www.riverside.example”). A disabled action says why; an action the person may not perform is not shown.
- **Confirmation.** Required for release, transfer, move, pause, change of main address and holds. Say what visitors will experience and whether it can be undone, for example “Visitors will stop reaching your site at this name. To use it again you'd have to prove it's yours again.” Release and transfer require typing the name. Request step-up sign-in then and return to the same place.
- **Outcomes.** Keep results on screen, show conflicts with the current value and a reload, and claim no success before it is confirmed.
- **Privacy.** Never keep tokens or codes in URLs or browser storage; changing scope clears them.

Meet WCAG 2.2 AA in light, dark and forced-colour modes: keyboard and touch use with targets of at least 44 CSS pixels where practical, visible focus, logical order, reflow to 320 CSS pixels and 400% zoom, labelled fields, errors tied to inputs, the tracker exposed as an ordered list with state in words, polite announcement of copy and check results, focus returned after dialogs and right-to-left support.

### 6.6 Help and developer documentation

Contribute native help through Help's resource contract (ADR-0011), with context identifiers per screen and action.

| Topic | Audience |
|---|---|
| Sites, platform names and own domains | Managers |
| Creating DNS records, apex and subdomain differences, CAA, propagation | Managers |
| Why a name is pending, degraded, held or contested, and what to do | Managers |
| Primary and alias names, moving, transferring and releasing safely | Managers |
| Platform domains, name rules, holds, adjudication | Installation administrators |
| Route plan, observations, certificate gating, health and restore recovery | Operators |

Essential instructions remain on screen when Help is absent. The root `CONTRACT.md` documents composition, operations, request handling, provider and trigger ports, events, errors, settings and consumer obligations.

### 6.7 Internationalisation

Supply a complete en-GB catalogue under `siteHosting`, with key families `common`, `sites`, `domains`, `setup`, `states`, `holds`, `readiness`, `transfer`, `installation`, `operations`, `confirm`, `errors`, `notices` and `public`. Every headline status, hold, reason code, result and error has a key. Parameters are typed: hostname, count, instant, duration and limit. Additional BCP 47 locales fall back to en-GB. Clock formats instants and durations in the viewer's locale and zone. Hostnames, DNS record values and codes are never translated and are isolated for bidirectional display. Site labels are user content, not translated.

## 7. Acceptance criteria

### Standards

Apply [DNS](../../../RESOURCES.md#rfc-1034) ([RFC 1035](../../../RESOURCES.md#rfc-1035), [2181](../../../RESOURCES.md#rfc-2181)), IDNA2008 ([RFC 5890](../../../RESOURCES.md#rfc-5890)–[5892](../../../RESOURCES.md#rfc-5892)) and [UTS #46](../../../RESOURCES.md#uts-46), [special-use names](../../../RESOURCES.md#rfc-6761), [HTTP semantics](../../../RESOURCES.md#rfc-9110), [Forwarded](../../../RESOURCES.md#rfc-7239), [TLS 1.3](../../../RESOURCES.md#rfc-9846), [service identity](../../../RESOURCES.md#rfc-9525), [CAA](../../../RESOURCES.md#rfc-8659) and [ASVS](../../../RESOURCES.md#owasp-asvs-500). Certificate issuance standards remain Infrastructure's. UK GDPR and the Data Protection Act 2018 apply as qualified by Privacy and Legal Compliance, and accessibility duties include [EN 301 549](../../../RESOURCES.md#etsi-en-301-549) where applicable. No certification or registrar authority is claimed.

### G2 — implementation completion

| Requirement | Condition |
|---|---|
| §§2–3 | Every operation, state, hold, error, event, setting and permission exists with the stated behaviour; each HTTP route maps to one operation and each workspace action to a permitted operation |
| §§5–6 | Root contract, infrastructure requirements, storage register, migrations, help and complete message catalogue are published; no private cross-owner access |

### G3 — independent acceptance

| Requirement | Condition |
|---|---|
| Composition | A minimal host integrates from `CONTRACT.md` alone, headless and with the workspace, within the composition limit |
| SH-01 | Concurrent proofs produce one reservation; pending claims from another scope neither block nor reveal; repeated commands cause one effect |
| SH-02 | Real DNS shows matched, negative and indeterminate results; indeterminate never removes a name before the maximum age; HTTP proof is refused for names reaching the installation and for private or rebinding targets |
| SH-03 | Primary and alias rules, redirects, platform quarantine, name rules and international names behave as specified |
| SH-04 | A real route provider activates only on a matching revision and valid certificate; stale, forged or mismatched observations are refused; a later failure shows degraded |
| Resolution | Spoofed, conflicting, unknown, pending, held and released names never resolve to a site; holds reach all instances within 30 seconds; outage grace ends in `unavailable` |
| Transfer and contest | Planned transfer, lapsed-domain takeover, copied token, holder-retained and adjudication journeys give the stated owner without identifying the other party |
| Isolation | Direct calls across tenants, groups, personal scopes and Domain 2 are refused, including lists, counts, cursors, history, events, exports and command results; departure and revocation take effect before deferred activation |
| Failure | Each §5.1 absence or outage behaves as stated; interruption leaves committed or retryable state; restore recovery serves no unreconfirmed name |
| Performance | §2.10 targets are met against the real database with the reference workload |
| Privacy and security | Disposition and retention complete; no token, code or header in logs or events; threat controls have negative tests |
| SH-05 | Keyboard, screen-reader, mobile and light and dark journeys complete add, verify, activate, change primary, transfer and release; screens match §§6.2–6.5 at 320, 390, 768, 1024, 1440 and 1920 CSS pixels and in a narrow host panel, under the default and one host theme |
| Usability | At least five people unfamiliar with DNS, on desktop and phone, using only the screens: all say within ten seconds of opening a name whether it is live and what to do; at least four add a free address within two minutes; at least four find, copy and enter the records for their own domain; none releases, pauses or transfers by mistake. Failures are corrected and retested |
| Visual quality | The owner reviews the built screens in light and dark against §6.2 and the Presentation Standard's reference evidence and records approval |

### G4 — integrated acceptance

| Requirement | Condition |
|---|---|
| SH-06 | With real IAM and selected providers, a tenant takes a name from claim to public visit and back to release; events, evidence, logs, notices and measures correspond to actual outcomes |
| Consumers | SEO, Publisher and other selected consumers use verified origins and withdraw them after release without a Site Hosting implementation change |
| Context | A session for one tenant cannot act through another tenant's hostname, and consumer caches do not cross sites |
| Provider | The target environment's ingress, DNS, TLS renewal and recovery are demonstrated under Infrastructure's gates; production readiness stays separate |
