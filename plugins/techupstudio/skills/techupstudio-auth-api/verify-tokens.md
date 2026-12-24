# Verifying access tokens in your backend

Public guide: `https://platform.techupstudio.com/docs/guides/tokens`.

Access tokens are JWTs signed with **RS256** using a key pair that belongs to your project. Your backend can verify
them on its own, without calling the API.

## What you need

From the dashboard, project's **Authentication** tab → *Token verification*:

- **Public key**: base64 of the RSA public key in PKCS#1 DER form. Not a secret, but load it from config.
- **Audience**: your project's domain.

The issuer is always `techupstudio.authentication.api`.

## Claims

| Claim | Value |
|---|---|
| `iss` | `techupstudio.authentication.api` |
| `aud` | your project's domain |
| `exp` | expiry (from *Token expiry* in the project settings) |
| `http://techupstudio.authentication.api.com/claims/sub` | user id (or, for OTP tokens in default mode, the email / phone without `+`) |
| `http://techupstudio.authentication.api.com/claims/email` | email, when the user has one |
| `http://techupstudio.authentication.api.com/claims/phone` | phone, when the user has one |
| `http://techupstudio.authentication.api.com/claims/username` | username |
| `http://techupstudio.authentication.api.com/claims/role` | roles, comma-separated, e.g. `BASIC_USER,ADMIN` |
| `http://techupstudio.authentication.api.com/claims/projectid` | your project ID |

Claim names are full URIs. Decode a real token once (e.g. with `jose`'s `decodeJwt`) to confirm what your project's
tokens carry before relying on optional claims.

## Node.js (`jose`)

```ts
import { createPublicKey } from 'node:crypto';
import { jwtVerify } from 'jose';

const C = 'http://techupstudio.authentication.api.com/claims/';

const publicKey = createPublicKey({
  key: Buffer.from(process.env.TECHUP_PUBLIC_KEY!, 'base64'), // from Token verification
  format: 'der',
  type: 'pkcs1',
});

export async function verifyAccessToken(token: string) {
  const { payload } = await jwtVerify(token, publicKey, {
    algorithms: ['RS256'],
    issuer: 'techupstudio.authentication.api',
    audience: process.env.TECHUP_AUDIENCE!, // your project domain
  });
  return {
    userId: String(payload[`${C}sub`]),
    email: payload[`${C}email`] as string | undefined,
    roles: String(payload[`${C}role`] ?? '').split(',').map((r) => r.trim().toUpperCase()).filter(Boolean),
  };
}

export const hasRole = (u: { roles: string[] }, role: string) => u.roles.includes(role.toUpperCase());
```

Express middleware:

```ts
app.use(async (req, res, next) => {
  const token = req.headers.authorization?.replace(/^Bearer /, '') ?? req.cookies?.at;
  if (!token) return res.status(401).json({ message: 'Sign in required' });
  try { req.user = await verifyAccessToken(token); next(); }
  catch { res.status(401).json({ message: 'Session expired' }); } // client refreshes, then retries
});
```

## ASP.NET Core

```csharp
var rsa = RSA.Create();
rsa.ImportRSAPublicKey(Convert.FromBase64String(builder.Configuration["Techup:PublicKey"]!), out _);

builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(o =>
    {
        o.MapInboundClaims = false; // keep the claim names as issued
        o.TokenValidationParameters = new TokenValidationParameters
        {
            ValidIssuer = "techupstudio.authentication.api",
            ValidAudience = builder.Configuration["Techup:Audience"], // your project domain
            IssuerSigningKey = new RsaSecurityKey(rsa),
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidAlgorithms = new[] { SecurityAlgorithms.RsaSha256 },
            NameClaimType = "http://techupstudio.authentication.api.com/claims/sub",
        };
    });
builder.Services.AddAuthorization();
// app.UseAuthentication(); app.UseAuthorization();
```

The role claim is one comma-separated string, so `[Authorize(Roles = "ADMIN")]` won't match it directly. Split it
into separate role claims in `OnTokenValidated`, or check it in a policy:

```csharp
builder.Services.AddAuthorization(o => o.AddPolicy("Admin", p => p.RequireAssertion(ctx =>
    (ctx.User.FindFirst("http://techupstudio.authentication.api.com/claims/role")?.Value ?? "")
        .Split(',', StringSplitOptions.TrimEntries | StringSplitOptions.RemoveEmptyEntries)
        .Contains("ADMIN", StringComparer.OrdinalIgnoreCase))));
```

## Rules

- Always check signature, issuer, audience and expiry. Accept only `RS256`.
- Never accept the refresh token as a Bearer token.
- Tokens keep the roles they were issued with. After `update-roles`, the user's current tokens show the old roles
  until the next refresh.
- Sign-out ends the session, and Techup Studio APIs stop accepting its access tokens, but a token you verify offline
  still passes until `exp`. Keep the expiry short, and use [back-channel logout](backchannel-logout.md) if you need
  sign-outs to take effect at once.
- **Changing the project domain** changes the audience: older tokens are rejected, users sign in again once their
  refresh fails, and every backend that verifies tokens needs the new audience.

## Alternative: ask the API

If you'd rather not verify tokens yourself, forward the token:

```bash
curl -i 'https://auth.techupstudio.com/api/User/authorize-user' \
  -H 'apiKey: YOUR_API_KEY' \
  -H 'Authorization: Bearer ACCESS_TOKEN'
```

A valid token returns `200`, and the response headers carry the user's id, username, email, phone and project ID
(`X-Auth-*` headers such as `X-Auth-User` and `X-Auth-Email`). An invalid or expired token returns `401`. This adds
a network call per request, so cache the result for no longer than the token's remaining lifetime, or verify locally.
