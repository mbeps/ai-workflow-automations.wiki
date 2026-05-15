# Introduction

Nodebase is a visual AI workflow automation platform where users build AI-powered automations by composing directed acyclic graphs (DAGs) of typed nodes—including triggers, AI model calls, HTTP requests, and messaging actions—on an infinite React Flow canvas. Persisted in a PostgreSQL database, these workflows are executed as durable, observable background jobs by an Inngest function that topologically sorts the graph and automatically retries on failure. Built on the Next.js 16 App Router with end-to-end type safety delivered by tRPC, Prisma, and Zod, the platform restricts workflow and credential creation to paying subscribers while ensuring security by encrypting all API credentials at rest and decrypting them only at the point of execution inside the Inngest executor. Ultimately, this page provides a high-level orientation to the codebase, with each section linking to a dedicated wiki for deeper detail.

Eleven node types are available across four categories:

| Category | Nodes |
|---|---|
| Triggers | `INITIAL`, `MANUAL_TRIGGER`, `GOOGLE_FORM_TRIGGER`, `STRIPE_TRIGGER` |
| AI | `ANTHROPIC` (claude-sonnet-4-5), `GEMINI` (gemini-2.0-flash), `OPENAI` (gpt-4), `OPENROUTER` |
| Messaging | `DISCORD`, `SLACK` |
| HTTP | `HTTP_REQUEST` |

The diagram below shows the four principal runtime zones and the key connections between them.

```mermaid
flowchart TD
    subgraph Browser["Browser"]
        A["React Flow Canvas"]
        B["tRPC Client"]
        C["Inngest Realtime Hook"]
    end
    subgraph NextApp["Next.js App"]
        D["App Router"]
        E["tRPC Router"]
        F["Better Auth"]
        G["Prisma"]
    end
    PG[("PostgreSQL 17")]
    subgraph InngestZone["Inngest Cloud"]
        I["executeWorkflow"]
        J["Step Executor"]
    end
    subgraph ExtSvc["External Services"]
        L["AI Providers"]
        M["OAuth Providers"]
        N["Polar.sh"]
        O["Sentry"]
    end

    B -->|"tRPC HTTP"| E
    G -->|"Prisma query"| PG
    E -->|"inngest.send()"| I
    I -->|"HTTP callback"| D
    J -->|"AI SDK calls"| L
    F -->|"OAuth redirects"| M
    N -->|"webhook delivery"| D
    D -->|"error events"| O
    C -->|"Realtime subscribe"| I
```

The principal technology stack components are:

| Layer | Technology | Purpose |
|---|---|---|
| Frontend framework | Next.js 16 App Router + React 19 | Server and client rendering, routing |
| Canvas editor | React Flow (@xyflow/react) [6] | Infinite node-based graph canvas |
| Client state | Jotai [17] | Atom-based editor state |
| API | tRPC v11 [2] + TanStack Query v5 [10] | End-to-end typesafe procedures |
| ORM | Prisma v6 [3] | PostgreSQL data access |
| Auth | Better Auth [7] | Self-hosted session-based auth |
| Background execution | Inngest v4 [5] | Durable, retryable workflow jobs |
| Billing | Polar.sh [8] | Merchant of Record subscriptions |
| Observability | Sentry [9] | Error and performance tracking |
| Schema validation | Zod v4 [11] | Input validation and type inference |
| Templating | Handlebars.js [18] | User-facing variable substitution in node fields |
| Transport codec | superjson [12] | Rich type serialisation over tRPC |

---

## Repository Structure

The repository is a single Next.js monolith. Key directories and their responsibilities:

- **`app/`** — Next.js App Router pages and API routes. Sub-routes: `(auth)` (login, signup), `(dashboard)` (editor, rest), `api/` (tRPC, Better Auth, Inngest, Polar webhooks).
- **`components/`** — Shared React components. `react-flow/` contains base node and handle primitives; `ui/` contains the design-system component library.
- **`config/`** — Compile-time constants and node component mappings.
- **`features/`** — Feature-scoped modules: `auth`, `credentials`, `editor`, `executions`, `subscriptions`, `triggers`, `workflows`. Each module typically contains forms, hooks, and server-side utilities.
- **`inngest/`** — Inngest client, durable functions, step utilities, and realtime channels.
- **`lib/`** — Singleton infrastructure: database client, auth instance, encryption helpers, and environment validation.
- **`prisma/`** — Prisma schema and migrations.
- **`schemas/`** — Zod schemas shared between client and server.
- **`trpc/`** — tRPC initialisation, routers, middleware, and client/server providers.
- **`types/`** — Shared TypeScript interfaces for node executors, workflow context, and step tools.
- **`wiki/`** — Developer documentation (this file and the six dedicated wikis below).

