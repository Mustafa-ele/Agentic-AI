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

| Phase | Description | Goal | Estimated Duration |
|-------|-------------|------|-------------------|
| **Phase 1** | Core concepts required to start contributing | Can make small contributions, understand basic code reviews | ~15-20 hours |
| **Phase 2** | Deeper concepts for more complex contributions | Can work on features independently, understand architectural decisions | ~10-15 hours |
| **Phase 3** | Advanced/specialized topics | Can lead features, make architectural decisions, mentor others | ~5-10 hours |

---

## Component Tracks

After completing **Phase 1 (Common)**, choose your primary track:

| Track | Services | Primary Language | Phase 1 Additions |
|-------|----------|------------------|-------------------|
| **Frontend** | Frontend service | TypeScript, React, Next.js | React, Next.js, Zustand, Custom Hooks |
| **Backend** | Main service | TypeScript, Elysia, Drizzle | TypeScript, Elysia, Drizzle, Zod |
| **Python** | Conversational, Non-Conv, Vectorization, Redis Queuing | Python, FastAPI, LangChain | FastAPI, Pydantic, LangChain, Async Python |
| **Infrastructure** | Redis, PostgreSQL, NATS, Weaviate, MinIO | Various | Phase 3 topics, learn as needed |

---

## Quick Reference: All Concepts by Phase

### Phase 1 (Core - Required for All) - ~15-20 hours
| # | Concept | Track | Time |
|---|---------|-------|------|
| 1 | Microservices Architecture | Common | 45 min |
| 2 | Multi-Tenancy | Common | 45 min |
| 3 | Event-Driven Architecture | Common | 45 min |
| 4 | API Design (RESTful) | Common | 30 min |
| 5 | Authentication & RBAC | Common | 45 min |
| 6 | Database Design & ORM | Common | 45 min |
| 7 | Async Programming | Common | 45 min |
| 8 | Streaming (SSE) | Common | 30 min |
| 16 | TypeScript Type System | Backend/Frontend | 45 min |
| 17 | Elysia Framework | Backend | 45 min |
| 18 | Drizzle ORM | Backend | 45 min |
| 19 | Zod Validation | Backend | 30 min |
| 21 | FastAPI Framework | Python | 45 min |
| 22 | Pydantic | Python | 30 min |
| 23 | LangChain & LangGraph | Python | 60 min |
| 24 | Async Python | Python | 45 min |
| 25 | React Fundamentals | Frontend | 60 min |
| 26 | Next.js App Router | Frontend | 45 min |
| 27 | State Management (Zustand) | Frontend | 30 min |
| 30 | Custom Hooks | Frontend | 45 min |

### Phase 2 (Deeper Knowledge) - ~10-15 hours
| # | Concept | Track | Time |
|---|---------|-------|------|
| 9 | Caching Strategies | Common | 45 min |
| 10 | Error Handling & Logging | Common | 30 min |
| 11 | Testing Strategies | Common | 60 min |
| 12 | Docker & Containerization | Common | 45 min |
| 13 | Vector Databases & RAG | Python | 60 min |
| 14 | LLM Integration | Python | 60 min |
| 15 | Queue-Based Job Processing | Common | 45 min |
| 20 | Bun Runtime | Backend | 30 min |
| 28 | TailwindCSS | Frontend | 45 min |
| 29 | shadcn/ui Components | Frontend | 30 min |

### Phase 3 (Advanced/Infrastructure) - ~5-10 hours
| # | Concept | Track | Time |
|---|---------|-------|------|
| 31 | Redis | Infrastructure | 45 min |
| 32 | PostgreSQL | Infrastructure | 45 min |
| 33 | NATS JetStream | Infrastructure | 45 min |
| 34 | Weaviate | Infrastructure | 45 min |
| 35 | MinIO (S3) | Infrastructure | 30 min |

---

# Phase 1: Core Concepts (Required for All)

## 1. Microservices Architecture

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Common (All Tracks) |
| **Time Estimate** | 45 minutes |
| **Description** | Architectural pattern where an application is composed of loosely coupled, independently deployable services. |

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
   - What microservices are (in practice and theory)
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

**Practice Scenarios:**
After teaching me the concept, present these scenarios one at a time and ask how I would handle them:

1. **Decision Scenario:** "A new feature requires storing user preferences and sending email notifications. Should this be part of Main Service, a new service, or split across services? Walk me through your reasoning."

2. **Debugging Scenario:** "Service A makes a REST call to Service B, but during high load, requests timeout and the feature breaks. What's likely happening and how would you investigate?"

3. **Design Scenario:** "We need to add a reporting dashboard that aggregates data from 5 different services. How would you design the data flow without creating tight coupling?"

Wait for my answer to each scenario before moving to the next. Evaluate my reasoning and correct any misconceptions.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

**Success Criteria**:
- [ ] Can explain the purpose of each of the 8 services in our platform
- [ ] Can identify when to use REST vs NATS for service communication
- [ ] Can describe data isolation principles and why shared databases are avoided
- [ ] Can recognize a "distributed monolith" anti-pattern in code reviews

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** Microservices Architecture

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to explain when to split functionality into separate services
2. My understanding of our 8 services and their responsibilities
3. My ability to choose between REST and NATS for a given scenario
4. My understanding of data isolation and why services shouldn't share databases

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.

---

**Part B: Real-World Scenarios**
After completing the conceptual questions above, also evaluate me with these practical scenarios:

1. **Service Boundary Decision:** "We're adding a feature for users to schedule automated reports. The feature needs: scheduling logic, report generation, and email delivery. Currently, Main Service handles API endpoints and Conversational Service handles AI tasks. Where would you put each part of this feature and why?"

2. **Communication Pattern Choice:** "A user uploads a document that needs to be: (a) stored in MinIO, (b) vectorized for search, (c) logged for audit. Which of these should use REST calls vs NATS events? Explain your reasoning."

3. **Troubleshooting Scenario:** "Users report that sometimes their chat messages aren't saved to the database, but the AI still responds. Looking at the architecture, what services are involved and where would you start investigating?"
```

---

## 2. Multi-Tenancy

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Common (All Tracks) |
| **Time Estimate** | 45 minutes |
| **Description** | Software architecture where a single instance serves multiple tenants (organizations) while keeping their data isolated. |

**Our Implementation**:
- Every database query includes `organizationId` filter
- Weaviate uses tenant-specific class prefixes
- Redis keys are namespaced by tenant
- Files stored with tenant-prefixed paths

**In Scope (Learn Now)**:
- What multi-tenancy is and why it matters for SaaS
- How we isolate data using organizationId
- Security implications and preventing data leakage
- Query patterns that enforce tenant isolation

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

**Practice Scenarios:**
After teaching me the concept, present these scenarios one at a time and ask how I would handle them:

1. **Debugging Scenario:** "A customer reports they can see another organization's documents in their search results. Here's the search query code: `db.query(documents).where(eq(documents.type, 'pdf'))`. What's wrong and how do you fix it?"

2. **Design Scenario:** "We're adding a background job that sends daily summary emails to all users. How do you ensure this job respects tenant boundaries and doesn't leak data across organizations?"

3. **Decision Scenario:** "A new admin feature lets support staff view any user's data for debugging. How would you implement this without breaking tenant isolation for regular users?"

Wait for my answer to each scenario before moving to the next. Evaluate my reasoning and correct any misconceptions.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

**Success Criteria**:
- [ ] Can explain why multi-tenancy is critical for SaaS security
- [ ] Can write a database query that correctly filters by organizationId
- [ ] Can identify missing tenant filters in code reviews
- [ ] Can describe how tenant context flows from authentication to database

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** Multi-Tenancy

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My understanding of why organizationId isolation is critical
2. My ability to spot missing tenant filters in code snippets
3. My knowledge of how tenant context flows through the system
4. My ability to identify cross-tenant data leakage risks

Include 1-2 code snippets in your questions and ask me to identify if they are secure or have tenant isolation issues.

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.

---

**Part B: Real-World Scenarios**
After completing the conceptual questions above, also evaluate me with these practical scenarios:

1. **Code Review Scenario:** "Review this API endpoint code and tell me if it's secure:
   ```typescript
   app.get('/documents/:id', async ({ params, user }) => {
     const doc = await db.query.documents.findFirst({
       where: eq(documents.id, params.id)
     });
     return doc;
   });
   ```
   What's the security issue and how would you fix it?"

2. **Design Scenario:** "We're implementing a feature where users can share documents with users in OTHER organizations (cross-tenant sharing). How would you design this without breaking our tenant isolation model?"

3. **Debugging Scenario:** "A scheduled job runs every night to clean up expired sessions. After deployment, we notice it's deleting sessions from ALL organizations, not just expired ones. What likely went wrong in the implementation?"
```

