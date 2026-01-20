# Workflows Guide

> **Purpose**: How to create and use reusable workflows for AI-assisted development.

---

## What are Workflows?

Workflows are step-by-step instructions stored in `.windsurf/workflows/` that can be invoked with slash commands (e.g., `/workflow-name`).

**Benefits**:
- Consistent execution of repetitive tasks
- Shareable across the team
- AI follows exact steps every time
- Reduces cognitive load

---

## Workflow File Structure

Location: `.windsurf/workflows/{workflow-name}.md`

```markdown
---
description: [Short description shown in command palette]
---

# [Workflow Title]

## Prerequisites
- [What needs to be in place before running]

## Steps

1. [Step 1 description]
   ```bash
   command to run
   ```

2. [Step 2 description]

3. [Step 3 description]

## Checklist
- [ ] Checkpoint 1
- [ ] Checkpoint 2
```

---

## Our Standard Workflows

### 1. Review, Commit, and Push

**File**: `.windsurf/workflows/review-commit-push.md`

```markdown
---
description: Review code for security and quality, then commit and push
---

# Review, Commit, and Push

## Steps

1. **Run linting and type checks**
   ```bash
   bun run check:lint
   bun run check:type
   ```

2. **Review changes for security**
   - Check for organizationId filtering on all queries
   - Verify no hardcoded secrets
   - Confirm proper error handling

3. **Review for code quality**
   - Matches existing patterns in codebase
   - No unnecessary complexity
   - Proper naming conventions

4. **Stage specific files** (never use `git add -A` or `git add .`)
   ```bash
   git add path/to/specific/file.ts
   ```

5. **Commit with descriptive message**
   ```bash
   git commit -m "type: description"
   ```
   Types: feat, fix, refactor, docs, test, chore

6. **Push to remote**
   ```bash
   git push origin branch-name
   ```

## Checklist
- [ ] Lint passes
- [ ] Types pass
- [ ] Security review done
- [ ] Only intended files staged
- [ ] Commit message is descriptive
```

---

### 2. Create New API Endpoint

**File**: `.windsurf/workflows/new-endpoint.md`

```markdown
---
description: Create a new API endpoint with route, service, and schema
---

# Create New API Endpoint

## Prerequisites
- Know the module name (e.g., "team", "project")
- Know the required operations (CRUD or specific)

## Steps

1. **Create schema file**: `src/modules/{name}/{name}.schema.ts`
   - Define Zod schemas for request/response
   - Export type inferences

2. **Create service file**: `src/modules/{name}/{name}.service.ts`
   - Implement business logic
   - Always filter by organizationId
   - Use functional style (no classes)

3. **Create route file**: `src/modules/{name}/{name}.route.ts`
   - Use betterAuth guard
   - Validate with schemas
   - Return proper status codes
   - Add audit logging

4. **Register route** in `src/index.ts`
   ```typescript
   import { nameRoute } from "@/modules/name/name.route";
   // Add to app.use()
   ```

5. **Run checks**
   ```bash
   bun run check:lint
   bun run check:type
   ```

6. **Test manually** with API client or curl

## Template: Schema
```typescript
import * as z from "zod";

export const createNameSchema = z.object({
  name: z.string().min(1).max(100),
});

export const updateNameSchema = createNameSchema.partial();

export type CreateName = z.infer<typeof createNameSchema>;
```

## Template: Service
```typescript
import { db } from "@/db";
import { tableName } from "@/db/schema";
import { eq, and } from "drizzle-orm";

export async function getItems({ organizationId }: { organizationId: string }) {
  return db.query.tableName.findMany({
    where: eq(tableName.organizationId, organizationId),
    columns: { id: true, name: true },
  });
}
```

## Template: Route
```typescript
import { Elysia, status } from "elysia";
import { betterAuth } from "@/plugins/betterAuth";
import { createNameSchema } from "./name.schema";
import { getItems, createItem } from "./name.service";

export const nameRoute = new Elysia({
  prefix: "/name",
  tags: ["Name"],
})
  .use(betterAuth)
  .guard({ auth: true })
  .get("/", async ({ organizationId, user }) => {
    if (organizationId == null) return status(403);
    return getItems({ organizationId });
  })
  .post("/", async ({ organizationId, body }) => {
    if (organizationId == null) return status(403);
    return createItem({ organizationId, body });
  }, {
    body: createNameSchema,
  });
```

## Checklist
- [ ] Schema validates all inputs
- [ ] Service filters by organizationId
- [ ] Route uses auth guard
- [ ] Route registered in index.ts
- [ ] Lint and type checks pass
```

---

### 3. Add Database Migration

**File**: `.windsurf/workflows/add-migration.md`

