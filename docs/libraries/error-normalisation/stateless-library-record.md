# Error Normalisation

## Purpose, justification and ownership

Errors can take many forms. This library gives them a common shape. It helps callers show safe messages and prepare useful details for diagnosis.

A caller is the code that uses the library. A source is the owner of the work that failed. The source knows what the error means and what took place. It gives the library the facts it knows. The library checks those facts and returns a safe result.

Error Normalisation is a stateless technical library. It runs in the same process as its caller. It owns no records, stores, services or screens.

| Library owns | Source or host owns |
|---|---|
| Common error shapes, checks, classification, safe views and retry advice | Source codes and their meaning, approved mappings, access and disclosure decisions |
| Reusable, framework-independent error formatting | HTTP status selection, route handling, message wording and framework response construction |
| Bounded message and correlation references | Trusted identity, tenant scope, time, outcome, recovery, idempotency and reconciliation |

The library does not retry work, undo changes, send messages or create logs, audit evidence, reports, metrics or events. It does not manage incidents, look up secrets or decide if a change took effect. It does not translate text. No other artefact or infrastructure resource is required.

## Information model

A catalogue is a set of error definitions owned by one source. It has a schema version, source name and mapping revision. Each definition maps an input code to a stable output code, category, message key and retry hint. It may also name a severity and a field.

| Information | Meaning |
|---|---|
| Input code | A code that the source has selected from a trusted definition or approved provider mapping. |
| Stable code | A name for the error whose meaning must not change within a compatible contract. |
| Category | A common class of error. |
| Message key | A reference to text that the caller may translate. |
| Severity | Optional indication of importance: info, warning, error or critical. |
| Field | Optional safe reference to a field that needs attention. |
| Outcome | What the source knows about the work. |
| Retry hint | Advice only: yes, no, conditional or unknown. |
| Correlation and cause | Optional opaque references supplied by the source. They do not grant access. |

Categories are invalid, unauthenticated, forbidden, not found, conflict, throttled, unavailable, internal and unclassified. Use stable machine codes in the public contract.

| Outcome | Meaning |
|---|---|
| Rejected | The source refused the request. |
| Failed | The source knows the work failed; this alone need not prove rollback. |
| Cancelled | The source knows the work was cancelled; this alone need not prove rollback. |
| Timed out | A time limit passed; the final effect may not be known. |
| Uncertain | The source knows that the effect is in doubt. |
| Unknown | No reliable outcome was supplied. |
| Not committed | The source has proof that the relevant change did not take effect. |
| Committed | The source has proof that the relevant change took effect. |

A timeout or a status code cannot prove that a change took effect. Nor can it prove that it did not. Only the source can make such a claim. If a source needs more detail, it retains that detail in its own contract.

## Conceptual public contract: inputs and outputs

The library offers direct calls through its public package. Each call returns its result at once. The caller does not set up a service or start a job.

| Function | Why it exists | How it works and what it returns |
|---|---|---|
| Validate and resolve definitions | Check that a code has one clear meaning. | Check the whole bounded catalogue and its version; find the code; return recognised, unknown, invalid or incompatible. Reject duplicate input codes and conflicting meanings for a stable code. |
| Classify | Give the caller a common error type. | Use the resolved definition and trusted context; return category, optional severity, outcome and qualified retry advice. |
| Normalise | Give callers a common result. | Use the selected code and catalogue; return a versioned result with resolution and separate public and diagnostic views. |
| Sanitise and project | Keep private data out of each view. | Apply approved disclosure rules to known fields. Use a generic result when disclosure is not allowed. Do not copy raw errors. |
| Prepare message references | Help the caller show useful text. | Check the key, optional field and approved parameters. Return a safe reference, or a generic key when invalid. |
| Qualify retry advice | Avoid unsafe assumptions about retry. | Use the definition and explicit source facts. Never grant permission to retry. |
| Preserve correlation | Help relate an error to its source work. | Check and include only approved opaque references in the intended view. |
| Format standard errors | Avoid repeated response formatting in callers. | Build safe, framework-neutral error data from the authorised public view and explicit caller inputs. Support optional RFC 9457 output without owning HTTP transport. |

