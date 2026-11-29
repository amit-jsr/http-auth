# MCP authorization

MCP (Model Context Protocol) auth is built on what the earlier folders cover: HTTP, Bearer tokens, JWTs, the OAuth code flow with PKCE, scopes, and 401 vs 403. MCP adds some specific rules on top, and a correct implementation needs them.

## What MCP reuses

| Concept | Folder | How MCP uses it |
|---|---|---|
| Bearer token in the `Authorization` header | [04_tokens](../04_tokens/notes.md) | Required on **every** request to the MCP server |
| OAuth authorization code flow + PKCE | [06_oauth_code_flow](../06_oauth_code_flow/notes.md) | The standard flow for an MCP client to get a token |
| JWT verification (signature, `exp`, `aud`) | [04_tokens](../04_tokens/notes.md) | The MCP server validates every token |
| Scopes, 401 vs 403 | [08_authorization](../08_authorization/notes.md) | Used for tool and resource permissions |
| Client credentials | [07_service_to_service](../07_service_to_service/notes.md) | For agents acting on their own behalf (no user) |

## What MCP adds

**1. The roles are fixed.** The MCP client is an OAuth 2.1 client making protected-resource requests on behalf of the user. A separate **authorization server** talks to the user and issues the access tokens. The **MCP server only validates tokens; it never issues them.** Earlier spec revisions treated the MCP server as its own authorization server. The 2025-06-18 revision reclassified it as an OAuth *resource server*, and that is the model today.

**2. Discovery starts from a 401.** The client knows nothing at first. The server's 401 tells it where to look:
```
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer resource_metadata="https://mcp.example.com/.well-known/oauth-protected-resource", scope="files:read"
```
MCP servers **must** implement OAuth 2.0 Protected Resource Metadata ([RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728)), and clients **must** use it to discover the authorization server. Since the 2025-11-25 revision the `WWW-Authenticate` header is optional: if it's missing, the client falls back to the `.well-known` URL. The client fetches the metadata and gets JSON like:
```json
{
  "resource": "https://mcp.example.com",
  "authorization_servers": ["https://auth.example.com"],
  "scopes_supported": ["files:read"]
}
```
It then fetches the authorization server's metadata (`/.well-known/oauth-authorization-server` or `/.well-known/openid-configuration`) to find the authorize and token endpoints.

**3. Client registration.** An AI client (Claude, Cursor, your own agent) usually has no prior relationship with the authorization server, so it needs a `client_id` first. With Client ID Metadata Documents (CIMD), the `client_id` is an HTTPS URL that serves the client's metadata as JSON. Dynamic Client Registration (DCR) is kept only for backwards compatibility. The order to try is: pre-registered credentials, then CIMD, then DCR.

**4. The `resource` parameter (audience binding).** This is the main new idea compared to plain OAuth. The client **must** send `resource` in both the authorization request and the token request, set to the MCP server's canonical URL (RFC 8707):
```
&resource=https%3A%2F%2Fmcp.example.com
```
On the server side, the MCP server **must** check that the token was issued for it. In practice: `aud` in the JWT equals your server's URL, otherwise reject it.

**5. No token passthrough.** An MCP server must accept only tokens meant for itself, and must never forward the client's token to another service. If your MCP server calls GitHub or Salesforce behind the scenes, it uses **its own** credentials for that service. Forwarding the client's token creates the "confused deputy" problem.

**6. Step-up for more scopes.** If a token lacks permission for a tool, the server returns:
```
HTTP/1.1 403 Forbidden
WWW-Authenticate: Bearer error="insufficient_scope", scope="files:write", resource_metadata="https://mcp.example.com/.well-known/oauth-protected-resource"
```
The client then re-authorizes with its old scopes plus the new ones.

**7. Issuer check on the callback.** The client records the authorization server's `issuer`. When the authorization code comes back, it compares the returned `iss` parameter to the recorded issuer with a plain string comparison. This prevents mix-up attacks.

**8. Transport rules that follow from this.** The client sends the access token in the `Authorization: Bearer` header on **every** HTTP request, even within one logical session, and **never in the URI query string** (it would leak into logs). PKCE must use `S256`, and redirect URIs must be `localhost` or HTTPS. The authorization server also advertises its `iss` per RFC 9207, which is what the issuer check in item 7 compares against.

**9. STDIO servers are different.** A local MCP server using the STDIO transport should not follow this flow. It reads credentials from the environment instead, for example an API key from an environment variable, with no OAuth involved.

## What the spec leaves to you

For a gateway shared by several teams, you design these yourself:
- **Per-tool authorization:** which team or user can call which tool, using scopes plus RBAC or ABAC at the gateway (see [08_authorization](../08_authorization/notes.md))
- **Downstream credentials:** how the gateway gets its own tokens for backend systems (client credentials, IAM roles, or a secrets manager)
- **Audit logging:** who called which tool, with which arguments
- **Enterprise SSO:** an optional extension, Cross App Access, shifts authorization from the individual user to the organization

## Sources
- [MCP Authorization, spec 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)
- [MCP Authorization security considerations, spec 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations)
- [Understanding authorization in MCP (tutorial)](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/authorization)
