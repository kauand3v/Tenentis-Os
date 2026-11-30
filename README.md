# Tenentis OS

### A tenant-aware foundation for extensible SaaS applications

<p align="center">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">
  <img alt="Multi-tenant architecture" src="https://img.shields.io/badge/Architecture-Multi--Tenant-725AC1?style=for-the-badge">
  <img alt="Research prototype" src="https://img.shields.io/badge/Stage-Experimental-orange?style=for-the-badge">
</p>

<p align="center">
  <strong>One application foundation. Explicit tenant boundaries. Extensible data models.</strong>
</p>

---

> **Project status:** Tenentis OS is an independent software-engineering project in active development. The repository contains an architectural direction and a multi-part codebase, but the presence of a component in the architecture does not mean that it is complete, integrated, tested, or production-ready. Check the implementation and test status before relying on any capability.

## Overview

**Tenentis OS** explores the design of a tenant-aware SaaS backend foundation. Its central engineering problem is how to support multiple customer organizations in a shared application while keeping authorization, data access, extensible schemas, and background processing understandable and testable.

The project focuses on four areas:

- **Tenant isolation:** enforce tenant boundaries in the application and, where appropriate, at the PostgreSQL layer with Row-Level Security (RLS).
- **Extensible data:** combine stable relational fields with carefully validated JSONB data for tenant-specific attributes.
- **Access control:** derive tenant context from authenticated identity and apply explicit authorization rules.
- **Asynchronous work:** explore background processing for tasks that should not run inside an API request.

Tenentis OS is not a traditional operating system. The name describes its intended role as a foundational layer for multi-tenant SaaS applications.

## Design goals

1. Make tenant ownership explicit throughout the request and data-access lifecycle.
2. Use PostgreSQL RLS as defense in depth, not as a substitute for application authorization.
3. Keep tenant-defined fields flexible without making every business entity an unstructured document.
4. Separate HTTP handling, business logic, persistence, and background work.
5. Prefer reproducible tests and documented trade-offs over unsupported performance or security claims.

## Architecture

The following diagram represents the **intended architecture** described by the project. It is not a deployment diagram and does not imply that every service is currently implemented or connected.

```mermaid
flowchart TB
    CLIENT[Web clients and API consumers]
    API[Node.js / TypeScript API]
    AUTH[Authentication and authorization]
    TENANT[Tenant context and policy checks]
    DOMAIN[Application services]
    SCHEMA[Schema registry and validation]
    REPO[Repositories / data access]
    DB[(PostgreSQL<br/>Relational data + JSONB + RLS)]
    BROKER[(Message broker<br/>Optional / planned)]
    WORKERS[Background workers<br/>Optional / planned]
    AI[AI and retrieval integrations<br/>Optional / experimental]

    CLIENT --> API
    API --> AUTH
    AUTH --> TENANT
    TENANT --> DOMAIN
    DOMAIN --> SCHEMA
    DOMAIN --> REPO
    SCHEMA --> REPO
    REPO --> DB
    DOMAIN -. asynchronous jobs .-> BROKER
    BROKER -.-> WORKERS
    WORKERS --> DB
    DOMAIN -. optional integrations .-> AI
```

### Request lifecycle

A tenant-aware request should follow this sequence:

1. The API authenticates the caller.
2. The application resolves the caller's tenant membership and permissions from trusted identity data.
3. The request enters a tenant-scoped application context.
4. Database operations execute inside an explicitly scoped transaction or connection context.
5. PostgreSQL RLS provides an additional row-level boundary for tables configured with policies.
6. The application returns only the authorized result.

A `tenant_id` supplied directly in an untrusted request body must never be treated as proof of tenant membership.

## Core engineering areas

### 1. Multi-tenancy and Row-Level Security

PostgreSQL RLS can enforce row visibility and write checks at the database layer. It is useful as defense in depth, but it is not an absolute isolation guarantee by itself.

A robust implementation must account for:

- Table owners, superusers, and roles with `BYPASSRLS` privileges.
- Separate, least-privilege application database roles.
- Policies for both reads and writes (`USING` and `WITH CHECK`).
- Missing or malformed tenant context.
- Connection pooling and transaction boundaries.
- Tenant membership and authorization checks before database access.
- Tests proving that one tenant cannot read or modify another tenant's rows.

An illustrative policy pattern is shown below. Adapt it to the actual schema and application roles before use:

```sql
ALTER TABLE tenant_records ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_records_isolation
ON tenant_records
USING (
  tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::uuid
)
WITH CHECK (
  tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::uuid
);
```

The application should set the tenant context using a parameterized statement **inside the same transaction** as the protected queries. For example, PostgreSQL's transaction-local `set_config` can be used with a trusted tenant identifier:

```sql
SELECT set_config('app.tenant_id', $1, true);
```

The third argument makes the setting transaction-local. The application must still ensure the identifier comes from authenticated and authorized server-side context, not from an untrusted client claim. Use a non-owner application role without `BYPASSRLS`; evaluate `FORCE ROW LEVEL SECURITY` where appropriate. Validate the exact behavior against the PostgreSQL version and deployment roles in use.

