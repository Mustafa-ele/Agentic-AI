# Aspect 2: Code Literacy (v2)

> **Goal**: Develop the ability to **read and understand AI-generated code**. This is critical for reviewing AI outputs and contributing effectively.

---

## How to Use This Document

1. **For each framework/package**, use the Learning Prompt to have AI teach you the basics
2. **Then use the Code Reading Prompt** to have AI generate code for you to read and explain
3. **Practice explaining the code** - this builds real understanding
4. **Complete the Diff Review Exercises** to practice code review skills

**Key Principle**: AI generates code → You read and explain it → AI evaluates your understanding

---

## Learning Flow

```
1. Concept Learning (from LEARNING_PATHWAY)
   ↓
2. AI Teaches Framework Basics (Learning Prompt)
   ↓
3. AI Generates Code (Code Reading Prompt)
   ↓
4. You Explain the Code Back to AI
   ↓
5. AI Provides Feedback on Your Understanding
   ↓
6. Repeat with More Complex Examples
```

---

# Part 1: Code Reading Exercises

## 1.1 TypeScript / Elysia Code Reading

### Learning Prompt
```
You are my learning coach for the AI Agentic Platform codebase.

**Current Topic:** Reading TypeScript/Elysia Route Code
**Phase:** Phase 1
**Track:** Backend

Teach me the essential patterns I need to recognize when reading Elysia route files:
1. Route definition with prefix and tags
2. Authentication guards
3. Zod validation on body/params/query
4. Response patterns (data vs status())
5. Organization scoping (organizationId checks)

Keep it concise - I need to be able to recognize these patterns when reading code.

---

**Before we finish:** If any terms were unclear, please ask me to explain them.
```

### Code Reading Prompt
```
You are my code literacy coach.

**Task:** Generate an Elysia route file for a "project" resource (CRUD operations) following our platform patterns. Then ask me to explain specific parts of the code.

**Requirements for the generated code:**
- Use betterAuth plugin with guard
- Include Zod schemas for create/update
- Filter all queries by organizationId
- Use proper status() for errors
- Include at least GET all, GET one, POST, PUT, DELETE

After generating the code, ask me these questions:
1. "What does `.guard({ auth: true })` do?"
2. "Why is there an `if (organizationId == null) return status(403)` check?"
3. "What happens if the body doesn't match the Zod schema?"
4. "How does the route ensure users can only access their own organization's data?"

Evaluate my answers and provide feedback.
```

### Diff Review Prompt
```
You are my code review coach.

**Task:** Show me a git diff of changes to an Elysia route file. The diff should include:
- One security issue (missing organizationId check)
- One good change (adding proper validation)
- One style issue (using console.log instead of logger)

Present the diff and ask me to:
1. Identify the security issue
2. Explain why the validation change is good
3. Spot the style violation

Then evaluate my code review skills.
```

---

## 1.2 Drizzle ORM Code Reading

### Learning Prompt
```
You are my learning coach for the AI Agentic Platform codebase.

**Current Topic:** Reading Drizzle ORM Code
**Phase:** Phase 1
**Track:** Backend

Teach me the essential patterns I need to recognize when reading Drizzle code:
1. Schema definitions (tables, columns, relations)
2. Query patterns (findMany, findFirst)
3. Insert and update patterns
4. Where clause with eq(), and()
5. Column selection for performance

Keep it concise - I need to be able to recognize these patterns when reading code.

---

**Before we finish:** If any terms were unclear, please ask me to explain them.
```

### Code Reading Prompt
```
You are my code literacy coach.

**Task:** Generate a Drizzle service file for managing "tasks" with these operations:
- Get all tasks for an organization
- Get task by ID (with organization check)
- Create task
- Update task
- Delete task

After generating the code, ask me:
1. "What does `eq(task.organizationId, organizationId)` ensure?"
2. "Why do we use `.returning()` after insert/update?"
3. "What's the purpose of selecting specific columns?"
4. "What does `and()` do in the where clause?"

Evaluate my answers and provide feedback.
```

---

## 1.3 React / Next.js Code Reading

