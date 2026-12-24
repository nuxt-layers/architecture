# Pricing — Conceptual design specification

Pricing answers what something costs, for whom, under which conditions, and why. It owns price books, commercial adjustments, seller tax schedules, promotions and their budgets, price decisions, quotes and price history. This specification preserves PRI-01–07 (approved 22 November 2026) and the reciprocal Order, Checkout, Shopping Basket, Shop and Subscription boundaries. It defines intended public contracts, not implemented exports or operational readiness.

## 1. Purpose and ownership

Without one price authority, shops, baskets, bookings, subscriptions and billing each calculate differently, lose the reason for a past price and oversell limited offers. Pricing gives all of them one deterministic, explainable answer that can be reconstructed later, natively and without an external pricing engine.

| User | Outcome |
|---|---|
| Seller: an individual, a team or an organisation | Maintain list, member, trade and contract prices, fees and offers; publish safely on a date; quote accurately |
| Approver | Review exact changes and their effect before prices reach anyone |
| Buyer or visitor, usually through a consuming application | See a clear total, what it includes, how long it holds and whether an offer applies |
| Consuming service | Obtain prices, firm quotes, limited-offer holds and rating evidence through one contract |
| Operator | Find stale sources, stuck reservations and failed work without reading commercial data they have no right to |

The headless service is mandatory and useful alone: one seller, one price book and a direct call are enough to publish and calculate a price. Presentation, promotions, tax schedules, restricted audiences, external tariff sources and events are used only when selected (PRI-06).

| ID | Requirement |
|---|---|
| PRI-01 | Pricing is the independent Domain authority for commercial price decisions. No consumer recalculates them from private rule data |
| PRI-02 | Native calculation is deterministic, exact and tied to immutable revisions |
| PRI-03 | Pricing owns its promotion budgets. Membership owns membership benefit and quota facts |
| PRI-04 | Quotes are indicative or conditionally firm. Order owns acceptance and commitment |
| PRI-05 | A qualified external tariff source may be authoritative for an explicitly selected scope, with reconciliation |
| PRI-06 | A headless core with optional presentation in the host |
| PRI-07 | Public commands, queries and events, with reconstructible history |

| Responsibility outside the artefact | Owner |
|---|---|
| Item identity, variants, units, bundles and saleability | Product |
| Stock, capacity, time slots and availability | Inventory, Booking and other capacity owners |
| Membership eligibility and quotas; recurring agreements, entitlements and price-change notice or consent | Membership; Subscription |
| Basket contents, checkout attempts, listings, commission | Shopping Basket, Checkout, Marketplace |
| Acceptance of an offer and the commercial commitment | Order |
| Period charges and proration; invoices; payments and refunds; ledgers and revenue | Billing; Invoice; Payment Gateway; Accounting |
| Which delivery options exist and carrier rates | Logistics or the fulfilment owner; Pricing prices its own delivery tariffs and carries attributed external amounts |
| Legal interpretation of tax, consumer-pricing and promotion rules | Legal Compliance and qualified advisers |
| Publishing exchange rates | A qualified external source through Integrations |
| Identity, sessions, roles and access decisions; approval routing | IAM suite; Workflow |
| Evidence custody, logs, metrics, reports, message transport, shared discovery | Audit, Logging, Observability, Reporting, Message Queue, Search |
| Storefront pages, advertising and the display of legally required wording | Shop, Marketplace or host |

Pricing does not provide cost or margin management, auctions or negotiation, loyalty points, stored value or gift cards, buyer-chosen (pay-what-you-want) amounts, or algorithmic prices personalised from behaviour or profile data.

All price rules, arithmetic, budgets, history and their storage are private to Pricing. Consumers use only the public contract. Caller claims about eligibility, tax, exchange rates and completed purchases are untrusted unless they come from a source authorised under §2.5.

## 2. Functional design and lifecycle

### 2.1 Scope, visibility and sharing

Every commercial record belongs to exactly one installation, tenant and owning group. An individual seller uses their personal group; an organisation uses its own group. The host or trusted caller selects the scope and IAM verifies it. A supplied identifier is never proof of authority.

| Context | Rule |
|---|---|
| Public | Only the effective public fields of a published book with the `public` audience may be read without sign-in |
| Personal | A buyer may read quotes bound to their own verified identity. A person selling uses their personal group under the same rules as any seller |
| Organisation or group | Records are visible only with a permission in that exact group. Parent, child and sibling groups inherit nothing |
| Tenant | Records never cross tenants. A buyer from another tenant is served only through the seller's authorised consumer and receives only their own result |
| Platform | Installation safety limits and reference data shipped with the release (currencies, units, message keys) are shared and read-only. The operator's own offers are ordinary price books of a designated group. Installation administration grants no access to tenant prices |

**Sharing (PRI-18).** An owner may share a price book with named groups in the same tenant for `use` (calculate and quote) or `view` (also read entries). A share is revocable, may expire and grants no permission by itself: the recipient's actor still needs the relevant permission in the recipient group. A quote issued through a share belongs to the issuing group and records the source book's owner. Seller identity, promotion budgets and price-book control remain the owner's; the owner sees aggregate use, not the recipient's buyers. Shares cannot be passed on. Revocation stops new use and leaves issued quotes intact.

### 2.2 Price books and rates (PRI-08)

A **price book** belongs to one seller and has a fixed currency and audience. Each of its revisions also states the tax basis (`inclusive`, `exclusive` or `not-chargeable`) and tax method, optional markets and channels, a selection priority and rounding rules, so none of these changes without approval. The audiences are:

| Audience | Applies when |
|---|---|
| public | To anyone, including unauthenticated visitors |
| general | To any authorised consumer of the seller's scope |
| restricted | A trusted source attests a named eligibility kind, such as membership or trade status |
| agreement | A named buyer and agreement reference match |

Entries price an **offer**: a source-owned reference such as a Product item or variant, a bookable offering, a plan, a fee, a delivery service or a seller's own code, with its unit. An optional seller offer key separates different offers of the same item. A Product reference is checked through Product when that mode is selected; other references are recorded as supplied. Pricing never infers identity or availability from a reference.

Each entry has one charge model:

| Model | Amount for quantity q |
|---|---|
| flat | One fixed amount, whatever q is |
| per-unit | q × unit rate |
| package | Number of packages, rounded up, × package amount |
| volume | q × the rate of the single tier containing q |
| graduated | Sum over tiers of the quantity falling in each tier × its rate, with optional flat tier amounts |
| stairstep | The flat amount of the tier containing q |

Tiers start at zero, are contiguous and use lower-inclusive, upper-exclusive bounds; only the last may be open. A zero-rate tier expresses an included quantity. A quantity outside the tiers is refused.

An entry may add a minimum or maximum amount, a price floor, a one-off set-up fee, and a billing basis: `one-off`, `recurring` (interval and count) or `usage` (unit of measure). Recurring entries may define up to four introductory phases, each with a length in intervals and its own amount, followed by the standard amount. Conditions are limited to quantity range, market, channel and weekly time windows or date ranges in a named IANA time zone, evaluated against the requested service time. Overlapping conditions for the same offer and unit must have different priorities. There are no free-form expressions or scripts.

A free offer is an explicit zero entry. A missing price is never zero.

### 2.3 Publication lifecycle (PRI-09)

Price books, tax schedules and promotions are changed only through revisions.

| From | Action and conditions | To |
|---|---|---|
| — | Create or copy a revision | draft |
| draft | Edit with the expected revision number; discard | draft; discarded |
| draft | Submit; the whole revision validates | submitted |
| submitted | Approve, or reject with a reason, by an authorised actor | approved; rejected |
| submitted, approved | Return to editing, which voids approval | draft |
| approved | Publish from a stated instant | published |

Where independent approval is required (§5.1), the approver is neither the submitter nor any editor of that revision. A configured external procedure may be required; its completion never publishes by itself.

Publication adds an entry to the book's timeline: from this instant, use this revision. The effective revision at time T is the publication with the latest start at or before T. Two publications cannot share a start. Published revisions never change. A future publication may be cancelled. **Stop pricing** publishes an explicit gap from a chosen instant; it never silently restores an older price. Scheduled changes take effect by time alone, without a job.

A start earlier than now is a **correction**: it needs the separate backdating permission, a reason, elevated assurance and independent approval in every case. Pricing reports the quotes and decisions already issued for the affected period and publishes an event. It never alters them, nor any order, charge or ledger entry.

A book is `active`, `suspended` (no new calculation or quote from it) or `archived` (terminal, history retained). A book with published history is never deleted.

