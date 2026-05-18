# Overview

[Polar.sh](https://polar.sh) is a full billing infrastructure platform and Merchant of Record (MoR). As MoR, Polar handles tax collection, fraud prevention, and chargeback liability on behalf of the business — the application only needs to integrate the SDK and enforce access based on subscription state.

In this project, Polar provides:

- **Hosted checkout** — Polar-managed payment pages for subscriptions
- **Customer portal** — Self-service subscription management (cancel, update payment method)
- **Subscription gating** — Two operations (`workflows.create`, `credentials.create`) require an active subscription
- **Webhook delivery** — Polar pushes billing events to the application to keep state current

Polar is the **sole source of truth** for all billing state. There are no subscription, plan, or customer models in the local database.

Polar's pricing is 4% + 40¢ per transaction with no monthly platform fees. [1]

---

# Feature Toggle

A single environment variable, `NEXT_PUBLIC_ENABLE_POLAR`, gates the entire Polar stack. Its default value is `"true"`.

| Value         | Behaviour                                 |
| ------------- | ----------------------------------------- |
| `"true"`      | Full billing enforcement enabled          |
| Anything else | Polar disabled; all users get open access |

When Polar is **disabled**, the following changes apply across the codebase:

| Location                                           | Behaviour when disabled                                  |
| -------------------------------------------------- | -------------------------------------------------------- |
| `lib/auth.ts`                                      | `polar()` plugin is not added to Better Auth             |
| `lib/auth-client.ts`                               | `polarClient()` plugin is not added to the auth client   |
| `trpc/init.ts`                                     | `premiumProcedure` skips the subscription check entirely |
| `features/subscriptions/hooks/use-subscription.ts` | `useHasActiveSubscription` always returns `true`         |
| `components/app-sidebar.tsx`                       | Upgrade CTA is hidden                                    |

**When to disable:** local development without a Polar account, CI environments, or integration tests where billing should not block operations.

> Because this variable is prefixed `NEXT_PUBLIC_`, its value is embedded into the client bundle at build time. Changing it requires a rebuild.

---

# Architecture

## Component diagram

```mermaid
graph TD
    User["User (Browser)"]

    subgraph Next.js App
        AuthRoute["/api/auth/[...all]"]
        tRPC["tRPC Router\n(premiumProcedure)"]
        SidebarCTA["Sidebar Upgrade CTA"]
        UpgradeModal["Upgrade Modal"]
        BetterAuth["Better Auth\n(@polar-sh/better-auth plugin)"]
        PolarSDK["Polar SDK Client\n(lib/polar.ts)"]
    end

    subgraph Polar Platform
        PolarAPI["Polar API"]
        PolarCheckout["Hosted Checkout"]
        PolarWebhook["Webhook Delivery"]
    end

    User -->|"Signs up"| AuthRoute
    AuthRoute --> BetterAuth
    BetterAuth -->|"createCustomerOnSignUp"| PolarSDK
    PolarSDK --> PolarAPI

    User -->|"Calls gated tRPC operation"| tRPC
    tRPC -->|"getStateExternal(externalId)"| PolarSDK
    PolarSDK --> PolarAPI
    PolarAPI -->|"No active subscription"| tRPC
    tRPC -.->|"TRPCClientError FORBIDDEN\n(client catches)"| UpgradeModal

    User -->|"Clicks upgrade"| SidebarCTA
    SidebarCTA -->|"authClient.checkout({ slug })"| AuthRoute
    AuthRoute -->|"Redirect"| PolarCheckout
    PolarCheckout -->|"Payment complete"| PolarWebhook
    PolarWebhook -->|"POST /api/auth/polar/webhooks"| AuthRoute
    AuthRoute --> BetterAuth
```

## Component descriptions

| Component                | File                                               | Role                                                                         |
| ------------------------ | -------------------------------------------------- | ---------------------------------------------------------------------------- |
| Polar SDK client         | `lib/polar.ts`                                     | Singleton `Polar` instance used by auth and tRPC                             |
| Better Auth polar plugin | `lib/auth.ts`                                      | Binds Polar to the auth layer; handles checkout, portal, webhooks            |
| Auth client polar plugin | `lib/auth-client.ts`                               | Exposes `authClient.checkout()`, `authClient.customer.state()` on the client |
| `premiumProcedure`       | `trpc/init.ts`                                     | tRPC middleware that enforces an active subscription                         |
| Subscription hooks       | `features/subscriptions/hooks/use-subscription.ts` | React hooks for reading subscription state                                   |
| Upgrade modal            | `components/upgrade-modal.tsx`                     | Shown when `premiumProcedure` throws `FORBIDDEN`                             |
| Sidebar CTA              | `components/app-sidebar.tsx`                       | Prompts free users to upgrade                                                |

---

# Better Auth Integration


The `@polar-sh/better-auth` package [7] integrates Polar directly into the Better Auth plugin system. This means all Polar HTTP traffic — checkout redirects, portal redirects, customer state reads, and webhooks — is handled by the single catch-all route `/api/auth/[...all]`, with no additional API routes required.

## Server-side (`lib/auth.ts`)

```ts
polar({
  client: polarClient,
  createCustomerOnSignUp: true,
  use: [
    checkout({
      products: [
        {
          productId: env.POLAR_PRODUCT_ID,
          slug: env.NEXT_PUBLIC_POLAR_PRODUCT_SLUG,
        },
      ],
      successUrl: env.POLAR_SUCCESS_URL,
      authenticatedUsersOnly: true,
    }),
    portal(),
  ],
})
```

- **`createCustomerOnSignUp: true`** — When a new user signs up via Better Auth, the plugin automatically creates a corresponding Polar customer. The Better Auth `user.id` is stored as the Polar customer's `externalId`.
- **`checkout()`** — Sub-plugin that maps a `slug` alias (from `NEXT_PUBLIC_POLAR_PRODUCT_SLUG`) to a Polar `productId` and returns a hosted checkout URL. `authenticatedUsersOnly: true` prevents anonymous checkouts.
- **`portal()`** — Sub-plugin that returns a Polar customer portal URL for self-service billing management.

## Client-side (`lib/auth-client.ts`)

```ts
polarClient()
```

Exposes the following methods on `authClient`:

| Method                          | Description                                                                       |
| ------------------------------- | --------------------------------------------------------------------------------- |
| `authClient.checkout({ slug })` | Redirects the user to the Polar hosted checkout for the given product slug        |
| `authClient.customer.state()`   | Returns the full `CustomerState` object (subscriptions, benefits, meter balances) |
| `authClient.customer.portal()`  | Redirects to the Polar customer self-service portal                               |

## `externalId` mapping

Rather than storing a Polar customer ID in the local database, the integration uses Polar's `externalId` field. This field is immutable once set [5] and allows direct API lookups without a mapping table:

```
Better Auth user.id  ←→  Polar customer externalId
```

All server-side subscription checks use `getStateExternal({ externalId: userId })` to look up the customer by their Better Auth user ID.

---

# Subscription Enforcement

## tRPC procedure tiers (`trpc/init.ts`)

| Procedure            | Requires session | Requires subscription |
| -------------------- | ---------------- | --------------------- |
| `publicProcedure`    | No               | No                    |
| `protectedProcedure` | Yes              | No                    |
| `premiumProcedure`   | Yes              | Yes                   |

`premiumProcedure` extends `protectedProcedure` with a middleware that:

1. Calls `polarClient.customers.getStateExternal({ externalId: userId })`
2. Checks that `activeSubscriptions.length > 0`
3. Throws `TRPCError({ code: "FORBIDDEN" })` if no active subscription is found

When `NEXT_PUBLIC_ENABLE_POLAR !== "true"`, step 1–3 are skipped entirely.

## Gated operations

| Operation            | Procedure          |
| -------------------- | ------------------ |
| `workflows.create`   | `premiumProcedure` |
| `credentials.create` | `premiumProcedure` |

## Client-side enforcement (`features/subscriptions/hooks/use-subscription.ts`)

```ts
// Raw hook — returns full CustomerState from Polar API
useSubscription(): CustomerState | undefined

// Derived boolean hook
useHasActiveSubscription(): boolean
```

`useHasActiveSubscription` returns `activeSubscriptions.length > 0` (or always `true` when Polar is disabled).

## Upgrade modal (`components/upgrade-modal.tsx`)

When a tRPC call to a `premiumProcedure` fails with `FORBIDDEN`, the client catches the `TRPCClientError` and calls `useUpgradeModal` (see `hooks/use-upgrade-modal.tsx`) to display the upgrade modal. The modal's CTA triggers `authClient.checkout({ slug: env.NEXT_PUBLIC_POLAR_PRODUCT_SLUG })`.

---

# Checkout & Upgrade Flow

```mermaid
sequenceDiagram
    participant U as User
    participant App as Next.js App
    participant Polar as Polar Platform

    U->>App: Clicks "Upgrade" (sidebar CTA or upgrade modal)
    App->>App: authClient.checkout({ slug: NEXT_PUBLIC_POLAR_PRODUCT_SLUG })
    U->>App: GET /api/auth/checkout?slug=...
    App->>Polar: Create checkout session (productId resolved from slug)
    Polar-->>App: Checkout session URL
    App-->>U: 302 Redirect to Polar hosted checkout
    U->>Polar: Enters payment details & confirms
    Polar-->>App: POST /api/auth/polar/webhooks (subscription.created / subscription.active)
    App->>App: @polar-sh/better-auth verifies HMAC signature and acknowledges event
    U->>App: Next request to gated route
    App->>Polar: GET /v1/customers/external/{userId}/state
    Polar-->>App: CustomerState (activeSubscriptions.length > 0)
    App-->>U: Access granted
```

**Step-by-step:**

1. User clicks the upgrade CTA in the sidebar (`components/app-sidebar.tsx`) or the upgrade modal (`components/upgrade-modal.tsx`).
2. `authClient.checkout({ slug: env.NEXT_PUBLIC_POLAR_PRODUCT_SLUG })` is called on the client.
3. The `@polar-sh/better-auth` plugin resolves the `slug` to a Polar product ID and returns a redirect to the Polar hosted checkout page.
4. The user completes payment on Polar's hosted page.
5. Polar delivers a `subscription.created` (and subsequently `subscription.active`) webhook to `/api/auth/polar/webhooks`.
6. The `@polar-sh/better-auth` plugin verifies the HMAC signature and acknowledges the event. No local database write occurs.
7. On the user's next request to a `premiumProcedure`, `getStateExternal` returns an active subscription and access is granted.

> There is no polling or optimistic update. Access is only granted after the user makes a new request to a gated operation, which triggers a fresh live check against the Polar API.

---

# Webhook Processing

All Polar webhooks are delivered to `/api/auth/polar/webhooks`, which is handled internally by the `@polar-sh/better-auth` plugin. **No custom webhook handler exists in this project.**

## How it works

1. Polar sends a signed `POST` request to `/api/auth/polar/webhooks`.
2. The `@polar-sh/better-auth` plugin verifies the HMAC signature using `POLAR_WEBHOOK_SECRET`.
3. The plugin processes the event (e.g., activates subscription, revokes access).
4. No application code is involved.

## Webhook spec

Polar follows the Standard Webhooks specification [10] for HMAC signing. Polar retries failed deliveries up to 10 times with exponential backoff. [4]

## Key event types

| Event                                   | Description                                              |
| --------------------------------------- | -------------------------------------------------------- |
| `subscription.created`                  | New subscription created (payment not yet confirmed)     |
| `subscription.active`                   | Subscription payment confirmed; access should be granted |
| `subscription.canceled`                 | Subscription set to cancel at period end                 |
| `subscription.revoked`                  | Subscription immediately terminated                      |
| `customer.created`                      | New Polar customer created                               |
| `customer.state_changed`                | Customer's active benefits or subscriptions changed      |
| `checkout.created` / `checkout.updated` | Checkout session lifecycle events                        |

For the full list of events, see [4].

---

# Data Architecture

## No local billing storage

`prisma/schema.prisma` contains **no** subscription, plan, or customer models. The application never writes billing state to its own database.

## Polar as source of truth

All billing state is queried live from the Polar API at the point of access enforcement:

```
premiumProcedure → getStateExternal(userId) → Polar API → CustomerState
```

This means:

- Subscription status is always current (no stale cache issues)
- There is no sync job or background process to maintain
- A Polar API outage would block access to gated operations

## `externalId` as the user link

```
Local DB: users.id  ──────►  Polar: customer.externalId
```

The `externalId` field is immutable once set on a Polar customer [5]. No join table or mapping column is required in the local schema.

---

# Environment Variables

| Variable                         | Side                         | Description                                                                                                                         |
| -------------------------------- | ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `POLAR_ACCESS_TOKEN`             | Server only                  | Polar API key. Used by `lib/polar.ts` to initialise the SDK client                                                                  |
| `POLAR_WEBHOOK_SECRET`           | Server only                  | HMAC secret for verifying incoming webhook signatures                                                                               |
| `POLAR_SUCCESS_URL`              | Server only                  | URL to redirect users to after a successful checkout                                                                                |
| `POLAR_PRODUCT_ID`               | Server only                  | Polar product UUID to map to the checkout slug                                                                                      |
| `NEXT_PUBLIC_POLAR_PRODUCT_SLUG` | Client + Server (build-time) | Friendly slug alias for the product, passed to `authClient.checkout({ slug })`                                                      |
| `NEXT_PUBLIC_ENABLE_POLAR`       | Client + Server (build-time) | Set to `"true"` to enable billing enforcement. Any other value disables Polar entirely. Embedded in the client bundle at build time |

> `POLAR_WEBHOOK_SECRET` is consumed directly by the `@polar-sh/better-auth` plugin and is **not** declared in the project's `lib/env.ts` Zod validation schema. Ensure it is set in your deployment environment manually.

---

# Known Issues & Notes

## `server` hardcoded to `"sandbox"` in `lib/polar.ts`

```ts
// lib/polar.ts
new Polar({ accessToken: POLAR_ACCESS_TOKEN, server: "sandbox" })
```

The Polar SDK client is hardcoded to the sandbox environment. The sandbox and production environments are **completely isolated** — a production access token used against the sandbox will fail, and sandbox customer/subscription data will never appear in production [3].

**Impact:** If `POLAR_ACCESS_TOKEN` is a production key, all API calls will fail silently or return unexpected errors. If a production deployment goes live without changing this value, no real payments will be processed.

**Fix:** Change `server` to `"production"` (or omit it, as production is the default) for any non-sandbox deployment. Consider deriving the value from an environment variable:

```ts
new Polar({
  accessToken: env.POLAR_ACCESS_TOKEN,
  server: env.POLAR_ENVIRONMENT === "production" ? "production" : "sandbox",
})
```

## `NEXT_PUBLIC_POLAR_PRODUCT_SLUG` not validated at startup

The `NEXT_PUBLIC_POLAR_PRODUCT_SLUG` env var (used as the checkout slug in `authClient.checkout({ slug })`) is declared in `lib/env.ts` but not surfaced in any startup validation output. If misconfigured, the checkout redirect will silently fail with no product selected.

## Subscription checks fail closed

If the Polar API is unavailable when `premiumProcedure` calls `getStateExternal`, the error will propagate as a tRPC server error and access will be **denied** (fail-closed behaviour). There is no fallback to allow access during outages.

---

# References

1. [Polar.sh Documentation](https://polar.sh/docs/introduction)
2. [Polar API Reference](https://polar.sh/docs/api-reference/introduction)
3. [Polar Sandbox Environment](https://polar.sh/docs/integrate/sandbox)
4. [Polar Webhook Events](https://polar.sh/docs/integrate/webhooks/events)
5. [Polar Customer External ID API](https://polar.sh/docs/api-reference/customers/get-external)
6. [Polar Next.js Guide](https://polar.sh/docs/guides/nextjs)
7. [@polar-sh/better-auth Plugin (Better Auth Docs)](https://www.better-auth.com/docs/plugins/polar)
8. [@polar-sh/better-auth Source (GitHub)](https://github.com/polarsource/polar-adapters/tree/main/packages/polar-betterauth)
9. [Better Auth Documentation](https://www.better-auth.com/docs)
10. [Standard Webhooks Specification](https://www.standardwebhooks.com/)