#  Overview

Authentication in this project is handled by **Better Auth**, a TypeScript-first, framework-agnostic authentication library. It was chosen over alternatives such as Auth.js (NextAuth), Supabase Auth, and Clerk for four principal reasons. First, it is entirely self-hosted — no external authentication service is involved, so user data lives exclusively in the project's own PostgreSQL database. Second, sessions and credentials are stored through a configurable database adapter, which means the application retains full control over every record and can revoke access immediately by deleting a row. Third, Better Auth provides end-to-end TypeScript type inference: the client SDK's method signatures are derived directly from the server configuration at compile time, so type errors are caught before the application ever runs. Fourth, the library is composable by design — a lean core is extended through opt-in plugins, keeping the dependency footprint proportional to what the project actually uses.

The capabilities currently active in this project are:

- **Email and password** — users may register and sign in using a conventional email address and password credential.
- **GitHub OAuth** — users may authenticate via their GitHub account using the OAuth 2.0 Authorisation Code Flow.
- **Google OAuth** — users may authenticate via their Google account using OpenID Connect.
- **Polar billing integration** — upon sign-up, a corresponding Polar customer record is created automatically, enabling subscription management and checkout flows.

The following capabilities are intentionally not enabled in this deployment: email address verification, two-factor authentication, magic link sign-in, password reset emails, and passkey support. This reflects a deliberate scoping decision to minimise operational complexity during the current phase of the project; none of these omissions represent a permanent architectural constraint.

The overall architecture places Better Auth on the Next.js server, where it is initialised with a Prisma adapter that connects to a PostgreSQL database. The Next.js App Router handles routing to authentication pages and API endpoints; Better Auth manages all credential verification, session creation, and OAuth exchanges; and Prisma persists every user, session, and account record to the database. The client side communicates with the Better Auth server exclusively through a typed client instance, which calls the Better Auth API routes mounted within the Next.js application.

---

#  Authentication Methods

##  Email and Password

Users may create an account by providing an email address and a password. On the server, the submitted password is immediately hashed using **scrypt**, a memory-hard key derivation function that is resistant to GPU-accelerated brute-force attacks. The plaintext password is never persisted; only the derived hash is stored, and it is placed in the account record rather than the user record, keeping credential data clearly separated from identity data.

A notable aspect of the registration configuration is `autoSignIn`. When a new account is created successfully, Better Auth establishes a session immediately without requiring the user to complete a separate sign-in step. This removes unnecessary friction from the onboarding journey and is appropriate here because there is no email verification gate; the user is considered active and authenticated the moment their account is written to the database.

Email verification is not enforced in this deployment. As a consequence, a user may supply any well-formed email address during registration and gain access without confirming ownership of that address. This is an accepted trade-off for the current scope of the project, and the architecture does not prevent email verification from being added as a future requirement.

To guard against user enumeration, error responses from both the sign-up and sign-in endpoints are intentionally generic. A failed sign-in attempt returns the same message regardless of whether the email address does not exist or the password is incorrect; this prevents an attacker from using the authentication endpoint to probe which email addresses are registered in the system.

The data model underpinning email and password authentication, along with OAuth and sessions, is illustrated below.

```mermaid
erDiagram
    USER {
        string id PK
        string name
        string email
        boolean emailVerified
        string image
        datetime createdAt
        datetime updatedAt
    }
    SESSION {
        string id PK
        string userId FK
        string token
        datetime expiresAt
        string ipAddress
        string userAgent
    }
    ACCOUNT {
        string id PK
        string userId FK
        string accountId
        string providerId
        string password
        string accessToken
        string refreshToken
        datetime accessTokenExpiresAt
        datetime refreshTokenExpiresAt
        string scope
        string idToken
    }
    VERIFICATION {
        string id PK
        string identifier
        string value
        datetime expiresAt
    }
    USER ||--o{ SESSION : "has"
    USER ||--o{ ACCOUNT : "has"
```

The `USER` table holds the canonical identity for each person. The `SESSION` table stores active sessions keyed by a cryptographically random token, enabling immediate revocation by row deletion. The `ACCOUNT` table holds one row per authentication method per user, making it the home for both hashed passwords (for credential sign-ins) and OAuth tokens (for social sign-ins). The `VERIFICATION` table supports time-limited tokens such as OAuth state parameters, ensuring that cross-site request forgery attempts are rejected.

