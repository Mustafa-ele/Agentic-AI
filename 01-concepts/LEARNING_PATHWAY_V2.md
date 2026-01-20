# Aspect 1: Learning Pathway - Concepts (v2)

> **Goal**: Understand the theoretical foundations grounded in our codebase so you can effectively frame requirements and review AI-generated plans.

---

## How to Use This Document

1. **Read the [Generic Learning Prompt Template](../LEARNING_PROMPT_TEMPLATE.md)** first - it provides general guidelines for all learning
2. **Complete Phase 1 first** - these are core concepts required to start contributing
3. **Choose your Component Track** after Phase 1 (Frontend, Backend, Python, or Infrastructure)
4. **Paste the learning prompt** into your AI assistant (Claude, ChatGPT, Windsurf, etc.)
5. **Stay within scope** - if AI mentions advanced topics, it will tell you which phase they belong to

---

## Phase Definitions

| Phase       | Description                                    | Goal                                                                   | Estimated Duration |
| ----------- | ---------------------------------------------- | ---------------------------------------------------------------------- | ------------------ |
| **Phase 1** | Core concepts required to start contributing   | Can make small contributions, understand basic code reviews            | ~15-20 hours       |
| **Phase 2** | Deeper concepts for more complex contributions | Can work on features independently, understand architectural decisions | ~10-15 hours       |
| **Phase 3** | Advanced/specialized topics                    | Can lead features, make architectural decisions, mentor others         | ~5-10 hours        |

---

## Component Tracks

After completing **Phase 1 (Common)**, choose your primary track:

| Track              | Services                                               | Primary Language            | Phase 1 Additions                          |
| ------------------ | ------------------------------------------------------ | --------------------------- | ------------------------------------------ |
| **Frontend**       | Frontend service                                       | TypeScript, React, Next.js  | React, Next.js, Zustand, Custom Hooks      |
| **Backend**        | Main service                                           | TypeScript, Elysia, Drizzle | TypeScript, Elysia, Drizzle, Zod           |
| **Python**         | Conversational, Non-Conv, Vectorization, Redis Queuing | Python, FastAPI, LangChain  | FastAPI, Pydantic, LangChain, Async Python |
| **Infrastructure** | Redis, PostgreSQL, NATS, Weaviate, MinIO               | Various                     | Phase 3 topics, learn as needed            |

---

## Quick Reference: All Concepts by Phase

### Phase 1 (Core - Required for All) - ~15-20 hours

| #   | Concept                    | Track            | Time   |
| --- | -------------------------- | ---------------- | ------ |
| 1   | Microservices Architecture | Common           | 45 min |
| 2   | Multi-Tenancy              | Common           | 45 min |
| 3   | Event-Driven Architecture  | Common           | 45 min |
| 4   | API Design (RESTful)       | Common           | 30 min |
| 5   | Authentication & RBAC      | Common           | 45 min |
| 6   | Database Design & ORM      | Common           | 45 min |
| 7   | Async Programming          | Common           | 45 min |
| 8   | Streaming (SSE)            | Common           | 30 min |
| 16  | TypeScript Type System     | Backend/Frontend | 45 min |
| 17  | Elysia Framework           | Backend          | 45 min |
| 18  | Drizzle ORM                | Backend          | 45 min |
| 19  | Zod Validation             | Backend          | 30 min |
| 21  | FastAPI Framework          | Python           | 45 min |
| 22  | Pydantic                   | Python           | 30 min |
| 23  | LangChain & LangGraph      | Python           | 60 min |
| 24  | Async Python               | Python           | 45 min |
| 25  | React Fundamentals         | Frontend         | 60 min |
| 26  | Next.js App Router         | Frontend         | 45 min |
| 27  | State Management (Zustand) | Frontend         | 30 min |
| 30  | Custom Hooks               | Frontend         | 45 min |

### Phase 2 (Deeper Knowledge) - ~10-15 hours

| #   | Concept                    | Track    | Time   |
| --- | -------------------------- | -------- | ------ |
| 9   | Caching Strategies         | Common   | 45 min |
| 10  | Error Handling & Logging   | Common   | 30 min |
| 11  | Testing Strategies         | Common   | 60 min |
| 12  | Docker & Containerization  | Common   | 45 min |
| 13  | Vector Databases & RAG     | Python   | 60 min |
| 14  | LLM Integration            | Python   | 60 min |
| 15  | Queue-Based Job Processing | Common   | 45 min |
| 20  | Bun Runtime                | Backend  | 30 min |
| 28  | TailwindCSS                | Frontend | 45 min |
| 29  | shadcn/ui Components       | Frontend | 30 min |

### Phase 3 (Advanced/Infrastructure) - ~5-10 hours

| #   | Concept        | Track          | Time   |
| --- | -------------- | -------------- | ------ |
| 31  | Redis          | Infrastructure | 45 min |
| 32  | PostgreSQL     | Infrastructure | 45 min |
| 33  | NATS JetStream | Infrastructure | 45 min |
| 34  | Weaviate       | Infrastructure | 45 min |
| 35  | MinIO (S3)     | Infrastructure | 30 min |

---

# Phase 1: Core Concepts (Required for All)

## 1. Microservices Architecture

| Attribute         | Value                                                                                                         |
| ----------------- | ------------------------------------------------------------------------------------------------------------- |
| **Phase**         | Phase 1                                                                                                       |
| **Track**         | Common (All Tracks)                                                                                           |
| **Time Estimate** | 45 minutes                                                                                                    |
| **Description**   | Architectural pattern where an application is composed of loosely coupled, independently deployable services. |

**Our Implementation**:

