# navi Wiki

Welcome to the **navi** documentation.

**navi** is a zero-dependency, browserless LinkedIn session refresher that keeps a versioned `session_versions` table up to date for read-only consumers such as [link](https://github.com/thisismissinglink/link).

---

## Data Model

Apply the SQL migrations in `migrations/` in order (`0001` through `0004`):

| Table | Purpose |
| --- | --- |
| `session_versions` | Versioned session payloads shared with `link` (at most one `valid` row per `session_id`) |
| `accounts` | Account metadata, enabled flag, proxy/UA, refresh timestamps, pending challenge state, and cooldowns |
| `linkedin_credentials` | 1:1 per account: username, AES-256-GCM encrypted password, and optional encrypted TOTP secret |
| `mail_credentials` | 1:1 per account: provider, email, host, port, and AES-256-GCM encrypted mail auth payload |

All secrets are encrypted at rest with AES-256-GCM using `NAVI_CREDENTIAL_KEY` (32 bytes, base64 or 64 hex chars) and per-account AAD. Raw passwords, cookies, TOTP secrets, and mail tokens are never returned by the API or written to logs.

---

## Refresh Lifecycle

On every scheduled sweep or admin refresh call:
1. **Keep-alive validation first**: validates the latest active session in `session_versions`. If still accepted, updates `last_seen_at` and skips login (pass `{ "force": true }` to force a fresh login).
2. **Browserless login**: authenticates using `linkedin_credentials` and reuses stored device cookies (`bcookie`/`bscookie`).
3. **Automatic challenge resolution**:
   - **2FA TOTP**: automatically generates and submits the RFC 6238 6-digit code when `totp_secret` is configured.
   - **Email PIN**: automatically polls the account's `mail_credentials` provider, extracts the 6-digit LinkedIn PIN, and submits it to the checkpoint.
   - **Manual fallback**: if no code arrives in time (or for SMS / in-app approval), stores the encrypted pending challenge and returns `202` so an operator can resolve it via `POST /accounts/{id}/challenge`.
   - **CAPTCHAs & restrictions**: detected explicitly without bypass; previous valid sessions are never overwritten, and restricted accounts enter an automatic cooldown (`cooldown_until`).

---

## Admin HTTP API

All routes except `GET /healthz` require `Authorization: Bearer <NAVI_ADMIN_TOKEN>`.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/healthz` | Liveness check |
| `GET` | `/status` | Account, TOTP, mail, pending challenge, cooldown, and valid session counts |
| `GET` | `/accounts` | List accounts (metadata only, no secrets) |
| `POST` | `/accounts` | Create account with `username`, `password`, optional `totp_secret`, `mail`, `proxy`, `user_agent` |
| `GET` | `/accounts/{id}` | Inspect one account |
| `PATCH` | `/accounts/{id}` | Update credentials, TOTP, mail (`null` to clear), proxy, user-agent, or enabled flag |
| `DELETE` | `/accounts/{id}` | Remove account and its credentials |
| `PUT` | `/accounts/{id}/mail` | Set or update encrypted `mail_credentials` |
| `DELETE` | `/accounts/{id}/mail` | Remove `mail_credentials` |
| `POST` | `/accounts/{id}/challenge` | Submit `{ "code": "123456" }` or `{ "poll": true }` for a pending challenge |
| `DELETE` | `/accounts/{id}/challenge` | Clear pending challenge and cooldown |
| `POST` | `/admin/refresh/{id}` | Refresh one account (`{ "force"?: boolean }`) |
| `POST` | `/admin/refresh/all` | Refresh all enabled accounts (`{ "force"?: boolean }`) |
| `GET` | `/sessions?valid=true` | List session version metadata (no cookie payloads) |
| `POST` | `/sessions/{id}/valid` | Enable or disable the latest session version |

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

# Trigger refresh for one account or all enabled accounts
curl -X POST "$NAVI_BASE_URL/admin/refresh/acct_01" \
  -H "Authorization: Bearer $NAVI_ADMIN_TOKEN" \
  -H "Content-Type: application/json" -d '{}'

curl -X POST "$NAVI_BASE_URL/admin/refresh/all" \
  -H "Authorization: Bearer $NAVI_ADMIN_TOKEN" \
  -H "Content-Type: application/json" -d '{}'
```
