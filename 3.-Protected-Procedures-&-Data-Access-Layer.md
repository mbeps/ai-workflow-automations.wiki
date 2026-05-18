# Overview

**Scope:** This document covers the full tRPC data access layer for the `ai-workflow-automations` Next.js application — initialisation, middleware, transport, server-side infrastructure, client setup, all 15 procedures, and the patterns used to call them.

The application uses **tRPC (TypeScript Remote Procedure Call) v11** as its sole data access layer between Next.js Server and Client Components. Every database operation goes through a typed tRPC procedure; there is no REST API and no GraphQL layer. Prisma is called exclusively from within tRPC routers — never from page components directly.

Key design decisions:

- **Zero public procedures.** All 15 procedures require at minimum an authenticated session. There is no unauthenticated surface area.
- **Two auth tiers.** A `protectedProcedure` checks for a valid session; a `premiumProcedure` additionally verifies an active Polar.sh subscription.
- **Ownership-scoped queries.** Every Prisma query is filtered by `userId: ctx.auth.user.id` extracted from the verified session, preventing horizontal privilege escalation.
- **Streaming SSR (Server-Side Rendering).** The query client is configured to dehydrate pending queries, so data fetched in Server Components streams to the client without a second HTTP round-trip.
- **superjson transport.** All procedure inputs and outputs are serialised with superjson, enabling Date, Map, Set, and BigInt values across the server–client boundary without manual conversion.

---

# Technology Stack

| Package | Version | Role |
|---|---|---|
| `@trpc/server` | ^11.17.0 | Router, procedures, middleware, fetch adapter |
| `@trpc/client` | ^11.17.0 | `httpBatchLink`, client-side transport |
| `@trpc/tanstack-react-query` | ^11.17.0 | `createTRPCContext`, `createTRPCOptionsProxy`, hook integration |
| `next` | ^16.2.6 | App Router, Server Components, Turbopack |
| `react` | ^19.2.6 | `cache()` for request deduplication |
| `@tanstack/react-query` | ^5.100.10 | `QueryClient`, `useSuspenseQuery`, `useQuery`, `useMutation` |
| `zod` | ^4.4.3 | Input schema validation |
| `superjson` | ^2.2.6 | Extended JSON serialisation |
| `prisma` / `@prisma/client` | ^6.19.3 | ORM (Object-Relational Mapper), database access |
| `better-auth` | ^1.6.11 | Session management |
| `@polar-sh/better-auth` | ^1.8.4 | Polar.sh billing integration |
| `@polar-sh/sdk` | ^0.47.1 | Customer subscription state |
| `inngest` | ^4.4.0 | Background job dispatch |

---

# Architecture Overview

The diagram below shows the full request lifecycle — from a Server Component initiating a prefetch through to the database, and back to a Client Component via the hydration boundary.

```mermaid
flowchart TD
    SC["Server Component\n(page.tsx)"]
    PF["prefetch helper\nfeatures/*/server/prefetch.ts"]
    PROXY["createTRPCOptionsProxy\ntrpc/server.tsx"]
    QC["QueryClient (server)\ngetQueryClient()"]
    HC["HydrateClient\n(HydrationBoundary)"]
    CC["Client Component\n(useSuspenseQuery / useMutation)"]
    HOOK["useTRPC()\ntrpc/client.tsx"]
    LINK["httpBatchLink\n/api/trpc"]
    HANDLER["fetchRequestHandler\napp/api/trpc/[trpc]/route.ts"]
    MW["Middleware Chain\nprotectedProcedure / premiumProcedure"]
    AUTH["better-auth\nauth.api.getSession()"]
    POLAR["Polar.sh SDK\ncustomers.getStateExternal()"]
    PROC["Procedure Handler\n(query / mutation)"]
    PRISMA["Prisma Client\n(scoped by userId)"]

    SC --> PF
    PF --> PROXY
    PROXY --> QC
    QC --> HC
    HC --> CC
    CC --> HOOK
    HOOK --> LINK
    LINK --> HANDLER
    HANDLER --> MW
    MW --> AUTH
    AUTH -->|"session OK"| MW
    MW -->|"premium gate"| POLAR
    POLAR -->|"subscription OK"| PROC
    MW -->|"protected only"| PROC
    PROC --> PRISMA
    PRISMA -->|"result"| PROC
    PROC -->|"serialised via superjson"| HANDLER
    HANDLER -->|"HTTP response"| LINK

    style SC fill:#1e3a5f,color:#fff
    style CC fill:#1e3a5f,color:#fff
    style HANDLER fill:#3a3a5f,color:#fff
    style PRISMA fill:#2d4a2d,color:#fff
    style AUTH fill:#5f3a1e,color:#fff
    style POLAR fill:#5f3a1e,color:#fff
```

