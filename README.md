# FlowMesh

FlowMesh is a distributed event processing and automation platform designed for webhook ingestion, asynchronous workflows, AI-powered classification, and event orchestration.

## V1 Goals

- Webhook ingestion API
- Redis-based async queue
- Worker processing system
- AI classification layer
- Retry and failure handling
- PostgreSQL audit storage
- Basic observability and logs

## Planned Architecture

Webhook → API Gateway → Redis Queue → Worker → AI Processing → Storage

## Tech Stack

- Golang
- Redis
- PostgreSQL
- Docker
- OpenAI/Groq APIs