- 8 core services: Main Service, Conversational, Non-Conversational, Vectorization, Redis Queuing, Audit Trail, Agent Builder, Frontend
- Services communicate via REST APIs and NATS messaging
- See: `PLATFORM_OVERVIEW.md`

**In Scope (Learn Now)**:

- What microservices are and why we use them
- How our 8 services are organized
- Service-to-service communication patterns (REST, NATS)
- Data isolation per service

**Out of Scope (Later Phases)**:

- Service mesh and Kubernetes orchestration (Phase 3)
- Advanced deployment strategies like blue-green (Phase 3)
- Circuit breakers and resilience patterns (Phase 2)

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 45 minutes for this concept.

**Current Concept:** Microservices Architecture
**Phase:** Phase 1
**Track:** Common (All Tracks)

**What I Need to Learn (In Scope):**
1. **Microservices Fundamentals**
   - What microservices are (in practice, not theory)
   - Why microservices are a good fit for an AI Agentic Platform
   - How microservices differ from a modular monolith

2. **Service Boundaries in Our Platform**
   - Responsibilities of each of the 8 services
   - Why these boundaries exist
   - What belongs in Main Service vs other services

3. **Service-to-Service Communication**
   - When to use synchronous REST calls
   - When to use asynchronous NATS events
   - Examples from our platform (e.g., Audit Trail, Vectorization)

4. **Data Isolation**
   - Why each service owns its data
   - How services share data safely without shared databases
   - Common data isolation violations and their consequences

5. **Common Pitfalls**
   - Distributed monoliths
   - Tight coupling between services
   - Overusing REST or underusing async messaging

**What I Should NOT Learn Right Now (Out of Scope):**
- Service mesh and Kubernetes orchestration (Phase 3)
- Advanced deployment strategies (Phase 3)
- Circuit breakers and resilience patterns (Phase 2)

**Our Platform Context:**
Our platform has 8 services:
- Main Service (Elysia/Bun) - API Gateway, Auth, RBAC
- Conversational Service (FastAPI) - Chat agents with RAG
- Non-Conversational Service (FastAPI) - Workflow agents
- Vectorization Service (FastAPI) - Document processing
- Redis Queuing Service (FastAPI) - Job queue management
- Audit Trail Service (Bun/NATS) - Event logging
- Frontend (Next.js) - User interface

Teach me microservices with practical examples relevant to this AI orchestration platform.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

## 2. Multi-Tenancy

| Attribute         | Value                                                                                                                    |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Phase**         | Phase 1                                                                                                                  |
| **Track**         | Common (All Tracks)                                                                                                      |
| **Time Estimate** | 45 minutes                                                                                                               |
| **Description**   | Software architecture where a single instance serves multiple tenants (organizations) while keeping their data isolated. |

**Our Implementation**:

- Every database query includes `organizationId` filter
- Weaviate uses tenant-specific class prefixes
- Redis keys are namespaced by tenant
- Files stored with tenant-prefixed paths

**In Scope (Learn Now)**:

1. **Multi-Tenancy Fundamentals**
   - What multi-tenancy means in a SaaS application
   - Why multi-tenancy is critical for security, trust, and scalability
   - How multi-tenancy differs from simple user-based access control

2. **Tenant Isolation Using `organizationId`**
   - Why `organizationId` is the primary isolation boundary in our platform
   - How tenant context flows from authentication → API → services → database
   - How `organizationId` should be validated and never trusted from the client

3. **Query Patterns That Enforce Tenant Isolation**
   - Mandatory tenant filters in every read/write query
   - Safe patterns (`WHERE organization_id = :orgId`)
   - Dangerous patterns (missing filters, implicit joins, background jobs)

4. **Security Implications & Data Leakage Prevention**
   - How cross-tenant data leaks happen in real systems
   - Horizontal privilege escalation vs authentication failures
   - Why “authorized user” does NOT automatically mean “authorized tenant”

5. **Common Pitfalls**
   - Forgetting tenant filters in new tables or features
   - Reusing admin queries in user-facing APIs
   - Async jobs and event handlers losing tenant context

**Out of Scope (Later Phases)**:

- Database-per-tenant architecture (not our approach)
- Schema-per-tenant patterns (not our approach)
- Multi-region tenant deployment (Phase 3)

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 45 minutes for this concept.

**Current Concept:** Multi-Tenancy
**Phase:** Phase 1
**Track:** Common (All Tracks)

**What I Need to Learn (In Scope):**
- What multi-tenancy is and why it's important for SaaS
- Our approach: shared schema with organizationId filtering
- Security implications and how to prevent tenant data leakage
- Correct vs incorrect query patterns (always filter by organizationId)

**What I Should NOT Learn Right Now (Out of Scope):**
- Database-per-tenant architecture (not our approach)
- Schema-per-tenant patterns (not our approach)
- Multi-region tenant deployment (Phase 3)

**Our Platform Context:**
- Database: Every table has organizationId column, all queries filter by it
- Vector Store (Weaviate): Tenant-specific class prefixes
- Redis: Key namespacing by tenant
- Files: Tenant-prefixed object paths in MinIO

Teach me multi-tenancy with code examples showing correct vs incorrect query patterns.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

## 3. Event-Driven Architecture

| Attribute         | Value                                                                                                                    |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Phase**         | Phase 1                                                                                                                  |
| **Track**         | Common (All Tracks)                                                                                                      |
| **Time Estimate** | 45 minutes                                                                                                               |
| **Description**   | Architecture pattern where services communicate through events. Producers emit events without knowing who consumes them. |

**Our Implementation**:

- NATS JetStream for audit events and inter-service communication
- Redis Streams for job queuing
- SSE (Server-Sent Events) for real-time streaming to frontend

