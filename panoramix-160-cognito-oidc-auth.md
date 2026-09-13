# [panoramix] #160 — Cognito OIDC auth integration

_Author: Panoramix 🧪_
_Date: 2026-09-13_

---

## 1. Introduction

### Problem Statement

The app has no authentication. All routes are publicly accessible. A placeholder `@placeholder_operator_id` in the Registration context signals the intended integration point. The task is to add Cognito OIDC `authorization_code` authentication: protect all app routes, redirect unauthenticated users to the Cognito Hosted UI, exchange the authorization code for tokens on callback, persist the session, and validate it on LiveView socket connection.

### Goals

- All existing LiveView routes require a valid Cognito session
- `authorization_code` + PKCE flow against the Cognito Hosted UI provisioned in #152
- Session stored in the existing signed cookie session (no new session store)
- LiveView socket authentication via `on_mount` hook — no custom JWT validation code
- Client credentials fetched from AWS Secrets Manager at runtime, not from env files or Docker image

---

## 2. Background

### Cognito infrastructure (#152)

- **User Pool:** email/password, auto-verified email, 12-char minimum password
- **Hosted UI domain:** `https://{domain_prefix}.auth.{region}.amazoncognito.com`
- **App client:** `authorization_code` grant, scopes `openid email profile`, `generate_secret = true`
- **Callback URL configured in Terraform:** `https://a2t-mrv.onrender.com/auth/cognito/callback` — matches the Phoenix route implemented here
- **Secrets Manager path:** `{app_name}/cognito/client-secret`, JSON: `{"client_id": "...", "client_secret": "..."}`
- **OIDC issuer URL:** `https://cognito-idp.{region}.amazonaws.com/{user_pool_id}`

### Existing Phoenix app

- Phoenix 1.8, LiveView 1.1, Bandit
- Cookie-based signed session (`_livedata_key`, `same_site: "Lax"`)
- All routes currently unprotected
- No JWT or auth library in existing deps
- `Req` is the preferred HTTP client

---

## 3. Use Cases

| UC | Actor | Action | Success Criterion |
|----|-------|--------|-------------------|
| UC-1 | Developer (logged out) | Visits `/` | Redirected to `/auth/cognito` which redirects to Cognito Hosted UI |
| UC-2 | Developer | Completes login on Cognito Hosted UI | Redirected back to `/`, session contains `cognito_user` with sub/email/exp |
| UC-3 | Developer (logged in, valid session) | Visits any app route | Access granted; `current_user` assign available in LiveView |
| UC-4 | Developer (logged in, expired token) | Visits any app route | Redirected to `/auth/cognito` for re-authentication |
| UC-5 | Developer | Clicks "Sign out" | Session cleared; redirected to `/` (which redirects to login) |

---

## 4. System Design

### Approach

`assent` (`~> 0.2`) is the implementation vehicle for the OIDC flow. It handles OIDC discovery, authorization URL generation (with PKCE/nonce), and code-for-token exchange with ID token verification — all in pure Elixir with a configurable HTTP adapter. The alternative (`ueberauth_oidc`) is plug-based and well-suited for controller-heavy apps; for a LiveView-centric app where the auth flow is one narrow escape hatch, `assent`'s lower-ceremony API is the better fit.

AWS Secrets Manager access uses `ex_aws` core (`ExAws.Operation.JSON`) rather than a service-specific package, which doesn't exist on Hex as a stable release. A raw JSON operation with `service: :secretsmanager` resolves to the correct endpoint via `ex_aws`'s service URL pattern.

