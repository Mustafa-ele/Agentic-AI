# Aspect 3: AI-Driven SDLC

> **Goal**: Master the AI-assisted software development lifecycle using tools like Claude Code, Windsurf, Cursor, and other AI coding assistants.

---

## Overview

AI-Driven SDLC transforms how we develop software. Instead of writing every line of code manually, you:
1. **Frame requirements clearly** in a specific format
2. **Review AI-generated plans** before implementation
3. **Guide AI execution** through multi-step workflows
4. **Review and verify** AI-generated code
5. **Iterate** until the solution is correct

This document covers the **13 practical moves** for effective AI-assisted development, plus our team-specific workflows and conventions.

---

## The 13 Moves of AI-Driven Development

### Move 1: Run Multiple AI Sessions in Parallel

**Concept**: Run multiple terminal/IDE sessions simultaneously, each focused on a specific task.

**Why It Works**: 
- Keeps momentum across independent tasks
- One session can run while you review another
- Clear separation of concerns

**How to Apply**:
```
Session 1: "Refactor auth module" (Main Service)
Session 2: "Add new API endpoint" (Main Service)
Session 3: "Fix frontend bug" (Frontend)
Session 4: "Write tests" (Any service)
```

**Best Practices**:
- Label/number your tabs (1, 2, 3...)
- Keep tasks independent until commit
- Enable system notifications for long-running sessions
- Use one session per logical task

---

### Move 2: Mix Local and Web Sessions

**Concept**: Use different interfaces for different tasks - terminal for code edits, web UI for reasoning and review.

**How to Apply**:
- **Local (Windsurf/Claude Code)**: Code edits, git operations, file manipulation
- **Web (claude.ai, ChatGPT)**: Planning, reasoning, reviewing approaches
- **Mobile**: Start sessions for later, capture ideas

**Our Recommendation**:
- Use Windsurf for all code work (it has our codebase context)
- Use web UI when you need to think through architecture
- Keep a "reasoning" session separate from "coding" sessions

---

### Move 3: Pick a Model and Stick With It

**Concept**: Consistency matters more than raw speed. Using one model reduces context-switching overhead.

**Our Standard**:
- **Primary**: Claude (Sonnet or Opus) for all development
- **Why**: Better at following complex instructions, understands our codebase patterns

**Best Practices**:
- Don't switch models mid-task
- Learn your model's strengths and weaknesses
- Measure re-prompting frequency to evaluate effectiveness

---

### Move 4: Treat CLAUDE.md / AGENTS.md as Living Team Memory

**Concept**: Maintain a shared file that captures project conventions, commands, and "do not repeat" learnings.

**Our Implementation**: Each service has an `AGENTS.md` file.

**What Goes in AGENTS.md**:
```markdown
## Quick Commands
- Development: `bun run dev`, `bun run build`
- Linting: `bun run check:lint`, `bun run lint:fix`
- Database: `bun db:generate -- <name>`, `bun db:migrate`

## Code Style
- Prefer early returns over nested ifs
- Use named exports
- Never use console.log (use logger)

## Common Mistakes to Avoid
- Don't modify schema.ts directly
- Always filter by organizationId
- Never commit secrets

## Workflow
- Write tests first for non-trivial changes
- Update docs when behavior changes
```

**Maintenance**:
- Update when AI makes a repeated mistake
- Include in PRs when conventions change
- Keep it short (< 2000 tokens)

---

### Move 5: Start in Plan Mode, Then Auto-Accept

**Concept**: Begin with planning (iterate on the approach), then switch to execution mode.

**Workflow**:
1. **Plan Phase**: Ask AI to create a plan, don't accept any edits
2. **Review Phase**: Evaluate the plan, ask clarifying questions
3. **Refine Phase**: Iterate on the plan until it's solid
4. **Execute Phase**: Switch to auto-accept for implementation

**Example Prompt Sequence**:
```
[Plan Mode]
User: "Plan how to add a new endpoint for team management. 
Don't write any code yet, just outline the approach."

AI: [Provides plan with files to create/modify]

User: "What about authorization? Only admins should access this."

AI: [Updates plan with auth details]

User: "Good, now implement it."
[Execute Mode - AI writes code]
```

