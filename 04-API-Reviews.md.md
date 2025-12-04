# 04 API: Reviews

This page documents all Review-related API endpoints used by Expertiza.


## POST /reviews  
Create a new review and queue LLM processing.

**Path**
```
POST /reviews
```
**Request Body**
```json
{
  "review_text": "The introduction is unclear and could use more detail.",
  "assignment_id": 12,
  "reviewer_id": 42,
  "metadata": {
    "course": "CSC517"
  }
}
```
Response (201 Created)
```json
{
  "id": 101,
  "review_text": "The introduction is unclear and could use more detail.",
  "status": "queued",
  "created_at": "2025-12-04T10:15:23Z"
}
```
## GET /reviews/{id}
Retrieve a review and any LLM-generated output.

**Path**
```
GET /reviews/{id}
```
Response (200 OK)
```json
{
  "id": 101,
  "review_text": "The introduction is unclear and could use more detail.",
  "status": "complete",
  "generated_feedback": "The introduction lacks clarity. Consider adding an example.",
  "score_suggestion": 3,
  "tokens_used": 118,
  "created_at": "2025-12-04T10:15:23Z",
  "updated_at": "2025-12-04T10:16:40Z"
}
```
## POST /reviews/{id}/accept
Accept and finalize a processed review.

**Path**
```
POST /reviews/{id}/accept
```
Request Body
```json
{
  "final_score": 4,
  "final_feedback": "Accepted with adjustments."
}
```
Response (200 OK)
```json
{
  "id": 101,
  "status": "accepted",
  "final_score": 4,
  "final_feedback": "Accepted with adjustments."
}
```
## POST /reviews/{id}/trigger
Requeue the review for reprocessing.

**Path**
```
POST /reviews/{id}/trigger
```
Request Body (optional)
```json
{
  "reason": "model-update"
}
```
Response (202 Accepted)
```json
{
  "message": "Reprocessing scheduled",
  "review_id": 101,
  "status": "queued"
}
```
## Error Format
```json
{
  "error": {
    "code": "LLM_ERROR",
    "message": "The model returned an invalid response.",
    "retryable": true
  }
}
```


## Authentication

All endpoints require a JWT token:
```
Authorization: Bearer <token>
````

