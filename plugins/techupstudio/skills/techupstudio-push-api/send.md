# Sending: `POST /api/push/send`

```
POST https://cms.techupstudio.com/api/push/send?projectId=YOUR_PROJECT_ID
apiKey: YOUR_API_KEY
Content-Type: application/json
```

Returns `202` once the message is queued. Delivery happens afterwards. See [errors.md](errors.md) for every other status.

## Request body

| Field | Required | Notes |
|---|---|---|
| `recipients` | yes | 1 to 500 items: `{ "channel": "Email" \| "Sms" \| "Mobile", "to": "…" }`. `to` is 1-1,024 characters. |
| `message.titleTemplate` | yes | Email subject or push title. See [Templates](#templates). |
| `message.bodyTemplate` | yes | Email body, SMS text or push body. |
| `pusherId` | no | Your id for this send. Pattern `[A-Za-z0-9_.:-]{1,100}`. Generated if empty. Used to cancel and to find its SMS. |
| `campaignId` | no | Up to 100 characters. Groups sends; emails unsubscribed from a campaign are skipped. Generated if empty. |
| `callbackUrl` | no | Delivery results are POSTed here. Must match one of the project's callback URLs (scheme, host and port). See [status-and-log.md](status-and-log.md#delivery-callbacks). |
| `config.email` | no | `cc`, `bcc` (string arrays, at most 10 together, counted as recipients), `isBodyHtml` (default `false`). |
| `config.sms` | no | `senderId`: one of the project's approved sender IDs (max 11 characters). See [limits-credits-sender-ids.md](limits-credits-sender-ids.md#sender-ids). |
| `config.mobile` | no | FCM options: `data` (string map), `android`, `apns`. See [Mobile push](#mobile-push). For calls, `voip` or `data_only`: see [Incoming calls](#incoming-calls). |

You can't pick the sender (SMTP account, SMS account, Firebase project). It's always the project's sender settings,
or Techup Studio's default sender when the project hasn't set its own.

### What `to` means per channel

| Channel | `to` |
|---|---|
| `Email` | An email address. |
| `Sms` | A phone number in international format, e.g. `+233550000001`. |
| `Mobile` | An FCM device registration token, or `/topics/<name>` for a topic (see [topics.md](topics.md) for subscribing tokens and naming). With `config.mobile.voip: true`, the iPhone's PushKit VoIP token instead. |

One request can mix channels. The same message is sent to each recipient using that channel's text.

## Templates

`titleTemplate` and `bodyTemplate` have the same shape:

| Field | Notes |
|---|---|
| `template` | A template id, or the text itself. 1-5000 characters. |
| `lookup` | `true` (default): `template` is a template id. `false`: `template` is the text. |
| `args` | String map for placeholders, e.g. `{ "name": "Ama" }` fills `{name}`. |
| `identifier` | Placeholder delimiters, split in half. Default `{}` means `{name}`. Use e.g. `[[]]` for `[[name]]`. |

- Placeholders use single braces by default: `{name}`. `{{name}}` leaves stray braces in the message.
- Each template takes its own `args`. Put the title's values on `titleTemplate` and the body's on `bodyTemplate`.
- Template ids can be the project's own templates (created on the dashboard **Templates** tab) or Techup Studio's.
  A template that belongs to another project returns `403`.
- A template has separate email, SMS and push text. Each recipient gets the version for its channel. A template
  without SMS text, used with an `Sms` recipient, returns `400`.
- **An id that doesn't exist is sent as literal text.** If you mean literal text, say so with `"lookup": false`; if
  you mean a template, check the id exists before going live.

## Examples

### SMS from an approved sender ID, using a template

```bash
curl -X POST 'https://cms.techupstudio.com/api/push/send?projectId=YOUR_PROJECT_ID' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{
    "pusherId": "order-1042",
    "recipients": [ { "channel": "Sms", "to": "+233550000001" } ],
    "message": {
      "titleTemplate": { "template": "Your order", "lookup": false },
      "bodyTemplate": { "template": "acme_order_shipped", "args": { "name": "Ama", "order": "1042" } }
    },
    "config": { "sms": { "senderId": "ACME" } }
  }'
```

### HTML email with a copy

```bash
curl -X POST 'https://cms.techupstudio.com/api/push/send?projectId=YOUR_PROJECT_ID' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{
    "pusherId": "invoice-88",
    "callbackUrl": "https://acme.com/hooks/push?send=invoice-88",
    "recipients": [ { "channel": "Email", "to": "ama@example.com" } ],
    "message": {
      "titleTemplate": { "template": "Invoice {number}", "lookup": false, "args": { "number": "88" } },
      "bodyTemplate": { "template": "<p>Hi {name}, your invoice is attached to your account.</p>",
                        "lookup": false, "args": { "name": "Ama" } }
    },
    "config": { "email": { "isBodyHtml": true, "bcc": ["records@acme.com"] } }
  }'
```

cc/bcc addresses are added to every email in the request and count towards the daily recipient limit.

### Mobile push

```bash
curl -X POST 'https://cms.techupstudio.com/api/push/send?projectId=YOUR_PROJECT_ID' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{
    "pusherId": "chat-msg-5531",
    "recipients": [
      { "channel": "Mobile", "to": "fcm-device-token-from-your-app" },
      { "channel": "Mobile", "to": "/topics/promotions" }
    ],
    "message": {
      "titleTemplate": { "template": "New message", "lookup": false },
      "bodyTemplate": { "template": "Kofi: are you coming?", "lookup": false }
    },
    "config": {
      "mobile": {
        "data": { "screen": "chat", "chatId": "5531" },
        "android": { "priority": "high", "notification": { "channel_id": "chat", "sound": "default" } },
        "apns": { "payload": { "aps": { "sound": "default", "badge": 1 } } }
      }
    }
  }'
```

## Mobile push

- Pushes go through Firebase Cloud Messaging (FCM). The device tokens must come from the Firebase project set up in
  the project's sender settings (dashboard **Sender Config** tab, Firebase service account). Without it, mobile
  pushes are not sent.
- `config.mobile` follows the FCM v1 message fields: `data` (string values only), `android` (`priority`, `ttl`,
  `collapse_key`, `notification.channel_id`, `notification.sound`, `notification.image`, …) and `apns` (`headers`,
  `payload.aps`, …). The title and body always come from `message`.
- Mobile pushes are not in the SMS message log. Use `callbackUrl` to learn whether each one was accepted by FCM.

## Incoming calls

For apps with voice or video calls. A call has to wake the app so it can show its own ringing screen, which an
ordinary notification can't do. `config` applies to every recipient in the request, so send iPhones and Android
devices in separate requests.

### iPhone: VoIP push

```bash
curl -X POST 'https://cms.techupstudio.com/api/push/send?projectId=YOUR_PROJECT_ID' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{
    "pusherId": "call-cal_81-ring",
    "callbackUrl": "https://acme.com/hooks/push?send=call-cal_81-ring",
    "recipients": [ { "channel": "Mobile", "to": "pushkit-voip-token-from-the-iphone" } ],
    "message": {
      "titleTemplate": { "template": "Ama", "lookup": false },
      "bodyTemplate": { "template": "Voice call", "lookup": false }
    },
    "config": { "mobile": { "voip": true, "data": { "kind": "call_ring", "callId": "cal_81", "caller": "Ama" } } }
  }'
```

- `to` is the **PushKit VoIP token** the app gets from `PKPushRegistry` (hex). It isn't the FCM token, and topics
  don't work for VoIP pushes. Store it on your backend next to the user's FCM token.
- The project's sender settings need an **Apple push key** (dashboard **Sender Config** tab → Incoming calls on
  iPhone: key ID, team ID, bundle ID and the `.p8` file; "Development builds" only for apps run from Xcode). Without
  one, VoIP pushes fail (callback `Failed`). Techup Studio's default sender has no Apple key, so a project that rings
  iPhones needs its own sender settings.
- The app's PushKit handler receives your `data` as top-level keys, plus `title` and `body` from `message` (unless
  `data` sets them) and an empty `aps`. iOS requires the app to report a new call to CallKit for every VoIP push it
  gets, or iOS stops delivering them to the app.