```mermaid
sequenceDiagram
    participant Browser
    participant Phoenix
    participant Cognito
    participant SecretsManager

    Browser->>Phoenix: GET /protected-route
    Phoenix->>Phoenix: on_mount :ensure_authenticated → no session
    Phoenix-->>Browser: redirect /auth/cognito

    Browser->>Phoenix: GET /auth/cognito
    Phoenix->>SecretsManager: GetSecretValue (first call only)
    SecretsManager-->>Phoenix: {client_id, client_secret}
    Phoenix->>Cognito: OIDC discovery (.well-known/openid-configuration)
    Cognito-->>Phoenix: endpoints + JWKS URI
    Phoenix->>Phoenix: generate state + PKCE verifier, store in session
    Phoenix-->>Browser: redirect to Cognito Hosted UI

    Browser->>Cognito: user authenticates
    Cognito-->>Browser: redirect /auth/cognito/callback?code=...&state=...

    Browser->>Phoenix: GET /auth/cognito/callback
    Phoenix->>Cognito: POST /oauth2/token (code exchange)
    Cognito-->>Phoenix: id_token + access_token + refresh_token
    Phoenix->>Phoenix: verify id_token, extract claims, store in session
    Phoenix-->>Browser: redirect /
```

### Module structure

| Module | Responsibility |
|--------|---------------|
| `Livedata.Auth` | Session API: `put_session_user/2`, `get_session_user/1`, `delete_session/1`, `session_user_authenticated?/1` |
| `Livedata.Auth.Secrets` | Fetches client credentials from Secrets Manager; caches in Application env |
| `Livedata.Auth.Cognito` | Wraps `Assent.Strategy.OIDC`: `authorize_url/0`, `exchange_code/2` |
| `Livedata.Auth.CognitoBehaviour` | Callback definition enabling Mox-based testing |
| `LivedataWeb.AuthController` | `GET /auth/cognito` (new), `GET /auth/cognito/callback` (callback), `DELETE /auth/cognito` (delete) |
| `LivedataWeb.UserAuth` | `on_mount :ensure_authenticated` — gates `live_session :authenticated` in the router |

### Session structure

Stored in the signed Plug cookie session under `"cognito_user"`:

```json
{
  "sub": "cognito-user-uuid",
  "email": "user@example.com",
  "name": "Full Name",
  "exp": 1234567890
}
```

`exp` is the ID token expiry (Unix timestamp). The `session_user_authenticated?/1` check is inline — no round-trip to Cognito on each request.

### Options: library selection

| Dimension | `assent` | `ueberauth_oidc` |
|-----------|----------|------------------|
| OIDC discovery | ✅ built-in | ✅ built-in |
| PKCE | ✅ automatic | ✅ |
| HTTP adapter | pluggable (Req, Httpc) | tied to `:hackney` |
| Phoenix coupling | none | plug-based |
| LiveView fit | better (pure function API) | adequate |

**Decision:** `assent`. The pluggable HTTP adapter (can use `Req`) and function-level API rather than plug middleware better suit a LiveView-first app.

---

## 5. Verification Criteria

| Criterion | How to verify |
|-----------|---------------|
| Unauthenticated GET `/` redirects to `/auth/cognito` | `user_auth_test.exs` — `{:error, {:redirect, %{to: "/auth/cognito"}}}` from `live(conn, ~p"/")` |
| Expired token triggers re-authentication | `user_auth_test.exs` — same redirect assertion with past `exp` |
| Callback stores user in session on success | `auth_controller_test.exs` — `Auth.get_session_user(conn)["sub"] == "user-123"` |
| Callback error shows flash and redirects to login | `auth_controller_test.exs` — flash `:error` set, redirected to `/auth/cognito` |
| Sign out clears session | `auth_controller_test.exs` — `Auth.get_session_user(conn) == nil` after DELETE |
| Token expiry logic correct | `auth_test.exs` — `session_user_authenticated?/1` returns false for past `exp` |

---

## 6. Open Points

None — all decisions resolvable from the dispatch context.

---

## Appendix

### Feasibility

- `Assent.Strategy.OIDC.authorize_url/1` and `callback/3` match the required flow exactly.
- `ExAws.Operation.JSON` with `service: :secretsmanager` is the standard pattern for services not shipped as separate `ex_aws_*` packages.
- `live_session :authenticated, on_mount: {LivedataWeb.UserAuth, :ensure_authenticated}` is Phoenix 1.8-idiomatic route protection for LiveView.
- Cookie session signing salt is already configured in `Endpoint` (`"pfSa8sAM"` for dev); production uses `SECRET_KEY_BASE`.