**In Scope (Learn Now)**:

- Event-driven vs request-response: when to use each
- Basic concepts of NATS JetStream (subjects, streams)
- Basic concepts of Redis Streams (consumer groups)
- SSE for streaming AI responses

**Out of Scope (Later Phases)**:

- Advanced NATS patterns (durable subscriptions, replay) - Phase 2
- Dead letter queues and advanced error handling - Phase 2
- Event sourcing patterns - Phase 3

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 45 minutes for this concept.

**Current Concept:** Event-Driven Architecture
**Phase:** Phase 1
**Track:** Common (All Tracks)

**What I Need to Learn (In Scope):**
1. **Communication Models**
   - Request–response (synchronous)
   - Event-driven (asynchronous)
   - Streaming (incremental responses)

   Understand:
   - When each model is appropriate
   - Trade-offs in latency, reliability, and coupling
   - Why AI workloads often require more than one model

2. **Event-Driven Messaging with NATS JetStream**
   - Core concepts: subjects, streams, consumers
   - Publishing vs subscribing
   - At-least-once delivery (high level)
   - Why we use NATS for cross-service events (e.g., Audit Trail)

3. **Background Job Processing with Redis Streams**
   - Streams vs traditional queues
   - Consumer groups and message acknowledgment
   - How Redis Streams support retries and backpressure
   - Why Redis Streams are used for job orchestration

4. **Streaming to the Frontend with SSE**
   - What Server-Sent Events (SSE) are
   - Why SSE is a good fit for streaming AI responses
   - How SSE differs from WebSockets (high level)
   - How streaming improves perceived latency for users

5. **Common Pitfalls**
   - Using request–response for long-running AI tasks
   - Losing context in async handlers
   - Mixing messaging systems without clear responsibility
   - Blocking the event loop during streaming

**What I Should NOT Learn Right Now (Out of Scope):**
- Advanced NATS patterns (durable subscriptions, replay) - Phase 2
- Dead letter queues and advanced error handling - Phase 2
- Event sourcing patterns - Phase 3
- Exactly-once delivery semantics - Phase 3

**Our Platform Context:**
- NATS JetStream for audit events (immutable logging)
- Redis Streams for job queue (agent tasks)
- SSE for streaming AI responses to frontend

Teach me event-driven architecture with examples relevant to our AI platform.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

## 4. API Design (RESTful)

| Attribute         | Value                                                                                        |
| ----------------- | -------------------------------------------------------------------------------------------- |
| **Phase**         | Phase 1                                                                                      |
| **Track**         | Common (All Tracks)                                                                          |
| **Time Estimate** | 30 minutes                                                                                   |
| **Description**   | Design principles for creating consistent, predictable HTTP APIs following REST conventions. |

**Our Implementation**:

- RESTful endpoints with proper HTTP methods and status codes
- Zod schema validation at API boundaries
- Snake_case response transformation
- Rate limiting (100 requests/minute default)

**In Scope (Learn Now)**:

- HTTP methods: GET, POST, PUT, DELETE
- Status codes: 200, 201, 400, 401, 403, 404, 500
- RESTful resource naming conventions
- Request/response validation with Zod

**Out of Scope (Later Phases)**:

- API versioning strategies - Phase 2
- GraphQL - Not used in our platform
- Advanced pagination (cursor-based) - Phase 2

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 30 minutes for this concept.

**Current Concept:** API Design (RESTful)
**Phase:** Phase 1
**Track:** Common (All Tracks)

**What I Need to Learn (In Scope):**
- HTTP methods: GET (read), POST (create), PUT (update), DELETE (remove)
- Status codes: 200, 201, 400, 401, 403, 404, 500
- RESTful resource naming conventions
- Request/response validation with Zod schemas
- Our snake_case response format convention

**What I Should NOT Learn Right Now (Out of Scope):**
- API versioning strategies - Phase 2
- GraphQL - Not used in our platform
- Advanced pagination (cursor-based) - Phase 2
- HATEOAS - Not used

**Our Platform Context:**
- Response format: snake_case JSON
- Validation: Zod schemas for request/response
- Documentation: OpenAPI/Swagger auto-generated via Elysia

Teach me RESTful API design with examples of good vs bad patterns.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

## 5. Authentication & Authorization (RBAC)

| Attribute         | Value                                                                                              |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| **Phase**         | Phase 1                                                                                            |
| **Track**         | Common (All Tracks)                                                                                |
| **Time Estimate** | 45 minutes                                                                                         |
| **Description**   | Authentication verifies identity; Authorization determines what actions that identity can perform. |

**Our Implementation**:

- BetterAuth for session-based authentication
- Roles: Admin, User
- Team-based resource scoping
- API key authentication for external integrations

**In Scope (Learn Now)**:

- Session-based authentication basics
- Our role model: Admin vs User
- Team-based permission scoping
- How to check permissions in route handlers

**Out of Scope (Later Phases)**:

- OAuth2 / OIDC integration - Phase 2
- Fine-grained ABAC policies - Phase 3
- Custom permission policies - Phase 2

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 45 minutes for this concept.

**Current Concept:** Authentication & Authorization (RBAC)
**Phase:** Phase 1
**Track:** Common (All Tracks)

**What I Need to Learn (In Scope):**
- Session-based authentication (HTTP-only cookies)
- Our roles: Admin (full access), User (team-scoped access)
- Team-based permission scoping
- How to implement role checks in route handlers

**What I Should NOT Learn Right Now (Out of Scope):**
- OAuth2 / OIDC integration - Phase 2
- Fine-grained ABAC policies - Phase 3
- API key management details - Phase 2
- JWT tokens - We use sessions, not JWT

