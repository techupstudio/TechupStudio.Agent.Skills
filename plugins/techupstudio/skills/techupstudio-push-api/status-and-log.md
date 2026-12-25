# Following a send: callbacks, SMS log, cancel

A `202` from `POST /api/push/send` only means the message is queued. There are three ways to follow what happens next:

| Need | Use | Channels |
|---|---|---|
| A result per recipient pushed to you | `callbackUrl` on the send | Email, SMS, Mobile |
| Look up SMS status later | `GET /api/push/messages` | SMS only |
| Stop recipients not reached yet | `POST /api/push/cancel/{pusherId}` | All |

## Delivery callbacks

Set `callbackUrl` on the send. For each recipient, a JSON `POST` is made to that URL after the attempt:

```json
{
  "status": "Successful",
  "receiver": "+233550000001",
  "title": "Your order",
  "body": "Hi Ama, order 1042 is on its way.",
  "config": { "…": "the channel options used for this message" }
}
```

- `status` is `Successful` or `Failed`. For SMS, `Successful` means the SMS provider accepted it; for mobile, that
  FCM accepted it (Apple, for a VoIP push).
- The URL must match one of the project's callback URLs on scheme, host and port (set them in the dashboard; see
  https://platform.techupstudio.com/docs/guides/auth-config). The path and query are yours, so you can add your own
  values. Otherwise the send returns `400`.
- **The callback doesn't include your `pusherId`.** Put what you need to match it in the URL, e.g.
  `https://acme.com/hooks/push?send=order-1042`.
- **The callback isn't signed.** Treat it as untrusted input: add a hard-to-guess token to the URL
  (`?send=order-1042&token=<random per send>`) and check it, or confirm SMS results with `GET /api/push/messages`.
- Each result is posted once. Your response code is ignored and failed calls are not retried, so reply quickly
  (`200`) and do the work afterwards. Use the SMS log to reconcile anything you missed.
- The body contains the message text. Don't log it if it holds secrets such as codes.
- Read the JSON field names case-insensitively to be safe.

Minimal handler (Express):

```js
app.post('/hooks/push', express.json(), (req, res) => {
  const { send, token } = req.query;
  if (!isValidToken(send, token)) return res.sendStatus(404);
  res.sendStatus(200);
  const status = req.body.status ?? req.body.Status;
  const receiver = req.body.receiver ?? req.body.Receiver;
  queueJob('push-result', { send, receiver, ok: status === 'Successful' });
});
```

## SMS message log

`GET /api/push/messages` lists the project's SMS, newest first, one row per recipient. Rows are kept for 90 days.
Email and mobile push are not logged; use callbacks for those. Message bodies are not stored.

```bash
curl 'https://cms.techupstudio.com/api/push/messages?projectId=YOUR_PROJECT_ID&pusherId=order-1042' \
  -H 'apiKey: YOUR_API_KEY'
```

Query parameters (all optional):

| Parameter | Notes |
|---|---|
| `pusherId` | Prefix match: `newsletter-2026-11` finds `newsletter-2026-11-1`, `-2`, … |
| `status` | Exact, case-sensitive: `Queued`, `Sent`, `Failed`, `Cancelled`. |
| `recipient` | Contains match on the phone number. |
| `from`, `to` | ISO 8601 date-times on the created date; `from` inclusive, `to` exclusive. |
| `page`, `pageSize` | Default `1` and `50`; `pageSize` is capped at 200. |

Response:

```json
{
  "message": "SMS messages",
  "data": [
    {
      "id": "b7e0…",
      "pusherId": "order-1042",
      "campaignId": "4f1c…",
      "recipient": "+233550000001",
      "senderId": "ACME",
      "segments": 1,
      "credits": 1,
      "status": "Sent",
      "error": null,
      "providerMessageId": "a1b2c3",
      "createdDate": "2026-11-20T10:15:02Z",
      "completedDate": "2026-11-20T10:15:04Z"
    }
  ],
  "metadata": { "pageNumber": 1, "pageSize": 50, "totalCount": 1 }
}
```

| Status | Meaning |
|---|---|
| `Queued` | Accepted, not sent yet. |
| `Sent` | Handed to the SMS network; `providerMessageId` is set. |
| `Failed` | Not sent; `error` says why. Its credits were refunded. |
| `Cancelled` | Skipped because the send was cancelled. Its credits were refunded. |

`credits` is what the row cost (`0` when the project sends through its own SMS account).

To poll a send: query with its `pusherId` until no row is `Queued`, with a growing delay (e.g. 5 s, 15 s, 60 s).
Polling counts towards the per-minute rate limit, so prefer callbacks for high volume.

## Cancel a send

```bash
curl -X POST 'https://cms.techupstudio.com/api/push/cancel/order-1042?projectId=YOUR_PROJECT_ID' \
  -H 'apiKey: YOUR_API_KEY'
```

- Use the same `pusherId` you sent with (without any prefix).
- Returns `202` "Cancellation requested". It is a request: recipients not reached yet are skipped, and their SMS
  credits are refunded (their log rows become `Cancelled`). Messages already handed to a provider can't be recalled.
- `202` is returned even if the id doesn't match a send in progress. Check the SMS log to see what was actually
  stopped.
- A project can only cancel its own sends.
