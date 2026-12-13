# Logging — HTTP API

**Summary:** Maps the same typed operations to optional protected HTTP transport; no duplicate business logic.

## Transport mappings

Paths are relative to `/api/logging`. The request and response semantics, permission references, model definitions and qualified outcomes are defined in [public interfaces](public-interfaces.md), [data model](data-model.md) and [security](security.md). Use the same current trusted context and safe error catalogue across transports.

| Method and path / protocol operation | Public operation | Transport input / response | Security and failure mapping |
|---|---|---|---|
| `POST /records` | `submit` | Explicit handoff mode (default); Receipt | logging.submit |
| `POST /records` | `submitDurable` | Explicit durable mode; Receipt with qualified durability | logging.submit |
| `GET /receipts/:eventId` | `getReceipt` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.submit (own submissions) |
| `GET /records` | `queryRecords` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.read |
| `GET /records/:id` | `getRecord` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.read |
| `GET /summary` | `getSummary` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.read |
| `GET /health` | `getHealth` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.health.read |
| `GET /sinks` | `getSinks` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.delivery.read |
| `GET /delivery` | `queryDelivery` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.delivery.read |
| `GET /policy` | `getPolicy` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.policy.read |
| `PUT /policy` | `updatePolicy` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.policy.change |
| `POST /delivery/retry` | `retryDelivery` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.delivery.retry |
| `POST /delivery/reconcile` | `reconcileDelivery` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.delivery.reconcile |
| `POST /exports` | `exportRecords` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.export |
| `GET /exports/:id` | `getExport` | Operation input encoded as bounded path, query or body as applicable; declared result or bounded stream. | logging.export |
| `POST /imports` | `importArchive` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.import |
| `GET /imports/:id` | `getImport` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.import.read |
| `POST /retention/run` | `runRetention` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.retention.run |
| `POST /records/:id/restrict` | `restrictRecord` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.restrict |
| `POST /records/:id/erase` | `eraseRecord` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.erase |
| `POST /records/:id/provider-rights` | `applyProviderRights` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.provider.rights |
| `GET /operations` | `queryOperations` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.operations.read |
| `GET /operations/:id` | `getOperation` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.operations.read |
| `GET /sources` | `getSources` | Operation input encoded as bounded path, query or body as applicable; declared result. | Applicable declared operation permission for the requested purpose |
| `GET /access` | `getAccess` | Operation input encoded as bounded path, query or body as applicable; declared result. | logging.presentation.read |

HTTP uses 200 for successful reads and completed commands, 202 for accepted or pending work, 400 for invalid input, 401 for missing authentication, 403 for denied scope/action, 404 for unavailable resources where existence is protected, 409 for conflicts or blocked commands, 429 for throttling and 503 for unavailable dependencies. Return uncertain outcomes explicitly; never map them to confirmed success.

The host may disable the HTTP API and separately enable remote service diagnostic submission (off by default). Remote HTTP requires verified producer identity and scope, including trustworthy delegated context where applicable. Browser sessions cannot assert producer identity; any browser diagnostic submission uses a protected, rate-limited host producer.

HTTP diagnostic submission explicitly selects handoff (default) or durable mode; authentication and network latency are outside the synchronous local hand-off guarantee. Bind IDs from paths and filters from validated query values; structured commands use bounded validated bodies and stable request identity. Archives use bounded streams, not arbitrary executable content. Reject incompatible versions, unsupported media and malformed or oversized requests before effects; disclose only authorised fields and safe qualified results. Apply anti-forgery, output encoding, applicable secure session controls, rate/size limits and server-side authorisation. HTTP status does not establish business commitment or delivery. Use Error Normalisation's public Problem Details formatting with Logging-selected status and approved response facts; no raw provider exceptions.
