# Project Overview

AI Workflow Automations is a visual, no-code platform that enables users to design, configure, and execute automated workflows through an intuitive drag-and-drop interface. Workflows are assembled from pre-built nodes — representing triggers, AI models, HTTP calls, and messaging actions — and are executed reliably in the background via a durable job engine.

## Core Features

1. Visual drag-and-drop workflow editor built on React Flow
2. 11 node types: 1 canvas placeholder, 3 trigger types, 4 AI LLM nodes, 1 HTTP request node, 2 messaging nodes
3. Workflow execution engine powered by Inngest (durable, retry-safe background jobs)
4. Real-time execution status feedback on the canvas
5. Credential management for AI providers (encrypted at rest)
6. Google Form webhook trigger integration
7. Stripe webhook trigger integration
8. Execution history with per-node input/output inspection
9. Premium subscription tier via Polar.sh
10. Authentication via Better Auth (email/password + GitHub/Google OAuth)

---

# Workflow Management

A **workflow** is a named, directed acyclic graph (DAG) composed of nodes and the connections between them. Each workflow carries an **active** or **inactive** status, which determines whether it is available to be triggered by external events.

## Creating a Workflow

To create a workflow, a user provides a name. The platform immediately creates a new, empty workflow containing a single INITIAL placeholder node, which serves as the entry point for building the pipeline.

> [!NOTE]
> Workflow creation requires a premium subscription. Free-tier users will see an upgrade prompt when they attempt to create a new workflow.

## Listing Workflows

The workflow list displays all workflows belonging to the authenticated user in a paginated view. Users may search by name to filter results. Each entry shows the workflow's status badge (active or inactive) alongside the timestamp of its most recent update.

## Editing a Workflow

Selecting a workflow from the list opens the visual editor, where users may modify the node graph, update node configurations, and adjust connections between nodes.

## Deleting a Workflow

Deleting a workflow is a destructive, irreversible action. It permanently removes the workflow record together with all associated execution history and per-node logs.

## Activating and Deactivating a Workflow

A workflow can be toggled between active and inactive states. An **active** workflow is ready to receive and respond to external trigger events. An **inactive** workflow is disabled and will not execute, regardless of incoming trigger signals.

---

# Visual Workflow Editor

The visual editor is where users assemble and configure their automation pipelines. 

## The Canvas

The editor presents a full-screen React Flow canvas. Users navigate by panning and zooming, and interact with nodes by clicking or hovering over them. The canvas represents the complete state of the workflow as a visual graph.

## Adding the First Node

When a workflow is newly created, the canvas displays a single INITIAL placeholder node. Clicking the "+" button on this placeholder opens a **node selector sheet**, which lists all available node types organised by category (triggers, AI, HTTP, and messaging). Selecting a node type places the chosen node on the canvas.

## Adding Subsequent Nodes

To add further nodes, click the **+** button in the top-right corner of the canvas. This opens the node selector sheet listing available node types. The new node is placed on the canvas at a randomised position; the user then manually connects it to an existing node by dragging from a source handle to a destination handle.

## Connecting Nodes

Nodes communicate through **output handles** and **input handles**. Users may drag from an output handle on one node to an input handle on another to create an explicit connection. The flow direction is always left-to-right, reflecting the order in which nodes will execute.

## Configuring a Node

Clicking a node opens a configuration panel rendered as a dialog. The fields presented vary by node type — for example, an LLM node exposes model selection and prompt fields, whilst a webhook trigger displays its generated endpoint URL. All configuration is stored as part of the workflow's graph state.

## Saving

Changes to the canvas are **not saved automatically**. An explicit **Save** button must be clicked to persist the current state of the graph to the database. Unsaved changes remain local until the user saves or navigates away.

## Execution Status Feedback

During execution, each node displays a coloured animated border indicating its current state: blue (running), green (success), or red (failed).

## Editor User Journey

The diagram below illustrates the typical user journey through the workflow editor, from opening a new workflow to saving it.

