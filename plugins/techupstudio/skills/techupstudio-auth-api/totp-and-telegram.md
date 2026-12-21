# Authenticator app (TOTP) and Telegram

Public guide: `https://platform.techupstudio.com/docs/guides/mfa`.

Every `/api/Mfa/*` endpoint acts for the signed-in user: send `apiKey` and the user's `Authorization: Bearer` token,
from your backend. The user needs a real account (password, OAuth, or OTP in account mode, see [otp.md](otp.md)).
Plain OTP and guest tokens get `404 User not found` or `401`.

## Authenticator app (TOTP)

Standard 6-digit, 30-second codes (RFC 6238, SHA-1): Google Authenticator, Microsoft Authenticator, Apple Passwords,
1Password, Authy and others work. Users also get 10 one-time recovery codes.

**Sign-in doesn't ask for TOTP yet.** Turning it on doesn't change any sign-in endpoint. Use it as a **step-up
check** before sensitive actions (changing a password, exporting data, deleting the account). Apps that sign in with
email/SMS codes should offer [passkeys](passkeys.md) first; the code already proves the user has the inbox or phone.

| Endpoint | Body | Returns (`data`) |
|---|---|---|
| `GET /api/Mfa/totp` | | `{ enabled, recoveryCodesLeft }` |
| `POST /api/Mfa/totp/setup` | | `{ sharedKey, authenticatorUri }` |
| `POST /api/Mfa/totp/confirm` | `{ code }` | `{ recoveryCodes: [10] }`; TOTP is now on |
| `POST /api/Mfa/totp/verify` | `{ code }` or `{ recoveryCode }` | `{ verified, method, recoveryCodesLeft }` |
| `POST /api/Mfa/totp/recovery-codes` | `{ code }` (app code only) | `{ recoveryCodes: [10 new] }` |
| `POST /api/Mfa/totp/disable` | `{ code }` or `{ recoveryCode }` | `{ enabled: false, recoveryCodesLeft: 0 }` |

### 1. Set up (from a click)

```bash
curl -X POST 'https://auth.techupstudio.com/api/Mfa/totp/setup' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Authorization: Bearer ACCESS_TOKEN'
```

```json
{
  "message": "…",
  "data": {
    "sharedKey": "JBSW Y3DP EHPK 3PXP",
    "authenticatorUri": "otpauth://totp/YOUR_DOMAIN:ama%40example.com?secret=JBSWY3DPEHPK3PXP&issuer=YOUR_DOMAIN"
  }
}
```

- Render `authenticatorUri` as a QR code (e.g. `qrcode` package: `await QRCode.toDataURL(uri)`) and show `sharedKey`
  for manual entry. The app shows the project's domain and the user's email, username or phone.
- **Call `setup` when the user presses a button, not when a component mounts.** Every `setup` replaces the key, so
  an earlier QR code stops working (React runs effects twice in development). Two setups at once: the second gets
  `409`.
- While TOTP is on, `setup` returns `409`: turn it off first.
- Don't log or store `sharedKey` / `authenticatorUri` in your app.

### 2. Confirm the first code

```bash
curl -X POST 'https://auth.techupstudio.com/api/Mfa/totp/confirm' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Authorization: Bearer ACCESS_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{ "code": "123456" }'
```

`data.recoveryCodes` has 10 codes like `ABCDE-12345`. Show them **once**, with a copy button and an "I've saved
them" step. They can't be fetched again.

### 3. Step-up check before a sensitive action

```bash
curl -X POST 'https://auth.techupstudio.com/api/Mfa/totp/verify' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Authorization: Bearer ACCESS_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{ "code": "123456" }'
```

`data.verified` is `true` and `data.method` is `totp` or `recovery_code`. Do the check on your server right before
the action (or record a short-lived "stepped up" flag in your session); don't trust a flag the client sends.

One input can take both kinds of code:

```ts
const body = /[a-z-]/i.test(value) ? { recoveryCode: value } : { code: value.replace(/\s/g, '') };
await authCall('POST', '/api/Mfa/totp/verify', body, accessToken);
```

### 4. Turn off / new recovery codes

