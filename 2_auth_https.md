
# Chapter 1: HTTP VS HTTPS
## What is HTTP?

When you open a website or an app fetches data, two computers are talking:
- **Your computer** (the one asking), called the **client**
- **The other computer** (the one answering), called the **server**

They need an agreed way to talk, like two people agreeing to speak the same language. **HTTP is that agreed language.** It's a set of rules for how to ask for something and how to reply.

### Think of it like sending a letter

Say you want your bank balance. Your computer writes a short letter to the bank's computer:

> **To:** bank.com
> **I want:** my account balance
> **Here's who I am:** Amit, password secret123

The bank's computer reads the letter and writes back:

> **Here you go:** ₹50,000

That's all HTTP is: **a letter going out (a request) and a letter coming back (a response).**

The lines at the top of the letter ("To", "Here's who I am") are just labels with some info next to them. In tech, these labels are called **headers**. The "Here's who I am" line, where you put your name and password, is the one called `Authorization`. That's the only reason the word matters for now.

## The problem with HTTP

With plain HTTP, your letter is like a **postcard**. There's no envelope.

Between your computer and the bank, the postcard passes through many hands:
- your home Wi-Fi router
- your internet company (Jio, Airtel, etc.)
- several other computers on the way

**Anyone along the way can read it**, including "Amit, password secret123". If you're on a café's free Wi-Fi, someone sitting next to you with the right software could see your password.

## What HTTPS adds

**HTTPS = HTTP + a locked envelope.** (The "S" stands for *Secure*.)

The letter you write is exactly the same. The difference is:

1. **Before sending, your computer checks the bank is really the bank.** The bank shows a kind of ID card (called a *certificate*), so a fake bank can't trick you.
2. **Your computer and the bank agree on a secret lock.** Only the two of them have the key.
3. **The letter goes inside the locked envelope.** People along the way can see *that* a letter is going to bank.com, but not what's written inside.
4. **The bank opens the envelope** and reads your letter normally.

## Side by side

| | HTTP | HTTPS |
|---|---|---|
| Like a... | Postcard | Sealed, locked envelope |
| Can people on the way read your password? | Yes | No |
| Do you know you're talking to the real website? | No | Yes (ID card check) |
| In your browser | `http://` (Chrome shows "Not secure") | `https://` with a lock icon 🔒 |

**The one thing to remember:** HTTPS doesn't change *what* you write in the letter. It only **protects the letter while it's traveling**. Once it reaches the bank, the bank reads your name and password normally.

When that part makes sense, the next step is: **what exactly goes in the "Here's who I am" line**, and the different ways of writing it. That's where Basic, API key and the others come in.



# Chapter 2: HTTP Protocol

Here's what any HTTP request looks like:

```
METHOD /path HTTP/1.1          ← request line
Host: server-name              ← header
Header-Name: value             ← header
Header-Name: value             ← header
                               ← empty line
body                           ← body (optional)
```

**Request line:** `METHOD /path HTTP/1.1`
- `METHOD`: the action. `GET`, `POST`, `PUT`, `DELETE`.
- `/path`: the resource on the server. Example: `/login`, `/orders/42`.
- `HTTP/1.1`: the protocol version.

**Headers:** `Name: value`, one per line.
- `Host` is required in HTTP/1.1. Its value is the server's domain name or IP address, with an optional port. Example: `api.example.com`, `192.168.1.10`, `localhost:8000`.
- Other headers are optional. Example: `Authorization`, `Content-Type`, `Content-Length`, `Accept`.

**Empty line:** required. It marks the end of the headers.

**Body:** optional. It's the data sent to the server. It's usually present with `POST` and `PUT`, and usually absent with `GET` and `DELETE`. If present, `Content-Length` (size in bytes) and `Content-Type` (format) headers describe it.

**Example:**

Here's examples of each method. All four act on the same thing: an order on an online shop's server.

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
The body holds the new order's data. The path is `/orders` (no ID), because the server assigns the new ID.

**PUT: update order 42**
```
PUT /orders/42 HTTP/1.1
Host: api.shop.com
Authorization: Bearer abc123
Content-Type: application/json
Content-Length: 33

{"item": "laptop", "quantity": 2}
```
The body holds the full updated order, which replaces what's stored for order 42.

**DELETE: remove order 42**
```
DELETE /orders/42 HTTP/1.1
Host: api.shop.com
Authorization: Bearer abc123

```
No body. The path says which order to remove.

| Method | Path | Body | Typical success response |
|---|---|---|---|
| GET | `/orders/42` | No | `200 OK` + order data |
| POST | `/orders` | Yes | `201 Created` + new order |
| PUT | `/orders/42` | Yes | `200 OK` + updated order |
| DELETE | `/orders/42` | No | `204 No Content` |

`Content-Length` is the exact byte count of the body: `{"item": "laptop", "quantity": 1}` is 33 bytes.

# Chapter 3: HTTP Syntax

Here's a real one. Say you open `https://example.com/about` in your browser. Your browser sends this text:

```
GET /about HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0 (Windows NT 10.0) Chrome/120.0
Accept: text/html
```

Line by line:

