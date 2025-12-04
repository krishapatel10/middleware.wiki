## Overview

The **Expertiza–LLM Middleware** is a FastAPI-based microservice that connects the Expertiza peer-review platform with modern **Large Language Models (LLMs)**.

It enhances the educational workflow by automatically generating improved peer feedback, suggested scores, summaries, and other AI-driven insights.

This middleware isolates all LLM interactions from Expertiza, making the system easier to maintain, extend, secure, and scale.

---

## Key Goals
- Provide a standardized interface for all LLM interactions  
- Improve the quality and consistency of peer reviews  
- Enable asynchronous LLM task execution  
- Support multiple LLM providers through a plug-in model  
- Ensure privacy, security, and data compliance  
- Allow extensibility for research and rapid experimentation  

---

## Key Features

### FastAPI-Based Async Architecture
Handles LLM requests efficiently using Python async, supporting many concurrent LLM calls.

### Background Job Processing
Review creation queues a job to avoid timeouts and keep the API responsive.

### Pluggable LLM Provider Layer
Supports Gemini, Anthropic, OpenAI, or local models without altering core logic.

### PostgreSQL Persistence
Stores reviews and generated output reliably for auditing and instructor review.

### JWT Authentication
Ensures secure communication from Expertiza to the middleware.

### Structured Prompting & JSON Validation
Guarantees predictable model responses that can be safely parsed.

### Clean REST API
Primary endpoints include:
- `POST /reviews`
- `GET /reviews/{id}`
- `POST /reviews/{id}/accept`
- `POST /reviews/{id}/trigger`
- `POST /llmreview`

---

## Why a Middleware Instead of Calling LLMs Directly?

### 1. Separation of Concerns
Expertiza handles peer-review workflow; middleware handles AI logic.

### 2. Improved Reliability
LLM calls are long-running and not safe inside Rails controller requests.

### 3. Easier Maintenance & Upgrades
Swap models, modify prompts, or add logic without touching Expertiza code.

### 4. Enhanced Security
Environment variables and LLM API keys remain outside Expertiza.

### 5. Supports Research
Allows experimentation with new prompting strategies or evaluation pipelines.


## Architecture Overview
```mermaid
flowchart TD
  E["Expertiza (Rails App)"]
  API[FastAPI Middleware]
  DB[(PostgreSQL DB)]
  W[Background Worker]
  LLM["LLM Provider (OpenAI / Anthropic / Gemini)"]

  E -->|POST /reviews| API
  API -->|save & enqueue| DB
  API -->|enqueue job| W
  W -->|call: prompt + params| LLM
  LLM -->|structured JSON| W
  W -->|update review| DB
  E -->|"GET /reviews/{id}"| API
  API -->|read| DB

```
### Core Components
```
Component | Description
--------- | -----------
API Layer (FastAPI) | Exposes REST endpoints
LLM Service Layer | Builds prompts, calls LLMs, parses responses
Background Worker | Processes queued LLM jobs asynchronously
PostgreSQL Database | Stores reviews and LLM results
Authentication Layer | Uses JWT for secure access
Docker Deployment | Ensures consistent runtime environment
```

## Review Processing Lifecycle

1. Expertiza sends a review (`POST /reviews`)  
2. Middleware stores it with status **queued**  
3. Worker processes the job  
4. LLM is called with a structured prompt  
5. Output is validated and saved  
6. Expertiza retrieves results (`GET /reviews/{id}`)  
7. Reviewer or instructor accepts final review (`POST /reviews/{id}/accept`)  


## Who Should Use This Middleware?

### Developers
Integrating or extending Expertiza with LLM support.

### Instructors
Improving feedback quality for students.

### Researchers
Experimenting with new prompting and evaluation models.

### System Administrators
Deploying or maintaining the middleware.