### 2.4 Price selection and calculation (PRI-02, PRI-10)

One calculation has one seller scope, one currency and up to 200 lines.

1. Establish context: one seller reference, currency, market, channel, buyer, evidence, the pricing instant and each line's service time. The instant is Clock's current time unless an authorised request names another. Only indicative results may name a future instant, within the configured horizon; only authorised services and price-book viewers may name a past one.
2. For each line, select one entry from matching active books of that seller, owned by the calling group or shared with it. At equal priority an owned book beats a shared one. A matching agreement book wins. Otherwise the highest-priority matching book among public, general and eligible restricted books wins. A restricted book never charges more than the matching general price unless it says so. Publication refuses two books of equal priority that could both match the same context and offer. No match is `no-price`; remaining ambiguity is `price-ambiguous`.
3. Calculate the base charge from the charge model.
4. Apply adjustments in fixed phases: contract, then eligibility benefit, then promotion. Within a phase, apply by ascending priority, then identifier. Document-level discounts are allocated across eligible lines in proportion to their amounts. Percentages apply to the running amount. In each stacking group only the rule best for the buyer applies; an `exclusive` rule suppresses all other promotions on its lines.
5. Apply price floors and line minimum or maximum amounts.
6. Add fees, surcharges and delivery amounts as separate components.
7. Determine tax (§2.5), then round.

For public queries the host, not the visitor, resolves the seller's tenant and group. Buyer identity for agreement prices comes from verified context or an authorised consumer. Offers in a calculation or indicative quote apply without a hold and are marked subject to availability.

An authorised service may pin a published revision, so that an agreement keeps its accepted rates. A withdrawn or superseded revision remains calculable when pinned; the result says so and Pricing does not judge whether the agreement still permits it.

**Arithmetic.** Use exact decimals, never binary floating point. Quantities have up to 18 significant digits and six decimal places and must be whole for indivisible units. Unit rates allow twelve decimal places; money amounts at most 18 significant digits. Each book states its rounding mode (`half-up` by default, `half-even`, `up` or `down`) and whether tax rounds per line or per tax group on the document. Components round to the currency's ISO 4217 minor unit. Residuals go by largest remainder, then line identifier. Component amounts always sum exactly to line and document totals. No amount payable is negative; overflow and incompatible units are refused.

Every result records each component, the revisions and rules used, rejected promotions with reasons, rounding, certainty and an engine version. The same inputs and revisions always reproduce the same amounts. A release that would change them keeps the earlier behaviour available for pinned revisions and recorded results.

**Amount allocation (PRI-16).** For partial fulfilment, amendment, cancellation or return, Pricing splits a quoted or decided line into stated quantities. Parts sum exactly to the original components. It allocates the original price; it decides neither entitlement to a refund nor any new charge.

### 2.5 Tax, currency and supplied facts (PRI-11, PRI-12)

Tax is determined in one of three ways, chosen in each price book revision:

- **not chargeable:** an attributed seller declaration with its reason;
- **seller tax schedule:** an approved, effective revision mapping jurisdiction and tax category to a rate or to exempt or zero-rated treatment, with a source citation and review date. Pricing applies the seller's determination and does not interpret tax law;
- **external determination:** a configured source returns treatment, rate or amount per line with reference, revision and validity.

Inclusive tax is extracted from the gross amount; exclusive tax is added to the net. Zero-rated, exempt, out of scope and unknown are distinct. Unknown tax permits only an indicative result that omits the tax-inclusive total and says why.

A calculation uses one currency. Native multi-currency trading uses a book per currency. Conversion happens only when the seller enables it, using an attributed rate from a configured source with pair, rate, observation time and expiry. Without a current rate there is no converted price.

**Supplied facts.** Eligibility, tax, exchange-rate, external component and completion facts are accepted only from a service identity registered for that fact kind and scope (a source binding), or through a host-bound verification port. Each carries issuer, subject, scope, reference, revision and validity. A buyer cannot attest their own entitlement. Absent optional evidence means the benefit does not apply; absent required evidence holds the result.

### 2.6 Promotions and limited offers (PRI-03, PRI-14)

A promotion revision states scope (offers, books, markets, channels, audience), window, benefit, conditions, stacking, priority and limits. Benefits are limited to percentage off, amount off, fixed unit price, buy-N-get-M free or discounted, and waiving a named fee. Conditions are limited to minimum quantity, minimum subtotal, required offers, first use per subject and coupon code.

Activation is automatic, by a public code, or by issued codes with a use limit each. Issued codes are random with at least 100 bits of entropy and are stored only as digests with a short hint. For v1 use the existing UUID Generator generateUuid(4) contract (122 independent secure random bits; canonical lowercase hyphenated text), never v7, a digest-derived code or a fallback. Code values are secret and distinct from public record identifiers. Verify variant/version, byte/text agreement and atomic digest uniqueness before issuance; bound collision retries and refuse the whole affected batch on exhaustion or generator failure. They are returned in the issuing response and nowhere else; repeating the request returns the receipt without them, so a lost batch is revoked and reissued. Published shared codes are not secrets and need usage limits.

Limits may cap total redemptions, redemptions per subject and total discount value per currency. A per-subject limit needs a trusted subject reference; without one the promotion does not apply. A promotion is `scheduled`, `active`, `paused`, `ended` or `exhausted`. Pausing or ending stops new holds but honours existing ones.

| Reservation transition | Trigger and conditions | Effect |
|---|---|---|
| → held | Firm quote, or explicit reservation lasting no longer than the maximum hold; all limits pass | Consumes capacity atomically until expiry |
| held → committing | The consumer is about to commit the purchase | Capacity stays consumed beyond expiry until the outcome is known |
| held, committing → redeemed | Authorised completion evidence naming the commitment | Final; recorded once |
| held, committing → released | Consumer cancels, or an authorised operator confirms from evidence that no commitment exists | Capacity returns |
| held → expired | Expiry without `committing` | Capacity returns |
| redeemed → reversed | Authorised cancellation or return evidence | Capacity returns only if the promotion revision says so |

A consumer marks `committing` before an irreversible step and must report the outcome. A reservation committing for longer than the configured time raises an exception; it is never released automatically. Late evidence for an expired or released hold succeeds only if the commitment time is within the original hold and capacity can still be taken. Otherwise Pricing records an exception and reports `capacity-lost`; it neither exceeds the budget nor disputes the consumer's commitment. Competing reservations never exceed any limit.

### 2.7 Calculations, decisions and quotes (PRI-04, PRI-13, PRI-15)

| Result | Stored | Holds capacity | Use |
|---|---|---|---|
| Calculation | No | No | Browsing, basket previews and comparisons |
| Simulation | No | No | Staff testing, including a draft revision, with full trace; never a buyer offer |
| Price decision | Yes, immutable | No | Durable rating evidence for Billing, Subscription and other services |
| Indicative quote | Yes | No | A provisional offer that may change or lack evidence |
| Firm quote | Yes | Yes, where limited | A price and its conditions protected until expiry |

A quote binds seller, issuing scope, buyer subject (or an opaque consumer reference), lines, quantities, evidence, components, currency, tax certainty, conditions and expiry, with a digest over them. It is never edited: a changed request issues a new quote that may supersede it.

| State | Meaning and transitions |
|---|---|
| held | Required evidence is missing; no total is promised. A new request may issue a priced quote |
| indicative | Priced without guarantee. May expire, be superseded or withdrawn |
| firm | All required facts are known and capacity is held. May expire, be superseded or withdrawn |
| expired, superseded, withdrawn | Terminal; retained with reasons |

A firm quote requires determined tax, current evidence and every reservation. It is issued completely or not at all. Its expiry is the earliest of the configured validity, evidence and rate expiry and reservation expiry. A later price publication does not change it. Superseding or withdrawing releases held capacity unless the reservation is committing. Withdrawing a firm quote needs a separate permission and reason; whether the seller may lawfully do so is not decided by Pricing.

A quote whose limited-offer hold has been redeemed no longer verifies.

For usage rating, the service supplies the total quantity for the rating period so that tiers apply once to the whole period; Billing owns the period and the charge.

A **bespoke line** prices something with no published entry: an authorised seller records description, unit, amount and tax category on a quote. It is attributed, limited by the configured maximum and never creates a price-book entry.

Before committing, Order, Checkout or another consumer calls **verify quote** with the quote, digest and context. Pricing answers `valid` or `not-valid` with reasons as at a stated time. Verification is not acceptance and consumes nothing.

