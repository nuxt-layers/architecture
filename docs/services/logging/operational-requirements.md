# Logging — Operational requirements

**Summary:** Defines bounded operation, lifecycle management, recovery, performance and scalability.

### Capacity and workload isolation

Apply configurable finite limits to payloads, batch size and age, local diagnostic hand-off capacity, concurrent work, storage, connection use, retries, timeouts and shutdown. Enforce producer and tenant quotas and fair acceptance and processing; use approved source-side filtering and severity priorities without overriding mandatory controls. On saturation, return explicit backpressure or refusal within a bounded time; never block the source, silently discard work or create unbounded retries. Report loss, throttling, backlog age, coverage gaps and degraded or unknown health through an independent, bounded emergency health path. Logging and its dependencies must not recursively submit diagnostics arising from failure of the same diagnostic processing chain; propagate a recursion guard across participating interfaces and suppress recursive submission without concealing degraded health.

Use bounded database batches, scope-aware indexes and partitioning where justified by volume and retention. Reserve processing and database capacity for diagnostic submission independently of queries, summaries, archive operations, retention and destination delivery. Bound query cost, page sizes and execution time; process large exports and imports asynchronously without starving interactive access or persistence.

Support horizontal scaling with scoped uniqueness, idempotency, exclusive work claims and atomic revision-checked state transitions. Fence stale workers; prevent competing delivery attempts for the same record and destination, and conflicting restriction, preservation, retention and erasure operations. Revalidate current preservation authority at disposal; coordinate concurrent changes or block disposal where a safe decision cannot be established. Reconcile uncertain external effects before retry. Preserve committed records and lifecycle state across restart; handle reordered events without promising exactly-once distributed delivery.

## Initialisation, readiness, recovery and shutdown

Logging validates configuration and dependency readiness, constructs its services and stores, manages schema migrations and recovery, registers its public task handlers and shuts down its own services. The host binds infrastructure and execution providers without duplicating these responsibilities.

All upgrades must remain backwards compatible with earlier published consumer contracts and supported persisted records, queues and archives. Preserve operation signatures, meanings, permissions and error semantics; add compatible extensions and explicit version negotiation. Use resumable, non-destructive schema migrations compatible with mixed-version deployment and safe rollback or recovery. Validate compatibility before activation, reject unknown unsupported versions safely and retain authorised historical decoding and verification. Security or legal requirements override unsafe legacy behaviour; any unavoidable incompatibility requires a separate accepted architectural decision, never a silent breaking change.

Validate required settings, provider contracts and resources before admitting affected operations; initialise in dependency order and report actual readiness by scope and selected mode. Recover committed records, pending operations, durable outboxes, attempts and checkpoints using stable identities and qualified evidence. Do not report a successful restart until required migrations and reconciliation permit safe operation. Stop admission of new work, drain within approved bounds, preserve recoverable committed work and release owned resources; report pending loss and uncertain effects explicitly. Never silently substitute fixtures or ephemeral storage for operational persistence.

## Deployment, performance and resilience

| Operational concern | Requirement / limit | Failure and recovery behaviour |
|---|---|---|
| Routine submission | Bounded synchronous hand-off; no network, storage, policy or destination wait on business path | Reject/backpressure safely, qualify pending loss; business operations continue under independent mandatory controls. |
| Durable submission | Documented finite confirmation deadline, never wait for delivery | Return actual committed, refused or uncertain result and scoped receipt; reconcile before retry. |
| Persistence and workloads | Finite storage, batches, concurrency, query cost, quotas and connection budgets; protect ingestion from other work | Qualified failure/uncertainty, no in-memory substitution; recover committed state. |
| Delivery and outbox | Bounded per-destination work, attempts, timeouts and recoverable custody | Isolate sinks, fence workers, reconcile uncertain effect, preserve distinct transport and diagnostic outcomes. |
| Performance acceptance | Establish deployment-specific sustained/burst rates, latency, business request impact, query latency, backlog recovery, resource budgets and permitted loss before acceptance | Measure saturation, degradation, loss/coverage and safe recovery against real providers; do not claim unsupported throughput. |
| Backup and restoration | Host/Infrastructure owns provider backup and restore; Logging verifies recovered owned invariants and applicable retention/protection | Block affected operations on incompatible/unsafe restored state; reconcile outbox and current authority before activation. |
| Operational observation | Independent bounded health, scoped loss/throttling/backlog/freshness/coverage; optional safe Observability signals | Emergency health does not recursively call Logging or failing dependency; explicitly report unknown coverage. |

Apply approved deployment capacity and recovery objectives, including restoration/retention constraints and RPO/RTO where applicable; report measured evidence at G3/G4. PostgreSQL-compatible minimum deployment runs in one process; scale replicas and workers only with conforming scoped durable resources and safe claim fencing. Bound synchronous execution with monotonic budgets distinct from qualified Clock time semantics in [composition](composition.md).
