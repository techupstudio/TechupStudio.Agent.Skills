# Back-channel logout

Access tokens you verify offline keep working until they expire, even after the user signs out. If your backend
keeps its own sessions or caches tokens, give the project a **back-channel logout URL**: when a session ends, the
Auth API POSTs a signed **logout token** to it, server to server, and you end that session straight away. It follows
[OpenID Connect Back-Channel Logout 1.0](https://openid.net/specs/openid-connect-backchannel-1_0.html), so libraries
for that standard work too.

## Set it up

1. Add an endpoint to your backend that accepts the request below (e.g. `POST /auth/backchannel-logout`).
2. Ask the user to enter it on the dashboard: project → **Authentication** → *Security & Lifespans* →
   **Back-channel logout URL**. If the field isn't there, the feature isn't available for the project yet.

The URL must be a full `https://` URL (at most 2048 characters, no `#fragment`, no user name or password) on a
public host: a real domain name or a public IP, not `localhost`, a bare name or a private address. It's checked on
save and again at every send. Clear the field to stop the logout tokens.

## When one is sent

| What happened | Token has `sid` | What to end |
|---|---|---|
| The user signed out on one device | yes | that session |
| A replaced refresh token was used again (likely stolen) | yes | that session |
| Sign out everywhere, password change or reset, account deletion, or anything else that ends all sessions | no | every session of that user |

The session ID is the claim `http://techupstudio.authentication.api.com/claims/sid` on access and refresh tokens
([sign-in-and-tokens.md](sign-in-and-tokens.md#sessions)). Store it with your session at sign-in so you can find
the session a logout token names.

## The request

```
POST /auth/backchannel-logout HTTP/1.1
Content-Type: application/x-www-form-urlencoded

logout_token=eyJhbGciOiJSUzI1NiIsInR5cCI6ImxvZ291dCtqd3QifQ...
```

- Answer within 5 seconds. Any `2xx` counts as delivered. Redirects aren't followed.
- No answer, a timeout, a dropped connection, `408`, `429` or a `5xx` is retried after 10 seconds, 1 minute and
  5 minutes. A `3xx`, any other `4xx`, or a TLS or DNS failure isn't retried.
- Each attempt carries a **new** logout token (new `jti`), so handling the same logout twice must be harmless.
- Delivery never holds up or undoes the sign-out itself. Treat it as a fast extra signal and keep access tokens
  short-lived.

## The logout token

A JWT signed `RS256` with the project's key, the same one as its access tokens. Header
`{ "alg": "RS256", "typ": "logout+jwt" }`.

| Claim | Value |
|---|---|
| `iss` | `techupstudio.authentication.api` |
| `aud` | the project's domain (same audience as access tokens) |
| `iat`, `exp` | when it was made; `exp` = `iat` + 120 s. A retry can be made minutes after the session ended |
| `jti` | unique per logout token |
| `sub` | the user ID (as in their access tokens) |
| `sid` | the session that ended; **absent** when all of the user's sessions ended |
| `events` | `{ "http://schemas.openid.net/event/backchannel-logout": {} }` |
| `http://techupstudio.authentication.api.com/claims/projectid` | the project ID |
| `http://techupstudio.authentication.api.com/claims/valid_after` | only without `sid`: when the sessions ended (Unix seconds, never after `iat`) |

There is never a `nonce`.

## Verify it

Answer `400` if any check fails:

1. The body has a `logout_token` form field.
2. `alg` is `RS256`, `typ` is `logout+jwt`, and the signature checks out with the project's public key. The `typ`
   check is what stops someone posting one of your users' access tokens as a logout token.
3. `iss` and `aud` match, `exp` hasn't passed and `iat` isn't in the future (allow 2 minutes of clock skew).
4. `events` has the back-channel logout key, there's no `nonce`, and there's a `sub`, a `sid` or both.
5. The project ID claim is your project.
6. You haven't accepted this `jti` before (remember accepted ones for at least 5 minutes).

Then answer `200` and:

- **With `sid`:** end that session.
- **Without `sid`:** end every session of `sub` and refuse that user's tokens issued **before `valid_after`** (use
  `iat` only if `valid_after` is missing or later). Don't cut off at `iat`: the user may have signed in again since
  (e.g. right after changing their password). Never move an existing cut-off back.

A token for a session you don't know is still valid: answer `200` so it isn't retried. The endpoint has no user and
no API key, so the signature is the only proof the request is genuine. Never skip the checks and never echo the
token back.

## Example (Node.js, Express, `jose`, Redis)

```ts
import express from 'express';
import { createPublicKey } from 'node:crypto';
import { jwtVerify } from 'jose';
import Redis from 'ioredis';

const redis = new Redis(process.env.REDIS_URL!);
const publicKey = createPublicKey({
  key: Buffer.from(process.env.TECHUP_PUBLIC_KEY!, 'base64'), // Authentication → Token verification
  format: 'der',
  type: 'pkcs1',
});
const NS = 'http://techupstudio.authentication.api.com/claims/';
const EVENT = 'http://schemas.openid.net/event/backchannel-logout';

const app = express();
app.post('/auth/backchannel-logout', express.urlencoded({ extended: false }), async (req, res) => {
  res.set('Cache-Control', 'no-store');
  try {
    const token = req.body?.logout_token;
    if (typeof token !== 'string') throw new Error('missing logout_token');
    const { payload } = await jwtVerify(token, publicKey, {
      algorithms: ['RS256'],
      typ: 'logout+jwt',
      issuer: 'techupstudio.authentication.api',
      audience: process.env.TECHUP_DOMAIN!,
      clockTolerance: 120,
      requiredClaims: ['iat', 'exp', 'jti'],
    });
    if (payload.iat! > Date.now() / 1000 + 120) throw new Error('issued in the future');
    if (!payload.events || typeof payload.events !== 'object' || !(EVENT in payload.events)) throw new Error('not a logout token');
    if ('nonce' in payload) throw new Error('nonce not allowed');
    if (!payload.sub && !payload.sid) throw new Error('no sub or sid');
    if (payload[NS + 'projectid'] !== process.env.TECHUP_PROJECT_ID) throw new Error('another project');
    if (!(await redis.set(`logout-jti:${payload.jti}`, '1', 'EX', 300, 'NX'))) throw new Error('replayed');

    if (payload.sid) {
      await endSession(payload.sid as string); // your code
    } else {
      const after = Number(payload[NS + 'valid_after']);
      const cutOff = Number.isInteger(after) && after <= payload.iat! ? after : payload.iat!;
      await endAllSessions(payload.sub!, cutOff); // your code: refuse tokens issued before cutOff, keep a later one
    }
    return res.sendStatus(200);
  } catch {
    return res.sendStatus(400);
  }
});
```