A sale of several sellers is several independent requests; no response reveals one seller's data to another. A quote does not establish an agreement, payment, stock or a lawful contract.

### 2.8 Price history and advertised prior price (PRI-07, PRI-17)

History answers both "what price applied at T" and "what did we record at K as applying at T". Corrections add records; nothing is overwritten.

Published list prices are not proof of what was advertised. Channel owners record **advertisement observations**: offer, channel, market, amount shown, start and end. For public books Pricing also derives publication periods. A prior-price query returns the lowest observed price for a stated window (30 days by default), its sources and whether coverage is complete, partial or unavailable. Incomplete coverage must not be presented as a qualifying reference price. Legal Compliance and the display owner decide which rule applies and what claim may be made.

### 2.9 External tariff sources and exchange (PRI-05, PRI-19)

Native authority is the default. A source binding may make a named external source authoritative for named price books, using Integrations. Each delivery has a source revision, effective time and complete or incremental coverage. It is validated as a revision and published automatically only if the binding allows it and nothing exceeds its change thresholds; otherwise it waits for approval. Duplicate deliveries have no further effect; out-of-order, partial or conflicting ones are quarantined. An outage keeps the last published revision, shows its age and, beyond the configured staleness limit, stops new firm quotes. It never switches authority automatically. Changing authority is an approved operation with an explicit cut-over instant, an identifier mapping and reconciliation of outstanding quotes.

**Import** accepts versioned JSON (complete model) and UTF-8 CSV (entries and tiers). A preview reports additions, changes, omissions and row errors. Applying it creates drafts only; it never publishes, and omission removes nothing unless the request says replace. The job manifest lists each row as applied, rejected or uncertain. **Export** produces authorised JSON with a manifest and digest, CSV protected against formula injection, or a price-list document through Export when selected. Secrets, codes and other sellers' data are never exported.

### 2.10 Concurrency, repetition and failure

- Each change states the expected revision number; a stale change is refused.
- Operations with effects take an idempotency key, scoped to tenant, owning group, caller and operation. The same request returns the original receipt, subject to current access; a different request conflicts. Receipts are kept at least as long as the records they affected.
- A command commits its state, budget counters, receipt and outbox entry in one transaction, or none of them.
- If the outcome is uncertain, the caller reads the original operation before trying again. Pricing never reports success it cannot prove.
- Publication is serialised per book and capacity changes per promotion.
- Unavailable Clock, access decisions, storage or required evidence intake stops the affected command. Unavailable optional providers affect only their mode.

### 2.11 Scheduled and long-running work

Expiry and effective times are always evaluated from Clock when read, so correctness never depends on a job. Due work releases expired holds, emits effective and expiry events, raises overdue-commitment and stale-source exceptions, relays the outbox and applies retention. Scheduler triggers it when selected; otherwise the host invokes the due-work entry point. It is idempotent, bounded, safe to overlap and catches up after a missed run.

Imports, exports and dispositions are jobs: `queued`, `running`, `cancel-requested`, then `completed`, `partial`, `failed`, `cancelled` or `uncertain`, with progress and a checkpoint. Cancellation stops further batches without undoing committed ones. Jobs resume after interruption and recheck authority before each batch and download.

### 2.12 Retention, disposition and recovery

Published revisions, issued quotes that were relied on, decisions, redemptions and corrections are commercial evidence, retained for the configured qualified period and any hold. Unreferenced indicative and held quotes expire from storage sooner. Archive precedes disposal where history is still required. An authorised disposition previews affected records, then removes or irreversibly pseudonymises buyer references where permitted, keeps amounts and revision evidence, and reports completed, blocked, partial or unknown. Disposition reaches derived copies and is reapplied after restore.

Closing a group or tenant suspends its books and refuses new quotes; records remain until authorised disposition. Restore keeps writes disabled until counters are reconciled with reservations and redemptions, expired holds are settled from consumer evidence and the outbox is replayed. Unreconciled budgets stay closed.

### 2.13 Capacity and performance

Reference workload: 100 tenants, 1,000 selling groups, one million published entries, 100,000 quotes a day, 200 calculations and 20 firm quotes a second with 100 concurrent staff. On the reference environment with local required providers, excluding external sources:

| Operation | Target (p95) |
|---|---|
| Calculation: 1 line; 200 lines | 150 ms; 750 ms |
| Firm quote, 10 lines | 500 ms |
| Reservation or redemption | 300 ms |
| Management page or change | 1 s |
| Publication of a 50,000-entry revision | 60 s, atomically effective |

Limits: 200 lines per calculation; 50,000 entries per revision; 100 tiers per entry; 500 adjustment rules per revision; 20 codes applied to one calculation; 10,000 codes per issue; 500 changes per edit; page size 50 by default, 200 maximum; 256 KiB request body, except a 10 MiB import file. Export files expire after 24 hours. Excess is refused, never truncated. Apply per-caller and per-tenant quotas, with calculation capacity separated from jobs; shed load with `throttled` and retry advice. Instances scale horizontally without affinity.

Published revisions are immutable and may be cached by identifier. Selection caches are keyed by tenant, group, book and publication version and invalidated on publication; public responses carry a maximum age no longer than the configured value or the next scheduled change. Quote validity, evidence, budgets, shares and access are never served from cache. Without Caching, Pricing reads its store.

### 2.14 Logical information model

The logical schema is `pricing`. It needs transactional relational storage with atomic conditional updates and tenant isolation enforced in every key and query. All records carry an opaque UUID, installation, tenant and owning group, a revision number, and created and updated time and actor; these are not repeated below. References never cross scopes except recorded shares. `?` marks optional fields.

| Model | Fields and constraints |
|---|---|
| PriceBook | code (1–64, unique in group); name (1–200); description? (≤2,000); sellerRef (Party or host-qualified seller reference); currency (ISO 4217); audience; eligibilityKind? (restricted); buyerRef? and agreementRef? (agreement); state. Seller, currency and audience fields are fixed after first publication |
| Price book revision settings | taxBasis; taxMode not-chargeable/schedule/external; taxRef? or declaration reason; markets (ISO 3166, 0..250); channels (0..20); priority (0–1,000); roundingMode; taxRounding line/document; mayExceedGeneral (default false) |
| Revision | parentRef (book, schedule or promotion); number (unique, increasing); state (§2.3); basedOn?; changeNote (≤2,000); contentDigest; submittedBy?; approvals (0..10); procedureRef? |
| PriceEntry | revisionRef; offerRef (ownerKind, id, offerKey?); description (1–300); unit; chargeModel; amount or tiers (1..100); minimum?, maximum?, floor?, setupFee?; billingBasis; interval?; phases (0..4); taxCategory?; conditions (0..20); priority. Unique by offer, unit, condition and priority within a revision |
| AdjustmentRule | revisionRef; kind discount/surcharge/fee; phase; benefit; scope; conditions; stackingGroup?; exclusive; priority; label (1–200, buyer-safe) |
| Publication | bookRef; revisionRef or explicit gap; effectiveFrom (Instant, unique per book); recordedAt; publisher; correctionReason?; cancelledAt? |
| TaxSchedule and its revisions | name; jurisdiction; rows of category, treatment, rate (0–1,000 %) ≤1,000; sourceCitation; reviewDue |
| Promotion and its revisions | name; scope; window [from, until); benefit; conditions; stacking; priority; activation; limits (total, perSubject, value per currency); restoreOnReversal; state |
| PromotionCode | promotionRef; digest (unique in scope); hint; useLimit; used; expiresAt?; state; batchRef |
| BudgetCounter | promotion and limit key; consumed; limit. Never negative or above limit |
| Reservation | promotion revision and code?; quoteRef?; subjectRef?; consumerRef; quantity; discountValue; state (§2.6); expiresAt; commitmentRef?; evidence; restored |
| Quote | number (readable, unique in the issuing group); kind; state; issuingGroup; sourceOwners; buyerSubject? or consumerRef; agreementRef?; context; lines (1..200); components; totals; taxCertainty; validUntil?; digest; supersedes?; reasons; engineVersion |
| Line and Component | lineId; offerRef; description; quantity; unit; service time?; entry and revision refs or bespoke author. Components: type base/adjustment/fee/tax/rounding; signed exact amount; tax treatment and rate?; rule ref; safe label |
| PriceDecision | context, lines, components and totals as for a quote; pricingInstant; pinnedRevision?; consumerRef; digest; never changes |
| Share | bookRef; recipientGroup; level use/view; expiresAt?; revokedAt? |
| SourceBinding and SourceFact | kind tariff/eligibility/tax/rate/component/completion; service identity or port; bound books or fact kinds; thresholds; authority epoch. Facts: issuer, subject, reference, revision, observedAt, validUntil, status, digest |
| Advertisement | offerRef; channel; market; currency; amount; from, until?; recorder |
| Exception, Operation, Job, OutboxEvent | type and safe references, status and resolution; idempotency key, request digest, outcome; job state, checkpoint and manifest; event envelope and delivery state |