**Our Platform Context:**
- BetterAuth for session-based auth
- Teams: Users belong to teams, teams have access to specific agents/tools
- API Keys: For programmatic access

Teach me authentication and RBAC with code examples for checking permissions.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

## 6. Database Design & ORM

| Attribute         | Value                                                                              |
| ----------------- | ---------------------------------------------------------------------------------- |
| **Phase**         | Phase 1                                                                            |
| **Track**         | Common (All Tracks)                                                                |
| **Time Estimate** | 45 minutes                                                                         |
| **Description**   | Designing relational database schemas and using ORM for type-safe database access. |

**Our Implementation**:

- PostgreSQL as primary database
- Drizzle ORM for TypeScript (Main Service)
- Migrations managed via drizzle-kit

**In Scope (Learn Now)**:

- Basic schema design principles
- Drizzle query patterns: findMany, findFirst, insert, update
- Migration basics (generate, migrate)
- Always filter by organizationId

**Out of Scope (Later Phases)**:

- Advanced normalization (3NF+) - Phase 2
- Database indexing strategies - Phase 2
- Query optimization with EXPLAIN - Phase 3

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 45 minutes for this concept.

**Current Concept:** Database Design & ORM
**Phase:** Phase 1
**Track:** Common (All Tracks)

**What I Need to Learn (In Scope):**
- Basic schema design principles
- Drizzle query patterns: findMany, findFirst, insert, update
- Migration basics (generate with bun db:generate, migrate with bun db:migrate)
- Always filter by organizationId for multi-tenancy
- Never modify schema.ts directly - use migrations

**What I Should NOT Learn Right Now (Out of Scope):**
- Advanced normalization (3NF+) - Phase 2
- Database indexing strategies - Phase 2
- Query optimization with EXPLAIN - Phase 3
- Partitioning strategies - Phase 3

**Our Platform Context:**
- PostgreSQL database
- Drizzle ORM for type-safe queries in TypeScript
- Key tables: bot, chat, message, team, user, organization, tier, document

Teach me database design with Drizzle ORM examples.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

## 7. Async Programming & Concurrency

| Attribute         | Value                                                                       |
| ----------------- | --------------------------------------------------------------------------- |
| **Phase**         | Phase 1                                                                     |
| **Track**         | Common (All Tracks)                                                         |
| **Time Estimate** | 45 minutes                                                                  |
| **Description**   | Writing non-blocking code that can handle multiple operations concurrently. |

**Our Implementation**:

- All services use async patterns
- Python: `async/await` with FastAPI
- TypeScript: Promises, `async/await`

**In Scope (Learn Now)**:

- async/await syntax in both Python and TypeScript
- Promise.all() / asyncio.gather() for parallel operations
- Error handling in async code
- When to use async vs sync

**Out of Scope (Later Phases)**:

- Event loop internals - Phase 2
- Thread pools and process pools - Phase 3
- Asyncio low-level APIs - Phase 3

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 45 minutes for this concept.

**Current Concept:** Async Programming & Concurrency
**Phase:** Phase 1
**Track:** Common (All Tracks)

**What I Need to Learn (In Scope):**
- async/await syntax in both Python and TypeScript
- Promise.all() (TypeScript) and asyncio.gather() (Python) for parallel operations
- Error handling in async code
- When to use async vs sync
- Common pitfalls: blocking the event loop

**What I Should NOT Learn Right Now (Out of Scope):**
- Event loop internals - Phase 2
- Thread pools and process pools - Phase 3
- Asyncio low-level APIs (loop.run_until_complete, etc.) - Phase 3
- Web workers / worker threads - Phase 3

**Our Platform Context:**
- Python: async/await with FastAPI (ASGI server)
- TypeScript: Promises and async/await with Bun runtime

Provide side-by-side examples in Python and TypeScript.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

## 8. Streaming (SSE)

| Attribute         | Value                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------ |
| **Phase**         | Phase 1                                                                                    |
| **Track**         | Common (All Tracks)                                                                        |
| **Time Estimate** | 30 minutes                                                                                 |
| **Description**   | Server-Sent Events enable servers to push data to clients over HTTP for real-time updates. |

**Our Implementation**:

- AI responses streamed via SSE
- Frontend uses custom stream handlers
- Long-running tasks report progress via SSE

**In Scope (Learn Now)**:

- SSE vs WebSockets: when to use each
- SSE event format and protocol
- Basic implementation in FastAPI (Python)
- Consuming SSE in React/Next.js

**Out of Scope (Later Phases)**:

- WebSocket implementation - Phase 2 (we use SSE)
- Advanced buffering and backpressure - Phase 2
- Custom reconnection strategies - Phase 2

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 30 minutes for this concept.

**Current Concept:** Streaming (SSE)
**Phase:** Phase 1
**Track:** Common (All Tracks)

**What I Need to Learn (In Scope):**
- SSE vs WebSockets: when to use each
- SSE event format and protocol
- Basic SSE implementation in FastAPI (Python)
- Consuming SSE in React/Next.js frontend

**What I Should NOT Learn Right Now (Out of Scope):**
- WebSocket implementation - Phase 2 (we use SSE)
- Advanced buffering and backpressure - Phase 2
- Custom reconnection strategies - Phase 2
- HTTP/2 server push - Not used

**Our Platform Context:**
- Streams LLM responses in real-time to the frontend
- Uses SSE instead of WebSockets for simplicity
- Frontend accumulates chunks and updates UI progressively

Show code for both server-side streaming and client-side consumption.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

# Phase 1: Backend Track (TypeScript)

## 16. TypeScript Type System

