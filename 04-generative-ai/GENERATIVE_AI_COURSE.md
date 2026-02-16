# Generative AI Course for AI Agentic Platform

> **For**: Interns working on the **Conversational Service** and **Non-Conversational Service**
> **Prerequisites**: Python basics, async/await, FastAPI fundamentals
> **Total Time**: ~20-25 hours

---

## Course Overview

This course covers the Generative AI concepts and patterns used in our platform's AI services:

| Service | Purpose | Key GenAI Components |
|---------|---------|---------------------|
| **Conversational Service** | Real-time chat with LLM | LangChain, Streaming, RAG, Multi-provider |
| **Non-Conversational Service** | Workflow automation | LangGraph, State Machines, Document Processing |

```
Course Structure:
┌─────────────────────────────────────────────────────────────┐
│  Module 1: LLM Fundamentals (4 hours)                       │
│  └── Tokens, Prompts, Models, Temperature, Streaming        │
├─────────────────────────────────────────────────────────────┤
│  Module 2: LangChain Core (5 hours)                         │
│  └── Chat Models, Prompts, LCEL, Chains, Memory             │
├─────────────────────────────────────────────────────────────┤
│  Module 3: RAG & Vector Search (4 hours)                    │
│  └── Embeddings, Chunking, Retrieval, Weaviate              │
├─────────────────────────────────────────────────────────────┤
│  Module 4: LangGraph Workflows (5 hours)                    │
│  └── StateGraph, Nodes, Edges, Conditional Routing          │
├─────────────────────────────────────────────────────────────┤
│  Module 5: Our Platform Patterns (4 hours)                  │
│  └── BaseBot, Streaming SSE, Multi-provider, HITL           │
└─────────────────────────────────────────────────────────────┘
```

---

# Module 1: LLM Fundamentals

**Time**: ~4 hours | **Phase**: 1 (Core)

## 1.1 How LLMs Work

### Key Concepts

| Concept | Description | Our Usage |
|---------|-------------|-----------|
| **Tokens** | Text units (words/subwords) that LLMs process | Affects cost and context limits |
| **Context Window** | Maximum tokens LLM can process at once | GPT-4: 128K, Claude: 200K |
| **Temperature** | Randomness in output (0=deterministic, 1=creative) | We use 0 for most tasks |
| **Streaming** | Token-by-token output instead of waiting for full response | Critical for chat UX |

### Learning Prompt
```
You are my GenAI learning coach.

Teach me these concepts with practical examples:
1. Tokenization - how text becomes tokens, why it matters for cost
2. Context window - what happens when you exceed it
3. Temperature - when to use 0 vs higher values
4. Top-p (nucleus sampling) - how it differs from temperature
5. Streaming - why token-by-token is better for UX

**Scope:**
- IN: Basic mechanics, practical implications for building AI-powered applications
- OUT: Transformer architecture internals, attention mechanisms, training

After explaining, ask me to calculate token cost for a sample conversation.

---

**Before we finish:** If any terms were unclear, ask me to explain them.
```

### Evaluation Prompt
```
You are my learning evaluator for Generative AI.

**Concept Being Evaluated:** LLM Fundamentals (Tokens, Temperature, Context Window, Streaming)

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to estimate token counts and calculate cost for a given conversation
2. My understanding of when to use temperature 0 vs higher values for different tasks
3. My ability to explain what happens when a conversation exceeds the context window
4. My understanding of why streaming improves user experience and when it's unnecessary

Include real-life scenario questions to test decision-making. For example:
- "You're building a chatbot for a bank that answers FAQs about account policies. What temperature would you set and why? What if the same chatbot also has a 'creative writing' mode for marketing emails?"
- "Your customer support bot handles conversations that can go 50+ messages long. The context window is 128K tokens. What strategies would you use to manage this, and at what point would you worry about cost?"

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. After all questions, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

Let's begin with Question 1.
```

### Code Reading Exercise: Token Cost Calculation

Our platform calculates costs in `@/ai-agentic-platform-conversational-service/src/agents/base.py`:

```python
def calculate_cost(self, metadata, model_data):
    input_tokens = metadata["input_tokens"]
    output_tokens = metadata["output_tokens"]
    
    input_token_cost = model_data.input_token_cost
    output_token_cost = model_data.output_token_cost
    
    cost = input_tokens * input_token_cost + output_tokens * output_token_cost
    return cost
```

**Questions:**
1. Why are input and output token costs different?
2. How would you estimate the cost of a 1000-word input with a 500-word response?
3. What strategies could reduce token costs?

---

## 1.2 LLM Providers

### Providers We Support

| Provider | Models | Strengths | Our Files |
|----------|--------|-----------|-----------|
| **OpenAI** | GPT-4o, GPT-4-turbo, o1 | General purpose, reasoning | `ChatOpenAI` |
| **Anthropic** | Claude 3.5 Sonnet | Long context, coding | `ChatAnthropic` |
| **Google** | Gemini 2.0 Flash/Pro | Vision, multimodal | `ChatGoogleGenerativeAI` |
| **DeepSeek** | DeepSeek Reasoner | Chain-of-thought reasoning | `ChatDeepSeek` |
| **Perplexity** | Sonar | Real-time web search | `ChatPerplexity` |

### Code Reading: Multi-Provider Initialization

From `@/ai-agentic-platform-conversational-service/src/agents/base.py:180-219`:

```python
if model_provider.lower() == "openai":
    llm = ChatOpenAI(
        temperature=temperature,
        streaming=True,
        model=model,
        stream_usage=True,
    )
elif model_provider.lower() == "deepseek":
    llm = ChatDeepSeek(
        temperature=temperature,
        streaming=True,
        model=model,
        api_base="https://api.deepseek.com",
    )
elif model_provider.lower() == "google":
    llm = ChatGoogleGenerativeAI(
        temperature=temperature,
        streaming=True,
        model=model,
        stream_usage=True,
    )
elif model_provider.lower() == "anthropic":
    llm = ChatAnthropic(
        temperature=temperature,
        streaming=True,
        model=model,
        stream_usage=True,
    )
```

**Questions:**
1. What parameters are common across all providers?
2. Why is `streaming=True` set for all providers?
3. How would you add a new provider (e.g., Mistral)?