Money is an exact decimal string with currency; quantities are decimal strings with unit. Times are UTC instants at microsecond precision unless a civil window names its zone. Buyer and subject references and agreement prices are confidential; no names, addresses or contact details are stored. Product, Party, agreement and order references point to external authorities and keep the source revision seen. Migrations are versioned, preserve identifiers and history and never rewrite published amounts.

## 3. Public interfaces

Interfaces: `price-book`, `price-decision`, `quote`, `promotion-redemption`, `price-history`, `pricing-exchange`, `pricing-events`, `pricing-report-source`, `pricing-settings`, `pricing-operations`, `pricing-http`, `pricing-errors`, `pricing-presentation`, `help-resources`, `internationalisation-resources`. The root `CONTRACT.md` publishes versioned serialisable types, validation schemas, a framework-independent typed service and the HTTP mapping.

### 3.1 Common rules

Each protected call receives a server-established caller context (actor or service, installation, tenant, group, assurance, correlation); clients cannot supply it. Commands take an idempotency key (1–128 safe characters) and, when changing a record, an expected revision (`If-Match` over HTTP). Unknown fields are rejected.

A command returns `Result<T>`: operation identifier; outcome `committed`, `not-committed`, `pending` or `unknown`; value or error; recorded time; retry advice. Calculations and queries return their value with `asOf`, certainty (`complete`, `partial` or `unavailable`, with reasons) and source freshness. Lists use an opaque cursor bound to filters, scope and access, valid for 15 minutes. Filters are allow-listed: code or name prefix, quote number, state, audience, currency, offer reference, buyer or consumer reference, dates, kind and the state of a pending version (so approvals can be listed). Sorting is by name, code, updated, effective or expiry time, then identifier. There is no free-text search, arbitrary expression or count beyond what the caller may see.

Status codes: 200 for reads and completed changes, 201 for creation, 202 for jobs and pending results, 400 invalid, 401, 403, 404 (also for hidden records), 409 conflict, 412 stale revision, 413 too large, 429 throttled and 503 unavailable. Errors use Problem Details from Error Normalisation.

### 3.2 Typed operations and HTTP

Paths are relative to `/api/pricing/v1`. Permissions omit the `pricing.` prefix. Each operation is one public typed operation with the same rules whether called directly, over HTTP or from the interface.

| Operations | HTTP | Permission | Input → Output |
|---|---|---|---|
| listPriceBooks; getPriceBook | GET /price-books; GET /price-books/:id | price-books:view | filters → page; book, timeline, warnings |
| createPriceBook; updatePriceBook | POST /price-books; PATCH /price-books/:id | price-books:edit | header (name and description only after publication) → book |
| setPriceBookState | POST /price-books/:id/state | price-books:approve | suspend, resume or archive with reason → book |
| listShares; setShare; revokeShare | GET /price-books/:id/shares; PUT …/shares/:group; POST …/shares/:group/revocation | price-books:share | recipient, level, expiry → share |
| createRevision; editRevision; discardRevision | POST /price-books/:id/revisions; PATCH /revisions/:rid; POST /revisions/:rid/discard | price-books:edit | copy source or changes → revision with validation findings |
| adjustRevision | POST /revisions/:rid/adjustments | price-books:edit | selection and percentage or amount change → draft with preview of changes |
| getRevision; compareRevisions | GET /revisions/:rid; GET /revisions/:rid/comparison | price-books:view | paged entries; added, removed and changed prices |
| submitRevision; returnRevision | POST /revisions/:rid/submission; POST …/return | price-books:edit | → state |
| decideRevision | POST /revisions/:rid/decision | price-books:approve | approve or reject, reason → state |
| publishRevision | POST /revisions/:rid/publication | price-books:approve; past start also price-books:backdate | start instant, reason → publication and impact |
| previewPublication | POST /revisions/:rid/publication-preview | price-books:approve | start instant → changes, large movements, affected quotes and decisions; no change |
| stopPricing; cancelPublication | POST /price-books/:id/stop; POST /publications/:pid/cancel | price-books:approve | instant or publication, reason → timeline |
| listTaxSchedules; getTaxSchedule | GET /tax-schedules; GET /tax-schedules/:id | tax-schedules:view | → schedule and revisions |
| createTaxSchedule; reviseTaxSchedule; submitTaxSchedule | POST /tax-schedules; POST, PATCH /tax-schedules/:id/revisions; POST …/submission | tax-schedules:edit | rows and citation → revision |
| decideTaxSchedule; publishTaxSchedule | POST /tax-schedules/:id/decision; …/publication | tax-schedules:approve | as for price revisions |
| listPromotions; getPromotion; getPromotionUsage | GET /promotions; /promotions/:id; …/usage | promotions:view | → definition; consumed and remaining |
| createPromotion; revisePromotion; submitPromotion | POST /promotions; POST, PATCH …/revisions; POST …/submission | promotions:edit | §2.6 definition → revision |
| decidePromotion; publishPromotion | POST /promotions/:id/decision; …/publication | promotions:approve | → state |
| controlPromotion | POST /promotions/:id/control | promotions:control | pause, resume or end, reason → state |
| issueCodes; listCodes; revokeCodes | POST, GET /promotions/:id/codes; POST …/codes/revocation | promotion-codes:issue | count and limits → codes once; list of hints and states |
| queryPrices | POST /price-queries | None for public books; otherwise prices:calculate | up to 200 offers and context → effective display prices, interval and phases, restrictions, freshness |
| calculatePrice; calculatePrices | POST /calculations; POST /calculations/batch | prices:calculate | context and lines, or up to 20 seller requests → independent results |
| simulatePrice | POST /simulations | prices:simulate | context, lines, optional draft and hypothetical facts → full trace |
| recordPriceDecision; getPriceDecision | POST /price-decisions; GET /price-decisions/:id | prices:calculate | calculation request, optional pinned revision → immutable decision |
| issueQuote | POST /quotes | quotes:issue; firm also quotes:issue_firm; bespoke also quotes:issue_bespoke | kind, context, lines, codes, supersedes? → quote |
| getQuote; listQuotes | GET /quotes/:id; GET /quotes | quotes:view; own subject quotes:view_own | → quote filtered for audience; page |
| verifyQuote | POST /quotes/:id/verification | quotes:view or quotes:view_own | digest, context → valid or reasons, asOf |
| allocateAmounts | POST /allocations | quotes:view | quote or decision line and quantities → exact parts |
| withdrawQuote | POST /quotes/:id/withdrawal | quotes:withdraw | reason → state |
| reserveRedemption; getReservation; listReservations | POST /reservations; GET /reservations/:id; GET /reservations | reservations:manage; reads reservations:view | promotion or code, subject, quantity, value → hold |
| markCommitting; releaseReservation | POST /reservations/:id/committing; …/release | reservations:manage | consumer and commitment references → state |
| confirmRedemption; reverseRedemption | POST /reservations/:id/redemption; …/reversal | reservations:confirm for human decision; reservations:record_outcome for qualified service outcome intake | completion or cancellation evidence → state |
| getPriceHistory; getPriorPrice | GET /history; GET /prior-prices | advertised-prices:view and price-books:view | offer, context, asAt, knownAt or window → evidence and coverage |
| recordAdvertisement | POST /advertisements | advertised-prices:record | observation → record |
| getEvidence | GET /evidence/:resultId | evidence:view | → full rule trace and source facts |
| previewImport; applyImport | POST /imports; POST /imports/:id/application | exchange:import; apply also price-books:edit | file and mapping → report; drafts |
| startExport; downloadExport | POST /exports; GET /exports/:id/content | exchange:export with view permission for each content type | selection and format → job; file |
| getJob; cancelJob | GET /jobs/:id; POST /jobs/:id/cancellation | permission of the originating operation | → progress and manifest |
| listSourceBindings; putSourceBinding | GET /source-bindings; PUT /source-bindings/:id | sources:manage | binding → validated binding |
| changeSourceAuthority | POST /source-bindings/:id/authority | sources:manage and price-books:approve | cut-over and mapping → authority epoch |
| submitSourceTariff; submitSourceFact | POST /source-bindings/:id/tariffs; …/facts | bound service identity | delivery or fact → accepted, duplicate or quarantined |
| listExceptions; resolveException | GET /exceptions; POST /exceptions/:id/resolution | operations:view; operations:manage plus the underlying action's permission | evidence and chosen safe action → resolution |
| getOperation | GET /operations/:id | permission of the original operation | → receipt |
| getHealth | GET /health | operations:view | → readiness, backlog, source age without commercial data |
| previewDisposition; executeDisposition | POST /dispositions/preview; POST /dispositions | records:dispose | subject or records and authority → impact; job |
| queryReportSource | GET /report-source | reports:view | measures, dimensions, period, checkpoint → aggregates or changes |

