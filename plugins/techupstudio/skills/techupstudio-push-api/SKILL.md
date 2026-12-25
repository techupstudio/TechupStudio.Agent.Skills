---
name: techupstudio-push-api
description: Integrate Techup Studio's Push API into an app's backend to send SMS, email and mobile push notifications (FCM device tokens or topics) with one HTTP call to https://cms.techupstudio.com/api/push. Covers auth headers, the send request, templates and placeholders, SMS credits and segments, approved SMS sender IDs, rate and daily limits, the SMS message log, cancelling a send, delivery callbacks, subscribing device tokens to mobile topics, incoming-call pushes (iPhone VoIP through PushKit, Android data-only), and error handling (402 out of credits, 429 limits). Use when the user mentions Techup Studio push, Push API, sending SMS, email or notifications through Techup Studio, sender ID, SMS credits, pusherId, or callbackUrl delivery reports, FCM topics or topic subscriptions, VoIP pushes, PushKit, CallKit, ringing a phone for a call, or data-only pushes.
---

# Techup Studio Push API

Send email, SMS and mobile push notifications from your app's backend. One request can reach up to 500 recipients
across channels. The messages go out with the project's sender settings, or Techup Studio's default sender if the
project hasn't set its own.

This skill is for calling the hosted API. You don't run or deploy anything on Techup Studio's side.

## Base URL and auth

- Base URL: `https://cms.techupstudio.com`
- Every request needs both:
  - header `apiKey: <project API key>`
  - query `?projectId=<project id>`
- Both come from the project in the Techup Studio dashboard (`https://platform.techupstudio.com/dashboard`).
- A wrong or missing key or project id returns `401`.

```bash
curl 'https://cms.techupstudio.com/api/push/account?projectId=YOUR_PROJECT_ID' \
  -H 'apiKey: YOUR_API_KEY'
```

## Rules

1. **Call it from the backend only.** Sending spends the project's credits, so it needs the primary key or a secret
   key with `push:send` (and, if the key is limited, `push:send:sms` / `push:send:email` / `push:send:mobile` for the
   channels used); publishable keys can't send. Never put that key in a web page, mobile app, or anything that ships
   to users. Read it from a server-side secret (for example `TECHUP_PUSH_API_KEY`) and expose your own endpoint to
   your clients if they need to trigger sends. Subscribing devices to topics (`push:topics`) may use a publishable
   key in the app. A `403` saying "This API key lacks the permission …" means the key is limited: ask the user to add that
   permission to the key on the dashboard's API keys page; don't work around it.
2. **`202` means queued, not delivered.** Use `callbackUrl` for delivery results, and `GET /api/push/messages` for SMS.
3. **At most 500 recipients per request.** Split bigger lists into batches, give each batch its own `pusherId`
   (e.g. `newsletter-2026-11-1`, `-2`, …) and respect the per-minute rate limit.
4. **Channels are `Email`, `Sms` and `Mobile` only.** Other values in the schema (`Telegram`, `Whatsapp`, …) return `400`.
5. **Templates are looked up by default.** `"lookup": true` is the default, so `template` is treated as a template
   id. To send literal text, set `"lookup": false`. An id that doesn't exist is sent as the literal text, so a typo
   in a template id goes out to users as-is.
6. **SMS through Techup Studio's senders costs credits:** 1 credit = 1 SMS segment to 1 recipient. Email, mobile
   push, and SMS through the project's own SMS account are free. Out of credits returns `402` and nothing is sent.
7. **Sender IDs must be approved.** `config.sms.senderId` must be one of the project's approved sender IDs or the
   send is refused with `403`. Leave it out to send from the default name ("TS Alert").
8. **Buying credits and requesting sender IDs happen in the dashboard** (project → **Push** tab), not through the
   API. If the user needs either, tell them to do it there.
