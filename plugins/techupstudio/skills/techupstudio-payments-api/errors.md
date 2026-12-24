# Errors

## The envelope

Every JSON response is an envelope:

```json
{ "status": false, "code": 400, "message": "Insufficient funds", "data": {}, "errors": null }
```

- Check the HTTP status first; `status` and `code` repeat it.
- On success read `data`. On errors `data` is usually `{}`, not `null`, so don't use `data == null` as the failure test.
- Show `message` (or your own text) to users. `errors[]` (`message`, `statusCode`, `exception`) is technical detail
  for logs. On `POST /api/Settlement`, `errors` on a `200` lists providers that failed (see
  [settlements-and-banks.md](settlements-and-banks.md#when-some-providers-fail)).
- **Some errors carry a useful `data`**: a `409` on initiate holds the existing payment (`{ actionUrl, payment }`),
  a `409` on mandate initiate the existing mandate, a `409` on mandate cancel the subscription references, and a
  `400`/`502` on mandate initiate the `Failed` mandate.

## Status codes

| Code | Meaning | What to do |
|---|---|---|
| `102` | Refund already in progress (`cancel` on a `Refunding` payment). | Don't resubmit; wait for the callback. |
| `400` | Validation or business rule. | Read `message`; fix the request. Don't retry unchanged. |
| `401` | `apiKey` header missing ("Missing or invalid ApiKey header."). | Send the header from your backend. |
| `403` | Send from a caller not in *Allowed domains*; payments not enabled for the project yet; account or ID verification turned off; or the key lacks a permission. | Read `message`. *Allowed domains*: add your server's public IP / origin host. Not enabled / turned off: the user contacts support@techupstudio.com. Missing permission: add it to the key. Don't retry unchanged. |
| `404` | Not found: reference, settlement, mandate, subscription, bank code, account (verify) — or an unknown API key ("Api key is invalid"). | Check the ID and that it belongs to this project. |
| `409` | Duplicate reference, duplicate live mandate, duplicate settlement, or a mandate a subscription uses. | Read `data`; usually reuse the existing object. |
| `429` | New approval code asked for within 30 s of the last prompt. | Wait the seconds in `message`, then retry once. |
| `500` / `502` | Provider or upstream failure. | Retry later with the **same reference** (Receive). Sends and refunds aren't failed this way: they stay `Pending` / `Refunding` until they finish. |
| `503` | Account lookup, ID check or status check temporarily unavailable. | Retry later. |

## Common messages by endpoint

### `POST /api/Payment/initiate`

| Code | Cause | Fix |
|---|---|---|
| `400` | `amount` ≤ 0. | Send a positive amount. |
| `400` | `MobileMoney` without `payeeDetails.channel` / `accountNumber`, or a bad number ("Invalid account number. Use 233XXXXXXXXX, 0XXXXXXXXX, or 9-digit local format."). | Send network + wallet. |
| `400` | Bank Send without `channel`, `accountNumber` or `accountName`. | Add them. |
| `400` | "Insufficient funds" (Send). | Check `GET /api/Ledger/Balance`; in-flight sends are reserved. |
| `400` | "The total funding amount exceeds the maximum send money limit for this transaction." | Lower the amount or raise *Max single send*. |
| `400` | Funding sources don't add up, or "Funding source project … is not related to main project …". | Fix `fundingSources` / *Related projects*. |
| `404` | "Payment config not found for funding source project …". | That project has no payment settings; set them up or drop it from `fundingSources`. |
| `400` | "callback.url host '…' is not one of the project's callback URLs…", or a URL that isn't `https` or isn't public. | Add the host to the project's callback URLs (dashboard → *Authentication*). See [status-and-callbacks.md](status-and-callbacks.md#which-callback-urls-are-accepted). |
| `400` | Project transfer refused (to yourself, receiver can't receive yet, different currency, `fundingSources`, > 2 decimals). | See [receive-and-send.md](receive-and-send.md#transfers-to-another-project). `404` "Receiving project not found." |
| `400` | "The settlement's Hubtel account is not set up for payouts…" (Hubtel Send). | Add the settlement again, or contact support. |
| `400` | DirectDebit: no `mandateReference`, mandate not `Approved`, provider mismatch, or `type` isn't Receive. | See [mandates.md](mandates.md#3-charge-it). |
| `400` | "Mandate X is Expired. Reactivate it before charging again." | `reactivate`, wait for approval, retry the same reference. |
| `403` | Send blocked by *Allowed domains*. | See [config-limits-fees.md](config-limits-fees.md#allowed-domains). |
| `404` | "Settlement not found" (wrong ID or another project's). | Use the right `settlementId`. |
| `404` | "No account code found" for this provider on the settlement. | `PATCH /api/Settlement/complete/{settlementId}`, or another settlement. |
| `404` | DirectDebit mandate not in this project. | Check `mandateReference`. |
| `409` | Reference already used (existing payment in `data`). | Same payment, unless the message says amount/provider/channel differ. Sends: new reference. |
| `500` / `502` | Provider rejected or unreachable. | Receive: the attempt is `Failed`; retry with the same reference later. A Send isn't failed this way; it stays `Pending` until it finishes (see [receive-and-send.md](receive-and-send.md#what-pending-means-for-a-payout)). |

### Status, cancel, update

| Endpoint | Code | Cause |
|---|---|---|
| `GET /api/Payment/status/{reference}` | `404` | No payment with that reference (in your project or related projects). |
| | `503` | "Status unavailable, try again shortly.": the status can't be checked right now. Nothing changed; ask again later. |
| `PATCH /api/Payment/cancel/{reference}` | `400` | Already final, or a Paystack DirectDebit charge (not refundable). |
| | `102` | Refund in progress. |
| | `400` | A Hubtel payment over 45 days old ("This payment is too old to refund automatically…": email support@techupstudio.com with the reference) or under GHS 1.00. The payment stays `Successful`. |
| `PATCH /api/Payment/update/{reference}` | `400` | Not a cash payment, or an invalid transition (finished payments can't change). |

### Settlements

| Endpoint | Code | Cause |
|---|---|---|
| `POST /api/Settlement/verify` | `404` | No such account at that bank/network. |
| | `400` | Malformed number, code not from `GET /api/Bank`, or a bank/wallet that can't be checked (G-Money, Zeepay). |
| | `403` | Account verification turned off, or payments not enabled yet. Ask the user to contact support@techupstudio.com. |
| | `503` | Lookup temporarily unavailable. |
| `POST /api/Settlement` | `400` | No provider accepted the account; nothing saved. |
| | `404` | Unknown `bankCode`. |
| | `409` | Same `bankCode` + `accountNumber` already in this project. |
| `DELETE /api/Settlement/{id}` | `400` | A provider refused the removal; the settlement stays. Retry. |
| `PATCH /api/Settlement/complete/{id}` | `400` | Every missing provider failed again. |

### ID checks (`POST /api/Verification/id`)

| Code | Cause |
|---|---|
| `200` + `isValid: false` | A detail doesn't match. Not an error: read `isValid`. |
| `400` | A field is missing or badly formatted. |
| `403` | ID verification not turned on for the project, payments not enabled yet, or the key lacks `payments:identity:verify`. |
| `404` | "No ID record with that number" (also old pre-2020 Voter ID cards). |
| `503` | Registry unavailable; retry later. |

See [identity-verification.md](identity-verification.md).

### Mandates and subscriptions

| Code | Cause | Fix |
|---|---|---|
| `400` | `verify-otp`: not `Pending`, USSD approval, or "The code was not accepted…". | Ask again; offer "Send a new code". |
| `400` | `reactivate` on an Approved mandate, or an ended Paystack card mandate. | Card: initiate a new mandate. |
| `400` | `resume` after `MandateEnded`/`ApprovalTimeout`; `pause`/`reapprove`/`cancel` in the wrong state. | See the action table in [subscriptions.md](subscriptions.md#pause-resume-reapprove-cancel). |
| `400` | Subscription validation: amount < 1.00, past `startDate`, bad schedule/anchors, `initialChargeAt` on Paystack, missing callback, AirtelTigo wallet. | Fix the request. |
| `404` | Unknown reference, or a mandate a subscription created (`sub-…`). | Manage it through the subscription. |
| `409` | Duplicate reference, or the wallet/email already has a live mandate (in `data`). | Use the existing one. |
| `409` | Cancelling a mandate a subscription uses. | Cancel the subscription. |
| `429` | New code within 30 s. | Wait. |
| `502` | Provider rejected or sent nothing. | Retry later; on initiate the mandate is `Failed`: `reactivate` it. |

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Every Send returns `403` | *Allowed domains* empty or doesn't contain your server's **public** IP. |
| Callback never arrives | Your handler returned non-2xx, or a firewall blocks it. (A URL that isn't https, public and in the project's callback URLs is refused up front with `400`.) Poll status as a fallback. |
| Payment stuck in `Processing` | MoMo prompt not answered (up to ~30 min before `Failed`). Don't create a second charge. |
| Payout stays `Pending` | It needs a manual approval or is taking longer. Don't send a replacement; wait for the callback. |
| Refund stays `Refunding` | Still in progress. It ends `Refunded`, or back at `Successful` if it can't be completed. Don't call `cancel` again. |
| Customer says they paid, status is `Pending` | Call `GET /api/Payment/status/{reference}`; it asks the provider and records the result. |
| Redirect said `Successful`, status says otherwise | The redirect isn't proof. Trust status. |
| Balance didn't go up after a Paystack payment | Paystack receives are `DirectSettlement`: paid to your bank, not added to the balance. |
| Balance didn't change for a cash payment | Cash never touches the ledger. |
| `409` on a payment you never made | You reused a Paystack card mandate's reference (its checkout payment has it). |
| OTP rejected every time | Code expired or an older prefix: `reactivate` / `reapprove` for a new one. |
