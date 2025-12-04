## Getting Started

This page provides a brief guide to installing, configuring, and running the Expertiza–LLM Middleware.

---

## Installation

### Requirements
- Python 3.10+
- Docker & Docker Compose
- PostgreSQL
- Git


## Clone the repository

```bash
git clone https://github.com/krishapatel10/middleware
```

```bash
cd middleware
```

**Environment variables**

Create your environment file from the example and update values:
```bash
cp .env.example .env
```
**Required variables:**

Variable | Description
-------- | -----------
`DATABASE_URL` | PostgreSQL connection string
`JWT_SECRET` | Secret key for signing JWTs
`LLM_API_KEY` | API key for the selected LLM provider
`LLM_MODEL_NAME` | LLM model name (e.g., `gpt-4.1`)
`ENVIRONMENT` | Environment mode (`development` or `production`)

**Example .env snippet:**

```
DATABASE_URL=postgresql+asyncpg://postgres:postgres@db:5432/reviews_db
JWT_SECRET=your_jwt_secret_key
LLM_API_KEY=your_api_key
LLM_MODEL_NAME=gpt-4.1
ENVIRONMENT=development
```

## Running with Docker
Build and start services:
```bash
docker compose up --build
```
The API will be available at:
 [http://localhost:8000](http://localhost:8000)

## Running locally (without Docker)
Create and activate a virtual environment:
```bash
python3 -m venv venv
source venv/bin/activate
```
Install dependencies:
```bash
pip install -r requirements.txt
```
Ensure PostgreSQL is running and create the database if needed:
```bash
createdb reviews_db
```
Start the FastAPI server:
```bash
uvicorn mcp.main:app --reload
```
## Quick test
Example curl request:
```bash
curl -X POST http://localhost:8000/reviews \
  -H "Content-Type: application/json" \
  -d '{"review_text":"Sample review"}'
```