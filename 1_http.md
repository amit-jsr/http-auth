The two are made by different sides.

## Basic: the client creates it

The client (your browser, your Python code, curl) builds the value itself, on every request:

```
1. Take username and password:   amit  and  secret123
2. Join them with a colon:       amit:secret123
3. Base64-encode that text:      YW1pdDpzZWNyZXQxMjM=
4. Put it in the header:         Authorization: Basic YW1pdDpzZWNyZXQxMjM=
```

- This is **encoding, not hashing**. Base64 is reversible: the server (or anyone) decodes it back to `amit:secret123`.
- The server decodes it, then compares the password against what it has stored for `amit`.

In Python:
```python
import base64
base64.b64encode(b"amit:secret123")   # b'YW1pdDpzZWNyZXQxMjM='
```

## Bearer: the server creates it

The client cannot make this token. The server issues it:

```
1. Client logs in once:

   POST /login HTTP/1.1
   Host: api.shop.com
   Content-Type: application/json
   Content-Length: 45

   {"username": "amit", "password": "secret123"}

2. Server checks the password. If correct, it generates a token and sends it back:

   HTTP/1.1 200 OK
   Content-Type: application/json

   {"token": "eyJhbGciOiJIUzI1NiJ9..."}

3. Client saves the token and sends it in every later request:

   GET /orders/42 HTTP/1.1
   Host: api.shop.com
   Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

The server (or a separate login server like Google, Cognito or Okta) generates the token in one of two ways:
- **A random string**, like `abc123`, stored in the server's database next to the user ID. On each request, the server looks it up to find the user.
- **A JWT** (the `eyJ...` kind): the user ID and an expiry time, **signed** with a secret key only the server has. On each request, the server checks the signature. If anyone changed the token, the signature won't match.

## Where hashing actually happens

On the **server, for storing passwords**. When you sign up, the server doesn't save `secret123`. It saves a hash, for example made with bcrypt:

```
users table:
username | password_hash
amit     | $2b$12$KIX9eW... (hash of secret123)
```

At login, the server hashes the password you sent and compares it with the stored hash. A hash **cannot be reversed**, so even if the database leaks, the actual passwords aren't exposed.

| Value | Who generates it | What it is | Reversible? |
|---|---|---|---|
| `Basic YW1p...` | Client | Base64 encoding of `username:password` | Yes |
| `Bearer eyJ...` | Server | Token (random string or signed JWT) | Not needed: the server checks it |
| Stored `password_hash` | Server | Hash of the password (bcrypt etc.) | No |


Yes. Someone has to prove who they are at least once, with something the server already knows. The server can't issue a token to someone it can't identify.

What that first credential is depends on who is logging in.

**A human user: username + password**
```
1. Sign up: the server stores username + password hash
2. Login:   you send username + password once → the server issues a token
3. After:   you send only the token
```
Sometimes another service does the password check for you, as with "Sign in with Google": Google checks your password and your app receives a token from Google.

**An API key**
```
1. You log in to the provider's dashboard (username + password)
2. You click "Create API key" → the server generates it and shows it once
3. Your code sends that key on every request
```
The password was still used once, to get the key.

**A server or program: client ID + client secret**
```
1. An admin registers the app with the login server → gets client_id + client_secret
2. The app sends client_id + client_secret to the login server → gets a token
3. The app sends the token on every request
```
This is the machine version of username + password.

**A server on AWS: IAM role**
```
1. An admin attaches a role to the Lambda/EC2 when setting it up
2. AWS gives the running machine temporary credentials automatically
3. The SDK uses them to sign each request
```
Here you don't hold any secret at all. AWS itself vouches for the machine, because it created and runs it. But the first setup was still done by an admin who logged in.

| Who | First credential (used once) | Used after that |
|---|---|---|
| Human user | Username + password | Token |
| Developer using an API | Dashboard login → API key | API key |
| Server / program | Client ID + client secret | Token |
| AWS service | IAM role (set up by an admin) | Temporary credentials, auto-rotated |

The pattern is always the same: a long-lived secret is used rarely to get a short-lived pass, and the short-lived pass is used often.



Yes, that's exactly right:

```
1. Login:      send username + password (once)
2. Backend:    looks up the user in the database, compares the password hash
3. Backend:    password correct → generates a token → sends it back
4. Client:     stores the token
5. Every request:  Authorization: Bearer <token>
6. Backend:    checks the token on each request → knows who you are
7. Token expires → server responds 401 → client gets a new token
```

There are two ways to get a new token at step 7:
- **Log in again** with username + password.
- **Use a refresh token.** At login, many servers return two tokens:
  ```json
  {"access_token": "eyJ...", "refresh_token": "def456..."}
  ```
  - The `access_token` is short-lived (e.g. 15 minutes) and sent on every request.
  - The `refresh_token` is long-lived (e.g. 7–30 days) and sent only to a special endpoint like `POST /refresh` to get a new access token, so the user doesn't have to re-enter the password.

Logging out means the client deletes its tokens, and the server can also mark the refresh token as invalid.