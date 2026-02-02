# Learning Flow Overview

> **Purpose**: This document provides the overall learning flow and timeline for the intern training program.

---

## Program Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                    PHASE 1: FOUNDATION                          │
│                    (Weeks 1-2, ~15-20 hours)                    │
├─────────────────────────────────────────────────────────────────┤
│  Common Concepts (All Tracks)           │  Choose Your Track   │
│  • Microservices Architecture           │  ┌─────────────────┐ │
│  • Multi-Tenancy                        │  │ Frontend Track  │ │
│  • Event-Driven Architecture            │  │ Backend Track   │ │
│  • API Design (RESTful)                 │  │ Python Track    │ │
│  • Authentication & RBAC                │  └─────────────────┘ │
│  • Database Design & ORM                │                      │
│  • Async Programming                    │  Track-Specific:     │
│  • Streaming (SSE)                      │  +5-6 hours          │
└─────────────────────────────────────────────────────────────────┘
                              ↓
                     ✅ GATE 1 INTERVIEW
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    PHASE 2: CONTRIBUTION                        │
│                    (Weeks 3-4, ~10-15 hours)                    │
├─────────────────────────────────────────────────────────────────┤
│  Learn While Working:                                           │
│  • Caching Strategies         • Testing Strategies             │
│  • Error Handling & Logging   • Docker & Containerization      │
│  • Vector Databases & RAG     • LLM Integration                │
│  • Queue-Based Job Processing                                  │
│                                                                 │
│  Start Making Contributions:                                    │
│  • Small bug fixes                                             │
│  • Simple feature additions                                    │
│  • Code reviews with guidance                                  │
└─────────────────────────────────────────────────────────────────┘
                              ↓
                     ✅ GATE 2 ASSIGNMENT
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    PHASE 3: INDEPENDENCE                        │
│                    (Weeks 5+, ~5-10 hours)                      │
├─────────────────────────────────────────────────────────────────┤
│  Learn As Needed:                                               │
│  • Redis (deep dive)          • PostgreSQL (advanced)          │
│  • NATS JetStream             • Weaviate                       │
│  • MinIO (S3)                                                  │
│                                                                 │
│  Independent Work:                                              │
│  • Full feature implementation                                 │
│  • Code review ownership                                       │
│  • Mentoring newer team members                                │
└─────────────────────────────────────────────────────────────────┘
```

---

## Detailed Week-by-Week Plan

### Week 1: Foundation (Common Concepts)

| Day | Topics | Time | Materials |
|-----|--------|------|-----------|
| Day 1 | Microservices Architecture, Multi-Tenancy | 1.5 hrs | LEARNING_PATHWAY_V2.md |
| Day 2 | Event-Driven Architecture, API Design | 1.5 hrs | LEARNING_PATHWAY_V2.md |
| Day 3 | Authentication & RBAC, Database Design | 1.5 hrs | LEARNING_PATHWAY_V2.md |
| Day 4 | Async Programming, Streaming (SSE) | 1.5 hrs | LEARNING_PATHWAY_V2.md |
| Day 5 | Review + Code Literacy Practice | 2 hrs | CODE_LITERACY_V2.md |

**Week 1 Checkpoint**:
- [ ] Can explain microservices and why we use them
- [ ] Understands multi-tenancy and organizationId filtering
- [ ] Knows when to use events vs request-response
- [ ] Can describe RESTful API conventions

### Week 2: Track-Specific Concepts

**Choose your track and complete the relevant concepts:**

| Track | Concepts | Time | Materials |
|-------|----------|------|-----------|
| **Frontend** | React, Next.js, Zustand, Custom Hooks, Zod | 5-6 hrs | TRACK_FRONTEND.md |
| **Backend** | TypeScript, Elysia, Drizzle, Zod | 5-6 hrs | TRACK_BACKEND.md |
| **Python** | FastAPI, Pydantic, LangChain, Async Python | 6-7 hrs | TRACK_PYTHON.md |

| Day | Topics | Time | Materials |
|-----|--------|------|-----------|
| Day 1-2 | Track-specific Phase 1 concepts (first half) | 3 hrs | TRACK_*.md |
| Day 3-4 | Track-specific Phase 1 concepts (second half) | 3 hrs | TRACK_*.md |
| Day 5 | Code Reading Practice + AI-SDLC Introduction | 2 hrs | CODE_LITERACY_V2.md, AI_DRIVEN_SDLC.md |

**Week 2 Checkpoint**:
- [ ] Can read and explain code in your track's primary language
- [ ] Understands the main framework patterns
- [ ] Has completed at least 3 Code Reading exercises
- [ ] Familiar with AI-Driven SDLC concepts

---

## Gate 1 Interview

**When**: End of Week 2

**Format**: Interview covering:
1. **Concept Understanding** (20 min)
   - Explain microservices architecture
   - Describe multi-tenancy approach
   - Walk through authentication flow

2. **Code Reading** (20 min)
   - Read a code snippet and explain what it does
   - Identify patterns and potential issues
   - Suggest improvements

3. **AI-SDLC Knowledge** (10 min)
   - Explain the 13 moves
   - Describe how to frame requirements
   - Demonstrate understanding of plan-then-execute workflow

**Pass Criteria**:
- Can explain core concepts with specific examples
- Can read and understand code in chosen track
- Understands AI-assisted development workflow

---

### Week 3-4: Phase 2 + First Contributions

| Week | Focus | Activities |
|------|-------|------------|
| Week 3 | Phase 2 concepts + Guided contributions | Learn while doing small tasks |
| Week 4 | Independent small contributions | Bug fixes, small features |

**Learn as you work**:
- Caching Strategies → When working on performance
- Error Handling & Logging → When debugging issues
- Testing Strategies → Before writing tests
- Docker → When deploying or debugging containers

---

## Gate 2 Assignment

**When**: End of Week 4

**Format**: Practical assignment
1. **Open Source Contribution** (suggested)
   - Contribute to an open-source project
   - Apply AI-SDLC workflow
   - Document your process

2. **Small Feature on Our Codebase**
   - Implement a small feature
   - Write tests
   - Get code review

**Pass Criteria**:
- Demonstrates ability to work independently
- Follows codebase patterns and conventions
- Uses AI tools effectively
- Code passes review

---

## How to Learn with AI

### Step 1: Concept Learning
```
1. Open LEARNING_PATHWAY_V2.md
2. Find the concept you're learning
3. Copy the Learning Prompt
4. Paste into ChatGPT/Claude
5. Follow the guided learning
6. Ask for clarification on any unclear terms
7. Check off items in the Success Criteria as you master them
```

### Step 2: Self-Evaluation (NEW)
```
1. After completing the learning prompt, review the Success Criteria
2. If you can check off all items confidently, proceed to evaluation
3. Copy the Evaluation Prompt for that concept
4. Paste into ChatGPT/Claude
5. Answer the questions honestly
6. Based on your assessment:
   - ✅ Ready to proceed → Move to next concept
   - ⚠️ Review recommended → Revisit specific areas
   - ❌ More study needed → Re-study the concept