---

## 1.3 Prompt Engineering Basics

### Prompt Types

| Type | Description | Example Use |
|------|-------------|-------------|
| **System Prompt** | Sets behavior, persona, constraints | "You are a helpful assistant..." |
| **User/Human Prompt** | The actual user input | Questions, requests |
| **Few-Shot Examples** | Input-output pairs for guidance | Classification, formatting |

### Our System Prompt Structure

From `@/ai-agentic-platform-conversational-service/src/framework/prompt/ChatSystemPrompt.jinja2`:

```xml
<{{assistant_name}}>
    <identity>
        <name>The assistant is {{assistant_name}} Assistant.</name>
        <context>The current date is {{currentDateTime}}.</context>
    </identity>

    <conversation_behavior>
        <engagement>The assistant can lead or drive the conversation...</engagement>
    </conversation_behavior>

    <content_guidelines>
        <security_restrictions>The assistant does not provide information 
        usable for making weapons or malicious software.</security_restrictions>
    </content_guidelines>
</{{assistant_name}}>
```

**Key Patterns:**
- XML-like structure for organization
- Jinja2 templating for dynamic values
- Clear sections for different aspects
- Security guardrails embedded

### Practice: Write a System Prompt

Write a system prompt for a "Code Review Assistant" using the XML structure and Jinja2 variables shown above.

Use these variable names and XML tags:

```xml
<{{assistant_name}}>
    <identity>
        <name>{{assistant_name}}</name>
        <role>Code Review Assistant</role>
    </identity>

    <review_guidelines>
        <!-- Add rules here -->
    </review_guidelines>

    <output_format>
        <!-- Define how findings should be structured -->
    </output_format>

    <restrictions>
        <!-- Add boundaries here -->
    </restrictions>
</{{assistant_name}}>
```

Available Jinja2 variables: `{{assistant_name}}`, `{{currentDateTime}}`, `{{language}}`

Your prompt should instruct the assistant to:
1. Review code for security issues
2. Suggest improvements
3. Explain findings clearly
4. Never write new code, only review

---

## Module 1 Mini Project: Token Cost Comparison Report

**Time**: ~45 minutes

Build a Python script that compares token costs across providers for a given input text.

**Requirements:**
1. Accept a text input (hardcoded string is fine)
2. Count tokens using `tiktoken` (for OpenAI models)
3. Calculate cost for at least 3 models using their per-token pricing
4. Print a comparison table showing: model name, input tokens, output tokens (estimate as 50% of input), and total cost

```python
# token_cost_report.py - Complete this

import tiktoken

PRICING = {
    "gpt-4o":           {"input": 2.50 / 1_000_000, "output": 10.00 / 1_000_000},
    "gpt-4-turbo":      {"input": 10.00 / 1_000_000, "output": 30.00 / 1_000_000},
    "claude-3.5-sonnet": {"input": 3.00 / 1_000_000, "output": 15.00 / 1_000_000},
}

def count_tokens(text: str, model: str = "gpt-4o") -> int:
    # Use tiktoken to count tokens
    # Hint: tiktoken.encoding_for_model(model)
    pass

def generate_cost_report(text: str) -> None:
    input_tokens = count_tokens(text)
    output_tokens = input_tokens // 2  # Estimate

    print(f"Input text: {len(text)} chars, {input_tokens} tokens")
    print(f"Estimated output: {output_tokens} tokens")
    print(f"\n{'Model':<22} {'Input Cost':>12} {'Output Cost':>12} {'Total':>12}")
    print("-" * 60)

    for model, prices in PRICING.items():
        # Calculate and print costs for each model
        pass

if __name__ == "__main__":
    sample = "Explain the difference between supervised and unsupervised learning in machine learning."
    generate_cost_report(sample)
```

**What you'll learn:** Tokenization in practice, why model choice affects cost, how input/output pricing differs.

---

# Module 2: LangChain Core

**Time**: ~5 hours | **Phase**: 1 (Core)

## 2.1 Chat Models

### Basic Usage

```python
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, SystemMessage, AIMessage

# Initialize
llm = ChatOpenAI(model="gpt-4o", temperature=0, streaming=True)

# Simple invocation
messages = [
    SystemMessage(content="You are a helpful assistant."),
    HumanMessage(content="What is LangChain?")
]

# Synchronous
response = llm.invoke(messages)
print(response.content)

# Streaming
for chunk in llm.stream(messages):
    print(chunk.content, end="", flush=True)

# Async streaming (what we use)
async for chunk in llm.astream(messages):
    print(chunk.content, end="", flush=True)
```

### Learning Prompt
```
You are my GenAI learning coach.

Teach me:
1. Message types (SystemMessage, HumanMessage, AIMessage) - when to use each
2. invoke() vs stream() vs astream() - differences and when to pick each
3. Model initialization parameters - temperature, model name, streaming flag
4. How to get token usage metadata from a response

**Scope:**
- IN: Basic usage, streaming, async patterns
- OUT: Custom model implementations, fine-tuning

Generate a code example that:
- Uses OpenAI and Anthropic models
- Streams responses
- Tracks token usage

Then ask me to explain each part.

---

**Before we finish:** If any terms were unclear, ask me to explain them.
```

### Evaluation Prompt
```
You are my learning evaluator for Generative AI.

**Concept Being Evaluated:** LangChain Chat Models, LCEL, and Memory

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to choose between invoke(), stream(), and astream() for a given scenario
2. My understanding of when to use SystemMessage vs HumanMessage vs AIMessage
3. My ability to build an LCEL chain (prompt | llm | parser) and explain the data flow
4. My understanding of how RunnableWithMessageHistory manages conversation context

Include real-life scenario questions to test decision-making. For example:
- "You're building a REST API endpoint that returns an LLM response as a single JSON object. Would you use invoke(), stream(), or astream()? Now the requirement changes — the frontend wants to show the response as it's being generated. What changes?"
- "A developer puts the user's question in a SystemMessage and the instructions in a HumanMessage. The bot behaves unpredictably. What went wrong and how would you fix it?"

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. After all questions, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

Let's begin with Question 1.
```

---