---

# Initialisation (`trpc/init.ts`)

## Context Factory

```ts
// trpc/init.ts
export const createTRPCContext = cache(async () => {
  return { userId: "user_123" };
});
```

The base context is a minimal stub. The stub `userId` is never used directly in procedures — it is present only to satisfy the TypeScript context type. All real authentication data is injected by middleware into a richer context shape before any procedure handler executes.

`React.cache()` wraps the factory so that the same context object is returned for all tRPC calls made within a single React render pass (i.e., a single incoming request). This prevents redundant session lookups when multiple procedures are called from the same Server Component tree.

## Procedure Tiers

Three procedure builders are exported, each representing a distinct authorisation level:

| Export | Middleware Applied | Throws | Context after middleware |
|---|---|---|---|
| `baseProcedure` | None | — | `{ userId: "user_123" }` (stub) |
| `protectedProcedure` | `auth.api.getSession({ headers })` | `UNAUTHORIZED` (HTTP 401) if no session | `+ auth: Session` |
| `premiumProcedure` | Extends `protectedProcedure`; calls `polarClient.customers.getStateExternal` | `FORBIDDEN` (HTTP 403) if no active subscription | `+ auth: Session, customer: CustomerState` |

`baseProcedure` is exported but not used in any current router — it exists for genuinely public endpoints if required in future. All 15 live procedures use `protectedProcedure` or `premiumProcedure`.

Also exported from `trpc/init.ts`:
- `createTRPCRouter` — creates a sub-router from a record of procedures
- `createCallerFactory` — creates a reusable factory for in-process procedure calls with a given context

---

# Middleware Chain

## `protectedProcedure`

```ts
export const protectedProcedure = baseProcedure.use(async ({ ctx, next }) => {
  const session = await auth.api.getSession({
    headers: await headers(),
  });

  if (!session) {
    throw new TRPCError({
      code: "UNAUTHORIZED",
      message: "Unathorized",
    });
  }

  return next({ ctx: { ...ctx, auth: session } });
});
```

The middleware calls `better-auth`'s `getSession` with the current request headers, which validates the session cookie or bearer token. On success, the session is merged into the context via `next({ ctx: { ...ctx, auth: session } })`. tRPC's builder pattern shallow-merges the new context onto the existing one, so subsequent middleware and the procedure handler both receive the full enriched context.

## `premiumProcedure`

```ts
export const premiumProcedure = protectedProcedure.use(
  async ({ ctx, next }) => {
    if (env.NEXT_PUBLIC_ENABLE_POLAR !== "true") {
      return next({ ctx: { ...ctx, customer: null } });
    }

    const customer = await polarClient.customers.getStateExternal({
      externalId: ctx.auth.user.id,
    });

    if (
      !customer.activeSubscriptions ||
      customer.activeSubscriptions.length === 0
    ) {
      throw new TRPCError({
        code: "FORBIDDEN",
        message: "Active subscription required",
      });
    }

    return next({ ctx: { ...ctx, customer } });
  },
);
```

