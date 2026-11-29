# Service-to-service authentication

One server (Service A, e.g. an order service) calls another (Service B, e.g. a payment service). No human logs in, so Service A has to prove its identity to Service B.

Service B can also accept a plain **API key**, covered in [03_api_key](../03_api_key/notes.md) (service keys work the same way as personal keys). The 4 methods below are the other standard ones.

### Method 1: OAuth 2.0 client credentials

This is the server version of "log in once, get a token."

**Setup (once):** an admin registers Service A with an authorization server (Cognito, Okta, Keycloak). It's given:
```
client_id:     service-a
client_secret: s3cr3t
```

**Step 1: Service A requests a token**
```
POST /oauth2/token HTTP/1.1
Host: auth.company.com
Authorization: Basic c2VydmljZS1hOnMzY3IzdA==
Content-Type: application/x-www-form-urlencoded
Content-Length: 47

grant_type=client_credentials&scope=orders.read
```
- `Authorization: Basic ...` = Base64 of `service-a:s3cr3t` (the client_id and client_secret). This is the `client_secret_basic` method. Servers may also accept the credentials in the body (`client_secret_post`), or, more securely, a signed JWT assertion (`private_key_jwt`), which avoids sending a shared secret at all.
- `grant_type=client_credentials` = "I'm a service, not a user."
- `scope=orders.read` = the permission being requested.
- `Content-Type: application/x-www-form-urlencoded` = the body format is `key=value&key=value`. The OAuth standard requires this format for token requests.