| Attribute         | Value                                                                       |
| ----------------- | --------------------------------------------------------------------------- |
| **Phase**         | Phase 1                                                                     |
| **Track**         | Backend, Frontend                                                           |
| **Time Estimate** | 45 minutes                                                                  |
| **Description**   | Static type checking for JavaScript, enabling compile-time error detection. |

**Our Implementation**:

- Strict mode enabled
- Zod for runtime validation with type inference
- No classes - functional programming style

**In Scope (Learn Now)**:

- Basic TypeScript types (string, number, boolean, array, object)
- Zod schema definition and inference with `z.infer<typeof schema>`
- Generics basics
- Type vs interface (we prefer types)

**Out of Scope (Later Phases)**:

- Advanced utility types (Pick, Omit, Partial) - Phase 2
- Conditional types - Phase 3
- Template literal types - Phase 3

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 45 minutes for this concept.

**Current Concept:** TypeScript Type System
**Phase:** Phase 1
**Track:** Backend, Frontend

**What I Need to Learn (In Scope):**
- Basic TypeScript types (string, number, boolean, array, object)
- Zod schema definition and type inference with z.infer<typeof schema>
- Generics basics
- Type vs interface (we prefer types)
- Strict mode and what it enforces

**What I Should NOT Learn Right Now (Out of Scope):**
- Advanced utility types (Pick, Omit, Partial) - Phase 2
- Conditional types - Phase 3
- Template literal types - Phase 3
- Decorators - Not used (no classes)

**Our Platform Context:**
- Strict mode: all strict checks enabled
- Zod: runtime validation + type inference
- No classes: functional programming style
- Interfaces: only for external API contracts

Show examples aligned with our Elysia route patterns.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

## 17. Elysia Framework

| Attribute         | Value                                                                                  |
| ----------------- | -------------------------------------------------------------------------------------- |
| **Phase**         | Phase 1                                                                                |
| **Track**         | Backend                                                                                |
| **Time Estimate** | 45 minutes                                                                             |
| **Description**   | High-performance TypeScript web framework for Bun runtime with end-to-end type safety. |

**Our Implementation**:

- Elysia for all Main Service routes
- Plugin architecture (betterAuth, cors)
- Guard middleware for authentication

**In Scope (Learn Now)**:

- Elysia routing and prefix groups
- Middleware and plugin system
- Request validation with Zod
- Error handling and status codes

**Out of Scope (Later Phases)**:

- Custom plugin development - Phase 2
- WebSocket handlers - Phase 2
- OpenAPI customization - Phase 2

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 45 minutes for this concept.

**Current Concept:** Elysia Framework
**Phase:** Phase 1
**Track:** Backend

**What I Need to Learn (In Scope):**
- Elysia routing and prefix groups
- Middleware and plugin system (betterAuth, cors)
- Request validation with Zod schemas
- Error handling with status() function
- Guard for authentication

**What I Should NOT Learn Right Now (Out of Scope):**
- Custom plugin development - Phase 2
- WebSocket handlers - Phase 2
- OpenAPI customization - Phase 2
- Elysia Eden (type-safe client) - Phase 2

**Our Platform Context:**
- Routes: new Elysia({ prefix: "/module", tags: ["Module"] })
- Auth: .use(betterAuth).guard({ auth: true })
- Validation: body/params/query with Zod schemas
- Response: return data or status(code, { detail: "..." })

Use our bot.route.ts pattern as reference.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

## 18. Drizzle ORM

| Attribute         | Value                                                                               |
| ----------------- | ----------------------------------------------------------------------------------- |
| **Phase**         | Phase 1                                                                             |
| **Track**         | Backend                                                                             |
| **Time Estimate** | 45 minutes                                                                          |
| **Description**   | TypeScript ORM that provides type-safe database access with SQL-like query builder. |

**Our Implementation**:

- Drizzle for all database operations
- Schema defined in `src/db/schema.ts`
- Migrations via drizzle-kit

**In Scope (Learn Now)**:

- Basic query patterns: findMany, findFirst, insert, update
- Always filter by organizationId
- Migration workflow (generate, migrate)
- Select specific columns for performance

**Out of Scope (Later Phases)**:

- Complex joins and relations - Phase 2
- Transactions - Phase 2
- Raw SQL queries - Phase 3

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 45 minutes for this concept.

**Current Concept:** Drizzle ORM
**Phase:** Phase 1
**Track:** Backend

**What I Need to Learn (In Scope):**
- Basic query patterns: db.query.table.findMany(), findFirst()
- Insert/update: db.insert(table).values({...}), db.update(table).set({...})
- Always filter by organizationId for multi-tenancy
- Migration workflow: bun db:generate -- name, bun db:migrate
- Select specific columns for performance

**What I Should NOT Learn Right Now (Out of Scope):**
- Complex joins and relations - Phase 2
- Transactions - Phase 2
- Raw SQL queries - Phase 3
- Query builder vs query API differences - Phase 2

**Our Platform Context:**
- Schema: defined in src/db/schema.ts (NEVER modify directly, use migrations)
- Key tables: bot, chat, message, team, user, organization, tier, document

Show examples of common query patterns.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

## 19. Zod Validation

| Attribute         | Value                                                          |
| ----------------- | -------------------------------------------------------------- |
| **Phase**         | Phase 1                                                        |
| **Track**         | Backend, Frontend                                              |
| **Time Estimate** | 30 minutes                                                     |
| **Description**   | TypeScript-first schema validation with static type inference. |

**Our Implementation**:

- All API request/response validation
- Type inference for compile-time safety
- Coercion for query parameters

**In Scope (Learn Now)**:

- Basic Zod types (string, number, boolean, object, array)
- Type inference with z.infer<typeof schema>
- Coercion for type conversion
- Optional, nullable, and default values