## 2.2 Prompt Templates

### ChatPromptTemplate

```python
from langchain.prompts import (
    ChatPromptTemplate,
    SystemMessagePromptTemplate,
    HumanMessagePromptTemplate,
)

# Method 1: from_messages (simple)
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a {role} assistant."),
    ("human", "{input}")
])

# Method 2: Template objects (more control)
system_template = SystemMessagePromptTemplate.from_template(
    "You are a {role} assistant. Today is {date}."
)
human_template = HumanMessagePromptTemplate.from_template("{input}")

prompt = ChatPromptTemplate.from_messages([system_template, human_template])

# Usage
messages = prompt.format_messages(role="coding", date="2024-01-15", input="Help me")
```

### Jinja2 Templates (Our Pattern)

From `@/ai-agentic-platform-conversational-service/src/agents/simple.py:159-174`:

```python
chat_system_prompt = SystemMessagePromptTemplate.from_template_file(
    template_file="src/framework/prompt/ChatSystemPrompt.jinja2",
    input_variables=[],
    partial_variables={
        "currentDateTime": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
        "assistant_name": assistant_name,
        "company_name": company_name
    },
    template_format="jinja2"
)
```

**Key Pattern**: We use Jinja2 files for complex prompts to:
- Separate prompt logic from Python code
- Enable non-developers to modify prompts
- Support complex conditional logic

---

## 2.3 LCEL (LangChain Expression Language)

### The Pipe Operator

LCEL uses `|` to chain components together:

```python
from langchain_core.output_parsers import StrOutputParser

# Simple chain: prompt → model → parser
chain = prompt | llm | StrOutputParser()

# Invoke the chain
result = chain.invoke({"role": "coding", "input": "Explain LCEL"})
```

### Common Chain Patterns

```python
# Pattern 1: Basic Q&A
qa_chain = prompt | llm | StrOutputParser()

# Pattern 2: With structured output
from pydantic import BaseModel

class Answer(BaseModel):
    response: str
    confidence: float

structured_chain = prompt | llm.with_structured_output(Answer)

# Pattern 3: Retrieval + Generation (RAG)
from langchain_core.runnables import RunnablePassthrough

rag_chain = (
    {"context": retriever, "question": RunnablePassthrough()}
    | prompt
    | llm
    | StrOutputParser()
)
```

### Our Chain in SimpleBot

From `@/ai-agentic-platform-conversational-service/src/agents/simple.py:185-196`:

```python
chat_prompt = ChatPromptTemplate.from_messages(
    [security_guardrails, chat_system_prompt, human_message_template]
)

chain = chat_prompt | llm

runnable = RunnableWithMessageHistory(
    chain,
    self.get_session_history,
    input_messages_key="input",
    history_messages_key="chat_history",
)
```

**Questions:**
1. What does `RunnableWithMessageHistory` add?
2. Why do we have `input_messages_key` and `history_messages_key`?
3. How does chat history get injected?

---

## 2.4 Memory and Chat History

### In-Memory Chat History

From `@/ai-agentic-platform-conversational-service/src/agents/base.py:49-60`:

```python
from langchain_core.chat_history import InMemoryChatMessageHistory

def get_session_history(self, chat_id: UUID) -> BaseChatMessageHistory:
    if chat_id not in self.store:
        self.store[chat_id] = InMemoryChatMessageHistory()
        # Load existing history from database
        for message in self.chat_history_data:
            self.store[chat_id].add_message(
                HumanMessage(content=message["human_query"])
            )
            self.store[chat_id].add_message(
                AIMessage(content=message["ai_reply"])
            )
    # Limit to last 10 messages
    self.store[chat_id].messages = self.store[chat_id].messages[-10:]
    return self.store[chat_id]
```

**Key Points:**
- History is loaded from database on first access
- Stored in memory for the session
- Limited to 10 messages to manage context window
- Uses chat_id as the session key

---

## Module 2 Mini Project: Multi-Persona Chatbot

**Time**: ~1 hour

Build a chatbot that switches between different personas based on a user command, using prompt templates, LCEL, and memory.

**Requirements:**
1. Define 3 personas as system prompt templates (e.g., "tutor", "interviewer", "debugger")
2. Use `ChatPromptTemplate` with a `{persona}` variable to swap behavior
3. Chain it with LCEL: `prompt | llm | StrOutputParser()`
4. Add `RunnableWithMessageHistory` so the conversation persists across turns

```python
# multi_persona_chat.py - Complete this

from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.output_parsers import StrOutputParser
from langchain_core.chat_history import InMemoryChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory

PERSONAS = {
    "tutor": "You are a patient programming tutor. Explain concepts step by step. Ask the learner questions to check understanding.",
    "interviewer": "You are a technical interviewer. Ask one coding question at a time. Evaluate answers and give brief feedback.",
    "debugger": "You are a debugging assistant. Ask for error messages and code snippets. Guide the user toward the fix without giving the answer directly.",
}

store = {}

def get_session_history(session_id: str):
    if session_id not in store:
        store[session_id] = InMemoryChatMessageHistory()
    return store[session_id]

def create_chain():
    llm = ChatOpenAI(model="gpt-4o", temperature=0, streaming=True)

    prompt = ChatPromptTemplate.from_messages([
        ("system", "{persona}"),
        MessagesPlaceholder("chat_history"),
        ("human", "{input}"),
    ])

    chain = prompt | llm | StrOutputParser()

    # TODO: Wrap with RunnableWithMessageHistory
    # Hint: input_messages_key="input", history_messages_key="chat_history"
    pass

async def main():
    current_persona = "tutor"
    runnable = create_chain()

    while True:
        user_input = input(f"\n[{current_persona}] You: ")

        if user_input.startswith("/switch "):
            new_persona = user_input.split(" ", 1)[1]
            if new_persona in PERSONAS:
                current_persona = new_persona
                print(f"Switched to {current_persona} persona.")
            else:
                print(f"Unknown persona. Available: {', '.join(PERSONAS.keys())}")
            continue

        # TODO: Invoke the runnable with persona text and user input
        # Hint: pass config={"configurable": {"session_id": "default"}}
        pass
```