---

##  GitHub OAuth

GitHub is configured as a social identity provider, allowing users to authenticate by delegating credential verification to GitHub rather than supplying a password directly. The exchange uses the **OAuth 2.0 Authorisation Code Flow**: the user is redirected to GitHub, approves the requested permissions, and is returned to the application with a short-lived authorisation code that the server exchanges for an access token.

The application's GitHub client credentials — the client identifier and client secret — are supplied exclusively through server-side environment variables. The client secret is never transmitted to the browser at any point in the exchange; this ensures that a compromised client cannot be used to impersonate the application.

After a successful authorisation, GitHub provides the user's profile data — including display name, avatar URL, and email address — which Better Auth uses to populate or update the corresponding user and account records. If an account record for this GitHub identity does not yet exist, one is created. If the email address returned by GitHub matches an existing user in the database, the OAuth account is linked to that user rather than creating a duplicate — this behaviour is described in detail in section 2.4.

---

##  Google OAuth

Google is configured as a social identity provider following the same structural pattern as GitHub. Authentication proceeds via **OpenID Connect**, which layers an identity layer on top of OAuth 2.0 and returns a signed identity token (`id_token`) alongside the standard access token. Better Auth verifies this identity token on the server to confirm the authenticity of the user's Google identity before creating or updating any records. The `email` and `profile` scopes are requested, providing access to the user's verified email address, display name, and avatar image.

As with GitHub, the Google client credentials are held exclusively in server-side environment variables and are never exposed to the client. Both GitHub and Google are treated as optional providers: the application continues to operate correctly using email and password alone if either or both sets of credentials are absent from the environment.

---

##  Account Linking

A single user entity may be associated with multiple account records — one for each authentication method the user has used. This structure allows the same person to sign in via GitHub on one occasion and via Google or email and password on another, without ever encountering duplicate profiles or being forced to choose a single canonical sign-in method.

Automatic account linking is the mechanism that makes this possible. When a user initiates an OAuth sign-in and the email address returned by the identity provider matches an email address already present in the user table, Better Auth links the new account record to the existing user rather than creating a second user record. The result is that the user's history, subscriptions, and any other user-scoped data remain intact and accessible regardless of which authentication method they use on a given day.

The data model consequence is visible in the entity diagram in section 2.1: the `ACCOUNT` table has a many-to-one relationship with the `USER` table. Each row in `ACCOUNT` carries a `providerId` column that identifies the source of the credential — `"credential"` for email and password, `"github"` for GitHub, and `"google"` for Google — allowing the application to enumerate exactly which sign-in methods are available to any given user.

---

#  Authentication Flows

This section documents the end-to-end sequence of events for each supported authentication action. Each flow is described in prose, with a diagram following to make the sequence explicit. Understanding these flows is useful both for debugging authentication issues and for reasoning about the security model — the two concerns are closely intertwined.

---

##  Email/Password Sign-Up Flow

When a visitor submits the registration form, the first gate is client-side validation: before any network request is made, the form library evaluates the submitted values against a Zod schema. This matters for two reasons — it gives the user immediate, specific feedback (for example, "please enter a valid email address") without a round-trip to the server, and it means malformed requests are never sent unnecessarily. Only once all fields satisfy the schema does the client proceed to contact the authentication API.

On the server, Better Auth receives the validated credentials and first checks whether the submitted email address is already associated with an existing account. If it is, a generic error is returned rather than a specific "email already in use" message — this protects against user enumeration, ensuring that an attacker cannot probe the system to discover which email addresses are registered. If the email is new, the password is hashed using scrypt, a memory-hard algorithm chosen precisely because its computational cost makes large-scale brute-force attacks impractical. Critically, the plaintext password is discarded immediately after hashing and is never written to the database in any form.

With the user record created, Better Auth's `autoSignIn` configuration means a session is established at this point rather than requiring a separate sign-in step. This reduces onboarding friction without compromising security: the user who just registered is the same party who just proved knowledge of the password. If the Polar billing integration is enabled via the environment feature flag, a corresponding Polar customer record is created synchronously at this stage — the application's user identifier serves as the external customer reference, so no additional mapping is ever needed. When billing is not enabled, this step is skipped entirely.

Finally, a signed session cookie is written to the browser response. The cookie is marked `httpOnly`, which means browser JavaScript cannot read or modify it; this is the primary defence against cross-site scripting attacks stealing the session token. The user is then redirected to the application home page.