Server-only entry points, with no HTTP route: `runDueWork` and `relayOutbox` (host or Scheduler workload identity), `getReadiness` and `shutdown` (host). Settings are declared to Configuration and managed through it under `pricing.settings:view` and `pricing.settings:manage`; Pricing adds no settings endpoint.

### 3.3 Events

Events are named `pricing.<name>`, version 1: price-book-published, price-book-stopped, price-book-corrected, price-book-state-changed, share-changed, tax-schedule-published, promotion-changed, promotion-exhausted, quote-issued, quote-expired, quote-withdrawn, quote-superseded, reservation-held, reservation-released, redemption-confirmed, redemption-reversed, source-quarantined, exception-raised, disposition-completed.

Each envelope has event identifier, type, version, tenant and owning group, aggregate identifier, revision and sequence, effective and recorded time, correlation and causation. Payloads carry references and states, never price rules, codes or buyer details. Events are written to Pricing's outbox with the change and relayed at least once through Message Queue. Order is per aggregate only. Consumers deduplicate and reread current state; an event grants no authority and does not prove another owner acted. Authorised replay is bounded by scope and retention and repeats no effect. Without Message Queue, events remain available for later relay and consumers use queries.

Pricing consumes no event as authority. Product retirement, group closure and source changes arrive as source facts or are checked when used.

### 3.4 Errors

Codes are `pricing.<code>` with message key `pricing.error.<code>`, defined in a versioned Error Normalisation catalogue. Precondition failures are known not-committed and not retryable unless stated.

| Codes | Meaning and category | Recovery and disclosure |
|---|---|---|
| invalid-request, invalid-unit, invalid-amount, tier-invalid, rule-conflict, limit-exceeded | Invalid input or definition | Correct the named safe field |
| unauthenticated; assurance-required | Sign-in or stronger sign-in needed | Reauthenticate; no account detail |
| forbidden, not-found | Not permitted or not visible | Same response for hidden and absent records |
| stale-revision, idempotency-conflict, invalid-transition, separation-required | Conflict | Reload, compare or use another approver |
| no-price, price-ambiguous, book-unavailable, unit-mismatch, currency-mismatch | Price cannot be established | Seller corrects books; buyer sees no invented amount |
| evidence-missing, evidence-invalid, tax-unknown, rate-unavailable, source-stale | Required fact absent, invalid or old | Obtain a current qualified fact; offer an indicative result |
| quote-expired, quote-not-valid | Quote no longer applies | Request and confirm a new quote |
| code-not-applicable | Code unknown, used, expired or ineligible | One response for all, to prevent guessing |
| budget-exhausted, capacity-lost, subject-required | Limited offer unavailable | Continue without the offer |
| dependency-unavailable, clock-unavailable, audit-required, storage-unavailable, mode-unavailable | Unavailable; no effect | Retry the same request after recovery |
| outcome-unknown | Commit cannot be established | Read the operation; do not issue a new key |
| throttled | Capacity limit | Wait as advised |
| export-unavailable, import-invalid, hold-blocked | Exchange or disposition cannot proceed | Correct rows or seek custodian review; no hold detail without authority |
| internal-error | Unexpected or malformed failure | Safe correlation reference only |

Expected unpriced lines are returned per line, so one failure does not hide other results; a firm quote fails as a whole. Provider errors are mapped at the adapter; raw text, rules, amounts of others and stack traces are never disclosed.

## 4. Roles, permissions and data protection

Apply ADR-0003, ADR-0005, ADR-0017 and ADR-0018, the Identity and Access, Security and Privacy Standards and Installation Architecture. The IAM suite establishes identity, session, assurance, membership and decisions; Pricing enforces them on every operation, job, export and disclosure, and checks its own resource facts (owner, share, subject and audience). If identity or a decision cannot be established, refuse; only public price queries continue.

### 4.1 Permissions

All are prefixed `pricing.`, scoped to the owning group unless stated, and declared to Authorisation.

| Permission | Allows | Risk |
|---|---|---|
| price-books:view, :edit | Read books and revisions; draft and submit | low, medium |
| price-books:approve | Decide, publish, stop, suspend and archive | high |
| price-books:backdate, :share | Retrospective correction; share management | critical, high |
| tax-schedules:view, :edit, :approve | Read, draft and approve tax schedules | low, medium, high |
| promotions:view, :edit, :approve, :control | Read, draft, approve and pause or end | low, medium, high, high |
| promotion-codes:issue | Generate, list and revoke codes | high |
| prices:calculate, :simulate | Calculate and record decisions; test drafts with trace | low, medium |
| quotes:issue, :issue_firm, :issue_bespoke | Issue the three kinds | medium, medium, high |
| quotes:view, :view_own, :withdraw | Read scoped or own quotes; withdraw | medium, low, high |
| reservations:view, :manage, :confirm | Read, hold and release; discretionary redemption/reversal decisions by humans | low, medium, high |
| reservations:record_outcome | Bound service only: apply already-established, independently verified completion/cancellation evidence for one reservation; no discretionary decision | medium |
| advertised-prices:view, :record | Read history; record observations | medium, medium |
| evidence:view | Read full traces and source facts | high |
| exchange:import, :export | Import; export | high, high |
| sources:manage | Manage source bindings and authority | critical |
| operations:view, :manage | Health and exceptions; recovery | low, high |
| records:dispose | Privacy and retention disposition | critical |
| reports:view | Report source | medium |
| settings:view, :manage | Pricing settings through Configuration | low, high |

Permissions are not fixed roles; the organisation assigns them. Typical bundles are catalogue price editor, approver, sales quoter, promotions manager, finance reader, operator and consuming service. Only `quotes:view_own` is self-scoped; only public price queries are guest-eligible. Delegation follows Authorisation rules and never crosses tenants. Service identities receive only the operations and seller scopes they need and cannot approve prices or represent a buyer's consent.

High-risk actions need the Authorisation assurance floor (AAL2 or stronger); critical actions need phishing-resistant authentication within 900 seconds. Service identities have null human AAL and cannot satisfy either floor. The distinct medium-risk reservations:record_outcome permission is service-only, bound to the verified commitment authority, tenant, owner group, reservation, audience and exact operation. It may record an already-established authorised commercial outcome, including late evidence where the existing capacity rules permit it; it cannot approve a purchase, decide or waive reversal policy, alter capacity or pricing rules, resolve exceptions discretionarily, or act without positive, current independent completion/cancellation evidence. Human confirm/reverse remains high-risk and unchanged. If any human decision or stronger policy is required, hold until that actual authority is established. The typed and HTTP confirmRedemption/reverseRedemption operations select the actor-appropriate permission server-side; callers may not select it. Authority is rechecked when a job runs and at download. Losing membership or a share ends access at the next decision.

### 4.2 Disclosure, privacy and security

- Results are filtered by audience. Buyers see their own components, safe labels and reasons; rule definitions, floors, other buyers' agreements, budgets and source detail need the matching permission.
- Guests reach a quote only through an authorised consumer that holds the buyer's purpose-limited session. Pricing issues no guest tokens. Quote identifiers are unguessable and never sufficient for access.
- Store minimal opaque buyer references. Eligibility is used for the stated calculation only; no profiling, protected characteristics, browsing history or device data may affect a price.
- Privacy supplies purpose, disclosure and rights instructions; Legal Compliance supplies retention, holds and jurisdictional constraints. Pricing applies them to its own records and reports the actual result.
- Treat requests, imports, source deliveries and supplied facts as hostile until validated: closed schemas, size and depth limits, safe CSV and XML handling, plain text only for labels, no executable content or caller-chosen URLs.
- Protect against code guessing, scraping, budget exhaustion by abandoned holds, replay, forged completion and cross-scope inference with quotas, per-subject hold limits (20 by default), uniform refusals, expiry and anomaly signals.
- Encrypt in transit and at rest. Digests use Cryptographic profiles. Connection secrets come from the host and never appear in settings, events, errors or logs.
- Apply OWASP ASVS 5.0 Level 2 and relevant Level 3 controls to price publication, redemption and disposition. No certification is claimed.

