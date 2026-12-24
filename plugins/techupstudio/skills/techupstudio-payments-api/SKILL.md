---
name: techupstudio-payments-api
description: Integrate an app's backend with the hosted Techup Studio Payments API at https://payments.techupstudio.com. Covers the apiKey/projectId headers, the Bank → Settlement → Payment setup order, receiving money (Hubtel hosted checkout, direct mobile money prompts, Paystack card/bank, cash), payouts from the project balance, payment statuses, callbacks and status checks, refunds, account-name lookup, Ghana Card and Voter ID checks, settlement accounts, direct debit mandates (OTP, USSD, Paystack card checkout), managed subscriptions (schedules, retries, pause/resume/reapprove, events), the ledger and balance, payment settings, limits and fees, and error handling. Use when the user mentions Techup Studio payments, TechupStudio Payments API, payments.techupstudio.com, mobile money, MoMo, MTN MoMo, Telecel Cash, AirtelTigo Money, Hubtel, Paystack, checkout, collect payment, payout, withdrawal, send money, settlement, settlement account, account verification, ID verification, Ghana Card, Voter ID, KYC, bank code, refund, payment callback or webhook, direct debit, mandate, recurring payment, subscription, ledger, balance or payment fees.
---

# Techup Studio Payments API

Hosted payments for apps on the Techup Studio platform, for Ghana (GHS). Your backend calls the API; you don't run it.

- Base URL: `https://payments.techupstudio.com`
- Live contract (source of truth for paths and fields): `https://payments.techupstudio.com/swagger/v1/swagger.json`
- Guides: `https://platform.techupstudio.com/docs/guides/<slug>` with slugs `payments`, `settlements`,
  `payment-config`, `recurring-payments`
- API reference: `https://platform.techupstudio.com/docs/api/payments`
- Dashboard (API key, project ID, settlement IDs, payment settings): `https://platform.techupstudio.com/dashboard`

If anything here disagrees with the live swagger, the swagger wins. Fetch it when you need an exact field name.

## Headers

| Header / parameter | When | Notes |
|---|---|---|
| `apiKey: <project API key>` | every call | Missing → `401`. Unknown key → `404 Api key is invalid`. |
| `projectId: <project ID>` | every call except `GET /api/Bank*` | Send it everywhere; it's harmless on the bank list. |
| `?userId=<end user id>` (query) | `POST /api/Payment/initiate`, `/api/Payment/mandate/initiate`, `/api/Payment/subscription/initiate` | Your end user's ID (e.g. their Techup Auth user ID). Saved as `creatorId`; not checked against a token. |

No `Authorization: Bearer` token is needed. Request and response JSON is camelCase with enums as names
(`"Hubtel"`, `"Pending"`). Callbacks you receive are PascalCase with enums as numbers.

## Setup order: Bank → Settlement → Payment

1. Get the `apiKey` and `projectId` from the dashboard. Store the key as a server-only secret (`TECHUP_PAYMENTS_API_KEY`).
2. Pick a `settlementId` (every payment needs one):
   - Receive via Hubtel: the **default Hubtel settlement ID** on the dashboard (Payments → Settlements tab). Ask the
     user to copy it into config, e.g. `TECHUP_HUBTEL_SETTLEMENT_ID`. Don't create one.
   - Receive via Paystack, or pay out: one of the project's own settlement accounts. Find the bank code
     (`GET /api/Bank`), check the account name (`POST /api/Settlement/verify`), create it (`POST /api/Settlement`).
3. For payouts, add the calling server's public IP (or browser origin host) to *Allowed domains* in the dashboard.
4. Initiate payments with a `callback`, then confirm results with the status endpoint.

## Non-negotiable rules

1. **The primary key and secret keys stay on your server.** Never put them in browser JavaScript, a mobile bundle, a
   public env var (`NEXT_PUBLIC_*`, `VITE_*`, `EXPO_PUBLIC_*`) or git. Browsers and apps call your backend; your
   backend calls Payments. An app that must start payments itself gets its own **publishable** key (dashboard → API
   keys) with only `payments:collections:create` (plus e.g. `payments:fees:read`, `payments:banks:read`). It can't
   send money, refund or read payments, so status checks, callbacks and payouts stay on your backend.
   A `403` saying "This API key lacks the permission …" means the key is limited: ask the user to add that
   permission to the key on the dashboard's API keys page; don't work around it.
