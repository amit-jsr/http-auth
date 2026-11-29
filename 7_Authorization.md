## Authorization: deciding what you're allowed to do

At this point the server already knows **who** you are (from the token, cookie, API key or signature). Authorization answers: **may this identity do this action on this resource?**

### Where it happens in the code

```
Request arrives
  ↓
1. Authentication: read the credential → identify the user   → fail = 401
  ↓
2. Authorization: check the permission                       → fail = 403
  ↓
3. Run the actual logic (read the DB, return data)
```

### 401 vs 403

**401: identity unknown**
```
GET /orders/42 HTTP/1.1
Host: api.shop.com
(no Authorization header, or an expired or invalid token)
```
```
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="invalid_token"
```
- It means "I don't know who you are. Authenticate and try again."
- `WWW-Authenticate` tells the client which scheme to use.

**403: identity known, permission denied**
```
DELETE /orders/42 HTTP/1.1
Host: api.shop.com
Authorization: Bearer <valid token for amit, role=customer>
```
```
HTTP/1.1 403 Forbidden
Content-Type: application/json

{"error": "customers cannot delete orders"}
```
- It means "I know you're amit. You're not allowed to do this." Retrying with the same credential won't help.

**Sometimes 404 instead of 403:** if amit requests someone else's order, many APIs return `404 Not Found` so that they don't reveal that the order exists.

### The decision always uses 3 inputs

```
WHO      (subject)   → amit, role=customer
ACTION              → DELETE
WHAT     (resource)  → order 42, owned by user ravi
```
Authorization is a function: `allowed(subject, action, resource) → true / false`.

### Model 1: Role-Based Access Control (RBAC)

Users get **roles**, and roles get **permissions**.

```
roles table:
role      | permissions
customer  | orders:read, orders:create
support   | orders:read, orders:update
admin     | orders:read, orders:create, orders:update, orders:delete

user_roles table:
user  | role
amit  | customer
neha  | admin
```

The check:
```python
def can(user, permission):
    return permission in permissions_for_role(user.role)

# DELETE /orders/42 by amit
can(amit, "orders:delete")   # False → 403
```

- **Good for:** most applications. It's simple and easy to audit.
- **Limitation:** roles alone can't express "only *your own* orders."

### Model 2: Ownership (resource-level checks)

The rule depends on the **specific resource**, not just the role.

```python
order = db.get_order(42)        # order.owner_id = "ravi"

if user.role != "admin" and order.owner_id != user.id:
    return 403                  # amit isn't the owner
```

**This check is the one most often forgotten.** Without it:
```
GET /orders/42  with amit's valid token
→ returns ravi's order
```
That's the **IDOR** vulnerability (Insecure Direct Object Reference), covered in #4.

The correct way is often to filter directly in the query:
```sql
SELECT * FROM orders WHERE id = 42 AND owner_id = 'amit';
-- no row → return 404
```

### Model 3: Attribute-Based Access Control (ABAC)

Decisions use **attributes** of the user, the resource and the context.

```
Rule: allow orders:update
  if user.department == order.department
  and order.status == "pending"
  and request.time between 09:00 and 18:00
```

- **Good for:** complex enterprise rules (insurance, banking, healthcare).
- **Tools:** OPA (Open Policy Agent), AWS Cedar / Verified Permissions, Casbin.

### Model 4: Scopes (permissions attached to a token)

Scopes limit **what a token can do**, regardless of what the user could do.

The token payload:
```json
{"sub": "amit", "scope": "orders:read", "exp": 1764444600}
```

The check:
```python
if "orders:create" not in token.scope.split():
    return 403
```
```
HTTP/1.1 403 Forbidden
WWW-Authenticate: Bearer error="insufficient_scope", scope="orders:create"
```

**Role vs scope:**
- A **role** answers: what is this **user** allowed to do?
- A **scope** answers: what is this **token** allowed to do?
- Final permission = role ∩ scope. Example: neha is an admin, but a third-party app got a token from her with only `orders:read`, so that app can only read.

### Model 5: Policy documents (AWS IAM)

Permissions are written as JSON policies attached to users or roles:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::invoices-bucket/*"
    },
    {
      "Effect": "Deny",
      "Action": ["s3:DeleteObject"],
      "Resource": "*"
    }
  ]
}
```

How AWS evaluates a request:
```
1. Default: DENY everything
2. Any explicit "Deny" that matches → DENY (it always wins)
3. Any "Allow" that matches → ALLOW
4. Otherwise → DENY
```

### Where to place authorization checks

| Location | What it checks | Example |
|---|---|---|
| API gateway | Coarse: valid token, required scope | API Gateway + Cognito authorizer |
| Middleware | Role-level permissions | `@require_permission("orders:delete")` |
| Handler / query | Resource-level: ownership, attributes | `WHERE owner_id = current_user` |

Good practice:
- **Deny by default.** Anything not explicitly allowed is refused.
- **Check on the server, every time.** Hiding a button in the UI isn't authorization.
- **Check at the resource level,** not only the role level.

### Comparison

| Model | Decides using | Example rule | Typical use |
|---|---|---|---|
| RBAC | User's role | Admins can delete | Most apps |
| Ownership | Resource's owner | Users read their own orders | Any multi-user app |
| ABAC | Attributes and context | Same department, office hours | Enterprise rules |
| Scopes | Token's granted permissions | Token can only read | OAuth, third-party apps |
| IAM policies | JSON Allow/Deny statements | Allow s3:GetObject | Cloud resources |

**Next:** #4, security attacks on auth: CSRF, XSS token theft and IDOR.