```mermaid
flowchart TD
    A([User submits registration form]) --> B{Client-side validation}
    B -- Invalid --> C([Show field errors])
    B -- Valid --> D[POST to Better Auth API]
    D --> E{Email already exists?}
    E -- Yes --> F([Return generic error])
    E -- No --> G[Hash password with scrypt]
    G --> H[Create User record in database]
    H --> I{Polar enabled?}
    I -- Yes --> J[Create Polar customer]
    I -- No --> K[Create Session record]
    J --> K
    K --> L[Set signed session cookie]
    L --> M([Redirect to application home page])
```

---

##  Email/Password Sign-In Flow

The sign-in flow is intentionally simpler than sign-up, but its security properties are equally deliberate. The user submits their email address and password; the client validates the email as a properly formatted address and checks that the password is non-empty before sending the request to the Better Auth API, since the server is the authoritative source of truth here.

Better Auth looks up the user record by email address. If no matching record is found, it returns the same generic error message — "invalid email or password" — as it would if the password were wrong. This parity of response is a critical security property: it means an attacker submitting known email addresses cannot distinguish "that email is not registered" from "that email is registered but the password is wrong". Without this protection, the sign-in endpoint would become a user enumeration oracle.

When a matching user record is found, the submitted password is run through the same scrypt algorithm and the result is compared to the stored hash. A cryptographically constant-time comparison is used here to prevent timing attacks that could otherwise leak whether a hash comparison succeeded partway through. If the hashes do not match, the same generic error is returned.

On a successful match, Better Auth creates a new session record in the database. The value placed in the session cookie is a cryptographically random token — it is a reference that points to the session row, not the session data itself. This is an important distinction: the cookie does not contain the user's identity or any claim about their permissions; it contains only a random string that has no meaning outside the database. The signed session cookie is set and the user is redirected to the application home page.

```mermaid
flowchart TD
    A([User submits login form]) --> B[POST to Better Auth API]
    B --> C{User record found?}
    C -- No --> D([Return generic error])
    C -- Yes --> E[Verify scrypt hash]
    E -- Mismatch --> D
    E -- Match --> F[Create Session record in database]
    F --> G[Set signed session cookie]
    G --> H([Redirect to application home page])
```

---

##  OAuth Flow (GitHub and Google)

The OAuth 2.0 Authorisation Code Flow with PKCE (Proof Key for Code Exchange) is used for both GitHub and Google sign-in. PKCE is the mechanism that ensures the browser never needs to handle the application's client secret — and therefore, even if the authorisation code is intercepted in transit, it cannot be exchanged for tokens by a third party. The browser generates a random code verifier and derives a code challenge from it; the challenge is sent to the provider, but only the original verifier — held by the server — can complete the exchange.

When the user clicks "Sign in with GitHub" or "Sign in with Google", Better Auth generates both a PKCE code verifier and a state parameter. The state parameter serves as a CSRF token for the OAuth flow: it is stored in two places simultaneously — in the database (in the verification table) and in a signed cookie on the browser. Both copies must match when the callback arrives, and this double-verification is what makes the flow resistant to cross-site request forgery attacks that attempt to hijack the authorisation callback.

The browser is then redirected to the provider's authorisation endpoint with the code challenge and the state parameter embedded in the URL. The user authenticates with the provider (or simply grants access if they are already signed in), and the provider redirects the browser back to the application's callback URL, appending an authorisation code and the state parameter.

Better Auth's callback handler first verifies the state parameter against both the database row and the signed cookie; a mismatch causes the flow to be aborted. Assuming the state is valid, Better Auth performs the code exchange directly from the server to the provider — the browser is not involved in this request, which means the access token and the client secret never pass through the browser at any point. Better Auth then fetches the user's profile from the provider using the access token.

With the profile data in hand — typically a name, email address, and avatar URL — Better Auth performs an upsert: if the returned email address already exists in the system, the new OAuth account record is linked to the existing user rather than creating a duplicate. This account linking means a user who previously registered with a password can later sign in with GitHub using the same email, and both methods will resolve to the same user record. A new session record is created and the signed session cookie is set before the user is redirected to the application home page.

