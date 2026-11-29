# API key: a special pass instead of your password

Think of **apps** talking to servers, not humans. Your Python program wants to use the OpenAI or Google Maps service. You don't want your *personal password* in your code, so the service gives you a **special pass**: a long random string.

> sk_live_9f8a7b6c5d4e3f2a1b...

Your program writes it in the request:

> **X-API-Key:** sk_live_9f8a7b6c5d4e3f2a1b...

(`X-API-Key` is just a custom header name. Services choose their own, and many use `Authorization: Bearer sk_live_...` instead. Never put the key in the URL (`?api_key=...`), because URLs end up in logs, browser history and `Referer` headers.)

An API key identifies the **application or account**, not a specific person. That is the main difference from a login token.

## How you get one
```
1. You log in to the provider's dashboard (username + password)
2. You click "Create API key" → the server generates it and shows it once
3. Your code sends that key on every request
```
The password was still used once, to get the key.

**How the server generates and stores it:**
- The key is random bytes from a cryptographically secure generator (at least 128 bits), usually with a readable prefix like `sk_live_` so leaked keys are easy to recognize (GitHub and others scan for these prefixes).
- The server stores only a **hash** of the key (e.g. SHA-256), not the key itself, exactly like passwords. That's why it's "shown once": the server can't show it again, because it no longer has it.
- Unlike passwords, a plain fast hash is fine here. The key is already long and random, so there's nothing to guess and no need for bcrypt.

## It's like a gym membership card
- The gym gives you a card. You show the card, not your Aadhaar, every time you enter.
- If you lose the card, the gym **cancels that card** and gives you a new one. Your identity is safe.
- You can have **separate cards** for different things: one for your laptop app, one for your server.
- The gym can track **how often each card is used** and limit it (e.g. 1,000 visits a day).

## How the server checks it
1. Reads the key from the request
2. Hashes it and looks the hash up in its table of issued keys (the key's owner, permissions, status and rate-limit counters live in that row)
3. Found and not cancelled means it's allowed in; otherwise it gets error **401**
4. A valid key that isn't allowed to do this particular action gets **403**, and a key that exceeded its quota gets **429 Too Many Requests**

## API key between services

Same thing, but the key belongs to a service instead of a person.

```
POST /payments HTTP/1.1
Host: payments.internal.com
X-API-Key: sk_svc_7h2k9m4x1q
Content-Type: application/json
Content-Length: 33

{"item": "laptop", "quantity": 1}
```

- **Setup:** an admin generates the key on Service B and stores it in Service A's config or a secrets manager.
- **Verification:** Service B looks up the key in its key table.

## The problem
It's still like a card. **Whoever holds the card gets in.** A long-lived secret is sent on every request, and if you accidentally put your key on GitHub, anyone can use it until you cancel it.

**Mitigations:**
- Keep keys out of source code: environment variables or a secrets manager, and never in client-side code (a key shipped in a browser or mobile app is public).
- Give each key the **minimum scope** it needs (read-only, one project, an IP allow-list).
- **Rotate** keys on a schedule and revoke immediately on suspected leak.
- Enable secret scanning on repositories.

**Typical usage:** calling a third-party API.
