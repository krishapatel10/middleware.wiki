# 03 System Architecture

This page describes the core components of the Expertiza–LLM Middleware and how they interact with Expertiza, the database, and the LLM provider.


## Component Overview

The middleware consists of several primary components:

### 1. FastAPI Application
- Exposes REST API endpoints.
- Handles routing, validation, and documentation.
- Acts as the entry point for Expertiza requests.

### 2. LLM Service Layer
- Builds and formats prompts.
- Sends requests to the chosen LLM provider.
- Validates and parses responses.

### 3. Background Job Processor
- Processes queued LLM evaluation jobs asynchronously.
- Prevents long-running LLM tasks from blocking HTTP requests.
- Updates review records upon completion.

### 4. PostgreSQL Database
- Stores reviews, LLM outputs, and review lifecycle states.
- Tracks status values such as: queued → processing → complete → accepted.

### 5. Authentication Layer (JWT)
- Validates incoming tokens.
- Ensures only trusted systems (Expertiza) can access the API.

### 6. Dockerized Runtime
- Provides consistent development and deployment environments.
- Uses docker-compose to orchestrate API and database services.


## Request Flow

The typical sequence for processing a review request is:
```
 Expertiza Application
         |
         | POST /reviews (review_text)
         v
    Middleware API
         |
         | Save review to database
         | Queue background job
         v
  Background Worker
         |
         | Build prompt
         | Call LLM provider
         v
    LLM Provider
         |
         | Return structured response
         v
Middleware updates review record
         |
         | GET /reviews/{id}
         v
Expertiza retrieves processed feedback 
```


## Background Job Processing

1. A review is created with status `queued`.
2. The background worker reads the queued job.
3. The worker calls the LLM provider using the LLM service.
4. LLM output is parsed and validated.
5. The review is updated with:
   - `generated_feedback`
   - `score_suggestion` (if applicable)
   - `status = complete`

Reprocessing may be triggered manually through:

POST /reviews/{id}/trigger


## Architecture & Sequence Diagrams

### High-Level Architecture
```
┌────────────────────┐
|      Expertiza     |
|     (Rails App)    |
└─────────┬──────────┘
          |
          | HTTP Requests
          v
┌────────────────────┐
|   FastAPI Server   |
| - API Endpoints    |
|    - JWT Auth      |
└─────────┬──────────┘
          |
          | Database Operations
          v
┌────────────────────┐
|    PostgreSQL DB.  |
└────────────────────┘
```
Background Worker:

Reads queued jobs
Calls LLM Service
Saves results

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


## Key Design Principles

- Separation of concerns between Expertiza and LLM processing.
- Asynchronous job handling for reliability.
- Provider independence through a service abstraction layer.
- Database-backed lifecycle tracking.
- Containerized deployment for portability.

---

## Next Page

Continue to:  
[04 API – Reviews](04-API-Reviews.md)