```mermaid
sequenceDiagram
    participant Browser
    participant Better Auth
    participant OAuth Provider
    participant Database

    Browser->>Better Auth: Click "Sign in with GitHub / Google"
    Better Auth->>Database: Store PKCE verifier + state parameter
    Better Auth-->>Browser: Redirect to provider with code_challenge + state
    Browser->>OAuth Provider: User authorises application
    OAuth Provider-->>Browser: Redirect back with authorisation code + state
    Browser->>Better Auth: Forward code + state
    Better Auth->>Database: Verify state parameter
    Better Auth->>OAuth Provider: Exchange code for tokens (server-to-server)
    OAuth Provider-->>Better Auth: Access token + ID token
    Better Auth->>OAuth Provider: Fetch user profile
    OAuth Provider-->>Better Auth: name, email, avatar
    Better Auth->>Database: Upsert User + Account records
    Better Auth->>Database: Create Session record
    Better Auth-->>Browser: Set session cookie + redirect to home page
```

---

##  Sign-Out Flow

Sign-out is a server-side operation, which is worth emphasising because it means the invalidation of the session is immediate and permanent — there is no grace period during which the old token remains usable. When the user triggers sign-out, a request is sent to the Better Auth sign-out API.

Better Auth deletes the session row from the database. Because every authenticated request resolves the session token to this database row, a row that no longer exists will fail validation — the token is effectively dead the moment the row is gone. There is no token revocation list to maintain, no expiry window to wait for; the session ceases to exist at the instant of deletion.

The session cookie is then cleared by the server sending a response that overwrites the cookie with an empty value and a past expiry date. This server-side clearing is necessary precisely because the cookie is `httpOnly`: client-side JavaScript cannot write to or delete `httpOnly` cookies, which is what makes them secure against XSS, but it also means the browser cannot clean up after itself when the user signs out. The server must be responsible for this.

Any requests that are already in flight at the moment of sign-out — for example, a tRPC query that was dispatched a split second before the user clicked sign out — will receive an authentication error when Better Auth attempts to resolve the now-deleted session token. The application handles this gracefully by redirecting unauthenticated responses to the login page.

```mermaid
flowchart LR
    A([User clicks sign out]) --> B[POST to Better Auth sign-out API]
    B --> C[Delete Session record from database]
    C --> D[Clear session cookie]
    D --> E([Redirect to login page])
```

---

#  Session Management

##  Session Architecture

Better Auth uses **cookie-based, database-backed sessions** as its default session strategy. When a user authenticates — whether via email and password or an OAuth provider — the server generates a cryptographically random opaque token and writes a session record to the database. That token, and only that token, is placed in a signed `httpOnly` cookie on the user's browser. The session record itself, which holds the associated user identifier, creation timestamp, expiry, and optional metadata such as IP address and user agent, lives entirely in the database.

On every subsequent request, Better Auth reads the session token from the cookie and performs a database lookup to retrieve the full session and user objects. No meaningful information is stored in the cookie itself — it is simply a key that points to the authoritative record in the database. This design choice has a significant security consequence: because the session is owned by the database, it can be revoked immediately and unconditionally by deleting the corresponding row. There is no grace period, no propagation delay, and no need for a deny-list.

This stands in deliberate contrast to JSON Web Tokens (JWTs), which are self-contained and cryptographically signed. A valid JWT remains valid until its embedded expiry timestamp passes, regardless of whether the issuer wishes to invalidate it. Revoking a JWT before expiry requires maintaining a deny-list of invalidated token identifiers — additional infrastructure that introduces its own consistency and scalability concerns. Database-backed sessions avoid this entirely.

```mermaid
flowchart LR
    subgraph Browser
        C[Signed session cookie]
    end
    subgraph Next.js Server
        D[Read cookie from request]
        E[Query database for session token]
        F[Return session + user object]
    end
    subgraph Database
        G[(Session table)]
        H[(User table)]
    end

    C --> D
    D --> E
    E --> G
    G --> F
    F --> H
    H --> F
```

---

##  Session Lifecycle and Expiry

Sessions are created at the moment of successful authentication and carry a default expiry of seven days. Rather than issuing a new session on each request, Better Auth uses a **rolling session** strategy: whenever a valid session is used and a configurable update threshold has been reached (defaulting to one day), the expiry timestamp is silently extended. This means a user who signs in once and continues to use the application regularly will rarely, if ever, need to re-authenticate — the session renews itself through use, providing a smooth experience without sacrificing control.

