# AI-SDLC Quick Reference Card

> Print this or keep it handy for quick reference during development.

---

## The 13 Moves (Summary)

| # | Move | Quick Tip |
|---|------|-----------|
| 1 | Multiple Sessions | Number your tabs, one purpose each |
| 2 | Mix Local/Web | Terminal for code, web for reasoning |
| 3 | Stick with One Model | Consistency > speed |
| 4 | AGENTS.md | Update when AI makes mistakes |
| 5 | Plan Then Execute | Plan mode first, auto-accept after |
| 6 | Slash Commands | Automate repeated prompts |
| 7 | Subagents | Specialized agents for specific tasks |
| 8 | Hooks | Auto-format, auto-lint |
| 9 | Safe Allowlist | Pre-allow safe commands only |
| 10 | Save Context | Progress files, checkpoints |
| 11 | MCP Tools | External data when needed |
| 12 | Verify Always | Tests, lint, type checks |
| 13 | Team Conventions | Shared in git, personal local |

---

## Quick Commands

### TypeScript (Main Service)
```bash
bun run dev              # Development
bun run check:lint       # Lint check
bun run check:type       # Type check
bun run lint:fix         # Auto-fix lint
bun db:generate -- name  # New migration
bun db:migrate           # Run migrations
```

### Frontend
```bash
bun run dev          # Development (Turbopack)
bun run lint         # Lint check
bun run type:check   # Type check
bun run build        # Production build
```

### Python Services
```bash
uvicorn src.main:app --reload  # Development
ruff check .                    # Lint
ruff format .                   # Format
pytest                          # Tests
```

---

## Workflow Shortcuts

| Slash Command | Purpose |
|---------------|---------|
| `/review-commit-push` | Review, commit, and push changes |
| `/new-endpoint` | Create new API endpoint |
| `/add-migration` | Add database migration |
| `/add-component` | Create React component |

---

## Requirement Spec Quick Template

```markdown
## Task
[One sentence]

## Context  
[Why needed]

## Acceptance Criteria
- [ ] AC1
- [ ] AC2

## Files to Change
- Create: `path/file.ts`
- Modify: `path/file.ts`

## Out of Scope
- [What NOT to do]
```

---

## Code Patterns

### TypeScript Route
```typescript
export const route = new Elysia({ prefix: "/name" })
  .use(betterAuth).guard({ auth: true })
  .get("/", async ({ organizationId }) => {
    if (organizationId == null) return status(403);
    return getData({ organizationId });
  });
```

### React Component
```tsx
"use client";
export function Component({ className }: { className?: string }) {
  return <div className={cn("base", className)} />;
}
```

### FastAPI Endpoint
```python
@router.post("/", response_model=Response)
async def create(request: Request):
    return Response(...)
```

---

## Review Checklist

Before committing:
- [ ] `bun run check:lint` passes
- [ ] `bun run check:type` passes
- [ ] Tests pass
- [ ] organizationId filtering ✓
- [ ] No console.log ✓
- [ ] No hardcoded secrets ✓

---

## Common Prompting Patterns

### Start a Task
```
Given this requirement:
[paste spec]

Create an implementation plan first.
```

### Fix an Error
```
I got this error:
[paste error]

Looking at [file], diagnose and fix.
```

### Review Code
```
Review this diff for:
- Security issues
- Performance problems
- Style violations

[paste diff]
```

### Ground in Codebase
```
Follow the pattern in [existing file].
Implement [new feature] the same way.
```

---

## Multi-Tab Quick Setup

| Tab | Name | Purpose |
|-----|------|---------|
| 1 | `1-impl` | Implementation |
| 2 | `2-test` | Testing |
| 3 | `3-review` | Review/Debug |

---

## Emergency Fixes

### AI Going Wrong
```
Stop. Let's reset.
Here's what we're trying to do: [clear statement]
Here's the current state: [describe]
What's the simplest path forward?
```

### Lost Context
```
Read [file] and summarize what it does.
Then continue with [task].
```

### Stuck in Loop
```
We've tried [approach] multiple times.
Let's try a different approach:
[suggest alternative]
```

---

*Keep this reference handy during development*