**Out of Scope (Later Phases)**:

- Refinements and transforms - Phase 2
- Discriminated unions - Phase 2
- Custom error messages - Phase 2

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 30 minutes for this concept.

**Current Concept:** Zod Validation
**Phase:** Phase 1
**Track:** Backend, Frontend

**What I Need to Learn (In Scope):**
- Basic Zod types (string, number, boolean, object, array)
- Type inference: type CreateBot = z.infer<typeof createBotSchema>
- Coercion: z.coerce.string() for query params
- Optional with defaults: z.string().optional().default("value")

**What I Should NOT Learn Right Now (Out of Scope):**
- Refinements and transforms - Phase 2
- Discriminated unions - Phase 2
- Custom error messages - Phase 2
- Recursive schemas - Phase 3

**Our Platform Context:**
- Request schemas: createBotSchema, updateBotSchema
- Coercion for query parameters from strings to other types
- Used in both Elysia routes and form validation

Show schema examples for API validation.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

# Phase 1: Python Track

## 21. FastAPI Framework

| Attribute         | Value                                                     |
| ----------------- | --------------------------------------------------------- |
| **Phase**         | Phase 1                                                   |
| **Track**         | Python                                                    |
| **Time Estimate** | 45 minutes                                                |
| **Description**   | Modern, fast web framework for building APIs with Python. |

**Our Implementation**:

- All Python services use FastAPI
- Pydantic for request/response validation
- Async endpoints for I/O operations

**In Scope (Learn Now)**:

- FastAPI routing and path parameters
- Pydantic model validation
- Async/await patterns
- HTTPException for error responses

**Out of Scope (Later Phases)**:

- Dependency injection system - Phase 2
- Background tasks - Phase 2
- Custom middleware - Phase 2

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 45 minutes for this concept.

**Current Concept:** FastAPI Framework
**Phase:** Phase 1
**Track:** Python

**What I Need to Learn (In Scope):**
- FastAPI routing and path parameters
- Pydantic model validation for request/response
- Async/await patterns for endpoints
- HTTPException for error responses
- SSE streaming with StreamingResponse

**What I Should NOT Learn Right Now (Out of Scope):**
- Dependency injection system - Phase 2
- Background tasks - Phase 2
- Custom middleware - Phase 2
- Testing with TestClient - Phase 2

**Our Platform Context:**
- Async endpoints: async def process_message(...)
- Pydantic models for all request/response validation
- SSE streaming for AI responses

Show examples relevant to AI chat services.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

## 22. Pydantic

| Attribute         | Value                                                  |
| ----------------- | ------------------------------------------------------ |
| **Phase**         | Phase 1                                                |
| **Track**         | Python                                                 |
| **Time Estimate** | 30 minutes                                             |
| **Description**   | Data validation library using Python type annotations. |

**Our Implementation**:

- All request/response models
- Settings management (pydantic-settings)
- Serialization to/from JSON

**In Scope (Learn Now)**:

- BaseModel and field definitions
- Basic validation with Field()
- Serialization: model_dump, model_dump_json
- Optional fields and defaults

**Out of Scope (Later Phases)**:

- Custom validators (field_validator, model_validator) - Phase 2
- Settings management from environment - Phase 2
- Custom types - Phase 3

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 30 minutes for this concept.

**Current Concept:** Pydantic
**Phase:** Phase 1
**Track:** Python

**What I Need to Learn (In Scope):**
- BaseModel and field definitions
- Basic validation: Field(min_length=1, max_length=100)
- Serialization: model_dump(), model_dump_json()
- Optional fields and defaults

**What I Should NOT Learn Right Now (Out of Scope):**
- Custom validators (field_validator, model_validator) - Phase 2
- Settings management from environment - Phase 2
- Custom types and complex validators - Phase 3

**Our Platform Context:**
- Request models: class ChatRequest(BaseModel): ...
- Response models: class ChatResponse(BaseModel): ...
- Used for all FastAPI request/response validation

Show examples for AI agent request/response models.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

## 23. LangChain & LangGraph

| Attribute         | Value                                                                                              |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| **Phase**         | Phase 1                                                                                            |
| **Track**         | Python                                                                                             |
| **Time Estimate** | 60 minutes                                                                                         |
| **Description**   | Framework for building applications with LLMs through composable chains and graph-based workflows. |

**Our Implementation**:

- LangChain for chat agents and RAG
- LangGraph for complex multi-step workflows
- Multiple LLM providers

**In Scope (Learn Now)**:

- LangChain basics: chains, prompts, models
- Chat models and message types
- Basic LangGraph concepts: nodes, edges, state
- Streaming responses

**Out of Scope (Later Phases)**:

- Advanced state management - Phase 2
- Tool calling and function binding - Phase 2
- Checkpointing and persistence - Phase 2

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 60 minutes for this concept.

**Current Concept:** LangChain & LangGraph
**Phase:** Phase 1
**Track:** Python

**What I Need to Learn (In Scope):**
- LangChain basics: chains, prompts, models
- Chat models and message types (HumanMessage, AIMessage)
- Basic LangGraph concepts: nodes, edges, state
- Streaming responses

**What I Should NOT Learn Right Now (Out of Scope):**
- Advanced state management in LangGraph - Phase 2
- Tool calling and function binding - Phase 2
- Checkpointing and persistence - Phase 2
- Custom callbacks - Phase 3

**Our Platform Context:**
- Conversational Service: LangChain for chat agents with RAG
- Non-Conversational Service: LangGraph for workflow agents
- Providers: langchain-openai, langchain-google-genai

Show examples of both simple chains and graph-based workflows.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

## 24. Async Python

