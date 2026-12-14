# Clock

Give every artefact one explicit, deterministic meaning for instants, civil dates and times, time zones and daylight saving, so that no consumer invents its own date and time rules.

## 1. Purpose and ownership

Clock is the platform's temporal semantics service. Booking, Scheduler, Authentication, Billing, Logging, Integrations and every other artefact that records, compares, calculates or presents time use it to obtain a current instant from a host-supplied source and to parse, validate, convert, calculate, compare, format and exchange temporal values. Its value is consistency: the same input, rules and source give the same result on the server and in the browser, and ambiguous or incomplete time is refused rather than guessed.

Clock owns:

- the canonical temporal kinds, their encodings, valid ranges and precision;
- strict parsing and validation, explicit patterns and named protocol interchange formats;
- time-zone validity, zone conversion, daylight-saving resolution and calendar versus elapsed arithmetic;
- reading the current instant from a supplied clock provider, and refusing when a required provider is absent or fails;
- runtime-reported time-zone rule provenance for a resolution;
- its error definitions, interface messages, help and optional diagnostic presentation.

Clock owns no business records, preferences, tenant data, events or durable state.

| Responsibility outside the artefact | Owner |
|---|---|
| Approving, applying and verifying the host UTC source; synchronisation, holdover, failover and assurance evidence (INF-05, CFG-07) | Infrastructure |
| Time-source health history, offset, drift and alerting | Observability |
| Supplying the trusted clock provider and assurance evidence to protected operations | Composition host |
| The minimum assurance a decision needs, and failing closed when it is not met | The protected domain operation (for example Authentication, Authorisation, Billing) |
| Which zone, jurisdiction, calendar rule, working days, holidays and disambiguation policy apply | Domain owner, Legal Compliance or Configuration as applicable |
| Deadline validity, expiry acceptance, reservations, schedules, attempts and their reconciliation after clock changes | Booking, Authentication, Scheduler, Message Queue and other domain owners |
| Effective locale, time zone, hour cycle and patterns for a viewer | Configuration, Profile and the host, which resolves and passes them |
| Monotonic elapsed timing for timeouts and performance intervals | Host runtime and consumer |
| Retaining original values, zone, policy and rule provenance as evidence | The record owner |
| Error projection, diagnostics delivery and accountable evidence | Error Normalisation, Logging and Audit through the caller |

Trust boundary: Clock interprets what it is given. A successful reading is not proof of synchronised UTC; a valid value is not proof of business truth, authenticity or permission; browser or device time is never authoritative for access, expiry, legal or financial decisions.

Clock is a framework-independent semantic core with separable Nuxt, Nitro and presentation integrations (ADR-0009, ADR-0019). The core has no package dependency and needs no database, network, identity or provider lifecycle.

## 2. Functional design and lifecycle

### Temporal kinds

| Kind | Meaning | Invariant |
|---|---|---|
| Instant | An exact point on the UTC time line | Always explicitly UTC; never local time |
| Date | A civil calendar date with no zone | Never silently midnight UTC |
| Time | A civil time of day with no zone | Not an instant |
| Local date-time | A civil date and time with no zone | Not an instant until resolved in a named zone |
| Zoned date-time | A civil date-time with its offset and named IANA zone | The offset must be valid for that zone at that instant |

Dates use the proleptic Gregorian calendar within a fixed year range of 0001–9999, which also bounds every generated result. Values keep up to nanosecond precision through parsing, conversion, arithmetic and resolution; supplied precision is never rounded silently. Leap-second notation is rejected. Values are exchanged as canonical text tagged with their kind; localised or patterned text is presentation and is never a storage or interchange format.

### Functions