---

## 3. Event-Driven Architecture

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Common (All Tracks) |
| **Time Estimate** | 45 minutes |
| **Description** | Architecture pattern where services communicate through events. Producers emit events without knowing who consumes them. |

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
1. **Request–Response vs Event-Driven**
   - What synchronous request–response means in practice
   - What event-driven architecture means in practice
   - Trade-offs: latency, coupling, reliability, scalability
   - When *not* to use request–response for AI workloads

2. **NATS JetStream Fundamentals**
   - Subjects and how they’re named
   - Streams and what they store
   - Consumers and delivery models
   - Typical use cases in our platform (audit logs, background tasks)

3. **Redis Streams Fundamentals**
   - Streams vs queues
   - Consumer groups and message claiming
   - Acknowledgment and pending messages
   - Why Redis Streams fit job processing and work distribution

4. **SSE (Server-Sent Events)**
   - What SSE is and how it differs from WebSockets
   - Why SSE is a good fit for streaming AI responses
   - How backend streaming maps to frontend UX
   - Limitations of SSE (one-way, connection lifetime)

5. **Choosing the Right Pattern**
   - REST vs NATS vs Redis Streams vs SSE
   - Common mistakes (using REST for long-running jobs)
   - How to recognize a bad communication choice in PRs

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

**Practice Scenarios:**
After teaching me the concept, present these scenarios one at a time and ask how I would handle them:

1. **Decision Scenario:** "A user creates a new bot, and we need to: (a) save it to database, (b) send welcome email, (c) log the audit event, (d) update analytics. Which of these should be synchronous vs event-driven? Why?"

2. **Debugging Scenario:** "Users report that sometimes their document uploads succeed but don't appear in search. The upload saves to database and publishes a NATS event for vectorization. What could cause this intermittent failure?"

3. **Design Scenario:** "We need to add a notification system that alerts users when their long-running AI task completes. How would you design this using our existing event infrastructure (NATS + SSE)?"

Wait for my answer to each scenario before moving to the next. Evaluate my reasoning and correct any misconceptions.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

**Success Criteria**:
- [ ] Can explain the difference between request-response and event-driven patterns
- [ ] Can describe when to use NATS vs Redis Streams vs SSE
- [ ] Can explain basic NATS JetStream concepts (subjects, streams, consumers)
- [ ] Can identify when REST is inappropriate for a given scenario

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** Event-Driven Architecture

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to choose between REST, NATS, Redis Streams, and SSE for different scenarios
2. My understanding of NATS JetStream fundamentals
3. My understanding of Redis Streams and consumer groups
4. My knowledge of SSE and when it's appropriate

In your questions, present 2-3 scenarios and ask me which communication pattern I would use and why.

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.

---

**Part B: Real-World Scenarios**
After completing the conceptual questions above, also evaluate me with these practical scenarios:

1. **Architecture Decision:** "The current chat implementation makes a REST call to the Conversational Service and waits for the full response before returning. Users want to see responses stream in real-time. What changes would you make to the architecture?"

2. **Failure Handling:** "The Audit Trail Service is down for maintenance, but NATS events are still being published. What happens to the audit events during downtime, and how does NATS JetStream help here?"

3. **Pattern Choice:** "A feature requires notifying all users in an organization when a new document is shared. Should this use: (a) REST calls to each user, (b) NATS pub/sub, or (c) Redis Streams? Explain your choice."
```

---

## 4. API Design (RESTful)

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Common (All Tracks) |
| **Time Estimate** | 30 minutes |
| **Description** | Design principles for creating consistent, predictable HTTP APIs following REST conventions. |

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
1. **HTTP Methods**
   - GET for reading resources (idempotent, cacheable)
   - POST for creating resources (returns 201 with location)
   - PUT for full updates (idempotent, replaces entire resource)
   - DELETE for removing resources (idempotent)
   - When to use PATCH vs PUT

2. **Status Codes**
   - Success: 200 (OK), 201 (Created), 204 (No Content)
   - Client errors: 400 (Bad Request), 401 (Unauthorized), 403 (Forbidden), 404 (Not Found)
   - Server errors: 500 (Internal Server Error)
   - Choosing the right code for each scenario

3. **RESTful Resource Naming**
   - Nouns, not verbs (/users, not /getUsers)
   - Plural names for collections (/bots, /chats)
   - Nested resources (/bots/{id}/conversations)
   - Query parameters for filtering and pagination

4. **Request/Response Validation**
   - Zod schemas for request body, params, and query
   - Type inference from schemas
   - Error messages for validation failures
   - Our snake_case response format convention

5. **Common Pitfalls**
   - Using POST for everything
   - Inconsistent naming conventions
   - Missing validation on inputs
   - Exposing internal IDs vs public IDs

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

**Practice Scenarios:**
After teaching me the concept, present these scenarios one at a time and ask how I would handle them:

1. **Design Scenario:** "Design the REST endpoints for a 'comments' feature on documents. Users can: create, edit, delete comments, reply to comments, and list all comments on a document. What endpoints would you create?"

2. **Code Review Scenario:** "Review this endpoint: `POST /bots/delete/:id`. What's wrong with this design and how would you fix it?"

3. **Decision Scenario:** "A feature needs to trigger a long-running AI analysis. Should this be: (a) a blocking POST that waits for completion, (b) POST that returns immediately with a job ID + polling, or (c) POST + SSE for progress updates? What factors influence your choice?"

Wait for my answer to each scenario before moving to the next. Evaluate my reasoning and correct any misconceptions.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

**Success Criteria**:
- [ ] Can choose the correct HTTP method for a given operation
- [ ] Can select the appropriate status code for different response scenarios
- [ ] Can design RESTful resource URLs following naming conventions
- [ ] Can define a Zod schema for request validation

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** API Design (RESTful)

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to choose correct HTTP methods (GET, POST, PUT, DELETE)
2. My ability to select appropriate status codes for different scenarios
3. My understanding of RESTful naming conventions
4. My ability to design request/response validation with Zod

In your questions, present 2-3 API design scenarios and ask me to design the endpoint, including method, URL, and expected status codes.

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.

---

**Part B: Real-World Scenarios**
After completing the conceptual questions above, also evaluate me with these practical scenarios:

1. **Endpoint Design:** "We're adding bulk operations. Design endpoints for: bulk-deleting documents, bulk-updating document status, and bulk-moving documents to a folder. How do you handle partial failures?"

2. **Debugging Scenario:** "An API returns `200 OK` with `{ success: false, error: 'Not found' }`. What's wrong with this pattern and why does it cause problems for API consumers?"

3. **Versioning Decision:** "We need to change the response format of `/api/bots` but existing clients depend on the old format. How would you handle this without breaking existing integrations?"
```

---

## 5. Authentication & Authorization (RBAC)

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Common (All Tracks) |
| **Time Estimate** | 45 minutes |
| **Description** | Authentication verifies identity; Authorization determines what actions that identity can perform. |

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
1. **Session-Based Authentication**
   - How HTTP-only cookies work for security
   - Session lifecycle: creation, validation, expiration
   - Why sessions over JWT for our use case
   - BetterAuth integration in Elysia

