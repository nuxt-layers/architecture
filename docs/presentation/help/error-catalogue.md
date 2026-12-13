# Help — Error catalogue

**Summary:** Defines Help-owned errors and their controlled use with Error Normalisation.

Help owns the meaning of its errors. Use Error Normalisation with stable codes and message keys. Approve correction links at the source. Select the input code and supply the versioned catalogue, known outcome and separate disclosure choices. Do not pass raw errors for the library to interpret. Approve correlation, cause, field, correction key and message values independently. Keep private causes out of public views.

Use source namespace `help` and a versioned catalogue. The following code meanings and categories remain stable. The message key is the same stable name as the code. No raw exception, path, query, hidden topic ID or private cause is an approved public parameter. The initial public message keys need no parameter; an optional opaque support reference requires separate disclosure approval. Use the actual outcome and qualified retry rules from Error Normalisation.

| Code | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| `help.invalid-request` | Invalid key, language or query / invalid | Rejected; no unchanged retry; correct request | `help.invalid-request`; safe field/correction only if approved |
| `help.invalid-resource` | Resource fails validation / invalid | Rejected or failed as known; correct declaration before retry | `help.invalid-resource`; restricted validation detail |
| `help.not-found` | No permitted result / not_found | Rejected or safe absence; browse permitted help | `help.not-found`; mask missing and denied alike |
| `help.incompatible` | No compatible topic / conflict | Rejected; use matching release | `help.incompatible`; show release facts only if permitted |
| `help.unavailable` | Required input or provider not ready / unavailable | Failed, timed out or unknown as known; conditional retry if safe | `help.unavailable`; do not expose private provider details |
| `help.limit-exceeded` | Declared limit exceeded / throttled | Rejected; narrow request or wait as applicable | `help.limit-exceeded`; safe limit/correction only |
| `help.internal` | Unexpected internal fault / internal | Failed or unknown as known; conditional or unknown retry | `help.internal`; safe support reference only if approved |

Normal absence and approved fallback are result states, not faults. Mask refused or withdrawn help as not found when details are private. Never show raw errors or private causes. Use approved translated words and checked message values. Retry advice does not grant rights.

For a denied known operation or missing authentication use the approved public refusal mapping and HTTP status without inventing a topic or revealing its existence. Use the generic Error Normalisation fallback if definition or disclosure checks fail. The actual read outcome determines certainty; a timeout or status never proves source state. Do not recursively normalise or log a fault from the same failing chain. Technical projections and diagnostic severity follow [operational requirements](operational-requirements.md); message resources follow [internationalisation](internationalisation.md).
