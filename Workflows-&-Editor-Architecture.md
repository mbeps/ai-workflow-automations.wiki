#  Overview

This application is a visual AI workflow automation platform built on Next.js. Users compose workflows on an infinite canvas by connecting nodes — triggers, AI models, HTTP requests, and communication services — into directed acyclic graphs. Workflows can be executed manually or triggered by external events (Google Forms, Stripe webhooks).

## Key Technologies

| Technology | Role |
|---|---|
| **React Flow** (`@xyflow/react`) | Interactive node-based canvas (pan, zoom, drag-and-drop) |
| **Inngest** | Durable, serverless workflow orchestration engine |
| **tRPC v11** | End-to-end type-safe API layer between client and server |
| **Jotai** | Atomic React state management (bridges canvas and save button) |
| **Handlebars.js** | Logic-lite templating for dynamic node config fields |
| **TanStack Query** | Server state caching and synchronisation (used via tRPC) |
| **Prisma + PostgreSQL** | Persistence layer for workflows, executions, and credentials |

---

#  System Architecture

```mermaid
graph TD
    subgraph Browser
        A[Editor Canvas\nReact Flow] -->|useUpdateWorkflow\ntRPC mutation| B[tRPC Client]
        A -->|Jotai editorAtom| C[EditorSaveButton]
        C --> B
        D[useNodeStatus\nInngest Realtime] -->|per-node status| A
    end

    subgraph Next.js Server
        B -->|HTTP| E[tRPC Router\n/api/trpc]
        E --> F[Prisma]
        E -->|sendWorkflowExecution| G[Inngest Event Bus]
        H[Webhook Routes\n/api/webhooks/*] -->|sendWorkflowExecution| G
    end

    subgraph Database
        F --> I[(PostgreSQL\nWorkflow / Node\nConnection / Execution\nCredential)]
    end

    subgraph Inngest Cloud
        G -->|HTTP callback| J[executeWorkflow Function]
        J --> K[Topological Sort]
        K --> L1[Trigger Executor]
        K --> L2[AI Executor\nAnthropic / Gemini\nOpenAI / OpenRouter]
        K --> L3[HTTP Executor]
        K --> L4[Discord / Slack\nExecutor]
        L2 -->|step.ai.wrap| M[AI Provider API]
        L3 -->|step.run| N[External HTTP API]
        L4 -->|step.run| O[Webhook URL]
        J -->|Realtime publish| D
    end
```

**Data flow summary:**
1. The browser canvas reads and writes workflow state via tRPC.
2. A trigger (manual click or inbound webhook) fires an Inngest event.
3. Inngest calls the Next.js server back over HTTP to execute each step durably.
4. Node executors accumulate results into a shared `WorkflowContext` object.
5. Real-time status updates flow back to the browser via Inngest Realtime channels.

---

#  Workflow Editor

## 3.1 Canvas & React Flow Configuration

**Entry points:**
- Page: `app/(dashboard)/(editor)/workflows/[workflowId]/page.tsx` — React Server Component; prefetches workflow data via tRPC before rendering.
- Editor component: `features/editor/components/editor.tsx` — mounts the `<ReactFlow>` canvas.

**React Flow configuration:**

```tsx
<ReactFlow
  nodeTypes={nodeComponents}   // custom node type registry
  onInit={setEditor}           // captures ReactFlowInstance into editorAtom
  snapToGrid={true}
  snapGrid={[10, 10]}          // 10 px grid snapping
  fitView={true}               // auto-zoom on load
  panOnScroll={true}
  panOnDrag={false}            // drag creates a selection box instead
  selectionOnDrag={true}
>
  <Background />
  <Controls />
  <MiniMap />
  <Panel position="top-right">
    <AddNodeButton />
  </Panel>
  {hasTrigger && (
    <Panel position="bottom-center">
      <ExecuteWorkflowButton />
    </Panel>
  )}
</ReactFlow>
```

`ExecuteWorkflowButton` is only rendered when a `MANUAL_TRIGGER` node is present on the canvas — this prevents accidental manual execution of webhook-triggered workflows.

No custom edge types are used; all connections use the default React Flow edges.

---

## 3.2 Node System

**Node type registration** is defined in `config/node-components.ts`, which maps each `NodeType` enum value to its React component. This object is passed directly to the `nodeTypes` prop on `<ReactFlow>`.

