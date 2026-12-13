# Help — Functional design

**Summary:** Defines how Help builds and uses its corpus, resolves context, supports discovery and handles change.

## Functions and source rules

The [data model](data-model.md) defines the files, keys and required fields. The [security rules](security.md) govern all reads and validation. Use the following rules for every selected mode.

### Topic types and coverage

Each topic needs all the facts in the [data model](data-model.md#topic-variant). It also needs the fields for its type.

| Type | Required content |
|---|---|
| Concept | Meaning, purpose and when it applies |
| Task | Goal, prerequisites, steps, expected result and recovery |
| Reference | Defined terms or values, their meaning and limits |
| Troubleshooting | Symptoms, known causes, safe checks, approved corrections and when to seek support |
| Tutorial | Learning goal, prerequisites, worked steps and a way to check learning |
| Glossary | Term, definition and any approved alternative terms |

Keep topics short enough to stand alone. Put warnings before the risky step. Use plain words for terms. Help must not replace labels, vital instructions or error messages.

Each source must supply:

- An overview and a guide to getting started.
- A guide for each supported user task.
- Help for fields and actions that are not clear on their own.
- Help for errors that need more than the usual fix message.
- A list of contexts that need help, including tasks that need special rights.

A source may mark a context as not needed and say why. Each required context must have an approved topic in the default language. The source must check its steps against the release before it ships. Help checks for gaps; it cannot prove the advice is true.

### Links, groups and media

Groups form an ordered tree of stable keys. Each label can be translated. A topic can be in several groups but has one main ID. Link to a shared guide by its ID rather than copying it. A required link must work in the selected release. Omit optional links to absent sources. Check for loops in groups and backup links. Flag topics with no links unless they are meant for direct links or context help only.

The source owns its images, charts and media rights. Ship approved local files with the release or use an approved provider link. Check file type, size, path, links, access and language. Give images alt text or mark them as purely decorative. Supply captions, transcripts and text versions where needed. No media may play on its own or run code. Use only media that the safe content contract allows. Offer other media as safe links with access checks, not as embeds.

A translation keeps its topic ID and the source revision it was checked against. A new source revision makes it stale unless the owner checks and approves it again. Apply the same rule to text in media.

## Build, activation and correction

### Checks and safe output

Check the file schema and source history (provenance). Check unique keys, source prefixes, versions, language tags and required fields. Check file paths, links, anchors, access rules and backup link loops. Reject unclear mappings, unsafe text, stale required translations and bad required links. Report missing optional translations and links to absent optional sources. A missing required file fails the build. It is not an error if a source offers no help at all.

Use the Rich Text document profile. Check Markdown before use. Give readers safe trees. Reject raw HTML, code that can run and unsafe links. Use only approved assets. Do not fetch undeclared remote files. Check host and Publisher content in the same way.

Build a list of topics and links, with search data. Keep the source, release and revision on each entry. Place the result in the app build, not in a source folder. Never copy or change source folders. The new build replaces the old corpus as a whole. Do not activate a part-built or mixed-release corpus after a failed check. A rollback restores the matching app and corpus. No database is needed.
### Content changes and host extensions

Ship native fixes in an approved source release. Use a patch release when needed. Rebuild the matching app and corpus and switch to them as a whole. Do not edit installed files or patch articles inside Help. Do not add a new native publishing process.

The host may block a source, topic or language for urgent safety or legal reasons. Use trusted server policy until a fix ships. This blocks reading and search; it does not change the text or approve another topic. Keep this policy outside the release's corpus. A rollback, backup link or stale index must not bring blocked or withdrawn help back. Clear private caches and check the provider and access again. Help cannot recall public copies already sent out or promise to erase copies beyond the host's control.

Under ADR-0016 the host may add topics, groups, labels and links for its own contexts. It may link to, filter or block native help. It must not change a source's instructions, keys, access or release claims without authority.

A source may define an extension point. It states which extra links or view changes are allowed. Check scope, order and access during composition. A host-specific guide has its own key and visible owner. A link to it from a source context needs that source's approval. Reject conflicting main links. The right to override interface messages under ADR-0011 does not include the right to rewrite a source's help.

## Context, lookup and discovery

### Active context

Sources can give keys to an app, artefact, workspace, screen, section, field, action, error or task. State the parent key. Do not infer parents from dots in a name. Each active screen registers its scope. Focus or a source-declared active section updates the state. Drop old keys on navigation, unmount, session change or feature disablement.

A local Help control asks for its own context key. The global Help button first uses the last valid focused field, action or error in the source workspace. Capture that context before focus moves to the toolbar button. Focus within Help itself must not replace the source context. Then it tries the deepest active section, screen, workspace, artefact or app, in that order. If two keys are at the same level, use the last valid activation, then key order. Ignore hidden, disabled or inactive targets. Use only approved backup links. If no topic fits, open the permitted Help Centre. Do not reveal hidden context facts.

Cancel old requests on navigation, language change, sign-in, sign-out, session expiry, tenant change or a change in rights. A panel that follows context updates to the new key. A panel opened on a chosen article stays there until the user changes it. Recheck its release and access. Closing Help must not reset the task.

The host may set a key shortcut for global Help. It must not take over browser, OS or assistive tool shortcuts. Always give users a labelled control as well.
### Finding the right topic

For each request:

1. Check input limits and trusted scope. Check the feature is on and its release is known.
2. Find the key in the active list. Use only links and topics that fit the release and scope.
3. Check source and topic access before sharing facts. For protected help, unknown or refused access looks the same as a missing topic.
4. Try the exact topic. Then follow only the approved backup links. Check access and version at each step. Stop on refusal, a clash or a loop. Do not reveal hidden features through fallback.
5. Pick an approved current language using the host's locale and fallback rules. Give the actual language. Never use a stale translation or wrong-release guide just to give a result.
6. Return a safe topic or clear state. Use the same checks for links, related topics, search, previews and guided steps.

Return distinct states: exact, fallback (approved alternative), not documented, unsupported version, withdrawn or unavailable. Show details only when allowed. Hidden or refused help must look like missing help to those without rights. Return a safe error for a bad request. A result neither grants rights nor proves a task is done.

A version picker can show only approved versions that fit the installed source. It cannot change the installed version. If a translation is missing, use an approved source language when allowed. Mark the actual language and direction in the page. If no valid version exists, say so. Refresh the view on a locale change and cancel old results. Help can run in one host-supplied language with no translation service. Internationalisation works without Help.

### Search and browse

Search only the active help corpus. No other artefact is needed for native search. Use the title, summary, approved keywords and body text. Rank matches in this order:

1. Exact key.
2. Exact title.
3. Words in the title.
4. Approved keywords and synonyms.
5. Words in the summary.
6. Words in the body.

Within each rank, prefer the requested language and current permitted context, then use topic ID order. The context boosts rank but does not hide other results. Use language-aware case folding, word splitting and stemming where supported. Keep scripts that need other word rules intact. Allow bounded spelling tolerance only after exact and normal matches. Use approved terms and permitted words. Do not send queries to an outside spelling service by default.

Offer search across the app, by source or group. Filter by topic type. Use bounded pages and safe match highlights. State the actual search language. If no match is found, suggest approved terms or groups and allow filter clearing. Check access for all results and suggestions. Do not search forbidden data or reveal hidden titles, counts or snippets. Recheck access when a topic opens.

Keep group browsing, contents, section links, related topics and stable direct links working when search fails. Show a failed or partial search as such, not as zero results.

### General Search

Help does not run a general index service. It does not crawl, register arbitrary data sources, keep a durable index, own a record lifecycle or rank across business domains. Search owns those tasks.

If the host selects wider discovery, Help supplies an approved projection: the stable source and topic IDs, release, revision, language, allowed fields, visibility and withdrawal and rebuild rules. Source rights and access set what can be indexed. Do not put protected help in a public projection. Search can return candidates. Help checks the real source, version and current scope before showing them. Search does not own the text or grant rights. Mark the sources and completeness if native and wider hits are shown together. A wider outage does not block native help.

### Publisher

Publisher is optional. Help provides a reusable help document type through the Publisher public registration contract. Publisher owns each article, revision, approval, address, access and withdrawal. Content Editor supplies the normal editor and history tools. Help links to them and does not add another editor.

Accept only approved articles with source, version and language facts that fit. Use explicit links to native topics where needed. Label this as extra guidance. It must not silently replace native instructions.

Check current publication and access on each read, including search hits and direct links. Withdrawal or loss of rights blocks further reads. Change notices can clear old references but do not prove rights. If Publisher is down, native help still works. Show the extra source as unavailable. Never serve stale protected articles. Use a neutral read port for publication and access facts and a separate optional port for wider search candidates. Keep adapters inside Help.

## Guided help

A tutorial is an article. A guided task adds steps that the user controls. A walkthrough may point to a declared screen anchor or wait for a state reported by the source.

Each guide needs a stable ID, release, language, prerequisites, steps in order, optional conditions, a text version, expected source state and next or exit links. Each step has a stable ID, instruction, optional anchor and a time limit for a state check. Use only typed facts approved by the source. Do not run expressions or inspect private state.

The user can start, pause, resume, go back, go next or exit. The user moves between screens through approved routes. Help must not click, submit, fill fields or grant rights. If a state is needed, wait for the source to confirm it. If it cannot, offer the text guide or stop. Skip a step only when its approved condition is known to be false. Missing or hidden anchors must not block the task. Check access at each step.

Finishing a guide means the user went through its steps. It does not mean the business task worked. Do not trap focus. Keep progress only for the active session. Clear it on sign-out, release change or exit.

## Quality and feedback

The read-only coverage view shows missing required topics, missing or stale translations, orphan topics, broken links, unsafe assets and wrong-release files. Distinguish required faults from optional gaps. Fail the build for required faults. Show optional gaps only to permitted maintainers. Owners review facts, approve translations and fix their files.

Aim for Flesch Reading Ease of 70 or more for English prose. Record justified exceptions for specialist terms. Use suitable measures for other languages. Help reports findings, not proof of accuracy.

A host may offer a separate approved feedback tool. Pass the topic ID with the user's consent where needed. Do not add a feedback store or track reading habits.

## Lifecycle and outcomes

| Function / state transition | Trigger and preconditions | Behaviour and invariants | Result and certainty |
|---|---|---|---|
| Compile and validate | Selected inventory, declared reader and supported schemas | Check every required item before activation; keep private files separate | Checked corpus or bounded findings; no successful partial activation |
| Activate or replace corpus | Matching release and valid corpus | Switch as a whole; retain current safety policy outside corpus | Active matching release or unchanged/failed activation; never claim a mixed build works |
| Suppress or withdraw | Trusted host policy or confirmed source withdrawal | Remove from discovery and delivery; invalidate caches; do not alter source | Denied delivery; no claim of recall of public copies |
| Resolve, retrieve, browse and search | Valid request and current trusted scope | Apply access, release and language checks before use; follow only approved fallbacks | Permitted result, qualified absence, partial or unavailable; no proof of business success |
| Read guide | Approved guide and permitted step | User controls transitions; source confirms conditions; stop on loss of access or missing required state | Instructions traversed, not confirmation of the task |
| Read coverage and status | Current diagnostic authority and evidence where required | Report only scoped findings and readiness; distinguish optional gaps | Bounded qualified counts and findings, not proof of content accuracy |
| Cancel or close | Superseded request, scope change, exit or shutdown | Cancel work; discard late results; clear transient state as applicable | No stale view or inferred source effect |

Guides may be not started, active, paused, completed or exited; a source state that cannot be confirmed stops progression or offers the text guide. Completion is local and transient. Native content has no Help-owned publication state. Publisher retains its approval and withdrawal lifecycle. See [Operational requirements](operational-requirements.md) for readiness, limits and shutdown.
