# Python Track Learning Path

> **For**: Learners primarily working on Python services (Conversational, Non-Conversational, Vectorization, Redis Queuing)

---

## Track Overview

| Attribute | Value |
|-----------|-------|
| **Primary Language** | Python 3.11+ |
| **Framework** | FastAPI |
| **AI/LLM** | LangChain, LangGraph |
| **Validation** | Pydantic |
| **Async** | asyncio, httpx |
| **Total Time** | ~14-18 hours |

---

## Services Overview

| Service | Purpose | Key Technologies |
|---------|---------|------------------|
| **Conversational** | Chat agents with RAG | FastAPI, LangChain, SSE |
| **Non-Conversational** | Workflow agents | FastAPI, LangGraph, Playwright |
| **Vectorization** | Document processing | FastAPI, Unstructured, Weaviate |
| **Redis Queuing** | Job queue management | FastAPI, Redis Streams |

---

## Learning Order

### Step 1: Common Concepts (Required - ~6 hours)

Complete these from the main LEARNING_PATHWAY before starting Python-specific concepts:

| # | Concept | Time | Priority |
|---|---------|------|----------|
| 1 | Microservices Architecture | 45 min | Must |
| 2 | Multi-Tenancy | 45 min | Must |
| 3 | Event-Driven Architecture | 45 min | Must |
| 4 | API Design (RESTful) | 30 min | Must |
| 7 | Async Programming | 45 min | Must |
| 8 | Streaming (SSE) | 30 min | Must |

### Step 2: Python Phase 1 (Core - ~6 hours)

