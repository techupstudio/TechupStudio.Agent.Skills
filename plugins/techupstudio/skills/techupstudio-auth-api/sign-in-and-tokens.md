# Sign-up, sign-in and tokens

Public guide: `https://platform.techupstudio.com/docs/guides/authentication`.

## Shape: your server sits in front of the Auth API (BFF)

```
browser / mobile app ──(your session)──▶ your backend ──(apiKey [+ user's Bearer token])──▶ auth.techupstudio.com
```

- The `apiKey` lives only on your backend (env var or secret store).
- Give your apps an auth API on your backend that mirrors the endpoints they need and adds the key. Mobile apps call
  your backend the same way a browser does.
- On web, your backend stores the access and refresh tokens in `HttpOnly` cookies. Browser JavaScript never sees them.
- Routes that change state should check the request's `Origin` header matches your site (CSRF guard), especially
  when you rely on cookies.

## Server helper

```ts
// lib/techup-auth.ts (server only)
const AUTH_BASE_URL = 'https://auth.techupstudio.com';

export class AuthApiError extends Error {
  constructor(public status: number, message: string) { super(message); }
}

export async function authCall<T>(
  method: 'GET' | 'POST' | 'PATCH' | 'DELETE',
  path: string,
  body?: unknown,
  accessToken?: string,
  headers?: Record<string, string>, // e.g. X-Techup-Client-Ip for passkey sign-in
): Promise<T> {
  const res = await fetch(new URL(path, AUTH_BASE_URL), {
    method,
    headers: {
      apiKey: process.env.TECHUP_API_KEY!,
      'Content-Type': 'application/json',
      Accept: 'application/json',
      ...(accessToken ? { Authorization: `Bearer ${accessToken}` } : {}),
      ...headers,
    },
    body: body == null ? undefined : JSON.stringify(body),
    cache: 'no-store',
  });
  const env = await res.json().catch(() => ({}));
  // Error responses look like { status: false, code, message, data: {}, errors }.
  // Show env.message to users; errors[0].message is a technical detail.
  if (!res.ok || env.status === false) throw new AuthApiError(res.status, env.message || 'Request failed');
  return env.data as T;
}

export type AuthResponse = {
  id: string;
  username?: string | null;
  email?: string | null;
  emailVerified: boolean;
  phoneNumber?: string | null;
  phoneNumberVerified: boolean;
  token: string;          // access token (JWT)
  refreshToken: string;
  expiresAt: string;      // access token expiry (ISO)
  refreshTokenExpiresAt: string;
};
```

.NET backends do the same with `HttpClient`: add `apiKey` to every request and `Authorization: Bearer <token>` for
user calls, and read `message` / `data` from the JSON body.

## Sign up

| Endpoint | Body |
|---|---|
| `POST /api/Auth/email-signup` | `{ "email", "password", "roles"? }` |
| `POST /api/Auth/phone-signup` | `{ "number", "password", "roles"? }` (international format, `+233…`) |

Note the phone sign-up field is `number`, while phone sign-in uses `phoneNumber`.

```bash
curl -X POST 'https://auth.techupstudio.com/api/Auth/email-signup' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{ "email": "ama@example.com", "password": "Str0ng-pass!", "roles": ["BASIC_USER"] }'
```

`201` response:

```json
{
  "message": "…",
  "data": {
    "id": "8c1f…",
    "email": "ama@example.com",
    "emailVerified": false,
    "token": "eyJhbGciOiJSUzI1NiIs…",
    "refreshToken": "…",
    "expiresAt": "2026-10-30T14:05:00Z",
    "refreshTokenExpiresAt": "2026-11-29T13:05:00Z"
  },
  "errors": []
}
```

- Passwords must match the project's password rule. A weak password returns `400`; `message` says what's wrong and
  `errors` lists the details.
- If the project has *Sign up verification* on, verify a `sign_up` code for that email/phone first ([otp.md](otp.md)).
- **Attach credentials to an existing user:** send the user's `Authorization: Bearer` token with sign-up. The email
  or phone and password are added to that user instead of creating a new one (this is how a guest keeps their data).
- Roles in the body are only safe because the call comes from your backend. Decide roles on the server; never pass
  through roles chosen by the client.

## Sign in

| Endpoint | Body |
|---|---|
| `POST /api/Auth/email-signin` | `{ "email", "password" }` |
| `POST /api/Auth/phone-signin` | `{ "phoneNumber", "password" }` |
| `POST /api/Auth/username-signin` | `{ "username", "password" }` |