```

### Step 3: Code Literacy Practice
```
1. Open CODE_LITERACY_V2.md
2. Find the relevant framework section
3. Use the Learning Prompt first
4. Then use the Code Reading Prompt
5. Explain the generated code back to AI
6. Get feedback on your understanding
```

### Step 4: Track-Specific Deep Dive
```
1. Open TRACK_*.md for your track
2. Study the patterns section
3. Complete the Code Reading Exercises
4. Reference actual codebase files mentioned
```

### Step 5: AI-SDLC Practice
```
1. Read AI_DRIVEN_SDLC.md
2. Practice the 13 moves
3. Use REQUIREMENT_SPEC_TEMPLATE.md for tasks
4. Follow the plan-then-execute workflow
```

---

## Learning Tips

### Going Up (Prerequisites) - ENCOURAGED ⬆️
If you encounter a term or concept you don't understand:
- **Ask AI to explain it** - This is encouraged!
- **Learn the foundation** before moving forward
- **Example**: "What is async?" before learning async/await

### Going Down (Advanced Topics) - GUIDED ⬇️
If you want to explore advanced topics:
- **Check the phase** - Is it in Phase 2 or 3?
- **Stay focused** - Complete current phase first
- **You can explore later** - But know it's out of scope now

### Staying On Track ➡️
- **Use time estimates** - Don't spend 2 hours on a 30-minute topic
- **Complete checkpoints** - Before moving to next section
- **Ask for help** - If stuck for more than 15 minutes

---

## Quick Reference: All Materials

| Material | Location | Purpose |
|----------|----------|---------|
| Learning Prompt Template | `training/LEARNING_PROMPT_TEMPLATE.md` | Standard prompt structure |
| Learning Pathway (v2) | `training/01-concepts/LEARNING_PATHWAY_V2.md` | All concepts with phases |
| Concepts Spreadsheet (v2) | `training/01-concepts/concepts_spreadsheet_v2.csv` | Tabular concept list |
| Frontend Track | `training/01-concepts/TRACK_FRONTEND.md` | Frontend-specific path |
| Backend Track | `training/01-concepts/TRACK_BACKEND.md` | Backend-specific path |
| Python Track | `training/01-concepts/TRACK_PYTHON.md` | Python-specific path |
| Code Literacy (v2) | `training/02-code-literacy/CODE_LITERACY_V2.md` | Code reading exercises |
| AI-Driven SDLC | `training/03-ai-sdlc/AI_DRIVEN_SDLC.md` | The 13 moves |
| Requirement Spec Template | `training/03-ai-sdlc/REQUIREMENT_SPEC_TEMPLATE.md` | Task specification |
| Workflows Guide | `training/03-ai-sdlc/WORKFLOWS_GUIDE.md` | Creating slash commands |

---

## Support

- **Questions about concepts**: Ask your AI assistant first
- **Questions about codebase**: Check AGENTS.md in each service
- **Questions about process**: Check this LEARNING_FLOW.md
- **Stuck on something**: Ask a team member

---

*Good luck with your learning journey!*
