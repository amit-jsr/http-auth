# Basic and Digest auth

The simplest way to say "Here's who I am": write your name and password directly in the header.

> **Here's who I am:** amit, secret123

Clients don't send it as raw text. They **encode** it as *Base64* (an encoding, not encryption, as explained below):

> **Here's who I am:** Basic YW1pdDpzZWNyZXQxMjM=

## The client creates it

The client (your browser, your Python code, curl) builds the value itself, on every request:

```
1. Take username and password:   amit  and  secret123
2. Join them with a colon:       amit:secret123
3. Base64-encode that text:      YW1pdDpzZWNyZXQxMjM=
4. Put it in the header:         Authorization: Basic YW1pdDpzZWNyZXQxMjM=
```

In Python:
```python
import base64
base64.b64encode(b"amit:secret123")   # b'YW1pdDpzZWNyZXQxMjM='
```

A full request:
```
GET /my-orders HTTP/1.1
Host: shop.com
Authorization: Basic YW1pdDpzZWNyZXQxMjM=
```

**This is encoding, not hashing, and it isn't a lock.** Base64 is reversible: anyone can turn it back into `amit:secret123` in one second (`echo YW1pdDpzZWNyZXQxMjM= | base64 -d`). It only represents the bytes with 64 printable ASCII characters so they survive inside a header. It adds no secrecy.

Because `:` separates the two parts, a username can't contain a colon (the password can).

## How the server checks it

1. Decodes the Base64 back to `amit:secret123` and splits at the first `:`
2. Looks up `amit` in its records
3. Compares the password against what it has stored (see below)
4. Match means it's you; no match means error **401**

The 401 response tells the client how to authenticate:
```
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Basic realm="shop"
```
A browser reacts to this by showing its login popup, then resends the request with `Authorization: Basic ...`. It caches the credentials for that realm and attaches them to every later request, so there's no real "log out" with Basic auth, short of closing the browser.

## Where hashing actually happens: storing passwords

The server never saves `secret123`. When you sign up, it saves a hash, for example made with bcrypt:

```
users table:
username | password_hash
amit     | $2b$12$KIX9eW... (hash of secret123)
```

At login, the server hashes the password you sent and compares it with the stored hash. A hash can't be mathematically reversed, so a database leak doesn't hand over the passwords directly.

**But "can't be reversed" isn't the whole story.** An attacker with the leaked table can still *guess*: hash millions of likely passwords and look for matches. So password hashing has two extra requirements:
- **Slow on purpose.** Fast hashes (MD5, SHA-256) allow billions of guesses per second on a GPU. Use bcrypt, scrypt or argon2, which have an adjustable cost factor. In `$2b$12$...`, `2b` is the bcrypt version and `12` is the cost (2¹² rounds).
- **Salted.** A random per-user value is mixed in before hashing, so two users with the same password get different hashes and precomputed (rainbow) tables are useless. bcrypt stores the salt inside the hash string itself, so the server needs no separate column.

Verification re-hashes the submitted password with the stored salt and cost, then compares in constant time (e.g. `bcrypt.checkpw`) so response timing leaks nothing.

| Value | Who generates it | What it is | Reversible? |
|---|---|---|---|
| `Basic YW1p...` | Client | Base64 encoding of `username:password` | Yes |
| Stored `password_hash` | Server | Hash of the password (bcrypt etc.) | No |
| `Bearer eyJ...` | Server | A token, see [04_tokens](../04_tokens/notes.md) | N/A: an opaque token is just a lookup key; a JWT's payload is readable but can't be forged |

## The problem

Your **real password** goes inside every single request. HTTPS protects it on the way, but it's still sent again and again. If one request ever leaks, your password is gone.

The next steps: Digest, below (never send the password), [API keys](../03_api_key/notes.md) (send a revocable pass), and [tokens](../04_tokens/notes.md) (send a short-lived pass).

---

## Digest: proving you know the password without sending it

The idea: **what if you never send the password at all?**

As a story:

1. You knock on the bank's door: "I'm Amit."
2. The bank says: "OK, here's a random word: **banana42**. Mix it with your password and tell me the result."
3. You put your password and "banana42" into a **blender** (a math recipe called **MD5**) and get a jumbled result like `7f3a9c...`
4. You send only `7f3a9c...`
5. The bank has your password (or a precomputed hash of it) too, so it puts the same things in the same blender. Same result means it's really you.

### How it actually works

The "random word" is a **nonce** the server sends in its 401 challenge:
```
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Digest realm="shop", nonce="dcd98b7102dd2f0e", qop="auth", algorithm=SHA-256
```

The client computes (`H` is the hash function: MD5 in the original RFC 2617, SHA-256 allowed since RFC 7616):
```
HA1      = H(username:realm:password)
HA2      = H(method:uri)
response = H(HA1:nonce:nc:cnonce:qop:HA2)
```
and sends:
```
Authorization: Digest username="amit", realm="shop", nonce="dcd98b7102dd2f0e",
               uri="/my-orders", qop=auth, nc=00000001, cnonce="a1b2c3d4", response="..."
```
- `cnonce` is a random value from the client, so the server can't trick it into computing a response for a chosen challenge.
- `nc` is a counter that increases with each use of the same nonce, so a captured request can't be replayed.
- The method and URI are inside the hash, so the proof is tied to this specific request.

### Why this is clever
- Your password never leaves your computer.
- The nonce changes, so a copied `response` is useless for a different request or once the nonce expires.

### What is MD5?
A hash function: it turns any text into a fixed-length result and can't be run backwards. MD5 is **old and fast**. It has known collision attacks, and its speed makes offline password guessing cheap. That is why Digest is rarely used now. You'll mostly see it in old devices like routers and CCTV cameras, and in SIP/VoIP.

### Limitations of Digest
- **The server must be able to compute `HA1`**, so it has to store the password or `HA1` itself. `HA1` is an unsalted fast hash, so it can't use bcrypt or argon2, and a database leak is worse than with Basic + bcrypt.
- **Captured exchanges allow offline guessing.** Someone who records the challenge and response can test password guesses against it.
- **It only authenticates the client.** A man-in-the-middle can downgrade the challenge to Basic. The body is not protected unless `qop=auth-int` is used, and nothing is encrypted. Digest is not a replacement for HTTPS.

The same "never send the secret, send a proof computed from it" idea comes back in a much stronger form in [HMAC signing](../07_service_to_service/notes.md).