### 2. Dynamic fields with JSONB

The design uses JSONB to support tenant-specific attributes alongside stable relational columns.

This approach can reduce the need for a separate table migration every time a tenant adds a custom field. It does **not** eliminate schema design, validation, indexing, or migration work altogether.

A practical implementation should:

- Keep frequently queried and relationally important attributes as typed columns.
- Validate custom payloads against a versioned schema before persistence.
- Define limits for payload size, nesting, and allowed field types.
- Add GIN or expression indexes only for query patterns that justify them.
- Version tenant schemas and define how existing records behave when a schema changes.

JSONB queries are not automatically as fast as ordinary typed-column queries. Performance must be measured with representative data and query plans.

### 3. Authorization

The architecture explores JWT-based authentication and attribute-based authorization (ABAC). These concerns should remain distinct:

- **Authentication** establishes the identity of the caller.
- **Tenant membership** establishes which tenant or tenants the caller may access.
- **Authorization** determines which action the caller may perform on a resource.
- **RLS** provides an additional database-level row boundary.

Do not rely on a JWT claim alone as the complete authorization decision. Validate token issuer, audience, signature algorithm, expiry, and relevant claims. Apply authorization checks at the appropriate service boundary.

### 4. Background processing

Long-running tasks may be moved out of the API request path and into background workers. The design material references Java 21, Spring Boot, and message brokers, but the exact worker and broker topology must be verified against the current source code before it is documented as an operational feature.

Java virtual threads can simplify high-concurrency blocking I/O designs. They do not make CPU-bound work faster, remove database connection limits, or guarantee millions of useful concurrent jobs. Capacity still depends on downstream services, queue limits, back-pressure, and resource budgets.

### 5. AI and retrieval integrations

The broader project concept includes tenant-aware RAG, vector search, document processing, and schema suggestions. Treat these as optional extensions until their code, tenant isolation model, evaluation data, and operational controls are demonstrable.

AI-generated output must not be trusted as an authorization decision or be allowed to bypass tenant-scoped data access.


## Application Modules

Tenentis OS is designed as a modular foundation for
multi-tenant SaaS applications.

The platform separates shared infrastructure concerns
from business-specific application functionality.

The core platform is responsible for:

- Tenant and organization management.
- User identity and membership.
- Authentication and authorization.
- Tenant-scoped data access.
- Database isolation and security policies.
- Shared infrastructure and platform services.

Application modules can introduce domain-specific
functionality without coupling business logic to the
underlying tenancy infrastructure.

### Planned Modules

| Module | Purpose | Status |
|---|---|---|
| CRM | Customer, lead and sales pipeline management | Planned |
| Conversations | Shared inbox and customer communication | Planned |
| Automation | Event-driven workflows and business rules | Planned |
| AI Assistant | AI-powered workflows and agent integration | Planned |
| Billing | Subscription management and usage entitlements | Planned |

These modules represent architectural directions.
They should not be considered implemented until their
code, integrations and tests are available.

## Technology direction

The repository and its design documentation refer to the following technologies. This table describes the **documented technology direction**, not a verified statement that every dependency is installed or every integration is working.

| Area | Technology referenced | Intended role |
|---|---|---|
| Backend | Node.js, TypeScript, Express | API and application services |
| Database | PostgreSQL | Relational persistence, RLS, and JSONB |
| Frontend | Next.js, React | Admin and tenant-facing interfaces |
| Background workers | Java 21, Spring Boot | Asynchronous processing experiments |
| Messaging | RabbitMQ or Kafka | Event transport; choose and validate one initial broker |
| Cache / streams | Redis | Optional cache and event-stream experiments |
| AI / retrieval | LangChain, Qdrant, LLM APIs | Optional RAG and document workflows |
| Local infrastructure | Docker, Docker Compose | Reproducible development environment |
| Observability | Prometheus, Grafana, ELK | Metrics and logs, if configured |
| Deployment | Render, AWS, Kubernetes, Terraform | Deployment and infrastructure research |

Do not add a technology badge or claim an integration as implemented unless it is represented in the dependency manifests, source code, configuration, and tests.

## Repository layout

The current repository root exposes the following top-level areas and files. Their presence does not imply that each submodule is complete:

```text
.
├── ai-platform/
├── docker/
├── docs/
├── frontend/
├── infrastructure/
├── scripts/
├── shared/
├── src/
├── tests/
├── workers/
├── .env.example
├── package.json
├── pnpm-workspace.yaml
├── docker-compose.yml
├── render.yaml
└── README.md
```

Use the source tree and package manifests as the source of truth for exact package names, scripts, entry points, and runnable services.

## Development status

The repository is an evolving prototype. Use these labels consistently in issues, documentation, and pull requests:

| Status | Meaning |
|---|---|
| **Implemented** | Present in source and verified by a repeatable test or working example |
| **In Progress** | Code exists but behavior, integration, or validation is incomplete |
| **Planned** | Intended but not yet implemented |
| **Research** | An exploratory direction without a committed implementation |