| Function group | Behaviour and invariants | Result |
|---|---|---|
| Current time | Read the current instant, or today's date in a stated zone, from the instance's provider. Without a provider the runtime system clock is used and is labelled non-authoritative. A provider-required instance refuses a missing provider at creation and never substitutes system or browser time when the provider fails or returns an invalid reading. Providers are scoped to an instance, request or test; there is no mutable global or production time override. | Instant or date, or a provider failure |
| Strict parsing and validation | Accept only the canonical form of the requested kind. No coercion, trimming, inferred offset or zone, or free-text guessing. A boolean validation form never throws. | Typed value or invalid-input failure |
| Explicit patterns | One locale-independent token grammar for dates, times and local date-times, shared by parsing and formatting: padded and unpadded numbers, English month and weekday names, 12-hour clock, quoted literals and optional seconds. Weekdays must agree with the date; two-digit years need an explicit century, never a sliding pivot. Lossless patterns round-trip; lossy patterns are presentation only. Instants and zoned values are not pattern kinds. | Value or string, or invalid-pattern, invalid-input or invalid-config failure |
| Protocol interchange | Read and write the timestamp forms platform protocols require: RFC 3339, JWT NumericDate, epoch milliseconds, HTTP-date (including its obsolete forms), RFC 5322, ISO 8601 basic, and ASN.1 UTCTime and GeneralizedTime. Every format resolves to an exact instant; input without an offset is rejected; output uses the strictest form; documented truncation is never silent; two-digit years follow the standard's own rule. Validation of representation does not establish authenticity. | Instant or protocol value, or failure |
| Formatting and serialisation | Locale-aware human-readable output for an explicit or default locale, zone and hour cycle; canonical serialisation of a validated value. Results never depend on the runtime's own zone or locale. | String |
| Time-zone interpretation | Validate an exact, case-sensitive IANA name (including `UTC`, `Etc/*` and links, which are kept as given); list the primary zones every supported runtime agrees on; convert an instant to a zone and back without changing the instant; resolve a local date-time in a named zone. A daylight-saving gap or overlap is refused by default; `earlier`, `later` or `compatible` resolves it only when the caller states that policy. A zone is never inferred from an offset. | Zoned value, instant, boolean or list, or failure |
| Arithmetic and comparison | Calendar units (years, months, weeks, days) for dates; elapsed units (hours, minutes, seconds) for instants and times; one category per call for local date-times; for zoned values, calendar units move local fields in the named zone and elapsed units move the instant. Month-end overflow clamps; empty, fractional or mixed amounts are refused. Comparison requires the same kind (zoned values compare by instant). Elapsed difference and midpoint use exact elapsed time between instants, truncated to whole units; calendar differences are not offered. A civil-day deadline is calendar arithmetic in the zone the rule is read in, not a multiple of 24 hours. | Value, ordering or integer, or failure |
| Rule provenance (CLK-01) | On the server, report the runtime, engine, ICU and tzdb versions the runtime itself reports, and resolve a local date-time while retaining the original local intent, zone, policy, zoned result, instant and those versions. Unknown versions are explicitly null. | Provenance record, or unsupported-operation failure off the server |
| Diagnostic sample | On request from a host-authorised server route, return the current server reading with its source (system clock or host provider), the fixed assurance label `not-verified`, the effective presentation values and whether they were host-resolved, the zone list and rule provenance. Host-supplied patterns are validated before return. | Sample, or failure |

All functions except current time, today and the diagnostic sample are deterministic: identical inputs and rules give identical results. Protocol parsing reads the clock only for HTTP-date's two-digit years, so an injected provider makes it deterministic too.

### Trusted time and clock changes

<a id="final-completeness-review--eight-concerns-resolved-17-november-2026"></a>
<a id="owner-approval-and-ntp-governance-clarification-17-november-2026"></a>
<a id="approved-utc-source-classification-and-geographic-selection-17-november-2026"></a>
<a id="approved-invariant--utc-authority-and-local-civil-time-17-november-2026"></a>

- **UTC authority (P-CLK-05, CLK-02, CLK-03).** Authoritative readings come from a verified, approved UTC source that Infrastructure synchronises and assures. The host supplies the reading through the synchronous provider port and, separately, the assurance evidence. Clock makes no NTP request, runs no synchroniser and certifies nothing. The protected operation checks the evidence against its own threshold and fails closed, or follows a bounded holdover policy its owner permits, when the provider or assurance is missing, stale, unverified or insufficient. Pure parsing, conversion and calculation remain available throughout an outage.
- **Civil time.** The selected IANA zone interprets UTC for local civil time; it never selects, replaces or authenticates the UTC source, and the source's location never determines anyone's zone.
- **Wall clock versus elapsed time (CLK-04).** Instants are wall-clock UTC and may step forwards or backwards after correction, suspend or migration. Elapsed difference measures between supplied instants and is not a monotonic timer. Clock offers no monotonic interval or persistent elapsed deadline; consumers use their runtime's monotonic facility. A backwards step never revalidates an expired credential; a forwards jump never by itself justifies an irreversible action. Owners reconcile missed or late work.
- **Rule changes (CLK-01).** Zone rules come from the runtime's IANA data, which must meet a documented minimum release and agree between server and every supported browser. Rules published later apply only once the runtime is updated. Provenance is runtime-reported, not an independently verified identity or historical archive; Clock does not promise to replay a past civil-time resolution after a rule change. Record owners keep the original local intent, zone, policy, rule provenance and instant, and re-evaluate future local-time commitments under their own policy.
- **Calendars.** Clock calculates only the stated temporal operation; it never infers holidays, working days or which deadline is legally effective.

