# Upload callbacks

`callbackInfo` on `upload/base64`, `resize/image`, `resize/base64` (JSON), or `CallbackInfo.*` form fields on
`upload/file` and `resize/file`. Not available on pre-signed uploads. Optional: leave it out for no callback.

| Field | Notes |
|---|---|
| `url` | `https` only, host must resolve to public addresses (no localhost, private or internal networks), no user:pass. |
| `method` | `POST` (default), `PUT`, `PATCH` send a JSON body. `GET`/`DELETE` send no body: use `POST`. |
| `headersJson` | JSON object of strings as text, e.g. `"{\"X-Webhook-Secret\":\"…\"}"`. Max 20 headers, names ≤ 100 chars, values ≤ 4096 chars, no line breaks. Not allowed: `Host`, `Content-Length`, `Content-Type`, `Transfer-Encoding`, `Connection`, `Keep-Alive`, `Upgrade`, `TE`, `Trailer`, `Expect`, `Cookie`, `Forwarded`, `X-Forwarded-*`, `X-Real-IP`, `Proxy-*`. |
| `data` | Your context, ≤ 65,536 characters. Parsed and sent as an object when it's a JSON object, else as a string. |
| `cookiesJson` | Ignored: cookies are never sent. |

The callback is validated **before** anything is stored. A bad one → `400` with a message starting `CallbackInfo.`
(e.g. `CallbackInfo.Url: …`, `CallbackInfo.Method must be GET, POST, PUT, PATCH or DELETE.`) and nothing uploaded.

## What you receive

PascalCase JSON:

```json
{
  "Data": { "postId": "42" },
  "UploadResult": {
    "BucketId": "PROJECT_ID",
    "FolderName": "avatars",
    "FileName": "USER_ID_9c41….jpg",
    "Extension": "jpg",
    "FullUrl": { "S3DownloadUrl": "/avatars/USER_ID_9c41….jpg", "ApiDownloadUrl": "/file/download?b=PROJECT_ID&f=avatars&i=USER_ID_9c41….jpg" },
    "ThumbnailUrls": [ { "Name": "…", "Width": 128, "Height": -1, "S3DownloadUrl": "…", "ApiDownloadUrl": "…" } ]
  }
}
```

## Delivery

- Sent once, after the upload and thumbnails, while the upload request waits (timeout 30 s). No retries; redirects
  aren't followed.
- The upload response has `callbackStatusCode` (your HTTP status, `null` if not delivered).
- Delivery failure doesn't fail the upload: `200` with `errors: [{ "message": "Callback request failed", … }]`.
- **The project's own callback URLs** (Auth settings → Callback URLs; same scheme, host and port) also get the
  uploading user's `Authorization: Bearer <token>` (unless `headersJson` sets `Authorization`), and a `2xx` JSON answer up
  to 64 KB is returned in `callbackResponse`. Other URLs: status only, `callbackResponse: null`.

## Handler pattern

```ts
// POST /api/media/uploaded on your backend
export async function POST(req: Request) {
  if (req.headers.get('x-webhook-secret') !== process.env.MEDIA_WEBHOOK_SECRET) return new Response('Forbidden', { status: 403 });
  const { Data, UploadResult } = await req.json();
  await attachToPost(Data.postId, UploadResult.FolderName, UploadResult.FileName); // idempotent
  return Response.json({ ok: true }); // answer fast
}
```

Because the upload response already has the same result, a callback is mainly useful when the client that uploaded
may go away before your backend records the file.