2. **Role-Based Access Control (RBAC)**
   - Admin role: full access to organization resources
   - User role: team-scoped access only
   - How roles are stored and checked
   - Role hierarchy and inheritance

3. **Team-Based Permission Scoping**
   - Teams as the permission boundary
   - Users belong to teams, teams access agents/tools
   - How team membership affects resource visibility
   - Cross-team access patterns (when allowed)

4. **Implementing Permission Checks**
   - Guard middleware for authentication
   - Role checks in route handlers
   - Checking team membership before resource access
   - Returning proper 401 vs 403 status codes

5. **Common Pitfalls**
   - Checking authentication but not authorization
   - Forgetting team-level checks after role checks
   - Exposing admin-only endpoints without guards
   - Trusting client-provided role information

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

**Success Criteria**:
- [ ] Can explain the difference between authentication and authorization
- [ ] Can describe how session-based authentication works with HTTP-only cookies
- [ ] Can implement role checks in route handlers (Admin vs User)
- [ ] Can verify team membership before granting resource access

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** Authentication & Authorization (RBAC)

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My understanding of session-based authentication
2. My ability to distinguish between Admin and User role permissions
3. My knowledge of team-based permission scoping
4. My ability to implement proper permission checks in code

In your questions, present 1-2 code snippets and ask me to identify authentication/authorization issues or implement missing checks.

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.
```

---

## 6. Database Design & ORM

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Common (All Tracks) |
| **Time Estimate** | 45 minutes |
| **Description** | Designing relational database schemas and using ORM for type-safe database access. |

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
1. **Basic Schema Design Principles**
   - Tables, columns, and data types
   - Primary keys and foreign keys
   - Relationships: one-to-many, many-to-many
   - When to normalize vs denormalize

2. **Drizzle Query Patterns**
   - Reading: db.query.table.findMany(), findFirst()
   - Creating: db.insert(table).values({...})
   - Updating: db.update(table).set({...}).where(...)
   - Deleting: db.delete(table).where(...)
   - Selecting specific columns for performance

3. **Migration Workflow**
   - Generate migrations: bun db:generate -- name
   - Apply migrations: bun db:migrate
   - Never modify schema.ts directly without migrations
   - Reviewing generated SQL before applying

4. **Multi-Tenancy in Queries**
   - Always filter by organizationId
   - Adding organizationId to new tables
   - Preventing cross-tenant data access
   - Testing tenant isolation

5. **Common Pitfalls**
   - Forgetting organizationId filter
   - N+1 query problems
   - Missing indexes on frequently queried columns
   - Modifying schema.ts without generating migrations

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

**Success Criteria**:
- [ ] Can design a basic relational schema with proper relationships
- [ ] Can write Drizzle queries for CRUD operations
- [ ] Always includes organizationId in queries without prompting
- [ ] Can execute the migration workflow (generate → migrate)

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** Database Design & ORM

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to design a basic relational schema
2. My knowledge of Drizzle query patterns (findMany, findFirst, insert, update)
3. My understanding of multi-tenancy in database queries
4. My knowledge of the migration workflow

In your questions, present a scenario requiring a new table/feature and ask me to:
- Design the schema
- Write the Drizzle queries
- Explain how I would handle migrations

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.
```

---

## 7. Async Programming & Concurrency

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Common (All Tracks) |
| **Time Estimate** | 45 minutes |
| **Description** | Writing non-blocking code that can handle multiple operations concurrently. |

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
1. **async/await Syntax**
   - Declaring async functions in Python and TypeScript
   - Using await to pause execution until promise/coroutine resolves
   - Return values from async functions
   - Async arrow functions in TypeScript

2. **Parallel Operations**
   - Promise.all() in TypeScript for concurrent execution
   - asyncio.gather() in Python for concurrent execution
   - When parallel execution improves performance
   - Handling partial failures in parallel operations

3. **Error Handling**
   - try/catch with async/await
   - Propagating errors in async chains
   - Promise.allSettled() for graceful error handling
   - Async error boundaries in Python

4. **When to Use Async vs Sync**
   - I/O-bound operations (database, HTTP, file system)
   - CPU-bound operations (should stay sync or use workers)
   - Recognizing when async provides no benefit
   - Converting sync code to async

5. **Common Pitfalls**
   - Blocking the event loop with sync operations
   - Forgetting to await async calls
   - Creating too many concurrent operations
   - Mixing sync and async incorrectly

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

**Success Criteria**:
- [ ] Can write async/await code in both Python and TypeScript
- [ ] Can use Promise.all() / asyncio.gather() for parallel operations
- [ ] Can handle errors properly in async code
- [ ] Can identify when async provides benefit vs when it doesn't

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** Async Programming & Concurrency

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to write async/await code in Python or TypeScript
2. My understanding of parallel operations with Promise.all() or asyncio.gather()
3. My ability to handle errors in async code
4. My knowledge of when async is beneficial vs unnecessary

In your questions, present 1-2 code snippets and ask me to:
- Convert sync code to async
- Identify blocking operations that should be async
- Fix error handling issues

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.
```

---

## 8. Streaming (SSE)

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Common (All Tracks) |
| **Time Estimate** | 30 minutes |
| **Description** | Server-Sent Events enable servers to push data to clients over HTTP for real-time updates. |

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
1. **SSE vs WebSockets**
   - SSE: one-way server-to-client communication
   - WebSockets: bidirectional communication
   - Why SSE is simpler for streaming AI responses
   - When WebSockets would be necessary (not our case)

2. **SSE Event Format and Protocol**
   - Event structure: data, event, id, retry fields
   - Content-Type: text/event-stream
   - Newline-delimited messages
   - Keep-alive and connection management

3. **Server-Side SSE Implementation (Python)**
   - StreamingResponse in FastAPI
   - Async generators for yielding chunks
   - Formatting events correctly
   - Handling client disconnection

4. **Client-Side SSE Consumption (React/Next.js)**
   - EventSource API basics
   - Handling incoming messages
   - Accumulating chunks and updating state
   - Error handling and reconnection

5. **Common Pitfalls**
   - Not flushing buffers causing delayed delivery
   - Forgetting to handle client disconnection
   - Blocking the event loop during streaming
   - Not closing connections properly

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

**Success Criteria**:
- [ ] Can explain the difference between SSE and WebSockets
- [ ] Can describe the SSE event format (data, event, id fields)
- [ ] Can implement a basic SSE endpoint in FastAPI
- [ ] Can consume SSE events in React/Next.js

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** Streaming (SSE)

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My understanding of SSE vs WebSockets trade-offs
2. My knowledge of the SSE event format and protocol
3. My ability to implement server-side streaming
4. My ability to consume SSE events on the client

In your questions, present a scenario (e.g., streaming AI responses) and ask me to:
- Explain how I would implement the server-side streaming
- Explain how the client would consume and display the stream

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.
```

---

# Phase 1: Backend Track (TypeScript)

## 16. TypeScript Type System

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Backend, Frontend |
| **Time Estimate** | 45 minutes |
| **Description** | Static type checking for JavaScript, enabling compile-time error detection. |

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
1. **Basic TypeScript Types**
   - Primitives: string, number, boolean, null, undefined
   - Arrays: string[], Array<string>
   - Objects: { key: type } and Record<K, V>
   - Union types: string | number
   - Literal types: "success" | "error"

2. **Zod Schema Definition and Type Inference**
   - Defining schemas: z.object(), z.string(), z.number()
   - Type inference: z.infer<typeof schema>
   - Schema composition and nesting
   - Runtime validation vs compile-time types

3. **Generics Basics**
   - Generic functions: function identity<T>(arg: T): T
   - Generic types: Array<T>, Promise<T>
   - Constraining generics: <T extends BaseType>
   - When to use generics vs union types

