# Help — Configuration

**Summary:** Defines Help-owned settings and host-supplied inputs without prescribing an implementation schema.

The following are conceptual setting identifiers. Help defines and validates its settings; the host selects values through the public composition contract. Configuration may manage approved host settings, but cannot reinterpret Help access rules. Effective values are scoped to the selected installation and, where allowed, tenant or view. No secret values or provider URLs belong here.

| Setting | Type / default | Scope / constraints | Authority and activation |
|---|---|---|---|
| enabled | boolean / false until selected | Installation | Host selects; no provider, routes or controls when off |
| presentationEnabled | boolean / false until selected | Installation; requires UI and Theme Manager | Host selects; core remains independent |
| httpEnabled | boolean / selected for clients needing HTTP | Installation; protected GUI needs safe server reads | Host selects validated transport; no public corpus bypass |
| protectedEnabled | boolean / false until selected | Installation/app area; trusted IAM and secure delivery required | Host selects; source and IAM rules cannot be weakened |
| supplementaryEnabled | boolean / false | Selected Publisher integration | Host selects; required publication port checked |
| fullTextSearchEnabled / widerDiscoveryEnabled | boolean / false until selected | Selected Search integration; wider discovery requires full-text mode | Host selects; require compatible Search query port and approved contribution readiness before affected search operations |
| selectedResources | inventory / required when enabled | Resolved release and public declarations | Host supplies; validate and activate matching corpus together |
| effectiveLocalePolicy | trusted policy / required | Supported locales and ordered approved fallback | Host resolves; source variants authoritative |
| routes / toolbarSlot | placement declaration / defaults in presentation | Host workspace and scope | Host selects; validate conflicts and disabled state |
| globalShortcut | optional key binding / none | View; cannot override OS/browser/assistive shortcuts | Host selects; Help validates |
| suppressionPolicy | trusted source/topic/variant restrictions / none | Host policy outside corpus; only narrows access | Authorised host; apply before reads; invalidate derived state |
| corpus / asset / metadata limits | bounded integers / operational defaults | Installation, applicable provider bounds | Help validates; no silent truncation |
| pageSize / query / link limits | bounded integers / operational defaults | Request and installation | Help validates and binds cursor to effective limits |
| concurrency / providerDeadlines | bounded integer/duration / operational defaults | Instance and request | Help validates; preserve total deadline |
| rate / cache bounds | finite positive limits and expiry / required effective values | Instance, scope and access policy | Help validates; refuse unbounded work and unsafe caching |
| optionalFeedback | approved host facility / absent | User consent where required | Host selects; no mandatory storage |

The authoritative numeric limits and targets are in [operational requirements](operational-requirements.md). Host settings may choose tighter limits; revised acceptance targets need owner approval and evidence. Document concrete implementation defaults and ranges in root CONTRACT.md. Reject invalid, ambiguous, incompatible or missing required settings. No silent permission widening. Changes to source selection or schema require a matching validated rebuild; changes to locale, area, scope, suppression or access policy invalidate affected views and caches. Apply other changes only when the declared compatibility and activation rules permit them. Maintain an effective configuration revision with provenance; no durable settings store is owned by Help. Unknown or unsupported revisions fail safely, and a rollback cannot revive withdrawn content.