Expiry is passive rather than proactive. The application does not run a background job to sweep the database for stale session rows; instead, expired sessions are simply ignored when they are encountered during a lookup. A session whose `expiresAt` timestamp has passed is treated as though it does not exist, and the user is directed to sign in again. This approach keeps the database schema and session management code simple, at the cost of accumulating expired rows over time — a trade-off that is acceptable for a project at this scale.

Immediate revocation is achieved by signing out, which deletes the session row from the database. From the moment of deletion, no further request carrying that session token will produce a valid session object, regardless of the cookie's remaining validity window. This gives users and administrators a reliable mechanism for terminating sessions on demand.

```mermaid
stateDiagram-v2
    [*] --> Active : Session created (sign-in or registration)
    Active --> Active : Request made — expiry extended (rolling)
    Active --> Expired : No activity for 7 days
    Active --> Revoked : User signs out
    Expired --> [*] : Ignored on next lookup
    Revoked --> [*] : Row deleted from database
```

---

##  Server-Side Session Access

In React Server Components and server-side route handlers, the session is retrieved by passing the current request's headers to Better Auth's session resolution method. Better Auth reads the cookie header, extracts the session token, and returns the full session and user objects synchronously within the render cycle. The result is available immediately for use in server-rendered output and redirect decisions — no client round-trip is required.

Route protection is applied **per page** rather than at a centralised gateway. The project does not include a Next.js middleware file that intercepts every request; instead, each protected page calls an `requireAuth` utility function at the top of its render cycle. If the session lookup returns no valid session, the user is redirected immediately to the login page before any content is rendered. This approach trades a small amount of repetition for clarity: the protection intent is visible directly in each page file, making it straightforward to audit which routes require authentication and which do not.

Auth pages — login and registration — apply the inverse guard. Each checks whether a valid session already exists and, if one is found, redirects the user to the application home page. This prevents an authenticated user from landing on the sign-in screen unnecessarily, and ensures that the post-authentication redirect target is always the application proper rather than a stale auth page.

```mermaid
flowchart TD
    A([Incoming request]) --> B{Route type}
    B -- Auth page login/register --> C[Fetch session]
    B -- Protected page --> D[Fetch session]
    C --> E{Session valid?}
    E -- Yes --> F([Redirect to application home page])
    E -- No --> G([Render auth page])
    D --> H{Session valid?}
    H -- No --> I([Redirect to login])
    H -- Yes --> J([Render protected page])
```

---

##  Client-Side Session Access

The Better Auth React client exposes a `useSession` hook that provides reactive access to the current session and user state from within client components. The hook is the canonical way to display user-specific information in the browser — the user's name, avatar, and email are all sourced from the session object it returns — and it is also the basis for conditional UI logic, such as determining whether to show the upgrade prompt to a user who does not hold an active subscription.

Internally, the hook is backed by a lightweight fetch to Better Auth's session endpoint; the first call resolves and populates a shared in-memory cache, and subsequent calls within the same component tree read from that cache without issuing additional network requests. This means that multiple components on the same page can independently call `useSession` without incurring redundant fetches, keeping the client-side session access pattern both simple and efficient.

---

##  tRPC Integration

> A dedicated wiki section covers the tRPC layer in full; this sub-section focuses solely on the intersection with session management.

Session resolution does not occur in the shared context factory; instead, it is deferred to procedure-level middleware. The Better Auth session is resolved inside the **protected procedure** middleware, which calls Better Auth's session resolution method using the incoming request headers before the procedure handler runs. The resolved session — containing the full user object — is merged into the context object that the handler receives, making the current authenticated user available to all server-side procedure handlers without any additional plumbing.

Any procedure declared as protected will reject unauthenticated calls with an `UNAUTHORIZED` error before the handler body is even reached. This enforcement is centralised in the middleware definition rather than repeated in each individual procedure, which reduces the risk of accidentally omitting an auth check on a sensitive operation.

A further layer — the **premium procedure** — extends the protected procedure by additionally verifying that the authenticated user holds an active Polar subscription. If no active subscription is found, the call is rejected with a `FORBIDDEN` error. This subscription gate is applied selectively to procedures that provide premium capabilities, allowing the application to enforce its billing model at the API boundary without any client-side trust assumption. It is important to note that `premiumProcedure` is only meaningful when the Polar feature flag is active. When billing is disabled, premium procedures behave identically to protected procedures, and no subscription check is enforced.