4. **Type vs Interface**
   - We prefer types for most definitions
   - Interfaces only for external API contracts
   - Type aliases for unions and intersections
   - When interface extension makes sense

5. **Strict Mode**
   - strictNullChecks: null/undefined handling
   - noImplicitAny: explicit type annotations
   - strictFunctionTypes: function parameter checking
   - Why strict mode catches bugs early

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

**Practice Scenarios:**
After teaching me the concept, present these scenarios one at a time and ask how I would handle them:

1. **Code Review Scenario:** "Review this type and suggest improvements:
   ```typescript
   type ApiResponse = {
     data: any;
     error: string | null;
   };
   ```
   What's wrong with using `any` here and how would you fix it?"

2. **Design Scenario:** "We need a type for API responses that can be either success with data OR error with message, never both. How would you model this with discriminated unions?"

3. **Debugging Scenario:** "TypeScript compiles fine but at runtime we get 'Cannot read property of undefined'. The type says the property exists. What likely happened?"

Wait for my answer to each scenario before moving to the next. Evaluate my reasoning and correct any misconceptions.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

**Success Criteria**:
- [ ] Can define TypeScript types for function parameters and return values
- [ ] Can create Zod schemas and infer types from them
- [ ] Can use basic generics for reusable functions
- [ ] Understands strict mode implications for null/undefined handling

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** TypeScript Type System

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to define basic types (primitives, objects, arrays, unions)
2. My understanding of Zod schema definition and type inference
3. My ability to use generics for type-safe functions
4. My knowledge of strict mode and null safety

In your questions, present 1-2 code snippets with type errors and ask me to:
- Identify the type issues
- Fix them with proper type annotations
- Explain why strict mode catches these errors

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.

---

**Part B: Real-World Scenarios**
After completing the conceptual questions above, also evaluate me with these practical scenarios:

1. **Type Design:** "Create a type for a bot configuration that has: required `name` and `description`, optional `temperature` (0-1), and a `provider` that must be 'openai' | 'anthropic' | 'azure'."

2. **Inference Problem:** "Why does this code error? `const ids = [1, 2, 3]; ids.push('four');` And why does this work? `const ids = [1, 2, 3] as const;`"

3. **Generic Usage:** "Write a generic `Result<T, E>` type that represents either success with value T or failure with error E. Show how to use it for a function that fetches a user."
```

---

## 17. Elysia Framework

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Backend |
| **Time Estimate** | 45 minutes |
| **Description** | High-performance TypeScript web framework for Bun runtime with end-to-end type safety. |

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
1. **Elysia Routing and Prefix Groups**
   - Creating route modules: new Elysia({ prefix: "/path" })
   - HTTP methods: .get(), .post(), .put(), .delete()
   - Path parameters: /bots/:id
   - Organizing routes into separate files

2. **Middleware and Plugin System**
   - Using plugins: .use(betterAuth), .use(cors())
   - Plugin ordering and chaining
   - Built-in plugins vs custom plugins
   - How plugins modify context

3. **Request Validation with Zod**
   - Body validation: { body: createBotSchema }
   - Path params validation: { params: t.Object({ id: t.String() }) }
   - Query params validation: { query: listQuerySchema }
   - Accessing validated data in handlers

4. **Error Handling**
   - Returning errors: return status(404, { detail: "Not found" })
   - Common status codes and when to use them
   - Structured error responses
   - Global error handling

5. **Guard for Authentication**
   - .guard({ auth: true }) for protected routes
   - Accessing user context from auth
   - Combining guards with other middleware
   - Public vs protected route patterns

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

**Practice Scenarios:**
After teaching me the concept, present these scenarios one at a time and ask how I would handle them:

1. **Design Scenario:** "We're adding a '/projects' resource with CRUD operations plus a special 'archive' action. Design the route structure following Elysia patterns."

2. **Debugging Scenario:** "This route returns 401 for authenticated users:
   ```typescript
   app.get('/profile', ({ user }) => ({ name: user.name }));
   ```
   The route doesn't use `.guard()`. What's likely missing?"

3. **Code Review Scenario:** "Review this validation:
   ```typescript
   app.post('/users', ({ body }) => createUser(body), {
     body: t.Object({ email: t.String() })
   });
   ```
   What validation is missing for a production user creation endpoint?"

Wait for my answer to each scenario before moving to the next. Evaluate my reasoning and correct any misconceptions.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

**Success Criteria**:
- [ ] Can create Elysia routes with proper prefix and HTTP methods
- [ ] Can use plugins and middleware (betterAuth, cors)
- [ ] Can implement request validation with Zod schemas
- [ ] Can return proper error responses with status codes

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** Elysia Framework

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to create route modules with prefixes and HTTP methods
2. My understanding of the plugin and middleware system
3. My ability to implement request/response validation
4. My knowledge of error handling and guard middleware

In your questions, present a scenario requiring a new API endpoint and ask me to:
- Structure the route module
- Implement validation
- Add authentication guards
- Handle errors properly

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.

---

**Part B: Real-World Scenarios**
After completing the conceptual questions above, also evaluate me with these practical scenarios:

1. **Route Implementation:** "Implement an Elysia route `PUT /bots/:id` that: validates the body has `name` (string) and `config` (object), checks the user is authenticated, ensures the bot belongs to user's organization, and returns 404 if not found."

2. **Error Handling:** "The frontend expects errors in format `{ error: string, code: string }`. How do you configure Elysia to return consistent error responses for validation failures, auth failures, and not-found errors?"

3. **Plugin Design:** "We use `organizationId` checks in almost every route. How would you create a reusable Elysia plugin or derive that adds organizationId to the context automatically?"
```

---

## 18. Drizzle ORM

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Backend |
| **Time Estimate** | 45 minutes |
| **Description** | TypeScript ORM that provides type-safe database access with SQL-like query builder. |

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
1. **Reading Data**
   - findMany(): db.query.bot.findMany({ where: eq(bot.organizationId, orgId) })
   - findFirst(): db.query.bot.findFirst({ where: eq(bot.id, botId) })
   - Filtering with eq, and, or operators
   - Ordering and limiting results

2. **Creating and Updating Data**
   - Insert: db.insert(bot).values({ name, organizationId, ... })
   - Update: db.update(bot).set({ name }).where(eq(bot.id, id))
   - Returning inserted/updated data
   - Handling unique constraint violations

3. **Multi-Tenancy Enforcement**
   - Always include organizationId in where clauses
   - Adding organizationId to insert values
   - Compound where conditions for tenant + other filters
   - Testing that queries are properly scoped

4. **Migration Workflow**
   - Generate: bun db:generate -- migration_name
   - Apply: bun db:migrate
   - Reviewing SQL in migrations folder before applying
   - Rollback strategies (manual)

5. **Performance Considerations**
   - Select specific columns: { columns: { id: true, name: true } }
   - Avoiding SELECT * for large tables
   - Using limit and offset for pagination
   - Recognizing N+1 query patterns

**What I Should NOT Learn Right Now (Out of Scope):**
- Complex joins and relations - Phase 2
- Transactions - Phase 2
- Raw SQL queries - Phase 3
- Query builder vs query API differences - Phase 2

**Our Platform Context:**
- Schema: defined in src/db/schema.ts (NEVER modify directly, use migrations)
- Key tables: bot, chat, message, team, user, organization, tier, document

Show examples of common query patterns.

**Practice Scenarios:**
After teaching me the concept, present these scenarios one at a time and ask how I would handle them:

1. **Query Writing:** "Write a Drizzle query to get all bots for an organization that have been updated in the last 24 hours, ordered by updateDate descending."

2. **Debugging Scenario:** "This query returns an empty array even though data exists:
   ```typescript
   db.query.bots.findMany({ where: eq(bots.organizationId, orgId), eq(bots.isActive, true) });
   ```
   What's wrong with the where clause?"