2. **There is no test mode.** New projects start with payments not enabled: until Techup Studio enables them, new
   payments, payouts, mandates, subscriptions, account checks and ID checks return
   `403` "Payments are not enabled for this project yet. Contact support@techupstudio.com." Tell the user to contact
   support; don't retry or work around it. Status checks, callbacks and refunds of existing payments keep working.
   Once enabled, every payment, prompt, mandate and payout is real money: test with your own wallet or card and
   amounts like `1.00`, and cancel test mandates/subscriptions.
3. **Every initiate sends a `callback`** with at least `url` and `method: "POST"`. Put a secret in
   `callback.headers` and the reference in the URL path. Callbacks aren't signed. The URL must be `https` on a host
   in the project's callback URLs (dashboard → *Authentication*), or the request gets `400`
   ([details](status-and-callbacks.md#which-callback-urls-are-accepted)).
4. **A callback or redirect is a signal, not proof.** Check your header, then `GET /api/Payment/status/{reference}`
   (or the mandate/subscription GET) and fulfil from that response. Never fulfil from `redirectUrl` query params or
   from the initiate response.
5. **`reference` is your idempotency key**, unique per project. A repeat returns `409` with the existing payment in
   `data`: treat it as the same payment unless the message says amount/provider/channel differ. A Receive whose
   attempts all `Failed`/`Cancelled` can be retried with the same reference (`attempt` + 1). **Sends never retry**:
   new payout, new reference, and only once the first is `Failed`. A `Pending` payout can still complete.
6. **Send the browser to `actionUrl`**, never to `payment.checkout`. For mobile money prompts, direct debit and
   payouts `actionUrl` is the status URL: show "waiting" and wait for the callback.
7. **Don't start a second charge while one is `Processing`.** A Hubtel MoMo prompt can stay `Processing` for about
   30 minutes before it turns `Failed`.
8. **Read `verificationType`** for mandates and subscriptions (`Otp`, `Ussd`, `Checkout`). Never guess from the network.
9. **Make callback handlers idempotent** and answer `2xx` fast; the same notification can arrive more than once.
10. **Ledger amounts are signed** (debits negative). Show the absolute value with one sign.

## Which endpoint do I need?

| The app wants to... | Use | Read |
|---|---|---|
| Take a payment through a hosted checkout | `POST /api/Payment/initiate` (`Hubtel` + `Provider`) | [receive-and-send.md](receive-and-send.md) |
| Prompt a MoMo wallet directly (no page) | `initiate` with `Hubtel` + `MobileMoney` + payee wallet | [receive-and-send.md](receive-and-send.md) |
| Take a card / bank / USSD payment via Paystack | `initiate` with `Paystack` | [receive-and-send.md](receive-and-send.md) |
| Record cash and mark it paid | `initiate` with `TSPay` + `Cash`, then `PATCH /api/Payment/update/{reference}` | [receive-and-send.md](receive-and-send.md) |
| Pay out / withdraw the balance | `initiate` with `type: Send` | [receive-and-send.md](receive-and-send.md) |
| Move balance to another of your projects | `initiate` with `TSPay` + `Wallet` + `type: Send` | [receive-and-send.md](receive-and-send.md#transfers-to-another-project) |
| Cancel a pending payment or refund a paid one | `PATCH /api/Payment/cancel/{reference}` | [receive-and-send.md](receive-and-send.md) |
| Know when a payment finishes | `callback` + `GET /api/Payment/status/{reference}` | [status-and-callbacks.md](status-and-callbacks.md) |
| List or read payments | `GET /api/Payment`, `GET /api/Payment/{reference}` | [status-and-callbacks.md](status-and-callbacks.md) |
| Find a bank or MoMo network code | `GET /api/Bank` | [settlements-and-banks.md](settlements-and-banks.md) |
| Show the name on an account or wallet | `POST /api/Settlement/verify` | [settlements-and-banks.md](settlements-and-banks.md) |
| Check a person's Ghana Card or Voter ID | `POST /api/Verification/id` (off until Techup Studio turns it on) | [identity-verification.md](identity-verification.md) |
| Add, list, fix or delete settlement accounts | `/api/Settlement` | [settlements-and-banks.md](settlements-and-banks.md) |
| Charge a customer again without a prompt, any amount | mandate + `initiate` with `DirectDebit` | [mandates.md](mandates.md) |
| Fixed amount on a schedule | `POST /api/Payment/subscription/initiate` | [subscriptions.md](subscriptions.md) |
| Show balance, history, totals | `GET /api/Ledger/Balance`, `/api/Ledger`, `/api/Ledger/Analytics` | [ledger-and-balance.md](ledger-and-balance.md) |
| Preview fees, understand limits and settings | `POST /api/Payment/fees`, dashboard settings | [config-limits-fees.md](config-limits-fees.md) |
| Handle 400/403/404/409/429/5xx | | [errors.md](errors.md) |

## Before you write code

Ask the user (or check their config) for:

- The **API key** (server-only secret: the primary key, or a secret key with the Payments permissions the backend
  uses) and **project ID**.
- The **default Hubtel settlement ID** if they receive via Hubtel, and their own settlement IDs for Paystack or payouts.
- Which **flows** they need (checkout, MoMo prompt, payouts, mandates, subscriptions) and the **public HTTPS URL**
  where callbacks will land. `localhost` can't receive callbacks; use a tunnel in development.
- For payouts: the server's **public outbound IP**, to add to *Allowed domains*, and the *Max single send* limit.

## Minimal server helper (Node / TypeScript)

```ts
// lib/techup-payments.ts (server only)
const PAYMENTS_BASE_URL = 'https://payments.techupstudio.com';

export class PaymentsApiError extends Error {
  constructor(public status: number, message: string, public data?: unknown) { super(message); }
}

export async function paymentsCall<T>(method: 'GET' | 'POST' | 'PATCH' | 'DELETE', path: string, body?: unknown): Promise<T> {
  const res = await fetch(new URL(path, PAYMENTS_BASE_URL), {
    method,
    headers: {
      apiKey: process.env.TECHUP_PAYMENTS_API_KEY!,
      projectId: process.env.TECHUP_PROJECT_ID!,
      'Content-Type': 'application/json',
      Accept: 'application/json',
    },
    body: body == null ? undefined : JSON.stringify(body),
    cache: 'no-store',
  });
  const env = await res.json().catch(() => ({}));
  // 409 on initiate carries the existing payment in data: callers decide whether that's success.
  if (!res.ok || env.status === false) throw new PaymentsApiError(res.status, env.message || 'Request failed', env.data);
  return env.data as T;
}
// paymentsCall('POST', `/api/Payment/initiate?userId=${encodeURIComponent(userId)}`, body)
```

## Reference files

- [receive-and-send.md](receive-and-send.md): initiate for every provider/channel, payee details, payouts, split funding, duplicates, attempts, cancel and refund, cash.
- [status-and-callbacks.md](status-and-callbacks.md): statuses and their numbers, callback object and body, handler pattern, status checks, redirectUrl, listing payments.
- [settlements-and-banks.md](settlements-and-banks.md): which settlement ID to use, bank codes, account-name lookup, create/list/delete, partial provider failures.
- [identity-verification.md](identity-verification.md): Ghana Card and Voter ID checks, `isValid` and `score`, errors, who may call it.
- [mandates.md](mandates.md): direct debit mandates, approval (OTP/USSD/card checkout), charging, ended mandates, cancel/reactivate, mandate callbacks.
- [subscriptions.md](subscriptions.md): subscription request, schedule, statuses, retries, pause/resume/reapprove/cancel, events, Paystack card subscriptions.
- [ledger-and-balance.md](ledger-and-balance.md): balance, ledger entries, signed amounts, transaction types, analytics.
- [config-limits-fees.md](config-limits-fees.md): payment settings, allowed domains, limits, related projects, fees and the fee preview.
- [errors.md](errors.md): response envelope, status codes per endpoint, common messages and fixes.
