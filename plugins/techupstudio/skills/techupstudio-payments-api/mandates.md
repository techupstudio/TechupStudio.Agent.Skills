# Direct debit mandates

Public guide: `https://platform.techupstudio.com/docs/guides/recurring-payments#mandates`.

A mandate is a customer's standing permission for your project to debit their mobile money wallet (Hubtel) or a
saved card (Paystack). The customer approves once; after that **you** decide when and how much to charge. For a fixed
amount on a schedule, use a [subscription](subscriptions.md) instead: the platform charges, retries and pauses for you.

There is no test mode: approving sends a real SMS/USSD prompt and every charge moves real money.

## Providers

| Provider | Customer authorizes | Identified by | Approval |
|---|---|---|---|
| `Hubtel` (channel `MobileMoney`) | A MoMo wallet | `payeeDetails.channel` (`Mtn` or `Telecel`; `Vodafone` also works) + `payeeDetails.accountNumber` | SMS code (`Otp`) or phone prompt (`Ussd`). Hubtel picks. |
| `Paystack` (channel `Card`) | A saved card | `payeeDetails.email` | Paying a real checkout once (`Checkout`). |

AirtelTigo wallets can't be used for direct debit. Wallets are stored as `233XXXXXXXXX`, emails lowercased.

## 1. Create the mandate

```bash
curl -X POST 'https://payments.techupstudio.com/api/Payment/mandate/initiate?userId=usr_7f3a21' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY" \
  -H "projectId: $TECHUP_PROJECT_ID" \
  -H 'Content-Type: application/json' \
  -d '{
    "reference": "wallet-usr_7f3a21",
    "provider": "Hubtel",
    "channel": "MobileMoney",
    "payeeDetails": { "name": "Ama Mensah", "channel": "Mtn", "accountNumber": "0241234567" },
    "callback": {
      "url": "https://app.example.com.gh/api/webhooks/mandates/wallet-usr_7f3a21",
      "method": "POST",
      "headers": { "Authorization": "Bearer YOUR_WEBHOOK_SECRET" }
    }
  }'
```

| Field | Required | Notes |
|---|---|---|
| `reference` | Yes | Unique in your project. You pass it as `mandateReference` when charging. |
| `provider` | No | `Hubtel` (default) or `Paystack`. |
| `channel` | No | `MobileMoney` (default) for Hubtel, `Card` for Paystack. |
| `payeeDetails` | Yes | Hubtel: `channel`, `accountNumber` (`name` optional). Paystack: `email`. |
| `callback` | Hubtel: recommended. Paystack: yes | Notified when the mandate becomes Approved, Failed, Expired or Cancelled. |
| `amount`, `settlementId` | Paystack only: yes | What the customer pays at checkout to save the card, and where it settles. |

```json
{
  "status": true,
  "code": 200,
  "message": "Mandate initiated successfully",
  "data": {
    "actionUrl": "https://payments.techupstudio.com/api/Payment/mandate/wallet-usr_7f3a21/verify-otp",
    "mandate": {
      "id": "…",
      "reference": "wallet-usr_7f3a21",
      "provider": "Hubtel",
      "channel": "MobileMoney",
      "status": "Pending",
      "payeeChannel": "mtn",
      "accountNumber": "233241234567",
      "accountName": "Ama Mensah",
      "verificationType": "Otp",
      "otpPrefix": "ABCD",
      "statusMessage": null,
      "approvedDate": null
    }
  },
  "errors": null
}
```

- `actionUrl` ends in `/verify-otp` for an OTP approval, is the checkout link for a Paystack card, and is otherwise the mandate's own URL.
- Reusing a `reference` returns `409` with the existing mandate in `data`.
- A wallet (or card email) can have only one `Pending` or `Approved` mandate per project. A second returns `409` with the existing one: use it.
- A returning customer whose earlier mandate was cancelled or expired just approves again; you get a normal `Pending` mandate.
- If the provider rejects the request, the mandate is saved as `Failed` and you get `400` or `502` with it in
  `data`. The reference is now taken: call `reactivate` on it rather than creating a new one (Hubtel).
- An invalid wallet usually fails within seconds: your callback gets `Failed`.

## 2. Approve it

Branch on `mandate.verificationType`. Never guess from the network.

| `verificationType` | Customer | Your app |
|---|---|---|
| `Otp` | Gets an SMS with a code like `ABCD-1234`. | Ask for the code and send it to `verify-otp`. Digits alone are fine; `otpPrefix` is added for you. |
| `Ussd` | Approves a prompt on their phone. | Nothing to submit. Show "Approve the prompt on your phone" and wait. |
| `Checkout` | Pays a Paystack checkout (Paystack only). | Redirect to `actionUrl`. Wait for the callback. |

```bash
curl -X POST 'https://payments.techupstudio.com/api/Payment/mandate/wallet-usr_7f3a21/verify-otp' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY" -H "projectId: $TECHUP_PROJECT_ID" -H 'Content-Type: application/json' \
  -d '{ "otpCode": "1234" }'
```