```mermaid
flowchart LR
    A(["Open Editor"]) --> B["View Empty Canvas"]
    B --> C["Click '+' Placeholder"]
    C --> D["Select Node Type"]
    D --> E["Configure Node"]
    E --> F{"Add More Nodes?"}
    F -- "Yes" --> G["Click '+' Canvas Button (top-right)"]
    G --> D
    F -- "No" --> H["Connect Nodes"]
    H --> I(["Save Workflow"])
```

# Node Types

## Overview

Nodes are the fundamental building blocks of a workflow. Each node has a type, a configuration specific to that type, and optionally a variable name under which it stores its output in the shared workflow context. As a workflow executes, each node runs in sequence, potentially reading from and writing to this shared context.

Nodes are grouped into three categories: **Triggers**, which start a workflow in response to an event; **AI (LLM) Nodes**, which call a large language model provider and return generated text; and **Action Nodes**, which perform outbound operations such as HTTP requests or messaging.

All non-trigger nodes support **Handlebars templating** in their text fields — users can reference outputs from prior nodes using `{{variableName.field}}` syntax, allowing data to flow naturally from one node to the next.

## Node Type Tree

```mermaid
flowchart TD
    A["Node Types"] --> B["Triggers"]
    A --> C["AI LLM Nodes"]
    A --> D["Action Nodes"]

    B --> B1["Manual Trigger"]
    B --> B2["Google Form Trigger"]
    B --> B3["Stripe Trigger"]
    B --> B4["Initial Legacy"]

    C --> C1["OpenAI"]
    C --> C2["Anthropic"]
    C --> C3["Gemini"]
    C --> C4["OpenRouter"]

    D --> D1["HTTP Request"]
    D --> D2["Discord"]
    D --> D3["Slack"]
```

## Handlebars Templating

As a workflow runs, it maintains a **context object** that grows incrementally with each node's output. When a node completes, its result is stored in the context under the user-defined variable name assigned to that node.

In any configuration field that supports templating, users write `{{variableName.fieldName}}` to reference the output of a previously executed node. For example, if a Google Form Trigger outputs data under the key `googleForm`, a downstream AI node's prompt can reference `{{googleForm.responses}}` to pass the form submissions directly into the model's input.

This mechanism allows nodes to pass data to one another without hardcoding values, making workflows composable and reusable across different inputs.

---

## Trigger Nodes

Trigger nodes initiate workflow execution. Each workflow must begin with exactly one trigger node. Trigger nodes do not receive input from the context — they produce the initial data that subsequent nodes may consume.

### Manual Trigger

The Manual Trigger fires when the user explicitly clicks **Run** in the workflow editor or from the executions page. It requires no configuration and does not inject any initial data into the workflow context. It is primarily used for testing workflows or for on-demand processes that do not depend on an external event.

### Google Form Trigger

The Google Form Trigger fires whenever a Google Form is submitted. To set it up, the user copies a Google Apps Script from the node's configuration panel and pastes it into the target Google Form's script editor via Google Apps Script. Once deployed, that script sends the form submission data to a unique webhook URL associated with the workflow.

On each submission, the trigger injects a `googleForm` object into the workflow context containing the following fields:

- `respondentEmail` — the email address of the form respondent.
- `responses` — a map of field names to submitted answers.
- `responseId` — the unique identifier for this individual form submission.
- `formTitle` — the name of the Google Form.
- `timestamp` — the date and time the form was submitted.

### Stripe Trigger

The Stripe Trigger fires when a Stripe event occurs, such as a successful payment or a new subscription being created. To set it up, the user copies the webhook URL from the node's configuration panel and registers it in the Stripe Dashboard under the relevant event types.

On each event, the trigger injects a `stripe` object into the workflow context containing the following fields:

- **Event type** — the Stripe event identifier (e.g. `payment_intent.succeeded`).
- **Amount** — the monetary amount associated with the event, in the smallest currency unit.
- **Currency** — the ISO currency code (e.g. `gbp`, `usd`).
- **Customer ID** — the Stripe customer identifier linked to the event.
- **Event ID** — the unique identifier of the Stripe event.
- **Raw event payload** — the full, unmodified event object as received from Stripe.
- `timestamp` — the event creation timestamp (Unix epoch).
- `livemode` — a boolean; `true` for live/production events, `false` for test mode events.

