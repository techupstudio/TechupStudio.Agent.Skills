# Errors and limits

Responses are `{ "message", "data", "errors" }`. Auth failures look like
`{"status":false,"code":401,"message":"No valid authorization header found.","data":{},"errors":null}`, and a body
failing schema validation (e.g. a JSON `thumbnailRequests` entry without `folderName`) may come back as a validation
problem (`title` plus `errors` per field). Read `message`, else `title`. Branch on the status, not the text.

`200` can still carry `errors` (thumbnails that failed, `Callback request failed`). Check it.

## Status codes

| Status | Typical message | Fix |
|---|---|---|
| `400` | `Folder name '…' is not allowed…`, `File name '…' is not allowed…` | Letters, digits, single `/` between folders. |
| `400` | `Operation not allowed. You are not authorized to modify the file…` | `fileName` isn't the user's: drop it to upload a new file. |
| `400` | `Unsupported MIME type…`, `Unsupported file extension…`, `Invalid file type. Only JPEG and PNG files allowed`, `Invalid base64 image` | Use a supported type; base64 is PNG/JPEG only. |
| `400` | `Thumbnail generation for the provided file is not supported` | Thumbnails only for images/videos. On uploads, the file **was stored**. |
| `400` | `CallbackInfo.…` | Fix the callback ([callbacks.md](callbacks.md)); nothing was stored. |
| `400` | `Expiry must be between 1 minute and 7 days (10080 minutes)` | Set `expireInMinutes` 1–10080. |
| `400` | `The specified bucket does not exist` | The project has no files yet (`file/url`, `resize/image`). Upload first. |
| `400` | `Could not upload image` / `Could not generate pre-signed url` | Storage refused; retry later. |
| `401` | `Missing or invalid ApiKey header.` | Send `apiKey`. |
| `401` | `No valid authorization header found.`, `JWT verification failed. Please sign in again`, `Invalid authorization` (refresh token), `Missing claims` | Send the user's current access token from the same project; refresh it if expired. |
| `403` | `You are not authorized to access this bucket` / `Not allowed` | Another project's `bucketId` on `file/url`; key gives no project on `server/file/remove`. |
| `404` | `Api key is invalid` | Wrong key. |
| `404` | `File not found` | Link to a file that doesn't exist (deleted or wrong name). |
| `416` | `Requested range is not satisfiable` | Range past the end of the file. |
| `424` | `Could not initialize bucket`, `Could not upload file`, `Something went wrong. Please try again` | Storage unavailable: retry with backoff. |

## Limits

| What | Limit |
|---|---|
| One request to the API (multipart or JSON) | 30,000,000 bytes (~28.6 MB) total; bigger → pre-signed upload |
| Pre-signed URL lifetime | 1 minute – 7 days |
| Folder / file name | 512 characters |
| Thumbnail source | 1 GB; 2 minutes per thumbnail |
| Callback | 20 headers, 65,536 characters of `data`, 30 s, one attempt; answer passed back ≤ 64 KB |

## Retry policy

- Retry `424`, `5xx` and network errors with backoff (2 s, 4 s, 8 s). Uploads with a generated name create a new file
  on every attempt; delete the extra if an earlier attempt turns out to have worked.
- Never retry `400`, `401`, `403`, `404` unchanged.
- For thumbnails listed in `errors`, retry just those sizes with `POST /api/MediaService/resize/image`.
