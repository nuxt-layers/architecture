# Help — Security

**Summary:** Defines source-owned audience rules, IAM enforcement, confidentiality and privacy.

### Who may read a topic

The source declares who may read each topic and the risk of sharing it. Use the following audience rules. They are not a new set of IAM roles.

| Audience | Rule |
|---|---|
| Everyone | The source has approved the topic for public use. It has low security risk and needs no sign-in. |
| Signed-in users | The user has a valid session and the rights needed for the topic and its scope. |
| Staff or administrators | The user has the specific IAM permissions for the task, group or tenant. |
| Developers and operators | The user has the explicit developer or operator permission for the topic and its scope. A staff or admin role alone is not enough. |

A topic with no clear audience or risk decision must not be shown. Only low-risk, explicitly public topics may appear in the public area. A higher-risk topic must never be made public by a host override. Sign-in alone does not grant access to protected help. Developer help in the app is a source-approved resource in `help/`. Private developer notes in `docs/` do not enter Help. The same rules apply to titles, tags, links, media, translations and search data.

Check all requests and provider replies. Limit input and work. Give safe output and safe links. Use least privilege and server-side access checks. Keep private bodies, titles, keys, counts, media and indexes out of public bundles and source maps.

Check current rights before each read. Never trust a cached grant. Separate cached results by release, scope, language and access policy. Clear them on changes to any of these or to publication. Set time and size limits. Rebuild from the real source after a fault. Never restore stale protected help. Do not store private reading history or raw search terms.

## IAM and app context

The active app area sets the upper limit on what Help may show. In a public area, show only low-risk help approved for everyone, even if the visitor has signed in. In a protected area, show public help plus the topics allowed by the current IAM decision and the source's area rules. A signed-in user may search all help they are allowed to read in that area, not just the topic for the current task. Do not let the current context grant rights or reveal a hidden feature.

On sign-in or a change of area, rebuild the permitted menu, search scope and current topic. On sign-out, expiry, loss of rights, tenant switch or an unknown IAM state, clear protected text, links, counts, results, history and cached views. Cancel outstanding reads. Recheck access before showing any new reply. If the open topic is no longer allowed, return to public help or a safe empty view. Do not name the hidden topic in that view.

Use current trusted IAM facts on the server before reading protected content or building search results. Follow source access rules and IAM decisions for every topic, including fallback links, translations, assets, print, deep links, suggestions and guided steps. The host may further restrict access, but cannot widen the source's rules. If IAM is absent or fails, serve only approved low-risk public help within the app area. Do not treat a failed check as an allow decision.
A result names the source, topic, installed release, valid version, content revision, requested and actual language, match type and safe link. For a published article, include its Publisher ID and confirmed revision. Do not expose private paths, hidden facts or raw errors.

The host supplies trusted facts about the caller, session, tenant, site, app area, assurance, enabled features and installed release. Help uses the public IAM caller and access decision ports. Use IAM Integration when the host has composed it, or the equivalent public Authentication, Identity and Authorisation contracts through the host. Use the shared shapes in ADR-0012. Help does not own roles, grants, sign-in or session state. It never reads IAM stores.

For each protected topic, ask for the source-declared permission against the trusted resource and scope. Enforce the current decision and any assurance or recency rule. Do not infer access from a role name, a client flag, a route or a signed-in state. Unknown or denied rights fail closed. Public help does not need IAM, but must meet the public audience rule.

## Permission catalogue

| Permission | Purpose / action | Resource and scope | Authority / constraints |
|---|---|---|---|
| Topic access (source-declared) | Read, browse, search, guides and assets | Source topic, related resources, app area, current tenant/site | Explicit low-risk public rule or current IAM permission and scope; check each step, link and asset |
| `help.coverage.read` | Inspect coverage and quality | Permitted source, scope and fields | Authorisation; check required Audit evidence and source scope |
| `help.status.read` | Inspect readiness and provider state | Permitted operational scope | Authorisation; check source scope and mandatory evidence as applicable |

Topic access means the source's public audience rule or its declared IAM permission for that topic and scope. It is not a new blanket read grant. Check guide steps and assets against their own rules as well. A list, count or search must not expose a topic the caller cannot read. Filter before ranking, counting and paging. Apply the same rules to direct calls and HTTP calls.

Help declares `help.coverage.read` for coverage and `help.status.read` for operational status. These grants do not give access to all sources or private topics. Check the relevant source scope and any mandatory Audit evidence before disclosure. Developer and operator topics still need their own source-declared IAM grants. The access view gives only the allowed Help surfaces and actions, not hidden topic IDs, raw policy or a copy of the user's roles. It does not grant rights to later reads.

## Trust, distribution and private data

### Public and private files

Check how a file ships before checking how the app shows it. Public packages may contain only data approved for public release. This includes titles, keys, media and metadata. Hiding text in a server view does not hide it from someone who can get the package.

Ship truly private help through an approved private release channel or a protected resource provider set by the host. Keep private keys and hints out of public declarations. The source still owns the content, its history and its version rules.

Build a server-only corpus and index for private files. Keep them out of client bundles, static exports, source maps, public packages and public search. Refuse protected files if the host cannot keep them safe. A static public-only app cannot offer private help.

Check all requests and provider replies. Limit input and work. Give safe output and safe links. Use least privilege and server-side access checks. Keep private bodies, titles, keys, counts, media and indexes out of public bundles and source maps.

Check current rights before each read. Never trust a cached grant. Separate cached results by release, scope, language and access policy. Clear them on changes to any of these or to publication. Set time and size limits. Rebuild from the real source after a fault. Never restore stale protected help. Do not store private reading history or raw search terms.

Apply the [Security Standard](../../standards/security-standard.md), including ASVS 5.0 L2 and relevant L3 controls for sensitive operations. Treat browser inputs, package paths, manifests, provider replies, content, media and search projections as distinct trust boundaries. Require trusted session, principal standing, tenant and resource scope and applicable assurance; a group hierarchy, delegation or role label alone conveys no rights. Enforce current IAM decisions including revocation and explicit grants. Use provider-owned transport protection and reviewed platform primitives; do not add custom cryptography or key custody. Maintain proportionate threat modelling in the implementation repository. Any future application-level cryptography follows ADR-0020 and the Cryptographic contract.

## Privacy and evidence

Use purpose-limited transient context and request facts. No personal clickstream, tracking, consent store or durable private reading history is required. Host feedback uses explicit consent where required. Apply the [Privacy Standard](../../standards/privacy-standard.md) to storage caused by Help. Respect source restrictions, correction, erasure and preservation; discard derived copies when access or source authority changes, without changing source records. No independent legal determination or publication authority is transferred to Help.

Limit repeated reports. Do not log normal no-match queries, raw queries or protected keys. Use Clock's public time contract when time is needed. Distinguish qualified time from missing time. Reporting may receive scoped total quality counts, not a personal click trail.

Host and source owners send evidence of their own accountable actions to Audit. Help sends evidence for privileged coverage reads and sensitive access refusals when the Security Standard requires it. Use trusted actor, scope, outcome, qualified time and correlation. Never send article bodies or raw queries. Use the Audit public intake. Tell accepted evidence apart from pending or failed delivery. Refuse a privileged action if required evidence cannot be supplied. Normal public reading is not audited.
Accountable actions must not disclose article text, raw queries or hidden resource identities to unauthorised parties. The responsible owner retains any mandatory evidence and holds. See [operational requirements](operational-requirements.md#diagnostics-and-reporting) for diagnostic failure isolation.
