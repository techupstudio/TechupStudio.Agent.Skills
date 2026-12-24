# Passkeys (WebAuthn)

Public guide: `https://platform.techupstudio.com/docs/guides/passkeys`.

Users sign in with Face ID, Touch ID, Windows Hello, a phone or a security key, with no username or password. A
passkey sign-in proves the device and the user, so it counts as multi-factor.

## Before you start

- **Users need a real account** to add a passkey: password sign-up, OAuth, or OTP sign-in in account mode
  (`?account=true`, see [otp.md](otp.md)). Plain OTP tokens and guests get `404 User not found`. Signing in with a
  passkey works for anyone who has one.
- **Your site's origin is in the project's callback URLs** (dashboard, Authentication → Callback URLs), e.g.
  `https://YOUR_DOMAIN/login`, plus `http://localhost:3000/login` for local work. That's the only setting passkeys
  need. New URLs can take a minute or more to apply.
- **Your backend sits between the browser and the API.** The browser calls only your site; your server adds the
  `apiKey` and the user's token. On `signin/options` and `signin/verify` it also forwards the person's IP address in
  `X-Techup-Client-Ip` (see [Rate limits](#rate-limits)).

## Which site a passkey belongs to

- Every options call sends `origin`: the origin of the page running the ceremony (e.g. `https://shop.example.com`).
- It must equal the scheme, host and port of one of the project's callback URLs, or the call returns `400`.
- The passkey is tied to that origin's host (the relying-party id). Moving the site to another host leaves its
  passkeys behind.
- Only `https` origins work, except `http://localhost` for development. `localhost` and `127.0.0.1` are different
  origins: always open the app on the same one.
- A passkey registered in another project is refused, even if both projects share a site.

## Endpoints

All need `apiKey`. Registration and management also need the user's `Authorization: Bearer` token; sign-in doesn't.

| Endpoint | Body | Returns (`data`) |
|---|---|---|
| `POST /api/Passkey/signin/options` | `{ origin }` | `{ ceremonyId, options }` |
| `POST /api/Passkey/signin/verify` | `{ ceremonyId, credential }` | `AuthResponse` (tokens) |
| `POST /api/Passkey/register/options` (user) | `{ origin }` | `{ ceremonyId, options }` |
| `POST /api/Passkey/register/verify` (user) | `{ ceremonyId, credential, name? }` | the saved passkey |
| `POST /api/Passkey/verify/options` (user) | `{ origin }` | `{ ceremonyId, options }` listing only this user's passkeys |
| `POST /api/Passkey/verify` (user) | `{ ceremonyId, credential }` | `{ verified, userId, passkeyId, verifiedAt }`; no tokens |
| `GET /api/Passkey` (user) | | `[{ id, name, createdAt, isBackedUp, transports }]` |
| `PATCH /api/Passkey/{id}` (user) | `{ name }` (1 to 64 characters) | the renamed passkey |
| `DELETE /api/Passkey/{id}` (user) | | the removed passkey |

- `options` is standard WebAuthn JSON; pass it to the browser unchanged. `credential` is the browser's
  `PublicKeyCredential.toJSON()`.
- A `ceremonyId` works once and expires after 5 minutes. It's tied to the project (and for registration, the user).
- Sign-in rate limits: see [Rate limits](#rate-limits) below.
- Delete is refused when it would leave the user no way in (no password, email or phone). It removes only the
  server copy; the user deletes it from their device or password manager.
- Passkey ids are base64url; URL-encode them in paths anyway.

```bash
curl -X POST 'https://auth.techupstudio.com/api/Passkey/signin/options' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{ "origin": "https://YOUR_DOMAIN" }'
```

## Rate limits

Available from the Authentication API release after 2026-11-20. Until then, sign-in verify allows 20 attempts per
client IP per project per 5 minutes.

The "client" is the calling IP address plus, if sent, the address in the `X-Techup-Client-Ip` header. The "calling
IP" is the address the request actually comes from, whatever the header says. Over any limit you get `429` with the
wait in `message`.

| Endpoint | Counts | Limits |
|---|---|---|
| `signin/verify` | failed answers only (people signing in never use it up) | 10 per passkey per 15 minutes (a successful sign-in with that passkey clears it); 20 per client per 5 minutes; 200 per calling IP per 5 minutes |
| `signin/options` | every request | 30 per client and 3000 per calling IP per 5 minutes |
| `verify` | failed answers only | 10 per user per 15 minutes (a successful check clears it) |
| `verify/options` | every request | 30 per user per 5 minutes |

**Signing in through your own server (BFF):** every request then comes from your server's one address, so without
the header everyone shares one client limit. Send the person's IP address in `X-Techup-Client-Ip` on
`signin/options` and `signin/verify`. It must be a plain IP address (anything else is ignored). The calling-IP
limit still applies, so naming a new address on each try doesn't get round the per-client limit.

## Confirm it's you (step-up)

Before a sensitive action (a payout, changing sign-in methods), confirm the signed-in user with one of their own
passkeys: `POST /api/Passkey/verify/options`, then `POST /api/Passkey/verify`, both with the user's token. Auth
checks that the passkey belongs to the token's user and asks for their fingerprint, face or PIN. It doesn't sign them
in again.

- Call both from your server, and do the action in the same request as `verify` (or keep a short single-use grant).
  A browser saying it passed proves nothing.
- Bind each `ceremonyId` to the user and the action on your side (e.g. Redis, 5 minutes) and use it once, so a
  check started for one action can't be spent on another.
- Sign-in ceremonies are refused here, and these are refused by `signin/verify`.
- `verify/options` returns `400` when the user has no passkeys. If they have one, don't offer a weaker way (an
  email code) for the same action.
- Start the browser prompt straight from the user's click; Safari won't show passkeys otherwise.

## Your server routes

| Your route (example) | Calls |
|---|---|
| `POST /api/auth/passkey/options` | `POST /api/Passkey/signin/options` with the request's origin |
| `POST /api/auth/passkey/verify` | `POST /api/Passkey/signin/verify`, then set the session like any sign-in |
| `GET /api/account/passkeys` | `GET /api/Passkey` (user token) |
| `POST /api/account/passkeys/options` | `POST /api/Passkey/register/options` with the origin (user token) |
| `POST /api/account/passkeys/verify` | `POST /api/Passkey/register/verify` (user token) |
| `PATCH /api/account/passkeys/[id]` | `PATCH /api/Passkey/{id}` (user token) |
| `DELETE /api/account/passkeys/[id]` | `DELETE /api/Passkey/{id}` (user token) |

Take the origin from the request's `Origin` header **after** checking it's your own site; never from the body. The
same check protects these routes against cross-site requests.

```ts
// The person's IP, so each one gets their own sign-in limit. Use the address your proxy / host sets
// (the left-most x-forwarded-for entry is only trustworthy if your proxy overwrites the header).
function clientIpHeader(req: Request): Record<string, string> {
  const ip = req.headers.get('x-forwarded-for')?.split(',')[0]?.trim() || req.headers.get('x-real-ip')?.trim();
  return ip ? { 'X-Techup-Client-Ip': ip } : {};
}

// app/api/auth/passkey/options/route.ts
export async function POST(req: Request) {
  const origin = req.headers.get('origin');
  if (origin !== process.env.APP_ORIGIN) return new Response('Forbidden', { status: 403 });
  return Response.json(
    await authCall('POST', '/api/Passkey/signin/options', { origin }, undefined, clientIpHeader(req)));
}

// app/api/auth/passkey/verify/route.ts
export async function POST(req: Request) {
  if (req.headers.get('origin') !== process.env.APP_ORIGIN) return new Response('Forbidden', { status: 403 });
  const { ceremonyId, credential } = await req.json();
  const auth = await authCall<AuthResponse>(
    'POST', '/api/Passkey/signin/verify', { ceremonyId, credential }, undefined, clientIpHeader(req));
  await setSession(auth); // see sign-in-and-tokens.md
  return Response.json({ id: auth.id });
}

// app/api/account/passkeys/options/route.ts (signed in)
export async function POST(req: Request) {
  const origin = req.headers.get('origin');
  if (origin !== process.env.APP_ORIGIN) return new Response('Forbidden', { status: 403 });
  const accessToken = await currentAccessToken(); // from your HttpOnly cookie, refreshed if expired
  return Response.json(await authCall('POST', '/api/Passkey/register/options', { origin }, accessToken));
}
```

.NET: the same calls with `HttpClient`; pass `Request.Headers.Origin` after checking it, add
`X-Techup-Client-Ip: HttpContext.Connection.RemoteIpAddress` (with forwarded headers configured) on the two sign-in
calls, and return `options` to the browser unchanged.

## Browser

```ts
type Pkc = typeof PublicKeyCredential & {
  parseCreationOptionsFromJSON(o: unknown): PublicKeyCredentialCreationOptions;
  parseRequestOptionsFromJSON(o: unknown): PublicKeyCredentialRequestOptions;
};
const pkc = () => (typeof window === 'undefined' ? undefined : (window.PublicKeyCredential as Pkc | undefined));
export const passkeysSupported = () => typeof pkc()?.parseRequestOptionsFromJSON === 'function';

const post = async (url: string, body?: unknown) => {
  const res = await fetch(url, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(body ?? {}) });
  if (!res.ok) throw new Error((await res.json().catch(() => ({}))).message || 'Request failed');
  return res.json();
};

// Sign in (no username needed)
export async function signInWithPasskey() {
  const { ceremonyId, options } = await post('/api/auth/passkey/options');
  const credential = await navigator.credentials.get({ publicKey: pkc()!.parseRequestOptionsFromJSON(options) });
  return post('/api/auth/passkey/verify', { ceremonyId, credential: (credential as PublicKeyCredential).toJSON() });
}

// Add a passkey (signed in)
export async function addPasskey(name: string) {
  const { ceremonyId, options } = await post('/api/account/passkeys/options');
  const credential = await navigator.credentials.create({ publicKey: pkc()!.parseCreationOptionsFromJSON(options) });
  return post('/api/account/passkeys/verify', { ceremonyId, credential: (credential as PublicKeyCredential).toJSON(), name });
}

// The user closed the prompt or it timed out: not an error to show.
export const isPasskeyCancel = (e: unknown) => e instanceof DOMException && e.name === 'NotAllowedError';
```

- `parse…FromJSON` and `toJSON()` exist in current Chrome, Edge, Safari and Firefox. Hide passkey buttons when
  `passkeysSupported()` is false, or use the `@github/webauthn-json` helpers for older browsers.
- In React, read support with `useSyncExternalStore(() => () => {}, passkeysSupported, () => false)` so server
  rendering and hydration agree.
- Autofill: call `navigator.credentials.get` with `mediation: 'conditional'` and add
  `autocomplete="username webauthn"` to the username input.

## UI

- **Login page:** "Sign in with a passkey" next to the other methods; after verify, same handling as any sign-in.
- **Account settings:** a "Sign-in & security" section listing passkeys (show `isBackedUp` as "synced") with add,
  rename and remove.
- A device-based default name ("Mac", "iPhone") is fine; let users rename it.
- Confirm before removing, and remind users to delete it from their device too.

## Troubleshooting

| You see | Why |
|---|---|
| `400 This origin isn't one of the project's callback URLs.` | The origin (scheme, host, port) isn't in the callback URLs, or a new URL hasn't applied yet. `localhost` ≠ `127.0.0.1`. |
| `400 The passkey couldn't be verified.` | The user picked a passkey this project doesn't know (made for another app on the same host, e.g. another `localhost` app, or removed here), or the browser signed for a different origin than the one sent. |
| `429 Too many sign-in attempts. Try again in N seconds.` | A sign-in limit was hit. If every user hits it at once, your server isn't sending `X-Techup-Client-Ip`. |
| `400 The passkey couldn't be verified.` from an Android app | The app's `android:apk-key-hash:…` value isn't in the callback URLs (check every signing key: upload, app signing, debug). |
| `400 This passkey request has expired.` | The `ceremonyId` was used, is older than 5 minutes, or belongs to another user. Start again. |
| `404 User not found` when adding | Plain OTP or guest token. Use account mode or another sign-in method. |
| No passkey prompt | Old browser without the JSON helpers, or the page isn't on `https` / `localhost`. |

Passkeys made on `localhost` stay in the device's keychain under "localhost". Delete them after testing.

## Mobile apps

Available from the Authentication API release after 2026-11-20. Until then, only web apps (including installed
PWAs) work on phones.

Native iOS and Android apps use the same endpoints through the app's own server. The passkey belongs to your
website's RP id, and the website proves the app may use it.

- **Origin:** the app's server sends the **site's** origin (e.g. `https://YOUR_DOMAIN`) as `origin` on the options
  calls, as a browser would. That origin must be in the callback URLs as usual. Don't take it from the app; hard-code
  or configure it on the server.
- **iOS:** serve `https://YOUR_DOMAIN/.well-known/apple-app-site-association` listing the app under `webcredentials`
  (`{ "webcredentials": { "apps": ["TEAMID.com.example.app"] } }`), and give the app the
  `webcredentials:YOUR_DOMAIN` associated domain. iOS signs with the site's `https://` origin, so nothing else is
  needed.
- **Android:** serve `https://YOUR_DOMAIN/.well-known/assetlinks.json` giving the app
  `delegate_permission/common.get_login_creds` (with its package name and SHA-256 certificate fingerprints). Android
  signs with `android:apk-key-hash:<base64url SHA-256 of the signing certificate>` as the origin instead of the
  site. Add that exact value to the project's callback URLs, **once per signing key** (e.g. both the Play upload key
  and the Play app signing key, plus a debug key for local builds). These entries are only accepted as app origins,
  never as a website origin.
- Pass `options` to the platform API (iOS `ASAuthorizationPlatformPublicKeyCredentialProvider`, Android Credential
  Manager) and send its JSON response back as `credential`, like the browser's `toJSON()`.
- Your app's server forwards the person's IP in `X-Techup-Client-Ip` on sign-in, as for web.

To get the Android value from a certificate's SHA-256 fingerprint (hex with colons, as shown by `keytool` or the Play
Console):

```bash
echo 'AB:CD:…' | tr -d ':' | xxd -r -p | base64 | tr '+/' '-_' | tr -d '='
# → android:apk-key-hash:<that output>
```