---

#  Billing Integration (Polar)

##  Overview

Polar is a developer-first billing platform designed to handle subscription management, checkout, and customer portal experiences without requiring a custom-built payment interface. It is integrated into the authentication flow via Better Auth's official Polar plugin, which hooks directly into the user lifecycle rather than operating as a separate, disconnected service.

The integration is enabled by default. A dedicated environment variable acts as a feature flag: when it is present and set to a value other than `"true"`, the Polar plugin is not registered and the billing layer has no presence in the application whatsoever. This design ensures that the core authentication flow remains fully functional in environments where billing is not required — such as local development or open-source deployments — without any conditional logic scattered across the codebase.

When the feature flag is enabled, Better Auth automatically associates every newly registered user with a corresponding Polar customer record. The user's Better Auth identifier is stored as the Polar external customer ID, creating a stable, durable link between the two systems that persists across sessions and device changes.

---

##  Customer Provisioning at Sign-Up

When a new user completes registration — whether via email and password or through an OAuth provider such as GitHub or Google — the Polar plugin intercepts the post-signup lifecycle event automatically. There is no separate provisioning job, scheduled task, or manual trigger involved; the creation of a Polar customer record happens in the same server-side process as the creation of the Better Auth user record.

The Polar customer is created using the new user's email address and display name as provided at registration. No additional action is required from the user, and the provisioning step is entirely invisible from the user's perspective. This approach guarantees that every authenticated user in the system is immediately billable from the moment their account is created, eliminating any window during which a user could access the application without an associated billing identity.

---

##  Checkout and Portal

The checkout flow is gated behind authentication: only users who already possess a valid session may initiate a checkout. This is enforced at the server side — Better Auth verifies the session before generating a checkout URL, meaning an unauthenticated visitor cannot circumvent the billing step by navigating directly to a checkout endpoint.

Rather than hosting a custom payment form within the application, the checkout page itself is served entirely by Polar. This architectural choice eliminates the need to handle raw card data within the application and removes the associated PCI DSS compliance burden. Once a checkout URL is generated, the user is redirected to Polar's hosted page to complete the payment.

After a successful checkout, Polar delivers a webhook notification to the application to signal that a subscription has been created. This webhook is what updates the user's subscription status in the system; the application does not poll Polar for subscription state. The sequence below illustrates the full checkout lifecycle:

```mermaid
sequenceDiagram
    participant Browser
    participant Better Auth
    participant Polar

    Browser->>Better Auth: Request checkout URL (authenticated)
    Better Auth->>Polar: Create checkout session for customer
    Polar-->>Better Auth: Checkout URL
    Better Auth-->>Browser: Redirect to Polar checkout
    Browser->>Polar: Complete payment
    Polar->>Better Auth: Webhook: subscription.created
    Better Auth->>Browser: Redirect to success page
```

The customer portal follows the same pattern. A short-lived portal URL is generated on demand by the server and handed to the browser, which then redirects the user to Polar's hosted portal page. From there, a subscriber can update their payment method, view invoice history, or cancel their subscription. Because the portal URL is short-lived, it cannot be shared or reused by another party, which reduces the risk of unauthorised access to a subscriber's billing information.

> **Note:** The Polar client is currently configured to operate in sandbox mode. This is appropriate for development and testing, but the configuration must be changed to production mode before the application is deployed to a live environment.

---

##  Subscription Gating

Subscription status is enforced at two distinct layers in the application, each serving a different purpose. The separation between them is deliberate: client-side checks improve the user experience, whilst server-side checks provide the actual security boundary.

On the client, premium features are hidden or disabled for users who do not hold an active subscription. This is a presentational convenience — it prevents subscribers from encountering confusing error states and reduces unnecessary network requests — but it carries no security weight. A technically motivated user could suppress the client-side check entirely by manipulating the browser environment.

On the server, every privileged operation is wrapped in a tRPC procedure that verifies the user's subscription status before executing. This check runs on the server, where it cannot be bypassed by client-side manipulation. Even if a user were to circumvent every client-side guard, their request would be rejected at the server layer before any privileged logic executes. The flow below illustrates how a request for a premium feature passes through both layers:

