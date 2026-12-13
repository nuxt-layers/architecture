# Help — Public interfaces

**Summary:** Defines the intended transport-independent operations. Exact exported signatures belong in the implemented root CONTRACT.md.

## Primary typed service

Expose a framework-independent TypeScript `HelpService` through composition. Bind trusted caller facts and scope on each call. Never keep one user's rights in a shared service. All reads return promises of typed results, including safe absence and failure states. Asset reads may return a bounded stream. The names below define the planned contract, not shipped APIs.
See [data model](data-model.md#public-request-and-result-models) for shared types and [security](security.md) for topic access and diagnostic permissions.

| Typed operation | Permission | Input → Output |
|---|---|---|
| resolveContext | Topic access | ContextQuery → ContextResult: exact, fallback or safe absence |
| listTopics | Topic access for each result | TopicQuery → Page of TopicSummary |
| getTopic | Topic access | TopicRequest → TopicView or safe absence |
| listCategories | Topic access for each result | CategoryQuery → Page of CategoryView |
| searchHelp | Topic access for each result; selected Search query contract ready | SearchQuery → SearchPage with match and completeness state, or explicit unavailable result |
| getGuide | Topic and step access | GuideRequest → GuideView or safe absence |
| getAsset | Topic and asset access | AssetRequest → permitted AssetContent or safe absence |
| getCoverage | help.coverage.read | CoverageQuery → CoveragePage with scoped gaps and counts |
| getStatus | help.status.read | StatusQuery → StatusView with scoped readiness and provider state |
| getAccess | Public or current IAM scope; no extra grant | AccessQuery → AccessView for permitted Help surfaces |

## Other public interfaces

Build work, host composition and view state do not need remote calls. Native Help has no create, edit, delete or publish operations.

| Typed operation | Permission | Input → Output |
|---|---|---|
| composeHelp | Trusted host | CompositionInput → HelpService or readiness failure |
| compileResources | Trusted build or host | ResourceInventory and reader → checked corpus or findings |
| validateResources | Trusted build or host | ResourceInventory → bounded validation findings |
| registerContext / updateContext / releaseContext | Current view; no access grant | Context key, parent and scope → local state |
| resolveActiveContext / openHelp | Same topic access on read | Current or explicit key → Help view or safe absence |
| getIndexProjection | Approved Search registration and source access; independent of Search query readiness | Scoped request → permitted index fields and revision or withdrawal facts; supports independent data contribution, not mandatory reverse runtime invocation |
| getErrorDefinitions | Trusted source use | Version → Help error catalogue |
| getHelpDocumentType | Approved host composition | Version → reusable help document type |
| presentHelp | Same topic or diagnostic access | View configuration → shared Help components |

Source resource declarations remain public package data, not a remote registration command. The root CONTRACT.md must define exact exported types, signatures, bounds, stable error codes and compatibility rules. All interfaces share the same checks and core logic. Do not add host-specific API handlers.

## Validation, paging and outcomes

A requested scope, area or language is a hint. Check it against trusted context. Check input and provider output shapes, identifiers, versions, language tags and the bounds in [operational requirements](operational-requirements.md). Bind cursors to query, release and authorised scope. Use stable order and reject stale or mismatched cursors. Filter before ranking, counting and paging. An empty valid result is distinct from partial or failed work. An inaccessible resource is indistinguishable from an absent one where existence is protected. Recheck rights before disclosure. A result neither grants rights nor proves a business outcome.

For versioned resource schema and compatibility rules see [composition](composition.md). For result certainty and errors see [error catalogue](error-catalogue.md). For the HTTP mapping see [HTTP API](http-api.md). No new business events, scheduled handlers, durable outbox, native import/export or private data access are required. The independently available Search projection is a bounded public contribution for selected discovery; the Search query port is required for that feature. The optional Publisher document type is a bounded public integration port. Source-owned data and approval remain with the source.
