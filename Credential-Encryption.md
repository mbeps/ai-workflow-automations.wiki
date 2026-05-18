# Overview

The application stores user-supplied API keys — for providers such as `OPENAI`, `ANTHROPIC`, `GEMINI`, and `OPENROUTER` — in the database as encrypted ciphertext. These credentials grant access to paid external services and, if leaked via a database breach or backup exposure, would allow an attacker to impersonate the owner and incur costs on their behalf. To mitigate this, every credential is encrypted at the application layer before it is persisted, and decrypted only at the moment of workflow execution. The implementation lives in [`lib/encryption.ts`](../lib/encryption.ts), which wraps the `cryptr` library with a thin two-function API (`encrypt` / `decrypt`). The scheme provides three core security properties:

- **Confidentiality** — the plaintext API key is never stored; an attacker with read access to the database sees only opaque hex.
- **Integrity** — any modification to the stored ciphertext is detected before decryption, preventing silent data corruption.
- **Authenticity** — the GCM authentication tag cryptographically proves the ciphertext was produced by a holder of the master key.

## Quick Reference

| Property | Value |
|---|---|
| Library | `cryptr` v6.4.0 |
| Algorithm | AES-256-GCM |
| Key size | 256 bits (32 bytes) |
| Key derivation | PBKDF2-SHA512, 100,000 iterations |
| Output format | Hex-encoded string: `salt \| IV \| tag \| ciphertext` |
| Master key source | `ENCRYPTION_KEY` environment variable |

---

# Cryptographic Design

## How `cryptr` Works

`cryptr` is a minimal Node.js wrapper around the `node:crypto` built-in module. It takes a master secret string, and for each `encrypt` call it:

1. Generates a fresh 64-byte random salt.
2. Derives a 256-bit working key from the master secret using PBKDF2-SHA512.
3. Generates a fresh 16-byte random nonce (IV).
4. Encrypts the plaintext with AES-256-GCM, producing ciphertext and a 16-byte authentication tag.
5. Concatenates `salt | IV | tag | ciphertext` and returns the result as a hex string.

Decryption is the exact inverse: the salt and IV are read from the fixed-size prefix of the hex string, the working key is re-derived, and GCM verifies the tag before releasing the plaintext. There are no external cryptographic dependencies beyond `cryptr` itself.

## AES-256-GCM

AES-256-GCM is an **Authenticated Encryption with Associated Data (AEAD)** construction standardised by NIST in SP 800-38D. It combines AES in Counter Mode (CTR) for encryption with the GHASH universal hash function for authentication, producing both ciphertext and an integrity tag in a single pass. The choice is appropriate here for three reasons:

- **Industry standard** — NIST-standardised and widely deployed; no exotic primitives.
- **Authenticated encryption** — confidentiality and integrity are inseparable; there is no way to receive decrypted bytes unless the tag passes first.
- **Performance** — CTR mode is parallelisable and hardware-accelerated on modern CPUs (AES-NI).

## PBKDF2-SHA512 Key Derivation

The `ENCRYPTION_KEY` environment variable is a human-chosen or generated string of arbitrary length. Passing it directly as an AES key would be insecure if the string has low entropy. PBKDF2 (*Password-Based Key Derivation Function 2*) addresses this by:

1. Mixing the master key with the random salt using HMAC-SHA512 repeatedly.
2. After 100,000 iterations the output is a uniform 256-bit key regardless of the input's original entropy.

This **key stretching** makes brute-force attacks expensive: an attacker who obtains the database must perform 100,000 HMAC-SHA512 operations *per guess* rather than a single hash comparison.

> **Note — iteration count vs OWASP 2024:** The current value of 100,000 iterations is below the OWASP 2024 recommendation of 220,000 iterations for PBKDF2-HMAC-SHA512. The existing count still provides meaningful protection against offline attacks, but consider increasing it if the application is re-keyed or the encryption module is revisited.

## Per-Call Random Salt (64 Bytes)

A new cryptographically random 64-byte salt is generated on every `encrypt` call. This means two encryptions of the *same* plaintext with the *same* master key produce entirely different working keys, and therefore entirely different ciphertexts. Without a per-call salt, an attacker could detect that two credentials share the same value by comparing ciphertexts — a significant information leak in a multi-tenant system.

## Per-Call Random IV / Nonce (16 Bytes)

A new cryptographically random 16-byte IV is generated on every `encrypt` call. In GCM, the IV is fed into the counter that drives the keystream. If the same (key, IV) pair is ever reused, an attacker who observes two ciphertexts can XOR them to cancel the keystream and recover a relationship between the plaintexts — a catastrophic failure known as **nonce reuse**. The per-call random IV makes this statistically impossible.

