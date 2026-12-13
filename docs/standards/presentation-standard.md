# Presentation, Internationalisation and Accessibility Standard

> **Summary:** Use the designated presentation system's named styling values (semantic tokens), support internationalisation through BCP 47, CLDR and ECMA-402, and meet WCAG 2.2 AA in light and dark modes. Use semantic HTML. User preferences must not reduce accessibility. Apply the screen checklist in §8.

**Status:** Normative

## 1. Purpose

Presentation quality, internationalisation, accessibility and semantic web support are platform-wide concerns. They MUST be designed in from the start rather than added after a feature is complete.

## 2. Presentation system

Every host application supplying a user interface MUST compose the designated theme authority and supply its effective theme through its public contract (ADR-0009). Do not enable or accept an unstyled presentation mode when that prerequisite is absent. Headless services remain independent of optional presentation prerequisites.

Reusable presentation capabilities MUST use a shared design system built from semantic design tokens. Applications MUST NOT rely on scattered hard-coded presentation values.

Where applicable, the presentation system MUST support semantic colour roles, typography and font preferences, and tokens for spacing, size, density and radius. Support responsive layouts, light/dark/high-contrast modes, OS preferences and user-selectable presentation preferences. Persist applicable choices through an appropriate settings contract.

User customisation MUST NOT break mandatory accessibility requirements. Theme and preference implementations MUST constrain, validate, adjust or reject combinations when needed to preserve contrast, readability, visible focus, reflow and usable interaction.

## 2.1 Adaptive presentation and user experience

The following requirements apply under ADR-0009.

| ID | Normative requirement |
|---|---|
| UX-01 | Responsive design MUST be fundamental to presentation development. |
| UX-02 | Interfaces MUST make effective use of the available workspace. |
| UX-03 | Reusable interfaces MUST adapt to their available container space, independently of the host application's layout. |
| UX-04 | Desktop, tablet and mobile presentations MUST provide equivalent authorised functionality. |
| UX-05 | Interfaces MUST establish a clear visual hierarchy and appropriate information density. |
| UX-06 | Navigation, editing and complex interactions MUST adapt appropriately to available space and input methods. |
| UX-07 | Reusable presentation patterns SHOULD be implemented centrally by the designated reusable presentation owner under ADR-0009. |
| UX-08 | Touch targets SHOULD be at least 44 × 44 CSS pixels, while meeting mandatory accessibility requirements. |
| UX-09 | Interfaces MUST prevent unintended horizontal overflow, clipping and inaccessible controls. |
| UX-10 | Acceptance MUST include representative desktop, tablet and mobile layouts, light and dark modes, and appropriate manual usability verification. |
| UX-11 | Responsive presentation MUST NOT weaken security, privacy, governance or capability boundaries. |
| UX-12 | Presentation acceptance MUST consider usability and visual quality alongside functional correctness and accessibility. |

Prefer intrinsic sizing and container-aware layout; viewport rules alone cannot account for host navigation or embedded workspaces. Retain readable line lengths, semantic hierarchy, wrapping of long values, accessible names, predictable focus and localised content. Dense specialist tables may scroll within a labelled region when two-dimensional relationships require it; the page itself must reflow. Do not hide required information or actions at narrow widths. Inline expansion, contextual panels or dedicated views may be used as appropriate to the task; preserve a single authoritative workflow and explicit outcomes. Use the designated theme authority's public semantic tokens, not a parallel palette or theme. Do not impose an identical visual template on distinct capabilities.

The drawing repository and composed consumer MUST exercise representative widths (320, 390, 768, 1024, 1440 and 1920 CSS pixels), tablet orientations, touch and keyboard, both colour modes and narrow host containers.

