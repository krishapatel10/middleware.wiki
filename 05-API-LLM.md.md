# 05 API: LLM Review

This page documents the endpoint used to directly call the LLM service.  
This endpoint is typically used internally or for testing.


## Authentication

All endpoints require a JWT token:
```
Authorization: Bearer <token>
```

## POST /llmreview  
Send text to the LLM for evaluation and receive structured output.

**Path**
```
POST /llmreview
```
**Description**  
Calls the LLM service, validates the response, and returns structured JSON.  
Does not create or update database records.


## Request Body

```json
{
  "review_text": "The explanation is unclear and does not reference the rubric.",
  "temperature": 0.3,
  "max_attempts": 2
}
```
Fields
```mermaid
classDiagram
    class LLMReviewRequest {
        string review_text
        float temperature
        int max_attempts
    }

    LLMReviewRequest : review_text (required)
    LLMReviewRequest : temperature (optional)
    LLMReviewRequest : max_attempts (optional)
```
Response (200 OK)
```
{
  "improved_feedback": "The explanation could be clearer. Consider referencing the rubric directly to justify your points.",
  "score_suggestion": 3,
  "raw_output": "{...raw model text...}",
  "tokens_used": 142
}
```
## Error (422 Unprocessable Entity)
Returned when the model fails to return valid JSON after all attempts.
```
{
  "error": {
    "code": "INVALID_MODEL_OUTPUT",
    "message": "The model did not return valid JSON.",
    "attempts": 2
  }
}
```
## Error (502 Bad Gateway)
Returned when the LLM provider fails or is unreachable.
```
{
  "error": {
    "code": "LLM_PROVIDER_ERROR",
    "message": "The LLM provider returned an unexpected error."
  }
```