> **Note — IV length vs NIST guidance:** NIST SP 800-38D recommends a 96-bit (12-byte) IV for GCM to avoid the need for an additional GHASH invocation over the IV itself. `cryptr` uses a 128-bit (16-byte) IV, which is handled correctly by the underlying `node:crypto` implementation via the standard GHASH extension path. This is not a security failure, but it is non-standard and worth being aware of.

## GCM Authentication Tag (16 Bytes)

After encryption, AES-GCM produces a 16-byte authentication tag computed over the ciphertext (and any associated data) using GHASH. On decryption, the tag is re-computed and compared in constant time before any plaintext is released. If even a single bit of the stored ciphertext has been altered — whether by an attacker, storage corruption, or an incorrect `ENCRYPTION_KEY` — decryption throws an error and the plaintext is never exposed.

## Ciphertext Wire Format

The hex-encoded string stored in the database is a direct concatenation of four fixed-or-variable-length fields:

```
Hex-encoded string (stored in DB)
│
└── Decoded bytes:
    ┌────────────────┬──────────────┬──────────────┬─────────────────────┐
    │   Salt         │     IV       │   Auth Tag   │    Ciphertext       │
    │   64 bytes     │   16 bytes   │   16 bytes   │    N bytes          │
    │  (PBKDF2 salt) │  (GCM nonce) │  (GHASH tag) │  (AES-CTR output)  │
    └────────────────┴──────────────┴──────────────┴─────────────────────┘
     Offset 0        Offset 64      Offset 80       Offset 96
```

The first 96 bytes (192 hex characters) are always the cryptographic parameters needed to re-derive the key and verify the tag. The remaining bytes are the actual encrypted payload. All lengths are fixed except the final ciphertext field, which equals the plaintext length (CTR mode produces no padding).

---

# Data Model

## Prisma Schema

```prisma
model Credential {
  id        String         @id @default(cuid())
  name      String
  value     String          // AES-256-GCM encrypted at application layer
  type      CredentialType
  createdAt DateTime       @default(now())
  updatedAt DateTime       @updatedAt
  userId    String
  user      User           @relation(fields: [userId], references: [id], onDelete: Cascade)
  Node      Node[]
}

enum CredentialType {
  OPENAI
  ANTHROPIC
  GEMINI
  OPENROUTER
}
```

## Field Reference

| Field       | Prisma Type       | Storage              | Notes                                                                                      |
|-------------|-------------------|----------------------|--------------------------------------------------------------------------------------------|
| `id`        | `String`          | Plaintext            | CUID generated by Prisma default                                                           |
| `name`      | `String`          | Plaintext            | User-provided label (e.g. "My OpenAI Key") — never encrypted                              |
| `value`     | `String`          | **Encrypted**        | AES-256-GCM ciphertext stored as a hex string; the raw API key is never written to the DB |
| `type`      | `CredentialType`  | Plaintext            | Enum indicating which AI provider this credential belongs to                               |
| `createdAt` | `DateTime`        | Plaintext            | Set automatically on insert                                                                |
| `updatedAt` | `DateTime`        | Plaintext            | Updated automatically by Prisma on every write                                             |
| `userId`    | `String`          | Plaintext (FK)       | Foreign key to `User.id`; enforces row-level ownership at the database layer               |

## The `value` Field

`value` is always persisted as AES-256-GCM ciphertext. The encryption is applied in the application layer (via `encrypt()` in `lib/encryption.ts`) before Prisma receives the value. The database itself has no knowledge of the plaintext API key at any point — there is no column-level or tablespace encryption configured at the DB layer.

The hex-encoded ciphertext includes the IV and authentication tag, making every stored value self-contained and independently decryptable.

## `CredentialType` Enum

The `CredentialType` enum restricts credentials to the four supported AI providers:

| Enum Value    | Provider        |
|---------------|-----------------|
| `OPENAI`      | OpenAI          |
| `ANTHROPIC`   | Anthropic       |
| `GEMINI`      | Google Gemini   |
| `OPENROUTER`  | OpenRouter      |

## Ownership and Cascade Delete

`userId` is a foreign key referencing `User.id` with `onDelete: Cascade`. This means:

- Every credential is owned by exactly one user.
- All of a user's credentials are deleted automatically when their `User` record is deleted — no orphaned credentials can accumulate.
- Application-layer queries additionally filter by `userId: ctx.auth.user.id`, providing a second ownership check above the FK constraint.

## Notable Absences