- `disable` takes an app code or a recovery code (for users who lost the app) and deletes the key and recovery codes.
- `recovery-codes` needs an **app code** (recovery codes aren't accepted) and replaces all 10.

### Guarding an action with a code (step-up)

Works with the current API; nothing here needs a new release.

For actions that must be the account owner, not just whoever holds an unlocked phone (e.g. changing where money is
paid out, exporting data, deleting the account):

1. **Check everything else first.** Each code works once, so validate the request (formats, ownership, amounts,
   lookups) before checking the code. Otherwise a typo elsewhere burns a code and the user waits for the next one.
2. **Take the code with the request**: `totpCode` or `recoveryCode` next to the other fields of your own endpoint.
   Your server calls `POST /api/Mfa/totp/verify` with the user's token, then does the action. Nothing to remember
   between requests.
3. **Tell the client what's missing in a form it can act on.** E.g. answer `403` with a machine-readable reason:
   `authenticator_required` (no authenticator set up: start enrolment, `GET /api/Mfa/totp` says `enabled: false`) or
   `authenticator_code_required` (ask for the code), plus a message older clients can show as is.
4. **Pass the Auth API's refusals through**: "Invalid code.", "This code was already used. Wait for the next one."
   and the `429` are already worded for users.
5. **Right after enrolment, the next code is a new one.** The code that confirmed setup can't be used again, so a
   client that enrols and immediately guards an action should expect "already used" if the user is quick.
6. **Turning TOTP off is itself guarded**: `disable` checks the code, so don't call `verify` first (that would use
   it up).
7. **Tell the user** by email (not only push) when the guarded thing changes or TOTP is turned off: whoever has the
   phone may be the one doing it.

### Reset a user's authenticator from your server

Available from the Authentication API release after 2026-11-20.

