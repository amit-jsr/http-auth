# Tokens

A token is a value the server generates after login. The client sends it in `Authorization: Bearer <token>` on every request. There are two types.

### Type 1: Opaque token (a random string)

```
Authorization: Bearer 8f3k2m9x7q1w4e6r
```

- The server generates a random string at login.
- It stores the string in a database table:
  ```
  tokens table:
  token             | user_id | expires_at
  8f3k2m9x7q1w4e6r  | amit    | 2025-11-29 19:30:00
  ```
- On each request, the server looks up the token in the table to find the user and checks `expires_at`.
- The string itself contains no information. It's only a lookup key.

### Type 2: JWT (JSON Web Token)

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJhbWl0Iiwicm9sZSI6ImN1c3RvbWVyIiwiaWF0IjoxNzY0NDQxMDAwLCJleHAiOjE3NjQ0NDQ2MDB9.bQVm6F7XY06ii8SmKmG2aobbztgjZkbXIIr33UT49Os
```

It has 3 parts separated by `.` dots:

```
<header>.<payload>.<signature>
```

**Part 1: header** (Base64URL-encoded JSON)
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
→ decodes to → {"alg":"HS256","typ":"JWT"}
```
- `alg`: the algorithm used to make the signature (HS256 = HMAC-SHA256)
- `typ`: the token type

**Part 2: payload** (Base64URL-encoded JSON)
```
eyJzdWIiOiJhbWl0Iiwicm9sZSI6ImN1c3RvbWVyIiwiaWF0IjoxNzY0NDQxMDAwLCJleHAiOjE3NjQ0NDQ2MDB9
→ decodes to → {"sub":"amit","role":"customer","iat":1764441000,"exp":1764444600}
```
- `sub`: subject, meaning who the token is for (the user ID)
- `role`: a custom field the server added
- `iat`: issued at, as a Unix timestamp (1764441000 = 2025-11-29 18:30:00 UTC)
- `exp`: expires at (1764444600 = 2025-11-29 19:30:00 UTC, so 1 hour later)

**Part 3: signature**
```
bQVm6F7XY06ii8SmKmG2aobbztgjZkbXIIr33UT49Os
= HMAC-SHA256( secret_key, "<header>.<payload>" ), Base64URL-encoded
```
- `secret_key` is known only to the server (here it was `my-server-secret`).

**How the server generates it at login:**
```
1. Build header and payload JSON
2. Base64URL-encode each
3. signature = HMAC-SHA256(secret_key, header + "." + payload)
4. token = header + "." + payload + "." + signature
```

**How the server verifies it on each request:**
```
1. Split the token at the dots → header, payload, signature
2. Recompute HMAC-SHA256(secret_key, header + "." + payload)
3. Compare with the received signature → no match = token was altered → 401
4. Decode the payload → check exp > current time → expired = 401
5. Read sub → this request is from "amit"
```

There's **no database lookup**: the user info is inside the token, and the signature proves the server created it.

**Important facts:**
- The payload is **encoded, not encrypted**. Anyone can decode it and read it (try pasting the token at jwt.io), so never put passwords or secrets in it.
- Anyone can **read** it, but no one can **change** it: editing `"role":"customer"` to `"role":"admin"` changes the payload, so the signature no longer matches.
- It **can't be cancelled** before `exp` without extra work, because the server doesn't store it. That's why access tokens are kept short-lived.

**Signing algorithms:**

| `alg` | Signs with | Verifies with | Used when |
|---|---|---|---|
| HS256 | Shared secret key | Same secret key | One server issues and verifies |
| RS256 | Private key | Public key | A login server (Cognito, Okta, Google) issues; many other servers verify using its published public key |

### Opaque vs JWT

| | Opaque token | JWT |
|---|---|---|
| Contains data | No | Yes (user, role, expiry) |
| Server storage | Required (token table) | Not required |
| Verification | Database lookup | Signature check (math only) |
| Revoke immediately | Yes (delete the row) | No (valid until `exp`) |
| Size | Short | Long |

## The login flow with a token

The client can't make a Bearer token. The server issues it:

```
1. Client logs in once:

   POST /login HTTP/1.1
   Host: api.shop.com
   Content-Type: application/json
   Content-Length: 45

   {"username": "amit", "password": "secret123"}

2. Server checks the password hash (see 02_basic_auths). If correct, it generates a token and sends it back:

   HTTP/1.1 200 OK
   Content-Type: application/json

   {"token": "eyJhbGciOiJIUzI1NiJ9..."}

3. Client saves the token and sends it in every later request:

   GET /orders/42 HTTP/1.1
   Host: api.shop.com
   Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

In steps:
```
1. Login:      send username + password (once)
2. Backend:    looks up the user in the database, compares the password hash
3. Backend:    password correct → generates a token → sends it back
4. Client:     stores the token
5. Every request:  Authorization: Bearer <token>
6. Backend:    checks the token on each request → knows who you are
7. Token expires → server responds 401 → client gets a new token
```

## Refresh tokens and logout

There are two ways to get a new token at step 7:
- **Log in again** with username + password.
- **Use a refresh token.** At login, many servers return two tokens:
  ```json
  {"access_token": "eyJ...", "refresh_token": "def456..."}
  ```
  - The `access_token` is short-lived (e.g. 15 minutes) and sent on every request.
  - The `refresh_token` is long-lived (e.g. 7–30 days) and sent only to a special endpoint like `POST /refresh` to get a new access token, so the user doesn't have to re-enter the password.

Logging out means the client deletes its tokens, and the server can also mark the refresh token as invalid.

## The pattern behind all of this

A long-lived secret is used rarely to get a short-lived pass, and the short-lived pass is used often.
