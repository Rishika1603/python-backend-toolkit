# Python Backend Toolkit

A curated collection of production-ready Python backend patterns, utilities, and microservice templates.

Built by [Rishika Vishwakarma](https://rishika1603.github.io) — Backend & AI Systems Engineer at Infomatics Services.

## Modules

| Module | Description | Stack |
|--------|-------------|-------|
| `fastapi-postgres-template/` | Production-ready FastAPI + PostgreSQL + SQLAlchemy starter with migrations, env config, and health checks | FastAPI, PostgreSQL, Alembic, Pydantic |
| `docker-patterns/` | Docker Compose & Dockerfile templates for Python microservices with multi-stage builds | Docker, Docker Compose |
| `compliance-utils/` | Reusable utilities for regulatory deadline tracking, data validation, and audit logging | Python, Pydantic, PostgreSQL |
| `rag-patterns/` | RAG retrieval patterns: chunking, embedding, vector search with Pinecone/pgvector | LangChain, OpenAI, Pinecone |

## Quick Start

```bash
git clone https://github.com/Rishika1603/python-backend-toolkit.git
cd python-backend-toolkit
cd fastapi-postgres-template
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## License
MIT