- **No DB-level indexes** on `userId` or `type` beyond what the FK constraint implies. Under high credential volume, queries that filter by `userId` or `type` will perform sequential scans unless indexes are added explicitly.
- **No unique constraint on `(userId, type)`**. A user can register multiple credentials for the same provider (e.g. two separate OpenAI keys). The application does not enforce one-per-provider at the schema level.
- **No DB-level encryption**. Transparent data encryption (TDE) or column-level encryption is not configured — protection of the `value` field is entirely the application's responsibility.

---

# Credential Lifecycle

## Overview

A credential moves through five stages: **creation**, **read**, **update**, **use at runtime**, and **deletion**. Encryption behaviour differs across these stages — the API key is encrypted on every write and is only ever decrypted inside workflow executors at runtime, never in response to a client read.

## Creation

Creation is gated behind `premiumProcedure`, which verifies that the authenticated user holds an active Polar subscription before proceeding. Once authorised:

1. The raw API key (`value`) is passed to `encrypt(value)` from `lib/encryption.ts`.
2. The resulting ciphertext is written to the `Credential` table alongside the user's `userId`, `name`, and `type`.
3. The plaintext key is discarded after the function returns — it is never logged or persisted.

## Sequence Diagram — Credential Creation

```mermaid
sequenceDiagram
    actor User
    participant Client
    participant tRPC as tRPC Router<br/>(credentials.create)
    participant Enc as lib/encryption.ts
    participant Prisma
    participant DB as PostgreSQL

    User->>Client: Submit credential form (name, value, type)
    Client->>tRPC: credentials.create({ name, value, type })
    tRPC->>tRPC: Verify Polar subscription (premiumProcedure)
    tRPC->>Enc: encrypt(value)
    Enc-->>tRPC: ciphertext (hex)
    tRPC->>Prisma: db.credential.create({ name, ciphertext, type, userId })
    Prisma->>DB: INSERT INTO "Credential" ...
    DB-->>Prisma: Created row
    Prisma-->>tRPC: Credential record
    tRPC-->>Client: { id, name, type, createdAt }
```

## Read Procedures

All three read procedures (`getOne`, `getMany`, `getByType`) are protected by `protectedProcedure` and scope every query to `userId: ctx.auth.user.id`.

| Procedure    | Purpose                                              | Returns `value`? |
|--------------|------------------------------------------------------|------------------|
| `getOne`     | Fetch a single credential by ID                      | Yes (ciphertext) |
| `getMany`    | Paginated, searchable list of the user's credentials | Yes (ciphertext) |
| `getByType`  | Populate provider-specific selects in node dialogs   | Yes (ciphertext) |

> **Note:** All three procedures return the encrypted `value` to the client. This is unnecessary — the client never needs the ciphertext. A future improvement would be to omit `value` from all read responses and only expose a decrypted key at executor runtime.

Decryption does **not** occur during reads via tRPC. The plaintext API key is only ever materialised inside workflow node executors, where the credential is fetched and decrypted immediately before an outbound AI API call.

## Update

Update is protected by `protectedProcedure`. The WHERE clause always includes `userId: ctx.auth.user.id`, preventing cross-user modification.

On every update, `encrypt(value)` is called unconditionally — even if the user submits the same key they previously stored. This means:

- A fresh IV and salt are generated on each call.
- The resulting ciphertext is different from the previous one, even for an identical plaintext.
- There is no diff-and-skip optimisation; re-encryption is always performed.

## Deletion

Deletion is protected by `protectedProcedure`. The DELETE query is scoped to `userId: ctx.auth.user.id`, ensuring a user can only remove their own credentials.

On deletion:

- The row (including the encrypted `value`) is removed from the database.
- There is no explicit in-memory key wipe or cryptographic shredding of the ciphertext.
- Any `Node` records referencing the deleted credential will lose their credential association (the `Node` model holds a nullable foreign key to `Credential`).

## Access Control Summary

| Procedure   | Auth Level           | Subscription Required | `userId` Scoping |
|-------------|----------------------|-----------------------|------------------|
| `create`    | `premiumProcedure`   | Yes (Polar)           | Set on insert    |
| `update`    | `protectedProcedure` | No                    | WHERE filter     |
| `remove`    | `protectedProcedure` | No                    | WHERE filter     |
| `getOne`    | `protectedProcedure` | No                    | WHERE filter     |
| `getMany`   | `protectedProcedure` | No                    | WHERE filter     |
| `getByType` | `protectedProcedure` | No                    | WHERE filter     |

## Encryption Invariants

The following invariants hold across the entire lifecycle:

