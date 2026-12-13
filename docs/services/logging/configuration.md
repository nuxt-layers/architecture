# Logging — Configuration

**Summary:** Defines the approved settings model and activation rules; actual configuration schema and values belong to the implementation.

Logging owns its versioned configuration schemas, defaults, validation, compatibility and application. The following settings have explicit scopes and authorities; narrower overrides are permitted only by approved policy.

| Area | Configurable properties | Scope | Authority |
|---|---|---|---|
| Diagnostic submission | Enabled sources and categories, severity thresholds, payload and rate limits, quotas and acceptance priorities | Installation, tenant, source | Approved operational policy |
| Persistence | Storage capacity and thresholds, batch size, flush interval and connection budget | Installation, deployment | Infrastructure capacity and approved operational policy |
| Delivery | Enabled destinations, destination selection, concurrency, retry policy, timeouts and circuit-breaking thresholds | Installation, tenant, source, destination | Approved operational and disclosure policy |
| Retention | Approved policy references, periods, processing frequency and batch limits | Installation, tenant, classification, category | Privacy and Legal Compliance constraints; approved operational policy |
| Archive | Permitted formats, import/export limits, protection profiles and temporary storage expiry | Installation, tenant, classification | Approved disclosure, retention and security policy |
| Presentation | Enablement, route placement, navigation, localisation and wording overrides | Host application | Host presentation policy; IAM controls access |
| Operations | Worker allocation, diagnostic processing recovery intervals, health thresholds, local diagnostic hand-off and configured outbox budgets, shutdown limits | Installation, deployment | Infrastructure capacity and approved operational policy |
| Cryptographic protection | Approved profiles, scoped key-provider references, rotation intervals and migration requirements | Installation, security domain, tenant, classification | Security policy, trusted key authority and Cryptographic-supported profiles |

Configuration owns approved values, revisions and distribution when composed; otherwise the host supplies approved values through the same contract. Logging's policy operation submits change requests to the responsible authority and applies approved effective revisions; it does not maintain a competing configuration registry, approval workflow or policy authority. Authorisation determines permission to view or change settings; Logging enforces its decisions. Infrastructure supplies resources and connections; the host owns composition and presentation choices.

Validate candidate revisions, scope, compatibility, dependencies and effective override precedence before activation. Apply approved changes atomically within their scope; distinguish dynamic changes from those requiring restart or migration. Retain the last valid revision only while still authorised, current and safe. Reject invalid updates without disrupting unaffected operations; missing or invalid mandatory settings block affected operations. No default or override may weaken mandatory security, privacy, disclosure or preservation requirements. Report effective revision, activation status and safe failure reasons.

## Defaults, types and validation

The implementation publishes bounded typed settings and exact supported defaults/ranges under the root CONTRACT.md. At conceptual level, numeric capacity, rates, durations, batch and concurrency limits are finite positive values in documented units, bounded by approved policy and available infrastructure; enums and identifiers are validated against supported profiles and scoped allowlists. Boolean feature switches are explicit. Lists of sources, destinations, attributes and rules are finite, scoped and uniquely identified. Policy, key and infrastructure values are opaque references or scoped ports, not secret contents.

Routine submission defaults to local hand-off, not durable confirmation. Remote service diagnostic submission is off by default; the HTTP API and GUI are independently enabled by the host, with public component availability independent of default page registration. External destinations, queue transport and external execution are not required for the minimum mode and must be explicitly approved. No unapproved sink, unsafe policy, default tenant, mock durable store or fabricated time is a fallback. Required operational limits, retention/disclosure/preservation settings and trusted resource bindings must be established before enabling affected work; absent approved defaults require supplied values. Choose deployment-specific numeric bounds and targets in the implementation/acceptance plan rather than asserting unsupported performance here.

Settings may be overridden only within approved scope, authority, compatibility and safety limits. The [data model](data-model.md) defines the effective Policy projection; [composition](composition.md) defines provider binding; [operational requirements](operational-requirements.md) defines measurable workload and recovery conditions.
