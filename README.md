# Auth labs: from Basic to OAuth

Notes (and later, runnable code) on how clients prove who they are, and what the server then allows.

## Contents

| Folder | Topic |
|---|---|
| [01_http_basics](01_http_basics/notes.md) | HTTP vs HTTPS (TLS), request/response shape, methods, statelessness, status codes |
| [02_basic_auths](02_basic_auths/notes.md) | Basic (Base64, password hashing) and Digest (nonce, MD5) |
| [03_api_key](03_api_key/notes.md) | API keys for apps and services |
| [04_tokens](04_tokens/notes.md) | Opaque tokens, JWT, login flow, refresh |
| [05_sessions_cookies](05_sessions_cookies/notes.md) | `Set-Cookie`, browser sessions |
| [06_oauth_code_flow](06_oauth_code_flow/notes.md) | "Sign in with Google", PKCE, OIDC |
| [07_service_to_service](07_service_to_service/notes.md) | Client credentials, HMAC, mTLS, IAM |
| [08_authorization](08_authorization/notes.md) | RBAC, ownership, ABAC, scopes, 401 vs 403 |
| [09_security](09_security/notes.md) | Attacks and defenses: CSRF, XSS token theft, IDOR, JWT and session pitfalls |

MCP authorization (built on 04, 06 and 08) now lives in its own project: `mcp-lab`.

## Where does the first credential come from?

Someone has to prove who they are at least once, with something the server already knows. The server can't issue a token to someone it can't identify.

| Who | First credential (used once) | Used after that |
|---|---|---|
| Human user | Username + password | Token |
| Developer using an API | Dashboard login → API key | API key |
| Server / program | Client ID + client secret | Token |
| AWS service | IAM role (set up by an admin) | Temporary credentials, auto-rotated |

- **Human:** sign up (server stores the password hash), log in once, then send only the token. Sometimes another service checks the password for you ("Sign in with Google", see 06).
- **Developer:** log in to the dashboard, click "Create API key", and the key is shown once.
- **Server or program:** an admin registers the app with the login server and gets `client_id` + `client_secret`. This is the machine version of username + password.
- **AWS:** an admin attaches a role to the Lambda/EC2. AWS then gives the running machine temporary credentials automatically, so you hold no secret at all.

The pattern is always the same: **a long-lived secret is used rarely to get a short-lived pass, and the short-lived pass is used often.**

## Status
- Notes: 01–09 done (MCP auth moved to `mcp-lab`)
- Code: not started (notes only for now)
