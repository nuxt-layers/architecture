# Payroll — Conceptual design specification

Payroll works out what each worker is owed, gets it approved, tells the worker, and tracks that they, and everyone else owed money from the run, are paid and that the required returns are made. It keeps an exact, explainable and correctable history of every pay decision, whether Payroll calculated it, someone recorded it from elsewhere or an external provider produced it.

## 1. Purpose and ownership

Payroll is an independently consumable domain capability with a complete headless core and optional Nuxt presentation (FAC-D02, EMP-02). It serves employers from a household with one worker to organisations with several legal entities.

| User | Outcome |
|---|---|
| Payroll officer | Sets up an employer, gathers pay inputs, runs pay, resolves exceptions and corrects mistakes |
| Approver and payment releaser | Checks and approves a run; releases payments and returns |
| Worker or delegate | Reads payslips and annual summaries, proposes new pay details and queries pay |
| Consuming artefact | Supplies pay facts and receives qualified status, liabilities and cost measures |
| Rule custodian | Publishes and qualifies the pay rules used for calculation |
| Privacy officer and operator | Restricts, preserves and disposes of records; monitors, recovers and reconciles the service |

Payroll owns employer payroll setups, pay calendars and periods, payee pay profiles (pay parameters, statutory particulars, pay destinations, deduction orders and accumulated balances), pay elements, rule packs, pay inputs, pay runs and their results, pay statements and pay queries, liabilities, payment batches, filings, its operation receipts, jobs and outbox.

| Responsibility outside Payroll | Owner and boundary |
|---|---|
| Engagement, contractual pay basis, working patterns, leave | Employment. Payroll keeps the exact revision it used |
| Observed and approved hours | Time & Attendance |
| Identity of employers, payees and third-party recipients; personal tax identifiers | Party. Payroll keeps references and the snapshot needed to reproduce a run or filing |
| Principals, groups, tenants; sign-in; access decisions | Identity; Authentication; Authorisation |
| Legal interpretation and applicability | Legal Compliance and competent advisers. Payroll applies qualified rules; it does not decide what the law is |
| Ledger, cost recognition, bank reconciliation | Accounting |
| Movement of money and bank credentials | Banks and approved payment providers. Payroll prepares instructions and records their results |
| Card and checkout payments | Payment Gateway, which is not used to pay wages |
| Statutory registration, receipt and acceptance of returns | The competent authority |
| Expense claims, benefit and pension administration, rostering, recruitment | Their own owners, which may supply pay inputs |

The host supplies trusted context, scoped resources, providers, the application shell and policy selection. It implements no calculation, eligibility, approval or lifecycle rule.

Payroll ships no statutory rule content. Calculation for a jurisdiction requires a qualified rule pack or calculator (§2.3), and statutory electronic filing requires a qualified filing adapter (§2.9). One synthetic pack, plainly marked as unusable for real pay, supports verification and help. A deployment without statutory content can still record externally calculated pay, use an external provider or calculate under rules it has qualified itself.

Apply the Architecture, Capability, Identity and Access, Security, Privacy and Presentation Standards, the Information and Persistence models, the Installation Architecture and ADR-0001–0006, 0008–0013, 0016–0022.

## 2. Functional design and lifecycle

### 2.1 Scope and employer setup (PAY-01)

An **employer payroll** is the unit of ownership and access. It belongs to one installation, tenant and owning Identity group, and names one employer (a Party reference), one pay regime, one currency and one IANA time zone. A tenant cannot hold two unclosed employer payrolls for the same employer and regime.

- An organisation or department group normally owns it. A household or sole employer may use a personal group where `personal-employers-enabled` permits; it is private to that person and uses the tenant scope Identity returns for the group. Without a tenant scope there is no access decision, so setup is refused.
- There is no public or platform-wide pay data. Only published rule packs are installation-wide. Installation administrators manage packs, settings and health, not pay records.
- Group or tenant hierarchy, membership and creation confer nothing. Sharing is an Authorisation grant on an employer payroll or a single payee record.
- A person paid by several employers has unrelated records. Payroll never aggregates or matches across tenants. It combines a person's figures within one employer only where the rule pack requires it.

Status is `setup` → `active` ↔ `suspended` → `closed`. Activation needs a confirmed employer reference, at least one pay calendar and an authority mode with its prerequisites. Suspended payrolls permit reading, completion of approved obligations and correction preparation. Closing requires no open run, payment or filing and no unpaid liability. If the owning group is archived or restricted, the payroll is read-only except for authorised completion until it is **transferred** to another group in the same tenant. Transfer needs authority over both, keeps identifiers and history, and causes access to be re-evaluated.

**Authority mode** states who calculates, for an effective range of periods:

| Mode | Meaning |
|---|---|
| `native` | Payroll calculates using a qualified rule pack or calculator |
| `recorded` | An authorised person enters or imports results prepared elsewhere. Payroll checks their arithmetic and never claims to have calculated them |
| `external` | A named provider connected through Integrations is authoritative for calculation and any declared filing or payment facts |

Exactly one mode applies to a period. It changes only at a period boundary with no open run, after opening balances are reconciled and a preview is approved. A failed or unavailable provider never causes silent native calculation. Approval always happens in Payroll.

### 2.2 Calendars, payees and pay elements (PAY-02)

A **pay calendar** has a frequency (weekly, fortnightly, four-weekly, monthly, quarterly, annual or ad hoc), an anchor date, a pay-date rule, a non-working-day adjustment (previous, next or none, with a named holiday list) and an input cut-off in days before pay day. Periods are inclusive civil dates, neither overlap nor leave gaps (except ad hoc), and carry their tax year and period number from the rules. A period with a run cannot be changed; its pay date may be moved with a reason before approval.

A **payee record** links one person (Party), and optionally one Employment engagement, to an employer payroll and calendar. Two engagements make two records. It moves `pending` → `active` → `leaving` → `left` → `closed`. A leaver stays payable for final and later amounts; closure requires no outstanding pay, recovery or filing. A calendar change takes effect at a boundary of both calendars without missing or paying any day twice.

The payee's pay profile holds effective-dated versions of:

- **Parameters** declared by the rules, such as a tax code, contribution category or scheme membership, including date of birth or other statutory particulars only where the rules require them.
- **Pay destinations**: bank account or provider token, or manual payment (cash or cheque). Up to four may split pay as fixed amounts plus one remainder.
- **Recurring elements** and **deduction orders**, such as loans, salary advances, attachment of earnings and subscriptions, with priority, amount or percentage, protected earnings, total to recover, balance and recipient.
- **Opening balances** for a mid-year start or migration, with source evidence.

A destination is `proposed` → `verified` → `active` → `superseded` or `rejected`. With `independent-destination-verification`, someone other than the proposer verifies it. It becomes usable after `destination-cooling-off-hours`, and the payee is notified of every change. A change never alters a released payment batch.

**Pay elements** are earnings, deductions, employer contributions, benefits in kind, reimbursements or information lines. Each has a stable code, a calculation basis (amount, quantity × rate, or percentage of a named base), a rule classification that decides its tax and contribution treatment, a deduction priority and an accounting key. A used element is retired, never deleted or reclassified.

### 2.3 Rule packs and calculators (PAY-03)

A **rule pack** is declarative, versioned, immutable data in JSON format `nuxt-layers.payroll-rules` version 1. It states: jurisdiction and regime; effective period and tax-year definition; covered and excluded worker categories and frequencies; element classifications; parameter schema (type, permitted values, required, sensitive, payee-declarable); accumulated balances; calculation steps; rounding; proration methods; retrospective treatment; validations such as minimum pay; deduction limits; statement content; liability recipients and due dates; filing types; minimum record retention; and known-answer test cases.

Steps run in declared order and may refer only to inputs, parameters and earlier results. The closed set of operations is: sum of classified lines, arithmetic, percentage, fixed amount, marginal bands, single-bracket rate, table lookup, minimum, maximum, proration, conditional selection and rounding. Bands may apply per period or cumulatively over the tax year. A pack has no code, loops or external access and at most 500 steps, 200 parameters and 10,000 table rows.

Where a regime cannot be expressed this way, the host may compose a **calculator adapter**: a pure, version-identified function with the same inputs, outputs, trace and qualification, no input or output access and a five-second limit per payee.

A pack is `imported` → `validated` → `qualified` → `published` → `retired`, or `withdrawn`. Validation checks schema, references, limits and that every test case passes and every step is exercised. **Qualification** records who confirmed which coverage, on what authority and for what period, taken from Legal Compliance where bound, otherwise from an authorised qualifier's recorded evidence. The importer cannot qualify their own pack. An installation publisher makes a pack available to all tenants; with `tenant-rule-pack-import`, a tenant may keep private packs. Each employer payroll selects a version from a period boundary. A newer version never applies itself or alters approved results. Withdrawal stops new calculation and approval and flags affected runs for review.

