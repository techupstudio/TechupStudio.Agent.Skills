# Subscriptions

Public guide: `https://platform.techupstudio.com/docs/guides/recurring-payments#subscriptions`.

A subscription charges a **fixed amount on a schedule** from a MoMo wallet (Hubtel) or a saved card (Paystack). The
platform asks for approval, charges every cycle, retries failures and pauses when it can't collect. You don't create
mandates or charges yourself, and you get **subscription events instead of payment callbacks**.

Need a different amount each time, or to decide when to charge? Use a [mandate](mandates.md).

There is no test mode: every charge is real. Test with your own wallet and `1.00`, and cancel afterwards.

## 1. Create the subscription

```bash
curl -X POST 'https://payments.techupstudio.com/api/Payment/subscription/initiate?userId=usr_881' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY" \
  -H "projectId: $TECHUP_PROJECT_ID" \
  -H 'Content-Type: application/json' \
  -d '{
    "reference": "gym-member-881",
    "provider": "Hubtel",
    "settlementId": "HUBTEL_SETTLEMENT_ID",
    "amount": 150.00,
    "initialAmount": 50.00,
    "startDate": "2026-12-01T07:00:00Z",
    "endDate": null,
    "approvalTimeoutHours": 48,
    "schedule": { "intervalUnit": "Month", "intervalCount": 1, "anchorDay": 1 },
    "description": "Gold membership - East Legon gym",
    "payeeDetails": { "name": "Kofi Boateng", "channel": "Mtn", "accountNumber": "0551234567" },
    "callback": {
      "url": "https://gym.example.com.gh/api/webhooks/subscriptions/gym-member-881",
      "method": "POST",
      "headers": { "Authorization": "Bearer YOUR_WEBHOOK_SECRET" }
    },
    "metadata": { "memberId": "881", "plan": "gold" }
  }'
```