---

## Core Data Model

The database contains nine tables split into two groups. The **auth group** (`user`, `session`, `account`, `verification`) is owned entirely by Better Auth and uses lowercase names. The **application group** (`Workflow`, `Node`, `Connection`, `Execution`, `Credential`) uses PascalCase names and is managed via Prisma migrations. The project uses the `pgvector/pgvector:pg17` Docker image [20], which bundles the pgvector extension for future vector/semantic search capabilities alongside the standard PostgreSQL 17 feature set.

The ER diagram below shows the five application tables and their relationships with the `user` auth root. The remaining three auth group tables (`session`, `account`, `verification`) are omitted; only `user` appears as the root foreign-key anchor.

```mermaid
erDiagram
    user {
        string id PK
        string email
    }
    Workflow {
        string id PK
        string name
    }
    Node {
        string id PK
        string type
    }
    Connection {
        string id PK
        string sourceNodeId FK
    }
    Execution {
        string id PK
        string status
    }
    Credential {
        string id PK
        string type
    }

    user ||--o{ Workflow : "owns"
    user ||--o{ Credential : "owns"
    Workflow ||--o{ Node : "contains"
    Workflow ||--o{ Connection : "contains"
    Workflow ||--o{ Execution : "records"
    Node ||--o{ Connection : "source"
    Node ||--o{ Connection : "target"
    Credential ||--o{ Node : "used by"
```

Three enums govern node taxonomy (`NodeType`, 11 values), credential providers (`CredentialType`: `OPENAI`, `ANTHROPIC`, `GEMINI`, `OPENROUTER`), and job state (`ExecutionStatus`: `RUNNING`, `SUCCESS`, `FAILED`). All cascading deletes propagate from `user` downwards; the `Credential → Node` foreign key is `SET NULL` so that deleting a credential does not destroy the nodes that referenced it.

→ *Deep-dive: [Database Design](database-design/database-design.md)*

---

## Authentication & Identity

Better Auth provides a self-hosted auth layer with no dependency on a third-party auth service. Three sign-in paths are supported:

- **Email/password** — credentials verified with scrypt; constant-time comparison and generic error messages prevent user enumeration.
- **GitHub OAuth** — OAuth 2.0 [15] Authorisation Code Flow with PKCE.
- **Google OAuth** — OpenID Connect [16] with PKCE.

Sessions are database-backed, delivered via an httpOnly `SameSite=Lax` cookie carrying an opaque token, and expire on a 7-day rolling basis. CSRF protection combines Content-Type checking, Origin validation, SameSite=Lax, and Fetch Metadata headers. Multiple providers may be linked to a single user account. On first sign-up, a Polar customer record is created automatically via a Better Auth lifecycle hook.

```mermaid
sequenceDiagram
    participant Br as Browser
    participant App as Next.js App
    participant GH as GitHub
    participant GG as Google
    participant DB as PostgreSQL

    Note over Br,DB: Email and Password
    Br->>App: POST /api/auth/sign-in
    App->>DB: SELECT user by email
    DB-->>App: User record
    App->>App: scrypt verify
    App->>DB: INSERT session
    App-->>Br: Set-Cookie (httpOnly, 7-day)

    Note over Br,DB: GitHub OAuth
    Br->>App: GET /api/auth/sign-in/github
    App-->>Br: Redirect to GitHub (PKCE)
    Br->>GH: Authorise
    GH-->>Br: Redirect to callback
    Br->>App: GET /api/auth/callback/github
    App->>DB: UPSERT account and session
    App-->>Br: Set-Cookie (httpOnly, 7-day)

    Note over Br,DB: Google OAuth - OpenID Connect
    Br->>App: GET /api/auth/sign-in/google
    App-->>Br: Redirect to Google (PKCE + OIDC)
    Br->>GG: Authorise
    GG-->>Br: Redirect to callback
    Br->>App: GET /api/auth/callback/google
    App->>DB: UPSERT account and session
    App-->>Br: Set-Cookie (httpOnly, 7-day)
```

→ *Deep-dive: [Authentication](authentication.md)*

---

## Data Access Layer

All client–server communication uses tRPC v11 [2], which generates a fully typesafe API surface without a separate schema definition step. Three routers expose 15 procedures in total:

