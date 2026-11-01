AI Workflow Automations is a visual workflow automation platform that enables users to design, configure, and execute multi-step automation pipelines via an interactive drag-and-drop canvas. Built with Next.js 16, tRPC, PostgreSQL, and Inngest, the platform connects trigger events, large language models, external HTTP services, and team messaging platforms into durable, topologically sorted execution graphs.

# Features

## Authentication & Authorisation
- Email and password registration and authentication via Better Auth
- Social OAuth sign-in supporting GitHub and Google providers
- Secure session cookie management and client-side reactive hooks

## Credential Management
- AES-256-GCM envelope encryption for sensitive AI provider API keys
- Multi-provider support covering OpenAI, Anthropic, Google Gemini, and OpenRouter
- Tier-gated credential provisioning restricted to premium subscribers

## Workflow Canvas & Editor
- Interactive drag-and-drop canvas editor powered by React Flow
- Multi-node graph orchestration with snap-to-grid layout, minimap navigation, and inline naming
- Real-time execution status indicators with dynamic node border colour transitions
- Context variable interpolation across connected nodes using Handlebars syntax

## Node Ecosystem
- **Trigger Nodes:** Manual push triggers, Google Form submission webhooks, and Stripe event webhooks
- **AI Processing Nodes:** OpenAI (GPT-4), Anthropic (Claude Sonnet 4.5), Google Gemini (2.0 Flash), and OpenRouter (NVIDIA Nemotron)
- **Action & Messaging Nodes:** Custom external HTTP requests, Discord notifications, and Slack alerts

## Execution Engine
- Durable background job orchestration via Inngest v4
- Topologically sorted directed acyclic graph (DAG) execution pipeline
- Automatic retry policies, exponential backoff, and granular failure containment
- Paginated execution audit history with per-node input, output, and execution duration inspection

## Subscriptions & Billing
- Automated subscription checkout, billing portal, and customer lifecycle management powered by Polar.sh
- Feature gating on workflow and credential creation for active subscribers
- Seamless fallback mode treating all accounts as premium when billing infrastructure is disabled

# Wiki Documentation

| Section | Page | Description |
|---|---|---|
| Features | [1.-Features.md](./1.-Features.md) | Platform capabilities, node ecosystem, and visual canvas workflows |
| Architecture Overview | [2.-Architecture-Overview.md](./2.-Architecture-Overview.md) | System topology, Next.js App Router, tRPC layers, and request lifecycle |
| Procedures & DAL | [3.-Protected-Procedures-&-Data-Access-Layer.md](./3.-Protected-Procedures-&-Data-Access-Layer.md) | Type-safe tRPC procedure contracts, mutation guards, and data access patterns |
| Database Design | [4.-Database-Design.md](./4.-Database-Design.md) | PostgreSQL persistence, Prisma schema, relation mapping, and normalisation analysis |
| Authentication | [5.-Authentication.md](./5.-Authentication.md) | Better Auth configuration, OAuth handshakes, session lifecycle, and route protection |
| Workflows & Editor | [6.-Workflows-&-Editor-Architecture.md](./6.-Workflows-&-Editor-Architecture.md) | React Flow state synchronisation, DAG data structures, and node configuration schemas |
| Background Jobs | [7.-Background-Jobs-Architecture.md](./7.-Background-Jobs-Architecture.md) | Inngest v4 durable execution, topological DAG evaluation, and concurrency controls |
| Credential Encryption | [8.-Credential-Encryption.md](./8.-Credential-Encryption.md) | AES-256-GCM cryptographic envelope encryption, key derivation, and secret rotation |
| Payments & Billing | [9.-Payments-Architecture.md](./9.-Payments-Architecture.md) | Polar.sh billing integration, webhook verification, and entitlement gating |