### Initial Node

Every new workflow starts with an Initial placeholder node. It renders as a dashed-border tile and is the entry point when a workflow is first created. Clicking it opens the node selector, allowing the user to choose a real trigger type to replace it with. Once a proper trigger node is selected, the Initial node is replaced. It shares the same executor as the Manual Trigger and does not inject any data into the context. It cannot be re-added from the node selector UI.

---

## AI (LLM) Nodes

AI nodes send a prompt to a large language model provider and store the generated response in the workflow context. All four AI nodes share a common configuration structure:

- **Credential** — the user selects from their saved, encrypted credentials for the relevant provider.
- **System prompt** — an optional instruction that sets the model's behaviour or persona. Supports Handlebars templating.
- **User prompt** — the primary input to the model. Required. Supports Handlebars templating.
- **Variable name** — the key under which the node's output is stored in the context.

At runtime, the node decrypts the selected credential and calls the provider's API. The model's text response is stored in the context as `variableName.text`.

### OpenAI

Calls the OpenAI API using the GPT-4 model, via the Vercel AI SDK.

### Anthropic

Calls the Anthropic API using the Claude Sonnet 4.5 model, via the Vercel AI SDK.

### Gemini

Calls the Google Gemini API using the Gemini 2.0 Flash model, via the Vercel AI SDK.

### OpenRouter

Calls the OpenRouter API using the NVIDIA Nemotron Super 120B model, via OpenRouter's AI SDK provider. OpenRouter acts as a gateway to a wide range of third-party models, allowing access to many providers through a single integration point.

---

## Action Nodes

Action nodes perform outbound operations, interacting with external services. They typically consume data from the workflow context — passed in via Handlebars expressions — and optionally store a result back into the context.

### HTTP Request

The HTTP Request node makes an outbound HTTP call to any URL. It is the most general-purpose action node, suitable for calling external APIs or sending data to third-party services.

Configuration:

- **URL** — the target endpoint. Supports Handlebars templating.
- **HTTP method** — one of GET, POST, PUT, PATCH, or DELETE.
- **Request body** — an optional body payload for methods that support it. Supports Handlebars templating.

The node stores its result in the context as `variableName.httpResponse`, containing:

- **Status code** — the HTTP response status code.
- **Status text** — the human-readable status description.
- **Response data** — the parsed response body.

### Discord

The Discord node sends a message to a Discord channel using an Incoming Webhook.

Configuration:

- **Webhook URL** — the Discord Incoming Webhook URL for the target channel.
- **Message content** — the text of the message to send. Supports Handlebars templating.
- **Display username** — an optional override for the name displayed as the message sender.

The node stores the sent message content in the context as `variableName.messageContent`.

### Slack

The Slack node sends a message to a Slack channel using an Incoming Webhook.

Configuration:

- **Webhook URL** — the Slack Incoming Webhook URL for the target channel.
- **Message content** — the text of the message to send. Supports Handlebars templating.

The node stores the sent message content in the context as `variableName.messageContent`.

# Workflow Execution

When a workflow is triggered — whether manually or via a webhook — an execution job is dispatched to Inngest, the background job engine. Inngest guarantees durable, retry-safe execution: if a step fails, it retries automatically. Each execution is recorded in the database with a status that updates as nodes complete.

## Execution Lifecycle

The following steps describe the full lifecycle of a single workflow execution:

1. A trigger fires — either a user clicking "Run Workflow" or an inbound webhook delivering a payload.
2. An `Execution` record is created in the database with status `RUNNING`.
3. The workflow's nodes and connections are loaded from the database.
4. Nodes are sorted into execution order using **topological sort** — the algorithm respects the directed acyclic graph (DAG) structure, ensuring upstream nodes always run before downstream nodes.
5. Nodes execute sequentially, one at a time.
6. Each node reads the current workflow context (the accumulated outputs from all prior nodes), performs its work, and writes its own output back into the context under its assigned variable name.
7. If a node fails, the execution is immediately marked `FAILED` and the error is recorded.
8. If all nodes succeed, the execution is marked `SUCCESS` and the final context is stored as the execution output.