| Field | Required | Rules |
|---|---|---|
| `reference` | Yes | Unique in your project; used in every subscription route. Reuse → `409` (message says whether details differ). |
| `provider` | No | `Hubtel` (default) or `Paystack`. There's no `channel` field. |
| `settlementId` | Yes | Default Hubtel settlement ID for Hubtel; your bank settlement for Paystack. Must have an account for the provider, or `400`. |
| `amount` | Yes | Charged every cycle. At least `1.00`, at most 2 decimals. Fixed: to change it, cancel and create a new subscription. |
| `initialAmount` | No (Paystack: yes) | One-off first charge (cycle 0), e.g. a joining fee. Null/0 = none. At least `1.00` when set. |
| `initialChargeAt` | No | When to take the initial charge (UTC). Only with `initialAmount`; not in the past; not after `startDate`. Omit to charge right after approval. Not allowed for Paystack. |
| `startDate` | Yes | When recurring billing starts (UTC). Its **time of day is the time of every charge**. Not in the past (5 minutes of skew allowed). |
| `endDate` | No | No charge after it. After `startDate`, and the first charge must fall on or before it. Null = until cancelled. |
| `approvalTimeoutHours` | No | 1–720, default 72. Not approved by then → `Paused` with `ApprovalTimeout`. |
| `schedule` | Yes | See [Schedule](#schedule). |
| `payeeDetails` | Yes | Hubtel: `channel` (`Mtn` or `Telecel`) and `accountNumber`. Paystack: `email`. AirtelTigo isn't supported. |
| `callback` | Yes | `url` and `method`. Every event goes here. |
| `description`, `metadata` | No | Description is used on each charge; metadata is echoed in every event. |

Response (`data`):

```json
{
  "actionUrl": "https://payments.techupstudio.com/api/Payment/subscription/gym-member-881/verify-otp",
  "subscription": {
    "id": "6f1c…",
    "reference": "gym-member-881",
    "provider": "Hubtel",
    "channel": "DirectDebit",
    "status": "PendingApproval",
    "pauseReason": null,
    "amount": 150.00,
    "currency": "GHS",
    "initialAmount": 50.00,
    "initialChargeStatus": "Scheduled",
    "startDate": "2026-12-01T07:00:00Z",
    "timeZone": "Africa/Accra",
    "intervalUnit": "Month",
    "intervalCount": 1,
    "anchorDay": 1,
    "approvalDeadline": "2026-11-22T10:15:00Z",
    "currentCycle": 0,
    "nextChargeAt": null,
    "outstandingCycle": null,
    "failedAttempts": 0,
    "nextRetryAt": null,
    "metadata": { "memberId": "881", "plan": "gold" }
  },
  "approval": {
    "verificationType": "Otp",
    "otpPrefix": "KDWX",
    "nextStep": "Ask the customer for the code they received by SMS and submit it to verify-otp."
  },
  "recentCharges": []
}
```

- `approval` is set only while `PendingApproval` and waiting on the customer.
- If the wallet already has a live mandate in your project (yours or another subscription's), it's reused. Approved
  → the subscription comes back `Active` with `approval: null` and no prompt. Pending → it waits on that approval.
- `timeZone` is always `Africa/Accra` (UTC+0); you can't set it. Send all dates in UTC.

## 2. Approve it

Branch on `approval.verificationType` exactly as for mandates ([mandates.md](mandates.md#2-approve-it)):

- `Otp`: `POST /api/Payment/subscription/{reference}/verify-otp` with `{ "otpCode": "1234" }`. `200` = code accepted;
  it becomes `Active` shortly after and you get `subscription.activated`. `400` if not awaiting an OTP or the code is rejected.
- `Ussd`: wait for the event.
- `Checkout` (Paystack): send the customer to `actionUrl`.
- "Send a new code": `POST /api/Payment/subscription/{reference}/reapprove`. It also restarts the approval deadline.
  `429` within 30 seconds of the last prompt.

`GET /api/Payment/subscription/{reference}` refreshes the approval from the provider while `PendingApproval`, so it
catches a missed approval. Poll no faster than every 10 seconds; prefer events.

## Schedule

A unit, a count and an optional anchor. Charge dates come from `startDate` and the anchor, never from the previous
charge, so a late or retried charge never shifts later ones.

| You want | `schedule` |
|---|---|
| Every day | `{ "intervalUnit": "Day", "intervalCount": 1 }` |
| Every 7 days | `Day` × 7, or `Week` × 1 |
| Every 30 days (moves across months) | `Day` × 30 |
| Monthly on the 15th | `Month` × 1, `anchorDay: 15` |
| Last day of every month | `Month` × 1, `anchorDay: -1` |
| Quarterly | `Month` × 3 |
| Yearly on the `startDate` day | `Year` × 1 |
| Every year on 1 March | `Year` × 1, `anchorMonth: 3`, `anchorDay: 1` |

- `intervalCount`: Day 1–365, Week 1–52, Month 1–12, Year 1–5. Defaults to 1.
- `anchorDay` (1–31, or -1 = last day) only for `Month`/`Year`. `anchorMonth` (1–12) only for `Year`, and then both are required.
- A missing day (31 April) falls on the month's last day; later months go back to the 31st. 29 February → 28th in
  other years. Dates that never exist (30 February) are rejected.
- Cycle 1 is the first schedule date on or after `startDate`. A short first period is charged in full (no proration).
- The initial charge is cycle 0, at `initialChargeAt` or right after approval, always before cycle 1.
- Approval after `startDate`: missed periods are skipped, the current period is charged right away, then billing follows the schedule.

## Statuses

| # | Status | Meaning |
|---|---|---|
| 0 | `PendingApproval` | Waiting for the customer. Nothing is charged. |
| 1 | `Active` | Charging on schedule. |
| 2 | `Paused` | No charges. `pauseReason` says why. |
| 3 | `Cancelled` | Cancelled by you. Final. |
| 4 | `Completed` | `endDate` passed and nothing is left to collect. Final. |
| 5 | `ApprovalFailed` | Approval failed (invalid wallet, declined). Use `reapprove`. |

| # | `pauseReason` | Why | What brings it back |
|---|---|---|---|
| 0 | `Client` | You paused it. | `resume` |
| 1 | `PaymentFailed` | A cycle stayed unpaid after every retry, or a new cycle came due while one was unpaid. | `resume`, choosing what happens to the unpaid cycle |
| 2 | `MandateEnded` | The approval expired or was revoked, or the card was removed. | `reapprove`, then the customer approves. `resume` → `400`. |
| 3 | `ApprovalTimeout` | Not approved before the deadline. | A late approval (automatic), or `reapprove`. `resume` → `400`. |

## Charges and retries

Each charge is an ordinary DirectDebit Receive with reference `sub-{subscription.id}-{cycle}` (the subscription's
`id`, not your reference) and `subscriptionId` set. You can look it up with `GET /api/Payment/status/{reference}`.

`GET /api/Payment/subscription/{reference}/charges` (`PageNumber`, `PageSize`) lists every charge, newest cycle first:
one row per attempt, `Skipped` rows with no payment. The subscription response's `recentCharges` holds the latest 10.

| Attempt | When | If it fails |
|---|---|---|
| 1 | On the charge date | `charge.failed`, `WillRetry: true` |
| 2 | 1 day later | `charge.failed`, `WillRetry: true` |
| 3 | 2 days after that | `charge.failed`, `WillRetry: true` |
| 4 | 3 days after that | `charge.failed`, then `paused` with `PaymentFailed` |

- A failing cycle gets 4 attempts over about 6 days. Subscriptions are never cancelled automatically.
- A successful retry clears the failure; later dates don't move.
- A new cycle is never charged on top of an unpaid one: if the next date arrives first, it pauses with `PaymentFailed`
  straight away. On daily schedules this happens before the retries finish.
- A charge refused because the approval ended isn't retried: `paused` (`MandateEnded`) + `mandate_issue`.
- One charge in flight at a time; a due cycle waits until the previous charge settles.

## Pause, resume, reapprove, cancel

All are `POST /api/Payment/subscription/{reference}/<action>`.

| Action | Allowed from | Effect |
|---|---|---|
| `pause` | `Active`, or `Paused` by the platform | `Paused` with `Client` (takes over a platform pause, so it stays paused until you resume). A charge in flight finishes. `400` if you already paused it, or it's PendingApproval/Cancelled/ended. |
| `resume` | `Paused` with `Client` or `PaymentFailed`, approval still valid | `Active`; billing continues from the next schedule date after now. |
| `reapprove` | `ApprovalFailed`; `Paused` with `ApprovalTimeout` or `MandateEnded` (or any pause whose approval ended); `PendingApproval` (new code) | Back to `PendingApproval` with a new request and deadline. Handle like initiate. `429` within 30 s. `400` if Active/Cancelled/Completed. |
| `cancel` | Anything but `Cancelled`/`Completed` | `Cancelled`. No more charges. A charge already sent can still complete; you get its event. |

`resume` and `reapprove` take an optional body `{ "outstandingCycle": "Skip" }` (default) or `{ "outstandingCycle": "Retry" }`
for the one failed, unpaid cycle:

- `Skip`: not charged; you get `charge.skipped`. Use it when you collected the money another way.
- `Retry`: charged again now, as a new attempt with the normal retry rules.
- With `reapprove`, the choice is applied once the customer approves. With nothing outstanding it's ignored.

Cycles that fall due while paused (or waiting for approval) are **never charged** later and get no row or event.
Example, monthly on the 15th: 15 October fails every retry and pauses; you resume on 20 October. `Skip` charges
nothing until 15 November; `Retry` charges October on 20 October, then 15 November.

If `endDate` passed while paused, resuming completes it. Cancelling or completing releases the approval the platform
created, unless another subscription for the same wallet uses it.

**Late approval.** After `approvalTimeoutHours` it pauses (`ApprovalTimeout`), but the request isn't withdrawn: a
late approval activates it (`activated` then `resumed`). You can still `verify-otp` while paused this way; the GET
keeps showing `approval` and the `verify-otp` `actionUrl`. If the code no longer works, `reapprove`.

**Your own mandates.** If you created a mandate for the wallet and it's still Pending/Approved, the subscription
uses it (you can still charge it too). It stays yours: ending the subscription doesn't cancel it, and cancelling it
returns `409` while a subscription uses it. Once your mandate has ended, a subscription asks for a separate approval
of its own and never reactivates yours.

## Events

Sent to `callback.url` with your headers, body wrapped in `Data.Payload`, PascalCase, enums as numbers. Charges
never send payment callbacks.

```json
{
  "Data": {
    "Data": null,
    "Payload": {
      "Event": "subscription.charge.failed",
      "OccurredAt": "2027-02-01T07:00:06Z",
      "Subscription": { "Id": "6f1c…", "Reference": "gym-member-881", "Status": 1, "PauseReason": null, "Amount": 150.00,
        "CurrentCycle": 3, "OutstandingCycle": 3, "FailedAttempts": 1, "NextChargeAt": "2027-03-01T07:00:00Z",
        "NextRetryAt": "2027-02-02T07:00:06Z", "Metadata": { "memberId": "881", "plan": "gold" } },
      "Charge": { "Id": "…", "Cycle": 3, "Attempt": 1, "Kind": 1, "Amount": 150.00, "DueAt": "2027-02-01T07:00:00Z",
        "PaymentId": "…", "Status": 2, "FailureMessage": "The payment was not completed." },
      "NextChargeAt": "2027-03-01T07:00:00Z",
      "NextRetryAt": "2027-02-02T07:00:06Z",
      "WillRetry": true,
      "PauseReason": null,
      "Approval": null
    }
  },
  "Callback": { "Key": "…", "Phase": "PHASE_1" }
}
```

`Subscription` is the full subscription (shortened). `Charge` is set on charge events, `PauseReason` on `paused`,
`Approval` (`VerificationType`, `OtpPrefix`) on `approval_pending`.

| Event | When |
|---|---|
| `subscription.approval_pending` | Initiate or reapprove is waiting for the customer. |
| `subscription.activated` | Became `Active` (first approval, late approval, after reapprove). |
| `subscription.approval_failed` | Approval failed. Use `reapprove`. |
| `subscription.initial_charge.succeeded` / `.failed` | Result of cycle 0. |
| `subscription.charge.succeeded` / `.failed` | Every recurring attempt; `.failed` has `WillRetry` and `NextRetryAt`. |
| `subscription.charge.skipped` | You resumed/reapproved with `Skip`. |
| `subscription.mandate_issue` | Approval ended while Active; sent with `paused` (`MandateEnded`). Use `reapprove`. |
| `subscription.paused` | With `PauseReason`. |
| `subscription.resumed` | You resumed, or an approval brought it back (after `activated`). |
| `subscription.cancelled` | You cancelled. |
| `subscription.completed` | End date passed, nothing left to collect. |

| Field | Numbers |
|---|---|
| Subscription `Status` | 0 PendingApproval, 1 Active, 2 Paused, 3 Cancelled, 4 Completed, 5 ApprovalFailed |
| `PauseReason` | 0 Client, 1 PaymentFailed, 2 MandateEnded, 3 ApprovalTimeout |
| Charge `Status` | 0 Pending, 1 Succeeded, 2 Failed, 3 Skipped |
| Charge `Kind` | 0 Initial, 1 Recurring |
| `InitialChargeStatus` | 0 None, 1 Scheduled, 2 Processing, 3 Succeeded, 4 Failed, 5 Skipped |
| `IntervalUnit` | 0 Day, 1 Week, 2 Month, 3 Year |
| `VerificationType` | 0 None, 1 Ussd, 2 Otp, 3 Checkout |

**Handling events**

1. Check your secret header; use a URL per subscription.
2. Confirm with `GET /api/Payment/subscription/{reference}` before granting or removing access.
3. Be idempotent. Charge events: key on `Subscription.Id` + `Charge.Cycle` + `Charge.Attempt` + `Event`. Others:
   `Subscription.Id` + `Event` + `OccurredAt`.
4. Don't rely on order (`activated` and `initial_charge.succeeded` can arrive close together, either way round).
5. Answer `2xx` fast.

## Paystack card subscriptions

Same request with `"provider": "Paystack"`, `payeeDetails.email`, your bank settlement ID and a **required**
`initialAmount`: saving the card needs a real payment, so the checkout pays cycle 0.

```json
{
  "reference": "gym-member-882",
  "provider": "Paystack",
  "settlementId": "YOUR_BANK_SETTLEMENT_ID",
  "amount": 150.00,
  "initialAmount": 150.00,
  "startDate": "2027-01-01T07:00:00Z",
  "schedule": { "intervalUnit": "Month", "intervalCount": 1, "anchorDay": 1 },
  "description": "Gold membership",
  "payeeDetails": { "email": "kofi.boateng@example.com", "name": "Kofi Boateng" },
  "callback": { "url": "https://gym.example.com.gh/api/webhooks/subscriptions/gym-member-882", "method": "POST", "headers": { "Authorization": "Bearer YOUR_WEBHOOK_SECRET" } }
}
```

- "First month now, then monthly": `initialAmount` = the monthly amount, `startDate` = the next billing date.
- Response: `PendingApproval`, `approval.verificationType: Checkout`, `initialChargeStatus: Processing`, checkout link in `actionUrl`.
- After payment: `subscription.activated` and `subscription.initial_charge.succeeded`. Later cycles charge the saved card.
- A live card mandate for that email in your project is reused: no checkout; the initial amount is charged to that card.
- An unpaid checkout never expires. After `approvalTimeoutHours` it pauses, but paying the original link still
  activates it. `reapprove` while pending returns the same link.
- Card ended (`MandateEnded`): `reapprove` opens a **new checkout** that pays a real charge: the initial amount if
  never paid; else the unpaid cycle if you pass `"outstandingCycle": "Retry"`; else the **next cycle in advance**
  (not charged again on its date). No cycle left before `endDate` → `400`.
- A card that's still saved but keeps declining ends `Paused` with `PaymentFailed`. `resume` charges the same card;
  `reapprove` isn't allowed. To take a new card, cancel and create a new subscription.
- One card per email per project, shared by every subscription for that email.
- Checkouts ignore `redirectUrl`.

## Fees and refunds

- Charges are priced like any Receive, with direct debit rates: `amount` is what you get; the customer pays amount +
  fees (e.g. a 1.00 charge debited the wallet 1.02). Preview with `POST /api/Payment/fees`, `channel: "DirectDebit"`.
- Hubtel charges are credited to your project balance. Paystack charges (including the card-saving checkout) go
  straight to your bank settlement and don't add to the balance.
- Refund a Hubtel charge with `PATCH /api/Payment/cancel/sub-{subscription.id}-{cycle}`. A refund doesn't change the
  subscription and sends no event; the `callback` on the cancel request gets the payment once `Refunded`. Recurring
  Paystack card charges can't be refunded through the API (`400`): return money with a Send. The card-saving checkout can be refunded.

## Common mistakes

- Treating `200` from `verify-otp` as approved. Wait for `activated` or GET.
- Choosing OTP or USSD by network. Read `verificationType`.
- No "Send a new code" button (`reapprove`).
- Waiting for payment callbacks on subscription charges. Handle `subscription.charge.*`.
- Calling `resume` after `MandateEnded` or `ApprovalTimeout` (`400`). Call `reapprove`.
- Expecting missed cycles to be collected after a pause. Only the one failed cycle can be retried.
- Trying to change the amount. Cancel and create a new subscription with a new reference.
- Sending `startDate` in local time. All dates are UTC; its time of day is when every charge runs.
- Testing with large amounts. Use `1.00` and cancel afterwards.

## Example: monthly gym membership

Kofi joins on 20 November: 50.00 joining fee now, 150.00 on the 1st of each month from December.

1. Create the subscription above (`amount: 150`, `initialAmount: 50`, `startDate: 2026-12-01T07:00:00Z`, monthly `anchorDay: 1`).
2. Read `approval.verificationType`. `Otp`: show a code field with "Send a new code" (`reapprove`). `Ussd`: "Approve the prompt on your phone".
3. On `subscription.activated`, show "Approved". On `initial_charge.succeeded`, activate the membership.
4. On `charge.succeeded`, extend access to `NextChargeAt`. On `charge.failed` with `WillRetry: true`, ask him to top up his wallet.
5. On `paused` with `PaymentFailed`, suspend access. Paid at the front desk → `resume` with `Skip`; try the wallet again → `Retry`.
6. On `mandate_issue`, ask him to approve again and call `reapprove`.
7. When he leaves, `cancel`.