- `android`, `apns` and `data_only` are ignored on a VoIP push. `data` values are strings.
- A ring is delivered right away or not at all: if the phone is offline it won't ring later. Send a normal push
  (missed call) afterwards if you need one.
- The callback's `Successful` means Apple accepted the push.

### Android: data-only push

```json
"config": { "mobile": { "data_only": true, "data": { "kind": "call_ring", "callId": "cal_81", "caller": "Ama" },
                        "android": { "priority": "high", "ttl": "30s" } } }
```

- Goes through Firebase to the FCM token like any mobile push, but with no notification for the phone to show: the
  app's messaging service gets `data` (not `title`/`body`) and shows its own incoming-call screen.
- Set `android.priority: "high"`, or Android may hold it back until the phone wakes up. A short `ttl` stops a stale
  ring arriving after the call is over.
- On an iPhone FCM token a data-only push doesn't ring; use the VoIP push above.

## Response

```json
{
  "message": "Push queued",
  "data": {
    "pusherId": "order-1042",
    "campaignId": "4f1c…",
    "recipients": 1,
    "smsRecipients": 1,
    "smsSegments": 1,
    "creditsCharged": 1,
    "creditBalance": 249
  }
}
```

- `pusherId` is your id (or the generated one). Store it.
- `smsSegments` is the segment count of one SMS; `creditsCharged` = `smsSegments` × `smsRecipients`, or `0` when the
  project sends SMS through its own SMS account.