3. **Performance Scenario:** "A query fetches 100 bots, and each bot has a creator (user) and a model. The page is slow. How would you optimize this using Drizzle's `with` relations?"

Wait for my answer to each scenario before moving to the next. Evaluate my reasoning and correct any misconceptions.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

**Success Criteria**:
- [ ] Can write Drizzle queries for reading, creating, updating data
- [ ] Always includes organizationId filter in queries
- [ ] Can execute migration workflow (generate, migrate)
- [ ] Can select specific columns for performance optimization

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** Drizzle ORM

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to write findMany, findFirst, insert, and update queries
2. My understanding of multi-tenancy enforcement in queries
3. My knowledge of the migration workflow
4. My ability to optimize queries by selecting specific columns

In your questions, present a data access scenario and ask me to:
- Write the Drizzle query
- Ensure tenant isolation is correct
- Identify any N+1 query issues

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.

---

**Part B: Real-World Scenarios**
After completing the conceptual questions above, also evaluate me with these practical scenarios:

1. **Insert with Return:** "Write a Drizzle query to: insert a new document, return the inserted row, ensuring organizationId is set correctly."

2. **Transaction Scenario:** "We need to: create a bot, create its default configuration, and log an audit event. If any fails, all should rollback. Show the Drizzle transaction pattern."

3. **Schema Design:** "Add a `tags` table that has many-to-many relationship with documents. Show the schema definition and how to query documents with their tags."
```

---

## 19. Zod Validation

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Backend, Frontend |
| **Time Estimate** | 30 minutes |
| **Description** | TypeScript-first schema validation with static type inference. |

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
1. **Basic Zod Types**
   - Primitives: z.string(), z.number(), z.boolean()
   - Objects: z.object({ key: z.string() })
   - Arrays: z.array(z.string())
   - Enums: z.enum(["option1", "option2"])
   - Literals: z.literal("specific_value")

2. **Type Inference**
   - Extracting types: type CreateBot = z.infer<typeof createBotSchema>
   - Using inferred types in function signatures
   - Keeping schema and type in sync automatically
   - Why runtime validation + compile-time types matter

3. **Coercion for Type Conversion**
   - z.coerce.number() for query params that come as strings
   - z.coerce.boolean() for "true"/"false" strings
   - When to use coercion vs strict parsing
   - Common coercion pitfalls

4. **Optional and Default Values**
   - .optional() for nullable fields
   - .default("value") for default values
   - .nullable() vs .optional() differences
   - Combining: z.string().optional().default("default")

5. **Common Pitfalls**
   - Forgetting to parse/validate input
   - Coercion surprises (e.g., coerce.number("abc") = NaN)
   - Schema mismatch between frontend and backend
   - Over-constraining schemas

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

**Practice Scenarios:**
After teaching me the concept, present these scenarios one at a time and ask how I would handle them:

1. **Schema Design:** "Create a Zod schema for user registration: email (valid format), password (min 8 chars, must contain number), name (optional, max 100 chars), role (one of 'user', 'admin', 'viewer')."

2. **Debugging Scenario:** "This schema accepts invalid data: `z.object({ age: z.number() })` accepts `{ age: '25' }`. Why and how do you make it stricter?"

3. **Transform Scenario:** "API receives dates as ISO strings but we want them as Date objects in our code. How would you use Zod transforms for this?"

Wait for my answer to each scenario before moving to the next. Evaluate my reasoning and correct any misconceptions.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

**Success Criteria**:
- [ ] Can create Zod schemas for objects, arrays, and primitives
- [ ] Can infer TypeScript types from Zod schemas
- [ ] Can use coercion for query parameter conversion
- [ ] Can define optional fields with defaults

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** Zod Validation

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to create Zod schemas for various data types
2. My understanding of type inference with z.infer
3. My knowledge of coercion for type conversion
4. My ability to handle optional fields and defaults

In your questions, present an API request/response scenario and ask me to:
- Define the Zod schema
- Show how to infer the TypeScript type
- Handle edge cases (optional fields, coercion)

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.

---

**Part B: Real-World Scenarios**
After completing the conceptual questions above, also evaluate me with these practical scenarios:

1. **Complex Schema:** "Create a schema for bot configuration: `name` (required string), `model` (enum of providers), `temperature` (number 0-1, default 0.7), `systemPrompt` (optional string, max 1000 chars)."

2. **Validation Error:** "Zod errors are verbose. How do you customize the error message for 'email must be valid' instead of the default Zod message?"

3. **Partial/Pick:** "We have a full User schema. How do you create schemas for: (a) updating user (all fields optional), (b) creating user (only email and password required)? Use Zod utilities."
```

---

# Phase 1: Python Track

## 21. FastAPI Framework

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Python |
| **Time Estimate** | 45 minutes |
| **Description** | Modern, fast web framework for building APIs with Python. |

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
1. **FastAPI Routing**
   - Creating routers: router = APIRouter(prefix="/chat")
   - HTTP methods: @router.get(), @router.post()
   - Path parameters: /chat/{chat_id}
   - Query parameters: ?limit=10&offset=0
   - Organizing routes into separate files

2. **Pydantic Model Validation**
   - Request body validation: def create(request: CreateRequest)
   - Response models: response_model=BotResponse
   - Automatic validation and error responses
   - Nested models and complex structures

3. **Async/Await Patterns**
   - Async endpoints: async def process_message(...)
   - Awaiting database and HTTP calls
   - Concurrent operations with asyncio.gather()
   - When sync endpoints are acceptable

4. **Error Handling with HTTPException**
   - Raising errors: raise HTTPException(status_code=404, detail="Not found")
   - Common status codes and when to use them
   - Structured error responses
   - Handling validation errors

5. **SSE Streaming**
   - StreamingResponse for real-time data
   - Async generators for yielding chunks
   - Content-Type: text/event-stream
   - Handling client disconnection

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

**Success Criteria**:
- [ ] Can create FastAPI routes with path and query parameters
- [ ] Can use Pydantic models for request/response validation
- [ ] Can write async endpoints for I/O operations
- [ ] Can handle errors with HTTPException and proper status codes

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** FastAPI Framework

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to create routes with path and query parameters
2. My understanding of Pydantic model validation
3. My ability to write async endpoints
4. My knowledge of error handling with HTTPException

In your questions, present an API endpoint scenario and ask me to:
- Define the route with proper method and parameters
- Create the Pydantic request/response models
- Implement error handling

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.
```

---

## 22. Pydantic

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Python |
| **Time Estimate** | 30 minutes |
| **Description** | Data validation library using Python type annotations. |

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
1. **BaseModel and Field Definitions**
   - Creating models: class ChatRequest(BaseModel): message: str
   - Type annotations for fields
   - Nested models: class Chat(BaseModel): messages: list[Message]
   - Model inheritance

2. **Basic Validation with Field()**
   - String constraints: Field(min_length=1, max_length=100)
   - Numeric constraints: Field(ge=0, le=100)
   - Required vs optional: Field(default=None)
   - Field descriptions for documentation

3. **Serialization**
   - model_dump(): convert to dictionary
   - model_dump_json(): convert to JSON string
   - Excluding fields: model_dump(exclude={"password"})
   - Aliasing fields for API compatibility

4. **Optional Fields and Defaults**
   - Optional[str] for nullable fields
   - Default values: name: str = "default"
   - Field(default_factory=list) for mutable defaults
   - None vs missing field distinction

5. **Common Pitfalls**
   - Mutable default values (use default_factory)
   - Forgetting to validate before use
   - Model vs dict confusion
   - Case sensitivity in field names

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

**Success Criteria**:
- [ ] Can create Pydantic BaseModel with typed fields
- [ ] Can use Field() for validation constraints
- [ ] Can serialize models with model_dump and model_dump_json
- [ ] Can handle optional fields and default values correctly

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** Pydantic

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to create BaseModel classes with typed fields
2. My understanding of Field() validation constraints
3. My ability to serialize and deserialize models
4. My knowledge of optional fields and defaults

In your questions, present a data model scenario and ask me to:
- Define the Pydantic model
- Add appropriate validation constraints
- Show serialization usage

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.
```

