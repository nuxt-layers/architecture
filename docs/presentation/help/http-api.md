# Help — HTTP API

**Summary:** Maps the public typed reads to optional HTTP routes. Domain rules remain in the typed service.

## Transport

The optional HTTP API uses the same service. Paths in the table are relative to `/api/help`. Help owns the routes, schemas, checks and adapters. The host may turn off HTTP when no remote or browser client needs it. The standard GUI needs a safe server read path for protected help. Do not expose the server corpus to the browser as a substitute for that path.

| Typed operation | HTTP method and path | Permission | Input → Output |
Use paths relative to `/api/help`. Encode stable IDs as single path segments; reject ambiguous encodings, traversal and malformed or duplicate query values. Use UTF-8, JSON for typed results and the approved media type for assets. Bind the trusted caller per request. Clients cannot supply identity, session, rights, installed release or tenant authority.

| Method and path / protocol operation | Public operation | Transport input / response | Security and failure mapping |
|---|---|---|---|
| GET /context | `resolveContext` | context key, optional locale in query; typed JSON result | Topic access; shared status and error rules below |
| GET /topics | `listTopics` | filters, locale, page size and cursor in query; JSON page | Topic access for each result; shared status and error rules below |
| GET /topics/:id | `getTopic` | source-scoped ID as encoded path segment; optional section and locale in query; JSON topic | Topic access; shared status and error rules below |
| GET /categories | `listCategories` | parent, source, locale, page size and cursor in query; JSON page | Topic access for each result; shared status and error rules below |
| GET /search | `searchHelp` | bounded text, filters, locale, page size and cursor in query; JSON search page | Topic access for each result; shared status and error rules below |
| GET /guides/:id | `getGuide` | encoded guide ID; optional locale in query; JSON guide | Topic and step access; shared status and error rules below |
| GET /assets/:id | `getAsset` | encoded asset ID; topic or guide ID and locale in query; approved media bytes or bounded stream | Topic and asset access; shared status and error rules below |
| GET /coverage | `getCoverage` | scope hint, filters, page size and cursor in query; JSON coverage page | help.coverage.read; shared status and error rules below |
| GET /status | `getStatus` | scope hint and optional source in query; JSON status | help.status.read; shared status and error rules below |
| GET /access | `getAccess` | area and workspace scope hints in query; JSON access view | Public or current IAM scope; no extra grant; shared status and error rules below |

The [public interfaces](public-interfaces.md) own each operation's inputs, output and meaning. The [security specification](security.md) owns permissions. GET operations are read-only and repeatable, with no idempotency key or committed business effect; rate limits and mandatory evidence still apply. A retry may see a new source revision or access decision. Version the wire schemas with the public contract; do not silently alter a supported route or result meaning.

## Status and error mapping

Use HTTP 200 for a valid read, including an empty list or a normal context miss; 400 for bad input; 401 for missing sign-in on a known protected operation; 403 for a denied known operation; 404 when a missing or denied resource must look the same; 409 for a disclosed version conflict; 429 for rate limits; 503 for an unavailable required provider; and 500 for an internal fault. Never use a status or body that reveals a hidden topic. Use Help's safe error codes and Error Normalisation's RFC 9457 formatter for error responses. Normal absence and approved fallback remain typed result states. The caller owns no new error handling rules.

## Transport protection

Never put raw search text in logs, analytics or shared cache keys. Protect query strings at the host and proxy. Protected responses use private, no-store caching rules. Recheck rights before sending each result or asset. Do not serve protected material from a public cache, redirect, static export or pre-signed public link. Use applicable secure transport, headers, cookie and session controls under the Security Standard. Return safe Problem Details only for approved errors. Apply [error catalogue](error-catalogue.md) and never expose hidden existence through status, length, metadata or redirects.
