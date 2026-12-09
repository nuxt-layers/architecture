# Error Normalisation

## Purpose, justification and ownership

Errors can take many forms. This library gives them a common shape. It helps callers show safe messages and prepare useful details for diagnosis.

A caller is the code that uses the library. A source is the owner of the work that failed. The source knows what the error means and what took place. It gives the library the facts it knows. The library checks those facts and returns a safe result.

The library holds no state. It runs as part of the caller's code. It owns no records, stores, services or screens.

| Library owns | Source or host owns |
|---|---|
| Common error shapes, checks, classification, safe views and retry advice | Source codes and their meaning, approved mappings, access and disclosure decisions |
| Reusable, framework-independent error formatting | HTTP status selection, route handling, message wording and framework response construction |
| Bounded message and correlation references | Trusted identity, tenant scope, time, outcome, recovery, idempotency and reconciliation |

The library does not retry work, undo changes, send messages or create logs, audit evidence, reports, metrics or events. It does not manage incidents, look up secrets or decide if a change took effect. It does not translate text. No other artefact or infrastructure resource is required.

## Information model

A catalogue is a list of error rules from one source. It has a schema version, source name and mapping revision. Each rule links an input code to a stable code, category, message key and retry hint. It may name a severity and a field too.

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

| Error categories |
|---|
| Invalid, unauthenticated, forbidden, not found, conflict, throttled, unavailable, internal, unclassified. |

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

The caller uses the public package. Each call returns its result at once. There is no need to set up a service or start a job.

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

The list shows what the library must do. It need not offer one call for each task. Keep the set of calls small. Keep old calls working until a new contract version allows their removal. Callers must not repeat the checks or build the same error shapes.

### Inputs and trust

The source sends a code, its list of rules, known facts and choices about what to show. Old calls may still pass the raw error. Do not read it. Do not read its fields, follow its causes or parse text from a provider. The source picks the code where it knows what the error means. The library owns the shared rules for mapping codes. The source adapter knows the provider.

The caller must supply plain, trusted data for its rules and facts. The library must not change these inputs. Keep secrets and personal data out of codes, keys, parameters and references. A value can have the right shape and still be unsafe to share.

### Results and disclosure

The public view hides details by default. An approved rule may show the mapped code, error type, message key and retry hint. Each field or message parameter needs approval too. The source may use the same result for forbidden and not found. This helps hide the fact that a private item exists.

Keep the diagnostic view apart from the public view. Show only the approved details listed below. Use the known outcome, or unknown if no valid one was supplied. Hide all mapped and identifying details by default.

| Diagnostic fields |
|---|
| Mapped code, category, source, mapping revision, severity, message key and retry hint; supplied outcome; separately approved correlation and cause references. |

Only trusted source code may use the full result. Send only the approved public view to a client. A message reference can hold approved values and a field hint. It does not contain translated text.

### Retry advice and safe fallback

Do not assume a retry is safe just because a call timed out, threw an error or returned a status. Say yes only if the source confirms it is safe and the known outcome allows it. The rules below apply. Failure alone does not prove it is safe to try again. If in doubt, use conditional or unknown. The source alone decides if it should retry, check or undo the work.

| Outcome constraint |
|---|
| Committed, uncertain, timed out and unknown must never yield yes. |

If a code is not known, a rule is not valid or a version is not supported, return a small generic result. Reject bad or large inputs without leaking data. If no rule allows a detail to be shared, hide it. Do not call the normaliser again to deal with its own failure.

## Operating behaviour, performance and reliability

All calls must be synchronous. They return values, not promises. Do not start jobs, call services, read files or use a clock. Do not change inputs or shared state.

The same inputs must give the same result. One call must not affect the next. Do not run code passed in by a caller. Do not read any raw error, even when it has a complex form.

Set limits on the work done and the size of each result. State the limits in the public contract. Reject values that fall outside them. Do not use unsafe ways to read or convert data. Check trusted rules before use.

| Required bounds and hostile inputs |
|---|
| Catalogues, codes, strings, message parameters and references; Never inspect raw errors, including proxies, cyclic objects, nested causes and AggregateError values. Do not execute getters, perform unsafe coercion, traverse prototypes or serialise without bounds. Trusted policy must be plain data; proxies are outside that trust boundary. |

Do not repeat work for no good reason. A checked list of rules may be used again if it cannot change. Do not add a shared store, hidden state or a need for outside code. Use the simplest way to keep work within the limits.

