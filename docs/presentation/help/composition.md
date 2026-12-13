# Help — Composition

**Summary:** Defines public bindings, supported modes, resource discovery and dependency direction.

## Operating profiles

| Profile | Required prerequisites | Safe absence |
|---|---|---|
| Disabled | None | No Help provider, routes, controls or resource processing |
| Headless native | Valid source inventory and safe corpus, Rich Text, Error Normalisation, trusted release and effective locale policy | No Nuxt, UI, Theme Manager, Publisher, Search or Localisation required |
| Graphical native | Headless prerequisites plus Nuxt, UI and effective Theme Manager contract | Missing graphical prerequisite disables the GUI; no unstyled mode |
| Protected | Selected native profile plus trusted caller, valid session, scope, assurance, current IAM access decisions and secure server delivery; Audit when required | Deny affected reads; only approved low-risk public help remains available |
| Supplementary | Selected native profile plus Publisher's current publication and access contract; protected prerequisites for restricted articles | Native help remains available, supplementary status is unavailable |
| Full-text discovery (including optional wider discovery) | Selected native profile plus approved Search query contract and independently available source contribution | Free-text discovery is unavailable; contextual lookup, exact retrieval and direct browsing remain available |

These modes can be used together. They are not separate services. Logging, Clock, Reporting, Content Editor and Localisation are optional. If a selected feature needs a port, it must fail safely when that port is missing.

## Replaceable parts

Keep the compiler, engine and Nuxt layer in one artefact. Give each a public entry point. The compiler reads the source files and makes a corpus in a common format. The engine reads that format through typed interfaces. It must not depend on a Nuxt database schema.

Keep file readers, content tools, search methods and the data layout private. They can change without breaking the contract. The public contract keeps stable keys, safe trees, revisions, access rules and result states. A safe tree is the checked form of text that UI can draw without raw HTML.

Give the file schema and public interfaces a version. Check and convert supported old schemas in the compiler. Reject unknown required versions with a clear error. New fields and topic types need stated defaults or a clear unsupported result. Never ignore new safety or access rules. Keep keys stable. A compatible upgrade must not need changes to the app's source code.

Use clear, bounded extension points for new providers and views. Test each on its own. Do not add a general plugin system or run code from help files. Keep provider adapters inside Help, not in the host.

Nuxt Content is a choice, not a rule. It may process files or adapt them to the corpus. It must pass the safe tree and private content checks. It must not set the engine's contract, data model or runtime needs. A different tool or a small custom tool is also valid. Nuxt i18n is a choice for app message assembly, not the Help core. Use TypeScript, the agreed toolchain and licence and supply chain checks. Do not add a second rich text renderer or require a hosted service.

Publish a complete root CONTRACT.md at implementation. Provide one composition operation and public TypeScript entry points. The core runs without Nuxt, browser APIs or Theme Manager. Use standard `app/`, `server/` and `shared/` source directories according to runtime responsibility, including the independent compiler and engine. Keep server-only readers and protected delivery in `server/`, browser-safe independent contracts and utilities in `shared/`, and client-specific state and views in `app/`. Follow the Capability Standard §3 without imposing Nuxt on the core. Meet the 50-line full composition ceiling in ADR-0012. Normal public calls count as use, not composition. The host chooses routes and may turn off the views. Help owns all reusable bindings, query code and controls. The host must not write Help adapters, maps or screens.

## Contracts and contributions

| Dependency or contribution | Public contract / resource | Required or optional / applicability | Inputs, outputs and behaviour when unavailable or failing |
|---|---|---|---|
| rich-text | safe content validation | Required — Native and supplementary formatted help | Refuse the affected core operation; cannot substitute an unsafe or missing provider. |
| ui | Shared controls and safe tree rendering | Optional — Required when GUI is enabled | Headless core remains available; standard GUI is disabled and cannot be accepted without this prerequisite. |
| theme-manager | Effective theme and semantic tokens | Optional — Required when GUI is enabled | Headless core remains available; standard GUI is disabled and cannot be accepted without this prerequisite. |
| authorisation | Current source-declared permissions, risk and scope for protected help | Optional — Protected help | Only approved low-risk public help; protected requests denied. |
| publisher | Independently managed supplementary help | Optional — Supplementary help | Native help remains available. |
| search | Authorised full-text query and candidate results | Required for selected full-text or wider discovery; optional for native lookup/browse | Refuse affected free-text queries when unavailable; native contextual lookup and browsing remain available. |
| error-normalisation | error definition validation and normalisation | Required — Help errors | Refuse the affected core operation; cannot substitute an unsafe or missing provider. |
| logging | Redacted operational diagnostics | Optional — Diagnostics | Lookup results remain unchanged; report diagnostic absence. |
| clock | Qualified operational time where needed | Optional — Timed operational signals | No qualified time claim. |
| reporting | Scoped aggregate quality reporting | Optional — Quality reporting | Coverage remains locally available. |
| content-editor | Generic editing of supplementary publications | Optional — Supplementary authoring | No editing link; Help remains read-only. |
| localisation | Optional source translation workflow | Optional — Translation coordination | Use approved bundled language variants. |
| audit | Accountable evidence for applicable privileged Help operations | Optional — Privileged operations requiring evidence | Refuse affected operations when evidence is mandatory; public help remains available. |
| authentication | Trusted session and assurance facts through host IAM ports | Optional — Protected help | Only approved low-risk public help. |
| identity | Trusted principal and tenant scope through host IAM ports | Optional — Protected help | Only approved low-risk public help. |
| iam-integration | caller-resolution and access-decision-port | Optional — Host-selected IAM composition | Use equivalent host-supplied public IAM contracts or public-only help. |

