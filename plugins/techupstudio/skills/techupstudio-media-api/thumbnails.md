# Thumbnails

A thumbnail is a PNG at the size you ask for: a scaled image, or a frame from about 3 seconds into a video. Each is
stored as its own file with its own link. Key + user token on every call.

## Thumbnail request

```json
{ "folderName": "avatars/small", "width": 128, "height": null, "metadataJson": null }
```

- Set only `width` or only `height` to keep proportions; both → exactly that size (stretched if needed); neither → 240
  wide.
- `folderName`: always set it. It's required in the JSON calls (`resize/image`, `resize/base64`) and in every entry of
  `resize/file`; in `ThumbnailRequestsJson` on uploads a missing one means the original's folder.
- Identical requests in one list are made once. The same size of the same file in the same folder overwrites the
  earlier thumbnail.

Each result in `thumbnailUrls`:

```json
{
  "name": "USER_ID_9c41…_128x_1_thumbnail.png",
  "width": 128,
  "height": -1,
  "s3DownloadUrl": "/avatars/small/USER_ID_9c41…_128x_1_thumbnail.png",
  "apiDownloadUrl": "/file/download?b=PROJECT_ID&f=avatars/small&i=USER_ID_9c41…_128x_1_thumbnail.png"
}
```

`width`/`height` echo the request (`-1` = the side left out), not the measured size. Use `name`; don't build it.

## On upload

- Multipart `upload/file`: field `ThumbnailRequestsJson` = JSON array as text.
- `upload/base64`: `thumbnailRequestsJson` (string).

```bash
curl -X POST 'https://media.techupstudio.com/api/MediaService/upload/file' \
  -H 'apiKey: YOUR_API_KEY' -H 'Authorization: Bearer ACCESS_TOKEN' \
  -F 'FormFile=@photo.jpg;type=image/jpeg' -F 'FolderName=avatars' \
  -F 'ThumbnailRequestsJson=[{"folderName":"avatars/small","width":128},{"folderName":"avatars/medium","width":512}]'
```

**Only for `image/*` and `video/*` uploads.** Otherwise the response is
`400 Thumbnail generation for the provided file is not supported` **after the file was stored**, and no callback is
sent. Check the type before adding thumbnail requests.

## Stored files

`POST /api/MediaService/resize/image`: thumbnails of a file already in the project (after a pre-signed upload, or to
add a size later). Pass the upload's `fullUrl` unchanged as `fullImageUrl`:

```json
{
  "fullImageUrl": {
    "s3DownloadUrl": "/clips/USER_ID_51e0….mp4",
    "apiDownloadUrl": "/file/download?b=PROJECT_ID&f=clips&i=USER_ID_51e0….mp4"
  },
  "thumbnailRequests": [ { "folderName": "clips/posters", "width": 640 } ],
  "callbackInfo": null
}
```

- Image vs video comes from the file's extension; unknown extension → `400 Unsupported file extension…`.
- Source up to 1 GB. Very short videos (under ~3 s) may not give a frame.
- A changed or hand-built `s3DownloadUrl` → `400 Invalid S3 download url`.

## Without the original

Only thumbnails are stored; `data.fullUrl` is `null`.

- `POST /api/MediaService/resize/file` (multipart): `FormFile` (an image) and `ThumbnailRequestsJson` (required,
  `folderName` in every entry, else `400 Folder Name is required for all thumbnail requests`).
- `POST /api/MediaService/resize/base64` (JSON): `{ "base64Image": "<PNG or JPEG>", "thumbnailRequests": [ … ] }`.

## Failures

A size that couldn't be made doesn't fail the request (`200`): it's missing from `thumbnailUrls` and listed in
`errors` with `statusCode: 424` and a message such as `Could not generate thumbnail`,
`Could not read the file to make thumbnails` (stored file missing) or
`Thumbnails can be made from files up to 1024 MB`. Each thumbnail has 2 minutes. Compare what you asked for with what
came back; retry the missing sizes with `resize/image` if needed.

An empty request list → `400 Thumbnail Request Information is required to generate thumbnail`.