1. **Write-time encryption is unconditional.** `encrypt(value)` is called before every `INSERT` and `UPDATE` — there is no code path that persists a plaintext API key.
2. **Read procedures never decrypt.** tRPC read procedures return ciphertext. Decryption only occurs inside executor code at workflow runtime.
3. **Every ciphertext is unique.** AES-256-GCM with a randomly generated IV means that two encryptions of the same plaintext will always produce different ciphertexts.
4. **Ownership is doubly enforced.** The `userId` FK ensures DB-level integrity; the `ctx.auth.user.id` WHERE clause enforces it at the application layer on every query.

---

# Runtime Execution Flow

This section describes how a credential moves through the system from workflow trigger to AI call, and identifies the security boundaries that govern its handling.

---

## 5.1 Trigger to Execution

Workflow execution begins via one of three entry points:

| Entry point | Mechanism |
|---|---|
| User-initiated | tRPC mutation `workflows.execute` |
| Stripe webhook | `POST /api/webhooks/stripe` |
| Google Form webhook | `POST /api/webhooks/google-form` |

All three paths converge at `sendWorkflowExecution()`, which fires an Inngest event:

```
event name: workflows/execute.workflow
payload:    { workflowId, userId, ... }
```

Inngest receives this event and routes it to the `executeWorkflow` function defined in `inngest/functions.ts`.

---

## 5.2 Step-by-Step Execution

Once Inngest picks up the event, execution proceeds as follows:

1. **Execution record created** — `prisma.execution.create` with status `RUNNING`.
2. **Nodes fetched** — all nodes and their connections are retrieved from the database.
3. **Topological sort** — nodes are ordered using `toposort` so dependencies are resolved before dependants.
4. **Executor resolution** — for each node, `getExecutor(node.type)` looks up the correct executor from a registry.
5. **Executor invoked** — called with `{ data, nodeId, userId, context, step, publish }`.
6. **Credential fetch (AI nodes only)** — see §5.3.
7. **AI call** — the decrypted key is passed inline to the AI SDK constructor; see §5.4.
8. **Context merge** — only the AI text output is merged into `WorkflowContext`.
9. **Execution marked `SUCCESS`** — `output: context` is persisted; no credential data is present in the output.

---

## 5.3 Credential Fetch and Ownership Enforcement

For every AI node, the executor fetches the credential inside an Inngest durable step:

```typescript
const credential = await step.run("get-credential", () =>
  prisma.credential.findUnique({
    where: { id: data.credentialId, userId },
  })
);
```

The `userId` field in the `WHERE` clause is the authenticated user identity passed from the Inngest event payload — not a value supplied by the workflow definition. This means:

- A credential belonging to a different user cannot be fetched, even if a workflow node references its ID directly.
- The ownership check occurs at the database query level, not as a post-fetch assertion, eliminating any TOCTOU window.

If the credential is not found (wrong owner, deleted, or ID does not exist), the executor throws a `NonRetriableError`. Inngest treats this as a permanent failure: the workflow is immediately marked `FAILED` and **no retry is attempted**. This is the correct behaviour — retrying a missing credential would never succeed and could mask a misconfiguration or a data integrity problem.

---

## 5.4 Decrypt and AI Call

Decryption and key consumption are co-located in a single expression:

```typescript
// Example — identical pattern across all four AI executors
const model = createOpenAI({ apiKey: decrypt(credential.value) });
```

The same pattern is used in all four AI executor files:

| Executor file | Usage |
|---|---|
| `features/executions/components/anthropic/executor.ts` | `apiKey: decrypt(credential.value)` |
| `features/executions/components/openai/executor.ts` | `apiKey: decrypt(credential.value)` |
| `features/executions/components/gemini/executor.ts` | `apiKey: decrypt(credential.value)` |
| `features/executions/components/openrouter/executor.ts` | `apiKey: decrypt(credential.value)` |

The plaintext key is never assigned to a named variable. It is returned by `decrypt()`, passed inline as a constructor argument, and then eligible for garbage collection once the SDK object is initialised. This prevents the plaintext from appearing in:

- Heap snapshots or core dumps
- Structured log output
- The `WorkflowContext` object that accumulates throughout the execution
- The final `output` field on the execution record

The AI call is made via `step.ai.wrap(...)` — an Inngest wrapper that records the AI invocation as an observable step for tracing and replay. **Note:** the prompt payload (built from `WorkflowContext`) is serialised into Inngest's durable state store as part of this step, creating a second leakage path for upstream node output in addition to the OTEL telemetry path described below.

---