`premiumProcedure` stacks on top of `protectedProcedure`. By the time the premium middleware runs, `ctx.auth` is guaranteed to be present (the UNAUTHORIZED check has already passed). When `NEXT_PUBLIC_ENABLE_POLAR` is not `"true"`, the billing check is bypassed and `customer: null` is injected — this allows local development without a Polar.sh connection.

## TRPCError HTTP Code Mapping

| `TRPCError` code | HTTP Status | When thrown |
|---|---|---|
| `UNAUTHORIZED` | 401 | No valid session found by `protectedProcedure` |
| `FORBIDDEN` | 403 | Valid session but no active subscription in `premiumProcedure` |

---

# Data Transport

## HTTP Endpoint

```ts
// app/api/trpc/[trpc]/route.ts
const handler = (req: Request) =>
  fetchRequestHandler({
    endpoint: "/api/trpc",
    req,
    router: appRouter,
    createContext: createTRPCContext,
  });

export { handler as GET, handler as POST };
```

`fetchRequestHandler` from `@trpc/server/adapters/fetch` processes requests using the Web Fetch API. This adapter is compatible with both the Node.js runtime and the Edge runtime. A single dynamic route at `/api/trpc/[trpc]` handles all procedures:

- **GET** — used for queries; the procedure input is URL-encoded into the query string
- **POST** — used for mutations; the input is in the request body

No custom error formatter or CORS headers are configured at this level.

## Batching & Serialisation

The client uses `httpBatchLink`, which automatically combines multiple procedure calls made within the same JavaScript microtask tick into a single HTTP request. Responses are split back out client-side.

All inputs and outputs are serialised with **superjson**, configured as the transformer in both `initTRPC.create({ transformer: superjson })` and the client-side `httpBatchLink`. superjson extends standard JSON to support:

- `Date` (round-trips as a real Date object, not a string)
- `Map`, `Set`
- `BigInt`
- `RegExp`, `Error`, `URL`

## URL Resolution

```ts
// trpc/client.tsx
function getUrl() {
  const base = (() => {
    if (typeof window !== "undefined") return "";
    if (env.VERCEL_URL) return `https://${env.VERCEL_URL}`;
    return "http://localhost:3000";
  })();
  return `${base}/api/trpc`;
}
```

| Environment | Resolved URL |
|---|---|
| Browser | `/api/trpc` (relative, same origin) |
| Vercel server-side | `https://${VERCEL_URL}/api/trpc` |
| Local server-side | `http://localhost:3000/api/trpc` |

---

# Server-Side Query Infrastructure

## Query Client Factory

```ts
// trpc/query-client.ts
export function makeQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: {
        staleTime: 30 * 1000,
      },
      dehydrate: {
        serializeData: superjson.serialize,
        shouldDehydrateQuery: (query) =>
          defaultShouldDehydrateQuery(query) || query.state.status === "pending",
      },
      hydrate: {
        deserializeData: superjson.deserialize,
      },
    },
  });
}
```

Key settings:

