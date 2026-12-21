---
name: techupstudio-media-api
description: Integrate an app's backend with the hosted Techup Studio Media API at https://media.techupstudio.com to store user files (images, video, audio, PDFs, documents) and serve them by public link. Covers the apiKey header plus the user's Bearer token, folder and file naming and replacing a user's own file, multipart and base64 uploads, pre-signed direct uploads from browsers and mobile apps, download links (ranges, inline vs attachment types), deleting as the user or from the server, upload callbacks, thumbnails of images and video frames, limits and errors. Use when the user mentions Techup Studio media, MediaService, media.techupstudio.com, file upload, image upload, profile photo, avatar, video upload, pre-signed or presigned URL, S3 upload, file download link, thumbnail, resize image, video poster frame or deleting uploaded files.
---

# Techup Studio Media API

Stores a project's files and gives each one a public link. Every project has its own storage, created on its first
upload. A file belongs to the user who uploaded it: only that user can replace or delete it; the project's backend can
delete any file.

- Base URL: `https://media.techupstudio.com`, every path under `/api/MediaService`
- Live contract (source of truth for paths and fields): `https://media.techupstudio.com/swagger/v1/swagger.json`
- Guides: `https://platform.techupstudio.com/docs/guides/media` and `/docs/guides/media-thumbnails`
- API reference: `https://platform.techupstudio.com/docs/api/media`
- Dashboard (API key): `https://platform.techupstudio.com/dashboard`

If anything here disagrees with the live swagger, the swagger wins.

## Auth

| Endpoints | Send |
|---|---|
| Uploads, `sign/url`, `file/url`, `resize/*`, `file/remove` | `apiKey: <project API key>` **and** `Authorization: Bearer <user access token>` |
| `DELETE /api/MediaService/server/file/remove` | `apiKey` only |
| `GET /api/MediaService/file/download` | nothing (public link) |

- The access token is the user's token from Techup Studio Authentication sign-in, from the same project as the key.
- Only tokens the Auth API issued work: they're checked against the project's Auth signing key, which projects never see. If the app signs users in some other way, uploads aren't possible (`401`). Tell the user rather than trying to mint a token; only download links and `server/file/remove` work without one.
  The project comes from the key: there is no `projectId` header or parameter.
- The user's ID (token `sub`) becomes the prefix of the files they upload.
- JSON is camelCase. Multipart field names are PascalCase (`FormFile`, `FolderName`, …).

## Rules

1. **The primary key and secret keys stay on the server.** Never in browser JavaScript, a mobile bundle, a public env
   var (`NEXT_PUBLIC_*`, `VITE_*`, `EXPO_PUBLIC_*`) or git. Apps send files to your backend, which adds the key and
   passes the user's token on; or your backend gets a pre-signed URL and the app uploads straight to storage; or the
   app calls the Media API itself with its own **publishable** key (dashboard → API keys) holding only what it needs
   (`media:upload`, `media:read`, `media:transform`, `media:delete`) plus the user's token. Deleting any file
   (`server/file/remove`, `media:delete:any`) needs a secret key. A `403` saying "This API key lacks the permission …" means the key is limited: ask the user to add that
   permission to the key on the dashboard's API keys page; don't work around it.
2. **Links are public.** `file/download` needs no credentials. Generated names are random, but anyone with a link can
   open the file. Don't store files that must stay private to some users unless the user accepts that.
3. **Save `folderName` and `fileName`** from every upload. They're needed to link to, resize and delete the file.
   Build links as `https://media.techupstudio.com/api/MediaService` + `fullUrl.apiDownloadUrl`.