---

## 23. LangChain & LangGraph

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Python |
| **Time Estimate** | 60 minutes |
| **Description** | Framework for building applications with LLMs through composable chains and graph-based workflows. |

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
1. **LangChain Basics**
   - What chains are and why they're useful
   - Prompt templates: ChatPromptTemplate.from_messages()
   - Chaining operations with | operator (LCEL)
   - Simple chain: prompt | model | output_parser

2. **Chat Models and Message Types**
   - Chat models: ChatOpenAI, ChatGoogleGenerativeAI
   - Message types: HumanMessage, AIMessage, SystemMessage
   - Conversation history as list of messages
   - Model configuration: temperature, max_tokens

3. **Basic LangGraph Concepts**
   - Nodes: functions that process state
   - Edges: connections between nodes
   - State: TypedDict shared across nodes
   - StateGraph: building the workflow graph

4. **Streaming Responses**
   - .stream() for token-by-token output
   - Async streaming with astream()
   - Handling stream events
   - Mapping stream to SSE format

5. **Common Pitfalls**
   - Not handling empty responses
   - Ignoring token limits
   - Blocking on sync calls in async context
   - Forgetting to close streaming connections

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

**Success Criteria**:
- [ ] Can create simple LangChain chains with LCEL (prompt | model | parser)
- [ ] Can work with chat models and message types (Human, AI, System)
- [ ] Can describe basic LangGraph concepts (nodes, edges, state)
- [ ] Can implement streaming responses with .stream() or .astream()

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** LangChain & LangGraph

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to create simple chains using LCEL syntax
2. My understanding of chat models and message types
3. My knowledge of LangGraph nodes, edges, and state
4. My ability to implement streaming responses

In your questions, present an AI agent scenario and ask me to:
- Design a simple chain or graph structure
- Explain the message flow
- Describe how streaming would work

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.
```

---

## 24. Async Python

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Python |
| **Time Estimate** | 45 minutes |
| **Description** | Asynchronous programming in Python using asyncio. |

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
1. **async/await Syntax**
   - Declaring async functions: async def fetch_data():
   - Using await: result = await async_operation()
   - Return values from coroutines
   - Async generators: async def stream(): yield item

2. **Parallel Operations with asyncio.gather()**
   - Running multiple coroutines: await asyncio.gather(coro1(), coro2())
   - Collecting results from parallel operations
   - return_exceptions=True for graceful error handling
   - When parallelization improves performance

3. **Async Context Managers**
   - async with for resource management
   - Async database connections
   - Async HTTP client sessions (httpx)
   - Ensuring cleanup in async code

4. **Common Pitfalls**
   - Blocking the event loop with sync code (time.sleep vs asyncio.sleep)
   - Forgetting to await coroutines
   - Creating coroutines but not running them
   - Mixing sync and async database libraries

5. **Testing Async Code**
   - pytest-asyncio for async test functions
   - @pytest.mark.asyncio decorator
   - Async fixtures
   - Mocking async functions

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

**Success Criteria**:
- [ ] Can write async/await functions and use await properly
- [ ] Can run parallel operations with asyncio.gather()
- [ ] Can use async context managers (async with)
- [ ] Can identify code that blocks the event loop

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** Async Python

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to write async functions and use await
2. My understanding of asyncio.gather() for parallel operations
3. My knowledge of async context managers
4. My ability to identify blocking code

In your questions, present 1-2 code snippets and ask me to:
- Convert sync code to async
- Identify blocking operations
- Optimize with parallel execution

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.
```

---

# Phase 1: Frontend Track

## 25. React Fundamentals

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Frontend |
| **Time Estimate** | 60 minutes |
| **Description** | Component-based UI library for building interactive user interfaces. |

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
1. **Functional Components and JSX**
   - Component structure: function Component() { return <div /> }
   - JSX syntax: expressions in {}, className vs class
   - Fragment syntax: <> ... </> or <React.Fragment>
   - Component composition and nesting

2. **useState for Local State**
   - Declaring state: const [value, setValue] = useState(initial)
   - Updating state: setValue(newValue) or setValue(prev => prev + 1)
   - State for forms, toggles, counters
   - Multiple state variables vs single object

3. **useEffect for Side Effects**
   - Effect structure: useEffect(() => { ... }, [deps])
   - Dependency array: when to include values
   - Cleanup functions: return () => { cleanup }
   - Common use cases: fetching data, subscriptions

4. **Props and Children Patterns**
   - Passing props: <Component name="value" />
   - Destructuring props: function Component({ name })
   - Children prop: <Wrapper>{children}</Wrapper>
   - Default props and TypeScript types

5. **Conditional Rendering**
   - Ternary: {condition ? <A /> : <B />}
   - Short-circuit: {condition && <Component />}
   - Early returns in component body
   - Rendering lists with .map()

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

**Practice Scenarios:**
After teaching me the concept, present these scenarios one at a time and ask how I would handle them:

1. **Debugging Scenario:** "This component re-renders on every keystroke, making the input laggy:
   ```tsx
   function Form() {
     const [data, setData] = useState({});
     return <ExpensiveList data={data} />;
   }
   ```
   What's causing unnecessary re-renders and how do you fix it?"

2. **Design Scenario:** "Design a component for displaying a notification that: shows message, auto-dismisses after 5 seconds, can be manually dismissed, and animates out. What state and effects do you need?"

3. **Code Review Scenario:** "Review this useEffect:
   ```tsx
   useEffect(() => {
     fetchUser(userId).then(setUser);
   }, []);
   ```
   What's wrong with the dependency array?"

Wait for my answer to each scenario before moving to the next. Evaluate my reasoning and correct any misconceptions.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

**Success Criteria**:
- [ ] Can create functional components with JSX
- [ ] Can use useState for local state management
- [ ] Can use useEffect for side effects with proper dependencies
- [ ] Can pass props and use conditional rendering

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** React Fundamentals

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to create functional components with JSX
2. My understanding of useState for state management
3. My knowledge of useEffect and dependency arrays
4. My ability to use props and conditional rendering

In your questions, present a UI component scenario and ask me to:
- Create the component structure
- Implement state management
- Handle side effects properly

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.

---

**Part B: Real-World Scenarios**
After completing the conceptual questions above, also evaluate me with these practical scenarios:

1. **State Management:** "A modal needs to: open/close, track which tab is selected, and reset when closed. Show the state structure and handlers."

2. **Effect Cleanup:** "We subscribe to a WebSocket on mount. Show the useEffect pattern with proper cleanup."