| # | Concept | Time | File Reference |
|---|---------|------|----------------|
| 21 | FastAPI Framework | 45 min | src/main.py |
| 22 | Pydantic | 30 min | src/model/*.py |
| 23 | LangChain & LangGraph | 60 min | src/agents/*.py |
| 24 | Async Python | 45 min | All async functions |

### Step 3: Python Phase 2 (Deeper - ~6 hours)

| # | Concept | Time | When to Learn |
|---|---------|------|---------------|
| 13 | Vector Databases & RAG | 60 min | Before vectorization work |
| 14 | LLM Integration | 60 min | Before LLM work |
| 15 | Queue-Based Job Processing | 45 min | Before queue work |
| 10 | Error Handling & Logging | 30 min | Before error handling |
| 11 | Testing Strategies | 60 min | Before writing tests |

---

## Key Files to Study

### Conversational Service
```
conversational-service/
├── src/
│   ├── main.py              # FastAPI app, endpoints
│   ├── agents/
│   │   ├── simple_agent.py  # Basic chat agent
│   │   └── rag_agent.py     # RAG-enabled agent
│   ├── model/
│   │   ├── request.py       # Pydantic request models
│   │   └── response.py      # Pydantic response models
│   └── lib/
│       └── llm_client.py    # LLM provider clients
└── tests/
```

### Non-Conversational Service
```
non-conversational-service/
├── src/
│   ├── main.py              # FastAPI app
│   ├── agents/
│   │   └── workflow_agent.py # LangGraph workflow
│   └── tools/
│       └── web_scraper.py   # Playwright tools
└── tests/
```

### Vectorization Service
```
vectorization-service/
├── src/
│   ├── main.py              # FastAPI app
│   ├── chunking/            # Document chunking
│   ├── embedding/           # Embedding generation
│   └── weaviate/            # Vector DB operations
└── tests/
```

---

## Python-Specific Patterns

### Pattern 1: FastAPI Endpoint

```python
# src/main.py
from fastapi import FastAPI, HTTPException
from fastapi.responses import StreamingResponse
from pydantic import BaseModel

app = FastAPI()

class ChatRequest(BaseModel):
    bot_id: str
    chat_id: str
    human_query: str
    model: str
    tenant_id: str

class ChatResponse(BaseModel):
    message_id: str
    content: str

@app.post("/ca/v1/message/user")
async def process_message(request: ChatRequest) -> StreamingResponse:
    """Process user message and stream response."""
    
    async def generate():
        async for chunk in process_chat(request):
            yield f"data: {chunk}\n\n"
    
    return StreamingResponse(
        generate(),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",
            "X-Accel-Buffering": "no",
        }
    )
```

### Pattern 2: Pydantic Models

```python
# src/model/request.py
from pydantic import BaseModel, Field
from typing import Optional, List

class MessageRequest(BaseModel):
    bot_id: str
    chat_id: str
    human_query: str = Field(min_length=1, max_length=10000)
    model: str
    tenant_id: str
    user_id: str
    
    # Optional fields
    chat_history: Optional[List[dict]] = None
    documents: Optional[List[dict]] = None
    skip_pii_check: bool = False
    
    class Config:
        extra = "forbid"  # Reject unknown fields
```

### Pattern 3: LangChain Agent

```python
# src/agents/simple_agent.py
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, AIMessage
from langchain_core.prompts import ChatPromptTemplate

async def create_chat_agent(model: str, provider: str):
    """Create a simple chat agent."""
    
    if provider == "openai":
        llm = ChatOpenAI(model=model, streaming=True)
    elif provider == "anthropic":
        from langchain_anthropic import ChatAnthropic
        llm = ChatAnthropic(model=model, streaming=True)
    
    return llm

async def process_message(
    llm,
    query: str,
    chat_history: list[dict],
    system_prompt: str = "You are a helpful assistant."
):
    """Process a message and yield streaming response."""
    
    messages = [("system", system_prompt)]
    
    for msg in chat_history:
        role = "human" if msg["role"] == "user" else "assistant"
        messages.append((role, msg["content"]))
    
    messages.append(("human", query))
    
    prompt = ChatPromptTemplate.from_messages(messages)
    chain = prompt | llm
    
    async for chunk in chain.astream({}):
        if chunk.content:
            yield chunk.content
```

### Pattern 4: LangGraph Workflow

```python
# src/agents/workflow_agent.py
from langgraph.graph import StateGraph, END
from typing import TypedDict, Annotated
from operator import add

class WorkflowState(TypedDict):
    messages: Annotated[list, add]
    current_step: str
    results: dict

def create_workflow():
    """Create a multi-step workflow agent."""
    
    graph = StateGraph(WorkflowState)
    
    # Add nodes
    graph.add_node("analyze", analyze_step)
    graph.add_node("process", process_step)
    graph.add_node("summarize", summarize_step)
    
    # Add edges
    graph.set_entry_point("analyze")
    graph.add_edge("analyze", "process")
    graph.add_edge("process", "summarize")
    graph.add_edge("summarize", END)
    
    return graph.compile()

async def analyze_step(state: WorkflowState) -> WorkflowState:
    """First step: Analyze the input."""
    # Implementation
    return {"current_step": "analyze", "results": {...}}

async def process_step(state: WorkflowState) -> WorkflowState:
    """Second step: Process based on analysis."""
    # Implementation
    return {"current_step": "process", "results": {...}}

async def summarize_step(state: WorkflowState) -> WorkflowState:
    """Final step: Summarize results."""
    # Implementation
    return {"current_step": "summarize", "results": {...}}
```

### Pattern 5: Async Patterns

```python
import asyncio
from httpx import AsyncClient

async def fetch_multiple_sources(urls: list[str]) -> list[dict]:
    """Fetch multiple URLs in parallel."""
    
    async with AsyncClient() as client:
        tasks = [client.get(url) for url in urls]
        responses = await asyncio.gather(*tasks, return_exceptions=True)
        
        results = []
        for resp in responses:
            if isinstance(resp, Exception):
                results.append({"error": str(resp)})
            else:
                results.append(resp.json())
        
        return results

async def process_with_timeout(coro, timeout: float = 30.0):
    """Run coroutine with timeout."""
    try:
        return await asyncio.wait_for(coro, timeout=timeout)
    except asyncio.TimeoutError:
        raise HTTPException(status_code=504, detail="Request timeout")
```

---

## Code Reading Exercises

### Exercise 1: Read Conversational Service main.py
Open `conversational-service/src/main.py` and answer:
1. What endpoints are defined?
2. How is SSE streaming implemented?
3. How are different bot classes handled?
4. Where is error handling applied?

### Exercise 2: Read an Agent File
Open an agent file in `src/agents/` and answer:
1. What LangChain components are used?
2. How is streaming implemented?
3. How is the prompt constructed?
4. What error handling is present?

### Exercise 3: Read Pydantic Models
Open `src/model/request.py` and answer:
1. What validation is applied to fields?
2. How are optional fields defined?
3. What does `extra = "forbid"` do?

---

## Common Commands

```bash
# Development
uvicorn src.main:app --reload    # Start with hot reload

# Code Quality
ruff check .                      # Lint check
ruff format .                     # Auto-format
mypy .                           # Type check (if configured)

# Testing
pytest                           # Run tests
pytest -v                        # Verbose
pytest --cov=src                 # With coverage

# Dependencies
pip install -r requirements.txt  # Install deps
pip freeze > requirements.txt    # Update deps
```

---

## Checkpoints

After completing this track, you should be able to:

- [ ] Create a FastAPI endpoint with Pydantic validation
- [ ] Implement SSE streaming for AI responses
- [ ] Build a simple LangChain agent
- [ ] Understand LangGraph workflow structure
- [ ] Write async code with proper error handling
- [ ] Work with httpx for async HTTP requests
- [ ] Read and understand existing Python service code

---

*Reference the [Generic Learning Prompt Template](../LEARNING_PROMPT_TEMPLATE.md) for detailed prompts*
