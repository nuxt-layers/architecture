# Help — Presentation

**Summary:** Defines the uniform GUI, embedding, routes, screens and interaction. The core remains usable without the GUI.

Help has one look and feel across the app. A guide from Audit looks like a guide from Logging. The source supplies the words, facts and links. Help owns how people find, read and use them.

## Uniform visual design

Use the [Presentation Standard](../../standards/presentation-standard.md). Build the screens with UI Library controls and Theme Manager tokens. Use the same type, spacing, icons and states throughout Help. Do not make a second theme or a new set of controls. There is no unthemed mode.

Help owns the reading layout, the menus and all Help controls. A source must not ship its own Help templates, style sheets or rendering components. The host sets the brand, routes and place in the app shell. It does not build the Help screens.

Make the title, main task and next action clear at a glance. Keep reading widths and line spacing comfortable. Use space well, but do not crowd the page. Show the same meaning in light, dark and high-contrast modes. Do not rely on colour or icons alone.

## Global and contextual Help access

Place one global Help button at the top right of the top navigation bar. Use the same position and appearance in public and signed-in areas. The host supplies the toolbar slot through the one composition operation. Help owns the button and its action. Keep it easy to reach at all supported widths.

Keep optional local Help controls beside fields, actions, sections and errors. These give direct access to the topic for that context. Sources declare context keys and use shared UI slots; Help supplies the controls. Give each control a clear accessible name. Do not rely on hover alone. A key shortcut may invoke the global action.

The global button opens the best permitted guide for the current context. A local control opens the guide for its own key. Both use the same Help Engine, access checks, panel and article renderer. If no global topic fits, open the permitted Help Centre. Omit local controls for topics that cannot be shown, without revealing why. Browse and the full-page view are available from within Help; show the search feature when selected and indicate unavailable Search readiness without preventing direct lookup. Approved article links and error correction references may also open a topic.

The global button stays in the same place as a user signs in or out. The set of allowed topics and local controls changes with the app area and current rights. With Help off, remove all Help controls and routes. Keep vital labels, task notes and error fixes in the source screen.

## Standard views and layouts

Use the following views in every host. The layout fits the space it has, not just the browser width. These are layout rules, not fixed pixel sizes.

| View | Layout and task |
|---|---|
| Help Centre | A clear page title and search box when full-text discovery is selected. A subject menu, getting started links and topic groups lead to the guides. Show only permitted content. |
| Search results | Show the query, scope and filters, then the ranked list. Each hit has a title, short extract, source and language when relevant. Provide page controls and a way to clear filters. |
| Article | Show the title, short summary, source, release and language. Place the body below these. Offer contents and section links, a back action and related guides. |
| Context panel | Open help beside the current task. Show a Help heading, close action, search box when full-text discovery is selected, topic path and article. Offer back and forward and a link to the full page. |
| Inline help | A short note or optional local disclosure beside a field or action. Use the shared Help renderer and link to the full guide. |
| Error help | An optional local Help control or approved link beside the safe error and immediate fix. Open the guide in the shared Help view. Do not read raw errors. |
| Guided help | Show the current step, progress, task note, target when present, back, next and exit. Offer the full text guide. |
| Coverage | A read-only workspace with source, release, language, gaps, broken links and provider state. Show summary counts and a filterable list. Link to the source or the permitted Publisher editor. |

The Help Centre builds its own menu and subject groups from the checked topic list. Use the source's approved labels and order. Do not ask the host to write a menu for each artefact. A topic path (breadcrumb) shows where the reader is and lets them go back to a group. Hide groups that have no permitted topics.

On wide views, place the subject menu beside the main reading area. Where useful, place the article contents beside the body. On small views, let the menu and contents fold away behind labelled controls. Do not hide any permitted task or link. The context panel may dock and resize on wide views. On small views it may become a dialog or a full page. Keep the source task in place.