- `200` means the code was **accepted**, not approved. The mandate usually stays `Pending` for a second or so;
  `Approved` arrives on your callback (or the next GET).
- `400` if the mandate isn't `Pending`, uses USSD, or the code is rejected ("The code was not accepted…"). A typo,
  an expired code and a locked-out code all look the same.
- Codes last roughly 3 to 5 minutes. One wrong try doesn't burn a code; several (at most five) lock it.
- Show a **"Send a new code"** button from the start, and push it after two failed tries. It calls
  `POST /api/Payment/mandate/{reference}/reactivate`. The customer gets a new SMS (or USSD prompt) with a **new
  prefix**; earlier codes stop working. Read the new `otpPrefix` from the response. Within 30 seconds of the last
  prompt you get `429` with the seconds to wait.
- MTN customers can also find a pending approval under `*170#` → My Wallet → My Approvals.

## Statuses

| # | Status | Meaning | Can move to |
|---|---|---|---|
| 0 | `Pending` | Waiting for the customer. | Approved, Failed, Expired, Cancelled |
| 1 | `Approved` | Chargeable. | Cancelled, Expired, Failed (it ended) |
| 2 | `Failed` | Approval failed: invalid wallet, declined, or rejected by the provider. | Pending via `reactivate` (Hubtel) |
| 3 | `Expired` | The approval lapsed, or the saved card is gone. | Pending (or Approved) via `reactivate` (Hubtel) |
| 4 | `Cancelled` | Cancelled by you or revoked by the customer. | Pending (or Approved) via `reactivate` (Hubtel) |

An ended mandate never comes back on its own; only `reactivate` revives it.

## Read and list

- `GET /api/Payment/mandate/{reference}` refreshes `Pending` and `Approved` mandates from the provider first, so it
  catches a missed callback or a revoked approval. Prefer the callback; if you poll a pending mandate, wait at least
  10 seconds between calls.
- `GET /api/Payment/mandate` lists your mandates (`PageNumber`, `PageSize`, `SortBy`, `SortDir`, filters such as
  `status` or `accountNumber` in the stored `233…` form). Mandates created by subscriptions aren't listed, and the
  mandate routes answer `404` for them (`sub-…` references).

```bash
curl 'https://payments.techupstudio.com/api/Payment/mandate?accountNumber=233241234567&status=Approved&PageSize=20' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY" -H "projectId: $TECHUP_PROJECT_ID"
```

## 3. Charge it

A charge is a normal Receive on `POST /api/Payment/initiate` with `channel: "DirectDebit"` and `mandateReference`.
Leave out `payeeDetails`: it comes from the mandate. The customer isn't asked anything.

```bash
curl -X POST 'https://payments.techupstudio.com/api/Payment/initiate?userId=usr_7f3a21' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY" -H "projectId: $TECHUP_PROJECT_ID" -H 'Content-Type: application/json' \
  -d '{
    "reference": "topup-usr_7f3a21-0007",
    "amount": 20.00,
    "settlementId": "HUBTEL_SETTLEMENT_ID",
    "provider": "Hubtel",
    "channel": "DirectDebit",
    "type": "Receive",
    "mandateReference": "wallet-usr_7f3a21",
    "description": "Wallet top-up",
    "callback": { "url": "https://app.example.com.gh/api/webhooks/payments/topup-usr_7f3a21-0007", "method": "POST", "headers": { "Authorization": "Bearer YOUR_WEBHOOK_SECRET" } }
  }'
```