```ts
// config/node-components.ts (simplified)
export const nodeComponents: Record<NodeType, ComponentType<NodeProps>> = {
  MANUAL_TRIGGER: ManualTriggerNode,
  GOOGLE_FORM_TRIGGER: GoogleFormTriggerNode,
  STRIPE_TRIGGER: StripeTriggerNode,
  ANTHROPIC: AnthropicNode,
  GEMINI: GeminiNode,
  // ...
};
```

**All node types:**

| NodeType | Category | Service / Model |
|---|---|---|
| `INITIAL` | Trigger | Placeholder (no execution) |
| `MANUAL_TRIGGER` | Trigger | Manual button in editor |
| `GOOGLE_FORM_TRIGGER` | Trigger | Google Forms via Apps Script webhook |
| `STRIPE_TRIGGER` | Trigger | Stripe webhook events |
| `ANTHROPIC` | AI | `claude-sonnet-4-5` |
| `GEMINI` | AI | `gemini-2.0-flash` |
| `OPENAI` | AI | `gpt-4` |
| `OPENROUTER` | AI | OpenRouter gateway (any model) |
| `DISCORD` | Communication | Discord incoming webhook |
| `SLACK` | Communication | Slack incoming webhook |
| `HTTP_REQUEST` | HTTP | Any HTTP endpoint |

**Base components** in `components/react-flow/`:
- `BaseExecutionNode` — shared wrapper for action nodes; renders label, handles, and status indicator.
- `BaseTriggerNode` — shared wrapper for trigger nodes.
- `NodeStatusIndicator` — overlays a coloured badge (`initial | loading | success | error`) on each node during execution.
- `PlaceholderNode` — temporary node rendered when a node is dropped before its form is submitted.
- `BaseHandle` — styled wrapper around React Flow's `<Handle>`, providing consistent visual connection points.

**Special components:**
- `InitialNode` — rendered on an empty canvas in place of a trigger; clicking it opens the `NodeSelector` command palette.
- `NodeSelector` — command palette (keyboard-searchable) for adding nodes to the canvas.

---

## 3.3 State Management

The editor uses three distinct layers of state, each with a specific scope:

```
┌─────────────────────────────────────────────────────────────┐
│ Layer 1 — React useState (local canvas state)               │
│  nodes: Node[]   edges: Edge[]                              │
│  Lives in editor.tsx; drives the live canvas render         │
├─────────────────────────────────────────────────────────────┤
│ Layer 2 — Jotai editorAtom (ReactFlowInstance bridge)       │
│  atom<ReactFlowInstance | null>                             │
│  Written by onInit callback; read by EditorSaveButton       │
│  Bridges two separate component trees without prop drilling │
├─────────────────────────────────────────────────────────────┤
│ Layer 3 — TanStack Query + tRPC (server state cache)        │
│  useSuspenseWorkflow(id) → reads hydrated cache             │
│  useUpdateWorkflow()     → saves to DB                      │
│  useExecuteWorkflow()    → triggers execution               │
└─────────────────────────────────────────────────────────────┘
```

**Why Jotai for the instance?**  
`ReactFlowInstance` must be captured inside the `<ReactFlow>` component tree (via the `onInit` callback), but `EditorSaveButton` lives outside it in `EditorHeader`. Jotai's atomic model provides a minimal, non-context solution for this cross-tree communication without introducing a global context provider.

---

## 3.4 Save & Load Workflow

### Save flow

```
User clicks Save
       ↓
EditorSaveButton reads editorAtom (ReactFlowInstance)
       ↓
editor.getNodes() + editor.getEdges()
       ↓
useUpdateWorkflow().mutate({ id, nodes, edges })
       ↓
tRPC workflows.update procedure
       ↓
Prisma $transaction:
  DELETE all Nodes + Connections for workflowId
  CREATE new Nodes + Connections from canvas state
```

The save is a full replacement (delete-all, insert-all) rather than a diff. This keeps the implementation simple and avoids stale connection records.

### Load flow

```
RSC: prefetchWorkflow(workflowId)  →  trpc.workflows.getOne
       ↓
<HydrateClient> transfers TanStack Query cache to client
       ↓
Editor: useSuspenseWorkflow(workflowId)
  (reads from hydrated cache — no extra network request)
       ↓
Server transforms Prisma Node[] + Connection[]
  → React Flow Node[] + Edge[]
```