Verify reflow, target sizes, authorisation parity, focus, errors, cancellation and pending/uncertain outcomes. Record manual usability and visual review separately from automated checks. Apply the [reference presentation evidence](#reference-presentation-evidence). Do not reopen completed artefacts solely to impose an identical layout.

### 2.2 Shared visual language

Apply UX-05–12 through the approved shared presentation patterns identified by the [reference presentation evidence](#reference-presentation-evidence). Visually distinguish passive classifications from actions, navigation, alerts and confirmed empty states. Use meaning-based public semantic tokens, explicit localised wording, and visible current-page and interaction states. Reuse shared UI primitives and verify composed contrast, responsive reflow and accessibility. No badge colour conveys authority or proves a business outcome. Owners retain domain meaning, routes and decisions; the designated theme owner retains colour authority. Apply the guidance in new and revised interfaces.

Use a rounded workspace, consistent headings and spacing, icon-led section navigation with neutral selected fill and bottom indicator. Group toolbars, metrics, records and results appropriately. Use shared UI primitives where they fit. Destinations or document sections use links with current-location state; in-place selections use buttons with suitable selected/pressed state. Passive badges are not controls.

Place host-owned protected actions in the proper workspace without transferring authority to the presenter. Adapt to container width and task. Reference presentation evidence is not a fixed template, runtime dependency or permission to reopen unrelated screens. Compare light/dark and responsive composition. Record owner visual approval and automated functional/accessibility evidence.

### Reference presentation evidence

For adaptive presentation, use the accepted Configuration interface as the reference. For operational workspaces, use the accepted Logging interface as the primary reference, supported by Configuration, Clock and Message Queue. Apply the general Presentation Standard and the [shared UI presentation patterns](../presentation/ui/presentation-record.md#shared-visual-language-owner-approved-6-december-2026). Inspect actual accepted presentation rather than isolated shared controls. These references are visual acceptance guidance, not runtime dependencies, fixed templates or grounds to reopen unrelated screens solely for conformity.

## 3. Internationalisation

Internationalisation is a platform-wide requirement, built on these standards:

- **BCP 47** language tags identify every locale (for example `en-GB`) in configuration, routes, `lang` attributes and message catalogues;
- **Unicode CLDR** locale data, through **ECMA-402** (the JavaScript `Intl` API), formats dates, times, numbers, currencies, plurals, lists and sorting; nothing is formatted by hand;
- the **W3C Internationalization** guidance applies to markup: language and direction declared, and right-to-left scripts not prevented.

Applications and reusable capabilities MUST keep user-facing text out of domain logic and make that text localisable. They MUST declare the document language correctly and support locale-aware formatting. Capabilities publish codes and `messageKey`s, never wording ([ADR-0009](../decisions/ADR-0009-headless-capability-layers.md)). Each presentation part and reusable presentation or composition owner MUST own the message catalogue for what it draws; the application MAY override any message and MUST NOT be forced to maintain one large translation catalogue.

Locale-aware routing and translated metadata SHOULD be supported where public content requires them. An application MAY initially enable only one locale, but its architecture MUST NOT unnecessarily prevent additional locales.

### 3.1 Resource composition

Under ADR-0011, sources MUST supply applicable namespaced interface messages in `i18n/` and native help in `help/`. Discover and validate selected contributions through the public composition interfaces at build or authorised resource activation, applying [Information architecture](../architecture/information.md#resource-contributions-and-activation). Reject namespace collisions and invalid parameters. Detect missing keys, invalid overrides and unsupported locales. Apply host overrides after source defaults. Use deterministic approved fallback and preserve plural and parameter semantics.

Consumers MUST NOT copy or register individual messages. Assemble approved message catalogues through the public resource contribution convention and designated i18n integration. Native help and routine message resolution remain independent; do not introduce an unnecessary service dependency. Apply ADR-0011 and the [Information architecture](../architecture/information.md) for resource ownership and activation.

Help content MUST use stable source-scoped identifiers, approved locale variants and release-compatible instructions. Apply the designated help and discovery contracts under ADR-0011 and ADR-0022; sources own content accuracy. Apply WCAG 2.2 criterion 3.3.5 to user help in addition to the AA baseline. Essential labels, instructions and error correction MUST remain available without the optional help surface. Restricted resources MUST NOT enter public client bundles.

## 4. Accessibility

WCAG 2.2 Level AA is the minimum accessibility engineering target for web presentation produced by the ecosystem.

Accessibility is a component and capability acceptance criterion. Implementations MUST account for semantic HTML, keyboard operation, visible and predictable focus, accessible names and labels, contrast, text resizing and reflow, target size, reduced motion, status and error messages, language metadata and assistive technology.

ARIA MUST supplement native semantics where necessary and MUST NOT replace suitable native HTML semantics without justification.

Automated accessibility testing SHOULD form part of CI, but MUST NOT be treated as sufficient evidence of conformance without appropriate manual verification.

## 5. Semantic web and structured data

Public-facing capabilities MUST prefer semantic HTML and meaningful document structure.

When structured data is useful for public content, applications SHOULD use appropriate Schema.org vocabulary in a machine-readable form such as JSON-LD. Structured data MUST truthfully describe the resource and MUST NOT invent information purely for search presentation.

Metadata, canonical URLs, locale alternates and structured data SHOULD be generated from authoritative domain data rather than duplicated manually where practical.

## 6. Layer responsibilities

The designated shared presentation owner supplies reusable primitives and their accessibility behaviour. Each artefact's optional presentation part owns its own reusable screens where justified; hosts own adoption, navigation and authorised composition. Apply [ADR-0009](../decisions/ADR-0009-headless-capability-layers.md) for the named ownership allocations and exclusive theme authority.

Internationalisation, semantic metadata and user-preference persistence MAY be separately bounded capabilities or integrations where their responsibilities justify separation. Their public contracts MUST remain independent of any single replaceable implementation library.

Domain capabilities SHOULD supply semantic content and metadata inputs without owning global presentation infrastructure.

## 7. Verification

Reusable UI components SHOULD have automated checks for accessibility-relevant behaviour where feasible. Consuming applications MUST verify accessibility at the composed-page and workflow level because component-level compliance alone cannot establish application-level WCAG conformance.

Internationalisation tests SHOULD include missing-message behaviour and locale-sensitive formatting. Structured data SHOULD be schema-validated where practical.

## 8. Screen checklist

Every screen over an artefact, whether an artefact's presentation part, `ui`, a kit or an application draws it, MUST meet this list, and the drawing repository's tests MUST prove it.

| Check | Proved by |
|---|---|
| Each item in the capability's *Headless surface* section | The drawing repository's tests, against that contract version |
| No serious or critical axe finding, in light and dark mode | Browser tests per page |
| UX-01–12: adaptive layout, equivalent authorised workflows, usable controls and visual quality | Responsive composed-page tests and recorded manual review (§2.1) |
| Keyboard operation, visible focus and one `<main>` per screen | Browser tests per workflow |
| Administration and credential screens are never framed, cached or sent as a Referer | A test of the response headers |
| Rich text drawn only from safe trees, never as HTML | `ui`'s renderer tests; a search for raw HTML insertion |
| Every message has a key; a missing one fails visibly in development | Internationalisation tests |
| No name or contact detail in a document title or URL | Browser tests |