3. **Optimization:** "A list of 1000 items re-renders when any item's checkbox is clicked. What are two techniques to optimize this?"
```

---

## 26. Next.js App Router

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Frontend |
| **Time Estimate** | 45 minutes |
| **Description** | React framework with file-based routing and server components. |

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
1. **Server vs Client Components**
   - Server Components: default, run on server, no interactivity
   - Client Components: "use client" directive, run in browser
   - When to use each: interactive = client, static = server
   - Mixing server and client components

2. **File-Based Routing**
   - page.tsx: defines a route (/app/chat/page.tsx = /chat)
   - layout.tsx: shared UI wrapper for routes
   - Nested layouts and route groups
   - Special files: loading.tsx, error.tsx, not-found.tsx

3. **"use client" Directive**
   - Adding "use client" at top of file
   - When required: useState, useEffect, event handlers
   - Client component boundaries
   - Importing server components into client components

4. **Basic Data Fetching**
   - Server Components: direct async/await in component
   - Fetch in Server Components (cached by default)
   - When to fetch on server vs client
   - Passing fetched data as props

5. **Common Pitfalls**
   - Using hooks in Server Components (not allowed)
   - Forgetting "use client" for interactive components
   - Over-using client components (reduces performance)
   - Not understanding the server/client boundary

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

**Practice Scenarios:**
After teaching me the concept, present these scenarios one at a time and ask how I would handle them:

1. **Routing Design:** "Design the folder structure for: `/bots` (list all), `/bots/new` (create form), `/bots/[id]` (view one), `/bots/[id]/edit` (edit form), `/bots/[id]/settings` (settings tabs)."

2. **Server vs Client:** "A page shows user profile data. The data comes from an API and needs authentication headers. Should this be a Server Component or Client Component? Why?"

3. **Debugging Scenario:** "'use client' component makes an API call in useEffect but the auth cookie isn't sent. What's likely wrong?"

Wait for my answer to each scenario before moving to the next. Evaluate my reasoning and correct any misconceptions.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

**Success Criteria**:
- [ ] Can explain the difference between Server and Client Components
- [ ] Can create pages and layouts using file-based routing
- [ ] Can use "use client" directive appropriately
- [ ] Can implement basic data fetching in Server Components

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** Next.js App Router

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My understanding of Server vs Client Components
2. My ability to use file-based routing (page.tsx, layout.tsx)
3. My knowledge of when to use "use client"
4. My ability to implement data fetching

In your questions, present a page/component scenario and ask me to:
- Decide if it should be Server or Client Component
- Structure the file-based routing
- Implement data fetching appropriately

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.

---

**Part B: Real-World Scenarios**
After completing the conceptual questions above, also evaluate me with these practical scenarios:

1. **Data Fetching:** "Implement a Server Component that fetches the bot list from our API. Show error handling and loading state patterns."

2. **Layout Pattern:** "Dashboard pages share a sidebar. The sidebar highlights the current section. How do you structure layouts and pass the active section?"

3. **Navigation:** "After creating a bot successfully, we need to redirect to `/bots/[newId]`. Show how to do this from a Server Action vs from a Client Component."
```

---

## 27. State Management (Zustand)

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Frontend |
| **Time Estimate** | 30 minutes |
| **Description** | Lightweight state management library for React. |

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
1. **Creating Zustand Stores**
   - Basic store: create((set) => ({ count: 0, increment: () => set(state => ({ count: state.count + 1 })) }))
   - Store with TypeScript types
   - Organizing stores in separate files
   - Naming conventions: useTierStore, useChatStore

2. **Using Stores in Components**
   - Selecting state: const count = useStore(state => state.count)
   - Selecting actions: const increment = useStore(state => state.increment)
   - Avoiding unnecessary re-renders with selectors
   - Subscribing to multiple values

3. **Async Actions for API Calls**
   - Async action: fetchData: async () => { const data = await api(); set({ data }) }
   - Handling loading states
   - Error handling in async actions
   - Combining with API client

4. **Zustand vs SWR**
   - Zustand: client state (UI state, form data, modals)
   - SWR: server state (fetched data, caching, revalidation)
   - When to use each in our platform
   - Combining Zustand and SWR

5. **Common Pitfalls**
   - Selecting entire store (causes unnecessary re-renders)
   - Not using TypeScript for store types
   - Mutating state directly instead of using set()
   - Overusing global state for local concerns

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

**Practice Scenarios:**
After teaching me the concept, present these scenarios one at a time and ask how I would handle them:

1. **Store Design:** "Design a Zustand store for a chat interface: messages array, isLoading, error, actions for sendMessage, clearMessages, and an addMessage for streaming chunks."

2. **Debugging Scenario:** "The component re-renders when ANY store value changes, even ones it doesn't use:
   ```tsx
   const store = useChatStore();
   return <div>{store.messages.length}</div>;
   ```
   How do you fix this?"

3. **Async Pattern:** "Our store has a `fetchBots` action that calls an API. How do you handle loading state, success, and error within the store action?"

Wait for my answer to each scenario before moving to the next. Evaluate my reasoning and correct any misconceptions.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

**Success Criteria**:
- [ ] Can create a Zustand store with state and actions
- [ ] Can use selectors to access store state in components
- [ ] Can implement async actions for API calls
- [ ] Can distinguish when to use Zustand vs SWR

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** State Management (Zustand)

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to create Zustand stores with state and actions
2. My understanding of selectors and avoiding unnecessary re-renders
3. My ability to implement async actions
4. My knowledge of when to use Zustand vs SWR

In your questions, present a state management scenario and ask me to:
- Design the store structure
- Implement actions (sync and async)
- Explain when Zustand vs SWR would be appropriate

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.

---

**Part B: Real-World Scenarios**
After completing the conceptual questions above, also evaluate me with these practical scenarios:

1. **Selector Optimization:** "Show how to subscribe to only the `unreadCount` from a notifications store without re-rendering on message changes."

2. **Derived State:** "Messages store has all messages. We need `unreadCount` computed from messages. Should this be: (a) stored in state, (b) computed with a selector, (c) computed in component? Why?"

3. **Store Composition:** "We have userStore, botsStore, and chatStore. The chat needs data from all three. How do you access multiple stores in one component efficiently?"
```

---

## 30. Custom Hooks

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 1 |
| **Track** | Frontend |
| **Time Estimate** | 45 minutes |
| **Description** | Extracting component logic into reusable functions. |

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
1. **When to Extract a Custom Hook**
   - Reusing stateful logic across components
   - Abstracting complex state management
   - Encapsulating side effects
   - Simplifying component code

2. **Hook Rules**
   - Only call hooks at the top level (not in loops, conditions)
   - Only call hooks from React functions (components or other hooks)
   - Always prefix with "use": useChat, useAgent
   - Why these rules exist (hook ordering)

3. **Sharing State Between Components**
   - Lifting state up to common parent
   - Custom hooks that manage shared logic
   - When to use context vs props vs custom hooks
   - Hook composition: using hooks inside hooks

4. **Handling Loading and Error States**
   - Return object pattern: { data, isLoading, error }
   - Managing async operations in hooks
   - Resetting error states
   - Loading indicators in UI

5. **Return Objects with State and Handlers**
   - Returning state values and setter functions
   - Returning event handlers
   - TypeScript return types for hooks
   - Destructuring hook returns in components

**What I Should NOT Learn Right Now (Out of Scope):**
- Testing custom hooks - Phase 2
- Cleanup and abort controllers - Phase 2
- Complex composition patterns - Phase 3

**Our Platform Context:**
- Hooks in /hooks directory
- Naming: use-chat.ts, use-agent.ts
- Composition of React hooks

Use our use-chat.ts as a reference example.

**Practice Scenarios:**
After teaching me the concept, present these scenarios one at a time and ask how I would handle them:

1. **Hook Design:** "Create a `useDebounce(value, delay)` hook that returns the debounced value. Show the implementation with proper cleanup."

2. **Debugging Scenario:** "This custom hook causes infinite re-renders:
   ```tsx
   function useApiData(url) {
     const [data, setData] = useState();
     useEffect(() => {
       fetch(url).then(r => r.json()).then(setData);
     }, [url]);
     return { data, refetch: () => fetch(url).then(r => r.json()).then(setData) };
   }
   ```
   When used as `const { refetch } = useApiData('/api/data')` and `refetch` is in another useEffect's deps, it loops. Why?"

3. **Pattern Decision:** "We need to track window size for responsive logic. Should this be: (a) inline in each component, (b) a context provider, (c) a custom hook? What are the tradeoffs?"

Wait for my answer to each scenario before moving to the next. Evaluate my reasoning and correct any misconceptions.

---

**Before we finish:** If any terms, concepts, or jargon in this explanation were unclear, please ask me to explain them. Understanding prerequisites is encouraged - it's good to "go up" and learn foundations before moving forward.
```