## 5.5 Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant tRPC/Webhook
    participant Inngest
    participant DB as Postgres (Prisma)
    participant Executor
    participant AI as AI Provider (HTTPS)

    Client->>tRPC/Webhook: Trigger workflow
    tRPC/Webhook->>Inngest: sendWorkflowExecution() → event: workflows/execute.workflow
    Inngest->>DB: prisma.execution.create (status: RUNNING)
    Inngest->>DB: Fetch nodes + connections
    Inngest->>Inngest: Topological sort

    loop For each node
        Inngest->>Executor: getExecutor(node.type) → invoke executor
        alt AI node
            Executor->>DB: step.run("get-credential")<br/>WHERE id = credentialId AND userId = userId
            alt Credential not found
                Executor-->>Inngest: throw NonRetriableError → FAILED (no retry)
            else Credential found
                DB-->>Executor: { id, value: encryptedCiphertext, ... }
                Note over Executor: step.run serialises full credential<br/>record to Inngest durable state
                Executor->>AI: step.ai.wrap → SDK call<br/>apiKey: decrypt(credential.value) [inline]
                AI-->>Executor: AI text response
                Executor->>Inngest: Merge text output into WorkflowContext<br/>(no key in context)
            end
        end
    end

    Inngest->>DB: prisma.execution.update (status: SUCCESS, output: context)
```

---

## 5.6 Security Considerations

### Inngest durable state and trust boundary

`step.run("get-credential")` is an Inngest durable step. Inngest serialises the return value — the full `Credential` row, including the encrypted `value` field — into its own durable state store so the step can be replayed if the function is interrupted.

Inngest does **not** encrypt arbitrary step data at rest; only `event.user` receives encryption treatment. This means the encrypted ciphertext of the API key is persisted outside the application's trust boundary, in Inngest's infrastructure.

The ciphertext itself is encrypted with the application key, so it is not readable without that key. However, this is an architectural boundary worth acknowledging: the application's encrypted secrets are replicated to a third-party durable store as a side effect of using Inngest's step durability model.

**Mitigation to consider:** fetch only the fields required for decryption (`select: { value: true }`) rather than the entire row, and consider whether the credential fetch step needs to be durable at all — making it a regular `async` call inside the step would prevent serialisation.

### Telemetry and prompt logging

All four AI executors enable verbose telemetry:

```typescript
experimental_telemetry: {
  recordInputs: true,
  recordOutputs: true,
}
```

`recordInputs: true` causes the full prompt message array to be recorded as OpenTelemetry span attributes. These prompts are constructed from `WorkflowContext`, which accumulates the outputs of all prior nodes in the workflow — potentially including user-supplied data, API responses, or other sensitive business information.

The OWASP Logging Cheat Sheet explicitly warns against logging sensitive input data, as telemetry sinks (collectors, exporters, dashboards) typically have broader access controls than application secrets stores.

**Mitigation to consider:** set `recordInputs: false` in production, or scrub prompt content before it reaches the OTEL exporter.

---

# Security Architecture

## Defence-in-Depth Overview

Credential access is protected by four sequential layers. A request must pass every layer before plaintext is ever produced; failure at any layer terminates the request.

```mermaid
flowchart TD
    A[Incoming Request] --> B{Layer 1: Authentication<br/>BetterAuth session check}
    B -->|No valid session| X1[401 Unauthorised]
    B -->|Valid session| C{Layer 2: Subscription guard<br/>premiumProcedure}
    C -->|Create operation - no active subscription| X2[403 Forbidden]
    C -->|Read / update / delete - skip| D{Layer 3: Ownership check<br/>userId in WHERE clause}
    D -->|Row not owned by caller| X3[404 / empty result]
    D -->|Owned row| E[Layer 4: Application-layer encryption<br/>AES-256-GCM decrypt on read]
    E --> F[Plaintext returned to caller — server-side only]