The RSC prefetch means the canvas renders with data on the first paint, avoiding a loading skeleton for the primary content.

---

## 3.5 Node Configuration Forms

Every non-placeholder node type has a `dialog.tsx` file that opens a configuration modal. The pattern is consistent across all node types:

1. The `node.tsx` file manages a `dialogOpen: boolean` state and an `onSubmit` handler.
2. `dialog.tsx` uses `react-hook-form` with `zodResolver` for form validation.
3. On submit, `handleSubmit(values)` calls `setNodes(...)` to update `node.data` within the React Flow state — the canvas re-renders but no network call is made at this point.
4. The new config is persisted only when the user clicks **Save** (see §3.4).

**Handlebars fields** — prompt, URL, and body fields support `{{variableName.field}}` interpolation. Users can reference outputs from upstream nodes by their `variableName`. See §4.5 for full syntax.

---

## 3.6 Real-time Execution Status

During execution, each node displays a live status badge via `useNodeStatus()`:

```ts
type NodeStatus = "initial" | "loading" | "success" | "error"
```

`useNodeStatus()` subscribes to Inngest Realtime channels (e.g. `gemini-execution`) via the `useInngestSubscription` hook. The `NodeStatusIndicator` component reads from this hook and renders the appropriate badge on the node.

> **Note:** The `publish` parameter in executor functions is currently a placeholder (no-op). The Inngest Realtime integration is partially scaffolded and will be completed in a future iteration.

---

#  Workflow Execution Engine

## 4.1 Execution Lifecycle

```mermaid
sequenceDiagram
    participant C as Client / Webhook
    participant T as tRPC / Webhook Route
    participant I as Inngest Cloud
    participant S as Next.js Server (step callbacks)
    participant DB as PostgreSQL

    C->>T: Trigger execution (manual click or webhook POST)
    T->>I: Send event: workflows/execute.workflow
    I->>S: step.run("create-execution")
    S->>DB: INSERT Execution (status=RUNNING)
    I->>S: step.run("prepare-workflow")
    S->>DB: SELECT nodes + connections
    S->>S: Topological sort (toposort library)
    I->>S: step.run("find-user-id")
    S->>DB: SELECT workflow.userId

    loop For each node in sorted order
        I->>S: Execute node (executor function)
        S->>S: Compile Handlebars templates
        S-->>DB: Fetch + decrypt credential (if needed)
        S-->>ExternalAPI: Call AI / HTTP / webhook
        S->>S: Merge result into WorkflowContext
    end

    I->>S: step.run("update-execution")
    S->>DB: UPDATE Execution (status=SUCCESS, output=context)

    alt Terminal failure after retries
        I->>S: onFailure callback
        S->>DB: UPDATE Execution (status=FAILED, error, errorStack)
    end
```

---

## 4.2 Inngest Orchestration

The workflow execution function is registered with Inngest as:

```ts
id: "execute-workflow"
trigger: { event: "workflows/execute.workflow" }
retries: process.env.NODE_ENV === "production" ? 3 : 0
```

It is served at `/api/inngest` via the Inngest HTTP serve handler.

**Durable execution model:**  
Each `step.run(id, fn)` call is a durable step. Inngest memoises the result of each step; if the function is retried (e.g. due to a transient network error), already-completed steps are skipped and their results replayed from the memo store. This guarantees each node executes exactly once.

**Failure handling:**
- `NonRetriableError` (imported from `inngest`) stops retries immediately — used for validation and configuration errors where retrying would not help.
- Network / API errors are retriable; Inngest retries up to the configured limit.
- `onFailure` callback fires after all retries are exhausted and records the terminal failure to the database.

---

## 4.3 NodeExecutor Interface

All node executors conform to a single interface defined in `types/node-executor.ts`:

```ts
type NodeExecutor<TData> = (params: NodeExecutorParams<TData>) => Promise<WorkflowContext>

interface NodeExecutorParams<TData> {
  data: TData;                  // node config stored in DB (type-specific)
  nodeId: string;
  userId: string;
  context: WorkflowContext;     // accumulated outputs from upstream nodes
  step: StepTools;              // Inngest step primitives (step.run, step.ai.wrap, etc.)
  publish: any;                 // Inngest Realtime publish (currently no-op)
}
```

