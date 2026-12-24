# Status, callbacks and redirects

Public guide: `https://platform.techupstudio.com/docs/guides/payments#callbacks-and-status`.

## Payment statuses

| # | Status | Meaning | Final? |
|---|---|---|---|
| 0 | `Pending` | Created; the customer hasn't started. A payout still being processed or approved ([details](receive-and-send.md#what-pending-means-for-a-payout)). | No |
| 1 | `Processing` | Customer is at checkout, a MoMo prompt is waiting, or a direct debit / payout is with the provider. | No |
| 2 | `Successful` | Money moved. Fulfil the order (after confirming, below). | Yes (can still be refunded) |
| 3 | `Failed` | Declined, ignored or timed out. A Receive can be retried with the same reference. | Yes |
| 4 | `Cancelled` | Cancelled before completion (or a cash payment voided). | Yes |
| 5 | `Refunded` | Refund confirmed; the balance was debited. | Yes |
| 6 | `Refunding` | Refund requested, not finished yet. | No |
| 7 | `Unknown` | The provider couldn't say. Keep checking; after 24 hours it becomes `Failed`. | No |

The numbers are what callbacks send; API responses use the names. Note `Refunded` (5) comes before `Refunding` (6).

```
Pending ─► Processing ─► Successful ◄─► Refunding ─► Refunded
   │            ├──────► Failed        (back to Successful when a refund can't be completed)
   └► Cancelled └──────► Unknown ─(24 h)─► Failed
```

A payout can also go from `Pending` straight to `Successful` or `Failed`.

## The callback object

Required on every initiate, and on `cancel` (for the refund result). Mandates and subscriptions take one too.

| Field | Notes |
|---|---|
| `url` | Your public HTTPS endpoint. Put the reference in the path: `https://shop.example.com.gh/api/payments/callback/order-1042`. |
| `method` | `POST` (recommended), `PUT`, `PATCH` or `GET`. With `GET` the body is sent as query parameters instead. |
| `headers` | Sent with every callback. Put a secret here (`Authorization: Bearer …`) and check it. At most 20. |
| `data` | Optional string of your own context, up to 16 KB. Comes back in the body under `Data.Data`. |
| `cookies` | Ignored: never stored or sent. Use `headers`. |

### Which callback URLs are accepted

The request is refused with `400` unless the callback URL:

- is `https`, with no user name or password in it;
- has a host (and port) that is one of the project's **callback URLs** (dashboard → *Authentication* →
  *Callback URLs*), e.g. `https://shop.example.com.gh`. Otherwise: "callback.url host '…' is not one of the
  project's callback URLs. Add it to the project's callback URLs first.";
- resolves to a public address (no `localhost`, private or internal addresses).

So `http://localhost` can't receive callbacks. While developing, use an https tunnel and add its host to the
callback URLs. Headers can't set `Host`, `Cookie`, `Content-Length`, `Forwarded`, `X-Forwarded-*`, `X-Real-IP` or
`Proxy-*`.