```mermaid
flowchart TD
    A([User requests premium feature]) --> B{Client-side check}
    B -- No subscription --> C([Show upgrade modal])
    B -- Active subscription --> D[Send tRPC request]
    D --> E{Server-side subscription check}
    E -- No active subscription --> F([Return FORBIDDEN error])
    E -- Active subscription --> G([Execute premium procedure])
```

This two-layer approach reflects the principle of defence in depth: the client-side check reduces friction for legitimate users, and the server-side check ensures that access control cannot be defeated regardless of how the client behaves.

---

#  Security Model

##  Password Security

Passwords are hashed using **scrypt**, a memory-hard key derivation algorithm deliberately designed to be computationally and memory-intensive, making large-scale brute-force attacks and GPU-based cracking economically prohibitive. Unlike simpler algorithms such as MD5 or SHA-256, scrypt's memory requirements mean that dedicated cracking hardware provides far less advantage over commodity hardware, which substantially raises the cost of an offline dictionary attack against a compromised database.

The plaintext password is never stored, logged, or held in memory beyond the immediate hashing operation. Once the hash is produced, the original password is discarded, and only the derived hash is persisted — in the accounts table, not the user table, which keeps credential data separated from identity data.

Error messages returned on failed login attempts are deliberately generic. A response such as "invalid email or password" provides no information to a caller about whether the email address itself is registered in the system. This prevents user enumeration attacks, where an attacker systematically probes the login endpoint to compile a list of valid email addresses for use in targeted campaigns.

One current limitation is worth noting: there is no client-side password strength policy enforced at registration. The application accepts any non-empty password without enforcing minimum length, character diversity, or breach database checks. This is an acknowledged gap in the current security posture.

---

##  Cookie Security

The session cookie is configured with the `httpOnly` flag, which instructs the browser to withhold the cookie from any JavaScript context. This means that malicious scripts injected via a cross-site scripting vulnerability cannot read or exfiltrate the session token, regardless of how the script was introduced. The `httpOnly` flag is the primary defence against XSS-based session hijacking.

The `SameSite=Lax` attribute governs the conditions under which the browser will attach the cookie to outgoing requests. With the `Lax` setting, the cookie is only sent on same-site requests and on top-level cross-site navigations using safe HTTP methods — it is not sent with cross-site requests initiated by third-party pages, which blocks the class of cross-site request forgery attacks that rely on the browser automatically including a victim's cookies in a forged request.

The cookie is cryptographically signed by Better Auth using HMAC, meaning that any attempt to modify the cookie's contents in transit or at rest will cause the signature verification to fail, rendering the tampered cookie invalid. In production deployments, the `Secure` flag additionally restricts the cookie to HTTPS connections only, preventing the session token from being transmitted over an unencrypted channel where it could be intercepted.

| Cookie attribute | Value               | Purpose                                              |
| ---------------- | ------------------- | ---------------------------------------------------- |
| httpOnly         | `true`              | Blocks JavaScript access; prevents XSS session theft |
| SameSite         | `Lax`               | Blocks cross-site CSRF requests                      |
| Secure           | `true` (production) | HTTPS-only transmission                              |
| Signing          | HMAC                | Prevents cookie tampering                            |

---

##  CSRF Protection

Better Auth implements a layered CSRF defence strategy, with each layer addressing a different attack vector. Relying on a single control would be fragile; the layered approach ensures that an attacker must defeat several independent mechanisms simultaneously.

The first layer requires that all mutation endpoints receive a `Content-Type: application/json` header. Because HTML forms cannot natively send this content type without JavaScript, this restriction alone prevents a large proportion of simple CSRF exploits that rely on a victim's browser submitting a pre-crafted HTML form to a target endpoint.

The second layer validates the `Origin` header against the application's configured origin. Requests arriving from a different origin — for example, a malicious third-party site — will have their `Origin` header rejected before any mutation logic is reached.

The third layer is provided by the `SameSite=Lax` cookie policy described above. Even if an attacker manages to craft a cross-origin request with the correct content type and a spoofed `Origin` header, the browser will not attach the session cookie to that request, causing it to be treated as unauthenticated.

The fourth layer makes use of Fetch Metadata request headers — specifically `Sec-Fetch-Site` and `Sec-Fetch-Mode` — which modern browsers attach automatically to outgoing requests. These headers allow the server to distinguish between same-origin requests and cross-origin requests initiated by third-party contexts, enabling an additional validation check that cannot be forged by JavaScript running in a third-party page.

