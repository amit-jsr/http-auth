Yes. Four topics are left, in this order:

1. **Sessions and cookies**: how browsers stay logged in (the most common method on websites)
2. **OAuth authorization code flow**: "Sign in with Google," where an app accesses your data without your password
3. **Authorization (the permission part)**: roles, scopes, and how the server decides 403
4. **Security attacks on auth**: CSRF, XSS token theft, and IDOR, plus how each is prevented

Starting with #1.

## Sessions and cookies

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

**Step 3: The server responds with Set-Cookie**
```
HTTP/1.1 200 OK
Set-Cookie: session_id=a8f3k2m9x7q1w4e6; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=86400
Content-Type: application/json

{"message": "logged in"}
```

**Step 4: The browser stores the cookie. Every later request includes it automatically:**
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
`Max-Age=0` tells the browser to delete the cookie.

### Cookie attributes (the parts after `;`)

| Attribute | Meaning |
|---|---|
| `HttpOnly` | JavaScript on the page **can't read** this cookie. It protects against stolen-cookie attacks (XSS). |
| `Secure` | The browser sends the cookie **only over HTTPS**. |
| `SameSite=Lax` | The browser **doesn't send** the cookie on most requests started by other websites. It protects against CSRF. Values: `Strict`, `Lax`, `None`. |
| `Path=/` | The cookie is sent for all paths on this server. |
| `Max-Age=86400` | The cookie expires after 86400 seconds (24 hours). Without it, the cookie is deleted when the browser closes. |
| `Domain=shop.com` | Which domains receive the cookie. If omitted, only the exact host that set it. |

### Session cookie vs Bearer token

| | Session cookie | Bearer token |
|---|---|---|
| Header used | `Cookie: session_id=...` | `Authorization: Bearer ...` |
| Who attaches it | The browser, automatically | Your code, manually |
| Where the client stores it | The browser's cookie store | Wherever your code saves it (memory, file, local storage) |
| Server storage | Sessions table (like an opaque token) | None with a JWT; table with an opaque token |
| Typical use | Websites in a browser | Mobile apps, APIs, service-to-service |
| Main attack risk | CSRF (browser sends it automatically) | Theft (if stored where JavaScript can read it) |

**The core difference:** a cookie is about **how the value is carried** (the browser handles it automatically). A session ID is basically an opaque token. You can even put a JWT inside a cookie: `Cookie: token=eyJ...`.

**Next:** #2, the OAuth authorization code flow ("Sign in with Google").