# Enterprise RAG ChatBot

A production-ready microservice implementing a custom Retrieval-Augmented Generation (RAG) pipeline built with NestJS. This service enables document ingestion, semantic search, and AI-powered conversational responses.

## Overview

This chatbot service processes documents, generates embeddings, stores them in a vector database, and provides intelligent responses based on the stored knowledge. It features a custom RAG implementation without relying on frameworks like LangChain.

## Features

- **Custom RAG Pipeline** - Framework-free implementation for full control
- **Document Ingestion** - Support for PDF, TXT, and DOCX files
- **Semantic Search** - Vector similarity search using Milvus
- **Event-Driven Architecture** - Kafka-based asynchronous document processing
- **Response Caching** - Redis-based caching for improved performance
- **Streaming Responses** - Server-Sent Events (SSE) for real-time output
- **Multi-Collection Queries** - Query across multiple document collections
- **Input/Output Guardrails** - Validation and prompt injection prevention
- **User Profiles** - Store and retrieve user preferences
- **Health Checks** - Built-in health monitoring for all services
- **API Documentation** - Swagger/OpenAPI integration

## Tech Stack

| Component | Technology |
|-----------|------------|
| Framework | NestJS |
| LLM | OpenAI GPT-4 |
| Embeddings | OpenAI text-embedding-3-large |
| Vector Database | Milvus / Zilliz Cloud |
| Message Queue | Kafka |
| File Storage | MinIO |
| Cache | Redis |
| Deployment | Docker |

## Project Structure

```
src/
├── main.ts                    # Application entry point
├── app.module.ts              # Root module
├── common/
│   └── utils/                 # Shared utilities
├── config/                    # Configuration modules
│   ├── app.config.ts
│   ├── env.schema.ts
│   ├── guardrails.config.ts
│   ├── kafka.config.ts
│   └── minio.config.ts
└── modules/
    ├── api/                   # REST API endpoints
    │   ├── query.controller.ts
    │   ├── query.service.ts
    │   └── dto/               # Data transfer objects
    ├── guardrails/            # Input/output validation
    ├── health/                # Health check endpoints
    ├── kafka/                 # Event messaging
    │   ├── consumer.controller.ts
    │   ├── consumer.service.ts
    │   └── kafka.service.ts
    ├── milvus/                # Vector database
    │   ├── milvus.service.ts
    │   ├── collection-manager.service.ts
    │   └── memory-collections.service.ts
    ├── minio/                 # File storage
    ├── rag/                   # RAG pipeline
    │   └── services/
    │       ├── rag.service.ts
    │       ├── chunker.service.ts
    │       ├── converter.service.ts
    │       ├── openai.service.ts
    │       ├── prompt-builder.service.ts
    │       ├── reranker.service.ts
    │       └── memory.service.ts
    └── redis/                 # Caching layer
```

## API Endpoints

### Query Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/query` | Query with guardrails and caching |
| POST | `/query/stream` | Stream response using SSE |
| POST | `/query/multi-collection` | Query across multiple collections |
| GET | `/collections` | List all available collections |

### Document Upload

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/seed` | Upload a single document |
| POST | `/seed/batch` | Upload multiple documents |

### User Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/query/user-profile` | Store user profile |
| POST | `/query/user-profile/get` | Retrieve user profile |

### Health

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Service health status |

## Getting Started

### Prerequisites

- Node.js 18+
- Docker and Docker Compose
- Access to:
  - Kafka broker
  - Milvus/Zilliz Cloud instance
  - OpenAI API key
  - MinIO server
  - Redis server

### Environment Variables

Create a `.env` file in the root directory:

