# Sessions and cookies

This is how a browser stays logged in on a normal website without your code adding an `Authorization` header.

### What a cookie is

A cookie is a small `name=value` pair that the **server tells the browser to store**. The browser then **automatically sends it back** on every request to that server.

Two headers are involved:
- `Set-Cookie`: in the **response**, server → browser: "store this."
- `Cookie`: in the **request**, browser → server: "here's what you told me to store."

### The full flow

**Step 1: Login request**
```
POST /login HTTP/1.1
Host: shop.com
Content-Type: application/json
Content-Length: 45

{"username": "amit", "password": "secret123"}
```

**Step 2: The server verifies the password, creates a session, and stores it**
```
sessions table:
session_id        | user_id | expires_at
a8f3k2m9x7q1w4e6  | amit    | 2025-11-30 18:30:00
```
- The `session_id` must be unguessable: a secure random value with at least 128 bits of entropy (the example is shortened for readability). Anyone who guesses or steals it *is* you.
- **Always issue a new session ID at login**, and discard any pre-login one. Otherwise an attacker who planted a known ID in your browser before you logged in (session fixation) would inherit your logged-in session.
- Real systems often keep this table in a fast store like Redis, with the expiry handled by the store.

**Step 3: The server responds with Set-Cookie**
```
HTTP/1.1 200 OK
Set-Cookie: session_id=a8f3k2m9x7q1w4e6; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=86400
Content-Type: application/json

{"message": "logged in"}
```

**Step 4: The browser stores the cookie. Every later request to a matching domain and path includes it automatically (and `Secure` cookies only over HTTPS):**
```
GET /orders/42 HTTP/1.1
Host: shop.com
Cookie: session_id=a8f3k2m9x7q1w4e6
```

**Step 5: The server reads `session_id`** → looks it up in the sessions table → finds `amit` → checks `expires_at`.

**Logout:**
```
POST /logout HTTP/1.1
Host: shop.com
Cookie: session_id=a8f3k2m9x7q1w4e6
```
The server deletes the row from the sessions table and responds:
```
HTTP/1.1 200 OK
Set-Cookie: session_id=; Max-Age=0
```
`Max-Age=0` tells the browser to delete the cookie. The deleting `Set-Cookie` must use the same `Path` and `Domain` as the original, or the browser treats it as a different cookie and keeps the old one. Deleting the server-side row is the part that really ends the session, since a copied cookie value would otherwise still work.

### Cookie attributes (the parts after `;`)

| Attribute | Meaning |
|---|---|
| `HttpOnly` | JavaScript on the page **can't read** this cookie (`document.cookie` won't show it). It stops XSS from *stealing* the cookie, but not from making requests as you (see [09_security](../09_security/notes.md)). |
| `Secure` | The browser sends the cookie **only over HTTPS**. |
| `SameSite=Lax` | The browser **doesn't send** the cookie on cross-site subrequests (`POST` forms, `fetch`, images, iframes). It still sends it on top-level navigations that use `GET`, such as clicking a link. It protects against CSRF. `Strict` blocks even those, and `None` allows all cross-site sending (and requires `Secure`). Browsers treat a missing `SameSite` as `Lax`. |
| `Path=/` | The cookie is sent for all paths on this server. It's a convenience, not a security boundary. |
| `Max-Age=86400` | The cookie expires after 86400 seconds (24 hours). `Expires=<date>` is the older equivalent. Without either, it's a *session cookie*, which the browser drops when the browser session ends. |
| `Domain=shop.com` | Which domains receive the cookie. If omitted, only the exact host that set it. If set, subdomains (`api.shop.com`) receive it too. |

"Same site" means the same registrable domain (`shop.com` and `api.shop.com` are the same site), which is looser than "same origin". A cookie is limited to about 4 KB, and a name prefix like `__Host-session_id` makes browsers enforce `Secure`, `Path=/` and no `Domain`.

### Session cookie vs Bearer token

| | Session cookie | Bearer token |
|---|---|---|
| Header used | `Cookie: session_id=...` | `Authorization: Bearer ...` |
| Who attaches it | The browser, automatically | Your code, manually |
| Where the client stores it | The browser's cookie store | Wherever your code saves it (memory, file, local storage) |
| Server storage | Sessions table (like an opaque token) | None with a JWT; table with an opaque token |
| Typical use | Websites in a browser | Mobile apps, APIs, service-to-service |
| Main attack risk | CSRF (browser sends it automatically) | Theft via XSS (if stored where JavaScript can read it) |

**The core difference:** a cookie is about **how the value is carried** (the browser handles it automatically). A session ID is basically an opaque token. You can even put a JWT inside a cookie: `Cookie: token=eyJ...`.