**Key Insight**: Plan quality is the real work. A bad plan = bad code.

---

### Move 6: Turn Repetitive Prompts into Slash Commands

**Concept**: Any prompt you repeat frequently should become a reusable command.

**Creating Slash Commands** (for Claude Code/Windsurf):

Create a file in `.windsurf/workflows/` or equivalent:

```markdown
---
description: Create a new API endpoint module
---

# Steps
1. Create route file: `src/modules/{name}/{name}.route.ts`
2. Create service file: `src/modules/{name}/{name}.service.ts`  
3. Create schema file: `src/modules/{name}/{name}.schema.ts`
4. Register route in `src/index.ts`
5. Add tests in `__tests__/{name}/`

# Template for route:
[Include standard route template]

# Checklist:
- [ ] Auth guard added
- [ ] organizationId filtering
- [ ] Audit logging
- [ ] OpenAPI docs
```

**Our Standard Commands**:
- `/new-endpoint` - Create new API endpoint
- `/review-commit-push` - Review, commit, and push changes
- `/add-test` - Add tests for a module
- `/fix-lint` - Fix linting issues

---

### Move 7: Promote Recurring Roles into Subagents

**Concept**: Create specialized "agents" for specific tasks that run independently.

**Subagent Examples**:

**Verification Subagent**:
```markdown
---
name: verify-app
description: Runs the app, checks key flows, reports issues
---

Verify the app changes using:
1. `bun run check:lint` - Linting passes
2. `bun run check:type` - Types correct
3. `bun run test` - Tests pass

Report failures with exact error output.
```

**Code Review Subagent**:
```markdown
---
name: review-code
description: Reviews code for quality and security
---

Review the changes for:
1. Security issues (auth, tenant isolation)
2. Performance problems (N+1, unnecessary fetches)
3. Style violations (our conventions)
4. Missing tests

Provide specific feedback with line numbers.
```

---

### Move 8: Use Hooks for Deterministic Actions

**Concept**: Automate actions that should happen every time (like formatting after edit).

**Hook Configuration Example**:
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "bun run format" }
        ]
      }
    ]
  }
}
```

**Common Hooks**:
- **Post-Edit**: Run formatter
- **Pre-Commit**: Run linter
- **Post-Test**: Generate coverage report

---

### Move 9: Pre-Allow Safe Tools, Don't YOLO

**Concept**: Instead of skipping all permissions, explicitly allow only safe operations.

**Safe Operations** (can auto-approve):
- Read files
- Run formatters/linters
- Run tests
- Git status/diff

**Unsafe Operations** (require approval):
- Write/delete files
- Git commit/push
- Install packages
- Run arbitrary commands
- External API calls

**Configuration**:
```json
{
  "permissions": {
    "allow": [
      "Read(*)",
      "Bash(bun run format)",
      "Bash(bun run lint:*)",
      "Bash(git status)",
      "Bash(git diff)"
    ]
  }
}
```

---

### Move 10: Save and Restore Context

**Concept**: Preserve progress for long tasks so you don't lose context.

**Methods**:
1. **Checkpoints**: Save conversation state
2. **Summary Files**: Write progress to a file
3. **Git Branches**: Commit work-in-progress frequently

**Example Progress File**:
```markdown
# Task: Add Team Management API

## Completed
- [x] Created team.route.ts
- [x] Created team.service.ts
- [x] Added CRUD operations

## In Progress
- [ ] Adding authorization (admin only)