### Lifecycle and operation

Each call validates, transforms and returns, or fails without a partial result. Clock instances are immutable. Settings are validated when an instance or the Nuxt application starts, on both server and client, so invalid settings fail before rendering or hydration. There is no startup work beyond validation, no background activity, and nothing to drain or release at shutdown.

| Operational concern | Requirement | Failure and recovery |
|---|---|---|
| Bounded work | Every operation is synchronous and processes bounded input: fixed published maximum lengths for canonical, patterned and protocol text and for patterns, checked before parsing; the year range bounds arithmetic | Oversized input fails as invalid; no unbounded scanning or retry |
| Concurrency | No shared mutable state; instances and providers are independent per request | Not applicable beyond isolation |
| Runtime support | Server and browser runtimes with native temporal and IANA support, stated in the public contract | Importing on an unsupported runtime fails immediately with a message naming the supported runtimes; this is the only failure that precedes operations and is not a Clock error |
| Server and browser parity | Identical results for the same inputs, zones, rules and settings; the first browser render uses the server's resolved settings | Divergent runtimes are unsupported until verified |
| Compatibility | Kinds, encodings, precision, pattern grammar, interchange rules, zone validity and error codes are versioned contract; changes that alter results need regression evidence and a versioned contract change under ADR-0008 | Consumers adopt new versions deliberately |

**Not Applicable — CDC-07, CDC-10, CDC-38:** Clock owns no records or stores, so it has no schema, migration, retention, backup, events, outbox, asynchronous work, caching, search, reports or derived views. No storage register is required.

## 3. Public interfaces

<a id="idealised-public-input-interfaces-conceptual-contract"></a>

These are intended conceptual interfaces; the root `CONTRACT.md` of `nuxt-layers/clock` defines the actual exports, signatures and limits.

| Model | Contents |
|---|---|
| Temporal value | Kind (one of the five kinds in §2) and canonical text |
| Clock settings | Optional locale (BCP 47), time zone (IANA) and hour cycle (h11, h12, h23, h24) |
| Display options | Clock settings plus optional date and time styles |
| Disambiguation | `reject` (default), `earlier`, `later`, `compatible` |
| Amounts | Integer calendar units or integer elapsed units, never both |
| Clock provider | The ADR-0012 structural port: synchronous `now()` returning a canonical instant |
| Rule provenance | Runtime, engine version, ICU version or null, tzdb version or null, evidence `runtime-reported` |
| Provenanced resolution | Local date-time, zone, disambiguation, zoned result, instant and rule provenance |
| Presentation preferences | Host-resolved locale, zone, hour cycle and date, time and date-time patterns; the host owns this shape |
| Diagnostic sample | Instant, source, assurance `not-verified`, preferences and their source, zone list and rule provenance |

| Interface | Typed operations | Input → Output |
|---|---|---|
| `current-time` | create clock, create provider-required clock, now, today | Settings and provider → clock instance; instance → instant; optional zone → date |
| `temporal-validation` | parse, is valid, parse with pattern, is valid time zone | Kind and text, or pattern → value or boolean |
| `temporal-formatting` | format, format with pattern, serialise | Value and options or pattern → string |
| `temporal-interchange` | parse interchange, format interchange | Named format and text or number ↔ instant |
| `time-zone-interpretation` | to zone, resolve local, to instant, list time zones | Instant, local date-time, zone and policy → zoned value or instant; list |
| `temporal-arithmetic` | add, compare, difference, midpoint | Values, amounts and unit → value, ordering or integer |
| `rule-provenance` | server rule provenance, resolve local with provenance (server only) | Local date-time, zone and policy → provenanced resolution |
| `diagnostic-sample` | read diagnostic sample (server only) | Optional host-resolved preferences and provider → diagnostic sample |
| `error-definitions` | error catalogue and failure normalisation | Clock failure, context, disclosure → normalised error view |

