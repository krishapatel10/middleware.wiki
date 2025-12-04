
# 04 API: Error Handling

All endpoints follow a consistent error response format.



## Standard Error Format

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable message.",
    "retryable": false
  }
}
```
## Common Error Codes

**INVALID_PAYLOAD**

Request body is missing fields or fails schema validation.
```
{
  "error": {
    "code": "INVALID_PAYLOAD",
    "message": "Request body is invalid."
  }
}
```
**UNAUTHORIZED**

JWT missing or invalid.
```
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Missing or invalid authentication."
  }
}
```
**NOT_FOUND**

Requested review does not exist.
```
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Review not found."
  }
}
```
**LLM_ERROR**

Model returned invalid or unusable output.
```
{
  "error": {
    "code": "LLM_ERROR",
    "message": "The LLM returned an invalid response.",
    "retryable": true
  }
}
```
**PROVIDER_FAILURE**

The LLM provider failed or was unreachable.
```
{
  "error": {
    "code": "PROVIDER_FAILURE",
    "message": "The LLM provider encountered an error."
  }
}
```
**RATE_LIMIT**

Too many requests.
```
{
  "error": {
    "code": "RATE_LIMIT",
    "message": "Too many requests. Please retry later."
  }
}
```
