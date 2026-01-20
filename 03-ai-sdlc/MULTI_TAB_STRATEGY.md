# Multi-Tab Strategy Guide

> **Purpose**: How to effectively use multiple AI sessions in parallel for complex development tasks.

---

## Core Principle

**One tab = One purpose**

Running multiple AI sessions allows you to:
- Maintain focus on separate concerns
- Work on independent tasks simultaneously
- Keep context clean and manageable
- Avoid mixing implementation with testing

---

## Session Types

### 1. Implementation Session
**Purpose**: Writing the main feature code
**Context**: Focused on specific files being changed
**Commands**: Edit, write, read related files

### 2. Testing Session
**Purpose**: Writing and running tests
**Context**: Test files and test utilities
**Commands**: Test commands, coverage reports

### 3. Research Session
**Purpose**: Looking up documentation, patterns
**Context**: External docs, codebase exploration
**Commands**: Search, read docs, ask questions

### 4. Review Session
**Purpose**: Code review and quality checks
**Context**: Diffs, changed files
**Commands**: Lint, type check, security review

### 5. Debug Session
**Purpose**: Investigating issues
**Context**: Logs, error messages, stack traces
**Commands**: Read logs, trace execution

---

## Recommended Configurations

### Small Feature (2-3 tabs)

| Tab | Purpose | Focus |
|-----|---------|-------|
| 1 | Implementation | Write feature code |
| 2 | Testing | Write and run tests |

### Medium Feature (3-4 tabs)

| Tab | Purpose | Focus |
|-----|---------|-------|
| 1 | Backend Implementation | API/service code |
| 2 | Frontend Implementation | UI components |
| 3 | Testing | Tests for both |
| 4 | Review | Quality checks |

### Large Feature (4-5 tabs)

| Tab | Purpose | Focus |
|-----|---------|-------|
| 1 | Schema/Types | Data models, schemas |
| 2 | Backend | Services, routes |
| 3 | Frontend | Components, hooks |
| 4 | Tests | All testing |
| 5 | Integration | End-to-end, docs |

---

## Tab Naming Convention

Use numbered prefixes for easy identification:

```
1-impl-auth     # Tab 1: Implementation - Auth feature
2-tests-auth    # Tab 2: Tests - Auth feature
3-frontend      # Tab 3: Frontend work
4-review        # Tab 4: Code review
```

---

## Synchronization Points

Tabs work independently, but sync at these points:

### Git Commits
```
Tab 1 completes schema → commits
Tab 2 pulls → starts service implementation
Tab 3 pulls → starts frontend implementation
```

### Shared Files
When multiple tabs need the same file:
1. One tab owns the file
2. Other tabs wait or work on different files
3. Sync via git pull/fetch

### Progress Tracking
Create a shared progress file:

```markdown
# Feature: Team Management

## Tab 1 (Backend)
- [x] Schema created
- [x] Service implemented
- [ ] Route implemented

## Tab 2 (Frontend)
- [ ] Waiting on API
- [ ] Component created
- [ ] Integration done

## Tab 3 (Tests)
- [ ] Unit tests
- [ ] Integration tests
```

---

## Communication Between Tabs

### Option 1: Progress File
Create `progress.md` in project root:
- Each tab updates its section
- Other tabs can read current status

### Option 2: Git Branch Strategy
```bash
# Tab 1 works on feature/team-backend
# Tab 2 works on feature/team-frontend
# Merge to feature/team when both ready
```

### Option 3: Explicit Handoff
When Tab 1 finishes a dependency:
1. Commit changes
2. Push to remote
3. In Tab 2: "Pull latest, schema is ready"

---

## Best Practices

### DO
- ✅ Keep tabs focused on one concern
- ✅ Use numbered tab names
- ✅ Commit frequently to share progress
- ✅ Enable notifications for long-running tasks
- ✅ Close tabs when done to reduce confusion

### DON'T
- ❌ Have multiple tabs editing the same file
- ❌ Mix implementation and testing in one tab
- ❌ Keep stale tabs open
- ❌ Forget which tab is doing what

---

## Workflow Example

### Task: Add Team CRUD API

**Setup**:
```
Tab 1: 1-schema-team
Tab 2: 2-service-team
Tab 3: 3-route-team
Tab 4: 4-tests-team
```

**Execution**:

```
[Tab 1 - Schema]
"Create Zod schemas for team CRUD operations"
→ Creates team.schema.ts
→ Commits: "feat: add team schemas"
→ DONE - Close tab

[Tab 2 - Service] 
"Pull latest. Create team service with CRUD operations"
→ Waits for Tab 1 commit
→ Creates team.service.ts
→ Commits: "feat: add team service"
→ DONE - Close tab

[Tab 3 - Route]
"Pull latest. Create team route with all endpoints"
→ Waits for Tab 2 commit
→ Creates team.route.ts
→ Registers in index.ts
→ Commits: "feat: add team routes"
→ DONE - Close tab

[Tab 4 - Tests]
"Pull latest. Write tests for team module"
→ Waits for Tab 3 commit
→ Creates tests
→ Runs tests
→ Commits: "test: add team module tests"
→ DONE - Close tab
```

---

## When to Use Multiple Tabs

### Use Multiple Tabs When:
- Feature has multiple independent parts
- You need to wait for long-running processes
- Different parts need different context
- You want parallel progress

### Use Single Tab When:
- Small bug fix
- Simple feature
- Tightly coupled changes
- Learning/exploring codebase

---

## Terminal vs Web Tabs

| Type | Best For |
|------|----------|
| **Terminal (Windsurf/Claude Code)** | Code editing, git operations, running commands |
| **Web (claude.ai/ChatGPT)** | Planning, research, complex reasoning |
| **Mobile** | Quick questions, starting sessions for later |

**Hybrid Strategy**:
- Terminal tabs for implementation
- Web tab for architecture discussions
- Sync decisions back to terminal tabs

---

## Troubleshooting

### "Tabs are stepping on each other"
- Ensure clear file ownership
- Use git branches per tab
- Commit more frequently

### "Lost track of tab purposes"
- Use clear naming: `1-purpose-feature`
- Keep a progress file
- Close completed tabs immediately

### "Context getting confused"
- Start fresh session for new purpose
- Summarize current state when switching
- Use `/compact` to reset context

---

*Master multi-tab development for 2-3x productivity*