The same operations and results apply on server and client through a framework-independent entry, a Nuxt composable and a server entry; the server entry and the provenance and diagnostic operations run only within server request handling. Operations need no artefact permission; caller trust constraints are in §4.

**Not Applicable — CDC-09:** Clock registers no HTTP routes. The host may expose the diagnostic sample on its own authorised route with no-store caching; the mapping, status codes and authorisation are the host's. **CDC-11:** protocol interchange is covered above; there is no import, export or bulk exchange.

### Errors

Failures raise a typed Clock error carrying a stable code and safe structured parameters; raw runtime exceptions never cross the interface. Clock publishes one immutable source catalogue (source `clock`, revision token) conforming to the [Error Normalisation](../../libraries/error-normalisation/stateless-library-record.md#3-public-interfaces) schema, and an optional helper that passes a Clock failure, caller context and caller-authorised disclosure to it. Parameters and raw messages are never projected. Unknown exceptions remain unclassified and use the shared fallback. Retry advice is advisory and never authorises fallback time.

| Code | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| `CLOCK_INVALID_CONFIG` | Invalid settings, options, century or missing required provider / invalid | Rejected; no | `clock.error.*`; generic by default |
| `CLOCK_INVALID_PATTERN` | Malformed, contradictory or oversized pattern / invalid | Rejected; no | As above |
| `CLOCK_INVALID_INPUT` | Text or value that does not match the requested kind or format, or is out of range / invalid | Rejected; no | As above; input never disclosed |
| `CLOCK_INVALID_TIME_ZONE` | Name not accepted as an IANA zone / invalid | Rejected; no | As above |
| `CLOCK_AMBIGUOUS_LOCAL_TIME` | Local time occurs twice and policy is `reject` / conflict | Rejected; no, unless the caller chooses a policy | As above |
| `CLOCK_NONEXISTENT_LOCAL_TIME` | Local time falls in a gap and policy is `reject` / invalid | Rejected; no, unless the caller chooses a policy | As above |
| `CLOCK_INCOMPATIBLE_TYPES` | Operands of kinds the operation does not combine / invalid | Rejected; no | As above |
| `CLOCK_UNSUPPORTED_OPERATION` | Unsupported unit, amount, format or server-only operation / invalid | Rejected; no | As above |
| `CLOCK_PROVIDER_UNAVAILABLE` | Supplied provider failed or returned no valid instant / unavailable | Failed, no reading; conditional on provider recovery | `clock.error.provider-unavailable`; generic by default |

A provider failure is distinct from invalid caller input: Clock reports it as `CLOCK_PROVIDER_UNAVAILABLE` itself rather than relying on the caller to classify it. The code establishes only that no reading was obtained; it never qualifies assurance.

## 4. Roles, permissions and data protection

Clock owns no principals, permissions, roles or tenant scope and makes no access decision. Callers authenticate and authorise their own operations, choose and protect the provider, and treat temporal input as untrusted. The host authorises the diagnostic route using its own operational permission; Clock exposes no route by itself.

Integrity controls: strict validation without coercion; bounded inputs; refusal instead of guessing zones, offsets or DST resolution; no substitution of system or browser time for a required provider; per-instance providers so one request cannot affect another; values returned as data, never executed or rendered as markup. The diagnostic sample discloses runtime versions and server time, so it is served only on an authorised, uncached route; its presentation keeps simulations local and certifies nothing.

Privacy: Clock retains no input or output and emits no telemetry. Times and zones linked to people may be personal data; consumers own lawful processing, disclosure and retention. Effective preferences pass only for the authorised viewer and never into shared or public configuration. Logged failures use codes, not values.

**Not Applicable — CDC-16 (legal), CDC-18:** Clock reaches no legal conclusions and holds no policy, commercial or procedural authority; it calculates only what the caller specifies.

## 5. Dependencies and composition

| Dependency or contribution | Public contract / resource | Required or optional | Behaviour when unavailable or failing |
|---|---|---|---|
| Runtime | Native temporal, `Intl` and IANA zone data at the documented minimum release | Required | Import refused on unsupported runtimes |
| Error Normalisation | Canonical catalogue type and normalisation contract | Required for the catalogue (design/type); runtime only for the normalisation helper | Core operations unaffected |
| Host clock provider | ADR-0012 clock port | Optional in general use; required for authoritative current time | System clock labelled non-authoritative; a provider-required instance refuses |
| Infrastructure UTC assurance | `utc-assurance` resource (requirement kind `utc-synchronisation`), consumed by the host and the protected operation, not by Clock | Required only for authoritative mode | Protected operations fail closed; Clock unaffected |
| Configuration, Profile and host | Host-resolved presentation preferences passed as plain values | Optional | Clock defaults apply |
| UI and Theme Manager | `component-library`, `effective-theme` | Optional; diagnostic presentation only | Headless Clock unaffected; diagnostics must not be rendered without them |
| Help and message resources | Native resources contributed under ADR-0011 | Contribution only | No Help or message runtime is required |

Clock imports none of its consumers and never queries Configuration, Profile, Identity, Observability or Infrastructure; the host composes them, keeping dependencies acyclic (ADR-0016).

| Setting | Type / default | Scope / constraints | Authority and activation |
|---|---|---|---|
| `locale` | BCP 47 tag / `en-GB` | Application default; overridable per instance or call | Host configuration; validated at startup |
| `timeZone` | IANA zone / `UTC` | Default for date and presentation only; never a rule's jurisdiction | As above |
| `hourCycle` | h11, h12, h23, h24 / `h23` | As above | As above |

Settings are non-sensitive and need no secrets, environment variables or network. Invalid values fail with `CLOCK_INVALID_CONFIG` on server and client.

Composition: one documented operation extends the host with the Clock layer and sets the three defaults, within the ADR-0012 50-line ceiling, with no adapters or routes. The framework-independent entry is consumable directly without Nuxt. Diagnostic presentation is enabled only by the host mounting the component, wiring its own authorised server route to the diagnostic sample, and composing UI and Theme Manager. Clock declares its optional host UTC requirement in `infrastructure-requirements.json` without provisioning anything.

**Not Applicable — CDC-23:** no migrations, readiness service, shutdown or recovery lifecycle beyond startup validation.

## 6. Presentation, help and internationalisation

Clock is headless by default (ADR-0009, P-CLK-03). It supplies no pages, navigation, date picker or preference editor; preference editing belongs to Configuration and Profile presentation, and the time-synchronisation operator page belongs to Infrastructure. Consumer screens using Clock must label presented times accessibly, name the zone where another reader could see a different date, handle DST ambiguity and use the server's resolved settings for the first render.

### Clock diagnostics

One optional, embeddable diagnostic workspace for developers and operators. The host chooses placement and route and authorises access. It follows the Presentation Standard operational workspace reference, of which it forms part.

| Aspect | Requirement |
|---|---|
| Purpose | Inspect the server's current reading and its provenance, preview presentation settings, and verify Clock semantics without changing anything. |
| Presentation | Icon-led sections: Overview (server UTC, selected-zone time, separate browser comparison); Preferences (locale, zone search and selection, hour cycle, three patterns, formatted and parsed previews); Assurance (source, `not-verified` label, runtime rule provenance); Verification facilities (DST gap and overlap resolution, calendar and elapsed arithmetic, protocol interchange round trip, provider failure and recovery). Checking, observed, stale and unavailable samples are distinct; a stale sample is never shown as current. Failures show actionable localised guidance from Clock's messages. |
| Interaction and behaviour | Refresh the server sample after hydration; edits, previews and simulated failures stay local and are discarded on reset or removal; no setting is saved and no source is changed. Container-responsive layout, keyboard and assistive-technology operation, light and dark modes, WCAG 2.2 AA. |
| Public operations | `diagnostic-sample` through the host route, and the client-side operations of §3 |
| Permissions | Host-owned authorisation for the route and workspace; no Clock permission |
| Help resources | Context `clock.diagnostics`, with section contexts `clock.diagnostics.overview`, `.preferences`, `.assurance`, `.facilities` |
| Internationalisation resources | `clock.diagnostics.*` |

### Help

| Context / topic | Audience and access | Required coverage | Locale / contribution constraints |
|---|---|---|---|
| `clock.diagnostics` and its section contexts | Developers and operators with access to the workspace | What each section shows; why a reading is not verified and where assurance lives; DST resolution policies; calendar versus elapsed time; protocol formats; stale and unavailable states | `en-GB` initially; source-owned `/help/` resources contributed under ADR-0011; no Help dependency |

Headless use needs no native help; integration guidance belongs in the public contract.

### Interface messages

| Message key / key family | Usage and coverage | Approved parameters | Locale / formatting constraints |
|---|---|---|---|
| `clock.error.*` | One key per error code in §3 | None from failure parameters | `en-GB` initially; caller-selected locale and fallback |
| `clock.diagnostics.*` | Every heading, label, state, badge, guidance and result text in the diagnostic workspace | Named, typed values only (for example zone, format, unit) | No hard-coded interface text; accessible wording; dates and times formatted by Clock in the effective locale |

Formatted temporal output is localised by the caller's explicit locale; English month and weekday names in patterns and protocol formats are fixed by design and are not interface text.

## 7. Acceptance criteria

Apply the [Architecture](../../standards/architecture-standard.md), [Capability](../../standards/capability-standard.md), [Engineering](../../standards/engineering-standard.md), [Nuxt Layer](../../standards/nuxt-layer-standard.md), [Composition](../../standards/composition-standard.md), [Security](../../standards/security-standard.md), [Privacy](../../standards/privacy-standard.md) and [Presentation](../../standards/presentation-standard.md) standards.

| Gate | Outcome / requirement reference | Acceptance condition |
|---|---|---|
| G2 | Complete contract (§§2–5) | Every interface in §3, the kinds, limits, supported runtimes, settings and catalogue are implemented and documented in root `CONTRACT.md`, with no undocumented export or private import; the canonical catalogue type is consumed, not copied. |
| G2 | Provider failure (§3) | A failing provider or invalid reading raises `CLOCK_PROVIDER_UNAVAILABLE` from the operation itself; the contract revision records the change. |
| G2 | Messages and help (§6) | Diagnostic presentation uses `clock.diagnostics.*` and `clock.error.*` with a complete `en-GB` catalogue and native help for every listed context; no hard-coded interface text. |
| G3 | Semantics (§2) | Round trips for every kind and precision; leap years, month-end clamping, invalid dates, year bounds, leap-second rejection; DST gaps and overlaps under each policy; zone validity including case, links and `Etc/*`; calendar versus elapsed arithmetic across DST; elapsed difference and midpoint to the nanosecond. |
| G3 | Patterns and interchange (§2) | Every token and rule, including refusals and lossless round trips; every interchange format against its standard's examples, with range, truncation, weekday and two-digit-year rules. |
| G3 | Trusted time (§2, §4) | Injected providers are isolated per instance and request; provider-required instances refuse absent or failing providers without substitution; pure operations continue after provider failure; no network or synchroniser activity. |
| G3 | Errors (§3) | Every reachable failure maps to its code; the catalogue resolves all codes with the stated categories, retry and message keys; default projection discloses no input or parameters; unknown faults stay unclassified. |
| G3 | Independent consumption and parity (§§2, 5) | A minimal host built from root `CONTRACT.md` alone composes Clock within 50 lines, and a framework-independent consumer uses the core without Nuxt; server and every supported browser produce identical results and zone lists with the browser set to another zone and locale; invalid settings fail on both sides. |
| G3 | Diagnostic presentation (§6) | The optional workspace renders only when mounted, is accessible to WCAG 2.2 AA, reflows by container, distinguishes stale and unavailable samples, keeps simulations local, and receives owner visual approval against the reference composition; headless use pulls in no presentation dependency. |
| G4 | Authoritative time (§2) | In an integrated host with the Infrastructure UTC provider, a protected operation accepts fresh trusted evidence and fails closed on missing, expired, stale or untrusted evidence, while Clock conversions continue; Clock itself makes no assurance claim. |
| G4 | Consumer integration (§§1, 5) | Representative consumers store canonical values, state the rule's zone and policy for deadlines, use server time for protected decisions and pass only viewer-authorised preferences; SSR and hydration agree with host-resolved preferences. |

No material unresolved decision blocks the agreed scope. Deferred by decision rather than unresolved: a common monotonic elapsed-time port, only if several consumers show a repeatable need (CLK-04); browser-side rule provenance and verified historical replay (CLK-01); and production UTC assurance outside the catalogued development environment, which belongs to Infrastructure.
