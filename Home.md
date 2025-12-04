Welcome to the middleware wiki!
Expertiza–LLM Middleware Documentation
Welcome to the official documentation for the Expertiza LLM Middleware, a FastAPI service that connects the Expertiza peer-review system with modern Large Language Models (LLMs).
This site contains architecture details, API specifications, setup guides, developer notes, and operational instructions.

Documentation Overview
1. Introduction
> * [Introduction & Overview](01-Introduction.md)
> * [Key Features](01-Introduction.md#key-features)
> * [Architecture Overview](01-Introduction.md#architecture-overview)

2. Getting Started
> * [[02 Getting Started | Installation Guide]]
> * [[02 Getting Started#environment-variables | Environment Variables]]
> * [[02 Getting Started#run-with-docker | Running with Docker]]
> * [[02 Getting Started#local-development | Local Development Setup]]
3. System Architecture
> * [[03 Architecture | Component Overview]]
> * [[03 Architecture#request-flow | Request Flow (Expertiza → Middleware → LLM)]]
> * [[03 Architecture#background-jobs | Background Job Processing]]
> * [[03 Architecture#diagrams | Architecture & Sequence Diagrams]]
4. API Reference
> 1.  **Reviews API**
> * [[04 API - Reviews#create-review | POST /reviews — Create Review]]
> * [[04 API - Reviews#get-review | GET /reviews/{id} — Get Review]]
> * [[04 API - Reviews#accept-review | POST /reviews/{id}/accept — Accept Review]]
> * [[04 API - Reviews#trigger-reprocess | POST /reviews/{id}/trigger — Trigger Reprocessing]]
> 2.  **LLM API**
> * [[05 API - LLM#llmreview | POST /llmreview — Direct LLM Call]]
> 3. **Authentication**
> * [[04 API - Auth | JWT Authentication]]
> 4. **Errors**
> * [[04 API - Errors | Error Handling & Common Responses]]
5. Data Model
> * [[06 Data Model | Database Schema Overview]]
> * [[06 Data Model#review-lifecycle | Review Lifecycle]]
6. LLM Processing Pipeline
> * [[07 LLM Processing | Prompt Templates]]
> * [[07 LLM Processing#retry-mechanism | Retry & Parsing Logic]]
> * [[07 LLM Processing#model-selection | Model Selection & Provider Abstraction]]
7. Deployment & Operations
* > [[08 Deployment | Deployment Guide (Docker & Production)]]
* > [[08 Deployment#scaling | Scaling Workers]]
* > [[08 Deployment#monitoring | Monitoring & Logging]]
8. Security & Compliance
> * [[09 Security | PII Handling]]
> * [[09 Security#jwt | JWT Authentication Details]]
> * [[09 Security#db-security | Database Security Practices]]
9. Contributing
> * [[10 Contributing | Development Workflow]]
> * [[10 Contributing#coding-standards | Coding Standards]]
> * [[10 Contributing#prs | How to Submit Pull Requests]]
10. Appendix
> * [[11 Appendix | Environment Variable Reference]]
> * [[11 Appendix#examples | Example Request/Response JSON]]
> * [[11 Appendix#troubleshooting | Troubleshooting Guide]]