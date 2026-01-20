# AGENTS.md / CLAUDE.md Guide

> **Purpose**: How to create and maintain effective AGENTS.md files for AI coding assistants.

---

## What is AGENTS.md?

AGENTS.md (or CLAUDE.md) is a project-level configuration file that:
- Tells AI assistants about your project conventions
- Captures "lessons learned" to avoid repeated mistakes
- Provides quick command references
- Establishes coding standards

**Key Principle**: Every time AI makes a mistake, update AGENTS.md so it doesn't happen again.

---

## File Location

Place AGENTS.md in the **root** of each service:

```
ai-agentic-platform/
├── ai-agentic-platform-main-service/
│   └── AGENTS.md          ← Here
├── ai-agentic-platform-frontend/
│   └── AGENTS.md          ← Here
├── ai-agentic-platform-conversational-service/
│   └── AGENTS.md          ← Here
└── ...
```

---

## Template Structure

```markdown
## Quick Commands
**Development:** `command1`, `command2`
**Code Quality:** `lint command`, `format command`
**Database:** `migration commands` (if applicable)
**Testing:** `test command`

---

## Architecture Overview
**Tech Stack:** [List main technologies]
**Key Principles:** [2-3 core principles]

---

## Code Style Guidelines
**Formatting:** [Tool and settings]
**Naming:** [Conventions]
**Error Handling:** [Patterns]
**Types:** [How to define types]

---

## Module Development Pattern
**Structure:** [File naming pattern]
**Templates:** [Code snippets for common patterns]

---

## Security & Database Rules
**Security:** [Key security rules]
**Database:** [Database access rules]
**Logging:** [Logging rules]

---

## Common Pitfalls
**DON'T:** [List of things to avoid]
**DO:** [List of things to always do]

---

## Key Contacts
[Who to ask for what]

---

*Last Updated: [Date]*
```

---

## Content Guidelines

### Keep It Short
- Target: < 2000 tokens
- AI reads this on every request
- Long files slow down responses

### Be Specific
❌ "Write good code"
✅ "Use early returns instead of nested if/else"

### Include Commands
❌ "Run the linter"
✅ "`bun run check:lint` - runs Biome linter"

### Capture Mistakes
When AI makes a mistake:
1. Fix the issue
2. Add a "DON'T" entry to AGENTS.md
3. Commit with the fix

---

## Examples from Our Codebase

### Main Service (TypeScript/Elysia)

```markdown
## Quick Commands
**Development:** `bun run dev` (dev), `bun run start` (prod)
**Code Quality:** `bun run check:lint`, `bun run lint:fix`, `bun run check:type`
**Database:** `bun db:generate -- <name>`, `bun db:migrate`

---

## Architecture Overview
**Tech Stack:** Bun runtime, Elysia framework, TypeScript ESM, PostgreSQL + Drizzle ORM
**Key Principles:** Multi-tenant (organizationId), functional programming, no classes

---

## Code Style Guidelines
**Formatting:** Use biome.json config (tabs, 100char, double quotes)
**Naming:** API payloads `snake_case`, code `camelCase`, files `kebab-case`
**Error Handling:** Routes use `status()`, utilities can `throw`
**Types:** Zod inference `z.infer<typeof schema>`, interfaces for external APIs only

---

## Module Development Pattern
**Structure:** `module-name.route.ts`, `module-name.service.ts`, `module-name.schema.ts`

**Route Template:**
\`\`\`typescript
export const moduleRoute = new Elysia({ prefix: "/module-name", tags: ["ModuleName"] })
  .use(betterAuth).guard({ auth: true })
  .get("/", async ({ user, organizationId }) => {
    if (organizationId == null) return status(403);
    return getItems({ organizationId, userId: user.id });
  });
\`\`\`

---

## Security & Database Rules
**Security:** Always scope queries to organizationId, validate inputs with Zod
**Database:** Never modify src/db/schema.ts directly, use migrations
**Logging:** Use `logger` from `@/lib/logger`, never console.log

---

## Common Pitfalls
**DON'T:** npm/node commands, classes, mutate variables, skip orgId checks, console.log
**DO:** Functional patterns, Zod validation, orgId checks, immutable data
```

### Frontend (Next.js/React)

```markdown
## Quick Commands
**Development:** `bun run dev` (with Turbopack)
**Code Quality:** `bun run lint`, `bun run lint:fix`, `bun run type:check`

---

## Architecture Overview
**Tech Stack:** Next.js 15, React 19, TailwindCSS, shadcn/ui, Zustand
**Key Principles:** Server Components by default, "use client" only when needed

---

## Code Style Guidelines
**Components:** Functional only, use hooks for state
**Styling:** TailwindCSS only, use cn() for conditional classes
**State:** Zustand for global, useState for local, SWR for server

---

## Component Pattern
\`\`\`tsx
"use client"; // Only if needed

import { useState } from "react";
import { cn } from "@/lib/utils";

interface Props {
  className?: string;
}

export function ComponentName({ className }: Props) {
  return (
    <div className={cn("base-classes", className)}>
      {/* content */}
    </div>
  );
}
\`\`\`

---

## Common Pitfalls
**DON'T:** CSS files, inline styles, class components, any type
**DO:** TailwindCSS, shadcn/ui components, proper TypeScript types
```

### Python Service (FastAPI)

```markdown
## Quick Commands
**Development:** `uvicorn src.main:app --reload`
**Code Quality:** `ruff check .`, `ruff format .`
**Testing:** `pytest`

---

## Architecture Overview
**Tech Stack:** FastAPI, Pydantic, LangChain, async Python
**Key Principles:** Async everywhere, Pydantic for all models

---

## Code Style Guidelines
**Models:** Pydantic BaseModel for all request/response
**Async:** Use async/await for all I/O operations
**Errors:** Raise HTTPException with appropriate status codes

---

## Endpoint Pattern
\`\`\`python
from fastapi import APIRouter, HTTPException, Depends
from pydantic import BaseModel

router = APIRouter(prefix="/resource", tags=["Resource"])

class CreateRequest(BaseModel):
    name: str
    
class CreateResponse(BaseModel):
    id: str
    name: str

@router.post("/", response_model=CreateResponse)
async def create_resource(request: CreateRequest):
    # Implementation
    pass
\`\`\`

---

## Common Pitfalls
**DON'T:** Sync operations in async functions, print() for logging
**DO:** async/await, proper logging, type hints everywhere
```

---

## Maintenance Workflow

### When to Update

1. **AI makes a mistake** → Add to "Common Pitfalls"
2. **New pattern established** → Add to templates
3. **Command changes** → Update "Quick Commands"
4. **Team decision made** → Add to guidelines

### Update Process

```bash
# 1. Edit AGENTS.md
# 2. Commit with the related fix
git add AGENTS.md path/to/fixed/file.ts
git commit -m "fix: [issue] + update AGENTS.md"
```

### Review Cadence

- Weekly: Quick scan for outdated info
- Monthly: Full review with team
- Quarterly: Major cleanup and reorganization

---

## AI Reading Behavior

AI assistants read AGENTS.md:
- **At conversation start** - Initial context
- **When switching files** - May re-read relevant sections
- **On explicit request** - When you mention conventions

**Tip**: Keep critical rules at the top. AI may truncate long files.

---

*Use this guide to create and maintain effective AGENTS.md files*