9. **`callbackUrl` must be on the project's callback URLs** (same scheme, host and port), or the send returns `400`.
10. **Handle `429`.** Honour `Retry-After` for the per-minute limit; the daily recipient limit resets at 00:00 UTC.
11. **Use a unique `pusherId` per send.** It's how you cancel a send and find its SMS in the log.
12. **Manage topic subscriptions through the API on Techup Studio's sender.** Topics there are per project
    (`news` becomes `p<projectId>_news` in Firebase); on-device `subscribeToTopic` would use the plain name and never
    get this project's sends. See [topics.md](topics.md).
13. **Ringing a phone for a call is its own send.** iPhone: `config.mobile.voip: true` to the device's PushKit VoIP
    token (not its FCM token, not a topic), and the project's sender settings need an Apple push key. Android:
    `config.mobile.data_only: true` with `android.priority: "high"`. `config` applies to the whole request, so send
    iPhones and Android devices separately. See [send.md](send.md#incoming-calls).

## Which endpoint

| You want to | Call | Reference |
|---|---|---|
| Send email, SMS or push | `POST /api/push/send` | [send.md](send.md) |
| Ring a phone for an incoming call | `POST /api/push/send` with `config.mobile.voip` or `data_only` | [send.md](send.md#incoming-calls) |
| Put device tokens on a topic or take them off | `POST /api/push/mobile/topics/subscriptions` | [topics.md](topics.md) |
| Stop a send still in progress | `POST /api/push/cancel/{pusherId}` | [status-and-log.md](status-and-log.md) |
| Get delivery results as they happen | `callbackUrl` on the send | [status-and-log.md](status-and-log.md#delivery-callbacks) |
| See SMS status (Queued, Sent, Failed, Cancelled) | `GET /api/push/messages` | [status-and-log.md](status-and-log.md#sms-message-log) |
| Check credits, limits, approved sender IDs | `GET /api/push/account` | [limits-credits-sender-ids.md](limits-credits-sender-ids.md) |
| See credit history (top-ups, charges, refunds) | `GET /api/push/transactions` | [limits-credits-sender-ids.md](limits-credits-sender-ids.md#credit-history) |
| See credit purchases made in the dashboard | `GET /api/push/orders` | [limits-credits-sender-ids.md](limits-credits-sender-ids.md#credit-purchases) |
| Handle an error status | — | [errors.md](errors.md) |

## Minimal send

```bash
curl -X POST 'https://cms.techupstudio.com/api/push/send?projectId=YOUR_PROJECT_ID' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{
    "pusherId": "order-1042-shipped",
    "recipients": [ { "channel": "Sms", "to": "+233550000001" } ],
    "message": {
      "titleTemplate": { "template": "Order shipped", "lookup": false },
      "bodyTemplate": { "template": "Hi {name}, order {order} is on its way.", "lookup": false,
                        "args": { "name": "Ama", "order": "1042" } }
    }
  }'
```

Response (`202`):

```json
{ "message": "Push queued",
  "data": { "pusherId": "order-1042-shipped", "campaignId": "…", "recipients": 1,
            "smsRecipients": 1, "smsSegments": 1, "creditsCharged": 1, "creditBalance": 249 } }
```

## Integration checklist

1. Store the project id and API key as backend secrets.
2. Call `GET /api/push/account` once to confirm `enabled: true`, see the limits, credits and `approvedSenderIds`.
3. Write one backend function that wraps `POST /api/push/send`, sets a unique `pusherId`, batches at 500 and maps
   errors as in [errors.md](errors.md).
4. If you need delivery results, add a callback endpoint on one of the project's callback URLs
   ([status-and-log.md](status-and-log.md#delivery-callbacks)).
5. For SMS through Techup Studio's senders, make sure the project has credits and, if you want your own name,
   an approved sender ID (both from the dashboard **Push** tab).

## Links

- Guide: https://platform.techupstudio.com/docs/guides/push
- API reference: https://platform.techupstudio.com/docs/api/push
- Templates: https://platform.techupstudio.com/docs/guides/templates
- Sender settings (own SMTP, SMS account, Firebase, Apple push key): https://platform.techupstudio.com/docs/guides/sender-config
- Callback URLs: https://platform.techupstudio.com/docs/guides/auth-config
- OpenAPI (live contract; use only `/api/push/*`): https://cms.techupstudio.com/swagger/v1/swagger.json
