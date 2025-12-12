

## Component Overview

The middleware consists of six main components. Each of them plays a specific role and corresponds to real code within the `mcp/` directory.

### Flow of middle ware 

1. **Expertiza Sends Review:**   
Expertiza submits a review through the API to middleware whenever it needs an LLM-processed review.   → See: [Request Flow](01-Introduction#architecture-overview)

2. **FastAPI Application Receives Request**  
   The middleware validates input and stores the review in PostgreSQL.  → See: [FastAPI Application](#1-fastapi-application)

3. **Background Worker Queues and Processes Job**  
   The review is marked as "queued" and later picked up for LLM processing.  → See: [Background Job Processor](#3-background-job-processor)

4. **LLM Service Builds Prompt and Calls Provider**  
   The structured prompt is created, and the LLM generates a JSON response.  → See: [LLM Service Layer](#2-llm-service-layer)

5. **Middleware Saves Structured Output →**  
   The processed LLM feedback is validated and written to the database.   See: [PostgreSQL Database](#4-postgresql-database)

6. **Expertiza Fetches Results **  
   Expertiza retrieves the processed review using `GET /reviews/{id}`.   See: [Request Flow](#request-flow)

---

### 1. FastAPI Application

The FastAPI application is the gateway through which Expertiza communicates with the middleware.  
It exposes REST API endpoints, parses and validates incoming data, and queues background jobs for long-running LLM tasks.

When Expertiza sends a POST /reviews request, FastAPI receives the request and validates it using Pydantic models defined in `mcp/schemas.py`. These models specify exactly which fields are required (such as `review_text`, `assignment_id`, `reviewer_id`, and any metadata) and enforce their correct types. If any field is missing or incorrect, FastAPI automatically rejects the request with a clear validation error before any processing happens. Once the data passes validation, the API saves the review into the PostgreSQL database using the CRUD functions in `mcp/db/crud.py`. The API does not call the LLM directly; instead, after the review is saved, it schedules a background processing task by sending the review ID to the orchestrator in `mcp/services/orchestrator.py`. This design ensures that the HTTP request stays fast and non-blocking while the heavy LLM work happens asynchronously in the background.


- `mcp/app.py` — initializes the FastAPI app, mounts routers, and configures middleware.
- `mcp/routes/` — contains all review-related API endpoints.
- `mcp/schemas.py` — defines request and response validation models using Pydantic.


---

### 2. Background Job Processor

Long-running operations, such as LLM evaluation, are handled by the background worker.  
Expertiza must not wait for an LLM call to finish—so the middleware queues every review request and processes it in the background.

HOW it works:

1. When a review is created, the API writes a row into the database with status `"queued"`.
2. The API then schedules a background task by calling the orchestrator and passing the review’s ID.
3. The orchestrator loads the review from the database using CRUD functions in `mcp/db/crud.py`.
4. It updates the status to `"processing"` and saves it.
5. It calls the prompt builder, which returns the structured prompt.
6. It calls the LLM client to send the prompt and wait for the model's response.
7. Once the response returns, the orchestrator uses utility functions to parse and validate the JSON.
8. It writes the processed result back to the database (feedback, suggested score, tokens used, timestamps).
9. It updates the status to `"complete"`.

- `mcp/services/orchestrator.py` — the central processing engine.
- `mcp/routes/reviews.py` — adds jobs to the queue when new reviews are submitted.

---
### 3. LLM Service Layer

The LLM service layer is responsible for everything related to interacting with external AI models. It builds structured prompts, sends them to the configured LLM provider, and ensures the returned output is properly formatted JSON.

The background worker passes the review text and metadata to the prompt builder. The prompt builder returns a structured prompt string. The LLM client sends this prompt to the provider using an HTTP request. The provider returns a response, often raw text. Utility functions clean and validate the response. The final polished JSON is returned to the orchestrator.

Everything in the LLM service layer exists to ensure the LLM produces predictable, safe, structured output.
- `mcp/services/prompt.py` — defines the structure and templates for prompts.
- `mcp/services/llm_client.py` — makes the actual API call to the LLM provider.
- `mcp/services/utils.py` — assists with cleaning, formatting, and validating LLM outputs.

---


### 4. PostgreSQL Database


The database workflow is driven by SQLAlchemy’s async ORM. Every operation—creating a review, loading it, or updating it—is handled by helper functions in `mcp/db/crud.py`. These functions use the database session defined in `mcp/db/session.py` and the Review model defined in `mcp/db/models.py`.


1. When the API receives a review, it first validates the request body. After validation succeeds, it calls `crud.create_review(review_data)`. This function creates a new `Review` object (defined in `models.py`) and fills in fields like `review_text`, `assignment_id`, status `"queued"`, timestamps, and any metadata. It then uses the async session to add this object to the database and commits the transaction. As a result, an actual row is inserted into the `reviews` table.

2. The `Review` model in `mcp/db/models.py` defines the structure of this row. It includes columns for `id`, `review_text`, `status`, `generated_feedback`, `score_suggestion`, timestamps, metadata, and more. SQLAlchemy maps this Python class to the actual PostgreSQL table, so saving the object writes into the physical database.

3. When the background worker starts processing, it calls `crud.get_review(review_id)`. This function performs a SQL `SELECT` query using the async session to retrieve the row whose primary key matches the given ID. It returns the entire Review object with all fields populated from the database.

4. After the LLM response is generated and validated, the orchestrator calls `crud.update_review(review_id, updated_fields)`. This function loads the existing Review row, modifies fields such as `generated_feedback`, `tokens_used`, or `status = "complete"`, and then commits the changes. Under the hood, SQLAlchemy issues an `UPDATE` statement to the database.

5. When Expertiza calls `GET /reviews/{id}`, the API uses `crud.get_review()` again to fetch that row. The API then extracts the fields from the Review object (such as status, feedback, scores, timestamps) and returns them in JSON format.

In summary:
- `models.py` defines what the table looks like.
- `session.py` manages the live database connection.
- `crud.py` performs real SQL operations using async SQLAlchemy.

Each CRUD function maps directly to a real SQL action:  
`create_review()` → INSERT  
`get_review()` → SELECT  
`update_review()` → UPDATE  



---

### 5. Authentication Layer (JWT)

All incoming requests use JWT tokens to ensure only trusted clients can interact with the middleware.  
This layer verifies that Expertiza (or developers during testing) are authorized to access the API.

- `mcp/core/auth.py`

Each request includes:
Authorization: Bearer <token>
The authentication module extracts and validates the token. Invalid or expired tokens prevent access to all endpoints.

---

### 6. Dockerized Runtime

Docker ensures that the middleware runs consistently across development, testing, staging, and production environments.

- `Dockerfile` — defines how the FastAPI app is built and run.
- `docker-compose.yml` — orchestrates running the API and PostgreSQL database together.
 
Developers can run the entire system, including the database, with:
docker-compose up --build
This eliminates dependency issues, version conflicts, or environment mismatches.

---


### Sequence Diagram (Review Creation)

```mermaid
sequenceDiagram
    participant E as Expertiza
    participant M as Middleware
    participant W as Worker
    participant L as LLM Provider

    E ->> M: POST /reviews
    M ->> M: Store to DB (status = queued)
    M ->> W: Queue background job

    W ->> L: Prompt
    L ->> W: Response

    W ->> M: Update DB (status = complete)

    E ->> M: GET /reviews/{id}
    M ->> E: Return processed review

```
