# OAuth 2.0 authorization code flow ("Sign in with Google")

This note follows the flow as OAuth 2.1 and current best practice define it: the authorization code flow with PKCE. OAuth 2.1 removes the older implicit flow and the password grant.

### The problem it solves

`shop.com` wants to know who you are, or wants to read your Google data (email, calendar). You should **never type your Google password into shop.com**. Instead:
- You type the password **only on Google's own page**
- Google gives shop.com a **token** with limited permission

### The 4 parties

| Name in OAuth | In this example | Role |
|---|---|---|
| Resource owner | You (Amit) | Owns the data and approves access |
| Client | shop.com (its backend server) | The app that wants access |
| Authorization server | accounts.google.com | Checks your password and issues tokens |
| Resource server | Google APIs (e.g. Gmail API) | Holds the data and accepts the token |

### Step 0: Setup (once, by the shop.com developer)

The developer registers shop.com in Google Cloud Console and gets:
```
client_id:     shop-123.apps.googleusercontent.com    ← public
client_secret: GOCSPX-xyz                             ← secret, stored only on shop.com's backend
redirect_uri:  https://shop.com/callback              ← where Google sends the user back
```

### Step 1: You click "Sign in with Google" and shop.com redirects you to Google

shop.com's backend first generates two random values and saves them in your session:
```
state         = xyz789                                         ← for checking the response later
nonce         = n-0S6_WzA2Mj                                   ← OIDC: ties the id_token to this login
code_verifier = dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk    ← PKCE secret (kept on shop.com)
code_challenge = Base64URL(SHA256(code_verifier))
               = E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM   ← sent to Google
```

shop.com responds with a redirect:
```
HTTP/1.1 302 Found
Location: https://accounts.google.com/o/oauth2/v2/auth?response_type=code&client_id=shop-123.apps.googleusercontent.com&redirect_uri=https%3A%2F%2Fshop.com%2Fcallback&scope=openid%20email%20profile&state=xyz789&nonce=n-0S6_WzA2Mj&code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM&code_challenge_method=S256
```

`302 Found` with `Location:` tells the browser to go to that URL. Your browser then sends:
```
GET /o/oauth2/v2/auth?response_type=code&client_id=...&scope=openid%20email%20profile&state=xyz789&... HTTP/1.1
Host: accounts.google.com
```

URL parameters:

| Parameter | Meaning |
|---|---|
| `response_type=code` | "Give me an authorization code" (this is what makes it the code flow) |
| `client_id` | Which app is asking |
| `redirect_uri` | Where to send the user back. It must exactly match the registered one. |
| `scope=openid email profile` | Permissions requested: identity, email address, name and photo |
| `state=xyz789` | A random value Google returns unchanged. shop.com checks it to block forged responses (CSRF). |
| `nonce` | OIDC only. Google copies it into the `id_token`, and shop.com checks it matches, so a stolen or replayed `id_token` from another login is rejected. |
| `code_challenge` | The PKCE hash. It proves later that the same app is exchanging the code. |
| `code_challenge_method=S256` | The challenge is a SHA-256 hash |

### Step 2: You log in on Google's page and approve

- The page is on `accounts.google.com`. You enter your Google password there, and **shop.com never sees it.**
- Google shows: "shop.com wants to see your email and profile. Allow?"
- You click Allow.

### Step 3: Google redirects you back to shop.com with a code

```
HTTP/1.1 302 Found
Location: https://shop.com/callback?code=4/0AeanS0abc&state=xyz789
```

Your browser sends:
```
GET /callback?code=4/0AeanS0abc&state=xyz789 HTTP/1.1
Host: shop.com
Cookie: session_id=a8f3k2m9x7q1w4e6
```

shop.com checks that `state` equals the `xyz789` it saved in your session. If it doesn't match, it rejects the request.

The **code** is a one-time value. It's short-lived (the RFC recommends at most 10 minutes) and can only be used once, and **it's not a token**: it can't access anything by itself.

### Step 4: shop.com's backend exchanges the code for tokens (server to Google directly)

