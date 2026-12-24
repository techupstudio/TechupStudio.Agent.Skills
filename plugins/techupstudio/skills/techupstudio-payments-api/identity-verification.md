# ID checks (Ghana Card and Voter ID)

Public guide: `https://platform.techupstudio.com/docs/guides/settlements#id-checks`.

> **Coming with the next Payments release.** Don't build on it until the user confirms it's live.

`POST /api/Verification/id` checks a person's details against the national registry for their Ghana Card or Voter
ID. Use it for know-your-customer checks before payouts, onboarding sellers, and similar.

- **Off by default.** Techup Studio turns it on per project. Until then every call returns `403` "ID verification
  is not enabled for this project. Contact support@techupstudio.com." Ask the user to contact support; don't retry.
- **Server only.** Call it from your backend with the primary key or a secret key that has the `payments:identity:verify`
  permission ("Verify IDs"). Never from a browser or app, and never with a publishable key: the details are personal data.
- Free for now.

## Request

```bash
curl -X POST 'https://payments.techupstudio.com/api/Verification/id' \
  -H "apiKey: $TECHUP_PAYMENTS_API_KEY" \
  -H "projectId: $TECHUP_PROJECT_ID" \
  -H 'Content-Type: application/json' \
  -d '{
    "idType": "GhanaCard",
    "idNumber": "GHA-123456789-0",
    "surname": "Mensah",
    "otherNames": "Ama Serwaa",
    "gender": "female",
    "dateOfBirth": "1994-03-18"
  }'
```

| Field | Rules |
|---|---|
| `idType` | `GhanaCard` or `VoterId`. |
| `idNumber` | As printed. Ghana Card: `GHA-000000000-0`. Voter ID: 6–15 letters and digits. |
| `surname` | As printed on the card, 1–100 characters. |
| `otherNames` | As printed on the card, 1–100 characters. |
| `gender` | `male` or `female`. |
| `dateOfBirth` | `yyyy-MM-dd`, in the past. |

## Response

```json
{
  "message": "…",
  "data": { "idType": "GhanaCard", "isValid": true, "score": 100 }
}
```

- `isValid`: `true` only when every detail matches the registry.
- `score`: 0–100, how closely the names match. Useful to tell a typo (high score) from a different person.
- **A detail that doesn't match is still `200`**, with `isValid: false`. Don't treat `200` as a pass: read `isValid`.

## Errors

| Code | Cause | What to do |
|---|---|---|
| `400` | A field is missing or badly formatted (see the table above). | Fix the input; don't retry unchanged. |
| `403` | "ID verification is not enabled for this project…", or "Payments are not enabled for this project yet…". | Ask the user to contact support@techupstudio.com. |
| `403` | "This API key lacks the permission …" | Add *Verify IDs* to the key on the dashboard's API keys page. |
| `404` | "No ID record with that number". Old Voter ID cards (replaced by the 2020 card) also return `404`. | Ask the person to check the number, or to use their Ghana Card. |
| `503` | The registry is unavailable. | Try again later. |

## Good practice

- Ask the person for consent, and only send what you need. Don't log the request body.
- Store the result (`isValid`, `score`, when you checked), not a copy of the person's details.
- In .NET, `ITechupVerificationService.VerifyIdAsync(IdVerificationRequest)` (registered by `AddTechupPaymentSdk`)
  makes this call. Refusals come back as the `Result` code (`403`, `404`, `400`), not as exceptions.
