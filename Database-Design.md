# Overview

This document describes the database design for the **AI Workflow Automation** platform — a Next.js application that allows users to construct and execute directed acyclic graphs (DAGs) of processing nodes (workflows). Users authenticate, configure credentials for external AI providers, build workflows using a React Flow canvas, and trigger executions that are orchestrated asynchronously via Inngest.

The database is a **PostgreSQL 17** instance accessed exclusively through **Prisma ORM v6**. Subscription state is managed externally via [Polar](https://polar.sh/docs) and has no local representation in the database.

---

# Technology Stack

| Concern | Technology |
|---|---|
| Database engine | PostgreSQL 17 |
| Docker image | `pgvector/pgvector:pg17` |
| ORM | Prisma v6 (`prisma-client-js` generator) |
| Authentication | Better Auth (via `prismaAdapter`) |
| Async execution | Inngest |
| Subscription management | Polar (external — no local table) |
| Connection string | `DATABASE_URL` env var (Zod-validated) |
| Encryption key | `ENCRYPTION_KEY` env var (Zod-validated) |

Prisma scripts available in `package.json`:

| Script | Purpose |
|---|---|
| `db:generate` | Generates the Prisma client |
| `db:push` | Pushes schema changes without a migration file |
| `db:studio` | Opens Prisma Studio |
| `postinstall` | Auto-generates the Prisma client on install |

---

# Database Schemas

## Tables

### `user`

Mapped via `@@map("user")`. Managed by Better Auth via `prismaAdapter`.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `String` | PK | |
| `name` | `String` | NOT NULL | |
| `email` | `String` | NOT NULL, UNIQUE | `@@unique([email])` |
| `emailVerified` | `Boolean` | NOT NULL, DEFAULT `false` | |
| `image` | `String?` | nullable | |
| `createdAt` | `DateTime` | DEFAULT `now()` | |
| `updatedAt` | `DateTime` | DEFAULT `now()`, auto-updates | |

Back-references: `sessions Session[]`, `accounts Account[]`, `workflows Workflow[]`, `credentials Credential[]`

---

### `session`

Mapped via `@@map("session")`. Managed by Better Auth.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `String` | PK | |
| `expiresAt` | `DateTime` | NOT NULL | |
| `token` | `String` | NOT NULL, UNIQUE | `@@unique([token])` |
| `createdAt` | `DateTime` | DEFAULT `now()` | |
| `updatedAt` | `DateTime` | auto-updates | |
| `ipAddress` | `String?` | nullable | |
| `userAgent` | `String?` | nullable | |
| `userId` | `String` | NOT NULL, FK → `user.id` | ON DELETE CASCADE |

---

### `account`

Mapped via `@@map("account")`. Managed by Better Auth.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `String` | PK | |
| `accountId` | `String` | NOT NULL | Provider-scoped account identifier |
| `providerId` | `String` | NOT NULL | e.g. `"github"`, `"google"`, `"credential"` |
| `userId` | `String` | NOT NULL, FK → `user.id` | ON DELETE CASCADE |
| `accessToken` | `String?` | nullable | |
| `refreshToken` | `String?` | nullable | |
| `idToken` | `String?` | nullable | |
| `accessTokenExpiresAt` | `DateTime?` | nullable | |
| `refreshTokenExpiresAt` | `DateTime?` | nullable | |
| `scope` | `String?` | nullable | |
| `password` | `String?` | nullable | Bcrypt-hashed; email/password auth only |
| `createdAt` | `DateTime` | DEFAULT `now()` | |
| `updatedAt` | `DateTime` | auto-updates | |

> ⚠️ **Anomaly:** No `@@unique([accountId, providerId])` composite constraint. See [Schema Anomalies](#schema-anomalies--known-issues).

---

### `verification`

Mapped via `@@map("verification")`. Managed by Better Auth. Standalone table with no FK relations.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `String` | PK | |
| `identifier` | `String` | NOT NULL | Target of the token (e.g. email address) |
| `value` | `String` | NOT NULL | The verification token value |
| `expiresAt` | `DateTime` | NOT NULL | |
| `createdAt` | `DateTime` | DEFAULT `now()` | |
| `updatedAt` | `DateTime` | DEFAULT `now()`, auto-updates | |

---

### `Credential`

No `@@map`; table name in PostgreSQL is `"Credential"` (PascalCase).

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `String` | PK, DEFAULT `cuid()` | |
| `name` | `String` | NOT NULL | User-assigned label |
| `value` | `String` | NOT NULL | **AES-256-GCM encrypted at rest** |
| `type` | `CredentialType` | NOT NULL | Enum: `OPENAI \| ANTHROPIC \| GEMINI \| OPENROUTER` |
| `createdAt` | `DateTime` | DEFAULT `now()` | |
| `updatedAt` | `DateTime` | auto-updates | |
| `userId` | `String` | NOT NULL, FK → `user.id` | ON DELETE CASCADE |

Back-reference: `Node Node[]` (see [anomaly #3](#schema-anomalies--known-issues))

---

### `Workflow`

No `@@map`; table name in PostgreSQL is `"Workflow"` (PascalCase).

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `String` | PK, DEFAULT `cuid()` | |
| `name` | `String` | NOT NULL | Auto-generated random word slug at creation |
| `createdAt` | `DateTime` | DEFAULT `now()` | |
| `updatedAt` | `DateTime` | auto-updates | |
| `userId` | `String` | NOT NULL, FK → `user.id` | ON DELETE CASCADE |

Back-references: `nodes Node[]`, `connections Connection[]`, `executions Execution[]`

---

### `Node`

No `@@map`; table name in PostgreSQL is `"Node"` (PascalCase).

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `String` | PK, DEFAULT `cuid()` | |
| `workflowId` | `String` | NOT NULL, FK → `Workflow.id` | ON DELETE CASCADE |
| `name` | `String` | NOT NULL | Set to node type string at save — mirrors `NodeType` |
| `type` | `NodeType` | NOT NULL | Enum |
| `position` | `Json` | NOT NULL | React Flow canvas position: `{ x: number, y: number }` |
| `data` | `Json` | NOT NULL, DEFAULT `"{}"` | Node-specific config (JSONB; shape is `NodeType`-dependent) |
| `credentialId` | `String?` | nullable, FK → `Credential.id` | ON DELETE SET NULL |
| `createdAt` | `DateTime` | DEFAULT `now()` | |
| `updatedAt` | `DateTime` | auto-updates | |

Relations: `outputConnections Connection[]` (relation "FromNode"), `inputConnections Connection[]` (relation "ToNode")

> ⚠️ **Note:** `@default("{}")` uses string syntax; Prisma v6 recommends `@default({})`. See [anomaly #7](#schema-anomalies--known-issues).

---

### `Connection`

No `@@map`; table name in PostgreSQL is `"Connection"` (PascalCase).

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `String` | PK, DEFAULT `cuid()` | |
| `workflowId` | `String` | NOT NULL, FK → `Workflow.id` | ON DELETE CASCADE |
| `fromNodeId` | `String` | NOT NULL, FK → `Node.id` | ON DELETE CASCADE; relation "FromNode" |
| `toNodeId` | `String` | NOT NULL, FK → `Node.id` | ON DELETE CASCADE; relation "ToNode" |
| `fromOutput` | `String` | NOT NULL, DEFAULT `"main"` | Output handle name on source node |
| `toInput` | `String` | NOT NULL, DEFAULT `"main"` | Input handle name on target node |
| `createdAt` | `DateTime` | DEFAULT `now()` | |
| `updatedAt` | `DateTime` | auto-updates | |

Unique constraint: `@@unique([fromNodeId, toNodeId, fromOutput, toInput])` — prevents duplicate connections on the same port pair.

---

### `Execution`

No `@@map`; table name in PostgreSQL is `"Execution"` (PascalCase).

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `String` | PK, DEFAULT `cuid()` | |
| `workflowId` | `String` | NOT NULL, FK → `Workflow.id` | ON DELETE CASCADE |
| `status` | `ExecutionStatus` | NOT NULL, DEFAULT `RUNNING` | Enum |
| `error` | `String?` | nullable, `@db.Text` | PostgreSQL `TEXT`; no length restriction |
| `errorStack` | `String?` | nullable, `@db.Text` | Stack trace storage |
| `startedAt` | `DateTime` | NOT NULL, DEFAULT `now()` | |
| `completedAt` | `DateTime?` | nullable | |
| `inngestEventId` | `String` | NOT NULL, UNIQUE | Correlation key linking to Inngest event |
| `output` | `Json?` | nullable | Final workflow context (JSONB; shape is execution-dependent) |

> ⚠️ **Note:** `Execution` has no direct `userId` column. User ownership requires a join through `Workflow`. See [anomaly #6](#schema-anomalies--known-issues).

---

## Enums

### `CredentialType`

Represents supported AI credential providers.

| Value | Notes |
|---|---|
| `OPENAI` | |
| `ANTHROPIC` | |
| `GEMINI` | |
| `OPENROUTER` | ⚠️ Present in `schema.prisma` only — absent from all migration files (schema drift) |

### `NodeType`

Represents the type of a workflow node.

| Value | Notes |
|---|---|
| `INITIAL` | |
| `MANUAL_TRIGGER` | |
| `HTTP_REQUEST` | |
| `GOOGLE_FORM_TRIGGER` | |
| `STRIPE_TRIGGER` | |
| `ANTHROPIC` | |
| `GEMINI` | |
| `OPENAI` | |
| `OPENROUTER` | ⚠️ Present in `schema.prisma` only — absent from all migration files (schema drift) |
| `DISCORD` | |
| `SLACK` | |

### `ExecutionStatus`

Represents the lifecycle state of a workflow execution.

| Value | Notes |
|---|---|
| `RUNNING` | Set as default on `Execution.status` |
| `SUCCESS` | |
| `FAILED` | |

---

# Relationships

All foreign key relationships and their referential integrity behaviours are described below.

| # | Parent Table | Child Table | Cardinality | FK Column | On Delete |
|---|---|---|---|---|---|
| 1 | `user` | `session` | One-to-Many | `session.userId` | `CASCADE` |
| 2 | `user` | `account` | One-to-Many | `account.userId` | `CASCADE` |
| 3 | `user` | `Credential` | One-to-Many | `Credential.userId` | `CASCADE` |
| 4 | `user` | `Workflow` | One-to-Many | `Workflow.userId` | `CASCADE` |
| 5 | `Workflow` | `Node` | One-to-Many | `Node.workflowId` | `CASCADE` |
| 6 | `Workflow` | `Connection` | One-to-Many | `Connection.workflowId` | `CASCADE` |
| 7 | `Workflow` | `Execution` | One-to-Many | `Execution.workflowId` | `CASCADE` |
| 8 | `Credential` | `Node` | One-to-Many (optional) | `Node.credentialId` | `SET NULL` |
| 9 | `Node` | `Connection` (as source) | One-to-Many | `Connection.fromNodeId` | `CASCADE` (relation "FromNode") |
| 10 | `Node` | `Connection` (as target) | One-to-Many | `Connection.toNodeId` | `CASCADE` (relation "ToNode") |

The `verification` table has **no foreign key relations** and is entirely standalone, managed by Better Auth.

**Cascade behaviour summary:**

- Deleting a `user` removes all their `session`, `account`, `Credential`, and `Workflow` records. Workflows cascade to `Node`, `Connection`, and `Execution`.
- Deleting a `Credential` sets `Node.credentialId` to `NULL` (nodes are preserved, credentials are unlinked).
- Deleting a `Node` removes all `Connection` records where that node is either `fromNodeId` or `toNodeId`.
- Deleting a `Workflow` removes all associated `Node`, `Connection`, and `Execution` records.

---

# Normalisation Analysis

The schema is broadly compliant with **Third Normal Form (3NF)** for all columns holding scalar values.

## First Normal Form (1NF)

All tables contain atomic scalar values in their columns. No repeating groups exist. `Node.position`, `Node.data`, and `Execution.output` store JSONB — these are intentionally semi-structured fields where normalisation is an accepted trade-off (see below).

## Second Normal Form (2NF)

No composite primary keys exist in entity tables. The only composite key is the `@@unique` on `Connection`, which is a uniqueness constraint rather than a PK. Partial dependencies are therefore impossible.

## Third Normal Form (3NF)

All non-key attributes depend solely on the primary key with no transitive dependencies, **with one noted concern**:

- **`Node.name`** is a mild 3NF concern. It is set to the string representation of `Node.type` at save time, meaning `name` transitively depends on `type` (a non-key attribute). This is a functional redundancy rather than a structural normalisation violation but could lead to data inconsistency if `type` were ever updated without also updating `name`.

## JSONB Denormalisation

The following fields store structured data as JSONB and are **intentionally denormalised**:

| Field | Reason |
|---|---|
| `Node.data` | Node-specific configuration; shape varies by `NodeType` — normalising would require a complex polymorphic schema |
| `Node.position` | React Flow canvas coordinates `{ x, y }` — trivially denormalised for UI state |
| `Execution.output` | Final workflow context; shape is execution-dependent and highly dynamic |

This is an accepted pattern for dynamic, schema-less configuration data in PostgreSQL, and is consistent with industry practice.

## Primary Key Strategy

All primary keys use **CUID v1** identifiers (generated by Prisma's `@default(cuid())` function). CUIDs are collision-resistant, URL-safe, and designed for distributed systems. Note: `@default(cuid())` in Prisma generates CUID **v1** identifiers; CUID2 (https://github.com/paralleldrive/cuid2) is the recommended successor but requires explicit configuration. No auto-incrementing integer PKs are used in the final schema (the initial scaffold migration used `SERIAL`, but it was immediately dropped).

---

# Data Security

## Credential Encryption

The `Credential.value` field stores API keys and secrets **encrypted at rest** using **AES-256-GCM** via the `cryptr` v6.4.0 npm package.

- Key material: The `ENCRYPTION_KEY` value is used directly as the 256-bit cipher key. No key derivation function (KDF) is applied by `cryptr`. The security of encrypted credentials is therefore wholly dependent on the entropy of the `ENCRYPTION_KEY` environment variable.
- Initialisation vector: Fresh random IV generated per encryption operation
- Encryption key source: `ENCRYPTION_KEY` environment variable, validated at startup via Zod
- Decryption occurs exclusively within AI executor nodes **at execution time** — the plaintext value is never persisted

This approach is consistent with the [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html).

## Password Hashing

`Account.password` stores **bcrypt-hashed** passwords for email/password authentication. Hashing is managed entirely by Better Auth; the raw password is never written to the database.

## Fields with No Encryption

All other fields are stored as plaintext. Sensitive metadata such as `session.token`, `account.accessToken`, and `account.refreshToken` are stored unencrypted. Row-level security (RLS) is not configured at the PostgreSQL level; access control is enforced at the application layer via tRPC middleware and Better Auth session validation.

---

# ER Diagram

```mermaid
erDiagram
    user {
        String id PK
        String name
        String email
        Boolean emailVerified
        DateTime createdAt
        DateTime updatedAt
    }

    session {
        String id PK
        String token
        DateTime expiresAt
        String userId FK
    }

    account {
        String id PK
        String accountId
        String providerId
        String userId FK
        String password
    }

    verification {
        String id PK
        String identifier
        String value
        DateTime expiresAt
    }

    Credential {
        String id PK
        String name
        String value
        String type
        String userId FK
    }

    Workflow {
        String id PK
        String name
        String userId FK
        DateTime createdAt
    }

    Node {
        String id PK
        String workflowId FK
        String name
        String type
        Json position
        Json data
        String credentialId FK
    }

    Connection {
        String id PK
        String workflowId FK
        String fromNodeId FK
        String toNodeId FK
        String fromOutput
        String toInput
    }

    Execution {
        String id PK
        String workflowId FK
        String status
        String inngestEventId
        DateTime startedAt
        DateTime completedAt
    }

    user ||--o{ session : "has"
    user ||--o{ account : "has"
    user ||--o{ Credential : "owns"
    user ||--o{ Workflow : "owns"
    Workflow ||--o{ Node : "contains"
    Workflow ||--o{ Connection : "contains"
    Workflow ||--o{ Execution : "has"
    Credential |o--o{ Node : "used by"
    Node ||--o{ Connection : "FromNode"
    Node ||--o{ Connection : "ToNode"
```

---

# References

1. [Prisma ORM documentation](https://www.prisma.io/docs)
2. [PostgreSQL 17 documentation](https://www.postgresql.org/docs/17/)
3. [pgvector GitHub](https://github.com/pgvector/pgvector)
4. [pgvector/pgvector Docker Hub](https://hub.docker.com/r/pgvector/pgvector)
5. [CUID (v1)](https://github.com/paralleldrive/cuid)
6. [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
7. [Better Auth documentation](https://www.better-auth.com/docs)
8. [Better Auth database concepts](https://www.better-auth.com/docs/concepts/database)
9. [Inngest documentation](https://www.inngest.com/docs)
10. [Inngest function execution model](https://www.inngest.com/docs/learn/how-functions-are-executed)
11. [Polar documentation](https://polar.sh/docs)
12. [cryptr npm package](https://www.npmjs.com/package/cryptr)
13. [E.F. Codd, "A Relational Model of Data for Large Shared Data Banks", *Communications of the ACM*, Vol. 13, No. 6, June 1970](https://dl.acm.org/doi/10.1145/362384.362685)
14. [PostgreSQL foreign key constraints](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-FK)
