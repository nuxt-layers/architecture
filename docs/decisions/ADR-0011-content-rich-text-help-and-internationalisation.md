# ADR-0011 — Content, Rich Text, Help and Internationalisation

**Status:** Accepted  

> **Summary:** Store plain text as ordinary strings. Use one shared format for rich text and validate it in the artefact that stores it. The editor offers only the formatting allowed for the field. Each artefact supplies its own interface messages and help.

## The decision

### 1. Plain text stays plain

A label, name, title or setting is a **plain string** with a maximum length, validated by the owning layer's schema and edited with standard form controls (`<input>`, `<textarea>`). It never uses `rich-text` or `content-editor`.

### 2. One format for formatted text, in a small library

The platform has one rich-text format: a safe subset of Markdown. It lives in **`nuxt-layers/rich-text`**, a stateless library, not a layer: no pages, routes, storage or ports. It holds:

- the format's rules: which constructs and links are allowed;
- the parser, which turns text into a **safe tree** that can never carry markup;
- the checks a layer runs before saving;
- the profiles below.

### 3. Profiles, from a caption to a document

Every formatted field declares a **profile** and a maximum length.

| Profile | Allows | Typical use |
|---|---|---|
| **Inline** | Bold, italic, links | A tagline, a caption, a short notice |
| **Block** | Paragraphs, lists, headings, quotes | A bio, a description, a summary |
| **Document** | Everything, including tables, images and links between documents | An article or a page |

### 4. The layer that stores it enforces it

The capability that owns a field checks every save against its profile, using `rich-text`. Anything beyond the profile is refused, whichever screen sent it. Readers receive only the safe tree.

`ui` draws safe trees, in the browser and on the server. Output that is not a page, such as an email or a full-content feed, is drawn from the same tree by a `ui` function when its first consumer needs it; no capability writes HTML.

### 5. The editor where formatting needs it

**`nuxt-layers/content-editor`** is the platform's editing component for formatted fields, built on `ui` and `rich-text`. It reads a field's profile and offers only those tools. The field editor edits text and hands it back, knowing nothing about the capability that stores it; content-editor's own screens for Publisher's documents work through the functions the host passes, never by importing Publisher.

A screen uses it only where a field's formatting needs more than a standard control can give. A plain `<textarea>` remains a valid choice for any formatted field: safety comes from the storing layer's checks, never from the editor.

### 6. No hard-coded copy

Text a person reads is data, never code.

| Copy | Lives in |
|---|---|
| Independently managed publications | Publisher |
| Native user help and its translations | The artefact that owns the feature or application |
| A person's own words | Profile |
| A site's or organisation's text | Configuration |
| Interface labels and messages | The message catalogue of whichever presentation part draws them (a layer's own, `ui` or a kit), keyed by the codes and `messageKey`s capabilities publish; the application overrides any of them ([ADR-0009](ADR-0009-headless-capability-layers.md)) |

### 7. Capabilities may depend on stateless libraries

A capability may depend on a `nuxt-layers` library that holds no state, no ports and no screens, such as `rich-text`, as it depends on `zod`. Capabilities MAY require another capability's published contract through a one-way dependency (ADR-0001 and ADR-0016), but MUST NOT import its private implementation or depend on its private storage or schema. Published data interfaces are governed by ADR-0022. Using a stateless library is a package dependency, not ownership of another capability's rules.

### 8. Help content belongs to its source

Each artefact owns the accuracy, meaning, context identifiers, translations and release compatibility of its native user help. The host owns help about its own application. Help owns reusable resource discovery, validation, contextual resolution, browsing and presentation, not the source's subject matter. Search owns reusable free-text discovery under [ADR-0022](ADR-0022-cohesive-domain-architecture-and-shared-information.md); Help requires the Search query provider for that operating mode. A native resource contribution does not by itself require Help. Declare any actual Help dependency for the selected feature under ADR-0012.

Publisher remains the owner of independently managed publications, including optional supplementary help that needs an editorial lifecycle. Native help does not require Publisher. Help must respect Publisher's publication, revision and access decisions when that provider is enabled.

### 9. Resource directories and composition

Use separate repository directories where applicable:

| Directory | Purpose |
|---|---|
| `/docs/` | Developer and maintainer documentation; never automatically included in live help |
| `/help/` | Artefact-owned user help, metadata and language variants |
| `/i18n/` | Artefact-owned interface message catalogues and translations |

Distribute resources with their artefact release. The consuming build discovers explicitly composed artefacts through public contribution interfaces. Validate and aggregate resources into owner-managed runtime representations, including persistent compiled resources when justified, under [Information architecture](../architecture/information.md#resource-contributions-and-activation). Do not copy source directories, scan unrelated packages or require manual topic/message registration. Hosts may contribute their own resources under the same rules. Reject ambiguous identities and unauthorised namespace collisions. Compatible upgrades need no consumer source changes.

### 10. Language and identity

Each source owns stable, namespaced help identifiers and message keys. Topics retain identity across translations. Use BCP 47 language tags and the Presentation Standard's formatting rules. Hosts supply the effective locale and approved fallback; Help and message resolution use them without competing preferences.

Use deterministic fallback to compatible approved resources; identify the actual help language. Validate parameters and translation coverage. Detect missing keys and reject invalid overrides. The host may explicitly override interface wording under section 6. Other artefacts must not silently replace source resources.

### 11. Safe, independent delivery

Only eligible resources may enter the composed application. Developer documentation, secrets and restricted content must not leak into client bundles, generated indexes or public downloads. Protected help requires current server-side authorisation; hiding a link is not access control. Apply sections 1–5 to formatted help: validate source content at build or intake and render safe trees through UI, never arbitrary HTML or executable document components.

Help and internationalisation are independent: neither requires the other. Both use public contracts and the existing composition rules. Native help retains source-owned release resources as its authority; a Help-owned derived runtime datastore is permitted when justified. Search owns the derived discovery index. Framework-specific tools such as Nuxt Content and Nuxt i18n are implementation candidates, not mandated dependencies; verify their compatibility with these requirements before adoption.

## Adopting it

`rich-text` owns the shared format and profiles; Publisher uses it for formatted fields, and Content Editor uses it with `ui`. Profile, Configuration and other artefacts use the same library for formatted fields; plain text remains plain. Apply resource conventions and reviewed compatibility changes under ADR-0008, the Presentation and Nuxt Layer Standards and the Help conceptual design.

## Guardrails

- `rich-text` never renders HTML; it returns safe trees only.
- A plain field never accepts formatting; turning it into a formatted field is a contract change for its layer.
- A change that loosens a profile, or widens what the format allows, needs a new ADR.
- A stateless library holds no storage, ports, screens or configuration of its own.