### Learning Prompt
```
You are my learning coach for the AI Agentic Platform codebase.

**Current Topic:** Reading React/Next.js Code
**Phase:** Phase 1
**Track:** Frontend

Teach me the essential patterns I need to recognize when reading React code:
1. "use client" directive and when it's needed
2. useState and useEffect patterns
3. Props and TypeScript interfaces
4. Conditional rendering
5. Event handlers

Keep it concise - I need to be able to recognize these patterns when reading code.

---

**Before we finish:** If any terms were unclear, please ask me to explain them.
```

### Code Reading Prompt
```
You are my code literacy coach.

**Task:** Generate a React component for a "TaskList" that:
- Fetches tasks from an API on mount
- Shows loading state
- Handles errors
- Renders a list of tasks
- Has a delete button for each task

After generating the code, ask me:
1. "Why is 'use client' at the top?"
2. "What does the empty array `[]` in useEffect mean?"
3. "How does the loading state work?"
4. "What happens if the fetch fails?"

Evaluate my answers and provide feedback.
```

### Diff Review Prompt
```
You are my code review coach.

**Task:** Show me a git diff of changes to a React component. The diff should include:
- One potential bug (missing dependency in useEffect)
- One improvement (adding loading state)
- One React anti-pattern (mutating state directly)

Present the diff and ask me to identify and explain each issue.
```

---

## 1.4 Zustand Store Code Reading

### Learning Prompt
```
You are my learning coach for the AI Agentic Platform codebase.

**Current Topic:** Reading Zustand Store Code
**Phase:** Phase 1
**Track:** Frontend

Teach me the essential patterns I need to recognize when reading Zustand stores:
1. Store creation with create()
2. State interface definition
3. Actions that update state with set()
4. Async actions for API calls
5. Using the store in components

Keep it concise - I need to be able to recognize these patterns when reading code.

---

**Before we finish:** If any terms were unclear, please ask me to explain them.
```

### Code Reading Prompt
```
You are my code literacy coach.

**Task:** Generate a Zustand store for managing "notifications" with:
- State: list of notifications, isLoading, error
- Actions: fetchNotifications, markAsRead, clearAll

After generating the code, ask me:
1. "How does `set()` update the state?"
2. "Why is the async action inside the store?"
3. "How would you use this store in a component?"
4. "What happens if fetchNotifications is called while already loading?"

Evaluate my answers and provide feedback.
```

---

## 1.5 FastAPI Code Reading

### Learning Prompt
```
You are my learning coach for the AI Agentic Platform codebase.

**Current Topic:** Reading FastAPI Code
**Phase:** Phase 1
**Track:** Python

Teach me the essential patterns I need to recognize when reading FastAPI code:
1. Route decorators (@app.post, @app.get)
2. Pydantic models for request/response
3. Async endpoint functions
4. HTTPException for errors
5. StreamingResponse for SSE

Keep it concise - I need to be able to recognize these patterns when reading code.

---

**Before we finish:** If any terms were unclear, please ask me to explain them.
```

### Code Reading Prompt
```
You are my code literacy coach.

**Task:** Generate a FastAPI endpoint that:
- Accepts a chat message request (Pydantic model)
- Validates the input
- Streams a response using SSE
- Handles errors appropriately

After generating the code, ask me:
1. "What does `async def` tell you about this function?"
2. "How does Pydantic validate the request?"
3. "What does `yield` do in the streaming function?"
4. "Why is `media_type='text/event-stream'` important?"

Evaluate my answers and provide feedback.
```

---

## 1.6 LangChain Code Reading

### Learning Prompt
```
You are my learning coach for the AI Agentic Platform codebase.

**Current Topic:** Reading LangChain Code
**Phase:** Phase 1
**Track:** Python

Teach me the essential patterns I need to recognize when reading LangChain code:
1. Chat model instantiation (ChatOpenAI, ChatAnthropic)
2. Prompt templates
3. Chain composition with | operator
4. Message types (HumanMessage, AIMessage)
5. Streaming with astream()

Keep it concise - I need to be able to recognize these patterns when reading code.

---

**Before we finish:** If any terms were unclear, please ask me to explain them.
```

