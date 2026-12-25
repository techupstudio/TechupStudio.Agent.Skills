---
name: techupstudio-auth-api
description: Integrate an app (web, mobile backend, Node or .NET) with the hosted Techup Studio Authentication API at https://auth.techupstudio.com. Covers the apiKey and Bearer token model, the backend-for-frontend pattern, email/phone/username sign-up and sign-in, refresh and single-use refresh tokens, sessions and back-channel logout, one-time codes (OTP) and passwordless sign-in, social sign-in (Google, Apple, Microsoft, Facebook, GitHub, X/Twitter), passkeys on the web and in iOS/Android apps, authenticator-app TOTP, step-up checks and server reset, Telegram codes, account management including setting a password, roles, verifying access tokens, and errors and rate limits. Use when the user mentions Techup Studio auth, auth.techupstudio.com, sign-in, sign-up, login, OTP, passwordless, passkeys, WebAuthn, mobile passkeys, assetlinks, TOTP, 2FA, MFA, step-up, authenticator app, recovery codes, set password, Telegram codes, OAuth, social login, Sign in with X, Twitter login, refresh token, back-channel logout, sign out everywhere, or verifying Techup tokens.
---

# Techup Studio Authentication API

Hosted user authentication for apps built on the Techup Studio platform. Your app calls the API; you don't run it.

- Base URL: `https://auth.techupstudio.com`
- Live contract (source of truth for paths and fields): `https://auth.techupstudio.com/swagger/v1/swagger.json`
- Guides: `https://platform.techupstudio.com/docs/guides/<slug>` with slugs `authentication`, `tokens`,
  `auth-config`, `otp`, `oauth`, `passkeys`, `mfa`
- API reference: `https://platform.techupstudio.com/docs/api/auth`
- Dashboard (API key, project ID, settings, public key): `https://platform.techupstudio.com/dashboard`

If anything here disagrees with the live swagger, the swagger wins. Fetch it when you need an exact field name.

## Auth model

| Header | When | Notes |
|---|---|---|
| `apiKey: <project API key>` | every call | Identifies the project. No `projectId` header is needed. |
| `Authorization: Bearer <access token>` | endpoints that act on the signed-in user | Marked "user token" in the reference (`/api/User/*`, `/api/Passkey*` except sign-in, `/api/Mfa/*`). |

The OAuth sign-in URL is opened by the browser and can't carry the key, so it takes `ProjectId` in the query string
instead. That's the only other place the project ID appears.

## Non-negotiable rules

1. **The primary key and secret keys stay on your server.** They can sign users up with any role. Never put them in browser JavaScript, a mobile bundle, a public env var (`NEXT_PUBLIC_*`, `VITE_*`,
   `EXPO_PUBLIC_*`) or a git repo. Prefer a small auth API on your backend (BFF) that adds the key and forwards the
   call, so browsers and mobile apps talk only to your backend. If the app must call the Auth API itself, it gets its
   own **publishable** key, made by the user on the dashboard's API keys page with the *Sign-in in apps* set: it can
   sign up, sign in, send codes, use passkeys and manage the user's own account, but can't set roles or manage other
   users. Only a publishable key may ship in an app. A `403` saying "This API key lacks the permission …" means the key is limited: ask the user to add that
   permission to the key on the dashboard's API keys page; don't work around it.
2. **Keep tokens out of browser JavaScript** where you can: set the access and refresh tokens as `HttpOnly`,
   `Secure`, `SameSite=Lax` cookies from your server. Mobile apps keep them in the Keychain / Keystore.
3. **Every response is an envelope** `{ message, data, errors }` (errors also carry `status: false` and `code`).
   Check the HTTP status, read `data` on success, and show `message` to users. Never show `errors[0].message`; it's
   a technical detail. On errors `data` is `{}`, not `null`, so don't use `data == null` as the failure test.
