# Errors

Errors are JSON with a `message` that says what was wrong. Log it; branch on the HTTP status, not the text.

```json
{ "message": "This send needs 600 SMS credits; the balance is 250.", "data": null, "errors": null }
```

Some responses carry extra fields (the `401` looks like
`{"status":false,"code":401,"message":"Missing or invalid ApiKey header.","data":{},"errors":null}`), and a body that
fails schema validation may come back as a standard validation problem (`title` plus an `errors` object per field).
Read `message` if present, else `title`.

## Status codes

| Status | Meaning | Nothing was sent? | What to do |
|---|---|---|---|
| `202` | Queued (send) or cancellation requested (cancel). | — | Store `pusherId`; follow results ([status-and-log.md](status-and-log.md)). |
| `400` | Invalid request: over 500 recipients, a channel other than `Email`/`Sms`/`Mobile`, a recipient without `to`, more than 10 cc/bcc, `callbackUrl` not on the project's callback URLs, an SMS longer than 6 segments, a template with no SMS text, or a field failing validation (e.g. `pusherId` pattern). | Yes | Fix the request. Don't retry unchanged. |
| `401` | Missing or wrong `apiKey` header or `projectId` query. | Yes | Check the credentials. Don't retry. |
| `402` | Not enough SMS credits for the whole send. | Yes, nothing charged | Tell the project owner to buy credits on the dashboard **Push** tab. Don't retry until the balance is topped up. |
| `403` | Push is turned off for the project, `config.sms.senderId` isn't approved for the project, or a template belongs to another project. | Yes | Read `message`. Use an id from `approvedSenderIds`, or omit `senderId`; use your own or Techup Studio's templates; if push is off, contact Techup Studio. |
| `429` | Per-minute request limit reached (has `Retry-After`), or the daily recipient limit reached (no `Retry-After`; resets at 00:00 UTC). | Yes | Per-minute: wait `Retry-After` seconds, then retry. Daily: stop and retry after midnight UTC, or ask Techup Studio for a higher limit. |
| `503` | The message couldn't be queued. | Yes, nothing charged | Retry with backoff (e.g. 2 s, 4 s, 8 s), reusing the same `pusherId`. |

Topic subscription errors (`409` no Firebase service account, `502` Firebase refused): see [topics.md](topics.md#errors-that-fail-the-whole-request).

## Retry policy

- Retry only `429` (per-minute) and `503`, and network errors/timeouts.
- After a timeout you can't know whether the send was queued. Before retrying an SMS send, check
  `GET /api/push/messages?pusherId=<id>`; if rows exist, it went through. For email/mobile there's no log, so decide
  whether a duplicate is acceptable.
- Never retry `400`, `401`, `402` or `403` automatically.

```js
async function sendWithRetry(body, attempts = 4) {
  for (let i = 0; ; i++) {
    try {
      return await sendPush(body); // see send.md
    } catch (e) {
      const daily = e.status === 429 && !e.retryAfter;
      const retryable = (e.status === 429 && !daily) || e.status === 503 || e.status === undefined;
      if (!retryable || i >= attempts - 1) throw e;
      const waitMs = e.retryAfter ? e.retryAfter * 1000 : 2000 * 2 ** i;
      await new Promise((r) => setTimeout(r, waitMs));
    }
  }
}
```

## Problems that don't return an error

| Symptom | Likely cause |
|---|---|
| Users receive the template id (e.g. `acme_order_shipped`) as the message | The template id doesn't exist; ids that aren't found are sent as text. Check the id on the dashboard **Templates** tab. |
| `{name}` appears in the message | No `args` value for `name` on that template object, or the title's values were put on `bodyTemplate` (each template takes its own `args`). |
| SMS shows "at" instead of `@`, or quotes are missing | SMS text is cleaned before sending ([limits-credits-sender-ids.md](limits-credits-sender-ids.md#segments)). |
| SMS log row `Failed` | The SMS network refused it; `error` has the reason (often an invalid number). Credits were refunded. |
| Mobile push never arrives and no callback | The project has no Firebase service account in its sender settings, or the token is from a different Firebase project. |
| iPhone doesn't ring for a VoIP push (callback `Failed`) | No Apple push key in the project's sender settings, the token is the FCM token rather than the PushKit VoIP token, the key's bundle ID isn't the app's, or "Development builds" doesn't match the build (on only for apps run from Xcode). |
| iPhone app stops getting VoIP pushes | The app didn't report a call to CallKit for each VoIP push it received; iOS stops delivering them. Fix the app. |
| Email lands in spam | The sender domain needs SPF/DKIM; see https://platform.techupstudio.com/docs/guides/sender-config. |
| No callback received | `callbackUrl` wasn't set, your endpoint was down (callbacks aren't retried), or it's a mobile push with no Firebase setup. |