The host binds the documented public ports once and supplies trusted release, caller and area context, settings, effective locale, source inventory and permitted route placement. No host-specific adapter or private store access. When protected Help is enabled, current caller and access facts are mandatory for each protected operation. Required Audit evidence is mandatory when applicable. Optional provider failure never becomes an allow decision.

### Finding the files

The Composition Standard owns the common file declaration rules. They define data, not a new package or service. Each source lists its files through its root public contract and public package exports or release manifest. Help owns the schema for help files and checks it. A source need not install Help or Nuxt Content.

The host selects the parts of the app and their releases once. Its build supplies that same list to Help. The Nuxt layer reads the public declarations of selected layers and independent packages. These packages need not contain a Nuxt layer.

Read each file from the exact package instance in use, even when linked or managed by a package manager. Do not search private code, the working folder or node_modules for guessed paths. Do not scan all dependencies. A dependency of a selected part may supply help only if the host selects its resource use through the public composition data. Count the same source and release once. Reject two active releases with the same source prefix unless an approved scheme keeps them apart.

The Nuxt adapter passes the list to the compiler. Other hosts pass their existing list once through the public TypeScript interface. The compiler reads files through a bounded reader. It does not use Nuxt's file rules. Stay inside declared roots. Reject path traversal, links that escape a root and undeclared network reads.

The host need not register each source or topic again. The same declaration rules work for help files and message files, either alone or together.

### Dependency direction and cycle prevention

UI owns generic slots and lifecycle markers. A marker carries a stable context key. It carries no content, selector, permission or user data. Use the public UI marker, or the same neutral data contract in other hosts. Help installs its provider once. It draws the global toolbar button in the host slot and optional local Help controls through shared UI slots. With no provider the markers do nothing and no Help controls appear. The source screen still works.

UI never imports Help, finds topics or calls the Help server. Sources need not import Help. Logging's native help and context references are data contributions; the shared UI slot supplies the host-composed presentation binding, not a Logging-to-Help service dependency. Help uses Rich Text and Error Normalisation in the core. Its Nuxt layer uses UI and Theme Manager. No reverse dependency, shared private store, mandatory event bus, host adapter or per-screen host wiring is allowed.

A context interface registers a key with its parent and scope, updates it and releases it at the end. It can resolve the active context and offer an open-help action. Keep this state per view, not in a shared server singleton. Headless callers pass keys directly. Any new UI primitive must be part of UI's public contract and pass acceptance before use.
Logging's descriptor records information exchange for its help contribution; Help's descriptor retains optional diagnostic use of Logging. Under [FAC-10](../../architecture/artefact-discovery.md#fac-10--conceptual-dependency-evidence-and-validation), do not initialise either by requiring the other's GUI or diagnostics. The host composes Logging's independent diagnostic service before Help's optional diagnostic binding. Logging publishes native help resources and context keys as data and generic UI slots; the host places the Help-owned controls. Logging's core and screens do not call a Help engine or require it to initialise. The only service call in that pair is Help to the independent diagnostic port; never route a Logging diagnostic failure back through Help. Resource discovery, display and host placement are separate contributions, not reverse service invocations. If an actual published contract requires a reverse call or package edge, the selected mode cannot be accepted until the owning design/contract discrepancy is resolved. Do not remove a real dependency to conceal a cycle.

Publisher is optional for supplementary help. Search is required for the selected full-text or wider discovery feature; direct lookup and browse do not require it. Host composition registers eligible document types and independently available approved corpus contributions or snapshots. Help compilation and topic/context mapping initialise independently of Search readiness; Search ingests the selected approved generation before enabling free-text queries. Neither provider may initialise by invoking Help operations that require that provider. Assess any actual reverse read or callback contract under ADR-0016; use independent data contribution rather than a cyclic required service edge. Current source permission and publication are checked on use, not inferred from registration. The host may select a compatible IAM composition or its equivalent ports; no Help dependency on private IAM implementation. Content Editor and Localisation remain source or host workflows, not prerequisites for native lookup.

Validate the combined contract, package and Nuxt extension graph at G2–G4, including optional selected modes, startup, invocation and failure recursion. The conceptual graph alone is not proof. No mandatory store, queue, scheduler or infrastructure service is required by basic Help compilation, lookup and browse; Search retains its own selected-mode infrastructure requirements; protected delivery requires a safe server boundary and approved private resource channel. Any selected resource provider must be compatible and verified, not a fixture. Declare provider-independent infrastructure requirements only if actual implementation needs them.

## Lifecycle binding

Use the [configuration](configuration.md) and [operational requirements](operational-requirements.md) for activation, readiness, recovery and stopping. Keep contribution declarations independent of Help and internationalisation. The host composes the global top-right entry and applicable contextual controls with trusted site, caller, selected release, locale and active context. Source and host must not implement Help's reusable viewer, mapping registry or access logic. Native help and routine message resolution do not require each other; interface messages are independently assembled from source catalogues under ADR-0011 and the Presentation Standard. Logging contributions do not require Help; ordinary Help operations do not require diagnostic delivery, while mandatory access and evidence guarantees remain binding. Do not add a universal manifest or runtime registry.