Use a short disclosure for a simple note, a non-modal popover for brief help, a panel for more detail and a full page for long guides. Choose by content and space. The user can open the full article or close the view. Use Logging as the visual guide for the coverage workspace, but do not import its screens.

## One way to render content

Use the same article renderer in the Centre, the panel and any other Help view. It reads the safe tree from Rich Text. UI draws the allowed parts. Help sets the page layout and adds its own controls. Never draw source Markdown as raw HTML. Do not run document code or allow source styles to change the layout.

| Content | Rule |
|---|---|
| Headings and text | Use a clear heading order and semantic text. Keep lines easy to read. |
| Lists and steps | Use real lists and show step order. Keep nested lists clear. |
| Tables | Use headers and labels. Reflow when possible; allow a labelled scroll area for wide data tables. |
| Code examples | Use safe, escaped text and preserve spacing. Never run examples. |
| Notes and tips | Use clear localised labels and shared styles. |
| Warnings and cautions | State the risk before the step. Use a clear label as well as any icon or colour. |
| Images and diagrams | Fit the available width. Show approved alt text and captions. |
| Audio and video | Use only allowed media or safe links. Give captions, transcripts and text versions where needed. Never autoplay. |
| Links and references | Use clear link text. Resolve topic IDs and section anchors. Mark links to outside sites and apply safe link rules. |
| Search extracts | Use safe text and mark matched words without changing their meaning. |
| Source and language | Show the owner and valid release. State the actual language, any fallback and any supplementary source. |

Use only parts allowed by the Rich Text profile. If the profile lacks a construct, use an allowed form or a safe link. A new rich-text construct needs approval under ADR-0011. Do not add a second parser or renderer to bypass the profile.

Give each section a stable anchor. Build the article contents from its permitted headings. Show related guides from approved links, not guessed links. Keep the same topic ID and anchors across views. A link to a protected topic is not proof of access; check access again when the user opens it.

Print the permitted article body with its title, source, release, actual language and useful links. Leave app menus and panel controls out of the print view. Use readable page breaks and contrast. Never reveal text that is hidden from the reader.

## Navigation and interaction