**Success Criteria**:
- [ ] Can identify when to extract logic into a custom hook
- [ ] Can follow hook rules (top-level calls, "use" prefix)
- [ ] Can return state and handlers from a custom hook
- [ ] Can handle loading and error states in hooks

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** Custom Hooks

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to identify when to extract a custom hook
2. My understanding of hook rules and constraints
3. My ability to design hook return values (state, handlers)
4. My knowledge of handling loading and error states

In your questions, present a component with complex logic and ask me to:
- Identify what should be extracted into a hook
- Design the hook interface (parameters and return values)
- Handle loading and error states

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.

---

**Part B: Real-World Scenarios**
After completing the conceptual questions above, also evaluate me with these practical scenarios:

1. **Implementation:** "Implement `usePagination(totalItems, pageSize)` that returns: currentPage, totalPages, nextPage(), prevPage(), goToPage(n), and the items slice indices."

2. **Rules of Hooks:** "Why can't you call hooks inside conditions or loops? What error would you get and what's the underlying reason?"

3. **Testing Pattern:** "How would you test a custom hook that makes API calls? What tools or patterns would you use?"
```

---

# Phase 2: Deeper Knowledge

*Phase 2 concepts build on Phase 1 and are learned as you start working on features independently.*

## 9. Caching Strategies

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 2 |
| **Track** | Common |
| **Time Estimate** | 45 minutes |

**Learning Prompt**:
```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 45 minutes for this concept.

**Current Concept:** Caching Strategies
**Phase:** Phase 2
**Track:** Common

**What I Need to Learn (In Scope):**
1. **Cache Invalidation Strategies**
   - TTL (Time-To-Live): automatic expiration after set time
   - Event-based: invalidate when data changes
   - Manual invalidation: explicit cache clearing
   - Choosing the right strategy for different data types

2. **Redis Data Structures for Caching**
   - Strings for simple key-value caching
   - Hashes for structured data
   - Sets for unique collections
   - TTL commands: EXPIRE, SETEX

3. **SWR Pattern: Stale-While-Revalidate**
   - How SWR works: serve stale, fetch fresh
   - useSWR hook for data fetching
   - Revalidation triggers: focus, interval, manual
   - Mutate for optimistic updates

4. **When to Cache vs Fetch Fresh**
   - Cache: static data, user preferences, infrequently changing data
   - Fresh: real-time data, security-sensitive data
   - Hybrid approaches for different data types
   - Cost of stale data vs fetch latency

5. **Common Pitfalls**
   - Cache key collisions
   - Forgetting to invalidate on updates
   - Over-caching causing stale data issues
   - Memory leaks from unbounded caches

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

**Success Criteria**:
- [ ] Can choose appropriate cache invalidation strategy for different data types
- [ ] Can use Redis data structures for caching
- [ ] Can implement SWR pattern for client-side caching
- [ ] Can decide when to cache vs fetch fresh data

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** Caching Strategies

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to choose cache invalidation strategies
2. My understanding of Redis data structures for caching
3. My knowledge of SWR pattern implementation
4. My ability to decide when caching is appropriate

In your questions, present 2-3 caching scenarios and ask me to:
- Choose the caching approach
- Explain the invalidation strategy
- Identify potential issues (stale data, cache stampede)

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.
```

---

## 10. Error Handling & Logging

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 2 |
| **Track** | Common |
| **Time Estimate** | 30 minutes |

**Learning Prompt**:
```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 30 minutes for this concept.

**Current Concept:** Error Handling & Logging
**Phase:** Phase 2
**Track:** Common

**What I Need to Learn (In Scope):**
1. **Error Handling in Elysia (TypeScript)**
   - Returning errors: status(404, { detail: "Not found" })
   - Common status codes: 400, 401, 403, 404, 500
   - Error response structure
   - Global error handlers

2. **Error Handling in FastAPI (Python)**
   - HTTPException: raise HTTPException(status_code=404, detail="Not found")
   - Custom exception handlers
   - Validation error responses
   - Background task error handling

3. **Structured Logging with Pino**
   - Logger setup and configuration
   - Log format: JSON structured logs
   - Adding context to logs (request ID, user ID)
   - Child loggers for request context

4. **Log Levels**
   - debug: development details
   - info: normal operations
   - warn: unexpected but handled situations
   - error: failures requiring attention

5. **What to Log vs What Not to Log**
   - Never log: passwords, tokens, PII, secrets
   - Always log: errors, request metadata, performance metrics
   - Redacting sensitive fields
   - Log retention and compliance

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

**Success Criteria**:
- [ ] Can return proper error responses in Elysia and FastAPI
- [ ] Can implement structured logging with appropriate log levels
- [ ] Knows what to log and what to never log (secrets, PII)
- [ ] Can add context to logs (request ID, user ID)

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** Error Handling & Logging

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to return proper error responses in Elysia/FastAPI
2. My understanding of structured logging with Pino
3. My knowledge of appropriate log levels
4. My ability to identify what should/shouldn't be logged

In your questions, present error scenarios and ask me to:
- Return the correct error response with status code
- Add appropriate logging
- Ensure sensitive data is not logged

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.
```

---

## 11. Testing Strategies

| Attribute | Value |
|-----------|-------|
| **Phase** | Phase 2 |
| **Track** | Common |
| **Time Estimate** | 60 minutes |

**Learning Prompt**:
```
You are my learning coach for the AI Agentic Platform codebase.

**Time Constraint:** I have approximately 60 minutes for this concept.

**Current Concept:** Testing Strategies
**Phase:** Phase 2
**Track:** Common

**What I Need to Learn (In Scope):**
1. **Unit vs Integration vs E2E Tests**
   - Unit: isolated function/component testing
   - Integration: testing components working together
   - E2E: full user flow testing
   - When to use each type

2. **What to Mock and What Not to Mock**
   - Mock: external services, databases, APIs
   - Don't mock: your own code under test
   - Mock boundaries: at service/module edges
   - Over-mocking pitfalls

3. **Testing Async Code**
   - Vitest: async/await in test functions
   - pytest: pytest-asyncio and async fixtures
   - Waiting for promises/coroutines
   - Testing timeouts and race conditions

4. **Testing API Endpoints**
   - TypeScript: supertest or Elysia's test utilities
   - Python: TestClient from FastAPI
   - Request/response assertions
   - Testing error cases

5. **Test Fixtures and Factories**
   - Creating test data
   - Database fixtures and cleanup
   - Factory functions for complex objects
   - Shared fixtures across tests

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

**Success Criteria**:
- [ ] Can distinguish between unit, integration, and E2E tests
- [ ] Can decide what to mock and what not to mock
- [ ] Can test async code in Vitest and pytest
- [ ] Can create test fixtures and factories

**Evaluation Prompt**:
```
You are my learning evaluator for the AI Agentic Platform codebase.

**Concept Being Evaluated:** Testing Strategies

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My understanding of when to use unit vs integration vs E2E tests
2. My ability to decide what to mock in tests
3. My knowledge of testing async code
4. My ability to structure test fixtures

In your questions, present a feature to test and ask me to:
- Decide which types of tests to write
- Identify what to mock
- Structure the test properly

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. At the end, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

Let's begin with Question 1.
```

---

*Continue with remaining Phase 2 and Phase 3 concepts following the same pattern...*

---

# Summary

**Total Concepts: 35**

| Phase | Count | Estimated Time |
|-------|-------|----------------|
| Phase 1 | 20 | 15-20 hours |
| Phase 2 | 10 | 10-15 hours |
| Phase 3 | 5 | 5-10 hours |

**Next Steps:**
1. Complete all Phase 1 (Common) concepts first
2. Choose your Component Track (Frontend, Backend, or Python)
3. Complete Phase 1 concepts for your track
4. Start contributing! Learn Phase 2 as you work on features
5. Phase 3 is for when you're ready to lead features or understand infrastructure deeply

---

*Use the [Generic Learning Prompt Template](../LEARNING_PROMPT_TEMPLATE.md) for any concept not fully detailed here.*