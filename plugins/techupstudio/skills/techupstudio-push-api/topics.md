# Mobile topics

Send one push notification to everyone on a topic: `{ "channel": "Mobile", "to": "/topics/news" }` in
[`POST /api/push/send`](send.md). Put device tokens on a topic, or take them off, from your backend:

```
POST https://cms.techupstudio.com/api/push/mobile/topics/subscriptions?projectId=YOUR_PROJECT_ID
apiKey: YOUR_API_KEY
Content-Type: application/json
```

```json
{
  "topic": "news",
  "subscribeTokens": ["DEVICE_TOKEN_1", "DEVICE_TOKEN_2"],
  "unsubscribeTokens": ["OLD_DEVICE_TOKEN"]
}
```

- Uses the project's sender and its Firebase service account, so the app never needs one. Works for **web push**
  tokens too (browsers can't join topics themselves). Free: no credits.
- `topic`: 1-800 of `A-Z a-z 0-9 - _ . ~ %`. A leading `/topics/` is accepted.
- `subscribeTokens` / `unsubscribeTokens`: up to 1,000 FCM tokens each. Leave a list out (or empty) to skip it.
  At least one token overall; no empty tokens; a token can't be in both lists.

## Response (200)

```json
{
  "data": {
    "topic": "news",
    "subscribed":   { "successCount": 1, "failureCount": 1, "errors": [ { "index": 1, "token": "abcdef…wxyz", "reason": "registration-token-not-registered" } ] },
    "unsubscribed": { "successCount": 1, "failureCount": 0, "errors": [] }
  }
}
```

Tokens Firebase rejects are listed per list in `errors` (`index` = position in the list you sent, `token` masked);
the request still succeeds. Remove those tokens from your records. Batch bigger lists in chunks of 1,000.

## Errors that fail the whole request

| Status | Meaning | Do |
|---|---|---|
| `400` | Topic name invalid; both lists empty; a list over 1,000 tokens; an empty token; a token in both lists. | Fix the request. |
| `401` | Missing or wrong `apiKey` / `projectId`. | Check the credentials. |
| `403` | Push is turned off for the project. | Contact Techup Studio. |
| `409` | The project's sender has no Firebase service account. | Add one in the dashboard (Sender settings), or use Techup Studio's sender. |
| `429` | Per-minute rate limit. | Wait `Retry-After` seconds. |
| `502` | Firebase refused the call (e.g. an invalid service account). `message` says whether a list was already applied. | Read `message`; retry only the list that wasn't applied. |

## Topic names on Techup Studio's sender (important)

- If the project sends with **Techup Studio's sender** (not its own Firebase account), its topics are kept separate
  from other projects': the tenant topic `news` is stored as `p<projectId>_news` in Firebase. The API applies this
  both here and when you send to `/topics/news`, so always use your own names.
- So on Techup Studio's sender, **subscribe through this endpoint, not on the device** with the Firebase SDK's
  `subscribeToTopic`: the device would use the plain name, which this project's sends never reach.
- With the project's **own** sender, names are used exactly as given, and on-device subscriptions work too.
- Delivery callbacks show the Firebase name (`/topics/p…_news`).

## Typical flow

1. The app registers its FCM token with your backend after sign-in (you keep token → user).
2. Your backend calls this endpoint to add the token to the user's topics (e.g. `news`, `plan-pro`), and to remove it
   on sign-out or when the user opts out.
3. Send to a topic with `POST /api/push/send` and `to: "/topics/plan-pro"`.
4. Drop tokens that come back in `errors` with `registration-token-not-registered`.
