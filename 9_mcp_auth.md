Mostly, but not completely. What we covered is the base MCP auth is built on: HTTP, Bearer tokens, JWTs, the OAuth code flow with PKCE, scopes, and 401 vs 403. MCP adds some specific rules on top of that, and you need those to build it correctly.

## What you already have

| Concept from our lessons | How MCP uses it |
|---|---|
| Bearer token in the `Authorization` header | Required on **every** request to the MCP server |
| OAuth authorization code flow + PKCE | The standard flow for an MCP client to get a token |
| JWT verification (signature, `exp`, `aud`) | The MCP server validates every token |
| Scopes, 401 vs 403 | Used for tool and resource permissions |
| Client credentials | For agents acting on their own behalf (no user) |

## What MCP adds

**1. Roles are fixed.** An MCP client acts as an OAuth 2.1 client, making protected resource requests on behalf of a resource owner. The authorization server is responsible for interacting with the user (if necessary) and issuing access tokens for use at the MCP server. The MCP server only validates tokens. It doesn't issue them. Earlier revisions treated the MCP server as its own authorization server; the 2025-06-18 revision reclassified MCP servers as OAuth resource servers, and that is the model today.

**2. Discovery starts from a 401.** The client knows nothing at first. The server's 401 tells it where to look:
```
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer resource_metadata="https://mcp.example.com/.well-known/oauth-protected-resource", scope="files:read"
```
MCP servers **MUST** implement OAuth 2.0 Protected Resource Metadata ([RFC9728](https://datatracker.ietf.org/doc/html/rfc9728)). MCP clients **MUST** use OAuth 2.0 Protected Resource Metadata for [authorization server discovery]. The client fetches that URL and gets back JSON like:
```json
{
  "resource": "https://mcp.example.com",
  "authorization_servers": ["https://auth.example.com"],
  "scopes_supported": ["files:read"]
}
```
Then it fetches the authorization server's metadata (`/.well-known/oauth-authorization-server` or `/.well-known/openid-configuration`) to find the authorize and token endpoints.

**3. Client registration.** An AI client (Claude, Cursor, your agent) usually has no prior relationship with your authorization server, so it needs a `client_id` first. Under Client ID Metadata Documents (CIMD), the client_id is an HTTPS URL that serves the client's metadata as JSON. DCR is deprecated and retained only for backwards compatibility. The order is: pre-registered credentials first, then CIMD, then DCR.

**4. The `resource` parameter (audience binding).** This is new compared to our lessons. The `resource` parameter **MUST** be included in both authorization requests and token requests, and it must be the MCP server's URL, e.g. `&resource=https%3A%2F%2Fmcp.example.com`. On the server side, MCP servers **MUST** validate that access tokens were issued specifically for them as the intended audience. In practice, check that `aud` in the JWT equals your server's URL.

**5. No token passthrough.** MCP servers **MUST** only accept tokens that are valid for use with their own resources. MCP servers **MUST NOT** accept or transit any other tokens. If your MCP server calls GitHub or Salesforce behind the scenes, it must use **its own** credentials for that service, never forward the client's token. Forwarding it creates the "confused deputy" problem.

**6. Step-up for more scopes.** If a token lacks permission for a tool, the server returns:
```
HTTP/1.1 403 Forbidden
WWW-Authenticate: Bearer error="insufficient_scope", scope="files:write", resource_metadata="https://mcp.example.com/.well-known/oauth-protected-resource"
```
The client then re-authorizes with its old scopes plus the new ones.

**7. Issuer check on the callback.** The client must record the authorization server's `issuer` and Compare to the recorded issuer using simple string comparison against the `iss` parameter returned with the authorization code. This prevents mix-up attacks.

**8. STDIO is different.** Implementations using an STDIO transport **SHOULD NOT** follow this specification, and instead retrieve credentials from the environment. A local MCP server reads an API key from an environment variable, with no OAuth involved.

## For a multi-team gateway like yours, you'll also design these yourself

The spec doesn't define them:
- **Per-tool authorization:** which team or user can call which tool, using scopes plus RBAC or ABAC at the gateway
- **Downstream credentials:** how the gateway gets its own tokens for backend systems (client credentials, IAM roles, or a secrets manager)
- **Audit logging:** who called which tool with which arguments
- **Enterprise SSO:** an optional extension, Cross App Access. Auth0 says it adds Cross App Access to shift authorization from the individual to the organization

The current spec version is **2026-07-28**. Read the authorization page and its Security Considerations page next. With what you've learned here, they'll read clearly.