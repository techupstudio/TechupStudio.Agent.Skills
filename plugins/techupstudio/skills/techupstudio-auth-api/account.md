# Account management

Endpoints that change a user's account. All need `apiKey`; most also need the user's `Authorization: Bearer`
token. Several need a verified one-time code first when the project's matching verification rule is on: request
and verify it as in [otp.md](otp.md), then call the endpoint within the usage window.

Most of these return a fresh `AuthResponse` (new tokens with the updated claims). Replace the stored tokens with it.

| Endpoint | Token | Body / query | Code needed when the rule is on |
|---|---|---|---|
| `PATCH /api/User/change-email` | user | `{ "currentValue": "old@x.com", "newValue": "new@x.com" }` | `update_email`, sent to the **current** email |
| `PATCH /api/User/change-phone` | user | `{ "currentValue": "+233…", "newValue": "+233…" }` | `update_number`, sent to the **current** phone |
| `PATCH /api/User/confirm-email` | user | (none) | `confirm_email`, sent to the user's email |
| `PATCH /api/User/confirm-phone` | user | (none) | `confirm_number`, sent to the user's phone |
| `PATCH /api/User/change-password` | user | `{ "currentPassword", "newPassword" }` | `change_password` |
| `PATCH /api/User/forgot-password` | none (or admin) | `{ "email", "newPassword" }` | `forgot_password` |
| `POST /api/User/set-password` | user | `{ "email", "newPassword" }` | `set_password`, sent by email to that address (always) |
| `DELETE /api/User/delete-user` | user (or admin) | `?propertyName=&propertyValue=` (see below) | `delete_account` |
| `PATCH /api/User/update-username` | user | `{ "userName" }` | none |
| `PATCH /api/User/update-claims` | project admin | `{ "userId", "claimsToAdd": {…}, "claimsToRemove": {…} }` | none |
| `GET /api/User/logins` / `DELETE /api/User/logins/{provider}/{providerKey}` | user | | none ([oauth.md](oauth.md)) |

## Change email or phone

`currentValue` must match the email/phone in the user's token. With the rule on, verify an `update_email` /
`update_number` code sent to the current address first. A code sent to linked Telegram isn't accepted here.

```bash
curl -X PATCH 'https://auth.techupstudio.com/api/User/change-email' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Authorization: Bearer ACCESS_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{ "currentValue": "ama@example.com", "newValue": "ama.mensah@example.com" }'
```

## Confirm email or phone

The account must already have that email/phone. With the rule on, verify a `confirm_email` / `confirm_number` code
sent to it, then call `confirm-email` / `confirm-phone` with no body. `emailVerified` / `phoneNumberVerified` in
`AuthResponse` tell you the current state.

## Change password

```bash
curl -X PATCH 'https://auth.techupstudio.com/api/User/change-password' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Authorization: Bearer ACCESS_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{ "currentPassword": "Old-pass1!", "newPassword": "N3w-pass!" }'
```

The new password must match the project's password rule. Changing the password revokes every refresh token the
user holds (all sessions). Store the tokens from the response; if a later refresh returns `401`, sign the user in
again.

## Password strength

`change-password`, `forgot-password` and `set-password` check the new password against the project's password rule,
like sign-up, and return `400 Password is not strong enough.` **before** any verified code is used up. The user can
pick a better password and try again without a new code. Check the rule in your UI too, so they rarely see it.

## Forgot password

1. `get-otp` with `"reason": "forgot_password"` to the user's email (or to their linked Telegram, see
   [totp-and-telegram.md](totp-and-telegram.md)).
2. `verify-otp`.
3. Reset:

```bash
curl -X PATCH 'https://auth.techupstudio.com/api/User/forgot-password' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{ "email": "ama@example.com", "newPassword": "N3w-pass!" }'
```

If the project's *Forgot password verification* is off, this endpoint instead needs an administrator's Bearer
token (an admin resetting someone else's password). Resetting signs out every session.

## Set a password (accounts without one)

For a signed-in user who has no password yet, e.g. one who signed up with Google or Apple, so they can also sign in
with `POST /api/Auth/email-signin`. If they already have one, use change-password.

The user picks the email they'll sign in with. It defaults to the account's email and may be a different address
they can read, e.g. a real address instead of an Apple *Hide My Email* relay; that address then becomes the
account's email (and the `email` in their tokens).

1. `get-otp` with `"channel": "Email"`, `"reason": "set_password"` and `requester` set to that email. It doesn't
   need to be on an account yet. A code sent to a linked Telegram chat isn't accepted: like `sign_up`, this proves
   the address itself.
2. `verify-otp` with the code and the same requester.
3. Set the password with the user's Bearer token:

```bash
curl -X POST 'https://auth.techupstudio.com/api/User/set-password' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Authorization: Bearer ACCESS_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{ "email": "ama@example.com", "newPassword": "N3w-pass!" }'
```

Returns an `AuthResponse` with fresh tokens (`emailVerified` is now `true`); replace the stored ones.

| Status | Why |
|---|---|
| `400` | Email missing or invalid ("Enter the email you'll sign in with."), password too weak, or no verified `set_password` code for that email ("The email verification has failed or expired"). |
| `409` | The user already has a password ("You already have a password. Change it instead."), or another account in the project uses that email. |

Offer "Add a password" in account settings only to users who signed up without one (keep track of how they signed
up). The code is checked before the "already has a password" `409`, so the user would get that only after entering
a code; when it happens, offer change-password instead.

## Delete account

- **Rule off:** call with the user's own Bearer token and no query parameters; it deletes that user. Passing
  `propertyName` / `propertyValue` as a normal user fails ("You're not an admin").
- **Rule on:** verify a `delete_account` code first, then call with `propertyName` / `propertyValue` naming the
  verified requester (e.g. `propertyName=Email&propertyValue=ama%40example.com`).
- **Administrators** (a project administrator's Bearer token) can delete any user in the project with
  `propertyName` (`Id`, `Email`, `PhoneNumber`) and `propertyValue`, and skip the code whether the rule is on or
  off. A limited API key needs the `auth:users:delete` permission for this (`403` "This API key lacks the
  permission …" otherwise). An administrator naming no one deletes their own account. Users are always deleted
  from the API key's project.

```bash
curl -X DELETE 'https://auth.techupstudio.com/api/User/delete-user' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Authorization: Bearer ACCESS_TOKEN'
```

Deleting signs out every session. Delete your app's own data for that user too.

## Username and custom claims

- `update-username`: the username must be unique within the project.
- `update-claims`: add or remove custom claims on another user's tokens. Like `update-roles`, it needs a project
  administrator's token, names the user in `userId`, refuses changes to the caller's own account (`403`) and returns
  the user without tokens; the claims appear at the user's next refresh. Reserved claims (user id, project, email,
  role) can't be overwritten.