Do not infer implementation status from the architecture diagram, directory names, or this README.

## Security considerations

Tenentis OS deals with multi-tenant data, so tenant isolation is a security boundary.

Before treating the project as suitable for sensitive or production workloads, validate at least:

- RLS behavior using the same non-owner database role used by the application.
- Cross-tenant read, update, delete, and insert isolation.
- Missing tenant context and invalid tenant context behavior.
- Connection-pool reuse across transactions and tenants.
- Role ownership, `BYPASSRLS`, and table-owner behavior.
- Authorization for administrative and cross-tenant operations.
- Input validation and parameterized database queries.
- Secret management, logging redaction, and dependency security.
- Backup, restore, migration, and incident-recovery procedures.

RLS is one layer in a larger security model. It does not replace authentication, authorization, least privilege, secure configuration, or testing.

## Build, run, and test

The repository contains package and infrastructure manifests, but the commands previously shown in this README have not been validated here against the current scripts and service definitions. To avoid publishing broken quick-start instructions, this document intentionally does not claim a one-command installation or production deployment.

Before documenting a command, verify it against:

- `package.json` and workspace package manifests;
- the actual package manager and lockfile;
- `docker-compose.yml` and referenced Dockerfiles;
- database migration and seed scripts;
- worker entry points;
- available test scripts and required test services.

A useful verification sequence for maintainers is:

1. Install dependencies from the committed lockfile.
2. Run formatting, linting, and type-checking scripts that actually exist.
3. Start the minimum supported database and dependencies.
4. Apply migrations from a clean database.
5. Run unit and integration tests.
6. Run explicit multi-tenant isolation tests using the application database role.
7. Record the exact commands, versions, and outcomes in the documentation.

No test-coverage percentage or benchmark result is published here because the figures in the previous README were not accompanied by reproducible reports or methodology.

## Roadmap

The roadmap prioritizes a small, testable multi-tenant core before adding additional services.

### Phase 0 — Repository and configuration hygiene

- Remove tracked local environment files and verify `.gitignore` rules.
- Confirm the intended license and add the corresponding license file.
- Verify workspace packages, build scripts, Docker Compose services, and deployment manifests.
- Remove stale examples and placeholder commands.

### Phase 1 — Tenant-aware data foundation

- Define tenant, user, membership, and core entity models.
- Add PostgreSQL migrations and constraints.
- Implement RLS policies with least-privilege roles.
- Add cross-tenant isolation integration tests.
- Verify transaction-local tenant context with connection pooling.

### Phase 2 — API and dynamic schema

- Stabilize authentication and tenant membership resolution.
- Define API contracts and validation behavior.
- Implement a versioned schema registry.
- Validate JSONB payloads and define indexing strategy.

### Phase 3 — Authorization and auditability

- Define authorization policies and ABAC boundaries.
- Add structured audit events for sensitive operations.
- Define privileged administrative workflows.

### Phase 4 — Asynchronous processing

- Select one message broker for the first working integration.
- Define event contracts, retries, idempotency, and dead-letter handling.
- Add worker-level tenant context and integration tests.

### Phase 5 — Optional ecosystem integrations

- Evaluate SentinelFlux as a separate observability and recovery module.
- Develop external connectors only when there is a tested integration.
- Evaluate AI/RAG features with tenant-isolation and privacy tests.
- Publish cloud deployment templates only after validating them in a reproducible environment.

### Phase 6 — Modular Application Architecture

- Define module boundaries and contracts.
- Establish shared interfaces for platform services.
- Define tenant-aware module registration.
- Implement module-level authorization.
- Establish module configuration and lifecycle rules.

### Phase 7 — CRM Reference Module

- Implement customer and contact management.
- Add lead and opportunity management.
- Implement configurable sales pipelines.
- Add tasks and activity history.
- Define tenant-scoped CRM data access.
- Add integration tests for module isolation.
  

## Related design documents

The original README contained several separate documents. They should live outside the main product overview:

- [SentinelFlux design](docs/sentinelflux-design.md) — proposed observability and controlled-recovery module.
- [AWS deployment reference](docs/aws-deployment-reference.md) — cloud architecture mapping, not a ready-to-run deployment.
- [Shopify connector design](docs/shopify-connector-design.md) — proposed integration contract, not a published connector implementation.

## Contributing

Contributions should be small, testable, and consistent with the project's current maturity.

1. Open an issue describing the problem or proposed change.
2. Keep changes scoped to one concern.
3. Add tests for behavior changes, especially tenant-boundary behavior.
4. Document configuration and security implications.
5. Include the commands and outcomes used to verify the change.

Do not submit secrets, real customer data, or unredacted production logs.

## License

The previous README stated that the project used the MIT License, but a `LICENSE` file was not visible in the repository root listing when this documentation was reviewed. Add and verify the intended license file before publishing a license badge or making a definitive licensing claim.

## Author

**Kauan Oliveira**  
GitHub: [@kauand3v](https://github.com/kauand3v)

---

<p align="center">
  <strong>Tenentis OS — Make tenant boundaries explicit. Make extensibility deliberate.</strong>
</p>
