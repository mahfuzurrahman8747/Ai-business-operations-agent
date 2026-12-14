# AI Business Operations Agent

Project scaffold for an AI-powered business operations agent. The application
code and deployment configuration are placeholders ready for implementation.

## Project layout

```text
backend/
  app/
    api/        API endpoint modules
    agents/     Agent graph, state, nodes, and tools
    rag/        Knowledge ingestion, retrieval, and embeddings
    models/     Data models
    schemas/    Request and response schemas
    services/   Business logic
    database/   Database configuration and access
    core/       Shared application configuration
    main.py     Backend entry point
  tests/        Backend tests
frontend/       Customer app and admin dashboard
evaluation/     Agent evaluation cases, runner, and report
data/
  knowledge_base/  Source documents for retrieval
```

Add dependencies to `requirements.txt` and document required environment
variables in `.env.example` as the implementation takes shape. Do not commit
real credentials or local environment files.
