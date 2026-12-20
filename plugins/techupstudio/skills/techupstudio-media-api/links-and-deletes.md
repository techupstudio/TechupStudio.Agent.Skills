# Links and deletes

## Links

```
https://media.techupstudio.com/api/MediaService/file/download?b=<projectId>&f=<folderName>&i=<fileName>
```

= `https://media.techupstudio.com/api/MediaService` + `fullUrl.apiDownloadUrl` (or a thumbnail's `apiDownloadUrl`).

- **No credentials.** Anyone with the link can open it, for as long as the file exists. Use it directly in `<img>`,
  `<video>`, `<a>`, or an app's image component. CORS allows any origin.
- **Shown inline:** images (PNG, JPEG, GIF, WebP, BMP, TIFF, HEIC/HEIF, AVIF), all audio and video, PDF, plain text and
  CSV. **Downloaded** (`Content-Disposition: attachment`, sandboxed): everything else. HTML, SVG, XML and JavaScript are
  always sent as `application/octet-stream`, so SVGs from these links don't render in `<img>`. Every file has
  `X-Content-Type-Options: nosniff`.
- **Ranges:** one byte range (`Range: bytes=0-1023`, `bytes=1024-`, `bytes=-500`) → `206 Partial Content`, so video
  seeking works; several ranges get the whole file. A range past the end → `416`.
- `ETag` and `Last-Modified` are set.
- Missing file → `404 File not found`.

Store `folderName` and `fileName` rather than the full link, and build the link when you render, so a base URL change
is one edit.

### Rebuild a link

`POST /api/MediaService/file/url` (key + user token):

```json
{ "folderName": "avatars", "fileName": "USER_ID_9c41….jpg" }
```

Returns `data: { "s3DownloadUrl", "apiDownloadUrl" }`. It doesn't check that the file exists. A `bucketId` other than
your project → `403 You are not authorized to access this bucket`. A project with no uploads yet →
`400 The specified bucket does not exist`. Building the link yourself (above) is equivalent and needs no call.

## Delete

| Call | Credentials | Can delete | Success |
|---|---|---|---|
| `DELETE /api/MediaService/file/remove?f=<folder>&i=<fileName>` | key + user token | only files whose name starts with that user's prefix (`400` otherwise) | `204 No Content` (no body) |
| `DELETE /api/MediaService/server/file/remove?f=<folder>&i=<fileName>` | key only | any file in the project | `200`, also when the file wasn't there |

```bash
curl -X DELETE 'https://media.techupstudio.com/api/MediaService/server/file/remove?f=avatars&i=USER_ID_9c41….jpg' \
  -H 'apiKey: YOUR_API_KEY'
```

- Use the server delete for moderation, expiry jobs, account deletion and rejected uploads.
- `server/file/remove` → `403 Not allowed` if the key gives no project; `424` if storage failed (retry).
- Thumbnails are separate files: delete each (`folderName` from your thumbnail request, `name` from `thumbnailUrls`).
- URL-encode `f` and `i` (folders contain `/`).
