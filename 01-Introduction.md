## Overview

The **Expertiza–LLM Middleware** is a FastAPI-based microservice that connects the Expertiza peer-review platform with modern **Large Language Models (LLMs)** such as OpenAI, Anthropic Claude, or Google Gemini. Its purpose is to enhance the peer-review process by automatically generating higher-quality feedback, summaries, suggested scores, and structured evaluation data. 

Instead of Expertiza calling LLMs directly, this middleware **fully isolates all LLM communication**, making the system safer, easier to maintain, and capable of scaling independently. It acts as the *AI engine* for Expertiza, handling the submission, processing, and retrieval of AI-generated review results.

---
## Review Processing Lifecycle

1. **Expertiza sends a review** using `POST /reviews`.  
2. The middleware **stores the review** in the database with status `queued`.  
3. A **background worker** picks up the queued job.  
4. The worker **constructs a structured prompt** for the LLM.  
5. The **LLM returns a structured JSON result** based on the prompt.  
6. The middleware **validates and stores** the generated output in the database.  
7. Expertiza calls **`GET /reviews/{id}`** to retrieve the processed results.  
8. An instructor or reviewer may **finalize the review** using `POST /reviews/{id}/accept`.  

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
---



### **Clean REST API**
The middleware exposes simple, intuitive endpoints:

| Endpoint | Purpose |
|---------|---------|
| `POST /reviews` | Submit a new review for processing |
| `GET /reviews/{id}` | Retrieve status and LLM-generated output |
| `POST /reviews/{id}/accept` | Finalize a processed review |
| `POST /reviews/{id}/trigger` | Reprocess or requeue a review |
| `POST /llmreview` | Direct LLM evaluation utility route |

Each endpoint plays a precise role in the LLM workflow.

---

## Why a Middleware Instead of Calling LLMs Directly?

### **1. Separation of Concerns**
Expertiza remains focused on managing peer-reviews, assignments, and student workflows.  
The middleware specializes exclusively in AI-driven feedback.

### **2. Improved Reliability**
LLM calls involve network communication and can be slow.  
Running them inside Rails controllers would block requests and cause timeouts.  
The middleware prevents this by running processing in async workers.

### **3. Easier Maintenance & Upgrades**
LLM models evolve rapidly.  
This architecture allows:
- new models  
- new prompts  
- new evaluation logic  

…to be added **without modifying Expertiza's codebase**.

### **4. Enhanced Security**
API keys and sensitive AI credentials stay in the middleware’s environment.  
Expertiza never handles or stores LLM provider secrets.

### **5. Supports Research**
Because prompts, workflows, and evaluation structures are isolated in one place, researchers can easily run experiments without affecting the main Expertiza system.

