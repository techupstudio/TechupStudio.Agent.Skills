# One-time codes (OTP) and passwordless sign-in

Public guide: `https://platform.techupstudio.com/docs/guides/otp`. All calls need the `apiKey` header and go from
your backend.

## How it works

1. Your backend requests a code for a **requester** (email or phone), a **channel** and a **reason**.
2. The API sends it with the project's sender settings and message templates.
3. The user types it in; your backend verifies it with the `id` from step 1.
4. Within the project's usage window, the action for that reason succeeds once for that requester.

## 1. Request a code

```bash
curl -X POST 'https://auth.techupstudio.com/api/Otp/get-otp' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{ "requester": "ama@example.com", "channel": "Email", "reason": "sign_up" }'
```

```json
{ "message": "…", "data": { "id": "OTP_ID", "prefix": "AB", "createdAt": "…", "expiresAt": "…" }, "errors": [] }
```

- Keep `data.id` (in your server session or return it to the client; it isn't secret). The code itself is never
  returned.
- `prefix` is optional. When it's set, show it on the code entry screen so users can match the right message
  (check your project's templates for how it appears). Send only the code to `verify-otp`.
- **Channels:** `Email`, `Sms`, `Whatsapp`. Phones must be in international format (`+233…`). SMS and WhatsApp
  work only if the project has those senders set up. Push notifications aren't allowed for codes. `Telegram` works
  only with `userIdRequester=true` (see [totp-and-telegram.md](totp-and-telegram.md)).
- **Reasons:** `sign_up`, `sign_in`, `auth`, `confirm_email`, `confirm_number`, `update_email`, `update_number`,
  `forgot_password`, `change_password`, `set_password`, `delete_account`, `other`. (`set_password` is available
  from the Authentication API release after 2026-11-20.)
- Emails may use plus-addressing (`name+tag@example.com`) and any top-level domain of 2+ letters.

### Resend

```bash
curl -X POST 'https://auth.techupstudio.com/api/Otp/resend-otp' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{ "id": "OTP_ID", "reason": "sign_up", "requester": "ama@example.com" }'
```

## 2. Verify it

```bash
curl -X POST 'https://auth.techupstudio.com/api/Otp/verify-otp' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{ "id": "OTP_ID", "code": "482913", "requester": "ama@example.com" }'
```

- `requester` must be the same value you sent to `get-otp`.
- `200` means verified. A wrong code returns `400` with a message to show.
- Every attempt counts, including parallel ones. After the project's max attempts the code is deleted and you get
  `400 "Too many tries. Request a new otp."`; offer "Send a new code".

## 3. Do the action

Call the action for the same requester before the usage window ends (a few minutes; set per project). Which
actions require a code depends on the project's verification rules (dashboard, Authentication tab):

| Rule | Reason | Action |
|---|---|---|
| Sign up verification | `sign_up` | `email-signup` / `phone-signup` |
| Sign in verification | `sign_in` | `email-signin` / `phone-signin` / `username-signin` |
| Confirm email / phone | `confirm_email` / `confirm_number` | `confirm-email` / `confirm-phone` |
| Change email / phone | `update_email` / `update_number` (code to the **current** address) | `change-email` / `change-phone` |
| Change password | `change_password` | `change-password` |
| Forgot password | `forgot_password` | `forgot-password` |
| Delete account | `delete_account` | `delete-user` |
| (always) | `set_password` (by email, to the address the user will sign in with) | `set-password` ([account.md](account.md)) |
| (always) | `auth` | `auth-token` (passwordless, below) |
| (your own checks) | `other` | none: a `200` from `verify-otp` is the answer |

Each verification authorizes **one** action. If the action fails (e.g. weak password), the verification stays usable
until it expires; once the action succeeds, a new code is needed. Account endpoints: [account.md](account.md).

## Passwordless sign-in

1. `get-otp` with `"reason": "auth"`.
2. `verify-otp`.
3. Exchange the verification for tokens:

```bash
curl 'https://auth.techupstudio.com/api/Auth/otp/auth-token/ama%40example.com?account=true' \
  -H 'apiKey: YOUR_API_KEY'
```

Returns the same `AuthResponse` as a password sign-in ([sign-in-and-tokens.md](sign-in-and-tokens.md)). URL-encode
the requester (`@` → `%40`, `+` → `%2B`). Each verification can be exchanged once.

### Two modes: pick one per app, never switch

| | Default (no `account`) | `?account=true` |
|---|---|---|
| User record | none | the project's user with that email/phone, **created on first sign-in** (address marked confirmed) |
| Token `sub` | the email, or the phone without `+` | the user's id |
| Refresh | issues another code-style token | normal user refresh |
| Passkeys, TOTP, profile endpoints, roles | **don't work** (no user) | work |
| Codes sent to linked Telegram | not accepted | accepted |

- **New apps: use `?account=true`.**
- **Apps already live without it: keep the default.** Switching changes every user's `sub`, so your data keyed by
  `sub` no longer matches. If an app must move, plan a migration that maps old `sub` values (email/phone) to the new
  user ids; don't just flip the flag.
- Write the choice down in the app's config or README so the next change doesn't flip it.

### Example: Next.js routes

```ts
// app/api/auth/otp/start/route.ts
export async function POST(req: Request) {
  const { email } = await req.json();
  const otp = await authCall<{ id: string; prefix?: string; expiresAt: string }>(
    'POST', '/api/Otp/get-otp', { requester: email, channel: 'Email', reason: 'auth' });
  return Response.json({ otpId: otp.id, prefix: otp.prefix, expiresAt: otp.expiresAt });
}

// app/api/auth/otp/verify/route.ts
export async function POST(req: Request) {
  const { email, otpId, code } = await req.json();
  await authCall('POST', '/api/Otp/verify-otp', { id: otpId, code, requester: email });
  const auth = await authCall<AuthResponse>(
    'GET', `/api/Auth/otp/auth-token/${encodeURIComponent(email)}?account=true`);
  await setSession(auth); // see sign-in-and-tokens.md
  return Response.json({ id: auth.id });
}
```

## Limits

- 5 codes per requester per 15 minutes per project, `get-otp` and `resend-otp` together. Over the limit: `429`
  with the seconds to wait in `message`.
- A second `get-otp` for the same requester and reason while one is still being sent returns `409`. Disable the
  button while the request is in flight.
- Max verification attempts per code are set per project.

## Testing

The dashboard's sender settings have a *Send me a test code* button that sends a code with the current settings and
templates. Test with real addresses you control; codes are delivered for real.