```mermaid
sequenceDiagram
    participant U as User / Webhook
    participant I as Inngest
    participant DB as Database
    participant NE as Node Executor

    U->>I: Trigger event fired
    I->>DB: Create Execution record (RUNNING)
    I->>DB: Load workflow nodes and connections
    I->>I: Topological sort of nodes
    loop For each node in order
        NE->>NE: Execute node (reads and writes in-memory context)
    end
    I->>DB: Store final context as execution output
    alt All nodes succeeded
        I->>DB: Update Execution status → SUCCESS
    else A node failed
        I->>DB: Update Execution status → FAILED
    end
```

## Context Passing

The workflow context is a shared dictionary that is passed through the entire execution. It starts either empty or pre-populated with the trigger's incoming data (for example, a form submission payload or a Stripe event body).

As each node completes, it writes its output into the context under its configured variable name. Every subsequent node receives the full accumulated context, meaning it can read the outputs of all nodes that have already run. This is how nodes share data with one another — there are no direct node-to-node data connections at the execution level; all inter-node communication happens exclusively through this shared context dictionary.

## Real-time Status Feedback

The execution system includes infrastructure for broadcasting per-node status updates (running, success, failed) in real time via Inngest channels. The editor canvas has a `NodeStatusIndicator` component that renders animated borders when status events are received. However, the real-time publishing mechanism is currently a no-op placeholder — the feature was temporarily removed and the animated status borders do not update during live execution. The infrastructure is in place and ready to be re-enabled.

## Error Handling

- A node that throws an unhandled error stops the entire execution immediately; subsequent nodes are not run.
- The execution record is marked `FAILED` in the database.
- The error message and stack trace are saved to the execution record for later inspection.
- Individual node errors are visible in the Execution History detail view, allowing developers to pinpoint exactly which node failed and why.
- Inngest automatically retries failed function invocations according to the configured retry policy. Note that this applies to the Inngest function as a whole, not to individual node steps within an execution.

---

# Triggers

Every workflow begins with exactly one trigger node. The trigger node determines how and when the workflow runs. There are three available trigger types: **Manual**, **Google Form**, and **Stripe**.

## Manual Trigger

The Manual trigger is the simplest option and requires no configuration. The user initiates the workflow by clicking the "Run Workflow" button, which is available both in the workflow editor and on the Execution History page. This trigger is well suited for testing workflows during development and for on-demand workflows that should only run when explicitly invoked by a user.

## Google Form Trigger

The Google Form trigger allows a workflow to execute automatically whenever a response is submitted to a linked Google Form. It works by injecting a small Apps Script into the form that posts the submission data to the workflow's unique webhook URL.

**Setup walkthrough:**

1. Add a Google Form Trigger node to the workflow and save the workflow. Saving is required to generate the webhook URL.
2. Open the node's configuration panel in the editor. It displays a unique webhook URL and a ready-to-paste Google Apps Script snippet.
3. Open the target Google Form in Google Forms and navigate to the script editor (via Extensions → Apps Script).
4. Paste the provided script into the script editor and save it.
5. In the Apps Script editor, add a new trigger of type **On form submit**, targeting the `onFormSubmit` function.
6. Submit a test form entry to confirm the webhook fires correctly and the workflow begins execution.

```mermaid
flowchart LR
    A(["Google Form submitted"]) --> B["Apps Script executes"]
    B --> C["POST to webhook URL"]
    C --> D["Webhook handler validates request"]
    D --> E["Inngest event fired"]
    E --> F(["Workflow executes"])
```

## Stripe Trigger

The Stripe trigger allows a workflow to execute in response to events emitted by Stripe — for example, when a payment is completed or a subscription is created. It works by registering the workflow's webhook URL as an endpoint in the Stripe Dashboard.

**Setup walkthrough:**

