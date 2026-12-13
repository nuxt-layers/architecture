# Help — Native help

**Summary:** Defines the native help that Help itself supplies. Actual content remains in its owning repository.

## Ownership and contribution

Help supplies native user guidance in root `help/` under ADR-0011 and the Capability Standard §3. Developer and maintainer notes stay in root `docs/`. Help resolves its own topics through the same engine and access checks, without recursive opening or a second provider. Essential labels and corrections remain usable without topic resolution. The source resource model is in [data model](data-model.md); source coverage and checks are in [functional design](functional-design.md).

Provide a complete initial `en-GB` help set for all applicable screens, actions and workflows. Additional approved BCP 47 variants use the same stable topic and context identities and record the reviewed source revision. Use compatible release metadata, safe content and the public declaration convention in [composition](composition.md). Do not register each resource in the host. Public help must be approved low-risk; protected guidance needs current topic and source scope. Private developer notes do not enter Help.

## Native contexts

| Context / topic | Audience and access | Required coverage | Locale / contribution constraints |
|---|---|---|---|
| `help.centre` | Permitted Help users | Getting started, browse and navigation | Initial en-GB, approved variants, same source key |
| `help.search` | Permitted Help users | Queries, filters, results and incomplete search | Same |
| `help.article` | Permitted Help users | Reading, language, provenance and links | Same |
| `help.context` | Permitted Help users | Context selection, pinned views and closing | Same |
| `help.inline` | Permitted Help users | Local guidance and full guide links | Same |
| `help.error` | Permitted Help users | Error guidance and safe correction links | Same |
| `help.guide` | Topic and step access | Guided steps, progress, conditions and fallback | Same |
| `help.coverage` | `help.coverage.read`; `help.status.read` for status; scoped access | Coverage, gaps, status and filters | Same; protected distribution where required |

Declare stable subordinate field, action and error keys for each applicable view; use the error catalogue's stable codes as the source-owned error context references or explicitly mapped stable keys. Include language and access changes, failure and recovery, and the limits of available guidance. Cover supported headless consumption where user-facing guidance applies. Use plain language, source factual review and the topic and media rules in the functional design. Do not publish sensitive implementation detail to public audiences.