- `creditBalance` is the balance after this send.

## Backend wrapper (Node.js)

```js
// Server-side only. Never ship TECHUP_PUSH_API_KEY to a browser or mobile app.
const BASE = 'https://cms.techupstudio.com';

export async function sendPush(body) {
  const url = `${BASE}/api/push/send?projectId=${encodeURIComponent(process.env.TECHUP_PROJECT_ID)}`;
  const res = await fetch(url, {
    method: 'POST',
    headers: { apiKey: process.env.TECHUP_PUSH_API_KEY, 'Content-Type': 'application/json' },
    body: JSON.stringify(body),
  });
  const json = await res.json().catch(() => ({}));
  if (res.status === 202) return json.data;
  const err = new Error(json.message || `Push API ${res.status}`);
  err.status = res.status;
  err.retryAfter = Number(res.headers.get('retry-after')) || undefined;
  throw err;
}

// Batches of 500, one pusherId per batch.
export async function sendToMany(baseId, recipients, message, config) {
  const results = [];
  for (let i = 0; i < recipients.length; i += 500) {
    const pusherId = `${baseId}-${i / 500 + 1}`;
    results.push(await sendPush({ pusherId, recipients: recipients.slice(i, i + 500), message, config }));
  }
  return results;
}
```

## Backend wrapper (Python)

```python
import os, requests

BASE = "https://cms.techupstudio.com"

def send_push(body: dict) -> dict:
    res = requests.post(
        f"{BASE}/api/push/send",
        params={"projectId": os.environ["TECHUP_PROJECT_ID"]},
        headers={"apiKey": os.environ["TECHUP_PUSH_API_KEY"]},
        json=body,
        timeout=15,
    )
    if res.status_code == 202:
        return res.json()["data"]
    raise RuntimeError(f"Push API {res.status_code}: {res.json().get('message', res.text)}")
```

Map the error statuses as described in [errors.md](errors.md).