```env
# Application
NODE_ENV=production
PORT=3000

# Kafka
KAFKA_BROKER=localhost:9092
KAFKA_CLIENT_ID=chatbot-service
KAFKA_CONSUMER_GROUP_ID=chatbot-consumer-group
KAFKA_DOCUMENT_INGESTION_TOPIC=document-ingestion-events

# Milvus
MILVUS_ENDPOINT=https://your-cluster.zillizcloud.com
MILVUS_TOKEN=your-api-token
MILVUS_DB_NAME=default

# OpenAI
OPENAI_API_KEY=your-openai-api-key
OPENAI_MODEL=gpt-4-turbo
OPENAI_EMBEDDING_MODEL=text-embedding-3-large

# RAG Configuration
RAG_TOP_K=5
RAG_CHUNK_SIZE=1000
RAG_CHUNK_OVERLAP=200
RAG_MAX_CONTEXT_LENGTH=4000

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379

# MinIO
MINIO_ENDPOINT=localhost
MINIO_PORT=9000
MINIO_ACCESS_KEY=your-access-key
MINIO_SECRET_KEY=your-secret-key
MINIO_BUCKET=chatbot-documents
```

### Installation

```bash
# Install dependencies
npm install

# Development mode
npm run start:dev

# Production build
npm run build
npm run start:prod
```

### Docker Deployment

```bash
# Build and start all services
docker-compose up --build -d

# Stop services
docker-compose down
```

## API Usage Examples

### Query a Collection

```bash
curl -X POST http://localhost:3000/query \
  -H "Content-Type: application/json" \
  -d '{
    "collection": "my_documents",
    "question": "What is the main topic of the documents?"
  }'
```

### Upload a Document

```bash
curl -X POST http://localhost:3000/seed \
  -F "collection=my_documents" \
  -F "file=@document.pdf"
```

### Batch Upload

```bash
curl -X POST http://localhost:3000/seed/batch \
  -F "collection=my_documents" \
  -F "files=@doc1.pdf" \
  -F "files=@doc2.pdf"
```

### Stream Response

```bash
curl -X POST http://localhost:3000/query/stream \
  -H "Content-Type: application/json" \
  -d '{
    "collection": "my_documents",
    "question": "Summarize the key points"
  }'
```

### Multi-Collection Query

```bash
curl -X POST http://localhost:3000/query/multi-collection \
  -H "Content-Type: application/json" \
  -d '{
    "collections": ["docs_v1", "docs_v2"],
    "question": "Compare the approaches mentioned"
  }'
```

## Architecture

```
Document Upload Flow:
┌──────────┐    ┌───────┐    ┌───────┐    ┌──────────┐    ┌────────┐
│  Client  │───>│ MinIO │───>│ Kafka │───>│ Consumer │───>│ Milvus │
└──────────┘    └───────┘    └───────┘    └──────────┘    └────────┘
                                               │
                                               v
                                    ┌─────────────────────┐
                                    │ Chunker + Embeddings│
                                    └─────────────────────┘

Query Flow:
┌──────────┐    ┌────────────┐    ┌───────┐    ┌─────────────┐
│  Client  │───>│ Guardrails │───>│ Cache │───>│ RAG Service │
└──────────┘    └────────────┘    └───────┘    └─────────────┘
                                                      │
                    ┌─────────────────────────────────┘
                    v
            ┌──────────────┐    ┌──────────────┐    ┌────────┐
            │ Milvus Search│───>│PromptBuilder │───>│ OpenAI │
            └──────────────┘    └──────────────┘    └────────┘
```

## Development

```bash
# Run tests
npm run test

# Run e2e tests
npm run test:e2e

# Lint code
npm run lint

# Format code
npm run format
```

## API Documentation

Once the application is running, access the Swagger UI at:

```
http://localhost:3000/api
```

## Scripts

| Script | Description |
|--------|-------------|
| `npm run start` | Start the application |
| `npm run start:dev` | Start in development mode with hot reload |
| `npm run start:prod` | Start in production mode |
| `npm run build` | Build the application |
| `npm run test` | Run unit tests |
| `npm run test:e2e` | Run end-to-end tests |
| `npm run lint` | Lint the codebase |
| `npm run format` | Format code with Prettier |