Calculation is refused, never approximated, for a date, category, frequency, currency or case outside the pack's coverage.

### 2.4 Pay inputs (PAY-04)

A **pay input** is one fact to be paid or deducted, with its payee, element, quantity, rate or amount, earning period or effective date, source and source revision. It is `held`, `accepted`, `consumed`, `rejected` or `superseded`.

| Source | Rule |
|---|---|
| Employment | Where bound for an employer payroll, the only source of pay basis and leave facts for its engagements |
| Time & Attendance | Where bound, the only source of worked units for engagements whose pay depends on them |
| Other artefact or provider | Accepted through `submitPayInput` with a source identity and revision |
| Manual or import | Permitted where no authoritative source is bound for that fact; records the person and evidence |

Submitting the same source revision again returns the original receipt; the same identity with different content is refused. A later revision supersedes an unconsumed input. If the earlier one has been paid, it opens an **adjustment item** (§2.7). A source receipt says whether Payroll accepted the input, never that it was paid. Missing hours or pay basis are exceptions, never zero and never inferred from contracted hours or rosters. A one-off source fact contributes to approved pay once across all runs and payee records. A standing pay basis or recurring element stays accepted and contributes once to each period it covers.

### 2.5 Pay runs (PAY-05)

A run is `regular` (one per calendar period), `off-cycle` (chosen payees and pay date) or `correction` (linked to the run it corrects).

| State | Behaviour |
|---|---|
| draft | Population and inputs may change. Regular runs include every payee due in the period; holding one back needs a reason |
| calculated | Every included payee has a result or a blocking exception. May be recalculated, submitted or cancelled |
| submitted | Locked for review. May be approved, returned to draft with a reason or cancelled |
| approved | Results are immutable. Statements, liabilities and accounting facts follow |
| cancelled | Terminal; inputs are released |

Calculation is a durable job. It commits results per payee, can be cancelled between payees and resumes without duplicates. A run records the digest of each result's inputs, parameters, balances and rule version. Any later change to those marks the result **stale**; submission and approval refuse stale results. A run cannot be approved while an earlier unfinished run holds the same payee's cumulative balances.

