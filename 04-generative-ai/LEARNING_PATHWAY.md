# Generative AI Course - Learning Pathway

> **Goal**: Understand the Generative AI concepts and patterns used in our platform's Conversational and Non-Conversational services, so you can contribute to AI-powered features confidently.

---

## Prerequisites

Before starting this course, you should have completed:
- **01-concepts** Phase 1 (core platform concepts)
- **02-code-literacy** (ability to read and explain code)
- Python basics, async/await, FastAPI fundamentals

---

## How This Course Works

Each module follows a **Learn → Build → Prove** cycle:

```
┌──────────────────────────────────────────────────────────┐
│  1. LEARN                                                │
│     Read the key concepts table and code examples        │
│     Paste the Learning Prompt into an AI chat            │
│     Follow the guided interactive lesson                 │
├──────────────────────────────────────────────────────────┤
│  2. BUILD                                                │
│     Complete the Mini Project for the module             │
│     Starter code with TODOs is provided                  │
│     Apply what you just learned hands-on                 │
├──────────────────────────────────────────────────────────┤
│  3. PROVE                                                │
│     Paste the Evaluation Prompt into an AI chat          │
│     Answer 4-5 questions (one at a time)                 │
│     Get your assessment before moving on                 │
│                                                          │
│     ✅ Ready to proceed → Move to next module            │
│     ⚠️ Review recommended → Revisit specific areas      │
│     ❌ More study needed → Re-study before continuing    │
└──────────────────────────────────────────────────────────┘
```

---

## Course Map

```
Module 1: LLM Fundamentals (4 hrs)
│  Tokens, Temperature, Context Window, Streaming, Providers, Prompt Engineering
│  Mini Project: Token Cost Comparison Report
│
├──▶ Module 2: LangChain Core (5 hrs)
│  Chat Models, Prompt Templates, LCEL Chains, Memory
│  Mini Project: Multi-Persona Chatbot
│
├──▶ Module 3: RAG & Vector Search (4 hrs)
│  Embeddings, Chunking, Retrieval, Weaviate, Context Building
│  Mini Project: FAQ Bot with In-Memory RAG
│
├──▶ Module 4: LangGraph Workflows (5 hrs)
│  StateGraph, Nodes, Edges, Conditional Routing, Structured Output, HITL
│  Mini Project: Support Ticket Router
│
└──▶ Module 5: Platform Patterns (4 hrs)
   BaseBot Architecture, SSE Streaming, PII Detection, Multi-Provider
   Mini Project: Trace a Request End-to-End
```

**Total time**: ~20-25 hours (including mini projects and evaluations)

---

## Step-by-Step Guide

### Module 1: LLM Fundamentals (~4 hours)

**What you'll learn**: How LLMs process text, why token costs matter, how to pick the right model and temperature, and how streaming works.

| Step | What to do | Time |
|------|-----------|------|
| 1 | Read section 1.1 key concepts table | 10 min |
| 2 | Paste the **Learning Prompt** (section 1.1) into an AI chat and complete the lesson | 45 min |
| 3 | Read the **Code Reading Exercise** — trace through `calculate_cost()` in our codebase | 20 min |
| 4 | Read sections 1.2 (Providers) and 1.3 (Prompt Engineering) | 30 min |
| 5 | Complete the **Practice** in 1.3 — write a system prompt using the XML scaffold | 30 min |
| 6 | Build the **Mini Project**: Token Cost Comparison Report | 45 min |
| 7 | Paste the **Evaluation Prompt** and complete the assessment | 20 min |

**Before moving on**: You should be able to estimate token costs, choose temperature for different tasks, and explain when streaming matters.

---

### Module 2: LangChain Core (~5 hours)

**What you'll learn**: How to use LangChain chat models, build prompt templates, chain components with LCEL, and manage conversation memory.

| Step | What to do | Time |
|------|-----------|------|
| 1 | Read section 2.1 code examples (invoke, stream, astream) | 15 min |
| 2 | Paste the **Learning Prompt** (section 2.1) into an AI chat | 45 min |
| 3 | Read section 2.2 (Prompt Templates) — study both methods and our Jinja2 pattern | 30 min |
| 4 | Read section 2.3 (LCEL) — understand the pipe operator and chain patterns | 30 min |
| 5 | Read section 2.4 (Memory) — trace through `get_session_history()` | 20 min |
| 6 | Build the **Mini Project**: Multi-Persona Chatbot | 60 min |
| 7 | Paste the **Evaluation Prompt** and complete the assessment | 20 min |

**Before moving on**: You should be able to build an LCEL chain from prompt to output, explain message types, and use `RunnableWithMessageHistory`.

---

### Module 3: RAG & Vector Search (~4 hours)