| Router | Procedures |
|---|---|
| `workflowsRouter` | `create` *, `remove`, `update`, `updateName`, `execute`, `getOne`, `getMany` |
| `credentialsRouter` | `create` *, `remove`, `update`, `getOne`, `getMany`, `getByType` |
| `executionsRouter` | `getOne`, `getMany` |

\* Premium-gated.

Procedures are composed from three middleware tiers. The diagram below shows how a request traverses the chain:

```mermaid
flowchart LR
    Req["Incoming Request"]
    BP["baseProcedure"]
    PP["protectedProcedure"]
    PMP["premiumProcedure"]
    PH["Procedure Handler"]
    Prisma["Prisma"]
    Resp["Response"]
    U401["UNAUTHORIZED 401"]
    F403["FORBIDDEN 403"]

    Req --> BP
    BP --> PP
    PP -->|"No session"| U401
    PP -->|"Session valid"| PMP
    PMP -->|"No subscription"| F403
    PMP -->|"Subscription active"| PH
    PH --> Prisma
    Prisma --> Resp
```

tRPC is initialised with superjson [12] as the transport codec, enabling rich types (dates, Maps, Sets) to survive serialisation. The Next.js App Router integration uses `createHydrationHelpers` for SSR prefetching, so Server Components can pre-populate the TanStack Query [10] cache before the client hydrates.

→ *Deep-dive: [tRPC Data Access Layer](trpc-data-access-layer.md)*

---

## Workflow Execution Engine

Triggering a workflow always resolves to a single `sendWorkflowExecution()` call, regardless of source. This function calls `inngest.send()` with a CUID2 event ID for idempotency; Inngest [5] routes the event back to `/api/inngest` via an HTTP callback, invoking the `executeWorkflow` durable function.

```mermaid
flowchart TD
    MT["Manual Trigger"]
    GF["Google Form Webhook"]
    ST["Stripe Webhook"]
    Send["sendWorkflowExecution()"]
    IS["inngest.send() with CUID2"]
    IC["Inngest Cloud"]
    CB["HTTP callback to /api/inngest"]
    EW["executeWorkflow"]
    CE["create-execution step"]
    PW["prepare-workflow step"]
    TS["Topological sort"]
    FU["find-user-id step"]
    NEL["Node Executor Loop"]
    AI["AI nodes via step.ai.wrap()"]
    Other["HTTP and messaging via step.run()"]
    WC["WorkflowContext accumulation"]
    SUC["update-execution SUCCESS"]
    FAIL["onFailure FAILED"]
    RT["Realtime Channel"]
    BRW["Browser Canvas"]

    MT --> Send
    GF --> Send
    ST --> Send
    Send --> IS
    IS --> IC
    IC --> CB
    CB --> EW
    EW --> CE
    CE --> PW
    PW --> TS
    TS --> FU
    FU --> NEL
    NEL --> AI
    NEL --> Other
    AI --> WC
    Other --> WC
    WC -->|"All nodes complete"| SUC
    WC -->|"Any step throws"| FAIL
    SUC --> RT
    FAIL --> RT
    RT --> BRW
```

The executor registry maps each `NodeType` enum value to a typed executor function. AI nodes are wrapped in `step.ai.wrap()` to take advantage of Inngest's AI gateway caching and observability. All other nodes use `step.run()`. A `WorkflowContext` object accumulates each node's output keyed by node ID; downstream nodes reference prior outputs via Handlebars [18] template expressions in their configuration fields.

> **Note:** The Inngest Realtime channel infrastructure is currently scaffolded but non-operational. The `publish` function used in each node executor is a no-op placeholder. Real-time node status indicators on the canvas editor do not update during execution.

→ *Deep-dive: [Workflow & Editor Architecture](workflow-and-editor-architecture.md) · [Background Jobs](background-jobs.md)*

---

## Credential Management

API credentials (OpenAI, Anthropic, Gemini, and OpenRouter keys) are encrypted before being written to the database and are never decrypted in tRPC handlers or sent to the browser. The encryption scheme is AES-256-GCM [13] using the `cryptr` [19] library, with key material derived via PBKDF2-SHA512 [14] at 100,000 iterations with a fresh 64-byte salt per operation.

The wire format stored in the database column is:

```
salt[64 B] | IV[16 B] | auth-tag[16 B] | ciphertext[N B]  (hex-encoded)
```

Decryption occurs exclusively inside the Inngest step executor, at the moment an AI node is about to make an external API call. Plaintext is never persisted to the database or emitted in logs.