### 4.3 Audit, logging and measures

**Audit** (required evidence): `pricing.` price-book-approved, published, stopped, corrected, state-changed, shared, unshared; tax-schedule-published; promotion-published, controlled; codes-issued, revoked; firm-quote-issued, quote-withdrawn, bespoke-price-entered; redemption-confirmed, reversed, resolved; source-bound, authority-changed; data-imported, exported, evidence-viewed; disposition-executed; access-denied; separation-refused. Each records producer, actor or service and assurance, tenant and group, action, target and revision, outcome, reason code, time and correlation, without rules or personal detail. Critical and high-risk changes are refused if evidence intake cannot accept them; routine firm quotes and redemptions commit an outbox assertion with the change and retry, refusing new ones if the configured backlog limit is reached. Successful calculations are not audited individually.

**Logging** codes: `pricing.` request-refused, price-unresolved, evidence-rejected, dependency-failed, source-quarantined, reservation-overdue, budget-exhausted, job-failed, relay-delayed, settings-invalid, throttled, internal-error. Use info for expected refusals, warning for degradation and suspicious refusals, error for failed work. Context is operation, outcome, safe error code, duration, counts, opaque scope reference and correlation. Never log request bodies, amounts, rules, codes or buyer references. Logging failure does not stop pricing and is never reported through itself. Log access is Logging's.

**Signals** for Observability: request rate, latency and errors by operation; unresolved prices; hold, redemption and expiry rates; overdue commitments; job and outbox backlog; source age; dependency state. No tenant commercial values.

**Reporting source:** price changes and approval time; quotes by kind, state, currency and age; unpriced reasons; promotion holds, redemptions, reversals and discount value; exceptions. Dimensions are period, book, promotion, currency, market and channel within one owning group; money is never summed across currencies. Figures state cut-off and completeness and are refreshed within five minutes of commitment. Quoted value is not sales or revenue. Reporting owns report definitions, presentation and export.

## 5. Dependencies and composition

| Dependency | Public contract | Applicability | Behaviour when missing or failing |
|---|---|---|---|
| Authentication | authentication-assertion | Required for protected operations | Refuse; public queries continue |
| Authorisation | access-decision | Required for protected operations | Refuse |
| Clock | current-time, temporal-validation, time-zone-interpretation | Required | Refuse commands, calculations and expiry decisions |
| Configuration | setting-declaration, effective-settings | Required | Affected features are not ready |
| UUID Generator; Cryptographic | generate-uuid; content-digests | Required | Refuse new records |
| Error Normalisation | normalise-error | Required | Safe internal fallback |
| Audit | evidence-intake | Required | As §4.3 |
| Product | product-query | Catalogue-checked offers | New catalogue references refused; existing published prices unaffected |
| Workflow | approval-outcome | External approval procedures | Native approval only where permitted; otherwise hold |
| Legal Compliance | qualified-constraint | Regulated tax, price or retention rules | Affected claim, quote or disposal held |
| Privacy | disclosure-constraint, retention-coordination | Coordinated rights handling | Native authorised disposition; coordination reported pending |
| Integrations | provider-operation | External tariff, tax or rate sources | That mode unavailable or stale; native pricing unaffected |
| Message Queue | message-handoff | Event delivery | Outbox retained; no delivery promise |
| Scheduler | schedule-registration | Unattended due work | Host invokes due work; lazy expiry remains correct |
| Export | generate-file | Price-list documents | Native JSON and CSV remain |
| Caching | cache-read, cache-write, cache-invalidation | Optional acceleration | Read the store |
| Logging; Observability | diagnostic-intake; signal-intake | Optional diagnostics | Pricing continues |
| UI; Theme Manager | component-library; effective-theme | Presentation only | Headless unaffected |
| Host persistence | Transactional PostgreSQL-compatible store with separate migration, runtime and diagnostic roles | Required | Not ready; no temporary substitute |

Membership, Subscription, Marketplace, Booking and other eligibility or offer owners supply facts through source bindings or in authorised requests; Pricing calls none of them. Party references are recorded as supplied by the authorised seller. Reporting, Help and Search-type consumers are not runtime dependencies. Pricing needs no search projection: native filtering is sufficient and confidential prices are not published to shared discovery.

**Consumers** depend on Pricing and Pricing never calls them back:

| Consumer | Uses |
|---|---|
| Product, Shop, Marketplace | queryPrices, calculatePrice; Marketplace listings store an offer reference, not an amount |
| Shopping Basket, Checkout | calculatePrices per seller, issueQuote, verifyQuote, reservations. Baskets keep quote references as observations, not rules or holds |
| Order | issueQuote including bespoke lines, verifyQuote, allocateAmounts, markCommitting, redemption |
| Subscription, Membership, Booking | Plan, fee and time-based prices, quotes and pinned decisions; they own agreements, eligibility and capacity |
| Billing | recordPriceDecision with pinned revisions; Billing owns charges and proration |
| Invoice, Accounting | Authorised historical evidence; no postings or documents from Pricing |

A quote does not create a subscription or change accepted terms. Subscription pins accepted terms and quote revision and checks authorised changes. Material change to a price at checkout requires renewed confirmation by the owner of that step. Payment outcomes are never inferred.

