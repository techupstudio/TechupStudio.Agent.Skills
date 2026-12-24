# Payment settings, limits and fees

Public guide: `https://platform.techupstudio.com/docs/guides/payment-config`.

Each project has one set of payment settings, changed in the dashboard (project → *Payments* tab, needs write access
to payments). The Payments API reads them but has **no endpoint to change them**, so your code can't set them: ask
the user to. Three of them only Techup Studio can change (the user asks support@techupstudio.com):

| Set by Techup Studio | Default | Effect |
|---|---|---|
| Payments enabled | Off | While off, new payments, payouts, mandates and subscriptions return `403` "Payments are not enabled for this project yet…". Account and ID checks too. Turned on by Techup Studio: the user emails support@techupstudio.com. |
| Account verification | On | Off → `POST /api/Settlement/verify` returns `403` "Account verification is not enabled for this project…". |
| ID verification | Off | Off → `POST /api/Verification/id` returns `403` "ID verification is not enabled for this project…". To turn it on, the user emails support@techupstudio.com. See [identity-verification.md](identity-verification.md). |

The project's own settings:

| Setting | Default | Enforced by the API? |
|---|---|---|
| Allowed domains | Empty | Yes, on Send payments |
| Related projects | Empty | Yes, on split-funded Sends and status lookups |
| Max single send | GHS 1,000 | Yes, on Send payments |
| Minimum amount | GHS 1 | Not yet |
| Daily limit | GHS 10,000 | Not yet |
| Supported currencies / default currency | GHS / GHS | Not yet |
| Project fees | None | Yes, on Receive payments |

## Test mode

There isn't one. "Payments not enabled" isn't a test mode: it refuses new payments rather than faking them. Once a
project is enabled, every prompt, card charge and payout is real. Test with your own wallet or card and small amounts
(`1.00`; Hubtel won't refund less than GHS 1), refund or cancel afterwards, and keep test references recognisable
(`test-…`) so they're easy to find in the ledger.

## Allowed domains

Send payments (payouts) are only accepted from the domains and IP addresses in this list. With an empty list, every
Send returns `403 Forbidden`. Receive payments skip this check.

- Browser calls match on the host in the `Origin` header (e.g. `app.example.com.gh`).
- Server calls usually have no `Origin`: add the server's **public outbound IP**. Behind a proxy or NAT, that's the
  proxy's/NAT's public IP. Serverless platforms often have changing IPs; use a static egress IP for payouts.
- Entries must match exactly. `example.com.gh` doesn't cover `api.example.com.gh`.

## Limits

- *Max single send* caps one Send's `amount`. Above it: `400` "The total funding amount exceeds the maximum send
  money limit for this transaction." `0` = no cap.
- *Minimum amount* and *Daily limit* are saved but not checked yet. If you need them, check in your own code before
  calling initiate.
- The API always rejects `amount` ≤ 0. Subscriptions need at least `1.00` (`amount` and `initialAmount`).
- There's no limit on mandate charge amounts or counts. Keep your own.

## Currencies

Payments are in Ghana cedis (`GHS`). The currency settings are stored for your own use; the API doesn't validate
currency on initiate. A settlement account's currency comes from its bank.

## Related projects

A Send can be paid from several projects' balances with `fundingSources` (see
[receive-and-send.md](receive-and-send.md#split-funded-sends)). Every source other than your own project must list
**your** project ID under **its** *Related projects*. The amounts must add up to `amount` exactly, and each source
needs enough balance, or the whole Send fails with `400`.

Status lookups also search the projects in your own *Related projects* list when a reference isn't found in yours.

## Fees

Receive payments add fees **on top** of the `amount` you ask for. They stack in this order:

| Fee | Charged on | Set by |
|---|---|---|
| Project fee | The amount | You, as fee tiers in the dashboard. No tiers = no project fee. |
| Platform fee (`transactionFee`) | Amount + project fee | Techup Studio. Default 1%, in steps of GHS 0.50, capped at GHS 50. |
| Provider fee | Amount + both fees | Hubtel or Paystack |

- Direct debit charges (mandate charges and subscriptions) cost more than checkout: the provider fee is higher
  (Hubtel about 1.95% vs about 1%) and the platform fee is 1% capped at GHS 20. The customer pays about 3% on top in total.
- Send payments have no fees today.

### Fee tiers (project fees)

A tier applies from *From amount* up to, but not including, *Up to* (empty = no upper bound). The first matching
tier wins. Types: *Percentage*, *Fixed amount*, *Percentage + fixed*. An optional *Fee cap* limits the fee in that
tier. Amounts that match no tier pay no project fee.

### Preview fees

Call this before showing a price; don't compute fees yourself.

```bash
curl -X POST 'https://payments.techupstudio.com/api/Payment/fees' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY" \
  -H "projectId: $TECHUP_PROJECT_ID" \
  -H 'Content-Type: application/json' \
  -d '{ "amount": 100.00, "provider": "Hubtel", "channel": "MobileMoney", "type": "Receive" }'
```

Response `data` fields:

| Field | Meaning |
|---|---|
| `amount` | Your amount (what you receive). |
| `projectFee` | Your project fee. |
| `transactionFee` | The platform fee. |
| `providerFee` | The provider's fee. |
| `totalFees` | `projectFee + transactionFee + providerFee`. |
| `amountToSettle` | The total sent to the provider. |
| `isProviderFeeOnCustomer` | When `true`, the provider adds `providerFee` on top of `amountToSettle`. |
| `customerTotal` | **What the customer is debited in total.** Show this as the price. |
| `settlementSharePercent` | Share of the total that settles before the provider's cut. Informational. |

Use the same `provider`, `channel` and `type` you'll initiate with (`DirectDebit` for mandate and subscription
charges). You don't pass fees to initiate: send `amount` and the API prices it the same way.
