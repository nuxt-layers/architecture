# ADR-0009 — Headless Capability Layers

**Status:** Accepted  
**Date:** 2026-10-21  
**Amended and accepted:** 2026-10-22: no screen exceptions for sign-in or step-up; client helpers and protocol endpoints named; wording keys, theme authority and person names placed; screens removed only once replaced  
**Amended:** 2026-10-22: `ui` offers styled, customisable components; kits are named `<capability>-ui`; composition kits and the host's part defined  
**Amended:** 2026-10-25: a layer's core stays headless, but the layer may ship an optional presentation part for its own screens; kits become optional; existing layers retain their screens  
**Amended:** 2026-11-13: capability responsibility is separate from implementation and deployment  
**Amended (owner-approved design):** 2026-12-06: optional artefact-owned presentation is independent of core classification; standard Nuxt directory conventions and one package by default
**Amended (owner-approved direction):** 2026-12-07: clarify source placement and reusable integration ownership; preserve headless independence
**Amended (owner-approved):** 2026-12-09: require Theme Manager for host application presentation; remove unstyled presentation mode  
**Amended (owner-approved direction):** 2026-12-10: align resource directory references with ADR-0011
**Amended (owner-approved direction):** 2026-12-10: apply the source directory convention to all software artefacts, including standalone libraries

> **In short:** a capability layer's core does the work and never depends on screens. A layer may also ship its own screens as an optional, separable part, drawn only with Theme Manager's vocabulary, which a host uses, overrides or switches off. Whoever composes it decides.

## Why

Several of our layers have grown their own screens, styles and wording. A host that composes them inherits several opinions about how things should look, and every layer repeats the same presentation work.

A layer's real value is what it knows and guarantees, such as a document's lifecycle or a person's consent. How that is shown is a separate concern, and whoever composes the layer must be able to decide it.

The 2026-10-22 decision went further and removed every screen from every layer, moving them into separate kit repositories. Composing the IAM suite into Westray-Papa-Westray showed what that costs: each application redraws and retests the same sign-in, account, security and profile screens, or waits for four kits and `ui` to be built and released, while the layers' own screens already work, follow the theme and can be switched off. The amendment keeps what made the decision sound (a core that never depends on screens, safety on the server, a host that can always draw its own) and drops the cost of moving every screen out.

## The decision

Every software artefact retains a **headless core** appropriate to its responsibility wherever it provides functional behaviour. A capability, adapter or library with a justified reusable presentation requirement may provide an **optional, separable presentation part**, irrespective of the core's classification or framework. This does not create new functional ownership or require a GUI for an otherwise headless artefact. A framework-independent core exposes its public contract without requiring Nuxt, Nitro, Vue or presentation dependencies; a Nuxt contribution may coexist in its repository without changing the core's classification. No existing screens are moved solely for conformity.

### Repository and consumption convention (6 December 2026)

All software artefacts MUST use the standard `app/`, `server/` and `shared/` source directory convention where applicable, including standalone TypeScript libraries. Use `app/` for client-specific functions, services, components and presentation; `server/` for server-only TypeScript libraries, services, adapters and endpoints; and `shared/` for environment-independent, browser-safe services, utilities, contracts, schemas and types. Do not use a parallel or alternative `src/` source tree. Use only necessary directories. Generated distributable output may occupy a separate directory. This convention does not require Nuxt dependencies, configuration or an artificial host. Server-only SDKs, secrets and privileged operations MUST NOT enter `shared/` or client bundles. Framework-independent functional code MUST NOT import Nuxt-specific runtime APIs. A purely headless artefact requires no artificial Nuxt files or empty directories.

Use the applicable root `docs/`, `help/` and `i18n/` resource directories under [ADR-0011 §9](ADR-0011-content-rich-text-help-and-internationalisation.md#9-resource-directories-and-composition) and the Capability Standard §3. These are separate from Nuxt source directories and do not require a presentation runtime for headless consumption.

Place framework-independent server implementation in `server/` (for example `server/services/` and `server/adapters/`) and browser-safe independent code in `shared/`. Keep Nuxt-specific handlers, plugins, auto-imports and runtime aliases outside the independently compiled core's dependency graph. Use explicit imports and package exports for headless consumption; compile only the intended standalone entry points and their dependencies. Directory placement alone does not establish framework independence; ensure Nuxt discovery does not accidentally register or expose core implementation. Do not create duplicate implementations. Reconcile legacy source layouts through normal reviewed development changes, preserving public exports and runtime compatibility.

Prefer one owning repository and one package with distinct public entry points: a framework-independent compiled headless export where applicable and an explicit optional Nuxt entry point (for example `./nuxt`). Framework and UI dependencies needed only by the optional contribution MUST remain optional for headless consumers. A separate package or repository requires a documented justification, not a difference in core classification. Preserve supported headless entry points and runtime compatibility. Independent Node.js acceptance MUST prove the headless entry points work without installing or loading Nuxt, Nitro or Vue; separate minimal Nuxt consumer acceptance MUST prove optional composition, security, accessibility and the documented disabled/absence mode. Follow the applicable responsibility standard and ADR-0012 composition limits; do not invent a universal service or manifest requirement.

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
- **What a screen must still do is written down.** Each layer's contract has a *Headless surface* section listing it, such as no framing or caching of administration screens, or the right `autocomplete` on credential fields, so an application that draws its own screens can meet it.

## Adopting it

| Layer | Adopts it |
|---|---|
| New capabilities | A headless core from the start; a presentation part only where the capability's screens are standard. `publisher` stays fully headless: its editing comes from `content-editor` through its editor slot |
| Existing capabilities with screens | Keep them as their presentation part. Fix nonconforming screens through the normal pull-request and consumer acceptance workflow (ADR-0008); no screen is removed merely because it is a screen |

The earlier migration-plan approach is superseded by this amendment. Any work to remove `ui`'s competing tokens or theme handling belongs in `ui`'s own repository and development plan.

## What follows

| Gains | Costs |
|---|---|
| A composed application looks and reads as one product, through the shared theme vocabulary | A layer with a presentation part must maintain and test its screens alongside its services |
| Standard screens are built and tested once, in the layer, for every application | A layer's screens follow its own layout; an application wanting another draws its own |
| Applications compose services without competing routes or styles: every presentation part can be moved or switched off | Wording lives in each layer's catalogue, not in one place per application, unless the application overrides it |
| Any front end can still use a capability: console, website, app or another service | Two places can draw a capability's screens; the contract's *Headless surface* keeps them equally safe |

## Guardrails

- An artefact's contract lists its public surface, its optional presentation part (entry points, pages, components, message keys and disabling) and its applicable *Headless surface* duties.
- A test fails if the core imports the presentation part, or if the presentation part uses styles, tokens or classes outside Theme Manager's vocabulary.
- With `presentation: false` the optional presentation registers no page, component, presentation route or style, and its core works unchanged; a test proves it. Explicitly enabled headless APIs are governed separately by their public contract.
- A capability's codes and `messageKey`s are part of its contract: renaming or removing one is a breaking change.
- Screens, wherever they live, never reach a capability's storage or private code (ADR-0001).