```mermaid
flowchart TD
    A([Incoming mutation request]) --> B{Content-Type: application/json?}
    B -- No --> R([Reject])
    B -- Yes --> C{Origin header matches app origin?}
    C -- No --> R
    C -- Yes --> D{SameSite cookie present?}
    D -- No --> R
    D -- Yes --> E{Fetch Metadata valid?}
    E -- No --> R
    E -- Yes --> F([Process request])
```

---

##  OAuth Security

**PKCE (Proof Key for Code Exchange)** is applied to every OAuth login attempt. At the start of each authorisation request, a unique `code_verifier` is generated and a cryptographic `code_challenge` derived from it is included in the authorisation URL sent to the provider. When the provider returns the authorisation code to the callback endpoint, the verifier is also submitted, and the provider confirms that the challenge and verifier correspond. This mechanism prevents authorisation code interception attacks, in which an attacker intercepts the code in transit and attempts to exchange it for tokens without possessing the original verifier.

In addition to PKCE, Better Auth employs a **double-state verification** mechanism for CSRF protection specific to the OAuth flow. The `state` parameter is stored both in the database and in a signed cookie at the time the authorisation request is initiated. When the callback is received, the handler verifies that the state value present in the callback matches both the database record and the signed cookie before proceeding with the token exchange. An attacker who can forge one of these two storage locations cannot forge both, which makes the OAuth callback resistant to CSRF even in the event of a partial compromise.

The exchange of the authorisation code for access tokens and identity tokens is performed entirely in a server-to-server call between the application backend and the OAuth provider. The client secret required for this exchange never leaves the server and is never included in any response sent to the browser, ensuring that the secret cannot be extracted from client-side network traffic.

Redirect URIs are validated against a configured allowlist. The OAuth provider will only deliver the authorisation code to a URI that was pre-registered, preventing open-redirect attacks in which an attacker crafts an authorisation URL that redirects the code to a domain they control.

---

##  Route Protection

Route protection in this application is applied at the individual page level rather than through a global Next.js middleware layer. This means there is no single intercept point that validates sessions for all routes; instead, each protected page fetches the current session at render time on the server side.

Protected pages perform a session lookup as part of their server-side rendering cycle. If the lookup returns no valid session — either because no cookie is present or because the session has expired — the page immediately redirects the user to the login page before any page content is rendered. This ensures that the protected content is never served to an unauthenticated user.

Authentication pages such as the login and sign-up pages perform the inverse check: if a valid session already exists, the user is redirected away to the application dashboard. This prevents the jarring experience of a logged-in user landing on the login page and also avoids unnecessary session creation attempts.

One architectural consideration is worth acknowledging: the absence of a global middleware layer means that an unauthenticated request will briefly enter the server component render cycle before the session guard triggers a redirect. This is not a security risk — no protected data is returned to the client before the redirect — but it does introduce a marginal server-side rendering cost for unauthenticated requests to protected routes. This is a minor UX and performance consideration rather than a meaningful security concern.

---

# References

1. [Better Auth — Official Documentation](https://www.better-auth.com/docs)
2. [Better Auth — Email and Password Authentication](https://www.better-auth.com/docs/authentication/email-password)
3. [Better Auth — Session Management](https://www.better-auth.com/docs/concepts/session-management)
4. [Better Auth — Database — Core Schema](https://www.better-auth.com/docs/concepts/database)
5. [Better Auth — Prisma Adapter](https://www.better-auth.com/docs/adapters/prisma)
6. [Better Auth — Next.js Integration](https://www.better-auth.com/docs/integrations/next)
7. [Better Auth — Security](https://www.better-auth.com/docs/concepts/security)
8. [Better Auth — Polar Plugin](https://www.better-auth.com/docs/plugins/polar)
9. [IETF — RFC 6749 — The OAuth 2.0 Authorisation Framework](https://datatracker.ietf.org/doc/html/rfc6749)
10. [IETF — RFC 7636 — Proof Key for Code Exchange by OAuth Public Clients](https://datatracker.ietf.org/doc/html/rfc7636)
11. [OWASP — A07:2021 — Identification and Authentication Failures](https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/)
12. [OWASP — Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
13. [OWASP — Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
14. [Polar — Developer Documentation](https://docs.polar.sh)