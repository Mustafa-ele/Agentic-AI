# AI Agentic Platform - Intern Training Program

> **Purpose**: Comprehensive training materials for interns joining the AI Agentic Platform team.

## Training Structure

This training program is divided into **3 main aspects** with **2 gates** for assessment:

### Aspect 1: Learning Pathway - Concepts
Understanding the theoretical foundations grounded in our codebase.
- **Location**: `01-concepts/`
- **Deliverables**: Concept list with sub-concepts, descriptions, and learning prompts
- **Priority Levels**: P1 (immediate), P2 (immediate), P3 (learn on the job)

### Aspect 2: Code Literacy
Practical ability to read, understand, and review code and diffs.
- **Location**: `02-code-literacy/`
- **Deliverables**: Framework/package guides with learning prompts for code exercises

### Aspect 3: AI-Driven SDLC
Mastering AI-assisted development workflows using tools like Claude Code, Windsurf, etc.
- **Location**: `03-ai-sdlc/`
- **Deliverables**: AGENT.md patterns, workflows, spec templates, multi-tab strategies

---

## Assessment Gates

| Gate | Type | Description |
|------|------|-------------|
| **Gate 1** | Interview | After completing Aspects 1-3, interns go through an interview |
| **Gate 2** | Assignment | Practical assignment on open-source project, then small tasks on our codebase |

---

## Folder Structure

```
training/
├── README.md                          # This file
├── LEARNING_FLOW.md                   # Overall learning flow and timeline
├── LEARNING_PROMPT_TEMPLATE.md        # Generic template for all prompts
├── 01-concepts/
│   ├── LEARNING_PATHWAY.md            # Original 35 concepts
│   ├── LEARNING_PATHWAY_V2.md         # Enhanced with phases, times, scopes
│   ├── concepts_spreadsheet.csv       # Original spreadsheet
│   ├── concepts_spreadsheet_v2.csv    # Enhanced with Phase, Time columns
│   ├── TRACK_FRONTEND.md              # Frontend learning track
│   ├── TRACK_BACKEND.md               # Backend learning track
│   └── TRACK_PYTHON.md                # Python learning track
├── 02-code-literacy/
│   ├── CODE_LITERACY.md               # Original framework guides
│   ├── CODE_LITERACY_V2.md            # Enhanced with code reading exercises
│   └── frameworks_spreadsheet.csv     # Spreadsheet of all frameworks
└── 03-ai-sdlc/
    ├── AI_DRIVEN_SDLC.md              # The 13 moves + our workflow
    ├── REQUIREMENT_SPEC_TEMPLATE.md   # Template for all requirements
    ├── AGENTS_MD_GUIDE.md             # How to create/maintain AGENTS.md
    ├── WORKFLOWS_GUIDE.md             # Creating reusable workflows
    ├── MULTI_TAB_STRATEGY.md          # Parallel session management
    ├── QUICK_REFERENCE.md             # Printable quick reference card
    └── ai_sdlc_concepts.csv           # Spreadsheet of AI-SDLC concepts
```

---

## Quick Start

1. **Week 1-2**: Complete Aspect 1 (Concepts) - Focus on P1 items
2. **Week 2-3**: Complete Aspect 2 (Code Literacy) - Practice with learning prompts
3. **Week 3-4**: Complete Aspect 3 (AI-SDLC) - Master the workflow
4. **Week 4**: Gate 1 Interview
5. **Week 5-6**: Gate 2 Assignment

---

## Tech Stack Overview

| Layer | Technology | Service |
|-------|------------|---------|
| **Frontend** | Next.js 15, React 19, TailwindCSS, shadcn/ui, Zustand | Frontend |
| **API Gateway** | Elysia, Bun, TypeScript, Drizzle ORM | Main Service |
| **AI Services** | FastAPI, Python, LangChain, LangGraph | Conversational & Non-Conversational |
| **Queue** | Redis Streams, FastAPI | Redis Queuing Service |
| **Vector Store** | Weaviate, FastAPI | Vectorization Service |
| **Messaging** | NATS JetStream | Audit Trail Service |
| **Database** | PostgreSQL | All services |

---

*Last Updated: January 2026*