**What you'll learn:** Prompt templates with variables, LCEL chaining, chat history integration, how persona changes affect LLM behavior while memory persists.

---

# Module 3: RAG & Vector Search

**Time**: ~4 hours | **Phase**: 2 (Deeper)

## 3.1 RAG Overview

```
RAG (Retrieval-Augmented Generation) Flow:

User Query → Embedding → Vector Search → Relevant Docs → LLM + Context → Response
                              ↓
                        Weaviate DB
```

### Why RAG?

| Without RAG | With RAG |
|-------------|----------|
| LLM only knows training data | LLM can access your documents |
| May hallucinate facts | Grounded in actual content |
| No source attribution | Can cite specific documents |

### Learning Prompt
```
You are my GenAI learning coach.

Teach me:
1. What problem RAG solves - why LLMs alone aren't enough for domain-specific questions
2. The RAG pipeline: embed → store → retrieve → generate
3. Chunking strategies - why we split documents and how chunk size affects results
4. Embeddings - what they are and how they enable semantic search
5. Vector databases - how they store and query embeddings

**Scope:**
- IN: Core RAG concepts, vector search mechanics, practical chunking decisions
- OUT: Fine-tuning embeddings, advanced re-ranking, evaluation metrics

Generate a simple RAG example and ask me to trace the data flow.

---

**Before we finish:** If any terms were unclear, ask me to explain them.
```

### Evaluation Prompt
```
You are my learning evaluator for Generative AI.

**Concept Being Evaluated:** RAG (Retrieval-Augmented Generation) and Vector Search

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to explain the full RAG pipeline from user query to generated answer
2. My understanding of why chunking strategy affects retrieval quality (e.g., too large vs too small)
3. My ability to explain how embeddings enable semantic search compared to keyword search
4. My ability to identify when RAG is the right approach vs when fine-tuning or prompt engineering would be better

Include real-life scenario questions to test decision-making. For example:
- "A legal firm wants their LLM to answer questions about their 500-page employee handbook. The current setup returns irrelevant paragraphs. Chunks are set to 2000 characters with no overlap. What would you change and why?"
- "A user asks 'What is the refund policy?' and the retriever returns 3 chunks: one about shipping, one about returns, and one about payment methods. The LLM still gives a confident but wrong answer. What went wrong in the pipeline and how would you fix it?"

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. After all questions, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

Let's begin with Question 1.
```

---

## 3.2 Weaviate Integration

### Our Weaviate Client

From `@/ai-agentic-platform-conversational-service/src/framework/client/weaviate.py`:

```python
class WeaviateClient:
    def __init__(self, tenant_id: str):
        self.tenant_id = tenant_id
        self.class_name = "Repository"
        self.client = weaviate.connect_to_weaviate_cloud(
            cluster_url=os.getenv("WEAVIATE_URL"),
            auth_credentials=Auth.api_key(os.getenv("WEAVIATE_API_KEY")),
        )
```

### Vector Store as Retriever

From `@/ai-agentic-platform-conversational-service/src/agents/ask_ai_bot.py`:

```python
from langchain_weaviate.vectorstores import WeaviateVectorStore
from langchain_openai import OpenAIEmbeddings

vector_store = WeaviateVectorStore(
    client=weaviate_client.client,
    index_name="Repository",
    text_key="content",
    attributes=["document_id"],
    embedding=OpenAIEmbeddings(),
)

# Create retriever with filters
retriever = vector_store.as_retriever(search_kwargs={
    "k": 5,  # Return top 5 documents
    "tenant": str(tenant_id),
    "filters": wvc.query.Filter.by_property("document_id").contains_any(document_ids)
})

# Use in RAG
docs = retriever.get_relevant_documents(user_query)
```

**Key Points:**
- Multi-tenant: Each organization has isolated data
- Filtered search: Can restrict to specific documents
- Embeddings: OpenAI embeddings convert text to vectors

---

## 3.3 Building Context from Retrieved Documents

### Pattern: Combining RAG with Chat

From `@/ai-agentic-platform-conversational-service/src/agents/configurable_chat_agent.py:321-353`:

```python
async def _stream_rag(self, llm, templates, guardrails_text):
    full_instructions = templates["full_instructions"]
    
    # 1. Retrieve relevant documents
    docs = self.retriever.get_relevant_documents(self.user_question)
    self.captured_context_docs.extend(docs)
    
    # 2. Build context from documents
    context_text = "\n\n".join([d.page_content for d in docs])
    
    # 3. Create QA prompt with context
    qa_template = jinja_env.get_template("ConfigurableAgentQASystemPrompt.jinja2")
    qa_system_prompt = qa_template.render(
        full_instructions=full_instructions, 
        context=context_text
    )
    
    # 4. Build messages with history
    messages = [
        SystemMessage(content=guardrails_text),
        SystemMessage(content=qa_system_prompt),
    ] + self.history.messages + [
        HumanMessage(content=self.user_question)
    ]
    
    # 5. Stream response
    async for chunk in llm.astream(messages):
        content = chunk.content
        if content:
            yield f"data: {json.dumps({'event': 'delta', 'data': content})}\n\n"
```

---

## Module 3 Mini Project: FAQ Bot with In-Memory RAG

**Time**: ~1 hour

Build a simple RAG-powered FAQ bot using FAISS (in-memory vector store) and a small set of hardcoded documents.

**Requirements:**
1. Create a list of 5-6 FAQ documents as plain strings
2. Split them into chunks, embed them, and store in FAISS
3. Build a RAG chain: retrieve relevant docs → inject as context → generate answer
4. The bot should answer questions based only on the provided FAQs