```markdown
---
description: Add a new database migration for schema changes
---

# Add Database Migration

## Prerequisites
- Know what schema changes are needed
- Never modify `src/db/schema.ts` directly for existing tables

## Steps

1. **Plan the change**
   - What columns/tables to add?
   - What are the types?
   - Is there a default value?

2. **Generate migration**
   ```bash
   bun db:generate -- descriptive_name
   ```
   Example: `bun db:generate -- add_team_description_column`

3. **Review generated SQL** in `drizzle/` folder
   - Check the SQL is correct
   - Verify no data loss

4. **Run migration locally**
   ```bash
   bun db:migrate
   ```

5. **Test the change**
   - Start the service
   - Verify schema is updated
   - Test affected queries

6. **Update schema.ts** if adding new tables/columns
   (For new additions only, not modifications)

## Checklist
- [ ] Migration has descriptive name
- [ ] SQL reviewed and correct
- [ ] Migration runs without errors
- [ ] Application works with new schema
```

---

### 4. Add Frontend Component

**File**: `.windsurf/workflows/add-component.md`

```markdown
---
description: Create a new React component following our patterns
---

# Add Frontend Component

## Steps

1. **Determine component location**
   - UI primitive → `components/ui/`
   - Feature component → `components/`
   - Page-specific → `components/{feature}/`

2. **Create component file**
   ```tsx
   "use client"; // Only if using hooks/interactivity
   
   import { cn } from "@/lib/utils";
   
   interface ComponentNameProps {
     className?: string;
     // other props
   }
   
   export function ComponentName({ className }: ComponentNameProps) {
     return (
       <div className={cn("base-classes", className)}>
         {/* content */}
       </div>
     );
   }
   ```

3. **Add to exports** if needed (for ui/ components)

4. **Use in parent component**

5. **Run checks**
   ```bash
   bun run lint
   bun run type:check
   ```

## Patterns

### Server Component (default)
```tsx
// No "use client" directive
export async function ServerComponent() {
  const data = await fetchData();
  return <div>{data}</div>;
}
```

### Client Component
```tsx
"use client";

import { useState } from "react";

export function ClientComponent() {
  const [state, setState] = useState();
  return <button onClick={() => setState(...)}>Click</button>;
}
```

### With Loading State
```tsx
"use client";

import { useState } from "react";

export function ComponentWithLoading() {
  const [isLoading, setIsLoading] = useState(false);
  
  const handleAction = async () => {
    setIsLoading(true);
    try {
      await doSomething();
    } finally {
      setIsLoading(false);
    }
  };
  
  return (
    <Button disabled={isLoading}>
      {isLoading ? "Loading..." : "Action"}
    </Button>
  );
}
```

## Checklist
- [ ] Correct file location
- [ ] "use client" only if needed
- [ ] Props interface defined
- [ ] Using cn() for className merging
- [ ] TailwindCSS for styling
- [ ] TypeScript types complete
```

---

### 5. Add Python Endpoint

**File**: `.windsurf/workflows/add-python-endpoint.md`

```markdown
---
description: Create a new FastAPI endpoint
---

# Add Python Endpoint

## Steps

1. **Create Pydantic models** in `src/model/`
   ```python
   from pydantic import BaseModel
   
   class CreateRequest(BaseModel):
       name: str
       
   class CreateResponse(BaseModel):
       id: str
       name: str
   ```

2. **Create router** or add to existing router
   ```python
   from fastapi import APIRouter, HTTPException
   
   router = APIRouter(prefix="/resource", tags=["Resource"])
   
   @router.post("/", response_model=CreateResponse)
   async def create_resource(request: CreateRequest):
       # Implementation
       return CreateResponse(id="...", name=request.name)
   ```

3. **Register router** in `main.py`
   ```python
   from src.routers.resource import router as resource_router
   app.include_router(resource_router)
   ```

4. **Run checks**
   ```bash
   ruff check .
   ```

5. **Test endpoint**
   ```bash
   uvicorn src.main:app --reload
   # Test with curl or API client
   ```

## Checklist
- [ ] Pydantic models for request/response
- [ ] Async endpoint function
- [ ] Proper error handling with HTTPException
- [ ] Router registered in main.py
- [ ] Ruff check passes
```

---

## Creating Custom Workflows

### When to Create a Workflow

Create a workflow when you:
- Repeat the same steps more than 3 times
- Want team consistency on a process
- Need to document a complex procedure

### Template

```markdown
---
description: [What this workflow does - shown in command palette]
---

# [Workflow Name]

## Prerequisites
- [What needs to exist before running]
- [Required knowledge or access]

## Steps

1. **[Step title]**
   [Description of what to do]
   ```bash
   # Command if applicable
   ```

2. **[Step title]**
   [Description]

// turbo  ← Add this above a step to auto-run it
3. **[Auto-run step]**
   ```bash
   safe-command-here
   ```

## Notes
- [Important considerations]
- [Edge cases to watch for]

## Checklist
- [ ] [Verification point 1]
- [ ] [Verification point 2]
```

### Auto-Run Steps

Add `// turbo` above a step to allow it to auto-run:

```markdown
// turbo
3. Run the formatter
   ```bash
   bun run format
   ```
```

**Only use for safe commands** that don't modify important state.

---

## Invoking Workflows

In your AI assistant, type the slash command:

```
/review-commit-push
```

The AI will:
1. Read the workflow file
2. Execute each step
3. Pause for approval on unsafe commands
4. Report results

---

*Create and share workflows to improve team efficiency*