4. **OTP passwordless sign-in has two modes.** `GET /api/Auth/otp/auth-token/{requester}` (default, no user stored,
   `sub` = the email/phone) or `?account=true` (a real user, `sub` = user id). Pick one per app and never switch:
   the same person gets a different `sub`. New apps use `?account=true`. Only account mode supports passkeys, TOTP
   and profile endpoints.
5. **Passkeys need the site's origin in the project's callback URLs** (dashboard, Authentication tab). Send the
   browser's `Origin` header (after checking it's your own site) as `origin`; never take it from the request body.
   Native apps' servers send the site's origin; Android apps also need their `android:apk-key-hash:…` value in the
   callback URLs ([passkeys.md](passkeys.md#mobile-apps)).
6. **Verify access tokens yourself** in your backend: RS256 with your project's public key, issuer
   `techupstudio.authentication.api`, audience = your project domain. See [verify-tokens.md](verify-tokens.md).
7. **Roles are set only from your backend**: in the sign-up body or in the OAuth code exchange. Changing them later
   (`update-roles`, and custom claims with `update-claims`) needs a project administrator's token, so it's an admin
   action, not a backend shortcut. Users can't change their own roles or claims. Reserved roles (`_ADMINISTRATOR`, `_ANONYMOUS`,
   `_REFRESH_TOKEN`) are refused.
8. **Each verified OTP authorizes one action**, and each TOTP code, recovery code, passkey ceremony, OAuth
   access code and refresh token works once. Always store the newest token pair and refresh one call at a time. Don't retry a successful step; request a new code instead.
9. **Rate limits return `429`** with the wait time in `message`. Show it; don't retry in a loop. See
   [errors-and-limits.md](errors-and-limits.md).
10. **A server signing people in with passkeys forwards their IP** in `X-Techup-Client-Ip` on
    `POST /api/Passkey/signin/options` and `signin/verify`. Otherwise every sign-in comes from your server's address
    and all users share one limit.

## Which flow do I need?

| The app wants to... | Use | Read |
|---|---|---|
| Sign users in with email/phone/username + password | `POST /api/Auth/{email,phone}-signup`, `/{email,phone,username}-signin` | [sign-in-and-tokens.md](sign-in-and-tokens.md) |
| Let guests start without an account | `POST /api/Auth/anonymous-signup` | [sign-in-and-tokens.md](sign-in-and-tokens.md) |
| Keep users signed in / sign out | `POST /api/Auth/refresh-token`, `/sign-out` | [sign-in-and-tokens.md](sign-in-and-tokens.md) |
| Sign in with only an email/SMS code | `get-otp` + `verify-otp` (reason `auth`) + `auth-token?account=true` | [otp.md](otp.md) |
| Require a code before sign-up, sign-in, password reset, email change, delete | `get-otp` + `verify-otp`, then the action | [otp.md](otp.md) |
| "Sign in with Google / Apple / Microsoft / Facebook / GitHub / X" | `GET /api/OAuth/signin` redirect + `POST /api/User/oauth-user` | [oauth.md](oauth.md) |
| Passkeys (Face ID, Touch ID, Windows Hello) on the web | `/api/Passkey/*` | [passkeys.md](passkeys.md) |
| Passkeys in a native iOS / Android app | `/api/Passkey/*` + `apple-app-site-association` / `assetlinks.json` | [passkeys.md](passkeys.md#mobile-apps) |
| Confirm the signed-in user with a passkey before an action | `/api/Passkey/verify/*` | [passkeys.md](passkeys.md#confirm-its-you-step-up) |
| Authenticator app codes as a step-up check | `/api/Mfa/totp/*` | [totp-and-telegram.md](totp-and-telegram.md) |
| Reset a user's lost authenticator from your server (admin/support) | `GET /api/Mfa/totp/users/{userId}`, `POST …/reset` | [totp-and-telegram.md](totp-and-telegram.md) |
| Link Telegram and send codes there | `/api/Mfa/link`, `/api/Mfa/verify`, `get-otp?userIdRequester=true` | [totp-and-telegram.md](totp-and-telegram.md) |
| Change email/phone/password, forgot password, delete account, username, claims, linked logins | `/api/User/*` | [account.md](account.md) |
| Add a password to a Google/Apple account | `get-otp` (`set_password`) + `POST /api/User/set-password` | [account.md](account.md) |
| Assign or change roles | sign-up `roles`, OAuth exchange `roles`, `PATCH /api/User/update-roles` (admin token) | [sign-in-and-tokens.md](sign-in-and-tokens.md) |
| End your own sessions when a user signs out elsewhere | back-channel logout URL | [backchannel-logout.md](backchannel-logout.md) |
| Protect your own API with Techup tokens | verify JWTs locally, or `GET /api/User/authorize-user` | [verify-tokens.md](verify-tokens.md) |
| Handle failures, 401/409/429, retries | | [errors-and-limits.md](errors-and-limits.md) |

## Before you write code

Ask the user (or check their config) for:

- The project's **API key** as a server-only secret, e.g. `TECHUP_API_KEY`: the primary key (dashboard, Overview
  tab) or a secret key from the API keys page with the permissions the backend uses. If the app calls the Auth API
  itself, also a separate **publishable** key for the app.
- The **project ID**, only if they use OAuth.
- The **public key** and **audience/domain** (Authentication tab, *Token verification*) if a backend verifies tokens.
- Which **sign-in methods** they want and, for OTP sign-in, whether the app is new (use `?account=true`) or already
  live without it (keep the default mode).
- The project's **auth settings** that change flows: verification rules (sign-up/sign-in/etc. require a code),
  token expiry, OTP length, password rule, callback URLs, anonymous users. These live in the dashboard; your code
  can't read or change them. See `https://platform.techupstudio.com/docs/guides/auth-config`.

## Minimal server helper (Node / Next.js)

Use one helper for every call. Full version with error class and cookie handling: [sign-in-and-tokens.md](sign-in-and-tokens.md).

```ts
const AUTH_BASE_URL = 'https://auth.techupstudio.com';

export async function authCall<T>(method: string, path: string, body?: unknown, accessToken?: string,
                                  headers?: Record<string, string>): Promise<T> {
  const res = await fetch(new URL(path, AUTH_BASE_URL), {
    method,
    headers: {
      apiKey: process.env.TECHUP_API_KEY!, // server only
      'Content-Type': 'application/json',
      Accept: 'application/json',
      ...(accessToken ? { Authorization: `Bearer ${accessToken}` } : {}),
      ...headers, // e.g. X-Techup-Client-Ip on passkey sign-in
    },
    body: body == null ? undefined : JSON.stringify(body),
    cache: 'no-store',
  });
  const env = await res.json().catch(() => ({}));
  // show env.message to users, never errors[0].message
  if (!res.ok || env.status === false) throw Object.assign(new Error(env.message || 'Request failed'), { status: res.status });
  return env.data as T;
}
```

## Reference files

- [sign-in-and-tokens.md](sign-in-and-tokens.md): BFF setup, sign-up, sign-in, anonymous users, sessions and single-use refresh tokens, sign-out, roles.
- [backchannel-logout.md](backchannel-logout.md): logout tokens sent to your backend when a session ends, and how to verify them.
- [otp.md](otp.md): one-time codes, reasons, verification rules, passwordless sign-in and its two modes.
- [oauth.md](oauth.md): social sign-in redirect, callback, code exchange, linked logins.
- [passkeys.md](passkeys.md): WebAuthn registration and sign-in through your server, rate limits and `X-Techup-Client-Ip`, browser code, native iOS/Android apps, troubleshooting.
- [totp-and-telegram.md](totp-and-telegram.md): authenticator app, recovery codes, guarding actions with a code, server reset, Telegram linking, codes to Telegram.
- [account.md](account.md): change email/phone/password, set a password, password strength, confirm, forgot password, delete account, username, claims.
- [verify-tokens.md](verify-tokens.md): token claims, verifying in Node and ASP.NET Core, `authorize-user`.
- [errors-and-limits.md](errors-and-limits.md): envelope, status codes, messages, rate limits, single-use rules.