- The mandate must be `Approved`, in your project, and match `provider`: otherwise `400` (`404` if there's no such mandate).
- `type` must be `Receive`. `settlementId`: the default Hubtel settlement ID for Hubtel; your bank settlement for Paystack.
- The payment goes straight to `Processing`; `Successful` or `Failed` arrives on the **payment** callback, usually
  within seconds. `actionUrl` is the status URL. Credit the user on the `Successful` callback (confirmed with status), not on the initiate response.
- If the provider rejects the charge you get `400` or `502` and that attempt is `Failed`. Retry later with the
  **same reference**, like any failed Receive. A reference that's still open or settled returns `409`.
- There's no amount cap or charge count on the mandate. Enforce your own limits and how often you retry.
- Direct debit charges cost the customer more than checkout: preview with `POST /api/Payment/fees` and
  `channel: "DirectDebit"`. See [config-limits-fees.md](config-limits-fees.md#fees).

## When a mandate ends

You find out in one of three ways:

1. Your mandate callback fires with `Expired` or `Cancelled`.
2. `GET` on the mandate returns the new status.
3. A charge returns `400` "Mandate wallet-usr_7f3a21 is Expired. Reactivate it before charging again." The mandate is
   updated at the same time and your callback fires.

Stop charging, call `reactivate`, and handle the response exactly like initiate. The reference stays the same, so
`mandateReference` keeps working once it's `Approved` again. Then retry the failed charge with its same reference.

## Cancel and reactivate

| Endpoint | Allowed from | Effect |
|---|---|---|
| `POST /api/Payment/mandate/{reference}/cancel` | Pending, Approved | `Cancelled` right away; your callback fires; later charges are rejected. `400` if already ended. `409` (with the subscription references) while a subscription uses it: cancel the subscription instead. |
| `POST /api/Payment/mandate/{reference}/reactivate` | Pending, Failed, Expired, Cancelled | Ended Hubtel mandate: asks the customer to approve again (`Pending`, or straight to `Approved` if their approval is still valid). `Pending`: sends a new code (`429` within 30 s). `400` if Approved; `409` if another live mandate exists for the wallet. |

Both take an optional body `{ "callback": { … } }` that replaces the mandate's callback.

A charge already sent to the provider when you cancel can still succeed. Handle its payment callback normally
(refund it if you didn't want it).

## Paystack card mandates

The customer saves a card by **paying once** on a Paystack checkout. That payment is real and is not refunded, so
pick a meaningful amount (first month, a deposit).

```json
{
  "reference": "card-usr_19c0",
  "provider": "Paystack",
  "channel": "Card",
  "payeeDetails": { "email": "kwame.asante@example.com", "name": "Kwame Asante" },
  "amount": 50.00,
  "settlementId": "YOUR_BANK_SETTLEMENT_ID",
  "callback": { "url": "https://app.example.com.gh/api/webhooks/mandates/card-usr_19c0", "method": "POST", "headers": { "Authorization": "Bearer YOUR_WEBHOOK_SECRET" } }
}
```

- `amount` (more than 0, at most 2 decimals), `settlementId`, `callback` and `payeeDetails.email` are required.
- Response: `Pending`, `verificationType: Checkout`, `actionUrl` = the checkout link. Send the customer there. The
  link doesn't expire; an unpaid checkout stays `Pending`.
- The checkout payment uses **the mandate's reference** (`card-usr_19c0`). Don't use that string for one of your own payments (`409`).
- Your one callback URL receives two things: the mandate (`Approved`) and the checkout payment (`Successful`), in
  no guaranteed order. Tell them apart by shape: a mandate has `VerificationType`; a payment has `Attempt`.
- Cards only. If Paystack marks the card as not reusable, the mandate becomes `Failed` even though the payment succeeded.
- Charge it like a Hubtel mandate with `"provider": "Paystack"` and your bank settlement ID. A decline returns `400` and the attempt is `Failed`.
- An ended card mandate can't be reactivated (`400`): initiate a new one with a new reference. `reactivate` on a `Pending` card mandate returns the same link.
- A removed card shows up on the next `GET` or declined charge as `Expired`. A card that's still saved but declined (no funds, blocked) is a payment failure; the mandate stays `Approved`.
- Card checkouts ignore `redirectUrl` (the customer lands on the receipt page). Card brand and last 4 digits aren't exposed.
- Recurring card charges (`DirectDebit`) can't be refunded through the API (`400`); return money with a Send. The checkout payment can be refunded.

## Mandate callbacks

Sent to the mandate's callback whenever it leaves `Pending` (Approved, Failed, Expired, Cancelled) and whenever an
Approved mandate ends, including when you cancel it. Nothing is sent when it goes back to `Pending`.

```json
{
  "Data": {
    "Data": null,
    "Payload": {
      "Id": "…",
      "Reference": "wallet-usr_7f3a21",
      "Provider": 1,
      "Channel": 3,
      "Status": 1,
      "PayeeChannel": "mtn",
      "AccountNumber": "233241234567",
      "AccountName": "Ama Mensah",
      "VerificationType": 2,
      "OtpPrefix": null,
      "StatusMessage": "Provider reported APPROVED",
      "ApprovedDate": "2026-11-01T10:15:04Z"
    }
  },
  "Callback": { "Key": "…", "Phase": "PHASE_1" }
}
```

| Field | Numbers |
|---|---|
| `Status` | 0 Pending, 1 Approved, 2 Failed, 3 Expired, 4 Cancelled |
| `VerificationType` | 0 None, 1 Ussd, 2 Otp, 3 Checkout |
| `Provider` | 1 Hubtel, 2 Paystack |
| `Channel` | 2 Card, 3 MobileMoney |

Check your secret header, confirm with `GET /api/Payment/mandate/{reference}`, and de-duplicate on `Reference` +
`Status` (the same status can legitimately repeat after a cancel and reactivate, so also compare with what you stored).

## Example: pay-as-you-go top-ups

1. At sign-up, create a mandate (`reference: wallet-usr_7f3a21`) for the customer's Telecel wallet. Handle `verificationType`.
2. On the mandate callback with `Status: 1`, confirm with GET and turn on auto top-up.
3. When their balance is low, charge `20.00` with `channel: DirectDebit`, a new reference per top-up
   (`topup-usr_7f3a21-0007`). Credit them on the payment's `Successful` callback.
4. If a top-up fails for lack of funds, retry later with the same reference. Limit how often.
5. On `400` "Mandate … is Expired" or an `Expired`/`Cancelled` callback, turn off auto top-up, call `reactivate`, and ask them to approve.
6. When they turn auto top-up off, call `cancel`.