- **30-second stale time** — data fetched on the server is considered fresh for 30 seconds on the client, preventing immediate background refetches after hydration.
- **`shouldDehydrateQuery` includes `pending`** — see [Streaming SSR](#streaming-ssr--dehydration) below.
- **superjson serialise/deserialise** — ensures Dates and other extended types survive the server-to-client dehydration boundary without becoming plain strings.

## `createTRPCOptionsProxy` (`trpc/server.tsx`)

```ts
// trpc/server.tsx  (server-only)
export const getQueryClient = cache(makeQueryClient);

export const trpc = createTRPCOptionsProxy({
  router: appRouter,
  ctx: createTRPCContext,
  queryClient: getQueryClient,
});

export function prefetch<T extends ReturnType<TRPCQueryOptions<any>>>(
  queryOptions: T,
) {
  const queryClient = getQueryClient();
  if (queryOptions.queryKey[1]?.type === "infinite") {
    void queryClient.prefetchInfiniteQuery(queryOptions as any);
  } else {
    void queryClient.prefetchQuery(queryOptions);
  }
}

export function HydrateClient(props: { children: React.ReactNode }) {
  const queryClient = getQueryClient();
  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      {props.children}
    </HydrationBoundary>
  );
}

export const caller = appRouter.createCaller(createTRPCContext);
```

`getQueryClient` is wrapped in `React.cache()` so the same `QueryClient` instance is reused for all prefetches within a single request. This is essential — `HydrateClient` dehydrates this same instance, so all prefetched data is included in the initial HTML payload.

`createTRPCOptionsProxy` does **not** execute procedures. It generates TanStack Query config objects — `queryOptions`, `mutationOptions`, `queryKey` — that can be passed directly to TanStack Query hooks or used with `prefetchQuery`. No HTTP round-trip occurs on the server; procedures are called in-process.

`caller` is available for in-process procedure calls but is not currently used in production code.

## Streaming SSR & Dehydration

Including `status === "pending"` in `shouldDehydrateQuery` enables the TanStack Query v5 streaming SSR pattern (available since v5.40.0):

1. A Server Component calls `prefetch(trpc.workflows.getMany.queryOptions(params))` — this starts the Prisma query but does **not** await it.
2. The pending query is dehydrated into the `HydrationBoundary` state.
3. On the client, `useSuspenseQuery` receives the pending entry and suspends the Client Component.
4. When the server-side Prisma query resolves, React streams the resolved data to the client.
5. The Client Component unsuspends and renders with data — no second HTTP request to `/api/trpc` is made.

This means first-paint data arrives via the HTML stream, not a subsequent fetch.

---

# Client Provider Setup

```tsx
// trpc/client.tsx
const { TRPCProvider, useTRPC } = createTRPCContext<AppRouter>();

export function TRPCReactProvider({ children }: { children: React.ReactNode }) {
  const queryClient = getQueryClient();

  const [trpcClient] = useState(() =>
    createTRPCClient<AppRouter>({
      links: [
        httpBatchLink({
          transformer: superjson,
          url: getUrl(),
        }),
      ],
    }),
  );

  return (
    <QueryClientProvider client={queryClient}>
      <TRPCProvider trpcClient={trpcClient} queryClient={queryClient}>
        {children}
      </TRPCProvider>
    </QueryClientProvider>
  );
}

export { useTRPC };
```

Design points:

- `browserQueryClient` is a module-level singleton on the client side. This prevents a new `QueryClient` being created on every Suspense re-render, which would discard the cached data.
- `trpcClient` is initialised inside `useState` so it is stable across renders but created fresh once per mount.
- `TRPCReactProvider` is mounted at the root layout (`app/layout.tsx`), wrapping the entire application.
- `useTRPC()` is the sole entry point for Client Components to access the typed procedure proxy.

---

# Router Structure & Domain Decomposition

```mermaid
graph TD
    APP["appRouter\ntrpc/routers/_app.ts"]

    WF["workflowsRouter\nfeatures/workflows/server/routers.ts"]
    CR["credentialsRouter\nfeatures/credentials/server/routers.ts"]
    EX["executionsRouter\nfeatures/executions/server/routers.ts"]

    APP --> WF
    APP --> CR
    APP --> EX

    WF --> W1["create (premium mutation)"]
    WF --> W2["remove (protected mutation)"]
    WF --> W3["update (protected mutation)"]
    WF --> W4["updateName (protected mutation)"]
    WF --> W5["execute (protected mutation)"]
    WF --> W6["getOne (protected query)"]
    WF --> W7["getMany (protected query)"]

    CR --> C1["create (premium mutation)"]
    CR --> C2["remove (protected mutation)"]
    CR --> C3["update (protected mutation)"]
    CR --> C4["getOne (protected query)"]
    CR --> C5["getMany (protected query)"]
    CR --> C6["getByType (protected query)"]

    EX --> E1["getOne (protected query)"]
    EX --> E2["getMany (protected query)"]

    style APP fill:#1e3a5f,color:#fff
    style WF fill:#2d4a2d,color:#fff
    style CR fill:#3a2d4a,color:#fff
    style EX fill:#4a2d2d,color:#fff
```

Each domain router lives in `features/<domain>/server/routers.ts`, co-located with its prefetch helpers and Zod schemas. The `appRouter` in `trpc/routers/_app.ts` composes them under namespaced keys:

```ts
export const appRouter = createTRPCRouter({
  workflows:   workflowsRouter,
  credentials: credentialsRouter,
  executions:  executionsRouter,
});

export type AppRouter = typeof appRouter;
```

`AppRouter` is the single exported type used to type the client proxy (`createTRPCContext<AppRouter>()`) and any direct callers.

---

# Procedure Reference

## Workflows Router

Source: `features/workflows/server/routers.ts`  
Schemas: `schemas/workflows/workflow-router-schemas.ts`

| Procedure | Kind | Auth | Input | Notable Behaviour |
|---|---|---|---|---|
| `workflows.create` | mutation | **premium** | _(none)_ | Auto-generates a slug name; seeds one INITIAL node at position `(0, 0)` |
| `workflows.remove` | mutation | protected | `{ id: string }` | Scoped to `userId` |
| `workflows.update` | mutation | protected | `{ id, nodes[], edges[] }` | Runs `prisma.$transaction`: deletes all nodes/connections then recreates from input; updates `updatedAt` |
| `workflows.updateName` | mutation | protected | `{ id, name: string (min 1) }` | Patch-style — only the name field |
| `workflows.execute` | mutation | protected | `{ id: string }` | Dispatches to Inngest via `sendWorkflowExecution()`; does not run synchronously |
| `workflows.getOne` | query | protected | `{ id: string }` | Transforms Prisma `Node`/`Connection` → React Flow `Node`/`Edge` server-side |
| `workflows.getMany` | query | protected | `{ page, pageSize (1–100, default 5), search }` | Case-insensitive name search; ordered by `updatedAt` desc; returns paginated response |

The `update` procedure uses `prisma.$transaction` to ensure atomicity — if any step fails, the entire update is rolled back and the workflow remains in its previous state.

The `execute` procedure dispatches a background job and returns immediately. Execution state is tracked separately via the `executions` router.

## Credentials Router

Source: `features/credentials/server/routers.ts`  
Schemas: `schemas/credentials/credential-router-schemas.ts`

| Procedure | Kind | Auth | Input | Notable Behaviour |
|---|---|---|---|---|
| `credentials.create` | mutation | **premium** | `{ name, type: CredentialType, value }` | Calls `encrypt(value)` before writing to the database |
| `credentials.remove` | mutation | protected | `{ id }` | Scoped to `userId` |
| `credentials.update` | mutation | protected | `{ id, name, type, value }` | Re-encrypts `value` on every update |
| `credentials.getOne` | query | protected | `{ id }` | Uses `findUniqueOrThrow` — throws a tRPC error if not found or not owned by caller |
| `credentials.getMany` | query | protected | `{ page, pageSize, search }` | Case-insensitive name search; ordered by `updatedAt` desc |
| `credentials.getByType` | query | protected | `{ type: CredentialType }` | No pagination; filters by the Prisma `CredentialType` enum |

**Important:** credential values are encrypted at rest using `encrypt()` from `@/lib/encryption`. Reads return the encrypted ciphertext — credentials are effectively write-only in cleartext. Callers that need to use a credential value must decrypt it server-side (e.g., within an Inngest background job); they should never be sent to the client.

## Executions Router

Source: `features/executions/server/routers.ts`  
Schemas: `schemas/executions/execution-router-schemas.ts`

| Procedure | Kind | Auth | Input | Notable Behaviour |
|---|---|---|---|---|
| `executions.getOne` | query | protected | `{ id }` | Ownership checked via relation: `where: { workflow: { userId } }` |
| `executions.getMany` | query | protected | `{ page, pageSize }` | No search field; ordered by `startedAt` desc; includes `workflow: { id, name }` |

The `Execution` model has no direct `userId` column. Ownership is enforced through the `Workflow` relation — a query for an execution only succeeds if the linked workflow belongs to the requesting user. All writes to `Execution` records are performed by Inngest background jobs, not through tRPC mutations.

## Shared Pagination Contract

All `getMany` procedures return the same pagination envelope:

```ts
type PaginatedResponse<T> = {
  items:           T[];
  page:            number;
  pageSize:        number;
  totalCount:      number;
  totalPages:      number;
  hasNextPage:     boolean;
  hasPreviousPage: boolean;
};
```

The `items` and `totalCount` are fetched concurrently via `Promise.all([findMany(...), count(...)])` to avoid sequential round-trips. Default and maximum values are defined in `config/constants.ts`:

| Constant | Value |
|---|---|
| Default page | 1 |
| Default page size | 5 |
| Maximum page size | 100 |

---

# Input Validation

All procedure inputs are validated with **Zod v4** schemas, co-located in `schemas/<domain>/` directories.

| Schema file | Exports |
|---|---|
| `schemas/workflows/workflow-router-schemas.ts` | `workflowIdSchema`, `workflowUpdateSchema`, `workflowUpdateNameSchema`, `workflowGetManySchema` |
| `schemas/credentials/credential-router-schemas.ts` | Credential create/update/id/getMany schemas |
| `schemas/executions/execution-router-schemas.ts` | Execution id/getMany schemas |

Example — `workflowUpdateSchema` node shape:

```ts
z.object({
  id:       z.string(),
  type:     z.string().optional(),
  position: z.object({ x: z.number(), y: z.number() }),
  data:     z.record(z.unknown()).optional(),
})
```

tRPC validates input against the Zod schema before the middleware chain runs. An invalid input returns a `BAD_REQUEST` (HTTP 400) error with Zod's structured validation messages.

---

# Authorisation & Data Scoping

All procedures enforce ownership-based authorisation — every Prisma query includes the `userId` from the verified session context:

```ts
// Example from workflowsRouter
const workflow = await prisma.workflow.findUnique({
  where: {
    id:     input.id,
    userId: ctx.auth.user.id,  // ← ownership scope
  },
});
```

This pattern means that even if an attacker supplies a valid `id` belonging to another user, the query returns `null` rather than the other user's record. The `userId` is never taken from the request input — it is always sourced from `ctx.auth.user.id` set by the `protectedProcedure` middleware.

For `executions`, where the model has no direct `userId`, ownership is enforced via the relation:

```ts
where: {
  id: input.id,
  workflow: { userId: ctx.auth.user.id },
}
```

**Complete procedure security matrix:**

| Procedure | Min Auth | Premium? |
|---|---|---|
| `workflows.create` | session | ✅ |
| `workflows.remove` | session | — |
| `workflows.update` | session | — |
| `workflows.updateName` | session | — |
| `workflows.execute` | session | — |
| `workflows.getOne` | session | — |
| `workflows.getMany` | session | — |
| `credentials.create` | session | ✅ |
| `credentials.remove` | session | — |
| `credentials.update` | session | — |
| `credentials.getOne` | session | — |
| `credentials.getMany` | session | — |
| `credentials.getByType` | session | — |
| `executions.getOne` | session | — |
| `executions.getMany` | session | — |

**Total: 15 procedures — 0 public, 13 protected, 2 premium-gated. No subscriptions procedures.**

---

# Server Component Prefetch Pattern

Feature-level prefetch helpers in `features/*/server/prefetch.ts` wrap the `prefetch` utility from `trpc/server.tsx`:

```ts
// features/workflows/server/prefetch.ts
export const prefetchWorkflows = (params: WorkflowGetManyInput) =>
  prefetch(trpc.workflows.getMany.queryOptions(params));

export const prefetchWorkflow = (id: string) =>
  prefetch(trpc.workflows.getOne.queryOptions({ id }));
```

Usage in a Server Component page:

```tsx
// app/(dashboard)/(rest)/workflows/page.tsx  — Server Component
export default async function WorkflowsPage({
  searchParams,
}: {
  searchParams: WorkflowSearchParams;
}) {
  await requireAuth();  // redirects unauthenticated users before any data access

  prefetchWorkflows({   // fire-and-forget — no await
    page:     searchParams.page ?? 1,
    pageSize: searchParams.pageSize ?? 5,
    search:   searchParams.search,
  });

  return (
    <HydrateClient>
      <ErrorBoundary fallback={<WorkflowsError />}>
        <Suspense fallback={<WorkflowsLoading />}>
          <WorkflowsList />   {/* Client Component — uses useSuspenseQuery */}
        </Suspense>
      </ErrorBoundary>
    </HydrateClient>
  );
}
```

Key points:

- `requireAuth()` runs first, before any prefetch, to redirect unauthenticated users at the page level.
- Prefetches are **not awaited** — they start the database query in parallel with the rest of the Server Component render.
- `HydrateClient` ships the dehydrated query state (including the pending promise) to the client in the HTML stream.
- The `<Suspense>` boundary shows `<WorkflowsLoading />` while the data resolves; once it does, React streams the resolved HTML.

---

# Client Component Hook Patterns

All Client Components obtain the typed procedure proxy via `useTRPC()` and pass the resulting `queryOptions` or `mutationOptions` to standard TanStack Query hooks.

## Suspense Queries

The primary pattern for route-level data fetching. `useSuspenseQuery` suspends the component while data loads, integrating with the `<Suspense>` boundary above it:

```ts
// features/workflows/components/workflows-list.tsx  — Client Component
const trpc = useTRPC();
const queryClient = useQueryClient();

const { data } = useSuspenseQuery(
  trpc.workflows.getMany.queryOptions({ page, pageSize, search }),
);
// data.items, data.totalCount etc. are fully typed
```

If the query was prefetched on the server, `useSuspenseQuery` finds the hydrated data immediately and does not suspend. If it was not prefetched, it fires an HTTP request to `/api/trpc` and suspends until the response arrives.

## Regular Queries

`useQuery` does not suspend. It is used only where the caller explicitly opts out of Suspense-based loading — currently only in `useCredentialsByType`:

```ts
const trpc = useTRPC();
const { data, isLoading } = useQuery(
  trpc.credentials.getByType.queryOptions({ type }),
);
```

Use `useSuspenseQuery` by default; reach for `useQuery` only when you need to render something while the query is in-flight without a Suspense boundary.

## Mutations

```ts
const trpc = useTRPC();
const queryClient = useQueryClient();

const createWorkflow = useMutation(
  trpc.workflows.create.mutationOptions({
    onSuccess: (data) => {
      toast.success(`Workflow "${data.name}" created`);
      queryClient.invalidateQueries(
        trpc.workflows.getMany.queryOptions({}),
      );
    },
    onError: (error) => toast.error(error.message),
  }),
);

// Trigger:
createWorkflow.mutate();
```

The `onError` handler receives a typed `TRPCClientError` — `error.message` contains the human-readable message from the server-side `TRPCError`.

For premium-gated mutations (e.g., `workflows.create`, `credentials.create`), the `onError` handler calls `handleError(error)` from the `useUpgradeModal()` hook instead of a toast — this opens the subscription upgrade modal when a `FORBIDDEN` error is received.

## Cache Invalidation

Two invalidation patterns are used:

**Exact key** — `queryOptions({})` generates an exact query key scoped to the given input. Passing empty input `{}` invalidates only the cached call with those exact parameters. Used after list-modifying mutations (create, remove) to invalidate the default list:

```ts
queryClient.invalidateQueries(trpc.workflows.getMany.queryOptions({}));
```

**Filter key** — `queryFilter` generates a prefix-based filter object that matches all cached calls to a procedure, regardless of input parameters. Used after detail-modifying mutations (update, updateName) to invalidate a specific record:

```ts
queryClient.invalidateQueries(trpc.workflows.getOne.queryFilter({ id }));
```

To invalidate all variants of `getMany` (every page/search combination), use `trpc.workflows.getMany.queryFilter({})` instead of `queryOptions` — `queryFilter` performs prefix matching while `queryOptions` produces an exact key match.

---

# Error Handling

| Layer | Mechanism | Detail |
|---|---|---|
| Page-level auth | `requireAuth()` | Called at the top of every page Server Component; redirects to `/login` if unauthenticated |
| Procedure auth | `protectedProcedure` middleware | Throws `UNAUTHORIZED` (HTTP 401) if session is missing |
| Premium gate | `premiumProcedure` middleware | Throws `FORBIDDEN` (HTTP 403) if no active subscription |
| Render errors | `<ErrorBoundary>` from `react-error-boundary` | Wraps every page's async data subtree; catches errors thrown by `useSuspenseQuery` |
| Mutation errors | `onError` callback | Every mutation hook handles `onError` — displays a `toast.error(error.message)` |
| Premium mutation errors | `handleError(error)` from `useUpgradeModal()` | Intercepts `FORBIDDEN` errors on premium mutations; opens upgrade modal instead of error toast |
| Not found | `findUniqueOrThrow` in `getOne` procedures | Throws a tRPC-wrapped Prisma error if the record does not exist or is not owned by the caller |

The error boundary / toast split follows a clear principle: **recoverable data errors** (not found, validation failure) surface as toasts; **page-level render failures** (network error during SSR, unexpected exception) surface as the error boundary fallback UI.

---

# References

1. [tRPC v11 — Middlewares](https://trpc.io/docs/server/middlewares)
2. [tRPC v11 — Define Procedures](https://trpc.io/docs/server/procedures)
3. [tRPC v11 — Error Handling](https://trpc.io/docs/server/error-handling)
4. [tRPC v11 — Context](https://trpc.io/docs/server/context)
5. [tRPC v11 — Data Transformers](https://trpc.io/docs/server/data-transformers)
6. [tRPC v11 — Server-Side Calls](https://trpc.io/docs/server/server-side-calls)
7. [tRPC v11 — TanStack React Query Setup](https://trpc.io/docs/client/tanstack-react-query/setup)
8. [tRPC v11 — Server Components (`createTRPCOptionsProxy`)](https://trpc.io/docs/client/tanstack-react-query/server-components)
9. [tRPC v11 — Fetch Adapter](https://trpc.io/docs/server/adapters/fetch)
10. [tRPC v11 — HTTP Batch Link](https://trpc.io/docs/client/links/httpBatchLink)
11. [tRPC v11 — Authorization](https://trpc.io/docs/server/authorization)
12. [tRPC v11 — Define Routers](https://trpc.io/docs/server/routers)
13. [TanStack Query v5 — Advanced Server Rendering](https://tanstack.com/query/latest/docs/framework/react/guides/advanced-ssr)
14. [TanStack Query v5 — `useSuspenseQuery`](https://tanstack.com/query/latest/docs/framework/react/reference/useSuspenseQuery)
15. [superjson GitHub](https://github.com/flightcontrolhq/superjson)
16. [React 19 — `cache()`](https://react.dev/reference/react/cache)
17. [Zod v4](https://zod.dev/v4)
18. [Prisma — Transactions](https://www.prisma.io/docs/orm/prisma-client/queries/transactions)
19. [better-auth — Session Management](https://better-auth.com/docs/concepts/session-management)