Composition follows ADR-0012 and the Composition Standard: one documented operation, no more than 50 host lines. The host supplies persistence, trusted context, provider ports, workload identities and route placement; the artefact supplies migrations, permissions, settings, errors, events, routes, components, help and messages declaratively. Initialisation validates the schema, migrations, providers and settings; readiness is reported per mode. Shutdown stops intake, finishes or checkpoints work and releases connections; incomplete work is recovered on restart. The core is framework-independent TypeScript; Nuxt integration is separable. A single money model is used; an exact decimal library, preferably [decimal.js](../../../RESOURCES.md#decimaljs), with [Zod](../../../RESOURCES.md#zod) validation and [fast-check](../../../RESOURCES.md#fast-check) for tests, is subject to current licence and security review.

**Compatibility.** Contracts, events, exports and schemas are versioned. Additive optional fields are compatible; changed meaning needs a new major version with a documented transition and at least one minor release of deprecation. Upgrades preserve identifiers, history, outstanding quotes and holds, and tolerate the previous version during a rolling deployment. Maintenance may stop writes while reads continue; it never extends a quote silently.

### 5.1 Configuration

Pricing declares these settings under `pricing.` to Configuration. Precedence is mandatory legal and security floors, installation limits, tenant, then owning group; a narrower scope may only tighten a bound. Changes need `pricing.settings:manage`, are validated together, audited and versioned, and apply to new operations. Issued quotes, holds and published prices keep their recorded values. A missing or invalid setting disables the affected feature; it never loosens a limit. No setting contains a secret.

| Setting | Type and default | Constraints and scope |
|---|---|---|
| approval.independent | boolean, true; false for personal groups | Tenant may require it for all groups; corrections always independent |
| approval.procedureRef | reference, none | Group; requires Workflow |
| publication.changeWarningPercent | decimal, 20 | 0–1,000; group |
| calculation.futureHorizonDays | integer, 366 | 0–1,095; tenant, group |
| quotes.indicativeValiditySeconds | integer, 86,400 | 60–7,776,000; group |
| quotes.firmValiditySeconds | integer, 1,800 | 60–7,776,000; group |
| quotes.bespokeMaximum | money per currency, none (bespoke disabled) | Group |
| reservations.maximumHoldSeconds | integer, 3,600 | 60–86,400; installation maximum, group; limits firm quotes with offers |
| reservations.committingAlertSeconds | integer, 900 | 60–86,400; group |
| reservations.maximumPerSubject | integer, 20 | 1–100; installation, tenant |
| sources.maximumStalenessSeconds | integer, 86,400 | 60–2,592,000; per binding |
| sources.autoPublish | boolean, false | Per binding; still bounded by change thresholds |
| priorPrice.windowDays | integer, 30 | 1–366; group, not below qualified rule |
| public.maximumAgeSeconds | integer, 60 | 0–300; group |
| retention.indicativeDays | integer, 30 | 1–365; tenant |
| retention.evidenceDays | integer, 2,192 | 365–5,478; tenant; a design default that qualified rules must confirm before production |
| evidence.maximumBacklog | integer, 10,000 | 100–1,000,000; installation |

## 6. Presentation, help and internationalisation

Presentation is optional. When selected it covers every staff journey; service and job operations have no control. The host owns shell, branding, sign-in, group selection and route placement. Consumers own buyer storefronts and may embed Pricing's read-only components.

### 6.1 Experience principles

- **Say what will happen.** Each rule, offer and publication shows a plain-language sentence and a worked result before it is committed.
- **One obvious next step.** Each view has at most one primary action. Destructive actions are separate and never preselected.
- **Simple first.** A single price needs only an item, a unit and an amount. Tiers, phases, conditions and time windows appear when chosen.
- **Never guess about money.** Every amount shows its currency and tax basis. Unknown is written as unknown, never blank or zero.
- **Safe to explore.** Drafts and simulations are visibly distinct from live prices and cannot affect buyers.
- **Familiar words.** The interface says *version* for revision, *held offer* for reservation, *checking out* for committing and *record of the calculation* for evidence. Contracts keep their technical names.

### 6.2 Visual design

Apply UX-01–12 and the [shared visual language](../../standards/presentation-standard.md#22-shared-visual-language), with the accepted Configuration workspace as the reference for forms and Logging for operational lists. These are visual references, not dependencies. Use Theme Manager tokens and UI primitives only: no private palette, fonts or spacing values.

Every screen has the same anatomy, inside one rounded workspace:

```text
Pricing › Price books › Retail UK                      [host group switcher]
Retail UK   GBP · prices include tax        (Live) (Draft: 4 changes)
Overview | Price books | Offers | Quotes | Operations        section navigation
[search by name or code] [filters] [sort]              [Primary action]
---------------------------------------------------------------------------
main content (table, form or record)            | context panel
                                                | summary, warnings, history
---------------------------------------------------------------------------
[unsaved changes: 4]                              [Discard]  [Save changes]
```

| Element | Treatment |
|---|---|
| Hierarchy | One page title; a metadata line beneath it; section headings; cards only to group related content, never nested |
| Navigation | Icon and label; current section has a neutral fill and bottom indicator. Sections: Overview; Price books (with tax schedules); Offers (promotions and held offers); Quotes (with price history); Operations |
| Spacing and density | Theme spacing scale. Comfortable density for forms, compact for entry and reservation tables, following the user's preference |
| Numbers | Tabular figures, aligned on the decimal point, currency in the column header or beside the amount. Changes show old, new and signed difference with an arrow and words |
| Actions | One filled primary button; secondary outlined; tertiary as text; destructive styled as danger and worded with the effect, for example *Stop pricing* |
| Status | A passive badge of icon, word and semantic tone, never a button and never colour alone |
| Motion | Brief transitions only to show where content came from; none under reduced motion |
| Empty states | An icon, one sentence on what belongs here and the first permitted action. No decorative artwork |

| Status words | Tone and icon |
|---|---|
| Draft, Not yet active | neutral, pencil or clock |
| Waiting for approval, Scheduled, Held, Checking out | information, clock |
| Live, Active, Firm, Redeemed, Healthy | success, tick |
| Ends soon, Stale, Incomplete, Needs attention | warning, triangle |
| Stopped, Suspended, Withdrawn, Failed, Capacity lost | danger, stop |
| Expired, Archived, Superseded, Released | muted, archive |
| Unknown outcome | warning, question mark, with *Check status* |

Layout follows container width. Wide: content with a context panel. Medium: the panel moves below a sticky summary. Narrow: one column; tables become labelled cards led by name and amount; filters open in a drawer; the save bar stays reachable without covering the focused field. No page scrolls sideways; the tier and comparison tables may scroll inside a labelled region.

### 6.3 Screens

| Screen and route | Layout, content and actions |
|---|---|
| Overview `/pricing` | *Needs your attention*, ordered by urgency: approvals, changes going live within 7 days, overdue checkouts, stale sources, offers above 80 % of a limit, exceptions. Each row says why and links to the exact record. Below: live books and expiring quotes. A new seller sees the three-step start instead |
| Price books `/pricing/price-books` | Table: name, audience, currency, status, next change, last published. Filters for status, audience, currency and waiting for approval. *New price book*. Tax schedules are a second tab |
| Price book `…/price-books/:id` | Header with status; version timeline (past, live, scheduled, gaps); live entries; context panel with audience, sharing and warnings. Primary *Change prices* copies the live version. Secondary: suspend, archive, share, import, export |
| Version editor `…/:id/revisions/:rid` | Persistent *Draft* banner. Entry table with search, inline amount editing and *Add price*; selecting a row opens a side editor grouped as What, Price, When, Advanced. Tabs: Prices, Discounts and fees, Settings, Changes, Try it. Save bar; then *Send for approval* |
| Review (same route) | Summary counts; largest increases and decreases first; large movements flagged; unchanged rows hidden by default; simulator with current and proposed results side by side. *Approve* or *Request changes* with a reason; then *Publish now* or *Schedule* |
| Tax schedules `/pricing/tax-schedules[/:id]` | Rate rows, source citation, review date with overdue warning, version timeline; same draft and approval pattern |
| Offers `/pricing/promotions[/:id]` | Cards or table with plain summary, window, status and budget used as a labelled meter with numbers. Detail: summary, limits, usage, codes, *Pause*, *End*. *Held offers* tab (`/pricing/promotions/held`) lists state, age, expiry and resolution actions |
| Quotes `/pricing/quotes[/:id]` | List by number, buyer reference, kind, total, status, expiry. *New quote* is a two-pane builder: lines on the left, live breakdown on the right. Detail: breakdown, validity countdown in words, check, replace, withdraw, calculation record. *Price history* tab (`/pricing/quotes/history`): as-at and recorded-at selectors, step chart with equivalent table, advertisements and 30-day prior price with coverage |
| Operations `/pricing/operations` | Tabs for Health, Exceptions, Jobs, Sources and Data requests. Exceptions explain what happened, what is safe to do and what will not change |

The overview, lists and tabs show only what the user may see. Record identifiers are secondary, copyable details; names and numbers lead. Item, buyer and group pickers are supplied by the host from their owners; without one, the form accepts a reference and labels it unverified.

### 6.4 Key components

**Price breakdown**, used for quotes, simulations and embedding:

```text
Studio hire, 3 hours                                  £90.00
  Member discount (10%)                               −£9.00
Booking fee                                            £2.50
                                               -------------
Total including VAT £13.92                            £83.50
Firm price until 14:30 today (BST)
Not applied: SUMMER10 (cannot be combined with member discount)
```

Mandatory charges are never collapsed. An indicative or incomplete result replaces the validity line with what is missing and labels the total accordingly; with unknown tax it shows no inclusive total.

**Price entry editor** asks *What are you pricing?*, *How is it charged?* and *How much?* The six charge models are labelled cards with a one-line example (for example *Graduated: first 10 at £5, the rest at £4*). Tier rows fill in each start from the previous end and highlight gaps. Where permitted, a test quantity shows the result from simulatePrice; the interface never calculates prices itself.

**Rule and offer builder** reads as a sentence with fillable parts: *Give [10 %] off [these items] to [members] when [quantity is at least 2], from [date] to [date].* The summary, stacking effect, limits and an example update as it is completed.

**Version timeline** is an ordered list with a visual rail, so it reads correctly without graphics.

Reusable components are the price breakdown, read-only quote view (also for a buyer's own quote), price-book editor, offer builder, quote builder and exception list. Each uses an authorised public service binding, emits navigation and selection events and holds no price rules.

### 6.5 Journeys

| Journey | Steps and operations |
|---|---|
| First price | Name and currency (createPriceBook) → tax and audience settings, one price (createRevision, editRevision) → check and publish (simulatePrice, submitRevision, decideRevision, publishRevision). A sole seller sees these as *Review* and *Publish* |
| Change prices | Change prices → edit or bulk adjust → review differences → send → approve → schedule (createRevision, editRevision, adjustRevision, compareRevisions, submitRevision, decideRevision, previewPublication, publishRevision) |
| Correct the past | Choose an earlier start → see affected quotes and decisions and what stays unchanged → reason, reauthentication, independent approval (previewPublication, publishRevision) |
| Run an offer | Build → preview → approve → publish → watch usage → pause or end; save issued codes (promotion operations, issueCodes) |
| Quote a customer | Choose buyer and lines → live indicative breakdown (calculatePrice) → *Save as quote* or *Make firm* with expiry stated (issueQuote) → check, replace or withdraw |
| Resolve a stuck checkout | Open exception → see evidence and consequences → record completion or confirm no purchase (resolveException, confirmRedemption, releaseReservation) |
| Import | Choose file → map columns → row-level preview → create draft (previewImport, applyImport, getJob) → normal review |

A multi-step journey shows progress, keeps entered values when moving back and resumes from the saved draft.

### 6.6 Feedback, errors and accessibility

| Situation | Behaviour |
|---|---|
| Loading | Skeleton in the final layout; controls that depend on it are disabled with a reason |
| Saving or publishing | Button shows progress and cannot repeat; success states what changed and when it takes effect |
| Validation | On leaving a field and on submit; message beside the field saying how to fix it, with a linked summary for several errors |
| Conflict | Show what changed and by whom where permitted; keep the user's edits for comparison and reapplication |
| Unknown outcome | State that it may or may not have happened; *Check status* reads the original operation; no blind retry |
| Unavailable or partial | Name the affected function and what still works; never present old figures as current |
| Empty or filtered empty | Distinguish *nothing yet* from *no matches*, with *Clear filters* |
| Irreversible action | Confirmation naming record, effect, time and what will not change; initial focus on the safe choice |
| Session, group or access change | Clear protected content, explain, and return to a permitted view |

Meet WCAG 2.2 AA. Every journey works by keyboard alone; the entry table supports arrow-key movement, Enter to edit and Escape to cancel, with an equivalent form. Charts and meters have text or table equivalents. Announce totals, save results and job progress without moving focus; restore focus after dialogs. Targets are at least 44 × 44 CSS pixels where possible. Unsaved edits prompt before leaving. Lists keep filters and position on return, links are deep-linkable without personal data, and no amount or buyer reference appears in a page title or URL. An expiry is shown with its time and zone, is never conveyed by a moving countdown alone and warns before a firm quote lapses.

### 6.7 Help and internationalisation

Settings are edited through Configuration's interface. Reports and audit records are linked, not duplicated.

**Help.** Pricing supplies native help under ADR-0011, contextual to screens, fields and error codes and filtered by permission: getting started, price books and charge models, tax basis and schedules, publishing and corrections, how a price is chosen and stacked, promotions and codes, quote kinds and expiry, reservations, sharing, prior-price evidence, import and export, external sources, privacy and retention, operator recovery and error guidance. Essential instructions and examples appear on the screen itself; Help adds depth. The root `CONTRACT.md` and developer documentation give independent integration examples for each consumer journey, idempotency, uncertainty and events. Pricing maintains them with each release.

**Internationalisation.** The `pricing` message namespace supplies all labels, instructions, statuses, reasons, confirmations, errors and accessible announcements, initially `en-GB`, with key families `screen.*`, `action.*`, `field.*`, `state.*`, `reason.*`, `validation.*`, `feedback.*`, `error.*`, `help.*` and `a11y.*`. Parameters are typed, bounded values. Sentence-style builders use whole translatable patterns, not joined fragments. Negotiate BCP 47 locales with fallback to language then `en-GB`, with validated host overrides and right-to-left layout. Format money, numbers, dates and zones with CLDR; formatting never alters amounts or currency. Book, entry, rule and promotion names are seller content stored as plain text, optionally with variants by locale supplied by the seller; translation workflows belong to Localisation.

<a id="security-compliance-internationalisation-and-standards"></a>

### 6.8 Standards and legal constraints

Use [ISO 4217](../../../RESOURCES.md#iso-4217) currencies, [ISO 8601](../../../RESOURCES.md#iso-8601) time interchange, ISO 3166 markets, [BCP 47](../../../RESOURCES.md#bcp-47-2) locales, [UN/CEFACT Recommendation 20](../../../RESOURCES.md#uncefact-recommendation-20-2) unit codes where exchanged, and [Schema.org PriceSpecification](../../../RESOURCES.md#schemaorg-offerpricespecification) as an optional public mapping by display owners.

For UK trade, relevant duties include the [Digital Markets, Competition and Consumers Act 2024](../../../RESOURCES.md#uk-digital-markets-competition-and-consumers-act-2024) (including total price and mandatory charges), [CMA209](../../../RESOURCES.md#cma209-price-transparency-guidance), the [Price Marking Order 2004](../../../RESOURCES.md#price-marking-order-2004) as amended (including unit prices) and VAT rules. In the EU, [Directive 98/6/EC Article 6a](../../../RESOURCES.md#eu-price-indication-directive-986ec-article-6a) governs prior prices, subject to national variations. UK and EU rules are not interchangeable. Pricing provides total and unit prices, itemised mandatory charges, tax certainty and attributable history so that the responsible owner can comply. Applicability, wording and lawfulness are determined by qualified authorities for the market and date; Pricing makes no compliance claim.

## 7. Acceptance criteria

| ID | Gate | Outcome and references | Acceptance condition |
|---|---|---|---|
| A01 | G2 | Complete contract (§§2–6) | Every operation, model, permission, error, event, setting, screen, help topic and message family exists and agrees with the root contract; no placeholder or private dependency |
| A02 | G3 | Independent use (PRI-01, PRI-06) | A consumer using only `CONTRACT.md` creates, approves and publishes a book and obtains a calculation and firm quote headlessly within the composition limit |
| A03 | G3 | Exact arithmetic (§§2.2, 2.4) | Property tests show reproducible results, component sums equal totals, no negative payable amounts, correct tier boundaries, rounding modes, inclusive and exclusive tax and residual allocation, including zero-, two- and three-decimal currencies |
| A04 | G3 | Selection (§2.4) | Agreement, restricted, general and public precedence, pinned revisions, time windows across daylight-saving changes and ambiguous definitions behave as specified; missing prices never become zero |
| A05 | G3 | Publication (§2.3) | Self-approval where separated, edits after approval, same-start races and unauthorised backdating are refused; scheduled changes apply at the instant without jobs; corrections leave earlier results intact |
| A06 | G3 | Limited offers (§2.6) | Under 100 competing requests no limit is exceeded; replay redeems once; committing holds survive expiry; late evidence, reversal and restore behave as specified |
| A07 | G3 | Quotes (§2.7) | Firm quotes are all-or-nothing, survive later publication, expire on time and fail verification after any material change; bespoke limits apply |
| A08 | G3 | Facts and sources (§§2.5, 2.9) | Self-attested, expired or unbound facts are rejected; duplicate, stale and conflicting tariff deliveries do not publish; outage never changes authority |
| A09 | G3 | Isolation (§§2.1, 4) | Direct typed and HTTP calls across tenant, group, buyer and share boundaries are denied without revealing existence; hierarchy grants nothing; revocation applies to lists, jobs, downloads and caches |
| A10 | G3 | Traceability (§§3–6) | Every route maps to one operation and its permission; every screen control calls an authorised operation; every permission protects a listed operation or Configuration setting; every dependency has a tested absent or failing mode |
| A11 | G3 | Failure and recovery (§§2.10–2.12) | Interrupted commands, jobs and relay resume without duplicate effects; unknown outcomes are reconcilable; required audit failure blocks high-risk change |
| A12 | G3 | Privacy and security (§4) | No rules, codes, personal data or secrets in errors, logs or events; code guessing and oversized input are limited; disposition honours holds |
| A13 | G3 | Performance (§2.13) | Reference workload meets targets with limits enforced and no loss of correctness |
| A14 | G3 | History and exchange (§§2.8, 2.9) | As-at and known-at answers are reproducible; incomplete prior-price coverage is labelled; export and import round-trip into drafts with identical prices |
| A15 | G3 | Presentation, help and messages (§6) | Each §6.5 journey works by keyboard and touch at 320, 768, 1440 and 1920 CSS pixels and in a narrow container, in light, dark and high-contrast themes, with no serious or critical accessibility finding |
| A16 | G4 | Real composition (§5) | Real IAM, Clock, Configuration, Audit and persistence, plus selected providers, complete basket-to-order pricing with holds, partial return allocation and billing rating, including provider outages and restart |
| A17 | G3 | Usability and visual quality (§§6.1–6.4) | At least five first-time users attempt, without coaching: publish a first price, schedule a change, build a two-for-one offer, issue a firm quote and explain its total. At least four complete each task, none publishes or withdraws anything unintentionally, and resulting defects are resolved. The owner approves the composed screens against §6.2 and the reference workspaces |

No conceptual Pricing decision remains open. Qualified tax, legal and retention facts for each market are deployment inputs, and affected modes remain unavailable without them.
