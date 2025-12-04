# 04 API: Authentication (JWT)

All API endpoints require a valid JWT passed in the header:

Authorization: Bearer <token>

The middleware verifies:

- Token signature
- Issuer
- Expiration
- Required claims (e.g., reviewer_id or system identifier)

### Expected Claims

```
| Claim        |                           Description                |
|--------------|------------------------------------------------------|
| `iss`        | Must match the configured issuer (e.g., "expertiza") |
| `exp`        |                     Token expiration                 |
| `role`.      |         Optional: reviewer, system, instructor       |
|`reviewer_id` |    Optional: identifies the requesting user.         |
```
### Error (401 Unauthorized)

```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Missing or invalid JWT."
  }
}
```
