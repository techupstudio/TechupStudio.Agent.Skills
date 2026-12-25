# Social sign-in (OAuth)

Public guide: `https://platform.techupstudio.com/docs/guides/oauth`.

Providers: `Google`, `Apple`, `Microsoft`, `Facebook`, `GitHub`, `X` (also accepted as `Twitter`). Provider names
are case-insensitive.

## One-time setup (dashboard and provider console)

1. Create an OAuth app with the provider.
2. Set its redirect URI to exactly `https://auth.techupstudio.com/api/oauth/callback` (lowercase). The provider
   sends users there; your app never calls it.
3. In the dashboard, **Authentication → OAuth providers**: add the provider's client ID and secret and enable it.
4. In **Callback URLs** (same tab), add your app's return URL, e.g. `https://YOUR_DOMAIN/auth/callback` and
   `http://localhost:3000/auth/callback`. It must match the `CallbackUrl` you send **exactly**.

### X (Twitter)

- `Provider=X` and `Provider=Twitter` are the same provider and reach the same account; linked logins show as
  `Twitter`. The dashboard provider can be named either.
- In the X developer portal, set up *User authentication* for the app as a **Web App (confidential client)** with
  the callback URL above. Put the app's **OAuth 2.0 Client ID and Client Secret** in the dashboard, not its API key
  and secret.
- X uses PKCE; the Auth API handles it, so your app does nothing extra.
- Default scopes are `users.read tweet.read users.email`. X returns the email only if the X app has *Request email
  from users* on (X asks for privacy policy and terms URLs). Otherwise pass `Scopes=users.read%20tweet.read`
  (space-separated for X); those users then have no email, so ask for one (and verify it) if your app needs it.
- The user is identified by X's numeric user id, so a changed @handle still signs in to the same account.

## 1. Send the user to sign-in

Open this URL in the browser (on mobile, an in-app browser such as `ASWebAuthenticationSession` or Custom Tabs):

```
https://auth.techupstudio.com/api/OAuth/signin?Provider=Google&ProjectId=YOUR_PROJECT_ID&CallbackUrl=https%3A%2F%2FYOUR_DOMAIN%2Fauth%2Fcallback&State=RANDOM_VALUE
```

| Query | Required | Notes |
|---|---|---|
| `Provider` | yes | One of the providers above, enabled for the project. |
| `ProjectId` | yes | Your project ID. This URL can't carry the API key, so it names the project instead. |
| `CallbackUrl` | yes | URL-encoded; must exactly match a callback URL. |
| `State` | recommended | Up to 512 characters, returned unchanged. Random, tied to the user's session. |
| `Scopes` | no | Extra provider scopes, comma-separated. |

- Roles can't be passed here (anyone can edit the URL). Your backend passes them in step 3.
- Build the URL on your server so it can store `State` in the session (or an `HttpOnly` cookie) first.

## 2. Handle the callback

The user comes back to your `CallbackUrl` with query parameters:

| Outcome | Parameters |
|---|---|
| Success | `status=success`, `access-code`, `expires` (Unix ms, about 5 minutes), `state` |
| Failure | `status=failed`, `failure-reason`, `code` (HTTP status), `state` |

- **Check `state` first.** If it doesn't match the stored value, stop: that blocks login CSRF (an attacker signing
  your user into the attacker's account).
- On failure, show `failure-reason` and offer to try again.
- If the sign-in attempt can't be found (expired or already completed), the API answers `400` instead of
  redirecting.

## 3. Exchange the access code (backend only)

```bash
curl -X POST 'https://auth.techupstudio.com/api/User/oauth-user' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{ "code": "ACCESS_CODE", "roles": ["BASIC_USER"] }'
```

```json
{
  "message": "Success",
  "data": {
    "id": "USER_ID",
    "email": "ama@example.com",
    "username": "…",
    "token": "eyJ…",
    "refreshToken": "…",
    "expiresAt": "…",
    "refreshTokenExpiresAt": "…",
    "action": "signup",
    "provider": "Google",
    "userInfo": { "email": "ama@example.com", "name": "Ama Mensah", "picture": "https://…" }
  },
  "errors": []
}
```

- The code works once and expires after about 5 minutes. Exchange it immediately.
- `action` is `signin`, `signup` or `attach` (an existing account, e.g. same verified email, signing in with a new
  provider). `roles` apply only to `signup` and `attach`; they're ignored for `signin`. Reserved roles are refused.
- `userInfo` is the provider's raw profile; its fields differ per provider.
- Use `POST`. `GET /api/User/oauth-user?accessCode=…` is deprecated: codes in URLs end up in logs.

### Example: Next.js callback route

```ts
// app/auth/callback/route.ts
import { cookies } from 'next/headers';

export async function GET(req: Request) {
  const url = new URL(req.url);
  const jar = await cookies();
  const expected = jar.get('oauth_state')?.value;
  jar.delete('oauth_state');
  if (!expected || url.searchParams.get('state') !== expected) return Response.redirect(new URL('/login?error=state', url));
  if (url.searchParams.get('status') !== 'success') {
    const reason = url.searchParams.get('failure-reason') ?? 'Sign-in failed';
    return Response.redirect(new URL(`/login?error=${encodeURIComponent(reason)}`, url));
  }
  const auth = await authCall<AuthResponse & { action: string }>(
    'POST', '/api/User/oauth-user', { code: url.searchParams.get('access-code'), roles: ['BASIC_USER'] });
  await setSession(auth); // see sign-in-and-tokens.md
  return Response.redirect(new URL('/', url));
}
```

### Mobile apps

Point `CallbackUrl` at a page on your backend (it must be in the project's callback URLs), have it check `state`,
exchange the code with the API key, and then hand your own session to the app (for example by redirecting to the
app's universal link with a short-lived one-time code your backend issued). Don't put the API key in the app.

## Linked providers

With the user's Bearer token:

- `GET /api/User/logins` lists linked providers: `[{ provider, providerKey, providerDisplayName }]`.
- `DELETE /api/User/logins/{provider}/{providerKey}` unlinks one. The user can't sign in with it again until they
  link it again.
