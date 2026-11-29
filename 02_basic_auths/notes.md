# Basic and Digest auth

The simplest way to say "Here's who I am": write your name and password directly in the header.

> **Here's who I am:** amit, secret123

Computers don't send it as plain words. They scramble it into *Base64*:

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

**This is encoding, not hashing, and it isn't a lock.** Base64 is reversible: anyone can turn it back into `amit:secret123` in one second, like pig-latin. It only makes the text safe to send, not secret.

## How the server checks it

1. Decodes the Base64 back to `amit:secret123`
2. Looks up `amit` in its records
3. Compares the password against what it has stored (see below)
4. Match means it's you; no match means error **401** ("Sorry, I don't know you")

## Where hashing actually happens: storing passwords

The server never saves `secret123`. When you sign up, it saves a hash, for example made with bcrypt:

```
users table:
username | password_hash
amit     | $2b$12$KIX9eW... (hash of secret123)
```

At login, the server hashes the password you sent and compares it with the stored hash. A hash **cannot be reversed**, so even if the database leaks, the actual passwords aren't exposed.

| Value | Who generates it | What it is | Reversible? |
|---|---|---|---|
| `Basic YW1p...` | Client | Base64 encoding of `username:password` | Yes |
| Stored `password_hash` | Server | Hash of the password (bcrypt etc.) | No |
| `Bearer eyJ...` | Server | A token, see [04_tokens](../04_tokens/notes.md) | Not needed: the server checks it |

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
5. The bank has your password too, so it puts the same things in the same blender. Same result means it's really you.

### Why this is clever
- Your password never leaves your computer.
- The bank gives a **new random word (nonce) every time**, so if someone copies `7f3a9c...`, it's useless tomorrow.

### What is MD5?
A recipe that turns any text into a jumbled fixed-length result, and you can't un-blend it back. The problem: MD5 is an **old, weak blender**. Today's computers can crack it, so Digest is rarely used now. You'll mostly see it in old devices like routers and CCTV cameras.

The same "never send the secret, send a proof computed from it" idea comes back in a much stronger form in [HMAC signing](../07_service_to_service/notes.md).
