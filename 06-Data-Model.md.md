# 05 Data Model

This page describes the main database structure used by the middleware.


## Review Table

The Review record stores the original review, LLM output, and lifecycle state.

| Field              | Type      | Description |
|-------------------|-----------|-------------|
| id                | integer   | Primary key |
| review_text       | text      | Original input review |
| generated_feedback| text      | LLM-generated improved feedback |
| score_suggestion  | numeric   | Optional numeric score recommendation |
| status            | varchar   | queued, processing, complete, accepted |
| tokens_used       | integer   | Number of tokens used by the LLM |
| metadata          | jsonb     | Optional contextual data |
| created_at        | timestamp | Record creation time |
| updated_at        | timestamp | Last updated time |

---

## Review Lifecycle

queued → processing → complete → accepted

---

## Example SQL (PostgreSQL)

```sql
CREATE TABLE reviews (
  id SERIAL PRIMARY KEY,
  review_text TEXT NOT NULL,
  generated_feedback TEXT,
  score_suggestion NUMERIC,
  status VARCHAR(32) NOT NULL DEFAULT 'queued',
  tokens_used INTEGER,
  metadata JSONB,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```
## Example SQLAlchemy Model
```
from sqlalchemy import Column, Integer, Text, String, Numeric, JSON, DateTime, func
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()

class Review(Base):
    __tablename__ = "reviews"

    id = Column(Integer, primary_key=True)
    review_text = Column(Text, nullable=False)
    generated_feedback = Column(Text)
    score_suggestion = Column(Numeric)
    status = Column(String(32), default="queued", nullable=False)
    tokens_used = Column(Integer)
    metadata = Column(JSON)
    created_at = Column(DateTime(timezone=True), server_default=func.now())
    updated_at = Column(DateTime(timezone=True), onupdate=func.now())

```