# HTTP basics

## What is HTTP?

When you open a website or an app fetches data, two computers are talking:
- **Your computer** (the one asking), called the **client**
- **The other computer** (the one answering), called the **server**

They need an agreed way to talk. **HTTP is that agreed language**: a set of rules for how to ask for something and how to reply.

### Think of it like sending a letter

Say you want your bank balance. Your computer writes a short letter to the bank's computer:

> **To:** bank.com
> **I want:** my account balance
> **Here's who I am:** Amit, password secret123

The bank's computer reads the letter and writes back:

> **Here you go:** ₹50,000

HTTP is **a letter going out (a request) and a letter coming back (a response).**

The lines at the top of the letter ("To", "Here's who I am") are labels with some info next to them. In tech these labels are called **headers**. The "Here's who I am" line is the one called `Authorization`. That's the only reason the word matters for now.

## The problem with HTTP

With plain HTTP, your letter is like a **postcard**. There's no envelope.

Between your computer and the bank, the postcard passes through many hands:
- your home Wi-Fi router
- your internet company (Jio, Airtel, etc.)
- several other computers on the way

**Anyone along the way can read it**, including "Amit, password secret123". On a café's free Wi-Fi, someone sitting next to you with the right software could see your password.

## What HTTPS adds

**HTTPS = HTTP + a locked envelope.** (The "S" stands for *Secure*.)

The letter you write is exactly the same. The difference is:

1. **Before sending, your computer checks the bank is really the bank.** The bank shows an ID card (a *certificate*), so a fake bank can't trick you.
2. **Your computer and the bank agree on a secret lock.** Only the two of them have the key.
3. **The letter goes inside the locked envelope.** People along the way can see *that* a letter is going to bank.com, but not what's written inside.
4. **The bank opens the envelope** and reads your letter normally.

| | HTTP | HTTPS |
|---|---|---|
| Like a... | Postcard | Sealed, locked envelope |
| Can people on the way read your password? | Yes | No |
| Do you know you're talking to the real website? | No | Yes (ID card check) |
| In your browser | `http://` (Chrome shows "Not secure") | `https://` with a lock icon 🔒 |

**The one thing to remember:** HTTPS doesn't change *what* you write in the letter. It only **protects the letter while it's traveling**. Once it reaches the bank, the bank reads your name and password normally.

## The shape of an HTTP request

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

**Body:** optional. It's the data sent to the server. It's usually present with `POST` and `PUT`, and usually absent with `GET` and `DELETE`. If present, `Content-Length` (size in bytes) and `Content-Type` (format) describe it.

So the overall shape is always the same: **one line saying what you want, then some label lines, a blank line, and optionally some content.** HTTPS just puts this whole thing in the locked envelope before sending.

## The four methods, on one online shop's orders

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

| Method | Meaning | Path | Body | Typical success response |
|---|---|---|---|---|
| GET | "give me something" | `/orders/42` | No | `200 OK` + order data |
| POST | "here's something, take it" | `/orders` | Yes | `201 Created` + new order |
| PUT | replace what's stored | `/orders/42` | Yes | `200 OK` + updated order |
| DELETE | remove it | `/orders/42` | No | `204 No Content` |

`Content-Length` is the exact byte count of the body: `{"item": "laptop", "quantity": 1}` is 33 bytes.

## A real request, line by line

You open `https://example.com/about` in your browser. It sends:

```
GET /about HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0 (Windows NT 10.0) Chrome/120.0
Accept: text/html
```

| Line | Plain meaning | Letter version |
|---|---|---|
| `GET /about HTTP/1.1` | "Please **give me** the `/about` page. I'm speaking HTTP version 1.1." | What I want |
| `Host: example.com` | Which website this is for | To: |
| `User-Agent: ...Chrome...` | What program is asking (here, the Chrome browser) | From: (what kind of sender) |
| `Accept: text/html` | "I'd like the answer as a web page" | Please reply in this format |

**The server's reply** is also plain text:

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
- The **blank line** separates the labels from the actual content (the body).

The "Here's who I am" line is just one more header, e.g. `Authorization: Basic YW1pdDpzZWNyZXQxMjM=`. What goes in it is the subject of the next folders, starting with [02_basic_auths](../02_basic_auths/notes.md).
