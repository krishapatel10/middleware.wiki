# Expertiza - LLM Middleware Documentation

Welcome to the documentation for the Expertiza–LLM Middleware, a FastAPI-based service that connects the Expertiza peer-review system with modern Large Language Models (LLMs).

This site contains architecture details, setup instructions, API references, and developer guides.


## 1. Introduction
- [Introduction & Overview](01-Introduction)
- [Key Features](01-Introduction#key-features)
- [Architecture Overview](01-Introduction#architecture-overview)


## 2. Getting Started
- [Installation Guide](02-Getting-Started#installation)
- [Environment Variables](02-Getting-Started#environment-variables)
- [Running with Docker](02-Getting-Started#running-with-docker)
- [Local Development](02-Getting-Started#running-locally-without-docker)


## 3. System Architecture
- [Component Overview](03-Architecture#component-overview)
- [Request Flow](03-Architecture#request-flow)
- [Background Job Processing](03-Architecture#background-job-processing)
- [Architecture & Sequence Diagrams](03-Architecture#diagrams)


## 4. API Reference

### Reviews API
- [POST /reviews — Create Review](04-API-Reviews#post-reviews)
- [GET /reviews/{id} — Get Review](04-API-Reviews#get-reviewsid)
- [POST /reviews/{id}/accept — Accept Review](04-API-Reviews#post-reviewsidaccept)
- [POST /reviews/{id}/trigger — Trigger Reprocessing](04-API-Reviews#post-reviewsidtrigger)

### LLM API
- [POST /llmreview — Direct LLM Call](05-API-LLM#post-llmreview)

### Authentication
- [JWT Authentication](04-API-Auth)

### Error Handling
- [Error Response Format](04-API-Errors#standard-error-format)
- [Common Errors](04-API-Errors#common-error-codes)


## 5. Data Model
- [Database Schema Overview](05-Data-Model.#review-table)
- [Review Lifecycle](05-Data-Model#review-lifecycle)

---

<!-- ## 6. LLM Processing Pipeline 
 [Prompt Templates](07-LLM-Processing.md#prompt-templates)
 [Retry & Parsing Logic](07-LLM-Processing.md#retry-mechanism)
 [Model Selection](07-LLM-Processing.md#model-selection)

---

## 7. Deployment & Operations
[Deployment Guide](08-Deployment.md#deployment-guide)
 [Scaling Workers](08-Deployment.md#scaling)
[Monitoring & Logging](08-Deployment.md#monitoring)

---

## 8. Security & Compliance
- [PII & Data Handling](09-Security.md#pii-handling)
- [JWT Authentication](09-Security.md#jwt-authentication)
- [Database Security](09-Security.md#database-security)

---

## 9. Contributing
- [Development Workflow](10-Contributing.md#development-workflow)
- [Coding Standards](10-Contributing.md#coding-standards)
- [Pull Request Guidelines](10-Contributing.md#pull-requests)

---

## 10. Appendix
- [Environment Variable Reference](11-Appendix.md#environment-variable-reference)
- [Example JSON Requests](11-Appendix.md#example-requests)
- [Troubleshooting](11-Appendix.md#troubleshooting)-->