```python
# faq_rag_bot.py - Complete this

from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_community.vectorstores import FAISS
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough
from langchain_text_splitters import RecursiveCharacterTextSplitter

FAQ_DOCUMENTS = [
    "Our office hours are Monday to Friday, 9 AM to 6 PM GST. We are closed on weekends and public holidays.",
    "To reset your password, go to the login page and click 'Forgot Password'. Enter your registered email and follow the link sent to your inbox.",
    "We accept Visa, MasterCard, and bank transfers. Credit card payments are processed instantly. Bank transfers take 2-3 business days.",
    "Free shipping is available for orders above $50. Standard shipping costs $5.99 and takes 5-7 business days.",
    "To return a product, contact support within 14 days of delivery. Items must be unused and in original packaging.",
    "Our API rate limit is 100 requests per minute per API key. Contact support to request a higher limit for production use.",
]

def build_retriever():
    splitter = RecursiveCharacterTextSplitter(chunk_size=200, chunk_overlap=20)
    # TODO: Split FAQ_DOCUMENTS into chunks
    # TODO: Create FAISS vector store from chunks using OpenAIEmbeddings
    # TODO: Return as retriever with k=2
    pass

def build_rag_chain(retriever):
    llm = ChatOpenAI(model="gpt-4o", temperature=0)

    prompt = ChatPromptTemplate.from_messages([
        ("system", "Answer the question using ONLY the context below. If the context doesn't contain the answer, say 'I don't have information about that.'\n\nContext:\n{context}"),
        ("human", "{question}"),
    ])

    # TODO: Build the RAG chain using LCEL
    # Hint: {"context": retriever | format_docs, "question": RunnablePassthrough()} | prompt | llm | StrOutputParser()
    pass

def format_docs(docs):
    return "\n\n".join(doc.page_content for doc in docs)

if __name__ == "__main__":
    retriever = build_retriever()
    chain = build_rag_chain(retriever)

    questions = [
        "What are your office hours?",
        "How do I reset my password?",
        "What is the return policy?",
        "Do you offer same-day delivery?",  # Not in FAQs - should say "I don't know"
    ]

    for q in questions:
        print(f"Q: {q}")
        print(f"A: {chain.invoke(q)}\n")
```

**What you'll learn:** Document chunking, embedding and vector storage, retrieval-augmented generation pipeline, how context grounding prevents hallucination.

---

# Module 4: LangGraph Workflows

**Time**: ~5 hours | **Phase**: 1 (Core for Non-Conversational)

## 4.1 LangGraph Basics

### What is LangGraph?

LangGraph is a framework for building **stateful, multi-step AI workflows** as graphs.

```
┌─────────────────────────────────────────────────────────────┐
│                    LangGraph Concepts                        │
├─────────────────────────────────────────────────────────────┤
│  State    │ Shared data that flows through the graph        │
│  Nodes    │ Functions that process/transform state          │
│  Edges    │ Connections between nodes (can be conditional)  │
│  Graph    │ The complete workflow definition                │
└─────────────────────────────────────────────────────────────┘
```

### Learning Prompt
```
You are my GenAI learning coach.

Teach me:
1. StateGraph - what it is and how to create one
2. State - TypedDict pattern for defining shared state
3. Nodes - functions that take state and return updates
4. Edges - add_edge() for sequential, add_conditional_edges() for branching
5. Compilation - compile() and checkpointing

**Scope:**
- IN: Basic graph creation, sequential and conditional flows
- OUT: Subgraphs, advanced persistence, multi-agent patterns

Create a simple 3-node workflow example:
1. classify_input → 2. process → 3. summarize

Then ask me to:
1. Trace the state through each node
2. Add a conditional edge based on classification

---

**Before we finish:** If any terms were unclear, ask me to explain them.
```

### Evaluation Prompt
```
You are my learning evaluator for Generative AI.

**Concept Being Evaluated:** LangGraph Workflows (StateGraph, Nodes, Edges, Conditional Routing)

Please evaluate my understanding by asking 4-5 questions one at a time. These questions should test:
1. My ability to define a TypedDict state for a given real-world scenario
2. My understanding of when to use sequential edges vs conditional edges
3. My ability to trace state changes step by step through a multi-node graph
4. My decision-making on when a workflow needs conditional routing vs a simple linear pipeline

Include real-life scenario questions to test decision-making. For example:
- "A company needs to process insurance claims: extract data from a form, verify against policy rules, flag fraud cases for human review, and auto-approve clean claims. How would you design this as a LangGraph workflow? What would your state look like? Where would you use conditional edges?"
- "You're building a document translation pipeline. Sometimes the input is a PDF, sometimes plain text. The translation quality needs a confidence check — low confidence goes back for re-translation. Sketch the graph."

**Important:** Ask me ONE question at a time. Wait for my answer, provide feedback, then ask the next question.

After I answer each question, provide feedback on whether my understanding is correct, partially correct, or needs improvement. After all questions, give me an overall assessment:
- ✅ **Ready to proceed** - I demonstrate solid understanding
- ⚠️ **Review recommended** - I should revisit specific areas before moving on
- ❌ **More study needed** - I should re-study the concept before proceeding

Be encouraging but honest. It's better to identify gaps now than struggle later.

Let's begin with Question 1.
```

---

## 4.2 StateGraph Pattern

### Defining State

```python
from typing import TypedDict, Optional, List
from langgraph.graph import StateGraph, END

class WorkflowState(TypedDict):
    """State shared across all nodes in the workflow."""
    input_file: bytes
    extracted_data: Optional[dict]
    validation_results: Optional[dict]
    error_message: Optional[str]
    final_output: Optional[dict]
```

### Creating Nodes

```python
async def extract_data_node(state: WorkflowState) -> dict:
    """Extract data from input file."""
    try:
        result = await extract_from_pdf(state["input_file"])
        return {"extracted_data": result}
    except Exception as e:
        return {"error_message": f"Extraction failed: {str(e)}"}

async def validate_node(state: WorkflowState) -> dict:
    """Validate extracted data."""
    data = state["extracted_data"]
    if not data:
        return {"error_message": "No data to validate"}
    
    validation = await validate_data(data)
    return {"validation_results": validation}
```

### Building the Graph

```python
# Create graph with state type
workflow = StateGraph(WorkflowState)

# Add nodes
workflow.add_node("extract", extract_data_node)
workflow.add_node("validate", validate_node)
workflow.add_node("generate_output", generate_output_node)

# Set entry point
workflow.set_entry_point("extract")

# Add edges (sequential flow)
workflow.add_edge("extract", "validate")
workflow.add_edge("validate", "generate_output")
workflow.add_edge("generate_output", END)

# Compile
app = workflow.compile()
```

---

## 4.3 Conditional Routing

