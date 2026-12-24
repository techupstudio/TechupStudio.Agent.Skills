# Banks and settlement accounts

Public guide: `https://platform.techupstudio.com/docs/guides/settlements`.

A settlement account is a bank account or mobile money wallet. Every payment names one with `settlementId`.
Order: **Bank → Settlement → Payment**.

## Which settlement ID to use

| You want to… | `settlementId` |
|---|---|
| Receive via Hubtel (checkout, MoMo prompt, Hubtel direct debit and subscriptions) | The **default Hubtel settlement ID** on the dashboard: your project → Payments → Settlements tab. Copy it into config. |
| Receive via Paystack (including card mandates and card subscriptions) | One of your own **bank** settlement accounts. |
| Pay out / withdraw your balance | One of your own settlement accounts (the destination). |

Settlements belong to one project. Using a settlement ID from another project returns `404 Settlement not found`.
If you only receive via Hubtel, you don't need to create any settlement.

## 1. Find the bank code

Banks and mobile money networks are set up by Techup Studio and shared by every project. This call needs only `apiKey`:

```bash
curl 'https://payments.techupstudio.com/api/Bank?PageSize=100' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY"
```

```json
{
  "data": [
    { "id": "…", "name": "Ghana Commercial Bank", "code": "GCB", "country": "GH", "currency": "GHS" },
    { "id": "…", "name": "MTN Mobile Money", "code": "MTN", "country": "GH", "currency": "GHS" }
  ]
}
```

Use `code`. Mobile money networks: `MTN` (MTN MoMo), `VOD` (Telecel Cash), `ATL` (AirtelTigo Money). Read bank codes
from the list rather than hard-coding them. `GET /api/Bank/{id}` reads one bank. You can't add or change banks.

## 2. Check the account name

Before saving an account, look up the name it's registered to and show it to the user:

```bash
curl -X POST 'https://payments.techupstudio.com/api/Settlement/verify' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY" \
  -H "projectId: $TECHUP_PROJECT_ID" \
  -H 'Content-Type: application/json' \
  -d '{ "accountNumber": "0241234567", "bankCode": "MTN" }'
```

```json
{
  "message": "Account verification successful",
  "data": { "accountNumber": "0241234567", "accountName": "AMA MENSAH", "bankCode": "MTN", "bankName": "MTN Mobile Money" }
}
```

- `bankCode` is a code from `GET /api/Bank`: a bank (`GCB`) or a network (`MTN`, `ATL`, `VOD`). For mobile money,
  `accountNumber` is the phone number.
- Needs the `payments:accounts:verify` permission ("Verify accounts") on a server-side key.
- Ask the user to confirm `accountName`, then use it as the settlement's `accountName`. A wrong number or bank makes payouts fail later.
- `404` "Account not found": no account with that number at that bank or network. Ask the user to check both.
- `400`: a malformed number, a code that isn't from the bank list, or a bank or wallet that can't be checked
  (G-Money and Zeepay wallets can't). Confirm the name with the account holder instead.
- `403` "Account verification is not enabled for this project…" or "Payments are not enabled for this project yet…":
  lookups are off for this project. Let the user type the name and confirm it with the account holder; ask them to
  contact support@techupstudio.com if they need lookups. Don't retry.
- `503`: the lookup is temporarily unavailable. Let the user retry later, or continue with a name they confirm.
  Other `5xx`: the same.

From the next Payments release, lookups are answered by Hubtel's official verification service (banks and MTN,
Telecel and AirtelTigo wallets), and the `403`s above apply. Account verification is on by default; Techup Studio
can turn it off per project. The request and response don't change. In .NET,
`ITechupVerificationService.VerifyAccountAsync(AccountVerificationRequest)` makes this call
(`ITechupSettlementService.VerifyAccountAsync` still works); refusals come back as the `Result` code.

### Migrating from `verify/momo`

`POST /api/Settlement/verify/momo` (`{ accountNumber, mobileNetwork }`) is **deprecated**. It still works, with the
same rules as `/verify`, but don't use it in new code. To move to `/api/Settlement/verify`:

| Old | New |
|---|---|
| `mobileNetwork`: `Mtn` / `AirtelTigo` / `Telecel` | `bankCode`: `MTN` / `ATL` / `VOD` |
| `legalName` | `accountName` |
| Unregistered wallet → `200` with `isMoMoAccount: false` | Unregistered wallet → `404` |

## 3. Create the settlement

Or add it in the dashboard (Payments → Settlements → Add account).

```bash
curl -X POST 'https://payments.techupstudio.com/api/Settlement' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY" \
  -H "projectId: $TECHUP_PROJECT_ID" \
  -H 'Content-Type: application/json' \
  -d '{
    "accountName": "ASANTE FARMS LTD",
    "accountNumber": "1441000123456",
    "accountType": "Checking",
    "bankCode": "GCB",
    "branchName": "Accra Main",
    "branchCode": "001"
  }'
```

| `accountType` | Use for |
|---|---|
| `Savings` | Bank savings account |
| `Checking` | Bank current account |
| `MTNMobileMoney` | MTN MoMo wallet (`bankCode: MTN`) |
| `TelecelCash` | Telecel Cash wallet (`bankCode: VOD`) |
| `ATMoney` | AirtelTigo Money wallet (`bankCode: ATL`) |

A wallet settlement uses the phone number as `accountNumber`:

```json
{ "accountName": "KWAME MENSAH", "accountNumber": "0551234567", "accountType": "MTNMobileMoney", "bankCode": "MTN" }
```

Branch fields are optional. The currency comes from the bank; you can't set it.

```json
{
  "message": "Settlement created successfully",
  "data": {
    "id": "SETTLEMENT_ID",
    "accountName": "ASANTE FARMS LTD",
    "accountNumber": "1441000123456",
    "accountType": "Checking",
    "bankName": "Ghana Commercial Bank",
    "bankCode": "GCB",
    "currency": "GHS"
  },
  "errors": []
}
```

Save `data.id`: that's the `settlementId` you pass in payments. The call answers `200`.

### When some providers fail

Creating a settlement registers the account with each payment provider.

- If some fail, the settlement is still created and `errors` lists them. Payments through a missing provider fail
  with `404 No account code found`. Retry the missing ones with `PATCH /api/Settlement/complete/{settlementId}` (no body).
- If no provider accepts the account, you get `400` and nothing is saved.
- The same `bankCode` + `accountNumber` twice in one project returns `409`.
- An unknown `bankCode` returns `404`.

## List, read and delete

- `GET /api/Settlement` (paged: `PageNumber`, `PageSize`, filters like `accountType=Checking`) lists your project's accounts.
- `GET /api/Settlement/{id}` reads one.
- `DELETE /api/Settlement/{id}` removes it from the providers first, then deletes it. If a provider refuses you get
  `400` and the settlement stays, so you can try again. Delete only when nothing in your app still sends that ID.

## Checklist

1. Receiving via Hubtel only? Copy the default Hubtel settlement ID from the dashboard. Done.
2. Receiving via Paystack or paying out? Find the bank code, verify the account name, create the settlement, store its `id`.
3. Pass the right ID as `settlementId` in [payments](receive-and-send.md), [mandates](mandates.md) and [subscriptions](subscriptions.md).