This request goes **directly from shop.com's server to Google**, not through your browser:
```
POST /token HTTP/1.1
Host: oauth2.googleapis.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 223

grant_type=authorization_code&code=4/0AeanS0abc&redirect_uri=https%3A%2F%2Fshop.com%2Fcallback&client_id=shop-123.apps.googleusercontent.com&client_secret=GOCSPX-xyz&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

Google checks:
1. The code is valid, unused and not expired.
2. `client_id` + `client_secret` are correct, so this really is shop.com.
3. `redirect_uri` matches the one from step 1.
4. `SHA256(code_verifier)` equals the `code_challenge` from step 1 (PKCE).

Google responds:
```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "access_token": "ya29.a0AfB_byC...",
  "expires_in": 3599,
  "token_type": "Bearer",
  "scope": "openid https://www.googleapis.com/auth/userinfo.email https://www.googleapis.com/auth/userinfo.profile",
  "id_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6Ij..."
}
```

| Field | Purpose |
|---|---|
| `access_token` | For calling Google APIs on your behalf. Valid for about 1 hour. |
| `id_token` | A JWT that says **who you are** (part of OpenID Connect). |
| `refresh_token` | Returned only if shop.com asked for offline access (`access_type=offline`). Used to get new access tokens. |

### Step 5: shop.com uses the tokens

**To log you in:** it verifies the `id_token` JWT (RS256 signature checked against Google's public keys, picked by the `kid` in the header from Google's JWKS), then reads the payload:
```json
{"iss": "https://accounts.google.com", "aud": "shop-123.apps.googleusercontent.com", "sub": "110248495921238986420", "email": "amit@gmail.com", "email_verified": true, "nonce": "n-0S6_WzA2Mj", "exp": 1764444600}
```
- `iss`: issuer, which must be Google
- `aud`: audience, which must be shop.com's client_id. This proves the token was made for shop.com, not some other app.
- `sub`: your permanent Google user ID. shop.com stores this to recognize you next time. Use `sub`, not `email`, as the account key, because emails can change or be reassigned.
- `nonce`: must equal the value shop.com generated in step 1.
- `exp`: must be in the future.
- `email_verified`: only trust the email for account linking when this is `true`.

(OIDC allows skipping the signature check when the `id_token` arrives directly from the token endpoint over TLS, as here. Verifying it anyway is the safe default, and it's required whenever the token reaches you through any other route.)

shop.com then creates its **own session** for you (`Set-Cookie: session_id=...`). From here on it's the normal cookie flow.

**To read your Google data:** it calls the API with the access token:
```
GET /oauth2/v3/userinfo HTTP/1.1
Host: www.googleapis.com
Authorization: Bearer ya29.a0AfB_byC...
```

### Why it's built with this many steps

| Design choice | Reason |
|---|---|
| You log in on Google's page | shop.com never sees your Google password |
| The browser gets a code, not tokens | URLs pass through the browser and can end up in browser history and logs. The code alone is useless without the client_secret and code_verifier. |
| Tokens come via a direct server-to-server request (step 4) | Tokens never pass through the browser's URL bar |
| `client_secret` | Proves the code is being exchanged by the real shop.com |
| PKCE (`code_verifier` / `code_challenge`) | Even if someone steals the code, they don't have the verifier. It's essential for mobile apps and single-page apps (*public clients*), which can't keep a client_secret. OAuth 2.1 requires it for every client, including server-side ones like shop.com, as defense in depth. |
| Exact `redirect_uri` match | The code is only ever sent to a pre-registered URL. A loose match lets an attacker redirect the code to their own site. |
| `state` | Stops an attacker from injecting their own code into your login |
| `scope` | shop.com gets only the permissions you approved |

### OAuth vs OpenID Connect

- **OAuth 2.0** gives an `access_token`, which means "this app may access these resources." It's authorization.
- **OpenID Connect (OIDC)** adds `scope=openid` and the `id_token`, which means "this is who the user is." It's authentication.
- "Sign in with Google" = OAuth 2.0 + OIDC.
- Don't use a plain OAuth `access_token` as proof of login. It says "this bearer may call this API", not "this user just authenticated to *your* app" (it carries no `aud` for your app and no `nonce`). Log users in with the `id_token`.
