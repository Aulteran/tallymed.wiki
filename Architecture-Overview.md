# Architecture overview

A map of how TallyMed is built. The authoritative version is the repository's [architecture document](https://github.com/Aulteran/tallymed/blob/dev/docs/architecture.md).

## The pieces

| Piece | What it is |
| --- | --- |
| **Marketing site** (`apps/marketing`) | A public, static Next.js export deployed to GitHub Pages. It uses fictional previews and never touches private data. |
| **Private app** (`apps/web`) | A Next.js app that owns sign-in, forms, APIs and the ledger. Talks to PostgreSQL and the private document volume. |
| **Assistant listener** (`apps/web/mcp`) | An optional, separate process with its own database role and credentials. Off by default. |
| **Brand package** (`packages/brand`) | The Ledger + Cross logo, wordmarks, app icons and bundled font. |
| **PostgreSQL** | The system of record. No ORM; plain-SQL migrations. |
| **Document volume** | Uploaded files under random names, outside the web root. |

```mermaid
flowchart LR
  Visitor --> Pages[GitHub Pages static export]
  Browser --> Proxy[Operator reverse proxy]
  Proxy --> Web[Private Next.js app]
  Web --> DB[(PostgreSQL)]
  Web --> Files[(Private documents)]
  LAN[Authenticated local MCP client] --> MCP[Optional private MCP listener]
  MCP --> DB
```

## Layers inside the private app

Under `apps/web/server`:

- **repositories/** hold SQL only.
- **services/** hold authorization, use cases, transactions and audit recording.
- **http.ts** is the shared pipeline for POST requests: transport and origin checks, bounded bodies, session and CSRF.
- Route handlers and pages stay thin and call services. Client components never import `server/`.
- Shared domain modules check invariants (money, pagination, contracts).

Rules that shape the design:

- Browser and assistant writes never bypass the service invariants.
- The only code that touches the document volume is the storage adapter; content is validated before anything is stored.
- Money arithmetic is exact (integer cents) and shared invariants are enforced by the database as well as the services (constraints and commit-time guards).
- Writes and their audit rows commit in one transaction.
- The assistant listener shares read queries and one proposal insert, and never imports the web pipeline.

## Concurrency and idempotency

Mutating requests carry an idempotency key per actor and operation: an exact replay returns the original result, and the same key with different input is a conflict. Multi-row money writes lock in a fixed order (payments, then bills, then plans, each ascending by id) or retry on serialization conflicts.

## Technology

TypeScript, Next.js, Tailwind (marketing), `pg` (node-postgres), PostgreSQL 17, Node.js 24, Docker Compose, Playwright and axe-core for browser and accessibility checks.

## Deeper reading

- [Data model and ledger rules](Data-Model-and-Ledger-Rules)
- [Security model](Security-Model)
- Repository: [contracts](https://github.com/Aulteran/tallymed/blob/dev/docs/contracts.md), [design system](https://github.com/Aulteran/tallymed/blob/dev/docs/design-system.md)
