# ADR-0009 — Headless Capability Layers

**Status:** Accepted  

> **Summary:** The functional core operates without a GUI. An artefact may supply optional, separable screens using Theme Manager's public styling rules. The host can enable, override or disable these screens.

## The decision

An artefact providing functional behaviour retains a headless core suited to its responsibility. Headless excludes mandatory presentation, not required functional or infrastructure providers (ADR-0012 and ADR-0022). A justified reusable GUI may be an optional, separable part of a capability, adapter or library, regardless of core framework. This does not grant new ownership or require a GUI.

A framework-independent core exposes its contract without Nuxt, Nitro, Vue or presentation dependencies. An optional Nuxt contribution may share the repository without changing core classification. Do not move existing screens solely for conformity.

<a id="repository-and-consumption-convention-6-december-2026"></a>

### Repository and consumption convention

All software artefacts MUST use the applicable `app/`, `server/` and `shared/` source directories, not an alternative or parallel `src/` tree. Apply the detailed placement rules in the [Engineering Standard](../standards/engineering-standard.md#engineering), including standalone TypeScript libraries. Use only necessary directories. Generated distribution output may remain separate.

Server-only SDKs, secrets and privileged operations MUST NOT enter `shared/` or client bundles. Framework-independent code MUST NOT import Nuxt runtime APIs. Headless artefacts need no artificial Nuxt files, empty directories or hosts.

Use the applicable root `docs/`, `help/` and `i18n/` resource directories under [ADR-0011 §9](ADR-0011-content-rich-text-help-and-internationalisation.md#9-resource-directories-and-composition) and the Capability Standard §3. These are separate from Nuxt source directories and do not require a presentation runtime for headless consumption.

Place independent server code in `server/` and browser-safe independent code in `shared/`. Exclude Nuxt handlers, plugins, auto-imports and runtime aliases from the standalone dependency graph. Use explicit imports and exports. Compile only supported standalone entry points and dependencies. Prevent accidental Nuxt registration or exposure of the core. Do not duplicate implementations. Preserve public exports and runtime compatibility when reconciling nonconforming layouts.

Prefer one repository and package with distinct public entry points: compiled headless exports and an explicit optional Nuxt entry (for example `./nuxt`). Keep framework and UI dependencies optional for headless consumers. Justify separate packaging or repositories. Preserve supported exports and runtime compatibility.

Prove independent Node.js consumption without Nuxt, Nitro or Vue. Separately verify optional Nuxt composition, security, accessibility and disabled/absent behaviour. Apply ADR-0012 and the relevant standards. Do not invent a universal service or manifest requirement.

| The headless core offers | The core never offers or depends on |
|---|---|
| **Contracts:** types, schemas and pure helpers | Pages, routes, layouts or components |
| **Server functions:** one clear task each | Styling or class maps |
| **An HTTP API**, which the host may switch off | Display wording or its translations |
| **Protocol endpoints** a standard requires, such as a sign-in provider's callback or an emailed link that redirects; they answer a redirect or data, never a page | |
| **Events** it publishes, and **ports** it asks the host to fill | |
| **Data formats** such as feeds, export files and a theme's CSS | |
| **A typed client**, holding data, actions, navigation guards and browser ceremonies (such as a passkey prompt); guards take their destinations from configuration | |
| **Codes and keys:** error codes and `messageKey`s, with their parameters | |

### The optional presentation part

An artefact may ship pages and components for its own bounded responsibility, for one audience at a time (people themselves, tenant administrators or platform operators, never mixing self-service with administration). When it does:

- **It is separable.** It depends only on the core's contract and typed client, never the reverse. The host can switch it off entirely (`<layer>: { presentation: false }`), keep the components without the pages, or move the pages.
- **It is styled only with Theme Manager's vocabulary** (`SemanticPresentationTheme`): its class names, no competing styles, tokens or theme handling of its own. Every host application supplying a user interface MUST compose Theme Manager and provide its effective theme through the public presentation contract. An unstyled GUI is not a supported deployment mode. The host supplies this contract; individual screen packages need not import Theme Manager directly. The headless core remains independent of Theme Manager and all presentation dependencies.
- **Its wording is a message catalogue** keyed by `messageKey`, in the layer's default locale, which the host overrides or translates in its own configuration. The keys are part of the contract.
- **It is proved by the layer's tests,** including accessibility in light and dark mode, against Theme Manager's default theme.
- **It takes other capabilities' data from the host,** such as a person's name, through a component the host can override; it never reaches another capability itself.

### Theme Manager

Theme Manager is headless too. Its themes, tokens, contrast checks and preferences are services; its CSS is a data format, and applying the effective theme to the page is delivering that format, not drawing. It stays the **only authority** for the effective theme and its token vocabulary. Layers' presentation parts and `ui` consume that vocabulary and never define, validate or apply a theme of their own.

## Where presentation lives

| Who | Does what |
|---|---|
| **An artefact's presentation part** | Its own reusable standard screens, as above. The default for screens shared by applications, such as sign-in, account, security, profile and justified technical operations |
| **`nuxt-layers/ui`** | Generic, fully styled components on Theme Manager's tokens, which layers' presentation parts, kits and applications may share. No component knows a capability. Nothing is required to move into it |
| **Composition kits** | One journey across several capabilities, such as managing users; created when a second application needs it. No data or services of their own |
| **Applications** | Compose capabilities and use, override or replace their screens; own everything specific to the product, and every screen no layer offers |

Where a reusable standard GUI is supplied, the owning artefact also supplies its standard interaction logic, typed client and applicable protected HTTP integration. Hosts configure or compose these through public entry points; reusable capability-specific logic must not be copied into consuming applications as an adapter or wrapper. Application-specific journeys, branding, route placement, policy and trusted provider bindings remain host responsibilities. Optional replacement of the standard presentation does not transfer domain authority.

Capability kits (`<capability>-ui`) are no longer required. One is created only if a capability's screens must be maintained separately from the capability, and the case is argued in the layer's contract.

Every screen, wherever it lives:

- takes the tenant, the signed-in person and other capabilities' data from the application, never from a request or a lookup of its own;
- uses only the capability's contract, typed client and HTTP API, never its storage or private code ([ADR-0001](ADR-0001-capability-repositories-and-composition-shells.md));
- follows the [presentation, internationalisation and accessibility baseline](../standards/presentation-standard.md).

## Safety stays with the data

Presentation never holds a guarantee.

- **Risky content is returned in a safe form.** Rich text comes back as structure that cannot be shown unsafely, never as markup.
- **Rules are enforced by the core's functions.** Permissions, step-up, consent, rate limits and visibility hold whichever screen calls them, the layer's own or an application's.
- **Headless surface.** Each contract lists safety requirements for replacement screens. Examples include no framing or caching of administrative screens and correct credential-field `autocomplete`. Host-drawn screens must meet those requirements.

## Adopting it

| Layer | Adopts it |
|---|---|
| New capabilities | A headless core from the start; a presentation part only where the capability's screens are standard. `publisher` stays fully headless: its editing comes from `content-editor` through its editor slot |
| Existing capabilities with screens | Retain conforming artefact-owned presentation. Correct nonconformance through ADR-0008; do not remove a screen merely because it exists |

`ui` must not provide competing tokens or theme handling. Correct any non-compliant implementation in its own repository.

## Guardrails

- An artefact's contract lists its public interfaces, its optional presentation part (entry points, pages, components, message keys and disabling) and the applicable requirements in its *Headless surface* section.
- A test fails if the core imports the presentation part, or if the presentation part uses styles, tokens or classes outside Theme Manager's vocabulary.
- With `presentation: false` the optional presentation registers no page, component, presentation route or style, and its core works unchanged; a test proves it. Explicitly enabled headless APIs are governed separately by their public contract.
- A capability's codes and `messageKey`s are part of its contract: renaming or removing one is a breaking change.
- Screens, wherever they live, never reach a capability's storage or private code (ADR-0001).