### Code Reading Prompt
```
You are my code literacy coach.

**Task:** Generate a LangChain agent that:
- Creates a chat model based on provider
- Builds a prompt from chat history
- Streams the response
- Handles multiple providers (OpenAI, Anthropic)

After generating the code, ask me:
1. "What does the `|` operator do between prompt and llm?"
2. "How are chat history messages constructed?"
3. "What does `async for chunk in chain.astream()` do?"
4. "How would you add a new provider?"

Evaluate my answers and provide feedback.
```

---

# Part 2: Progressive Code Reading Challenges

## Challenge Level 1: Single File Understanding

Use this prompt template for any file in the codebase:

```
You are my code literacy coach.

I'm going to paste code from our codebase. Your job is:
1. Ask me to explain what the code does at a high level
2. Then ask 3-4 specific questions about particular lines
3. Evaluate my understanding and provide feedback

Here's the code:
[PASTE CODE HERE]

Start by asking me to explain the overall purpose.
```

## Challenge Level 2: Cross-File Understanding

```
You are my code literacy coach.

I'll describe a feature that spans multiple files. Ask me to:
1. Trace the data flow from frontend to backend
2. Identify where validation happens
3. Explain how errors propagate

Feature: Creating a new bot
- Frontend: Bot creation form → API call
- Backend: Route validates → Service creates → Database stores

Ask me questions about each step of this flow.
```

## Challenge Level 3: Diff Review Challenge

```
You are my code review coach.

Generate a realistic git diff that includes:
- 3 files changed
- Mix of good and problematic changes
- At least one security issue
- At least one performance issue
- At least one code style issue

Present the diff and ask me to:
1. Identify all issues
2. Explain why each is problematic
3. Suggest fixes

This simulates real code review work.
```

---

# Part 3: Framework-Specific Deep Dives

## 3.1 Custom Hooks Deep Dive

```
You are my code literacy coach.

Generate a custom React hook called `useDocumentUpload` that:
- Manages file selection
- Handles upload progress
- Reports success/error
- Supports cancellation

After generating, walk me through:
1. Why is this logic in a hook instead of a component?
2. How is cleanup handled?
3. What would break if we didn't use useCallback?
4. How would we test this hook?
```

## 3.2 LangGraph Workflow Deep Dive

```
You are my code literacy coach.

Generate a LangGraph workflow for a "document summarization" agent that:
- Extracts key points (node 1)
- Generates summary (node 2)
- Validates quality (node 3, may loop back)

After generating, ask me:
1. How does state flow between nodes?
2. What triggers the conditional edge?
3. How would you add error handling?
4. How could you add checkpointing?
```

## 3.3 SSE Streaming Deep Dive

```
You are my code literacy coach.

Generate both server-side (FastAPI) and client-side (React) code for:
- Server: Streams AI response chunks via SSE
- Client: Consumes stream and updates UI progressively

After generating, ask me:
1. How are events formatted on the server?
2. How does the client parse the stream?
3. What happens if the connection drops?
4. How would you add a "stop generating" feature?
```

---

# Part 4: Code Review Checklist

When reviewing any code (AI-generated or human-written), check:

## Security
- [ ] All database queries filter by `organizationId`
- [ ] Authentication is required where needed
- [ ] Role checks for admin-only operations
- [ ] No hardcoded secrets or API keys
- [ ] Input validation on all user data

## Code Quality
- [ ] Follows existing patterns in codebase
- [ ] Proper error handling
- [ ] No `console.log` (use logger)
- [ ] TypeScript types are specific (no `any`)
- [ ] Async code handles errors properly

## Performance
- [ ] Database queries select only needed columns
- [ ] No N+1 queries
- [ ] Appropriate use of caching
- [ ] Parallel operations where possible

## Style
- [ ] Naming follows conventions (camelCase code, snake_case API)
- [ ] No commented-out code
- [ ] Functions are focused (single responsibility)
- [ ] Appropriate file organization

---

# Part 5: Daily Practice Routine

## 15-Minute Daily Practice

1. **Pick a file** from the codebase you haven't read before (5 min)
2. **Explain it** to yourself or AI (5 min)
3. **Identify one thing** you didn't understand and learn it (5 min)

## Weekly Code Review Practice

1. **Review a recent PR** (or ask AI to generate a diff)
2. **Write review comments** as if you're the reviewer
3. **Compare your review** with the actual review (if available)

---

*Use these prompts with Claude, ChatGPT, or any AI assistant to build code literacy*