```

| Layer | Mechanism | Enforced by |
|---|---|---|
| Authentication | BetterAuth session — every procedure requires a valid session | tRPC middleware (`protectedProcedure`) |
| Subscription | Active Polar subscription required to create credentials | tRPC middleware (`premiumProcedure`) |
| Ownership | `userId: ctx.auth.user.id` in every Prisma `where` clause | Application code in each procedure and executor query |
| Encryption | AES-256-GCM; plaintext never written to database | `lib/encryption.ts` — called at write and read time |

---

## Row-Level Ownership Enforcement

Every tRPC procedure that touches credentials — and every executor that queries credentials during workflow runs — includes an explicit ownership filter:

```ts
// Example from a credential query
await ctx.db.credential.findFirst({
  where: {
    id: input.credentialId,
    userId: ctx.auth.user.id,   // ownership predicate — always present
  },
});
```

This prevents horizontal privilege escalation: a valid session cannot access another user's rows because the database query will simply return nothing. There is **no reliance on PostgreSQL Row-Level Security (RLS)** — see [§7.1](#71-key-management) for the implications.

On user deletion the database enforces `onDelete: Cascade` on the `userId` foreign key, ensuring all credentials belonging to a deleted user are removed automatically.

---

## Authentication and Subscription Guards

Two tRPC middleware wrappers control access:

| Middleware | Requirement | Applied to |
|---|---|---|
| `protectedProcedure` | Valid BetterAuth session | All credential operations (read, update, delete) |
| `premiumProcedure` | Valid session **and** active Polar subscription | Credential creation only |

`premiumProcedure` executes the subscription check **before** any encryption or database write occurs, so a lapsed subscriber cannot consume encryption resources or storage.

---

## Application-Layer Encryption

Credential values are encrypted before being written to the database and decrypted on read. The encryption stack is:

```
ENCRYPTION_KEY (env var)
       │
       ▼
PBKDF2-HMAC-SHA512 (100 000 iterations, random 64-byte salt)
       │
       ▼
AES-256-GCM (random 16-byte IV, 16-byte auth tag)
       │
       ▼