Keep codes and their meaning stable. Detect versions that are not supported. State where the code can run and which changes are safe in the public contract. A safe change inside the library must not force callers to change their code or data.

## Encapsulation and consumer integration

Install the package and use the calls named in its public contract. Give it the source's error code, rules and trusted facts. Use only the view that the source has approved. There is no need to set up a Nuxt module, plugin, service or store. Ship built JavaScript and type files. Callers must not need to build the library.

Keep all shared error rules and tasks in the library. The source keeps its own rules, provider knowledge and rights to make decisions. The host owns its framework and app rules. A host must not copy library rules into its own code. The same calls must work on their own and in a real app.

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

If another service fails, the library must still work. The source must still meet its audit duties and deny access when required. Other artefacts may help the source make a choice. The library does not call them.

The same rules apply to all sources. An error does not prove that work took effect or that it did not. A queue error does not prove who holds a message. A notice error does not prove it was received. A payment timeout does not prove rollback. A search error does not prove that an index changed. Keep these facts in the source contract. Storage can use its own codes if this library is not present. Site Hosting must tell its own error types apart without exposing private facts.

| Site Hosting distinctions |
|---|
| Transfer rejection, DNS timeout, binding conflict and unconfirmed TLS must remain distinct without exposing a claimant or secret. |

### Reciprocal design references

These sources own their codes, facts and rules. The links show how they may work with the library. They do not mean that a package import is required or that the code has been tested.

[temporal-gateway](../../adapters/temporal-gateway/adapters-record.md), [organisation-model](../../architecture/organisation-model.md), [persistence](../../architecture/persistence.md), [checkout](../../capabilities/checkout/capability-record.md), [legal-compliance](../../capabilities/legal-compliance/capability-record.md), [order](../../capabilities/order/capability-record.md), [pricing](../../capabilities/pricing/capability-record.md), [privacy](../../capabilities/privacy/capability-record.md), [process](../../capabilities/process/capability-record.md), [product](../../capabilities/product/capability-record.md), [profile](../../capabilities/profile/capability-record.md), [project](../../capabilities/project/capability-record.md), [publisher](../../capabilities/publisher/capability-record.md), [qualification](../../capabilities/qualification/capability-record.md), [reviews](../../capabilities/reviews/capability-record.md), [shopping-basket](../../capabilities/shopping-basket/capability-record.md), [subscription](../../capabilities/subscription/capability-record.md), [task](../../capabilities/task/capability-record.md), [time-attendance](../../capabilities/time-attendance/capability-record.md), [warehouse](../../capabilities/warehouse/capability-record.md), [office](../../compositions/office/compositions-record.md), [shop](../../compositions/shop/compositions-record.md), [todo](../../compositions/todo/compositions-record.md), [organisation-console](../../presentation/organisation-console/presentation-record.md), [page-builder](../../presentation/page-builder/presentation-record.md), [theme-manager](../../presentation/theme-manager/presentation-record.md), [ui](../../presentation/ui/presentation-record.md), [user](../../presentation/user/presentation-record.md), [message-queue](../../services/message-queue/services-record.md), [notifications](../../services/notifications/services-record.md), [payment-gateway](../../services/payment-gateway/services-record.md), [scheduler](../../services/scheduler/services-record.md), [search](../../services/search/services-record.md), [seo](../../services/seo/services-record.md), [site-hosting](../../services/site-hosting/services-record.md), [storage](../../services/storage/services-record.md)


## Security, privacy and correctness

Never copy raw error text, stacks, provider data, secrets or private data into a result. Hide the fact that a private item exists by default. Check who may see each field, value or reference. A reference does not give access or grant the right to link data across tenants.

The caller checks access and tenant scope. The library must not make up who acted, when, what took place or who has rights. It does not store personal data or look up secrets. The source may give it a time. The library does not tell the time.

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

There is no need for a GUI. The library owns no screens, routes, dashboards or incident cases. A service that tracks incidents is outside this design. A separate incident-management capability remains deferred until the Observability design establishes a distinct durable case lifecycle.

Callers show errors through UI and Localisation. Follow the [Presentation Standard](../../standards/presentation-standard.md) and applicable [WCAG requirements](../../../RESOURCES.md#w3c-wcag-22). A test screen may show safe results from public calls. It is not a product feature and the library does not need it.

| Downstream accessibility |
|---|
| Error identification, suggestions, status announcements and error prevention where relevant. |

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