Keep the topic, scroll target, search query and filters when the view changes. Keep back and forward history for the current Help session. When a reader goes back from a result, restore the search or browse state. Allow copying a stable permitted link with no private query data. Follow the [active context and pinned article rules](functional-design.md#active-context).

Keep unsaved work in the app. Return focus to the control that opened Help when it closes, or to a safe nearby control if that one has gone. Non-modal views must not trap focus. Modal views use the shared accessible dialog rules. Keep the reading order clear. Provide keyboard and touch access to every action. Use accessible names and status announcements.

Search supports keyboard choice, cancellation and safe highlights. Return focus to the search box when the user clears it. Show loading, confirmed empty, partial, failed and unavailable states as distinct states. Show a way to retry or browse when allowed. Do not show hidden facts as part of an error or an empty state.

Support right-to-left text, long words, zoom, text size changes and reduced motion. Mark the true language and direction of each article. Do not persist panel or reading history by default. Clear protected views and state on sign-out, loss of rights or navigation. Help checks every protected read. The host keeps control of workspace access.

Guided help uses the steps and source-state rules in [functional design](functional-design.md#guided-help). Coverage uses its [quality and feedback rules](functional-design.md#quality-and-feedback). The GUI supplies no authoring or persistent mapping editor.

## Screen definitions

Full-page route placement remains configurable by the host. Defaults: Centre `/help`, search `/help/search`, article `/help/topics/:id`, guided full page `/help/guides/:id`, coverage `/admin/help/coverage`. Panels, inline and error help use shared slots, not independent routes. Local surfaces are embedded through shared Help components. The stable contexts and message namespaces identify Help's own resources, not new service operations. Common layout, interaction and [security requirements](security.md) apply to every surface. Default paths below are host-overridable. Embedded views use Help's public components.

### Help Centre

| Aspect | Requirement |
|---|---|
| Purpose | Browse available guidance |
| Presentation | Full page with generated permitted subject menu and search |
| Interaction and behaviour | Browse categories, open topics, search |
| Public operations | listCategories, listTopics, getTopic, searchHelp, getAccess |
| Permissions | Topic access; public or current permitted area |
| Help resources | [`help.centre`](help.md#native-contexts) |
| Internationalisation resources | [`help.centre.*`](internationalisation.md#message-families) |

### Search results

| Aspect | Requirement |
|---|---|
| Purpose | Find permitted guides |
| Presentation | Ranked results, scope, filters, completeness and paging |
| Interaction and behaviour | Search, clear filters, cancel, open result and restore query |
| Public operations | searchHelp, getTopic |
| Permissions | Topic access for every hit and suggestion |
| Help resources | [`help.search`](help.md#native-contexts) |
| Internationalisation resources | [`help.search.*`](internationalisation.md#message-families) |

### Article

| Aspect | Requirement |
|---|---|
| Purpose | Read a compatible guide |
| Presentation | Safe article, provenance, language, contents and related links |
| Interaction and behaviour | Navigate headings and links, copy permitted link, print |
| Public operations | getTopic, getAsset |
| Permissions | Topic and asset access |
| Help resources | [`help.article`](help.md#native-contexts) |
| Internationalisation resources | [`help.article.*`](internationalisation.md#message-families) |

### Context panel

| Aspect | Requirement |
|---|---|
| Purpose | Get guidance without leaving a task |
| Presentation | Embedded panel, topic path, article, search and close controls |
| Interaction and behaviour | Follow active context or pin article; resize, navigate and close |
| Public operations | resolveContext, getTopic, getAsset, searchHelp |
| Permissions | Topic and asset access |
| Help resources | [`help.context`](help.md#native-contexts) |
| Internationalisation resources | [`help.context.*`](internationalisation.md#message-families) |

### Inline help

| Aspect | Requirement |
|---|---|
| Purpose | Understand a field or action |
| Presentation | Shared embedded short note or disclosure |
| Interaction and behaviour | Open declared context or full guide |
| Public operations | resolveContext, getTopic |
| Permissions | Topic access |
| Help resources | [`help.inline`](help.md#native-contexts) |
| Internationalisation resources | [`help.inline.*`](internationalisation.md#message-families) |

### Error help

| Aspect | Requirement |
|---|---|
| Purpose | Find approved correction guidance |
| Presentation | Local control beside safe error and immediate fix |
| Interaction and behaviour | Open approved context or link without reading raw errors |
| Public operations | resolveContext, getTopic |
| Permissions | Topic access |
| Help resources | [`help.error`](help.md#native-contexts) |
| Internationalisation resources | [`help.error.*`](internationalisation.md#message-families) |

### Guided help

| Aspect | Requirement |
|---|---|
| Purpose | Follow user-controlled steps |
| Presentation | Step, progress, approved target, text alternative and exit |
| Interaction and behaviour | Start, pause, resume, back, next and exit; no business actions |
| Public operations | getGuide, getTopic, getAsset |
| Permissions | Topic, step and asset access |
| Help resources | [`help.guide`](help.md#native-contexts) |
| Internationalisation resources | [`help.guide.*`](internationalisation.md#message-families) |

### Coverage

| Aspect | Requirement |
|---|---|
| Purpose | Inspect authorised resource quality |
| Presentation | Read-only workspace with scoped counts, gaps and provider state |
| Interaction and behaviour | Filter, page, inspect and open permitted source/editor links |
| Public operations | getCoverage, getStatus |
| Permissions | help.coverage.read; help.status.read for status; source scope and mandatory Audit evidence |
| Help resources | [`help.coverage`](help.md#native-contexts) |
| Internationalisation resources | [`help.coverage.*`](internationalisation.md#message-families) |