These are logical functions, not a demand for one export per row. The package must expose the fewest useful calls. Keep compatible public calls until a versioned change allows their removal. Do not require consumers to repeat library checks or formatting.

### Inputs and trust

The source supplies a stable input code, its catalogue, the facts it knows and any disclosure choices. The raw error may be passed for compatibility, but the library must treat it as opaque. It must not read its properties, follow causes or parse arbitrary provider text. The source adapter selects the code at the point where it knows the provider or domain contract. A reusable, safe mapping operation belongs in the library; knowledge of a particular provider belongs to its adapter.

The catalogue, context and disclosure rules must be trusted plain data from the caller. They are read-only inputs. The caller must not put secrets or personal data into codes, keys, parameters or opaque references. A check of the shape of a value cannot prove that it is safe to disclose.

### Results and disclosure

The public view is generic by default. An approved rule may reveal the mapped code, category, message key and retry hint. A field or safe message parameter needs its own approval. The source may hide distinctions such as forbidden and not found to avoid revealing that a protected item exists.

The diagnostic view is separate. It may contain the mapped code, category, source, mapping revision, severity, message key and retry hint when approved. It may carry the supplied outcome and, when separately approved, correlation or cause references. The outcome is unknown if the source has not supplied a valid one. The default must reveal no mapped or identifying details.

The complete result, including resolution and any matched definition, is for trusted source code. Send only the approved public view to an external client. A message reference may carry approved parameters and a field hint; it is not translated text.

### Retry advice and safe fallback

The library must never infer a safe retry from a timeout, a thrown value or an HTTP status. A yes hint needs explicit source confirmation of retry safety and a compatible known outcome. A committed, uncertain, timed-out or unknown outcome must never yield yes. A failed outcome alone does not prove that repeating the work is safe. Use conditional or unknown advice when facts are insufficient. The source alone decides whether to retry, reconcile or undo work.

Unknown codes, invalid definitions and incompatible versions yield a bounded generic unclassified result. Reject malformed or oversized input to the relevant function without leaking data. Missing policy must not widen disclosure. Do not call the normaliser again to handle its own failure.

## Operating behaviour, performance and reliability

All functions must run synchronously. They return values, not promises. They must not start jobs, call services, read files, use a clock, mutate inputs or change shared state.

The same inputs must give the same result. Calls must be safe to use independently and must not affect one another. The library must not run caller callbacks or inspect raw exceptions, including proxies, cyclic objects, nested causes and AggregateError values.

Bound the amount of work and the size of each result. The public contract must state the limits for catalogues, codes, strings, message parameters and references. Reject values outside these limits. Avoid unsafe coercion, getters, prototype traversal and unbounded serialisation. Trusted policy data must be validated before use.

Avoid repeated work where it serves no purpose. A validated catalogue may be reused if it cannot change behind the library's back. Such a design must not add a mutable global registry, hidden state or an external dependency. Choose the simplest approach that meets the stated bounds.

Keep codes and schema versions stable. Detect unsupported versions. State the supported runtimes and compatibility rules in the public contract. A compatible internal change must not force callers to change their code or data.

## Encapsulation and consumer integration

Install the library and import its documented root exports. Supply the source's code, definitions and trusted facts. Use only the view approved for the intended audience. No Nuxt module, plugin, service, store or initialisation is needed. Ship compiled JavaScript and type declarations so callers need no package-specific build step.

Keep all reusable error checks, classification, safe projection, message preparation, retry qualification and standard formatting in the library. The source keeps its domain policy, provider knowledge and authority. The host keeps its framework response handling and application policy. A host must not implement library rules in a wrapper. The same public calls must work in an independent consumer and a real application.