**Exceptions** are blocking (missing or held input, missing required parameter, unsupported case, negative pay, unavailable rule or employer evidence, no usable destination for a paid amount) or warnings (below a rule's minimum pay, protected earnings shortfall, net pay changed by more than `review-variance-percent`, new or changed destination, destination shared by payees, pay date already passed, statement due late). Blocking exceptions cannot be overridden: resolve them or hold the payee. Each warning needs an acknowledgement with a reason before submission.

Approval shows totals, changes from the previous run, held payees and warnings, and binds to the exact run digest. With `independent-approval`, the approver did not prepare the run or, since each included payee's last approved run, change its inputs or payee data. The approval records when the approver is also paid by the run. Where a governed procedure also applies (ADR-0018), approval waits for its confirmed completion and then rechecks authority and revision. Approval atomically locks results, consumes inputs, updates balances and deduction orders, creates liabilities and records the outbox events.

Approval may be **revoked**, with a reason, only while no statement has been issued, no payment batch or filing has been released and no posting fact has been delivered. Revocation releases inputs, restores balances and order totals and cancels the run's liabilities and unsent facts. The approval and revocation remain in history and the run returns to draft. Otherwise, correct it.

### 2.6 Calculation rules (PAY-06)

- Use exact decimal arithmetic with an explicit ISO 4217 currency, at least ten decimal places internally and the pack's rounding mode, scale and point. Never use binary floating point. A run has one currency; conversion is not performed.
- The order is: earnings including proration; reductions that precede tax or contributions; assessable bases; statutory deductions; court-ordered deductions; voluntary deductions by priority; net pay; employer contributions.
- Proration for joiners, leavers and changes uses the declared method (calendar days, working days or fixed annual divisor) and shows each segment.
- Net pay is never negative. Deductions that would breach protected earnings or zero are reduced by priority, and the shortfall is recorded, carried forward where the order or pack says so. A negative amount that cannot be so treated blocks the payee. A statutory refund may increase net pay.
- Reimbursements and benefits in kind affect bases and net pay only as their classification states.
- The same inputs and rule version give identical results. Every line carries its source, rule step and intermediate values, so an officer and the payee can see why it arose without exposing other people's data.

### 2.7 Corrections and retrospective pay (PAY-07)

Approved results are never edited. A late timesheet, backdated rise, cancelled leave or entry error creates an adjustment item showing the affected periods. Payroll recalculates the earnings of each affected period with the corrected inputs under the version then used, and the difference is paid or recovered in a later regular or off-cycle run, taxed under that run's rules. Where the pack requires the original period to be restated, a correction run records the revised period, difference and resulting amended statement and filing.

An officer may dismiss an adjustment with a reason. Recovery of an overpayment is scheduled as a deduction order, needs the authority the pack requires and respects protected earnings. A payment already made is never treated as not made: reversal or recall is a separate provider operation with its own result.

A leaver's final run collects outstanding pay, leave payment or recovery from Employment, order balances and any statement or filing the pack requires.

### 2.8 Statements, self-service and queries (PAY-08)

Each approved result with a payee produces one **statement**, issued on approval or `statement-issue-days-before-pay-date` before pay day, whichever is later. It shows employer and payee names, period, pay date, earnings with units and rates, itemised deductions, employer contributions where enabled, net pay, year-to-date figures, masked payment method and the pack's required content. It is immutable. A correction issues a new statement that names the one it supersedes. Annual and leaver summaries are statement types declared by the pack. Statements render accessibly in the browser and as a document through Export when composed.

A payee sees their own records when Party confirms that their account is linked to the payee's party. This access depends on neither employment nor group membership, so it survives leaving, subject to account standing, `self-service-former-payee-months` and record retention. A delegate needs an Authorisation grant on that payee record. Payees may propose destinations and payee-declarable parameters where enabled; nothing takes effect without the usual verification.

A payee may raise a **query** against a statement: `open` → `answered` → `closed`, reopenable for 30 days. Resolution may create an adjustment. Notices say that a statement or answer is available and contain no amounts.

### 2.9 Liabilities, payments and filings (PAY-09)

Approval creates **liabilities** for net pay and for amounts owed to tax, pension, order and other recipients, each with component, amount, due date and status: `open`, `part-paid`, `paid`, `disputed`, `offset` or `cancelled`. Overdue is derived. Corrections add or offset entries; they do not rewrite them.

A **payment batch** selects outstanding liabilities of one employer payroll and currency and freezes each recipient, verified destination and amount. It is `prepared` → `released` → `sent` → `completed`, or `cancelled` before sending. With `independent-release`, the releaser did not prepare the batch. Sending is a file export (ISO 20022 `pain.001.001.09` or formula-safe CSV; other bank formats through adapters), an approved provider through Integrations, or recorded manual payment.

Each item is `pending`, `accepted`, `rejected`, `settled`, `returned`, `cancelled` or `unknown`. Acceptance by a bank is not settlement. Settlement comes from the provider, Accounting's reconciliation or an attributable attestation, and shows which. An amount with a pending, accepted or unknown item cannot be instructed again. Only confirmed rejection, return or cancellation reopens it. Exporting a released batch again produces the same message identity and bytes and is audited.

A **filing** is a return the pack requires per run, period, tax year or leaver. It is `due` → `prepared` → `released` → `submitted` → `accepted`, `rejected` or `unknown`; a later amendment supersedes it. A filing adapter builds and validates the payload from authoritative records and, where connected, submits it through Integrations. Without one, Payroll exports the underlying data and records an attributed manual acknowledgement. Payroll never reports a return as filed because it was generated or sent.

Where Accounting is bound, approval and correction submit balanced summary facts by accounting key, never payee detail, with stable identities so repeats have no further effect. Accounting's acceptance and posting status is shown separately and never changes the approved run.

### 2.10 Exchange and migration (PAY-10)

Import accepts UTF-8 CSV with declared mappings or JSON format `nuxt-layers.payroll` version 1, up to 20,000 rows or 10 MiB, for payees, parameters, inputs, opening balances and recorded results. Validation is a dry run returning per-row outcomes, control totals and a digest. Only that digest may be committed, within 24 hours; staged rows are then removed. Rows commit per payee and report created, updated, unchanged, rejected or unknown. Imports cannot verify destinations, approve runs or claim payment. Recorded results must reconcile: earnings less deductions, adjusted by stated reimbursements, equals net.

Export returns a versioned, complete employer payroll or a selected part, with rule references, provenance and totals, sufficient to migrate to another system. External mode sends inputs, retrieves results with provider revisions, reconciles counts and totals and holds differences for decision. Moving between tenants is export followed by import, creating unrelated records.

### 2.11 Retention, rights and disposal (PAY-11)

Pay records are retained for the longer of the pack's minimum, `retention-minimum-years` from the end of the tax year and any qualified obligation or hold. No single legal period is assumed. Unused drafts and rejected proposals expire after 90 days, staged imports after 24 hours and operation receipts no sooner than 90 days.

A rights officer or trusted Privacy source may obtain everything held about one payee, restrict processing, place or release a hold or request disposal. Restriction blocks optional use but not an identified legal duty to pay or report. After retention, disposal removes or anonymises personal values, particulars, destinations, statements and queries, keeping non-identifying totals, identifiers needed for integrity and a tombstone. Results are completed, partly completed with reasons, blocked or unknown, separately for live data, derived data and backups. A daily review lists eligible records; nothing personal is destroyed without an authorised decision.

### 2.12 Logical information model

The logical schema is `payroll`. Identifiers come from UUID Generator, are opaque and never reused. Every record has `id`, `installationId`, `tenantId` (absent only for a personal group with no tenant), `ownerGroupId`, `employerPayrollId` (except packs), `revision`, `createdAt`, `recordedAt`, `actorRef`, `provenance` and `correlationId`. A published installation pack has installation scope instead of tenant and group. Money is `{amount: exact decimal, currency}`; a **ref** names owner, type, ID and revision; effective periods are `[from, to)`. Fields are required unless marked `?`. Classification is restricted for every payee-level record; **S** marks fields also encrypted at application level and masked.

| Model | Fields and constraints |
|---|---|
| EmployerPayroll | employerPartyRef, regimeCode, currency, timeZone, status, name 1–150, payingAccount? (S), accountingBookRef? |
| AuthorityPeriod | mode, fromPeriodStart, to?, providerConnectionRef?, packRef? (native requires one); no overlaps |
| PayCalendar | name, frequency, anchorDate, payDateRule, adjustment, holidayList? (name and dates), cutOffDays 0–31 |
| PayPeriod | calendarId, start, end, payDate, taxYear, number, cutOff; unique per calendar and start |
| PayeeRecord | partyRef, engagementRef?, calendarId, workerCategory, payrollNumber (unique per employer payroll), startDate, leaveDate?, status |
| ParameterVersion | payeeId, code, value (typed by pack; S where sensitive), effective period, evidenceRef? |
| Destination | payeeId or recipient, method bank/token/manual, accountName? (S), accountIdentifier? (S), scheme?, providerToken? (S), split fixed Money or remainder, state, proposedBy, verifiedBy?, usableFrom? |
| Recipient | partyRef, kind tax/pension/order/other, paymentReference? |
| DeductionOrder | payeeId, elementId, priority, amount or percentage, protected?, total?, balance, recipientRef, effective period, authorityRef |
| OpeningBalance | payeeId, taxYear, balance code, amount, evidenceRef |
| PayElement | code (unique per employer payroll), name, kind, basis, classification, priority, accountingKey?, retired |
| RulePack | code, version, content §2.3, digest, state, visibility installation/tenant, qualification refs |
| Qualification | packRef, qualifierRef, authorityRef, coverage, valid period, outcome |
| PayInput | payeeId, elementId, quantity? and unit, rate?, amount?, period or effectiveDate, source {kind, owner, type, id, revision, predecessor?}, note? ≤500, state |
| AdjustmentItem | payeeId, cause, inputRefs, periodIds, difference?, state open/scheduled/applied/dismissed, reason |
| PayRun | type, periodId?, payDate, state, correctsRunId?, population, packRef or provider revision, totals, digest, submittedBy?, approval {actor, at, digest}?, revocations[] |
| PayResult | runId, payeeId, gross, totalDeductions, net, employerCost, lines[], balancesAfter, inputDigest, stale, held reason?; unique per run and payee |
| ResultLine | elementRef, kind, quantity?, rate?, amount, sourceRefs, trace (steps and values) |
| RunException | runId, payeeId?, code, severity, acknowledgedBy?, reason? |
| Statement | resultId or summary scope, type, taxYear, content snapshot, contentDigest, issuedAt, supersedesId? |
| PayQuery | statementId, raisedBy, messages (≤20, each ≤1,000), state |
| Liability | runId, component, recipient {kind, ref}, amount, dueDate, outstanding, state |
| PaymentBatch | method, currency, state, messageId, digest, preparedBy, releasedBy?, items {liabilityIds, destination snapshot (S), amount, state, outcome source, provider ref?} |
| Filing | type, scope period/run/year/payee, payload digest, payload snapshot (S), state, dueDate, supersedesId?, authority reference? |
| SubjectSnapshot | runId, payeeId, party snapshot fields and digest (S); kept to reproduce statements and filings |
| ImportBatch | digest, type, state, row outcomes, expiresAt |
| Disposition | payee or record refs, action, authorityRef, state, retained reasons |
| OperationReceipt | idempotency key, command, caller, input digest, status accepted/completed/rejected/failed/unknown, resultRef?, errorCode? |
| Job | kind, scope, state queued/running/succeeded/failed/cancelled/unknown, progress, checkpoint, attempts, lease |
| OutboxEvent | eventId, type, version, subject ref, revision, sequence, effective and recorded times, delivery state |

An employer payroll has many calendars, payees, elements and runs; a calendar many periods; a payee many parameter versions, destinations, inputs and results; a run many results; a result at most one current statement; a liability many payment items over time but at most one live item. Balances are derived from opening balances and approved results and can be rebuilt. References to other owners are validated on write and rechecked before consequential use; their correction or erasure never silently rewrites approved pay.

### 2.13 Consistency, time, asynchronous work and recovery (PAY-12)

Each command commits its records, receipt and events atomically. Changes to existing records require the expected revision. Repeating an idempotency key with the same input returns the receipt; with different input it is refused. The store enforces one regular run per period, one consumption per source revision, one live payment per amount and balance ordering under concurrency. An uncertain commit or external effect is reconciled from its receipt or provider read-back before anything is repeated.

Clock supplies instants and civil-date interpretation; period, pay and due dates use the employer payroll's time zone. Without trustworthy time, refuse calculation, approval, release, issue and verification; historical reads continue.

| Activity | Behaviour |
|---|---|
| Calendar maintenance, daily | Keeps periods generated at least 13 months ahead |
| Run calculation, import commit, export | Durable bounded jobs run by Payroll's worker; no Scheduler required |
| Statement issue | Issues due statements; correctness of access derives from issue time |
| Provider and filing reconciliation | Polls outstanding operations with backoff; never resends an unknown operation |
| Obligation watch, daily | Raises approaching cut-offs, overdue liabilities and filings, and stale runs |
| Retention review, daily | Lists eligible records and removes expired transient data |
| Outbox relay, at most every 60 seconds | Delivers committed events and posting facts |

Scheduler triggers these where composed; an authorised operator can run them manually. One run per job kind and employer payroll is active, missed occurrences coalesce and repeats are harmless. Confirmed transient failures retry with jittered exponential backoff from one second to 15 minutes, at most eight times in 24 hours, then raise an operational exception. Unattended work uses a service identity limited to its purpose and rechecks authority, settings, holds and revisions before each effect. It never approves or releases.

A failing payroll, tenant or provider does not stop others. A missing optional provider disables only its feature. Restore must not resurrect erased data, revoked approvals or superseded destinations, or resend payments or filings: reapply dispositions, reconcile providers, recipients and the outbox, and hold affected actions until confirmed. Recovery point is 15 minutes and recovery time four hours under the agreed backup profile, with no loss of a committed release.

### 2.14 Capacity and performance

Design for 200 tenants, 5,000 employer payrolls, one million payee records, 20,000 payees in one run and seven or more years of history. On a 4 vCPU, 8 GiB application and database allocation, excluding remote providers: calculate 10,000 payees with 30 lines and 50 steps each within ten minutes; approve that run within 60 seconds; p95 at most 300 ms for a payee's statement, 500 ms for searches and writes; and sustain 200 statement reads per second on pay day while a calculation runs. Synchronous deadline is five seconds; longer work is a job.

Limits: page 50, maximum 200; request 256 KiB except imports and packs (2 MiB); 500 lines per result; 600 requests per minute per user with a configured service quota per source; two calculation jobs and two import jobs per tenant at once. Work beyond a limit is refused or queued visibly, never truncated. Handlers are stateless; workers are bounded and tenant-fair.

No pay record, result, access decision or destination is cached. Optional Caching may hold published pack definitions and message resources, keyed by version and scope.

## 3. Public interfaces

All operations are asynchronous typed server operations taking a trusted caller context from the host, never from payload fields. Interfaces are `payroll-setup`, `payee-pay-profile`, `rule-pack`, `pay-input`, `pay-calculation`, `pay-run`, `pay-statement`, `payroll-liability`, `filing-disbursement-evidence`, `payroll-exchange`, `payroll-disposition` and `payroll-operations`.

### 3.1 Consumer contract and supplied ports

Sources submit pay inputs with their own identity and revision and receive `accepted`, `held` (with safe reason), `rejected` or the original receipt. They must hold input authority for the employer payroll, send corrections as later revisions and not treat acceptance as payment. A consumer reading run or liability results receives only what its permission allows, with revision, authority mode, completeness and certainty.

Composed providers implement these ports: the source contracts in §5; `calculate(input) → result and trace` for a calculator; `build`, `validate`, `submit` and `status` for filing; `submitInputs`, `getResults` and `status` for an external payroll provider; and `submit`, `cancel` and `status` for a payment provider. Each call carries an operation identity and returns `accepted`, `completed`, `rejected` or `unknown`; repeating an identity has no further effect.

### 3.2 Typed operations and HTTP mapping

Base path `/api/payroll/v1`. Permissions omit the `payroll.` prefix. `E` means `/employers/:employerId`. Every command takes an idempotency key; changes to existing records also take `If-Match`. Lists take cursor and limit, filter by the states and date ranges of their model, sort by date or name with stable ID tie-breaks, disclose no unauthorised counts and expire cursors after 15 minutes.

| Typed operation | HTTP method and path | Permission | Input → result |
|---|---|---|---|
| listEmployerPayrolls / getEmployerPayroll | GET /employers; GET E | employers:view | Filters or ID → permitted setups and readiness |
| createEmployerPayroll / changeEmployerPayroll | POST /employers; PATCH E | employers:manage | §2.1; activate, suspend, close → setup |
| setPayingAccount | PUT E/paying-account | paying-accounts:change | Account details → masked reference |
| transferEmployerPayroll | POST E/transfer | employers:manage on both | Target group, reason |
| previewAuthorityChange / changeAuthority | POST E/authority/preview; POST E/authority | employers:manage | Mode or rule version, boundary, evidence → effects; approved digest → authority period |
| listCalendars / saveCalendar | GET, POST E/calendars | employers:view / employers:manage | §2.2 |
| listPeriods / movePayDate | GET E/periods; POST E/periods/:id/pay-date | employers:view / employers:manage | Calendar, range; date, reason |
| listElements / saveElement / retireElement | GET, POST E/elements; POST E/elements/:id/retire | employers:view / employers:manage | §2.2 |
| listPayees / getPayee | GET E/payees; GET E/payees/:id | payees:view | Name, number, status, calendar, attention needed (including a destination awaiting verification) → permitted records; sensitive values need restricted-details:view |
| enrolPayee / changePayee / endPayee | POST E/payees; PATCH E/payees/:id; POST E/payees/:id/end | payees:manage | §2.2 |
| setParameters | POST E/payees/:id/parameters | payees:manage | Effective-dated values, evidence |
| setRecurringElement / saveDeductionOrder | POST E/payees/:id/elements; POST E/payees/:id/orders | payees:manage | §2.2 |
| setOpeningBalances | POST E/payees/:id/opening-balances | payees:manage | Year, balances, evidence |
| proposeDestination | POST E/destinations | destinations:change | Payee or recipient, method, details, split |
| verifyDestination | POST E/destinations/:id/decision | destinations:verify | Verify or reject, evidence |
| listRecipients / saveRecipient | GET, POST E/recipients | payees:view / payees:manage | Third-party party ref, kind and payment reference |
| listRulePacks / getRulePack | GET /rule-packs; GET /rule-packs/:id | rule-packs:view | Filters → visible packs, coverage and state |
| importRulePack / validateRulePack | POST /rule-packs; POST /rule-packs/:id/validate | rule-packs:manage | Pack → test results |
| qualifyRulePack | POST /rule-packs/:id/qualification | rule-packs:qualify | Coverage, authority, outcome |
| publishRulePack / retireRulePack / withdrawRulePack | POST /rule-packs/:id/publish, /retire, /withdraw | rule-packs:publish (installation) or rule-packs:manage (tenant pack) | Reason |
| submitPayInput | POST E/inputs | inputs:manage or bound source identity | §2.4 → receipt |
| listPayInputs / getInputReceipt | GET E/inputs; GET E/inputs/:id | runs:view, or originating source | Filters or ID → state |
| changePayInput / withdrawPayInput | PATCH E/inputs/:id; POST E/inputs/:id/withdraw | inputs:manage or originating source | Unconsumed only |
| listAdjustments / decideAdjustment | GET E/adjustments; POST E/adjustments/:id | runs:view / runs:prepare | Schedule or dismiss with reason |
| createRun | POST E/runs | runs:prepare | Type, period or payees, pay date → run |
| changeRunPopulation | POST E/runs/:id/population | runs:prepare | Add, hold or release payees |
| calculateRun | POST E/runs/:id/calculate | runs:prepare | 202 job; in external mode, submits inputs and retrieves results |
| recordResults | POST E/runs/:id/results | runs:prepare | Recorded mode only: results, evidence |
| previewPay | POST E/payees/:id/preview | runs:prepare | Hypothetical inputs → unsaved result and trace |
| listRuns / getRun / getResult / listExceptions | GET E/runs; GET E/runs/:id; GET E/runs/:id/results[/:payeeId]; GET E/runs/:id/exceptions | runs:view | Totals, comparison, lines, exceptions |
| acknowledgeWarning | POST E/runs/:id/exceptions/:exceptionId | runs:prepare | Reason |
| submitRun / returnRun / cancelRun | POST E/runs/:id/submit, /return, /cancel | runs:prepare; return needs runs:approve | Digest or reason |
| approveRun | POST E/runs/:id/approve | runs:approve | Exact digest → approval |
| revokeApproval | POST E/runs/:id/revoke | runs:revoke | Reason |
| listStatements / getStatement | GET E/statements; GET E/statements/:id | statements:view | Filters or ID → statement with previous-period comparison |
| renderStatement | GET E/statements/:id/document; GET /me/statements/:id/document | statements:view or own:view | Format → document |
| listQueries / answerQuery | GET E/queries; POST E/queries/:id | statements:view / runs:prepare | Answer or close |
| listLiabilities / disputeLiability | GET E/liabilities; POST E/liabilities/:id/dispute | payments:view / payments:reconcile | Filters; reason or resolution |
| preparePayments / releasePayments / cancelPayments | POST E/payments; POST E/payments/:id/release, /cancel | payments:prepare / payments:release / payments:prepare | Liabilities and method → batch; cancel before sending or request provider cancellation |
| sendPayments / exportPaymentFile | POST E/payments/:id/send; GET E/payments/:id/file | payments:release | Released batch → submission or file |
| recordPaymentOutcome / listPayments / getPayment | POST E/payments/:id/outcomes; GET E/payments[/:id] | payments:reconcile / payments:view | Item outcomes and evidence |
| listFilings / getFiling | GET E/filings[/:id] | filings:view | Due and submitted returns |
| prepareFiling / releaseFiling / submitFiling / recordFilingOutcome | POST E/filings; POST E/filings/:id/release, /submit, /outcome | filings:prepare / filings:release / filings:release / filings:prepare | Scope → payload; digest; receipt |
| listMyPay / getMyStatement | GET /me/pay; GET /me/statements/:id | own:view | Linked records and statements in this tenant, with previous-period comparison |
| proposeMyDestination / proposeMyParameters | POST /me/payees/:id/destinations; POST /me/payees/:id/parameters | own:change | Proposal |
| raiseQuery / replyQuery | POST /me/statements/:id/queries; POST /me/queries/:id | own:change | Message |
| validateImport / commitImport / getImport / cancelImport | POST E/imports; POST E/imports/:id/commit; GET E/imports/:id; POST E/imports/:id/cancel | exchange:import | File and mapping → preview; digest → job; row outcomes |
| exportPayroll / getExport | POST E/exports; GET E/exports/:id | exchange:export | Selection → job; expiring protected result |
| exportSubjectData / applyDisposition / getDisposition | POST E/payees/:id/subject-export; POST E/dispositions; GET E/dispositions/:id | rights:manage, or trusted privacy or legal source | §2.11 |
| getReportSource | POST /reports/source | reports:view | Measures, dimensions, period → aggregates |
| listChanges | GET E/changes | runs:view | Checkpoint → ordered minimal changes; expired checkpoint requires resynchronisation |
| getOperation | GET /operations/:id | Original caller or operations:view | Receipt |
| listJobs / retryJob / cancelJob | GET /jobs; POST /jobs/:id/retry, /cancel | operations:view / operations:manage; initiators may also read and cancel their own calculation, import or export | State and control |
| acceptSourceChange | Server only | Bound source identity | Authenticated Employment, time, provider or lifecycle change |
| runDueWork | Server only | operations:manage or bound service identity | §2.13 handler |
| getReadiness | GET /health | operations:view | Safe dependency and mode status |

Success is 200, 201 for creation or 202 for jobs. Failures are RFC 9457 problem details through Error Normalisation: 400 or 422 invalid, 401, 403, 404 for missing or concealed resources, 409 conflict, 413, 429 and 503. No route or job bypasses a typed operation's validation, authority, separation or evidence rule. Responses containing pay or personal data are `Cache-Control: no-store`; downloads are attachments.

### 3.3 Events

`payroll-events` publishes, version 1: `PayrollAuthorityChanged`, `PayrollInputStatusChanged`, `PayrollRunCalculated`, `PayrollRunApproved`, `PayrollApprovalRevoked`, `PayrollAdjustmentApproved` (approval of a run containing adjustments), `PayrollStatementIssued`, `PayrollLiabilityChanged`, `PayrollSubmissionStatusChanged` (payment or filing) and `PayrollRecordDisposed`. Each carries event ID, installation, tenant, employer payroll, subject ID and revision, sequence, times, correlation, causation and state. No amounts, names, destinations or payslip content.

Events commit with the change and are delivered at least once. Consumers deduplicate by event ID, detect gaps and re-read through authorised queries; `listChanges` supports replay and hosts without a broker. Payroll treats incoming Employment, time, Party, Identity, rule and provider changes as notifications: it verifies the source, re-reads the exact revision and tolerates duplicate or late delivery.

### 3.4 Errors

`payroll-errors` is an Error Normalisation schema 1 catalogue with source `payroll`, revision `1`; `inputCode` equals `code` and the message key is `payroll.error.<code>`. Unknown or malformed failures use the unclassified fallback. Severity is warning unless stated.

| Code | Category, retry | Meaning and recovery |
|---|---|---|
| `INVALID_INPUT` | invalid, no | Shape, field or limit breach; correct the safe field |
| `AUTHENTICATION_REQUIRED` | unauthenticated, conditional | Sign in or raise assurance |
| `ACCESS_DENIED` | forbidden, no | Known target, action not permitted |
| `NOT_FOUND` | not_found, no | Missing or concealed |
| `REVISION_CONFLICT` | conflict, conditional | Re-read and reapply |
| `IDEMPOTENCY_CONFLICT` | conflict, no | Key or source identity reused with different content |
| `STATE_CONFLICT` | conflict, no | Operation not allowed in current state |
| `DUPLICATE_PAY` | conflict, no | Period, source or liability already covered |
| `RUN_STALE` | conflict, conditional | Recalculate before continuing |
| `RUN_BLOCKED` | conflict, conditional | Blocking exception or unacknowledged warning |
| `RULES_UNSUPPORTED` | invalid, conditional | No qualified rule covers the case |
| `RULE_PACK_INVALID` | invalid, no | Schema, limit or test failure |
| `APPROVAL_REQUIRED` | forbidden, conditional | A different authorised person or completed procedure is needed |
| `DESTINATION_NOT_USABLE` | conflict, conditional | Unverified, cooling off or superseded |
| `RECORD_RESTRICTED` | forbidden, no | Restriction or hold prevents the action |
| `LIMIT_EXCEEDED` | throttled, conditional | Reduce or retry later |
| `PROVIDER_REJECTED` | invalid, conditional | Provider or authority rejected it; correct and resubmit |
| `DEPENDENCY_UNAVAILABLE` | unavailable, conditional | Required source, access, time, audit, keys or storage cannot be confirmed |
| `OUTCOME_UNKNOWN` | unavailable, conditional | Reconcile the operation before acting again |
| `INTEGRITY_FAILURE` | internal, no, critical | Totals, digest or stored state inconsistent; affected action held |

Public errors contain no pay values, identifiers, names, destinations or provider text, and state an outcome only when known.

## 4. Roles, permissions and data protection

### 4.1 Permissions

Payroll declares these to Authorisation with scope of employer payroll, a single payee record where granted, or installation where stated. Hosts assign roles; Payroll hard-codes none. Suggested bundles are officer, approver, releaser, rule custodian, rights officer and operator.

| Permission (`payroll.` prefix) | Purpose | Risk; owner-delegable |
|---|---|---|
| `employers:view`, `employers:manage` | Setup, calendars, elements, authority | medium, high; yes |
| `paying-accounts:change` | Set the account wages are paid from | critical; yes |
| `payees:view`, `payees:manage` | Pay profiles and recipients | high; yes |
| `restricted-details:view` | Unmasked identifiers, particulars and destinations | high; yes |
| `destinations:change`, `destinations:verify` | Propose and verify where money goes | high; yes |
| `inputs:manage` | Supply and correct pay inputs | high; yes |
| `runs:view`, `runs:prepare` | Read and prepare pay | high; yes |
| `runs:approve`, `runs:revoke` | Approve or revoke | critical; yes |
| `statements:view` | Others' statements and queries | high; yes |
| `payments:view`, `payments:prepare`, `payments:reconcile` | Liabilities, batches and outcomes | high; yes |
| `payments:release` | Release, send and export instructions | critical; yes |
| `filings:view`, `filings:prepare` | Returns | medium, high; yes |
| `filings:release` | Release and submit returns | critical; yes |
| `rule-packs:view`, `rule-packs:manage` | Read and import rules | low, high; yes |
| `rule-packs:qualify` | Qualify rules | critical; no |
| `rule-packs:publish` | Publish installation rules (installation scope) | critical; no |
| `exchange:import`, `exchange:export` | Bulk movement | high; yes |
| `rights:manage` | Subject export, restriction, hold, disposal | critical; no |
| `reports:view` | Aggregates | medium; yes |
| `operations:view`, `operations:manage` | Health, receipts, jobs | medium, high; no |
| `own:view`, `own:change` | Own pay, proposals and queries; linked subject only | medium; self only |

Viewing effects are `view`; all others are `change`. None is public or guest eligible. Project, cost or management reporting permissions never reveal individual pay.

### 4.2 Enforcement

Every operation establishes caller, installation, tenant, employer payroll and current resource facts, then asks Authorisation for the exact action. Lists, searches and reports first obtain the permitted scope. Payroll rechecks at execution, at each job effect and on each page. Supplied tenant, group or party IDs are never authority. A person cannot use operator permissions to change their own parameters, inputs, destinations or orders, and separation rules (§2.5, §2.9) hold on every path.

High risk requires AAL2; critical requires phishing-resistant AAL2 and authentication within 900 seconds, as Authorisation defines them. Destination proposals by payees, subject exports and bulk exports also require authentication within 900 seconds. Unknown identity, standing, access, link, restriction or time fails closed. Revocation applies on the next request and stops pending jobs. Records belong to the employer payroll, not their creator. Break-glass access follows ADR-0007 and permits no approval or release. Cross-tenant operations are Not Applicable. Commercial entitlement is Not Applicable.

### 4.3 Security and privacy

| Risk | Required control |
|---|---|
| Diversion of pay | Independent verification, cooling-off, notification, masked values, frozen batch destinations, separated release, file digest |
| Ghost or duplicated payees; self-dealing | Unique consumption and payment constraints, shared-destination warning, separation, self-change refusal |
| Disclosure of pay or personal data | Scoped queries, field masking, concealment, small-cell suppression, no amounts in events, notices, URLs or logs |
| Tampering with rules or results | Immutable versions, digests, qualification, deterministic replay, integrity check before issue and release |
| Hostile imports, packs and provider data | Strict schemas, bounded parsing, no code or external references, CSV formula neutralisation, validated XML generation |
| Callback or credential abuse | Approved Integrations connections only; no user-supplied URLs; host-held secrets |
| Theft of stored data | TLS, encryption at rest, application encryption of **S** fields through Cryptographic with rotatable host keys (ADR-0020); tenant row isolation |

Process only what pay and its legal duties require. Avoid special-category data; where a deduction reveals union membership or health, use a neutral label on operator summaries, restrict the detail and require a qualified lawful basis. Payroll makes no decision about a person beyond applying stated rules, and every result can be explained and challenged. Apply UK GDPR and the Data Protection Act 2018, as amended including by the Data (Use and Access) Act 2025, and other law qualified by Legal Compliance. Controller duties, lawful basis, notices and employment, tax, pension and minimum-pay obligations remain with the deploying organisation; Payroll claims no legal compliance. Apply OWASP ASVS 5.0.0 Level 2, with Level 3 controls for destinations, approval, release, filing and restricted data.

### 4.4 Audit and logging

Each committed change produces an outbox assertion for Audit with actor, service and delegation, tenant, employer payroll, target, revision, action, outcome, reason code, correlation and changed categories, never pay values or personal data. Types are `payroll.<area>.<action>` for: employer (created, changed, transferred, authority-changed); paying-account changed; payee (enrolled, changed, ended); destination (proposed, verified, rejected); rule-pack (imported, qualified, published, retired, withdrawn); input (accepted, changed, withdrawn); run (created, calculated, warning-acknowledged, submitted, returned, approved, revoked, cancelled); statement issued; payment (prepared, released, sent, exported, outcome-recorded, cancelled); filing (prepared, released, submitted, outcome-recorded); data (imported, exported, subject-exported); disposition applied; job controlled. Reads of another person's detailed pay or unmasked values are `payroll.pay.viewed`; denied high and critical attempts are `payroll.access.denied`.

Approval, revocation, release, send, submission, payment file export, destination verification, paying-account change, subject or bulk export and disposal require Audit custody of intent before the effect or disclosure. Other changes commit with their outbox and show evidence pending until confirmed. Audit failure never invents success or repeats an effect.

Logging receives `payroll.log.` events: `outcome_reconciled` (info); `source_rejected`, `outcome_unknown`, `outbox_delayed` and `limit_reached` (warning); `dependency_failed`, `job_failed`, `calculation_failed`, `provider_failed` and `configuration_invalid` (error); and `integrity_failed` (critical). Each carries code, severity, operation, duration, opaque correlation and safe counts. It receives no names, amounts, identifiers, destinations, file content or tokens. Logging failure changes no outcome. Audit and log reading use those owners' permissions.

## 5. Dependencies and composition

| Dependency | Public contract | Applicability and behaviour when unavailable |
|---|---|---|
| Identity | standing-query | Required: principals, groups and tenants. Refuse |
| Authentication | authentication-assertion | Required: caller and assurance. Refuse |
| Authentication | service-authentication | Optional: remote sources and unattended work |
| Authorisation | access-decision, access-scope-query | Required. Fail closed |
| Party | party-reference | Required: employer, payee and recipient references and employment-purpose snapshots. Block affected setup, calculation and filing |
| Party | party-linking | Optional: self-service; otherwise none |
| Clock | current-time, temporal-validation | Required: §2.13 |
| UUID Generator | generate-uuid, validate-uuid | Required |
| Cryptographic | authenticated-encryption, content-digests | Required: never store unprotected |
| Configuration | setting-declaration, effective-settings | Required: use only a value Configuration declares valid; otherwise refuse dependent actions |
| Audit | evidence-intake | Required: §4.4 |
| Error Normalisation | normalise-error | Required safe projection; generic fallback |
| Employment | employment-terms, leave-entitlement | Optional source of pay basis and leave. Once bound, unavailability holds affected payees |
| Time & Attendance | approved-time-statement | Optional source of units; same rule. Payroll returns its receipt |
| Legal Compliance | qualified-constraint, hold-instruction | Optional: otherwise recorded qualification. A required unknown constraint holds the action |
| Privacy | disclosure-constraint, retention-coordination | Optional where no constraint applies; a required unknown holds disclosure or disposal |
| Integrations | connection-management, provider-operation | Optional: external mode, payment and filing submission. Export and manual recording remain |
| Accounting | accounting-source | Optional: posting facts stay pending or are absent |
| Export | render-document | Optional: document download; browser statement remains |
| Notifications | notice-intake | Optional: no notices; queues and statements remain |
| Workflow | approval-case, approval-outcome | Optional: only where a governed procedure applies; otherwise that action is held |
| Scheduler | schedule-registration, occurrence-dispatch | Optional: operator runs due work |
| Message Queue | message-handoff | Optional: outbox retained; use listChanges |
| Logging | diagnostic-intake | Optional: host diagnostic sink |
| UI | component-library | Optional: presentation only; headless unaffected |
| Theme Manager | effective-theme | Optional: presentation only; headless unaffected |

Help, Reporting and Organisation Console consume contributions. Search receives nothing: pay data is not discoverable. Storage is not needed: statements and files are produced from authoritative records. Required dependencies are acyclic and no private store, schema or import is shared.

The host supplies a scoped PostgreSQL-compatible connection with separate migration and runtime authority, row isolation, encryption key references and encrypted backup under the infrastructure catalogue. Payroll owns its schema, migrations and outbox. It needs no other store.

### 5.1 Configuration

Declare each setting as `payroll.<name>` through Configuration, using its lowercase hyphenated key form. An employer payroll is a registered Configuration resource context with tenant fallback; installation scope is Configuration's platform scope. Precedence is employer payroll, tenant, installation, default. For a setting marked †, a lower scope may only make the inherited value stricter. Changes apply prospectively with an effective revision and never rewrite pay. Management uses Configuration permissions; Payroll keeps no settings store and holds no secrets in settings.

| Setting | Type and default | Scope and constraint |
|---|---|---|
| `personal-employers-enabled` † | boolean, false | installation, tenant; disabling leaves existing ones completion and read only |
| `modes-allowed` † | non-empty subset of native/recorded/external, `recorded` and `native` | installation, tenant |
| `tenant-rule-pack-import` † | boolean, false | installation, tenant |
| `independent-approval` † | boolean; true, or false for a personal-group employer | installation, tenant, employer payroll |
| `independent-release` † | boolean; true, or false for a personal-group employer | installation, tenant, employer payroll; true is stricter |
| `independent-destination-verification` † | boolean; true, or false for a personal-group employer | installation, tenant, employer payroll |
| `destination-cooling-off-hours` † | integer 0–168, 24 | installation, tenant, employer payroll; higher is stricter |
| `review-variance-percent` † | integer 1–100, 20 | tenant, employer payroll; lower is stricter |
| `statement-issue-days-before-pay-date` | integer 0–7, 0 | tenant, employer payroll |
| `statement-show-employer-contributions` | boolean, true | tenant, employer payroll; pack-required content cannot be hidden |
| `self-service-destination-proposals` † | boolean, true | installation, tenant, employer payroll |
| `self-service-former-payee-months` | integer 0–120, 72 | tenant, employer payroll; qualified rights still apply |
| `retention-minimum-years` † | integer 1–100, 7 | installation, tenant; longer is stricter |

The personal-group defaults let a household employer work alone, still with critical assurance and audit; an explicitly inherited stricter value prevails. Payroll setups, rules, destinations and authority are managed records, not settings.

### 5.2 Composition, lifecycle and operations

One documented composition operation accepts the ports, calculators and adapters and names the source identities bound to each employer payroll, registers permissions, settings, errors, messages, help, events, task handlers and optional presentation, and returns typed operations and readiness. A second Nuxt layer entry adds routes and components. The core is framework-independent TypeScript (ADR-0019) and meets ADR-0012's integration ceiling.

Startup validates resources, migrations, keys, contract and adapter versions and pack integrity, then reports readiness separately for reads, calculation, approval, payments, filings, self-service and relay. An incompatible schema blocks writes. Shutdown stops admission, settles or releases leases and leaves durable work resumable. Maintenance permits safe reads. Upgrades never change a stored result and must reproduce the pack test cases. Metrics cover operation rate, latency and errors, job progress and age, outbox age, unknown outcomes, overdue obligations and refusals, without tenant or person labels outside authorised operator views.

Report measures are headcount paid, gross, deductions, net, employer cost, liabilities outstanding, adjustments, exceptions and filing and payment status, by employer payroll, period, tax year, element and accounting key, each as of a stated time and from approved results only. Any cell covering fewer than five payees is suppressed for a caller without `runs:view`. Native summaries need no Reporting; Reporting consumes `payroll-report-source`.

Public contracts, pack and exchange formats are versioned. Additive fields are compatible; changed meaning needs a new major version, migration guidance and a deprecation period. Migrations are resumable and preserve identifiers, history, balances, receipts and outbox order.

## 6. Presentation, help and internationalisation

### 6.1 Experience and workspace

The optional presentation uses the shared workspace, UI components and Theme Manager, is placed through the host sidebar and dashboard and may be disabled. It uses only §3 operations; controls reflect permission and the server decides. Colour values, type, spacing, corner shape, motion and component appearance come from those owners and the Presentation Standard. This section fixes what Payroll itself decides: structure, hierarchy, wording and behaviour.

The design serves someone who runs payroll once a month as well as someone who does it all day:

- **Lead with the next action.** Every screen says where things stand, what is wrong and what to do next, with one primary action at most.
- **Explain in place.** Plain words, not codes: "Tax code missing" rather than an exception identifier. Each figure can be opened to show how it arose.
- **Show change, not just totals.** Compare with the previous pay period wherever a person is asked to check or approve.
- **Make safe work quick and risky work deliberate.** Routine review needs no confirmations; money, approval and irreversible actions state their consequence first.
- **Never imply more than is known.** Calculated, approved, sent, paid and accepted are different words and different appearances.

A persistent **employer bar** shows the employer name, pay regime, authority mode and, where the pack is synthetic or unqualified, a permanent "Not for real pay" warning. It holds the employer selector, hidden when only one is permitted. Below it, section navigation shows only permitted destinations: Home, Pay runs, People, Pay changes, Payments, Returns, Payslips, Reports and Settings (setup, rules, import and export). My pay sits in the account area, apart from the operator workspace, so people never confuse their own pay with others'.

### 6.2 Visual language

Use a calm, spacious layout in which money and status are easy to scan. A screen reads in this order: title and period; a status band with the next action; summary figures; the working list or form; history and evidence.

- **Figures.** Right-align money and quantities in tables with tabular numerals, show the currency once in each column heading or total, and always show the sign. Make net pay the most prominent figure on a result or payslip.
- **Summary cards.** At most four, each a label, one figure, its change from the previous period and a link to the detail. An unavailable figure says so and is never zero.
- **Tables.** A name column that stays visible, sortable headings, filters as removable chips, comfortable and compact density and a row action reached without hover. On narrow screens each row becomes a card showing name, key amount, status and action.
- **Detail.** Open a person or item in a side panel over its list on wide screens and as a full page on narrow ones, with previous and next so review keeps its place.
- **Charts.** Only in Reports and the run comparison: pay cost by period as columns, and gross-to-net as a labelled horizontal breakdown. Each has units, period, an equivalent table and no colour-only meaning.

Every status uses the same word, icon and semantic tone everywhere:

| Tone | Statuses |
|---|---|
| Neutral | Draft, Held, Cancelled, Superseded, Left |
| In progress | Calculating, Submitted, Sent, Pending |
| Attention | Needs input, Warning, Out of date, Due soon, Part paid |
| Problem | Blocked, Rejected, Returned, Overdue |
| Confirmed | Approved, Accepted, Settled, Filed |
| Uncertain | Outcome unknown: a distinct icon and pattern, never shown as success or failure |

### 6.3 Journeys

| Journey | Path and finish |
|---|---|
| Set up | A checklist: employer → pay schedule → rules or provider → pay items → paying account → people → opening balances → trial calculation → activate. Each step shows done, to do or blocked with the reason, can be left and resumed, and offers import beside manual entry. A trial calculation uses preview and creates no run |
| Add a person | Person → job and pay → tax and contributions → payment details. Find an existing Party record before creating one in Party's own component. Show only fields the rules require. Save as pending and list what remains |
| Run pay | People → Changes → Check → Submit → Approve → Pay and file. The expected monthly path with no problems takes four actions: start, calculate, submit, approve |
| Approve | From a notice or Home to one page with totals, change since last time, people who joined, left, changed bank details or moved by more than the threshold, acknowledged warnings and any person’s result on request; approve or return with a reason |
| Fix a mistake | From the payslip, "Correct this pay" → what changed → affected periods and difference → include in the next run or a separate one |
| Read a payslip | Sign in → latest payslip, without further navigation |

### 6.4 Screens

| Screen and route | Content and actions | Operations |
|---|---|---|
| Home `/payroll` | Next pay day, work needing the caller, obligations and queries | listEmployerPayrolls, listRuns, listExceptions, listAdjustments, listPayees, listRecipients, listLiabilities, listFilings, listQueries |
| Setup `/payroll/setup` | Guided employer, calendar, rules or provider, elements and paying account; readiness; authority change; transfer | createEmployerPayroll, changeEmployerPayroll, getEmployerPayroll, setPayingAccount, transferEmployerPayroll, previewAuthorityChange, changeAuthority, listCalendars, saveCalendar, listPeriods, movePayDate, listElements, saveElement, retireElement |
| People `/payroll/payees` and `/:id` | Filterable list; profile, parameters, destinations, recurring pay, orders, balances, history, preview, end, rights actions | listPayees, getPayee, enrolPayee, changePayee, endPayee, setParameters, setRecurringElement, saveDeductionOrder, setOpeningBalances, proposeDestination, verifyDestination, listRecipients, saveRecipient, previewPay, exportSubjectData, applyDisposition, getDisposition |
| Inputs `/payroll/inputs` | Inputs by source and state, add and correct, adjustments | submitPayInput, listPayInputs, getInputReceipt, changePayInput, withdrawPayInput, listAdjustments, decideAdjustment |
| Run `/payroll/runs` and `/:id` | Stepped view: people, calculate with progress, exceptions, comparison, line explanation, submit, approve, revoke | createRun, changeRunPopulation, calculateRun, recordResults, listRuns, getRun, getResult, listExceptions, acknowledgeWarning, submitRun, returnRun, cancelRun, approveRun, revokeApproval, cancelJob |
| Payments `/payroll/payments` | Liabilities, prepare, release, send or download, outcomes, disputes | listLiabilities, disputeLiability, preparePayments, releasePayments, cancelPayments, sendPayments, exportPaymentFile, recordPaymentOutcome, listPayments, getPayment |
| Returns `/payroll/filings` | Due and past returns, preview, release, submit, outcomes, amendments | listFilings, getFiling, prepareFiling, releaseFiling, submitFiling, recordFilingOutcome |
| Statements and queries `/payroll/statements` | Search, view, download, answer queries | listStatements, getStatement, renderStatement, listQueries, answerQuery |
| Rules `/payroll/rules` | Packs, coverage, test results, qualification and publication | listRulePacks, getRulePack, importRulePack, validateRulePack, qualifyRulePack, publishRulePack, retireRulePack, withdrawRulePack |
| Exchange `/payroll/exchange` | Upload, mapping, dry run, commit, export | validateImport, commitImport, getImport, cancelImport, exportPayroll, getExport |
| My pay `/account/pay` | Payslips and summaries by employer, download, proposals, queries | listMyPay, getMyStatement, renderStatement, proposeMyDestination, proposeMyParameters, raiseQuery, replyQuery |
| Reports `/payroll/reports` | Pay cost, headcount and obligations over time | getReportSource, listEmployerPayrolls |
| Operations `/admin/payroll` | Readiness, jobs, receipts, summaries | getReadiness, listJobs, retryJob, cancelJob, runDueWork, getOperation |

`getInputReceipt` also serves sources. `listChanges`, `acceptSourceChange` and source input submission are headless. Embeddable components are `PayStatementView` and `MyPaySummary`.

### 6.5 Screen composition

Zones appear in the order given and stack in that order on narrow screens.

| Screen | Composition and interaction | Empty or first use |
|---|---|---|
| Home | [Next pay day with countdown, cut-off and run state] → [To do, ordered by deadline: blocked people, changes to check, bank details to verify, approval, payments, returns, queries] → [last run: net, employer cost, people paid, each with change]. Each task names its deadline and opens at the point of work | Set-up checklist with progress |
| Pay runs | [Current run] → [history: period, pay date, type, people, net, status]. "Start run" offers the next due period already filled in | Explain the first period and offer to start it |
| Run | [Stepper with current and completed steps] → [totals: gross, deductions, net, employer cost, change] → [problems panel grouped by cause with counts] → [people table: name, gross, deductions, net, change, status] → [sticky action bar]. A problem filters the table and links to the field that fixes it; on return the run offers recalculation. Selecting a person opens earnings and deductions side by side with previous pay and, per line, "How was this worked out?" showing source and steps. Calculation shows count done of total and may be left | "Calculate" with the number of people to be paid |
| People | [Search by name or payroll number; status, schedule and "needs attention" filters] → [name, payroll number, schedule, start, status, what is missing] | "Add a person" and "Import" |
| Person | [Name, status, next pay] → [missing items] → tabs Pay, Tax and contributions, Payment details, Deductions, History. Changes ask "from when?", default to the open period and show the effect on the next payslip before saving. Payment details show masked old and new values, who proposed them and when they become usable | Each tab says what it holds and whether it is required |
| Pay changes | [Period and cut-off] → [adjustments awaiting decision] → [inputs: person, item, quantity, rate, amount, source, state]. Add one-off pay with person, item and amount or quantity; source-supplied rows are labelled and link to their source rather than offering edit | State that regular pay is included automatically |
| Payments | [Owed, due soon and overdue] → [liabilities grouped by due date and recipient] → [batches with per-item outcomes]. A guided select → check → release → send or download. Returned and rejected items appear first with their reason and next step | "Nothing to pay" with the last completed batch |
| Returns | [Due list with days remaining] → [selected return: period, totals, checks, history] → [prepare, release, submit or record] | State that the rules require none, or none yet |
| Payslips | [Search by person and period] → [list] → [payslip] → [queries with a reply box and linked adjustment] | Explain when payslips are issued |
| Reports | [Period range and grouping] → [cards] → [cost chart and table] → [obligations by status] | Say that figures appear after the first approved run |
| Settings | [Readiness summary] → setup, pay schedules, pay items, rules, import and export as separate pages. Consequential changes show current and proposed side by side with the date they take effect | The set-up checklist |
| My pay | [Latest net pay, pay date, employer] → [download] → [earnings, deductions, change from last payslip, each line with a plain explanation] → [this year so far] → [earlier payslips by tax year] → [payment details, ask a question]. With several employers in the tenant, choose by name; never add them together | "Your first payslip will appear here", or why this account is not linked |
| Operations | [Readiness by function] → [jobs and unknown outcomes] → [receipt detail and permitted action] | "All functions ready" with the last check time |

A **payslip** reads: employer and person; period and pay date; net pay and how it is paid; earnings; deductions; employer contributions where shown; year to date; required rule content; queries. It fits a phone without sideways scrolling and prints cleanly on A4 or US Letter. `getStatement` and `getMyStatement` supply the previous-period comparison; the screen calculates nothing.

### 6.6 Interaction, wording and accessibility

- **Forms.** Group related fields, label every one, mark optional ones, give an example for formats and validate on leaving a field and again on save. An error says what is wrong and how to put it right, beside the field and in a summary that links to it. Never clear entered values. Warn before discarding unsaved changes.
- **Actions.** Name them by outcome ("Approve £42,310.55 for 18 people"), not "OK". A disabled action says why. Hide an action only when the person lacks permission.
- **Confirmation.** Required for approval, revocation, release, submission, authority change, transfer, closure, destination verification, export and disposal. State the consequence, totals and whether it can be undone. Request step-up assurance at that moment and return to the same place.
- **Feedback.** Show progress for jobs, keep the result on the screen rather than only in a passing message and give pending or unknown outcomes a receipt and the next step. Report bulk results per row. A change by someone else shows both values and offers to reload.
- **States.** Every region has loading, empty, no-match, unavailable, denied, success and failure states. One failed region does not blank the page. Unavailable sources name what is affected.
- **Privacy.** Amounts and unmasked values never appear in notices, titles or URLs; unmasking is deliberate and ends on leaving the page. Clear record state when employer, tenant or account changes and keep pay data out of client persistence.
- **Language.** Use everyday words ("Pay day", "Take-home pay", and the recipient’s name as the rules give it), explain unavoidable terms on first use and never blame the reader.

Meet WCAG 2.2 AA: full keyboard and touch operation, visible focus, logical order, table headers, announced progress and results, focus moved to the error summary or new panel and returned on close, reflow to 320 CSS pixels and reduced motion. Keyboard users can move to the next person or problem without losing their place. Verify the representative widths, light and dark modes and reference presentation in the Presentation Standard.

### 6.7 Help

Payroll owns versioned help contributed to Help, with topics `payroll.setup`, `payroll.authority`, `payroll.payees`, `payroll.destinations`, `payroll.rules`, `payroll.inputs`, `payroll.runs`, `payroll.exceptions`, `payroll.corrections`, `payroll.leavers`, `payroll.payments`, `payroll.filings`, `payroll.statements`, `payroll.my-pay`, `payroll.queries`, `payroll.exchange`, `payroll.rights` and `payroll.operations`. Screens, states and error families link to the relevant topic for their permitted audience and release. Help says plainly that calculation follows the qualified rules, that sent is not paid and that generated is not filed. The root `CONTRACT.md` and developer documentation cover composition, ports, operations, pack and exchange formats, events, errors, limits, storage and recovery; `STORAGE-REGISTER.md` lists every store.

### 6.8 Internationalisation and localisation

All interface, help, statement label, error, confirmation and accessibility text uses the `payroll` namespace with a complete `en-GB` source, validated BCP 47 variants, plurals and typed parameters (counts, dates, money and bounded authorised names). Fall back through approved locale matching to `en-GB`; never show raw keys. Format dates, numbers and money through Clock and host locale settings; formatting never changes a stored value. A rule pack supplies labels for its elements, parameters and statement fields in its declared languages, with a required default. Employer-entered names are not translated. A statement keeps its snapshotted content and offers interface labels in the reader's language. Jurisdictional variation belongs in packs and adapters, not in code or translation. Support bidirectional text. Localisation is not a runtime dependency.

## 7. Acceptance criteria

| Gate | Outcome | Acceptance condition |
|---|---|---|
| G2 | Complete implementation (§1–6) | Every operation, route, permission, screen, component, setting, event, error, audit and log code, handler, help topic and message exists and maps to verification, with migrations, synthetic pack, root contract and storage register; no placeholder path |
| G3 | Independent use | A minimal consumer using only `CONTRACT.md` composes within the ADR-0012 ceiling and, headless with optional dependencies absent, sets up an employer, enrols a payee, calculates, approves, issues a statement, releases and exports payment and records its outcome, on a real database |
| G3 | Isolation (PAY-01) | Negative tests across two tenants, sibling and parent groups, two employer payrolls, a personal employer and two payees show no disclosure or effect through typed calls, HTTP, search, cursors, events, reports, exports, errors or jobs; hierarchy and membership alone give nothing |
| G3 | Authority (§4) | Every protected operation refuses missing permission, stale assurance, self-change, breached separation, forged context and revoked access by every path; required unknown dependencies fail closed |
| G3 | Calculation (PAY-02, 03, 06) | Every operation type, cumulative bands, rounding boundaries, proration, priorities, protected earnings and refunds match known answers; replay is identical; unsupported cases and failing packs are refused |
| G3 | Inputs and runs (PAY-04, 05) | Duplicate, late, superseded, missing and concurrent inputs and runs never pay twice; stale, blocked and unacknowledged runs cannot be approved; interrupted calculation resumes |
| G3 | Corrections and leavers (PAY-07) | Late hours, backdated pay, overpayment recovery, restatement and final pay preserve approved history and balances |
| G3 | Statements and self-service (PAY-08) | Issue timing, supersession, former-payee and delegate access and query journeys behave as specified; an unlinked or revoked account sees nothing |
| G3 | Payments and filings (PAY-09) | Destination change controls, partial, rejected, returned and unknown items, repeated export and lost responses never double-pay or claim settlement or filing; `pain.001` output validates against its schema |
| G3 | Exchange and authority (PAY-10) | Dry run matches commit; hostile files are inert; mode changes and provider outage cause no gap, duplicate or fallback; export reconciles on import |
| G3 | Rights and reliability (PAY-11, 12, §2.14) | Holds, retention, disposal and restore meet the rules; Audit and Logging failure and dependency loss are safe; workload meets the stated latency and recovery targets |
| G3 | Presentation (§6) | All journeys, including failures, work by keyboard and assistive technology in supported layouts and modes; owner visual approval against these compositions and the reference presentation |
| G3 | Usability (§6.1–6.6) | With at least five representative first-time users per role and no coaching: a payslip reader finds take-home pay and why it changed within 30 seconds; an officer adds a person and completes a problem-free monthly run without help; an approver identifies every exceptional change before approving. At least 80% complete each task unaided, no one mistakes sent for paid or an estimate for approved pay, and every failure found is resolved or accepted by the owner |
| G4 | Integrated journeys | With real IAM, Party, Audit, Help and selected sources and providers: hire to first pay from Employment and approved time, late correction, leaver, accounting posting, payment reconciliation and a payee reading payslips after leaving |
| G4 | Composition and content | Operation, route, permission, screen, responsibility and dependency mappings are verified both ways. Each live jurisdiction has a qualified pack or calculator and any required filing adapter or recorded manual procedure, with its own evidence; no jurisdiction is accepted by implication |