1. Add a Stripe Trigger node to the workflow and save the workflow. Saving is required to generate the webhook URL.
2. Open the node's configuration panel — it displays the unique webhook URL for this workflow.
3. In the Stripe Dashboard, navigate to **Developers → Webhooks**.
4. Add the webhook URL as a new endpoint.
5. Select the Stripe event types the workflow should respond to (for example, `payment_intent.succeeded` or `customer.subscription.created`).
6. Stripe will now send a POST request to the webhook URL whenever a matching event occurs.
7. The workflow receives the full Stripe event payload as its trigger data and begins execution with that data available in the workflow context.

```mermaid
flowchart LR
    A(["Stripe event occurs"]) --> B["Stripe sends POST to webhook URL"]
    B --> C["Webhook handler receives and parses event"]
    C --> D["Inngest event fired"]
    D --> E(["Workflow executes with Stripe event context"])
```

# Credential Management

Credentials are encrypted API keys for AI providers. They are stored securely in the database using AES-256-GCM encryption and are only decrypted at runtime inside the execution engine — they are never exposed to the browser or returned via any API response. Creating a credential requires a premium subscription. Editing and deleting existing credentials are available to all authenticated users. For full cryptographic details, refer to the credential-encryption.md wiki.

## Supported Providers

The following providers are currently supported:

| Provider | Use |
|---|---|
| OpenAI | Powers OpenAI nodes (GPT-4) |
| Anthropic | Powers Anthropic nodes (Claude Sonnet) |
| Gemini | Powers Gemini nodes (Gemini 2.0 Flash) |
| OpenRouter | Powers OpenRouter nodes (access to many models) |

## Credential Lifecycle

**Creating a credential**
The user selects a provider type, enters a display name, and provides the raw API key. Before the record is persisted, the API key value is encrypted server-side. The plaintext key is never written to the database.

**Using a credential**
When configuring an AI node in the workflow editor, the user selects a credential from a dropdown. The dropdown is filtered to show only credentials matching the node's provider type. The credential's ID — not its value — is saved in the node's configuration.

**Editing a credential**
The user can update the display name or replace the API key value at any time. Replacing the key re-encrypts the new value before storage.

**Deleting a credential**
Deletion permanently removes the credential record. Any workflow nodes that reference the deleted credential ID will fail at execution time, as the executor will be unable to load the key.

## Flow Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant tRPC as tRPC Mutation
    participant Enc as Encryption Layer
    participant DB as Database
    participant Inngest as Inngest Executor
    participant AI as AI Provider API

    U->>tRPC: Submit credential form (provider, name, key)
    tRPC->>Enc: Encrypt API key value
    Enc-->>tRPC: Encrypted value
    tRPC->>DB: Store encrypted credential record
    DB-->>tRPC: Saved credential ID
    tRPC-->>U: Success (credential ID returned)

    Note over Inngest,AI: At execution time
    Inngest->>DB: Load credential by ID
    DB-->>Inngest: Encrypted credential record
    Inngest->>Enc: Decrypt value
    Enc-->>Inngest: Plaintext API key
    Inngest->>AI: Call AI provider API with key
    AI-->>Inngest: Response
