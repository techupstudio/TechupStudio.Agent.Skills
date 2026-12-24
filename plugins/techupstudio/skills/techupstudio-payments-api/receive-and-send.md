# Receive and send money

Public guide: `https://platform.techupstudio.com/docs/guides/payments`.

Everything goes through one endpoint: `POST /api/Payment/initiate?userId=<end user id>` with `apiKey` and
`projectId` headers. `type` is `Receive` (default) or `Send`.

## Request body

| Field | Required | Notes |
|---|---|---|
| `reference` | Yes | Your ID for the payment, unique in your project. Use your order/payout ID. |
| `amount` | Yes | GHS, more than 0. For a Receive it's what **you** get; fees are added on top for the customer. |
| `settlementId` | Yes | See [settlements-and-banks.md](settlements-and-banks.md#which-settlement-id-to-use). |
| `provider` | Yes | `Hubtel`, `Paystack`, or `TSPay` (cash, and [transfers to another project](#transfers-to-another-project)). |
| `channel` | Yes | See the tables below. |
| `type` | No | `Receive` (default) or `Send`. |
| `callback` | Yes | `{ url, method, headers?, data?, cookies? }`. See [status-and-callbacks.md](status-and-callbacks.md#the-callback-object). |
| `payeeDetails` | Depends | Required for `MobileMoney` and for every Send. Recommended otherwise (`id`, `name`, `email`, `phoneNumber`). |
| `description` | No | Shown to the customer where the provider supports it. |
| `redirectUrl` | No | Where the browser goes after a hosted checkout. See [status-and-callbacks.md](status-and-callbacks.md#redirecturl). |
| `mandateReference` | DirectDebit only | See [mandates.md](mandates.md#3-charge-it). |
| `fundingSources` | No (Send only) | Split a payout across projects. See [Split-funded sends](#split-funded-sends). |

### payeeDetails

| Field | When required | Notes |
|---|---|---|
| `channel` | `MobileMoney` (Receive or Send); bank Send | MoMo network `Mtn`, `Telecel` (or `Vodafone`), `AirtelTigo` (or `Airtel`, `Tigo`); for a bank Send, the bank code. |
| `accountNumber` | `MobileMoney`; bank Send | Wallet number: `0241234567`, `241234567` and `233241234567` are all accepted and stored as `233XXXXXXXXX`. |
| `accountName` | bank Send | Name on the account. Get it from [`POST /api/Settlement/verify`](settlements-and-banks.md#2-check-the-account-name). |
| `email` | Paystack | Paystack identifies the customer by email. |
| `id`, `name`, `phoneNumber` | Recommended | Pre-fills checkout and receipts. Without `payeeDetails` on a non-MoMo Receive, `userId` identifies the customer. |
| `providerRecipientId` | Paystack bank Send | Paystack transfer recipient code; falls back to `id`. |

Other fields (`branchCode`, `branchName`, `swiftCode`, `iban`, `sortCode`, `routingNumber`, `country`, `currency`)
exist in the schema but aren't needed for Ghana payments.

### Response

```json
{
  "status": true,
  "code": 200,
  "message": "Payment initiated successfully",
  "data": {
    "actionUrl": "https://payments.techupstudio.com/api/Payment/checkout/YOUR_PROJECT_ID/order-1042",
    "payment": { "reference": "order-1042", "amount": 150.00, "provider": "Hubtel", "channel": "Provider", "status": "Pending", "attempt": 1 }
  },
  "errors": null
}
```

| Type | Channel | `actionUrl` | What to do |
|---|---|---|---|
| Receive | `MobileMoney`, `DirectDebit` | `/api/Payment/status/{reference}` | Show "approve on your phone" / "processing"; wait for the callback. |
| Receive | `Cash` | checkout link (not useful) | Nothing to open. Mark it paid yourself with `update`. |
| Receive | any other (`Provider`, `Card`, `Bank`, `USSD`) | `/api/Payment/checkout/{projectId}/{reference}` | Redirect the customer's browser there. |
| Send | any | `/api/Payment/status/{reference}` | Wait for the callback or poll status. |

The status URL needs your headers, so call it from your backend; don't send the customer there.

Never link to `payment.checkout` directly; `actionUrl` handles the hand-off and refreshes the status.

## Receive

### Hubtel hosted checkout (recommended default)

`channel: "Provider"` lets the customer pick mobile money, card or another method on Hubtel's page. `Card` and
`Bank` also open Hubtel's hosted checkout, limited to that method.

```bash
curl -X POST 'https://payments.techupstudio.com/api/Payment/initiate?userId=usr_7f3a21' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY" \
  -H "projectId: $TECHUP_PROJECT_ID" \
  -H 'Content-Type: application/json' \
  -d '{
    "reference": "order-1042",
    "amount": 150.00,
    "settlementId": "HUBTEL_SETTLEMENT_ID",
    "provider": "Hubtel",
    "channel": "Provider",
    "type": "Receive",
    "description": "Order #1042 - 2 bags of rice",
    "redirectUrl": "https://shop.example.com.gh/checkout/done",
    "payeeDetails": { "id": "usr_7f3a21", "name": "Ama Mensah", "email": "ama.mensah@example.com", "phoneNumber": "0241234567" },
    "callback": {
      "url": "https://shop.example.com.gh/api/payments/callback/order-1042",
      "method": "POST",
      "headers": { "Authorization": "Bearer YOUR_WEBHOOK_SECRET" }
    }
  }'
```

`settlementId` is the default Hubtel settlement ID from the dashboard. Hubtel receives are credited to your
project balance (`PayIn` in the [ledger](ledger-and-balance.md)).

### Hubtel direct mobile money prompt (no page)

`channel: "MobileMoney"` sends an approval prompt straight to the customer's phone. `payeeDetails.channel` and
`payeeDetails.accountNumber` are required.

```json
{
  "reference": "order-1043",
  "amount": 50.00,
  "settlementId": "HUBTEL_SETTLEMENT_ID",
  "provider": "Hubtel",
  "channel": "MobileMoney",
  "type": "Receive",
  "description": "Order #1043",
  "payeeDetails": { "id": "usr_7f3a21", "name": "Ama Mensah", "channel": "Mtn", "accountNumber": "0241234567" },
  "callback": { "url": "https://shop.example.com.gh/api/payments/callback/order-1043", "method": "POST", "headers": { "Authorization": "Bearer YOUR_WEBHOOK_SECRET" } }
}
```

- Show "Approve the prompt on your phone" and wait for the callback. Approvals usually arrive within a minute.
- A declined or ignored prompt can stay `Processing` for up to about 30 minutes before it turns `Failed`. Don't
  start a second charge for the same order meanwhile. After it fails, retry with the **same reference** (a new attempt).
- A bad number returns `400` ("Invalid account number. Use 233XXXXXXXXX, 0XXXXXXXXX, or 9-digit local format.").

### Paystack

Set `provider: "Paystack"` and a channel: `Card`, `MobileMoney`, `Bank`, `USSD` or `Provider`. Use one of **your own
bank settlement accounts** as `settlementId`. Include `payeeDetails.email`. Prefer `Card` or `Provider` (a checkout
page); `MobileMoney` has the same wallet rules as Hubtel and returns the status URL instead of a page.

```json
{
  "reference": "inv-2026-0311",
  "amount": 420.00,
  "settlementId": "YOUR_BANK_SETTLEMENT_ID",
  "provider": "Paystack",
  "channel": "Card",
  "type": "Receive",
  "redirectUrl": "https://app.example.com.gh/billing/done",
  "payeeDetails": { "id": "usr_19c0", "name": "Kwame Asante", "email": "kwame.asante@example.com", "phoneNumber": "0201234567" },
  "callback": { "url": "https://app.example.com.gh/api/payments/callback/inv-2026-0311", "method": "POST", "headers": { "Authorization": "Bearer YOUR_WEBHOOK_SECRET" } }
}
```

Paystack pays your settlement account directly, so these payments **don't add to your project balance**; they're
recorded as `DirectSettlement` in the ledger.

### Cash (record it yourself)

For money you collect in person, create a `TSPay` + `Cash` payment, then mark it when the cash is in hand:

```bash
curl -X POST 'https://payments.techupstudio.com/api/Payment/initiate?userId=staff_042' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY" -H "projectId: $TECHUP_PROJECT_ID" -H 'Content-Type: application/json' \
  -d '{ "reference": "order-1044", "amount": 80.00, "settlementId": "HUBTEL_SETTLEMENT_ID", "provider": "TSPay", "channel": "Cash",
        "callback": { "url": "https://shop.example.com.gh/api/payments/callback/order-1044", "method": "POST" } }'

curl -X PATCH 'https://payments.techupstudio.com/api/Payment/update/order-1044' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY" -H "projectId: $TECHUP_PROJECT_ID" -H 'Content-Type: application/json' \
  -d '{ "status": "Successful" }'
```

- `settlementId` must still be a settlement you can use (the default Hubtel one is fine); cash needs no provider account on it.
- Cash starts `Pending`; move it to `Processing`, then `Successful`, `Failed` or `Cancelled`. Finished payments can't change.
- Your callback fires as usual. Cash never touches the balance or ledger: the money is already with you.
- `update` works **only for cash**. Other payments return `400`; refresh them with the status endpoint.
- A common pattern: a MoMo prompt was declined, so retry the same reference as `TSPay` + `Cash` (a new attempt).

## Send (payouts)

A Send pays money out of your **project balance**. Today it's meant for paying out to your **own** settlement
accounts (withdrawals). Before the first payout:

1. Add the calling server's public outbound IP (server calls have no `Origin`) or the browser origin host to
   *Allowed domains* in the dashboard. Otherwise every Send returns `403`. See [config-limits-fees.md](config-limits-fees.md#allowed-domains).
2. Check *Max single send* (default GHS 1,000; `0` = no cap).
3. Make sure the balance covers it: `GET /api/Ledger/Balance`. Sends still in flight are reserved against it.

| Destination | `provider` | `channel` | `payeeDetails` |
|---|---|---|---|
| Mobile money wallet | `Hubtel` | `MobileMoney` | `channel` (`Mtn`, `Telecel`, `AirtelTigo`), `accountNumber` |
| Bank account | `Paystack` | `Bank` | `channel` (bank code), `accountNumber`, `accountName`, `providerRecipientId` |

```bash
curl -X POST 'https://payments.techupstudio.com/api/Payment/initiate?userId=usr_admin_01' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY" -H "projectId: $TECHUP_PROJECT_ID" -H 'Content-Type: application/json' \
  -d '{
    "reference": "payout-2026-11-0001",
    "amount": 200.00,
    "settlementId": "YOUR_MOMO_SETTLEMENT_ID",
    "provider": "Hubtel",
    "channel": "MobileMoney",
    "type": "Send",
    "description": "Withdrawal to MTN wallet",
    "payeeDetails": { "id": "YOUR_MOMO_SETTLEMENT_ID", "name": "Kwame Mensah", "channel": "Mtn", "accountNumber": "0551234567" },
    "callback": { "url": "https://app.example.com.gh/api/payouts/callback/payout-2026-11-0001", "method": "POST", "headers": { "Authorization": "Bearer YOUR_WEBHOOK_SECRET" } }
  }'
```

- For mobile money, the money goes to the settlement account in `settlementId`. Set `payeeDetails` to that
  account's network and number; don't use a Send to pay arbitrary third-party wallets.
- Bank payouts through Paystack need a Paystack transfer recipient code in `providerRecipientId`, and the API has no
  endpoint to create one. Treat bank payouts as unverified: test with a small amount first.
- Sends have no fees today. `400 Insufficient funds` means the available balance (minus sends in flight) is too low.
- **Payouts never retry.** A repeated reference always returns `409`, whatever the status. A "failed" payout can
  still be in flight, so check status before sending again, and then use a **new** reference.
- `400` "The settlement's Hubtel account is not set up for payouts. Update the settlement and try again." means
  the settlement's Hubtel account is incomplete. Nothing was saved. Add the settlement again, or contact
  support@techupstudio.com.

### What `Pending` means for a payout

A valid Send returns `200` with the payout `Pending`; the result comes on the callback. Some payouts need a manual
approval first, and some take longer to complete, so a payout can stay `Pending` for a while, with its amount held
from your balance. It ends `Successful`, or `Failed` (balance released); your callback is called either way.

**Don't send a replacement while a payout is `Pending` or `Processing`**: both could be paid. Wait for `Failed`, then
send a new one with a new reference.

### Split-funded sends

`fundingSources` pays one Send from several projects' balances. Amounts must add up to `amount` exactly, each
source needs enough balance, and every source other than your own project must list your project ID under its
*Related projects* setting. Otherwise the whole Send fails with `400`.

```json
{
  "reference": "payout-2026-11-0002",
  "amount": 300.00,
  "type": "Send",
  "fundingSources": [
    { "projectId": "YOUR_PROJECT_ID", "amount": 200.00 },
    { "projectId": "OTHER_PROJECT_ID", "amount": 100.00 }
  ]
}
```

(Excerpt: the other Send fields are as above.)

### Transfers to another project

Moves money from your project's balance to another project's balance, e.g. between two projects you run. There's no
settlement, so `settlementId` is the **receiving project's id**. No fees.

```json
{
  "reference": "move-2026-12-0001",
  "amount": 50.00,
  "settlementId": "RECEIVING_PROJECT_ID",
  "provider": "TSPay",
  "channel": "Wallet",
  "type": "Send",
  "description": "Top up the shop project",
  "callback": { "url": "https://app.example.com.gh/api/payouts/callback/move-2026-12-0001", "method": "POST", "headers": { "Authorization": "Bearer YOUR_WEBHOOK_SECRET" } }
}
```

- It completes in the request: the response is already `Successful`, and your callback is called once.
- **It's final.** It can't be cancelled or refunded, by you or by support. Money sent to the wrong project only comes
  back if that project sends it back, so have your user confirm the receiving project ID.
- `payeeDetails` is optional; if you send `payeeDetails.id`, it must equal `settlementId`.
- The receiving project sees a `Successful` Receive with reference `transfer-<your payment id>`, provider `TSPay`,
  channel `Wallet` and `counterpartyProjectId` = your project. It gets no callback.
- Like any Send: *Allowed domains* applies (`403`), as do *Max single send* and your balance (`400`).
- `400` also for: sending to your own project, a receiving project that can't receive payments yet, projects with
  different currencies, `fundingSources`, or more than 2 decimal places. Unknown receiving project: `404`.
- In the ledger: `TransferOut` for you, `TransferIn` for them ([ledger-and-balance.md](ledger-and-balance.md)).

## Duplicates and attempts

| Existing payment(s) with this reference | Result |
|---|---|
| Open or settled (`Pending`, `Processing`, `Successful`, `Refunding`, `Refunded`, `Unknown`), same amount/provider/channel | `409`, existing payment in `data`. Same payment: reuse its `actionUrl`. |
| Open Receive with a **different** amount, provider or channel | `409` with a mismatch message. **Not** success: cancel the live one first. |
| Every attempt is a Receive that `Failed` or was `Cancelled` | `200`, a new attempt (`attempt` + 1). It may use a different amount/provider/channel. |
| Any Send | `409`. Use a new reference. |

Every lookup by reference (`GET /api/Payment/{reference}`, `status`, `cancel`, `update`) acts on the **latest
attempt**. Callbacks carry `Attempt`, so ignore a late callback whose `Attempt` is lower than the one you track.

## Cancel and refund

`PATCH /api/Payment/cancel/{reference}` with a `reason` and a `callback` (notified when it ends `Cancelled` or `Refunded`):

```bash
curl -X PATCH 'https://payments.techupstudio.com/api/Payment/cancel/order-1042' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY" -H "projectId: $TECHUP_PROJECT_ID" -H 'Content-Type: application/json' \
  -d '{ "reason": "Customer returned the item",
        "callback": { "url": "https://shop.example.com.gh/api/payments/callback/order-1042", "method": "POST", "headers": { "Authorization": "Bearer YOUR_WEBHOOK_SECRET" } } }'
```

| Current state | What happens |
|---|---|
| `Pending` (any channel) | `Cancelled` right away. |
| `Successful` cash | `Cancelled` right away. |
| `Successful` Hubtel (checkout, MoMo prompt, direct debit) or Paystack checkout | Refund requested: `Refunding`, then `Refunded` when the provider confirms (usually minutes). The customer gets back what they paid, fees included. |
| `Successful` Paystack `DirectDebit` (recurring card charge) | `400`: not refundable through the API. Return the money with a Send. |
| `Refunding` | `102` "Payment refund is being processed." Don't resubmit. |
| Any other final state | `400`. |

The balance is only debited when the refund reaches `Refunded`. Refunds are for the full payment; there's no
partial-refund field.

Refused straight away (`400`, the payment stays `Successful`):

- a Hubtel payment more than **45 days** old: "This payment is too old to refund automatically. Contact
  support@techupstudio.com." Email support with the payment reference and we arrange the refund with Hubtel. Don't
  contact Hubtel yourself.
- a payment under GHS 1.00: "Payments under GHS 1.00 can't be refunded."

Anything else returns `Refunding`, which can last a while. It ends `Refunded`. If the refund can't be completed, the
payment goes back to `Successful` and the callback is called with that; return the money with a Send if you must.
Don't call `cancel` again while it's `Refunding` (`102`).