```bash
curl -X POST 'https://auth.techupstudio.com/api/Auth/email-signin' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{ "email": "ama@example.com", "password": "Str0ng-pass!" }'
```

Returns `200` with the same `AuthResponse` as sign-up.

- If *Sign in verification* is on, verify a `sign_in` code first ([otp.md](otp.md)). A `sign_in` code sent to the
  user's linked Telegram also counts ([totp-and-telegram.md](totp-and-telegram.md)).
- 10 password attempts per identifier per 15 minutes; then `429` with the wait time, even with the right password.
  A successful sign-in resets the count.
- Other methods return the same `AuthResponse`: OTP ([otp.md](otp.md)), OAuth ([oauth.md](oauth.md)), passkeys
  ([passkeys.md](passkeys.md)). Handle them all with one "signed in" function.

### Example: Next.js route handler

```ts
// app/api/auth/signin/route.ts
import { cookies } from 'next/headers';
import { authCall, AuthApiError, type AuthResponse } from '@/lib/techup-auth';

export async function POST(req: Request) {
  if (req.headers.get('origin') !== process.env.APP_ORIGIN) return new Response('Forbidden', { status: 403 });
  const { email, password } = await req.json();
  try {
    const auth = await authCall<AuthResponse>('POST', '/api/Auth/email-signin', { email, password });
    await setSession(auth);
    return Response.json({ id: auth.id, email: auth.email });
  } catch (e) {
    if (e instanceof AuthApiError) return Response.json({ message: e.message }, { status: e.status });
    throw e;
  }
}

export async function setSession(auth: AuthResponse) {
  const jar = await cookies();
  const base = { httpOnly: true, secure: true, sameSite: 'lax' as const, path: '/' };
  jar.set('at', auth.token, { ...base, expires: new Date(auth.expiresAt) });
  jar.set('rt', auth.refreshToken, { ...base, expires: new Date(auth.refreshTokenExpiresAt) });
}
```

## Anonymous (guest) users

`POST /api/Auth/anonymous-signup` with `{ "deviceId": "…" }` returns `201` and an `AuthResponse` for a guest with
restricted roles. The project must have *Allow anonymous* on. Later, call `email-signup` / `phone-signup` with the
guest's Bearer token to turn it into a real account and keep its data. Guests can't use passkeys or TOTP.

## Keep users signed in

Access tokens are short-lived (*Token expiry* in the project's settings). Before `expiresAt`, or after a `401` from
your own API, exchange the refresh token:

```bash
curl -X POST 'https://auth.techupstudio.com/api/Auth/refresh-token' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{ "refreshToken": "REFRESH_TOKEN" }'
```

- Returns a new `AuthResponse` (new access and refresh tokens). Store both.
- The refresh token only works here; it isn't a Bearer token.
- A revoked or expired refresh token returns `401`: clear the session and send the user to sign in.
- Refresh once per request burst. If several requests hit an expired token at once, share one refresh call.

## Sign out

```bash
curl -X POST 'https://auth.techupstudio.com/api/Auth/sign-out' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{ "refreshToken": "REFRESH_TOKEN", "allSessions": false }'
```

- Revokes that refresh token; `"allSessions": true` revokes every refresh token the user has (sign out everywhere).
- Access tokens already issued stay valid until they expire. Keep their lifetime short and delete your cookies.
- Changing or resetting the password and deleting the account also end every session.

## Roles

Roles appear in the access token's role claim ([verify-tokens.md](verify-tokens.md)). Only your backend sets them:

- At sign-up: `"roles": ["BASIC_USER"]` in the sign-up body.
- With social sign-in: `roles` in the code exchange ([oauth.md](oauth.md)).
- Later: `PATCH /api/User/update-roles`. It takes the API key **and** the project ID, names the user in the `userId`
  header, and doesn't accept a user's token:

```bash
curl -X PATCH 'https://auth.techupstudio.com/api/User/update-roles' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'projectId: YOUR_PROJECT_ID' \
  -H 'userId: USER_ID' \
  -H 'Content-Type: application/json' \
  -d '{ "rolesToAdd": ["ADMIN"], "rolesToRemove": [] }'
```

- Returns the user and new tokens with the updated roles. Tokens issued earlier keep the old roles until they expire.
- A user from another project returns `404`.
- Reserved roles (`_ADMINISTRATOR`, `_ANONYMOUS`, `_REFRESH_TOKEN`) can't be added or removed.
- Roles are compared in uppercase. Use uppercase names (`ADMIN`, `BASIC_USER`) everywhere.
- Roles can also be changed on the dashboard's Users page.