| Line | Plain meaning | Letter version |
|---|---|---|
| `GET /about HTTP/1.1` | "Please **give me** the `/about` page. I'm speaking HTTP version 1.1." | What I want |
| `Host: example.com` | Which website this is for | To: |
| `User-Agent: ...Chrome...` | What program is asking (here, the Chrome browser) | From: (what kind of sender) |
| `Accept: text/html` | "I'd like the answer as a web page" | Please reply in this format |

That's it. It's just a few lines of plain text.

**The server's reply** also looks like plain text:

```
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1256

<html>
  <body>About us...</body>
</html>
```

- `200 OK` means "Found it, here you go." (Other common codes: `404` = not found, `401` = I don't know who you are, `500` = server broke.)
- `Content-Type: text/html` means "What I'm sending is a web page."
- The **blank line** separates the labels from the actual content.
- Everything after it is the **actual page** (the body).

**A request that sends data**, like submitting a login form, uses `POST` instead of `GET` and has a body too:

```
POST /login HTTP/1.1
Host: example.com
Content-Type: application/json

{"username": "amit", "password": "secret123"}
```

- `GET` = "give me something"
- `POST` = "here's something, take it"

**And where does the "Here's who I am" line go?** It's just one more line among the labels:

```
GET /my-orders HTTP/1.1
Host: shop.com
Authorization: Basic YW1pdDpzZWNyZXQxMjM=
```

So the overall shape is always the same: **one line saying what you want, then some label lines, a blank line, and optionally some content.** HTTPS just puts this whole thing in the locked envelope before sending.


# Chapter 3 : Authentication Methods

Next is the **"Here's who I am" line**: the different ways your computer can prove who it is in the letter. We'll go one at a time, from simplest to smarter.

## Way 1: Basic, writing your name and password directly

This is the simplest way. Your computer writes:

> **Here's who I am:** amit, secret123

There's one small twist. Computers don't send it as plain words. They **scramble it into a code** (called *Base64*), so it looks like this:

> **Here's who I am:** Basic YW1pdDpzZWNyZXQxMjM=

**But that code isn't a lock.** It's like writing in pig-latin: anyone can turn it back into "amit, secret123" in one second. It just makes the text safe to send, not secret.

**How the bank checks it:**
1. Turns the code back into "amit, secret123"
2. Looks up "amit" in its records
3. Checks whether the password matches
4. Match means it's you; no match means "Sorry, I don't know you" (error **401**)

**The problem:** your **real password** goes inside every single letter. Using HTTPS (the locked envelope) protects it on the way, but your password is still being sent again and again. If one letter ever leaks, your password is gone.

## Way 2: Digest, proving you know the password without sending it

The smarter idea: **what if you never send the password at all?**

Here's how it works, as a story:

1. You knock on the bank's door: "I'm Amit."
2. The bank says: "OK, here's a random word: **banana42**. Mix it with your password and tell me the result."
3. You put your password and "banana42" into a **blender** (a math recipe called **MD5**) and get a jumbled result like `7f3a9c...`
4. You send only `7f3a9c...`
5. The bank has your password too, so it puts the same things in the same blender. Same result means it's really you.

**Why this is clever:**
- Your password never leaves your computer.
- The bank gives a **new random word every time**, so if someone copies `7f3a9c...`, it's useless tomorrow.

**So what is MD5?** It's just the blender: a recipe that turns any text into a jumbled fixed-length result, and you can't un-blend it back. The problem is that MD5 is an **old, weak blender**. Today's computers can crack it, so Digest is rarely used now. You'll mostly see it in old devices like routers and CCTV cameras.

## Way 3: API key, a special pass instead of your password

Now think about **apps** talking to servers, not humans. For example, your Python program wants to use the OpenAI or Google Maps service.

You don't want to put your *personal password* in your code. So the service gives you a **special pass**: a long random string like this:

> sk_live_9f8a7b6c5d4e3f2a1b...

Your program writes it in the letter:

> **X-API-Key:** sk_live_9f8a7b6c5d4e3f2a1b...

(`X-API-Key` is just a custom label name. Services can choose their own.)

**It's like a gym membership card:**
- The gym gives you a card. You show the card, not your Aadhaar, every time you enter.
- If you lose the card, the gym **cancels that card** and gives you a new one. Your identity is safe.
- You can have **separate cards** for different things: one for your laptop app, one for your server.
- The gym can track **how often each card is used** and limit it (e.g. 1,000 visits a day).

**How the server checks it:**
1. Reads the key from the letter
2. Looks it up in its list of issued keys
3. Found and not cancelled means it's allowed in; otherwise it gets error **401**

**The problem:** it's still like a card. **Whoever holds the card gets in.** If you accidentally put your key on GitHub, anyone can use it until you cancel it.

## The story so far

| Way | What goes in the letter | Real password sent? | Main weakness |
|---|---|---|---|
| Basic | Name + password (lightly coded) | Yes, every time | Password exposed often |
| Digest (MD5) | Blended result of password + random word | No | MD5 blender is weak and old |
| API key | A special pass the service gave you | No | Whoever has the pass gets in |

**Next:** **tokens**, a pass that **expires on its own** after an hour, like a movie ticket. After that comes how **two servers prove themselves to each other** with no human involved (the "service API" part).