You're called when the payment reaches a final state (`Successful`, `Failed`, `Cancelled`, `Refunded`), and cash
payments also on each status you set. Subscription charges don't call payment callbacks; see
[subscriptions.md](subscriptions.md#events).

## The callback body

PascalCase, enums as numbers. The payment is in `Data.Payload`:

```json
{
  "Data": {
    "Data": null,
    "Payload": {
      "Id": "8b0e3c52-…",
      "Reference": "order-1042",
      "Amount": 150.00,
      "Provider": 1,
      "Channel": 9,
      "Status": 2,
      "Attempt": 1,
      "TransactionId": "72a933fbab044d029a313bbe555480d4",
      "Description": "Order #1042 - 2 bags of rice",
      "MandateId": null,
      "SubscriptionId": null
    }
  },
  "Callback": { "Key": "…", "Phase": "PHASE_1" }
}
```

| Enum | Numbers |
|---|---|
| `Provider` | 0 TSPay, 1 Hubtel, 2 Paystack, 3 Flutterwave |
| `Channel` | 0 Cash, 1 Bank, 2 Card, 3 MobileMoney, 4 Wallet, 5 USSD, 6 QR, 7 Voucher, 8 Cheque, 9 Provider, 10 DirectDebit |
| `Status` | see the table above |

`Callback` is delivery metadata (job key, phase, timestamps). Ignore it; don't parse `Key`.

## Handler pattern

1. Check the secret header you set. Reject without it (`401`).
2. Answer `2xx` quickly; do the work after (or in a queue).
3. Call `GET /api/Payment/status/{reference}` and update your order from **that** response.
4. Be idempotent: the same callback can arrive more than once and late. Key on `Reference` + `Attempt` + `Status`,
   and ignore a callback whose `Attempt` is lower than the latest you know.
5. A callback that couldn't be sent on time is sent again later with the payment **as it is then**. So its `Status`
   can be newer than the change that caused it. That's another reason to act on the status response, not the body.

```ts
// app/api/payments/callback/[reference]/route.ts (Next.js, server only)
import { paymentsCall } from '@/lib/techup-payments';

type Payment = { reference: string; status: string; attempt: number; amount: number };

export async function POST(req: Request, { params }: { params: Promise<{ reference: string }> }) {
  if (req.headers.get('authorization') !== `Bearer ${process.env.PAYMENTS_WEBHOOK_SECRET}`) {
    return new Response('unauthorized', { status: 401 });
  }
  const { reference } = await params;
  // Ignore the body's status: ask the API. This is quick, so it can run before answering.
  const { payment } = await paymentsCall<{ payment: Payment }>(
    'GET', `/api/Payment/status/${encodeURIComponent(reference)}`);
  await applyPaymentToOrder(payment); // your code; must be a no-op if this status/attempt was already applied
  return new Response('ok');
}
```

Fulfil only when `payment.status === 'Successful'` and `payment.amount` matches the order. If your fulfilment is
slow (emails, stock updates), enqueue it and answer first.

## Checking status

```bash
curl 'https://payments.techupstudio.com/api/Payment/status/order-1042' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY" \
  -H "projectId: $TECHUP_PROJECT_ID"
```

- Returns `{ actionUrl, payment }`. `404` if there's no such reference. `503` "Status unavailable, try again
  shortly." when the status can't be checked right now: nothing changed, ask again later.
- For open payments it asks the provider for news and records the result (including the ledger), so it also
  recovers a missed callback. Finished payments return straight away.
- Poll every 5–10 seconds at most, and stop at a final status. Prefer the callback.
- Right after a callback the status can lag a moment. If it still shows the old status, check again a few seconds later.
- If the reference isn't in your project, projects in your *Related projects* list are searched too.

`GET /api/Payment/{reference}` reads the stored payment without asking the provider. Use `status` when you need
the current result.

## Listing payments

`GET /api/Payment` with `PageNumber` (from 1), `PageSize`, `SortBy` (e.g. `CreatedDate`), `SortDir` (`asc`/`desc`)
and filters on payment fields, either as `status=Successful` or `filters[status]=Successful`:

```bash
curl 'https://payments.techupstudio.com/api/Payment?status=Successful&PageSize=50&SortBy=CreatedDate&SortDir=desc' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY" -H "projectId: $TECHUP_PROJECT_ID"
```

Only your project's payments are returned.

## redirectUrl

After a hosted checkout the customer's browser goes to your `redirectUrl` with `reference`, `status`, `provider`,
`channel`, `amount`, `projectFee`, `providerFee`, `transactionFee` and `total` added to the query string. Without
`redirectUrl` they see a built-in receipt page.

**Don't fulfil from the redirect.** Its `status` isn't the confirmed result (it can say `Successful` for an
abandoned payment), and anyone can open the URL by hand. Show "Checking your payment…", then confirm with the status
endpoint from your backend or wait for the callback. Card-mandate and card-subscription checkouts ignore
`redirectUrl` and always show the receipt page.