### Add Conditional Edges

```python
from typing import Literal

def route_after_validation(state: WorkflowState) -> Literal["success", "retry", "fail"]:
    """Determine next step based on validation results."""
    if state.get("error_message"):
        return "fail"
    
    validation = state.get("validation_results", {})
    if validation.get("score", 0) < 0.5:
        return "retry"
    
    return "success"

# Add conditional routing
workflow.add_conditional_edges(
    "validate",
    route_after_validation,
    {
        "success": "generate_output",
        "retry": "extract",  # Loop back
        "fail": END
    }
)
```

### Our DG Workflow Example

From `@/ai-agentic-platform-non-conversational-service/src/workflows/dg/dg_flow.py:130-165`:

```python
def _create_workflow(self) -> StateGraph:
    """Create the LangGraph workflow."""
    
    workflow = StateGraph(DGWorkflowState)
    
    # Add nodes for LLM extraction
    workflow.add_node("extract_dg_form", self._extract_dg_form_node)
    workflow.add_node("extract_msds", self._extract_msds_node)
    workflow.add_node("extract_china_form", self._extract_china_form_node)
    
    # Add nodes for validation
    workflow.add_node("run_masterdb_check", self._run_masterdb_check_node)
    workflow.add_node("combine_validation_data", self._combine_validation_data_node)
    workflow.add_node("run_dg_validation", self._run_dg_validation_node)
    
    # Add node for final analysis
    workflow.add_node("run_segregation_ibc_analysis", self._run_segregation_ibc_analysis_node)
    workflow.add_node("compile_final_results", self._compile_final_results)
    
    # Set entry point
    workflow.set_entry_point("extract_dg_form")
    
    # Sequential flow
    workflow.add_edge("extract_dg_form", "run_masterdb_check")
    workflow.add_edge("run_masterdb_check", "extract_msds")
    workflow.add_edge("extract_msds", "extract_china_form")
    workflow.add_edge("extract_china_form", "combine_validation_data")
    workflow.add_edge("combine_validation_data", "run_dg_validation")
    workflow.add_edge("run_dg_validation", "run_segregation_ibc_analysis")
    workflow.add_edge("run_segregation_ibc_analysis", "compile_final_results")
    workflow.add_edge("compile_final_results", END)
    
    return workflow.compile(checkpointer=MemorySaver())
```

---

## 4.4 Structured Output with LLM

### Using with_structured_output

From `@/ai-agentic-platform-non-conversational-service/src/workflows/workflow_base.py:109-117`:

```python
from pydantic import BaseModel

class ExtractedData(BaseModel):
    """Pydantic model for structured extraction."""
    product_name: str
    un_number: str
    hazard_class: str
    packing_group: Optional[str]

# Create structured LLM
structured_llm = self.llm.with_structured_output(ExtractedData)

# Invoke with message
message = HumanMessage(content=message_content)
response = await structured_llm.ainvoke([message])

# Response is now a Pydantic model
result = response.model_dump()  # Convert to dict
```

**Benefits:**
- Guaranteed output structure
- Type validation
- Easy to process downstream

---

## 4.5 Human-in-the-Loop (HITL)

### Interrupt Pattern

```python
from langgraph.types import interrupt

async def approval_node(state: WorkflowState) -> dict:
    """Pause for human approval."""
    response = interrupt({
        "question": f"Approve action: {state['proposed_action']}?",
        "options": ["yes", "no"]
    })
    return {"approved": response == "yes"}
```

### Our HITL Pattern

From `@/ai-agentic-platform-non-conversational-service/src/agents/non_conversational_base.py:135-196`:

```python
def create_interrupt_event(
    self,
    *,
    message: str,
    input_schema: Dict[str, Any],
    state_data: Dict[str, Any],
) -> Dict[str, Any]:
    """Create a standardized human-in-the-loop event."""
    
    event: Dict[str, Any] = {
        "event": "human_input_required",
        "version": "hitl_v1",
        "message": message,
        "input_schema": input_schema,
        "ui": {
            "title": message,
            "action_schema": input_schema,
        },
        "workflow": {
            "state": state_data,
            "agent_class": self.__class__.__name__,
        },
    }
    return event
```

---

## Module 4 Mini Project: Support Ticket Router

**Time**: ~1 hour

Build a LangGraph workflow that classifies incoming support tickets and routes them through different processing paths based on urgency and category.

**Requirements:**
1. Define a state with: `ticket_text`, `category`, `urgency`, `response_draft`, `needs_escalation`
2. Node 1: Classify the ticket (category + urgency) using structured LLM output
3. Conditional edge: route `urgent` tickets to an escalation node, others to a draft-response node
4. Final node: compile the output as structured JSON

```python
# ticket_router.py - Complete this

from typing import TypedDict, Optional, Literal
from langgraph.graph import StateGraph, END
from langchain_openai import ChatOpenAI
from pydantic import BaseModel

# --- State ---
class TicketState(TypedDict):
    ticket_text: str
    category: Optional[str]       # "billing", "technical", "general"
    urgency: Optional[str]        # "urgent", "normal", "low"
    response_draft: Optional[str]
    needs_escalation: bool

# --- Structured output for classification ---
class TicketClassification(BaseModel):
    category: str    # "billing", "technical", or "general"
    urgency: str     # "urgent", "normal", or "low"
    reason: str      # Brief explanation of classification

# --- Nodes ---
async def classify_ticket(state: TicketState) -> dict:
    llm = ChatOpenAI(model="gpt-4o", temperature=0)
    structured_llm = llm.with_structured_output(TicketClassification)
    # TODO: Classify the ticket using the LLM
    # Return {"category": ..., "urgency": ..., "needs_escalation": ...}
    pass

async def escalate_ticket(state: TicketState) -> dict:
    # TODO: Return a response indicating the ticket has been escalated
    pass

async def draft_response(state: TicketState) -> dict:
    llm = ChatOpenAI(model="gpt-4o", temperature=0.3)
    # TODO: Draft a helpful response based on category and ticket text
    pass

def route_by_urgency(state: TicketState) -> Literal["escalate", "draft"]:
    # TODO: Return "escalate" if needs_escalation is True, else "draft"
    pass

# --- Build graph ---
def create_workflow():
    workflow = StateGraph(TicketState)

    workflow.add_node("classify", classify_ticket)
    workflow.add_node("escalate", escalate_ticket)
    workflow.add_node("draft", draft_response)

    workflow.set_entry_point("classify")

    # TODO: Add conditional edge from "classify" using route_by_urgency
    # TODO: Add edges from "escalate" and "draft" to END

    return workflow.compile()

# --- Test ---
if __name__ == "__main__":
    import asyncio

    tickets = [
        "My server has been down for 2 hours and we're losing customers!",
        "Can you update the billing address on my account?",
        "How do I export my data to CSV?",
    ]

    app = create_workflow()
    for ticket in tickets:
        result = asyncio.run(app.ainvoke({"ticket_text": ticket, "needs_escalation": False}))
        print(f"Ticket: {ticket[:50]}...")
        print(f"  Category: {result['category']}, Urgency: {result['urgency']}")
        print(f"  Escalated: {result['needs_escalation']}")
        print(f"  Response: {result['response_draft'][:100]}...\n")
```