**What you'll learn**: How RAG grounds LLM answers in real documents, how embeddings and vector search work, and how our platform uses Weaviate.

| Step | What to do | Time |
|------|-----------|------|
| 1 | Read section 3.1 (RAG Overview) — understand the pipeline diagram | 10 min |
| 2 | Paste the **Learning Prompt** (section 3.1) into an AI chat | 45 min |
| 3 | Read section 3.2 (Weaviate) — trace the retriever setup in our codebase | 30 min |
| 4 | Read section 3.3 (Context Building) — trace through `_stream_rag()` | 30 min |
| 5 | Build the **Mini Project**: FAQ Bot with In-Memory RAG | 60 min |
| 6 | Paste the **Evaluation Prompt** and complete the assessment | 20 min |

**Before moving on**: You should be able to explain the full RAG pipeline, why chunking matters, and when RAG is the right approach vs other techniques.

---

### Module 4: LangGraph Workflows (~5 hours)

**What you'll learn**: How to build stateful, multi-step AI workflows with conditional routing, structured output, and human-in-the-loop patterns.

| Step | What to do | Time |
|------|-----------|------|
| 1 | Read section 4.1 (LangGraph Basics) — understand the concepts table | 10 min |
| 2 | Paste the **Learning Prompt** (section 4.1) into an AI chat | 45 min |
| 3 | Read section 4.2 (StateGraph Pattern) — study state, nodes, and graph building | 30 min |
| 4 | Read section 4.3 (Conditional Routing) — trace through the DG workflow in our codebase | 30 min |
| 5 | Read section 4.4 (Structured Output) — understand Pydantic + `with_structured_output` | 20 min |
| 6 | Read section 4.5 (HITL) — understand the interrupt pattern | 20 min |
| 7 | Build the **Mini Project**: Support Ticket Router | 60 min |
| 8 | Paste the **Evaluation Prompt** and complete the assessment | 20 min |

**Before moving on**: You should be able to design a LangGraph workflow for a given scenario, define state, and choose between sequential and conditional edges.

---

### Module 5: Platform Patterns (~4 hours)

**What you'll learn**: How our platform's BaseBot, SSE streaming, PII detection, and multi-provider selection work together in production.

| Step | What to do | Time |
|------|-----------|------|
| 1 | Read section 5.1 (BaseBot Architecture) — study the class hierarchy and key methods | 30 min |
| 2 | Read section 5.2 (SSE Streaming) — understand the event types and format | 20 min |
| 3 | Read section 5.3 (PII Detection) — trace the parallel detection pattern | 20 min |
| 4 | Read section 5.4 (Multi-Provider) — understand reasoning mode and temperature handling | 20 min |
| 5 | Complete the **Mini Project**: Trace a Request End-to-End (fill in the trace doc) | 45 min |
| 6 | Complete the **Code Literacy Exercises** (exercises 1-3) | 60 min |

**Before moving on**: You should be able to trace a user message through the entire system — from API entry to SSE response — and explain what happens at each step.

---

## After the Course

Once you've completed all 5 modules:

1. **Review the Checkpoints** at the bottom of `GENERATIVE_AI_COURSE.md` — tick off everything you're confident about
2. **Try the Practice Projects** (at the end of the course file) — these are larger capstone-style projects that combine concepts across modules
3. **Start contributing** to the Conversational or Non-Conversational service with guidance from your team

---

## Tips for Success

**Use AI as your tutor, not your answer sheet.** The learning and evaluation prompts are designed for interactive conversation. Don't just read the AI's output — engage with it, answer its questions, and ask follow-ups when something isn't clear.

**Don't skip the mini projects.** Reading code examples teaches you recognition. Writing code teaches you recall. The mini projects are where concepts click.

**Be honest with the evaluation prompts.** If you get "Review recommended", go back. It's faster to solidify Module 2 now than to struggle in Module 4 because you skipped a foundation.

**Open the actual codebase.** The Code Reading sections reference real files in our platform. Open them side by side. Seeing concepts in production code is different from seeing them in tutorials.

**Go in order.** The modules build on each other. Module 3 (RAG) uses concepts from Module 2 (chains). Module 4 (LangGraph) uses concepts from Module 2 (structured output) and Module 3 (retrieval). Module 5 ties everything together.

---

## Quick Reference

| Resource | Location |
|----------|----------|
| Course content | `04-generative-ai/GENERATIVE_AI_COURSE.md` |
| This pathway | `04-generative-ai/LEARNING_PATHWAY.md` |
| Learning prompt template | `LEARNING_PROMPT_TEMPLATE.md` |
| Overall learning flow | `LEARNING_FLOW.md` |

---

*Start with Module 1, Section 1.1. Good luck!*
