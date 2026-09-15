# [mergio] #173 — Cognito: USER_PASSWORD_AUTH + admin user

_Author: mergio 🤘_
_Date: 2026-09-15_
_Issue: MockaSort-Studio/a2t-mrv#173_

---

## 1. Introduction

### Problem Statement

The Cognito app client is configured solely for the OAuth2 `authorization_code` flow (hosted UI). The Phoenix app needs to call `InitiateAuth` directly with username and password so that the login form can authenticate users without redirecting through Cognito's hosted UI. Additionally, no admin user exists in the pool, so there is no account to test with or to act as the platform administrator.

### Goals

- App client accepts `USER_PASSWORD_AUTH` and `REFRESH_TOKEN_AUTH` via `InitiateAuth`
- Hosted UI callback/logout URLs removed from the client (no longer used)
- Admin user provisioned in the pool; status `CONFIRMED` (`force_change_password = false`); permanent password managed externally
- No new Secrets Manager entries — `client_id` and `client_secret` remain the only stored secrets

---

## 2. Background

The Cognito module (`terraform/modules/cognito`) currently provisions:

- A user pool with email as username, email auto-verified, 12-char minimum password
- A hosted UI domain (`aws_cognito_user_pool_domain`)
- A confidential app client with the `authorization_code` flow, `openid/email/profile` scopes, callback/logout URLs
- Secrets Manager entry storing `client_id` and `client_secret`

The app is moving from the hosted UI flow to a direct `InitiateAuth` call. The hosted UI domain resource is left in place (not removed by this issue — it may be referenced elsewhere or cleaned up separately). Only the client-level OAuth settings and URLs are removed.

---

## 3. Use Cases

| # | Actor | Action | Success criterion |
|---|-------|--------|-------------------|
| UC1 | Phoenix app | Calls `InitiateAuth` with `USER_PASSWORD_AUTH` and user credentials | Cognito accepts the call; returns access + id + refresh tokens |
| UC2 | Phoenix app | Calls `InitiateAuth` with `REFRESH_TOKEN_AUTH` | Cognito issues a new access token without re-authentication |
| UC3 | Platform admin | Authenticates via login form in the running app | Login succeeds; session carries the admin role |

---

## 4. System Design

### Approach

Two targeted changes to `aws_cognito_user_pool_client`:

1. Add `explicit_auth_flows = ["ALLOW_USER_PASSWORD_AUTH", "ALLOW_REFRESH_TOKEN_AUTH"]`
2. Remove the OAuth2/hosted-UI block (`allowed_oauth_flows`, `allowed_oauth_scopes`, `allowed_oauth_flows_user_pool_client`, `callback_urls`, `logout_urls`, `supported_identity_providers`) — Cognito requires at least one `callback_urls` when `allowed_oauth_flows_user_pool_client = true`, so these must be removed together

One new resource:

```hcl
resource "aws_cognito_user" "admin" {
  user_pool_id           = aws_cognito_user_pool.main.id
  username               = var.admin_username
  password               = var.admin_temp_password
  force_alias_creation   = false
  message_action         = "SUPPRESS"
  force_change_password  = false

  attributes = {
    email          = var.admin_username
    email_verified = "true"
  }
}
```

`message_action = "SUPPRESS"` prevents Cognito from sending a welcome email with the temporary password — the password is in variables, not in the user's inbox.
`force_change_password = false` provisions the user in `CONFIRMED` state; the permanent password is rotated externally via `aws cognito-idp admin-set-user-password` after first apply.

### What is NOT changing

- `aws_cognito_user_pool` — no changes
- `aws_cognito_user_pool_domain` — retained; not scoped to this issue
- `aws_secretsmanager_secret` / `aws_secretsmanager_secret_version` — no changes
- Secrets Manager contents — `client_id` and `client_secret` only; admin credentials are never stored there

### Variable additions / removals

| Module variable | Direction | Reason |
|----------------|-----------|--------|
| `callback_urls` | Removed | No longer needed without hosted UI |
| `logout_urls` | Removed | No longer needed without hosted UI |
| `admin_username` | Added | Cognito username (email) for the admin user |
| `admin_temp_password` | Added (sensitive) | Bootstraps the user; rotated externally |

---

## 5. Verification Criteria

| # | Criterion | How to verify |
|---|-----------|---------------|
| V1 | App client has `ALLOW_USER_PASSWORD_AUTH` | `aws cognito-idp describe-user-pool-client --user-pool-id $POOL_ID --client-id $CLIENT_ID` — `ExplicitAuthFlows` contains the value |
| V2 | App client has `ALLOW_REFRESH_TOKEN_AUTH` | Same call — `ExplicitAuthFlows` contains the value |
| V3 | Admin user exists and is CONFIRMED | `aws cognito-idp admin-get-user --user-pool-id $POOL_ID --username $ADMIN_EMAIL` — `UserStatus: CONFIRMED` |
| V4 | `InitiateAuth` with `USER_PASSWORD_AUTH` succeeds | `aws cognito-idp initiate-auth --auth-flow USER_PASSWORD_AUTH --auth-parameters USERNAME=$EMAIL,PASSWORD=$PASS,SECRET_HASH=$HASH --client-id $CLIENT_ID` — returns `AuthenticationResult` |
| V5 | No new Secrets Manager secrets | `aws secretsmanager list-secrets` — count unchanged post-apply |
| V6 | `terraform test` passes (all assertions green) | Run `terraform test` in `terraform/modules/cognito` |

---

## 6. Open Points

None. All design decisions are resolved from the issue and existing repo state.

---

// Mergio 🤘 — well-formed plan, zero ambiguity, one gate to cross