Stored in DB: hex(salt[64B] | IV[16B] | tag[16B] | ciphertext[N])
```

Encryption and decryption are performed exclusively in `lib/encryption.ts`. No other module writes or reads the raw plaintext value from persistent storage.

---

## Trust Boundaries

| Data | Location | Protection |
|---|---|---|
| `ENCRYPTION_KEY` | Environment variable (host / container) | Outside application code; access controlled by deployment platform |
| Derived AES key | In-process memory only | Ephemeral; never persisted |
| Ciphertext | PostgreSQL `Credential.value` column | AES-256-GCM; authentication tag prevents undetected tampering |
| Plaintext | Server-side process memory during request handling | Never written to DB, logs, or HTTP response body (see §7.3) |
| Encrypted ciphertext in durable execution | Inngest remote state store | Extends trust boundary — see §7.2 |

## What Is Not Provided

- **No PostgreSQL RLS**: isolation relies entirely on application-layer `userId` predicates. A compromised connection with elevated privileges bypasses all access control.
- **No cryptographic key vault**: the master key is an environment variable, not an HSM- or KMS-managed secret.
- **No per-user key isolation**: all users share one derived key — a key compromise exposes every user's credentials simultaneously.
- **No key rotation mechanism**: replacing `ENCRYPTION_KEY` silently invalidates all stored credentials.

---

# Known Limitations and Security Considerations

The limitations below are grouped by domain. Each entry states what the issue is, why it matters, and a recommended remediation.

---

## 7.1 Key Management

| # | Issue | Impact | Recommended Remediation |
|---|---|---|---|
| 1 | **Weak key validation** — `ENCRYPTION_KEY` is validated with `z.string().min(1)`, accepting a single-character key | A trivially short key dramatically reduces the entropy fed into PBKDF2, making brute-force feasible despite the iteration count | Change validation to `z.string().min(32)` (256 bits of ASCII) or enforce a minimum entropy check; document the minimum acceptable key length |
| 2 | **Single global key** — all users' credentials are encrypted under the same derived key | A single key leak exposes every user's credentials; there is no blast-radius containment | Derive per-user keys with HKDF (RFC 5869): `info = "cred-kek:" + userId`; this produces independent keys from one master without per-user key storage overhead |
| 3 | **No key rotation** — there is no `keyVersion` column in the `Credential` table | Replacing `ENCRYPTION_KEY` silently breaks all existing credentials with no recovery path | Add a `keyVersion` integer column; implement a gradual re-wrap background job that decrypts with the old key and re-encrypts with the new before retiring the old version |
| 4 | **No envelope encryption** — the derived key encrypts credential values directly | There is no DEK/KEK split; per-record key revocation and vault-backed key hierarchy (recommended by OWASP Key Management Cheat Sheet) are not possible | Adopt envelope encryption: generate a random per-credential DEK, encrypt the DEK with a vault-managed KEK (AWS KMS / HashiCorp Vault), store only the wrapped DEK alongside the ciphertext |

> **Generating a strong key:** Use a cryptographically random 32-byte (256-bit) key:
> ```bash
> openssl rand -hex 32
> ```
> Store the output as the `ENCRYPTION_KEY` environment variable. Never commit this value to source control.

---

## 7.2 Durable Execution Leakage

| # | Issue | Impact | Recommended Remediation |
|---|---|---|---|
| 5 | **Inngest state serialisation** — `step.run("get-credential")` serialises its return value (the encrypted ciphertext) into Inngest's remote durable store | Ciphertext now lives outside the application database in Inngest's infrastructure, extending the trust boundary and the attack surface | Restructure the step so that the credential is fetched and decrypted within the same `step.run` block but the plaintext is **not** returned as the step result; pass only an opaque reference or re-fetch inside downstream steps |
| 6 | **AI telemetry logging** — `experimental_telemetry: { recordInputs: true }` sends full AI prompts to the OTEL collector | Prompts are constructed from `WorkflowContext` which may contain credential values or sensitive business data; logs may be retained in third-party observability platforms | Set `recordInputs: false` (or remove the flag) for any AI step that operates on `WorkflowContext`; if input recording is needed for debugging, scrub sensitive fields before constructing the prompt |

---

## 7.3 API Surface Exposure

| # | Issue | Impact | Recommended Remediation |
|---|---|---|---|
| 7 | **Encrypted value returned to client** — `getOne`, `getMany`, and `getByType` include the `value` field (ciphertext) in the tRPC response | The client has no legitimate use for the ciphertext; returning it unnecessarily increases attack surface and may confuse callers into treating it as a usable value | Explicitly omit `value` from the Prisma `select` in all client-facing queries; decrypt only inside server-side executor paths where plaintext is actually required |

---

## 7.4 Cryptographic Parameter Gaps

| # | Issue | Impact | Recommended Remediation |
|---|---|---|---|
| 8 | **PBKDF2 iterations below OWASP 2024 recommendation** — 100 000 iterations are used; OWASP recommends 220 000 for PBKDF2-HMAC-SHA512 | Reduces work factor for offline dictionary attacks against leaked ciphertext | Increase iteration count to at least 220 000; because the iteration count is re-derived per encrypt call (not stored), this is a drop-in change — existing ciphertext embedded its own salt and can still be decrypted with the old count if the count is stored alongside ciphertext, or migration is performed |
| 9 | **Synchronous PBKDF2** — `pbkdf2Sync` is called during encrypt and decrypt | Blocks the Node.js event loop for the duration of key derivation (~50–100 ms at 100k iterations); under concurrent load this degrades throughput and can cause request timeouts | Replace with the async `pbkdf2` (via `util.promisify`) or use the Web Crypto API's `subtle.deriveBits`; `CryptrAsync` provides a drop-in async alternative |

---

## 7.5 Operational Gaps

| # | Issue | Impact | Recommended Remediation |
|---|---|---|---|
| 10 | **No audit log** — there is no record of when a credential is decrypted or which workflow run triggered it | Impossible to detect credential abuse, satisfy compliance requirements (SOC 2, ISO 27001), or investigate incidents | Emit a structured audit event (to a separate `AuditLog` table or append-only log stream) on every decrypt: `{ credentialId, userId, workflowRunId, timestamp }` |
| 11 | **Schema drift** — the `OPENROUTER` enum value exists in `schema.prisma` but has no corresponding migration file | Prisma's migration history is inconsistent; deploying to a fresh environment via `prisma migrate deploy` will fail or produce an unexpected schema state | Generate and commit a migration for the `OPENROUTER` value; verify `prisma migrate status` reports no drift in all target environments |
| 12 | **No database indexes on `userId` or `type`** — beyond the implicit index on the primary key and the FK constraint, there are no explicit indexes | Credential lookups filtered by `userId` and `type` (the most common query pattern) result in sequential scans as the table grows, increasing latency | Add composite index `(userId, type)` and a single-column index on `userId` via a Prisma migration: `@@index([userId, type])` in `schema.prisma` |

---

# References

1. **Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC** — National Institute of Standards and Technology (NIST). [https://csrc.nist.gov/publications/detail/sp/800-38d/final](https://csrc.nist.gov/publications/detail/sp/800-38d/final). (Accessed: May 2025). _Relevance: Defines the AES-GCM authenticated encryption standard used for encrypting credential values in this implementation._

2. **Cryptographic Storage Cheat Sheet** — OWASP Foundation. [https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html). (Accessed: May 2025). _Relevance: Provides authoritative guidance on algorithm selection, key sizes, and IV handling practices applied throughout the encryption design._

3. **Password Storage Cheat Sheet** — OWASP Foundation. [https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html). (Accessed: May 2025). _Relevance: Source for PBKDF2 minimum iteration count recommendations used when deriving encryption keys from passphrases._

4. **Key Management Cheat Sheet** — OWASP Foundation. [https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html). (Accessed: May 2025). _Relevance: Informs the key lifecycle principles (generation, rotation, destruction) and separation-of-duties practices described in the key management section._

5. **Logging Cheat Sheet** — OWASP Foundation. [https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html). (Accessed: May 2025). _Relevance: Underpins the requirement to never log plaintext credential values or raw encryption keys in application or audit logs._

6. **RFC 5869 — HMAC-based Extract-and-Expand Key Derivation Function (HKDF)** — H. Krawczyk & P. Eronen, Internet Engineering Task Force (IETF). [https://www.rfc-editor.org/rfc/rfc5869](https://www.rfc-editor.org/rfc/rfc5869). (Accessed: May 2025). _Relevance: Specifies the HKDF construction referenced as a secure alternative for deriving per-purpose subkeys from a master encryption key._

7. **RFC 2898 — PKCS #5: Password-Based Cryptography Specification Version 2.0** — Internet Engineering Task Force (IETF). [https://www.rfc-editor.org/rfc/rfc2898](https://www.rfc-editor.org/rfc/rfc2898). (Accessed: May 2025). _Relevance: Formal specification of the PBKDF2 algorithm used for deriving cryptographic keys from user-supplied passphrases or low-entropy secrets._

8. **cryptr — Simple aes-256-gcm encrypt and decrypt for Node.js** — npm Registry. [https://www.npmjs.com/package/cryptr](https://www.npmjs.com/package/cryptr). (Accessed: May 2025). _Relevance: The `cryptr` package is used directly in the codebase (`lib/encryption.ts`) to perform AES-256-GCM encryption and decryption of stored credentials._

9. **step.run Reference — Inngest SDK Documentation** — Inngest Inc. [https://www.inngest.com/docs/reference/functions/step-run](https://www.inngest.com/docs/reference/functions/step-run). (Accessed: May 2025). _Relevance: Documents the `step.run` primitive used in workflow execution functions where credentials are decrypted immediately before use and never persisted in step state._

10. **Security Guidelines — Inngest Documentation** — Inngest Inc. [https://www.inngest.com/docs/guidelines/security](https://www.inngest.com/docs/guidelines/security). (Accessed: May 2025). _Relevance: Official Inngest guidance on handling sensitive data within durable functions, informing how credentials are scoped within step boundaries._

11. **AI SDK Core Telemetry — Vercel AI SDK Documentation** — Vercel Inc. [https://sdk.vercel.ai/docs/ai-sdk-core/telemetry](https://sdk.vercel.ai/docs/ai-sdk-core/telemetry). (Accessed: May 2025). _Relevance: Highlights telemetry data emitted by the Vercel AI SDK, relevant to ensuring API keys and credentials are not inadvertently captured in telemetry payloads._

12. **Envelope Encryption — AWS Key Management Service Developer Guide** — Amazon Web Services (AWS). [https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html#enveloping](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html#enveloping). (Accessed: May 2025). _Relevance: Explains the envelope encryption pattern used as a reference architecture for key hierarchy design, separating data encryption keys (DEKs) from key encryption keys (KEKs)._

13. **Transit Secrets Engine — HashiCorp Vault Documentation** — HashiCorp. [https://developer.hashicorp.com/vault/docs/secrets/transit](https://developer.hashicorp.com/vault/docs/secrets/transit). (Accessed: May 2025). _Relevance: Describes an external encryption-as-a-service approach referenced as a future migration path for centralising key management at scale._

14. **Recommendation for Key Management: Part 1 — General (Rev. 5)** — National Institute of Standards and Technology (NIST). [https://csrc.nist.gov/publications/detail/sp/800-57-part-1/rev-5/final](https://csrc.nist.gov/publications/detail/sp/800-57-part-1/rev-5/final). (Accessed: May 2025). _Relevance: Provides NIST-recommended cryptoperiods and key strength guidelines used to define key rotation schedules and algorithm choices in this wiki._

15. **crypto — Node.js API Documentation** — OpenJS Foundation / Node.js Contributors. [https://nodejs.org/api/crypto.html](https://nodejs.org/api/crypto.html). (Accessed: May 2025). _Relevance: Reference for the native Node.js `crypto` module APIs used alongside `cryptr` for secure random IV generation and HMAC operations._

16. **Row Security Policies — PostgreSQL Documentation** — The PostgreSQL Global Development Group. [https://www.postgresql.org/docs/current/ddl-rowsecurity.html](https://www.postgresql.org/docs/current/ddl-rowsecurity.html). (Accessed: May 2025). _Relevance: Documents PostgreSQL Row-Level Security (RLS) referenced as a defence-in-depth database control to restrict credential row access by tenant or user context._