Executors are registered in `features/executions/lib/executor-registry.ts`:

```ts
const executorRegistry: Record<NodeType, NodeExecutor<unknown>> = {
  ANTHROPIC: anthropicExecutor,
  GEMINI: geminiExecutor,
  // ...
};
```

The `executeWorkflow` Inngest function looks up the executor for each node by `NodeType` and calls it, passing the accumulated `context` from all previous nodes.

---

## 4.4 WorkflowContext & Variable System

`WorkflowContext` is a plain object (`Record<string, unknown>`) that accumulates outputs from each executed node. Each node writes its output under a user-defined `variableName` key.

```mermaid
flowchart LR
    A["{}"] -->|Stripe Trigger\nvariableName: 'stripe'| B
    B["{ stripe: {\n  eventType: 'payment_intent.succeeded',\n  ...\n} }"] -->|AI Node\nvariableName: 'analysis'| C
    C["{ stripe: {...},\n  analysis: {\n    text: 'The payment was successful...'\n  }\n}"] -->|HTTP Request\nvariableName: 'ticket'| D
    D["{ stripe: {...},\n  analysis: {...},\n  ticket: {\n    httpResponse: {\n      status: 201,\n      data: { id: 'TKT-123' }\n    }\n  }\n}"] -->|Discord\nvariableName: 'notification'| E
    E["{ stripe: {...},\n  analysis: {...},\n  ticket: {...},\n  notification: {\n    messageContent: 'Alert sent!'\n  }\n}"]
```

**Variable name rules:**  
Must be a valid JavaScript identifier: `/^[A-Za-z_$][A-Za-z0-9_$]*/`. Enforced via Zod validation in the node configuration form.

**Output shapes by category:**

| Node Category | Output shape under `variableName` |
|---|---|
| AI (all four) | `{ text: string }` |
| HTTP Request | `{ httpResponse: { status: number, statusText: string, data: unknown } }` |
| Discord / Slack | `{ messageContent: string }` |
| Trigger | Context is populated by the webhook handler before execution starts; trigger executors are pass-through |

---

## 4.5 Handlebars Templating

Any free-text field in a node's configuration (system prompt, user prompt, URL, request body, message content) is treated as a Handlebars template. Templates are compiled at execution time using the current `WorkflowContext` as the data object.

```ts
// Inside an executor
const compiledPrompt = Handlebars.compile(data.userPrompt)(context);
```

**Syntax reference:**

| Expression | Description |
|---|---|
| `{{variableName}}` | Insert a scalar value from context |
| `{{variableName.property}}` | Access a nested property |
| `{{variableName.nested.deep}}` | Deep property access |
| `{{json variableName}}` | Serialise an entire object to a JSON string |

**Examples:**

```handlebars
Analyse this Stripe event: {{json stripe}}

The AI said: {{analysis.text}}

Create a ticket for user {{googleForm.responses.Email}}

Webhook returned ID: {{ticket.httpResponse.data.id}}
```

The `{{json}}` helper is a custom Handlebars helper registered in the executor utilities. It is especially useful for embedding structured objects into AI prompts.

---

#  Trigger Types

## 5.1 Manual Trigger

- **Node type:** `MANUAL_TRIGGER`
- **Activation:** User clicks `ExecuteWorkflowButton` in the editor.
- **tRPC procedure:** `workflows.execute` mutation → calls `sendWorkflowExecution({ workflowId })`.
- **Initial context:** `{}` (empty — no trigger payload).
- **Requirement:** The canvas must contain a `MANUAL_TRIGGER` node for the execute button to appear.

---

## 5.2 Google Form Webhook Trigger

- **Node type:** `GOOGLE_FORM_TRIGGER`
- **Activation:** Google Forms submission via a Google Apps Script installed on the form.
- **Webhook route:** `POST /api/webhooks/google-form?workflowId=<id>`
- **Apps Script:** Generated by `generateGoogleFormScript(webhookUrl)` (accessible via the `triggers.getGoogleFormScript` tRPC procedure). Users paste this script into their Google Form's Apps Script editor.
- **Initial context shape:**