**What you'll learn:** StateGraph construction, structured LLM output with Pydantic, conditional routing based on state, end-to-end workflow execution.

---

# Module 5: Our Platform Patterns

**Time**: ~4 hours | **Phase**: 1 (Core)

## 5.1 BaseBot Architecture

### Class Hierarchy

```
BaseBot (Abstract)
├── SimpleBot - Basic chat without RAG
├── AskAIBot - Unified RAG + Web Search
├── ConfigurableChatAgent - User-defined instructions
└── HakimaAgent - Domain-specific agent

NonConversationalBaseAgent (Abstract)
├── DGAgent - Dangerous Goods processing
├── FinanceAgent - Financial document processing
├── SanctionsAgent - Sanctions checking
└── TDRAgent - Trade document review
```

### Key Methods

```python
class BaseBot(ABC):
    # Required fields
    user_question: str
    session_id: str
    tenant_id: str
    
    # Must implement
    @abstractmethod
    async def _run(self, llm, enable_debug, chat_id, bot_id) -> Tuple[Runnable, str]:
        """Set up the chain and return (runnable, runnable_type)"""
        pass
    
    @abstractmethod
    def _construct_message_object(self, bot_id, chat_id, model, cost, final_reply, metadata) -> Dict:
        """Build the response payload"""
        pass
    
    # Provided
    async def run(self, bot_id, chat_id, model, enable_debug):
        """Main execution - handles streaming, cost calculation"""
        # ... initializes LLM based on provider
        # ... calls _run() to get chain
        # ... streams response with SSE format
        pass
```

---

## 5.2 SSE Streaming Pattern

### Server-Side (Python)

From `@/ai-agentic-platform-conversational-service/src/agents/base.py:270-286`:

```python
# Streaming response with SSE format
async for chunk in runnable.astream(stream_input, config=config):
    if hasattr(chunk, "content"):
        content = chunk.content
    else:
        content = str(chunk)
    
    if content:
        final_reply += content
        
        # Split large chunks for smoother streaming
        if len(content) > 5:
            for sub_chunk in self.split_content_into_chunks(content, chunk_size=1):
                yield f"data: {json.dumps({'event': 'delta', 'data': sub_chunk})}\n\n"
        else:
            yield f"data: {json.dumps({'event': 'delta', 'data': content})}\n\n"

# Final event
yield f"data: {json.dumps({'event': 'done', 'data': final_response})}\n\n"
```

### SSE Event Types

| Event | Purpose |
|-------|---------|
| `delta` | Incremental content chunk |
| `reasoning` | DeepSeek reasoning content |
| `done` | Final response with metadata |
| `error` | Error occurred |

---

## 5.3 PII Detection

### Pattern

From `@/ai-agentic-platform-conversational-service/src/agents/simple.py:115-151`:

```python
from ..tools.pii_detector import PiiDetector

DETECTOR = PiiDetector(sensitive_only=True, enable_cache=True, cache_size=128)

async def _run(self, llm, enable_debug, chat_id, bot_id):
    # PII Detection before processing
    if not getattr(self, 'skip_pii_check', False):
        texts = []
        if self.user_question:
            texts.append(self.user_question)
        if document_content:
            texts.append(document_content)
        
        # Parallel PII detection
        pii_tasks = [asyncio.to_thread(DETECTOR.detect_in_text, text) for text in texts]
        batch_results = await asyncio.gather(*pii_tasks)
        
        pii_results = []
        for res in batch_results:
            pii_results.extend(res)
        
        if pii_results:
            # Return early with PII warning
            pii_details = {
                'detected_items': [...],
                'message': "PII Data Detected: Are you sure you want to proceed?",
            }
            return pii_details, "pii_detected"
    
    # Continue with normal processing...
```

---

## 5.4 Multi-Provider Model Selection

### Reasoning Mode

From `@/ai-agentic-platform-conversational-service/src/agents/base.py:149-173`:

```python
async def run(self, bot_id, chat_id, model, enable_debug):
    reasoning_enabled = getattr(self, 'reasoning', False)
    
    # Override model for reasoning mode
    if reasoning_enabled:
        model = "deepseek-reasoner"
        model_provider = "deepseek"
        temperature = 0.6  # Best for reasoning
    elif model.startswith("o"):
        temperature = None  # O-series models don't use temperature
    else:
        temperature = "0"
    
    # Initialize appropriate LLM
    # ... provider-specific initialization
```

### Handling Reasoning Content

```python
# Handle reasoning content from DeepSeek reasoner
if reasoning_enabled and hasattr(chunk, "additional_kwargs"):
    reasoning_content = chunk.additional_kwargs.get("reasoning_content", "")
    if reasoning_content:
        reasoning_content_accumulated += reasoning_content
        # Stream reasoning with special event type
        yield f"data: {json.dumps({'event': 'reasoning', 'data': reasoning_content})}\n\n"
```

---

## Module 5 Mini Project: Trace a Request End-to-End

**Time**: ~45 minutes

This is a code-reading project. You'll trace a real user message through the platform's codebase and document every step.

**Requirements:**

Trace the following scenario through the actual code:

> A user sends "What is our refund policy?" to a SimpleBot with RAG disabled.

Open the codebase and fill in this trace document:

```markdown
# Request Trace: SimpleBot (No RAG)

## Step 1: API Entry Point
- File: `@/ai-agentic-platform-conversational-service/src/???`
- What happens: [Describe how the request reaches SimpleBot]

## Step 2: PII Detection
- File: `simple.py` lines ???-???
- What is checked: [List what texts are scanned]
- What happens if PII is found: [Describe the early return]

## Step 3: Prompt Construction
- System prompt loaded from: [file path]
- Template variables used: [list them]
- Final message list order: [e.g., security_guardrails → system_prompt → history → human_message]

## Step 4: Chain Assembly
- Chain expression: [Write the LCEL chain, e.g., prompt | llm]
- What does RunnableWithMessageHistory add: [explain]
- How many past messages are kept: [number]

## Step 5: LLM Invocation
- Provider initialized in: `base.py` lines ???-???
- Streaming method used: [invoke / stream / astream]
- How are chunks formatted: [describe SSE format]

## Step 6: Response Streaming
- SSE event for content chunks: [exact format]
- SSE event for final response: [exact format]
- What metadata is included in the "done" event: [list fields]

## Step 7: Cost Calculation
- Method: `base.py` lines ???-???
- Formula: [write it out]
```

**What you'll learn:** How all the concepts from Modules 1-4 (prompts, chains, memory, streaming, cost tracking) come together in a real production system.

---

# Code Literacy Exercises

## Exercise 1: Read SimpleBot._run()

Open `@/ai-agentic-platform-conversational-service/src/agents/simple.py` and answer:

1. What happens before the LLM is invoked?
2. How is the prompt constructed?
3. What does `RunnableWithMessageHistory` do?
4. What are the possible return values and their meanings?

## Exercise 2: Read DGProcessor._create_workflow()

Open `@/ai-agentic-platform-non-conversational-service/src/workflows/dg/dg_flow.py` and answer:

1. What is the state type used?
2. How many nodes are in the workflow?
3. What is the execution order?
4. Where does the workflow end?

## Exercise 3: Trace a Chat Request

Given this request flow:
```
User Message → API → SimpleBot.run() → _run() → LLM.astream() → SSE Response
```

Answer:
1. Where does PII checking happen?
2. Where is the prompt template loaded?
3. How is chat history injected?
4. What format is the streamed response?

---

# Practice Projects

## Project 1: Simple Chat Agent (2-3 hours)

Create a basic chat agent that:
1. Takes a user message
2. Uses a system prompt from a Jinja2 template
3. Streams the response using async generator
4. Tracks token usage

```python
# starter_agent.py - Complete this skeleton

from langchain_openai import ChatOpenAI
from langchain_core.messages import SystemMessage, HumanMessage

class StarterAgent:
    async def chat(self, user_message: str):
        # 1. Initialize LLM with streaming
        # 2. Create messages with system prompt
        # 3. Stream response chunks
        # 4. Yield SSE-formatted events
        pass
```

## Project 2: Document Extraction Workflow (3-4 hours)

Create a LangGraph workflow that:
1. Accepts a PDF file
2. Extracts text using LLM
3. Validates extracted data
4. Returns structured output

```python
# extraction_workflow.py - Complete this skeleton

from langgraph.graph import StateGraph, END
from typing import TypedDict

class ExtractionState(TypedDict):
    pdf_bytes: bytes
    extracted_text: str
    structured_data: dict
    is_valid: bool

# Define nodes and build graph
```

## Project 3: Add a New LLM Provider (2-3 hours)

Add support for a new provider (e.g., Cohere, Mistral) to BaseBot:
1. Research the LangChain integration
2. Add the conditional initialization
3. Test with streaming
4. Handle provider-specific parameters

---

# Quick Reference

## Common Imports

```python
# LangChain Core
from langchain_core.messages import HumanMessage, SystemMessage, AIMessage
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough
from langchain_core.runnables.history import RunnableWithMessageHistory

# LLM Providers
from langchain_openai import ChatOpenAI
from langchain_anthropic import ChatAnthropic
from langchain_google_genai import ChatGoogleGenerativeAI

# LangGraph
from langgraph.graph import StateGraph, END
from langgraph.checkpoint.memory import MemorySaver

# Vector Stores
from langchain_weaviate.vectorstores import WeaviateVectorStore
from langchain_openai import OpenAIEmbeddings
```

## SSE Event Format

```python
# Delta (content chunk)
f"data: {json.dumps({'event': 'delta', 'data': content})}\n\n"

# Done (final)
f"data: {json.dumps({'event': 'done', 'data': response_dict})}\n\n"

# Error
f"data: {json.dumps({'event': 'error', 'data': error_message})}\n\n"
```

## LangGraph Workflow Skeleton

```python
from langgraph.graph import StateGraph, END
from typing import TypedDict

class MyState(TypedDict):
    input: str
    output: str

async def node_a(state: MyState) -> dict:
    return {"output": process(state["input"])}

workflow = StateGraph(MyState)
workflow.add_node("a", node_a)
workflow.set_entry_point("a")
workflow.add_edge("a", END)
app = workflow.compile()
```

---

# Checkpoints

## Module 1 Checkpoint
- [ ] Can explain tokenization and its cost implications
- [ ] Understands temperature and when to use different values
- [ ] Knows the difference between streaming and non-streaming

## Module 2 Checkpoint
- [ ] Can create a ChatPromptTemplate
- [ ] Understands LCEL pipe operator
- [ ] Can build a simple chain with memory

## Module 3 Checkpoint
- [ ] Can explain the RAG pipeline
- [ ] Understands embeddings and vector search
- [ ] Can configure a Weaviate retriever

## Module 4 Checkpoint
- [ ] Can create a StateGraph with nodes
- [ ] Understands sequential vs conditional edges
- [ ] Can use structured output with Pydantic

## Module 5 Checkpoint
- [ ] Understands BaseBot architecture
- [ ] Can trace a chat request through the system
- [ ] Knows how SSE streaming works

---

*Use this course alongside hands-on coding in the actual codebase*
