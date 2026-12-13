# Help — Acceptance criteria

**Summary:** Defines observable G2 implementation, G3 independent acceptance and G4 host integration conditions. No execution results are recorded here.

Follow the [four acceptance gates](../../../CONTRIBUTING.md#four-acceptance-gates). Every applicable requirement in the specification set must be implemented and covered by proportionate verification. Optional features need enabled and absent modes.

## G2 — Implementation completion

| Outcome / requirement reference | Acceptance condition |
|---|---|
| Functional, model and lifecycle requirements | Complete compiler, headless engine, all supported reads, guided assistance, safe failures, invalidation and lifecycle; no placeholder behaviour |
| Public contract and HTTP | Root CONTRACT.md independently sufficient; exported types, resource declarations, routes, errors, permission IDs, schemas and compatibility agree with specification and package metadata |
| Configuration and providers | Validated settings, required/optional ports, resource declarations and supported modes; prepared real-provider and negative-path verification |
| Security and data | Server IAM checks, private distribution, protected caches, safe trees, threat controls, evidence and applicable storage register |
| GUI, help and messages | Every screen, control and embedding facility works through owned reusable code; complete initial native help and messages; verification prepared |
| Independent verification preparation | Requirement-to-evidence mapping, independent consumer and Nuxt minimal host, applicable real providers, functional, security, performance and visual checks prepared; actual dependency declarations available |

## G3 — Independent artefact acceptance

| Outcome | Acceptance condition |
|---|---|
| Resource ownership | A Nuxt layer, an independent TypeScript package and host help combine through the same public declaration without reverse dependencies; two independently packaged sources and host help combine without copies, manual topic registration or cross-source namespace replacement. Developer files and unrelated packages never enter the corpus. |
| Build validation | Invalid metadata, unsafe markup, duplicate keys, path escapes, bad links, cyclic fallback and missing required resources fail safely. Valid optional absence is reported. |
| Release compatibility | A compatible upgrade changes the corpus with no consumer source edits; rollback matches the application release. Old and incompatible topics never silently resolve. |
| Context and language | Exact and approved fallback, direct links, aliases, missing contexts, stale translations and locale changes behave as specified. |
| Discovery | Exact/context lookup and navigation operate without Publisher or Search. Selected full-text discovery uses a real compatible Search provider and independently available approved contribution; verify relevance, synonyms, spelling tolerance, scope, safe suggestions and pagination. Search failure disables affected free-text retrieval, not native browse or direct lookup. No duplicate Help full-text index or reverse required callback. |
| Security | Public area exposes only approved low-risk help. Signed-in protected areas enforce current IAM rights, including explicit developer and operator permissions. Public package inspection excludes confidential resources; private source delivery and public-only static mode fail safely. Public bundle inspection and real protected reads prove tenant isolation, no hidden result metadata, current access checks and safe withdrawal; test direct links, caches, session expiry and revocation. |
| Presentation | Meet the visual and interaction acceptance conditions below. Use the same renderer, generated menus and controls for all sources. Prove the host needs no Help-specific screens or adapters. |
| Active context | The global toolbar button resolves the last valid source context. Local controls resolve their declared keys. Check focus, navigation and removal. All Help controls vanish without Help. Stale responses never reopen a view. |
| Content quality | Required topic structures, minimum coverage, translated revision checks, assets, orphan and broken references are checked; optional feedback has no mandatory storage. |
| Guided and error help | No automatic business action; missing targets recover to text or stop; normal error guidance remains usable without Help. |
| Operations | Diagnostic failure is isolated, coverage and readiness are accurate, sensitive content is not logged, required Audit evidence is handled safely and numeric limits hold for representative load. |
| Specialisation and lifecycle | Approved host extensions retain provenance; unauthorised overrides fail; emergency suppression survives fallback and rollback; source patch releases replace the corpus atomically. |
| Replaceability | Supported old schemas convert safely, unsupported safety fields fail closed, and an alternative processor supplies the same engine without framework dependencies. |
| API parity | Direct typed and HTTP reads return the same permitted data and safe outcomes. Check all routes, protected assets, permission scope, pagination, limits and private response caching. Disable HTTP without breaking headless use. |
| Independent integration | Public contract alone supports headless and Nuxt consumers; the full composition fits 50 lines. Independent acceptance precedes actual application integration and owner visual approval. |

Prove the core builds and runs with no Nuxt installed. Check compilation, lookup and protected reads independently; verify selected search with the real Search contract and approved corpus contribution. Prove the Nuxt layer apart. Check that packages supply files on their own and that the app stays within its composition budget. Check the safe trees, private files, and compatible upgrades. Choose a content tool only when it passes these checks. Integrated visual approval belongs to G4.

Also verify schema and settings validation, exact error catalogue/disclosure mapping, absence of mandatory provider and safe fallback for optional provider failure, bounded shutdown and recovery, current policy after rollback, complete native help and message resources, approved overrides and language fallback. Verify enabled HTTP and disabled HTTP modes, protected assets and real IAM decisions, applicable Audit evidence and Logging diagnostics through public contracts. Demonstrate that no reciprocal service/package/extension cycle exists for any selected mode.

## G3 — Visual and interaction acceptance

Use at least two independently composed source artefacts and host help. Include the same kinds of content from each source. Prove that one renderer draws them in the same way without source templates or host adapters.

Check all the standard views at the widths set by the Presentation Standard, on desktop, tablet and mobile. Check light, dark and high contrast. Check keyboard, touch, zoom, screen reader use, reduced motion, long translations and right-to-left text. Verify WCAG 2.2 AA and criterion 3.3.5. A visual review alone does not prove access or safety.

Check one global Help button at the top right in public and signed-in areas. Check local field, action, section and error controls open the correct permitted topic through the same Help System. Check context capture before toolbar focus moves, generated menus, search, focus, back and forward, copied links and print. Resize an open panel and keep the topic and source task. Change context and language and ensure old replies do not reopen the view. Check the user can finish or leave guided help without the app doing the task for them. Check no Help control or route remains when Help is off. Check loss of access clears protected text, links and state. Test a visitor, signed-in user, staff member, admin, developer and operator using distinct IAM grants. Test both app areas, tenant switches, expiry, revoked rights, assurance changes and IAM outages. A public view must never show protected or higher-risk help, even for a signed-in developer. Search, counts, direct links, assets and late replies must not leak hidden topics.

Obtain owner visual approval of the independently composed Help interface. Integrated acceptance follows G3. No new host-specific Help screen or adapter may be used to pass acceptance.

## G4 — Integrated application acceptance

| Outcome / requirement reference | Acceptance condition |
|---|---|
| Composition | Integrate the independently accepted artefact into the application test template through its root CONTRACT.md alone and accepted provider revisions. Count all applicable composition wiring within the 50-line ceiling. |
| Real source journeys | Use at least two composed source artefacts and host help; resolve global and local contexts and render approved resources with real source, IAM, applicable Audit/Logging and selected optional provider contracts. Verify no host-owned Help logic. |
| Integrated protection and failure | Exercise public/protected navigation, direct URL, refresh, restored tabs, session expiry, revoked access, tenant change, provider failure, withdrawal and recovery. Confirm no protected data leak. |
| Uniform user experience | Repeat applicable visual and interaction acceptance in the actual host; verify source work, layout, theme, accessibility, locale and context behaviour. Obtain owner visual approval. |
| Upgrade and absence | Verify independent compatible source and Help upgrades, disabling optional modes and Help itself, with source functionality intact; validate selected combined contract, package and extension graph. |

No G1 design approval proves implementation or actual acceptance. No G2 result substitutes for G3, and no isolated acceptance substitutes for G4.
