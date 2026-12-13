# Help — Internationalisation

**Summary:** Defines Help-owned interface messages, keys, parameters and contribution independently of native help.

## Ownership and locale

App composition owns the choice and assembly of message files. Its reusable framework integration finds and checks the files. The chosen i18n tool joins them and formats messages. The host sets locale and override rules. Sources own their words. Localisation can help translate them, then hands the results back to the source for approval.

Help owns only its own screen messages. It does not join message files for other artefacts. UI, Configuration, Profile and Localisation do not own this task either. No new service is needed. Neither Help nor Localisation is needed to show approved text in more than one language. Hosts must not write their own message merging code.

Publish a complete initial `en-GB` message catalogue in root `i18n/`; support additional approved BCP 47 variants without changing code. Apply ADR-0011 and the [Presentation Standard](../../standards/presentation-standard.md). Do not hard-code user-facing interface wording in domain logic or Vue views. Use approved deterministic host fallback, actual language and direction, text expansion, pluralisation and locale-aware formatting through the standard locale facilities. No runtime translation service is required. Use Clock for applicable time semantics.

## Message families

| Message key / key family | Usage and coverage | Approved parameters | Locale / formatting constraints |
|---|---|---|---|
| `help.centre.*` | Centre headings, menu, getting started and browse controls | Named safe text labels if needed | en-GB complete; approved variants |
| `help.search.*` | Search, filters, paging, loading, empty, partial, failure and announcements | Bounded non-negative permitted counts, safe labels | Format numbers/plurals by locale; no raw private query |
| `help.article.*` | Contents, related links, release, language, print, copy and fallback | Approved release and language labels, safe source label | Actual language and direction |
| `help.context.*` | Global/local Help, panel, follow/pin, resize and close | Safe permitted context label | Accessible names and status |
| `help.inline.*` | Inline disclosure and full guide links | Safe field or action label | Accessible wording |
| `help.error.*` | Error help controls and correction references | Approved safe correction labels only | No raw cause |
| `help.guide.*` | Step, progress, start, pause, resume, back, next, exit and text alternative | Positive step number and count; safe approved labels | Locale-aware numbers and accessible announcements |
| `help.coverage.*` | Scoped findings, filters, readiness, status and provider state | Permitted counts, locale, safe release/source labels | Scope and completeness clear |
| Exact error keys in [error catalogue](error-catalogue.md) | Safe error wording and applicable approved correction references | Only parameters approved in that catalogue | Do not infer retry or permission from wording |

Each family covers all applicable labels, headings, instructions, actions, placeholders, controls, loading/empty/partial/stale/unavailable/error states, hints and accessible names or announcements in its screen definition. Publish a stable, complete key inventory in the implemented public contract; reject missing or ambiguous keys in development. Use only declared named typed parameters, escape text, validate values and preserve plural and parameter semantics. Do not join translated sentence fragments or pass hidden resource facts. Host overrides may change wording, not source instruction authority, access or parameter contracts. Validate overrides and namespace uniqueness during public resource composition. Native topic translation and interface messages are separate; use [help](help.md) for native content.
