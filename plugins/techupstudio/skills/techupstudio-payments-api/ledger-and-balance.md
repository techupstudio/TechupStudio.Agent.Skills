# Ledger and balance

Public guide: `https://platform.techupstudio.com/docs/guides/payments#reading-the-ledger`.

Your project has one GHS balance. Money that Techup Studio collects for you (Hubtel receives) is credited to it, and
payouts (Sends) and refunds are debited from it. Every movement is a ledger entry.

## Current balance

```bash
curl 'https://payments.techupstudio.com/api/Ledger/Balance' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY" \
  -H "projectId: $TECHUP_PROJECT_ID"
```

```json
{
  "data": {
    "projectId": "YOUR_PROJECT_ID",
    "balance": 1840.50,
    "totalProviderFees": 38.20,
    "totalTransactionFees": 21.75,
    "revenue": 21.75,
    "updatedAt": "2026-11-19T16:02:11Z"
  }
}
```

| Field | Meaning |
|---|---|
| `balance` | Spendable balance. Direct settlements (Paystack, paid straight to your account) aren't included. |
| `totalProviderFees` | Provider fees across all entries; refunds subtract the fees they return. |
| `totalTransactionFees` | Platform fees across all entries. |
| `revenue` | Platform revenue from your transaction fees. You can usually ignore it. |
| `updatedAt` | When the totals last changed (UTC); `null` with no entries yet. |

A project with no entries gets zeros. Use this endpoint for "your balance"; don't read the latest ledger entry.

Before a Send, the API checks the balance **minus sends still in flight** (`Pending`, `Processing`, `Unknown`). So
`400 Insufficient funds` can happen while `balance` looks high enough if other payouts haven't finished.

## Ledger entries

```bash
curl 'https://payments.techupstudio.com/api/Ledger?PageSize=50&SortBy=CreatedDate&SortDir=desc' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY" -H "projectId: $TECHUP_PROJECT_ID"
```

Paged like other lists (`PageNumber`, `PageSize`, `SortBy`, `SortDir`, filters such as `transactionType=PayOut` or
`filters[entryType]=Debit`). `GET /api/Ledger/{id}` reads one entry.

```json
{
  "id": "…",
  "createdDate": "2026-11-19T16:02:11Z",
  "projectId": "YOUR_PROJECT_ID",
  "amount": -200.00,
  "entryType": "Debit",
  "transactionType": "PayOut",
  "reference": "PAYMENT_ID",
  "balance": 1840.50,
  "providerFee": 0,
  "totalProviderFees": 38.20
}
```

| Field | Notes |
|---|---|
| `amount` | **Signed**: credits positive, debits negative (money sent and refunds). |
| `entryType` | `Credit` or `Debit`. |
| `transactionType` | What caused it (below). |
| `balance` | Running balance after this entry: previous balance + `amount`. |
| `reference` | The **payment's `id`**, not your payment reference. Match it to `payment.id` from initiate/status. |
| `providerFee` | Provider fee for that payment. Negative on a `Refund` (the fee is returned to the customer). |
| `totalProviderFees` | Running total of provider fees after this entry. |

| `transactionType` | Caused by | Sign | Affects balance |
|---|---|---|---|
| `PayIn` | A customer paid you (Hubtel receives, including Hubtel direct debit) | + | Yes |
| `PayOut` | You sent money (a Send succeeded) | − | Yes |
| `Refund` | A payment was returned to the customer | − | Yes |
| `DirectSettlement` | Paid straight to your own account (Paystack receives) | + | **No**, recorded only |
| `TransferOut` | You moved money to another project | − | Yes |
| `TransferIn` | Another project moved money to you | + | Yes |

- Entries are written when a payment reaches its result. `Pending`/`Processing`/`Failed` payments have no entry.
- A cancelled or refunded Send is credited back.
- **Cash payments never create entries**: the money is already with you.
- Sends and refunds are both debits; tell them apart by `transactionType`, not `entryType`.

### Displaying amounts

Show the sign once with the absolute value, e.g. "− GHS 200.00" or a "Debit" label with "GHS 200.00". Never print
a minus in front of a value that's already negative.

```ts
const fmt = (n: number) => `${n < 0 ? '− ' : ''}GHS ${Math.abs(n).toFixed(2)}`;
```

## Totals (analytics)

```bash
curl 'https://payments.techupstudio.com/api/Ledger/Analytics?startDate=2026-11-01T00:00:00Z&endDate=2026-11-30T23:59:59Z' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY" -H "projectId: $TECHUP_PROJECT_ID"
```

`startDate` and `endDate` are optional and inclusive, on the entry/payment creation date. Without them, everything.

| Field | Meaning |
|---|---|
| `totalPaidIn` | Sum of credits (positive). |
| `totalPaidOut` | Sum of all debits, **signed** (negative). Kept for older clients. |
| `totalSent` | Money sent (`PayOut`), as a positive number. |
| `totalRefunded` | Money refunded, as a positive number. |
| `totalDirectlySettled` | Paystack receives paid straight to your account. |
| `totalTransferredIn` / `totalTransferredOut` | Money moved in from / out to other projects, as positive numbers. Left out of the other totals. |
| `paymentsByStatus` | Count of payments per status name, e.g. `{ "Successful": 120, "Failed": 9 }`. |

For "sent" and "refunded" figures, use `totalSent` and `totalRefunded` rather than `totalPaidOut`. Ignore
`isPlatform` and `platformStats`; they're only filled for the Techup Studio platform itself.