→ *Deep-dive: [Credential Encryption](credential-encryption.md)*

---

## Billing & Subscription Gating

Polar.sh [8] acts as Merchant of Record; no billing or subscription tables exist in the application database.

| Aspect | Detail |
|---|---|
| Integration | `@polar-sh/better-auth` plugin routes checkout and webhooks through `/api/auth/*` |
| Gated operations | `workflows.create`, `credentials.create` (via `premiumProcedure`) |
| Subscription check | Live Polar API query inside `premiumProcedure` middleware on every call |
| On failure | tRPC throws `FORBIDDEN`; client displays the upgrade modal |
| Feature toggle | `NEXT_PUBLIC_ENABLE_POLAR=false` bypasses `premiumProcedure` entirely |
| Sign-up hook | Better Auth lifecycle hook creates a Polar customer record on first registration |

→ *Deep-dive: [Polar Payments](polar-payments.md)*

---

## Observability

Sentry [9] is initialised across three separate runtimes — Node.js server, browser, and Edge — each with its own configuration file (`sentry.server.config.ts`, `instrumentation-client.ts`, `sentry.edge.config.ts`). This ensures errors originating from API routes, client-side React components, and Edge middleware are all captured and attributed correctly.

The Inngest Dev Server (default port 8288) provides step-level execution logs, retry history, and run timelines during local development. Each step within `executeWorkflow` is individually observable, making it straightforward to identify which node in a workflow caused a failure without instrumenting application code directly.

---

## Key Architectural Decisions

- **Durable execution via Inngest rather than a custom queue worker.** Inngest provides retries, step-level checkpointing, and an AI gateway out of the box, removing the need to build and operate a job queue, retry scheduler, and observability dashboard separately. The trade-off is an external dependency and a mandatory HTTP-callback loop in all environments, including local development via the Inngest Dev Server.

- **tRPC over REST or GraphQL.** With a TypeScript monolith, tRPC eliminates the need for a separate API contract layer. Changes to a procedure's input or output schema surface immediately as compile-time errors on the client without a code-generation step. The superjson codec extends this benefit to rich JavaScript types that plain JSON cannot represent, such as `Date` objects and `Map` instances. The trade-off is that the API surface is only directly consumable by TypeScript clients; non-TypeScript consumers would require a separate REST or GraphQL layer.

- **Self-hosted auth via Better Auth.** Keeping auth in-process avoids per-seat costs and external service dependencies at the cost of owning the session store and credential management. Better Auth's plugin architecture allows Polar customer creation to be wired directly into the sign-up lifecycle, keeping that logic co-located with the rest of the auth configuration rather than spread across multiple services.

---

## References

1. [Next.js App Router][1]
2. [tRPC][2]
3. [Prisma ORM][3]
4. [PostgreSQL 17][4]
5. [Inngest][5]
6. [React Flow (@xyflow/react)][6]
7. [Better Auth][7]
8. [Polar.sh][8]
9. [Sentry for Next.js][9]
10. [TanStack Query v5][10]
11. [Zod][11]
12. [superjson][12]
13. [AES-256-GCM (NIST SP 800-38D)][13]
14. [PBKDF2 (NIST SP 800-132)][14]
15. [OAuth 2.0 (RFC 6749)][15]
16. [OpenID Connect Core 1.0][16]
17. [Jotai][17]
18. [Handlebars.js][18]
19. [cryptr][19]
20. [pgvector][20]

[1]: https://nextjs.org/docs/app
[2]: https://trpc.io/docs
[3]: https://www.prisma.io/docs
[4]: https://www.postgresql.org/docs/17/
[5]: https://www.inngest.com/docs
[6]: https://reactflow.dev/docs
[7]: https://www.better-auth.com/docs
[8]: https://docs.polar.sh
[9]: https://docs.sentry.io/platforms/javascript/guides/nextjs/
[10]: https://tanstack.com/query/latest/docs
[11]: https://zod.dev
[12]: https://github.com/blitz-js/superjson
[13]: https://csrc.nist.gov/publications/detail/sp/800-38d/final
[14]: https://csrc.nist.gov/publications/detail/sp/800-132/final
[15]: https://www.rfc-editor.org/rfc/rfc6749
[16]: https://openid.net/specs/openid-connect-core-1_0.html
[17]: https://jotai.org/docs
[18]: https://handlebarsjs.com/guide/
[19]: https://github.com/MauriceButler/cryptr
[20]: https://hub.docker.com/r/pgvector/pgvector
