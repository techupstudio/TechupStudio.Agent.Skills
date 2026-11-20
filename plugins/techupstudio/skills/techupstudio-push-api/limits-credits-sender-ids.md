# Limits, SMS credits and sender IDs

## Account: `GET /api/push/account`

Shows whether push is on for the project, its limits, credit balance, approved sender IDs and credit pricing.

```bash
curl 'https://cms.techupstudio.com/api/push/account?projectId=YOUR_PROJECT_ID' \
  -H 'apiKey: YOUR_API_KEY'
```

```json
{
  "message": "Push account",
  "data": {
    "projectId": "YOUR_PROJECT_ID",
    "enabled": true,
    "creditBalance": 250,
    "dailyRecipientLimit": 1000,
    "recipientsToday": 37,
    "requestsPerMinute": 60,
    "approvedSenderIds": ["ACME"],
    "pricing": {
      "creditPrice": 0.03,
      "tiers": [ { "minCredits": 100, "price": 0.03 }, { "minCredits": 10000, "price": 0.027 } ],
      "currency": "GHS",
      "minCredits": 100,
      "maxCredits": 1000000
    }
  }
}
```

(Values are an example. Read the real ones from the response; don't hardcode limits or prices.)

Push is on for every project by default. If `enabled` is `false`, every send returns `403`; the project owner has to
contact Techup Studio.

## Limits

| Limit | Value | When exceeded |
|---|---|---|
| Recipients per request | 500 | `400` |
| cc + bcc per request | 10, counted as recipients | `400` |
| SMS length | 6 segments | `400` |
| Requests per minute | `requestsPerMinute` from the account (default 60) | `429` with `Retry-After` (seconds) |
| Recipients per day | `dailyRecipientLimit` from the account (default 1,000); resets at 00:00 UTC | `429` |

- The per-minute limit counts send and cancel requests for the project.
- The daily limit counts every recipient in accepted sends, plus cc/bcc. A send that would go over it is refused
  whole; nothing is sent.
- If a project needs higher limits, the owner asks Techup Studio. They can't be changed through the API.

## SMS credits

- **1 credit = 1 SMS segment to 1 recipient**, for SMS sent through Techup Studio's senders (the default sender or
  one Techup Studio manages for the project).
- SMS through the project's own SMS account (its own client id/secret on the dashboard **Sender Config** tab),
  email and mobile push don't use credits.
- Credits are taken when the send is accepted. They're given back for each SMS that fails, is cancelled or isn't
  queued.
- If the balance is too low for the whole send, it returns `402` and nothing is sent or charged. The message says
  how many credits were needed and the current balance.

### Segments

The segment count is worked out on the text after placeholders are filled and the text is cleaned:

| Text | 1 segment | Each segment when split |
|---|---|---|
| Only GSM-7 characters | 160 | 153 |
| Anything outside GSM-7 (emoji, curly quotes, many accented letters) | 70 | 67 |

The characters `^ { } \ [ ~ ] | €` count as two. Before sending, SMS text is cleaned: double quotes are removed,
`[` `]` become `(` `)`, `@` becomes `at`, and leading spaces on each line are stripped. Keep SMS short and plain
to keep the cost at 1 credit per recipient. `smsSegments` in the send response tells you what a message cost.

Cost of a send = segments × SMS recipients. Example: a 200-character GSM-7 message (2 segments) to 300 numbers costs
600 credits.

### Buying credits

Credits are bought in the dashboard: project → **Push** tab → **Credits** (project admins), paid by card or mobile
money. They're added once the payment is confirmed. Buying needs an approved sender ID first. There is no API to
buy credits; the `pricing` object in the account response is for display.

### Credit history

`GET /api/push/transactions` lists credit changes, newest first.

```bash
curl 'https://cms.techupstudio.com/api/push/transactions?projectId=YOUR_PROJECT_ID&page=1&pageSize=50' \
  -H 'apiKey: YOUR_API_KEY'
```

Each row has `id`, `amount` (negative for charges), `balanceAfter`, `type` (`TopUp`, `Adjustment`, `SmsReserved`,
`SmsRefund`), `pusherId` (for charges and refunds), `reference`, `note`, `creatorId` and `createdDate`. Paging:
`page` (default 1), `pageSize` (default 50, max 200).

### Credit purchases

`GET /api/push/orders` lists purchases made in the dashboard, newest first: `id`, `credits`, `unitPrice`, `amount`,
`currency`, `status` (`Pending`, `Paid`, `Failed`), `checkoutUrl` (still set while `Pending`), `orderedBy`, `note`,
`createdDate`, `completedDate`. Paging: `page` (default 1), `pageSize` (default 20, max 200). It's read-only.

## Sender IDs

The sender ID is the name an SMS comes from.

- Request one or more on the dashboard **Push** tab. Techup Studio reviews each one before it can be used. There is
  no API to request or approve them.
- Names are 3-11 characters: letters, digits or spaces, with at least one letter.
- An approved name belongs to one project only.
- `approvedSenderIds` in `GET /api/push/account` lists the ones the project can use.
- Pass one as `config.sms.senderId` (matched case-insensitively). A name that isn't approved for the project
  returns `403` and nothing is sent.
- Without `config.sms.senderId`, SMS come from Techup Studio's default name ("TS Alert"). If the project uses its own
  SMS account, its configured sender ID is used only if it is also approved; otherwise "TS Alert".