**Step 2: the authorization server responds**
```
HTTP/1.1 200 OK
Content-Type: application/json

{"access_token": "eyJhbGciOiJSUzI1NiJ9...", "token_type": "Bearer", "expires_in": 3600}
```
- The token is a JWT signed with RS256 (the auth server's private key), and it expires in 3600 seconds.

**Step 3: Service A calls Service B with the token**
```
GET /orders/42 HTTP/1.1
Host: orders.internal.com
Authorization: Bearer eyJhbGciOiJSUzI1NiJ9...
```

**Step 4: Service B verifies the token**
- It verifies the signature using the auth server's **public key**, which the auth server publishes at a URL called JWKS, e.g. `https://auth.company.com/.well-known/jwks.json`.
- It checks `exp`, `iss` (the expected auth server), `aud` (the token is meant for *this* service), and that `scope` includes `orders.read`.
- It caches the JWKS keys (selected by the token's `kid`), so it needs no per-request call to the auth server or a database, and it never sees the client_secret.
- The token is a JWT here, but it could also be opaque. Then Service B would call the auth server's introspection endpoint (RFC 7662) on each request or cache the result.

**Secret sent:** once per hour (when getting a token), not on every request.

### Method 2: HMAC request signing

The secret is never sent. Service A sends a signature computed from the request.

**Setup (once):** both services store the same secret, for example:
```
key_id: svc-a-key-1
secret: k9Xs2pQ7
```

**Service A builds the signature:**
```
1. body_hash      = SHA256('{"item": "laptop", "quantity": 1}')
                  = adb900479d2e7cfbf31b14ae1269ed2c758a12b93c19c968cb1fec5c6430dcc0

2. string_to_sign = "POST\n/orders\n1764441000\n" + body_hash
                    (method, path, timestamp, body hash, each on its own line)

3. signature      = HMAC-SHA256("k9Xs2pQ7", string_to_sign)
                  = ba260d4b3fa62b9fdc60500254e31d77831961a8a03f2ba2eadcb1a3093b1bfd
```

**Service A sends:**
```
POST /orders HTTP/1.1
Host: orders.internal.com
X-Key-Id: svc-a-key-1
X-Timestamp: 1764441000
X-Signature: ba260d4b3fa62b9fdc60500254e31d77831961a8a03f2ba2eadcb1a3093b1bfd
Content-Type: application/json
Content-Length: 33

{"item": "laptop", "quantity": 1}
```

**Service B verifies:**
```
1. Look up the secret for key_id svc-a-key-1 → k9Xs2pQ7
2. Check the timestamp is within ±5 minutes of now → otherwise reject (limits replays)
3. Rebuild string_to_sign from the received method, path, timestamp and body
4. Compute HMAC-SHA256(secret, string_to_sign)
5. Compare with X-Signature using a constant-time comparison → match = authentic and unmodified; otherwise 401
```

What this guarantees:
- **The secret never travels**, only the signature.
- **The body can't be altered:** changing even 1 character changes body_hash, so the signature fails.
- **Old requests are only replayable inside the time window:** the timestamp is part of the signature, so an attacker can't resend a captured request later. To block replays *within* the ±5 minutes, the server must also remember recently seen signatures or a per-request nonce.

Limits to be aware of:
- Both sides hold the **same** secret, so Service B could forge a request "from" Service A. There's no way to prove which side signed it (no non-repudiation). Asymmetric signatures (public/private keys) remove that.
- Only the parts you put in `string_to_sign` are protected. Here, query parameters and headers other than the timestamp are not, so real schemes (like SigV4) sign them too.

The header names (`X-Key-Id`, `X-Signature`) differ by provider. AWS SigV4 uses this same approach with more fields in the string to sign, and sends the result as `Authorization: AWS4-HMAC-SHA256 Credential=..., SignedHeaders=..., Signature=...`.

### Method 3: mTLS (mutual TLS)

Authentication happens in the TLS layer, before any HTTP text is sent. No auth header is used.

- **Normal HTTPS:** only the server shows a certificate.
- **mTLS:** both sides show certificates.

**Setup:**
```
1. A company certificate authority (CA) issues a certificate to each service
2. Each service holds: its certificate (public) + its private key (never leaves the machine)
3. Each service trusts the company CA
```

**On connection:**
```
1. Service B sends its certificate → Service A verifies it was signed by the CA
2. Service B asks for Service A's certificate
3. Service A sends its certificate and proves it holds the matching private key
   (it signs handshake data with the private key; B checks with the certificate's public key)
4. Service B verifies A's certificate was signed by the CA → reads the service identity from it (the SAN field, or a SPIFFE ID such as `spiffe://company/service-a`)
5. The encrypted connection is established → normal HTTP requests follow, with no Authorization header
```

**Secret sent:** never. The private key stays on the machine.

**Operational cost:** certificates expire and must be rotated (service meshes like Istio and Linkerd automate this with short-lived certificates), and revocation is hard, which is another reason for short lifetimes. The protection also ends wherever TLS terminates: if a proxy or load balancer decrypts the traffic, the next hop needs its own mTLS or another mechanism.

### Method 4: Cloud IAM role (AWS)

**Setup:** an admin attaches an IAM role to Service A's Lambda or EC2, with a policy like:
```json
{"Effect": "Allow", "Action": "execute-api:Invoke", "Resource": "arn:aws:execute-api:...:orders-api/*"}
```

**At runtime:**
```
1. AWS automatically provides temporary credentials to the Lambda/EC2
   (access key + secret key + session token, rotated automatically, valid for hours)
2. The AWS SDK signs each request with SigV4 (HMAC, same idea as Method 2)
3. Service B (API Gateway with IAM auth) verifies the signature through AWS
   and checks the role's policy
```

**Secret stored in code or config:** none. AWS delivers and rotates the credentials.

### Comparison

| Method | Secret sent over network | Body tamper protection | Replay protection | Setup effort |
|---|---|---|---|---|
| API key | Every request | No | No | Low |
| OAuth client credentials | Once per token (e.g. hourly) | No | Token expiry | Medium |
| HMAC signing | Never | Yes | Time window (add nonces for strict) | Medium |
| mTLS | Never | Yes (TLS, per connection) | Yes (TLS) | High (certificates) |
| AWS IAM role | Never | Yes (SigV4) | Yes | Low on AWS |

**Typical usage:**
- Calling a third-party API → API key
- Microservices with a central login server → OAuth client credentials
- Webhooks (Stripe, GitHub) and AWS APIs → HMAC signing
- Banking or service mesh → mTLS
- Services running inside AWS → IAM role