| Attribute         | Value                                             |
| ----------------- | ------------------------------------------------- |
| **Phase**         | Phase 1                                           |
| **Track**         | Python                                            |
| **Time Estimate** | 45 minutes                                        |
| **Description**   | Asynchronous programming in Python using asyncio. |

**Our Implementation**:

- ASGI with uvicorn/gunicorn
- async/await for all I/O operations
- httpx for async HTTP requests

**In Scope (Learn Now)**:

- async/await syntax
- asyncio.gather() for parallel operations
- Async context managers
- Common pitfalls (blocking the event loop)

**Out of Scope (Later Phases)**:

- asyncio event loop internals - Phase 2
- Thread pools (run_in_executor) - Phase 3
- Low-level asyncio APIs - Phase 3

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 45 minutes for this concept.

**Current Concept:** Async Python
**Phase:** Phase 1
**Track:** Python

**What I Need to Learn (In Scope):**
- async/await syntax
- asyncio.gather() for parallel operations
- Async context managers (async with)
- Common pitfalls: blocking the event loop with sync code
- Testing async code with pytest-asyncio

**What I Should NOT Learn Right Now (Out of Scope):**
- asyncio event loop internals - Phase 2
- Thread pools (run_in_executor) - Phase 3
- Low-level asyncio APIs - Phase 3
- Custom event loop policies - Phase 3

**Our Platform Context:**
- ASGI server: uvicorn with FastAPI
- Async HTTP: httpx for external API calls
- Parallel execution: asyncio.gather() for multiple LLM calls

Show examples of async patterns in FastAPI services.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

# Phase 1: Frontend Track

## 25. React Fundamentals

| Attribute         | Value                                                                |
| ----------------- | -------------------------------------------------------------------- |
| **Phase**         | Phase 1                                                              |
| **Track**         | Frontend                                                             |
| **Time Estimate** | 60 minutes                                                           |
| **Description**   | Component-based UI library for building interactive user interfaces. |

**Our Implementation**:

- React 19 with Server Components
- Functional components only (no classes)
- Hooks for state and side effects

**In Scope (Learn Now)**:

- Functional components and JSX
- useState and useEffect patterns
- Props and children patterns
- Conditional rendering

**Out of Scope (Later Phases)**:

- useReducer, useContext - Phase 2
- Performance optimization (useMemo, useCallback) - Phase 2
- Suspense and concurrent features - Phase 3

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 60 minutes for this concept.

**Current Concept:** React Fundamentals
**Phase:** Phase 1
**Track:** Frontend

**What I Need to Learn (In Scope):**
- Functional components and JSX syntax
- useState for local state
- useEffect for side effects
- Props and children patterns
- Conditional rendering

**What I Should NOT Learn Right Now (Out of Scope):**
- useReducer, useContext - Phase 2
- Performance optimization (useMemo, useCallback) - Phase 2
- Suspense and concurrent features - Phase 3
- Class components - Not used

**Our Platform Context:**
- React 19 with Next.js 15
- Functional components only
- Custom hooks in /hooks directory
- shadcn/ui for UI components

Show examples aligned with our chat interface patterns.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

## 26. Next.js App Router

| Attribute         | Value                                                          |
| ----------------- | -------------------------------------------------------------- |
| **Phase**         | Phase 1                                                        |
| **Track**         | Frontend                                                       |
| **Time Estimate** | 45 minutes                                                     |
| **Description**   | React framework with file-based routing and server components. |

**Our Implementation**:

- Next.js 15 with App Router
- Server Components by default
- "use client" for interactive components

**In Scope (Learn Now)**:

- Server vs Client Components
- File-based routing (page.tsx, layout.tsx)
- "use client" directive
- Basic data fetching

**Out of Scope (Later Phases)**:

- Middleware for auth - Phase 2
- Route handlers (API routes) - Phase 2
- Dynamic routes and params - Phase 2

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 45 minutes for this concept.

**Current Concept:** Next.js App Router
**Phase:** Phase 1
**Track:** Frontend

**What I Need to Learn (In Scope):**
- Server vs Client Components
- File-based routing (page.tsx, layout.tsx)
- "use client" directive for client components
- Basic data fetching patterns

**What I Should NOT Learn Right Now (Out of Scope):**
- Middleware for auth - Phase 2
- Route handlers (API routes) - Phase 2
- Dynamic routes and params - Phase 2
- Streaming and Suspense - Phase 3

**Our Platform Context:**
- Next.js 15 with Turbopack
- App Router (not Pages Router)
- Server Components by default
- Route structure in /app directory

Show examples matching our app structure.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

## 27. State Management (Zustand)

| Attribute         | Value                                           |
| ----------------- | ----------------------------------------------- |
| **Phase**         | Phase 1                                         |
| **Track**         | Frontend                                        |
| **Time Estimate** | 30 minutes                                      |
| **Description**   | Lightweight state management library for React. |

**Our Implementation**:

- Zustand for global state
- Stores in `/store` directory
- SWR for server state

**In Scope (Learn Now)**:

- Creating Zustand stores
- Using stores in components
- Async actions for API calls
- Zustand vs SWR: when to use each

**Out of Scope (Later Phases)**:

- Persisting state to localStorage - Phase 2
- DevTools integration - Phase 2
- Middleware (immer, persist) - Phase 2

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 30 minutes for this concept.

**Current Concept:** State Management (Zustand)
**Phase:** Phase 1
**Track:** Frontend

**What I Need to Learn (In Scope):**
- Creating Zustand stores: create((set) => ({...}))
- Using stores in components with hooks
- Async actions for API calls
- Zustand vs SWR: when to use each