For someone who lost the app and their recovery codes. Your server decides who may do it (e.g. an admin, after
checking the person's ID) and tells the user it happened; the Auth API sends nothing.

| Endpoint | Returns (`data`) |
|---|---|
| `GET /api/Mfa/totp/users/{userId}` | `{ enabled, recoveryCodesLeft }` for that user |
| `POST /api/Mfa/totp/users/{userId}/reset` | `{ enabled: false, recoveryCodesLeft: 0 }`; the key and recovery codes are deleted |

```bash
curl -X POST 'https://auth.techupstudio.com/api/Mfa/totp/users/USER_ID/reset' \
  -H 'apiKey: YOUR_API_KEY'
```

- `apiKey` only, no user token. `404` if the user isn't in the project.
- No code needed for support staff: project managers with admin or owner rights on users can reset anyone from the
  dashboard (project → Users → edit the user → "Reset authenticator app"). The endpoints below are for doing it
  from your own backend.
- Both return `403` unless server MFA reset is on for the project. It's off by default; a project owner or admin
  turns it on in the dashboard (Authentication → "Server can reset authenticator apps"). Ask the user to do that;
  don't try to change it through an API.
- Only the primary key or a secret key with `auth:mfa:admin` can call them, and anyone holding such a key can
  remove any user's authenticator: keep it on the server. Publishable keys in apps can't hold that permission.
- Resetting a user without TOTP succeeds and changes nothing. A setup that was started but never confirmed is
  cleared too. The user can set up an authenticator again afterwards.

### Rules

- **Each app code works once.** Reusing one returns `400` ("This code was already used…"): wait for the next code.
  Codes from about a minute either side of the server clock are accepted.
- **Each recovery code works once**, ignoring case, spaces and dashes.
- **5 attempts per user per 5 minutes**, app and recovery codes together, across all TOTP endpoints. Then
  `429 Too many attempts. Try again in N seconds.`
- **Setting up again replaces the key and the recovery codes.** Tell users to delete the old entry in their app.
- **`confirm` and `recovery-codes` replace all 10 recovery codes**; earlier ones stop working.
- Show the response's `message`, not `errors[0].message`.

## Telegram linking

Users link a Telegram chat to their account through the bot [@techupalertbot](https://t.me/techupalertbot). After
that, your app can send their one-time codes to Telegram.

1. Start a link. `requester` is the user's id (the token's sub):

   ```bash
   curl -X POST 'https://auth.techupstudio.com/api/Mfa/link' \
     -H 'apiKey: YOUR_API_KEY' \
     -H 'Authorization: Bearer ACCESS_TOKEN' \
     -H 'Content-Type: application/json' \
     -d '{ "channel": "Telegram", "requester": "USER_ID" }'
   ```

   `data.otpKey` is the link code.
2. Show a button to `https://t.me/techupalertbot?start=OTP_KEY`, or tell the user to send `/link OTP_KEY` to the
   bot. The bot replies in that chat with a one-time code.
3. The user types the code into your app; finish the link:

   ```bash
   curl -X POST 'https://auth.techupstudio.com/api/Mfa/verify' \
     -H 'apiKey: YOUR_API_KEY' \
     -H 'Authorization: Bearer ACCESS_TOKEN' \
     -H 'Content-Type: application/json' \
     -d '{ "otpKey": "OTP_KEY", "channel": "Telegram", "otpCode": "482913" }'
   ```

   The bot confirms with "Account linked". Only the user who started the link can finish it (others get `404`).

Users manage links in a private chat with the bot (up to 20 commands a minute): `/status` lists linked accounts
(`project domain: masked account`), `/unlink` or `/unlink <n>` removes one, `/help` lists commands. Your app has no
endpoint to list or remove a Telegram link; point users to the bot.

`WhatsApp` is accepted as a link channel, but codes can't be delivered over WhatsApp yet. Use Telegram.

## Send codes to the user's Telegram

Your app names the user; the API finds their linked chat. Your app never sees the chat id.

1. Request the code with `userIdRequester=true`. `requester` is the user's id, email, or phone (international
   format):

   ```bash
   curl -X POST 'https://auth.techupstudio.com/api/Otp/get-otp?userIdRequester=true' \
     -H 'apiKey: YOUR_API_KEY' \
     -H 'Content-Type: application/json' \
     -d '{ "requester": "ama@example.com", "channel": "Telegram", "reason": "sign_in" }'
   ```

   - `400 No authenticator link found for the selected channel`: the user hasn't linked Telegram. Offer email or SMS.
   - `400 Not supported.`: unknown user for most reasons (the API doesn't reveal whether the account exists). Show
     a neutral message.
2. Verify with **the same `requester`** you sent to `get-otp`:

   ```bash
   curl -X POST 'https://auth.techupstudio.com/api/Otp/verify-otp' \
     -H 'apiKey: YOUR_API_KEY' \
     -H 'Content-Type: application/json' \
     -d '{ "id": "OTP_ID", "code": "482913", "requester": "ama@example.com" }'
   ```
3. Do the action. Whether it accepts a code sent to Telegram depends on what the reason proves:

| Reason | Proves | Code sent to Telegram |
|---|---|---|
| `sign_in`, `auth`, `forgot_password`, `change_password`, `delete_account` | who the user is | **Accepted.** The action finds the verification by user: sign-in by email/phone/username, `auth-token?account=true`, forgot password by email, change password, delete account. |
| `sign_up`, `set_password`, `confirm_email`, `confirm_number`, `update_email`, `update_number` | that a specific address is the user's | **Not accepted.** Send the code to that address. |
| `other` | nothing by itself | A `200` from `verify-otp` is the answer (your own step-up checks). Count it once in your app. |

- Passwordless sign-in with a Telegram code needs account mode (`auth-token/{requester}?account=true`). The
  default mode has no user, so it doesn't accept these codes.
- Each verification works once.
- Codes requested the usual way (requester = the email/phone, no flag) work exactly as before.

Example: passwordless sign-in with a Telegram code, where the user typed their email:

```ts
const otp = await authCall<{ id: string }>('POST', '/api/Otp/get-otp?userIdRequester=true',
  { requester: email, channel: 'Telegram', reason: 'auth' });
// …user types the code…
await authCall('POST', '/api/Otp/verify-otp', { id: otp.id, code, requester: email });
const auth = await authCall<AuthResponse>('GET', `/api/Auth/otp/auth-token/${encodeURIComponent(email)}?account=true`);
```
