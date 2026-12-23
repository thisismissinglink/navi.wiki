# navi Wiki

Welcome to the **navi** documentation.

**navi** is a zero-dependency, browserless LinkedIn session refresher that keeps a versioned `session_versions` table up to date for read-only consumers such as [link](https://github.com/thisismissinglink/link).

---

## Data Model

Apply the SQL migrations in `migrations/` in order (`0001` through `0006`):

| Table | Purpose |
| --- | --- |
| `session_versions` | Versioned session payloads shared with `link` (at most one `valid` row per `session_id`) |
| `accounts` | Account metadata, enabled flag, proxy/UA, refresh timestamps, pending challenge state, disabled/cooldown schedule (`disabled_reason`, `next_eval_at`), and concurrency lease (`refresh_lock_until`) |
| `linkedin_credentials` | 1:1 per account: username, AES-256-GCM encrypted password, and optional encrypted TOTP secret |
| `mail_credentials` | 1:1 per account: provider, email, host, port, and AES-256-GCM encrypted mail auth payload |

All secrets are encrypted at rest with AES-256-GCM using `NAVI_CREDENTIAL_KEY` (32 bytes, base64 or 64 hex chars) and per-account AAD. Raw passwords, cookies, TOTP secrets, and mail tokens are never returned by the API or written to logs.

---

## Refresh Lifecycle

On every scheduled sweep or admin refresh call:
1. **Concurrency lease**: acquires an atomic per-account `refresh_lock_until` lease so concurrent cron and manual calls never overlap (`409 Conflict` on direct calls; skipped on sweeps).
2. **Keep-alive validation first**: validates the latest active session in `session_versions`. If still accepted, updates `last_seen_at` and skips login (pass `{ "force": true }` to force a fresh login).
3. **Browserless login**: authenticates using `linkedin_credentials` and reuses stored device cookies (`bcookie`/`bscookie`). When `proxy` is configured on an account and `NAVI_PROXY_RELAY_URL` (or a runtime `proxyFetch`) is set, traffic is routed through that proxy.
4. **Automatic challenge resolution**:
   - **2FA TOTP**: automatically generates and submits the RFC 6238 6-digit code when `totp_secret` is configured.
   - **Email PIN**: automatically polls the account's `mail_credentials` provider, extracts the 6-digit LinkedIn PIN, and submits it to the checkpoint.
   - **Manual fallback**: if no code arrives in time (or for SMS / in-app approval), stores the encrypted pending challenge and returns `202 Accepted` so an operator can inspect it via `GET /accounts/{id}/challenge` and resolve it via `POST /accounts/{id}/challenge`.
   - **Disabled / restricted accounts & CAPTCHAs**: detected explicitly without bypass; previous valid sessions are never overwritten, `disabled_reason` and `next_eval_at` are persisted in the database, sweeps skip the account until `next_eval_at` is reached, and direct calls return `429 Too Many Requests` with `Retry-After`.

---

## Admin HTTP API

All routes except `GET /healthz` and `GET /openapi.json` require `Authorization: Bearer <NAVI_ADMIN_TOKEN>`.

- Error responses follow **RFC 9457 Problem Details** (`application/problem+json; charset=utf-8`).
- `401 Unauthorized` includes `WWW-Authenticate: Bearer realm="navi"`.
- Unsupported methods on matched paths return `405 Method Not Allowed` with an `Allow` header; `HEAD` and `OPTIONS` are supported on all matched resources.
- `429 Too Many Requests` includes a `Retry-After` header.
- JSON write bodies require `Content-Type: application/json` (`415 Unsupported Media Type` otherwise).

| Method | Path | Status | Description |
| --- | --- | --- | --- |
| `GET` | `/healthz` | `200` | Liveness check |
| `GET` | `/openapi.json` | `200` | OpenAPI 3.1.0 specification |
| `GET` | `/status` | `200` | Account (`total`, `enabled`, `with_totp`, `with_mail`, `pending_challenges`, `disabled`, `in_cooldown`) and valid session counts |
| `GET` | `/accounts` | `200` | List accounts (metadata only, no secrets) |
| `POST` | `/accounts` | `201` | Create account (`Location: /accounts/{id}`) with `username`, `password`, optional `totp_secret`, `mail`, `proxy`, `user_agent` |
| `GET` | `/accounts/{id}` | `200` | Inspect one account |
| `PATCH` | `/accounts/{id}` | `200` | Partially update credentials, TOTP, mail (`null` to clear), proxy, user-agent, or `enabled` |
| `DELETE` | `/accounts/{id}` | `204` | Remove account and its credentials |
| `GET` | `/accounts/{id}/mail` | `200` | Read mail provider metadata; pass `?verify=true&since_days=1` to verify connectivity and check for a recent code |
| `PUT` | `/accounts/{id}/mail` | `200` | Set or replace encrypted `mail_credentials` |
| `DELETE` | `/accounts/{id}/mail` | `204` | Remove `mail_credentials` |
| `GET` | `/accounts/{id}/challenge` | `200` | Inspect an active pending sign-in challenge (`404` if none or expired) |
| `POST` | `/accounts/{id}/challenge` | `200` / `202` | Submit `{ "code": "123456" }` or `{ "poll": true }` for a pending challenge |
| `DELETE` | `/accounts/{id}/challenge` | `204` | Clear pending challenge, disabled state, and cooldown |
| `GET` | `/sessions?valid=true` | `200` | List session version metadata (no cookie payloads) |
| `GET` | `/sessions/{id}` | `200` | Inspect latest session version metadata for `{id}` (no cookie payload) |
| `PATCH` | `/sessions/{id}` | `200` | Enable or disable the latest session version (`{ "valid": boolean }`) |
| `POST` | `/admin/refresh/{id}` | `200` / `202` | Refresh one account (`{ "force"?: boolean }`) |
| `POST` | `/admin/refresh/all` | `200` | Refresh all enabled accounts (`{ "force"?: boolean }`) |

---

## Mail Providers & Server Presets

| Provider | Default Host | Default Port | Auth Options |
| --- | --- | --- | --- |
| `gmail` | `imap.gmail.com` | `993` | OAuth2 (`client_id`, `client_secret`, `refresh_token`) via Gmail REST API, or App Password via IMAP |
| `outlook` | `outlook.office365.com` | `993` | OAuth2 (`client_id`, `client_secret`, `refresh_token`) via Microsoft Graph, or Password via IMAP |
| `fastmail` | `imap.fastmail.com` | `993` | JMAP API `token`, or App Password via IMAP |
| `yahoo` | `imap.mail.yahoo.com` | `993` | App Password via IMAP |
| `icloud` | `imap.mail.me.com` | `993` | App Password via IMAP |
| `zoho` | `imap.zoho.com` | `993` | App Password via IMAP |
| `jmap` | *(configurable)* | `443` | `session_url` + Bearer `token` (RFC 8620/8621) |
| `http` | *(configurable)* | `443` | `url` + optional Bearer `token` (`GET <url>?to=&since=`) |

### Examples

```bash
# Fetch the OpenAPI 3.1.0 specification
curl "$NAVI_BASE_URL/openapi.json"

# Add an account with optional TOTP
curl -X POST "$NAVI_BASE_URL/accounts" \
  -H "Authorization: Bearer $NAVI_ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"username":"user@example.com","password":"...","totp_secret":"JBSWY3DPEHPK3PXP"}'

# Attach Gmail OAuth2 mail credentials for automatic email PIN reading
curl -X PUT "$NAVI_BASE_URL/accounts/acct_01/mail" \
  -H "Authorization: Bearer $NAVI_ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"provider":"gmail","email":"user@gmail.com","client_id":"...","client_secret":"...","refresh_token":"..."}'

# Verify mail credentials and check for a recent code
curl "$NAVI_BASE_URL/accounts/acct_01/mail?verify=true&since_days=1" \
  -H "Authorization: Bearer $NAVI_ADMIN_TOKEN"

# Enable or disable a published session
curl -X PATCH "$NAVI_BASE_URL/sessions/acct_01" \
  -H "Authorization: Bearer $NAVI_ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"valid":false}'

# Trigger refresh for one account or all enabled accounts
curl -X POST "$NAVI_BASE_URL/admin/refresh/acct_01" \
  -H "Authorization: Bearer $NAVI_ADMIN_TOKEN" \
  -H "Content-Type: application/json" -d '{}'

curl -X POST "$NAVI_BASE_URL/admin/refresh/all" \
  -H "Authorization: Bearer $NAVI_ADMIN_TOKEN" \
  -H "Content-Type: application/json" -d '{}'
```
