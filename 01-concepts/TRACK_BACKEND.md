# Backend Track Learning Path

> **For**: Learners primarily working on the Main Service (TypeScript, Elysia, Drizzle)

---

## Track Overview

| Attribute | Value |
|-----------|-------|
| **Primary Language** | TypeScript |
| **Runtime** | Bun |
| **Framework** | Elysia |
| **ORM** | Drizzle |
| **Database** | PostgreSQL |
| **Total Time** | ~12-15 hours |

---

## Learning Order

### Step 1: Common Concepts (Required - ~6 hours)

Complete these from the main LEARNING_PATHWAY before starting backend-specific concepts:

| # | Concept | Time | Priority |
|---|---------|------|----------|
| 1 | Microservices Architecture | 45 min | Must |
| 2 | Multi-Tenancy | 45 min | Must |
| 3 | Event-Driven Architecture | 45 min | Must |
| 4 | API Design (RESTful) | 30 min | Must |
| 5 | Authentication & RBAC | 45 min | Must |
| 6 | Database Design & ORM | 45 min | Must |
| 7 | Async Programming | 45 min | Must |

### Step 2: Backend Phase 1 (Core - ~5 hours)

| # | Concept | Time | File Reference |
|---|---------|------|----------------|
| 16 | TypeScript Type System | 45 min | All .ts files |
| 17 | Elysia Framework | 45 min | src/modules/*/\*.route.ts |
| 18 | Drizzle ORM | 45 min | src/db/, src/modules/*/\*.service.ts |
| 19 | Zod Validation | 30 min | src/modules/*/\*.schema.ts |
| 8 | Streaming (SSE) | 30 min | Response streaming |

### Step 3: Backend Phase 2 (Deeper - ~4 hours)

| # | Concept | Time | When to Learn |
|---|---------|------|---------------|
| 20 | Bun Runtime | 30 min | Before debugging |
| 9 | Caching Strategies | 45 min | Before caching work |
| 10 | Error Handling & Logging | 30 min | Before error handling |
| 11 | Testing Strategies | 60 min | Before writing tests |
| 15 | Queue-Based Job Processing | 45 min | Before queue work |

---

## Key Files to Study

```
main-service/
├── src/
│   ├── index.ts              # App entry, route registration
│   ├── db/
│   │   ├── schema.ts         # Database schema (NEVER modify directly)
│   │   └── index.ts          # Database connection
│   ├── modules/
│   │   ├── bot/
│   │   │   ├── bot.route.ts  # Route handlers
│   │   │   ├── bot.service.ts # Business logic
│   │   │   └── bot.schema.ts  # Zod schemas
│   │   ├── chat/
│   │   ├── team/
│   │   └── ...
│   ├── plugins/
│   │   ├── betterAuth.ts     # Auth plugin
│   │   └── ...
│   └── lib/
│       ├── logger.ts         # Pino logger
│       └── ...
├── drizzle/                   # Migrations
└── biome.json                 # Linting config
```

---

## Backend-Specific Patterns

### Pattern 1: Route File Structure

```typescript
// src/modules/example/example.route.ts
import { Elysia, status } from "elysia";
import { betterAuth } from "@/plugins/betterAuth";
import { createExampleSchema, updateExampleSchema } from "./example.schema";
import { getExamples, createExample, updateExample, deleteExample } from "./example.service";

export const exampleRoute = new Elysia({
  prefix: "/example",
  tags: ["Example"],
})
  .use(betterAuth)
  .guard({ auth: true })
  
  // GET all examples (scoped to organization)
  .get("/", async ({ organizationId }) => {
    if (organizationId == null) return status(403);
    return getExamples({ organizationId });
  })
  
  // POST create new example
  .post("/", async ({ organizationId, user, body }) => {
    if (organizationId == null) return status(403);
    return createExample({ organizationId, userId: user.id, ...body });
  }, {
    body: createExampleSchema,
  })
  
  // PUT update example
  .put("/:id", async ({ organizationId, params, body }) => {
    if (organizationId == null) return status(403);
    const result = await updateExample({ 
      id: params.id, 
      organizationId, 
      ...body 
    });
    if (!result) return status(404, { detail: "Example not found" });
    return result;
  }, {
    body: updateExampleSchema,
  })
  
  // DELETE example
  .delete("/:id", async ({ organizationId, params }) => {
    if (organizationId == null) return status(403);
    const deleted = await deleteExample({ 
      id: params.id, 
      organizationId 
    });
    if (!deleted) return status(404, { detail: "Example not found" });
    return { success: true };
  });
```

### Pattern 2: Service File

```typescript
// src/modules/example/example.service.ts
import { db } from "@/db";
import { example } from "@/db/schema";
import { eq, and } from "drizzle-orm";

interface GetExamplesParams {
  organizationId: string;
}

export async function getExamples({ organizationId }: GetExamplesParams) {
  // ALWAYS filter by organizationId
  return db.query.example.findMany({
    where: eq(example.organizationId, organizationId),
    columns: {
      id: true,
      name: true,
      createdAt: true,
    },
  });
}

interface CreateExampleParams {
  organizationId: string;
  userId: string;
  name: string;
}

export async function createExample({ 
  organizationId, 
  userId, 
  name 
}: CreateExampleParams) {
  const [result] = await db
    .insert(example)
    .values({
      organizationId,
      createdBy: userId,
      name,
    })
    .returning();
  return result;
}

interface UpdateExampleParams {
  id: string;
  organizationId: string;
  name?: string;
}

export async function updateExample({ 
  id, 
  organizationId, 
  name 
}: UpdateExampleParams) {
  const [result] = await db
    .update(example)
    .set({ name, updatedAt: new Date() })
    .where(
      and(
        eq(example.id, id),
        eq(example.organizationId, organizationId) // Multi-tenant check
      )
    )
    .returning();
  return result;
}
```

### Pattern 3: Schema File

```typescript
// src/modules/example/example.schema.ts
import * as z from "zod";

export const createExampleSchema = z.object({
  name: z.string().min(1).max(100),
  description: z.string().optional(),
});

export const updateExampleSchema = createExampleSchema.partial();

// Type inference
export type CreateExample = z.infer<typeof createExampleSchema>;
export type UpdateExample = z.infer<typeof updateExampleSchema>;
```

### Pattern 4: Migration Workflow

```bash
# 1. Create migration (always provide descriptive name)
bun db:generate -- add_status_to_example

# 2. Review generated SQL in drizzle/ folder

# 3. Run migration
bun db:migrate

# 4. Never modify src/db/schema.ts directly for existing tables
```

---

## Code Reading Exercises

### Exercise 1: Read bot.route.ts
Open `main-service/src/modules/bot/bot.route.ts` and answer:
1. How is authentication enforced?
2. How is multi-tenancy handled?
3. What validation is applied to requests?
4. How are errors returned?

### Exercise 2: Read bot.service.ts
Open `main-service/src/modules/bot/bot.service.ts` and answer:
1. How are database queries structured?
2. Where is organizationId filtering applied?
3. How are related records fetched?
4. What columns are selected (and why)?

### Exercise 3: Read a Migration
Open any file in `main-service/drizzle/` and answer:
1. What SQL operations does it perform?
2. Is it reversible?
3. What tables/columns are affected?

---

## Common Commands

```bash
# Development
bun run dev          # Start with hot reload

# Code Quality
bun run check:lint   # Lint check
bun run check:type   # Type check
bun run lint:fix     # Auto-fix lint issues

# Database
bun db:generate -- migration_name  # Create migration
bun db:migrate                     # Run migrations
bun db:studio                      # Open Drizzle Studio

# Testing
bun run test         # Run tests
bun run test:watch   # Watch mode
```

---

## Checkpoints

After completing this track, you should be able to:

- [ ] Create a new module (route + service + schema)
- [ ] Write Drizzle queries with proper filtering
- [ ] Create and run database migrations
- [ ] Add authentication guards to routes
- [ ] Validate requests with Zod schemas
- [ ] Handle errors with proper status codes
- [ ] Read and understand existing backend code

---

*Reference the [Generic Learning Prompt Template](../LEARNING_PROMPT_TEMPLATE.md) for detailed prompts*