```

---

# Execution History

Every workflow execution is recorded and viewable in the Execution History. This gives users full visibility into what ran, when it ran, and whether it succeeded or failed — providing both a debugging tool and an audit trail.

## Execution List

The executions page displays a paginated list of all executions across all workflows. Each entry in the list shows:

- **Workflow name** — the workflow that was triggered
- **Status** — one of `Running`, `Success`, or `Failed`, displayed as a colour-coded badge (blue, green, and red respectively)
- **Start time** — when the execution began
- **Duration** — total elapsed time for the execution

## Execution Detail View

Clicking any execution in the list opens a detail view. This view contains:

- **Execution metadata** — workflow name, status, start time, end time, and total duration
- **Inngest event ID** — displayed prominently for use when debugging in the Inngest dashboard
- **Output context** — the full execution context rendered as a formatted JSON object, containing the outputs of every node that ran
- **Error information** — if the execution failed, the error message and full stack trace are displayed, allowing the developer to pinpoint exactly which node threw and why

## Use Cases

**Debugging a failed execution**
Inspect the error message and stack trace to identify which node failed, then examine the output context to see what data had been accumulated up to that point. This allows developers to reproduce and fix the issue without re-running the entire workflow blindly.

**Verifying a successful run**
Inspect the final output context to confirm that data flowed correctly through each node in the pipeline and that the expected values were produced.

**Audit trail**
The execution list provides a historical record of when each workflow ran and what the outcome was, which is useful for operational monitoring and compliance purposes.

---

# Subscriptions & Premium Features

The platform operates on a two-tier model: a free tier and a premium tier. All billing is handled by Polar.sh. When the Polar integration is disabled — by setting the relevant environment variable to a non-`true` value — all users are automatically treated as premium, which is useful during local development. For full billing and webhook integration details, refer to [9.-Payments-Architecture.md](./9.-Payments-Architecture.md).

## Feature Gating

The following table summarises which features are available on each tier:

| Feature | Free | Premium |
|---|---|---|
| Create and edit workflows | ✓ | ✓ |
| Run workflows manually | ✓ | ✓ |
| View execution history | ✓ | ✓ |
| Create credentials | — | ✓ |
| Webhook triggers | ✓ | ✓ |

## Upgrade Flow

When a free-tier user attempts to perform a premium action — for example, creating a credential — an upgrade modal is displayed in place of the normal action. The modal presents the premium plan details and a checkout button.

Clicking "Upgrade" redirects the user to Polar's hosted checkout page, where payment is completed externally. After a successful payment, the user is redirected back to the application and their account is marked as premium via a Polar webhook.

Users who are already subscribed can manage their subscription — including cancelling or updating their payment method — through the Polar customer portal. A link to the portal is accessible from the account settings page.

---

# Source Code References

| Feature / Domain | Source File Path | Key Symbols / Exports | Architectural Responsibility |
|---|---|---|---|
| Workflow Editor Canvas | `src/features/editor/components/flow-editor.tsx` | `FlowEditor` | Renders React Flow canvas, node handles, and viewport |
| Workflow Procedures | `src/server/routers/workflow.ts` | `workflowRouter` | CRUD tRPC mutations and queries for workflow state |
| Node Execution Engine | `src/inngest/functions/execute-workflow.ts` | `executeWorkflow` | Durable DAG step-function orchestration |
| Credential Management | `src/server/routers/credential.ts` | `credentialRouter` | Encrypted API key storage and provider validation |
| Subscription Management | `src/server/routers/polar.ts` | `polarRouter` | Polar.sh checkout session and customer portal links |
| Webhook Receivers | `src/app/api/webhooks/route.ts` | `POST` | Ingestion endpoints for Google Form and Stripe triggers |

---

# References

1. [Inngest — Durable Workflow Engine](https://www.inngest.com/docs)
2. [React Flow — Node-Based UI Library](https://reactflow.dev/docs)
3. [Vercel AI SDK](https://sdk.vercel.ai/docs)
4. [OpenAI API Documentation](https://platform.openai.com/docs)
5. [Anthropic Claude API Documentation](https://docs.anthropic.com)
6. [Google Gemini API Documentation](https://ai.google.dev/gemini-api/docs)
7. [OpenRouter Documentation](https://openrouter.ai/docs)
8. [Polar.sh Documentation](https://docs.polar.sh)
9. [Better Auth Documentation](https://www.better-auth.com/docs)
10. [tRPC Documentation](https://trpc.io/docs)
11. [Prisma ORM Documentation](https://www.prisma.io/docs)
12. [Google Apps Script — Forms Service](https://developers.google.com/apps-script/reference/forms)
13. [Stripe Webhooks Documentation](https://docs.stripe.com/webhooks)
14. [Discord Incoming Webhooks](https://discord.com/developers/docs/resources/webhook)
15. [Slack Incoming Webhooks](https://api.slack.com/messaging/webhooks)
