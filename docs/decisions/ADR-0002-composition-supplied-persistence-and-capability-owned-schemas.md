# ADR-0002 — Composition-Supplied Persistence and Capability-Owned Schemas

**Status:** Accepted  

> **Summary:** The host supplies database connections. Each data-owning artefact owns its schema and migrations, refuses operations that require a missing connection, and accesses another owner's data only through an approved public contract. Proprietary hosting APIs are not the default persistence interface.

## The decision

### 1. No shared persistence capability

There is no ecosystem-wide data-access layer. A capability that needs persistence declares its own persistence port as part of its public contract (its `CONTRACT.md`, [ADR-0012](ADR-0012-trivial-composition.md)).

<a id="2-the-composition-root-supplies-the-connection"></a>

### 2. The host supplies the connection

The host creates and manages database connections (pool lifecycle, credentials, TLS, pooling mode) and supplies them to each capability through its documented provider function. A Nuxt host normally does this from a Nitro server plugin; a framework-independent consumer uses an equivalent explicit composition call. In both cases the capability owns its data and must refuse unsafe operations.

A capability MUST fail closed when a required persistence provider has not been supplied. It MUST NOT substitute an ephemeral store for mandatory persistence. Explicit, isolated test fixtures are permitted only under ADR-0012 DEP-05; they are not operational providers or functional acceptance evidence.

### 3. Each capability owns its schema

On PostgreSQL, each capability that persists data owns a dedicated, named database schema (for example `authentication`, `identity`, `authorisation`).

- The capability owns the table definitions, migrations and indexes in its schema.
- The capability ships its migrations with its package and documents how the host applies them.
- No artefact reads another owner's private tables or writes another owner's data directly. Cross-owner access uses public service, query, event or explicitly published read-only database contracts under [ADR-0022](ADR-0022-cohesive-domain-architecture-and-shared-information.md) and [Persistence](../architecture/persistence.md#published-database-read-interfaces).
- Cross-schema foreign keys MUST NOT be introduced. A capability that refers to another capability's entity stores that entity's public identifier.
- The host MAY place several capabilities' schemas in one physical database, or split them across databases. A published SQL interface may declare co-location or a compatible alternative provider as a requirement; do not assume transparent relocation.

Use per-schema least-privilege credentials under [Security Standard §16.2](../standards/security-standard.md#162-connections-and-credentials). Runtime credentials must not permit access to another owner's private data. Separately scoped credentials may access only explicitly approved published read interfaces.

### 4. Hosted providers are used as infrastructure only

A managed PostgreSQL service (for example Supabase, Neon or a cloud provider's managed PostgreSQL) is used as a PostgreSQL endpoint through a standard driver connection.

Capabilities MUST NOT depend on a provider's proprietary SDK, data API, or authentication service unless an ADR deliberately makes that provider part of a public contract. In particular, a hosted provider's built-in authentication service MUST NOT run alongside the authentication capability as a competing source of sessions or credentials.

### 5. Credentials and environments

Connection strings and database credentials are secrets supplied through runtime secret management. They MUST NOT be committed or exposed through public runtime configuration.

Automated tests and CI SHOULD use a disposable local PostgreSQL instance rather than a shared hosted database.

## Guardrails

- A capability's persistence port is documented in its `CONTRACT.md`, including the expected connection type and the migration procedure.
- Migrations preserve existing data and support safe forward migration. Destructive changes require an explicit migration and recovery plan, with affected consumers verified against the proposed compatible baseline (ADR-0008).
- Each artefact requiring persistence includes a negative acceptance check showing that affected operations fail safely when its required provider is absent.
