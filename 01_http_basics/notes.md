# HTTP basics

## What is HTTP?

When you open a website or an app fetches data, two computers are talking:
- **Your computer** (the one asking), called the **client**
- **The other computer** (the one answering), called the **server**

They need an agreed way to talk. **HTTP (HyperText Transfer Protocol) is that agreed language**: a set of rules for how to ask for something (a **request**) and how to reply (a **response**).

### Think of it like sending a letter

Say you want your bank balance. Your computer writes a short letter to the bank's computer:

> **To:** bank.com
> **I want:** my account balance
> **Here's who I am:** Amit, password secret123

The bank's computer reads the letter and writes back:

> **Here you go:** ₹50,000

The same exchange as an actual HTTP request:

```
GET /balance HTTP/1.1
Host: bank.com
Authorization: Basic YW1pdDpzZWNyZXQxMjM=
```

| Letter | HTTP |
|---|---|
| To: bank.com | `Host: bank.com` |
| I want: my account balance | `GET /balance` (method + path) |
| Here's who I am | `Authorization: ...` header |

The "label: value" lines are called **headers**. The `Authorization` header is how credentials are sent. Here it carries `amit:secret123` Base64-encoded, which is *encoding*, not encryption (anyone can decode it). That's the subject of [02_basic_auths](../02_basic_auths/notes.md).

### HTTP is stateless

The server treats every request as independent. It doesn't remember that you sent a request a second ago. So if you log in with one request, the next request has no built-in way to say "it's still me". The client has to attach proof of identity to **every** request, in a header such as `Authorization` or `Cookie`. This is why cookies, sessions and tokens exist, and they are the core of the auth labs.

## The problem with HTTP

With plain HTTP, your letter is like a **postcard**. There's no envelope.

Between your computer and the bank, the postcard passes through many hands:
- your home Wi-Fi router
- your internet company (Jio, Airtel, etc.)
- several other computers on the way

**Anyone along the way can read it**, including "Amit, password secret123". On a café's free Wi-Fi, someone on the same network can capture the traffic (passive sniffing) and read your password. Worse, they can also *modify* the response on its way back.

## What HTTPS adds

**HTTPS = HTTP + a locked envelope.** (The "S" stands for *Secure*.) Technically, it's HTTP carried over **TLS** (Transport Layer Security), on port 443 instead of 80. The request and response are byte-for-byte the same HTTP messages. TLS just wraps them.

Before any HTTP is sent, the client and server do a **TLS handshake**:

1. **The server proves its identity.** It sends a *certificate*: its public key and its domain name, signed by a Certificate Authority (CA) that your OS/browser already trusts. The client checks the signature chain up to a trusted root, that the certificate hasn't expired, and that the domain matches. A fake bank can't produce a valid certificate for `bank.com`.
2. **Both sides derive a shared secret key.** They use a key-exchange (typically ECDHE). Nobody pre-shares the key, and an eavesdropper who records the whole handshake still can't compute it.
3. **All HTTP traffic is encrypted and integrity-protected** with that session key (symmetric encryption, e.g. AES-GCM). Tampering is detected.

*In the letter analogy:* the ID check is step 1, the "secret lock only you two have the key to" is steps 2 and 3, and the locked envelope is the encrypted connection.

**What an observer on the network can still see:** the server's IP address, usually the hostname (via SNI in the handshake), and the size and timing of traffic. **What they can't see:** the path, query string, headers, cookies, or body.

| | HTTP | HTTPS |
|---|---|---|
| Like a... | Postcard | Sealed envelope |
| Can people on the way read or alter the password? | Yes | No |
| Do you know you're talking to the real website? | No | Yes (certificate check) |
| Default port | 80 | 443 |
| In your browser | `http://` (Chrome shows "Not secure") | `https://` with a lock icon 🔒 |

### What HTTPS does *not* protect

HTTPS protects the data **in transit**. It does not change what you write in the letter.
- The server still receives your password in plain form and can log it by mistake.
- TLS often terminates at a load balancer or reverse proxy, so everything behind it sees plaintext.
- It doesn't protect against a malicious or compromised server, or malware on your own machine.
- Secrets placed in the URL (`/login?password=...`) are encrypted on the wire but still end up in browser history, server logs and `Referer` headers. Put secrets in headers or the body.

## The shape of an HTTP request

```
METHOD /path HTTP/1.1          ← request line
Host: server-name              ← header
Header-Name: value             ← header
Header-Name: value             ← header
                               ← empty line
body                           ← body (optional)
```

Each line ends with CRLF (`\r\n`). This matters if you craft requests by hand with tools like `nc` or `openssl s_client`.

**Request line:** `METHOD /path HTTP/1.1`
- `METHOD`: the action. `GET`, `POST`, `PUT`, `DELETE`.
- `/path`: the resource on the server (plus an optional `?query=string`). Example: `/login`, `/orders/42`.
- `HTTP/1.1`: the protocol version.

**Headers:** `Name: value`, one per line.
- `Host` is required in HTTP/1.1. Its value is the server's domain name or IP address, with an optional port. Example: `api.example.com`, `192.168.1.10`, `localhost:8000`. One server (one IP) can host many sites, and `Host` tells it which one you want.
- Other headers are optional. Example: `Authorization`, `Content-Type`, `Content-Length`, `Accept`.

**Empty line:** required. It marks the end of the headers.