```ts
{
  googleForm: {
    formId: string;
    formTitle: string;
    responseId: string;
    timestamp: string;       // ISO 8601
    respondentEmail: string;
    responses: Record<string, string>; // question title → answer
    raw: unknown;            // full raw Apps Script payload
  }
}
```

- **Template access example:** `{{googleForm.responses.Email}}`

> **Security note:** This endpoint has no request authentication. Any HTTP POST to the URL with a valid `workflowId` will trigger workflow execution. In production, consider adding HMAC signature verification.

---

## 5.3 Stripe Webhook Trigger

- **Node type:** `STRIPE_TRIGGER`
- **Activation:** Stripe sends a webhook event to the application.
- **Webhook route:** `POST /api/webhooks/stripe?workflowId=<id>`
- **Setup:** Register the webhook URL (from `triggers.getWebhookUrl`) in the Stripe dashboard. The route processes all event types.
- **Initial context shape:**

```ts
{
  stripe: {
    eventId: string;
    eventType: string;       // e.g. "payment_intent.succeeded"
    timestamp: number;       // Unix epoch
    livemode: boolean;
    raw: unknown;            // body.data?.object — the affected resource (e.g. PaymentIntent), not the full event
  }
}
```

- **Template access example:** `{{stripe.eventType}}`, `{{json stripe.raw}}`

> **Security note:** This endpoint does not verify the Stripe `Stripe-Signature` header. In production, use `stripe.webhooks.constructEvent()` to authenticate requests before processing.

---

#  Node Reference

Full reference for all 11 node types, including their executor behaviour and configuration:

| NodeType | Category | Service / Model | Output Key Shape | Config Fields |
|---|---|---|---|---|
| `INITIAL` | Trigger | — (canvas placeholder) | — | None |
| `MANUAL_TRIGGER` | Trigger | Manual button | — (pass-through) | None |
| `GOOGLE_FORM_TRIGGER` | Trigger | Google Forms webhook | See §5 | None (webhook URL shown in dialog) |
| `STRIPE_TRIGGER` | Trigger | Stripe webhook | See §5 | None (webhook URL shown in dialog) |
| `ANTHROPIC` | AI | `claude-sonnet-4-5` | `{ text: string }` | `variableName`, `credentialId`, `systemPrompt`, `userPrompt` |
| `GEMINI` | AI | `gemini-2.0-flash` | `{ text: string }` | `variableName`, `credentialId`, `systemPrompt`, `userPrompt` |
| `OPENAI` | AI | `gpt-4` | `{ text: string }` | `variableName`, `credentialId`, `systemPrompt`, `userPrompt` |
| `OPENROUTER` | AI | OpenRouter gateway | `{ text: string }` | `variableName`, `credentialId`, `model`, `systemPrompt`, `userPrompt` |
| `DISCORD` | Communication | Discord incoming webhook | `{ messageContent: string }` | `variableName`, `webhookUrl`, `content`, `username` (optional) |
| `SLACK` | Communication | Slack incoming webhook | `{ messageContent: string }` | `variableName`, `webhookUrl`, `content` |
| `HTTP_REQUEST` | HTTP | Any HTTP endpoint | `{ httpResponse: { status, statusText, data } }` | `variableName`, `method`, `endpoint`, `headers`, `body` |

**Credential handling (AI nodes):**  
All four AI nodes require a `credentialId` pointing to an `OPENAI | ANTHROPIC | GEMINI | OPENROUTER` credential record. Credentials are AES-encrypted (`cryptr`, `lib/encryption.ts`) by the `credentials.create` and `credentials.update` tRPC procedures before being written to the database — the plaintext value is never persisted. At execution time, the encrypted value is fetched and decrypted inside `step.run()`, ensuring the raw API key is never exposed to the client. See `§7 → Credential Procedures` for the management API.

**OpenRouter note:**  
Unlike the other three AI nodes, `OPENROUTER` accepts a `model` string, allowing any model available on the OpenRouter gateway (e.g. `meta-llama/llama-3-70b-instruct`).

---

#  tRPC API Reference

All procedures are type-safe end-to-end. The client accesses them via the `trpc` proxy object; the server implementations live in `trpc/routers/`.

## Workflow Procedures