Apply the [TypeScript Package Standard](../../standards/typescript-package-standard.md), [Composition Standard](../../standards/composition-standard.md) and [ADR-0012](../../decisions/ADR-0012-trivial-composition.md). The capability-specific 50-line ceiling does not require artificial setup for this headless library. Assess the actual integration and remove duplicated reusable logic.

### Cooperating public contracts

All results go back to the caller. The library does not send them on. Other artefacts may use source-approved information through their own public contracts.

| Recipient | Source-owned use |
|---|---|
| Logging | Minimised diagnostic details; Logging owns its intake and delivery status. |
| Audit | Separately authorised accountable evidence; Audit owns its receipt and verification. A log receipt is not an audit receipt. |
| Reporting | Authoritative source facts and qualified outcomes, not counts of normaliser calls alone. |
| Observability | Safe metric and trace attributes; Observability owns health and alert decisions. |
| UI and Localisation | Safe keys, fields and parameters for accessible, translated messages. |
| Notifications | Approved notice content; Notifications owns delivery evidence. |
| Workflow, Scheduler and Message Queue | Advice to help the source decide recovery; each owns its own execution or transport facts. |

Failure of a downstream service must not stop local error handling. Mandatory audit duties and fail-closed rules remain with the source. Clock, Configuration, Privacy, Legal Compliance and Authorisation may inform source decisions, but the library calls none of them.

The same public boundary applies to domain sources, infrastructure and adapters. A database or remote provider error cannot establish a commit result. A queue error cannot establish custody or acknowledgement. A notice error cannot prove receipt. A payment or order timeout cannot prove rollback. A search error cannot prove indexing. Each source must preserve such distinctions in its own contract. Storage may use its own documented error codes if this optional library is absent. Site Hosting must distinguish transfer rejection, DNS timeout, binding conflict and unconfirmed TLS without revealing a claimant or secret.

### Reciprocal design references

The following source records retain their own specific codes, outcomes and policies. These links describe conceptual cooperation, not mandatory imports or verified integrations.

[temporal-gateway](../../adapters/temporal-gateway/adapters-record.md), [organisation-model](../../architecture/organisation-model.md), [persistence](../../architecture/persistence.md), [checkout](../../capabilities/checkout/capability-record.md), [legal-compliance](../../capabilities/legal-compliance/capability-record.md), [order](../../capabilities/order/capability-record.md), [pricing](../../capabilities/pricing/capability-record.md), [privacy](../../capabilities/privacy/capability-record.md), [process](../../capabilities/process/capability-record.md), [product](../../capabilities/product/capability-record.md), [profile](../../capabilities/profile/capability-record.md), [project](../../capabilities/project/capability-record.md), [publisher](../../capabilities/publisher/capability-record.md), [qualification](../../capabilities/qualification/capability-record.md), [reviews](../../capabilities/reviews/capability-record.md), [shopping-basket](../../capabilities/shopping-basket/capability-record.md), [subscription](../../capabilities/subscription/capability-record.md), [task](../../capabilities/task/capability-record.md), [time-attendance](../../capabilities/time-attendance/capability-record.md), [warehouse](../../capabilities/warehouse/capability-record.md), [office](../../compositions/office/compositions-record.md), [shop](../../compositions/shop/compositions-record.md), [todo](../../compositions/todo/compositions-record.md), [organisation-console](../../presentation/organisation-console/presentation-record.md), [page-builder](../../presentation/page-builder/presentation-record.md), [theme-manager](../../presentation/theme-manager/presentation-record.md), [ui](../../presentation/ui/presentation-record.md), [user](../../presentation/user/presentation-record.md), [message-queue](../../services/message-queue/services-record.md), [notifications](../../services/notifications/services-record.md), [payment-gateway](../../services/payment-gateway/services-record.md), [scheduler](../../services/scheduler/services-record.md), [search](../../services/search/services-record.md), [seo](../../services/seo/services-record.md), [site-hosting](../../services/site-hosting/services-record.md), [storage](../../services/storage/services-record.md)


## Security, privacy and correctness