4. **Leave `fileName` out for new files.** Only send it to replace a file the same user uploaded before (it must start
   with that user's prefix, taken from a name the API returned); anything else is `400 Operation not allowed…`.
5. **Always read `errors`.** Thumbnails and callbacks can fail while the upload succeeds (`200`).
6. **Over ~28 MB, use a pre-signed URL.** Requests to the API are limited to 30,000,000 bytes.
7. **Thumbnails only for `image/*` and `video/*`.** For other types the request is `400` after the file was stored.
8. **Callbacks are https to a public address, checked before upload.** Put a secret in `headersJson` and check it.
9. **Set the upload part's `Content-Type`.** It's stored and served back; HTML, SVG, XML and JavaScript are always
   served as `application/octet-stream` downloads.

## Which endpoint do I need?

| The app wants to... | Use | Read |
|---|---|---|
| Upload a file from the backend | `POST /api/MediaService/upload/file` (multipart) | [uploads.md](uploads.md) |
| Upload a PNG/JPEG held as base64 | `POST /api/MediaService/upload/base64` | [uploads.md](uploads.md#base64) |
| Let a browser/app upload directly, or upload a big file | `POST /api/MediaService/sign/url`, then `PUT` to the URL | [uploads.md](uploads.md#pre-signed-uploads) |
| Replace a user's file (one avatar per user) | the same call with `fileName` | [uploads.md](uploads.md#names) |
| Show or download a file | `GET /api/MediaService/file/download?b=&f=&i=` | [links-and-deletes.md](links-and-deletes.md) |
| Rebuild a link from folder + name | `POST /api/MediaService/file/url` | [links-and-deletes.md](links-and-deletes.md) |
| Delete as the user | `DELETE /api/MediaService/file/remove?f=&i=` | [links-and-deletes.md](links-and-deletes.md#delete) |
| Delete any file from the backend | `DELETE /api/MediaService/server/file/remove?f=&i=` | [links-and-deletes.md](links-and-deletes.md#delete) |
| Thumbnails while uploading | `ThumbnailRequestsJson` / `thumbnailRequestsJson` | [thumbnails.md](thumbnails.md) |
| Thumbnails of a stored file (e.g. after a pre-signed upload) | `POST /api/MediaService/resize/image` | [thumbnails.md](thumbnails.md#stored-files) |
| Thumbnails without keeping the original | `POST /api/MediaService/resize/file`, `/resize/base64` | [thumbnails.md](thumbnails.md#without-the-original) |
| Be told when an upload finished | `callbackInfo` on uploads/resizes | [callbacks.md](callbacks.md) |
| Handle 400/401/403/404/416/424 | | [errors.md](errors.md) |

## Before you write code

Ask the user (or check their config) for:

- The **API key** (server-only secret, e.g. `TECHUP_API_KEY`), or a publishable key if the app calls Media itself, and
  how the backend gets the signed-in user's **access token** (their Techup Studio Auth session).
- The **folders** they want (`avatars`, `posts/<id>`, …) and whether files replace each other (one per user) or pile up.
- File **sizes and types**: over ~28 MB or uploads from mobile apps → pre-signed URLs.
- Whether any file must stay **private** (rule 2).
- Thumbnail **sizes**, and whether a **callback** URL (public https) is needed.

## Minimal server helper (Node / TypeScript)

```ts
// lib/techup-media.ts (server only)
export const MEDIA_API = 'https://media.techupstudio.com/api/MediaService';

export class MediaApiError extends Error {
  constructor(public status: number, message: string, public errors?: unknown) { super(message); }
}

export async function mediaCall<T>(method: 'GET' | 'POST' | 'DELETE', path: string, accessToken: string | null, body?: FormData | object): Promise<T> {
  const headers: Record<string, string> = { apiKey: process.env.TECHUP_API_KEY! };
  if (accessToken) headers.Authorization = `Bearer ${accessToken}`;
  if (body && !(body instanceof FormData)) headers['Content-Type'] = 'application/json';
  const res = await fetch(`${MEDIA_API}${path}`, {
    method,
    headers,
    body: body instanceof FormData ? body : body ? JSON.stringify(body) : undefined,
    cache: 'no-store',
  });
  if (res.status === 204) return undefined as T; // user delete
  const env = await res.json().catch(() => ({}));
  if (!res.ok) throw new MediaApiError(res.status, env.message || env.title || 'Request failed', env.errors);
  if (env.errors?.length) console.warn('Media API partial failure', env.errors); // thumbnails / callback
  return env.data as T;
}

export const mediaLink = (apiDownloadUrl: string) => `${MEDIA_API}${apiDownloadUrl}`;
```

## Reference files

- [uploads.md](uploads.md): names and folders, multipart and base64 uploads, metadata, replacing files, pre-signed uploads, response shape.
- [links-and-deletes.md](links-and-deletes.md): link format, public access, ranges, which types open inline, `file/url`, user and server deletes.
- [thumbnails.md](thumbnails.md): thumbnail requests, on upload, for stored files, without the original, results and failures.
- [callbacks.md](callbacks.md): `callbackInfo` fields, rules, body sent, own callback URLs (token and answer), failures.
- [errors.md](errors.md): envelope, status codes and messages, limits, retry policy.