| Procedure | Type | Description |
|---|---|---|
| `workflows.getMany` | Query | Paginated list of workflows with optional search string |
| `workflows.getOne` | Query | Single workflow including its `Node[]` and `Connection[]` |
| `workflows.create` | Mutation | Create a new blank workflow |
| `workflows.update` | Mutation | Save canvas state (full replace of nodes + connections) |
| `workflows.updateName` | Mutation | Rename a workflow |
| `workflows.remove` | Mutation | Delete a workflow and all related records |
| `workflows.execute` | Mutation | Trigger a manual execution (sends Inngest event) |

## Execution Procedures

| Procedure | Type | Description |
|---|---|---|
| `executions.getMany` | Query | Paginated execution history for a workflow |
| `executions.getOne` | Query | Single execution record including output context and error details |

## Credential Procedures

| Procedure | Type | Description |
|---|---|---|
| `credentials.getMany` | Query | List credentials for the current user (values never returned to client) || `credentials.getOne` | Query | Single credential record by ID |
| `credentials.getByType` | Query | Credentials filtered by `CredentialType` — used by node config forms to populate the credential selector || `credentials.create` | Mutation | Create and encrypt a new credential |
| `credentials.update` | Mutation | Update and re-encrypt a credential value |
| `credentials.remove` | Mutation | Delete a credential record |

## Trigger Utilities

There is no dedicated tRPC `triggers` router. Trigger-related utilities are exposed differently:

- **Google Apps Script generation** — `generateGoogleFormScript(webhookUrl)` is a pure client-side utility function in `features/triggers/components/google-form-trigger/utils.ts`. It constructs an Apps Script code string from the webhook URL and is called directly by the Google Form trigger node dialog, not via tRPC.
- **Webhook URLs** — Inbound webhook URLs are constructed by the trigger node dialogs using the workflow ID and the application base URL directly.

## Usage Pattern

```ts
// Server Component prefetch
await trpcCaller.workflows.getOne({ id: workflowId })

// Client Component read (from hydrated cache)
const { data } = useSuspenseQuery(trpc.workflows.getOne.queryOptions({ id }))

// Client Component mutation
const { mutate } = useMutation(trpc.workflows.update.mutationOptions())
mutate({ id, nodes, edges })
```

---

#  Known Limitations & Future Work

| Area | Status | Notes |
|---|---|---|
| Inngest Realtime (`publish`) | Scaffolded — not active | `publish` in `NodeExecutorParams` is currently a no-op placeholder. The `useNodeStatus()` hook and `NodeStatusIndicator` component are wired but real-time status updates from running nodes are not yet emitted. |
| Webhook authentication | Not implemented | Inbound Google Form and Stripe webhook routes do not verify request signatures. See §5 security notes. |
| Scheduled / cron triggers | Not implemented | No `cron`-based Inngest trigger exists. All workflows are triggered either manually or via inbound HTTP webhooks. |
| Model selection | Hardcoded per node | AI node models are hardcoded in their executors (`claude-sonnet-4-5`, `gemini-2.0-flash`, `gpt-4`). Model selection is not user-configurable for Anthropic, Gemini, or OpenAI nodes. Only `OPENROUTER` accepts a user-supplied `model` string. |

---

#  References

1. [React Flow (@xyflow/react) — Node-based UI library for React](https://reactflow.dev/learn)
2. [Inngest — Durable workflow orchestration for serverless environments](https://www.inngest.com/docs/quick-start)
3. [tRPC v11 — End-to-end type-safe APIs with TypeScript](https://trpc.io/docs/quickstart)
4. [TanStack Query (React Query) — Async state management for server data](https://tanstack.com/query/latest/docs/framework/react/overview)
5. [Jotai — Atomic state management for React](https://jotai.org/docs/introduction)
6. [Handlebars.js — Logic-lite JavaScript templating engine](https://handlebarsjs.com/guide/)
7. [Prisma — Type-safe ORM for Node.js and TypeScript](https://www.prisma.io/docs)
8. [Next.js App Router — React Server Components, routing, and data fetching](https://nextjs.org/docs/app)
9. [toposort — Topological sort library for directed acyclic graphs](https://www.npmjs.com/package/toposort)
10. [cryptr — Simple AES encryption/decryption for Node.js](https://www.npmjs.com/package/cryptr)