Never copy exception messages, stacks, provider bodies, credentials or private payloads into a result. Do not reveal private resource existence by default. Check the audience before disclosing a mapped field, parameter or reference. A reference does not grant access or permit linkage across tenants.

The caller owns access checks and tenant scope. The library must not invent identity, time, outcome or authority. It owns no personal data store and performs no secret lookup. The source may supply time only as an explicit fact; the library is not a Clock authority.

## Standards and compliance guidance

Apply the governing [Architecture Standard](../../standards/architecture-standard.md), [Engineering Standard](../../standards/engineering-standard.md), [Security Standard](../../standards/security-standard.md) and [Privacy Standard](../../standards/privacy-standard.md). Apply the Capability Standard only where its shared requirements are relevant; this library is not a capability.

| Reference | Application |
|---|---|
| [RFC 9457](../../../RESOURCES.md#rfc-9457-3) and [RFC 9110](../../../RESOURCES.md#rfc-9110) | Safe optional HTTP Problem Details and correct status semantics. |
| [OWASP ASVS 5.0](../../../RESOURCES.md#owasp-asvs-50-ch-16) | Secure error handling and minimal diagnostics; Level 2 baseline and applicable Level 3 controls for critical uses. |
| [OpenTelemetry error conventions](../../../RESOURCES.md#opentelemetry-error-conventions) | Safe caller-owned error attributes; no library telemetry. |
| [ISO/IEC 25010:2023](../../../RESOURCES.md#isoiec-250102023) and [ISO/IEC 29100:2024](../../../RESOURCES.md#isoiec-291002024) | Reliability, testability and privacy. |
| [ECMA-262](../../../RESOURCES.md#ecma-262) | JavaScript error semantics. |
| [NCSC secure design](../../../RESOURCES.md#uk-ncsc-secure-design), [ICO data protection by design](../../../RESOURCES.md#ico) and [UK Software Security Code of Practice](../../../RESOURCES.md#uk-software-security-code-of-practice) | Secure and private design; guidance where applicable, not proof of certification. |

## GUI and test presentation (advisory)

No product GUI is required. The library owns no screens, routes, dashboards or incident cases. A separate incident management capability is outside this design.

Consumers present errors through their own UI and Localisation contracts. Apply the [Presentation Standard](../../standards/presentation-standard.md) and applicable [WCAG requirements](../../../RESOURCES.md#w3c-wcag-22), including error identification, suggestions, status announcements and error prevention where relevant. A synthetic test workbench may use public calls to show safe results, but is not a product feature or a dependency.

## Conceptual acceptance and remaining work

Completion requires evidence of all the following conditions.

1. The design meets each approved grade and the explanatory prose meets the Flesch Reading Ease target of 70. The descriptor matches the design and passes schema and architecture index checks.
2. The public contract defines each supported call, input, result, limit, runtime and compatibility rule. All approved functions work through root exports.
3. Known codes from distinct sources resolve consistently. Unknown, malformed, duplicate, conflicting and incompatible definitions fail safely.
4. Hostile raw errors, including getters, proxies and cycles, are never read. Excessive inputs fail safely within stated bounds.
5. Public and diagnostic views respect their own disclosure rules. Secrets, stacks and private resource existence stay hidden by default. Invalid message parameters and references cannot leak raw data.
6. A payment or provider timeout preserves uncertainty and never yields unconditional retry advice. No outcome, identity, permission or time is invented.
7. Calls are synchronous, deterministic, bounded and free of side effects. Inputs remain unchanged. Compatible updates preserve meaning and consumer integration.
8. An independent consumer installs and uses the compiled package without Nuxt, network, storage or another artefact. Verify supported Node and browser use through the public contract.
9. Actual application error paths use the public contract. Measure integration and show that reusable library rules are not repeated in the host. Source-owned policy remains with the source.
10. Separate source submissions to Logging, Audit, Reporting and other recipients retain their own authority and outcomes. No implicit dispatch or mandatory downstream dependency exists.

The approved ERR-01–ERR-08 boundaries are retained. Acceptance is based on evidence, not the existence of a package or a test screen.
