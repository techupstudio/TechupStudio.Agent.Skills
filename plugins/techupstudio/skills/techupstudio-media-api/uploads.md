# Uploads

All upload calls send `apiKey` and the user's `Authorization: Bearer` token. Responses are
`{ "message", "data", "errors" }`.

## Names

Every file is stored as `folderName/fileName`.

- `folderName` (required): your choice, e.g. `avatars`, `posts/2026`. Spaces and `-` become `_`; leading/trailing `/`
  are dropped. Empty, `.` or `..` segments, backslashes and control characters → `400`. Max 512 characters.
- `fileName` (optional): leave it out and the file is named `<userId>_<32 hex chars>.<ext>` (dashes in the user ID
  become `_`). Send it only to **replace** a file the same user uploaded earlier: it must start with that user's prefix,
  else `400 Operation not allowed. You are not authorized to modify the file…`. Take the name from an earlier response;
  don't build the prefix yourself. The extension is added when the name has none.
- The same name in the same folder overwrites the file (that's how "one avatar per user" works).

## Multipart upload

`POST /api/MediaService/upload/file`, `multipart/form-data`:

| Field | Required | Notes |
|---|---|---|
| `FormFile` | yes | The file. The part's `Content-Type` is stored and served back. Its file name gives the extension. |
| `FolderName` | yes | See above. |
| `FileName` | no | Only to replace the user's own file. |
| `MetadataJson` | no | JSON object of strings, stored with the file: `{"postId":"42"}`. |
| `ThumbnailRequestsJson` | no | JSON array as text, see [thumbnails.md](thumbnails.md). Only for `image/*`/`video/*`. |
| `CallbackInfo.Url`, `CallbackInfo.Method`, `CallbackInfo.HeadersJson`, `CallbackInfo.Data` | no | See [callbacks.md](callbacks.md). The swagger marks `.Url`/`.Method` required; that only applies when you send a callback. |

```bash
curl -X POST 'https://media.techupstudio.com/api/MediaService/upload/file' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Authorization: Bearer ACCESS_TOKEN' \
  -F 'FormFile=@photo.jpg;type=image/jpeg' \
  -F 'FolderName=avatars'
```

Response `200`:

```json
{
  "message": "File Uploaded Successfully",
  "data": {
    "bucketId": "PROJECT_ID",
    "folderName": "avatars",
    "fileName": "USER_ID_9c41d07e5b2a4f6e8d1c3b7a5e9f0d21.jpg",
    "extension": "jpg",
    "fullUrl": {
      "s3DownloadUrl": "/avatars/USER_ID_9c41d07e5b2a4f6e8d1c3b7a5e9f0d21.jpg",
      "apiDownloadUrl": "/file/download?b=PROJECT_ID&f=avatars&i=USER_ID_9c41d07e5b2a4f6e8d1c3b7a5e9f0d21.jpg"
    },
    "thumbnailUrls": [],
    "callbackResponse": null,
    "callbackStatusCode": null
  },
  "errors": null
}
```

- `fullUrl.apiDownloadUrl` is relative to `https://media.techupstudio.com/api/MediaService`.
- `fullUrl.s3DownloadUrl` is the storage path, not a link. Keep the whole `fullUrl` object if you'll ask for
  thumbnails later.

Forwarding a browser upload (Next.js route handler; same idea in any backend):

```ts
import { mediaCall, mediaLink } from '@/lib/techup-media';

export async function POST(req: Request) {
  const token = await getUserAccessToken(req); // your session
  const file = (await req.formData()).get('file');
  if (!(file instanceof File)) return Response.json({ message: 'No file' }, { status: 400 });
  const form = new FormData();
  form.append('FormFile', file, file.name); // keeps the browser's Content-Type
  form.append('FolderName', 'avatars');
  const data = await mediaCall<{ folderName: string; fileName: string; fullUrl: { apiDownloadUrl: string } }>('POST', '/upload/file', token, form);
  await saveAvatar(data.folderName, data.fileName); // your database
  return Response.json({ url: mediaLink(data.fullUrl.apiDownloadUrl) });
}
```

Validate type and size in your route before forwarding; the API accepts any type on this endpoint.

## Base64

`POST /api/MediaService/upload/base64`, JSON. **PNG and JPEG only** (detected from the data); a `data:image/...;base64,`
prefix is fine. Extension becomes `png` or `jpeg`.

```json
{
  "folderName": "avatars",
  "base64ImageString": "data:image/png;base64,iVBORw0KGgo…",
  "fileName": null,
  "metadataJson": "{\"source\":\"crop\"}",
  "thumbnailRequestsJson": "[{\"folderName\":\"avatars/small\",\"width\":128}]",
  "callbackInfo": null
}
```

Same response as multipart. Other types → `400 Invalid file type. Only JPEG and PNG files allowed`. Base64 adds about
a third to the size, and it counts toward the 30,000,000-byte request limit.

## Pre-signed uploads

For uploads straight from a browser or mobile app without any key in the app (the key never leaves your server), and
for files over ~28 MB.

1. Backend: `POST /api/MediaService/sign/url` with the user's token:

   ```json
   { "mimeType": "video/mp4", "folderName": "clips", "expireInMinutes": 15, "fileName": null }
   ```

   Response `data`:

   ```json
   {
     "url": "https://…amazonaws.com/clips/USER_ID_51e0….mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&…",
     "uploadResult": {
       "bucketId": "PROJECT_ID", "folderName": "clips", "fileName": "USER_ID_51e0….mp4", "extension": "mp4",
       "fullUrl": { "s3DownloadUrl": "/clips/USER_ID_51e0….mp4", "apiDownloadUrl": "/file/download?b=PROJECT_ID&f=clips&i=USER_ID_51e0….mp4" },
       "thumbnailUrls": []
     }
   }
   ```

2. Give `url` to the client. It uploads with `PUT` and exactly the same `Content-Type` (it is signed):

   ```ts
   await fetch(url, { method: 'PUT', headers: { 'Content-Type': 'video/mp4' }, body: file });
   ```

3. After a successful `PUT`, the file is at `uploadResult.fullUrl`. Save `folderName` and `fileName` (send them from
   step 1 to your database, then mark the record uploaded when the client reports success).

- `expireInMinutes` is required: 1–10080 (7 days); `0`/missing → `400 Expiry must be between 1 minute and 7 days`.
  Keep it short: the URL lets anyone upload to that name until it expires.
- `mimeType` must be a known type: JPEG, PNG, GIF, BMP, SVG, TIFF, WebP, HEIC/HEIF; MP3, WAV, OGG, MIDI, M4A, AAC;
  MP4, AVI, MOV, MKV, WebM, 3GP, M4V; PDF, Word, Excel, PowerPoint, ZIP, JSON, XML, TXT, HTML, CSS, CSV, JS; binary.
  Others → `400 Unsupported MIME type…` (lists them). Common aliases (`image/jpg`, `audio/mp3`, …) work.
- `fileName` works as in [Names](#names): only to replace the user's own file; it must not contain `/`.
- No thumbnails or callback. Call `POST /api/MediaService/resize/image` afterwards ([thumbnails.md](thumbnails.md#stored-files)).
