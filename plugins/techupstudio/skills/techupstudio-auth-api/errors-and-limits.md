# Errors, limits and single-use rules

## The envelope

Every response is JSON with the same envelope.

Success:

```json
{ "message": "…", "data": { "…": "…" }, "errors": [] }
```

Failure (live example from a request without a key):

```json
{ "status": false, "code": 401, "message": "Missing or invalid ApiKey header.", "data": {}, "errors": null }
```

Validation failures can list details in `errors`:

```json
{
  "status": false,
  "code": 400,
  "message": "Password is not strong enough.",
  "data": {},
  "errors": [{ "statusCode": 400, "message": "Password must contain an uppercase letter.", "exception": "ValidationException" }]
}
```

How to handle it:

- Decide success from the **HTTP status** (and `status !== false`). On errors `data` is `{}`, not `null`.
- Show **`message`** to users. Don't show `errors[0].message` or `exception`: they're technical and can be
  misleading. Log them on your server if useful.
- Pass the Auth API's status and `message` through your backend to your client, so the UI can react (e.g. `429`
  shows a wait time).
- Don't log request bodies or responses that contain passwords, tokens, codes, `sharedKey`, `authenticatorUri` or
  recovery codes.

## Status codes

| Status | Typical cause | What to do |
|---|---|---|
| `400` | Bad input, wrong code, weak password, expired passkey ceremony, origin not in callback URLs, missing verification for a rule | Show `message`; let the user fix it. |
| `401` | Missing/invalid `apiKey`, expired or invalid access token, revoked refresh token | Key: fix config (server bug). Access token: refresh once, then retry. Refresh token: sign the user in again. |
| `403` | The API key lacks a permission ("This API key lacks the permission …"); `update-roles` / `update-claims` without a project administrator's token, or on the caller's own account | Key: add the permission on the dashboard's API keys page. Roles/claims: call with an admin's token. |
| `404` | Invalid API key; user not found (e.g. plain OTP or guest token on account-only endpoints); user from another project | Check the key and the sign-in mode. |
| `409` | Duplicate in-flight request: a second `get-otp` for the same requester and reason, a second TOTP `setup`, `setup` while TOTP is on | Disable buttons while a request runs; don't auto-retry. |
| `429` | Rate limit hit | Show `message` (it includes the wait). Don't retry in a loop. |
| `5xx` | Server-side problem | Show a generic error and retry later with backoff. |

## Rate limits

| What | Limit |
|---|---|
| Password sign-in (email, phone, username) | 10 attempts per identifier per 15 minutes; a successful sign-in resets the count. Over the limit even the right password gets `429`. |
| `get-otp` + `resend-otp` | 5 codes per requester per 15 minutes per project |
| `verify-otp` | the project's *Max attempts* per code; then the code is deleted (`400 "Too many tries. Request a new otp."`) |
| TOTP (`verify`, `confirm`, `disable`, `recovery-codes`) | 5 attempts per user per 5 minutes, app and recovery codes together |
| Passkey sign-in verify | failed answers only: 10 per passkey per 15 minutes, 20 per client and 200 per calling IP per 5 minutes ([passkeys.md](passkeys.md#rate-limits)) |
| Passkey sign-in options | 30 per client and 3000 per calling IP per 5 minutes. A BFF sends the person's IP in `X-Techup-Client-Ip` |
| Telegram bot commands | 20 per chat per minute |

Because limits are per requester or per user, an attacker can lock a user out for a few minutes by guessing.
Show the wait clearly and offer another method (passkey, OAuth, a code on another channel).

## Things that work once

| Thing | Lifetime |
|---|---|
| Verified OTP | one action, within the project's usage window. If the action fails, it stays usable until it expires. |
| `auth-token` exchange | once per verified `auth` code |
| OAuth `access-code` | once, about 5 minutes |
| Passkey `ceremonyId` | once, 5 minutes |
| TOTP app code | once (wait for the next 30-second code) |
| Recovery code | once |
| Refresh token | once: each refresh replaces it (a retry within 30 s gets the same pair). Also ended by sign-out, password change/reset, account deletion |

## Settings that change behaviour

These are set per project in the dashboard (`https://platform.techupstudio.com/docs/guides/auth-config`). Your code
can't read them through the API, so confirm them with the project owner:

- Verification rules (sign-up, sign-in, confirm, change email/phone, change password, forgot password, delete).
- Token expiry (minutes) and refresh token expiry (days).
- Code length, verification window, usage window, max attempts, message templates.
- Password rule (regex).
- Callback URLs (OAuth return URLs and passkey origins).
- Allow anonymous users.

Changes apply within about a minute.

## Common mistakes

- Calling the Auth API from browser or mobile code with the key embedded.
- Using `data == null` to detect errors (`data` is `{}` on errors).
- Showing `errors[0].message` to users.
- Switching OTP sign-in to `?account=true` (or back) on a live app.
- Sending a different `requester` to `verify-otp` than to `get-otp`.
- Starting TOTP `setup` from a React effect.
- Taking the passkey `origin` from the request body, or opening the app on `127.0.0.1` when the callback URL says
  `localhost`.
- Passing roles from the client into sign-up or the OAuth exchange.
- Not checking OAuth `state`.
- Verifying tokens with the wrong issuer/audience or with HS256.