**What I Should NOT Learn Right Now (Out of Scope):**
- Persisting state to localStorage - Phase 2
- DevTools integration - Phase 2
- Middleware (immer, persist) - Phase 2
- Slices pattern for large stores - Phase 3

**Our Platform Context:**
- Global stores in /store directory
- useTierStore, useChatStore, etc.
- SWR for server state (data fetching)

Show examples of our tier store pattern.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

## 30. Custom Hooks

| Attribute         | Value                                               |
| ----------------- | --------------------------------------------------- |
| **Phase**         | Phase 1                                             |
| **Track**         | Frontend                                            |
| **Time Estimate** | 45 minutes                                          |
| **Description**   | Extracting component logic into reusable functions. |

**Our Implementation**:

- `/hooks` directory for custom hooks
- `use-chat.ts` for chat functionality
- Naming convention: `use-*.ts`

**In Scope (Learn Now)**:

- When to extract a custom hook
- Hook rules and constraints
- Sharing state between components
- Handling loading and error states

**Out of Scope (Later Phases)**:

- Testing custom hooks - Phase 2
- Cleanup and abort controllers - Phase 2
- Complex composition patterns - Phase 3

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 45 minutes for this concept.

**Current Concept:** Custom Hooks
**Phase:** Phase 1
**Track:** Frontend

**What I Need to Learn (In Scope):**
- When to extract a custom hook
- Hook rules: only call at top level, only call in React functions
- Sharing state between components
- Handling loading and error states
- Return objects with state and handlers

**What I Should NOT Learn Right Now (Out of Scope):**
- Testing custom hooks - Phase 2
- Cleanup and abort controllers - Phase 2
- Complex composition patterns - Phase 3

**Our Platform Context:**
- Hooks in /hooks directory
- Naming: use-chat.ts, use-agent.ts
- Composition of React hooks

Use our use-chat.ts as a reference example.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

---

# Phase 2: Deeper Knowledge

_Phase 2 concepts build on Phase 1 and are learned as you start working on features independently._

## 9. Caching Strategies

| Attribute         | Value      |
| ----------------- | ---------- |
| **Phase**         | Phase 2    |
| **Track**         | Common     |
| **Time Estimate** | 45 minutes |

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 45 minutes for this concept.

**Current Concept:** Caching Strategies
**Phase:** Phase 2
**Track:** Common

**What I Need to Learn (In Scope):**
- Cache invalidation strategies (TTL, event-based, manual)
- Redis data structures for caching
- SWR pattern: stale-while-revalidate
- When to cache vs when to always fetch fresh

**What I Should NOT Learn Right Now (Out of Scope):**
- Distributed caching across regions - Phase 3
- Cache stampede prevention - Phase 3
- Custom cache backends - Not needed

**Our Platform Context:**
- Redis for server-side caching and sessions
- SWR library for client-side caching
- Singleton pattern for LLM clients

Include examples of caching patterns for API responses.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them.
```

---

## 10. Error Handling & Logging

| Attribute         | Value      |
| ----------------- | ---------- |
| **Phase**         | Phase 2    |
| **Track**         | Common     |
| **Time Estimate** | 30 minutes |

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 30 minutes for this concept.

**Current Concept:** Error Handling & Logging
**Phase:** Phase 2
**Track:** Common

**What I Need to Learn (In Scope):**
- Error handling in Elysia routes: status(403), status(404, { detail: "..." })
- FastAPI HTTPException patterns
- Structured logging format with pino
- Log levels: debug, info, warn, error
- What to log vs what not to log (PII, secrets)

**What I Should NOT Learn Right Now (Out of Scope):**
- Trace ID propagation across services - Phase 3
- Custom log aggregation - Phase 3
- Error tracking services (Sentry) - Not currently used

**Our Platform Context:**
- TypeScript: return status(code, { detail: "..." })
- Python: raise HTTPException with appropriate status codes
- Logging: Use pino logger, never console.log

Show examples of proper error handling and logging.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them.
```

---

## 11. Testing Strategies

| Attribute         | Value      |
| ----------------- | ---------- |
| **Phase**         | Phase 2    |
| **Track**         | Common     |
| **Time Estimate** | 60 minutes |

**Learning Prompt**:

```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 60 minutes for this concept.

**Current Concept:** Testing Strategies
**Phase:** Phase 2
**Track:** Common

**What I Need to Learn (In Scope):**
- Unit vs integration vs e2e tests
- What to mock and what not to mock
- Testing async code
- Testing API endpoints
- Test fixtures and factories

**What I Should NOT Learn Right Now (Out of Scope):**
- Visual regression testing - Not used
- Performance testing - Phase 3
- Contract testing - Phase 3

**Our Platform Context:**
- Unit tests: Model/schema validation
- Integration tests: Production code imports with mocked externals
- Coverage target: 100% on schema/validation logic
- Test frameworks: Vitest (TypeScript), pytest (Python)

Include examples of well-structured tests.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them.
```

---

_Continue with remaining Phase 2 and Phase 3 concepts following the same pattern..._

---

# Summary

**Total Concepts: 35**

| Phase   | Count | Estimated Time |
| ------- | ----- | -------------- |
| Phase 1 | 20    | 15-20 hours    |
| Phase 2 | 10    | 10-15 hours    |
| Phase 3 | 5     | 5-10 hours     |

**Next Steps:**

1. Complete all Phase 1 (Common) concepts first
2. Choose your Component Track (Frontend, Backend, or Python)
3. Complete Phase 1 concepts for your track
4. Start contributing! Learn Phase 2 as you work on features
5. Phase 3 is for when you're ready to lead features or understand infrastructure deeply

---

_Use the [Generic Learning Prompt Template](../LEARNING_PROMPT_TEMPLATE.md) for any concept not fully detailed here._