## Next Steps
- [ ] Add tests
- [ ] Update AGENTS.md
```

---

### Move 11: Use MCP for External Data

**Concept**: Model Context Protocol (MCP) connects AI to external tools and data sources.

**Useful MCP Servers**:
- **Context7**: Documentation lookup
- **Tavily**: Web search
- **Perplexity**: Research queries
- **Sequential Thinking**: Complex problem solving

**When to Use**:
- Need up-to-date documentation
- Researching best practices
- Debugging unfamiliar errors
- Exploring new technologies

---

### Move 12: Ground Work in Verification

**Concept**: AI output quality jumps when it can verify its work.

**Verification Ladder**:
1. **Single command**: `bun run test --filter X`
2. **Test suite**: `bun run test`
3. **Type check**: `bun run check:type`
4. **Lint check**: `bun run check:lint`
5. **Manual review**: Check in browser

**Example Workflow**:
```
1. AI writes code
2. AI runs tests → sees failure
3. AI fixes code
4. AI runs tests → passes
5. AI runs lint → fixes issues
6. AI commits
```

**Key Insight**: Provide AI with verification commands upfront.

---

### Move 13: Share Team Skills and Conventions

**Concept**: Separate team-critical conventions (shared) from personal preferences (local).

**Team Shared** (in git):
- `AGENTS.md` - Project conventions
- `.windsurf/workflows/` - Team workflows
- `biome.json` - Formatting rules

**Personal** (local):
- Editor preferences
- Custom shortcuts
- Personal workflows

---

## Our SDLC Workflow

### Phase 1: Requirements

Before starting any task, create a requirement spec (see `REQUIREMENT_SPEC_TEMPLATE.md`).

**Requirement Prompt Template**:
```
## Task
[One sentence description]

## Context
[Why this is needed, background information]

## Acceptance Criteria
- [ ] Criterion 1
- [ ] Criterion 2

## Technical Constraints
- Must work with [existing system]
- Must maintain [compatibility]

## Out of Scope
- [What this task does NOT include]
```

### Phase 2: Planning

Use Plan Mode to create implementation plan:

```
Given this requirement:
[paste requirement]

Create an implementation plan:
1. List files to create/modify
2. Outline the approach
3. Identify risks or questions
4. Estimate complexity (S/M/L)

Do not write code yet.
```

### Phase 3: Review Plan

Review AI's plan for:
- [ ] Correct understanding of requirements
- [ ] Appropriate file structure
- [ ] Security considerations (auth, tenant isolation)
- [ ] Test coverage plan
- [ ] No over-engineering

### Phase 4: Implementation

Switch to execution mode:
- AI writes code following the plan
- Verify each step with tests/lint
- Commit logical chunks

### Phase 5: Verification

Run verification checklist:
```bash
# TypeScript services
bun run check:lint
bun run check:type
bun run test

# Python services
ruff check .
mypy .
pytest
```

### Phase 6: Code Review

Before merging:
1. Self-review the diff
2. Run `/review-commit-push` workflow
3. Get team review if needed

---

## Common AI Prompting Patterns

### Pattern 1: Grounding in Codebase

```
Look at our existing pattern in [file path].
Following that same pattern, implement [new feature].
```

### Pattern 2: Incremental Development

```
Let's implement this in steps:
1. First, just create the schema
2. Then add the service functions
3. Then add the route
4. Finally add tests

Start with step 1.
```

### Pattern 3: Error Recovery

```
I got this error:
[paste error]

Looking at [relevant file], fix the issue.
Explain what caused it before fixing.
```

### Pattern 4: Refactoring

```
Refactor [file/function] to:
1. [Specific improvement]
2. [Another improvement]

Keep the same behavior. Run tests after.
```

---

## Multi-Tab Strategy

For complex features, use multiple tabs:

| Tab | Purpose | Model |
|-----|---------|-------|
| 1 | Main implementation | Claude |
| 2 | Tests | Claude |
| 3 | Documentation | Claude |
| 4 | Research/debugging | Web UI |

**Rules**:
- Each tab has one clear purpose
- Don't mix concerns
- Sync via git commits
- Use numbered tabs for tracking

---

## Day 1 Checklist

New team members should on Day 1:

- [ ] Read this document completely
- [ ] Set up Windsurf with our workspace
- [ ] Review `AGENTS.md` in each service
- [ ] Practice the 13 moves with a sample task
- [ ] Complete the requirement spec exercise
- [ ] Run through the SDLC workflow once
- [ ] Ask questions!

---

*Master these concepts before Gate 1 Interview*
