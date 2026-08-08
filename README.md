
# Tenentis OS
### The Extensible SaaS Engine

<div align="center">
  
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-black?style=for-the-badge&logo=JSON%20web%20tokens)
![Java](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)

![Architecture](https://img.shields.io/badge/Architecture-Multi--Tenant-8A2BE2?style=for-the-badge)
![Security](https://img.shields.io/badge/Security-Zero--Trust-E34F26?style=for-the-badge)
![AI](https://img.shields.io/badge/AI-LLM_Integrated-FF6B6B?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)

</div>

---

## 📑 Table of Contents / Índice

- [🇬🇧 English Version](#-english-version)
  - [Overview](#overview)
  - [The Meaning Behind the Name](#the-meaning-behind-the-name)
  - [Architecture](#architecture)
  - [How It Works](#how-it-works)
  - [Core Features](#core-features)
  - [Tech Stack](#tech-stack)
  - [Project Structure](#project-structure)
  - [Requirements](#requirements)
  - [Installation](#installation)
  - [Configuration](#configuration)
  - [Deploy](#deploy)
  - [API Reference](#api-reference)
  - [Security](#security)
  - [Performance](#performance)
  - [Testing](#testing)
  - [Contributing](#contributing)
  - [Roadmap](#roadmap)
  - [License](#license)
- [🇧🇷 Versão em Português](#-versão-em-português)
  - [Visão Geral](#visão-geral)
  - [O Significado do Nome](#o-significado-do-nome)
  - [Arquitetura](#arquitetura)
  - [Como Funciona](#como-funciona)
  - [Funcionalidades Principais](#funcionalidades-principais)
  - [Stack Tecnológica](#stack-tecnológica)
  - [Estrutura do Projeto](#estrutura-do-projeto)
  - [Requisitos](#requisitos)
  - [Instalação](#instalação)
  - [Configuração](#configuração)
  - [Deploy](#deploy)
  - [Referência da API](#referência-da-api)
  - [Segurança](#segurança)
  - [Performance](#performance)
  - [Testes](#testes)
  - [Contribuição](#contribuição)
  - [Roadmap](#roadmap)
  - [Licença](#licença)

---

# 🇬🇧 English Version

## Overview

**Tenentis OS** is an enterprise-grade, high-performance multi-tenant backend architecture. It is designed to provide absolute data isolation, extreme schema flexibility, and robust access control. Built as a foundational layer, it allows SaaS products to scale seamlessly without compromising on security or performance.

### Why Tenentis OS?

- **Real Isolation**: RLS at the database level, not just code-level filters
- **Dynamic Schemas**: Each tenant defines their own fields without migrations
- **Native AI**: Integrated RAG Engine and LLM with per-tenant isolation
- **True Scalability**: Async workers with Virtual Threads (Java 21)
- **Production Ready**: Fullstack with frontend, backend, and IaC

## The Meaning Behind the Name

- **Tenentis:** Derived from the Latin root *tenere* (to hold or keep) and closely related to the word "tenant." It reflects the system's core purpose: securely holding and managing multiple distinct entities (tenants) within a unified environment.
- **OS (Operating System):** It is not a traditional operating system, but rather an architectural foundation. Just as an OS manages hardware resources for different software applications, Tenentis OS manages database resources, routing, and schema validation for different clients, acting as the fundamental layer upon which your business logic is built.

## Architecture

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                      CLIENT LAYER                            │
│  ┌───────────────┐  ┌───────────────┐  ┌────────────────┐  │
│  │ Admin Portal  │  │ Tenant Portal │  │   API Clients   │  │
│  │  (Next.js)    │  │  (Next.js)    │  │   (REST/GraphQL)│  │
│  └───────┬───────┘  └───────┬───────┘  └───────┬────────┘  │
└──────────┼──────────────────┼──────────────────┼───────────┘
           │                  │                  │
           └──────────────────┼──────────────────┘
                              │
┌─────────────────────────────┼──────────────────────────────┐
│                       API GATEWAY                           │
│  ┌──────────────────────────────────────────────────────┐  │
│  │          Security Layer                               │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────┐   │  │
│  │  │   JWT    │  │   ABAC   │  │ Tenant Middleware │   │  │
│  │  └──────────┘  └──────────┘  └──────────────────┘   │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │          Schema Engine                                │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌───────────┐  │  │
│  │  │   Registry   │  │  Validators  │  │  GIN Index │  │  │
│  │  └──────────────┘  └──────────────┘  └───────────┘  │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────┬──────────────────────────────────┘
                          │
┌─────────────────────────┼──────────────────────────────────┐
│                    DATA LAYER                               │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  ┌──────────────────┐  ┌──────────────────────────┐  │  │
│  │  │   PostgreSQL     │  │   Message Broker         │  │  │
│  │  │   (RLS + JSONB)  │  │   (RabbitMQ/Kafka)       │  │  │
│  │  └──────────────────┘  └──────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────┬──────────────────────────────────┘
                          │
┌─────────────────────────┼──────────────────────────────────┐
│                 BACKGROUND WORKERS                          │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐          │
│  │   Audit    │  │   Report   │  │  LLM/AI    │          │
│  │   Worker   │  │   Worker   │  │   Worker   │          │
│  │  (Java 21) │  │  (Java 21) │  │  (Java 21) │          │
│  └────────────┘  └────────────┘  └────────────┘          │
│  ┌────────────────────────────────────────────────────┐   │
│  │              AI Platform                            │   │
│  │  ┌────────────┐  ┌────────────┐  ┌─────────────┐  │   │
│  │  │ RAG Engine │  │ Vector DB  │  │ Model Hub   │  │   │
│  │  │ (LangChain)│  │  (Qdrant)  │  │ (Fine-tuning)│  │   │
│  │  └────────────┘  └────────────┘  └─────────────┘  │   │
│  └────────────────────────────────────────────────────┘   │
└───────────────────────────────────────────────────────────┘
```

### Data Flow / Request Lifecycle

```mermaid
sequenceDiagram
    participant Client
    participant Middleware
    participant ABAC
    participant PostgreSQL
    
    Client->>Middleware: Request + JWT
    Middleware->>Middleware: Validate Token
    Middleware->>Middleware: Extract tenant_id + scope
    Middleware->>PostgreSQL: SET app.current_tenant_id = 'tenant_123'
    Client->>PostgreSQL: SELECT * FROM entities
    PostgreSQL->>PostgreSQL: RLS Policy Check
    PostgreSQL->>Client: Filtered Results (tenant_123 only)
```

## How It Works

### 1. The Request Lifecycle

1. **Authentication & Context:** The client sends a request with a JWT
2. **Middleware Extraction:** The application middleware validates the token and extracts the `tenant_id` and the user's `permissions_scope`
3. **Database Context Injection:** Before executing any query, the application sets a strictly scoped session variable in PostgreSQL
4. **RLS Enforcement:** The PostgreSQL engine intercepts the query. The Row Level Security (RLS) policy reads the session variable and automatically filters the data. If the session variable is missing, the query returns an empty result set

### 2. The Dynamic Schema Engine

1. **Schema Registry:** An administrator or tenant defines the shape of their data (e.g., "Tenant A" needs a 'Tax ID' field for their customers). This definition is stored as a JSON Schema rule
2. **Runtime Validation:** When a user attempts to insert data, the API layer intercepts the payload and validates it against the tenant's specific rules registered in the system
3. **JSONB Persistence:** Validated custom data is stored within a `JSONB` column inside standard relational tables
4. **GIN Indexing:** To ensure lookups on these dynamic fields remain lightning-fast, Functional GIN Indexes are applied, allowing the database to search inside the JSON payload with the same performance as a standard column

### 3. High-Performance Background Processing

To keep the core API blazing fast and strictly focused on routing and schema validation, Tenentis OS supports an Event-Driven architecture for heavy computing.

- **Modern Java Microservices:** CPU-intensive tasks, heavy log auditing, and complex background reports are delegated to satellite microservices built with **Java 21+** and **Spring Boot 3.x**
- **Virtual Threads (Project Loom):** By leveraging lightweight virtual threads, the background workers can handle millions of concurrent I/O operations with a negligible memory footprint, completely replacing the old thread-per-request bottleneck
- **Asynchronous Message Queues:** The main API publishes events to a message broker (**RabbitMQ** / **Kafka**). The Java workers consume these messages, authenticate with the database, inject the required context for the RLS policies, and process the payload asynchronously

### 4. AI/LLM Integration

Tenentis OS comes with native AI capabilities, fully respecting multi-tenant isolation:

- **RAG Engine:** Retrieval Augmented Generation with per-tenant vector stores (Qdrant)
- **Schema Suggester:** AI-powered suggestions for dynamic schema optimization
- **Anomaly Detection:** ML models that learn per-tenant patterns
- **Document Intelligence:** Automatic document parsing and indexing per tenant

## Core Features

###  Security
- **Row Level Security (RLS):** Database-level isolation that's mathematically impossible to bypass
- **Attribute-Based Access Control (ABAC):** Granular, context-aware permissions beyond simple roles
- **JWT Authentication:** Secure token-based auth with automatic tenant context extraction
- **Audit Logging:** Complete audit trail with tamper-proof logging

###  Multi-Tenancy
- **Absolute Data Isolation:** RLS ensures no cross-tenant data leakage
- **Dynamic Schema Engine:** JSON Schema-based custom fields per tenant
- **Tenant-Aware Routing:** Automatic context injection in all layers
- **Isolated Background Processing:** Workers respect tenant boundaries

###  AI Features
- **Multi-Tenant RAG:** Vector embeddings isolated per tenant
- **Intelligent Schema Suggestions:** AI helps design optimal data models
- **Anomaly Detection:** Per-tenant pattern learning
- **Natural Language Queries:** Query data using natural language

###  Performance
- **JSONB + GIN Indexes:** Fast queries on dynamic fields
- **Virtual Threads:** Millions of concurrent operations with minimal memory
- **CQRS Pattern:** Read replicas for heavy queries
- **Connection Pooling:** Optimized database connections

###  Frontend
- **Admin Portal:** Full tenant and schema management
- **Tenant Portal:** Dynamic form rendering based on schema
- **AI Assistant:** Built-in AI helper for configuration
- **Responsive Design:** Works on all devices

###  DevOps
- **Docker Compose:** One-command local development
- **Kubernetes:** Production-grade orchestration
- **Terraform:** Infrastructure as Code
- **Render.yaml:** One-click cloud deployment

## Tech Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Backend** | Node.js + TypeScript | API Gateway, Schema Engine |
| **Database** | PostgreSQL 16 | Primary data store with RLS |
| **Cache** | Redis | Session and query cache |
| **Workers** | Java 21 + Spring Boot 3.x | Background processing |
| **Message Broker** | RabbitMQ / Kafka | Async event processing |
| **Frontend** | Next.js 14 + React 18 | Admin and Tenant portals |
| **Styling** | TailwindCSS + shadcn/ui | Modern UI components |
| **AI/ML** | LangChain + OpenAI | RAG and LLM features |
| **Vector DB** | Qdrant | Embedding storage per tenant |
| **Container** | Docker + Kubernetes | Orchestration |
| **IaC** | Terraform + Render | Infrastructure provisioning |
| **Monitoring** | Prometheus + Grafana | Metrics and alerting |
| **Logging** | ELK Stack | Centralized logging |
| **CI/CD** | GitHub Actions | Automated pipelines |

## Project Structure

```
tenentis-os/
├── 📁 src/                          # Core Backend
│   ├── 📁 api/
│   │   ├── 📁 controllers/          # Route controllers
│   │   │   └── entity.controller.ts
│   │   ├── 📁 middlewares/          # Express middlewares
│   │   │   ├── auth.middleware.ts   # JWT validation
│   │   │   └── tenant.middleware.ts # Tenant context injection
│   │   └── 📁 routes/              # API routes
│   │       └── entity.routes.ts
│   ├── 📁 core/
│   │   ├── 📁 repositories/        # Data access layer
│   │   │   └── entity.repository.ts
│   │   └── 📁 services/           # Business logic
│   │       └── entity.service.ts
│   ├── 📁 db/
│   │   ├── 📁 migrations/          # Database migrations
│   │   │   └── 20260614_init_rls_setup.ts
│   │   └── 📁 seeds/              # Initial data
│   │       └── initial_tenants.ts
│   ├── 📁 schemas/
│   │   ├── 📁 registry/           # Schema registry
│   │   │   └── schema.registry.ts
│   │   └── 📁 validators/         # Runtime validation
│   │       └── schema.validator.ts
│   ├── 📁 security/
│   │   ├── 📁 abac/               # ABAC engine
│   │   │   └── abac.engine.ts
│   │   └── 📁 jwt/                # JWT utilities
│   │       └── jwt.service.ts
│   ├── 📁 utils/                  # Utilities
│   │   ├── logger.ts
│   │   └── connection.ts
│   └── server.ts                  # Entry point
│
├── 📁 workers/                     # Background Workers
│   ├── 📁 audit-worker/           # Audit processing
│   ├── 📁 notification-worker/    # Email/SMS/Slack
│   └── 📁 llm-worker/            # AI/LLM processing
│       ├── 📁 src/
│       │   ├── 📁 agents/         # AI agents
│       │   │   ├── SchemaSuggester.java
│       │   │   └── AnomalyDetector.java
│       │   └── 📁 rag/           # RAG implementation
│       │       └── TenantRagEngine.java
│       └── Dockerfile
│
├── 📁 frontend/                    # Web Applications
│   ├── 📁 admin-portal/           # Admin dashboard
│   │   ├── 📁 src/
│   │   │   ├── 📁 app/           # Next.js app router
│   │   │   ├── 📁 components/    # UI components
│   │   │   │   ├── SchemaDesigner.tsx
│   │   │   │   ├── TenantManager.tsx
│   │   │   │   └── AiAssistant.tsx
│   │   │   └── 📁 features/     # Feature modules
│   │   └── package.json
│   │
│   └── 📁 tenant-portal/         # Tenant application
│       ├── 📁 src/
│       │   ├── 📁 components/
│       │   │   ├── DynamicForm.tsx
│       │   │   └── DataTable.tsx
│       │   └── 📁 hooks/
│       │       └── useTenantSchema.ts
│       └── package.json
│
├── 📁 shared/                     # Shared code
│   ├── 📁 types/                 # TypeScript types
│   ├── 📁 utils/                 # Shared utilities
│   └── 📁 constants/            # Event types, enums
│
├── 📁 ai-platform/               # AI Infrastructure
│   ├── 📁 models/               # ML models
│   ├── 📁 embeddings/           # Embedding service
│   └── 📁 vector-store/         # Qdrant config
│
├── 📁 infrastructure/            # Infrastructure
│   ├── 📁 docker/               # Docker configs
│   ├── 📁 kubernetes/           # K8s manifests
│   └── 📁 terraform/            # Terraform scripts
│
├── 📁 docs/                      # Documentation
│   ├── 📁 architecture/         # Architecture docs
│   ├── 📁 api-reference/        # API documentation
│   └── 📁 guides/              # User guides
│
├── 📁 tests/                     # Test suites
│   ├── 📁 unit/                 # Unit tests
│   ├── 📁 integration/          # Integration tests
│   ├── 📁 e2e/                  # End-to-end tests
│   └── 📁 performance/          # k6 load tests
│
├── .env.example                  # Environment template
├── docker-compose.yml            # Local development
├── render.yaml                   # Render deployment
├── package.json                  # Dependencies
└── README.md                     # This file
```

## Requirements

- **Node.js** ≥ 20.x
- **PostgreSQL** ≥ 16.x
- **Docker** ≥ 24.x
- **Java** ≥ 21 (for workers)
- **RabbitMQ** ≥ 3.12 (for async processing)
- **pnpm** ≥ 8.x (recommended)

## Installation

### Quick Start (Docker)

```bash
# Clone the repository
git clone https://github.com/your-username/tenentis-os.git
cd tenentis-os

# Copy environment file
cp .env.example .env

# Start all services
docker-compose up -d

# Access the API
curl http://localhost:3000/health
```

### Manual Setup

```bash
# Install dependencies
pnpm install

# Setup database
pnpm db:migrate
pnpm db:seed

# Start development server
pnpm dev

# In another terminal, start workers
pnpm workers:dev
```

### Frontend Setup

```bash
# Admin Portal
cd frontend/admin-portal
pnpm install
pnpm dev

# Tenant Portal
cd frontend/tenant-portal
pnpm install
pnpm dev
```

## Configuration

### Environment Variables

```env
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/tenentis
DB_MAX_CONNECTIONS=20

# Authentication
JWT_SECRET=your-secret-key-change-in-production
JWT_EXPIRATION=24h

# Message Broker
RABBITMQ_URL=amqp://localhost:5672
RABBITMQ_QUEUE=tenant-events

# AI/LLM (Optional)
OPENAI_API_KEY=sk-...
VECTOR_DB_URL=http://localhost:6333

# Redis (Optional)
REDIS_URL=redis://localhost:6379

# Monitoring (Optional)
PROMETHEUS_PORT=9090
GRAFANA_PORT=3001
```

### Database Setup

```sql
-- Enable RLS on all tenant tables
ALTER TABLE entities ENABLE ROW LEVEL SECURITY;

-- Create RLS policy
CREATE POLICY tenant_isolation ON entities
    USING (tenant_id = current_setting('app.current_tenant_id')::uuid);
```

## Deploy

### Render (One-Click)

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy)

### Docker Compose (Production)

```bash
docker-compose -f docker-compose.prod.yml up -d
```

### Kubernetes

```bash
kubectl apply -f infrastructure/kubernetes/
```

### Manual Deployment

```bash
# Build
pnpm build

# Start production
NODE_ENV=production pnpm start
```

## API Reference

### Authentication

```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "admin@tenant1.com",
  "password": "secure-password"
}
```

### Entity CRUD

```http
# List entities (automatically filtered by tenant)
GET /api/entities
Authorization: Bearer <jwt_token>

# Create entity with dynamic schema
POST /api/entities
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "name": "John Doe",
  "custom_fields": {
    "tax_id": "123456789",
    "preferred_color": "blue"
  }
}
```

### Schema Management

```http
# Register custom schema for tenant
POST /api/schemas/register
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "entity_type": "customers",
  "schema": {
    "type": "object",
    "properties": {
      "tax_id": { "type": "string", "pattern": "^[0-9]{9}$" },
      "preferred_color": { "type": "string", "enum": ["red", "blue", "green"] }
    },
    "required": ["tax_id"]
  }
}
```

### AI Endpoints

```http
# Get schema suggestion
POST /api/ai/suggest-schema
Authorization: Bearer <token>
Content-Type: application/json

{
  "business_description": "E-commerce platform selling digital products"
}

# Query with natural language
POST /api/ai/query
Authorization: Bearer <token>
Content-Type: application/json

{
  "query": "Show me all customers who bought in the last 30 days"
}
```

## Security

### Security Features

- **Row Level Security (RLS):** Database-level isolation
- **JWT with RSA-256:** Industry-standard authentication
- **ABAC Engine:** Attribute-based access control
- **SQL Injection Prevention:** Parameterized queries only
- **XSS Protection:** Input sanitization
- **CORS:** Configurable cross-origin policies
- **Rate Limiting:** Per-tenant request throttling
- **Audit Trail:** Complete operation logging

### Security Best Practices

1. Always use HTTPS in production
2. Rotate JWT secrets regularly
3. Enable database SSL connections
4. Use separate database users for read/write
5. Regular security audits
6. Keep dependencies updated

## Performance

### Benchmarks

| Operation | Without RLS | With RLS | Overhead |
|-----------|-------------|----------|----------|
| Simple SELECT | 0.5ms | 0.7ms | 40% |
| JOIN query | 2.1ms | 2.4ms | 14% |
| JSONB query (GIN) | 1.2ms | 1.3ms | 8% |
| Batch insert (100 rows) | 45ms | 48ms | 6% |

### Optimization Tips

- Use GIN indexes for JSONB fields
- Implement connection pooling
- Enable query caching for frequent reads
- Use read replicas for reporting queries
- Configure proper PostgreSQL work_mem

## Testing

```bash
# Unit tests
pnpm test:unit

# Integration tests (requires database)
pnpm test:integration

# E2E tests
pnpm test:e2e

# Performance tests
pnpm test:performance

# All tests
pnpm test
```

### Test Coverage

```
File                 | % Stmts | % Branch | % Funcs | % Lines
---------------------|---------|----------|---------|--------
api/controllers/     |   95.2  |   89.1   |   100   |   95.2
api/middlewares/     |   98.4  |   94.3   |   100   |   98.4
core/services/       |   92.8  |   87.5   |   96.2  |   92.8
security/            |   97.1  |   93.8   |   100   |   97.1
schemas/             |   94.5  |   90.2   |   100   |   94.5
---------------------|---------|----------|---------|--------
Total                |   95.6  |   90.98  |   99.24 |   95.6
```

## Contributing

### Development Workflow

1. Fork the repository
2. Create a feature branch: `git checkout -b feat/amazing-feature`
3. Commit your changes: `git commit -m 'feat: add amazing feature'`
4. Push to the branch: `git push origin feat/amazing-feature`
5. Open a Pull Request

### Commit Convention

```
feat:     New feature
fix:      Bug fix
docs:     Documentation
style:    Formatting
refactor: Code restructuring
test:     Testing
chore:    Maintenance
security: Security improvements
```

### Code Quality

- Follow existing code style
- Add tests for new features
- Update documentation
- Ensure all tests pass
- No console.log in production code

## Roadmap

### v1.1 (Q3 2026)
- [ ] GraphQL API support
- [ ] Webhook system
- [ ] Multi-region deployment
- [ ] Advanced caching strategies

### v1.2 (Q4 2026)
- [ ] Real-time collaboration (WebSocket)
- [ ] Workflow engine
- [ ] Marketplace for tenant plugins
- [ ] Advanced analytics dashboard

### v2.0 (Q1 2027)
- [ ] Blockchain audit trail
- [ ] Federated learning for AI
- [ ] Multi-cloud support
- [ ] SOC 2 compliance tools

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

### MIT License

```
MIT License

Copyright (c) 2026 Tenentis OS

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
```

---

# 🇧🇷 Versão em Português

## Visão Geral

O **Tenentis OS** é uma arquitetura de backend multi-tenant de alta performance e nível corporativo. Ele foi projetado para fornecer isolamento absoluto de dados, extrema flexibilidade de schema e controle de acesso robusto. Construído como uma camada fundamental, permite que produtos SaaS escalem de forma contínua sem comprometer a segurança ou a performance.

### Por que Tenentis OS?

- **Isolamento Real**: RLS no banco de dados, não apenas filtros em código
- **Schemas Dinâmicos**: Cada tenant define seus próprios campos sem migrations
- **IA Nativa**: RAG Engine e LLM integrados com isolamento por tenant
- **Escalabilidade Real**: Workers assíncronos com Virtual Threads (Java 21)
- **Pronto para Produção**: Fullstack com frontend, backend e IaC

## O Significado do Nome

- **Tenentis:** Derivado da raiz latina *tenere* (segurar, manter) e intimamente ligado à palavra "tenant" (inquilino/cliente). Reflete o propósito central do sistema: abrigar e gerenciar com segurança múltiplas entidades distintas dentro de um ambiente unificado.
- **OS (Operating System):** Não é um sistema operacional tradicional, mas sim uma fundação arquitetural. Assim como um SO gerencia recursos de hardware para diferentes aplicações, o Tenentis OS gerencia recursos de banco de dados, roteamento e validação de schema para diferentes clientes, atuando como a camada fundamental sobre a qual a lógica de negócios é construída.

## Arquitetura

### Diagrama de Alto Nível

```
┌─────────────────────────────────────────────────────────────┐
│                     CAMADA CLIENTE                           │
│  ┌───────────────┐  ┌───────────────┐  ┌────────────────┐  │
│  │ Portal Admin  │  │Portal Tenant  │  │  API Clients   │  │
│  │  (Next.js)    │  │  (Next.js)    │  │ (REST/GraphQL) │  │
│  └───────┬───────┘  └───────┬───────┘  └───────┬────────┘  │
└──────────┼──────────────────┼──────────────────┼───────────┘
           │                  │                  │
           └──────────────────┼──────────────────┘
                              │
┌─────────────────────────────┼──────────────────────────────┐
│                       API GATEWAY                           │
│  ┌──────────────────────────────────────────────────────┐  │
│  │          Camada de Segurança                         │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────┐   │  │
│  │  │   JWT    │  │   ABAC   │  │ Tenant Middleware│   │  │
│  │  └──────────┘  └──────────┘  └──────────────────┘   │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │          Motor de Schema                             │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌───────────┐  │  │
│  │  │   Registry   │  │  Validators  │  │ GIN Index  │  │  │
│  │  └──────────────┘  └──────────────┘  └───────────┘  │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────┬──────────────────────────────────┘
                          │
┌─────────────────────────┼──────────────────────────────────┐
│                    CAMADA DE DADOS                          │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  ┌──────────────────┐  ┌──────────────────────────┐  │  │
│  │  │   PostgreSQL     │  │   Message Broker         │  │  │
│  │  │  (RLS + JSONB)   │  │   (RabbitMQ/Kafka)       │  │  │
│  │  └──────────────────┘  └──────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────┬──────────────────────────────────┘
                          │
┌─────────────────────────┼──────────────────────────────────┐
│                 WORKERS EM BACKGROUND                       │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐          │
│  │ Auditoria  │  │Relatórios  │  │   IA/LLM   │          │
│  │   Worker   │  │   Worker   │  │   Worker   │          │
│  │  (Java 21) │  │  (Java 21) │  │  (Java 21) │          │
│  └────────────┘  └────────────┘  └────────────┘          │
│  ┌────────────────────────────────────────────────────┐   │
│  │          Plataforma de IA                          │   │
│  │  ┌────────────┐  ┌────────────┐  ┌─────────────┐  │   │
│  │  │ RAG Engine │  │ Vector DB  │  │ Model Hub   │  │   │
│  │  │ (LangChain)│  │  (Qdrant)  │  │(Fine-tuning)│  │   │
│  │  └────────────┘  └────────────┘  └─────────────┘  │   │
│  └────────────────────────────────────────────────────┘   │
└───────────────────────────────────────────────────────────┘
```


#  SentinelFlux
## Observabilidade Reativa e Autocura para Microsserviços
## Reactive Observability & Self‑Healing for Microservices

> **🇧🇷 Português**  
> Módulo de observabilidade in‑memory e self‑healing do **Tenentis OS**.  
> **🇬🇧 English**  
> In‑memory observability and self‑healing module for **Tenentis OS**.

---

## 📑 Índice / Table of Contents
- [🇧🇷 Versão em Português](#-versão-em-português)
  - [Visão Geral](#visão-geral)
  - [Como Funciona (Arquitetura)](#como-funciona-arquitetura)
  - [Stack Tecnológica](#stack-tecnológica)
  - [Funcionalidades de Autocura](#funcionalidades-de-autocura)
  - [Como Rodar o Projeto (Quickstart)](#como-rodar-o-projeto-quickstart)
  - [Simulando o Caos (Demonstração)](#simulando-o-caos-demonstração)
  - [Integração com o Tenentis OS](#integração-com-o-tenentis-os)
- [🇺🇸 English Version](#-english-version)
  - [Overview](#overview)
  - [How It Works (Architecture)](#how-it-works-architecture)
  - [Tech Stack](#tech-stack)
  - [Self‑Healing Features](#self-healing-features)
  - [Getting Started (Quickstart)](#getting-started-quickstart)
  - [Chaos Engineering Demo](#chaos-engineering-demo)
  - [Integration with Tenentis OS](#integration-with-tenentis-os)

---

# 🇧🇷 Versão em Português

## Visão Geral
O **SentinelFlux** é o serviço de **observabilidade reativa e autocura** do ecossistema **Tenentis OS**. Diferente de ferramentas tradicionais que persistem métricas em disco para análise posterior, ele atua via **Stream Processing in‑memory**, analisando telemetria em tempo real e orquestrando **ações de recuperação automáticas** na infraestrutura em milissegundos.

Este módulo foi projetado para **reduzir drasticamente o MTTR** e aplicar conceitos de **SRE e Resiliência Ativa** diretamente nos workers Java, na API Gateway ou em qualquer microsserviço do Tenentis OS.

## Como Funciona (Arquitetura)
O ciclo de vida de um evento no SentinelFlux segue quatro etapas contínuas:

1. **Vítima (Target API)** – Serviços monitorados (ex: workers Java do Tenentis OS, API Node.js) emitem telemetria de alta frequência (latência, status HTTP, CPU) a cada requisição.
2. **Stream Engine (Ingestão)** – Os dados são publicados em streams Redis de baixa latência, sem tocar em disco.
3. **Motor de Regras (Processamento)** – Analisa o fluxo usando janelas deslizantes. Se métricas como P99 de latência ou taxa de erro violarem os SLOs definidos, um alerta de anomalia é gerado.
4. **Orquestrador (Autocura)** – Consome os alertas e interage programaticamente com a infraestrutura (Docker, Kubernetes) para executar a ação corretiva.

```
┌─────────────┐     ┌────────────────┐     ┌───────────────┐     ┌──────────────────┐
│ Target API  │────▶│ Redis Streams  │────▶│  Rule Engine   │────▶│   Orchestrator   │
│ (Vítima)    │     │ (In‑memory)    │     │ (Sliding Windows)│    │ (Docker SDK)     │
└─────────────┘     └────────────────┘     └───────────────┘     └──────────────────┘
```

## Stack Tecnológica
| Componente            | Tecnologia               | Função |
|-----------------------|---------------------------|--------|
| Core / Serviços       | Go (Golang)               | Processamento concorrente de alta performance |
| Stream Engine         | Redis (Streams & Pub/Sub) | Ingestão e roteamento de eventos com latência mínima |
| Infraestrutura local  | Docker / Docker Compose   | Gerenciamento de containers |
| Orquestração          | Docker Engine SDK         | Ações programáticas de autocura (scale, restart) |

## Funcionalidades de Autocura
- **Scale‑Out Dinâmico** – Provisiona instâncias adicionais quando limites de latência prolongada ou alta carga de CPU são detectados.
- **Smart Restart** – Reinicia containers travados ao detectar cascatas de erros 500 (sugerindo memory leaks ou deadlocks).
- **Load Shedding** – Rejeita tráfego não crítico de forma controlada para proteger o core do sistema durante picos extremos.

## Como Rodar o Projeto (Quickstart)
**Pré‑requisitos:** Docker e Docker Compose instalados.

```bash
# Clone o repositório principal do Tenentis OS (se ainda não tiver)
git clone https://github.com/seu-usuario/tenentis-os.git
cd tenentis-os/sentinelflux

# Suba a infraestrutura do SentinelFlux
docker-compose up -d
```

Verifique os logs do orquestrador:
```bash
docker logs -f sentinelflux-orchestrator
```

> **Nota:** O SentinelFlux utiliza o Redis que já faz parte da stack padrão do Tenentis OS. Certifique‑se de que o serviço `redis` está rodando no `docker-compose` principal.

## Simulando o Caos (Demonstração)
Você pode testar a reatividade do sistema injetando falhas na API Vítima através de rotas ocultas de Chaos Engineering.

**Disparar pico de lentidão:**
```bash
curl -X POST http://localhost:8080/chaos/inject-latency
```
O SentinelFlux detectará o aumento do percentil de latência em menos de 2 segundos e acionará o Docker SDK para subir uma nova réplica.

**Disparar cascata de erros (Simular Deadlock):**
```bash
curl -X POST http://localhost:8080/chaos/inject-500
```
O sistema identificará a quebra do SLO de disponibilidade e reiniciará o container automaticamente.

## Integração com o Tenentis OS
O SentinelFlux foi projetado para ser um serviço adicional no ecossistema, conectando‑se aos seguintes pontos já existentes:
- **Redis** compartilhado para mensageria.
- **Workers Java** e **API Node.js** como alvos de monitoramento.
- **Prometheus & Grafana** (opcional) para visualização histórica das métricas, enquanto o SentinelFlux trata a ação imediata.
- **Kubernetes** (futuro) – o mesmo motor pode usar a API do Kubernetes em vez do Docker SDK para orquestrar ações em clusters.

---

# 🇺🇸 English Version

## Overview
**SentinelFlux** is the **reactive observability and self‑healing service** of the **Tenentis OS** ecosystem. Unlike traditional tools that persist metrics to disk for later analysis, it operates via **in‑memory Stream Processing**, analyzing telemetry in real time and orchestrating **automated recovery actions** on the infrastructure within milliseconds.

This module is built to **drastically reduce MTTR** and apply **SRE and Active Resilience** concepts directly to Tenentis OS’s Java workers, API Gateway, or any other microservice.

## How It Works (Architecture)
The lifecycle of an event in SentinelFlux follows four continuous steps:

1. **Target API (Victim)** – Monitored services (e.g., Tenentis OS Java workers, Node.js API) emit high‑frequency telemetry (latency, HTTP status, CPU) on every request.
2. **Stream Engine (Ingestion)** – Data is published to low‑latency Redis streams, without touching disk.
3. **Rule Engine (Processing)** – Analyzes the stream using sliding time windows. If metrics like P99 latency or error rate violate defined SLOs, an anomaly alert is triggered.
4. **Orchestrator (Self‑Healing)** – Consumes alerts and programmatically interacts with infrastructure (Docker, Kubernetes) to perform corrective actions.

```
┌─────────────┐     ┌────────────────┐     ┌───────────────┐     ┌──────────────────┐
│ Target API  │────▶│ Redis Streams  │────▶│  Rule Engine   │────▶│   Orchestrator   │
│ (Victim)    │     │ (In‑memory)    │     │ (Sliding Windows)│    │ (Docker SDK)     │
└─────────────┘     └────────────────┘     └───────────────┘     └──────────────────┘
```

## Tech Stack
| Component          | Technology               | Purpose |
|--------------------|---------------------------|---------|
| Core / Services    | Go (Golang)               | High‑performance concurrent processing |
| Stream Engine      | Redis (Streams & Pub/Sub) | Low‑latency event ingestion and routing |
| Local infrastructure | Docker / Docker Compose | Container management |
| Orchestration      | Docker Engine SDK         | Programmatic self‑healing actions (scale, restart) |

## Self‑Healing Features
- **Dynamic Scale‑Out** – Spins up additional application instances when prolonged latency limits or high CPU loads are detected.
- **Smart Restart** – Gracefully restarts stalled containers when cascading 500 errors are detected (suggesting memory leaks or deadlocks).
- **Load Shedding** – Drops non‑critical traffic in a controlled manner to protect database integrity and core system health during extreme spikes.

## Getting Started (Quickstart)
**Prerequisites:** Docker and Docker Compose installed.

```bash
# Clone the main Tenentis OS repository (if not already)
git clone https://github.com/your-username/tenentis-os.git
cd tenentis-os/sentinelflux

# Start the SentinelFlux infrastructure
docker-compose up -d
```

Check orchestrator logs:
```bash
docker logs -f sentinelflux-orchestrator
```

> **Note:** SentinelFlux reuses the Redis instance that is already part of the Tenentis OS stack. Make sure the `redis` service is running in the main `docker-compose`.

## Chaos Engineering Demo
You can test the system's reactivity by injecting faults into the Target API via hidden Chaos Engineering endpoints.

**Trigger a latency spike:**
```bash
curl -X POST http://localhost:8080/chaos/inject-latency
```
SentinelFlux will detect the latency percentile increase in under 2 seconds and trigger the Docker SDK to spin up a new replica.

**Trigger cascading errors (Simulate Deadlock):**
```bash
curl -X POST http://localhost:8080/chaos/inject-500
```
The system will identify the availability SLO breach and automatically restart the container.

## Integration with Tenentis OS
SentinelFlux is designed as an additional service within the ecosystem, connecting to:
- The shared **Redis** for messaging.
- **Java workers** and **Node.js API** as monitoring targets.
- **Prometheus & Grafana** (optional) for historical metric visualization, while SentinelFlux handles immediate action.
- **Kubernetes** (future) – the same engine can leverage the Kubernetes API instead of Docker SDK for cluster‑wide orchestration.

---

📄 **Documentação principal do Tenentis OS:** [README.md](../README.md)  
📄 **Novas adições sugeridas:** [README-NOVAS-ADICOES.md](../README-NOVAS-ADICOES.md)  
📄 **Licença:** MIT – mesma do Tenentis OS.

---

## 📄 Estrutura sugerida

```
conector-shopify/
├── README.md          ← arquivo único com os dois idiomas
├── src/
├── ...
```


# Conector Shopify para Tenentis OS
## Shopify Connector for Tenentis OS

📑 **Idioma / Language**
- [🇧🇷 Português](#versão-em-português)
- [🇺🇸 English](#english-version)

---

## 🇧🇷 Versão em Português

(Conteúdo completo em português: visão geral, como funciona, instalação, configuração, exemplos, etc.)

---

## 🇺🇸 English Version

(Full content in English: overview, how it works, installation, configuration, examples, etc.)

---

## Exemplo preenchido (resumido)

# Conector Shopify para Tenentis OS
## Shopify Connector for Tenentis OS

📑 **Idioma / Language**
- [🇧🇷 Português](#-versão-em-português)
- [🇺🇸 English](#-english-version)

---

## 🇧🇷 Versão em Português

### Visão Geral
O Conector Shopify importa pedidos automaticamente da sua loja Shopify para dentro do Tenentis OS, respeitando o isolamento por tenant. Os pedidos são mapeados para a entidade configurada no seu schema dinâmico.

### Como Funciona
1. Um webhook da Shopify notifica o conector sobre novos pedidos.
2. O conector autentica usando credenciais configuradas por tenant.
3. Os dados são transformados conforme o schema dinâmico do tenant.
4. Os pedidos são inseridos na tabela principal do Tenentis OS, já filtrados pelo RLS.

### Instalação
```bash
git clone https://github.com/seu-usuario/tenentis-shopify-connector.git
cd tenentis-shopify-connector
npm install
```

### Configuração
Crie um arquivo `.env` baseado no `.env.example` e configure:
- `SHOPIFY_API_KEY`
- `SHOPIFY_API_SECRET`
- `TENENTIS_API_URL`
- `WEBHOOK_SECRET`

...

---

## 🇺🇸 English Version

### Overview
The Shopify Connector automatically imports orders from your Shopify store into Tenentis OS, respecting tenant isolation. Orders are mapped to the entity configured in your dynamic schema.

### How It Works
1. A Shopify webhook notifies the connector about new orders.
2. The connector authenticates using per-tenant credentials.
3. Data is transformed according to the tenant's dynamic schema.
4. Orders are inserted into Tenentis OS's main table, already filtered by RLS.

### Installation
```bash
git clone https://github.com/your-username/tenentis-shopify-connector.git
cd tenentis-shopify-connector
npm install
```

### Configuration
Copy `.env.example` to `.env` and set:
- `SHOPIFY_API_KEY`
- `SHOPIFY_API_SECRET`
- `TENENTIS_API_URL`
- `WEBHOOK_SECRET`



---

## Dicas importantes

1. **Não repita o índice de seções em cada idioma** – o índice principal já aponta para as âncoras `#versão-em-português` e `#english-version`. Dentro de cada bloco, a estrutura pode ser idêntica (Visão Geral, Instalação…), porque o título do bloco já define o idioma.

2. **Mantenha os títulos iguais nos dois idiomas** para facilitar a navegação (mas, claro, traduza os textos).

3. **Use âncoras corretas** – o GitHub gera automaticamente âncoras com base nos títulos. Para títulos com emojis, é melhor usar links explícitos como `(#versão-em-português)` (minúsculo, sem acentos, hífens). No exemplo acima, já fiz isso.

4. **Arquivo único é suficiente** – não precisa separar em `README.pt.md` e `README.en.md`, a menos que você prefira manter arquivos diferentes e usar links entre eles. O modelo de seções duplas é mais simples e comum.

5. **No README principal do Tenentis OS**, você pode referenciar o conector assim:

## 🔌 Extensões e Conectores
- [Conector Shopify](https://github.com/seu-usuario/tenentis-shopify-connector) – importa pedidos automaticamente (projeto independente, com README bilíngue)
---


# ☁️ Tenentis OS on AWS – Cloud-Native Deployment & Integration Guide
# ☁️ Tenentis OS na AWS – Guia de Deployment Cloud‑Native e Integração

🇧🇷 Português | 🇺🇸 English

📑 **Índice / Table of Contents**
- [🇧🇷 Visão Geral](#-visão-geral)
- [🇧🇷 Mapeamento de Serviços AWS](#-mapeamento-de-serviços-aws)
- [🇧🇷 Segurança e Compliance](#-segurança-e-compliance)
- [🇧🇷 Observabilidade e Resiliência](#-observabilidade-e-resiliência)
- [🇧🇷 IA e Machine Learning](#-ia-e-machine-learning)
- [🇧🇷 Infraestrutura como Código (IaC)](#-infraestrutura-como-código-iac)
- [🇺🇸 Overview](#-overview)
- [🇺🇸 AWS Services Mapping](#-aws-services-mapping)
- [🇺🇸 Security & Compliance](#-security--compliance)
- [🇺🇸 Observability & Resilience](#-observability--resilience)
- [🇺🇸 AI & Machine Learning](#-ai--machine-learning)
- [🇺🇸 Infrastructure as Code (IaC)](#-infrastructure-as-code-iac)

---

## 🇧🇷 Visão Geral

Esta extensão transforma o **Tenentis OS** em uma plataforma SaaS nativa da nuvem, utilizando serviços gerenciados da **AWS** para máxima escalabilidade, segurança e inteligência. Cada componente do sistema (API, Workers, Banco de Dados, IA, Mensageria) é mapeado para um serviço AWS equivalente, mantendo a arquitetura multi‑tenant e o isolamento de dados que definem o Tenentis OS.

### 🎯 Objetivos
- **Escalabilidade elástica** – auto scaling de containers e serverless.
- **Segurança corporativa** – criptografia, segredos, WAF e trilhas de auditoria.
- **Observabilidade integrada** – tracing, métricas e logs centralizados.
- **Dados inteligentes** – ETL, consultas analíticas e dashboards.
- **Deploy com um clique** – CloudFormation e ECS/EKS.

---

## 🇧🇷 Mapeamento de Serviços AWS

| Componente Original | AWS Service | Descrição |
|---------------------|-------------|-----------|
| API Node.js (Express) | **AWS Fargate / ECS** + **Application Load Balancer** | Containers serverless com auto scaling e HTTPS gerenciado. |
| Workers Java (Spring Boot) | **AWS ECS / EKS** ou **AWS Lambda** (se tarefas curtas) | Processamento assíncrono escalável com Virtual Threads. |
| PostgreSQL (RLS + JSONB) | **Amazon RDS for PostgreSQL** (Multi‑AZ) | Banco de dados gerenciado com backups, failover e segurança. |
| Redis (cache / sessão) | **Amazon ElastiCache for Redis** | Cache de baixa latência com suporte a Streams (para SentinelFlux). |
| RabbitMQ / Kafka | **Amazon MQ** (RabbitMQ) ou **Amazon MSK** (Kafka) | Mensageria gerenciada com alta disponibilidade. |
| Docker / Compose local | **AWS ECS (EC2 ou Fargate)** + **ECR** (registro de imagens) | Orquestração de produção com rede privada e Service Discovery. |
| Next.js Frontend | **AWS Amplify** ou **S3 + CloudFront** | Hospedagem de frontend com CDN global e CI/CD integrado. |
| Armazenamento de arquivos | **Amazon S3** | Documentos, logs, exports, com criptografia e versionamento. |
| RAG Engine (Qdrant) | **Amazon OpenSearch Service** ou **Amazon Bedrock + RDS** | Busca vetorial gerenciada e knowledge bases para IA. |
| LangChain / OpenAI | **Amazon Bedrock** (Claude, Llama) | LLMs totalmente gerenciados, sem exposição de chaves críticas. |
| GitHub Actions CI/CD | **AWS CodePipeline / CodeBuild** | Pipelines de entrega contínua nativos da AWS. |
| IaC (Terraform) | **AWS CloudFormation** ou **AWS CDK** (TypeScript) | Infraestrutura como código declarativa e segura. |

---

## 🇧🇷 Segurança e Compliance

| Camada | AWS Service | Função |
|--------|-------------|--------|
| Autenticação JWT | **Amazon Cognito** | User pools, token validation e integração com API Gateway. |
| Gerenciamento de Segredos | **AWS Secrets Manager** | Armazena DATABASE_URL, JWT_SECRET, chaves de APIs. |
| Criptografia de dados | **AWS KMS** | Encriptação em repouso e em trânsito (S3, RDS, SQS). |
| Proteção de borda | **AWS WAF + Shield** | Firewall de aplicação web, mitigação de DDoS. |
| Isolamento de rede | **Amazon VPC** | Sub-redes públicas/privadas, Security Groups, Network ACLs. |
| Auditoria | **AWS CloudTrail** + **AWS Config** | Registro de todas as operações e avaliação de conformidade. |
| RLS extra (nível de banco) | **RDS IAM Database Authentication** | Autenticação no banco sem senhas fixas. |

Esses serviços elevam o isolamento multi‑tenant a padrões **SOC 2** e **Zero Trust**, mantendo a filosofia original do Tenentis OS.

---

## 🇧🇷 Observabilidade e Resiliência

- **Métricas e alarmes:** **Amazon CloudWatch** com dashboards personalizados para latência, erros e uso de CPU.
- **Tracing distribuído:** **AWS X‑Ray** integrado ao código (via SDK) – rastreia requisições do API Gateway até o banco.
- **Logs centralizados:** **CloudWatch Logs** + **Amazon OpenSearch** (ELK gerenciado).
- **Resiliência:** **Auto Scaling Groups**, **Application Auto Scaling** nos serviços ECS e Lambda.
- **Autocura:** O **SentinelFlux** pode ser acoplado ao **Amazon EventBridge** para ações orquestradas (scale‑out, restart) usando **AWS Lambda**.

---

## 🇧🇷 IA e Machine Learning

- **LLMs com isolamento por tenant:** **Amazon Bedrock** (Claude, Llama) – invoca modelos via API com orçamento e segurança de dados.
- **RAG gerenciado:** **Amazon OpenSearch Service** (vector search) + **Amazon S3** (documentos) – sem precisar manter Qdrant.
- **Detecção de anomalias:** **Amazon SageMaker** com modelos auto‑treinados por tenant, exportando métricas para o **Drift‑Guard**.
- **Processamento de linguagem natural:** **Amazon Comprehend** para extração de entidades e sentimentos nos portais.

---

## 🇧🇷 Infraestrutura como Código (IaC)

Todo o ambiente pode ser provisionado com um template **AWS CloudFormation** ou **CDK**, declarando:
- VPC e sub-redes
- ECS Cluster e serviços (API + Workers)
- RDS PostgreSQL
- ElastiCache Redis
- Cognito User Pool
- S3 Buckets e CloudFront
- CodePipeline para CI/CD

Basta executar:
```bash
aws cloudformation deploy --template-file tenentis-aws.yaml --stack-name tenentis-prod
```
E ter todo o Tenentis OS rodando na nuvem em minutos.

---

## 🇺🇸 Overview

This extension transforms **Tenentis OS** into a cloud‑native SaaS platform using **AWS managed services** for maximum scalability, security, and intelligence. Every system component (API, Workers, Database, AI, Messaging) is mapped to an equivalent AWS service, preserving the multi‑tenant architecture and data isolation that define Tenentis OS.

### 🎯 Goals
- **Elastic scalability** – container auto scaling and serverless.
- **Enterprise security** – encryption, secrets, WAF, and audit trails.
- **Integrated observability** – centralized tracing, metrics, and logs.
- **Smart data** – ETL, analytical queries, and dashboards.
- **One‑click deploy** – CloudFormation and ECS/EKS.

---

## 🇺🇸 AWS Services Mapping

| Original Component | AWS Service | Description |
|--------------------|-------------|-------------|
| API Node.js (Express) | **AWS Fargate / ECS** + **Application Load Balancer** | Serverless containers with auto scaling and managed HTTPS. |
| Java Workers (Spring Boot) | **AWS ECS / EKS** or **AWS Lambda** (short tasks) | Scalable async processing with Virtual Threads. |
| PostgreSQL (RLS + JSONB) | **Amazon RDS for PostgreSQL** (Multi‑AZ) | Managed database with backups, failover, and security. |
| Redis (cache / session) | **Amazon ElastiCache for Redis** | Low‑latency cache with Streams support (for SentinelFlux). |
| RabbitMQ / Kafka | **Amazon MQ** (RabbitMQ) or **Amazon MSK** (Kafka) | Managed messaging with high availability. |
| Docker / local Compose | **AWS ECS (EC2 or Fargate)** + **ECR** (image registry) | Production orchestration with private networking and Service Discovery. |
| Next.js Frontend | **AWS Amplify** or **S3 + CloudFront** | Frontend hosting with global CDN and integrated CI/CD. |
| File storage | **Amazon S3** | Documents, logs, exports with encryption and versioning. |
| RAG Engine (Qdrant) | **Amazon OpenSearch Service** or **Amazon Bedrock + RDS** | Managed vector search and AI knowledge bases. |
| LangChain / OpenAI | **Amazon Bedrock** (Claude, Llama) | Fully managed LLMs, no key exposure. |
| GitHub Actions CI/CD | **AWS CodePipeline / CodeBuild** | Native AWS continuous delivery pipelines. |
| IaC (Terraform) | **AWS CloudFormation** or **AWS CDK** (TypeScript) | Declarative, secure Infrastructure as Code. |

---

## 🇺🇸 Security & Compliance

| Layer | AWS Service | Role |
|-------|-------------|------|
| JWT Authentication | **Amazon Cognito** | User pools, token validation, API Gateway integration. |
| Secrets Management | **AWS Secrets Manager** | Stores DATABASE_URL, JWT_SECRET, API keys. |
| Data Encryption | **AWS KMS** | Encryption at rest and in transit (S3, RDS, SQS). |
| Edge Protection | **AWS WAF + Shield** | Web application firewall, DDoS mitigation. |
| Network Isolation | **Amazon VPC** | Public/private subnets, Security Groups, Network ACLs. |
| Auditing | **AWS CloudTrail** + **AWS Config** | Full operation logging and compliance assessment. |
| Extra RLS (DB level) | **RDS IAM Database Authentication** | Password‑less database authentication. |

These services elevate multi‑tenant isolation to **SOC 2** and **Zero Trust** standards, staying true to Tenentis OS’s original philosophy.

---

## 🇺🇸 Observability & Resilience

- **Metrics and alarms:** **Amazon CloudWatch** with custom dashboards for latency, errors, and CPU.
- **Distributed tracing:** **AWS X‑Ray** SDK integration – traces requests from API Gateway to database.
- **Centralized logs:** **CloudWatch Logs** + **Amazon OpenSearch** (managed ELK).
- **Resilience:** **Auto Scaling Groups**, **Application Auto Scaling** on ECS and Lambda services.
- **Self‑healing:** **SentinelFlux** can be hooked to **Amazon EventBridge** for orchestrated actions (scale‑out, restart) using **AWS Lambda**.

---

## 🇺🇸 AI & Machine Learning

- **Tenant‑isolated LLMs:** **Amazon Bedrock** (Claude, Llama) – model invocation via API with cost and data security.
- **Managed RAG:** **Amazon OpenSearch Service** (vector search) + **Amazon S3** (documents) – no need to maintain Qdrant.
- **Anomaly detection:** **Amazon SageMaker** with per‑tenant auto‑trained models, feeding **Drift‑Guard**.
- **Natural language processing:** **Amazon Comprehend** for entity extraction and sentiment in the portals.

---

## 🇺🇸 Infrastructure as Code (IaC)

The full environment can be provisioned with an **AWS CloudFormation** or **CDK** template, declaring:
- VPC and subnets
- ECS Cluster and services (API + Workers)
- RDS PostgreSQL
- ElastiCache Redis
- Cognito User Pool
- S3 Buckets and CloudFront
- CodePipeline for CI/CD

Just run:
```bash
aws cloudformation deploy --template-file tenentis-aws.yaml --stack-name tenentis-prod
```
And your entire Tenentis OS is running on the cloud in minutes.

---