**Body:** optional. It's the data sent to the server. It's usually present with `POST`, `PUT` and `PATCH`, and usually absent with `GET` and `DELETE`. If present, `Content-Type` (format) and `Content-Length` (size in bytes) describe it. When the size isn't known in advance, `Transfer-Encoding: chunked` is used instead of `Content-Length`.

**The response has the same shape**, with a status line instead of a request line:

```
HTTP/1.1 200 OK                ← status line: version, status code, reason
Header-Name: value             ← headers
                               ← empty line
body                           ← body (optional)
```

> **Note on versions:** the plain-text format above is HTTP/1.1. HTTP/2 and HTTP/3 (which browsers use over HTTPS when the server supports them) encode the same messages in a binary format. The concepts (method, path, headers, body, status) are identical, so everything here still applies.

## The core methods, on one online shop's orders

**GET: read order 42**
```
GET /orders/42 HTTP/1.1
Host: api.shop.com
Authorization: Bearer abc123
Accept: application/json

```
No body. It asks the server to send back order 42.

**POST: create a new order**
```
POST /orders HTTP/1.1
Host: api.shop.com
Authorization: Bearer abc123
Content-Type: application/json
Content-Length: 33

{"item": "laptop", "quantity": 1}
```
The body holds the new order's data. The path is `/orders` (no ID), because the server assigns the new ID. A typical response is `201 Created` with a `Location: /orders/43` header pointing at the new resource.

**PUT: replace order 42**
```
PUT /orders/42 HTTP/1.1
Host: api.shop.com
Authorization: Bearer abc123
Content-Type: application/json
Content-Length: 33

{"item": "laptop", "quantity": 2}
```
The body holds the full updated order, which replaces what's stored for order 42. To change only some fields, use `PATCH` instead.

**DELETE: remove order 42**
```
DELETE /orders/42 HTTP/1.1
Host: api.shop.com
Authorization: Bearer abc123

```
No body. The path says which order to remove.

| Method | Meaning | Path | Body | Typical success response |
|---|---|---|---|---|
| GET | read a resource | `/orders/42` | No | `200 OK` + order data |
| POST | submit data for the server to process (often "create") | `/orders` | Yes | `201 Created` + new order |
| PUT | replace a resource entirely | `/orders/42` | Yes | `200 OK` + updated order |
| PATCH | partially update a resource | `/orders/42` | Yes | `200 OK` + updated order |
| DELETE | remove a resource | `/orders/42` | No | `204 No Content` |

`Content-Length` is the exact byte count of the body: `{"item": "laptop", "quantity": 1}` is 33 bytes.

Other methods you'll meet: `HEAD` (like `GET` but returns only headers) and `OPTIONS` (asks what's allowed; browsers send it as a CORS preflight).

### Why the method matters: safe and idempotent

| Method | Safe (doesn't change server state) | Idempotent (repeating gives the same end state) |
|---|---|---|
| GET, HEAD | Yes | Yes |
| PUT | No | Yes |
| DELETE | No | Yes |
| POST | No | **No** |

This is the practical reason methods exist. If a network error makes a client retry, repeating `PUT /orders/42` is harmless, while repeating `POST /orders` can create a duplicate order, or charge a card twice. It's also why `GET` must never change data: browsers, caches and crawlers freely prefetch and repeat `GET`s.

## A typical request (simplified)

You open `https://example.com/about` in your browser. Over HTTP/1.1 it would send something like this (real browsers send more headers than shown):

```
GET /about HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36
Accept: text/html
Accept-Encoding: gzip, br
Cookie: session=abc123
```

| Line | Meaning |
|---|---|
| `GET /about HTTP/1.1` | Fetch the resource at `/about`, using HTTP/1.1 |
| `Host: example.com` | Which website on this server the request is for |
| `User-Agent: ...Chrome...` | The client software (here the Chrome browser, which still claims to be Mozilla for historical reasons) |
| `Accept: text/html` | The response formats the client can handle |
| `Accept-Encoding: gzip, br` | Compression the client can decode |
| `Cookie: session=abc123` | Data the server previously stored in this browser with `Set-Cookie`, sent back automatically on every request. It's how a stateless protocol "remembers" a logged-in user |

**The server's reply** is also plain text:

```
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 34

<html><body>About us</body></html>
```

- `200 OK`: the request succeeded. Status codes come in classes: `2xx` success, `3xx` redirect, `4xx` client error, `5xx` server error.
- `Content-Type: text/html`: the body is a web page.
- `Content-Length: 34`: the body is exactly 34 bytes. The blank line separates the headers from the body.

### Status codes you'll see constantly in the auth labs

| Code | Name | Meaning |
|---|---|---|
| `200` | OK | Success |
| `401` | Unauthorized | **Unauthenticated**: no valid credentials. The server should also send a `WWW-Authenticate` header saying how to authenticate |
| `403` | Forbidden | **Authenticated but not allowed**: the server knows who you are, and you lack permission |
| `404` | Not Found | No such resource |
| `500` | Internal Server Error | The server failed |

The `401` vs `403` difference is *authentication vs authorization*, and the whole lab series revolves around it. `401` means "who are you?" and `403` means "I know who you are, and the answer is no".

What goes in the `Authorization` header, and how a server checks it, is the subject of the next folder: [02_basic_auths](../02_basic_auths/notes.md).
